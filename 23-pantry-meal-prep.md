# SQL Migration Proposal — Collection 23: Pantry, shopping lists, meal prep

**Source:** `smart_pantry.dart`, Smart Pantry tool, nutrient tracker pantry deductions  
**Status:** Draft v1  
**Related:** [07-food-entries.md](./07-food-entries.md), [12-global-catalogs.md](./12-global-catalogs.md) (`Recipes`), [03-program-data.md](./03-program-data.md) (`next_meal_prep_at`)

---

## 0. Scope

Unifies three legacy patterns under `users/{uid}/`:

| Legacy | Problem | SQL |
|--------|---------|-----|
| `pantry/{itemId}` | flat inventory docs | `pantry_items` |
| `shoppingList/{itemId}` | auto low-stock list (one doc per line) | `shopping_list_items` where `list_kind=auto_low_stock` |
| `shopList/{listId}` | meal-prep list (header + `items[]` array) | `shopping_lists` + `shopping_list_items` |
| `mealPrepSessions/{sessionId}` | prep workflow + deductions | `meal_prep_sessions` |

**Merge rule:** one **`shopping_lists`** header table + normalized **`shopping_list_items`** rows. Drop duplicate `shopList` vs `shoppingList` collection names.

**Out of scope:** `MainProtocols`, global `Recipes` catalog (read-only ref).

---

## 1. `pantry_items`

```json
{
  "id": "pantry_oats_001",
  "record_id": "rec_abc123",
  "food_name": "Rolled oats",
  "container_size": 907,
  "current_amount": 420,
  "unit": "g",
  "container_size_grams": 907,
  "current_amount_grams": 420,
  "low_threshold_percent": 20,
  "is_custom": false,
  "last_meal_prep_deduction": {
    "session_id": "1730123456789",
    "amount_grams": 80,
    "deducted_at": "2026-06-25T18:30:00.000Z"
  },
  "updated_at": "2026-06-25T18:30:00.000Z"
}
```

| Column | Firestore | Notes |
|--------|-----------|-------|
| `id` | doc id | |
| `record_id` | — | FK → `records` |
| `food_name` | `foodName` | match key for recipes / shopping |
| `container_size` | `containerSize` | in `unit` |
| `current_amount` | `currentAmount` | in `unit` |
| `unit` | `unit` | g, oz, cup, … |
| `container_size_grams` | `containerSizeInGrams` | optional normalized |
| `current_amount_grams` | `currentAmountInGrams` | optional normalized |
| `low_threshold_percent` | `lowThresholdPercent` | default 20 |
| `is_custom` | `isCustom` | user-added vs catalog |
| `last_meal_prep_deduction` | `lastMealPrepDeduction` | JSON blob — audit only |
| `updated_at` | `lastUpdated` | |

```sql
CREATE TABLE pantry_items (
  id                       TEXT NOT NULL PRIMARY KEY,
  record_id                TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  food_name                TEXT NOT NULL,
  container_size           REAL NOT NULL DEFAULT 0,
  current_amount           REAL NOT NULL DEFAULT 0,
  unit                     TEXT NOT NULL DEFAULT 'g',
  container_size_grams     REAL,
  current_amount_grams     REAL,
  low_threshold_percent    REAL NOT NULL DEFAULT 20,
  is_custom                INTEGER NOT NULL DEFAULT 0,
  last_meal_prep_deduction TEXT,
  updated_at               TEXT NOT NULL
);
CREATE INDEX idx_pantry_record ON pantry_items (record_id);
CREATE INDEX idx_pantry_name ON pantry_items (record_id, food_name);
```

**Low stock:** `(current_amount / NULLIF(container_size,0)) * 100 <= low_threshold_percent` — feeds auto shopping list generation.

---

## 2. `shopping_lists`

Header for a shopping run. **`list_kind`** distinguishes auto vs meal-prep.

```json
{
  "id": "shopList_1730123456789",
  "record_id": "rec_abc123",
  "list_kind": "meal_prep",
  "meal_prep_session_id": "1730123456789",
  "plan_start_date": "2026-06-25",
  "plan_end_date": "2026-06-28",
  "is_active": true,
  "stats": {
    "total_items": 14,
    "purchased_items": 3,
    "items_from_pantry": 6,
    "items_needed_from_store": 8
  },
  "created_at": "2026-06-25T10:00:00.000Z",
  "updated_at": "2026-06-25T11:30:00.000Z"
}
```

**Auto low-stock list** — single active row per member (`list_kind=auto_low_stock`, `meal_prep_session_id` null). Regenerated when pantry changes.

| Column | Firestore `shopList` | Firestore `shoppingList` |
|--------|----------------------|--------------------------|
| `list_kind` | `meal_prep` when `mealPrepSessionId` set | `auto_low_stock` |
| `meal_prep_session_id` | `mealPrepSessionId` | — |
| `plan_start_date` / `plan_end_date` | `mealPlanDateRange` | — |
| `is_active` | `isActive` | implicit |
| `stats` | `stats` object | derive from items |

```sql
CREATE TABLE shopping_lists (
  id                    TEXT NOT NULL PRIMARY KEY,
  record_id             TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  list_kind             TEXT NOT NULL CHECK (list_kind IN ('auto_low_stock','meal_prep')),
  meal_prep_session_id  TEXT REFERENCES meal_prep_sessions(id) ON DELETE SET NULL,
  plan_start_date       TEXT,
  plan_end_date         TEXT,
  is_active             INTEGER NOT NULL DEFAULT 1,
  stats                 TEXT NOT NULL DEFAULT '{}',
  created_at            TEXT NOT NULL,
  updated_at            TEXT NOT NULL
);
CREATE INDEX idx_shopping_lists_record ON shopping_lists (record_id, list_kind, is_active);
```

---

## 3. `shopping_list_items`

Normalized lines — replaces embedded `shopList.items[]` and per-doc `shoppingList` entries.

```json
{
  "id": "item_1730123456790_42",
  "list_id": "shopList_1730123456789",
  "record_id": "rec_abc123",
  "food_name": "Chicken breast",
  "quantity": 500,
  "unit": "g",
  "quantity_grams": 500,
  "category": "Protein",
  "from_recipe_ids": ["recipe_meal_prep_1"],
  "pantry_item_id": null,
  "pantry_available_grams": 0,
  "needed_from_store_grams": 500,
  "is_purchased": false,
  "is_low_stock": true,
  "auto_updated": false,
  "added_at": "2026-06-25T10:00:00.000Z"
}
```

| Column | Legacy field | Notes |
|--------|--------------|-------|
| `food_name` | `foodName` / `name` | |
| `quantity` | `amountNeeded` / `quantity` | display amount |
| `quantity_grams` | `quantityInGrams` | consolidation math |
| `category` | `category` | aisle grouping |
| `from_recipe_ids` | `fromRecipes` | JSON array |
| `pantry_item_id` | `pantryItemId` | FK optional |
| `pantry_available_grams` | `pantryAvailable` | snapshot at list build |
| `needed_from_store_grams` | `neededFromStore` | |
| `is_purchased` | `isPurchased` | meal-prep lists |
| `is_low_stock` | `isLowStock` | auto lists |
| `auto_updated` | `autoUpdated` | pantry monitor refreshed line |

```sql
CREATE TABLE shopping_list_items (
  id                       TEXT NOT NULL PRIMARY KEY,
  list_id                  TEXT NOT NULL REFERENCES shopping_lists(id) ON DELETE CASCADE,
  record_id                TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  food_name                TEXT NOT NULL,
  quantity                 REAL NOT NULL DEFAULT 0,
  unit                     TEXT NOT NULL DEFAULT 'g',
  quantity_grams           REAL,
  category                 TEXT NOT NULL DEFAULT 'Other',
  from_recipe_ids          TEXT NOT NULL DEFAULT '[]',
  pantry_item_id           TEXT REFERENCES pantry_items(id) ON DELETE SET NULL,
  pantry_available_grams   REAL NOT NULL DEFAULT 0,
  needed_from_store_grams  REAL NOT NULL DEFAULT 0,
  is_purchased             INTEGER NOT NULL DEFAULT 0,
  is_low_stock             INTEGER NOT NULL DEFAULT 1,
  auto_updated             INTEGER NOT NULL DEFAULT 0,
  added_at                 TEXT NOT NULL
);
CREATE INDEX idx_sli_list ON shopping_list_items (list_id);
CREATE INDEX idx_sli_record ON shopping_list_items (record_id, food_name);
```

---

## 4. `meal_prep_sessions`

```json
{
  "id": "1730123456789",
  "record_id": "rec_abc123",
  "shopping_list_id": "shopList_1730123456789",
  "plan_start_date": "2026-06-25",
  "plan_end_date": "2026-06-28",
  "is_completed": true,
  "recipes": [
    {
      "recipe_id": "recipe_meal_prep_1",
      "recipe_name": "Chicken rice bowls",
      "total_servings": 4,
      "ingredients_deducted": true
    }
  ],
  "ingredients_deducted": [
    {
      "pantry_item_id": "pantry_chicken_001",
      "food_name": "Chicken breast",
      "amount_deducted_grams": 800,
      "amount_required_grams": 800,
      "unit": "g",
      "deducted_at": "2026-06-25T18:30:00.000Z",
      "partial": false,
      "missing": false
    },
    {
      "pantry_item_id": null,
      "food_name": "Sesame oil",
      "amount_deducted_grams": 0,
      "amount_required_grams": 15,
      "unit": "g",
      "deducted_at": "2026-06-25T18:30:00.000Z",
      "missing": true
    }
  ],
  "deduction_summary": {
    "deducted_count": 8,
    "partial_count": 1,
    "missing_count": 1,
    "warnings": ["Sesame oil not in pantry"]
  },
  "created_at": "2026-06-25T10:00:00.000Z",
  "completed_at": "2026-06-25T18:30:00.000Z"
}
```

**Bounded JSON arrays** (`recipes`, `ingredients_deducted`, `deduction_summary`) — session-scoped audit; not queried per-ingredient at scale.

| Column | Firestore | Notes |
|--------|-----------|-------|
| `shopping_list_id` | `shoppingListId` | bidirectional link |
| `recipes` | `recipes[]` | JSON — small N |
| `ingredients_deducted` | `ingredientsDeducted[]` | JSON — written on complete |
| `deduction_summary` | `deductionSummary` | JSON |
| `is_completed` | `isCompleted` | |
| `completed_at` | `completedAt` | |

```sql
CREATE TABLE meal_prep_sessions (
  id                    TEXT NOT NULL PRIMARY KEY,
  record_id             TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  shopping_list_id      TEXT REFERENCES shopping_lists(id) ON DELETE SET NULL,
  plan_start_date       TEXT NOT NULL,
  plan_end_date         TEXT NOT NULL,
  is_completed          INTEGER NOT NULL DEFAULT 0,
  recipes               TEXT NOT NULL DEFAULT '[]',
  ingredients_deducted  TEXT NOT NULL DEFAULT '[]',
  deduction_summary     TEXT NOT NULL DEFAULT '{}',
  created_at            TEXT NOT NULL,
  completed_at          TEXT
);
CREATE INDEX idx_mps_record ON meal_prep_sessions (record_id, is_completed);
```

---

## 5. Lifecycle

```
1. User adds pantry item → UPSERT pantry_items
2. Pantry monitor / low stock → rebuild auto_low_stock shopping_list + items
3. Meal prep wizard
   → INSERT meal_prep_sessions (is_completed=false)
   → INSERT shopping_lists (list_kind=meal_prep) + shopping_list_items from Recipes + pantry diff
   → LINK session.shopping_list_id
4. User shops → UPDATE shopping_list_items.is_purchased; refresh stats JSON
5. Complete meal prep → deduct pantry_items; write ingredients_deducted + deduction_summary;
   SET is_completed=true; optional link program_days.next_meal_prep_at ([03](./03-program-data.md))
6. Food logged (nutrient tracker) → optional pantry deduction by ingredient match (same food_name rules)
```

---

## 6. Firestore migration map

| Firestore path | SQL target |
|----------------|------------|
| `pantry/{id}` | `pantry_items` |
| `shoppingList/{id}` | `shopping_list_items` on active `auto_low_stock` list |
| `shopList/{id}` | `shopping_lists` + child `shopping_list_items` |
| `shopList/{id}.items[]` | explode → `shopping_list_items` |
| `mealPrepSessions/{id}` | `meal_prep_sessions` |
| `mealPlanDateRange` | `plan_start_date`, `plan_end_date` on list + session |

---

## 7. App mapping

| Feature | Today | SQL |
|---------|-------|-----|
| Smart Pantry tab | `pantry` stream | `pantry_items` |
| Shopping tab (low stock) | `shoppingList` | `shopping_lists` + items |
| Meal prep shopping | `shopList` doc + items array | same tables, `list_kind=meal_prep` |
| Complete prep | session update + pantry batch | transaction on session + pantry_items |
| V2 meal prep card | `program_days.next_meal_prep_at` | unchanged ([03](./03-program-data.md)) |

---

*End of collection 23.*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `23-pantry`

- **SQL target:** `pantry_items, shopping_lists, meal_prep_sessions`
- **Repository:** `PantryRepository`
- **References:** 35 lines in 3 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM pantry_items WHERE record_id = ?; SELECT * FROM shopping_list_items WHERE list_id = ?
```

**Write:**
```sql
INSERT OR REPLACE pantry_items ...; transaction for session + list + items
```

**Dart watch:** `pantryRepo.watchItems(recordId); pantryRepo.watchActiveShoppingList(recordId)`  
**Dart write:** `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)`  
**Cache (read):** L2 watch replaces pantry .get() on every tab switch  
**Cache (write):** L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator

**Efficiency:** Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction.

#### `lib/custom_code/widgets/meal_planner_widget.dart`

#### Line 7890 — `set`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 7911 — `get`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 7969 — `delete`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `PantryRepository.delete... (soft delete or DELETE FROM pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 3933 — `get`

```dart
_firestore.collection('users').doc(_userId).collection('pantry');
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### `lib/custom_code/widgets/smart_pantry.dart`

#### Line 2960 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3029 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3069 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3174 — `get`

```dart
.collection('shoppingList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3335 — `add`

```dart
.collection('shoppingList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3358 — `add`

```dart
.collection('shoppingList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3728 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3882 — `get`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3909 — `get`

```dart
.collection('mealPrepSessions')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 3962 — `update`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4011 — `get`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4085 — `get`

```dart
.collection('mealPrepSessions')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4135 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4230 — `update`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4294 — `update`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4337 — `update`

```dart
.collection('mealPrepSessions')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4516 — `set`

```dart
.collection('mealPrepSessions')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4534 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4690 — `set`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4727 — `update`

```dart
.collection('mealPrepSessions')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4769 — `stream`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.watchItems(recordId); pantryRepo.watchActiveShoppingList(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4796 — `get`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4825 — `get`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.getMealPrepSession(sessionId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch replaces pantry .get() on every tab switch; prefer watch over repeated get() |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 4952 — `update`

```dart
.collection('shopList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 7933 — `update`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 8023 — `add`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 8233 — `update`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 8420 — `delete`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `PantryRepository.delete... (soft delete or DELETE FROM pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 8479 — `set`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 9001 — `update`

```dart
.collection('pantry')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `pantryRepo.upsertItem(...); pantryRepo.generateMealPrepList(...); completeSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

#### Line 9076 — `delete`

```dart
.collection('shoppingList')
```

| | |
|---|---|
| **Repository** | `PantryRepository` |
| **SQL tables** | `pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions` |
| **Dart swap** | `PantryRepository.delete... (soft delete or DELETE FROM pantry_items, shopping_lists, shopping_list_items, meal_prep_sessions)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; low-stock list rebuild debounced 300ms via MemberCacheCoordinator |
| **Efficiency** | Unify shopList + shoppingList into shopping_lists + shopping_list_items. Batch pantry deduct in one transaction. |

<!-- END:CODE_AUDIT -->
