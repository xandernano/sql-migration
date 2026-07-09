# SQL Migration Proposal — Collection 01: `records` (merged users root + intake core)

**Source audit:** Codebase Audit 1 §3.1 + §3.2  
**Intake screening:** [02-intake-quiz-records-screening.md](./02-intake-quiz-records-screening.md)  
**Firestore paths merged:** `users/{uid}` + `users/{uid}/records/{docId}` + intake distill  
**Target:** Single local **`records`** row per user — no `users/{uid}/…` nesting  
**Status:** Draft v3 — iterative

---

## 0. Design decisions (v3)

| Decision | Rationale |
|----------|-----------|
| **One `records` table** | Profile + account + **intake-distilled metrics** (see [02-intake](./02-intake-quiz-records-screening.md)). |
| **`uid` is PK** | Globally unique; no nested `users/{uid}/records/1` — flat `records.id`. |
| **Intake split** | **Tier A/B** → `records`; full Q&A → `intake_submissions` archive. |
| **Nested `pay` object** | Local **entitlement cache** only (tier flags, bypass) — not billing source of truth; see §4. |
| **Remove** | `startChallenge`, `inChallenge`, `dailyAiChatCount/Date`, all `paid*` flags. |
| **`photo_path`** | Storage key, not URL. |
| **Drop `ini_*` prefix** | Use `demographics.age`, `demographics.sex_at_birth`, etc. |

---

## 1. Firestore today (what we are replacing)

### 1.1 Split across two documents

**`users/{uid}`** — account, billing, coach flags, quotas  
**`users/{uid}/records/{docId}`** — intake profile, baselines, food prefs, duplicate names/paid flags

Typical overlap:

| Field | On `users` | On `records` | v2 action |
|-------|------------|--------------|-----------|
| `fname`, `lname` | ✓ | ✓ | **Once** on `records` |
| `coach_id` | string `"1"` | int `1` | **Normalize** → `coach_user_id` FK |
| `paidFullProgram`, `paidSupps`, … | ✓ | ✓ | **Remove** — use `pay.tiers` only |
| `phone_number` | ✓ | `ini_PhoneNumber` | **Once** → `phone` |
| `sexAtBirth` | ✓ | `ini_Sex` | **Once** → `demographics.sex_at_birth` |
| `bloodTestOutstanding` | ✓ | ✓ | **Once** → defer to labs domain (§5) |

### 1.2 Fields explicitly dropped (not in v2)

```
startChallenge, inChallenge
dailyAiChatCount, dailyAiChatDate
paidFullProgram, paidSupps, paidMeals, paidBiomarker, paidAppUse
uid          (redundant — PK is uid)
display_name (unless we add display_name_override — default: computed from names)
photo_url, coach_logo_url  → replaced by *_path
is_paid      (legacy — superseded by pay.tiers)
```

---

## 2. Target: unified `records` JSON (v3 — intake-distilled)

Canonical shape after intake + account merge. **Full Q&A archive** → `intake_submissions` ([02-intake §7](./02-intake-quiz-records-screening.md)). Per-question tier table → [02-intake §4](./02-intake-quiz-records-screening.md).

```json
{
  "id": "abc123firebaseUid",
  "intake_completed_at": "2026-06-25T15:00:00.000Z",
  "intake_schema_version": 5,

  "email": "user@example.com",
  "phone": "+15551234567",
  "first_name": "Jane",
  "last_name": "Doe",
  "photo_path": "files/users/abc123/profile/avatar.webp",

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
    "supplements": ["Vitamin D"],
    "condition_tags": ["metabolic"],
    "diagnosed_conditions": ["Metabolic (insulin resistance, diabetes, etc.)"],
    "symptom_patterns": ["Brain fog / focus issues"],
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

  "program": { "program_day": 1 },

  "coach": { "assigned_coach_id": "coachFirebaseUid789" },

  "pay": {
    "stripe_customer_id": "cus_xxxxxxxx",
    "bypass": { "all_access": false, "basic_until": null },
    "tiers": {
      "basic": { "active": false, "period_end_at": null, "cancel_at": null },
      "pro": { "active": true, "period_end_at": "2026-07-25T00:00:00.000Z", "cancel_at": null },
      "labs": { "active": false, "period_end_at": null, "cancel_at": null },
      "custom_supplements": { "active": false, "period_end_at": null, "cancel_at": null }
    }
  }
}
```

**Not on `records`:** STB/FB numeric baselines (separate exercise baselines flow), long narrative answers, HSA PII, Stripe debug keys.

### 2.1 Coach row variant (same table, `is_coach: true`)

When the record belongs to a coach, populate `coach.profile` (not a separate user doc):

```json
{
  "id": "coachFirebaseUid789",
  "profile": {
    "first_name": "Alex",
    "last_name": "Smith",
    "photo_path": "files/users/coachFirebaseUid789/profile/avatar.webp"
  },
  "roles": { "is_coach": true },
  "coach": {
    "assigned_coach_id": null,
    "legacy_coach_number": "1",
    "profile": {
      "brand_color": "#ADD8E6",
      "logo_path": "files/users/coachFirebaseUid789/brand/logo.webp",
      "chat_background_color": "#1C1C1E",
      "commission_rate": 0.25,
      "goal_revenue_usd": 50000,
      "goal_sessions_per_month": 40,
      "availability": { "timezone": "America/Los_Angeles", "slots": [] },
      "onboarding_completed_steps": ["profile_photo", "bio"]
    }
  }
}
```

**Client white-label read:** `JOIN records coach ON client.coach.assigned_coach_id = coach.id` → read `coach.profile.brand_color`, `logo_path` only.

---

## 3. File path convention (replaces URLs)

Stored values are **storage keys**, not HTTP URLs.

| Field | Example path | Resolver |
|-------|--------------|----------|
| `profile.photo_path` | `files/users/{id}/profile/avatar.webp` | Local: app documents dir + path. Sync: optional CDN prefix at serve time. |
| `coach.profile.logo_path` | `files/users/{id}/brand/logo.webp` | Same |
| Lab/imaging uploads | `files/users/{id}/labs/{upload_id}/report.pdf` | Owned by labs domain (collection B) |

**Rules:**

- Paths are POSIX-style, relative to app storage root.
- Upload flow writes file → saves path on `records` (or child table).
- Never persist signed/expiring URLs in SQL.
- Optional `files` catalog table: `(path PK, mime_type, size_bytes, sha256, uploaded_at)`.

---

## 4. Nested `pay` class — detail

**Cloud vs local:** Stripe, `paidAccounts`, webhooks, and subscription verification **stay in cloud** — not in member SQLite. This block is an optional **entitlement cache** refreshed at login for offline gating (`has_basic`, etc.).

Replaces legacy flat `paid*` flags from `users_record.dart` (not cloud billing tables).

```json
{
  "pay": {
    "stripe_customer_id": "cus_xxxxxxxx",
    "default_payment_method_id": "pm_xxx",
    "subscriptions_synced_at": "2026-06-25T11:00:00.000Z",
    "bypass": {
      "all_access": false,
      "basic_until": "2026-12-31T23:59:59.000Z"
    },
    "tiers": {
      "basic":       { "active": true,  "period_end_at": "…", "cancel_at": null, "stripe_subscription_id": "sub_a" },
      "pro":         { "active": false, "period_end_at": null, "cancel_at": null, "stripe_subscription_id": null },
      "labs":        { "active": false, "period_end_at": null, "cancel_at": null, "stripe_subscription_id": null },
      "custom_supplements": { "active": false, "period_end_at": null, "cancel_at": null, "stripe_subscription_id": null }
    },
    "coaching_prepaid": { "minutes": 30, "book_by_at": "2026-07-01T00:00:00.000Z" }
  },

  "referral": {
    "code": "rec_abc123",
    "referred_by": null,
    "referred_at": null,
    "goal_signups": 5,
    "signups": [],
    "claim": { "requested_at": null, "status": null, "signup_count_at_request": null }
  }
}
```

See [18-user-utilities.md](./18-user-utilities.md) §2 for invite tracker detail.

**Entitlement check (app logic):**

```
has_basic  = pay.bypass.all_access OR (pay.bypass.basic_until > now) OR pay.tiers.basic.active
has_pro    = pay.bypass.all_access OR pay.tiers.pro.active
…
```

**SQL storage options:**

| Option | Pros | Cons |
|--------|------|------|
| **JSONB column `pay`** | Matches API shape; easy migration | Harder to index individual tiers |
| **Normalize `pay_tiers` child table** | Index `(user_id, tier)` WHERE active | More joins |

**Recommendation:** JSONB for local single-user app; extract `pay_tiers` table if coach dashboard filters by tier across clients.

**Migration from Firestore:**

| Old field | New location |
|-----------|--------------|
| `payTierBasicActive` | `pay.tiers.basic.active` |
| `payTierBasicPeriodEnd` | `pay.tiers.basic.period_end_at` |
| `payTierBasicCancelAt` | `pay.tiers.basic.cancel_at` |
| *(same pattern for pro, labs, custom_supplements)* | |
| `payBypass` | `pay.bypass.all_access` |
| `payBypassBasic` + `payBypassBasicEndDate` | `pay.bypass.basic_until` |
| `stripeCustomerId` | `pay.stripe_customer_id` |
| `stripeSubscriptionsSyncedAt` | `pay.subscriptions_synced_at` |
| `coachingCallPrepaidMinutes/Until` | `pay.coaching_prepaid` |
| `referralYearFreeClaim*` | `referral.claim` — [18](./18-user-utilities.md) §2 |
| `referredBy` | `referral.referred_by` |
| `users/{uid}/referral_signups/*` | `referral.signups[]` on inviter row |
| `paidFullProgram`, `paidSupps`, … | **Drop** — map once to tier active flags if needed at import, then discard |

---

## 5. What stays outside `records` (still no UID nesting)

These are **separate tables**, keyed by `user_id` (= `records.id`), not Firestore subcollections:

| Table | Holds | Why separate |
|-------|-------|--------------|
| `activity` | `last_sign_in_at`, `is_online` | High write churn |
| `tribe_memberships` | user ↔ tribe | M:N |
| `member_tags` (optional) | tag junction | Filter queries across clients |
| `lab_orders`, `lab_uploads` | blood test state | Biomarker domain (Audit §B) |
| `program_data` | daily plan by date | Large, date-partitioned |
| `goals`, `food_entries`, … | operational data | Own lifecycles |

**Removed entirely — no replacement table:**

- `startChallenge`, `inChallenge`
- `dailyAiChatCount`, `dailyAiChatDate`

---

## 6. Critique resolved by merge

| Firestore problem | v2 fix |
|-------------------|--------|
| Two docs with duplicate names/paid flags | Single `records` row |
| `coach_id` string vs int | `coach.assigned_coach_id` (UID FK) + optional `legacy_coach_number` |
| 12+ flat pay columns | Nested `pay.tiers` + `pay.bypass` |
| `photo_url` stale CDN links | `photo_path` stable storage key |
| God `users` doc | Profile + pay + demographics unified; hot/cold split only where needed |
| Path `users/{uid}/records/{docId}` | `records` WHERE `id` = uid (one row; optional `intake_version` if multi-doc history needed) |

---

## 7. SQL DDL sketch (PostgreSQL)

```sql
CREATE TABLE records (
  id              TEXT PRIMARY KEY,  -- Firebase UID; sole user identifier

  -- Scalar groups (queryable without JSON parsing)
  email           CITEXT NOT NULL UNIQUE,
  phone           TEXT,
  first_name      TEXT,
  last_name       TEXT,
  display_name_override TEXT,
  photo_path      TEXT,

  is_coach        BOOLEAN NOT NULL DEFAULT false,
  assigned_coach_id TEXT REFERENCES records(id),
  legacy_coach_number TEXT,

  program_day     INT NOT NULL DEFAULT 0,
  member_status   TEXT NOT NULL DEFAULT 'active'
    CHECK (member_status IN ('active','inactive','churned')),
  white_label_source TEXT NOT NULL DEFAULT 'ouroboros',

  -- Nested blobs (JSONB — matches §2 JSON)
  pay             JSONB NOT NULL DEFAULT '{}',
  demographics    JSONB NOT NULL DEFAULT '{}',
  food            JSONB NOT NULL DEFAULT '{}',
  exercise_baselines JSONB NOT NULL DEFAULT '{}',
  coach_profile   JSONB,  -- non-null only when is_coach = true
  business        JSONB NOT NULL DEFAULT '{}',
  crm             JSONB NOT NULL DEFAULT '{}',

  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_records_coach ON records (assigned_coach_id);
CREATE INDEX idx_records_pay_pro ON records ((pay->'tiers'->'pro'->>'active'))
  WHERE (pay->'tiers'->'pro'->>'active')::boolean = true;

-- Hot activity — not on records row
CREATE TABLE activity (
  user_id         TEXT PRIMARY KEY REFERENCES records(id),
  last_sign_in_at TIMESTAMPTZ,
  is_online       BOOLEAN NOT NULL DEFAULT false
);
```

**Computed display name (app or generated column):**

```sql
-- COALESCE(display_name_override, first_name || ' ' || last_name)
```

---

## 8. Firestore → `records` mapping (merged)

| Firestore source | Target |
|------------------|--------|
| `users/{uid}` doc id | `records.id` |
| `users.email`, `phone_number`, `created_time` | `identity.*` / scalars |
| `users.fname`, `lname` **or** `records.fname`, `lname` | `first_name`, `last_name` (prefer newer timestamp) |
| `users.photo_url` | `profile.photo_path` (migrate: download → store → path) |
| `users.payTier*`, `payBypass*`, `stripeCustomerId` | `pay` JSONB |
| `users.coach_id` + lookup | `assigned_coach_id` |
| `users.is_coach` + branding fields | `is_coach`, `coach_profile` JSONB |
| `users.white_label_source`, `pref_state`, `pref_city` | `profile.*` |
| `users.member_status`, `member_tags`, `custom_fields` | `crm` / scalars |
| `users.referredBy` | `program.referred_by_user_id` |
| `records.ini_*`, `STB_*`, `FB_*`, `foodPref`, … | `demographics`, `exercise_baselines`, `food` |
| `records.programDay`, `coach_id` | `program_day`, coach FK |
| `users.lastSignIn` | `activity.last_sign_in_at` |
| Challenge, AI quota, legacy `paid*` | **Drop** |

---

## 9. Example queries (local DB)

```sql
-- Load home screen profile + pay
SELECT id, first_name, last_name, photo_path, pay, white_label_source
FROM records
WHERE id = $current_uid;

-- Pay gate
SELECT (pay->'bypass'->>'all_access')::boolean
    OR (pay->'tiers'->'pro'->>'active')::boolean AS has_pro
FROM records WHERE id = $current_uid;

-- Resolve coach branding for white-label
SELECT c.coach_profile->>'brand_color', c.coach_profile->>'logo_path'
FROM records client
JOIN records c ON c.id = client.assigned_coach_id
WHERE client.id = $current_uid;

-- Intake gate (was records count > 0)
SELECT EXISTS (SELECT 1 FROM records WHERE id = $uid AND program_day > 0);
-- or: dedicated intake_completed_at column if clearer
```

