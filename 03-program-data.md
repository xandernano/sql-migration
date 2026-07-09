# SQL Migration Proposal — Collection 03: Program day (`programData` + merges)

**Source audit:** Codebase Audit 1 §3.5  
**Status:** Draft v7 — **unified daily completion ledger + V2 insights section; clean transition; no Firestore import**

---

## 0. Scope

**Program day = single ledger for everything completed on a date.**  
Schedule items (from n8n) + materialized goals/supplements + inline completion state.

| Firestore path | Treatment |
|----------------|-----------|
| `programData/{yyyy-MM-dd}` | Core schedule — exercises, meals, meditations, fastings, day fields |
| `task_completions/{date}/tasks/{id}` | **Merged** — completion fields on each schedulable item |
| V2 daily morning check-in | **Merged** — flat check-in fields on `program_days` |
| `dailySummary/{date}` | **Merged** — `program_days.v2_insights` JSON (§2b); backend-written cards for V2 Daily overview |
| `supplementPlan/{id}` | **Template** — §7; day holds thin rows + `plan_id` |
| `goals/{id}` | **Template** — §8; day holds thin rows + `plan_id` + **progress** |
| `sleepLog/{date}` | **Not merged** — full sleep analytics (08); check-in subset on program day |

### Design rules

- **Clean slate** — no index-based task ids, no `_meta`, no `original_index`.
- **Flat** — completion fields are siblings on each item, not nested objects.
- **snake_case** in target JSON/SQL.
- **Two-layer model** — **templates** (`goals`, `supplement_plan`) hold definitions; **program day** holds that date’s rows and all completion/progress.
- **Single completion source** — scorecard, habit tracker, and social hooks read/write `program_items`, not maps on goal docs or `task_completions`.
- **Query-first** — hot scalars on `program_days`; normalized `program_items` for PATCH-by-id.

---

## 1. Firestore today → problems fixed

### programData

| Today | Fix |
|-------|-----|
| Doc id vs `date` field can diverge | `plan_date DATE PRIMARY KEY` |
| Array items have no stable id | UUID `id` per item |
| Stale `goals[]` / `supplements[]` on day doc | Removed; materialize from templates into program day |

### task_completions

| Field today | Target |
|-------------|--------|
| `completed` | `completed` |
| `completion_time` (`"07:22"`) | `completed_at` (timestamptz) |
| `completion_issues` | `completion_issues` |
| `completion_positive_notes` | `completion_notes` |
| `schedule_alignment_score` | `alignment_score` |
| `category`, `name`, `original_index`, `last_updated` | **drop** |

### goals — split template vs daily state

Firestore stores **everything on one doc**, including per-day maps:

| Field today | Target |
|-------------|--------|
| `goalName`, `description`, `category`, `goalUnit`, `dailyTarget`, `trackingInterval`, `plannedTime`, `referenceDate`, `startDate`, `endDate`, `archived`, `createdAt`, `lastUpdated` | **`goals` template table** (§8) |
| `dailyCompletionStatus` `{dateKey: bool}` | **`program_items.completed`** for that `plan_date` |
| `dailyCompletion` `{dateKey: number}` | **`program_items.progress_value`** |
| `history.{dateKey}_completion` / `_update` | **drop** — streaks/analytics from `program_items` history |
| Inconsistent date keys (`yyyy-MM-dd` vs ISO date string) | **`plan_date` FK** — no string-key maps |

**Today’s dual-write mess:** Habit Tool writes `dailyCompletionStatus` on the goal doc; Ouroboros scorecard also writes `task_completions` for goals. SQL: one write path on `program_items`.

### supplements — template vs daily log

Same two-layer model as goals:

| Layer | Table | Holds |
|-------|-------|-------|
| **Plan (core stack)** | `supplement_plan` | name, default dose, interval, schedule rules, `active` |
| **Daily row** | `program_items` `category=supplement` | materialized dose for that day + **what was actually taken** |

