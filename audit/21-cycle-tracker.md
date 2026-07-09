# Code audit mirror — 21-cycle-tracker.md

Canonical copy embedded in [21-cycle-tracker.md](./21-cycle-tracker.md).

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
