# Code audit mirror — 07-food-entries.md

Canonical copy embedded in [07-food-entries.md](./07-food-entries.md).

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
