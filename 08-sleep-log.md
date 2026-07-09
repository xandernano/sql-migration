# SQL Migration Proposal — Collection 08: `sleepLog`

**Source audit:** Codebase Audit 1 (sleep tracker)  
**Status:** Draft v5 — multi-source wearable layers (raw / normalized / calculated)  
**Code sources:** `sleep_log_record.dart`, `sleep_log_n8n_view.dart`, `native_health_sync_service.dart`, `wearAlgo` conform (`Wearable Read_Save`), sleep algo `1180f170`

---

## 0. Scope

One row per **anchor night** (`yyyy-MM-dd` = morning you log “last night”; same key as `program_days.plan_date`).

| Firestore today | SQL |
|-----------------|-----|
| `users/{uid}/sleepLog/{date}` | **`sleep_logs`** — manual session + analysis + wearable layers |
| `users/{uid}/health/{date}/wearables/{integrationId}` | **`wearables_raw`** JSON (keyed by source) |
| `users/{uid}/health/{date}/wearables/conformed` | **`wearables_normalized`** JSON (cross-source mean) |
| Sleep analysis webhook | Updates analysis flat cols + may refresh normalized; **never overwrites manual session** |

### Three data layers (+ manual)

```
manual (flat)          ← tracker / V2 check-in — never clobbered
wearables_raw          ← per integrationId, grouped by domain
wearables_normalized   ← mean across all sources that reported each metric
calculated             ← blend(manual, normalized) + index flags for UI/algo
analysis (flat)        ← scores, debt, schedule (algo output)
```

**Integration ids** (from `IntegrationsConfig`): `apple_health`, `android_health`, `whoop`, `oura`, `garmin`, `fitbit`, `samsung_health`, `polar`, `suunto`, `withings`, `wahoo`, `peloton`, `strava`, `terra`, `vital`, …

---

## 1. Problems fixed

| Today | Fix |
|-------|-----|
| Algo overwrites `total_sleep_minutes` when any wearable exists | Manual flat; device data only in `wearables_*` |
| Single `wearable_source` column | **`wearables_raw`** map — many sources per night |
| `conformed` doc is first-non-empty merge (wearAlgo) | **`wearables_normalized`** = explicit **average** per metric |
| UI reads one flat blob | **`calculated`** = resolved session for widgets + algo |
| 50+ flat wearable keys | Raw/normalized grouped: `session`, `stages`, `vitals`, `activity` |

---

## 2. Manual session (flat)

Tracker / V2 only. Same as v2–v4.

`bedtime`, `sleep_onset`, `wake_time`, `out_of_bed_time`, `sleep_quality_rating`, `mood`, `notes`, `awakenings`, `total_sleep_minutes`, `time_in_bed_minutes`, `sleep_efficiency` (0–1), `sleep_latency_minutes`, `waso_minutes`, correlation flags, `naps`, `status`, timestamps.

---

## 3. Analysis (flat)

`sleep_score`, `sleep_score_display`, `sleep_burden`, optimal/ideal bed/wake, `debt_*`, `planned_session_minutes`, `analysis_version`, `analysis_at`, `is_analyzed`, plus JSON bags (`burden_scores`, `schedule_plan`, `views`, `trend_issues`, …).

Algo reads **`wearables_normalized`** (like `sleepAlgo-wearConform` reads `conformed` today). When `calculated.flags.has_wearable_sleep`, burden weights favor device metrics.

---

## 4. `wearables_raw` — per-source grouped JSON

One object keyed by **integration id**. Each source entry mirrors `native_health_sync_service.buildDayDoc` + vendor OAuth payloads, condensed to four domain groups.

```json
"wearables_raw": {
  "apple_health": {
    "synced_at": "2026-06-25T07:02:00.000Z",
    "session": {
      "total_sleep_minutes": 450,
      "time_in_bed_minutes": 465,
      "sleep_efficiency": 0.94,
      "sleep_latency_minutes": 12,
      "waso_minutes": 15,
      "awakenings": 2
    },
    "stages": {
      "deep_min": 95,
      "rem_min": 88,
      "light_min": 240,
      "awake_min": 27
    },
    "vitals": {
      "hrv_rmssd_ms": 42,
      "hr_resting_bpm": 58,
      "respiratory_rate_bpm": 14
    },
    "activity": {
      "steps": 8200,
      "exercise_minutes": 45
    }
  },
  "oura": {
    "synced_at": "2026-06-25T06:55:00.000Z",
    "session": { "total_sleep_minutes": 420, "time_in_bed_minutes": 450, "sleep_efficiency": 0.93 },
    "stages": { "deep_min": 85, "rem_min": 92, "light_min": 230, "awake_min": 20 },
    "vitals": { "hrv_rmssd_ms": 38, "hr_resting_bpm": 60, "readiness_score": 78, "strain_score": 12 }
  }
}
```

**Ingest:** wearable sync UPSERTs **one key** in `wearables_raw` — other sources untouched.

**Legacy Firestore path:** `health/{anchor_date}/wearables/{integrationId}` → `wearables_raw[integrationId]`.

**Optional provenance** (per metric, matches wearAlgo `{ value, sources[] }` for migration):

```json
"session": {
  "total_sleep_minutes": { "value": 450, "sources": ["apple_health"] }
}
```

Use wrapped form in raw only if needed for audit; normalized strip wrappers to plain numbers.

---

## 5. `wearables_normalized` — average across sources

Recomputed whenever any `wearables_raw` key changes. **Arithmetic mean** of each numeric field across sources that reported a non-null value.

```json
"wearables_normalized": {
  "computed_at": "2026-06-25T07:05:00.000Z",
  "source_count": 2,
  "sources": ["apple_health", "oura"],
  "session": {
    "total_sleep_minutes": 435,
    "time_in_bed_minutes": 458,
    "sleep_efficiency": 0.935,
    "sleep_latency_minutes": 12,
    "waso_minutes": 15,
    "awakenings": 2
  },
  "stages": {
    "deep_min": 90,
    "rem_min": 90,
    "light_min": 235,
    "awake_min": 24
  },
  "vitals": {
    "hrv_rmssd_ms": 40,
    "hr_resting_bpm": 59,
    "readiness_score": 78
  },
  "activity": {
    "steps": 8200,
    "exercise_minutes": 45
  }
}
```

### Normalization rules

| Type | Rule |
|------|------|
| Duration / rate / score (minutes, %, bpm, steps) | `mean(values)` where value ≠ null; round per field (`minutes` → int, efficiency → 3 dp) |
| `source_count` | count of sources with **any** sleep session data that night |
| `sources` | sorted list of keys present in `wearables_raw` with non-empty `session` or `stages` |
| Booleans (e.g. nap flag) | `any(source)` — stored in `calculated.flags` if needed |
| Clock times (bedtime_start) | **not averaged** — keep in `wearables_raw` per source only |
| Single-source night | normalized == that source’s groups (no copy of raw map) |

**Diff from today’s `conformed` doc:** wearAlgo `mergeWrappedField` keeps **first non-empty** value. SQL pipeline uses **mean** for `wearables_normalized` (product decision documented here).

**Light meta per metric** (optional, avoids separate table):

```json
"total_sleep_minutes": { "value": 435, "n": 2 }
```

Use when UI shows “avg of 2 devices”; omit `n` when `source_count == 1`.

---

## 6. `calculated` — effective session for UI + algo

Blend **manual flat** (§2) with **`wearables_normalized.session`** using `metrics_blend`. Stores resolved session + index flags so widgets need one JSON read.

```json
"calculated": {
  "computed_at": "2026-06-25T07:05:00.000Z",
  "metrics_blend": "wearable_priority",
  "session": {
    "total_sleep_minutes": 435,
    "time_in_bed_minutes": 458,
    "sleep_efficiency": 0.935,
    "sleep_latency_minutes": 12,
    "waso_minutes": 15,
    "awakenings": 2
  },
  "flags": {
    "has_wearable_sleep": true,
    "has_wearable_vitals": true,
    "wearable_source_count": 2,
    "very_short_sleep": false
  }
}
```

