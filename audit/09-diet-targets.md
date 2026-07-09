# Code audit mirror — 09-diet-targets.md

Canonical copy embedded in [09-diet-targets.md](./09-diet-targets.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `09-dietValues`

- **SQL target:** `nutrient_baselines, nutrient_goal_prefs`
- **Repository:** `DietTargetsRepository`
- **References:** 498 lines in 6 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM nutrient_baselines WHERE record_id = ?; SELECT * FROM nutrient_goal_prefs WHERE record_id = ?
```

**Write:**
```sql
INSERT OR REPLACE INTO nutrient_baselines ...
```

**Dart watch:** `dietTargetsRepo.watchPrefs(recordId)`  
**Dart write:** `dietTargetsRepo.upsertBaselines(...); upsertGoalPrefs(...)`  
**Cache (read):** L2 + L1 session for tracker screen (targets change rarely)  
**Cache (write):** L2; bust L1 nutrient totals

**Efficiency:** dietValues/1 single doc → fixed rows per record_id — no subcollection scan.

#### `lib/backend/backend.dart`

#### Line 10157 — `stream`

```dart
/// Functions to query DietValuesRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10158 — `stream`

```dart
Future<int> queryDietValuesRecordCount({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10164 — `stream`

```dart
DietValuesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10169 — `stream`

```dart
Stream<List<DietValuesRecord>> queryDietValuesRecord({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10176 — `stream`

```dart
DietValuesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10177 — `stream`

```dart
DietValuesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10183 — `reference`

```dart
Future<List<DietValuesRecord>> queryDietValuesRecordOnce({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10190 — `collection_ref`

```dart
DietValuesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10191 — `reference`

```dart
DietValuesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10196 — `reference`

```dart
Future<FFFirestorePage<DietValuesRecord>> queryDietValuesRecordPage({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10202 — `reference`

```dart
required PagingController<DocumentSnapshot?, DietValuesRecord> controller,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10206 — `collection_ref`

```dart
DietValuesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10207 — `reference`

```dart
DietValuesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 10219 — `reference`

```dart
(page.dataStream)?.listen((List<DietValuesRecord> data) {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### `lib/backend/schema/diet_values_record.dart`

#### Line 10 — `reference`

```dart
class DietValuesRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 11 — `reference`

```dart
DietValuesRecord._(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2792 — `stream`

```dart
static Stream<DietValuesRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2793 — `stream`

```dart
ref.snapshots().map((s) => DietValuesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2795 — `stream`

```dart
static Future<DietValuesRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2796 — `stream`

```dart
ref.get().then((s) => DietValuesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2798 — `stream`

```dart
static DietValuesRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2799 — `stream`

```dart
DietValuesRecord._(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2804 — `stream`

```dart
static DietValuesRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2808 — `reference`

```dart
DietValuesRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2812 — `reference`

```dart
'DietValuesRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2819 — `reference`

```dart
other is DietValuesRecord &&
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 2823 — `schema_helper`

```dart
Map<String, dynamic> createDietValuesRecordData({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 3723 — `reference`

```dart
class DietValuesRecordDocumentEquality implements Equality<DietValuesRecord> {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 3724 — `reference`

```dart
const DietValuesRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 3727 — `reference`

```dart
bool equals(DietValuesRecord? e1, DietValuesRecord? e2) {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 4184 — `reference`

```dart
int hash(DietValuesRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 4632 — `reference`

```dart
bool isValidKey(Object? o) => o is DietValuesRecord;
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### `lib/custom_code/widgets/meal_planner_widget.dart`

#### Line 4374 — `get`

```dart
.collection('dietValues')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely); prefer watch over repeated get() |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 4408 — `set`

```dart
.collection('dietValues')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.upsertBaselines(...); upsertGoalPrefs(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; bust L1 nutrient totals |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 3572 — `get`

```dart
.collection('dietValues')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely); prefer watch over repeated get() |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 9656 — `collection_ref`

```dart
.collection('dietValues')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### `lib/pages/coach_only/coaching_dashboard/coach_diet_tracker/coach_diet_tracker_widget.dart`

#### Line 471 — `stream`

```dart
List<DietValuesRecord>>(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 472 — `stream`

```dart
stream: queryDietValuesRecord(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 497 — `reference`

```dart
List<DietValuesRecord>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 498 — `reference`

```dart
coachDietLogDietValuesRecordList =
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 505 — `reference`

```dart
final coachDietLogDietValuesRecord =
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 506 — `reference`

```dart
coachDietLogDietValuesRecordList
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 508 — `reference`

```dart
? coachDietLogDietValuesRecordList
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 541 — `reference`

```dart
coachDietLogDietValuesRecord!
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 544 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 547 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 550 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 554 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 557 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 560 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 563 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 566 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 569 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 572 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 575 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 578 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 581 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 584 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 587 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 590 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 593 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 596 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 599 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 602 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 605 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 608 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 611 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 614 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 617 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 620 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 623 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 626 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 629 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 632 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 635 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 638 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 641 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 644 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 647 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 650 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 653 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 656 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 659 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 662 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 665 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 668 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 671 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 674 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 677 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 680 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 683 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 686 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 689 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 692 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 695 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 698 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 701 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 704 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 707 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 710 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 713 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 716 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 719 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 722 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 725 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 728 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 731 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 734 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 737 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 740 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 743 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 746 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 749 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 752 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 755 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 758 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 761 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 764 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 767 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 770 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 773 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 776 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 779 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 782 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 785 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 788 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 791 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 794 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 797 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 800 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 803 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 806 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 809 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 812 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 815 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 818 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 821 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 824 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 827 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 830 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 833 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 836 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 839 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 842 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 845 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 848 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 851 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 854 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 857 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 860 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 863 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 866 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 869 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 872 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 875 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 878 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 881 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 884 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 887 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 890 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 893 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 896 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 899 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 902 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 905 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 908 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 911 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 914 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 917 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 920 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 923 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 926 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 929 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 932 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 935 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 938 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 941 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 944 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 947 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 950 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 953 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 956 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 959 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 962 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 965 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 968 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 971 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 974 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 977 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 980 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 983 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 986 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 989 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 992 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 995 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 998 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1001 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1004 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1007 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1010 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1013 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1016 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1019 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1022 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1025 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1028 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1031 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1034 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1037 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1040 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1043 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1046 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1049 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1052 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1055 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1058 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1061 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1064 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1067 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1070 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1073 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1076 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1079 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1082 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1085 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1088 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1091 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1094 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1097 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1100 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1103 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1106 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1109 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1112 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1115 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1118 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1121 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1124 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1127 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1130 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1133 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1136 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1139 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1142 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1145 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1148 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1151 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1154 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1157 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1160 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1163 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1166 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1169 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1172 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1175 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1178 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1181 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1184 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1187 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1190 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1193 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1196 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1199 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1202 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1205 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1208 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1211 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1214 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1217 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1220 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1223 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1226 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1229 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1232 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1235 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1238 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1241 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1244 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1247 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1250 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1253 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1256 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1259 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1262 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1265 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1268 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1271 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1274 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1277 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1280 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1283 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1286 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1289 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1292 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1295 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1298 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1301 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1304 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1307 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1310 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1313 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1316 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1319 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1322 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1325 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1328 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1331 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1334 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1337 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1340 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1343 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1346 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1349 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1352 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1355 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1358 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1361 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1364 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1367 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1370 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1373 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1376 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1379 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1382 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1385 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1388 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1391 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1394 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1397 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1400 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1403 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1406 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1409 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1412 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1415 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1418 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1421 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1424 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1427 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1430 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1433 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1436 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1439 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1442 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1445 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1448 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1451 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1454 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1457 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1460 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1463 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1466 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1469 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1472 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1475 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1478 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1481 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1484 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1487 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1490 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1493 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1496 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1499 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1502 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1505 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1508 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1511 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1514 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1517 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1520 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1523 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1526 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1529 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1532 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1535 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1538 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1541 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1544 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1547 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1550 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1553 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1556 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1559 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1562 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1565 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1568 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1571 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1574 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1577 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1580 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1583 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1586 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1589 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1592 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1595 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1598 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1601 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1604 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1607 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1610 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1613 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1616 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1619 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1622 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1625 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1628 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1631 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1634 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1637 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1640 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1643 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1646 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1649 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1652 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1655 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1658 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1661 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1664 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1667 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1670 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1673 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1676 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1679 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1682 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1685 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1688 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1691 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1694 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1697 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1700 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1703 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1706 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1709 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1712 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1715 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1718 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1721 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1724 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1727 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1730 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1733 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1736 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1739 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1742 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1745 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1748 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1751 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1754 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1757 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1760 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1763 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1766 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1769 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1772 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1775 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1778 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1781 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1784 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1787 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1790 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1793 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1796 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1799 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1802 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1805 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1808 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1811 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1814 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1817 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1820 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1823 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1826 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1829 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1832 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1835 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1838 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1841 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1844 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1847 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1850 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1853 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1856 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1859 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1862 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1865 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1868 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1871 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1874 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1877 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1880 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 1883 — `reference`

```dart
coachDietLogDietValuesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### `lib/pages/diet/diet_track_main/diet_track_main_widget.dart`

#### Line 123 — `stream`

```dart
child: StreamBuilder<List<DietValuesRecord>>(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 124 — `stream`

```dart
stream: queryDietValuesRecord(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.watchPrefs(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 145 — `reference`

```dart
List<DietValuesRecord>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 146 — `reference`

```dart
baseDietValuesRecordList =
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 152 — `reference`

```dart
final baseDietValuesRecord =
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 153 — `reference`

```dart
baseDietValuesRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

#### Line 154 — `reference`

```dart
? baseDietValuesRecordList.first
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_baselines, nutrient_goal_prefs` |
| **Dart swap** | `dietTargetsRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session for tracker screen (targets change rarely) |
| **Efficiency** | dietValues/1 single doc → fixed rows per record_id — no subcollection scan. |

### Collection `09-dietExerciseUpdates`

- **SQL target:** `nutrient_day_adjustments`
- **Repository:** `DietTargetsRepository`
- **References:** 48 lines in 9 files

#### Domain SQL

**Read:**
```sql
SELECT deltas FROM nutrient_day_adjustments WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT INTO nutrient_day_adjustments (id, record_id, plan_date, source, deltas, logged_at) VALUES ...
```

**Dart watch:** `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)`  
**Dart write:** `dietTargetsRepo.addAdjustment(recordId, planDate, deltas, source: 'fromExercise')`  
**Cache (read):** L2 or L1 keyed by date inside nutrient tracker  
**Cache (write):** L2

**Efficiency:** Replace full collection get() with date-filtered query. Sum deltas in repo not client loop.

#### `lib/backend/backend.dart`

#### Line 11287 — `stream`

```dart
/// Functions to query DietExerciseUpdatesRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11288 — `stream`

```dart
Future<int> queryDietExerciseUpdatesRecordCount({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11294 — `stream`

```dart
DietExerciseUpdatesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11299 — `stream`

```dart
Stream<List<DietExerciseUpdatesRecord>> queryDietExerciseUpdatesRecord({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11306 — `stream`

```dart
DietExerciseUpdatesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11307 — `stream`

```dart
DietExerciseUpdatesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11313 — `reference`

```dart
Future<List<DietExerciseUpdatesRecord>> queryDietExerciseUpdatesRecordOnce({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11320 — `collection_ref`

```dart
DietExerciseUpdatesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11321 — `reference`

```dart
DietExerciseUpdatesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11326 — `reference`

```dart
Future<FFFirestorePage<DietExerciseUpdatesRecord>>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11327 — `reference`

```dart
queryDietExerciseUpdatesRecordPage({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11333 — `reference`

```dart
required PagingController<DocumentSnapshot?, DietExerciseUpdatesRecord>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11338 — `collection_ref`

```dart
DietExerciseUpdatesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11339 — `reference`

```dart
DietExerciseUpdatesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11351 — `reference`

```dart
?.listen((List<DietExerciseUpdatesRecord> data) {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/backend/schema/diet_exercise_updates_record.dart`

#### Line 10 — `reference`

```dart
class DietExerciseUpdatesRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 11 — `reference`

```dart
DietExerciseUpdatesRecord._(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 61 — `stream`

```dart
? parent.collection('dietExerciseUpdates')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 65 — `stream`

```dart
parent.collection('dietExerciseUpdates').doc(id);
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 67 — `stream`

```dart
static Stream<DietExerciseUpdatesRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 68 — `stream`

```dart
ref.snapshots().map((s) => DietExerciseUpdatesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 70 — `stream`

```dart
static Future<DietExerciseUpdatesRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 72 — `stream`

```dart
ref.get().then((s) => DietExerciseUpdatesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 74 — `stream`

```dart
static DietExerciseUpdatesRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 75 — `stream`

```dart
DietExerciseUpdatesRecord._(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.watchAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 80 — `get`

```dart
static DietExerciseUpdatesRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker; prefer watch over repeated get() |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 84 — `reference`

```dart
DietExerciseUpdatesRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 88 — `reference`

```dart
'DietExerciseUpdatesRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 95 — `reference`

```dart
other is DietExerciseUpdatesRecord &&
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 99 — `schema_helper`

```dart
Map<String, dynamic> createDietExerciseUpdatesRecordData({
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 121 — `reference`

```dart
class DietExerciseUpdatesRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 122 — `reference`

```dart
implements Equality<DietExerciseUpdatesRecord> {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 123 — `reference`

```dart
const DietExerciseUpdatesRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 126 — `reference`

```dart
bool equals(DietExerciseUpdatesRecord? e1, DietExerciseUpdatesRecord? e2) {
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 136 — `reference`

```dart
int hash(DietExerciseUpdatesRecord? e) => const ListEquality().hash(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 140 — `reference`

```dart
bool isValidKey(Object? o) => o is DietExerciseUpdatesRecord;
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/custom_code/widgets/coach_diet_log.dart`

#### Line 5864 — `get`

```dart
final dietExerciseUpdatesRef = userRef.collection('dietExerciseUpdates');
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker; prefer watch over repeated get() |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 3470 — `get`

```dart
.collection('dietExerciseUpdates')
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker; prefer watch over repeated get() |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/pages/fitness/workout_c_v/cardio2_track/cardio2_track_widget.dart`

#### Line 1870 — `reference`

```dart
await DietExerciseUpdatesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 1874 — `schema_helper`

```dart
createDietExerciseUpdatesRecordData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/pages/fitness/workout_c_v/cardio5_track/cardio5_track_widget.dart`

#### Line 4263 — `reference`

```dart
await DietExerciseUpdatesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 4267 — `schema_helper`

```dart
createDietExerciseUpdatesRecordData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/pages/fitness/workout_f_l/flexibility_track_desktop/flexibility_track_desktop_widget.dart`

#### Line 6558 — `reference`

```dart
await DietExerciseUpdatesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 6562 — `schema_helper`

```dart
createDietExerciseUpdatesRecordData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/pages/fitness/workout_f_l/flexibility_track_mobile2/flexibility_track_mobile2_widget.dart`

#### Line 6259 — `reference`

```dart
await DietExerciseUpdatesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 6263 — `schema_helper`

```dart
createDietExerciseUpdatesRecordData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### `lib/pages/fitness/workout_s_t/workout_track_s_t_mobile/workout_track_s_t_mobile_widget.dart`

#### Line 2204 — `reference`

```dart
await DietExerciseUpdatesRecord
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `dietTargetsRepo.sumAdjustmentsForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |

#### Line 2208 — `schema_helper`

```dart
createDietExerciseUpdatesRecordData(
```

| | |
|---|---|
| **Repository** | `DietTargetsRepository` |
| **SQL tables** | `nutrient_day_adjustments` |
| **Dart swap** | `Schema glue only — wire `DietTargetsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 or L1 keyed by date inside nutrient tracker |
| **Efficiency** | Replace full collection get() with date-filtered query. Sum deltas in repo not client loop. |
