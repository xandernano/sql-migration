# Code audit mirror — 19-mind-meditation.md

Canonical copy embedded in [19-mind-meditation.md](./19-mind-meditation.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `19-mind`

- **SQL target:** `mind_days, meditation_sessions`
- **Repository:** `MindRepository + MeditationRepository`
- **References:** 79 lines in 10 files

#### Domain SQL

**Read:**
```sql
See 19-mind-meditation.md
```

**Write:**
```sql
INSERT OR REPLACE mind_days / meditation_sessions
```

**Dart watch:** `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)`  
**Dart write:** `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)`  
**Cache (read):** L2 mind; L3 meditation catalog tracks  
**Cache (write):** L2

**Efficiency:** Program meditations stay on program_items — mind repo for tool-specific graph only.

#### `lib/backend/backend.dart`

#### Line 9518 — `stream`

```dart
/// Functions to query MeditationAudioDataRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9519 — `stream`

```dart
Future<int> queryMeditationAudioDataRecordCount({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9524 — `stream`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9529 — `stream`

```dart
Stream<List<MeditationAudioDataRecord>> queryMeditationAudioDataRecord({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9535 — `stream`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9536 — `stream`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9542 — `reference`

```dart
Future<List<MeditationAudioDataRecord>> queryMeditationAudioDataRecordOnce({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9548 — `schema_helper`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9549 — `reference`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9554 — `reference`

```dart
Future<FFFirestorePage<MeditationAudioDataRecord>>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9555 — `reference`

```dart
queryMeditationAudioDataRecordPage({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9560 — `reference`

```dart
required PagingController<DocumentSnapshot?, MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9565 — `schema_helper`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9566 — `reference`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9578 — `reference`

```dart
?.listen((List<MeditationAudioDataRecord> data) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/backend/schema/meditation_audio_data_record.dart`

#### Line 11 — `reference`

```dart
class MeditationAudioDataRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 12 — `reference`

```dart
MeditationAudioDataRecord._(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 47 — `stream`

```dart
FirebaseFirestore.instance.collection('meditation_audio_data');
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 49 — `stream`

```dart
static Stream<MeditationAudioDataRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 50 — `stream`

```dart
ref.snapshots().map((s) => MeditationAudioDataRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 52 — `stream`

```dart
static Future<MeditationAudioDataRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 54 — `stream`

```dart
ref.get().then((s) => MeditationAudioDataRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 56 — `stream`

```dart
static MeditationAudioDataRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 57 — `stream`

```dart
MeditationAudioDataRecord._(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 62 — `get`

```dart
static MeditationAudioDataRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks; prefer watch over repeated get() |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 66 — `reference`

```dart
MeditationAudioDataRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 70 — `reference`

```dart
'MeditationAudioDataRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 77 — `reference`

```dart
other is MeditationAudioDataRecord &&
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 81 — `schema_helper`

```dart
Map<String, dynamic> createMeditationAudioDataRecordData({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 99 — `reference`

```dart
class MeditationAudioDataRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 100 — `reference`

```dart
implements Equality<MeditationAudioDataRecord> {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 101 — `reference`

```dart
const MeditationAudioDataRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 104 — `reference`

```dart
bool equals(MeditationAudioDataRecord? e1, MeditationAudioDataRecord? e2) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 112 — `reference`

```dart
int hash(MeditationAudioDataRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 116 — `reference`

```dart
bool isValidKey(Object? o) => o is MeditationAudioDataRecord;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/custom_code/widgets/identity_loops.dart`

#### Line 324 — `add`

```dart
.collection('identity-loops')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 343 — `get`

```dart
.collection('identity-loops')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks; prefer watch over repeated get() |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 419 — `update`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 428 — `delete`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `MindRepository + MeditationRepository.delete... (soft delete or DELETE FROM mind_days, meditation_sessions, catalog_meditation_tracks)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 594 — `stream`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/custom_code/widgets/mind_map.dart`

#### Line 818 — `add`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/mind/sleep_wind_down_dialog/sleep_wind_down_dialog_model.dart`

#### Line 18 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/mind/sleep_wind_down_dialog/sleep_wind_down_dialog_widget.dart`

#### Line 276 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_desktop/guided_meditations_desktop_model.dart`

#### Line 65 — `reference`

```dart
MeditationAudioDataRecord? healthAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 68 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_desktop/guided_meditations_desktop_widget.dart`

#### Line 1379 — `stream`

```dart
List<MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1381 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1404 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1405 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1412 — `reference`

```dart
itemCount: dynamicRadioMeditationAudioDataRecordList.length,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1414 — `reference`

```dart
final dynamicRadioMeditationAudioDataRecord = dynamicRadioMeditationAudioDataRecordList[dynamicRadioIndex];
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1423 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.reference.id,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1430 — `reference`

```dart
'Key4aa_${dynamicRadioMeditationAudioDataRecord.reference.id}',
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1432 — `reference`

```dart
parameter1: dynamicRadioMeditationAudioDataRecord.trackName,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1441 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.definition,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1486 — `stream`

```dart
MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1488 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1519 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1520 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1533 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList.length,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1537 — `reference`

```dart
final dynamicRadioMeditationAudioDataRecord =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1538 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList[dynamicRadioIndex];
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1552 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.reference.id,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1559 — `reference`

```dart
'Key91c_${dynamicRadioMeditationAudioDataRecord.reference.id}',
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1561 — `reference`

```dart
parameter1: dynamicRadioMeditationAudioDataRecord.trackName,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1570 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.definition,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 2641 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 2683 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_mobile/guided_meditations_mobile_model.dart`

#### Line 28 — `reference`

```dart
List<MeditationAudioDataRecord>? trackDPreviousSnapshot;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 52 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_mobile/guided_meditations_mobile_widget.dart`

#### Line 843 — `stream`

```dart
MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 845 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 854 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 855 — `reference`

```dart
trackDMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 858 — `reference`

```dart
!const ListEquality(MeditationAudioDataRecordDocumentEquality()).equals(trackDMeditationAudioDataRecordList, _model.trackDPreviousSnapshot)) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 891 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 892 — `reference`

```dart
trackDMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 902 — `reference`

```dart
options: trackDMeditationAudioDataRecordList
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1656 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |
