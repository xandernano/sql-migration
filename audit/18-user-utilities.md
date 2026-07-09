# Code audit mirror — 18-user-utilities.md

Canonical copy embedded in [18-user-utilities.md](./18-user-utilities.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `18-utilities`

- **SQL target:** `journal_days, user_preferences, records.referral`
- **Repository:** `JournalRepository + UserPreferencesRepository + ReferralsRepository`
- **References:** 183 lines in 18 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM journal_days WHERE record_id = ? AND plan_date = ?
```

**Write:**
```sql
INSERT OR REPLACE journal_days ...; UPDATE records SET referral_json = ?
```

**Dart watch:** `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')`  
**Dart write:** `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)`  
**Cache (read):** L2; MainJournal cycleData → cycle_days (21) not journal  
**Cache (write):** L2; encrypt journal body column (Layer 2 crypto)

**Efficiency:** cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map.

#### `lib/backend/backend.dart`

#### Line 8285 — `stream`

```dart
/// Functions to query CloudAppSaveRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8286 — `stream`

```dart
Future<int> queryCloudAppSaveRecordCount({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8292 — `stream`

```dart
CloudAppSaveRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8297 — `stream`

```dart
Stream<List<CloudAppSaveRecord>> queryCloudAppSaveRecord({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8304 — `stream`

```dart
CloudAppSaveRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8305 — `stream`

```dart
CloudAppSaveRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8311 — `reference`

```dart
Future<List<CloudAppSaveRecord>> queryCloudAppSaveRecordOnce({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8318 — `collection_ref`

```dart
CloudAppSaveRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8319 — `reference`

```dart
CloudAppSaveRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8324 — `reference`

```dart
Future<FFFirestorePage<CloudAppSaveRecord>> queryCloudAppSaveRecordPage({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8330 — `reference`

```dart
required PagingController<DocumentSnapshot?, CloudAppSaveRecord> controller,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8334 — `collection_ref`

```dart
CloudAppSaveRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8335 — `reference`

```dart
CloudAppSaveRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 8347 — `reference`

```dart
(page.dataStream)?.listen((List<CloudAppSaveRecord> data) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10075 — `stream`

```dart
/// Functions to query JournalEntriesRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10076 — `stream`

```dart
Future<int> queryJournalEntriesRecordCount({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10082 — `stream`

```dart
JournalEntriesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10087 — `stream`

```dart
Stream<List<JournalEntriesRecord>> queryJournalEntriesRecord({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10094 — `stream`

```dart
JournalEntriesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10095 — `stream`

```dart
JournalEntriesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10101 — `reference`

```dart
Future<List<JournalEntriesRecord>> queryJournalEntriesRecordOnce({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10108 — `collection_ref`

```dart
JournalEntriesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10109 — `reference`

```dart
JournalEntriesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10114 — `reference`

```dart
Future<FFFirestorePage<JournalEntriesRecord>> queryJournalEntriesRecordPage({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10120 — `reference`

```dart
required PagingController<DocumentSnapshot?, JournalEntriesRecord> controller,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10124 — `collection_ref`

```dart
JournalEntriesRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10125 — `reference`

```dart
JournalEntriesRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 10137 — `reference`

```dart
(page.dataStream)?.listen((List<JournalEntriesRecord> data) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11449 — `stream`

```dart
/// Functions to query MainJournalRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11450 — `stream`

```dart
Future<int> queryMainJournalRecordCount({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11456 — `stream`

```dart
MainJournalRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11461 — `stream`

```dart
Stream<List<MainJournalRecord>> queryMainJournalRecord({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11468 — `stream`

```dart
MainJournalRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11469 — `stream`

```dart
MainJournalRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11475 — `reference`

```dart
Future<List<MainJournalRecord>> queryMainJournalRecordOnce({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11482 — `collection_ref`

```dart
MainJournalRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11483 — `reference`

```dart
MainJournalRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11488 — `reference`

```dart
Future<FFFirestorePage<MainJournalRecord>> queryMainJournalRecordPage({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11494 — `reference`

```dart
required PagingController<DocumentSnapshot?, MainJournalRecord> controller,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11498 — `collection_ref`

```dart
MainJournalRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11499 — `reference`

```dart
MainJournalRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11511 — `reference`

```dart
(page.dataStream)?.listen((List<MainJournalRecord> data) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13658 — `stream`

```dart
/// Functions to query DailyJournalReviewRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13659 — `stream`

```dart
Future<int> queryDailyJournalReviewRecordCount({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13665 — `stream`

```dart
DailyJournalReviewRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13670 — `stream`

```dart
Stream<List<DailyJournalReviewRecord>> queryDailyJournalReviewRecord({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13677 — `stream`

```dart
DailyJournalReviewRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13678 — `stream`

```dart
DailyJournalReviewRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13684 — `reference`

```dart
Future<List<DailyJournalReviewRecord>> queryDailyJournalReviewRecordOnce({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13691 — `collection_ref`

```dart
DailyJournalReviewRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13692 — `reference`

```dart
DailyJournalReviewRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13697 — `reference`

```dart
Future<FFFirestorePage<DailyJournalReviewRecord>>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13698 — `reference`

```dart
queryDailyJournalReviewRecordPage({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13704 — `reference`

```dart
required PagingController<DocumentSnapshot?, DailyJournalReviewRecord>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13709 — `collection_ref`

```dart
DailyJournalReviewRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13710 — `reference`

```dart
DailyJournalReviewRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 13722 — `reference`

```dart
?.listen((List<DailyJournalReviewRecord> data) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/schema/cloud_app_save_record.dart`

#### Line 10 — `reference`

```dart
class CloudAppSaveRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11 — `reference`

```dart
CloudAppSaveRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 346 — `stream`

```dart
? parent.collection('cloudAppSave')
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 350 — `stream`

```dart
parent.collection('cloudAppSave').doc(id);
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 352 — `stream`

```dart
static Stream<CloudAppSaveRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 353 — `stream`

```dart
ref.snapshots().map((s) => CloudAppSaveRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 355 — `stream`

```dart
static Future<CloudAppSaveRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 356 — `stream`

```dart
ref.get().then((s) => CloudAppSaveRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 358 — `stream`

```dart
static CloudAppSaveRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 359 — `stream`

```dart
CloudAppSaveRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 364 — `stream`

```dart
static CloudAppSaveRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 368 — `reference`

```dart
CloudAppSaveRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 372 — `reference`

```dart
'CloudAppSaveRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 379 — `reference`

```dart
other is CloudAppSaveRecord &&
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 383 — `schema_helper`

```dart
Map<String, dynamic> createCloudAppSaveRecordData({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `Schema glue only — wire `JournalRepository + UserPreferencesRepository + ReferralsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 499 — `reference`

```dart
class CloudAppSaveRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 500 — `reference`

```dart
implements Equality<CloudAppSaveRecord> {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 501 — `reference`

```dart
const CloudAppSaveRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 504 — `reference`

```dart
bool equals(CloudAppSaveRecord? e1, CloudAppSaveRecord? e2) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 561 — `reference`

```dart
int hash(CloudAppSaveRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 618 — `reference`

```dart
bool isValidKey(Object? o) => o is CloudAppSaveRecord;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/schema/daily_journal_review_record.dart`

#### Line 10 — `reference`

```dart
class DailyJournalReviewRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11 — `reference`

```dart
DailyJournalReviewRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 85 — `stream`

```dart
? parent.collection('dailyJournalReview')
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 89 — `stream`

```dart
parent.collection('dailyJournalReview').doc(id);
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 91 — `stream`

```dart
static Stream<DailyJournalReviewRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 92 — `stream`

```dart
ref.snapshots().map((s) => DailyJournalReviewRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 94 — `stream`

```dart
static Future<DailyJournalReviewRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 96 — `stream`

```dart
ref.get().then((s) => DailyJournalReviewRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 98 — `stream`

```dart
static DailyJournalReviewRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 99 — `stream`

```dart
DailyJournalReviewRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 104 — `get`

```dart
static DailyJournalReviewRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal; prefer watch over repeated get() |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 108 — `reference`

```dart
DailyJournalReviewRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 112 — `reference`

```dart
'DailyJournalReviewRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 119 — `reference`

```dart
other is DailyJournalReviewRecord &&
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 123 — `schema_helper`

```dart
Map<String, dynamic> createDailyJournalReviewRecordData({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `Schema glue only — wire `JournalRepository + UserPreferencesRepository + ReferralsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 135 — `reference`

```dart
class DailyJournalReviewRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 136 — `reference`

```dart
implements Equality<DailyJournalReviewRecord> {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 137 — `reference`

```dart
const DailyJournalReviewRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 140 — `reference`

```dart
bool equals(DailyJournalReviewRecord? e1, DailyJournalReviewRecord? e2) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 155 — `reference`

```dart
int hash(DailyJournalReviewRecord? e) => const ListEquality().hash([
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 169 — `reference`

```dart
bool isValidKey(Object? o) => o is DailyJournalReviewRecord;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/schema/journal_entries_record.dart`

#### Line 10 — `reference`

```dart
class JournalEntriesRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 11 — `reference`

```dart
JournalEntriesRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 37 — `stream`

```dart
static Stream<JournalEntriesRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 38 — `stream`

```dart
ref.snapshots().map((s) => JournalEntriesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 40 — `stream`

```dart
static Future<JournalEntriesRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 41 — `stream`

```dart
ref.get().then((s) => JournalEntriesRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 43 — `stream`

```dart
static JournalEntriesRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 44 — `stream`

```dart
JournalEntriesRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 49 — `stream`

```dart
static JournalEntriesRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 53 — `reference`

```dart
JournalEntriesRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 57 — `reference`

```dart
'JournalEntriesRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 64 — `reference`

```dart
other is JournalEntriesRecord &&
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 68 — `schema_helper`

```dart
Map<String, dynamic> createJournalEntriesRecordData({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `Schema glue only — wire `JournalRepository + UserPreferencesRepository + ReferralsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 80 — `reference`

```dart
class JournalEntriesRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 81 — `reference`

```dart
implements Equality<JournalEntriesRecord> {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 82 — `reference`

```dart
const JournalEntriesRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 85 — `reference`

```dart
bool equals(JournalEntriesRecord? e1, JournalEntriesRecord? e2) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 90 — `reference`

```dart
int hash(JournalEntriesRecord? e) => const ListEquality().hash([e?.date]);
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 93 — `reference`

```dart
bool isValidKey(Object? o) => o is JournalEntriesRecord;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/schema/main_journal_record.dart`

#### Line 11 — `reference`

```dart
class MainJournalRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 12 — `reference`

```dart
MainJournalRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 56 — `stream`

```dart
? parent.collection('MainJournal')
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 60 — `stream`

```dart
parent.collection('MainJournal').doc(id);
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 62 — `stream`

```dart
static Stream<MainJournalRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 63 — `stream`

```dart
ref.snapshots().map((s) => MainJournalRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 65 — `stream`

```dart
static Future<MainJournalRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 66 — `stream`

```dart
ref.get().then((s) => MainJournalRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 68 — `stream`

```dart
static MainJournalRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 69 — `stream`

```dart
MainJournalRecord._(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 74 — `stream`

```dart
static MainJournalRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 78 — `reference`

```dart
MainJournalRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 82 — `reference`

```dart
'MainJournalRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 89 — `reference`

```dart
other is MainJournalRecord &&
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 93 — `schema_helper`

```dart
Map<String, dynamic> createMainJournalRecordData({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `Schema glue only — wire `JournalRepository + UserPreferencesRepository + ReferralsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 113 — `reference`

```dart
class MainJournalRecordDocumentEquality implements Equality<MainJournalRecord> {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 114 — `reference`

```dart
const MainJournalRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 117 — `reference`

```dart
bool equals(MainJournalRecord? e1, MainJournalRecord? e2) {
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 126 — `reference`

```dart
int hash(MainJournalRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 130 — `reference`

```dart
bool isValidKey(Object? o) => o is MainJournalRecord;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/services/business_analytics_metrics_service.dart`

#### Line 37 — `reference`

```dart
final cloudSaves = await queryCloudAppSaveRecordOnce(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/backend/services/journal_cycle_service.dart`

#### Line 21 — `add`

```dart
.collection('MainJournal');
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 69 — `add`

```dart
final col = userRef.collection('MainJournal');
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/custom_code/widgets/employer_kpis_widget.dart`

#### Line 89 — `reference`

```dart
final cloudSaves = await queryCloudAppSaveRecordOnce(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/custom_code/widgets/main_journal.dart`

#### Line 264 — `add`

```dart
.collection('MainJournal');
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 8082 — `stream`

```dart
.collection('referral_signups')
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/custom_code/widgets/referral_share_friends_dialog.dart`

#### Line 502 — `stream`

```dart
.collection('referral_signups')
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/initial/account/log_in/coach_log_in_widget.dart`

#### Line 140 — `set`

```dart
await inviterRef.collection('referral_signups').doc(newUserUid).set({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/initial/account/log_in/log_in_widget.dart`

#### Line 113 — `set`

```dart
await inviterRef.collection('referral_signups').doc(newUserUid).set({
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_main/overview_main_model.dart`

#### Line 28 — `reference`

```dart
CloudAppSaveRecord? cloudGrabData;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 30 — `reference`

```dart
CloudAppSaveRecord? updatedAppStates;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_main/overview_main_widget.dart`

#### Line 79 — `reference`

```dart
_model.cloudGrabData = await queryCloudAppSaveRecordOnce(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 281 — `reference`

```dart
var cloudAppSaveRecordReference = CloudAppSaveRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 285 — `set`

```dart
await cloudAppSaveRecordReference.set(createCloudAppSaveRecordData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.upsertDay(...); prefsRepo.patchUiSeen(...); recordsRepo.updateReferral(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt journal body column (Layer 2 crypto) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 340 — `reference`

```dart
_model.updatedAppStates = CloudAppSaveRecord.getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 341 — `schema_helper`

```dart
createCloudAppSaveRecordData(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `Schema glue only — wire `JournalRepository + UserPreferencesRepository + ReferralsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/program_generation/prog_gen2/prog_gen2_widget.dart`

#### Line 265 — `stream`

```dart
StreamBuilder<List<MainJournalRecord>>(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 266 — `stream`

```dart
stream: queryMainJournalRecord(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 298 — `reference`

```dart
List<MainJournalRecord>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 299 — `reference`

```dart
condenseMainJournalRecordList =
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 305 — `reference`

```dart
final condenseMainJournalRecord =
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 306 — `reference`

```dart
condenseMainJournalRecordList
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 308 — `reference`

```dart
? condenseMainJournalRecordList
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 409 — `reference`

```dart
condenseMainJournalRecord
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 519 — `reference`

```dart
condenseMainJournalRecord
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 629 — `reference`

```dart
condenseMainJournalRecord
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 739 — `reference`

```dart
condenseMainJournalRecord
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/program_generation/prog_gen_review/prog_gen_review_model.dart`

#### Line 17 — `reference`

```dart
DailyJournalReviewRecord? test;
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### `lib/pages/program_generation/prog_gen_review/prog_gen_review_widget.dart`

#### Line 226 — `stream`

```dart
DailyJournalReviewRecord>>(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 228 — `stream`

```dart
queryDailyJournalReviewRecord(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.watchDay(recordId, planDate); prefsRepo.watchSection(recordId, 'utilities')` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 269 — `reference`

```dart
List<DailyJournalReviewRecord>
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 270 — `reference`

```dart
containerDailyJournalReviewRecordList =
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 277 — `reference`

```dart
final containerDailyJournalReviewRecord =
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 278 — `reference`

```dart
containerDailyJournalReviewRecordList
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 280 — `reference`

```dart
? containerDailyJournalReviewRecordList
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 374 — `reference`

```dart
containerDailyJournalReviewRecord
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 433 — `reference`

```dart
containerDailyJournalReviewRecord?.insight.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 506 — `reference`

```dart
containerDailyJournalReviewRecord?.changesMade.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 588 — `reference`

```dart
containerDailyJournalReviewRecord?.button1.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 673 — `reference`

```dart
containerDailyJournalReviewRecord?.button2.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 758 — `reference`

```dart
containerDailyJournalReviewRecord?.button3.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 821 — `reference`

```dart
containerDailyJournalReviewRecord?.response1.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 880 — `reference`

```dart
containerDailyJournalReviewRecord?.response2.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 939 — `reference`

```dart
containerDailyJournalReviewRecord?.response3.elementAtOrNull(_model.index),
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |

#### Line 1108 — `reference`

```dart
await queryDailyJournalReviewRecordOnce(
```

| | |
|---|---|
| **Repository** | `JournalRepository + UserPreferencesRepository + ReferralsRepository` |
| **SQL tables** | `journal_days, user_preferences, records.referral` |
| **Dart swap** | `journalRepo.getDay(...); recordsRepo.getReferral(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; MainJournal cycleData → cycle_days (21) not journal |
| **Efficiency** | cloudAppSave firstSub* → user_preferences.sections.utilities.ui_seen map. |
