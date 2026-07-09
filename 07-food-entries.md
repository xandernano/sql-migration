# SQL Migration Proposal — Collection 07: `foodEntries`

**Source audit:** Codebase Audit 1 (diet / nutrient tracker)  
**Status:** Draft v2 — full field map from app + n8n pipeline  
**Code sources:** `nutrient_tracker_widget.dart`, `coach_diet_log.dart`, `diet_add_food_widget.dart`, n8n `food_database/*`

---

## 0. Scope

**Actual intake log** — planned and eaten foods with full nutrient payloads, diet compliance, and prep/metabolic estimates. Many rows per user per day. Linked from program day meal items (`program_items.food_entry_id` / `program_meal_item_id` in 03).

| Related | Treatment |
|---------|-----------|
| `dailyProgress/{date}` | **Derived** — do not store (§9) |
| `diet_values/1` | User macro **targets** — [09-diet-targets.md](./09-diet-targets.md) |
| NuPlan compliance badges | **Computed at read** from food name + user nuPlan scope — not on entry |

---

## 1. Firestore path & write-path matrix

Path: `users/{userId}/foodEntries/{docId}`

| Field group | Tracker `_addFoodEntryToFirebase` | Tracker `_updateSingleFoodEntry` / bulk `_saveData` | n8n `save_food_entry.py` | Pending doc |
|-------------|-----------------------------------|-----------------------------------------------------|--------------------------|-------------|
| Core + timestamps | ✓ | partial | ✓ | ✓ |
| `ingredients` / grams | ✓ | partial | ✓ | `[]` |
| Cooking | ✓ | partial | extras | from userData |
| `dietCompliance` | ✓ | **often missing** | ✓ full | `{}` |
| Estimate % / proxies | ✓ | **often missing** | extras | — |
| `recipeId`, program flags | other widgets | — | — | — |

**SQL implication:** one canonical row shape; app must always write the full shape (no partial updates that wipe compliance).

---

## 2. Target row — top level (flat scalars)

| SQL column | Firestore | Type | Notes |
|------------|-----------|------|-------|
| `id` | doc id | TEXT PK | millis string or auto-id |
| `record_id` | — | TEXT | FK → `records.id` |
| `name` | `name` | TEXT | display name |
| `plan_date` | derived from `plannedTime` | DATE | tracker day bucket |
| `planned_at` | `plannedTime` | TIMESTAMPTZ | which calendar day UI uses |
| `logged_at` | `loggedTimestamp` | TIMESTAMPTZ | when entry created |
| `eaten_at` | `eatenTimestamp` | TIMESTAMPTZ? | when marked eaten |
| `is_eaten` | `isEaten` | BOOLEAN | |
| `is_pending` | `isPending` | BOOLEAN | AI/n8n analysis in flight |
| `is_generated` | `isGenerated` | BOOLEAN | coach/API generated |
| `enjoyment_rating` | `enjoymentRating` | SMALLINT 0–5 | program board may write `0` |
| `satiety_rating` | `satietyRating` | SMALLINT 0–5 | also feeds metabolic UI proxy |
| `notes` | `notes` | TEXT | |
| `meal_type` | `mealType` | TEXT? | Breakfast, Custom, … |
| `recipe_id` | `recipeId` | TEXT? | → global `Recipes` |
| `recipe_servings` | `recipeServings` | NUMERIC? | |
| `from_program` | `createdFromProgram` | BOOLEAN | program display board |
| `from_recipe_viewer` | `createdFromRecipeViewer` | BOOLEAN | recipe viewer |
| `source` | — | TEXT | `manual`, `n8n`, `recipe_viewer`, `meal_planner`, `program_board`, `coach` |
| `program_meal_item_id` | — | TEXT? | back-link to meal item; **no FK** (see SQL-AUDIT) |
| `created_at` / `updated_at` | — | TIMESTAMPTZ | |

---

## 3. Nutrients map (`nutrients` JSON)

**433 canonical keys** from `NUTRIENT_SCHEMA.json` (foodDB). Stored as `JSON` object `{ "NutrientKey": number }`.

### Aggregation rule (n8n)

Per ingredient: `total[key] += nutrients_per_1g[key] × grams`. Missing keys default to `0` at write time.

### Key normalization (app read)

`normalizeNutrientKey()` merges aliases on read:

