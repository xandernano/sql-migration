# SQL Migration Proposal — Collection 15: Lab uploads + file-backed actuals

**Source audit:** Codebase Audit 1 §3.22, §3.27, Labs Viewer / n8n pipeline  
**Status:** Draft v1  
**Related:** [14-health-markers-unified.md](./14-health-markers-unified.md) (`k: actual` readings)

---

## 0. Scope

Lab values merge into **`health_marker_days.markers[].readings`** ([14](./14-health-markers-unified.md)). The **file** is source of truth for proof; parsed numbers are indexed readings that **point back** to that file.

| Legacy | SQL |
|--------|-----|
| `users/{uid}/labs/{docId}` + Storage file | **`lab_documents`** — metadata + `proof` |
| `users/{uid}/userLabValues/{docId}` (n8n output) | same `lab_documents` row after parse |
| `users/{uid}/biomarker_actual/*` | **`readings`** with `k: actual`, `lab_doc_id` |
| [13](./13-biomarkers-prefs-estimation.md) `lab_panels` | **Dropped** — replaced by `lab_documents` + readings |

**Not duplicated:** parsed marker values live in `health_marker_days` only. `lab_documents` holds file proof + parse status + summary index.

---

## 1. Truth model

```text
lab_documents.proof.storage_path  — canonical proof (Firebase Storage / local file URI)
health_marker_days.readings[]     — k=actual, lab=true, lab_doc_id → document
```

User taps a lab value → open **`lab_documents.proof`** (PDF/image). Reading may carry denormalized `proof.storage_path` for offline; **document row wins** on conflict.

---

## 2. Full JSON — `lab_documents`

One row per upload / parse job.

### 2a. Parsed blood lab (PDF)

```json
{
  "id": "lab_doc_20260618_quest",
  "record_id": "rec_abc123",
  "lab_date": "2026-06-18",
  "uploaded_at": "2026-06-20T14:00:00.000Z",
  "upload_type": "lab",
  "status": "parsed",
  "proof": {
    "storage_path": "users/rec_abc123/labs/lab_doc_20260618_quest/quest_panel.pdf",
    "file_url": "https://storage.googleapis.com/.../quest_panel.pdf",
    "file_name": "quest_panel.pdf",
    "mime": "application/pdf",
    "size_bytes": 284920,
    "sha256": "a1b2c3..."
  },
  "parse": {
    "processed_at": "2026-06-20T14:05:30.000Z",
    "pipeline": "n8n_a66345c6",
    "marker_count": 42,
    "lab_name": "Quest",
    "submission_id": "sub_20260620_001",
    "error": null
  },
  "notes": "Fasting sample",
  "legacy": {
    "firestore_labs_doc_id": "abc123",
    "user_lab_values_doc_id": "2026-06-20T14:05:00.000Z"
  }
}
```

### 2b. Imaging / gene (file-only, no biomarker parse)

```json
{
  "id": "lab_doc_mri_001",
  "record_id": "rec_abc123",
  "lab_date": "2026-05-10",
  "uploaded_at": "2026-05-12T10:00:00.000Z",
  "upload_type": "imaging",
  "status": "parsed",
  "proof": {
    "storage_path": "users/rec_abc123/labs/lab_doc_mri_001/mri_report.pdf",
    "file_url": "https://storage.googleapis.com/.../mri_report.pdf",
    "file_name": "mri_report.pdf",
    "mime": "application/pdf",
    "size_bytes": 1200000,
    "sha256": null
  },
  "parse": {
    "processed_at": "2026-05-12T10:00:00.000Z",
    "pipeline": null,
    "marker_count": 0,
    "lab_name": null,
    "submission_id": null,
    "error": null
  },
  "notes": "Brain MRI — file archive only"
}
```

### 2c. Parse pending / failed

```json
{
  "id": "lab_doc_pending_001",
  "record_id": "rec_abc123",
  "lab_date": null,
  "uploaded_at": "2026-06-25T09:00:00.000Z",
  "upload_type": "lab",
  "status": "parsing",
  "proof": {
    "storage_path": "users/rec_abc123/labs/lab_doc_pending_001/upload.pdf",
    "file_url": "https://...",
    "file_name": "upload.pdf",
    "mime": "application/pdf",
    "size_bytes": 95000,
    "sha256": null
  },
  "parse": {
    "processed_at": null,
    "pipeline": "n8n_a66345c6",
    "marker_count": 0,
    "lab_name": null,
    "submission_id": null,
    "error": null
  },
  "notes": ""
}
```

| `status` | Meaning |
|----------|---------|
| `uploaded` | file stored, parse not started |
| `parsing` | n8n / function running |
| `parsed` | readings written to `health_marker_days` |
| `error` | `parse.error` set; file still viewable |

---

## 3. Readings on `health_marker_days` (lab actuals)

After parse, **append** one reading per marker onto the **`lab_date`** row (and optionally mirror onto `plan_date` if user views “today” with stale lab — app rule).

### 3a. Full example — same day as estimation

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "runs": {
    "morning": {
      "submit_id": "submit_20260625_am",
      "scores": { "overall_bio_age": 41.8, "categories": [] }
    }
  },
  "markers": {
    "vitamin_d": {
      "readings": [
        {
          "k": "estimated",
          "v": 42.5,
          "at": "2026-06-25T07:15:00.000Z",
          "slot": "morning",
          "lab": false,
          "src": "workflow",
          "submit_id": "submit_20260625_am"
        },
        {
          "k": "actual",
          "v": 38.2,
          "at": "2026-06-18T09:00:00.000Z",
          "lab": true,
          "src": "lab",
          "lab_doc_id": "lab_doc_20260618_quest",
          "proof": {
            "storage_path": "users/rec_abc123/labs/lab_doc_20260618_quest/quest_panel.pdf",
            "page": 2,
            "extract_ref": "25-OH Vitamin D"
          },
          "unit": "ng/mL",
          "ranges": { "ideal_lo": 40, "ideal_hi": 60, "clin_lo": 30, "clin_hi": 100 }
        }
      ]
    }
  }
}
```

### 3b. Lab collection day row (`plan_date = lab_date`)

When `lab_date` ≠ estimation day, primary row is **`health_marker_days (record_id, lab_date)`**:

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-18",
  "runs": {},
  "markers": {
    "vitamin_d": {
      "readings": [
        {
          "k": "actual",
          "v": 38.2,
          "at": "2026-06-18T09:00:00.000Z",
          "lab": true,
          "src": "lab",
          "lab_doc_id": "lab_doc_20260618_quest",
          "proof": {
            "storage_path": "users/rec_abc123/labs/lab_doc_20260618_quest/quest_panel.pdf",
            "page": 2,
            "extract_ref": "25-OH Vitamin D"
          },
          "unit": "ng/mL",
          "ranges": { "ideal_lo": 40, "ideal_hi": 60, "clin_lo": 30, "clin_hi": 100 }
        }
      ]
    },
    "hba1c": {
      "readings": [
        {
          "k": "actual",
          "v": 5.4,
          "at": "2026-06-18T09:00:00.000Z",
          "lab": true,
          "src": "lab",
          "lab_doc_id": "lab_doc_20260618_quest",
          "proof": {
            "storage_path": "users/rec_abc123/labs/lab_doc_20260618_quest/quest_panel.pdf",
            "page": 3,
            "extract_ref": "HbA1c"
          },
          "unit": "%",
          "ranges": { "ideal_lo": 4.5, "ideal_hi": 5.3, "clin_lo": 4.0, "clin_hi": 5.6 }
        }
      ]
    }
  },
  "narrative": {},
  "updated_at": "2026-06-20T14:05:30.000Z"
}
```

### 3c. Reading keys (lab actual)

| Key | Required | Notes |
|-----|----------|-------|
| `k` | yes | always `actual` for lab-derived values |
| `v` | yes | parsed numeric value |
| `at` | yes | collection / report time (often `lab_date` noon UTC) |
| `lab` | yes | always `true` |
| `src` | yes | `lab` |
| `lab_doc_id` | yes | FK → `lab_documents.id` |
| `proof.storage_path` | yes* | denorm from document; required on reading for fast UI |
| `proof.page` | no | PDF page for highlight |
| `proof.extract_ref` | no | raw label from OCR |
| `unit`, `ranges` | no | snapshot at parse time |
| `goal`, `program_goal_id` | no | on marker block ([14](./14-health-markers-unified.md)) |

\*Canonical path always on `lab_documents.proof.storage_path`.

---

## 4. Parse pipeline (write contract)

```mermaid
sequenceDiagram
  participant App
  participant Storage
  participant DB as lab_documents
  participant N8n
  participant Days as health_marker_days

  App->>Storage: upload PDF
  App->>DB: insert status=uploaded, proof.storage_path
  App->>N8n: webhook + user_id + lab_doc_id
  N8n->>DB: status=parsing
  N8n->>Storage: read proof file
  N8n->>Days: upsert plan_date=lab_date, append readings k=actual
  N8n->>DB: status=parsed, parse.marker_count
```

1. **Never** store parallel `parsedResults[]` arrays long-term — convert to readings once.
2. **Estimation workflow** may set `lab: true` on `k=estimated` when informed by recent actual — still not ground truth; ground truth remains `k=actual` + `proof`.

---

## 5. UI / coach contracts

| Action | Data |
|--------|------|
| Labs Viewer list | `SELECT * FROM lab_documents WHERE record_id = ? ORDER BY uploaded_at DESC` |
| Open original PDF | `lab_documents.proof.storage_path` or `file_url` |
| Marker detail “View source” | reading.proof → same file (+ optional page) |
| Health Summary / estimation | prefer `k=actual` when present; show estimate alongside |
| Coach biomarker panel | readings where `lab=true`; cite `proof.storage_path` internally |

---

## 6. SQL DDL

```sql
CREATE TABLE lab_documents (
  id            TEXT NOT NULL PRIMARY KEY,
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  lab_date      TEXT,
  uploaded_at   TEXT NOT NULL,
  upload_type   TEXT NOT NULL DEFAULT 'lab' CHECK (upload_type IN ('lab','imaging','gene')),
  status        TEXT NOT NULL DEFAULT 'uploaded' CHECK (status IN ('uploaded','parsing','parsed','error')),
  proof         TEXT NOT NULL DEFAULT '{}',
  parse         TEXT NOT NULL DEFAULT '{}',
  notes         TEXT NOT NULL DEFAULT '',
  legacy        TEXT NOT NULL DEFAULT '{}',
  updated_at    TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_lab_documents_record_uploaded ON lab_documents (record_id, uploaded_at DESC);
CREATE INDEX idx_lab_documents_record_lab_date ON lab_documents (record_id, lab_date DESC);
CREATE INDEX idx_lab_documents_status ON lab_documents (record_id, status);

-- health_marker_days: see [14](./14-health-markers-unified.md)
-- readings reference lab_documents.id via lab_doc_id + proof.storage_path
```

**Drop:** `lab_panels` from [13](./13-biomarkers-prefs-estimation.md).

---

## 7. Legacy import

| Legacy | Target |
|--------|--------|
| `labs/{docId}` | `lab_documents` — `proof.storage_path`, `upload_type`, `status` |
| `userLabValues/{docId}` | merge into same doc id if linked; `output.biomarkers[]` → readings |
| `biomarker_actual` parallel arrays | one `lab_documents` synthetic + readings on `date` |
| `parsedResults` on labs doc | readings only; strip from document after import |
| `syncedToBiomarkerActual` | implied when `status=parsed` |

**userLabValues pending doc:** `lab_documents` with `status=parsing`, no readings yet.

---

## 8. SQL audit

| Issue | Fix |
|-------|-----|
| Values without file proof | every `k=actual` requires `lab_doc_id` + `proof.storage_path` |
| Duplicate storage (userLabValues + labs + biomarker_actual) | one document + readings |
| `panel_id` from v13 | renamed `lab_doc_id` |
| Imaging uploads mixed with blood | `upload_type`; readings only when `lab` |
| Estimation vs actual same day | multiple `readings[]` same marker ([14](./14-health-markers-unified.md)) |

---

## 9. App adapter

| SQL | Firestore |
|-----|-----------|
| `lab_documents.proof.storage_path` | `fileStoragePath` |
| `lab_documents.lab_date` | `labDate` |
| `reading.lab_doc_id` | `labs` doc id or `userLabValues` doc id |
| `reading.proof.extract_ref` | OCR marker name |

---

## 10. Next (audit order)

| # | Collection |
|---|------------|
| 16 | Coach hub (unified deliverables) | [16-coach-hub.md](./16-coach-hub.md) |

---

*End of collection 15 (v1).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
