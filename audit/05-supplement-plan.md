# Code audit mirror — 05-supplement-plan.md

Canonical copy embedded in [05-supplement-plan.md](./05-supplement-plan.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `03-supplementPlan`

- **SQL target:** `supplement_plan, program_items`
- **Repository:** `SupplementPlanRepository + ProgramDayRepository`
- **References:** 11 lines in 7 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM supplement_plan WHERE record_id = ?; SELECT * FROM program_items WHERE category = 'supplement' ...
```

**Write:**
```sql
UPDATE program_items SET logged = ?, completed = ?, log_source = ? WHERE id = ?
```

**Dart watch:** `supplementPlanRepo.watchActive(recordId); programDayRepo.watchItems(..., category: 'supplement')`  
**Dart write:** `programDayRepo.logSupplement(itemId, logged, logSource)`  
**Cache (read):** L2  
**Cache (write):** Scorecard auto-log sets log_source='scorecard' in same UPDATE

**Efficiency:** Same split as goals — template vs daily row.

#### `lib/custom_code/widgets/coach_overview.dart`

#### Line 1248 — `get`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `supplementPlanRepo.get(planId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/coach_romann_daily_plan_embed.dart`

#### Line 196 — `get`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `supplementPlanRepo.get(planId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 4369 — `get`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `supplementPlanRepo.get(planId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/program_display_board_widget.dart`

#### Line 867 — `add`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `programDayRepo.logSupplement(itemId, logged, logSource)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/success_scorecard.dart`

#### Line 611 — `add`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `programDayRepo.logSupplement(itemId, logged, logSource)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/supplement_plan_widget.dart`

#### Line 338 — `get`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `supplementPlanRepo.get(planId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Same split as goals — template vs daily row. |

#### Line 712 — `update`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `programDayRepo.logSupplement(itemId, logged, logSource)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### Line 826 — `add`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `programDayRepo.logSupplement(itemId, logged, logSource)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### Line 919 — `delete`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `SupplementPlanRepository + ProgramDayRepository.delete... (soft delete or DELETE FROM supplement_plan, program_items)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### Line 2627 — `set`

```dart
.collection('supplementPlan');
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `programDayRepo.logSupplement(itemId, logged, logSource)` |
| **SQL** | See domain SQL block above |
| **Cache** | Scorecard auto-log sets log_source='scorecard' in same UPDATE |
| **Efficiency** | Same split as goals — template vs daily row. |

#### `lib/custom_code/widgets/v2_daily.dart`

#### Line 7052 — `get`

```dart
.collection('supplementPlan')
```

| | |
|---|---|
| **Repository** | `SupplementPlanRepository + ProgramDayRepository` |
| **SQL tables** | `supplement_plan, program_items` |
| **Dart swap** | `supplementPlanRepo.get(planId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Same split as goals — template vs daily row. |
