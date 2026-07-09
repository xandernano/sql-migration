# Code audit mirror — 08-sleep-log.md

Canonical copy embedded in [08-sleep-log.md](./08-sleep-log.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `08-sleepLog`

- **SQL target:** `sleep_log`
- **Repository:** `SleepLogRepository`
- **References:** 31 lines in 6 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM sleep_log WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT OR REPLACE INTO sleep_log ...
```

**Dart watch:** `sleepRepo.watchForDate(recordId, planDate)`  
**Dart write:** `sleepRepo.upsertFromV2CheckIn(...) or upsertFullAnalytics(...)`  
**Cache (read):** L2  
**Cache (write):** V2 check-in writes subset; 08 tool writes full analytics to same PK

**Efficiency:** One row per plan_date — merge check-in fields without second collection.

#### `lib/backend/schema/sleep_log_record.dart`

#### Line 11 — `reference`

```dart
class SleepLogRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 12 — `reference`

```dart
SleepLogRecord._(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 157 — `stream`

```dart
static Stream<SleepLogRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 158 — `stream`

```dart
ref.snapshots().map((s) => SleepLogRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 160 — `stream`

```dart
static Future<SleepLogRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 161 — `stream`

```dart
ref.get().then((s) => SleepLogRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 163 — `stream`

```dart
static SleepLogRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 164 — `stream`

```dart
SleepLogRecord._(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 169 — `stream`

```dart
static SleepLogRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.watchForDate(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 173 — `reference`

```dart
SleepLogRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 177 — `reference`

```dart
'SleepLogRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 184 — `reference`

```dart
other is SleepLogRecord &&
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 188 — `schema_helper`

```dart
Map<String, dynamic> createSleepLogRecordData({
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `Schema glue only — wire `SleepLogRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### `lib/custom_code/shared/sleep_log_n8n_view.dart`

#### Line 23 — `collection_ref`

```dart
.collection(SleepLogRecord.collectionName)
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### `lib/custom_code/widgets/sleep_tracker_widget.dart`

#### Line 4294 — `reference`

```dart
SleepSession _recordToSession(SleepLogRecord r) {
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4342 — `reference`

```dart
final ref = SleepLogRecord.createDoc(_userRef!, docId);
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4358 — `reference`

```dart
final ref = SleepLogRecord.createDoc(_userRef!, docId);
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4362 — `reference`

```dart
final record = SleepLogRecord.fromSnapshot(doc);
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4396 — `reference`

```dart
final ref = SleepLogRecord.createDoc(_userRef!, docId);
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4399 — `schema_helper`

```dart
final data = createSleepLogRecordData(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `Schema glue only — wire `SleepLogRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4455 — `get`

```dart
final q = SleepLogRecord.collection(_userRef!)
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 4460 — `reference`

```dart
final session = _recordToSession(SleepLogRecord.fromSnapshot(d));
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### `lib/custom_code/widgets/v2_daily.dart`

#### Line 626 — `schema_helper`

```dart
final data = createSleepLogRecordData(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `Schema glue only — wire `SleepLogRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 641 — `reference`

```dart
final ref = SleepLogRecord.createDoc(userRef, docId);
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### `lib/pages/mind/sleep_wind_down_dialog/sleep_wind_down_dialog_widget.dart`

#### Line 651 — `schema_helper`

```dart
createSleepLogRecordData(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `Schema glue only — wire `SleepLogRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 658 — `reference`

```dart
await SleepLogRecord
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### `lib/tool_comps/cycle_track_tool/cycle_track_tool_widget.dart`

#### Line 12 — `reference`

```dart
/// SleepLogRecord. Date key: "ww: YYYY-MM-DD".
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 550 — `reference`

```dart
Future<SleepLogRecord?> _loadSleepForDate(DateTime d) async {
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 553 — `reference`

```dart
final ref = SleepLogRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 556 — `reference`

```dart
return snap.exists ? SleepLogRecord.fromSnapshot(snap) : null;
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |

#### Line 561 — `reference`

```dart
return FutureBuilder<SleepLogRecord?>(
```

| | |
|---|---|
| **Repository** | `SleepLogRepository` |
| **SQL tables** | `sleep_log` |
| **Dart swap** | `sleepRepo.getNight(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One row per plan_date — merge check-in fields without second collection. |
