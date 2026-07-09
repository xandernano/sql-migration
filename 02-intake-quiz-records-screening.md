# Intake Quiz → `records` screening audit

**Source:** `lib/custom_code/widgets/intake_quiz.dart` (schema v5, ~41 required questions)  
**Related:** n8n `04a684b2…` intake webhook, `backend-old/…/intake_quiz_to_disease_tag.json`  
**Pairs with:** [01-users-root.md](./01-users-root.md) (merged `records` target)

---

## 1. How intake works today

```mermaid
flowchart LR
  A[IntakeQuiz UI] --> B[SharedPreferences progress]
  A --> C["userIntakeData/{uid} full responses"]
  A --> D["n8n POST 04a684b2 question_* flatten"]
  D --> E["users/{uid}/records/1 subset"]
  D --> F["users/{uid}/userIntakeData archive"]
  D --> G[Program / diet / baseline sub-workflows]
  A --> H["users/{uid} consent + pay fields"]
  A --> I[Stripe / HSA webhooks inline]
```

| Step | What happens |
|------|----------------|
| **During quiz** | `_responses` map saved locally to `SharedPreferences` (`intake_quiz_progress`, schema 5). |
| **On complete** | `_saveResponsesToFirebase()` → top-level `userIntakeData/{uid}` with full `responses` blob. |
| **Same moment** | `_sendQuizAnswersToAPI()` → n8n with `question_{id}` keys + `userId`, `completedAt`, `quizVersion`. |
| **n8n** | Creates `records/1` with **~20 fields** (names, `ini_*`, paid flags, coach). Stores **full** intake on `userIntakeData`. Runs 90-day program, diet, cardio/ST baselines, disease tagging. |
| **Membership gate** | After `sex_at_birth` / `currently_pregnant`: inline Stripe, HSA form, tier selection — mostly `_responses` keys, some writes to `users/{uid}` (consents). |
| **App gate** | `OverviewMainWidget` → `queryRecordsRecordCount > 0` (not `userIntakeData`). |

**Path inconsistency to fix in SQL migration:** app writes `userIntakeData` at **root**; n8n workflow JSON references `users/{uid}/userIntakeData`. Treat archive as **`intake_submissions`** table, not a nested path.

---

## 2. All intake question IDs (condensed quiz v5)

41 questions in `getAllQuestions()` (+ conditional pregnancy). Membership/HSA/Stripe keys live in `_responses` but are **not** separate quiz pages.

| # | ID | Section | Type |
|---|-----|---------|------|
| 1 | `birthday` | Profile | date |
| 2 | `first_name` | Profile | text |
| 3 | `last_name` | Profile | text |
| 4 | `sex_at_birth` | Profile | enum |
| 5 | `currently_pregnant` | Profile | enum (if female) |
| 6 | `current_weight` | Profile | number (lbs) |
| 7 | `height` | Profile | ft/in → object |
| 8 | `address_lookup` | Profile | city+state map |
| 9 | `prescriptions` | Medical Context | multi |
| 10 | `supplements` | Medical Context | multi |
| 11 | `diagnosed_conditions` | Medical Context | multi |
| 12 | `diagnosis_status` | Medical Context | enum |
| 13 | `recent_labs` | Medical Context | enum |
| 14 | `labs_off_findings` | Medical Context | text (optional) |
| 15 | `food_allergies` | Nutrition | multi |
| 16 | `dietary_restrictions` | Nutrition | multi |
| 17 | `yesterday_food_log` | Nutrition | long text |
| 18 | `typical_vs_unusual` | Nutrition | enum |
| 19 | `feel_after_eating` | Nutrition | enum |
| 20 | `foods_you_avoid` | Nutrition | text |
| 21 | `main_health_issue` | Symptoms & Goals | long text |
| 22 | `symptom_duration` | Symptoms & Goals | text |
| 23 | `what_tried_so_far` | Symptoms & Goals | long text |
| 24 | `most_frustrating_part` | Symptoms & Goals | text |
| 25 | `primary_30_60_goal` | Symptoms & Goals | long text |
| 26 | `healthy_again_looks_like` | Symptoms & Goals | long text |
| 27 | `symptom_patterns` | Symptoms & Recovery | multi |
| 28 | `daily_energy_score` | Symptoms & Recovery | 1–10 |
| 29 | `sleep_recovered` | Symptoms & Recovery | enum |
| 30 | `exercise_frequency` | Training | enum |
| 31 | `exercise_style` | Training | enum |
| 32 | `post_workout_feel` | Training | enum |
| 33 | `resistance_training_experience` | Training | enum |
| 34 | `flexibility_experience` | Training | enum |
| 35 | `meditation_experience` | Training | enum |
| 36 | `fasting_experience` | Training | enum |
| 37 | `walk_frequency` | Training | enum |
| 38 | `run_frequency` | Training | enum |
| 39 | `schedule_preferences` | Schedule | multi |
| 40 | `schedule_limitations` | Schedule | text |
| 41 | `stress_and_mental_blocks` | Mindset | long text |

**Inline membership keys (not quiz pages):** `membership_*`, `subscription_tiers`, `stripe_stub_*`, `hsa_fsa_form_*`, `hsa_*` (stripped on reload except form status), `flag_*`, `eligible_tier_options`, `ios_revenuecat_*`.

---

## 3. Screening criteria

| Tier | Store in | Rule |
|------|----------|------|
| **A — `records` scalars** | Main row, typed columns | Read on **every session** or **hot path** (pay gate, sex/age for HR, biomarkers, cycle, intake gate). |
| **B — `records` JSONB** | Nested on `records` | Read by **workflows often** (diet, program gen, coach dashboard filters) but structured/small. |
| **C — `intake_submissions`** | Archive table | Full fidelity Q&A; coach review; AI prompt context; rarely need single field alone. |
| **D — other tables** | `consents`, `pay`, `activity` | Legal/billing/churn — not “profile”. |
| **E — drop / local only** | Nowhere server-side | Ephemeral UI, duplicate of pay, deprecated flags. |

---

## 4. Question-by-question verdict

| Question ID | Verdict | `records` target | Why |
|-------------|---------|-------------------|-----|
| `birthday` | **A** | `demographics.birth_date` | Age → MaxHR, biomarker quiz, sleep tools |
| `first_name` | **A** | `first_name` | Identity everywhere |
| `last_name` | **A** | `last_name` | Identity |
| `sex_at_birth` | **A** | `demographics.sex_at_birth` | Biomarkers, cycle UI, pregnancy gate, `ini_Sex` replacement |
| `currently_pregnant` | **A** | `demographics.currently_pregnant` | Lab/tier eligibility routing |
| `current_weight` | **A** | `demographics.weight_kg` | Diet macros, program gen (convert lbs→kg once) |
| `height` | **A** | `demographics.height_cm` | Diet, cardio baselines |
| `address_lookup` | **A** | `profile.city`, `profile.state` | Timezone/lab routing; only city+state stored today |
| `prescriptions` | **B** | `clinical.medications[]` | Drug–diet interactions in n8n; not read every app open |
| `supplements` | **B** | `clinical.supplements[]` | Plan personalization |
| `diagnosed_conditions` | **B** | `clinical.condition_tags[]` | Map via `intake_quiz_to_disease_tag.json` → diet/baseline |
| `diagnosis_status` | **C** | — | Context for coach; archive only |
| `recent_labs` | **B** | `clinical.recent_labs_bucket` | Labs viewer UX / onboarding |
| `labs_off_findings` | **C** | — | Narrative; optional |
| `food_allergies` | **B** | `food.allergies[]` | Meal engine + n8n already maps `question_food_allergies` |
| `dietary_restrictions` | **B** | `food.restrictions[]` | Meal engine |
| `yesterday_food_log` | **C** | — | Long text; diet AI reads from intake archive |
| `typical_vs_unusual` | **C** | — | Archive |
| `feel_after_eating` | **C** | — | Archive (could promote to B if gut scoring added) |
| `foods_you_avoid` | **B** | `food.avoid_notes` | n8n meal/disease pipelines reference this |
| `main_health_issue` | **B** | `goals.primary_issue` | Short summary; full text also in archive |
| `symptom_duration` | **C** | — | Archive |
| `what_tried_so_far` | **C** | — | Archive / coach |
| `most_frustrating_part` | **C** | — | Archive / coach |
| `primary_30_60_goal` | **B** | `goals.primary_30_60` | Program gen prompt (n8n) |
| `healthy_again_looks_like` | **C** | — | Archive / AI prompts |
| `symptom_patterns` | **B** | `clinical.symptom_patterns[]` | Program gen + biomarker context |
| `daily_energy_score` | **B** | `clinical.daily_energy_score` | Baseline for progress (optional scalar) |
| `sleep_recovered` | **B** | `clinical.sleep_recovery_bucket` | V2 daily / program gen |
| `exercise_frequency` | **B** | `training.frequency` | Program volume |
| `exercise_style` | **B** | `training.style` | ST vs cardio bias |
| `post_workout_feel` | **C** | — | Archive |
| `resistance_training_experience` | **B** | `training.resistance_level` | ST plan tier |
| `flexibility_experience` | **B** | `training.flexibility_level` | Flex plan tier |
| `meditation_experience` | **C** | — | Archive unless meditation tool gates on it |
| `fasting_experience` | **B** | `training.fasting_level` | Fasting tool / program |
| `walk_frequency` | **C** | — | Archive (derivable from exercise_frequency) |
| `run_frequency` | **C** | — | Archive |
| `schedule_preferences` | **B** | `schedule.preferences[]` | n8n program gen explicitly uses this |
| `schedule_limitations` | **C** | — | Long text; archive |
| `stress_and_mental_blocks` | **C** | — | Long text; archive / AI |

