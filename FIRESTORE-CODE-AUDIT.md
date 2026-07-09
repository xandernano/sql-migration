# Firestore → SQL code audit (member scope)

Per-line audit for every in-scope Firestore reference in `lib/`:
**code snippet → SQL query → Dart repository → cache tier → efficiency notes.**

Aligned 1:1 with SQL proposal docs `01`–`23` in this folder.

## Regenerate (full codebase scan)

```bash
python scripts/firestore_migration_audit.py
python scripts/firestore_audit_to_markdown.py
python scripts/firestore_schema_registry.py
```

## Guides

| Doc | Purpose |
|-----|---------|
| [CACHING-INFRA.md](./CACHING-INFRA.md) | L0–L4 cache tiers + `MemberCacheCoordinator` |
| [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md) | SQLCipher + per-user DEK |
| [_audit_raw.json](./_audit_raw.json) | Machine-readable hit list |

## Audit files (23 SQL docs)

| # | SQL proposal | Audit file | Lines | Files |
|---|--------------|------------|------:|------:|
| 01 | [01-users-root.md](./01-users-root.md) | [audit/01-users-root.md](./audit/01-users-root.md) | 662 | 135 |
| 02 | [02-intake-quiz-records-screening.md](./02-intake-quiz-records-screening.md) | [audit/02-intake-quiz-records-screening.md](./audit/02-intake-quiz-records-screening.md) | 140 | 22 |
| 03 | [03-program-data.md](./03-program-data.md) | [audit/03-program-data.md](./audit/03-program-data.md) | 127 | 16 |
| 04 | [04-goals-template.md](./04-goals-template.md) | [audit/04-goals-template.md](./audit/04-goals-template.md) | 0 | 0 | _(stub → 03)_
| 05 | [05-supplement-plan.md](./05-supplement-plan.md) | [audit/05-supplement-plan.md](./audit/05-supplement-plan.md) | 0 | 0 | _(stub → 03)_
| 06 | [06-task-completions.md](./06-task-completions.md) | [audit/06-task-completions.md](./audit/06-task-completions.md) | 0 | 0 | _(stub → 03)_
| 07 | [07-food-entries.md](./07-food-entries.md) | [audit/07-food-entries.md](./audit/07-food-entries.md) | 25 | 10 |
| 08 | [08-sleep-log.md](./08-sleep-log.md) | [audit/08-sleep-log.md](./audit/08-sleep-log.md) | 31 | 6 |
| 09 | [09-diet-targets.md](./09-diet-targets.md) | [audit/09-diet-targets.md](./audit/09-diet-targets.md) | 546 | 13 |
| 10 | [10-fasting.md](./10-fasting.md) | [audit/10-fasting.md](./audit/10-fasting.md) | 37 | 3 |
| 11 | [11-exercise-workouts.md](./11-exercise-workouts.md) | [audit/11-exercise-workouts.md](./audit/11-exercise-workouts.md) | 1300 | 49 |
| 12 | [12-global-catalogs.md](./12-global-catalogs.md) | [audit/12-global-catalogs.md](./audit/12-global-catalogs.md) | 19 | 9 |
| 13 | [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md) | [audit/13-biomarkers-prefs-estimation.md](./audit/13-biomarkers-prefs-estimation.md) | 240 | 21 |
| 14 | [14-health-markers-unified.md](./14-health-markers-unified.md) | [audit/14-health-markers-unified.md](./audit/14-health-markers-unified.md) | 119 | 9 |
| 15 | [15-lab-documents.md](./15-lab-documents.md) | [audit/15-lab-documents.md](./audit/15-lab-documents.md) | 105 | 7 |
| 16 | [16-coach-hub.md](./16-coach-hub.md) | [audit/16-coach-hub.md](./audit/16-coach-hub.md) | 76 | 9 |
| 17 | [17-community-hub.md](./17-community-hub.md) | [audit/17-community-hub.md](./audit/17-community-hub.md) | 71 | 16 |
| 18 | [18-user-utilities.md](./18-user-utilities.md) | [audit/18-user-utilities.md](./audit/18-user-utilities.md) | 183 | 18 |
| 19 | [19-mind-meditation.md](./19-mind-meditation.md) | [audit/19-mind-meditation.md](./audit/19-mind-meditation.md) | 96 | 19 |
| 20 | [20-ai-coach-chat.md](./20-ai-coach-chat.md) | [audit/20-ai-coach-chat.md](./audit/20-ai-coach-chat.md) | 102 | 9 |
| 21 | [21-cycle-tracker.md](./21-cycle-tracker.md) | [audit/21-cycle-tracker.md](./audit/21-cycle-tracker.md) | 80 | 11 |
| 22 | [22-your-friends.md](./22-your-friends.md) | [audit/22-your-friends.md](./audit/22-your-friends.md) | 51 | 7 |
| 23 | [23-pantry-meal-prep.md](./23-pantry-meal-prep.md) | [audit/23-pantry-meal-prep.md](./audit/23-pantry-meal-prep.md) | 74 | 13 |