### Blend rules (`metrics_blend`)

| Mode | Per-field rule |
|------|----------------|
| `wearable_priority` (default) | `normalized.session.*` if `has_wearable_sleep`; else manual flat |
| `manual_priority` | manual if set; else `normalized.session.*` |
| `average` | mean(manual, normalized) when **both** present; else whichever exists |

**Times:** `calculated.session` does not include bed/wake clocks until devices supply them — UI uses manual `bedtime` / `wake_time`.

**Recompute:** after manual save, wearable sync, or normalization → refresh `calculated` in same transaction.

---

## 7. Top-level index columns (query without JSON)

Denormalized from `calculated.flags` + `wearables_normalized` for indexes:

| Column | Purpose |
|--------|---------|
| `has_wearable_sleep` | partial index, list filter |
| `has_wearable_vitals` | HRV/readiness cards |
| `wearable_source_count` | `0`, `1`, `2+` nights |
| `metrics_blend` | user preference |
| `very_short_sleep` | algo flag |

---

## 8. Query patterns by type

| Use case | Return shape |
|----------|--------------|
| Last night card (duration) | `calculated.session` or `json_extract(calculated, '$.session')` |
| Compare Oura vs Apple | `wearables_raw.oura`, `wearables_raw.apple_health` |
| 30d avg TST (device) | `AVG(json_extract(wearables_normalized, '$.session.total_sleep_minutes'))` |
| Multi-device nights | `WHERE wearable_source_count > 1` |
| Stage chart | whole `wearables_normalized.stages` or per-source from raw |
| Source-specific debug | `json_extract(wearables_raw, '$.whoop.session')` |
| Algo input | `wearables_normalized` (compact, like `sleepAlgo-wearConform`) |
| Widget legacy field | adapter: `calculated.session.total_sleep_minutes` → `total_sleep_minutes` |

```sql
-- SQLite: nights with both Oura and Apple
SELECT anchor_date
FROM sleep_logs
WHERE record_id = ?
  AND json_extract(wearables_raw, '$.oura') IS NOT NULL
  AND json_extract(wearables_raw, '$.apple_health') IS NOT NULL;
```

---

## 9. Target row example

```json
{
  "record_id": "abc123",
  "anchor_date": "2026-06-25",

  "bedtime": "2026-06-24T22:30:00.000Z",
  "wake_time": "2026-06-25T06:45:00.000Z",
  "sleep_quality_rating": 7,
  "total_sleep_minutes": 420,
  "time_in_bed_minutes": 480,
  "sleep_efficiency": 0.875,

  "has_wearable_sleep": true,
  "has_wearable_vitals": true,
  "wearable_source_count": 2,
  "metrics_blend": "wearable_priority",

  "wearables_raw": {
    "apple_health": { "synced_at": "…", "session": { "total_sleep_minutes": 450 }, "stages": { "deep_min": 95 } },
    "oura": { "synced_at": "…", "session": { "total_sleep_minutes": 420 }, "stages": { "deep_min": 85 } }
  },
  "wearables_normalized": {
    "computed_at": "…",
    "source_count": 2,
    "sources": ["apple_health", "oura"],
    "session": { "total_sleep_minutes": 435, "time_in_bed_minutes": 458, "sleep_efficiency": 0.935 },
    "stages": { "deep_min": 90, "rem_min": 90 }
  },
  "calculated": {
    "computed_at": "…",
    "metrics_blend": "wearable_priority",
    "session": { "total_sleep_minutes": 435, "time_in_bed_minutes": 458, "sleep_efficiency": 0.935 },
    "flags": { "has_wearable_sleep": true, "wearable_source_count": 2 }
  },

  "sleep_score": 76,
  "is_analyzed": true
}
```

Display TST = **435** (normalized → calculated); manual **420** preserved.

---

## 10. SQL DDL

