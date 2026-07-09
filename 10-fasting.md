# SQL Migration Proposal — Collection 10: Fasting (live timer + sessions)

**Source audit:** Codebase Audit 1 §3.5  
**Status:** Draft v2 — full JSON + scorecard linkage  
**Related:** [03-program-data.md](./03-program-data.md) (`fastings[]` on program day)

---

## 0. Scope

| Layer | Role |
|-------|------|
| **03 program day** | Scheduled fasting windows (`fastings[]`) + scorecard `completed` |
| **10 fasting tracker** | Live timer + actual sessions — **feeds** scorecard when linkage fields are set |

Legacy `diet_Fasts/*` and nested `fasting/sessions/history/*` paths are dropped.

---

## 1. Problems fixed

| Today | Fix |
|-------|-----|
| Sessions disconnected from program `fastings[].id` | Every session carries `program_fasting_id` + `plan_date` |
| No machine-readable “met target” hint | `actual_hours`, `required_hours`, `status` on session |
| Active timer has no program context | Active state mirrors same linkage fields |
| Many nested Firestore docs | `fasting_active` (1 row) + `fasting_sessions` (flat) |
| Scorecard completion is manual only | App: if session `status=completed` + ids match → flip `fastings[].completed` |

---

## 2. Storage model

```text
fasting_active          — 0..1 row per record_id (timer running now)
fasting_sessions        — 1 row per completed/abandoned session
fasting_day_rollups     — optional 1 row per plan_date (cached sums for charts)
```

**Scorecard rule (app, not SQL):** when a `fasting_sessions` row has `program_fasting_id`, `plan_date`, `status: "completed"`, and `actual_hours >= required_hours`, update the matching [03](./03-program-data.md) `fastings[]` item (`completed`, `completed_at`, `alignment_score` from `actual_hours / required_hours`).

---

## 3. Full JSON — `fasting_active`

One document. Updated on start/stop. Nullable fields when idle.

```json
{
  "record_id": "rec_abc123",
  "status": "active",
  "plan_date": "2026-06-25",
  "program_fasting_id": "a7b8c9d0-e1f2-3456-0123-567890123456",
  "fast_type": "sixteenEight",
  "mode": "fasting",
  "started_at": "2026-06-24T20:00:00.000Z",
  "target_end_at": "2026-06-25T12:00:00.000Z",
  "required_hours": 16.0,
  "eating_window_hours": null,
  "updated_at": "2026-06-24T20:00:05.000Z"
}
```

**Idle** (no fast running):

```json
{
  "record_id": "rec_abc123",
  "status": "idle",
  "plan_date": null,
  "program_fasting_id": null,
  "fast_type": "sixteenEight",
  "mode": "fasting",
  "started_at": null,
  "target_end_at": null,
  "required_hours": null,
  "eating_window_hours": null,
  "updated_at": "2026-06-25T18:30:00.000Z"
}
```

| Field | Purpose |
|-------|---------|
| `status` | `idle` \| `active` \| `eating_window` |
| `plan_date` | Local calendar day the fast **counts toward** (usually day fast ends) |
| `program_fasting_id` | UUID from `program_days.fastings[].id` — **scorecard join key** |
| `required_hours` | Copied from program `fasting_hours` or item target when user starts from schedule |
| `target_end_at` | `started_at + required_hours` — UI countdown |
| `eating_window_hours` | Only when `mode` is `eating_window` |

---

## 4. Full JSON — `fasting_sessions`

One row per finished (or abandoned) fast. `id` = UUID or start millis.

```json
{
  "id": "sess_20260625_2000",
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "program_fasting_id": "a7b8c9d0-e1f2-3456-0123-567890123456",
  "status": "completed",
  "fast_type": "sixteenEight",
  "mode": "fasting",
  "started_at": "2026-06-24T20:00:00.000Z",
  "ended_at": "2026-06-25T12:05:00.000Z",
  "actual_hours": 16.08,
  "required_hours": 16.0,
  "met_target": true,
  "eating_window_hours": null,
  "created_at": "2026-06-25T12:05:12.000Z"
}
```

**Ad-hoc fast** (not tied to program slot — still counts for day rollup, not scorecard):

```json
{
  "id": "sess_adhoc_001",
  "record_id": "rec_abc123",
  "plan_date": "2026-06-26",
  "program_fasting_id": null,
  "status": "completed",
  "fast_type": "eighteenSix",
  "mode": "fasting",
  "started_at": "2026-06-25T18:00:00.000Z",
  "ended_at": "2026-06-26T12:00:00.000Z",
  "actual_hours": 18.0,
  "required_hours": 18.0,
  "met_target": true,
  "eating_window_hours": null,
  "created_at": "2026-06-26T12:00:30.000Z"
}
```

**Abandoned** (no scorecard flip):

```json
{
  "id": "sess_abandoned_001",
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "program_fasting_id": "a7b8c9d0-e1f2-3456-0123-567890123456",
  "status": "abandoned",
  "fast_type": "sixteenEight",
  "mode": "fasting",
  "started_at": "2026-06-24T20:00:00.000Z",
  "ended_at": "2026-06-25T06:00:00.000Z",
  "actual_hours": 10.0,
  "required_hours": 16.0,
  "met_target": false,
  "eating_window_hours": null,
  "created_at": "2026-06-25T06:00:00.000Z"
}
```