**Total annotated lines:** 4084

## Swap checklist (every line)

1. Inject repository — no raw `FirebaseFirestore.instance` in widgets
2. `.snapshots()` → repo `watch*` (L2 Drift)
3. `.get()` / `query*Once` → repo `get*` or watch `.first`
4. `.set/.update` → repo upsert inside transaction when >1 table
5. Always filter `record_id` (= Firebase uid)
6. Apply cache tier from each line's **Cache** row

## Out of scope

Billing, business admin, `MainProtocols`, `SuperTracker/active`, `integration_config`.

## Schema record registry (generated)

FlutterFlow `*_record.dart` classes — canonical collection paths under `users/{uid}/` unless noted.

| Record file | Collection | Query helpers in `backend.dart` |
|-------------|------------|--------------------------------|
| `ai_coach_record.dart` | `aiCoach` | `queryAiCoachRecord`, `AiCoachRecord.collection` |
| `biomarker_actual_record.dart` | `biomarker_actual` | `queryBiomarkerActualRecord`, `BiomarkerActualRecord.collection` |
| `cloud_app_save_record.dart` | `cloudAppSave` | `queryCloudAppSaveRecord`, `CloudAppSaveRecord.collection` |
| `cycle_settings_record.dart` | `cycle_settings` | `queryCycleSettingsRecord`, `CycleSettingsRecord.collection` |
| `daily_journal_review_record.dart` | `dailyJournalReview` | `queryDailyJournalReviewRecord`, `DailyJournalReviewRecord.collection` |
| `diet_exercise_updates_record.dart` | `dietExerciseUpdates` | `queryDietExerciseUpdatesRecord`, `DietExerciseUpdatesRecord.collection` |
| `diet_values_record.dart` | `dietValues` | `queryDietValuesRecord`, `DietValuesRecord.collection` |
| `goals_record.dart` | `goals` | `queryGoalsRecord`, `GoalsRecord.collection` |
| `lab_upload_record.dart` | `labs` | `queryLabUploadRecord`, `LabUploadRecord.collection` |
| `main_journal_record.dart` | `MainJournal` | `queryMainJournalRecord`, `MainJournalRecord.collection` |
| `meditation_audio_data_record.dart` | `meditation_audio_data` | `queryMeditationAudioDataRecord`, `MeditationAudioDataRecord.collection` |
| `recommended_lab_record.dart` | `recommended_labs` | `queryRecommendedLabRecord`, `RecommendedLabRecord.collection` |
| `records_record.dart` | `records` | `queryRecordsRecord`, `RecordsRecord.collection` |
| `sleep_log_record.dart` | `sleepLog` | `querySleepLogRecord`, `SleepLogRecord.collection` |
| `user_biomarkers_record.dart` | `user_biomarkers` | `queryUserBiomarkersRecord`, `UserBiomarkersRecord.collection` |
| `users_record.dart` | `users` | `queryUsersRecord`, `UsersRecord.collection` |

Regenerate: `python scripts/firestore_schema_registry.py`
