# SQL Migration Proposal — Collection 11: Exercise (`basePlan*` + workout logs)

**Source audit:** Codebase Audit 1 §3.5  
**Status:** Draft v3 — unified day plan + per-workout logs  
**Related:** [03-program-data.md](./03-program-data.md) (`exercises[]` scorecard)

---

## 0. Scope

| Firestore (legacy) | SQL |
|--------------------|-----|
| `basePlanST/Flex/Cardio2/Cardio5/{date}` (4 docs/day) | **`exercise_day_plans`** — **1 row/day**, all modalities inside |
| `*AdaptedPlan/1` (4 templates) | **`exercise_adapted_plan`** — **1 row/user**, same section layout |
| `records_*` (per-set docs) | **`workout_logs`** — 1 row per workout |
| `exerciseBaselines/main` | `exercise_baselines` |

**Core rules:**

1. **Prescription:** `plan_date` → one JSON with `strength`, `flex`, `cardio2`, `cardio5` sections.
2. **Rest day:** section `enabled: false` → that modality is off for the day (no items required).
3. **Execution:** `plan_date` → `workout_id` → one log row (unchanged from v2).

---

## 1. Problems fixed

| Today | Fix |
|-------|-----|
| 4 `basePlan*` collections per date | 1 `exercise_day_plans` row |
| Rest day = missing doc or empty arrays | Explicit `enabled: false` per section |
| 4 adapted plan docs | 1 `exercise_adapted_plan` row |
| Dozens of set docs per workout | 1 `workout_logs` row per workout |
| Scorecard disconnected | `program_exercise_id` on workout logs |

---

## 2. Section model (all modalities)

Every prescription uses the same top-level keys. **Only enabled sections are scheduled** for that day.

| Section key | Legacy collection | When `enabled: false` |
|-------------|-------------------|------------------------|
| `strength` | `basePlanST` | Strength rest day |
| `flex` | `basePlanFlex` | Flex rest day |
| `cardio2` | `basePlanCardio2` | Zone 2 off |
| `cardio5` | `basePlanCardio5` | Zone 5 off |

**Section shape:**

```json
{
  "enabled": true,
  "plan_type": "hypertrophy",
  "ideal_time_quota_min": 45,
  "items": [ ]
}
```

| Field | Notes |
|-------|-------|
| `enabled` | `false` = rest / disabled for this modality on this day |
| `plan_type` | From legacy `planType` |
| `ideal_time_quota_min` | Optional time budget |
| `items` | Empty when disabled; app skips tracker for that section |

**Whole rest day:** all four sections `enabled: false` (or `day_rest: true` at root — see below).

---

## 3. Full JSON — `exercise_day_plans` (unified basePlan)

**PK:** `(record_id, plan_date)` — one fetch loads the full day.

### 3a. Full training day

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "day_rest": false,
  "sections": {
    "strength": {
      "enabled": true,
      "plan_type": "hypertrophy",
      "ideal_time_quota_min": 45,
      "items": [
        {
          "exercise": "Barbell Bench Press",
          "muscle": "chest",
          "weight": 135,
          "sets": 3,
          "reps": 10,
          "tempo": 2112,
          "challenge": 2,
          "failure": "none",
          "rest_sec": 90
        },
        {
          "exercise": "Barbell Row",
          "muscle": "back",
          "weight": 115,
          "sets": 3,
          "reps": 10,
          "tempo": 2112,
          "challenge": 2,
          "failure": "none",
          "rest_sec": 90
        }
      ]
    },
    "flex": {
      "enabled": true,
      "plan_type": "maintenance",
      "ideal_time_quota_min": 20,
      "items": [
        {
          "exercise": "Hamstring Stretch",
          "muscle": "hamstrings",
          "hold_sec": 60,
          "sets": 2,
          "challenge": 3,
          "rest_sec": 15
        }
      ]
    },
    "cardio2": {
      "enabled": true,
      "plan_type": "zone2",
      "ideal_time_quota_min": 30,
      "items": [
        {
          "activity": "Zone 2 Cardio",
          "ideal_min": 30,
          "pace_target": 6.2,
          "challenge": 3
        }
      ]
    },
    "cardio5": {
      "enabled": false,
      "plan_type": "zone5",
      "ideal_time_quota_min": null,
      "items": []
    }
  },
  "updated_at": "2026-06-24T22:00:00.000Z"
}
```

### 3b. Strength rest day (flex + cardio only)

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-26",
  "day_rest": false,
  "sections": {
    "strength": {
      "enabled": false,
      "plan_type": "hypertrophy",
      "ideal_time_quota_min": null,
      "items": []
    },
    "flex": {
      "enabled": true,
      "plan_type": "maintenance",
      "ideal_time_quota_min": 25,
      "items": [
        {
          "exercise": "Hip Flexor Stretch",
          "muscle": "hip_flexors",
          "hold_sec": 45,
          "sets": 2,
          "challenge": 2,
          "rest_sec": 10
        }
      ]
    },
    "cardio2": {
      "enabled": true,
      "plan_type": "zone2",
      "ideal_time_quota_min": 40,
      "items": [
        {
          "activity": "Zone 2 Cardio",
          "ideal_min": 40,
          "pace_target": 6.0,
          "challenge": 2
        }
      ]
    },
    "cardio5": {
      "enabled": false,
      "plan_type": "zone5",
      "ideal_time_quota_min": null,
      "items": []
    }
  },
  "updated_at": "2026-06-25T22:00:00.000Z"
}
```

### 3c. Full rest day

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-27",
  "day_rest": true,
  "sections": {
    "strength": { "enabled": false, "plan_type": null, "ideal_time_quota_min": null, "items": [] },
    "flex":     { "enabled": false, "plan_type": null, "ideal_time_quota_min": null, "items": [] },
    "cardio2":  { "enabled": false, "plan_type": null, "ideal_time_quota_min": null, "items": [] },
    "cardio5":  { "enabled": false, "plan_type": null, "ideal_time_quota_min": null, "items": [] }
  },
  "updated_at": "2026-06-26T22:00:00.000Z"
}
```

**App contract:**

- `day_rest: true` OR all `sections.*.enabled === false` → no workouts expected; program `exercises[]` may show `is_rest_day: true`.
- Per-section `enabled: false` → matches program items for that modality marked rest / hidden.

**Legacy import:** merge 4 Firestore docs for same date into one row; missing doc → `enabled: false`.

---

## 4. Full JSON — `exercise_adapted_plan` (live template)

One row per `record_id` — same `sections` layout as day plan (current workout template, not date-specific).

```json
{
  "record_id": "rec_abc123",
  "sections": {
    "strength": {
      "enabled": true,
      "ideal_time_quota_min": 45,
      "items": [
        {
          "exercise": "Barbell Bench Press",
          "muscle": "chest",
          "start_weight": 135,
          "sets": 3,
          "reps": 10,
          "tempo": 2112,
          "challenge": 2,
          "failure": "none",
          "rest_sec": 90,
          "warmup": false,
          "set_type": "working"
        }
      ]
    },
    "flex": {
      "enabled": true,
      "ideal_time_quota_min": 20,
      "items": []
    },
    "cardio2": {
      "enabled": true,
      "ideal_time_quota_min": 30,
      "items": []
    },
    "cardio5": {
      "enabled": false,
      "ideal_time_quota_min": null,
      "items": []
    }
  },
  "updated_at": "2026-06-25T13:50:00.000Z"
}
```

Tracker UI reads adapted plan during session; commits to `workout_logs`; day plan is prescription source of truth for that `plan_date`.

---

## 5. Full JSON — `workout_logs` (execution)

Unchanged model: **1 row per workout**. `modality` = which section was executed. `body.prescription` points at day plan section.

### 5a. Strength — completed

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "workout_id": "strength-1",
  "workout_number": 1,
  "modality": "strength",
  "program_exercise_id": "c1d2e3f4-a5b6-7890-cdef-123456789012",
  "status": "completed",
  "started_at": "2026-06-25T14:00:00.000Z",
  "ended_at": "2026-06-25T15:05:00.000Z",
  "body": {
    "prescription": { "plan_date": "2026-06-25", "section": "strength" },
    "exercises": [
      {
        "exercise": "Barbell Bench Press",
        "muscle": "chest",
        "sets": [
          { "n": 1, "rg": 10, "ra": 10, "wg": 135, "wa": 135, "cg": 2, "ca": 2, "align": 95, "warmup": false, "dur": 42, "rest": 90 },
          { "n": 2, "rg": 10, "ra": 9,  "wg": 135, "wa": 135, "cg": 2, "ca": 2, "align": 90, "warmup": false, "dur": 45, "rest": 90 },
          { "n": 3, "rg": 10, "ra": 8,  "wg": 135, "wa": 135, "cg": 2, "ca": 1, "align": 85, "warmup": false, "dur": 48, "rest": 0 }
        ]
      }
    ],
    "summary": {
      "total_time_sec": 3900,
      "exercise_align": 88,
      "challenge_align": 82,
      "schedule_align": 90,
      "strain": { "chest": 24, "triceps": 12 },
      "met_target": true
    }
  },
  "updated_at": "2026-06-25T15:05:30.000Z"
}
```

### 5b. Cardio2 — completed

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "workout_id": "cardio2-1",
  "workout_number": 1,
  "modality": "cardio2",
  "program_exercise_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "completed",
  "started_at": "2026-06-25T07:00:00.000Z",
  "ended_at": "2026-06-25T07:32:00.000Z",
  "body": {
    "prescription": { "plan_date": "2026-06-25", "section": "cardio2" },
    "activity": "Zone 2 Cardio",
    "total_time_sec": 1920,
    "ideal_min": 30,
    "pace": 6.1,
    "challenge": 3.0,
    "challenge_align": 0.92,
    "duration_align": 0.88,
    "notes": "",
    "summary": { "met_target": true, "schedule_align": 88 }
  },
  "updated_at": "2026-06-25T07:32:00.000Z"
}
```

**Set keys (strength/flex):** `n`, `rg`, `ra`, `wg`, `wa`, `cg`, `ca`, `align`, `warmup`, `dur`, `rest`

**Start guard:** app must not open tracker when `sections[modality].enabled === false`.

---

## 6. Scorecard cross-talk (03 ↔ 11)

Program day `exercises[]` maps to enabled sections + scorecard rows.

```json
"exercises": [
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "activity": "Zone 2 Cardio",
    "modality": "cardio2",
    "scheduled_time": "7:00 AM",
    "duration_minutes": 30,
    "is_rest_day": false,
    "completed": false
  },
  {
    "id": "c1d2e3f4-a5b6-7890-cdef-123456789012",
    "activity": "Strength Training",
    "modality": "strength",
    "scheduled_time": "2:00 PM",
    "duration_minutes": 45,
    "is_rest_day": false,
    "completed": false
  }
]
```

| Check | Source |
|-------|--------|
| Modality scheduled? | `exercise_day_plans.sections[modality].enabled` |
| Full rest day? | `day_rest` or all sections disabled → `is_rest_day: true` on program items |
| Workout done? | `workout_logs` with matching `program_exercise_id`, `status: completed`, `summary.met_target` |

---

## 7. Full JSON — `exercise_baselines`

```json
{
  "record_id": "rec_abc123",
  "muscle_groups": {
    "chest": { "baseline_weight": 135, "rep_max_est": 185, "updated_at": "2026-06-01T00:00:00.000Z" }
  },
  "flex_groups": {
    "hamstrings": { "hold_sec": 45, "rom_score": 72, "updated_at": "2026-06-01T00:00:00.000Z" }
  },
  "last_full_baseline_at": "2026-06-01T00:00:00.000Z",
  "version": 2
}
```

---

## 8. Day-level views (derived)

**Plan summary** (from `exercise_day_plans`):

```json
{
  "plan_date": "2026-06-25",
  "day_rest": false,
  "active_sections": ["strength", "flex", "cardio2"],
  "disabled_sections": ["cardio5"]
}
```

**Workout index** (from `workout_logs`):

```json
{
  "plan_date": "2026-06-25",
  "workouts": [
    { "workout_id": "cardio2-1", "modality": "cardio2", "status": "completed", "met_target": true },
    { "workout_id": "strength-1", "modality": "strength", "status": "completed", "met_target": true }
  ]
}
```

---

## 9. SQL DDL

```sql
-- One row per day (replaces basePlanST + basePlanFlex + basePlanCardio2 + basePlanCardio5)
CREATE TABLE exercise_day_plans (
  record_id   TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date   TEXT NOT NULL,
  day_rest    INTEGER NOT NULL DEFAULT 0,
  sections    TEXT NOT NULL DEFAULT '{}',
  updated_at  TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);

