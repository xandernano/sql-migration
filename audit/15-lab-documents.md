# Code audit mirror — 15-lab-documents.md

Canonical copy embedded in [15-lab-documents.md](./15-lab-documents.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `15-labs`

- **SQL target:** `lab_documents`
- **Repository:** `LabDocumentsRepository`
- **References:** 105 lines in 7 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM lab_documents WHERE record_id = ? ORDER BY uploaded_at DESC
```

**Write:**
```sql
INSERT OR REPLACE lab_documents ...
```

**Dart watch:** `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)`  
**Dart write:** `labRepo.insertUpload(...); labRepo.mergeParsedResults(...)`  
**Cache (read):** L2; L4 while status='parsing'  
**Cache (write):** L2; file bytes on disk not in SQL BLOB

**Efficiency:** Merge labs + userLabValues + biomarker_actual lab rows into lab_documents.

#### `lib/backend/backend.dart`

#### Line 13580 — `stream`

```dart
/// Functions to query OrderLabsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13581 — `stream`

```dart
Future<int> queryOrderLabsRecordCount({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13586 — `stream`

```dart
OrderLabsRecord.collection,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13591 — `stream`

```dart
Stream<List<OrderLabsRecord>> queryOrderLabsRecord({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13597 — `stream`

```dart
OrderLabsRecord.collection,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13598 — `stream`

```dart
OrderLabsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13604 — `reference`

```dart
Future<List<OrderLabsRecord>> queryOrderLabsRecordOnce({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13610 — `schema_helper`

```dart
OrderLabsRecord.collection,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13611 — `reference`

```dart
OrderLabsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13616 — `reference`

```dart
Future<FFFirestorePage<OrderLabsRecord>> queryOrderLabsRecordPage({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13621 — `reference`

```dart
required PagingController<DocumentSnapshot?, OrderLabsRecord> controller,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13625 — `schema_helper`

```dart
OrderLabsRecord.collection,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13626 — `reference`

```dart
OrderLabsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13638 — `reference`

```dart
(page.dataStream)?.listen((List<OrderLabsRecord> data) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/backend/schema/lab_upload_record.dart`

#### Line 13 — `reference`

```dart
class LabUploadRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 14 — `reference`

```dart
LabUploadRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 110 — `stream`

```dart
? parent.collection('labs')
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 114 — `stream`

```dart
parent.collection('labs').doc(id);
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 116 — `stream`

```dart
static Stream<LabUploadRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 117 — `stream`

```dart
ref.snapshots().map((s) => LabUploadRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 119 — `stream`

```dart
static Future<LabUploadRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 120 — `stream`

```dart
ref.get().then((s) => LabUploadRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 122 — `stream`

```dart
static LabUploadRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 123 — `stream`

```dart
LabUploadRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 128 — `stream`

```dart
static LabUploadRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 132 — `reference`

```dart
LabUploadRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 136 — `reference`

```dart
'LabUploadRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 143 — `reference`

```dart
other is LabUploadRecord &&
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 147 — `schema_helper`

```dart
Map<String, dynamic> createLabUploadRecordData({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 183 — `reference`

```dart
class LabUploadRecordDocumentEquality implements Equality<LabUploadRecord> {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 184 — `reference`

```dart
const LabUploadRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 187 — `reference`

```dart
bool equals(LabUploadRecord? e1, LabUploadRecord? e2) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 201 — `reference`

```dart
int hash(LabUploadRecord? e) => Object.hashAll([
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 215 — `reference`

```dart
bool isValidKey(Object? o) => o is LabUploadRecord;
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/backend/schema/order_labs_record.dart`

#### Line 10 — `reference`

```dart
class OrderLabsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 11 — `reference`

```dart
OrderLabsRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 116 — `stream`

```dart
static Stream<OrderLabsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 117 — `stream`

```dart
ref.snapshots().map((s) => OrderLabsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 119 — `stream`

```dart
static Future<OrderLabsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 120 — `stream`

```dart
ref.get().then((s) => OrderLabsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 122 — `stream`

```dart
static OrderLabsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 123 — `stream`

```dart
OrderLabsRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 128 — `stream`

```dart
static OrderLabsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 132 — `reference`

```dart
OrderLabsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 136 — `reference`

```dart
'OrderLabsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 143 — `reference`

```dart
other is OrderLabsRecord &&
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 147 — `schema_helper`

```dart
Map<String, dynamic> createOrderLabsRecordData({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 173 — `reference`

```dart
class OrderLabsRecordDocumentEquality implements Equality<OrderLabsRecord> {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 174 — `reference`

```dart
const OrderLabsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 177 — `reference`

```dart
bool equals(OrderLabsRecord? e1, OrderLabsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 191 — `reference`

```dart
int hash(OrderLabsRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 204 — `reference`

```dart
bool isValidKey(Object? o) => o is OrderLabsRecord;
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/backend/schema/recommended_lab_record.dart`

#### Line 12 — `reference`

```dart
class RecommendedLabRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 13 — `reference`

```dart
RecommendedLabRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 71 — `stream`

```dart
static Stream<RecommendedLabRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 72 — `stream`

```dart
ref.snapshots().map((s) => RecommendedLabRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 74 — `stream`

```dart
static Future<RecommendedLabRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 75 — `stream`

```dart
ref.get().then((s) => RecommendedLabRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 77 — `stream`

```dart
static RecommendedLabRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 78 — `stream`

```dart
RecommendedLabRecord._(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 83 — `stream`

```dart
static RecommendedLabRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 87 — `reference`

```dart
RecommendedLabRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 91 — `reference`

```dart
'RecommendedLabRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 98 — `reference`

```dart
other is RecommendedLabRecord &&
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 102 — `schema_helper`

```dart
Map<String, dynamic> createRecommendedLabRecordData({
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 122 — `reference`

```dart
class RecommendedLabRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 123 — `reference`

```dart
implements Equality<RecommendedLabRecord> {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 124 — `reference`

```dart
const RecommendedLabRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 127 — `reference`

```dart
bool equals(RecommendedLabRecord? e1, RecommendedLabRecord? e2) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 137 — `reference`

```dart
int hash(RecommendedLabRecord? e) => Object.hashAll([
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 146 — `reference`

```dart
bool isValidKey(Object? o) => o is RecommendedLabRecord;
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/pages/overview/health/biomarker_estimation/health_order_labs/health_order_labs_widget.dart`

#### Line 965 — `stream`

```dart
StreamBuilder<List<OrderLabsRecord>>(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 966 — `stream`

```dart
stream: queryOrderLabsRecord(),
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 982 — `reference`

```dart
List<OrderLabsRecord> columnOrderLabsRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 986 — `reference`

```dart
children: List.generate(columnOrderLabsRecordList.length, (columnIndex) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 987 — `reference`

```dart
final columnOrderLabsRecord = columnOrderLabsRecordList[columnIndex];
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1013 — `reference`

```dart
columnOrderLabsRecord.labName,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1025 — `reference`

```dart
columnOrderLabsRecord.description,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1077 — `reference`

```dart
columnOrderLabsRecord.tokenCost,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1123 — `reference`

```dart
final bms = columnOrderLabsRecord.biomarkers.toList();
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1159 — `reference`

```dart
await launchURL(columnOrderLabsRecord.orderLink);
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/pages/overview/health/lab_results_detail/lab_results_detail_widget.dart`

#### Line 36 — `collection_ref`

```dart
.collection('userLabValues')
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### `lib/tool_comps/labs_viewer_tool/labs_viewer_tool_widget.dart`

#### Line 296 — `reference`

```dart
final docRef = LabUploadRecord.createDoc(userRef);
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 309 — `set`

```dart
await docRef.set(createLabUploadRecordData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.insertUpload(...); labRepo.mergeParsedResults(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; file bytes on disk not in SQL BLOB |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 323 — `reference`

```dart
final docRef = LabUploadRecord.createDoc(userRef);
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 346 — `set`

```dart
await docRef.set(createLabUploadRecordData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.insertUpload(...); labRepo.mergeParsedResults(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; file bytes on disk not in SQL BLOB |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 945 — `stream`

```dart
stream: LabUploadRecord.collection(userRef)
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1002 — `stream`

```dart
stream: userRef.collection('userLabValues').snapshots(),
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1520 — `stream`

```dart
double _orderLabEffectivePrice(OrderLabsRecord r, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1527 — `stream`

```dart
return StreamBuilder<List<OrderLabsRecord>>(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1528 — `stream`

```dart
stream: queryOrderLabsRecord(),
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1549 — `reference`

```dart
bool matches(OrderLabsRecord r) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1755 — `reference`

```dart
int _compareOrderLabs(OrderLabsRecord a, OrderLabsRecord b, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1785 — `reference`

```dart
Widget _buildTotalWellnessSection(List<OrderLabsRecord> labs, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1855 — `reference`

```dart
/// Splits [OrderLabsRecord.bms] on commas; falls back to [biomarkers] or comma-split [description].
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1856 — `reference`

```dart
List<String> _orderLabBiomarkerList(OrderLabsRecord r) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 1881 — `reference`

```dart
OrderLabsRecord r,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2000 — `reference`

```dart
Widget _buildTotalWellnessHeroCard(OrderLabsRecord r, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2118 — `reference`

```dart
OrderLabsRecord r,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2168 — `reference`

```dart
Widget _buildOrderLabCatalogCard(OrderLabsRecord r, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2336 — `reference`

```dart
Map<String, OrderLabsRecord> byId,
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2492 — `reference`

```dart
Map<String, OrderLabsRecord> byId, bool hasPro) {
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.getDocument(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2868 — `set`

```dart
await RecommendedLabRecord.createDoc(userRef).set(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.insertUpload(...); labRepo.mergeParsedResults(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; file bytes on disk not in SQL BLOB |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2869 — `schema_helper`

```dart
createRecommendedLabRecordData(
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `Schema glue only — wire `LabDocumentsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |

#### Line 2900 — `stream`

```dart
stream: RecommendedLabRecord.collection(userRef).snapshots(),
```

| | |
|---|---|
| **Repository** | `LabDocumentsRepository` |
| **SQL tables** | `lab_documents` |
| **Dart swap** | `labRepo.watchDocuments(recordId); labRepo.watchParsingStatus(docId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; L4 while status='parsing' → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge labs + userLabValues + biomarker_actual lab rows into lab_documents. |