**Today Firestore:** plan in `supplementPlan/{id}`; completion only in `task_completions` (scorecard). **No dose override field** — SQL adds `logged` so taken dose can differ from `planned`.

**Scorecard auto-log:** marking supplement complete on success scorecard → `completed=true`, `logged.taken_at=now`, `logged` copies `planned` dose unless user edits, `log_source=scorecard`. Replaces `task_completions` write for supplements.

**Manual log:** user changes dose or logs without scorecard → `log_source=manual`, update `logged.dose_*` only.

**Prefs (optional):** stack-level UI in `user_preferences.sections.supplements` — reminders, sort order — not per-compound definitions ([13](./13-biomarkers-prefs-estimation.md)).

`supplementPlanHistory` → audit only; optional `supplement_plan_events` later — not required for v1.

Same pattern as goals: template in `supplement_plan`; daily row + completion on program day.

### V2 check-in

Flat fields on `program_days`: `bedtime`, `wakeup`, `sleep_quality`, `mood`, `checkin_notes`, `checkin_at`. Full `sleepLog` stays collection 08.

### V2 insights (`dailySummary`)

| Today | Fix |
|-------|-----|
| Separate subcollection `users/{uid}/dailySummary` queried by `date` (`MM-dd-yy`) | One JSON column **`v2_insights`** on the same `program_days` row as schedule + check-in |
| Four sibling blobs: `exerciseOverview`, `biologicalAge`, `biomarkerDrift`, `activityImpact` | Renamed snake_case keys under **`v2_insights`** — two levels max |
| App read-only; n8n/backend writes | Same write path; member SQLite caches after sync |
| Date key mismatch (`MM-dd-yy` vs `yyyy-MM-dd`) | **`plan_date`** is sole day key |

### Fastings

On `programData` today; scorecard ignores them. SQL: first-class items with standard completion fields.

---

## 2. Target JSON — full program day (v7)

```json
{
  "plan_date": "2026-06-25",
  "day_start_at": "2026-06-25T00:00:00.000Z",

  "program_description": "Recovery-focused day after poor sleep.",
  "fasting_hours": 16,
  "daily_goals_text": ["Hit protein target"],
  "next_meal_prep_at": "2026-06-28T18:00:00.000Z",

  "bedtime": "22:30",
  "wakeup": "06:45",
  "sleep_quality": 7,
  "mood": 6,
  "checkin_notes": "Woke once",
  "checkin_at": "2026-06-25T07:10:00.000Z",

  "exercises": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "activity": "Zone 2 Cardio",
      "scheduled_time": "7:00 AM",
      "duration_minutes": 30,
      "intensity": "medium",
      "is_rest_day": false,
      "completed": true,
      "completed_at": "2026-06-25T07:22:00.000Z",
      "completion_issues": null,
      "completion_notes": "Easy pace",
      "alignment_score": 78
    }
  ],

  "meals": [
    {
      "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
      "meal_type": "Breakfast",
      "scheduled_time": "8:00 AM",
      "description": "Overnight Oats",
      "recipe_id": "recipe123",
      "recipe_servings": 1,
      "food_entry_id": null,
      "completed": false,
      "completed_at": null,
      "completion_issues": null,
      "completion_notes": null,
      "alignment_score": null
    }
  ],

  "meditations": [
    {
      "id": "med_breathwork_pm",
      "meditation_type": "Breathwork",
      "scheduled_time": "9:00 PM",
      "duration_minutes": 15,
      "track_id": "track_breathwork_15",
      "completed": true,
      "completed_at": "2026-06-25T21:05:00.000Z",
      "completion_issues": null,
      "completion_notes": "Guided track",
      "alignment_score": 88,
      "session_id": "ms_20260625_2105"
    }
  ],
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
  ],

  "supplements": [
    {
      "id": "d1e2f3a4-b5c6-7890-def1-234567890abc",
      "supplement_plan_id": "supp_vitamin_d",
      "scheduled_time": "08:00",
      "planned": {
        "name": "Vitamin D3",
        "dose_number": "5000",
        "dose_unit": "IU"
      },
      "logged": {
        "dose_number": "5000",
        "dose_unit": "IU",
        "taken_at": "2026-06-25T08:05:00.000Z",
        "skipped": false,
        "notes": null
      },
      "completed": true,
      "completed_at": "2026-06-25T08:05:00.000Z",
      "completion_issues": null,
      "completion_notes": null,
      "alignment_score": 95,
      "log_source": "scorecard"
    },
    {
      "id": "d2e3f4a5-b6c7-8901-ef12-345678901bcd",
      "supplement_plan_id": "supp_magnesium",
      "scheduled_time": "21:00",
      "planned": {
        "name": "Magnesium Glycinate",
        "dose_number": "400",
        "dose_unit": "mg"
      },
      "logged": {
        "dose_number": "200",
        "dose_unit": "mg",
        "taken_at": "2026-06-25T21:30:00.000Z",
        "skipped": false,
        "notes": "Half dose — stomach upset at 400"
      },
      "completed": true,
      "completed_at": "2026-06-25T21:30:00.000Z",
      "completion_issues": null,
      "completion_notes": "Partial dose",
      "alignment_score": 70,
      "log_source": "manual"
    }
  ],

  "goals": [
    {
      "id": "e2f3a4b5-c6d7-8901-ef23-456789012345",
      "goal_id": "goal_stretch_routine",
      "scheduled_time": "08:00",
      "target_value": 5,
      "target_unit": "minutes",
      "progress_value": 5,
      "completed": true,
      "completed_at": "2026-06-25T08:12:00.000Z",
      "completion_issues": null,
      "completion_notes": null,
      "alignment_score": 90
    },
    {
      "id": "f3a4b5c6-d7e8-9012-f034-567890123456",
      "goal_id": "goal_10k_steps",
      "scheduled_time": "12:00",
      "target_value": 1,
      "target_unit": "times",
      "progress_value": null,
      "completed": false,
      "completed_at": null,
      "completion_issues": null,
      "completion_notes": null,
      "alignment_score": null
    }
  ],

  "v2_insights": {
    "generated_at": "2026-06-25T06:45:00.000Z",
    "source": "n8n",
    "exercise": {
      "strain_level": "moderate",
      "strain_percent": 72.5,
      "description": "Yesterday's strength work landed in your target zone. Keep today lighter."
    },
    "biological_age": {
      "current_age": 34.2,
      "change_amount": -0.3,
      "change_direction": "down",
      "comparison_period": "30d",
      "description": "Trending younger vs last month based on sleep and activity inputs."
    },
    "biomarker_drift": {
      "markers": [
        {
          "name": "HbA1c",
          "trend": "improving",
          "description": "Estimated glucose stability improved over 14 days."
        },
        {
          "name": "CRP",
          "trend": "stable",
          "description": "Inflammation proxy unchanged."
        }
      ]
    },
    "activity_impact": {
      "yesterday_impacts": [
        {
          "activity": "Zone 2 cardio",
          "impact": "positive",
          "description": "Supported recovery score and biomarker drift."
        }
      ],
      "today_recommendation": "Prioritize mobility and protein at breakfast."
    }
  },

  "created_at": "2026-06-25T07:15:00.000Z",
  "updated_at": "2026-06-25T18:30:00.000Z"
}
```

**`daily_goals_text`** — n8n program hints (strings). **`goals[]`** — habit tracker / scorecard items keyed by `plan_id`. **`v2_insights`** — V2 Daily overview cards only; not completion state.

---

## 2b. V2 Daily insights — field map

Backend/n8n writes; V2 Daily reads **`program_days.v2_insights`** for the four overview cards. Empty object `{}` until generated.

| `v2_insights` key | Firestore `dailySummary` | Card in V2 Daily |
|-------------------|--------------------------|------------------|
| `generated_at` | — | freshness / “updated today” |
| `source` | — | `n8n`, `agent`, `manual` |
| `exercise.strain_level` | `exerciseOverview.strainLevel` | Exercise Overview |
| `exercise.strain_percent` | `exerciseOverview.strainPercentage` | Exercise Overview |
| `exercise.description` | `exerciseOverview.description` | Exercise Overview |
| `biological_age.current_age` | `biologicalAge.currentAge` | Biological Age Update |
| `biological_age.change_amount` | `biologicalAge.changeAmount` | Biological Age Update |
| `biological_age.change_direction` | `biologicalAge.changeDirection` | Biological Age Update |
| `biological_age.comparison_period` | `biologicalAge.comparisonPeriod` | Biological Age Update |
| `biological_age.description` | `biologicalAge.description` | Biological Age Update |
| `biomarker_drift.markers[]` | `biomarkerDrift.markers[]` | Biomarker Drift |
| `activity_impact.yesterday_impacts[]` | `activityImpact.yesterdayImpacts[]` | Activity Impact |
| `activity_impact.today_recommendation` | `activityImpact.todayRecommendation` | Activity Impact |

**Marker row:** `{ "name", "trend", "description" }` — `trend` = `improving` \| `declining` \| `stable` \| free text.

**Impact row:** `{ "activity", "impact", "description" }` — `impact` = short label (`positive`, `negative`, `neutral`, …).

**Valid card:** section counts as “has data” when its primary scalar or first array element is non-empty (same rules as `v2_daily.dart` today).

**Not stored here:** schedule items, check-in scalars, AI coach thread — those stay on `program_items`, check-in columns, [20](./20-ai-coach-chat.md).

---

## 3. Completion & progress fields

### All schedulable items (exercise, meal, meditation, fasting, supplement, goal)

| Field | Type | Default |
|-------|------|---------|
| `completed` | boolean | `false` |
| `completed_at` | timestamptz? | null |
| `completion_issues` | text? | null |
| `completion_notes` | text? | null |
| `alignment_score` | numeric? | null |

### Goal & supplement rows only

| Field | Type | Notes |
|-------|------|-------|
| `goal_id` / `supplement_plan_id` | text | FK to template table (not polymorphic `plan_id`) |
| `scheduled_time` | text | Materialized from template at day open |

### Goal rows only (measurable habits)

| Field | Type | Notes |
|-------|------|-------|
| `progress_value` | numeric? | Logged amount (minutes, reps, etc.) — was `dailyCompletion[date]` |
| `target_value` | numeric | Snapshot of `goals.daily_target` when row created |
| `target_unit` | text | Snapshot of `goals.goal_unit` when row created |

**Completion rules:**

- **Boolean toggle** (scorecard): set `completed` + `completed_at`.
- **Numeric log** (habit tracker): set `progress_value`; set `completed = true` when `progress_value >= target_value` (or user marks done).
- **Streaks / charts**: query `program_items WHERE category = 'goal' AND plan_id = ? ORDER BY plan_date`.

### Meals only

| Field | Notes |
|-------|-------|
| `food_entry_id` | → `food_entries` (07) |

---

## 4. SQL DDL

> **Audit:** See [SQL-AUDIT.md](./SQL-AUDIT.md) — `record_id`, split FKs, dialect notes.

```sql
CREATE TABLE program_days (
  record_id           TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date           DATE NOT NULL,
  day_start_at        TIMESTAMPTZ NOT NULL,

  program_description TEXT,
  fasting_hours       INT,
  daily_goals_text    JSON NOT NULL DEFAULT '[]',
  next_meal_prep_at   TIMESTAMPTZ,

  bedtime             TIME,
  wakeup              TIME,
  sleep_quality       SMALLINT CHECK (sleep_quality BETWEEN 1 AND 10),
  mood                SMALLINT CHECK (mood BETWEEN 1 AND 10),
  checkin_notes       TEXT,
  checkin_at          TIMESTAMPTZ,

  v2_insights         JSON NOT NULL DEFAULT '{}',

  created_at          TIMESTAMPTZ,
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (record_id, plan_date)
);

CREATE TABLE goals (
  id                  TEXT PRIMARY KEY,
  record_id           TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  goal_name           TEXT NOT NULL,
  description         TEXT NOT NULL DEFAULT '',
  category            TEXT NOT NULL DEFAULT 'Goal',
  goal_unit           TEXT NOT NULL DEFAULT 'times',
  daily_target        NUMERIC NOT NULL DEFAULT 1,
  tracking_interval   TEXT NOT NULL DEFAULT 'daily',
  planned_time_hour   SMALLINT NOT NULL DEFAULT 9,
  planned_time_minute SMALLINT NOT NULL DEFAULT 0,
  reference_date      DATE,
  start_date          DATE,
  end_date            DATE,
  archived            BOOLEAN NOT NULL DEFAULT false,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE supplement_plan (
  id                    TEXT PRIMARY KEY,
  record_id             TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  name                  TEXT NOT NULL,
  dose_number           TEXT NOT NULL DEFAULT '',
  dose_unit             TEXT NOT NULL DEFAULT 'mg',
  interval              TEXT NOT NULL DEFAULT 'daily',
  scheduled_time        TEXT,
  excluded_days_of_week JSON NOT NULL DEFAULT '[]',
  excluded_months       JSON NOT NULL DEFAULT '[]',
  created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE program_items (
  id                  TEXT PRIMARY KEY,
  record_id           TEXT NOT NULL,
  plan_date           DATE NOT NULL,
  category            TEXT NOT NULL CHECK (category IN (
                        'exercise','meal','meditation','fasting','supplement','goal')),
  sort_order          INT NOT NULL DEFAULT 0,

  goal_id             TEXT REFERENCES goals(id) ON DELETE CASCADE,
  supplement_plan_id  TEXT REFERENCES supplement_plan(id) ON DELETE CASCADE,

  activity            TEXT,
  meal_type           TEXT,
  meditation_type     TEXT,
  description         TEXT,
  scheduled_time      TEXT,
  duration_minutes    INT,
  intensity           TEXT,
  is_rest_day         BOOLEAN,
  start_time          TEXT,
  stop_time           TEXT,
  recipe_id           TEXT,
  recipe_servings     NUMERIC,
  food_entry_id       TEXT,  -- FK to food_entries(id) added after 07 migration

  progress_value      NUMERIC,
  target_value        NUMERIC,
  target_unit         TEXT,

  completed           BOOLEAN NOT NULL DEFAULT false,
  completed_at        TIMESTAMPTZ,
  completion_issues   TEXT,
  completion_notes    TEXT,
  alignment_score     NUMERIC,

  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),

  FOREIGN KEY (record_id, plan_date)
    REFERENCES program_days(record_id, plan_date) ON DELETE CASCADE,

  CHECK (
    (category = 'goal' AND goal_id IS NOT NULL AND supplement_plan_id IS NULL)
    OR (category = 'supplement' AND supplement_plan_id IS NOT NULL AND goal_id IS NULL)
    OR (category NOT IN ('goal','supplement') AND goal_id IS NULL AND supplement_plan_id IS NULL)
  )
);

CREATE UNIQUE INDEX uq_program_goal_day
  ON program_items (record_id, plan_date, goal_id) WHERE category = 'goal';
CREATE UNIQUE INDEX uq_program_supplement_day
  ON program_items (record_id, plan_date, supplement_plan_id) WHERE category = 'supplement';
CREATE INDEX idx_program_items_day ON program_items (record_id, plan_date, category, sort_order);
CREATE INDEX idx_program_items_goal ON program_items (record_id, goal_id, plan_date)
  WHERE category = 'goal';
```

**Scorecard query** — join on split FKs:

```sql
SELECT pi.*, g.goal_name, g.description, sp.name AS supplement_name
FROM program_items pi
LEFT JOIN goals g ON pi.goal_id = g.id
LEFT JOIN supplement_plan sp ON pi.supplement_plan_id = sp.id
WHERE pi.record_id = $1 AND pi.plan_date = $2
ORDER BY pi.sort_order;
```

**SQLite:** use `TEXT` ISO8601 instead of `TIMESTAMPTZ`; see [SQL-AUDIT.md](./SQL-AUDIT.md) §3.

---

## 5. Lifecycle

```
1. V2 daily check-in
   → UPSERT program_days (check-in fields)
   → UPSERT sleep_log (08, full doc, source = v2_daily_checkin)

2. Day materialization (V2 daily / ProgramDayGen / midnight job)
   → UPSERT schedule items: exercises, meals, meditations, fastings
   → INSERT goal rows: each active goals template for plan_date
     (copy scheduled_time, target_value, target_unit from template)
   → INSERT supplement rows: each active supplement_plan for plan_date
     (copy planned dose; logged empty)

2b. V2 insights generation (n8n / backend — async)
   → MERGE `program_days.v2_insights` for `plan_date`
   → Replaces Firestore `dailySummary` write; app reads same row as Today's Plan

3. Scorecard / habit tracker
   → UPDATE program_items (completed, progress_value, logged, log_source, …) WHERE id = ?

4. Meal logged
   → INSERT food_entries; SET program_items.food_entry_id

5. Edit goal definition (Habit Tool, coach agent)
   → UPDATE goals table only; existing program_items keep snapshotted targets
```

---

## 6. App mapping

| Feature | Firestore today | SQL v7 |
|---------|-----------------|--------|
| Today's Plan | `programData` + separate goals/supplement loads | `program_days` + `program_items` |
| Scorecard (all tasks) | 3 collections + `task_completions` join | Single `program_items` query + template joins |
| Habit toggle | `goals.dailyCompletionStatus[dateKey]` | `program_items.completed` |
| Habit progress log | `goals.dailyCompletion[dateKey]` | `program_items.progress_value` |
| Goal streaks | scan map on goal doc | `program_items` WHERE `plan_id` ORDER BY `plan_date` |
| Coach goal agent | writes `goals/` | writes `goals/` template; next materialization seeds rows |
| Scorecard supplement check | `task_completions` only | `program_items.logged` + `log_source=scorecard` |
| Supplement dose override | not stored | `logged.dose_*` ≠ `planned` |
| Friends social on complete | `task_completions` | hook on `program_items` UPDATE |
| Scheduled meditation | `programData.meditations[]` | `program_items` + [19](./19-mind-meditation.md) sessions |
| V2 Daily overview cards | `dailySummary` subcollection | `program_days.v2_insights` |

---

## 7. Supplement plan template (collection 05 — reference)

Definitions only. No per-day maps. **Daily taken dose** lives on `program_items` (`planned` + `logged`).

### 7a. Full JSON — `supplement_plan` row

```json
{
  "id": "supp_vitamin_d",
  "record_id": "rec_abc123",
  "name": "Vitamin D3",
  "dose_number": "5000",
  "dose_unit": "IU",
  "interval": "daily",
  "scheduled_time": "08:00",
  "excluded_days_of_week": [],
  "excluded_months": [],
  "active": true,
  "created_at": "2026-01-01T00:00:00.000Z",
  "updated_at": "2026-06-01T00:00:00.000Z"
}
```

### 7b. Daily materialization → `program_items`

On day open (or first scorecard load):

1. For each active `supplement_plan` where interval matches `plan_date` → INSERT `program_items` row.
2. Copy `planned` from template dose.
3. `logged` null until user/scorecard writes.

### 7c. SQL — template table