| Canonical | Aliases merged |
|-----------|----------------|
| `Calories` | calor*, energy, kcal |
| `Protein` | protein, pro |
| `Carbs` | carb* (except acetyl), cho |
| `Fat` | fat, lipid (excluding MUFA/PUFA/sat/trans/omega variants) |
| `Fiber` | fiber* |
| `Vitamin D` | vitamin d, vitamin_d |

**SQL:** store keys as written by pipeline; normalize only in aggregate views. Do not explode into 433 columns.

### Nutrient categories (for queries / docs)

| Category | Example keys | Use |
|----------|--------------|-----|
| **Macros** | `Calories`, `Protein`, `Carbs`, `Fat`, `Fiber`, `Sugars`, `Fats`, `Saturated_Fats`, `Trans_Fats` | dailyProgress totals, top bar |
| **Vitamins** | `VitaminA`, `Thiamin`, `Folate`, `VitaminC`, `AlphaTocopherol`, `VitaminK1`, … | compliance scores, charts |
| **Minerals** | `Calcium`, `Iron`, `Magnesium`, `Sodium`, `Potassium`, `Zinc`, … | compliance scores |
| **Amino acids** | `Leucine`, `Lysine`, `Tryptophan`, … | protein quality |
| **Fatty acids / omegas** | `Alpha_linolenic_Acid`, `Linoleic_Acid`, `Eicosapentaenoic_Acid`, `Docosahexaenoic_Acid`, `Arachidonic_Acid` | diet compliance omega scores |
| **Phytochemicals / bioactives** | `Curcumin`, `Quercetin`, `Sulforaphane`, … | advanced breakdown |
| **Additives / contaminants** | `Bisphenol_A_BPA`, `Acrylamide`, `Carrageenan_E407`, … | toxin estimates |

Full list: `backend-old/.../food_database/NUTRIENT_SCHEMA.json`.

### Optional hot macro columns (indexing)

If profiling requires it:

```sql
calories NUMERIC GENERATED ALWAYS AS ((nutrients->>'Calories')::numeric) STORED,
protein  NUMERIC GENERATED ALWAYS AS ((nutrients->>'Protein')::numeric) STORED,
carbs    NUMERIC GENERATED ALWAYS AS ((nutrients->>'Carbs')::numeric) STORED,
fat      NUMERIC GENERATED ALWAYS AS ((nutrients->>'Fat')::numeric) STORED
```

---

## 4. Ingredients (`ingredients` JSON)

**Firestore today:** parallel `ingredients: string[]` + `ingredientGrams: number[]`.

**Target:**

```json
"ingredients": [
  { "name": "chicken breast", "grams": 150.0 },
  { "name": "broccoli", "grams": 120.5 }
]
```

n8n internal pipeline uses `ingredientGrams` map; convert at SQL boundary only.

---

## 5. Cooking / prep context (flat columns)

Used by `FoodEntry.rawVsProcessedScore`, contaminants/microplastics fallbacks, and n8n extras.

| SQL column | Firestore | Allowed values (n8n normalized) |
|------------|-----------|----------------------------------|
| `cooking_method` | `cookingMethod` | `raw`, `stainless_steel`, `cast_iron`, `ceramic`, `glass`, `aluminum`, `nonstick`, `boiled`, `steamed`, `oven_baked`, `grilled`, `fried`, `microwave_glass`, `microwave_plastic`, `processed` |
| `cooking_appliance` | `cookingAppliance` | `raw`, `stovetop`, `microwave`, `oven`, `air_fryer`, `grill`, `instant_pot`, `toaster` |
| `cooking_heat` | `cookingHeat` | `none`, `low`, `medium`, `high` |
| `cooking_time_minutes` | `cookingTimeMinutes` | int ≥ 0 |

---

## 6. Contamination & confidence (flat columns)

Top-level on Firestore doc (also in `FoodEntry` Dart model). Used when ingredient-level data absent.

| SQL column | Firestore | Type | UI |
|------------|-----------|------|-----|
| `microplastics_pct` | `microplasticsEstimatePct` | NUMERIC 0–1 | advanced overview |
| `contaminant_pct` | `contaminantEstimatePct` | NUMERIC 0–1 | advanced overview |
| `estimate_confidence` | `estimateConfidence` | NUMERIC 0–1 | overview badge |
| `estimate_assumptions` | `estimateAssumptions` | JSON string[] | advanced panel |

