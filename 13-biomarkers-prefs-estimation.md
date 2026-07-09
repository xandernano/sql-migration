# SQL Migration Proposal — Collection 13: Biomarkers, estimation workflow, universal prefs

**Source audit:** Codebase Audit 1 §3.21–3.25, §5 (reference catalogs)  
**Status:** Draft v2 — condensed daily blob; **marker readings → [14](./14-health-markers-unified.md)**  
**Related:** [09-diet-targets.md](./09-diet-targets.md) (baselines), [12-global-catalogs.md](./12-global-catalogs.md)

---

## 0. Scope

| Area | Legacy Firestore | SQL |
|------|------------------|-----|
| **Workflow + tracker values (per day)** | `user_biomarkers/*`, `healthSummaryScores/{date}`, `healthMetrics/entries`, `biomarker_range_reports/*`, `biomarkerSummary/*` | **`health_marker_days`** — [14](./14-health-markers-unified.md) |
| **Universal prefs** | `biomarkerPrefs`, `recPref/1`, `scheduleSettings/*`, scattered tracker toggles | **`user_preferences`** — 1 row, `sections` JSON |
| **Actual labs** | `labs/*`, `userLabValues`, `biomarker_actual` | **`lab_documents`** + readings on [14](./14-health-markers-unified.md) — [15](./15-lab-documents.md) |
| **Global reference** | `biomarkers`, `biomarkers_{time}`, `biomarkerDescription`, `orderLabs` | **`catalog_biomarkers`**, **`catalog_lab_orders`** |

**Out of scope here:** unified marker readings + tracker defs → [14](./14-health-markers-unified.md).

---

## 1. Design principles

1. **Thousands of markers/day** → one `health_marker_days` row; each marker has `readings[]` — see [14](./14-health-markers-unified.md).
2. **Cornerstones + biomarker groups** → same workflow write as estimates (`scores.categories`).
3. **Prefs** → one `user_preferences.sections` object: `biomarker`, `diet`, `exercise`, `schedule`, `program`, `cycle`, `tracker`, `app`, `utilities`, …
4. **Diet baselines** (`dietValues`) stay in [09](./09-diet-targets.md) `nutrient_baselines` — targets, not prefs. **Diet goal multipliers** move into `sections.diet`.

---

## 2. `health_marker_days` (see [14](./14-health-markers-unified.md))

Daily blob PK: `(record_id, plan_date)`. Workflow writes `runs.{time_slot}.scores`; all marker values use **`markers.{id}.readings[]`** with explicit kind:

| `k` | Meaning |
|-----|---------|
| `estimated` | workflow / n8n — not ground truth |
| `actual` | lab panel |
| `manual` | health metrics tracker |
| `wearable` | device sync |

Same marker may have **estimated + actual (+ manual)** on one day. Flags: `lab`, `src`, `goal`, `program_goal_id`.

### 2a. Example (abbreviated)

```json
{
  "plan_date": "2026-06-25",
  "runs": {
    "morning": {
      "submit_id": "submit_20260625_am",
      "scores": { "overall_bio_age": 41.8, "categories": [{ "id": "vitamins-antioxidants", "t": "bg", "s": 72 }] }
    }
  },
  "markers": {
    "vitamin_d": {
      "readings": [
        { "k": "estimated", "v": 42.5, "at": "2026-06-25T07:15:00Z", "slot": "morning", "lab": false, "src": "workflow" },
        { "k": "actual", "v": 38.2, "at": "2026-06-20T14:00:00Z", "lab": true, "src": "lab", "lab_doc_id": "lab_doc_20260618_quest", "proof": { "storage_path": "users/.../quest_panel.pdf" } }
      ]
    }
  }
}
```

Full spec, tracker definitions, goals → **[14-health-markers-unified.md](./14-health-markers-unified.md)**.


## 3. `user_preferences` (universal prefs)

**One row per `record_id`.** Typed sections — no more `biomarkerPrefs`, `recPref`, `scheduleSettings` root sprawl.

### 3a. Full JSON

```json
{
  "record_id": "rec_abc123",
  "sections": {
    "biomarker": {
      "valid": ["vitamin_d", "hba1c", "cortisol_am", "apob"],
      "highlighted": ["vitamin_d", "hba1c"],
      "recommended": ["hs_crp", "ldl_p"]
    },

    "diet": {
      "goal_enabled": true,
      "current_goal": "maintenance",
      "macro_multipliers": { "protein": 1.0, "carbs": 1.0, "fat": 1.0 },
      "category_factors": {
        "macro": 1.0,
        "vitamin": 1.0,
        "mineral": 1.0,
        "amino_acid": 1.0,
        "peptide": 1.0,
        "bioactive_protein": 1.0,
        "phytochemical": 1.0,
        "contaminant": 1.0
      },
      "weight_goal_slider": 50,
      "body_fat_slider": 20,
      "diet_style_index": 2,
      "meal_planner": {
        "days_planning": 5,
        "people_count": 1,
        "dietary_restrictions": ["Gluten Free", "Dairy Free"]
      }
    },

    "exercise": {
      "resistance": {
        "training_style": ["hypertrophy"],
        "muscle_focus": ["chest", "back", "legs"],
        "session_length": ["45-60 min"]
      },
      "flexibility": {
        "focus_areas": ["hamstrings", "hip_flexors"],
        "session_length": ["15-20 min"]
      },
      "equipment": {
        "available": ["barbell", "dumbbell", "cable", "bodyweight"],
        "home_gym": true
      },
      "cardio": {
        "preferred": ["zone2", "walking"],
        "avoid": ["high_impact"]
      }
    },

    "schedule": {
      "weekly_blocks": {
        "Monday": [
          {
            "activity": "Resistance Training",
            "startTime": "07:00",
            "endTime": "08:00"
          }
        ],
        "Tuesday": [],
        "Wednesday": [
          {
            "activity": "Zone 2 Cardio",
            "startTime": "06:30",
            "endTime": "07:15"
          }
        ],
        "Thursday": [],
        "Friday": [
          {
            "activity": "Flexibility Training",
            "startTime": "18:00",
            "endTime": "18:30"
          }
        ],
        "Saturday": [],
        "Sunday": []
      },
      "preference_weights": {
        "output": {
          "Monday": {
            "resistance": [
              {
                "startTime": "07:00",
                "endTime": "08:00",
                "preference": "preferred"
              }
            ]
          },
          "Wednesday": {
            "cardio2": [
              {
                "startTime": "06:30",
                "endTime": "07:15",
                "preference": "required"
              }
            ],
            "meals": {
              "Breakfast": { "startTime": "07:30", "endTime": "08:00" }
            },
            "sleep": {
              "bedtime": "22:30",
              "wakeup": "06:30"
            }
          }
        }
      }
    },

    "program": {
      "board_compact": false,
      "default_view": "scorecard",
      "task_notifications": {
        "by_category": {
          "Supplement": true,
          "Fasting": true,
          "Goal": true,
          "Exercise": true,
          "Meditation": true
        },
        "by_task_id": {}
      }
    },

    "tracker": {
      "biomarker_default_view": "score",
      "diet_default_tab": "log",
      "sleep_metrics_blend": "wearable_priority",
      "tools_pinned": ["Diet", "Sleep", "Exercise", "Cycle Tracker"]
    },

    "cycle": {
      "enabled": true,
      "intro_quiz_completed": false,
      "life_stage": "reproductive",
      "contraception_mode": false,
      "hormonal_contraceptive": false,
      "bbt_unit": "celsius",
      "reminder": { "enabled": false, "time": "08:00" },
      "linked_markers": ["estradiol", "progesterone", "lh"],
      "show_fertile_window": true,
      "calendar_default_view": "month"
    },

    "app": {
      "theme": "system",
      "haptics": true,
      "coach_panel_expanded": false,
      "referral_promo_seen": false
    },

    "utilities": {
      "onboarding": {
        "business_id": null,
        "completed_steps": [],
        "updated_at": null
      },
      "ui_seen": {
        "first_login": false,
        "baseline_sheets": {},
        "program_intros": {}
      },
      "rewards": { "claimed": [] }
    },

    "supplements": {
      "reminders_enabled": true,
      "default_sort": "scheduled_time",
      "show_in_scorecard": true
    },

    "mind": {
      "identity_quiz_completed": false,
      "mind_map_onboarding_seen": false,
      "default_view": "map"
    }
  },
  "updated_at": "2026-06-25T18:00:00.000Z"
}
```

### 3b. Legacy import

| Legacy path | `sections` key |
|-------------|----------------|
| `biomarkerPrefs/default` | `biomarker` |
| `preferences/goalMultipliers` | `diet` (see [09](./09-diet-targets.md) — deprecate `nutrient_goal_prefs` table in favor of this) |
| `recPref/1` | `exercise` |
| `scheduleSettings/userSchedule` | `schedule.weekly_blocks` (day names `Monday`…`Sunday`, `activity`/`startTime`/`endTime`) |
| `scheduleSettings/userPreferences` | `schedule.preference_weights.output` (wrapped `{ output: … }` on import) |
| Ouroboros scorecard / local notification map | `program.task_notifications` |
| `program_board_compact`, board UI | `program.board_compact` |
| `cycle_settings/default` (prefs fields) | `cycle` — [21](./21-cycle-tracker.md) §2 |
| `cycle_settings/default` (period/length fields) | `cycle_profile` table — [21](./21-cycle-tracker.md) §3 |
| `MainJournal.cycleData` | `cycle_days` — [21](./21-cycle-tracker.md) §4 |
| `onboarding_progress` | `utilities.onboarding` |
| `claimedRewards/*` | `utilities.rewards.claimed[]` |
| `cloudAppSave` UI flags | `utilities.ui_seen` |
| `supplementPlan` UI prefs | `supplements` (reminders/sort — defs stay in `supplement_plan`) |
| Mind map / identity quiz local keys | `mind` — [19](./19-mind-meditation.md) |

**Marker ids in prefs** use `catalog_biomarkers.id` (snake_case), not display names — adapter maps legacy names on import.

### 3c. `sections` index

| Section | Holds |
|---------|-------|
| `biomarker` | valid / highlighted / recommended markers |
| `diet` | goal multipliers, meal planner — baselines in [09](./09-diet-targets.md) |
| `exercise` | `recPref/1` equipment, muscle focus, styles |
| `schedule` | `weekly_blocks` + `preference_weights` (Schedule Edit tool) |
| `program` | scorecard/board UI, per-category task notification toggles |
| `cycle` | tracker prefs — daily log in [21](./21-cycle-tracker.md) |
| `tracker` | tool defaults, pinned tools |
| `app` | theme, haptics, coach panel |
| `utilities` | onboarding, ui_seen, rewards |
| `supplements` | stack UI prefs (definitions in `supplement_plan`) |
| `mind` | mind map / identity quiz UI — [19](./19-mind-meditation.md) |

---

## 4. Lab actuals → [15-lab-documents.md](./15-lab-documents.md)

**`lab_documents`** holds file proof (`proof.storage_path`). Parsed values are **`health_marker_days` readings** with `k: actual`, `lab_doc_id`, and denormalized `proof` for UI. Replaces `lab_panels`, `biomarker_actual`, `labs/*`, `userLabValues`.

---

## 5. Global catalogs

### 5a. `catalog_biomarkers` (unified reference)

Merges top-level `biomarkers` + `biomarkers_morning/afternoon/evening/night` into circadian overrides on one row.

```json
{
  "id": "vitamin_d",
  "name": "Vitamin D",
  "unit": "ng/mL",
  "group_id": "vitamins-antioxidants",
  "on_tests": ["comprehensive", "vitamin_panel"],
  "ranges": {
    "default": {
      "ideal_low": 40, "ideal_high": 60,
      "clin_low": 30, "clin_high": 100,
      "ideal_low_f": 40, "ideal_high_f": 60,
      "clin_low_f": 30, "clin_high_f": 100,
      "lowest": 10, "highest": 150
    },
    "circadian": {
      "morning": { "ideal_low": 40, "ideal_high": 60 },
      "afternoon": null,
      "evening": null,
      "night": null
    }
  },
  "description_id": "vitamin_d"
}
```

### 5b. `catalog_biomarker_descriptions`

Legacy: `biomarkerDescription` / `BMdes`

```json
{
  "id": "vitamin_d",
  "name": "Vitamin D",
  "description": "Fat-soluble vitamin essential for bone health and immune function.",
  "in_blood_tests": ["25-OH Vitamin D", "Vitamin D, 25-Hydroxy"]
}
```

### 5c. `catalog_lab_orders`

Legacy: `orderLabs`

```json
{
  "id": "quest_comp_metabolic",
  "name": "Comprehensive Metabolic Panel",
  "provider": "Quest",
  "biomarkers": ["glucose", "sodium", "potassium", "creatinine", "alt", "ast"],
  "bms_summary": "CMP — 14 markers",
  "price_cents": 4900,
  "enabled": true,
  "sort_order": 10
}
```

---

## 6. SQL DDL

```sql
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

CREATE TABLE user_preferences (
  record_id   TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  sections    TEXT NOT NULL DEFAULT '{}',
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);

-- lab_documents: see [15-lab-documents.md](./15-lab-documents.md)

CREATE TABLE catalog_biomarkers (
  id              TEXT NOT NULL PRIMARY KEY,
  name            TEXT NOT NULL,
  unit            TEXT NOT NULL DEFAULT '',
  group_id        TEXT,
  on_tests        TEXT NOT NULL DEFAULT '[]',
  ranges          TEXT NOT NULL DEFAULT '{}',
  description_id  TEXT
);

CREATE INDEX idx_catalog_biomarkers_group ON catalog_biomarkers (group_id);
CREATE INDEX idx_catalog_biomarkers_name ON catalog_biomarkers (name);

CREATE TABLE catalog_biomarker_descriptions (
  id              TEXT NOT NULL PRIMARY KEY,
  name            TEXT NOT NULL,
  description     TEXT NOT NULL DEFAULT '',
  in_blood_tests  TEXT NOT NULL DEFAULT '[]'
);

CREATE TABLE catalog_lab_orders (
  id            TEXT NOT NULL PRIMARY KEY,
  name          TEXT NOT NULL,
  provider      TEXT,
  biomarkers    TEXT NOT NULL DEFAULT '[]',
  bms_summary   TEXT,
  price_cents   INTEGER,
  enabled       INTEGER NOT NULL DEFAULT 1,
  sort_order    INTEGER NOT NULL DEFAULT 0
);
```

---

## 7. Query patterns

| Use case | SQL |
|----------|-----|
| Health Summary UI (date) | `SELECT runs, markers FROM health_marker_days WHERE record_id = ? AND plan_date = ?` |
| Trend (33 categories) | `SELECT plan_date, runs FROM health_marker_days WHERE record_id = ? AND plan_date >= ?` |
| Marker value(s) | `markers.{id}.readings` — see [14](./14-health-markers-unified.md) |
| Valid markers UI | `json_extract(sections, '$.biomarker.valid')` from `user_preferences` |
| Lab-backed check | readings where `lab=true` or join `lab_documents` — [15](./15-lab-documents.md) |
| Reference range | `SELECT ranges FROM catalog_biomarkers WHERE id = ?` |
| Exercise prefs | `sections.exercise` |

---

## 8. Cross-doc updates

| Doc | Change |
|-----|--------|
| [09](./09-diet-targets.md) | `nutrient_goal_prefs` → superseded by `user_preferences.sections.diet` (baselines table unchanged) |
| [12](./12-global-catalogs.md) | Biomarker catalogs listed here (13 owns biomarker/lab reference) |

---

## 9. SQL audit

| Issue | Fix |
|-------|-----|
| 1000+ docs/day for estimates | 1 `health_marker_days` row; `readings[]` per marker |
| `healthSummaryScores` separate | `runs.{slot}.scores` on same row |
| `healthMetrics` entries separate | `k=manual` readings on same row — [14](./14-health-markers-unified.md) |
| 4 circadian biomarker collections | `catalog_biomarkers.ranges.circadian` |
| Parallel arrays on lab panels | `items[]` |
| 5+ pref collections | `user_preferences.sections` |
| Display name as doc id | Stable `marker_id` + `name` on catalog |

---

## 10. Next (audit order)

| # | Collection |
|---|------------|
| 14 | Unified health markers — [14-health-markers-unified.md](./14-health-markers-unified.md) |
| 15 | Lab documents — [15-lab-documents.md](./15-lab-documents.md) |

---

*End of collection 13 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `13-biomarkers`

- **SQL target:** `health_marker_days, user_preferences`
- **Repository:** `BiomarkerRepository + UserPreferencesRepository`
- **References:** 240 lines in 21 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM health_marker_days WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT OR REPLACE health_marker_days ...
```

**Dart watch:** `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')`  
**Dart write:** `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)`  
**Cache (read):** L2; chart ranges L1  
**Cache (write):** L2

**Efficiency:** Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days.

#### `lib/backend/backend.dart`

#### Line 3490 — `stream`

```dart
/// Functions to query UserBiomarkersRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3491 — `stream`

```dart
Future<int> queryUserBiomarkersRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3497 — `stream`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3502 — `stream`

```dart
Stream<List<UserBiomarkersRecord>> queryUserBiomarkersRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3509 — `stream`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3510 — `stream`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3516 — `reference`

```dart
Future<List<UserBiomarkersRecord>> queryUserBiomarkersRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3523 — `collection_ref`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3524 — `reference`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3529 — `reference`

```dart
Future<FFFirestorePage<UserBiomarkersRecord>> queryUserBiomarkersRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3535 — `reference`

```dart
required PagingController<DocumentSnapshot?, UserBiomarkersRecord> controller,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3539 — `collection_ref`

```dart
UserBiomarkersRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3540 — `reference`

```dart
UserBiomarkersRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3552 — `reference`

```dart
(page.dataStream)?.listen((List<UserBiomarkersRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13332 — `stream`

```dart
/// Functions to query BiomarkerPrefsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13333 — `stream`

```dart
Future<int> queryBiomarkerPrefsRecordCount({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13339 — `stream`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13344 — `stream`

```dart
Stream<List<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecord({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13351 — `stream`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13352 — `stream`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13358 — `reference`

```dart
Future<List<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecordOnce({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13365 — `collection_ref`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13366 — `reference`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13371 — `reference`

```dart
Future<FFFirestorePage<BiomarkerPrefsRecord>> queryBiomarkerPrefsRecordPage({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13377 — `reference`

```dart
required PagingController<DocumentSnapshot?, BiomarkerPrefsRecord> controller,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13381 — `collection_ref`

```dart
BiomarkerPrefsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13382 — `reference`

```dart
BiomarkerPrefsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 13394 — `reference`

```dart
(page.dataStream)?.listen((List<BiomarkerPrefsRecord> data) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/schema/biomarker_prefs_record.dart`

#### Line 10 — `reference`

```dart
class BiomarkerPrefsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 11 — `reference`

```dart
BiomarkerPrefsRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 49 — `stream`

```dart
static Stream<BiomarkerPrefsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 50 — `stream`

```dart
ref.snapshots().map((s) => BiomarkerPrefsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 52 — `stream`

```dart
static Future<BiomarkerPrefsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 53 — `stream`

```dart
ref.get().then((s) => BiomarkerPrefsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 55 — `stream`

```dart
static BiomarkerPrefsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 56 — `stream`

```dart
BiomarkerPrefsRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 61 — `stream`

```dart
static BiomarkerPrefsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 65 — `reference`

```dart
BiomarkerPrefsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 69 — `reference`

```dart
'BiomarkerPrefsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 76 — `reference`

```dart
other is BiomarkerPrefsRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 80 — `schema_helper`

```dart
Map<String, dynamic> createBiomarkerPrefsRecordData() {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository + UserPreferencesRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 88 — `reference`

```dart
class BiomarkerPrefsRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 89 — `reference`

```dart
implements Equality<BiomarkerPrefsRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 90 — `reference`

```dart
const BiomarkerPrefsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 93 — `reference`

```dart
bool equals(BiomarkerPrefsRecord? e1, BiomarkerPrefsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 101 — `reference`

```dart
int hash(BiomarkerPrefsRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 105 — `reference`

```dart
bool isValidKey(Object? o) => o is BiomarkerPrefsRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/schema/user_biomarkers_record.dart`

#### Line 10 — `reference`

```dart
class UserBiomarkersRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 11 — `reference`

```dart
UserBiomarkersRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 91 — `stream`

```dart
? parent.collection('user_biomarkers')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 95 — `stream`

```dart
parent.collection('user_biomarkers').doc(id);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 97 — `stream`

```dart
static Stream<UserBiomarkersRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 98 — `stream`

```dart
ref.snapshots().map((s) => UserBiomarkersRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 100 — `stream`

```dart
static Future<UserBiomarkersRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 101 — `stream`

```dart
ref.get().then((s) => UserBiomarkersRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 103 — `stream`

```dart
static UserBiomarkersRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 104 — `stream`

```dart
UserBiomarkersRecord._(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 109 — `stream`

```dart
static UserBiomarkersRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 113 — `reference`

```dart
UserBiomarkersRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 117 — `reference`

```dart
'UserBiomarkersRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 124 — `reference`

```dart
other is UserBiomarkersRecord &&
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 128 — `schema_helper`

```dart
Map<String, dynamic> createUserBiomarkersRecordData({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `Schema glue only — wire `BiomarkerRepository + UserPreferencesRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 152 — `reference`

```dart
class UserBiomarkersRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 153 — `reference`

```dart
implements Equality<UserBiomarkersRecord> {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 154 — `reference`

```dart
const UserBiomarkersRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 157 — `reference`

```dart
bool equals(UserBiomarkersRecord? e1, UserBiomarkersRecord? e2) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 173 — `reference`

```dart
int hash(UserBiomarkersRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 188 — `reference`

```dart
bool isValidKey(Object? o) => o is UserBiomarkersRecord;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/backend/services/business_analytics_metrics_service.dart`

#### Line 92 — `reference`

```dart
final biomarkers = await queryUserBiomarkersRecordOnce(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 96 — `reference`

```dart
final byUserMarker = <String, List<UserBiomarkersRecord>>{};
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/components/bio_comp/biomarker_display/biomarker_display_widget.dart`

#### Line 83 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 84 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 108 — `reference`

```dart
List<UserBiomarkersRecord> columnUserBiomarkersRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 110 — `reference`

```dart
final columnUserBiomarkersRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 111 — `reference`

```dart
columnUserBiomarkersRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 112 — `reference`

```dart
? columnUserBiomarkersRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 518 — `reference`

```dart
columnUserBiomarkersRecord!.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/bm_new_widget.dart`

#### Line 162 — `reference`

```dart
/// REQUIRES: UserBiomarkersRecord, BiomarkersRecord, BiomarkerPrefsRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 163 — `reference`

```dart
/// RecordsRecord, queryUserBiomarkersRecord, queryBiomarkersRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 164 — `reference`

```dart
/// queryBiomarkerPrefsRecord, queryRecordsRecord. BMdes collection: top-level
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 267 — `reference`

```dart
String _latestEstimatedReportDate(List<UserBiomarkersRecord> records) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 394 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 395 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1071 — `stream`

```dart
return StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1072 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1092 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1093 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1154 — `stream`

```dart
return StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1155 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1175 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1176 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1220 — `reference`

```dart
final UserBiomarkersRecord userBm;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1228 — `reference`

```dart
final List<UserBiomarkersRecord> biomarkerList;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1230 — `reference`

```dart
final void Function(List<UserBiomarkersRecord>) onSearchResults;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1253 — `reference`

```dart
List<UserBiomarkersRecord> _searchResults = [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1271 — `reference`

```dart
List<UserBiomarkersRecord> _runSearch() {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1385 — `reference`

```dart
final List<UserBiomarkersRecord> userBiomarkers;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1470 — `reference`

```dart
final UserBiomarkersRecord userBiomarker;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/bm_pref_new_widget.dart`

#### Line 90 — `reference`

```dart
/// REQUIRES: BiomarkerPrefsRecord, queryBiomarkerPrefsRecord,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 115 — `stream`

```dart
child: StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 116 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 283 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 324 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 355 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, _BmPrefPalette palette) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 430 — `get`

```dart
BiomarkerPrefsRecord.createDoc(currentUserReference!, id: 'default');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 437 — `get`

```dart
final prefs = await BiomarkerPrefsRecord.getDocumentOnce(ref);
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 441 — `get`

```dart
void _showAddTotalDialog(BiomarkerPrefsRecord prefsRecord) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 451 — `reference`

```dart
void _showAddHighlightDialog(BiomarkerPrefsRecord prefsRecord) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 462 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, String item) async {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 471 — `reference`

```dart
BiomarkerPrefsRecord prefsRecord, String item) async {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/coach_track_biomarkers.dart`

#### Line 1112 — `get`

```dart
.collection('healthMetrics')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/employer_kpis_widget.dart`

#### Line 101 — `reference`

```dart
final biomarkers = await queryUserBiomarkersRecordOnce(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 106 — `reference`

```dart
final byMarker = <String, List<UserBiomarkersRecord>>{};
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/exercise_preferences_widget.dart`

#### Line 490 — `get`

```dart
.collection('recPref')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 649 — `set`

```dart
.collection('recPref')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/health_metrics_widget.dart`

#### Line 3289 — `collection_ref`

```dart
_firestore.collection('users').doc(userId).collection('healthMetrics');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/custom_code/widgets/schedule_editor.dart`

#### Line 210 — `get`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 259 — `set`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2800 — `set`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2830 — `get`

```dart
.collection('scheduleSettings')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/free_biomarker_report/free_biomarker_report_widget.dart`

#### Line 1536 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1537 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1569 — `reference`

```dart
List<UserBiomarkersRecord> columnUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1574 — `reference`

```dart
final columnUserBiomarkersRecord = columnUserBiomarkersRecordList.isNotEmpty ? columnUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1883 — `reference`

```dart
}(columnUserBiomarkersRecord!.amount, listViewBiomarkersAfternoonRecord.lowestVal, listViewBiomarkersAfternoonRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2175 — `reference`

```dart
}(columnUserBiomarkersRecord!.amount, listViewBiomarkersAfternoonRecord.lowestVal, listViewBiomarkersAfternoonRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2243 — `reference`

```dart
columnUserBiomarkersRecord?.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_biomarker_prefs/health_biomarker_prefs_widget.dart`

#### Line 581 — `stream`

```dart
BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 583 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 609 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 610 — `reference`

```dart
noSearchBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 617 — `reference`

```dart
final noSearchBiomarkerPrefsRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 618 — `reference`

```dart
noSearchBiomarkerPrefsRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 620 — `reference`

```dart
? noSearchBiomarkerPrefsRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 755 — `reference`

```dart
docRef: noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 872 — `reference`

```dart
final allBm = noSearchBiomarkerPrefsRecord?.validMarkers.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 936 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1065 — `reference`

```dart
docRef: noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1122 — `reference`

```dart
final highl = noSearchBiomarkerPrefsRecord?.highlighted.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1184 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1293 — `reference`

```dart
final recom = noSearchBiomarkerPrefsRecord?.recommended.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_reports/health_reports_model.dart`

#### Line 27 — `reference`

```dart
List<UserBiomarkersRecord> simpleSearchResults = [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/pages/overview/health/biomarker_estimation/health_reports/health_reports_widget.dart`

#### Line 119 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 120 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 151 — `reference`

```dart
List<UserBiomarkersRecord> healthReportsUserBiomarkersRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 154 — `reference`

```dart
'count=${healthReportsUserBiomarkersRecordList.length}');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1173 — `stream`

```dart
List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1175 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1197 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1198 — `reference`

```dart
highlightBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1204 — `reference`

```dart
final highlightBiomarkerPrefsRecord = highlightBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1205 — `reference`

```dart
? highlightBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1279 — `stream`

```dart
final hbm = highlightBiomarkerPrefsRecord?.highlighted.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1286 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1287 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1319 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1324 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1409 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1413 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1432 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1614 — `reference`

```dart
if (_model.scoreMode == 'Trend Score' && columnBiomarkersRecord != null && containerUserBiomarkersRecord != null) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1618 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1823 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, columnBiomarkersRecord!.lowestVal, columnBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1891 — `reference`

```dart
containerUserBiomarkersRecord?.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1935 — `reference`

```dart
if (containerUserBiomarkersRecord?.impactName != null && (containerUserBiomarkersRecord?.impactName)!.isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1991 — `reference`

```dart
final bmImpact1 = containerUserBiomarkersRecord?.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2006 — `reference`

```dart
containerUserBiomarkersRecord?.impactName.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2023 — `reference`

```dart
containerUserBiomarkersRecord?.impactPercent.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2040 — `reference`

```dart
containerUserBiomarkersRecord?.impactRating.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2073 — `reference`

```dart
final bmResearch1 = containerUserBiomarkersRecord?.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2150 — `stream`

```dart
List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2152 — `stream`

```dart
queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2174 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2175 — `reference`

```dart
recomBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2181 — `reference`

```dart
final recomBiomarkerPrefsRecord = recomBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2182 — `reference`

```dart
? recomBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2256 — `stream`

```dart
final rbm = recomBiomarkerPrefsRecord?.recommended.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2263 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2264 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2296 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2301 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2386 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2390 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2409 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2591 — `reference`

```dart
if (_model.scoreMode == 'Trend Score' && columnBiomarkersRecord != null && containerUserBiomarkersRecord != null) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2595 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2800 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, columnBiomarkersRecord!.lowestVal, columnBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2868 — `reference`

```dart
containerUserBiomarkersRecord?.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2912 — `reference`

```dart
if (containerUserBiomarkersRecord?.impactName != null && (containerUserBiomarkersRecord?.impactName)!.isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2968 — `reference`

```dart
final bmImpact1 = containerUserBiomarkersRecord?.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 2983 — `reference`

```dart
containerUserBiomarkersRecord?.impactName.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3000 — `reference`

```dart
containerUserBiomarkersRecord?.impactPercent.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3017 — `reference`

```dart
containerUserBiomarkersRecord?.impactRating.elementAtOrNull(bmImpact1Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3050 — `reference`

```dart
final bmResearch1 = containerUserBiomarkersRecord?.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 3268 — `reference`

```dart
healthReportsUserBiomarkersRecordList
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4163 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4164 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4196 — `reference`

```dart
List<UserBiomarkersRecord> containerUserBiomarkersRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4197 — `reference`

```dart
final containerUserBiomarkersRecord = containerUserBiomarkersRecordList.isNotEmpty ? containerUserBiomarkersRecordList.first : null;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4247 — `reference`

```dart
color: (containerUserBiomarkersRecord?.labBacked ?? false) ? FlutterFlowTheme.of(context).secondary : FlutterFlowTheme.of(context).alternate,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4251 — `reference`

```dart
(containerUserBiomarkersRecord?.labBacked ?? false) ? 'Lab Backed' : 'Estimated',
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4270 — `reference`

```dart
_formatTimeReport(containerUserBiomarkersRecord?.timeOrType ?? ''),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4415 — `reference`

```dart
child: (_model.scoreMode == 'Trend Score' && containerUserBiomarkersRecord != null)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4421 — `reference`

```dart
value: containerUserBiomarkersRecord.amount,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4626 — `reference`

```dart
}(containerUserBiomarkersRecord!.amount, listViewBiomarkersRecord.lowestVal, listViewBiomarkersRecord.highestVal),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4691 — `reference`

```dart
containerUserBiomarkersRecord.amount.toString(),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4731 — `reference`

```dart
if ((containerUserBiomarkersRecord.impactName).isNotEmpty)
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4787 — `reference`

```dart
final bmImpact2 = containerUserBiomarkersRecord.impactName.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4802 — `reference`

```dart
containerUserBiomarkersRecord.impactName.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4819 — `reference`

```dart
containerUserBiomarkersRecord.impactPercent.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4836 — `reference`

```dart
containerUserBiomarkersRecord.impactRating.elementAtOrNull(bmImpact2Index),
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 4869 — `reference`

```dart
final bmResearch2 = containerUserBiomarkersRecord.relevantResearch.toList() ?? [];
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_preferences_tool/biomarker_preferences_tool_widget.dart`

#### Line 158 — `stream`

```dart
StreamBuilder<List<BiomarkerPrefsRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 159 — `stream`

```dart
stream: queryBiomarkerPrefsRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 180 — `reference`

```dart
List<BiomarkerPrefsRecord>
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 181 — `reference`

```dart
noSearchBiomarkerPrefsRecordList =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 200 — `reference`

```dart
final noSearchBiomarkerPrefsRecord =
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 201 — `reference`

```dart
noSearchBiomarkerPrefsRecordList.isNotEmpty
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 202 — `reference`

```dart
? noSearchBiomarkerPrefsRecordList.first
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 376 — `reference`

```dart
noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 554 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 650 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 827 — `reference`

```dart
noSearchBiomarkerPrefsRecord!.reference,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 906 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1002 — `update`

```dart
await noSearchBiomarkerPrefsRecord!.reference.update({
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.upsertDayReadings(...); prefsRepo.patchSection(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 1147 — `reference`

```dart
noSearchBiomarkerPrefsRecord
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_circadian_overlay.dart`

#### Line 55 — `stream`

```dart
child: StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 56 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_trends_tool_widget.dart`

#### Line 38 — `reference`

```dart
UserBiomarkersRecord? _selectedPoint;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 121 — `stream`

```dart
return StreamBuilder<List<UserBiomarkersRecord>>(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 122 — `stream`

```dart
stream: queryUserBiomarkersRecord(
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'biomarker')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 220 — `reference`

```dart
List<_TrendPoint> _parseAndFilter(List<UserBiomarkersRecord> raw) {
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 268 — `reference`

```dart
final UserBiomarkersRecord record;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 410 — `reference`

```dart
final UserBiomarkersRecord? selectedPoint;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 411 — `reference`

```dart
final ValueChanged<UserBiomarkersRecord?> onPointTap;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 593 — `reference`

```dart
required ValueChanged<UserBiomarkersRecord?> onPointTap,
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 784 — `reference`

```dart
final UserBiomarkersRecord record;
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1 |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/health_summary_tool/health_summary_tool_widget.dart`

#### Line 159 — `get`

```dart
.collection('healthSummaryScores')
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### Line 179 — `get`

```dart
.collection('healthSummaryScores');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

#### `lib/tool_comps/super_tracker_tool/services/super_tracker_repository.dart`

#### Line 179 — `get`

```dart
.collection('healthMetrics');
```

| | |
|---|---|
| **Repository** | `BiomarkerRepository + UserPreferencesRepository` |
| **SQL tables** | `health_marker_days, user_preferences` |
| **Dart swap** | `biomarkerRepo.getMarkerSeries(recordId, markerKey, from, to)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; chart ranges L1; prefer watch over repeated get() |
| **Efficiency** | Merge healthSummaryScores + user_biomarkers + healthMetrics into health_marker_days. |

<!-- END:CODE_AUDIT -->
