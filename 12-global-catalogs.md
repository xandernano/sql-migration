# SQL Migration Proposal — Collection 12: Global catalogs (Recipes + exercise DB)

**Source audit:** Codebase Audit 1 §5 (out of scope / top-level)  
**Status:** Draft v1 — full JSON  
**Related:** [07-food-entries.md](./07-food-entries.md) (`recipe_id`), [11-exercise-workouts.md](./11-exercise-workouts.md) (prescription `items[].exercise`)

---

## 0. Scope

**Read-mostly global reference data** — not user-scoped. Shipped with app bundle or synced to local SQLite once.

| Firestore (legacy) | SQL |
|--------------------|-----|
| `Recipes/{id}` | **`catalog_recipes`** |
| `exerciseDatabase/{id}` | **`catalog_exercises`** (`kind: strength`) |
| `exerciseDatabaseFlex/{id}` | same table (`kind: flex`) |
| `flexibilityDatabase/{id}` | same table (`kind: mobility`) — merge duplicate flex metadata |
| `meditation_audio_data/{id}` | **`catalog_meditation_tracks`** — detail [19](./19-mind-meditation.md) §5 |

**User-scoped (separate, same row shape):**

| Path | SQL |
|------|-----|
| `users/{uid}/recipes/{id}` | `user_recipes` — `scope: user` |
| `users/{uid}/coachRecipes/{id}` | `user_recipes` — `scope: coach` |
| `users/{uid}/favoriteRecipes/{id}` | `recipe_favorites` — id list only |

**Not in this doc:** `biomarkers`, `BMdes`, `orderLabs`, `appInfo`, `protocol_content` → doc 13.

---

## 1. Problems fixed

| Today | Fix |
|-------|-----|
| 3 exercise collections with overlapping purpose | 1 `catalog_exercises` + `kind` |
| PascalCase / mixed field names | snake_case + adapter |
| Full `Recipes` collection scan in UI | Indexed `name`, `enabled`; FTS optional |
| Nutrients/compliance diverge from food entries | Same key namespaces as [07](./07-food-entries.md) |
| Coach vs global recipe shapes differ | `scope` column, identical JSON body |

---

## 2. `catalog_recipes` (global `Recipes`)

### 2a. Full JSON — global recipe

```json
{
  "id": "recipe_overnight_oats",
  "scope": "global",
  "owner_record_id": null,
  "enabled": true,
  "name": "Overnight Oats",
  "prep_min": 10,
  "cook_min": 0,
  "default_servings": 2,
  "nutrients": {
    "Calories": 320,
    "Protein": 14,
    "Carbohydrates": 48,
    "Fat": 9,
    "Fiber": 6,
    "Sodium": 120
  },
  "diet_compliance": {
    "Vegan": true,
    "Gluten Free": true,
    "Dairy Free": true,
    "Nut Free": false,
    "Paleo": false,
    "AIP": false,
    "Coconut Free": true,
    "Refined Sugar Free": true
  },
  "flavor_profile": {
    "sweet": 0.7,
    "savory": 0.1,
    "bitter": 0.0,
    "umami": 0.1,
    "sour": 0.1,
    "spicy": 0.0
  },
  "phytochemicals": {
    "Beta-Glucans": 2.4,
    "Avenanthramides": 0.3
  },
  "ingredients": [
    { "amount": 0.5, "unit": "cup", "name": "rolled oats" },
    { "amount": 1, "unit": "cup", "name": "oat milk" },
    { "amount": 1, "unit": "tbsp", "name": "chia seeds" },
    { "amount": 0.5, "unit": "tsp", "name": "vanilla extract" }
  ],
  "instructions": [
    "Combine oats, milk, and chia in a jar.",
    "Stir, cover, and refrigerate overnight.",
    "Serve cold or warmed."
  ],
  "tools": ["jar", "spoon"],
  "tags": ["breakfast", "meal_prep", "high_fiber"],
  "image_url": null,
  "created_at": "2025-01-15T00:00:00.000Z",
  "updated_at": "2026-03-01T00:00:00.000Z"
}
```

### 2b. User recipe (same shape)