### Membership / billing keys (inline panel)

| Key | Verdict | Target |
|-----|---------|--------|
| `membership_support_level`, `subscription_tiers`, labs/supplements toggles | **D** | `records.pay` (after checkout sync) |
| `membership_*_acknowledged`, consent versions | **D** | `consents` table |
| `stripe_stub_*` | **E** | Transient; log in `billing_events` if needed |
| `hsa_*` (PII) | **C/D** | Submit to HSA webhook only; **do not** keep SSN4 on `records` |
| `hsa_fsa_form_status` | **D** | `consents` or `billing_events` |
| `flag_*`, `eligible_tier_options` | **E** | Derive at runtime from birth_date / pregnancy |

---

## 5. What app code reads from `records` today (must keep)

These drive **Tier A/B** — anything n8n already copies to `ini_*` / `fname` should land on `records` with **clean names**:

| Consumer | Fields used |
|----------|-------------|
| `overview_main_widget` | records **count > 0** (intake gate) |
| `ouroboros_widget` | `iniSex` (cycle gating), `iniAge` (cardio HR zones) |
| `bm_new_widget`, biomarker trends | `iniSex` |
| `health_metrics_widget` | `iniSex` |
| `sleep_track_tool` | `iniAge` |
| Workout ST / flex / cardio pages | `iniAge`, `iniMaxHR`, pace fields |
| n8n intake workflow | maps quiz → `fname`, `lname`, `ini_Age`, `ini_weight`, `ini_height`, `ini_Sex`, `ini_MaxHR`, food arrays |
| n8n program / diet | reads **`userIntakeData`** narrative + `question_schedule_preferences`, goals, symptoms |

**Legacy `ini_*` prefix:** drop in SQL target; map once at import (`ini_Age` → `demographics.age`).

---

## 6. Target `records` shape (intake-distilled)

Core row after intake — extends [01-users-root.md §2](./01-users-root.md):

```json
{
  "id": "abc123firebaseUid",
  "intake_completed_at": "2026-06-25T15:00:00.000Z",
  "intake_schema_version": 5,

  "email": "user@example.com",
  "phone": "+15551234567",
  "first_name": "Jane",
  "last_name": "Doe",
  "photo_path": null,

  "profile": {
    "city": "San Francisco",
    "state": "CA",
    "white_label_source": "ouroboros"
  },

  "demographics": {
    "birth_date": "1990-06-15",
    "age": 35,
    "sex_at_birth": "female",
    "currently_pregnant": false,
    "weight_kg": 31.1,
    "height_cm": 165,
    "max_hr": 189
  },

  "food": {
    "allergies": ["Dairy", "Gluten"],
    "restrictions": ["Low carb"],
    "avoid_notes": "dairy -> bloating"
  },

  "clinical": {
    "medications": ["Blood pressure meds"],
    "supplements": ["Vitamin D", "Magnesium"],
    "condition_tags": ["metabolic", "cardiovascular"],
    "diagnosed_conditions": ["Metabolic (insulin resistance, diabetes, etc.)"],
    "symptom_patterns": ["Energy crashes at certain times", "Brain fog / focus issues"],
    "daily_energy_score": 4,
    "sleep_recovery_bucket": "Usually still tired",
    "recent_labs_bucket": "No recent labs"
  },

  "goals": {
    "primary_issue": "Low energy and weight plateau",
    "primary_30_60": "Stable morning energy and lose 8 lb"
  },

  "training": {
    "frequency": "3-4x/week",
    "style": "Mixed training",
    "resistance_level": "Moderate",
    "flexibility_level": "Low / none",
    "fasting_level": "Low / none"
  },

  "schedule": {
    "preferences": ["Early morning", "Weekdays", "Medium sessions (30-45 min)"]
  },

  "program": {
    "program_day": 1
  },

  "coach": {
    "assigned_coach_id": null
  },

  "pay": {
    "stripe_customer_id": null,
    "bypass": { "all_access": false, "basic_until": null },
    "tiers": {
      "basic": { "active": false, "period_end_at": null, "cancel_at": null },
      "pro": { "active": false, "period_end_at": null, "cancel_at": null },
      "labs": { "active": false, "period_end_at": null, "cancel_at": null },
      "custom_supplements": { "active": false, "period_end_at": null, "cancel_at": null }
    }
  }
}
```

---

## 7. `intake_submissions` archive (everything else)

One row per completion; local DB still one user but keeps history if re-intake.

```json
{
  "id": "intake_01HXYZ",
  "user_id": "abc123firebaseUid",
  "schema_version": 5,
  "completed_at": "2026-06-25T15:00:00.000Z",
  "responses": {
    "yesterday_food_log": "…",
    "what_tried_so_far": "…",
    "most_frustrating_part": "…",
    "healthy_again_looks_like": "…",
    "stress_and_mental_blocks": "…",
    "schedule_limitations": "…",
    "labs_off_findings": "",
    "diagnosis_status": "Mix of both",
    "typical_vs_unusual": "Pretty typical",
    "feel_after_eating": "Usually worse",
    "post_workout_feel": "Depends",
    "meditation_experience": "Low / none",
    "walk_frequency": "Often / most days",
    "run_frequency": "Rarely / almost never",
    "membership_support_level": "Pro",
    "subscription_tiers": ["pro", "labs"]
  },
  "n8n_payload_hash": "sha256:…"
}
```

**Workflow rule:** n8n/AI reads narrative from `intake_submissions.responses` (or latest by `completed_at`); **app hot path** reads distilled `records` only.

---

## 8. ETL at intake complete (replacement for n8n `initUserRecord3`)

```
ON intake_complete:
  1. INSERT intake_submissions (full responses)
  2. UPSERT records SET
       demographics, food, clinical, goals, training, schedule,
       first_name, last_name, intake_completed_at,
       program.program_day = COALESCE(program_day, 1)
  3. UPDATE pay from Stripe/RevenueCat (not from quiz answers directly)
  4. INSERT consents from membership ack timestamps
  5. RUN async: baseline generation (STB/FB/cardio) → exercise_baselines table (not on records)
```

Do **not** copy legacy `paid*` flags. Do **not** write challenge or AI quota fields.

---

## 9. Summary counts

| Tier | Question keys | ~Count |
|------|---------------|--------|
| **A** scalars on `records` | birthday, names, sex, pregnancy, weight, height, city/state | 8 |
| **B** JSONB on `records` | food×3, clinical×7, goals×2, training×5, schedule prefs | ~17 |
| **C** archive only | long text + low-frequency enums | ~16 |
| **D** other tables | pay, consents, HSA submit | membership inline |
| **E** drop | stripe_stub_*, flag_*, startChallenge, dailyAiChat*, paid* | — |

---

## 10. Open questions

1. **`condition_tags`** — compute at intake (deterministic map) or let n8n LLM tag once and store on `records`?
2. **Re-intake** — overwrite `records` clinical/goals or version with `intake_submissions` history?
3. **STB/FB numeric baselines** — intake quiz only captures experience **levels**; full STB/FB numbers come from **exercise baselines quiz** (separate) → keep in `exercise_baselines` table, not intake.
4. **Fix Firestore path** — align app `userIntakeData` root vs `users/{uid}/userIntakeData` before migration export.

---

*Next: fold §6 into [01-users-root.md](./01-users-root.md) as canonical `records` example; add `exercise_baselines` collection when auditing E17.*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `02-intake`

- **SQL target:** `records.screening`
- **Repository:** `IntakeRepository`
- **References:** 140 lines in 22 files

#### Domain SQL

**Read:**
```sql
SELECT screening_json FROM records WHERE id = ?; SELECT payload FROM intake_submissions WHERE record_id = ? ORDER BY created_at DESC LIMIT 1
```

**Write:**
```sql
UPDATE records SET screening_json = ?, intake_completed_at = ?; INSERT INTO intake_submissions ...
```

**Dart watch:** `N/A — one-shot after quiz`  
**Dart write:** `intakeRepo.completeIntake(recordId, screening, archiveJson)`  
**Cache (read):** L1 for quiz progress only during flow  
**Cache (write):** L0 write-through; bust L1 intake draft

**Efficiency:** Distill to records on complete — never store 200+ quiz keys in SQL.

#### `lib/backend/backend.dart`

#### Line 49 — `reference`

```dart
import 'schema/initial_quiz_biomarker_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 50 — `reference`

```dart
import 'schema/initial_quiz_plan_create_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
import 'schema/quiz_response_general_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 116 — `reference`

```dart
import 'schema/quiz_response_calendar_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 247 — `reference`

```dart
export 'schema/initial_quiz_biomarker_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 248 — `reference`

```dart
export 'schema/initial_quiz_plan_create_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 314 — `reference`

```dart
export 'schema/quiz_response_general_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 315 — `reference`

```dart
export 'schema/quiz_response_calendar_record.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3899 — `stream`

```dart
/// Functions to query InitialQuizBiomarkerRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3900 — `stream`

```dart
Future<int> queryInitialQuizBiomarkerRecordCount({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3906 — `stream`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3911 — `stream`

```dart
Stream<List<InitialQuizBiomarkerRecord>> queryInitialQuizBiomarkerRecord({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3918 — `stream`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3919 — `stream`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3925 — `reference`

```dart
Future<List<InitialQuizBiomarkerRecord>> queryInitialQuizBiomarkerRecordOnce({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3932 — `collection_ref`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3933 — `reference`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3938 — `reference`

```dart
Future<FFFirestorePage<InitialQuizBiomarkerRecord>>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3939 — `reference`

```dart
queryInitialQuizBiomarkerRecordPage({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3945 — `reference`

```dart
required PagingController<DocumentSnapshot?, InitialQuizBiomarkerRecord>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3950 — `collection_ref`

```dart
InitialQuizBiomarkerRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3951 — `reference`

```dart
InitialQuizBiomarkerRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3963 — `reference`

```dart
?.listen((List<InitialQuizBiomarkerRecord> data) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3983 — `stream`

```dart
/// Functions to query InitialQuizPlanCreateRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3984 — `stream`

```dart
Future<int> queryInitialQuizPlanCreateRecordCount({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3990 — `stream`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 3995 — `stream`

```dart
Stream<List<InitialQuizPlanCreateRecord>> queryInitialQuizPlanCreateRecord({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4002 — `stream`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4003 — `stream`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4009 — `reference`

```dart
Future<List<InitialQuizPlanCreateRecord>> queryInitialQuizPlanCreateRecordOnce({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4016 — `collection_ref`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4017 — `reference`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4022 — `reference`

```dart
Future<FFFirestorePage<InitialQuizPlanCreateRecord>>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4023 — `reference`

```dart
queryInitialQuizPlanCreateRecordPage({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4029 — `reference`

```dart
required PagingController<DocumentSnapshot?, InitialQuizPlanCreateRecord>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4034 — `collection_ref`

```dart
InitialQuizPlanCreateRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4035 — `reference`

```dart
InitialQuizPlanCreateRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4047 — `reference`

```dart
?.listen((List<InitialQuizPlanCreateRecord> data) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/push_notifications/push_notifications_handler.dart`

#### Line 368 — `reference`

```dart
'UpdatedIntakeQuiz': ParameterData.none(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 422 — `reference`

```dart
'FinishIntake': ParameterData.none(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/schema/initial_quiz_biomarker_record.dart`

#### Line 10 — `reference`

```dart
class InitialQuizBiomarkerRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
InitialQuizBiomarkerRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 37 — `stream`

```dart
static Stream<InitialQuizBiomarkerRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 39 — `stream`

```dart
ref.snapshots().map((s) => InitialQuizBiomarkerRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 41 — `stream`

```dart
static Future<InitialQuizBiomarkerRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 43 — `stream`

```dart
ref.get().then((s) => InitialQuizBiomarkerRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 45 — `stream`

```dart
static InitialQuizBiomarkerRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 46 — `stream`

```dart
InitialQuizBiomarkerRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 51 — `get`

```dart
static InitialQuizBiomarkerRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow; prefer watch over repeated get() |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 55 — `reference`

```dart
InitialQuizBiomarkerRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 59 — `reference`

```dart
'InitialQuizBiomarkerRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 66 — `reference`

```dart
other is InitialQuizBiomarkerRecord &&
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 70 — `schema_helper`

```dart
Map<String, dynamic> createInitialQuizBiomarkerRecordData({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `Schema glue only — wire `IntakeRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 82 — `reference`

```dart
class InitialQuizBiomarkerRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 83 — `reference`

```dart
implements Equality<InitialQuizBiomarkerRecord> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 84 — `reference`

```dart
const InitialQuizBiomarkerRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 87 — `reference`

```dart
bool equals(InitialQuizBiomarkerRecord? e1, InitialQuizBiomarkerRecord? e2) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 92 — `reference`

```dart
int hash(InitialQuizBiomarkerRecord? e) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 96 — `reference`

```dart
bool isValidKey(Object? o) => o is InitialQuizBiomarkerRecord;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/schema/initial_quiz_plan_create_record.dart`

#### Line 10 — `reference`

```dart
class InitialQuizPlanCreateRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
InitialQuizPlanCreateRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 38 — `stream`

```dart
static Stream<InitialQuizPlanCreateRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 40 — `stream`

```dart
ref.snapshots().map((s) => InitialQuizPlanCreateRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 42 — `stream`

```dart
static Future<InitialQuizPlanCreateRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 44 — `stream`

```dart
ref.get().then((s) => InitialQuizPlanCreateRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 46 — `stream`

```dart
static InitialQuizPlanCreateRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 47 — `stream`

```dart
InitialQuizPlanCreateRecord._(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 52 — `get`

```dart
static InitialQuizPlanCreateRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow; prefer watch over repeated get() |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 56 — `reference`

```dart
InitialQuizPlanCreateRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 60 — `reference`

```dart
'InitialQuizPlanCreateRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 67 — `reference`

```dart
other is InitialQuizPlanCreateRecord &&
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 71 — `schema_helper`

```dart
Map<String, dynamic> createInitialQuizPlanCreateRecordData({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `Schema glue only — wire `IntakeRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 83 — `reference`

```dart
class InitialQuizPlanCreateRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 84 — `reference`

```dart
implements Equality<InitialQuizPlanCreateRecord> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 85 — `reference`

```dart
const InitialQuizPlanCreateRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 89 — `reference`

```dart
InitialQuizPlanCreateRecord? e1, InitialQuizPlanCreateRecord? e2) {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 94 — `reference`

```dart
int hash(InitialQuizPlanCreateRecord? e) =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 98 — `reference`

```dart
bool isValidKey(Object? o) => o is InitialQuizPlanCreateRecord;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/services/free_tier_route_guard.dart`

#### Line 11 — `reference`

```dart
'UpdatedIntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
'FinishIntake',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/backend/services/v2_daily_gate_service.dart`

#### Line 20 — `reference`

```dart
'FinishIntake',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 21 — `reference`

```dart
'UpdatedIntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 22 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/components/bars_and_archive_comp/bottom_free_intake_needed/bottom_free_intake_needed_widget.dart`

#### Line 59 — `reference`

```dart
UpdatedIntakeQuizWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/index.dart`

#### Line 27 — `reference`

```dart
export 'intake_quiz.dart' show IntakeQuiz;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/intake_quiz.dart`

#### Line 20 — `reference`

```dart
// IntakeQuiz FlutterFlow Custom Widget - Complete Version
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 263 — `reference`

```dart
class IntakeQuiz extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 264 — `reference`

```dart
const IntakeQuiz({
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 294 — `stream`

```dart
_IntakeQuizState createState() => _IntakeQuizState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 297 — `stream`

```dart
/// Stripe stub payload shape for [IntakeQuiz._buildStripeStubPayload].
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `N/A — one-shot after quiz` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 309 — `reference`

```dart
class _IntakeQuizState extends State<IntakeQuiz> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 620 — `reference`

```dart
final savedData = prefs.getString('intake_quiz_progress');
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 694 — `reference`

```dart
await prefs.setString('intake_quiz_progress', json.encode(dataToSave));
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 4799 — `reference`

```dart
/// Same center asset as intake quiz `AuraOrb` (`intake_quiz.dart`).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 4800 — `reference`

```dart
const String _kIntakeQuizAuraCenterLogoUrl =
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 5610 — `reference`

```dart
_kIntakeQuizAuraCenterLogoUrl,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 9179 — `reference`

```dart
context.go(UpdatedIntakeQuizWidget.routePath);
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/flutter_flow/nav/nav.dart`

#### Line 677 — `reference`

```dart
name: UpdatedIntakeQuizWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 678 — `reference`

```dart
path: UpdatedIntakeQuizWidget.routePath,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 680 — `reference`

```dart
builder: (context, params) => UpdatedIntakeQuizWidget(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 810 — `reference`

```dart
name: FinishIntakeWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 811 — `reference`

```dart
path: FinishIntakeWidget.routePath,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 813 — `reference`

```dart
builder: (context, params) => FinishIntakeWidget(),
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/index.dart`

#### Line 114 — `reference`

```dart
export '/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_widget.dart'
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
show UpdatedIntakeQuizWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 146 — `reference`

```dart
show FinishIntakeWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/log_in/coach_log_in_widget.dart`

#### Line 90 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 1534 — `reference`

```dart
FinishIntakeWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/log_in/log_in_widget.dart`

#### Line 63 — `reference`

```dart
'IntakeQuiz',
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 1451 — `reference`

```dart
FinishIntakeWidget.routeName,
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/account/phone_code/phone_code_widget.dart`

#### Line 1187 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_model.dart`

#### Line 2 — `reference`

```dart
import 'updated_intake_quiz_widget.dart' show UpdatedIntakeQuizWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 5 — `reference`

```dart
class UpdatedIntakeQuizModel extends FlutterFlowModel<UpdatedIntakeQuizWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/initial/intake_quiz/updated_intake_quiz/updated_intake_quiz_widget.dart`

#### Line 5 — `reference`

```dart
import 'updated_intake_quiz_model.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 6 — `reference`

```dart
export 'updated_intake_quiz_model.dart';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 8 — `reference`

```dart
class UpdatedIntakeQuizWidget extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 9 — `reference`

```dart
const UpdatedIntakeQuizWidget({super.key});
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 11 — `reference`

```dart
static String routeName = 'UpdatedIntakeQuiz';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
static String routePath = '/IntakeQuiz';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 15 — `reference`

```dart
State<UpdatedIntakeQuizWidget> createState() =>
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 16 — `reference`

```dart
_UpdatedIntakeQuizWidgetState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 19 — `reference`

```dart
class _UpdatedIntakeQuizWidgetState extends State<UpdatedIntakeQuizWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 20 — `reference`

```dart
late UpdatedIntakeQuizModel _model;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 27 — `reference`

```dart
_model = createModel(context, () => UpdatedIntakeQuizModel());
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 115 — `reference`

```dart
child: custom_widgets.IntakeQuiz(
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/finish_intake/finish_intake_model.dart`

#### Line 3 — `reference`

```dart
import 'finish_intake_widget.dart' show FinishIntakeWidget;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 6 — `reference`

```dart
class FinishIntakeModel extends FlutterFlowModel<FinishIntakeWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/finish_intake/finish_intake_widget.dart`

#### Line 11 — `reference`

```dart
class FinishIntakeWidget extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 12 — `reference`

```dart
const FinishIntakeWidget({super.key});
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 14 — `reference`

```dart
static String routeName = 'FinishIntake';
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 18 — `reference`

```dart
State<FinishIntakeWidget> createState() => _FinishIntakeWidgetState();
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 21 — `reference`

```dart
class _FinishIntakeWidgetState extends State<FinishIntakeWidget> {
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 22 — `reference`

```dart
late FinishIntakeModel _model;
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 29 — `reference`

```dart
_model = createModel(context, () => FinishIntakeModel());
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 266 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_main/overview_main_widget.dart`

#### Line 73 — `reference`

```dart
context.goNamed(FinishIntakeWidget.routeName);
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 823 — `reference`

```dart
UpdatedIntakeQuizWidget
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/tool_comps/cycle_track_tool/cycle_intro_quiz.dart`

#### Line 9 — `reference`

```dart
/// Intro quiz for Cycle Tracker — matches IntakeQuiz design.
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### `lib/tool_comps/labs_viewer_tool/labs_viewer_tool_widget.dart`

#### Line 62 — `reference`

```dart
/// Stripe `success_url` / `cancel_url` — GET pages (same pattern as intake_quiz).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

#### Line 2300 — `reference`

```dart
/// Same key fallbacks as intake_quiz membership n8n stub (`url`, `checkout_url`, nested `data`).
```

| | |
|---|---|
| **Repository** | `IntakeRepository` |
| **SQL tables** | `records (screening), intake_submissions` |
| **Dart swap** | `intakeRepo.getLatestSubmission(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L1 for quiz progress only during flow |
| **Efficiency** | Distill to records on complete — never store 200+ quiz keys in SQL. |

<!-- END:CODE_AUDIT -->
