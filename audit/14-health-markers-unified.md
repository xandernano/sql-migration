# Code audit mirror — 14-health-markers-unified.md

Canonical copy embedded in [14-health-markers-unified.md](./14-health-markers-unified.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `14-health-markers`

- **SQL target:** `health_marker_days`
- **Repository:** `BiomarkerRepository`
- **References:** 119 lines in 9 files

#### Domain SQL

**Read:**
```sql
JSON readings column on health_marker_days — see 14 doc
```

**Write:**
```sql
UPDATE health_marker_days SET readings = json_patch(...) ...
```

**Dart watch:** `biomarkerRepo.watchDay(recordId, planDate)`  
**Dart write:** `biomarkerRepo.mergeActualReading(...)`  
**Cache (read):** L2  
**Cache (write):** L2

**Efficiency:** Drop biomarker_actual parallel storage — one readings JSON per day.

#### `lib/backend/backend.dart`

#### Line 10635 — `stream`

```dart
/// Functions to query BiomarkerActualRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10636 — `stream`

```dart
Future<int> queryBiomarkerActualRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10642 — `stream`

```dart
BiomarkerActualRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10647 — `stream`

```dart
Stream<List<BiomarkerActualRecord>> queryBiomarkerActualRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10654 — `stream`

```dart
BiomarkerActualRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10655 — `stream`

```dart
BiomarkerActualRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10661 — `reference`

```dart
Future<List<BiomarkerActualRecord>> queryBiomarkerActualRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10668 — `collection_ref`

```dart
BiomarkerActualRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10669 — `reference`

```dart
BiomarkerActualRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10674 — `reference`

```dart
Future<FFFirestorePage<BiomarkerActualRecord>> queryBiomarkerActualRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10680 — `reference`

```dart
required PagingController<DocumentSnapshot?, BiomarkerActualRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10685 — `collection_ref`

```dart
BiomarkerActualRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10686 — `reference`

```dart
BiomarkerActualRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 10698 — `reference`

```dart
(page.dataStream)?.listen((List<BiomarkerActualRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13742 — `stream`

```dart
/// Functions to query BiomarkerSummaryRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13743 — `stream`

```dart
Future<int> queryBiomarkerSummaryRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13749 — `stream`

```dart
BiomarkerSummaryRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13754 — `stream`

```dart
Stream<List<BiomarkerSummaryRecord>> queryBiomarkerSummaryRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13761 — `stream`

```dart
BiomarkerSummaryRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13762 — `stream`

```dart
BiomarkerSummaryRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13768 — `reference`

```dart
Future<List<BiomarkerSummaryRecord>> queryBiomarkerSummaryRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13775 — `collection_ref`

```dart
BiomarkerSummaryRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13776 — `reference`

```dart
BiomarkerSummaryRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13781 — `reference`

```dart
Future<FFFirestorePage<BiomarkerSummaryRecord>>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13782 — `reference`

```dart
queryBiomarkerSummaryRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13788 — `reference`

```dart
required PagingController<DocumentSnapshot?, BiomarkerSummaryRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13793 — `collection_ref`

```dart
BiomarkerSummaryRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13794 — `reference`

```dart
BiomarkerSummaryRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 13806 — `reference`

```dart
(page.dataStream)?.listen((List<BiomarkerSummaryRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/backend/schema/biomarker_actual_record.dart`

#### Line 10 — `reference`

```dart
class BiomarkerActualRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 11 — `reference`

```dart
BiomarkerActualRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 79 — `stream`

```dart
? parent.collection('biomarker_actual')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 83 — `stream`

```dart
parent.collection('biomarker_actual').doc(id);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 85 — `stream`

```dart
static Stream<BiomarkerActualRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 86 — `stream`

```dart
ref.snapshots().map((s) => BiomarkerActualRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 88 — `stream`

```dart
static Future<BiomarkerActualRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 89 — `stream`

```dart
ref.get().then((s) => BiomarkerActualRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 91 — `stream`

```dart
static BiomarkerActualRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 92 — `stream`

```dart
BiomarkerActualRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 97 — `stream`

```dart
static BiomarkerActualRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 101 — `reference`

```dart
BiomarkerActualRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 105 — `reference`

```dart
'BiomarkerActualRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 112 — `reference`

```dart
other is BiomarkerActualRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 116 — `schema_helper`

```dart
Map<String, dynamic> createBiomarkerActualRecordData({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 144 — `reference`

```dart
class BiomarkerActualRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 145 — `reference`

```dart
implements Equality<BiomarkerActualRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 146 — `reference`

```dart
const BiomarkerActualRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 149 — `reference`

```dart
bool equals(BiomarkerActualRecord? e1, BiomarkerActualRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 163 — `reference`

```dart
int hash(BiomarkerActualRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 176 — `reference`

```dart
bool isValidKey(Object? o) => o is BiomarkerActualRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/backend/schema/biomarker_summary_record.dart`

#### Line 10 — `reference`

```dart
class BiomarkerSummaryRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 11 — `reference`

```dart
BiomarkerSummaryRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 61 — `stream`

```dart
? parent.collection('biomarkerSummary')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 65 — `stream`

```dart
parent.collection('biomarkerSummary').doc(id);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 67 — `stream`

```dart
static Stream<BiomarkerSummaryRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 68 — `stream`

```dart
ref.snapshots().map((s) => BiomarkerSummaryRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 70 — `stream`

```dart
static Future<BiomarkerSummaryRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 72 — `stream`

```dart
ref.get().then((s) => BiomarkerSummaryRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 74 — `stream`

```dart
static BiomarkerSummaryRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 75 — `stream`

```dart
BiomarkerSummaryRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 80 — `get`

```dart
static BiomarkerSummaryRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 84 — `reference`

```dart
BiomarkerSummaryRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 88 — `reference`

```dart
'BiomarkerSummaryRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 95 — `reference`

```dart
other is BiomarkerSummaryRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 99 — `schema_helper`

```dart
Map<String, dynamic> createBiomarkerSummaryRecordData({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 121 — `reference`

```dart
class BiomarkerSummaryRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 122 — `reference`

```dart
implements Equality<BiomarkerSummaryRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 123 — `reference`

```dart
const BiomarkerSummaryRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 126 — `reference`

```dart
bool equals(BiomarkerSummaryRecord? e1, BiomarkerSummaryRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 136 — `reference`

```dart
int hash(BiomarkerSummaryRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 146 — `reference`

```dart
bool isValidKey(Object? o) => o is BiomarkerSummaryRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/backend/schema/lab_upload_record.dart`

#### Line 71 — `reference`

```dart
/// Whether values were saved to BiomarkerActualRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/pages/overview/health/biomarker_actual/health_actual_marker_report/health_actual_marker_report_widget.dart`

#### Line 636 — `stream`

```dart
List<BiomarkerActualRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 637 — `stream`

```dart
stream: queryBiomarkerActualRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 668 — `reference`

```dart
List<BiomarkerActualRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 669 — `reference`

```dart
columnBiomarkerActualRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 675 — `reference`

```dart
final columnBiomarkerActualRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 676 — `reference`

```dart
columnBiomarkerActualRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 678 — `reference`

```dart
? columnBiomarkerActualRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 695 — `reference`

```dart
columnBiomarkerActualRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 811 — `reference`

```dart
columnBiomarkerActualRecord?.bmName.elementAtOrNull(bmNameIndex),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 844 — `reference`

```dart
(columnBiomarkerActualRecord?.value.elementAtOrNull(bmNameIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 862 — `reference`

```dart
columnBiomarkerActualRecord?.unit.elementAtOrNull(bmNameIndex),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 915 — `reference`

```dart
columnBiomarkerActualRecord?.notes.elementAtOrNull(bmNameIndex),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/pages/overview/health/biomarker_estimation/health_bio_summary/health_bio_summary_widget.dart`

#### Line 425 — `stream`

```dart
List<BiomarkerSummaryRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 426 — `stream`

```dart
stream: queryBiomarkerSummaryRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 459 — `reference`

```dart
List<BiomarkerSummaryRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 460 — `reference`

```dart
programToolsBiomarkerSummaryRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 466 — `reference`

```dart
final programToolsBiomarkerSummaryRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 467 — `reference`

```dart
programToolsBiomarkerSummaryRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 469 — `reference`

```dart
? programToolsBiomarkerSummaryRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 590 — `reference`

```dart
programToolsBiomarkerSummaryRecord?.summary,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 610 — `reference`

```dart
programToolsBiomarkerSummaryRecord?.highlighted,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 743 — `reference`

```dart
programToolsBiomarkerSummaryRecord?.changes,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 818 — `reference`

```dart
programToolsBiomarkerSummaryRecord?.reason,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 911 — `reference`

```dart
programToolsBiomarkerSummaryRecord?.recommendations,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/pages/overview/health/health_main/health_main_widget.dart`

#### Line 664 — `stream`

```dart
BiomarkerSummaryRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 666 — `stream`

```dart
queryBiomarkerSummaryRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 707 — `reference`

```dart
List<BiomarkerSummaryRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 708 — `reference`

```dart
stackBiomarkerSummaryRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 715 — `reference`

```dart
final stackBiomarkerSummaryRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 716 — `reference`

```dart
stackBiomarkerSummaryRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 718 — `reference`

```dart
? stackBiomarkerSummaryRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 810 — `reference`

```dart
stackBiomarkerSummaryRecord?.summary,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/tool_comps/biomarker_summary_tool/biomarker_summary_tool_widget.dart`

#### Line 48 — `stream`

```dart
child: StreamBuilder<List<BiomarkerSummaryRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 49 — `stream`

```dart
stream: queryBiomarkerSummaryRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 77 — `reference`

```dart
List<BiomarkerSummaryRecord> programToolsBiomarkerSummaryRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 83 — `reference`

```dart
final programToolsBiomarkerSummaryRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 84 — `reference`

```dart
programToolsBiomarkerSummaryRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 85 — `reference`

```dart
? programToolsBiomarkerSummaryRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 198 — `reference`

```dart
programToolsBiomarkerSummaryRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 244 — `reference`

```dart
programToolsBiomarkerSummaryRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 397 — `reference`

```dart
programToolsBiomarkerSummaryRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 551 — `reference`

```dart
programToolsBiomarkerSummaryRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 659 — `reference`

```dart
programToolsBiomarkerSummaryRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### `lib/tool_comps/labs_viewer_tool/labs_viewer_tool_widget.dart`

#### Line 401 — `get`

```dart
final existing = await BiomarkerActualRecord.collection(userRef)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 434 — `update`

```dart
await existingDoc.reference.update(createBiomarkerActualRecordData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.mergeActualReading(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 445 — `reference`

```dart
final docRef = BiomarkerActualRecord.createDoc(userRef);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.getActualReadings(recordId, markerKey)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |

#### Line 446 — `set`

```dart
await docRef.set(createBiomarkerActualRecordData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository` |
| **SQL tables** | `health_marker_days` |
| **Dart swap** | `biomarkerRepo.mergeActualReading(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Drop biomarker_actual parallel storage — one readings JSON per day. |