-- One row per user (replaces StrengthAdaptedPlan + FlexAdaptedPlan + …)
CREATE TABLE exercise_adapted_plan (
  record_id   TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  sections    TEXT NOT NULL DEFAULT '{}',
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE exercise_baselines (
  record_id               TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  muscle_groups           TEXT NOT NULL DEFAULT '{}',
  flex_groups             TEXT NOT NULL DEFAULT '{}',
  last_full_baseline_at   TEXT,
  version                 INTEGER NOT NULL DEFAULT 1,
  updated_at              TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE workout_logs (
  record_id            TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date            TEXT NOT NULL,
  workout_id           TEXT NOT NULL,
  workout_number       INTEGER NOT NULL,
  modality             TEXT NOT NULL CHECK (modality IN ('strength','flex','cardio2','cardio5')),
  program_exercise_id  TEXT,
  status               TEXT NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress','completed','abandoned')),
  started_at           TEXT NOT NULL,
  ended_at             TEXT,
  body                 TEXT NOT NULL DEFAULT '{}',
  updated_at           TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date, workout_id),
  FOREIGN KEY (record_id, plan_date) REFERENCES exercise_day_plans(record_id, plan_date)
);

CREATE INDEX idx_workout_logs_date ON workout_logs (record_id, plan_date, started_at);
CREATE INDEX idx_workout_logs_program_link ON workout_logs (record_id, plan_date, program_exercise_id);
```

**`sections` column** stores the full `sections` object from §3. Promoted `day_rest` enables `WHERE day_rest = 1` without JSON parse.

**Legacy import:**

```text
basePlanST/{date}     → sections.strength   (enabled = doc exists && items non-empty)
basePlanFlex/{date}   → sections.flex
basePlanCardio2/{date}→ sections.cardio2
basePlanCardio5/{date}→ sections.cardio5
```

---

## 10. Query patterns

| Use case | SQL / JSON |
|----------|------------|
| Full day prescription | `SELECT sections, day_rest FROM exercise_day_plans WHERE record_id = ? AND plan_date = ?` |
| Is strength on today? | `json_extract(sections, '$.strength.enabled') = 1` |
| Active modalities | App filters `sections` where `enabled` |
| Workouts for day | `SELECT * FROM workout_logs WHERE record_id = ? AND plan_date = ?` |
| Scorecard sync | Join `program_exercise_id` + `sections[modality].enabled` |

---

## 11. SQL audit

| Issue | Fix |
|-------|-----|
| 4 prescription docs/day | 1 `exercise_day_plans` row |
| Implicit rest = missing doc | `enabled: false` + `day_rest` |
| 4 adapted templates | 1 `exercise_adapted_plan` row |
| N set docs/workout | 1 `workout_logs` row |

---

## 12. Exercise goals (`exerciseGoals`)

Per-exercise targets from Strength/Flex Stats tools — separate from habit `goals` ([03](./03-program-data.md)).

### Full JSON — `exercise_goals`

```json
{
  "id": "exgoal_bench_press",
  "record_id": "rec_abc123",
  "exercise": "Bench Press",
  "muscle_group": "Chest",
  "goal_type": "increase",
  "target_weight": 185,
  "target_reps": 5,
  "target_date": "2026-09-01",
  "created_at": "2026-06-01T00:00:00.000Z"
}
```

```sql
CREATE TABLE exercise_goals (
  id              TEXT NOT NULL PRIMARY KEY,
  record_id       TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  exercise        TEXT NOT NULL,
  muscle_group    TEXT NOT NULL DEFAULT '',
  goal_type       TEXT NOT NULL DEFAULT 'increase',
  target_weight   REAL,
  target_reps     INTEGER,
  target_date     TEXT,
  body            TEXT NOT NULL DEFAULT '{}',
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_exercise_goals_member ON exercise_goals (record_id, exercise);
```

---

## 13. Workout plan templates (`planTemplates`, `flexPlanTemplates`)

Saved workout blueprints — not daily prescription (those are `exercise_day_plans`).

```json
{
  "id": "tpl_push_day_a",
  "record_id": "rec_abc123",
  "modality": "strength",
  "name": "Push Day A",
  "description": "Chest, shoulders, triceps",
  "tags": ["push", "hypertrophy"],
  "items": [
    {
      "exercise": "Bench Press",
      "weight": 135,
      "sets": 3,
      "reps": 8,
      "tempo": "3010",
      "rest_sec": 90,
      "muscle_group": "Chest"
    }
  ],
  "updated_at": "2026-06-25T00:00:00.000Z"
}
```

```sql
CREATE TABLE exercise_plan_templates (
  id          TEXT NOT NULL PRIMARY KEY,
  record_id   TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  modality    TEXT NOT NULL CHECK (modality IN ('strength','flex','cardio2','cardio5')),
  name        TEXT NOT NULL,
  body        TEXT NOT NULL DEFAULT '{}',
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);
```

---

## 14. Next (audit order)

| # | Collection |
|---|------------|
| 12 | Global catalogs — [12-global-catalogs.md](./12-global-catalogs.md) |

---

*End of collection 11 (v3).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `11-exercise`

- **SQL target:** `workout_days, exercise_plans`
- **Repository:** `ExerciseRepository`
- **References:** 1300 lines in 49 files

#### Domain SQL

**Read:**
```sql
Modality-specific — see 11-exercise-workouts.md; always filter record_id + plan_date
```

**Write:**
```sql
INSERT OR REPLACE into workout_* tables
```

**Dart watch:** `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)`  
**Dart write:** `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)`  
**Cache (read):** L2; analytics screens L1 range cache `{recordId}_{start}_{end}`  
**Cache (write):** L2; trigger nutrient_day_adjustments on calorie burn write

**Efficiency:** Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries.

#### `lib/backend/backend.dart`

#### Line 550 — `stream`

```dart
/// Functions to query StrengthTrainingWorkoutRecordsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 551 — `stream`

```dart
Future<int> queryStrengthTrainingWorkoutRecordsRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 557 — `stream`

```dart
StrengthTrainingWorkoutRecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 562 — `stream`

```dart
Stream<List<StrengthTrainingWorkoutRecordsRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 563 — `stream`

```dart
queryStrengthTrainingWorkoutRecordsRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 570 — `stream`

```dart
StrengthTrainingWorkoutRecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 571 — `stream`

```dart
StrengthTrainingWorkoutRecordsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 577 — `reference`

```dart
Future<List<StrengthTrainingWorkoutRecordsRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 578 — `reference`

```dart
queryStrengthTrainingWorkoutRecordsRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 585 — `collection_ref`

```dart
StrengthTrainingWorkoutRecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 586 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 591 — `reference`

```dart
Future<FFFirestorePage<StrengthTrainingWorkoutRecordsRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 592 — `reference`

```dart
queryStrengthTrainingWorkoutRecordsRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 599 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 604 — `collection_ref`

```dart
StrengthTrainingWorkoutRecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 605 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 617 — `reference`

```dart
?.listen((List<StrengthTrainingWorkoutRecordsRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4388 — `stream`

```dart
/// Functions to query StrengthAdaptedPlanRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4389 — `stream`

```dart
Future<int> queryStrengthAdaptedPlanRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4395 — `stream`

```dart
StrengthAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4400 — `stream`

```dart
Stream<List<StrengthAdaptedPlanRecord>> queryStrengthAdaptedPlanRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4407 — `stream`

```dart
StrengthAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4408 — `stream`

```dart
StrengthAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4414 — `reference`

```dart
Future<List<StrengthAdaptedPlanRecord>> queryStrengthAdaptedPlanRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4421 — `collection_ref`

```dart
StrengthAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4422 — `reference`

```dart
StrengthAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4427 — `reference`

```dart
Future<FFFirestorePage<StrengthAdaptedPlanRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4428 — `reference`

```dart
queryStrengthAdaptedPlanRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4434 — `reference`

```dart
required PagingController<DocumentSnapshot?, StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4439 — `collection_ref`

```dart
StrengthAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4440 — `reference`

