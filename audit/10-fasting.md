# Code audit mirror — 10-fasting.md

Canonical copy embedded in [10-fasting.md](./10-fasting.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `10-fasting`

- **SQL target:** `fasting_state, fasting_sessions`
- **Repository:** `FastingRepository`
- **References:** 37 lines in 3 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM fasting_state WHERE record_id = ?; SELECT * FROM fasting_sessions WHERE record_id = ? ORDER BY started_at DESC LIMIT ?
```

**Write:**
```sql
UPDATE fasting_state SET ...; INSERT INTO fasting_sessions ...
```

**Dart watch:** `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)`  
**Dart write:** `fastingRepo.startSession(...); endSession(...); updateState(...)`  
**Cache (read):** L2; timer UI uses L1 tick + L2 state watch  
**Cache (write):** L2

**Efficiency:** Replace fasting/current_state doc + history subcollection with two tables.

#### `lib/backend/backend.dart`

#### Line 5130 — `stream`

```dart
/// Functions to query DietFastsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5131 — `stream`

```dart
Future<int> queryDietFastsRecordCount({
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5137 — `stream`

```dart
DietFastsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5142 — `stream`

```dart
Stream<List<DietFastsRecord>> queryDietFastsRecord({
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5149 — `stream`

```dart
DietFastsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5150 — `stream`

```dart
DietFastsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5156 — `reference`

```dart
Future<List<DietFastsRecord>> queryDietFastsRecordOnce({
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5163 — `collection_ref`

```dart
DietFastsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5164 — `reference`

```dart
DietFastsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5169 — `reference`

```dart
Future<FFFirestorePage<DietFastsRecord>> queryDietFastsRecordPage({
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5175 — `reference`

```dart
required PagingController<DocumentSnapshot?, DietFastsRecord> controller,
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5179 — `collection_ref`

```dart
DietFastsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5180 — `reference`

```dart
DietFastsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 5192 — `reference`

```dart
(page.dataStream)?.listen((List<DietFastsRecord> data) {
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### `lib/backend/schema/diet_fasts_record.dart`

#### Line 10 — `reference`

```dart
class DietFastsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 11 — `reference`

```dart
DietFastsRecord._(
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 61 — `stream`

```dart
static Stream<DietFastsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 62 — `stream`

```dart
ref.snapshots().map((s) => DietFastsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 64 — `stream`

```dart
static Future<DietFastsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 65 — `stream`

```dart
ref.get().then((s) => DietFastsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 67 — `stream`

```dart
static DietFastsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 68 — `stream`

```dart
DietFastsRecord._(
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 73 — `stream`

```dart
static DietFastsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.watchState(recordId); fastingRepo.watchHistory(recordId, limit: 30)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 77 — `reference`

```dart
DietFastsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 81 — `reference`

```dart
'DietFastsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 88 — `reference`

```dart
other is DietFastsRecord &&
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 92 — `schema_helper`

```dart
Map<String, dynamic> createDietFastsRecordData({
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `Schema glue only — wire `FastingRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 112 — `reference`

```dart
class DietFastsRecordDocumentEquality implements Equality<DietFastsRecord> {
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 113 — `reference`

```dart
const DietFastsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 116 — `reference`

```dart
bool equals(DietFastsRecord? e1, DietFastsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 125 — `reference`

```dart
int hash(DietFastsRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 129 — `reference`

```dart
bool isValidKey(Object? o) => o is DietFastsRecord;
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 1051 — `set`

```dart
.collection('fasting')
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.startSession(...); endSession(...); updateState(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 1075 — `get`

```dart
.collection('fasting')
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch; prefer watch over repeated get() |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 1132 — `set`

```dart
.collection('fasting')
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.startSession(...); endSession(...); updateState(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 1159 — `get`

```dart
.collection('fasting')
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.getCurrentState(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; timer UI uses L1 tick + L2 state watch; prefer watch over repeated get() |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |

#### Line 1273 — `add`

```dart
.collection('fasting')
```

| | |
|---|---|
| **Repository** | `FastingRepository` |
| **SQL tables** | `fasting_state, fasting_sessions` |
| **Dart swap** | `fastingRepo.startSession(...); endSession(...); updateState(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Replace fasting/current_state doc + history subcollection with two tables. |