```json
{
  "id": "user_rec_001",
  "scope": "user",
  "owner_record_id": "rec_abc123",
  "enabled": true,
  "name": "My Post-Workout Shake",
  "prep_min": 5,
  "cook_min": 0,
  "default_servings": 1,
  "nutrients": { "Calories": 280, "Protein": 35, "Carbohydrates": 22, "Fat": 6 },
  "diet_compliance": { "Gluten Free": true, "Dairy Free": false },
  "flavor_profile": { "sweet": 0.8, "savory": 0.0 },
  "phytochemicals": {},
  "ingredients": [
    { "amount": 1, "unit": "scoop", "name": "whey protein" },
    { "amount": 1, "unit": "cup", "name": "almond milk" },
    { "amount": 0.5, "unit": "cup", "name": "frozen berries" }
  ],
  "instructions": ["Blend until smooth."],
  "tools": ["blender"],
  "tags": ["post_workout"],
  "image_url": null,
  "created_at": "2026-06-01T12:00:00.000Z",
  "updated_at": "2026-06-01T12:00:00.000Z"
}
```

### 2c. Favorites (pointer only)

```json
{
  "record_id": "rec_abc123",
  "recipe_id": "recipe_overnight_oats",
  "favorited_at": "2026-06-20T08:00:00.000Z"
}
```

### 2d. Links to other domains

| Consumer | Field |
|----------|-------|
| [07 foodEntries](./07-food-entries.md) | `recipe_id` → `catalog_recipes.id` |
| [03 program day](./03-program-data.md) meals | `recipe_id`, `recipe_servings` on meal item |
| Meal planner | `whereIn` on `id` batches (replace Firestore 10-chunk limit with SQL `IN`) |

**Servings math (app):** `nutrients[key] × (requested_servings / default_servings)` — unchanged from `Recipe.getNutritionForServings()`.

---

## 3. `catalog_exercises` (unified exercise DB)

One table for strength, flex, and mobility reference entries. Prescription items in [11](./11-exercise-workouts.md) reference `name` (or future `catalog_exercise_id`).

### 3a. Strength (`kind: strength`)

Legacy: `exerciseDatabase`

```json
{
  "id": "ex_bench_press",
  "kind": "strength",
  "enabled": true,
  "name": "Barbell Bench Press",
  "muscle_group": "chest",
  "equipment": "barbell",
  "media": {
    "video_url": "https://cdn.example.com/exercises/bench_press.mp4",
    "gif_path": null
  },
  "coaching": {
    "form": "Retract scapula, feet flat, controlled descent.",
    "tips": "Keep wrists stacked over elbows."
  },
  "search_tags": ["chest", "barbell", "compound", "push"],
  "legacy_doc_id": "Barbell Bench Press"
}
```

### 3b. Flex (`kind: flex`)

Legacy: `exerciseDatabaseFlex`

```json
{
  "id": "ex_hamstring_stretch",
  "kind": "flex",
  "enabled": true,
  "name": "Standing Hamstring Stretch",
  "muscle_group": "hamstrings",
  "zones": "posterior_chain",
  "stretch_type": "static",
  "equipment": "none",
  "media": {
    "video_url": null,
    "gif_path": "assets/gifs/hamstring_stretch.gif"
  },
  "coaching": {
    "form": "Hinge at hips, keep spine neutral.",
    "tips": "Do not bounce."
  },
  "search_tags": ["hamstrings", "flexibility", "static"],
  "legacy_doc_id": "Standing Hamstring Stretch"
}
```

### 3c. Mobility (`kind: mobility`)

Legacy: `flexibilityDatabase` — merged here to avoid a third flex collection.

```json
{
  "id": "ex_hip_flexor_opener",
  "kind": "mobility",
  "enabled": true,
  "name": "Half-Kneeling Hip Flexor Opener",
  "muscle_group": "hip_flexors",
  "zones": "hips",
  "stretch_type": "mobility",
  "equipment": "mat",
  "media": {
    "video_url": null,
    "gif_path": "assets/gifs/hip_flexor.gif"
  },
  "coaching": {
    "form": "Posterior pelvic tilt, squeeze glute on back leg.",
    "tips": "Hold 30–45 seconds per side."
  },
  "search_tags": ["hip_flexors", "mobility", "warmup"],
  "legacy_doc_id": "Half-Kneeling Hip Flexor Opener"
}
```

### 3d. Disabled / retired entry

```json
{
  "id": "ex_legacy_row",
  "kind": "strength",
  "enabled": false,
  "name": "Deprecated Row Variant",
  "muscle_group": "back",
  "equipment": "machine",
  "media": { "video_url": null, "gif_path": null },
  "coaching": { "form": "", "tips": "" },
  "search_tags": [],
  "legacy_doc_id": "Deprecated Row Variant"
}
```

`enabled: false` — hidden from pickers; historical workout logs still resolve by `name` / `legacy_doc_id`.

---

## 4. SQL DDL

