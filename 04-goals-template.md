# SQL Migration Proposal — Collection 04: Goals template

**Status:** Reference — daily state lives on [03-program-data.md](./03-program-data.md) `program_items`.

| Firestore | SQL |
|-----------|-----|
| `users/{uid}/goals/{goalId}` | `goals` template table |
| `dailyCompletionStatus`, `dailyCompletion` maps | `program_items` where `category = 'goal'` |

See [03-program-data.md §8](./03-program-data.md).

---

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `03-goals`

- **SQL target:** `goals, program_items`
- **Repository:** `GoalsRepository + ProgramDayRepository`
- **References:** 87 lines in 14 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM goals WHERE record_id = ? AND archived = 0; SELECT * FROM program_items WHERE category = 'goal' AND ...
```

**Write:**
```sql
INSERT OR REPLACE INTO goals ...; UPDATE program_items SET progress_value = ?, completed = ? WHERE id = ?
```

**Dart watch:** `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')`  
**Dart write:** `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)`  
**Cache (read):** L2 for templates + day items  
**Cache (write):** Never write dailyCompletionStatus map on goal doc — SQL only program_items

**Efficiency:** Habit tracker: one watch on today's goal items instead of streaming full goals collection.

#### `lib/backend/backend.dart`

#### Line 637 — `stream`