| Field | Scorecard use |
|-------|----------------|
| `program_fasting_id` | Match `fastings[].id` on same `plan_date` |
| `plan_date` | Match program day |
| `status` | Only `completed` eligible |
| `met_target` | `actual_hours >= required_hours` — app sets on save |
| `actual_hours` | Progress / `alignment_score` input |
| `required_hours` | Denormalized target at session start |

---

## 5. Full JSON — `fasting_day_rollups` (optional cache)

One row per `(record_id, plan_date)`. Rebuilt from sessions; powers weekly chart without scanning all history.

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "total_fasting_hours": 16.08,
  "session_count": 1,
  "completed_program_slots": ["a7b8c9d0-e1f2-3456-0123-567890123456"],
  "updated_at": "2026-06-25T12:05:12.000Z"
}
```

`completed_program_slots` — list of `program_fasting_id` values with a `completed` + `met_target` session that day. App can diff against program `fastings[]` to find gaps.

---

## 6. Scorecard cross-talk (03 ↔ 10)

**Program day excerpt** ([03](./03-program-data.md)):

```json
"fastings": [
  {
    "id": "a7b8c9d0-e1f2-3456-0123-567890123456",
    "start_time": "8:00 PM",
    "stop_time": "8:00 AM",
    "completed": false,
    "completed_at": null,
    "completion_issues": null,
    "completion_notes": null,
    "alignment_score": null
  }
]
```

**After session completes** (app writes both stores):

```json
"fastings": [
  {
    "id": "a7b8c9d0-e1f2-3456-0123-567890123456",
    "start_time": "8:00 PM",
    "stop_time": "8:00 AM",
    "completed": true,
    "completed_at": "2026-06-25T12:05:00.000Z",
    "completion_issues": null,
    "completion_notes": null,
    "alignment_score": 100
  }
]
```

**Lookup contract:**

```text
fasting_sessions.program_fasting_id  ==  program_days.fastings[].id
fasting_sessions.plan_date           ==  program_days.plan_date
fasting_sessions.status              ==  "completed"
fasting_sessions.met_target          ==  true
```

Active fast in progress: app may set `fastings[].completed = false` but show in-progress UI using `fasting_active.program_fasting_id`.

---

## 7. SQL DDL

```sql
CREATE TABLE fasting_active (
  record_id              TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  status                 TEXT NOT NULL DEFAULT 'idle' CHECK (status IN ('idle','active','eating_window')),
  plan_date              TEXT,
  program_fasting_id     TEXT,
  fast_type              TEXT NOT NULL DEFAULT 'sixteenEight',
  mode                   TEXT NOT NULL DEFAULT 'fasting',
  started_at             TEXT,
  target_end_at          TEXT,
  required_hours         REAL,
  eating_window_hours    REAL,
  updated_at             TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE fasting_sessions (
  id                   TEXT NOT NULL PRIMARY KEY,
  record_id            TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date            TEXT NOT NULL,
  program_fasting_id   TEXT,
  status               TEXT NOT NULL CHECK (status IN ('completed','abandoned')),
  fast_type            TEXT NOT NULL,
  mode                 TEXT NOT NULL DEFAULT 'fasting',
  started_at           TEXT NOT NULL,
  ended_at             TEXT,
  actual_hours         REAL NOT NULL,
  required_hours       REAL,
  met_target           INTEGER NOT NULL DEFAULT 0,
  eating_window_hours  REAL,
  created_at           TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_fasting_sessions_record_date ON fasting_sessions (record_id, plan_date);
CREATE INDEX idx_fasting_sessions_program_link ON fasting_sessions (record_id, plan_date, program_fasting_id);

CREATE TABLE fasting_day_rollups (
  record_id                 TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date                 TEXT NOT NULL,
  total_fasting_hours       REAL NOT NULL DEFAULT 0,
  session_count             INTEGER NOT NULL DEFAULT 0,
  completed_program_slots   TEXT NOT NULL DEFAULT '[]',
  updated_at                TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);
```

---

## 8. Query patterns

| Use case | Query |
|----------|-------|
| Timer UI | `SELECT * FROM fasting_active WHERE record_id = ?` |
| History | `SELECT * FROM fasting_sessions WHERE record_id = ? ORDER BY started_at DESC LIMIT 50` |
| Weekly chart | `SELECT plan_date, total_fasting_hours FROM fasting_day_rollups WHERE record_id = ? AND plan_date >= ?` |
| Scorecard sync | `SELECT * FROM fasting_sessions WHERE record_id = ? AND plan_date = ? AND program_fasting_id = ? AND status = 'completed'` |
| Unmatched program slots | Compare `fastings[].id` on 03 vs `completed_program_slots` on rollup |

---

## 9. App adapter (Firestore legacy)

| SQL | Legacy path |
|-----|-------------|
| `fasting_active` | `fasting/current_state` — map `is_active` → `status`, add linkage fields |
| `fasting_sessions` | `fasting/sessions/history/{id}` |

---

## 10. Next (audit order)

| # | Collection |
|---|------------|
| 11 | `basePlan*`, workout logs — [11-exercise-workouts.md](./11-exercise-workouts.md) |

---

*End of collection 10 (v2).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
