# SQL Migration Proposal — Collection 06: Task completions

**Status:** Reference — merged into [03-program-data.md](./03-program-data.md) `program_items`.

| Firestore | SQL |
|-----------|-----|
| `task_completions/{date}/tasks/{id}` | `program_items` completion columns |

---

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `03-task_completions`

- **SQL target:** `program_items`
- **Repository:** `ProgramDayRepository`
- **References:** 10 lines in 4 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM program_items WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
UPDATE program_items SET
  completed = ?, completed_at = ?, completion_issues = ?,
  completion_notes = ?, alignment_score = ?, updated_at = ?
WHERE id = ?
```

**Dart watch:** `programDayRepo.watchItems(recordId, planDate, category: optional)`  
**Dart write:** `programDayRepo.markItemCompleted(itemId, CompletionPayload(...))`  
**Cache (read):** L2  
**Cache (write):** L2; fire FriendsGroupSocialService after successful UPDATE (same hook)

**Efficiency:** DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match.

#### `lib/custom_code/widgets/coach_overview.dart`

#### Line 1376 — `get`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.getItemById(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 937 — `set`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.markItemCompleted(itemId, CompletionPayload(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; fire FriendsGroupSocialService after successful UPDATE (same hook) |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 971 — `get`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.getItemById(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 1027 — `delete`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `ProgramDayRepository.delete... (soft delete or DELETE FROM program_items)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; fire FriendsGroupSocialService after successful UPDATE (same hook) |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### `lib/custom_code/widgets/success_scorecard.dart`

#### Line 346 — `get`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.getItemById(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 358 — `set`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.markItemCompleted(itemId, CompletionPayload(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; fire FriendsGroupSocialService after successful UPDATE (same hook) |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 397 — `delete`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `ProgramDayRepository.delete... (soft delete or DELETE FROM program_items)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; fire FriendsGroupSocialService after successful UPDATE (same hook) |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 415 — `get`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.getItemById(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### `lib/tool_comps/super_tracker_tool/services/super_tracker_repository.dart`

#### Line 209 — `get`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.getItemById(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

#### Line 232 — `set`

```dart
.collection('task_completions')
```

| | |
|---|---|
| **Repository** | `ProgramDayRepository` |
| **SQL tables** | `program_items` |
| **Dart swap** | `programDayRepo.markItemCompleted(itemId, CompletionPayload(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; fire FriendsGroupSocialService after successful UPDATE (same hook) |
| **Efficiency** | DELETE nested task_completions/{date}/tasks/{id} path. Resolve scorecard task → program_items.id via goal_id/supplement_plan_id/activity match. |
| **Migration note** | Stop generateTaskId for persistence — use materialized program_items.id from day open. |

<!-- END:CODE_AUDIT -->