```dart
/// Functions to query PlanGoalsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 638 — `stream`

```dart
Future<int> queryPlanGoalsRecordCount({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 644 — `stream`

```dart
PlanGoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 649 — `stream`

```dart
Stream<List<PlanGoalsRecord>> queryPlanGoalsRecord({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 656 — `stream`

```dart
PlanGoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 657 — `stream`

```dart
PlanGoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 663 — `reference`

```dart
Future<List<PlanGoalsRecord>> queryPlanGoalsRecordOnce({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 670 — `collection_ref`

```dart
PlanGoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 671 — `reference`

```dart
PlanGoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 676 — `reference`

```dart
Future<FFFirestorePage<PlanGoalsRecord>> queryPlanGoalsRecordPage({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 682 — `reference`

```dart
required PagingController<DocumentSnapshot?, PlanGoalsRecord> controller,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 686 — `collection_ref`

```dart
PlanGoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 687 — `reference`

```dart
PlanGoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 699 — `reference`

```dart
(page.dataStream)?.listen((List<PlanGoalsRecord> data) {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11613 — `stream`

```dart
/// Functions to query GoalsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11614 — `stream`

```dart
Future<int> queryGoalsRecordCount({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11620 — `stream`

```dart
GoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11625 — `stream`

```dart
Stream<List<GoalsRecord>> queryGoalsRecord({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11632 — `stream`

```dart
GoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11633 — `stream`

```dart
GoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11639 — `reference`

```dart
Future<List<GoalsRecord>> queryGoalsRecordOnce({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11646 — `collection_ref`

```dart
GoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11647 — `reference`

```dart
GoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11652 — `reference`

```dart
Future<FFFirestorePage<GoalsRecord>> queryGoalsRecordPage({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11658 — `reference`

```dart
required PagingController<DocumentSnapshot?, GoalsRecord> controller,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11662 — `collection_ref`

```dart
GoalsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11663 — `reference`

```dart
GoalsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11675 — `reference`

```dart
(page.dataStream)?.listen((List<GoalsRecord> data) {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/backend/schema/goals_record.dart`

#### Line 10 — `reference`

```dart
class GoalsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11 — `reference`

```dart
GoalsRecord._(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 31 — `stream`

```dart
? parent.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 35 — `stream`

```dart
parent.collection('goals').doc(id);
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 37 — `stream`

```dart
static Stream<GoalsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 38 — `stream`

```dart
ref.snapshots().map((s) => GoalsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 40 — `stream`

```dart
static Future<GoalsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 41 — `stream`

```dart
ref.get().then((s) => GoalsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 43 — `stream`

```dart
static GoalsRecord fromSnapshot(DocumentSnapshot snapshot) => GoalsRecord._(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 48 — `stream`

```dart
static GoalsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 52 — `get`

```dart
GoalsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 56 — `reference`

```dart
'GoalsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 63 — `reference`

```dart
other is GoalsRecord &&
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 67 — `schema_helper`

```dart
Map<String, dynamic> createGoalsRecordData({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `Schema glue only — wire `GoalsRepository + ProgramDayRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 79 — `reference`

```dart
class GoalsRecordDocumentEquality implements Equality<GoalsRecord> {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 80 — `reference`

```dart
const GoalsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 83 — `reference`

```dart
bool equals(GoalsRecord? e1, GoalsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 88 — `reference`

```dart
int hash(GoalsRecord? e) => const ListEquality().hash([e?.goalName]);
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 91 — `reference`

```dart
bool isValidKey(Object? o) => o is GoalsRecord;
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/backend/schema/plan_goals_record.dart`

#### Line 10 — `reference`

```dart
class PlanGoalsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 11 — `reference`

```dart
PlanGoalsRecord._(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 85 — `stream`

```dart
static Stream<PlanGoalsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 86 — `stream`

```dart
ref.snapshots().map((s) => PlanGoalsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 88 — `stream`

```dart
static Future<PlanGoalsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 89 — `stream`

```dart
ref.get().then((s) => PlanGoalsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 91 — `stream`

```dart
static PlanGoalsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 92 — `stream`

```dart
PlanGoalsRecord._(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 97 — `stream`

```dart
static PlanGoalsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 101 — `reference`

```dart
PlanGoalsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 105 — `reference`

```dart
'PlanGoalsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 112 — `reference`

```dart
other is PlanGoalsRecord &&
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 116 — `schema_helper`

```dart
Map<String, dynamic> createPlanGoalsRecordData({
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `Schema glue only — wire `GoalsRepository + ProgramDayRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 144 — `reference`

```dart
class PlanGoalsRecordDocumentEquality implements Equality<PlanGoalsRecord> {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 145 — `reference`

```dart
const PlanGoalsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 148 — `reference`

```dart
bool equals(PlanGoalsRecord? e1, PlanGoalsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 161 — `reference`

```dart
int hash(PlanGoalsRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 174 — `reference`

```dart
bool isValidKey(Object? o) => o is PlanGoalsRecord;
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 1108 — `stream`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 1126 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/coach_overview.dart`

#### Line 1305 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/coach_romann_daily_plan_embed.dart`

#### Line 151 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/coaching_dashboard_widget.dart`

#### Line 2729 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 2833 — `add`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 2889 — `update`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 2916 — `update`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/enhanced_goal_tracker.dart`

#### Line 245 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 283 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 349 — `add`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 382 — `update`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 424 — `delete`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `GoalsRepository + ProgramDayRepository.delete... (soft delete or DELETE FROM goals (template), program_items (daily))` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 1839 — `stream`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 4448 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/program_display_board_widget.dart`

#### Line 844 — `add`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/success_scorecard.dart`

#### Line 520 — `add`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.upsertTemplate(...); progress via programDayRepo.updateItemProgress(itemId, value)` |
| **SQL** | See domain SQL block above |
| **Cache** | Never write dailyCompletionStatus map on goal doc — SQL only program_items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/custom_code/widgets/v2_daily.dart`

#### Line 3076 — `stream`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 4929 — `stream`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.watchActiveTemplates(recordId); programDayRepo.watchItems(..., category: 'goal')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### Line 6980 — `get`

```dart
.collection('goals')
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/in_dev/in_dev_logic/overview_goal_tracker/overview_goal_tracker_widget.dart`

#### Line 50 — `reference`

```dart
_model.count = await queryGoalsRecordCount(
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

#### `lib/tool_comps/super_tracker_tool/services/super_tracker_repository.dart`

#### Line 173 — `get`

```dart
.collection('goals');
```

| | |
|---|---|
| **Repository** | `GoalsRepository + ProgramDayRepository` |
| **SQL tables** | `goals (template), program_items (daily)` |
| **Dart swap** | `goalsRepo.getTemplate(goalId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 for templates + day items; prefer watch over repeated get() |
| **Efficiency** | Habit tracker: one watch on today's goal items instead of streaming full goals collection. |

<!-- END:CODE_AUDIT -->