Values may be stored as 0–100 in some legacy docs; app `_normalizePercentToUnit` treats >1 as percent.

---

## 7. Diet compliance (`diet_compliance` JSON)

**Authoritative schema:** `DIET_COMPLIANCE_SCHEMA.json` (30 fields). Built by n8n `build_diet_compliance_map()` + `finalize_diet_compliance()` — **every key always present** (boolean default `false`, number default `0.0`).

**Store exact schema keys** in JSON — `foodEntryToAdvancedData()` reads these strings (e.g. `'Glycemic Index'`, `'Is Vegan?'`).

### 7.1 Boolean flags (`type: boolean`, aggregation: all ingredients must match)

| Key | Meaning |
|-----|---------|
| `Is Organic?` | All ingredients organic |
| `Is AIP?` | Autoimmune Protocol |
| `Is Coconut-Free?` | No coconut |
| `Is Gluten-Free?` | No gluten |
| `Is Nut-Free?` | No tree nuts |
| `Is Dairy-Free?` | No dairy |
| `Is Paleo?` | Paleo compliant |
| `Is Vegan?` | No animal products |
| `Is Refined Sugar-Free?` | No refined sugar |

Derived from per-ingredient `dietCompliance` merge + name heuristics (`diet_compliance_from_analysis.py`).

### 7.2 Processing & glucose / glycemic (`type: number`, weighted avg)

| Key | Meaning | Computed from |
|-----|---------|---------------|
| `Level of Processing (0-10)` | 0=whole, 10=ultra-processed | ingredient count + names |
| `Glucose Impact (5 min)` | relative glucose rise | net carbs curve |
| `Glucose Impact (30 min)` | | net carbs × 0.48 |
| `Glucose Impact (2 hr)` | | net carbs × 0.28 |
| `Glucose Impact (4 hr)` | | net carbs × 0.08 |
| `Glycemic Index` | GI estimate 15–95 | net carbs, fiber, sugars per 100g |
| `Glycemic Load` | GL | `(GI × net_carbs) / 100` |

Note: `_compute_numeric_from_totals` also emits a 5 min bucket internally; schema lists four impact windows — all four are written after finalize.

### 7.3 Density & quality scores (0–10 scale)

| Key | Meaning |
|-----|---------|
| `Total Vitamins Score` | vitamin density vs calories |
| `Total Minerals Score` | mineral density vs calories |
| `Total Amino Acids Score` | amino density vs protein |
| `Nutrient Density Score` | composite micro density |
| `Protein Density` | protein per calorie |
| `Soluble Fiber Content` | ~45% of fiber |
| `Insoluble Fiber Content` | ~55% of fiber |
| `Saturated Fat Quality Score` | lower sat fat ratio → higher |
| `Trans Fat Content Score` | trans fat penalty |
| `Omega 3 Score` | from ALA+EPA+DHA totals |
| `Omega 6 Score` | from LA+AA+GLA totals |
| `Omega 3/6 Ratio` | o3/o6 |
| `Monounsaturated Fat Content` | from nutrient totals |
| `Polyunsaturated Fat Content` | from nutrient totals |
| `Cholesterol Impact` | from `Cholesterol_Impact` nutrient key |

### 7.4 UI mapping (advanced food panel)

| UI section | Primary sources |
|------------|-----------------|
| `overview.gi` | `diet_compliance['Glycemic Index']` or carb-ratio fallback |
| `overview.rawVsProcessed` | cooking fields → `rawVsProcessedScore` |
| `overview.contaminants` / `microplastics` | estimate % columns or cooking defaults |
| `metabolic.insulin` | `prep_estimates.insulin_response_proxy` **or** carb heuristic |
| `metabolic.satiety` | `satiety_rating` or protein heuristic |
| `glutenFree` / `dairyFree` / `vegan` | boolean compliance keys |
| `dietComplianceRaw` | full `diet_compliance` map passthrough |

---

## 8. Prep / metabolic estimates (`prep_estimates` JSON)

**n8n top-level fields** (`ESTIMATE_KEYS` in `food_entry_firestore_shape.py`) — separate from `dietCompliance` map. Pipeline may write these when analysis adds proxies not in the 30-key schema.