```dart
StrengthAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4452 — `reference`

```dart
?.listen((List<StrengthAdaptedPlanRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4638 — `stream`

```dart
/// Functions to query BasePlanSTRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4639 — `stream`

```dart
Future<int> queryBasePlanSTRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4645 — `stream`

```dart
BasePlanSTRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4650 — `stream`

```dart
Stream<List<BasePlanSTRecord>> queryBasePlanSTRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4657 — `stream`

```dart
BasePlanSTRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4658 — `stream`

```dart
BasePlanSTRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4664 — `reference`

```dart
Future<List<BasePlanSTRecord>> queryBasePlanSTRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4671 — `collection_ref`

```dart
BasePlanSTRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4672 — `reference`

```dart
BasePlanSTRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4677 — `reference`

```dart
Future<FFFirestorePage<BasePlanSTRecord>> queryBasePlanSTRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4683 — `reference`

```dart
required PagingController<DocumentSnapshot?, BasePlanSTRecord> controller,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4687 — `collection_ref`

```dart
BasePlanSTRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4688 — `reference`

```dart
BasePlanSTRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4700 — `reference`

```dart
(page.dataStream)?.listen((List<BasePlanSTRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5544 — `stream`

```dart
/// Functions to query BasePlanCardio2Records (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5545 — `stream`

```dart
Future<int> queryBasePlanCardio2RecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5551 — `stream`

```dart
BasePlanCardio2Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5556 — `stream`

```dart
Stream<List<BasePlanCardio2Record>> queryBasePlanCardio2Record({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5563 — `stream`

```dart
BasePlanCardio2Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5564 — `stream`

```dart
BasePlanCardio2Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5570 — `reference`

```dart
Future<List<BasePlanCardio2Record>> queryBasePlanCardio2RecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5577 — `collection_ref`

```dart
BasePlanCardio2Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5578 — `reference`

```dart
BasePlanCardio2Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5583 — `reference`

```dart
Future<FFFirestorePage<BasePlanCardio2Record>> queryBasePlanCardio2RecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5589 — `reference`

```dart
required PagingController<DocumentSnapshot?, BasePlanCardio2Record>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5594 — `collection_ref`

```dart
BasePlanCardio2Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5595 — `reference`

```dart
BasePlanCardio2Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5607 — `reference`

```dart
(page.dataStream)?.listen((List<BasePlanCardio2Record> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5627 — `stream`

```dart
/// Functions to query Cardio2AdaptedPlanRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5628 — `stream`

```dart
Future<int> queryCardio2AdaptedPlanRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5634 — `stream`

```dart
Cardio2AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5639 — `stream`

```dart
Stream<List<Cardio2AdaptedPlanRecord>> queryCardio2AdaptedPlanRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5646 — `stream`

```dart
Cardio2AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5647 — `stream`

```dart
Cardio2AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5653 — `reference`

```dart
Future<List<Cardio2AdaptedPlanRecord>> queryCardio2AdaptedPlanRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5660 — `collection_ref`

```dart
Cardio2AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5661 — `reference`

```dart
Cardio2AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5666 — `reference`

```dart
Future<FFFirestorePage<Cardio2AdaptedPlanRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5667 — `reference`

```dart
queryCardio2AdaptedPlanRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5673 — `reference`

```dart
required PagingController<DocumentSnapshot?, Cardio2AdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5678 — `collection_ref`

```dart
Cardio2AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5679 — `reference`

```dart
Cardio2AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5691 — `reference`

```dart
?.listen((List<Cardio2AdaptedPlanRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5711 — `stream`

```dart
/// Functions to query BasePlanCardio5Records (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5712 — `stream`

```dart
Future<int> queryBasePlanCardio5RecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5718 — `stream`

```dart
BasePlanCardio5Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5723 — `stream`

```dart
Stream<List<BasePlanCardio5Record>> queryBasePlanCardio5Record({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5730 — `stream`

```dart
BasePlanCardio5Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5731 — `stream`

```dart
BasePlanCardio5Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5737 — `reference`

```dart
Future<List<BasePlanCardio5Record>> queryBasePlanCardio5RecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5744 — `collection_ref`

```dart
BasePlanCardio5Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5745 — `reference`

```dart
BasePlanCardio5Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5750 — `reference`

```dart
Future<FFFirestorePage<BasePlanCardio5Record>> queryBasePlanCardio5RecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5756 — `reference`

```dart
required PagingController<DocumentSnapshot?, BasePlanCardio5Record>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5761 — `collection_ref`

```dart
BasePlanCardio5Record.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5762 — `reference`

```dart
BasePlanCardio5Record.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5774 — `reference`

```dart
(page.dataStream)?.listen((List<BasePlanCardio5Record> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5794 — `stream`

```dart
/// Functions to query Cardio5AdaptedPlanRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5795 — `stream`

```dart
Future<int> queryCardio5AdaptedPlanRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5801 — `stream`

```dart
Cardio5AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5806 — `stream`

```dart
Stream<List<Cardio5AdaptedPlanRecord>> queryCardio5AdaptedPlanRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5813 — `stream`

```dart
Cardio5AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5814 — `stream`

```dart
Cardio5AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5820 — `reference`

```dart
Future<List<Cardio5AdaptedPlanRecord>> queryCardio5AdaptedPlanRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5827 — `collection_ref`

```dart
Cardio5AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5828 — `reference`

```dart
Cardio5AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5833 — `reference`

```dart
Future<FFFirestorePage<Cardio5AdaptedPlanRecord>>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5834 — `reference`

```dart
queryCardio5AdaptedPlanRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5840 — `reference`

```dart
required PagingController<DocumentSnapshot?, Cardio5AdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5845 — `collection_ref`

```dart
Cardio5AdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5846 — `reference`

```dart
Cardio5AdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5858 — `reference`

```dart
?.listen((List<Cardio5AdaptedPlanRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6128 — `stream`

```dart
/// Functions to query BasePlanFlexRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6129 — `stream`

```dart
Future<int> queryBasePlanFlexRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6135 — `stream`

```dart
BasePlanFlexRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6140 — `stream`

```dart
Stream<List<BasePlanFlexRecord>> queryBasePlanFlexRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6147 — `stream`

```dart
BasePlanFlexRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6148 — `stream`

```dart
BasePlanFlexRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6154 — `reference`

```dart
Future<List<BasePlanFlexRecord>> queryBasePlanFlexRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6161 — `collection_ref`

```dart
BasePlanFlexRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6162 — `reference`

```dart
BasePlanFlexRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6167 — `reference`

```dart
Future<FFFirestorePage<BasePlanFlexRecord>> queryBasePlanFlexRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6173 — `reference`

```dart
required PagingController<DocumentSnapshot?, BasePlanFlexRecord> controller,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6177 — `collection_ref`

```dart
BasePlanFlexRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6178 — `reference`

```dart
BasePlanFlexRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6190 — `reference`

```dart
(page.dataStream)?.listen((List<BasePlanFlexRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6210 — `stream`

```dart
/// Functions to query FlexAdaptedPlanRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6211 — `stream`

```dart
Future<int> queryFlexAdaptedPlanRecordCount({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6217 — `stream`

```dart
FlexAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6222 — `stream`

```dart
Stream<List<FlexAdaptedPlanRecord>> queryFlexAdaptedPlanRecord({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6229 — `stream`

```dart
FlexAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6230 — `stream`

```dart
FlexAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6236 — `reference`

```dart
Future<List<FlexAdaptedPlanRecord>> queryFlexAdaptedPlanRecordOnce({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6243 — `collection_ref`

```dart
FlexAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6244 — `reference`

```dart
FlexAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6249 — `reference`

```dart
Future<FFFirestorePage<FlexAdaptedPlanRecord>> queryFlexAdaptedPlanRecordPage({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6255 — `reference`

```dart
required PagingController<DocumentSnapshot?, FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6260 — `collection_ref`

```dart
FlexAdaptedPlanRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6261 — `reference`

```dart
FlexAdaptedPlanRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6273 — `reference`

```dart
(page.dataStream)?.listen((List<FlexAdaptedPlanRecord> data) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/base_plan_cardio2_record.dart`

#### Line 10 — `reference`

```dart
class BasePlanCardio2Record extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
BasePlanCardio2Record._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 49 — `stream`

```dart
? parent.collection('basePlanCardio2')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 53 — `stream`

```dart
parent.collection('basePlanCardio2').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 55 — `stream`

```dart
static Stream<BasePlanCardio2Record> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 56 — `stream`

```dart
ref.snapshots().map((s) => BasePlanCardio2Record.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 58 — `stream`

```dart
static Future<BasePlanCardio2Record> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 59 — `stream`

```dart
ref.get().then((s) => BasePlanCardio2Record.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 61 — `stream`

```dart
static BasePlanCardio2Record fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 62 — `stream`

```dart
BasePlanCardio2Record._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 67 — `stream`

```dart
static BasePlanCardio2Record getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 71 — `reference`

```dart
BasePlanCardio2Record._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 75 — `reference`

```dart
'BasePlanCardio2Record(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 82 — `reference`

```dart
other is BasePlanCardio2Record &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `schema_helper`

```dart
Map<String, dynamic> createBasePlanCardio2RecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 104 — `reference`

```dart
class BasePlanCardio2RecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 105 — `reference`

```dart
implements Equality<BasePlanCardio2Record> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 106 — `reference`

```dart
const BasePlanCardio2RecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 109 — `reference`

```dart
bool equals(BasePlanCardio2Record? e1, BasePlanCardio2Record? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 117 — `reference`

```dart
int hash(BasePlanCardio2Record? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 121 — `reference`

```dart
bool isValidKey(Object? o) => o is BasePlanCardio2Record;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/base_plan_cardio5_record.dart`

#### Line 10 — `reference`

```dart
class BasePlanCardio5Record extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
BasePlanCardio5Record._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 49 — `stream`

```dart
? parent.collection('basePlanCardio5')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 53 — `stream`

```dart
parent.collection('basePlanCardio5').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 55 — `stream`

```dart
static Stream<BasePlanCardio5Record> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 56 — `stream`

```dart
ref.snapshots().map((s) => BasePlanCardio5Record.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 58 — `stream`

```dart
static Future<BasePlanCardio5Record> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 59 — `stream`

```dart
ref.get().then((s) => BasePlanCardio5Record.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 61 — `stream`

```dart
static BasePlanCardio5Record fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 62 — `stream`

```dart
BasePlanCardio5Record._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 67 — `stream`

```dart
static BasePlanCardio5Record getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 71 — `reference`

```dart
BasePlanCardio5Record._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 75 — `reference`

```dart
'BasePlanCardio5Record(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 82 — `reference`

```dart
other is BasePlanCardio5Record &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `schema_helper`

```dart
Map<String, dynamic> createBasePlanCardio5RecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 104 — `reference`

```dart
class BasePlanCardio5RecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 105 — `reference`

```dart
implements Equality<BasePlanCardio5Record> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 106 — `reference`

```dart
const BasePlanCardio5RecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 109 — `reference`

```dart
bool equals(BasePlanCardio5Record? e1, BasePlanCardio5Record? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 117 — `reference`

```dart
int hash(BasePlanCardio5Record? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 121 — `reference`

```dart
bool isValidKey(Object? o) => o is BasePlanCardio5Record;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/base_plan_flex_record.dart`

#### Line 10 — `reference`

```dart
class BasePlanFlexRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
BasePlanFlexRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 79 — `stream`

```dart
? parent.collection('basePlanFlex')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 83 — `stream`

```dart
parent.collection('basePlanFlex').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 85 — `stream`

```dart
static Stream<BasePlanFlexRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `stream`

```dart
ref.snapshots().map((s) => BasePlanFlexRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 88 — `stream`

```dart
static Future<BasePlanFlexRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 89 — `stream`

```dart
ref.get().then((s) => BasePlanFlexRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 91 — `stream`

```dart
static BasePlanFlexRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 92 — `stream`

```dart
BasePlanFlexRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 97 — `stream`

```dart
static BasePlanFlexRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 101 — `reference`

```dart
BasePlanFlexRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 105 — `reference`

```dart
'BasePlanFlexRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 112 — `reference`

```dart
other is BasePlanFlexRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 116 — `schema_helper`

```dart
Map<String, dynamic> createBasePlanFlexRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 130 — `reference`

```dart
class BasePlanFlexRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 131 — `reference`

```dart
implements Equality<BasePlanFlexRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 132 — `reference`

```dart
const BasePlanFlexRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 135 — `reference`

```dart
bool equals(BasePlanFlexRecord? e1, BasePlanFlexRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 149 — `reference`

```dart
int hash(BasePlanFlexRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 162 — `reference`

```dart
bool isValidKey(Object? o) => o is BasePlanFlexRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/base_plan_s_t_record.dart`

#### Line 10 — `reference`

```dart
class BasePlanSTRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
BasePlanSTRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 91 — `stream`

```dart
? parent.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 95 — `stream`

```dart
parent.collection('basePlanST').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 97 — `stream`

```dart
static Stream<BasePlanSTRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 98 — `stream`

```dart
ref.snapshots().map((s) => BasePlanSTRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 100 — `stream`

```dart
static Future<BasePlanSTRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 101 — `stream`

```dart
ref.get().then((s) => BasePlanSTRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 103 — `stream`

```dart
static BasePlanSTRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 104 — `stream`

```dart
BasePlanSTRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 109 — `stream`

```dart
static BasePlanSTRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 113 — `reference`

```dart
BasePlanSTRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 117 — `reference`

```dart
'BasePlanSTRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 124 — `reference`

```dart
other is BasePlanSTRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 128 — `schema_helper`

```dart
Map<String, dynamic> createBasePlanSTRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 142 — `reference`

```dart
class BasePlanSTRecordDocumentEquality implements Equality<BasePlanSTRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 143 — `reference`

```dart
const BasePlanSTRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 146 — `reference`

```dart
bool equals(BasePlanSTRecord? e1, BasePlanSTRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 162 — `reference`

```dart
int hash(BasePlanSTRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 177 — `reference`

```dart
bool isValidKey(Object? o) => o is BasePlanSTRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/cardio2_adapted_plan_record.dart`

#### Line 10 — `reference`

```dart
class Cardio2AdaptedPlanRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
Cardio2AdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 61 — `stream`

```dart
? parent.collection('Cardio2AdaptedPlan')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 62 — `stream`

```dart
: FirebaseFirestore.instance.collectionGroup('Cardio2AdaptedPlan');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 65 — `stream`

```dart
parent.collection('Cardio2AdaptedPlan').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 67 — `stream`

```dart
static Stream<Cardio2AdaptedPlanRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 68 — `stream`

```dart
ref.snapshots().map((s) => Cardio2AdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 70 — `stream`

```dart
static Future<Cardio2AdaptedPlanRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 72 — `stream`

```dart
ref.get().then((s) => Cardio2AdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 74 — `stream`

```dart
static Cardio2AdaptedPlanRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 75 — `stream`

```dart
Cardio2AdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 80 — `get`

```dart
static Cardio2AdaptedPlanRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 84 — `reference`

```dart
Cardio2AdaptedPlanRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 88 — `reference`

```dart
'Cardio2AdaptedPlanRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 95 — `reference`

```dart
other is Cardio2AdaptedPlanRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 99 — `schema_helper`

```dart
Map<String, dynamic> createCardio2AdaptedPlanRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 121 — `reference`

```dart
class Cardio2AdaptedPlanRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 122 — `reference`

```dart
implements Equality<Cardio2AdaptedPlanRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 123 — `reference`

```dart
const Cardio2AdaptedPlanRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 126 — `reference`

```dart
bool equals(Cardio2AdaptedPlanRecord? e1, Cardio2AdaptedPlanRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 136 — `reference`

```dart
int hash(Cardio2AdaptedPlanRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 146 — `reference`

```dart
bool isValidKey(Object? o) => o is Cardio2AdaptedPlanRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/cardio5_adapted_plan_record.dart`

#### Line 10 — `reference`

```dart
class Cardio5AdaptedPlanRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
Cardio5AdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 67 — `stream`

```dart
? parent.collection('Cardio5AdaptedPlan')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 68 — `stream`

```dart
: FirebaseFirestore.instance.collectionGroup('Cardio5AdaptedPlan');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 71 — `stream`

```dart
parent.collection('Cardio5AdaptedPlan').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 73 — `stream`

```dart
static Stream<Cardio5AdaptedPlanRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 74 — `stream`

```dart
ref.snapshots().map((s) => Cardio5AdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 76 — `stream`

```dart
static Future<Cardio5AdaptedPlanRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 78 — `stream`

```dart
ref.get().then((s) => Cardio5AdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 80 — `stream`

```dart
static Cardio5AdaptedPlanRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 81 — `stream`

```dart
Cardio5AdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `get`

```dart
static Cardio5AdaptedPlanRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 90 — `reference`

```dart
Cardio5AdaptedPlanRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 94 — `reference`

```dart
'Cardio5AdaptedPlanRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 101 — `reference`

```dart
other is Cardio5AdaptedPlanRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 105 — `schema_helper`

```dart
Map<String, dynamic> createCardio5AdaptedPlanRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 129 — `reference`

```dart
class Cardio5AdaptedPlanRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 130 — `reference`

```dart
implements Equality<Cardio5AdaptedPlanRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 131 — `reference`

```dart
const Cardio5AdaptedPlanRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 134 — `reference`

```dart
bool equals(Cardio5AdaptedPlanRecord? e1, Cardio5AdaptedPlanRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 145 — `reference`

```dart
int hash(Cardio5AdaptedPlanRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 156 — `reference`

```dart
bool isValidKey(Object? o) => o is Cardio5AdaptedPlanRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/exercise_baselines_record.dart`

#### Line 8 — `reference`

```dart
class ExerciseBaselinesRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 9 — `reference`

```dart
ExerciseBaselinesRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 49 — `stream`

```dart
static Stream<ExerciseBaselinesRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 50 — `stream`

```dart
ref.snapshots().map((s) => ExerciseBaselinesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 52 — `stream`

```dart
static Future<ExerciseBaselinesRecord?> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 56 — `stream`

```dart
return ExerciseBaselinesRecord.fromSnapshot(s);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 59 — `stream`

```dart
static ExerciseBaselinesRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 60 — `stream`

```dart
ExerciseBaselinesRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 67 — `reference`

```dart
'ExerciseBaselinesRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 74 — `reference`

```dart
other is ExerciseBaselinesRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 78 — `schema_helper`

```dart
Map<String, dynamic> createExerciseBaselinesRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/flex_adapted_plan_record.dart`

#### Line 10 — `reference`

```dart
class FlexAdaptedPlanRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
FlexAdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 97 — `stream`

```dart
? parent.collection('FlexAdaptedPlan')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 98 — `stream`

```dart
: FirebaseFirestore.instance.collectionGroup('FlexAdaptedPlan');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 101 — `stream`

```dart
parent.collection('FlexAdaptedPlan').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 103 — `stream`

```dart
static Stream<FlexAdaptedPlanRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 104 — `stream`

```dart
ref.snapshots().map((s) => FlexAdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 106 — `stream`

```dart
static Future<FlexAdaptedPlanRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 107 — `stream`

```dart
ref.get().then((s) => FlexAdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 109 — `stream`

```dart
static FlexAdaptedPlanRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 110 — `stream`

```dart
FlexAdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 115 — `stream`

```dart
static FlexAdaptedPlanRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 119 — `reference`

```dart
FlexAdaptedPlanRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 123 — `reference`

```dart
'FlexAdaptedPlanRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 130 — `reference`

```dart
other is FlexAdaptedPlanRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 134 — `schema_helper`

```dart
Map<String, dynamic> createFlexAdaptedPlanRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 150 — `reference`

```dart
class FlexAdaptedPlanRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 151 — `reference`

```dart
implements Equality<FlexAdaptedPlanRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 152 — `reference`

```dart
const FlexAdaptedPlanRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 155 — `reference`

```dart
bool equals(FlexAdaptedPlanRecord? e1, FlexAdaptedPlanRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 172 — `reference`

```dart
int hash(FlexAdaptedPlanRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 188 — `reference`

```dart
bool isValidKey(Object? o) => o is FlexAdaptedPlanRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/strength_adapted_plan_record.dart`

#### Line 10 — `reference`

```dart
class StrengthAdaptedPlanRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
StrengthAdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 97 — `stream`

```dart
? parent.collection('StrengthAdaptedPlan')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 98 — `stream`

```dart
: FirebaseFirestore.instance.collectionGroup('StrengthAdaptedPlan');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 101 — `stream`

```dart
parent.collection('StrengthAdaptedPlan').doc(id);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 103 — `stream`

```dart
static Stream<StrengthAdaptedPlanRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 104 — `stream`

```dart
ref.snapshots().map((s) => StrengthAdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 106 — `stream`

```dart
static Future<StrengthAdaptedPlanRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 108 — `stream`

```dart
ref.get().then((s) => StrengthAdaptedPlanRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 110 — `stream`

```dart
static StrengthAdaptedPlanRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 111 — `stream`

```dart
StrengthAdaptedPlanRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 116 — `get`

```dart
static StrengthAdaptedPlanRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 120 — `reference`

```dart
StrengthAdaptedPlanRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 124 — `reference`

```dart
'StrengthAdaptedPlanRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 131 — `reference`

```dart
other is StrengthAdaptedPlanRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 135 — `schema_helper`

```dart
Map<String, dynamic> createStrengthAdaptedPlanRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 147 — `reference`

```dart
class StrengthAdaptedPlanRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 148 — `reference`

```dart
implements Equality<StrengthAdaptedPlanRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 149 — `reference`

```dart
const StrengthAdaptedPlanRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 152 — `reference`

```dart
bool equals(StrengthAdaptedPlanRecord? e1, StrengthAdaptedPlanRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 169 — `reference`

```dart
int hash(StrengthAdaptedPlanRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 185 — `reference`

```dart
bool isValidKey(Object? o) => o is StrengthAdaptedPlanRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/backend/schema/strength_training_workout_records_record.dart`

#### Line 10 — `reference`

```dart
class StrengthTrainingWorkoutRecordsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 11 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 148 — `stream`

```dart
static Stream<StrengthTrainingWorkoutRecordsRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 152 — `stream`

```dart
.map((s) => StrengthTrainingWorkoutRecordsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 154 — `stream`

```dart
static Future<StrengthTrainingWorkoutRecordsRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 158 — `stream`

```dart
.then((s) => StrengthTrainingWorkoutRecordsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 160 — `stream`

```dart
static StrengthTrainingWorkoutRecordsRecord fromSnapshot(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 162 — `get`

```dart
StrengthTrainingWorkoutRecordsRecord._(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 167 — `reference`

```dart
static StrengthTrainingWorkoutRecordsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 171 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 175 — `reference`

```dart
'StrengthTrainingWorkoutRecordsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 182 — `reference`

```dart
other is StrengthTrainingWorkoutRecordsRecord &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 186 — `schema_helper`

```dart
Map<String, dynamic> createStrengthTrainingWorkoutRecordsRecordData({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 208 — `reference`

```dart
class StrengthTrainingWorkoutRecordsRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 209 — `reference`

```dart
implements Equality<StrengthTrainingWorkoutRecordsRecord> {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 210 — `reference`

```dart
const StrengthTrainingWorkoutRecordsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 213 — `reference`

```dart
bool equals(StrengthTrainingWorkoutRecordsRecord? e1,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 214 — `reference`

```dart
StrengthTrainingWorkoutRecordsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 238 — `reference`

```dart
int hash(StrengthTrainingWorkoutRecordsRecord? e) =>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 262 — `reference`

```dart
bool isValidKey(Object? o) => o is StrengthTrainingWorkoutRecordsRecord;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 22499 — `set`

```dart
.collection('basePlanFlex')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 22591 — `set`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/coaching_dashboard_widget.dart`

#### Line 14920 — `add`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/exercise_baselines_quiz_widget.dart`

#### Line 97 — `reference`

```dart
ExerciseBaselinesRecord? _baselines;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 145 — `get`

```dart
final ref = ExerciseBaselinesRecord.createDoc(currentUserReference!);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 146 — `get`

```dart
final doc = await ExerciseBaselinesRecord.getDocumentOnce(ref);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 244 — `reference`

```dart
final ExerciseBaselinesRecord? baselines;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 542 — `reference`

```dart
final ref = ExerciseBaselinesRecord.createDoc(currentUserReference!);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 564 — `schema_helper`

```dart
createExerciseBaselinesRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 863 — `reference`

```dart
final ref = ExerciseBaselinesRecord.createDoc(currentUserReference!);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 884 — `schema_helper`

```dart
createExerciseBaselinesRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1054 — `reference`

```dart
final ExerciseBaselinesRecord? baselines;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/flex_analytics_widget.dart`

#### Line 815 — `get`

```dart
.collection('exerciseGoals')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4703 — `add`

```dart
.collection('exerciseGoals')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/flexibility_training_plans_widget.dart`

#### Line 517 — `add`

```dart
_firestore.collection('users').doc(userId).collection('basePlanFlex');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 786 — `set`

```dart
.collection('basePlanFlex')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 860 — `update`

```dart
.collection('basePlanFlex')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1076 — `set`

```dart
.collection('basePlanFlex')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 15874 — `reference`

```dart
final countBasePlanCopy2 = await queryBasePlanSTRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15886 — `reference`

```dart
if (countBasePlanCopy2 > 0) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15888 — `reference`

```dart
final queryBasePlanCopy2 = await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15901 — `reference`

```dart
if (queryBasePlanCopy2 != null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15902 — `reference`

```dart
await StrengthAdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15906 — `schema_helper`

```dart
...createStrengthAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15910 — `reference`

```dart
'exercise': queryBasePlanCopy2.exercise,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15911 — `reference`

```dart
'startingweight': queryBasePlanCopy2.weight,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15912 — `reference`

```dart
'sets': queryBasePlanCopy2.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15913 — `reference`

```dart
'reps': queryBasePlanCopy2.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15914 — `reference`

```dart
'tempo': queryBasePlanCopy2.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15915 — `reference`

```dart
'challengelevel': queryBasePlanCopy2.challenge,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15916 — `reference`

```dart
'failuretype': queryBasePlanCopy2.failureType,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15917 — `reference`

```dart
'muscleGroup': queryBasePlanCopy2.muscleGroup,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 15918 — `reference`

```dart
'restperiod': queryBasePlanCopy2.restTime,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16002 — `reference`

```dart
BasePlanSTRecord? queryBasePlan = await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16012 — `reference`

```dart
if (queryBasePlan == null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16013 — `reference`

```dart
queryBasePlan = await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16022 — `reference`

```dart
if (queryBasePlan == null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16023 — `reference`

```dart
queryBasePlan = await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16045 — `reference`

```dart
if (queryBasePlan != null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16127 — `reference`

```dart
baseExercisesList: queryBasePlan.exercise,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16128 — `reference`

```dart
baseSetsList: queryBasePlan.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16129 — `reference`

```dart
baseRepsList: queryBasePlan.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16130 — `reference`

```dart
baseTempoList: queryBasePlan.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16131 — `reference`

```dart
baseChallengeList: queryBasePlan.challenge,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16132 — `reference`

```dart
baseFailureTypeList: queryBasePlan.failureType,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16133 — `reference`

```dart
basePrimaryMusclesList: queryBasePlan.muscleGroup,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16134 — `reference`

```dart
baseSecondaryMusclesList: queryBasePlan.muscleGroup,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16185 — `set`

```dart
await StrengthAdaptedPlanRecord.createDoc(userRef, id: '1').set({
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16186 — `schema_helper`

```dart
...createStrengthAdaptedPlanRecordData(idealTimeQuota: timeQuota),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16606 — `reference`

```dart
final countBasePlan2 = await queryBasePlanFlexRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16618 — `reference`

```dart
if (countBasePlan2 > 0) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16620 — `reference`

```dart
final queryBasePlan2 = await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16633 — `reference`

```dart
if (queryBasePlan2 != null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16634 — `reference`

```dart
await FlexAdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16638 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16644 — `reference`

```dart
'exercise': queryBasePlan2.exercise,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16645 — `reference`

```dart
'startingweight': queryBasePlan2.weight,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16646 — `reference`

```dart
'sets': queryBasePlan2.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16647 — `reference`

```dart
'reps': queryBasePlan2.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16648 — `reference`

```dart
'tempo': queryBasePlan2.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16649 — `reference`

```dart
'challengelevel': queryBasePlan2.challenge,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16650 — `reference`

```dart
'restperiod': queryBasePlan2.restTime,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16707 — `reference`

```dart
BasePlanFlexRecord? queryBasePlan21 = await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16717 — `reference`

```dart
if (queryBasePlan21 == null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16718 — `reference`

```dart
queryBasePlan21 = await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16727 — `reference`

```dart
if (queryBasePlan21 == null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16728 — `reference`

```dart
queryBasePlan21 = await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16811 — `reference`

```dart
if (queryBasePlan21 != null) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16817 — `reference`

```dart
'Base Plan Exercises: ${queryBasePlan21.exercise.toList().toString()}Base Plan Sets: ${queryBasePlan21.sets.toList().toString()}Base Plan Reps: ${queryBasePlan21.reps.toList().toString()}Base Plan Weight:${queryBasePlan21.weight.toList().to
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16821 — `reference`

```dart
await FlexAdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16825 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16885 — `reference`

```dart
await FlexAdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 16889 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17224 — `reference`

```dart
final basePlanC2a = await queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17230 — `reference`

```dart
await Cardio2AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17234 — `schema_helper`

```dart
createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17283 — `reference`

```dart
final basePlanC2b = await queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17339 — `reference`

```dart
await Cardio2AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17343 — `schema_helper`

```dart
createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17644 — `reference`

```dart
final c5a = await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17650 — `reference`

```dart
await Cardio5AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17654 — `schema_helper`

```dart
createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17704 — `reference`

```dart
final c5b = await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17753 — `reference`

```dart
await Cardio5AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17757 — `schema_helper`

```dart
createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/resistance_training_plans_widget.dart`

#### Line 534 — `add`

```dart
_firestore.collection('users').doc(userId).collection('basePlanST');
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 809 — `set`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 880 — `update`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1108 — `set`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/strength_analytics_widget.dart`

#### Line 1260 — `get`

```dart
.collection('exerciseGoals')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4688 — `add`

```dart
.collection('exerciseGoals')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/custom_code/widgets/strength_plan_widget.dart`

#### Line 202 — `get`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}`; prefer watch over repeated get() |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1365 — `set`

```dart
.collection('basePlanST')
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_c_v/cardio2_track/cardio2_track_widget.dart`

#### Line 54 — `stream`

```dart
return StreamBuilder<List<Cardio2AdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 55 — `stream`

```dart
stream: queryCardio2AdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 82 — `reference`

```dart
List<Cardio2AdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 83 — `reference`

```dart
cardio2TrackCardio2AdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 88 — `reference`

```dart
final cardio2TrackCardio2AdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 89 — `reference`

```dart
cardio2TrackCardio2AdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 90 — `reference`

```dart
? cardio2TrackCardio2AdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 332 — `reference`

```dart
cardio2TrackCardio2AdaptedPlanRecord?.startPace,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 439 — `reference`

```dart
'${cardio2TrackCardio2AdaptedPlanRecord?.hRLow.toString()} - ${cardio2TrackCardio2AdaptedPlanRecord?.hRHigh.toString()} BPM',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 597 — `reference`

```dart
(cardio2TrackCardio2AdaptedPlanRecord!.idealDuration * 60000).round(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1416 — `reference`

```dart
}(_model.timerDMilliseconds.toDouble(), cardio2TrackCardio2AdaptedPlanRecord.idealDuration),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1800 — `reference`

```dart
cardio2TrackCardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1806 — `reference`

```dart
idealTime: cardio2TrackCardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1823 — `reference`

```dart
cardio2TrackCardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1825 — `reference`

```dart
pace: cardio2TrackCardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_c_v/cardio5_track/cardio5_track_widget.dart`

#### Line 57 — `stream`

```dart
return StreamBuilder<List<Cardio5AdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 58 — `stream`

```dart
stream: queryCardio5AdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 85 — `reference`

```dart
List<Cardio5AdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 91 — `reference`

```dart
final cardio5TrackCardio5AdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 92 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 93 — `reference`

```dart
? cardio5TrackCardio5AdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 183 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 190 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 194 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 233 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord!
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 430 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 653 — `reference`

```dart
'${cardio5TrackCardio5AdaptedPlanRecord?.hRLow.toString()} - ${cardio5TrackCardio5AdaptedPlanRecord?.hRHigh.toString()} BPM',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1064 — `reference`

```dart
((cardio5TrackCardio5AdaptedPlanRecord!.idealDuration /
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1206 — `reference`

```dart
((cardio5TrackCardio5AdaptedPlanRecord.idealDuration /
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1496 — `reference`

```dart
((cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1676 — `reference`

```dart
((cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2521 — `reference`

```dart
}(_model.curSetMilliseconds.toDouble(), cardio5TrackCardio5AdaptedPlanRecord.idealDuration),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2859 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2866 — `reference`

```dart
idealTime: cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2869 — `reference`

```dart
pace: cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2926 — `reference`

```dart
cardio5TrackCardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3801 — `reference`

```dart
}(_model.totaltimeMilliseconds.toDouble(), cardio5TrackCardio5AdaptedPlanRecord.idealDuration))
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_c_v/cardiovascular_main/cardiovascular_main_model.dart`

#### Line 43 — `reference`

```dart
BasePlanCardio2Record? basePlanC2a;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 57 — `reference`

```dart
BasePlanCardio2Record? basePlanC2b;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 61 — `reference`

```dart
BasePlanCardio5Record? c5a;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 75 — `reference`

```dart
BasePlanCardio5Record? c5b;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 94 — `reference`

```dart
BasePlanCardio2Record? basePlanC2a2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 112 — `reference`

```dart
BasePlanCardio5Record? schedule2Mo2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 126 — `reference`

```dart
BasePlanCardio5Record? schedule2Mo2a;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_c_v/cardiovascular_main/cardiovascular_main_widget.dart`

#### Line 1936 — `reference`

```dart
await queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1945 — `reference`

```dart
await Cardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1950 — `schema_helper`

```dart
createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3018 — `reference`

```dart
await queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3027 — `reference`

```dart
await Cardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3032 — `schema_helper`

```dart
createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3444 — `reference`

```dart
await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3453 — `reference`

```dart
await Cardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3458 — `schema_helper`

```dart
createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4528 — `reference`

```dart
await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4537 — `reference`

```dart
await Cardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4542 — `schema_helper`

```dart
createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6654 — `reference`

```dart
_model.basePlanC2a2 = await queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6660 — `reference`

```dart
await Cardio2AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6663 — `set`

```dart
).set(createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 7526 — `reference`

```dart
await Cardio2AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 7533 — `schema_helper`

```dart
createCardio2AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 7957 — `reference`

```dart
_model.schedule2Mo2 = await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 7963 — `reference`

```dart
await Cardio5AdaptedPlanRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 7966 — `set`

```dart
).set(createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.upsertWorkoutLog(...); upsertPlanDay(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; trigger nutrient_day_adjustments on calorie burn write |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 8841 — `reference`

```dart
await queryBasePlanCardio5RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 8849 — `reference`

```dart
await Cardio5AdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 8854 — `schema_helper`

```dart
createCardio5AdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_c_v/info_pages/plans_cardio/plans_cardio_widget.dart`

#### Line 709 — `stream`

```dart
child: StreamBuilder<List<BasePlanCardio2Record>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 710 — `stream`

```dart
stream: queryBasePlanCardio2Record(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 729 — `reference`

```dart
List<BasePlanCardio2Record> rowBasePlanCardio2RecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 730 — `reference`

```dart
final rowBasePlanCardio2Record = rowBasePlanCardio2RecordList.isNotEmpty ? rowBasePlanCardio2RecordList.first : null;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 749 — `reference`

```dart
rowBasePlanCardio2Record?.startPace.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 947 — `stream`

```dart
child: StreamBuilder<List<BasePlanCardio5Record>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 948 — `stream`

```dart
stream: queryBasePlanCardio5Record(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 967 — `reference`

```dart
List<BasePlanCardio5Record> rowBasePlanCardio5RecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 972 — `reference`

```dart
final rowBasePlanCardio5Record = rowBasePlanCardio5RecordList.isNotEmpty ? rowBasePlanCardio5RecordList.first : null;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 991 — `reference`

```dart
rowBasePlanCardio5Record?.startPace.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_main_desktop/flexibility_main_desktop_model.dart`

#### Line 41 — `reference`

```dart
BasePlanFlexRecord? queryBasePlan2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_main_desktop/flexibility_main_desktop_widget.dart`

#### Line 1223 — `reference`

```dart
_model.queryBasePlan2 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1224 — `reference`

```dart
await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1236 — `reference`

```dart
await FlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1241 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1250 — `reference`

```dart
.queryBasePlan2?.exercise,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1252 — `reference`

```dart
.queryBasePlan2?.weight,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1254 — `reference`

```dart
.queryBasePlan2?.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1256 — `reference`

```dart
.queryBasePlan2?.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1258 — `reference`

```dart
.queryBasePlan2?.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1260 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1263 — `reference`

```dart
.queryBasePlan2?.restTime,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2883 — `reference`

```dart
await FlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2888 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_main_mobile/flexibility_main_mobile_model.dart`

#### Line 42 — `reference`

```dart
int? countBasePlan2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 44 — `reference`

```dart
BasePlanFlexRecord? queryBasePlan2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 59 — `reference`

```dart
int? countBasePlan21;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 61 — `reference`

```dart
BasePlanFlexRecord? queryBasePlan21;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_main_mobile/flexibility_main_mobile_widget.dart`

#### Line 1455 — `reference`

```dart
_model.countBasePlan2 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1456 — `reference`

```dart
await queryBasePlanFlexRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1475 — `reference`

```dart
.countBasePlan2! >
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1477 — `reference`

```dart
_model.queryBasePlan2 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1478 — `reference`

```dart
await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1501 — `reference`

```dart
await FlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1506 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1517 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1520 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1523 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1526 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1529 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1532 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1535 — `reference`

```dart
.queryBasePlan2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3000 — `reference`

```dart
_model.countBasePlan21 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3001 — `reference`

```dart
await queryBasePlanFlexRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3022 — `reference`

```dart
.countBasePlan21! >
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3024 — `reference`

```dart
_model.queryBasePlan21 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3025 — `reference`

```dart
await queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3052 — `reference`

```dart
'Base Plan Exercises: ${_model.queryBasePlan21!.exercise.toList().toString()}Base Plan Sets: ${_model.queryBasePlan21!.sets.toList().toString()}Base Plan Reps: ${_model.queryBasePlan21!.reps.toList().toString()}Base Plan Weight:${_model.que
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3066 — `reference`

```dart
await FlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3071 — `schema_helper`

```dart
...createFlexAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_track/flexibility_track_widget.dart`

#### Line 5 — `reference`

```dart
/// Routes to FlexAdaptedPlan and records_FlexTrain collections.
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_track_desktop/flexibility_track_desktop_widget.dart`

#### Line 220 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 221 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 240 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 241 — `reference`

```dart
mainTrackerFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 243 — `reference`

```dart
final mainTrackerFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 244 — `reference`

```dart
mainTrackerFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 245 — `reference`

```dart
? mainTrackerFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 334 — `stream`

```dart
List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 336 — `stream`

```dart
queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 360 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 361 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 363 — `reference`

```dart
final overviewColumnFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 364 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 366 — `reference`

```dart
? overviewColumnFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 530 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.exercise.elementAtOrNull(FFAppState().varCurrentExerF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 609 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.sets.elementAtOrNull(FFAppState().varCurTotalSetF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 670 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.reps.elementAtOrNull(FFAppState().varCurrentRepF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 726 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(FFAppState().varCurrentWeightF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 807 — `reference`

```dart
if (overviewColumnFlexAdaptedPlanRecord!.challengelevel.elementAtOrNull(FFAppState().varChallengeF)! <= 3) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 809 — `reference`

```dart
} else if ((overviewColumnFlexAdaptedPlanRecord.challengelevel.elementAtOrNull(FFAppState().varChallengeF)! <= 7) && (overviewColumnFlexAdaptedPlanRecord.challengelevel.elementAtOrNull(FFAppState().varChallengeF)! > 3)) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 811 — `reference`

```dart
} else if ((overviewColumnFlexAdaptedPlanRecord.challengelevel.elementAtOrNull(FFAppState().varChallengeF)! <= 10) && (overviewColumnFlexAdaptedPlanRecord.challengelevel.elementAtOrNull(FFAppState().varChallengeF)! > 7)) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 859 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1191 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.restperiod.elementAtOrNull(FFAppState().varRestF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1301 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord!.tempo.elementAtOrNull(FFAppState().varTempoF)!,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1351 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord.tempo.elementAtOrNull(FFAppState().varTempoF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1392 — `reference`

```dart
sequence: overviewColumnFlexAdaptedPlanRecord.tempo.elementAtOrNull(FFAppState().varTempoF)!,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1433 — `reference`

```dart
mainTrackerFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1764 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1765 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1786 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1787 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1792 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1794 — `reference`

```dart
final bGlistFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1795 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList[
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1934 — `reference`

```dart
FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1936 — `reference`

```dart
queryFlexAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1962 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1963 — `reference`

```dart
updateButtonFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1965 — `reference`

```dart
final updateButtonFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1966 — `reference`

```dart
updateButtonFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1968 — `reference`

```dart
? updateButtonFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1991 — `reference`

```dart
updateButtonFlexAdaptedPlanRecord!
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2265 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2266 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2285 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2286 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2288 — `stream`

```dart
final promptRepQuizFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2289 — `stream`

```dart
promptRepQuizFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2290 — `stream`

```dart
? promptRepQuizFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2463 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2631 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3658 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.reps.elementAtOrNull(FFAppState().varCurrentRep))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3666 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(FFAppState().varCurrentWeight))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3674 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallenge))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3927 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4503 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.reps.elementAtOrNull(FFAppState().varCurrentRepF))
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4516 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(FFAppState().varCurrentWeightF))
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4529 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF))
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4549 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4638 — `reference`

```dart
if (((promptRepQuizFlexAdaptedPlanRecord?.exercise.elementAtOrNull(FFAppState().varCurrentExerF)) ==
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4639 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4642 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord?.sets.lastOrNull)) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4676 — `reference`

```dart
exercise: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4683 — `reference`

```dart
repsGoal: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4696 — `reference`

```dart
weightGoal: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4707 — `reference`

```dart
challengeGoal: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4726 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.reps.elementAtOrNull(_model.varCurrentRep))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4734 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(_model.varCurrentWeight))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4742 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(_model.varChallenge))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4755 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(_model.varChallenge))?.toDouble(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4836 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord?.sets.elementAtOrNull(FFAppState().varCurTotalSetF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5056 — `stream`

```dart
List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5057 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5078 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5079 — `reference`

```dart
containerFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5081 — `reference`

```dart
final containerFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5082 — `reference`

```dart
containerFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5084 — `reference`

```dart
? containerFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/flexibility_track_mobile2/flexibility_track_mobile2_widget.dart`

#### Line 190 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 191 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 210 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 211 — `stream`

```dart
mainTrackerFlexAdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 212 — `stream`

```dart
final mainTrackerFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 213 — `stream`

```dart
mainTrackerFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 214 — `stream`

```dart
? mainTrackerFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 223 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 224 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 243 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 244 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 246 — `reference`

```dart
final overviewColumnFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 247 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 248 — `reference`

```dart
? overviewColumnFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 328 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 525 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.sets.elementAtOrNull(FFAppState().varCurTotalSetF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 541 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.reps.elementAtOrNull(FFAppState().varCurrentRepF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 560 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(FFAppState().varCurrentWeight))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 586 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 592 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 597 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 603 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 608 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(FFAppState().varChallengeF),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 648 — `reference`

```dart
if (((mainTrackerFlexAdaptedPlanRecord?.exercise.elementAtOrNull(FFAppState().varCurrentExerF)) == mainTrackerFlexAdaptedPlanRecord?.exercise.lastOrNull) && (FFAppState().varActiveSetF == mainTrackerFlexAdaptedPlanRecord?.sets.lastOrNull)) 
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 671 — `reference`

```dart
if (!(FFAppState().varActiveSetF > mainTrackerFlexAdaptedPlanRecord!.sets.elementAtOrNull(FFAppState().varCurTotalSetF)! ? false : true)) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1006 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.restperiod.elementAtOrNull(FFAppState().varRestF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1088 — `reference`

```dart
(overviewColumnFlexAdaptedPlanRecord?.tempo.elementAtOrNull(FFAppState().varTempoF))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1121 — `reference`

```dart
sequence: overviewColumnFlexAdaptedPlanRecord!.tempo.elementAtOrNull(FFAppState().varTempoF)!,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1144 — `reference`

```dart
sequence: overviewColumnFlexAdaptedPlanRecord.tempo.elementAtOrNull(FFAppState().varTempoF)!,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1174 — `stream`

```dart
isEqualTo: mainTrackerFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1407 — `reference`

```dart
mainTrackerFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1412 — `reference`

```dart
overviewColumnFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1517 — `reference`

```dart
'Tempo: ${valueOrDefault<String>((overviewColumnFlexAdaptedPlanRecord.tempo.elementAtOrNull(FFAppState().varTempoF))?.toString(), '0')}',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1881 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1882 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1901 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1902 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1906 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList.length,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1908 — `reference`

```dart
final bGlistFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1909 — `reference`

```dart
bGlistFlexAdaptedPlanRecordList[bGlistIndex];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2035 — `reference`

```dart
FutureBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2036 — `reference`

```dart
future: queryFlexAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2057 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2058 — `reference`

```dart
updateButtonFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2060 — `reference`

```dart
final updateButtonFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2061 — `reference`

```dart
updateButtonFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2063 — `reference`

```dart
? updateButtonFlexAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2078 — `reference`

```dart
updateButtonFlexAdaptedPlanRecord!
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2281 — `stream`

```dart
StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2282 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2301 — `stream`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2302 — `stream`

```dart
promptRepQuizFlexAdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2303 — `stream`

```dart
final promptRepQuizFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2304 — `stream`

```dart
promptRepQuizFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2305 — `stream`

```dart
? promptRepQuizFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2411 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2614 — `reference`

```dart
(promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3401 — `reference`

```dart
}(promptRepQuizFlexAdaptedPlanRecord!.reps.elementAtOrNull(FFAppState().varCurrentRepF)!.toDouble(), double.parse(_model.repsTextController.text), promptRepQuizFlexAdaptedPlanRecord.startingweight.elementAtOrNull(FFAppState().varCurrentWeig
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3649 — `reference`

```dart
}(promptRepQuizFlexAdaptedPlanRecord!.challengelevel.elementAtOrNull(FFAppState().varChallengeF)!.toDouble(), _model.sliderValue!),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4214 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord!
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4223 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4232 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4251 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4343 — `reference`

```dart
if (((promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4348 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4353 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4384 — `reference`

```dart
exercise: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4391 — `reference`

```dart
repsGoal: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4406 — `reference`

```dart
weightGoal: promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4419 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4455 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4463 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4471 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4497 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4570 — `reference`

```dart
promptRepQuizFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4757 — `stream`

```dart
child: StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4758 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4778 — `reference`

```dart
List<FlexAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4779 — `reference`

```dart
containerFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4781 — `reference`

```dart
final containerFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4782 — `reference`

```dart
containerFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4783 — `reference`

```dart
? containerFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 5277 — `reference`

```dart
containerFlexAdaptedPlanRecord!.idealTimeQuota))
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/info_pages/plans_flexibility_desktop/plans_flexibility_desktop_widget.dart`

#### Line 671 — `stream`

```dart
BasePlanFlexRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 673 — `stream`

```dart
queryBasePlanFlexRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 710 — `reference`

```dart
List<BasePlanFlexRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 711 — `reference`

```dart
containerBasePlanFlexRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 719 — `reference`

```dart
final containerBasePlanFlexRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 720 — `reference`

```dart
containerBasePlanFlexRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 722 — `reference`

```dart
? containerBasePlanFlexRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 824 — `reference`

```dart
final planItem = containerBasePlanFlexRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 869 — `stream`

```dart
isEqualTo: containerBasePlanFlexRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 949 — `reference`

```dart
containerBasePlanFlexRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 992 — `reference`

```dart
(containerBasePlanFlexRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1030 — `reference`

```dart
(containerBasePlanFlexRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1134 — `reference`

```dart
(containerBasePlanFlexRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1183 — `reference`

```dart
(containerBasePlanFlexRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1223 — `reference`

```dart
(containerBasePlanFlexRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/start_screen_flex_track/start_screen_flex_track_widget.dart`

#### Line 54 — `stream`

```dart
child: StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 55 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 78 — `reference`

```dart
List<FlexAdaptedPlanRecord> beginScreenFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 80 — `reference`

```dart
final beginScreenFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 81 — `reference`

```dart
beginScreenFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 82 — `reference`

```dart
? beginScreenFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 200 — `reference`

```dart
beginScreenFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 275 — `reference`

```dart
beginScreenFlexAdaptedPlanRecord?.exercise.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 327 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.sets.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 365 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.reps.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 543 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 587 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 649 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.tempo.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 693 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.restperiod.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_f_l/start_screen_flex_track_mobile/start_screen_flex_track_mobile_widget.dart`

#### Line 58 — `stream`

```dart
child: StreamBuilder<List<FlexAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 59 — `stream`

```dart
stream: queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 78 — `reference`

```dart
List<FlexAdaptedPlanRecord> beginScreenFlexAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 84 — `reference`

```dart
final beginScreenFlexAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 85 — `reference`

```dart
beginScreenFlexAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 86 — `reference`

```dart
? beginScreenFlexAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 186 — `reference`

```dart
beginScreenFlexAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 260 — `reference`

```dart
beginScreenFlexAdaptedPlanRecord?.exercise.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 313 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.sets.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 351 — `reference`

```dart
'Goal: ${(beginScreenFlexAdaptedPlanRecord?.reps.elementAtOrNull(exerIndex))?.toString()}',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 531 — `reference`

```dart
'Goal: ${(beginScreenFlexAdaptedPlanRecord?.startingweight.elementAtOrNull(exerIndex))?.toString()}',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 572 — `reference`

```dart
'Goal: ${(beginScreenFlexAdaptedPlanRecord?.challengelevel.elementAtOrNull(exerIndex))?.toString()}',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 632 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.tempo.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 676 — `reference`

```dart
(beginScreenFlexAdaptedPlanRecord?.restperiod.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/info_pages/plans_s_t_desktop/plans_s_t_desktop_widget.dart`

#### Line 863 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 865 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 900 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 901 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 910 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 912 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 985 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1030 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1110 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1153 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1191 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1295 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1335 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1375 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1424 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1464 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1726 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1728 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1763 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1764 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1773 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1775 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1848 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1893 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1973 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2016 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2054 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2158 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2198 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2238 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2287 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2327 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2589 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2591 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2626 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2627 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2636 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2638 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2711 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2756 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2836 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2879 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2917 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3021 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3061 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3101 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3150 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3190 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/start_screen_track_desktop/start_screen_track_desktop_widget.dart`

#### Line 56 — `stream`

```dart
child: StreamBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 57 — `stream`

```dart
stream: queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 76 — `reference`

```dart
List<StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 77 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 78 — `reference`

```dart
final beginScreenStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 79 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 80 — `reference`

```dart
? beginScreenStrengthAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 222 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 289 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord?.exercise.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 311 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord?.muscleGroup.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 354 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord?.sets.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 391 — `reference`

```dart
'Goal: ${(beginScreenStrengthAdaptedPlanRecord?.reps.elementAtOrNull(exerIndex))?.toString()}',
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 529 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord?.startingweight.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 569 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord?.challengelevel.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 623 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord?.tempo.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 663 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord?.restperiod.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 713 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord?.failuretype.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 923 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord!
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 963 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1003 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1043 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1083 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1123 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1163 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1203 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1243 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1283 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1323 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1363 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1403 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1443 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1483 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1523 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1563 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1603 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1643 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1684 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1725 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1766 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1807 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1848 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1889 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1929 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1969 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2009 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2049 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2089 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2129 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2170 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2211 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2252 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2292 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2332 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2372 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2412 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2452 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2492 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2533 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2574 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2615 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2656 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2697 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2738 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2778 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2818 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2858 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2899 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2940 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2981 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3021 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3061 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3101 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3141 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3181 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3221 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3262 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3303 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3442 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3451 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3460 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3474 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3483 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3492 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3506 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3515 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3524 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3538 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3547 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3556 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3570 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3579 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3588 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3602 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3611 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3620 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3634 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3643 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3652 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3666 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3675 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3684 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3698 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3707 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3716 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3730 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3739 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3748 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3762 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3771 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3780 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3794 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3803 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3812 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3826 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3835 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3844 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3859 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3868 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3877 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3892 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3901 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3910 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3924 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3933 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3942 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3956 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3965 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3974 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3988 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3997 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4006 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4020 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4029 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4038 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4052 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4061 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4070 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/startscreensttrack_mobile/startscreensttrack_mobile_model.dart`

#### Line 14 — `stream`

```dart
Stream<List<StrengthAdaptedPlanRecord>>? _planStreamCache;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 17 — `stream`

```dart
Stream<List<StrengthAdaptedPlanRecord>> getPlanStream(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 22 — `stream`

```dart
_planStreamCache = queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/startscreensttrack_mobile/startscreensttrack_mobile_widget.dart`

#### Line 56 — `stream`

```dart
child: StreamBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 105 — `reference`

```dart
List<StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 106 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 107 — `reference`

```dart
final beginScreenStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 108 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 109 — `reference`

```dart
? beginScreenStrengthAdaptedPlanRecordList.first
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 112 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord == null ||
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 113 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.exercise.isEmpty &&
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 114 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord.sets.isEmpty)) {
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 328 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 397 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord.exercise.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 415 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord.muscleGroup.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 458 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.sets.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 496 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.reps.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 654 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.startingweight.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 694 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.challengelevel.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 750 — `reference`

```dart
(beginScreenStrengthAdaptedPlanRecord.tempo.elementAtOrNull(exerIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 790 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord.restperiod.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 845 — `reference`

```dart
beginScreenStrengthAdaptedPlanRecord.failuretype.elementAtOrNull(exerIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 953 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 987 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1021 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1055 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1089 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1123 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1157 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1191 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1225 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1259 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1293 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1327 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1361 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1396 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1431 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1466 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1500 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1534 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1568 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1603 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1638 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1673 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1708 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1743 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1778 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1813 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1848 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1883 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1917 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1951 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1985 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2020 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2055 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2090 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2124 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2158 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2192 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2227 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2262 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2297 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2332 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2367 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2402 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2437 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2472 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2507 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2541 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2575 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2609 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2644 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2679 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2714 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2748 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2782 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2816 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2851 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2886 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2921 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2956 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2991 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3090 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3098 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3106 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3119 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3128 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3137 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3151 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3160 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3169 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3183 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3192 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3201 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3215 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3224 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3233 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3247 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3256 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3265 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3279 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3288 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3297 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3311 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3320 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3329 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3343 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3352 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3361 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3375 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3383 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3391 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3404 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3413 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3422 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3436 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3444 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3452 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3465 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3474 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3483 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3497 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3506 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3515 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3529 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3538 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3547 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3561 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3570 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3579 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3593 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3602 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3611 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3625 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3634 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3643 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3657 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3666 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3675 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3689 — `reference`

```dart
if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3698 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3707 — `reference`

```dart
} else if (beginScreenStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/strength_training_main_desktop/strength_training_main_desktop_model.dart`

#### Line 28 — `reference`

```dart
BasePlanSTRecord? queryBasePlanCopy;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 47 — `reference`

```dart
BasePlanSTRecord? queryBasePlan;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/strength_training_main_desktop/strength_training_main_desktop_widget.dart`

#### Line 107 — `stream`

```dart
StreamBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 108 — `stream`

```dart
stream: queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 128 — `reference`

```dart
List<StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 129 — `stream`

```dart
overviewColumnStrengthAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 131 — `stream`

```dart
final overviewColumnStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 132 — `stream`

```dart
overviewColumnStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 134 — `stream`

```dart
? overviewColumnStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4375 — `reference`

```dart
// queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4376 — `reference`

```dart
_model.queryBasePlanCopy =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4377 — `reference`

```dart
await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4399 — `reference`

```dart
await StrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4404 — `schema_helper`

```dart
...createStrengthAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4410 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4413 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4416 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4419 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4422 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4425 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4428 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4431 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4434 — `reference`

```dart
.queryBasePlanCopy
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6317 — `reference`

```dart
// queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6318 — `reference`

```dart
_model.queryBasePlan =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6319 — `reference`

```dart
await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6360 — `reference`

```dart
_model.queryBasePlan?.exercise,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6362 — `reference`

```dart
_model.queryBasePlan?.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6364 — `reference`

```dart
_model.queryBasePlan?.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6366 — `reference`

```dart
_model.queryBasePlan?.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6368 — `reference`

```dart
_model.queryBasePlan?.challenge,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6370 — `reference`

```dart
.queryBasePlan?.failureType,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6372 — `reference`

```dart
.queryBasePlan?.muscleGroup,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 6374 — `reference`

```dart
.queryBasePlan?.muscleGroup,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/strength_training_main_mobile/strength_training_main_mobile_model.dart`

#### Line 32 — `reference`

```dart
int? countBasePlanCopy2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 34 — `reference`

```dart
BasePlanSTRecord? queryBasePlanCopy2;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 53 — `reference`

```dart
int? countBasePlan;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 55 — `reference`

```dart
BasePlanSTRecord? queryBasePlan;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/strength_training_main_mobile/strength_training_main_mobile_widget.dart`

#### Line 153 — `stream`

```dart
StreamBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 154 — `stream`

```dart
stream: queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 174 — `reference`

```dart
List<StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 175 — `reference`

```dart
overviewColumnStrengthAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 177 — `stream`

```dart
final overviewColumnStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 178 — `stream`

```dart
overviewColumnStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 180 — `stream`

```dart
? overviewColumnStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2732 — `reference`

```dart
// countBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2733 — `reference`

```dart
_model.countBasePlanCopy2 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2734 — `reference`

```dart
await queryBasePlanSTRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2755 — `reference`

```dart
.countBasePlanCopy2! >
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2757 — `reference`

```dart
// queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2758 — `reference`

```dart
_model.queryBasePlanCopy2 =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2759 — `reference`

```dart
await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2783 — `reference`

```dart
await StrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2788 — `schema_helper`

```dart
...createStrengthAdaptedPlanRecordData(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `Schema glue only — wire `ExerciseRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2795 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2798 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2801 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2804 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2807 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2810 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2813 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2816 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2819 — `reference`

```dart
.queryBasePlanCopy2
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4493 — `reference`

```dart
// countBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4494 — `reference`

```dart
_model.countBasePlan =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4495 — `reference`

```dart
await queryBasePlanSTRecordCount(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4514 — `reference`

```dart
if (_model.countBasePlan! >
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4516 — `reference`

```dart
// queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4517 — `reference`

```dart
_model.queryBasePlan =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4518 — `reference`

```dart
await queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4563 — `reference`

```dart
.queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4566 — `reference`

```dart
.queryBasePlan?.sets,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4568 — `reference`

```dart
.queryBasePlan?.reps,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4570 — `reference`

```dart
.queryBasePlan?.tempo,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4572 — `reference`

```dart
.queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4575 — `reference`

```dart
_model.queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4578 — `reference`

```dart
_model.queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4581 — `reference`

```dart
_model.queryBasePlan
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/workout_track_s_t_desktop/workout_track_s_t_desktop_widget.dart`

#### Line 21 — `reference`

```dart
/// When true, uses Flex collections (FlexAdaptedPlan, records_FlexTrain) and omits failuretype.
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/workout_track_s_t_mobile/workout_track_s_t_mobile_model.dart`

#### Line 14 — `reference`

```dart
/// When true, uses Flex collections (FlexAdaptedPlan, records_FlexTrain).
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 93 — `reference`

```dart
/// Holds either StrengthAdaptedPlanRecord or FlexAdaptedPlanRecord list based on isFlex.
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 103 — `reference`

```dart
? queryFlexAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 107 — `reference`

```dart
: queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 125 — `reference`

```dart
? queryFlexAdaptedPlanRecord(parent: userRef, limit: limit)
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 126 — `reference`

```dart
: queryStrengthAdaptedPlanRecord(parent: userRef, limit: limit);
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/fitness/workout_s_t/workout_track_s_t_mobile/workout_track_s_t_mobile_widget.dart`

#### Line 645 — `stream`

```dart
// StreamBuilder duplication: queryStrengthAdaptedPlanRecord(singleRecord:true) appears in varRepQuizVis 0, 1, and 2 branches.
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 721 — `reference`

```dart
(plan as StrengthAdaptedPlanRecord?)
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 727 — `reference`

```dart
(plan as StrengthAdaptedPlanRecord?)
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 860 — `reference`

```dart
final bGlistStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 986 — `reference`

```dart
? await queryFlexAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 991 — `reference`

```dart
: await queryStrengthAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1140 — `reference`

```dart
final promptRepQuizStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1146 — `reference`

```dart
promptRepQuizStrengthAdaptedPlanRecord as dynamic;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1571 — `reference`

```dart
? await queryFlexAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1575 — `reference`

```dart
: await queryStrengthAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2003 — `stream`

```dart
StreamBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2004 — `stream`

```dart
stream: queryStrengthAdaptedPlanRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2025 — `reference`

```dart
List<StrengthAdaptedPlanRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2026 — `reference`

```dart
containerStrengthAdaptedPlanRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2028 — `reference`

```dart
final containerStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2029 — `reference`

```dart
containerStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2031 — `reference`

```dart
? containerStrengthAdaptedPlanRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2596 — `reference`

```dart
FutureBuilder<List<StrengthAdaptedPlanRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2597 — `reference`

```dart
future: queryStrengthAdaptedPlanRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2605 — `reference`

```dart
final updateButtonStrengthAdaptedPlanRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2622 — `reference`

```dart
updateButtonStrengthAdaptedPlanRecord
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2904 — `reference`

```dart
StrengthAdaptedPlanRecord plan,
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3225 — `reference`

```dart
final StrengthAdaptedPlanRecord plan;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/pages/overview/progress/program_free_view_info/free_exercise_plans/free_exercise_plans_widget.dart`

#### Line 1804 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1806 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1843 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1844 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1853 — `reference`

```dart
final containerBasePlanSTRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1854 — `reference`

```dart
containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1856 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 1971 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2016 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2096 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2139 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2177 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2281 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2321 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2361 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2410 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2450 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2765 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2767 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2804 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2805 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2814 — `reference`

```dart
final containerBasePlanSTRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2815 — `reference`

```dart
containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2817 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2932 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 2977 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3057 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3100 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3138 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3242 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3282 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3322 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3371 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3411 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3726 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3728 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3765 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3766 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3775 — `reference`

```dart
final containerBasePlanSTRecord =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3776 — `reference`

```dart
containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3778 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3893 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 3938 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4018 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4061 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4099 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4203 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4243 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4283 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4332 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 4372 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12434 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12436 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12471 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12472 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12481 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12483 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12566 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12611 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12689 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12731 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12769 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12873 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12913 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 12953 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13002 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13042 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13405 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13407 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13442 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13443 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13452 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13454 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13537 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13582 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13660 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13702 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13740 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13844 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13884 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13924 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 13973 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14013 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14376 — `stream`

```dart
BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14378 — `stream`

```dart
queryBasePlanSTRecord(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14413 — `reference`

```dart
List<BasePlanSTRecord>
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14414 — `reference`

```dart
containerBasePlanSTRecordList =
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14423 — `reference`

```dart
final containerBasePlanSTRecord = containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14425 — `reference`

```dart
? containerBasePlanSTRecordList
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14508 — `reference`

```dart
final planItem = containerBasePlanSTRecord?.exercise.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14553 — `stream`

```dart
isEqualTo: containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14631 — `reference`

```dart
containerBasePlanSTRecord?.exercise.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14673 — `reference`

```dart
(containerBasePlanSTRecord?.sets.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14711 — `reference`

```dart
(containerBasePlanSTRecord?.reps.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14815 — `reference`

```dart
(containerBasePlanSTRecord?.weight.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14855 — `reference`

```dart
(containerBasePlanSTRecord?.tempo.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14895 — `reference`

```dart
containerBasePlanSTRecord?.failureType.elementAtOrNull(planItemIndex),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14944 — `reference`

```dart
(containerBasePlanSTRecord?.challenge.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 14984 — `reference`

```dart
(containerBasePlanSTRecord?.restTime.elementAtOrNull(planItemIndex))?.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/tool_comps/cardio_plans_tool/cardio_plans_tool_widget.dart`

#### Line 409 — `stream`

```dart
StreamBuilder<List<BasePlanCardio2Record>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 410 — `stream`

```dart
stream: queryBasePlanCardio2Record(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 429 — `reference`

```dart
List<BasePlanCardio2Record> rowBasePlanCardio2RecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 430 — `reference`

```dart
final rowBasePlanCardio2Record = rowBasePlanCardio2RecordList.isNotEmpty ? rowBasePlanCardio2RecordList.first : null;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 449 — `reference`

```dart
rowBasePlanCardio2Record?.startPace.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 687 — `stream`

```dart
StreamBuilder<List<BasePlanCardio5Record>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 688 — `stream`

```dart
stream: queryBasePlanCardio5Record(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.watchPlan(recordId, modality); exerciseRepo.watchWorkoutLog(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 707 — `reference`

```dart
List<BasePlanCardio5Record> rowBasePlanCardio5RecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 712 — `reference`

```dart
final rowBasePlanCardio5Record = rowBasePlanCardio5RecordList.isNotEmpty ? rowBasePlanCardio5RecordList.first : null;
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 731 — `reference`

```dart
rowBasePlanCardio5Record?.startPace.toString(),
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### `lib/tool_comps/super_tracker_tool/dashboard/super_tracker_dashboard.dart`

#### Line 35 — `reference`

```dart
FutureBuilder<List<BasePlanSTRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 36 — `reference`

```dart
future: queryBasePlanSTRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 57 — `reference`

```dart
FutureBuilder<List<BasePlanFlexRecord>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 58 — `reference`

```dart
future: queryBasePlanFlexRecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 75 — `reference`

```dart
FutureBuilder<List<BasePlanCardio2Record>>(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

#### Line 76 — `reference`

```dart
future: queryBasePlanCardio2RecordOnce(
```

| | |
|---|---|
| **Repository** | `ExerciseRepository` |
| **SQL tables** | `workout_days, exercise_plans, exercise_baselines, ...` |
| **Dart swap** | `exerciseRepo.getBaselines(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; analytics screens L1 range cache `{recordId}_{start}_{end}` |
| **Efficiency** | Unify basePlan* reads into exerciseRepo.getDayPlan(modality, date). Avoid collectionGroup queries. |

<!-- END:CODE_AUDIT -->