---

## 10. Open questions (next iteration)

1. **Single vs multiple `records` docs** — Firestore allowed multiple `records/{docId}`; is one row per user enough, or keep `intake_snapshots` history table?
2. **`ini_*` prefix** — Strip in v2 (`demographics.age`) or keep names for import compatibility?
3. **STB/FB baselines** — Stay JSONB on `records` or move to `exercise_baselines` table (Audit E17)?
4. **AI chat limits** — Dropped from schema; enforce via RevenueCat only, or new ephemeral store?
5. **Auth table** — Keep minimal `auth_credentials` separate from `records`, or is `records.email` sufficient for local-only app?

---

## 11. Next steps

- Refine **demographics** + **exercise_baselines** field list from full `records_record.dart` (100+ fields).
- Align collection **02** doc to this file (may fold into §2 rather than separate doc).
- Labs / biomarker flags (`bloodTestOutstanding`) → collection B proposal.

---

*End of collection 01 (v2 — merged `records`).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `01-users-root`

- **SQL target:** `records, users root cache`
- **Repository:** `RecordsRepository`
- **References:** 662 lines in 135 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM records WHERE id = ?
```

**Write:**
```sql
INSERT INTO records (...) VALUES (...) ON CONFLICT(id) DO UPDATE SET ...
```

**Dart watch:** `recordsRepo.watchRecord(recordId)`  
**Dart write:** `recordsRepo.upsertRecord(RecordsRow.fromMap(...))`  
**Cache (read):** L2 + L1 session key `record_profile_{recordId}` for shell chrome  
**Cache (write):** L2 auto; clear L1 profile key

**Efficiency:** Single row PK — never list query. Join coach display fields at read not write.

#### `lib/auth/business_invite_util.dart`

#### Line 82 — `schema_helper`

```dart
final userRef = UsersRecord.collection.doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 83 — `update`

```dart
await userRef.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/auth/firebase_auth/auth_util.dart`

#### Line 43 — `schema_helper`

```dart
loggedIn ? UsersRecord.collection.doc(currentUser!.uid) : null;
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 52 — `schema_helper`

```dart
: UsersRecord.getDocument(UsersRecord.collection.doc(uid))
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/backend/backend.dart`

#### Line 398 — `stream`

```dart
UsersRecord.collection,
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 403 — `stream`

```dart
Stream<List<UsersRecord>> queryUsersRecord({
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 409 — `stream`

```dart
UsersRecord.collection,
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 422 — `schema_helper`

```dart
UsersRecord.collection,
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 437 — `schema_helper`

```dart
UsersRecord.collection,
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4074 — `stream`

```dart
RecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4079 — `stream`

```dart
Stream<List<RecordsRecord>> queryRecordsRecord({
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4086 — `stream`

```dart
RecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4100 — `collection_ref`

```dart
RecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4116 — `collection_ref`

```dart
RecordsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14205 — `get`

```dart
final userRecord = UsersRecord.collection.doc(user.uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14212 — `get`

```dart
final userData = createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14230 — `update`

```dart
.update(createUsersRecordData(email: email));
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/backend/schema/records_record.dart`

#### Line 460 — `stream`

```dart
? parent.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 464 — `stream`

```dart
parent.collection('records').doc(id);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 497 — `schema_helper`

```dart
Map<String, dynamic> createRecordsRecordData({
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/backend/schema/users_record.dart`

#### Line 505 — `stream`

```dart
FirebaseFirestore.instance.collection('users');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 537 — `schema_helper`

```dart
Map<String, dynamic> createUsersRecordData({
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/backend/services/buy_ad_gate_service.dart`

#### Line 22 — `get`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/backend/services/journal_cycle_service.dart`

#### Line 19 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/components/chat_comp/new_chat/new_chat_widget.dart`

#### Line 132 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 194 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 407 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 475 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/shared/sleep_correlation.dart`

#### Line 37 — `add`

```dart
final userRef = firestore.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 117 — `add`

```dart
final userRef = firestore.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/shared/sleep_log_n8n_view.dart`

#### Line 21 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/utils/friends_group_social_service.dart`

#### Line 66 — `collection_ref`

```dart
return _db.collection('users').doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 88 — `get`

```dart
final userRef = _db.collection('users').doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 90 — `get`

```dart
final recSnap = await userRef.collection('records').doc('1').get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/bm_new_widget.dart`

#### Line 164 — `reference`

```dart
/// queryBiomarkerPrefsRecord, queryRecordsRecord. BMdes collection: top-level
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1313 — `stream`

```dart
queryRecordsRecord(parent: currentUserReference, singleRecord: true),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1419 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_billing_tool_widget.dart`

#### Line 481 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 652 — `update`

```dart
FirebaseFirestore.instance.collection('users').doc(memberId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 708 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 754 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1129 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_check_in_tool_widget.dart`

#### Line 458 — `get`

```dart
ids.map((id) => UsersRecord.collection.doc(id).get().then(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 511 — `get`

```dart
future: UsersRecord.collection.doc(c.memberId).get().then(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 566 — `get`

```dart
future: UsersRecord.collection.doc(a.memberId).get().then(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1611 — `get`

```dart
final userDoc = await UsersRecord.collection.doc(memberId).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_coach_leaderboard.dart`

#### Line 458 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 466 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 483 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 485 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_coaches_tool_widget.dart`

#### Line 169 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1181 — `schema_helper`

```dart
createUsersRecordData(availability: jsonEncode(out)),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1407 — `schema_helper`

```dart
createUsersRecordData(commissionRate: rate),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1487 — `update`

```dart
await coach.reference.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1574 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1621 — `update`

```dart
await coach.reference.update(createUsersRecordData(isCoach: false));
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_members_tool_widget.dart`

#### Line 116 — `add`

```dart
await UsersRecord.collection.add(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 597 — `schema_helper`

```dart
final userRef = UsersRecord.collection.doc();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 598 — `set`

```dart
await userRef.set(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1438 — `update`

```dart
.update(createUsersRecordData(locationId: picked));
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1728 — `update`

```dart
await widget.member.reference.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1901 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1903 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1916 — `get`

```dart
final userSnap = await UsersRecord.collection.doc(staffId).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2357 — `add`

```dart
await UsersRecord.collection.add(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_ouroboros_widget.dart`

#### Line 475 — `stream`

```dart
await userRef.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2464 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3225 — `collection_ref`

```dart
return FirebaseFirestore.instance.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3284 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3296 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3332 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3946 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/business_scheduling_tool_widget.dart`

#### Line 249 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2324 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2377 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2608 — `add`

```dart
return FirebaseFirestore.instance.collection('users').doc(mid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2930 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2964 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2996 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/classes_tab.dart`

#### Line 651 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1036 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/client_notes.dart`

#### Line 605 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 633 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 652 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/clinic_billing_tab.dart`

#### Line 302 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1073 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1264 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1312 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1529 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1799 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/clinical_documentation_tab.dart`

#### Line 186 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 410 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 553 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/close_bot_widget.dart`

#### Line 119 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 303 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 350 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_cycle_view.dart`

#### Line 58 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 806 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 825 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 910 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 912 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 944 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1025 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1035 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1049 — `set`

```dart
final newUserRef = FirebaseFirestore.instance.collection('users').doc();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1077 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1092 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1106 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1124 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1789 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1946 — `stream`

```dart
return FirebaseFirestore.instance.collection('users').doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1971 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1987 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2016 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12032 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12183 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12194 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12475 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12487 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12701 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12749 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12794 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12810 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12827 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12844 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 12982 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13033 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13095 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13276 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13287 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13456 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13595 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13606 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13767 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13778 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13790 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13801 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14479 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14628 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14733 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14735 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(clientId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14840 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14891 — `stream`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14958 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 15057 — `update`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 15144 — `get`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 15253 — `update`

```dart
FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 16134 — `get`

```dart
FirebaseFirestore.instance.collection('users').doc(widget.clientId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22457 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22497 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22551 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22589 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22613 — `collection_ref`

```dart
final userRef = firestore.collection('users').doc(clientId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 22636 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_diet_log.dart`

#### Line 5162 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5183 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5196 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5734 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5758 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5863 — `get`

```dart
final userRef = _firestore.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6022 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6146 — `delete`

```dart
final userRef = _firestore.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6518 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6546 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6710 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_leaderboard.dart`

#### Line 130 — `get`

```dart
Query query = _firestore.collection('users');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 150 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 168 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 170 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_nutrient_values.dart`

#### Line 1237 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1254 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1269 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_nutrition_planner.dart`

#### Line 1360 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1378 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1393 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_overview.dart`

#### Line 1176 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1246 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1303 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1374 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_recipe_card_widget.dart`

#### Line 55 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_romann_daily_plan_embed.dart`

#### Line 149 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 194 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 369 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coach_track_biomarkers.dart`

#### Line 1110 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1124 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1133 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coaching_dashboard_widget.dart`

#### Line 1589 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1603 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1605 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1715 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1729 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2004 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2051 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2099 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2423 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2727 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2831 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2887 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2914 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2958 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2997 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3313 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3351 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3392 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3486 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3500 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3512 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3661 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3692 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3832 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3868 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3912 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3950 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3986 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4099 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4226 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4433 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4484 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4613 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4829 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4867 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4962 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5111 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5151 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5248 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5539 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5599 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5861 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14918 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coaching_quiz_widget.dart`

#### Line 350 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 370 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 593 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 623 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 680 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 767 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 795 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 824 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/coaching_tool_widget.dart`

#### Line 6067 — `stream`

```dart
return queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6089 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6091 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6138 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6202 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6204 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6235 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6854 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7036 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(memberId),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7362 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8220 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8234 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8288 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8585 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8587 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8604 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8653 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9202 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(contactId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9236 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9352 — `add`

```dart
FirebaseFirestore.instance.collection('users').doc(contactId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9454 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9930 — `get`

```dart
await FirebaseFirestore.instance.collection('users').doc(id).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 10448 — `reference`

```dart
final coachesStream = queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 10468 — `stream`

```dart
tribeMembersStream = queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 10515 — `add`

```dart
FirebaseFirestore.instance.collection('users').doc(userId),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 10719 — `stream`

```dart
stream: FirebaseFirestore.instance.collection('users').doc(uid).snapshots(),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14754 — `reference`

```dart
: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14787 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(coachId),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14823 — `stream`

```dart
tribeMembersStream = queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14859 — `stream`

```dart
clientsStream = queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14904 — `add`

```dart
FirebaseFirestore.instance.collection('users').doc(userId),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 19831 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 19849 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 20031 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(member.id);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 20265 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(memberId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 20452 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(memberId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/completed_worksheets_widget.dart`

#### Line 97 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 128 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/daily_journal_widget.dart`

#### Line 1560 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1675 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1728 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1810 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/enhanced_goal_tracker.dart`

#### Line 243 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 281 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 347 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 380 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 422 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1837 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/exercise_preferences_widget.dart`

#### Line 488 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 647 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/fasting_tracker_widget.dart`

#### Line 232 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/flex_analytics_widget.dart`

#### Line 573 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 612 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 649 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 691 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 742 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 783 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 813 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1153 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1160 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1295 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4701 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/flexibility_training_plans_widget.dart`

#### Line 517 — `add`

```dart
_firestore.collection('users').doc(userId).collection('basePlanFlex');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 784 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 858 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 892 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 916 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 987 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1031 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1050 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1074 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/h8_audit_tab.dart`

#### Line 256 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 506 — `schema_helper`

```dart
? UsersRecord.collection
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/h8_notifications_tab.dart`

#### Line 246 — `schema_helper`

```dart
memberIds.map((id) => UsersRecord.collection.doc(id)).toList();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 283 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/health_chat_widget.dart`

#### Line 293 — `get`

```dart
final userDoc = await _firestore.collection('users').doc(userId).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 705 — `get`

```dart
final userDoc = await _firestore.collection('users').doc(userId).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 708 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 710 — `add`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2424 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2426 — `get`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2434 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2436 — `add`

```dart
.collection('records')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/health_metrics_widget.dart`

#### Line 3289 — `collection_ref`

```dart
_firestore.collection('users').doc(userId).collection('healthMetrics');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4209 — `get`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/identity_loops.dart`

#### Line 322 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 341 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 417 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 426 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 592 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/intake_quiz.dart`

#### Line 2410 — `set`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).set(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2425 — `set`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).set(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/leaderboard_tab.dart`

#### Line 407 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 573 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 835 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1105 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/learning_path_viewer.dart`

#### Line 130 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 135 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 141 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1178 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1183 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/main_journal.dart`

#### Line 262 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 290 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 311 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 356 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 375 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2305 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/marketing_retention_tab.dart`

#### Line 458 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1220 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/material_worksheet_viewer.dart`

#### Line 84 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 88 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 92 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/meal_planner_widget.dart`

#### Line 243 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 254 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 281 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 292 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 773 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 956 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 987 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4372 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4380 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4406 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4631 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 5469 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6736 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7080 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7769 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7888 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7909 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7967 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/mind_map.dart`

#### Line 816 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/nutrient_tracker_widget.dart`

#### Line 3171 — `stream`

```dart
_firestore.collection('users').doc(uid).collection('nuPlan').doc('1');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3255 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3269 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3318 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3354 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3436 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3468 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3570 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3622 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3629 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3668 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3697 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3776 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3804 — `set`

```dart
final userRef = _firestore.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3933 — `get`

```dart
_firestore.collection('users').doc(_userId).collection('pantry');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3999 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4203 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6850 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6949 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9654 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/nutrition_plan_widget.dart`

#### Line 1564 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1586 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/operations_flows_tab.dart`

#### Line 315 — `get`

```dart
UsersRecord.collection.doc(memberId)),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 521 — `update`

```dart
.update(createUsersRecordData(coachId: v)),
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 935 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 969 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1025 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1049 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1073 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1130 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1157 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1271 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1626 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1630 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1634 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('protocols');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1636 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('programs');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1638 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeForms');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1640 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeResponses');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1652 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1667 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2717 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4308 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4367 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4446 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6813 — `collection_ref`

```dart
return FirebaseFirestore.instance.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7253 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7266 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7335 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8046 — `get`

```dart
final ref = FirebaseFirestore.instance.collection('users').doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8080 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8091 — `get`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8564 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8799 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8826 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 10423 — `stream`

```dart
? queryRecordsRecord(parent: _userReference, limit: 1)
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 13346 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 14446 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/patient_flow_tab.dart`

#### Line 519 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/program_display_board_widget.dart`

#### Line 806 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 842 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 865 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1039 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1105 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/recipe_viewer_widget.dart`

#### Line 436 — `get`

```dart
await _firestore.collection('users').doc(widget.firebaseUserId).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 445 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 462 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 478 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 514 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 527 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 608 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 769 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 993 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/referral_share_friends_dialog.dart`

#### Line 48 — `set`

```dart
await FirebaseFirestore.instance.collection('users').doc(userId).set(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 488 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 500 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/resistance_training_plans_widget.dart`

#### Line 534 — `add`

```dart
_firestore.collection('users').doc(userId).collection('basePlanST');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 807 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 878 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 912 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 936 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1007 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1057 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1082 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1106 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/resources_tab.dart`

#### Line 758 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/schedule_editor.dart`

#### Line 208 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 257 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2798 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2828 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/skill_tracking_tab.dart`

#### Line 487 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/sleep_tracker_widget.dart`

#### Line 4259 — `schema_helper`

```dart
userId != null ? UsersRecord.collection.doc(userId!) : null;
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/smart_pantry.dart`

#### Line 2958 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3027 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3067 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3172 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3333 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3356 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3726 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3880 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3907 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3960 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4009 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4083 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4133 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4228 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4292 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4335 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4514 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4532 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4688 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4725 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4767 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4794 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4823 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4950 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7931 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8021 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8231 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8418 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8477 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 8999 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 9074 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/strength_analytics_widget.dart`

#### Line 1016 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1055 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1088 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1135 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1150 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1184 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1233 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1258 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1719 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1727 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1922 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2009 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4686 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/strength_plan_widget.dart`

#### Line 200 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1363 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/success_scorecard.dart`

#### Line 344 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 356 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 395 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 413 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 483 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 518 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 609 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/supplement_plan_widget.dart`

#### Line 336 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 710 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 824 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 917 — `delete`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `RecordsRepository.delete... (soft delete or DELETE FROM records)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 940 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2592 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2625 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/custom_code/widgets/v2_daily.dart`

#### Line 534 — `collection_ref`

```dart
return FirebaseFirestore.instance.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 568 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3074 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3336 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3664 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3997 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4299 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4927 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 6978 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7050 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7132 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7777 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7788 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 7830 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/in_dev/in_dev_logic/overview_goal_tracker/overview_goal_tracker_widget.dart`

#### Line 1700 — `stream`

```dart
queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/dexcom_service.dart`

#### Line 25 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 36 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/native_health_sync_service.dart`

#### Line 74 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 168 — `set`

```dart
final metricsCol = db.collection('users').doc(userId).collection('metrics');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 251 — `set`

```dart
final metricsCol = db.collection('users').doc(userId).collection('metrics');
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 552 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/nutrition_signals_service.dart`

#### Line 12 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 26 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 37 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/oura_service.dart`

#### Line 25 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 36 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/polar_service.dart`

#### Line 22 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 33 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/strava_service.dart`

#### Line 26 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 37 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/wahoo_service.dart`

#### Line 25 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 36 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/whoop_service.dart`

#### Line 25 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 36 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/integrations/services/withings_service.dart`

#### Line 27 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 38 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/b_d_coach_client_dialog/b_d_coach_client_dialog_widget.dart`

#### Line 307 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/b_d_remove_coach_dialog/b_d_remove_coach_dialog_widget.dart`

#### Line 159 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 222 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 400 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_coaches/b_d_add_coach_dialog/b_d_add_coach_dialog_widget.dart`

#### Line 322 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_coaches/b_d_coach/b_d_coach_widget.dart`

#### Line 68 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 707 — `stream`

```dart
queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 763 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 865 — `update`

```dart
await noSearchUsersRecord.reference.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_coaches/business_admin_coaches/business_admin_coaches_widget.dart`

#### Line 636 — `stream`

```dart
queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 842 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 964 — `stream`

```dart
queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1008 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_dashboard/assign_group_dialog/assign_group_dialog_widget.dart`

#### Line 745 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_dashboard/b_d_member/b_d_member_widget.dart`

#### Line 68 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/business_admin/business_settings/business_admin_settings/business_admin_settings_widget.dart`

#### Line 1387 — `update`

```dart
await userRef.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/chat/challenges/active_challenge/active_challenge_widget.dart`

#### Line 1299 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/chat/challenges/create_challenge/create_challenge_widget.dart`

#### Line 1842 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/chat/chat_main/chat_main_widget.dart`

#### Line 200 — `stream`

```dart
queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 460 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1370 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2301 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2337 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2813 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2849 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/chat/tribes/join_tribe/join_tribe_widget.dart`

#### Line 764 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/coach_only/coaching_dashboard/coach_call_time_dialog/coach_call_time_dialog_widget.dart`

#### Line 553 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/coach_only/coaching_dashboard/coach_diet_tracker/coach_diet_tracker_widget.dart`

#### Line 429 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/coach_only/coaching_dashboard/coach_group_time_dialog/coach_group_time_dialog_widget.dart`

#### Line 311 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/coach_only/coaching_dashboard/coach_set_time_dialog/coach_set_time_dialog_widget.dart`

#### Line 550 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/coach_only/coaching_dashboard/coaching_dashboard_main/coaching_dashboard_main_widget.dart`

#### Line 432 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 436 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 747 — `stream`

```dart
queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 908 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1022 — `stream`

```dart
stream: queryUsersRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1054 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/diet/diet_add_food/diet_add_food_widget.dart`

#### Line 597 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 633 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 653 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 672 — `get`

```dart
final doc = await _firestore.collection('users').doc(uid).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 681 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 704 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 715 — `add`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/explore_coaches/explore_coaches_widget.dart`

#### Line 1134 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1584 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/assign_groups/assign_groups_widget.dart`

#### Line 1146 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/log_in/coach_log_in_widget.dart`

#### Line 133 — `set`

```dart
FirebaseFirestore.instance.collection('users').doc(inviterUid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 147 — `set`

```dart
await UsersRecord.collection.doc(newUserUid).set(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 148 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1365 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/log_in/log_in_widget.dart`

#### Line 106 — `set`

```dart
FirebaseFirestore.instance.collection('users').doc(inviterUid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 120 — `set`

```dart
await UsersRecord.collection.doc(newUserUid).set(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 121 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1327 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/phone_code/phone_code_widget.dart`

#### Line 292 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 910 — `update`

```dart
.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/settings/settings_widget.dart`

#### Line 649 — `get`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 697 — `update`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/initial/account/settings_update_profile/settings_update_profile_widget.dart`

#### Line 166 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(photoUrl: newUrl));
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 486 — `update`

```dart
await rec.reference.update(createRecordsRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 514 — `update`

```dart
await rec.reference.update(createRecordsRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 538 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 563 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/mind/sleep_track/sleep_track_widget.dart`

#### Line 276 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/health/biomarker_estimation/free_biomarker_report/free_biomarker_report_widget.dart`

#### Line 1372 — `stream`

```dart
queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/health/biomarker_estimation/health_reports/health_reports_widget.dart`

#### Line 1588 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2565 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 3589 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 4096 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/health/lab_results_detail/lab_results_detail_widget.dart`

#### Line 34 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/program/your_protocols/your_protocols_widget.dart`

#### Line 2705 — `stream`

```dart
queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/progress/founders_circle_services/founders_circle_services_widget.dart`

#### Line 191 — `get`

```dart
await FirebaseFirestore.instance.collection('users').doc(uid).get();
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_main/overview_main_widget.dart`

#### Line 65 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_paid_desktop/overview_paid_desktop_widget.dart`

#### Line 210 — `stream`

```dart
queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/overview/progress/program_free_view_info/overview_main/overview_paid_mobile/overview_paid_mobile_widget.dart`

#### Line 425 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 523 — `schema_helper`

```dart
createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/personalized_protocols/personalized_protocols_widget.dart`

#### Line 126 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/program_generation/prog_gen1/prog_gen1_widget.dart`

#### Line 662 — `stream`

```dart
queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/program_generation/prog_gen2/prog_gen2_widget.dart`

#### Line 152 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/pages/program_generation/prog_gen3/prog_gen3_widget.dart`

#### Line 159 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/biomarker_trends_tool/biomarker_trends_tool_widget.dart`

#### Line 151 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/cardio_plans_tool/cardio_plans_tool_widget.dart`

#### Line 64 — `schema_helper`

```dart
currentUserReference ?? UsersRecord.collection.doc(currentUserUid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/cardio_stats_tool/cardio_stats_tool_widget.dart`

#### Line 68 — `schema_helper`

```dart
currentUserReference ?? UsersRecord.collection.doc(currentUserUid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/cycle_track_tool/cycle_intro_quiz.dart`

#### Line 77 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('users').doc(widget.userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/cycle_track_tool/cycle_track_tool_widget.dart`

#### Line 60 — `get`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 296 — `collection_ref`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 554 — `get`

```dart
FirebaseFirestore.instance.collection('users').doc(_userId), docId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1012 — `collection_ref`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(uid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/health_summary_tool/health_summary_tool_widget.dart`

#### Line 157 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 177 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/labs_viewer_tool/labs_viewer_tool_widget.dart`

#### Line 295 — `collection_ref`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 322 — `collection_ref`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 400 — `get`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 492 — `stream`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 943 — `stream`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 1000 — `stream`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2867 — `set`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 2898 — `stream`

```dart
final userRef = FirebaseFirestore.instance.collection('users').doc(_userId);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/sleep_track_tool/sleep_track_tool_widget.dart`

#### Line 62 — `stream`

```dart
stream: queryRecordsRecord(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.watchRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/super_tracker_tool/dashboard/super_tracker_dashboard.dart`

#### Line 29 — `schema_helper`

```dart
currentUserReference ?? UsersRecord.collection.doc(currentUserUid);
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `Schema glue only — wire `RecordsRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/tool_comps/super_tracker_tool/services/super_tracker_repository.dart`

#### Line 15 — `collection_ref`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 171 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 177 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 207 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 230 — `set`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### Line 254 — `get`

```dart
.collection('users')
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.getRecord(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 + L1 session key `record_profile_{recordId}` for shell chrome; prefer watch over repeated get() |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

#### `lib/unsorted/valid_phone_dialog/valid_phone_dialog_widget.dart`

#### Line 200 — `update`

```dart
await currentUserReference!.update(createUsersRecordData(
```

| | |
|---|---|
| **Repository** | `RecordsRepository` |
| **SQL tables** | `records` |
| **Dart swap** | `recordsRepo.upsertRecord(RecordsRow.fromMap(...))` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 auto; clear L1 profile key |
| **Efficiency** | Single row PK — never list query. Join coach display fields at read not write. |
| **Migration note** | queryUsersRecord/queryRecordsRecord in backend.dart — replace call sites only; do not extend generated backend.dart. |

<!-- END:CODE_AUDIT -->