| JSON key (snake_case) | Firestore (camelCase) | Type | UI / use |
|-----------------------|----------------------|------|----------|
| `glycemic_index_estimate` | `glycemicIndexEstimate` | number | overlaps GI; prefer `diet_compliance` when both exist |
| `glycemic_load_estimate` | `glycemicLoadEstimate` | number | |
| `insulin_response_proxy` | `insulinResponseProxy` | number | metabolic.insulin chart |
| `satiety_proxy` | `satietyProxy` | number | metabolic.satiety fallback |
| `digestibility_modifier` | `digestibilityModifier` | number | digestive health estimate |
| `missing_prep_context_defaulted` | `missing_prep_context_defaulted` | boolean | QA flag when cooking inferred |

**Merge rule on read:** if `diet_compliance['Glycemic Index']` present, it wins for GI display; else use `glycemic_index_estimate`.

---

## 9. `dailyProgress` — derive, do not store

Firestore `users/{uid}/dailyProgress/{yyyy-MM-dd}`:

| Shape A (tracker) | `categoryPercentages`, `nutrientValues` maps |
| Shape B (diet_add_food legacy) | `totalCalories`, `totalProtein`, `totalCarbs`, `totalFat` only |

Both are recomputed from eaten, non-pending entries:

```sql
-- Postgres-style daily totals from nutrients JSON
SELECT plan_date,
       SUM((nutrients->>'Calories')::numeric) AS calories,
       SUM((nutrients->>'Protein')::numeric) AS protein,
       SUM((nutrients->>'Carbs')::numeric) AS carbs,
       SUM((nutrients->>'Fat')::numeric) AS fat
FROM food_entries
WHERE is_eaten = true AND is_pending = false
GROUP BY plan_date;
```

Full micro rollup: `json_each` / lateral sum per nutrient key.

---

## 10. Full target JSON example

```json
{
  "id": "1719312000123",
  "name": "Grilled salmon with quinoa",

  "plan_date": "2026-06-25",
  "planned_at": "2026-06-25T18:30:00.000Z",
  "logged_at": "2026-06-25T18:28:00.000Z",
  "eaten_at": "2026-06-25T19:05:00.000Z",

  "is_eaten": true,
  "is_pending": false,
  "is_generated": false,
  "enjoyment_rating": 5,
  "satiety_rating": 4,
  "notes": "",

  "meal_type": "Dinner",
  "recipe_id": null,
  "recipe_servings": null,
  "from_program": false,
  "from_recipe_viewer": false,
  "source": "n8n",
  "program_meal_item_id": null,

  "nutrients": {
    "Calories": 520,
    "Protein": 42,
    "Carbs": 38,
    "Fat": 22,
    "Fiber": 6,
    "Omega 3 Score": 0,
    "Eicosapentaenoic_Acid": 1.2,
    "Docosahexaenoic_Acid": 1.8
  },

  "ingredients": [
    { "name": "salmon fillet", "grams": 180 },
    { "name": "quinoa cooked", "grams": 150 }
  ],

  "cooking_method": "grilled",
  "cooking_appliance": "grill",
  "cooking_heat": "medium",
  "cooking_time_minutes": 18,

  "microplastics_pct": 0.15,
  "contaminant_pct": 0.22,
  "estimate_confidence": 0.82,
  "estimate_assumptions": ["Assumed wild salmon", "Home grill"],

  "diet_compliance": {
    "Is Organic?": false,
    "Is AIP?": false,
    "Is Coconut-Free?": true,
    "Is Gluten-Free?": true,
    "Is Nut-Free?": true,
    "Is Dairy-Free?": true,
    "Is Paleo?": true,
    "Is Vegan?": false,
    "Is Refined Sugar-Free?": true,
    "Level of Processing (0-10)": 2.1,
    "Glucose Impact (5 min)": 1.2,
    "Glucose Impact (30 min)": 4.8,
    "Glucose Impact (2 hr)": 2.8,
    "Glucose Impact (4 hr)": 0.8,
    "Total Vitamins Score": 6.2,
    "Total Minerals Score": 5.8,
    "Total Amino Acids Score": 7.1,
    "Nutrient Density Score": 6.5,
    "Protein Density": 8.1,
    "Soluble Fiber Content": 2.7,
    "Insoluble Fiber Content": 3.3,
    "Saturated Fat Quality Score": 7.4,
    "Trans Fat Content Score": 0.1,
    "Omega 3 Score": 8.2,
    "Omega 6 Score": 2.1,
    "Omega 3/6 Ratio": 3.9,
    "Monounsaturated Fat Content": 6.0,
    "Polyunsaturated Fat Content": 9.5,
    "Glycemic Index": 48,
    "Glycemic Load": 12,
    "Cholesterol Impact": 0.0
  },

  "prep_estimates": {
    "glycemic_index_estimate": 48,
    "glycemic_load_estimate": 12,
    "insulin_response_proxy": 35,
    "satiety_proxy": 80,
    "digestibility_modifier": 0.88,
    "missing_prep_context_defaulted": false
  },

  "created_at": "2026-06-25T18:28:00.000Z",
  "updated_at": "2026-06-25T19:05:00.000Z"
}
```

