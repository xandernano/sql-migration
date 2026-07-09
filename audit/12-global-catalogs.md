# Code audit mirror — 12-global-catalogs.md

Canonical copy embedded in [12-global-catalogs.md](./12-global-catalogs.md).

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