```sql
CREATE TABLE sleep_logs (
  record_id                       TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  anchor_date                     TEXT NOT NULL,

  -- manual session (flat)
  bedtime                         TEXT,
  sleep_onset                     TEXT,
  wake_time                       TEXT,
  out_of_bed_time                 TEXT,
  sleep_quality_rating            INTEGER,
  mood                            INTEGER,
  notes                           TEXT NOT NULL DEFAULT '',
  awakenings                      INTEGER NOT NULL DEFAULT 0,
  total_sleep_minutes             INTEGER,
  time_in_bed_minutes             INTEGER,
  sleep_efficiency                REAL,
  sleep_latency_minutes           INTEGER,
  waso_minutes                    INTEGER,

  exercise_within_2h_of_bed       INTEGER,
  exercise_within_4h_of_bed       INTEGER,
  last_meal_within_2h_of_bed    INTEGER,
  last_exercise_end_time          TEXT,
  last_meal_time                  TEXT,

  source                          TEXT NOT NULL DEFAULT 'sleep_tracker',
  status                          TEXT NOT NULL DEFAULT 'completed',
  naps                            TEXT NOT NULL DEFAULT '[]',

  -- analysis (flat)
  sleep_score                     INTEGER,
  sleep_score_display             REAL,
  sleep_burden                    REAL,
  optimal_bedtime                 TEXT,
  optimal_waketime                TEXT,
  ideal_bedtime                   TEXT,
  ideal_waketime                  TEXT,
  planned_session_minutes         INTEGER,
  debt_total_minutes              INTEGER,
  debt_remaining_minutes          INTEGER,
  debt_recovery_tonight_minutes   INTEGER,
  debt_nights_to_clear            INTEGER,
  analysis_version                INTEGER,
  analysis_at                     TEXT,
  is_analyzed                     INTEGER NOT NULL DEFAULT 0,

  -- wearable layers (JSON text in SQLite)
  wearables_raw                   TEXT NOT NULL DEFAULT '{}',
  wearables_normalized            TEXT NOT NULL DEFAULT '{}',
  calculated                      TEXT NOT NULL DEFAULT '{}',

  -- index columns
  has_wearable_sleep              INTEGER NOT NULL DEFAULT 0,
  has_wearable_vitals             INTEGER NOT NULL DEFAULT 0,
  wearable_source_count           INTEGER NOT NULL DEFAULT 0,
  metrics_blend                   TEXT NOT NULL DEFAULT 'wearable_priority',
  very_short_sleep                INTEGER,

  debt_breakdown                  TEXT NOT NULL DEFAULT '{}',
  burden_scores                   TEXT NOT NULL DEFAULT '{}',
  schedule_plan                   TEXT NOT NULL DEFAULT '{}',
  data_quality                    TEXT NOT NULL DEFAULT '{}',
  flags                           TEXT NOT NULL DEFAULT '{}',

  views                           TEXT NOT NULL DEFAULT '{}',
  trend_issues                    TEXT NOT NULL DEFAULT '[]',
  recommendations                 TEXT NOT NULL DEFAULT '[]',
  tags                            TEXT NOT NULL DEFAULT '[]',

  created_at                      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at                      TEXT NOT NULL DEFAULT (datetime('now')),

  PRIMARY KEY (record_id, anchor_date)
);

CREATE INDEX idx_sleep_logs_record_date ON sleep_logs (record_id, anchor_date DESC);
CREATE INDEX idx_sleep_logs_wearable ON sleep_logs (record_id, anchor_date DESC)
  WHERE has_wearable_sleep = 1;
CREATE INDEX idx_sleep_logs_multi_wearable ON sleep_logs (record_id, anchor_date DESC)
  WHERE wearable_source_count > 1;
```

### Optional: `sleep_logs_resolved` view (adapter-friendly)

```sql
CREATE VIEW sleep_logs_resolved AS
SELECT
  sl.*,
  CAST(json_extract(calculated, '$.session.total_sleep_minutes') AS INTEGER) AS effective_total_sleep_minutes,
  CAST(json_extract(calculated, '$.session.time_in_bed_minutes') AS INTEGER) AS effective_time_in_bed_minutes,
  CAST(json_extract(calculated, '$.session.sleep_efficiency') AS REAL) AS effective_sleep_efficiency,
  CAST(json_extract(calculated, '$.session.sleep_latency_minutes') AS INTEGER) AS effective_sleep_latency_minutes,
  CAST(json_extract(calculated, '$.session.waso_minutes') AS INTEGER) AS effective_waso_minutes,
  CAST(json_extract(calculated, '$.session.awakenings') AS INTEGER) AS effective_awakenings,
  wearables_normalized AS wearable_stages_vitals_source
FROM sleep_logs sl;
```

---

## 11. Lifecycle

```
1. Tracker / V2 save
   → UPSERT manual flat columns
   → recompute calculated (manual-only if no wearables)

2. Wearable sync (per integrationId)
   → MERGE wearables_raw[integrationId] (session/stages/vitals/activity groups)
   → recompute wearables_normalized (mean across sources)
   → recompute calculated + index columns
   → DO NOT touch manual flat columns

3. Second source syncs same night
   → MERGE second key in wearables_raw only
   → re-normalize (averages change)

4. Analysis webhook
   → UPSERT analysis flat + JSON bags
   → read wearables_normalized for scoring (not manual, not raw map)
   → NEVER write manual total_sleep_minutes

5. UI read
   → calculated.session for duration/efficiency
   → wearables_raw[source] for per-device UI
   → wearables_normalized.stages for aggregate stage chart
```

---

## 12. Repository helpers (pseudocode)

```dart
void onWearableSync(String sourceId, Map<String, dynamic> groups) {
  final raw = jsonDecode(row.wearables_raw) as Map;
  raw[sourceId] = {'synced_at': now, ...groups};
  final normalized = normalizeWearables(raw); // mean per key
  final calculated = blendSession(
    manual: manualColumns,
    normalized: normalized['session'],
    blend: row.metrics_blend,
  );
  upsert(wearables_raw: raw, wearables_normalized: normalized, calculated: calculated, ...flags);
}

Map normalizeWearables(Map raw) {
  // for each group in [session, stages, vitals, activity]:
  //   for each metric key: mean across sources where value != null
}
```

---

## 13. App adapter

| SQL path | Firestore / widget field today |
|----------|-------------------------------|
| `calculated.session.total_sleep_minutes` | `total_sleep_minutes` (effective) |
| `total_sleep_minutes` (manual column) | raw tracker value (internal) |
| `wearables_normalized.stages.deep_min` | `wearable_sleep_deep_min` |
| `wearables_normalized.vitals.hrv_rmssd_ms` | `wearable_hrv_rmssd_ms` |
| `wearables_raw.oura.vitals.readiness_score` | per-source if needed |
| `has_wearable_sleep` | `dq_has_wearable_sleep` |
| `calculated.flags.wearable_source_count` | new |

**sleepAlgo migration:** webhook writes device TST into ingest path that updates `wearables_raw` → normalize → `calculated`, not flat `total_sleep_minutes`.

---

## 14. Future split (optional)

If `wearables_raw` grows large (many sources × rich payloads), extract to:

```sql
CREATE TABLE wearable_day_sources (
  record_id     TEXT NOT NULL,
  anchor_date   TEXT NOT NULL,
  source_id     TEXT NOT NULL,
  groups        TEXT NOT NULL,  -- same session/stages/vitals/activity shape
  synced_at     TEXT NOT NULL,
  PRIMARY KEY (record_id, anchor_date, source_id)
);
```

`sleep_logs.wearables_raw` becomes cache or dropped. **Not required for v1** — keyed JSON is enough for 2–5 sources.

---

## 15. App parity

| Feature | Read from |
|---------|-----------|
| Last night duration | `calculated.session` |
| Stage breakdown (aggregate) | `wearables_normalized.stages` |
| Per-device comparison | `wearables_raw.{source}` |
| HRV / readiness | `wearables_normalized.vitals` |
| Multi-device badge | `wearable_source_count > 1` |
| Manual vs device | manual flat + `calculated.session` |
| `SleepLogN8nView.hasWearableData` | `has_wearable_sleep` |

---

*End of collection 08 (v5).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
