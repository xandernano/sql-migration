# Code audit mirror — 13-biomarkers-prefs-estimation.md

Canonical copy embedded in [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `13-biomarkers`

- **SQL target:** `health_marker_days, user_preferences`
- **Repository:** `BiomarkerRepository + UserPreferencesRepository`
- **References:** 240 lines in 21 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM health_marker_days WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT OR REPLACE health_marker_days ...
```

**Dart watch:** `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')`  
**Dart write:** `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)`  
**Cache (read):** L2; chart ranges L1  
**Cache (write):** L2

**Efficiency:** Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days.

#### `lib/backend/backend.dart`

#### Line 3490 — `stream`

```dart
/// Functions to query UserBiomarkersRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3491 — `stream`

```dart
Future<int> queryUserBiomarkersRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3497 — `stream`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3502 — `stream`

```dart
Stream<List<UserBiomarkersRecord>> queryUserBiomarkersRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3509 — `stream`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3510 — `stream`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3516 — `reference`

```dart
Future<List<UserBiomarkersRecord>> queryUserBiomarkersRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3523 — `collection_ref`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3524 — `reference`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3529 — `reference`

```dart
Future<FFFirestorePage<UserBiomarkersRecord>> queryUserBiomarkersRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3535 — `reference`

```dart
required PagingController<DocumentSnapshot?, UserBiomarkersRecord> controller,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3539 — `collection_ref`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3540 — `reference`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3552 — `reference`

```dart
(page.dataStream)?.listen((List<UserBiomarkersRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13332 — `stream`

```dart
/// Functions to query BiomarkerPrefsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13333 — `stream`

```dart
Future<int> queryBiomarkerPrefsRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13339 — `stream`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13344 — `stream`

```dart
Stream<List<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13351 — `stream`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13352 — `stream`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13358 — `reference`

```dart
Future<List<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13365 — `collection_ref`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13366 — `reference`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13371 — `reference`

```dart
Future<FFFirestorePage<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13377 — `reference`

```dart
required PagingController<DocumentSnapshot?, BiomarkerPrefsRecord> controller,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13381 — `collection_ref`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13382 — `reference`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13394 — `reference`

```dart
(page.dataStream)?.listen((List<BiomarkerPrefsRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/schema/biomarker_prefs_record.dart`

#### Line 10 — `reference`

```dart
class BiomarkerPrefsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 11 — `reference`

```dart
BiomarkerPrefsRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 49 — `stream`

```dart
static Stream<BiomarkerPrefsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 50 — `stream`

```dart
ref.snapshots().map((s) => BiomarkerPrefsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 52 — `stream`

```dart
static Future<BiomarkerPrefsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 53 — `stream`

```dart
ref.get().then((s) => BiomarkerPrefsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 55 — `stream`

```dart
static BiomarkerPrefsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 56 — `stream`

```dart
BiomarkerPrefsRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 61 — `stream`

```dart
static BiomarkerPrefsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 65 — `reference`

```dart
BiomarkerPrefsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 69 — `reference`

```dart
'BiomarkerPrefsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 76 — `reference`

```dart
other is BiomarkerPrefsRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 80 — `schema_helper`

```dart
Map<String, dynamic> createBiomarkerPrefsRecordData() {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository + UserPreferencesRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 88 — `reference`

```dart
class BiomarkerPrefsRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 89 — `reference`

```dart
implements Equality<BiomarkerPrefsRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 90 — `reference`

```dart
const BiomarkerPrefsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 93 — `reference`

```dart
bool equals(BiomarkerPrefsRecord? e1, BiomarkerPrefsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 101 — `reference`

```dart
int hash(BiomarkerPrefsRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 105 — `reference`

```dart
bool isValidKey(Object? o) => o is BiomarkerPrefsRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/schema/user_biomarkers_record.dart`

#### Line 10 — `reference`

```dart
class UserBiomarkersRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 11 — `reference`

```dart
UserBiomarkersRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 91 — `stream`

```dart
? parent.collection('user_biomarkers')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 95 — `stream`

```dart
parent.collection('user_biomarkers').doc(id);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 97 — `stream`

```dart
static Stream<UserBiomarkersRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 98 — `stream`

```dart
ref.snapshots().map((s) => UserBiomarkersRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 100 — `stream`

```dart
static Future<UserBiomarkersRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 101 — `stream`

```dart
ref.get().then((s) => UserBiomarkersRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 103 — `stream`

```dart
static UserBiomarkersRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 104 — `stream`

```dart
UserBiomarkersRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 109 — `stream`

```dart
static UserBiomarkersRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 113 — `reference`

```dart
UserBiomarkersRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 117 — `reference`

```dart
'UserBiomarkersRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 124 — `reference`

```dart
other is UserBiomarkersRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 128 — `schema_helper`

```dart
Map<String, dynamic> createUserBiomarkersRecordData({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository + UserPreferencesRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 152 — `reference`

```dart
class UserBiomarkersRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 153 — `reference`

```dart
implements Equality<UserBiomarkersRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 154 — `reference`

```dart
const UserBiomarkersRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 157 — `reference`

```dart
bool equals(UserBiomarkersRecord? e1, UserBiomarkersRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 173 — `reference`

```dart
int hash(UserBiomarkersRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 188 — `reference`

```dart
bool isValidKey(Object? o) => o is UserBiomarkersRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/services/business_analytics_metrics_service.dart`

#### Line 92 — `reference`

```dart
final biomarkers = await queryUserBiomarkersRecordOnce(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 96 — `reference`

```dart
final byUserMarker = <String, List<UserBiomarkersRecord>>{};
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/components/bio_comp/biomarker_display/biomarker_display_widget.dart`

#### Line 83 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 84 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 108 — `reference`

```dart
List<UserBiomarkersRecord> columnUserBiomarkersRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 110 — `reference`

```dart
final columnUserBiomarkersRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 111 — `reference`

```dart
columnUserBiomarkersRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 112 — `reference`

```dart
? columnUserBiomarkersRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 518 — `reference`

```dart
columnUserBiomarkersRecord!.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/bm_new_widget.dart`

#### Line 162 — `reference`

```dart
/// REQUIRES: UserBiomarkersRecord, BiomarkersRecord, BiomarkerPrefsRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 163 — `reference`

```dart
/// RecordsRecord, queryUserBiomarkersRecord, queryBiomarkersRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 164 — `reference`

```dart
/// queryBiomarkerPrefsRecord, queryRecordsRecord. BMdes collection: top-level
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 267 — `reference`

```dart
String _latestEstimatedReportDate(List<UserBiomarkersRecord> records) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 394 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 395 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1071 — `stream`

```dart
return StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1072 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1092 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1093 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1154 — `stream`

```dart
return StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1155 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1175 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1176 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1220 — `reference`

```dart
final UserBiomarkersRecord userBm;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1228 — `reference`

```dart
final List<UserBiomarkersRecord> biomarkerList;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1230 — `reference`

```dart
final void Function(List<UserBiomarkersRecord>) onSearchResults;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1253 — `reference`

```dart
List<UserBiomarkersRecord> _searchResults = [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1271 — `reference`

```dart
List<UserBiomarkersRecord> _runSearch() {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1385 — `reference`

```dart
final List<UserBiomarkersRecord> userBiomarkers;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1470 — `reference`

```dart
final UserBiomarkersRecord userBiomarker;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/bm_pref_new_widget.dart`

#### Line 90 — `reference`

```dart
/// REQUIRES: BiomarkerPrefsRecord, queryBiomarkerPrefsRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 115 — `stream`

```dart
child: StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 116 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 283 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 324 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 355 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 430 — `get`

```dart
BiomarkerPrefsRecord.createDoc(currentUserReference!, id: 'default');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 437 — `get`

```dart
final prefs = await BiomarkerPrefsRecord.getDocumentOnce(ref);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 441 — `get`

```dart
void _showAddTotalDialog(BiomarkerPrefsRecord prefsRecord) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 451 — `reference`

```dart
void _showAddHighlightDialog(BiomarkerPrefsRecord prefsRecord) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 462 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, String item) async {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 471 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, String item) async {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/coach_track_biomarkers.dart`

#### Line 1112 — `get`

```dart
.collection('healthMetrics')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/employer_kpis_widget.dart`

#### Line 101 — `reference`

```dart
final biomarkers = await queryUserBiomarkersRecordOnce(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 106 — `reference`

```dart
final byMarker = <String, List<UserBiomarkersRecord>>{};
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/exercise_preferences_widget.dart`

#### Line 490 — `get`

```dart
.collection('recPref')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 649 — `set`

```dart
.collection('recPref')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/health_metrics_widget.dart`

#### Line 3289 — `collection_ref`

```dart
_firestore.collection('users').doc(userId).collection('healthMetrics');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/schedule_editor.dart`

#### Line 210 — `get`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 259 — `set`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2800 — `set`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2830 — `get`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/free_biomarker_report/free_biomarker_report_widget.dart`

#### Line 1536 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1537 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1569 — `reference`

```dart
List<UserBiomarkersRecord> columnUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1574 — `reference`

```dart
final columnUserBiomarkersRecord = columnUserBiomarkersRecordList.isNotEmpty ? columnUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1883 — `reference`

```dart
}(columnUserBiomarkersRecord!.amount, listViewBiomarkersAfternoonRecord.lowestVal, listViewBiomarkersAfternoonRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2175 — `reference`

```dart
}(columnUserBiomarkersRecord!.amount, listViewBiomarkersAfternoonRecord.lowestVal, listViewBiomarkersAfternoonRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2243 — `reference`

```dart
columnUserBiomarkersRecord?.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_biomarker_prefs/health_biomarker_prefs_widget.dart`

#### Line 581 — `stream`

```dart
BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 583 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 609 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 610 — `reference`

```dart
noSearchBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 617 — `reference`

```dart
final noSearchBiomarkerPrefsRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 618 — `reference`

```dart
noSearchBiomarkerPrefsRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 620 — `reference`

```dart
? noSearchBiomarkerPrefsRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 755 — `reference`

```dart
docRef: noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 872 — `reference`

```dart
final allBm = noSearchBiomarkerPrefsRecord?.validMarkers.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 936 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1065 — `reference`

```dart
docRef: noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1122 — `reference`

```dart
final highl = noSearchBiomarkerPrefsRecord?.highlighted.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1184 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1293 — `reference`

```dart
final recom = noSearchBiomarkerPrefsRecord?.recommended.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_reports/health_reports_model.dart`

#### Line 27 — `reference`

```dart
List<UserBiomarkersRecord> simpleSearchResults = [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_reports/health_reports_widget.dart`

#### Line 119 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 120 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 151 — `reference`

```dart
List<UserBiomarkersRecord> healthReportsUserBiomarkersRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 154 — `reference`

```dart
'count=${healthReportsUserBiomarkersRecordList.length}');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1173 — `stream`

```dart
List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1175 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1197 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1198 — `reference`

```dart
highlightBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1204 — `reference`

```dart
final highlightBiomarkerPrefsRecord = highlightBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1205 — `reference`

```dart
? highlightBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1279 — `stream`

```dart
final hbm = highlightBiomarkerPrefsRecord?.highlighted.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1286 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1287 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1319 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1324 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1409 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1413 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1432 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1614 — `reference`

```dart
if (_model.scoreMode == 'Trend Score' && columnBiomarkersRecord != null && containerUserBiomarkersRecord != null) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1618 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1823 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, columnBiomarkersRecord!.lowestVal, columnBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1891 — `reference`

```dart
containerUserBiomarkersRecord?.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1935 — `reference`

```dart
if (containerUserBiomarkersRecord?.impactName != null && (containerUserBiomarkersRecord?.impactName)!.isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1991 — `reference`

```dart
final bmImpact1 = containerUserBiomarkersRecord?.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2006 — `reference`

```dart
containerUserBiomarkersRecord?.impactName.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2023 — `reference`

```dart
containerUserBiomarkersRecord?.impactPercent.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2040 — `reference`

```dart
containerUserBiomarkersRecord?.impactRating.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2073 — `reference`

```dart
final bmResearch1 = containerUserBiomarkersRecord?.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2150 — `stream`

```dart
List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2152 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2174 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2175 — `reference`

```dart
recomBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2181 — `reference`

```dart
final recomBiomarkerPrefsRecord = recomBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2182 — `reference`

```dart
? recomBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2256 — `stream`

```dart
final rbm = recomBiomarkerPrefsRecord?.recommended.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2263 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2264 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2296 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2301 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2386 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2390 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2409 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2591 — `reference`

```dart
if (_model.scoreMode == 'Trend Score' && columnBiomarkersRecord != null && containerUserBiomarkersRecord != null) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2595 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2800 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, columnBiomarkersRecord!.lowestVal, columnBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2868 — `reference`

```dart
containerUserBiomarkersRecord?.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2912 — `reference`

```dart
if (containerUserBiomarkersRecord?.impactName != null && (containerUserBiomarkersRecord?.impactName)!.isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2968 — `reference`

```dart
final bmImpact1 = containerUserBiomarkersRecord?.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2983 — `reference`

```dart
containerUserBiomarkersRecord?.impactName.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3000 — `reference`

```dart
containerUserBiomarkersRecord?.impactPercent.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3017 — `reference`

```dart
containerUserBiomarkersRecord?.impactRating.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3050 — `reference`

```dart
final bmResearch1 = containerUserBiomarkersRecord?.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3268 — `reference`

```dart
healthReportsUserBiomarkersRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4163 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4164 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4196 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4197 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4247 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4251 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4270 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4415 — `reference`

```dart
child: (_model.scoreMode == 'Trend Score' && containerUserBiomarkersRecord != null)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4421 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4626 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, listViewBiomarkersRecord.lowestVal, listViewBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4691 — `reference`

```dart
containerUserBiomarkersRecord.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4731 — `reference`

```dart
if ((containerUserBiomarkersRecord.impactName).isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4787 — `reference`

```dart
final bmImpact2 = containerUserBiomarkersRecord.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4802 — `reference`

```dart
containerUserBiomarkersRecord.impactName.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4819 — `reference`

```dart
containerUserBiomarkersRecord.impactPercent.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4836 — `reference`

```dart
containerUserBiomarkersRecord.impactRating.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4869 — `reference`

```dart
final bmResearch2 = containerUserBiomarkersRecord.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_preferences_tool/biomarker_preferences_tool_widget.dart`

#### Line 158 — `stream`

```dart
StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 159 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 180 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 181 — `reference`

```dart
noSearchBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 200 — `reference`

```dart
final noSearchBiomarkerPrefsRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 201 — `reference`

```dart
noSearchBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 202 — `reference`

```dart
? noSearchBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 376 — `reference`

```dart
noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 554 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 650 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 827 — `reference`

```dart
noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 906 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1002 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1147 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_circadian_overlay.dart`

#### Line 55 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 56 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_trends_tool_widget.dart`

#### Line 38 — `reference`

```dart
UserBiomarkersRecord? _selectedPoint;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 121 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 122 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 220 — `reference`

```dart
List<_TrendPoint> _parseAndFilter(List<UserBiomarkersRecord> raw) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 268 — `reference`

```dart
final UserBiomarkersRecord record;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 410 — `reference`

```dart
final UserBiomarkersRecord? selectedPoint;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 411 — `reference`

```dart
final ValueChanged<UserBiomarkersRecord?> onPointTap;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 593 — `reference`

```dart
required ValueChanged<UserBiomarkersRecord?> onPointTap,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 784 — `reference`

```dart
final UserBiomarkersRecord record;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/health_summary_tool/health_summary_tool_widget.dart`

#### Line 159 — `get`

```dart
.collection('healthSummaryScores')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 179 — `get`

```dart
.collection('healthSummaryScores');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/super_tracker_tool/services/super_tracker_repository.dart`

#### Line 179 — `get`

```dart
.collection('healthMetrics');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |
