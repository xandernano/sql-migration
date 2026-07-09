# SQL Migration Proposal — Collection 14: Unified health markers (estimated + tracked)

**Source audit:** Codebase Audit 1 §3.21–3.25  
**Status:** Draft v2 — lab readings link to file proof ([15](./15-lab-documents.md))
**Supersedes:** [13](./13-biomarkers-prefs-estimation.md) §2 marker shape → **`health_marker_days`**  
**Related:** [03-program-data.md](./03-program-data.md) (goals), [13](./13-biomarkers-prefs-estimation.md) (prefs, catalogs, labs)

---

## 0. Scope

One **truth model** for every measurable marker — workflow estimates, manual tracker entries, lab actuals, wearables.

| Legacy | Unified |
|--------|---------|
| `user_biomarkers/*` (estimated) | `health_marker_days.markers[].readings` with `k: estimated` |
| `healthMetrics/{id}/entries/{date}` (manual) | same blob with `k: manual` |
| `biomarker_actual` / lab uploads | `k: actual`, `lab: true`, `lab_doc_id` + file `proof` — [15](./15-lab-documents.md) |
| `healthSummaryScores` | `health_marker_days.runs.{slot}.scores` |
| Separate `isEstimated` flag | explicit **`k`** (kind) on every reading |

**Rule:** same `marker_id`, same `plan_date` → **multiple readings** allowed (e.g. estimated morning + lab actual same day).

---

## 1. Identity

```text
marker_id     — stable key (catalog_biomarkers.id OR health_metric_definitions.id)
plan_date     — local calendar day
time_slot     — morning | afternoon | evening | night (workflow runs only)
reading.k     — estimated | actual | manual | wearable
```

Custom tracker metrics (`weight`, `mood`) use `health_metric_definitions.id`. When mappable to catalog (`vitamin_d`), use **catalog id** so estimation + tracker + labs share one key.

---

## 2. `health_metric_definitions` (tracker catalog)

Replaces `healthMetrics/{metricId}` metadata docs (not daily values).

```json
{
  "id": "weight",
  "record_id": "rec_abc123",
  "name": "Weight",
  "category": "physical",
  "data_type": "number",
  "unit": "lb",
  "min_value": 80,
  "max_value": 400,
  "step": 0.1,
  "is_custom": false,
  "is_default": true,
  "catalog_marker_id": null,
  "tracking_interval": "daily",
  "goal": {
    "target_value": 165,
    "target_date": "2026-09-01",
    "goal_type": "decrease",
    "program_goal_id": null
  },
  "created_at": "2026-01-01T00:00:00.000Z",
  "updated_at": "2026-06-25T08:00:00.000Z"
}
```

**Biomarker-linked metric** (optional bridge):

```json
{
  "id": "vitamin_d_tracker",
  "record_id": "rec_abc123",
  "name": "Vitamin D",
  "category": "biomarker",
  "data_type": "number",
  "unit": "ng/mL",
  "catalog_marker_id": "vitamin_d",
  "is_custom": false,
  "goal": {
    "target_value": 50,
    "target_date": "2026-12-01",
    "goal_type": "increase",
    "program_goal_id": "e2f3a4b5-c6d7-8901-ef23-456789012345"
  }
}
```

Daily values **do not** live here — only schema + goal. Values → `health_marker_days`.

---

## 3. `health_marker_days` (unified daily blob)

**PK:** `(record_id, plan_date)` — one row per user per day.

### 3a. Full JSON — estimated + lab + manual same day

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",

  "runs": {
    "morning": {
      "submit_id": "submit_20260625_am",
      "computed_at": "2026-06-25T07:15:00.000Z",
      "workflow_version": "2",
      "scores": {
        "overall_bio_age": 41.8,
        "range_in_ideal_pct": 68.5,
        "categories": [
          { "id": "vitamins-antioxidants", "t": "bg", "s": 72, "ba": 40.1, "td": 2 },
          { "id": "genomic-instability", "t": "cs", "s": 68, "ba": 43.2 }
        ]
      }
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
          "at": "2026-06-20T14:00:00.000Z",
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
      ],
      "goal": {
        "target": 50,
        "program_goal_id": null,
        "metric_def_id": "vitamin_d_tracker"
      },
      "highlights": {
        "imp": [["sun_exposure", 8.2], ["supplementation", 12.5]]
      }
    },

    "hba1c": {
      "readings": [
        {
          "k": "estimated",
          "v": 5.4,
          "at": "2026-06-25T07:15:00.000Z",
          "slot": "morning",
          "lab": true,
          "src": "workflow",
          "submit_id": "submit_20260625_am",
          "note": "estimate informed by lab"
        },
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
          "unit": "%"
        }
      ],
      "goal": null
    },

    "weight": {
      "readings": [
        {
          "k": "manual",
          "v": 172.4,
          "at": "2026-06-25T08:30:00.000Z",
          "lab": false,
          "src": "tracker",
          "metric_def_id": "weight",
          "notes": "Morning fasted"
        }
      ],
      "goal": {
        "target": 165,
        "goal_type": "decrease",
        "metric_def_id": "weight",
        "program_goal_id": null
      }
    },

    "resting_hr": {
      "readings": [
        {
          "k": "wearable",
          "v": 58,
          "at": "2026-06-25T07:00:00.000Z",
          "lab": false,
          "src": "oura",
          "device_id": "oura"
        },
        {
          "k": "manual",
          "v": 60,
          "at": "2026-06-25T08:00:00.000Z",
          "lab": false,
          "src": "tracker",
          "metric_def_id": "resting_hr"
        }
      ],
      "goal": null
    }
  },

  "narrative": {
    "summary": "Vitamin D estimate up; weight tracking on plan.",
    "changes": "Estimate +8% vs prior morning run.",
    "recommendations": "Continue D3; lab confirms direction.",
    "highlighted_names": ["vitamin_d", "weight"]
  },

  "updated_at": "2026-06-25T08:30:00.000Z"
}
```

### 3b. Reading object keys

| Key | Required | Meaning |
|-----|----------|---------|
| `k` | yes | `estimated` \| `actual` \| `manual` \| `wearable` |
| `v` | yes | numeric or string (mood, enum metrics) |
| `at` | yes | ISO timestamp of reading |
| `lab` | yes | `true` = lab-backed (actual panel or lab-informed estimate) |
| `src` | yes | `workflow` \| `lab` \| `tracker` \| `oura` \| `apple_health` \| `import` |
| `slot` | no | `morning`…`night` — for estimated circadian markers |
| `submit_id` | no | workflow run id (`k=estimated`) |
| `panel_id` | no | → **`lab_doc_id`** — [15](./15-lab-documents.md) |
| `proof` | no | `{ storage_path, page?, extract_ref? }` — file source of truth |
| `unit`, `ranges` | no | snapshot on lab actuals |
| `metric_def_id` | no | → `health_metric_definitions.id` when logged via tracker |
| `device_id` | no | wearable integration key |
| `notes` | no | user context |

**`k=estimated` always has `lab: false`** unless workflow explicitly marks lab-informed (then `lab: true` + note). **`k=actual` from lab always `lab: true`.**

### 3c. Goal block (per marker, optional)

| Field | Purpose |
|-------|---------|
| `target` | target value |
| `goal_type` | `increase` \| `decrease` \| `maintain` |
| `metric_def_id` | tracker definition |
| `program_goal_id` | → [03](./03-program-data.md) `goals[].id` for scorecard |

App compares `v` from preferred reading vs `goal.target` for progress UI.

### 3d. Display priority (app)

```text
same plan_date, same marker_id:
  1. k=actual + lab=true (newest at)
  2. k=manual (newest at)
  3. k=wearable (newest at)
  4. k=estimated for matching slot (or latest slot)
