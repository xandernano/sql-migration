# Code audit mirror — 23-pantry-meal-prep.md

Canonical copy embedded in [23-pantry-meal-prep.md](./23-pantry-meal-prep.md).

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
