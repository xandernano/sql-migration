# Code audit mirror — 02-intake-quiz-records-screening.md

Canonical copy embedded in [02-intake-quiz-records-screening.md](./02-intake-quiz-records-screening.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `02-intake`

- **SQL target:** `records.screening`
- **Repository:** `IntakeRepository`
- **References:** 140 lines in 22 files

#### Domain SQL

**Read:**
```sql
SELECT screening_json FROM records WHERE id = ?; SELECT payload FROM intake_submissions WHERE record_id = ? ORDER BY created_at DESC LIMIT 1
```

**Write:**
```sql
UPDATE records SET screening_json = ?, intake_completed_at = ?; INSERT INTO intake_submissions ...
```

**Dart watch:** `N/A — one-shot after quiz`  
**Dart write:** `intakeRepo.completeIntake(recordId, screening, archiveJson)`  
**Cache (read):** L1 for quiz progress only during flow  
**Cache (write):** L0 write-through; bust L1 intake draft

**Efficiency:** Distill to records on complete — never store 200+ quiz keys in SQL.

#### `lib/backend/backend.dart`

#### Line 49 — `reference`

```dart
import 'schema/initial_quiz_biomarker_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 50 — `reference`

```dart
import 'schema/initial_quiz_plan_create_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
import 'schema/quiz_response_general_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 116 — `reference`

```dart
import 'schema/quiz_response_calendar_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 247 — `reference`

```dart
export 'schema/initial_quiz_biomarker_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 248 — `reference`

```dart
export 'schema/initial_quiz_plan_create_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 314 — `reference`

```dart
export 'schema/quiz_response_general_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 315 — `reference`

```dart
export 'schema/quiz_response_calendar_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3899 — `stream`

```dart
/// Functions to query InitialQuizBiomarkerRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3900 — `stream`

```dart
Future<int> queryInitialQuizBiomarkerRecordCount({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3906 — `stream`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3911 — `stream`

```dart
Stream<List<InitialQuizBiomarkerRecord>> queryInitialQuizBiomarkerRecord({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3918 — `stream`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3919 — `stream`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3925 — `reference`

```dart
Future<List<InitialQuizBiomarkerRecord>> queryInitialQuizBiomarkerRecordOnce({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3932 — `collection_ref`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3933 — `reference`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3938 — `reference`

```dart
Future<FFFirestorePage<InitialQuizBiomarkerRecord>>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3939 — `reference`

```dart
queryInitialQuizBiomarkerRecordPage({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3945 — `reference`

```dart
required PagingController<DocumentSnapshot?, InitialQuizBiomarkerRecord>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3950 — `collection_ref`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3951 — `reference`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3963 — `reference`

```dart
?.listen((List<InitialQuizBiomarkerRecord> data) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3983 — `stream`

```dart
/// Functions to query InitialQuizPlanCreateRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3984 — `stream`

```dart
Future<int> queryInitialQuizPlanCreateRecordCount({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3990 — `stream`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3995 — `stream`

```dart
Stream<List<InitialQuizPlanCreateRecord>> queryInitialQuizPlanCreateRecord({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4002 — `stream`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4003 — `stream`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4009 — `reference`

```dart
Future<List<InitialQuizPlanCreateRecord>> queryInitialQuizPlanCreateRecordOnce({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4016 — `collection_ref`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4017 — `reference`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4022 — `reference`

```dart
Future<FFFirestorePage<InitialQuizPlanCreateRecord>>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4023 — `reference`

```dart
queryInitialQuizPlanCreateRecordPage({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4029 — `reference`

```dart
required PagingController<DocumentSnapshot?, InitialQuizPlanCreateRecord>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4034 — `collection_ref`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4035 — `reference`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4047 — `reference`

```dart
?.listen((List<InitialQuizPlanCreateRecord> data) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/push_notifications/push_notifications_handler.dart`

#### Line 368 — `reference`

```dart
'UpdatedIntakeQuiz': ParameterData.none(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 422 — `reference`

```dart
'FinishIntake': ParameterData.none(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/schema/initial_quiz_biomarker_record.dart`

#### Line 10 — `reference`

```dart
class InitialQuizBiomarkerRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
InitialQuizBiomarkerRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 37 — `stream`

```dart
static Stream<InitialQuizBiomarkerRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 39 — `stream`

```dart
ref.snapshots().map((s) => InitialQuizBiomarkerRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 41 — `stream`

```dart
static Future<InitialQuizBiomarkerRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 43 — `stream`

```dart
ref.get().then((s) => InitialQuizBiomarkerRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 45 — `stream`

```dart
static InitialQuizBiomarkerRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 46 — `stream`

```dart
InitialQuizBiomarkerRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 51 — `get`

```dart
static InitialQuizBiomarkerRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow; prefer watch over repeated get() |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 55 — `reference`

```dart
InitialQuizBiomarkerRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 59 — `reference`

```dart
'InitialQuizBiomarkerRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 66 — `reference`

```dart
other is InitialQuizBiomarkerRecord &&
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 70 — `schema_helper`

```dart
Map<String, dynamic> createInitialQuizBiomarkerRecordData({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `Schema glue only — wire `IntakeRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 82 — `reference`

```dart
class InitialQuizBiomarkerRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 83 — `reference`

```dart
implements Equality<InitialQuizBiomarkerRecord> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 84 — `reference`

```dart
const InitialQuizBiomarkerRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 87 — `reference`

```dart
bool equals(InitialQuizBiomarkerRecord? e1, InitialQuizBiomarkerRecord? e2) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 92 — `reference`

```dart
int hash(InitialQuizBiomarkerRecord? e) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 96 — `reference`

```dart
bool isValidKey(Object? o) => o is InitialQuizBiomarkerRecord;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/schema/initial_quiz_plan_create_record.dart`

#### Line 10 — `reference`

```dart
class InitialQuizPlanCreateRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
InitialQuizPlanCreateRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 38 — `stream`

```dart
static Stream<InitialQuizPlanCreateRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 40 — `stream`

```dart
ref.snapshots().map((s) => InitialQuizPlanCreateRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 42 — `stream`

```dart
static Future<InitialQuizPlanCreateRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 44 — `stream`

```dart
ref.get().then((s) => InitialQuizPlanCreateRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 46 — `stream`

```dart
static InitialQuizPlanCreateRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 47 — `stream`

```dart
InitialQuizPlanCreateRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 52 — `get`

```dart
static InitialQuizPlanCreateRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow; prefer watch over repeated get() |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 56 — `reference`

```dart
InitialQuizPlanCreateRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 60 — `reference`

```dart
'InitialQuizPlanCreateRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 67 — `reference`

```dart
other is InitialQuizPlanCreateRecord &&
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 71 — `schema_helper`

```dart
Map<String, dynamic> createInitialQuizPlanCreateRecordData({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `Schema glue only — wire `IntakeRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 83 — `reference`

```dart
class InitialQuizPlanCreateRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 84 — `reference`

```dart
implements Equality<InitialQuizPlanCreateRecord> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 85 — `reference`

```dart
const InitialQuizPlanCreateRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 89 — `reference`

```dart
InitialQuizPlanCreateRecord? e1, InitialQuizPlanCreateRecord? e2) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 94 — `reference`

```dart
int hash(InitialQuizPlanCreateRecord? e) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 98 — `reference`

```dart
bool isValidKey(Object? o) => o is InitialQuizPlanCreateRecord;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/services/free_tier_route_guard.dart`

#### Line 11 — `reference`

```dart
'UpdatedIntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
'FinishIntake',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/services/v2_daily_gate_service.dart`

#### Line 20 — `reference`

```dart
'FinishIntake',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 21 — `reference`

```dart
'UpdatedIntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 22 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/components/bars_and_archive_comp/bottom_free_intake_needed/bottom_free_intake_needed_widget.dart`

#### Line 59 — `reference`

```dart
UpdatedIntakeQuizWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/index.dart`

#### Line 27 — `reference`

```dart
export 'intake_quiz.dart' show IntakeQuiz;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/intake_quiz.dart`

#### Line 20 — `reference`

```dart
// IntakeQuiz FlutterFlow Custom Widget - Complete Version
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 263 — `reference`

```dart
class IntakeQuiz extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 264 — `reference`

```dart
const IntakeQuiz({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 294 — `stream`

```dart
_IntakeQuizState createState() => _IntakeQuizState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 297 — `stream`

```dart
/// Stripe stub payload shape for [IntakeQuiz._buildStripeStubPayload].
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 309 — `reference`

```dart
class _IntakeQuizState extends State<IntakeQuiz> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 620 — `reference`

```dart
final savedData = prefs.getString('intake_quiz_progress');
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 694 — `reference`

```dart
await prefs.setString('intake_quiz_progress', json.encode(dataToSave));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 4799 — `reference`

```dart
/// Same center asset as intake quiz `AuraOrb` (`intake_quiz.dart`).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4800 — `reference`

```dart
const String _kIntakeQuizAuraCenterLogoUrl =
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 5610 — `reference`

```dart
_kIntakeQuizAuraCenterLogoUrl,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 9179 — `reference`

```dart
context.go(UpdatedIntakeQuizWidget.routePath);
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/flutter_flow/nav/nav.dart`

#### Line 677 — `reference`

```dart
name: UpdatedIntakeQuizWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 678 — `reference`

```dart
path: UpdatedIntakeQuizWidget.routePath,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 680 — `reference`

```dart
builder: (context, params) => UpdatedIntakeQuizWidget(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 810 — `reference`

```dart
name: FinishIntakeWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 811 — `reference`

```dart
path: FinishIntakeWidget.routePath,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 813 — `reference`

```dart
builder: (context, params) => FinishIntakeWidget(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/index.dart`

#### Line 114 — `reference`

```dart
export '/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_widget.dart'
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
show UpdatedIntakeQuizWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 146 — `reference`

```dart
show FinishIntakeWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/log_in/coach_log_in_widget.dart`

#### Line 90 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 1534 — `reference`

```dart
FinishIntakeWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/log_in/log_in_widget.dart`

#### Line 63 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 1451 — `reference`

```dart
FinishIntakeWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/phone_code/phone_code_widget.dart`

#### Line 1187 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_model.dart`

#### Line 2 — `reference`

```dart
import 'updated_intake_quiz_widget.dart' show UpdatedIntakeQuizWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 5 — `reference`

```dart
class UpdatedIntakeQuizModel extends FlutterFlowModel<UpdatedIntakeQuizWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_widget.dart`

#### Line 5 — `reference`

```dart
import 'updated_intake_quiz_model.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 6 — `reference`

```dart
export 'updated_intake_quiz_model.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 8 — `reference`

```dart
class UpdatedIntakeQuizWidget extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 9 — `reference`

```dart
const UpdatedIntakeQuizWidget({super.key});
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
static String routeName = 'UpdatedIntakeQuiz';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
static String routePath = '/IntakeQuiz';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 15 — `reference`

```dart
State<UpdatedIntakeQuizWidget> createState() =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 16 — `reference`

```dart
_UpdatedIntakeQuizWidgetState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 19 — `reference`

```dart
class _UpdatedIntakeQuizWidgetState extends State<UpdatedIntakeQuizWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 20 — `reference`

```dart
late UpdatedIntakeQuizModel _model;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 27 — `reference`

```dart
_model = createModel(context, () => UpdatedIntakeQuizModel());
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
child: custom_widgets.IntakeQuiz(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/finish_intake/finish_intake_model.dart`

#### Line 3 — `reference`

```dart
import 'finish_intake_widget.dart' show FinishIntakeWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 6 — `reference`

```dart
class FinishIntakeModel extends FlutterFlowModel<FinishIntakeWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/finish_intake/finish_intake_widget.dart`

#### Line 11 — `reference`

```dart
class FinishIntakeWidget extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
const FinishIntakeWidget({super.key});
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 14 — `reference`

```dart
static String routeName = 'FinishIntake';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 18 — `reference`

```dart
State<FinishIntakeWidget> createState() => _FinishIntakeWidgetState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 21 — `reference`

```dart
class _FinishIntakeWidgetState extends State<FinishIntakeWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 22 — `reference`

```dart
late FinishIntakeModel _model;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 29 — `reference`

```dart
_model = createModel(context, () => FinishIntakeModel());
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 266 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_main/overview_main_widget.dart`

#### Line 73 — `reference`

```dart
context.goNamed(FinishIntakeWidget.routeName);
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 823 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/tool_comps/cycle_track_tool/cycle_intro_quiz.dart`

#### Line 9 — `reference`

```dart
/// Intro quiz for Cycle Tracker — matches IntakeQuiz design.
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/tool_comps/labs_viewer_tool/labs_viewer_tool_widget.dart`

#### Line 62 — `reference`

```dart
/// Stripe `success_url` / `cancel_url` — GET pages (same pattern as intake_quiz).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 2300 — `reference`

```dart
/// Same key fallbacks as intake_quiz membership n8n stub (`url`, `checkout_url`, nested `data`).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |
