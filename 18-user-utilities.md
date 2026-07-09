# SQL Migration Proposal — Collection 18: User utilities (journal, referrals, prefs branch)

**Source audit:** Codebase Audit 1 §5 (misc member utilities)  
**Status:** Draft v1  
**Related:** [01-users-root.md](./01-users-root.md), [13-biomarkers-prefs-estimation.md](./13-biomarkers-prefs-estimation.md), [03-program-data.md](./03-program-data.md)

---

## 0. Scope

Small, scattered member utilities → **three surfaces**, not a dozen Firestore paths.

| Legacy | SQL target |
|--------|------------|
| `MainJournal`, `journal_entries`, `dailyJournalReview` | **`journal_days`** — 1 row / member / day |
| `users/{uid}/referral_signups`, `referredBy`, `referralYearFreeClaim*` | **`records.referral`** — invite code + signup tracker + claim |
| `cycle_settings/default` | **`user_preferences.sections.cycle`** + **`cycle_profile`** + **`cycle_days`** — [21](./21-cycle-tracker.md) |
| `onboarding_progress` | **`user_preferences.sections.utilities.onboarding`** |
| `cloudAppSave/*` (UI flags) | **`user_preferences.sections.utilities.ui_seen`** — grouped, not 80 `firstSub*` columns |
| `cloudAppSave/*` (program counters) | **[03](./03-program-data.md)** `program_hub` — not utilities |
| `claimedRewards` | **`user_preferences.sections.utilities.rewards`** |
| `feedback`, `appUserReports` | **`user_submissions`** — outbound member → staff |
| `check_ins` | **`check_in_log`** — append-only gym visits |
| Top-level `referrals` (clinic/gym pipeline) | **Out of scope** — cloud / business admin only |

**Branch rule:** prefs-shaped misc → **`user_preferences.sections.utilities`**. Identity + invite economics → **`records.referral`**. Time-series writing → **`journal_days`**.

---

## 1. Design principles

1. **Glanceable** — promoted columns on daily tables; nested JSON for detail.
2. **No parallel arrays** — `dailyJournalReview` `button1[]` + `response1[]` → structured `prompts[]`.
3. **Referrals on `records`** — one block: code, who referred you, signups you drove, claim state.
4. **Drop `cloudAppSave` sprawl** — boolean map + program counters moved to correct domain.

---

## 2. `records.referral` (member invite — on root row)

Replaces subcollection `users/{uid}/referral_signups` and flat `referredBy` / claim fields on `users`.

**Invite link:** `https://app…/invite?ref={records.id}` (or short alias in `referral.code`).

### 2a. Full JSON (on `records`)

```json
{
  "id": "rec_abc123",
  "email": "jane@example.com",
  "first_name": "Jane",

  "referral": {
    "code": "rec_abc123",
    "referred_by": "rec_inviter_xyz",
    "referred_at": "2026-06-01T12:00:00.000Z",

    "goal_signups": 5,
    "signups": [
      {
        "record_id": "rec_new_user_1",
        "email": "friend1@example.com",
        "status": "signed_up",
        "at": "2026-06-10T09:00:00.000Z"
      },
      {
        "record_id": "rec_new_user_2",
        "email": "friend2@example.com",
        "status": "signed_up",
        "at": "2026-06-18T14:30:00.000Z"
      }
    ],

    "claim": {
      "requested_at": "2026-06-20T10:00:00.000Z",
      "status": "granted_basic_bypass",
      "signup_count_at_request": 5
    }
  },

  "pay": {
    "bypass": { "basic_until": "2027-06-20T00:00:00.000Z" }
  }
}
```

### 2b. Field map

| Legacy | New |
|--------|-----|
| `users.referredBy` / `records.referredBy` | `referral.referred_by` |
| `users/{inviter}/referral_signups/{newUid}` | append to `referral.signups[]` on **inviter** row |
| `referralYearFreeClaimRequestedAt` | `referral.claim.requested_at` |
| `referralYearFreeClaimStatus` | `referral.claim.status` |
| `referralYearFreeClaimSignupsAtRequest` | `referral.claim.signup_count_at_request` |
| `pay.referral_claim` ([01](./01-users-root.md)) | **Move here** — single source |

**Claim side-effect:** granting year-free basic still writes `pay.bypass.basic_until` — referral block is audit trail only.

### 2c. SQL (column on `records`)

```sql
-- records table already exists; add JSON column if not merged into profile blob
ALTER TABLE records ADD COLUMN referral TEXT NOT NULL DEFAULT '{}';

-- Query inviter progress
SELECT json_array_length(json_extract(referral, '$.signups')) AS signup_count
FROM records WHERE id = ?;
```

**Optional normalized child** (if signups list grows large — unlikely):

```sql
CREATE TABLE referral_signups (
  inviter_id    TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  referred_id   TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  email         TEXT NOT NULL DEFAULT '',
  status        TEXT NOT NULL DEFAULT 'signed_up',
  at            TEXT NOT NULL,
  PRIMARY KEY (inviter_id, referred_id)
);
```

Default: **inline array** on `records.referral` (≤ goal_signups rows, typically &lt; 20).

---

## 3. `user_preferences.sections.utilities` (prefs branch)

Extends [13 §3](./13-biomarkers-prefs-estimation.md). One row per `record_id`; misc lives under **`sections.utilities`**, not new root collections.

### 3a. Full JSON (`sections` excerpt)

```json
{
  "record_id": "rec_abc123",
  "sections": {
    "app": {
      "theme": "system",
      "haptics": true,
      "coach_panel_expanded": false,
      "referral_promo_seen": true
    },

    "utilities": {
      "onboarding": {
        "business_id": "biz_ouroboros_demo",
        "completed_steps": [
          "community_intro",
          "app_tour",
          "connect_wearable",
          "first_meal_log"
        ],
        "updated_at": "2026-06-15T00:00:00.000Z"
      },

      "ui_seen": {
        "first_login": true,
        "diet_first_page": true,
        "baseline_sheets": {
          "strength": true,
          "flexibility": true,
          "diet": true,
          "work_capacity": true
        },
        "program_intros": {
          "week_1_overview": true,
          "strength_baseline": true,
          "biomarker_first_run": true
        }
      },

      "rewards": {
        "claimed": [
          {
            "season": "2026_summer",
            "tier": "gold",
            "tribe_id": "tribe_west_coast",
            "claimed_at": "2026-06-01T00:00:00.000Z"
          }
        ]
      }
    }
  },
  "updated_at": "2026-06-25T18:00:00.000Z"
}
```

### 3b. Legacy import

| Legacy | Target |
|--------|--------|
| `onboarding_progress` | `utilities.onboarding` |
| `cycle_settings`, `MainJournal.cycleData` | [21](./21-cycle-tracker.md) — not utilities |
| `claimedRewards/*` | `rewards.claimed[]` |
| `cloudAppSave` sheet / firstSub flags | `ui_seen` (grouped keys — drop raw `firstSub9w4` names) |
| `cloudAppSave` DayValue, STWorkoutNumber, … | **[03](./03-program-data.md)** `program_hub.progress` |
| `FFAppState.obReferralPromoSeen` | `app.referral_promo_seen` (persist if cloud-sync desired) |

---

## 4. `journal_days` (unified daily journal)

**PK:** `(record_id, plan_date)` — same date key as [03](./03-program-data.md) / [14](./14-health-markers-unified.md).

Replaces:
- `MainJournal` (freeform strings)
- `journal_entries` (date-only stub)
- `dailyJournalReview` (parallel array Q&A nightmare)

### 4a. Full JSON

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",

  "entry": {
    "daily_focus": "Stay consistent with zone 2",
    "positive": "Hit protein target before noon",
    "negative": "Short sleep — bed late",
    "trends": "Energy improving mid-week",
    "logged_at": "2026-06-25T21:00:00.000Z"
  },

  "review": {
    "completed_at": "2026-06-25T21:15:00.000Z",
    "insights": ["Sleep debt correlates with evening snack urges"],
    "changes_made": ["Moved phone charger out of bedroom"],
    "prompts": [
      { "page_id": "energy", "label": "How was your energy today?", "response": "6/10" }
    ]
  },

  "symptoms": [
    { "id": "headache", "severity": 5, "notes": "Afternoon", "logged_at": "2026-06-25T15:00:00.000Z" }
  ],

  "updated_at": "2026-06-25T21:15:00.000Z"
}
```

`symptoms` from `MainJournal.symptomLog` (Main Journal tool). Cycle-specific daily log → [21](./21-cycle-tracker.md) `cycle_days`.

Either `entry`, `review`, or `symptoms` may be empty on a given day.

### 4b. Legacy parallel-array fix

| Legacy `dailyJournalReview` | New |
|-----------------------------|-----|
| `insight[]` | `review.insights[]` |
| `changesMade[]` | `review.changes_made[]` |
| `pageId[]`, `button1[]`, `response1[]`, … | `review.prompts[]` with `{ page_id, label, response }` |

Import adapter zips index `i` across parallel lists.

### 4c. SQL DDL

```sql
CREATE TABLE journal_days (
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date     TEXT NOT NULL,
  entry         TEXT,
  review        TEXT,
  symptoms      TEXT NOT NULL DEFAULT '[]',
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);

CREATE INDEX idx_journal_days_recent
  ON journal_days (record_id, plan_date DESC);
```

---

## 5. `user_submissions` (feedback + reports)

Lightweight outbound queue — member → business / dev team. Not inbox (see [17](./17-community-hub.md) for announcements).

### 5a. Full JSON rows

**Feedback (gym / business):**

```json
{
  "id": "sub_feedback_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "feedback",
  "status": "pending",
  "created_at": "2026-06-24T16:00:00.000Z",
  "body": {
    "category": "facilities",
    "message": "Locker room could use another fan.",
    "developer_response": null
  }
}
```

**App report (bug / abuse):**

```json
{
  "id": "sub_report_001",
  "record_id": "rec_abc123",
  "business_id": null,
  "kind": "app_report",
  "status": "open",
  "created_at": "2026-06-23T11:00:00.000Z",
  "body": {
    "message": "Crash when opening lab viewer on Android",
    "app_version": "2.4.1",
    "platform": "android"
  }
}
```

### 5b. SQL DDL

```sql
CREATE TABLE user_submissions (
  id            TEXT NOT NULL PRIMARY KEY,
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  business_id   TEXT,
  kind          TEXT NOT NULL CHECK (kind IN ('feedback', 'app_report')),
  status        TEXT NOT NULL DEFAULT 'pending',
  created_at    TEXT NOT NULL,
  body          TEXT NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_user_submissions_member
  ON user_submissions (record_id, created_at DESC);
```

---

## 6. `check_in_log` (gym visit)

Append-only; business-scoped. Not prefs.

```json
{
  "id": "chk_20260625_0800",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "location_id": "loc_downtown",
  "at": "2026-06-25T08:00:00.000Z",
  "method": "qr_scan"
}
```

```sql
CREATE TABLE check_in_log (
  id            TEXT NOT NULL PRIMARY KEY,
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  business_id   TEXT NOT NULL,
  location_id   TEXT NOT NULL DEFAULT '',
  at            TEXT NOT NULL,
  method        TEXT NOT NULL DEFAULT 'manual'
);

CREATE INDEX idx_check_in_member ON check_in_log (record_id, at DESC);
```

---

## 7. Out of scope (cloud / business — not member SQL)

Top-level Firestore `referrals` (clinic provider → specialist, gym lead conversion) is **business admin**, same bucket as `paidAccounts`, `invoices`, `leads`. Member invite tracking uses **`records.referral` only** (§2).

---

## 8. At-a-glance layout

```text
records
  └── referral          ← your code, signups[], claim (member invite)

user_preferences
  └── sections
        ├── app           ← theme, referral_promo_seen
        └── utilities     ← onboarding, ui_seen, rewards (not cycle)

cycle_profile + cycle_days  ← [21](./21-cycle-tracker.md)

journal_days              ← 1 row / day: entry + review

user_submissions          ← feedback, app_report

check_in_log              ← gym visits (member log)
```

**Not in member SQL:** `business_referrals`, `paidAccounts`, billing tables — cloud only.

---

## 9. Cross-links

| Doc | Link |
|-----|------|
| [01](./01-users-root.md) | Move `pay.referral_claim` → `records.referral.claim` |
| [13](./13-biomarkers-prefs-estimation.md) | Add `sections.utilities` to §3 example |
| [03](./03-program-data.md) | `cloudAppSave` program counters → `program_hub.progress` |
| [17](./17-community-hub.md) | Announcements ≠ `user_submissions` |

---

## 10. SQL audit

| Issue | Fix |
|-------|-----|
| `referral_signups` subcollection | Inline on `records.referral.signups[]` |
| `dailyJournalReview` parallel arrays | `review.prompts[]` |
| 80+ `cloudAppSave` firstSub fields | `utilities.ui_seen.program_intros` map |
| `cycle_settings` under users | [21](./21-cycle-tracker.md) `cycle_profile` + `sections.cycle` |
| Two referral concepts conflated | Member invite → `records.referral`; clinic `referrals` → cloud admin |
| `journal_entries` empty date docs | Drop — use `journal_days` PK |

---

## 11. Chain complete

Member SQL proposals **01–21** cover audit + prefs/cycle. See [README §Audit coverage](./README.md).

---

*End of collection 18 (v1).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