```sql
CREATE TABLE supplement_plan (
  id                    TEXT PRIMARY KEY,
  record_id             TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  name                  TEXT NOT NULL,
  dose_number           TEXT NOT NULL DEFAULT '',
  dose_unit             TEXT NOT NULL DEFAULT 'mg',
  interval              TEXT NOT NULL DEFAULT 'daily',
  scheduled_time        TEXT,
  excluded_days_of_week TEXT NOT NULL DEFAULT '[]',
  excluded_months       TEXT NOT NULL DEFAULT '[]',
  active                INTEGER NOT NULL DEFAULT 1,
  created_at            TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at            TEXT NOT NULL DEFAULT (datetime('now'))
);
```

### 7d. SQL — daily supplement columns on `program_items`

Store `planned` + `logged` as JSON on the item row (or flat columns if preferred):

```json
{
  "planned": { "name": "…", "dose_number": "…", "dose_unit": "…" },
  "logged": { "dose_number": "…", "dose_unit": "…", "taken_at": "…", "skipped": false, "notes": null },
  "log_source": "scorecard"
}
```

**Scorecard path:** `UPDATE program_items SET completed=1, logged=…, log_source='scorecard' WHERE id=?` — no separate `task_completions` doc.

Intervals: `daily`, weekday names, `weekdays`, `weekends`, `every_other_day`, `every_3_days`, `weekly`.

`supplementPlanHistory` → optional later; not required for v1.

---

## 8. Goals template (collection 04 — reference)

Definitions, scheduling rules, coach/n8n ties. **No per-day completion maps.**

```sql
CREATE TABLE goals (
  id                  TEXT PRIMARY KEY,
  record_id           TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  goal_name           TEXT NOT NULL,
  description         TEXT NOT NULL DEFAULT '',
  category            TEXT NOT NULL DEFAULT 'Goal',

  goal_unit           TEXT NOT NULL DEFAULT 'times',
  daily_target        NUMERIC NOT NULL DEFAULT 1,

  tracking_interval   TEXT NOT NULL DEFAULT 'daily',
  planned_time_hour   SMALLINT NOT NULL DEFAULT 9,
  planned_time_minute SMALLINT NOT NULL DEFAULT 0,

  reference_date      DATE,
  start_date          DATE,
  end_date            DATE,
  archived            BOOLEAN NOT NULL DEFAULT false,

  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_goals_active ON goals (archived) WHERE archived = false;
```

| Firestore | SQL |
|-----------|-----|
| `goalName` | `goal_name` |
| `goalUnit` | `goal_unit` |
| `dailyTarget` | `daily_target` |
| `trackingInterval` / `interval` | `tracking_interval` |
| `plannedTime.hour/minute` | `planned_time_hour`, `planned_time_minute` |
| `referenceDate` | `reference_date` |
| `startDate` / `endDate` | `start_date` / `end_date` |
| `dailyCompletionStatus` | **→ program_items.completed** |
| `dailyCompletion` | **→ program_items.progress_value** |
| `history` | **drop** (derive from program_items) |

**Active-on-date logic** (app or SQL function): same rules as `TaskManagementService._shouldGoalBeActiveOnDate` — interval, start/end, `reference_date` for `every_other_day` / `every_3_days`.

**n8n** (`agent-update-goals`, `Create New Goals`): writes template rows only.

---

## 9. Next untouched collections

| # | Collection | Notes |
|---|------------|-------|
| 07 | `foodEntries` | Linked via `food_entry_id` on meal items |
| 08 | `sleepLog` | Full analytics; shares `plan_date` |
| 09 | `dietValues`, `goalMultipliers` | [09-diet-targets.md](./09-diet-targets.md) |
| 10 | `fasting/current_state`, sessions | [10-fasting.md](./10-fasting.md) |
| 11 | `basePlan*`, workout logs | [11-exercise-workouts.md](./11-exercise-workouts.md) |

---

## 10. Empty day

All item arrays empty; check-in null; `daily_goals_text: []`; `v2_insights: {}`. Materialization adds goal/supplement rows when templates are active.

---

*End of collection 03 (v7). V2 insights on program day; friends/pantry → [22](./22-your-friends.md), [23](./23-pantry-meal-prep.md).*