---

## 11. SQL DDL (v2)

> **Audit:** See [SQL-AUDIT.md](./SQL-AUDIT.md) — `record_id`, FK direction, SQLite dialect, rating bounds.

```sql
CREATE TABLE food_entries (
  id                      TEXT PRIMARY KEY,
  record_id               TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  name                    TEXT NOT NULL,

  plan_date               DATE NOT NULL,
  planned_at              TIMESTAMPTZ NOT NULL,
  logged_at               TIMESTAMPTZ NOT NULL,
  eaten_at                TIMESTAMPTZ,

  is_eaten                BOOLEAN NOT NULL DEFAULT false,
  is_pending              BOOLEAN NOT NULL DEFAULT false,
  is_generated            BOOLEAN NOT NULL DEFAULT false,

  enjoyment_rating        SMALLINT CHECK (enjoyment_rating IS NULL OR enjoyment_rating BETWEEN 0 AND 5),
  satiety_rating          SMALLINT CHECK (satiety_rating IS NULL OR satiety_rating BETWEEN 0 AND 5),
  notes                   TEXT NOT NULL DEFAULT '',

  meal_type               TEXT,
  recipe_id               TEXT,
  recipe_servings         NUMERIC,
  from_program            BOOLEAN NOT NULL DEFAULT false,
  from_recipe_viewer      BOOLEAN NOT NULL DEFAULT false,
  source                  TEXT NOT NULL DEFAULT 'manual',
  program_meal_item_id    TEXT,

  nutrients               JSON NOT NULL DEFAULT '{}',
  ingredients             JSON NOT NULL DEFAULT '[]',

  cooking_method          TEXT,
  cooking_appliance       TEXT,
  cooking_heat            TEXT,
  cooking_time_minutes    INT,

  microplastics_pct       NUMERIC,
  contaminant_pct         NUMERIC,
  estimate_confidence     NUMERIC,
  estimate_assumptions    JSON NOT NULL DEFAULT '[]',

  diet_compliance         JSON NOT NULL DEFAULT '{}',
  prep_estimates          JSON NOT NULL DEFAULT '{}',

  created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_food_entries_record_plan ON food_entries (record_id, plan_date);
CREATE INDEX idx_food_entries_record_logged ON food_entries (record_id, logged_at DESC);
CREATE INDEX idx_food_entries_eaten ON food_entries (record_id, plan_date)
  WHERE is_eaten = true AND is_pending = false;
```

**Link to program day:** FK on `program_items.food_entry_id` → `food_entries.id` only.

**Nutrient totals** — handle `Fat` / `Fats` alias; see [SQL-AUDIT.md](./SQL-AUDIT.md) §2.2 and §3.3.

**SQLite:** `TEXT` JSON columns, `json_extract`, `datetime('now')` — [SQL-AUDIT.md](./SQL-AUDIT.md) §3.

---

## 12. Lifecycle

```
1. User / coach adds food
   → INSERT with is_pending=true OR full manual row

2. n8n food_database pipeline
   → resolve ingredients → aggregate nutrients + diet_compliance
   → MERGE into row: nutrients, ingredients, diet_compliance, prep_estimates, cooking*

3. User marks eaten (tracker)
   → UPDATE is_eaten, eaten_at; recompute daily totals view

4. Program meal with recipe
   → INSERT from recipe nutrients; link program_meal_item_id

5. Pending → complete
   → is_pending=false; never overwrite user is_eaten / eaten_at / notes (n8n rule)
```