```

Estimation UI may show **both** estimated and actual side-by-side when both exist.

---

## 4. Write paths

| Event | Action |
|-------|--------|
| n8n / workflow batch | Upsert `runs.{slot}` + append/replace `readings` where `k=estimated` for that `submit_id` |
| User logs weight | Upsert `markers.weight.readings` append `k=manual` |
| Lab panel parsed | Insert `lab_documents` + upsert `readings` `k=actual` on `lab_date` — [15](./15-lab-documents.md) |
| Wearable sync | Append `k=wearable` on sleep/wake day |
| Goal edit | Update `health_metric_definitions.goal` + mirror `markers.{id}.goal` on day row optional cache |

**Bulk estimates:** workflow writes thousands of `{ k: estimated, v, slot, submit_id }` into `markers` in one transaction — no per-marker docs.

---

## 5. Full JSON — estimation-only day (condensed)

Thousands of markers, sparse flags:

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-26",
  "runs": {
    "morning": {
      "submit_id": "submit_20260626_am",
      "computed_at": "2026-06-26T07:10:00.000Z",
      "workflow_version": "2",
      "scores": {
        "overall_bio_age": 41.5,
        "range_in_ideal_pct": 70.0,
        "categories": []
      }
    }
  },
  "markers": {
    "vitamin_d": {
      "readings": [{ "k": "estimated", "v": 43.1, "at": "2026-06-26T07:10:00.000Z", "slot": "morning", "lab": false, "src": "workflow", "submit_id": "submit_20260626_am" }]
    },
    "glucose_fasting": {
      "readings": [{ "k": "estimated", "v": 92, "at": "2026-06-26T07:10:00.000Z", "slot": "morning", "lab": false, "src": "workflow", "submit_id": "submit_20260626_am" }]
    }
  },
  "narrative": {},
  "updated_at": "2026-06-26T07:10:00.000Z"
}
```

Omit empty `goal`, `highlights` keys. Category array still holds all 33 ids in production (truncated above).

---

## 6. SQL DDL

```sql
CREATE TABLE health_metric_definitions (
  id                  TEXT NOT NULL,
  record_id           TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  name                TEXT NOT NULL,
  category            TEXT NOT NULL DEFAULT 'general',
  data_type           TEXT NOT NULL DEFAULT 'number',
  unit                TEXT NOT NULL DEFAULT '',
  min_value           REAL,
  max_value           REAL,
  step                REAL,
  is_custom           INTEGER NOT NULL DEFAULT 0,
  is_default          INTEGER NOT NULL DEFAULT 0,
  catalog_marker_id   TEXT REFERENCES catalog_biomarkers(id),
  tracking_interval   TEXT NOT NULL DEFAULT 'daily',
  goal                TEXT,
  created_at          TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at          TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, id)
);

CREATE INDEX idx_health_metric_defs_catalog ON health_metric_definitions (catalog_marker_id);

-- Unified daily marker state (replaces health_estimation_days + healthMetrics entries)
CREATE TABLE health_marker_days (
  record_id    TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date    TEXT NOT NULL,
  runs         TEXT NOT NULL DEFAULT '{}',
  markers      TEXT NOT NULL DEFAULT '{}',
  narrative    TEXT NOT NULL DEFAULT '{}',
  updated_at   TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);

CREATE INDEX idx_health_marker_days_updated ON health_marker_days (record_id, updated_at DESC);
```

`lab_documents` ([15](./15-lab-documents.md)), `catalog_biomarkers`, `user_preferences` — see linked docs.

---

## 7. Legacy import

| Legacy | Target |
|--------|--------|
| `user_biomarkers` doc | `markers.{id}.readings[]` with `k=estimated` |
| `healthMetrics/{id}` | `health_metric_definitions` row |
| `healthMetrics/{id}/entries/{date}` | `markers.{id}.readings[]` with `k=manual` |
| `healthSummaryScores/{date}` | `runs.morning.scores` (or infer slot) |
| `labs/*`, `userLabValues`, `biomarker_actual` | `lab_documents` + readings `k=actual` — [15](./15-lab-documents.md) |
| `markerName` display strings | map → `catalog_biomarkers.id` |

---

## 8. Query patterns

| Use case | Approach |
|----------|----------|
| Health Summary scores | `json_extract(runs, '$.morning.scores')` |
| Today's weight | `markers.weight.readings` filter `k=manual` |
| Vitamin D estimate vs lab | same `markers.vitamin_d.readings` — two elements |
| All lab-backed today | scan `markers.*.readings` where `lab=1` |
| Tracker grid | join `health_metric_definitions` + extract reading for `plan_date` |
| Goal progress | `goal.target` vs preferred reading `v` |

---

## 9. Cross-doc updates

| Doc | Change |
|-----|--------|
| [13](./13-biomarkers-prefs-estimation.md) | `health_estimation_days` → **`health_marker_days`**; flat `markers` map → **`readings[]` model** (v2) |

---

## 10. Next (audit order)

| # | Collection |
|---|------------|
| 15 | Lab uploads + file-backed actuals — [15-lab-documents.md](./15-lab-documents.md) |

---

*End of collection 14 (v1).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
