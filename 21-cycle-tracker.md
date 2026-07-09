# SQL Migration Proposal — Collection 21: Cycle tracker

**Source audit:** Codebase Audit 1 §2b B11 (`cycle_settings/default`); **gap:** daily logs live in `MainJournal.cycleData`, not in prior SQL docs  
**Status:** Draft v1  
**Related:** [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md), [14-health-markers-unified.md](./14-health-markers-unified.md), [18-user-utilities.md](./18-user-utilities.md)

---

## 0. Scope

| Legacy | SQL |
|--------|-----|
| `users/{uid}/cycle_settings/default` | Split: **`user_preferences.sections.cycle`** (prefs) + **`cycle_profile`** (prediction state) |
| `MainJournal.cycleData` | **`cycle_days`** — daily period / BBT / mood log |
| `MainJournal.symptomLog` (cycle tool overlap) | **`cycle_days.symptoms[]`** or [18](./18-user-utilities.md) `journal_days.symptoms` |
| Phase-adjusted biomarker estimates | App reads `cycle_profile` + `cycle_days` → multipliers on [14](./14-health-markers-unified.md) `k: estimated` |

**Not prefs:** `last_period_start`, `cycle_lengths[]` — operational; they change when user logs a period.

---

## 1. Three-layer model

```text
user_preferences.sections.cycle   ← UI prefs, reminders, linked markers, intro done
cycle_profile                     ← 1 row/member — lengths, last period, life-stage prediction inputs
cycle_days                        ← 1 row/day — what happened that date (flow, BBT, mood)
```

---

## 2. Full JSON — `user_preferences.sections.cycle` (prefs only)

```json
{
  "sections": {
    "cycle": {
      "enabled": true,
      "intro_quiz_completed": true,
      "life_stage": "reproductive",
      "contraception_mode": false,
      "hormonal_contraceptive": false,
      "bbt_unit": "celsius",
      "reminder": {
        "enabled": true,
        "time": "08:00"
      },
      "linked_markers": ["estradiol", "progesterone", "lh", "bbt"],
      "show_fertile_window": true,
      "calendar_default_view": "month"
    }
  }
}
```

From Cycle Tracker settings sheet + intro quiz **preference** fields. Updates when user changes settings.

---

## 3. Full JSON — `cycle_profile` (operational / prediction)

One row per `record_id`. Updated when user logs period start, completes intro quiz, or app recalculates averages.

```json
{
  "record_id": "rec_abc123",
  "last_period_start": "2026-06-01T00:00:00.000Z",
  "last_period_date": "2026-06-01T00:00:00.000Z",
  "average_cycle_length": 28,
  "average_luteal_length": 14,
  "typical_flow_days": 5,
  "cycle_lengths": [28, 29, 27, 28],
  "menopause_confirmed_date": null,
  "updated_at": "2026-06-25T08:00:00.000Z"
}
```

**On period log:** app sets `last_period_start`, appends to `cycle_lengths`, may refresh `average_cycle_length`.

**Phase / fertile window:** computed at read time via `CycleService` logic from profile + [§5](#5-full-json--cycle_days-daily-log) — not stored redundantly.

---

## 4. Full JSON — `cycle_days` (daily log)

**PK:** `(record_id, plan_date)` — replaces `MainJournal` docs keyed by `timestamp: "ww: YYYY-MM-DD"`.

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",

  "period": true,
  "flow_level": "medium",
  "mood": "low",
  "energy": "tired",
  "bbt": 36.55,

  "symptoms": [
    { "id": "cramps", "severity": 6, "notes": "Morning only" },
    { "id": "bloating", "severity": 4, "notes": null }
  ],

  "logged_at": "2026-06-25T09:00:00.000Z",
  "updated_at": "2026-06-25T09:00:00.000Z"
}
```

**Non-period day:**

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-20",
  "period": false,
  "flow_level": null,
  "mood": "good",
  "energy": "high",
  "bbt": 36.42,
  "symptoms": [],
  "logged_at": "2026-06-20T07:30:00.000Z",
  "updated_at": "2026-06-20T07:30:00.000Z"
}
```

| Legacy `cycleData` | New |
|--------------------|-----|
| `period` | `period` |
| `flowLevel` | `flow_level` |
| `mood`, `energy`, `bbt` | same (snake_case) |
| nested symptoms | `symptoms[]` |

When user marks period on calendar → update `cycle_days` **and** may update `cycle_profile.last_period_start` if new cycle start.

---

## 5. Biomarker linkage ([14](./14-health-markers-unified.md))

For markers in `sections.cycle.linked_markers`, estimated readings may carry:

```json
{
  "k": "estimated",
  "v": 42.5,
  "at": "2026-06-25T07:15:00Z",
  "cycle": {
    "cycle_day": 25,
    "phase": "luteal",
    "multiplier": 0.95
  }
}
```

Multiplier from `CycleBiomarkerAdjuster` at display/estimate time — not a separate Firestore collection.

---

## 6. SQL DDL

```sql
CREATE TABLE cycle_profile (
  record_id               TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  last_period_start       TEXT,
  last_period_date        TEXT,
  average_cycle_length    INTEGER NOT NULL DEFAULT 28,
  average_luteal_length   INTEGER NOT NULL DEFAULT 14,
  typical_flow_days       INTEGER NOT NULL DEFAULT 5,
  cycle_lengths           TEXT NOT NULL DEFAULT '[]',
  menopause_confirmed_date TEXT,
  updated_at              TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE cycle_days (
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date     TEXT NOT NULL,
  period        INTEGER NOT NULL DEFAULT 0,
  flow_level    TEXT,
  mood          TEXT,
  energy        TEXT,
  bbt           REAL,
  symptoms      TEXT NOT NULL DEFAULT '[]',
  logged_at     TEXT,
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);

CREATE INDEX idx_cycle_days_period ON cycle_days (record_id, plan_date DESC)
  WHERE period = 1;
```

---

## 7. Legacy import

| Legacy | Target |
|--------|--------|
| `cycle_settings/default` | Split fields → `sections.cycle` vs `cycle_profile` (see table below) |
| `MainJournal` + `cycleData` | `cycle_days` for matching `plan_date` |
| `MainJournal.symptomLog` | `journal_days.symptoms` [18] or `cycle_days.symptoms` if logged from cycle UI |

| Field | Prefs | Profile |
|-------|-------|---------|
| `life_stage` | ✓ | mirror on profile optional for query |
| `contraception_mode`, `hormonal_contraceptive` | ✓ | — |
| `bbt_unit`, `reminder_*`, `linked_biomarkers` | ✓ | — |
| `last_period_start`, `last_period_date` | — | ✓ |
| `average_cycle_length`, `average_luteal_length`, `typical_flow_days` | — | ✓ |
| `cycle_lengths`, `menopause_confirmed_date` | — | ✓ |

---

## 8. Cross-links

| Doc | Link |
|-----|------|
| [13](./13-biomarkers-prefs-estimation.md) | `sections.cycle` prefs |
| [18](./18-user-utilities.md) | `journal_days` freeform — not cycle daily log |
| [02](./02-intake-quiz-records-screening.md) | `demographics.sex_at_birth` gates cycle tool visibility |

---

## 9. SQL audit

| Issue | Fix |
|-------|-----|
| Cycle only under `utilities.cycle` stub | Dedicated profile + daily tables |
| Daily data hidden in `MainJournal` | `cycle_days` |
| Settings mixed with last period | Prefs vs `cycle_profile` split |
| Audit §B11 incomplete | Full cycle tracker path documented |

---

*End of collection 21 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `21-cycle`

- **SQL target:** `cycle_profile, cycle_days`
- **Repository:** `CycleRepository`
- **References:** 80 lines in 11 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM cycle_profile WHERE record_id = ?; SELECT * FROM cycle_days WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT OR REPLACE cycle_days ...
```

**Dart watch:** `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)`  
**Dart write:** `cycleRepo.logDay(...); cycleRepo.updateProfile(...)`  
**Cache (read):** L2  
**Cache (write):** L2

**Efficiency:** cycle_settings/default → cycle_profile + prefs section split.

#### `lib/backend/schema/cycle_settings_record.dart`

#### Line 8 — `reference`

```dart
class CycleSettingsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 9 — `reference`