---

## 13. App parity checklist

| Feature | Required fields |
|---------|-----------------|
| Day list / totals | `plan_date`, `is_eaten`, `is_pending`, `nutrients` |
| Advanced food modal | `diet_compliance`, cooking, estimate %, `prep_estimates` |
| NuPlan badge | `name` only (+ user nuPlan config) |
| Compliance charts | boolean keys in `diet_compliance` |
| Glucose / GI charts | `Glycemic Index`, `Glycemic Load`, `Glucose Impact (*)` keys |
| Ingredient breakdown | `ingredients` array |
| AI pending state | `is_pending=true`, empty `nutrients` ok |

---

## 14. Next (audit order)

| # | Collection |
|---|------------|
| 08 | `sleepLog` — [08-sleep-log.md](./08-sleep-log.md) |
| 09 | `dietValues` — [09-diet-targets.md](./09-diet-targets.md) |
| 10 | `fasting` — [10-fasting.md](./10-fasting.md) |
| 11 | `basePlan*`, workout logs — [11-exercise-workouts.md](./11-exercise-workouts.md) |

---

*End of collection 07 (v2). Reference schemas: `NUTRIENT_SCHEMA.json`, `DIET_COMPLIANCE_SCHEMA.json`.*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `07-foodEntries`

- **SQL target:** `food_entries`
- **Repository:** `FoodEntriesRepository`
- **References:** 25 lines in 10 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM food_entries WHERE record_id = ? AND plan_date = ? ORDER BY planned_at
```

**Write:**
```sql
INSERT OR REPLACE INTO food_entries (...) — full row always
```

**Dart watch:** `foodRepo.watchForDate(recordId, planDate)`  
**Dart write:** `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial`  
**Cache (read):** L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write  
**Cache (write):** L2; optional pantry deduction async after insert

**Efficiency:** Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop.

#### `lib/custom_code/shared/sleep_correlation.dart`

#### Line 149 — `get`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.getById(id); foodRepo.sumNutrientsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write; prefer watch over repeated get() |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 22614 — `collection_ref`

```dart
final foodEntriesRef = userRef.collection('foodEntries');
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.getById(id); foodRepo.sumNutrientsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/coach_diet_log.dart`

#### Line 5185 — `stream`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 5198 — `stream`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 6147 — `set`

```dart
final foodEntriesRef = userRef.collection('foodEntries');
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 6520 — `set`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 6712 — `delete`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `FoodEntriesRepository.delete... (soft delete or DELETE FROM food_entries)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/coaching_dashboard_widget.dart`

#### Line 3315 — `update`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 3353 — `add`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 3394 — `delete`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `FoodEntriesRepository.delete... (soft delete or DELETE FROM food_entries)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/daily_journal_widget.dart`

#### Line 1730 — `collection_ref`

```dart
.collection('foodEntries');
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.getById(id); foodRepo.sumNutrientsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 1812 — `add`

```dart
.collection('foodEntries');
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/meal_planner_widget.dart`

#### Line 7082 — `add`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 7771 — `add`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 3257 — `stream`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 3271 — `stream`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 3805 — `set`

```dart
final foodEntriesRef = userRef.collection('foodEntries');
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 4001 — `set`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 4205 — `set`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 6852 — `update`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 6951 — `delete`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `FoodEntriesRepository.delete... (soft delete or DELETE FROM food_entries)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/program_display_board_widget.dart`

#### Line 1107 — `add`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/custom_code/widgets/recipe_viewer_widget.dart`

#### Line 995 — `add`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### `lib/pages/diet/diet_add_food/diet_add_food_widget.dart`

#### Line 599 — `set`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.upsert(FoodEntryRow.fullShape(...)) // never partial` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; optional pantry deduction async after insert |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

#### Line 635 — `get`

```dart
.collection('foodEntries')
```

| | |
|---|---|
| **Repository** | `FoodEntriesRepository` |
| **SQL tables** | `food_entries` |
| **Dart swap** | `foodRepo.getById(id); foodRepo.sumNutrientsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; L1 `nutrient_totals_{recordId}_{date}` bust on write; prefer watch over repeated get() |
| **Efficiency** | Replace date range Timestamp queries with plan_date index. Aggregate nutrients in SQL or single repo method not per-doc loop. |

<!-- END:CODE_AUDIT -->