```sql
-- Global + user/coach recipes (single table, scope column)
CREATE TABLE catalog_recipes (
  id                TEXT NOT NULL PRIMARY KEY,
  scope             TEXT NOT NULL DEFAULT 'global' CHECK (scope IN ('global','user','coach')),
  owner_record_id   TEXT REFERENCES records(id) ON DELETE CASCADE,
  enabled           INTEGER NOT NULL DEFAULT 1,
  name              TEXT NOT NULL,
  prep_min          INTEGER NOT NULL DEFAULT 0,
  cook_min          INTEGER NOT NULL DEFAULT 0,
  default_servings  INTEGER NOT NULL DEFAULT 1,
  nutrients         TEXT NOT NULL DEFAULT '{}',
  diet_compliance   TEXT NOT NULL DEFAULT '{}',
  flavor_profile    TEXT NOT NULL DEFAULT '{}',
  phytochemicals    TEXT NOT NULL DEFAULT '{}',
  ingredients       TEXT NOT NULL DEFAULT '[]',
  instructions      TEXT NOT NULL DEFAULT '[]',
  tools             TEXT NOT NULL DEFAULT '[]',
  tags              TEXT NOT NULL DEFAULT '[]',
  image_url         TEXT,
  created_at        TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at        TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (
    (scope = 'global' AND owner_record_id IS NULL)
    OR (scope IN ('user','coach') AND owner_record_id IS NOT NULL)
  )
);

CREATE INDEX idx_catalog_recipes_name ON catalog_recipes (name);
CREATE INDEX idx_catalog_recipes_scope ON catalog_recipes (scope, owner_record_id);
CREATE INDEX idx_catalog_recipes_enabled ON catalog_recipes (enabled) WHERE enabled = 1;

CREATE TABLE recipe_favorites (
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  recipe_id     TEXT NOT NULL REFERENCES catalog_recipes(id) ON DELETE CASCADE,
  favorited_at  TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, recipe_id)
);

-- Unified exercise catalog
CREATE TABLE catalog_exercises (
  id              TEXT NOT NULL PRIMARY KEY,
  kind            TEXT NOT NULL CHECK (kind IN ('strength','flex','mobility')),
  enabled         INTEGER NOT NULL DEFAULT 1,
  name            TEXT NOT NULL,
  muscle_group    TEXT,
  zones           TEXT,
  stretch_type    TEXT,
  equipment       TEXT,
  media           TEXT NOT NULL DEFAULT '{}',
  coaching        TEXT NOT NULL DEFAULT '{}',
  search_tags     TEXT NOT NULL DEFAULT '[]',
  legacy_doc_id   TEXT,
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE UNIQUE INDEX idx_catalog_exercises_name_kind ON catalog_exercises (name, kind);
CREATE INDEX idx_catalog_exercises_muscle ON catalog_exercises (muscle_group);
CREATE INDEX idx_catalog_exercises_kind ON catalog_exercises (kind) WHERE enabled = 1;
```

**Bundle strategy:** ship `catalog_recipes` + `catalog_exercises` as SQLite seed or JSON assets; `scope = global` rows read-only in app. User/coach recipes sync normally.

---

## 5. Query patterns

| Use case | SQL |
|----------|-----|
| Recipe browser (global) | `SELECT id, name, prep_min, cook_min, default_servings, diet_compliance FROM catalog_recipes WHERE scope = 'global' AND enabled = 1 ORDER BY name` |
| User + global merge | `WHERE scope = 'global' OR (scope = 'user' AND owner_record_id = ?)` |
| Meal plan batch load | `SELECT * FROM catalog_recipes WHERE id IN (...)` |
| Diet filter | `json_extract(diet_compliance, '$.Vegan') = 1` or app-side |
| Strength exercise picker | `SELECT * FROM catalog_exercises WHERE kind = 'strength' AND enabled = 1 ORDER BY name` |
| Analytics metadata | `SELECT coaching, media FROM catalog_exercises WHERE name = ? AND kind = ?` |
| Favorites | `JOIN recipe_favorites ON catalog_recipes.id` |

---

## 6. Legacy import

| Firestore | Target |
|-----------|--------|
| `Recipes/{id}` | `catalog_recipes`, `scope=global`, map camelCase → snake_case |
| `users/{uid}/recipes/{id}` | `scope=user`, `owner_record_id` |
| `users/{coach}/coachRecipes/{id}` | `scope=coach`, `owner_record_id=coach` |
| `favoriteRecipes/{id}` | `recipe_favorites` row |
| `exerciseDatabase/{docId}` | `kind=strength`, `legacy_doc_id=docId` |
| `exerciseDatabaseFlex/{docId}` | `kind=flex` |
| `flexibilityDatabase/{docId}` | `kind=mobility`, map `exerName` → `name` |

---

## 7. SQL audit

| Issue | Fix |
|-------|-----|
| 3 exercise collections | Unified `catalog_exercises.kind` |
| `get()` entire Recipes collection | Indexed queries + optional FTS |
| Nutrient key drift vs food entries | Shared schema / normalize on import |
| Coach recipe synthetic `coach_` id prefix | Real `id` in SQL; adapter adds prefix for legacy UI if needed |
| Doc id = exercise name | `legacy_doc_id` preserves lookup |

---

## 8. App adapter

| SQL | Firestore |
|-----|-----------|
| `catalog_recipes.*` | `Recipes` / `users/.../recipes` camelCase fields |
| `prep_min` | `prepTimeMinutes` |
| `diet_compliance` | `dietCompliance` |
| `catalog_exercises` | `ExerciseName` → `name`, etc. |

---

## 9. Next (audit order)

| # | Collection |
|---|------------|
| 13 | Biomarkers + estimation + prefs — [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md) |

---

*End of collection 12 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `12-Recipes`

- **SQL target:** `catalog_recipes (read cache)`
- **Repository:** `CatalogRepository + RecipeFavoritesRepository`
- **References:** 19 lines in 9 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM catalog_recipes WHERE id = ?; SELECT recipe_id FROM recipe_favorites WHERE record_id = ?
```

**Write:**
```sql
INSERT OR DELETE recipe_favorites ...
```

**Dart watch:** `catalogRepo.watchRecipe(recipeId); favoritesRepo.watchIds(recordId)`  
**Dart write:** `favoritesRepo.toggle(recordId, recipeId)`  
**Cache (read):** L3 catalog 24h TTL; L2 favorites  
**Cache (write):** CatalogSyncService.refreshIfStale()

**Efficiency:** Never stream entire Recipes collection — by-id or search index only.

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 22643 — `add`

```dart
.collection('Recipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `favoritesRepo.toggle(recordId, recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | CatalogSyncService.refreshIfStale() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 27144 — `get`

```dart
await FirebaseFirestore.instance.collection('Recipes').limit(300).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/coaching_dashboard_widget.dart`

#### Line 5752 — `get`

```dart
await FirebaseFirestore.instance.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/daily_journal_widget.dart`

#### Line 1296 — `get`

```dart
final querySnapshot = await _firestore.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/meal_planner_widget.dart`

#### Line 277 — `add`

```dart
await FirebaseFirestore.instance.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `favoritesRepo.toggle(recordId, recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | CatalogSyncService.refreshIfStale() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 843 — `get`

```dart
.collection('Recipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 8026 — `get`

```dart
.collection('Recipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 9175 — `get`

```dart
.collection('Recipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 7526 — `get`

```dart
final snapshot = await _firestore.collection('Recipes').limit(200).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/program_display_board_widget.dart`

#### Line 791 — `get`

```dart
final snapshot = await _firestore.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/recipe_viewer_widget.dart`

#### Line 460 — `get`

```dart
final globalSnapshot = await _firestore.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 516 — `get`

```dart
.collection('favoriteRecipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 529 — `stream`

```dart
.collection('favoriteRecipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.watchRecipe(recipeId); favoritesRepo.watchIds(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 610 — `set`

```dart
.collection('favoriteRecipes')
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `favoritesRepo.toggle(recordId, recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | CatalogSyncService.refreshIfStale() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/custom_code/widgets/smart_pantry.dart`

#### Line 3109 — `get`

```dart
final snapshot = await _firestore.collection('Recipes').get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 3711 — `get`

```dart
await _firestore.collection('Recipes').doc(recipeId).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 4151 — `get`

```dart
await _firestore.collection('Recipes').doc(recipeId).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### Line 4547 — `get`

```dart
await _firestore.collection('Recipes').doc(recipeId).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `catalogRepo.getRecipe(recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L3 catalog 24h TTL; L2 favorites; prefer watch over repeated get() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

#### `lib/pages/diet/diet_add_food/diet_add_food_widget.dart`

#### Line 696 — `add`

```dart
await _firestore.collection('Recipes').limit(200).get();
```

| | |
|---|---|
| **Repository** | `CatalogRepository + RecipeFavoritesRepository` |
| **SQL tables** | `catalog_recipes (L3), recipe_favorites` |
| **Dart swap** | `favoritesRepo.toggle(recordId, recipeId)` |
| **SQL** | See domain SQL block above |
| **Cache** | CatalogSyncService.refreshIfStale() |
| **Efficiency** | Never stream entire Recipes collection — by-id or search index only. |

<!-- END:CODE_AUDIT -->
