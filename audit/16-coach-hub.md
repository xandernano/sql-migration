# Code audit mirror — 16-coach-hub.md

Canonical copy embedded in [16-coach-hub.md](./16-coach-hub.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `16-coach`

- **SQL target:** `coach_items, coach_templates`
- **Repository:** `CoachHubRepository`
- **References:** 76 lines in 9 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM coach_items WHERE record_id = ? ORDER BY assigned_at DESC
```

**Write:**
```sql
INSERT OR REPLACE coach_items ...
```

**Dart watch:** `coachHubRepo.watchItems(recordId, kind: optional)`  
**Dart write:** `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake`  
**Cache (read):** L2 member items; L3 coach templates pulled by coach_user_id  
**Cache (write):** L2; template cache L3 invalidate on hasUpdate flag

**Efficiency:** Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates.

#### `lib/backend/backend.dart`

#### Line 13496 — `stream`

```dart
/// Functions to query CoachRecommendationsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13497 — `stream`

```dart
Future<int> queryCoachRecommendationsRecordCount({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13503 — `stream`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13508 — `stream`

```dart
Stream<List<CoachRecommendationsRecord>> queryCoachRecommendationsRecord({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13515 — `stream`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13516 — `stream`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13522 — `reference`

```dart
Future<List<CoachRecommendationsRecord>> queryCoachRecommendationsRecordOnce({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13529 — `collection_ref`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13530 — `reference`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13535 — `reference`

```dart
Future<FFFirestorePage<CoachRecommendationsRecord>>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13536 — `reference`

```dart
queryCoachRecommendationsRecordPage({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13542 — `reference`

```dart
required PagingController<DocumentSnapshot?, CoachRecommendationsRecord>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13547 — `collection_ref`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13548 — `reference`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13560 — `reference`

```dart
?.listen((List<CoachRecommendationsRecord> data) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/backend/schema/coach_recommendations_record.dart`

#### Line 10 — `reference`

```dart
class CoachRecommendationsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 11 — `reference`

```dart
CoachRecommendationsRecord._(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 55 — `stream`

```dart
static Stream<CoachRecommendationsRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 57 — `stream`

```dart
ref.snapshots().map((s) => CoachRecommendationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 59 — `stream`

```dart
static Future<CoachRecommendationsRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 61 — `stream`

```dart
ref.get().then((s) => CoachRecommendationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 63 — `stream`

```dart
static CoachRecommendationsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 64 — `stream`

```dart
CoachRecommendationsRecord._(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 69 — `get`

```dart
static CoachRecommendationsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id; prefer watch over repeated get() |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 73 — `reference`

```dart
CoachRecommendationsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 77 — `reference`

```dart
'CoachRecommendationsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 84 — `reference`

```dart
other is CoachRecommendationsRecord &&
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 88 — `schema_helper`

```dart
Map<String, dynamic> createCoachRecommendationsRecordData({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `Schema glue only — wire `CoachHubRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 106 — `reference`

```dart
class CoachRecommendationsRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 107 — `reference`

```dart
implements Equality<CoachRecommendationsRecord> {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 108 — `reference`

```dart
const CoachRecommendationsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 111 — `reference`

```dart
bool equals(CoachRecommendationsRecord? e1, CoachRecommendationsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 119 — `reference`

```dart
int hash(CoachRecommendationsRecord? e) =>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 123 — `reference`

```dart
bool isValidKey(Object? o) => o is CoachRecommendationsRecord;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/backend/schema/recommended_lab_record.dart`

#### Line 65 — `stream`

```dart
? parent.collection('recommended_labs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 69 — `stream`

```dart
parent.collection('recommended_labs').doc(id);
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/classes_tab.dart`

#### Line 835 — `add`

```dart
await FirebaseFirestore.instance.collection('programs').add({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; template cache L3 invalidate on hasUpdate flag |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 865 — `stream`

```dart
.collection('programs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1027 — `stream`

```dart
.collection('programs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 12477 — `collection_ref`

```dart
.collection('protocols');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 12489 — `stream`

```dart
.collection('protocolAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13278 — `collection_ref`

```dart
.collection('programs');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13289 — `stream`

```dart
.collection('programAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13597 — `collection_ref`

```dart
.collection('intakeForms');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13608 — `stream`

```dart
.collection('intakeResponses');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 14630 — `set`

```dart
.collection('coachNotes')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; template cache L3 invalidate on hasUpdate flag |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 1628 — `collection_ref`

```dart
.collection('protocolAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1632 — `collection_ref`

```dart
.collection('programAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1634 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('protocols');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1636 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('programs');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1638 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeForms');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1640 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeResponses');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 2719 — `stream`

```dart
.collection('coachNotes')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/chat/chat_main/chat_main_widget.dart`

#### Line 3587 — `stream`

```dart
StreamBuilder<List<CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3588 — `stream`

```dart
stream: queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3610 — `reference`

```dart
List<CoachRecommendationsRecord> columnCoachRecommendationsRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3611 — `reference`

```dart
if (columnCoachRecommendationsRecordList.isEmpty) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3617 — `reference`

```dart
children: List.generate(columnCoachRecommendationsRecordList.length, (columnIndex) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3618 — `reference`

```dart
final columnCoachRecommendationsRecord = columnCoachRecommendationsRecordList[columnIndex];
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3658 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/diet/diet_supplement_plan/diet_supplement_plan_widget.dart`

#### Line 583 — `stream`

```dart
CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 585 — `stream`

```dart
queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 620 — `reference`

```dart
List<CoachRecommendationsRecord>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 621 — `reference`

```dart
columnCoachRecommendationsRecordList =
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 630 — `reference`

```dart
columnCoachRecommendationsRecordList
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 633 — `reference`

```dart
final columnCoachRecommendationsRecord =
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 634 — `reference`

```dart
columnCoachRecommendationsRecordList[
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 699 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 725 — `reference`

```dart
columnCoachRecommendationsRecord.dose.toString(),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 743 — `reference`

```dart
columnCoachRecommendationsRecord.mU,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/overview/health/biomarker_estimation/health_order_labs/health_order_labs_widget.dart`

#### Line 553 — `stream`

```dart
StreamBuilder<List<CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 554 — `stream`

```dart
stream: queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 576 — `reference`

```dart
List<CoachRecommendationsRecord> columnCoachRecommendationsRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 580 — `reference`

```dart
children: List.generate(columnCoachRecommendationsRecordList.length, (columnIndex) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 581 — `reference`

```dart
final columnCoachRecommendationsRecord = columnCoachRecommendationsRecordList[columnIndex];
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 621 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |
