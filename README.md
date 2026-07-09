# Firestore → SQL migration proposals

Working docs critiquing **Codebase Audit 1** document structures and proposing normalized SQL-friendly JSON + DDL.

## Scope (member SQL only)

**In scope:** local SQLite for **users / members** — profile, program, trackers, prefs, coach inbox, community feed, labs, journal, referrals.

**Out of scope (stay in cloud / Firestore):** billing verification, subscription source-of-truth, business admin, and ops tables. Do **not** migrate to member SQL:

| Cloud-only (skip) | Examples |
|-------------------|----------|
| Billing / pay verification | `paidAccounts`, Stripe sync, webhooks, `invoices`, `payments` |
| Business admin | `leads`, `promo_codes`, `insurance_claims`, clinic `referrals` pipeline |
| Integrations config | `integration_config`, OAuth token stores |
| Coach/business authoring backends | Full clip production pipeline, business CMS admin |

Member app may **cache** entitlement flags on `records` after login (e.g. tier active) for offline UX — that cache is not billing truth. See [01 §4](./01-users-root.md).

**Chain status:** docs **01–23** cover member core per audit. Cloud billing/admin explicitly out of scope.

### Audit coverage (Codebase Audit 1)

| Audit ref | Firestore path | SQL doc | Status |
|-----------|----------------|---------|--------|
| §2 #1–3 | `users`, `records` | [01](./01-users-root.md) | ✓ |
| §2 #4–5 | `cloudAppSave`, `protocolCustom` | skip / [18](./18-user-utilities.md) ui_seen | deprecated |
| §2 #6–10 | `programData`, `goals`, `supplementPlan`, `foodEntries`, `task_completions` | [03](./03-program-data.md), [07](./07-food-entries.md) | ✓ |
| §2 #11–12 | `fasting` | [10](./10-fasting.md) | ✓ |
| §2 #13 | `aiCoach` | [20](./20-ai-coach-chat.md) | ✓ |
| §2 #14 | `referral_signups` | [18](./18-user-utilities.md) `records.referral` | ✓ |
| §2 #15–22 | coach assignments, protocols, programs, intake | [16](./16-coach-hub.md) | ✓ |
| §2b B1–B10 | biomarkers, labs, prefs | [13–15](./13-biomarkers-prefs-estimation.md), [14](./14-health-markers-unified.md) | ✓ |
| §2b B11 | `cycle_settings`, `MainJournal.cycleData` | [21](./21-cycle-tracker.md) | ✓ |
| §2b E1–E17 | exercise plans, logs, baselines | [11](./11-exercise-workouts.md) | ✓ incl. `exerciseGoals`, templates |
| §2c P1–P3 | `recPref`, `scheduleSettings` | [13](./13-biomarkers-prefs-estimation.md) `schedule`, `program`, `exercise` | ✓ |
| §3.5 meditations | `programData.meditations` | [03](./03-program-data.md), [19](./19-mind-meditation.md) | ✓ |
| Mind Map tool | `mind-map`, `identity-loops` | [19](./19-mind-meditation.md) | ✓ (audit gap filled) |
| §5 top-level | `Recipes`, `biomarkers`, `classes`, … | [12](./12-global-catalogs.md), [17](./17-community-hub.md) | ✓ member read surfaces |
| §5 | `paidAccounts`, billing, `integration_config` | — | **out of scope (cloud)** |
| Journal | `MainJournal`, `dailyJournalReview` | [18](./18-user-utilities.md) | ✓ |
| `meditation_audio_data` | global tracks | [19](./19-mind-meditation.md) `catalog_meditation_tracks` | ✓ |
| V2 Daily insights | `dailySummary` | [03](./03-program-data.md) `program_days.v2_insights` | ✓ |
| Your Friends | `circle_groups` + subcols | [22](./22-your-friends.md) | ✓ |
| Smart Pantry | `pantry`, `shoppingList`, `shopList`, `mealPrepSessions` | [23](./23-pantry-meal-prep.md) | ✓ |
| `MainProtocols` | protocols tool library | — | **skip** |

---
| # | Firestore path | File | Status |
|---|----------------|------|--------|
| 01 | `users` + `records` → **`records`** | [01-users-root.md](./01-users-root.md) | **Draft v3** |
| 02 | Intake quiz → records screening | [02-intake-quiz-records-screening.md](./02-intake-quiz-records-screening.md) | **Draft** |
| — | `cloudAppSave/1`, `protocolCustom` | — | **Skip** (deprecated) |
| 03 | **Unified program day** | [03-program-data.md](./03-program-data.md) | **Draft v7** |
| 04 | `goals/{goalId}` | — | **Ref in 03 §8** (template; daily state on program day) |
| 05 | `supplementPlan/{id}` | — | **Ref in 03 §7** (template; daily state on program day) |
| 06 | `task_completions` | — | **Folded into 03** |
| 07 | `foodEntries` | [07-food-entries.md](./07-food-entries.md) | **Draft v2** (full compliance + nutrients) |
| 08 | `sleepLog` | [08-sleep-log.md](./08-sleep-log.md) | **Draft v5** (raw / normalized / calculated) |
| 09 | `dietValues` + prefs + diet domain map | [09-diet-targets.md](./09-diet-targets.md) | **Draft v2** |
| 10 | `fasting/current_state`, sessions | [10-fasting.md](./10-fasting.md) | **Draft v2** |
| 11 | `basePlan*` (unified day plan), workout logs | [11-exercise-workouts.md](./11-exercise-workouts.md) | **Draft v3** |
| 12 | Global `Recipes` + exercise catalogs | [12-global-catalogs.md](./12-global-catalogs.md) | **Draft v1** |
| 13 | Biomarkers, estimation workflow, universal prefs | [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md) | **Draft v2** |
| 14 | Unified health markers (estimated + tracked) | [14-health-markers-unified.md](./14-health-markers-unified.md) | **Draft v2** |
| 15 | Lab uploads + file-backed actuals | [15-lab-documents.md](./15-lab-documents.md) | **Draft v1** |
| 16 | Coach hub (assignments, recs, notes) | [16-coach-hub.md](./16-coach-hub.md) | **Draft v1** |
| 17 | Community hub (feed + calendar + inbox) | [17-community-hub.md](./17-community-hub.md) | **Draft v1** |
| 18 | User utilities (journal, referrals, prefs branch) | [18-user-utilities.md](./18-user-utilities.md) | **Draft v1** |
| 19 | Mind map, identity loops, meditation | [19-mind-meditation.md](./19-mind-meditation.md) | **Draft v1** |
| 20 | AI coach chat (`aiCoach`) | [20-ai-coach-chat.md](./20-ai-coach-chat.md) | **Draft v1** |
| 21 | Cycle tracker | [21-cycle-tracker.md](./21-cycle-tracker.md) | **Draft v1** |
| 22 | Your Friends (`circle_groups`) | [22-your-friends.md](./22-your-friends.md) | **Draft v1** |
| 23 | Pantry, shopping lists, meal prep | [23-pantry-meal-prep.md](./23-pantry-meal-prep.md) | **Draft v1** |
| — | **Per-line audit embedded in each SQL doc** | [FIRESTORE-CODE-AUDIT.md](./FIRESTORE-CODE-AUDIT.md) | `#code-audit` section in 01–23 |
| — | **Caching infrastructure** | [CACHING-INFRA.md](./CACHING-INFRA.md) | L0–L4 tiers |
| — | **Local encrypted SQLite guide** | [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md) | Double encryption + cutover |
| — | **SQL audit (cross-cutting)** | [SQL-AUDIT.md](./SQL-AUDIT.md) | Required before implement |

**03 = daily completion ledger:** schedule + goal/supplement rows + all completion/progress + **`v2_insights`** for V2 Daily cards. **Templates** (`goals`, `supplement_plan`) hold definitions only.

**Source:** `f:\downloads\Codebase Audit 1.md`