```dart
CycleSettingsRecord._(
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 104 — `get`

```dart
static Future<CycleSettingsRecord?> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 107 — `get`

```dart
return snap.exists ? CycleSettingsRecord.fromSnapshot(snap) : null;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 110 — `get`

```dart
static CycleSettingsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 111 — `get`

```dart
CycleSettingsRecord._(
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 118 — `schema_helper`

```dart
Map<String, dynamic> createCycleSettingsRecordData({
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `Schema glue only — wire `CycleRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/backend/services/cycle_service.dart`

#### Line 11 — `reference`

```dart
final _journalCycle = JournalCycleService();
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 77 — `get`

```dart
// --- Spec API (CycleSettingsRecord-based) ---
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 82 — `get`

```dart
Future<CycleSettingsRecord?> getCycleSettings(
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 85 — `get`

```dart
final ref = CycleSettingsRecord.createDoc(userRef, _defaultDocId);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 86 — `get`

```dart
return CycleSettingsRecord.getDocumentOnce(ref);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 94 — `get`

```dart
final ref = CycleSettingsRecord.createDoc(userRef, _defaultDocId);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 100 — `reference`

```dart
CycleSettingsRecord settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 111 — `reference`

```dart
int? getOvulationDayFromSettings(CycleSettingsRecord settings) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 119 — `reference`

```dart
CycleSettingsRecord settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 127 — `reference`

```dart
DateTime? getNextPeriodStartFromSettings(CycleSettingsRecord settings) =>
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 141 — `reference`

```dart
/// Check if date is a period day from MainJournal cycleData.
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 153 — `add`

```dart
final settingsRef = CycleSettingsRecord.collection(userRef).doc('default');
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.logDay(...); cycleRepo.updateProfile(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 177 — `reference`

```dart
CycleSettingsRecord? settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 186 — `reference`

```dart
bool isIrregular(CycleSettingsRecord? settings) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 203 — `reference`

```dart
int getEffectiveCycleLength(CycleSettingsRecord settings) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 222 — `reference`

```dart
int getPredictionWindowDays(CycleSettingsRecord? settings) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 237 — `reference`

```dart
CycleSettingsRecord? settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 246 — `reference`

```dart
bool shouldApplyPhaseLogic(CycleSettingsRecord? settings) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/backend/services/journal_cycle_service.dart`

#### Line 3 — `reference`

```dart
/// Shared MainJournal + cycleData access. Date key format: "ww: YYYY-MM-DD".
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 4 — `reference`

```dart
class JournalCycleService {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 5 — `reference`

```dart
JournalCycleService._();
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 6 — `reference`

```dart
static final JournalCycleService _instance = JournalCycleService._();
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 7 — `reference`

```dart
factory JournalCycleService() => _instance;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 39 — `reference`

```dart
/// Read cycleData for date.
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 49 — `reference`

```dart
final raw = data['cycleData'] as Map<String, dynamic>? ?? {};
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 53 — `reference`

```dart
/// Merge cycleData into MainJournal doc for date.
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 57 — `reference`

```dart
Map<String, dynamic> cycleData,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 60 — `set`

```dart
await ref.set({'cycleData': cycleData}, SetOptions(merge: true));
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.logDay(...); cycleRepo.updateProfile(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 82 — `stream`

```dart
/// Merge cycleData into MainJournal for date (userRef-based).
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 86 — `stream`

```dart
Map<String, dynamic> cycleData,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 89 — `stream`

```dart
await ref.set({'cycleData': cycleData}, SetOptions(merge: true));
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 92 — `stream`

```dart
/// Stream cycleData for date.
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 109 — `reference`

```dart
final raw = data['cycleData'] as Map<String, dynamic>? ?? {};
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/custom_code/widgets/coach_cycle_view.dart`

#### Line 10 — `reference`

```dart
/// Read-only coach cycle view. Uses CycleService, JournalCycleService,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 11 — `reference`

```dart
/// CycleSettingsRecord, MainJournal cycleData. No edit controls.
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 38 — `reference`

```dart
final _journalCycle = JournalCycleService();
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 39 — `reference`

```dart
CycleSettingsRecord? _settings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 40 — `reference`

```dart
Map<DateTime, Map<String, dynamic>> _cycleDataByDate = {};
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 84 — `reference`

```dart
_cycleDataByDate = dataByDate;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 236 — `reference`

```dart
if (_cycleDataByDate.containsKey(d)) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 320 — `reference`

```dart
final hasData = _cycleDataByDate.containsKey(d);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 322 — `reference`

```dart
(_cycleDataByDate[d]!['period'] == true ||
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 323 — `reference`

```dart
(_cycleDataByDate[d]!['flowLevel'] as String? ?? '')
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 353 — `reference`

```dart
for (final e in _cycleDataByDate.entries) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 439 — `reference`

```dart
for (final data in _cycleDataByDate.values) {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 566 — `reference`

```dart
if (_cycleDataByDate.isEmpty) return null;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 567 — `reference`

```dart
return _cycleDataByDate.keys.reduce((a, b) => a.isAfter(b) ? a : b);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/custom_code/widgets/health_metrics_widget.dart`

#### Line 4190 — `reference`

```dart
CycleSettingsRecord? _cycleSettings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 4212 — `get`

```dart
CycleSettingsRecord.collection(userRef).doc('default').get(),
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 4220 — `reference`

```dart
? CycleSettingsRecord.fromSnapshot(cycleSnap)
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 6178 — `reference`

```dart
CycleSettingsRecord settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/custom_code/widgets/main_journal.dart`

#### Line 122 — `reference`

```dart
Map<String, dynamic> get cycleData {
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 123 — `reference`

```dart
final raw = _journalData['cycleData'] as Map<String, dynamic>? ?? {};
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_trends_tool_widget.dart`

#### Line 173 — `stream`

```dart
? CycleSettingsRecord.collection(currentUserReference!)
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 178 — `stream`

```dart
CycleSettingsRecord? cycleSettings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 181 — `stream`

```dart
cycleSettings = CycleSettingsRecord.fromSnapshot(snap);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.watchProfile(recordId); cycleRepo.watchDay(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 406 — `reference`

```dart
final CycleSettingsRecord? cycleSettings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 588 — `reference`

```dart
required CycleSettingsRecord? cycleSettings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 745 — `reference`

```dart
CycleSettingsRecord settings,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/tool_comps/cycle_track_tool/cycle_intro_quiz.dart`

#### Line 78 — `collection_ref`

```dart
final ref = CycleSettingsRecord.collection(userRef).doc('default');
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 99 — `schema_helper`

```dart
createCycleSettingsRecordData(
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `Schema glue only — wire `CycleRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/tool_comps/cycle_track_tool/cycle_phase_insights.dart`

#### Line 252 — `reference`

```dart
final CycleSettingsRecord? cycleSettings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/tool_comps/cycle_track_tool/cycle_track_tool_model.dart`

#### Line 10 — `reference`

```dart
Map<String, dynamic> cycleData = {};
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### `lib/tool_comps/cycle_track_tool/cycle_track_tool_widget.dart`

#### Line 11 — `reference`

```dart
/// Cycle Tracker tool — overlay content. Uses CycleService, JournalCycleService,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 29 — `reference`

```dart
final _journalCycle = JournalCycleService();
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 31 — `reference`

```dart
CycleSettingsRecord? _cycleSettings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 61 — `get`

```dart
final settingsRef = CycleSettingsRecord.collection(userRef).doc('default');
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; prefer watch over repeated get() |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 69 — `reference`

```dart
_cycleSettings = CycleSettingsRecord.fromSnapshot(snap);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 79 — `reference`

```dart
_model.cycleData = data;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 99 — `reference`

```dart
..._model.cycleData,
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 107 — `reference`

```dart
if (mounted) setState(() => _model.cycleData = data);
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 409 — `reference`

```dart
_model.cycleData['period'] == true ||
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

#### Line 1038 — `reference`

```dart
final CycleSettingsRecord? settings;
```

| | |
|---|---|
| **Repository** | `CycleRepository` |
| **SQL tables** | `cycle_profile, cycle_days, user_preferences.sections.cycle` |
| **Dart swap** | `cycleRepo.getProfile(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | cycle_settings/default → cycle_profile + prefs section split. |

<!-- END:CODE_AUDIT -->
