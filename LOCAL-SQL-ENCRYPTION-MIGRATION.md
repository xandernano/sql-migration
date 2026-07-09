# Local encrypted SQL — migration guide

**Audience:** engineers replacing member Firestore paths with on-device SQLite  
**Companion:** [FIRESTORE-CODE-AUDIT.md](./FIRESTORE-CODE-AUDIT.md) (every `lib/` reference per collection)  
**DDL source:** docs `01`–`23` in this folder

---

## 0. Goals

| Goal | Approach |
|------|----------|
| User health data stays on device | SQLite file in app sandbox — not cloud source-of-truth |
| Defense in depth | **Double encryption** (file + per-user content keys) |
| Keys tied to Firebase UID | HKDF derives content keys from `record_id` (uid) + device secret |
| SQL-ready shapes | Repositories read/write JSON columns matching migration docs |
| Incremental cutover | Repository interface; Firestore impl → SQL impl per domain |

**Out of scope:** cloud backup of plaintext member DB, billing tables, business admin Firestore.

---

## 1. Architecture overview

```mermaid
flowchart TB
  subgraph app["Flutter app"]
    UI[Tools / Ouroboros / V2 Daily]
    REPO[MemberDbRepository]
    CRYPTO[MemberCryptoService]
    DB[(SQLCipher member.db)]
  end
  subgraph keys["Key material"]
    KS[OS Keystore / Secure Enclave]
    INSTALL[install_secret — 32 random bytes]
  end
  UI --> REPO
  REPO --> CRYPTO
  REPO --> DB
  CRYPTO --> KS
  KS --> INSTALL
  CRYPTO -->|"DEK = HKDF(uid, install_secret)"| REPO
```

### Layer 1 — database file encryption (SQLCipher)

- One encrypted SQLite file per **device install**: `{appDocuments}/member/member.db`
- Passphrase `DBP` = 32-byte random, stored in **flutter_secure_storage** (iOS Keychain / Android Keystore)
- `sqflite_sqlcipher` (or Drift + sqlcipher) opens DB with `PRAGMA key`
- Protects at rest if filesystem is copied without Keystore access

### Layer 2 — per-user content encryption (double encrypt)

Sensitive JSON/text columns encrypted **again** with a **Data Encryption Key (DEK)** unique to the signed-in user:

```
DEK_user = HKDF-SHA256(
  ikm     = install_secret || app_salt,
  salt    = UTF8(record_id),          // Firebase uid
  info    = "ouroboros.member.v1",
  length  = 32
)
```

- `record_id` = `records.id` = Firebase Auth uid ([01-users-root.md](./01-users-root.md))
- `install_secret` = device-bound 32 B random (Layer 1 sibling — never leaves secure storage)
- `app_salt` = constant build-time pepper (obfuscation only — not sole security)

**Encrypt at rest in DB:**

| Column type | Layer 2 |
|-------------|---------|
| PHI blobs: journal body, coach notes, lab OCR JSON, chat messages, intake archive | **Yes** — `BLOB` ciphertext + nonce |
| Structured day data: program_items, food nutrients, biomarker readings | **Optional v1** — SQLCipher only; add field encryption in v2 |
| IDs, dates, booleans, counts | **No** — query indexes need plaintext |

**Envelope format** (stored in `TEXT` or `BLOB` column):

```json
{
  "v": 1,
  "alg": "aes-256-gcm",
  "nonce": "<base64 12 bytes>",
  "ct": "<base64 ciphertext>"
}
```

Use Dart `encrypt` package (already in `pubspec.yaml`) with `DEK_user`.

---

## 2. Key lifecycle

### 2.1 First launch (no user)

```
1. Generate install_secret (32 B) → secure storage key "ouroboros_install_secret"
2. Generate DBP (32 B) → secure storage key "ouroboros_db_passphrase"
3. Create SQLCipher DB; run migrations (empty schema)
```

### 2.2 User signs in (uid known)

```
1. record_id ← FirebaseAuth.currentUser.uid
2. DEK ← derive(record_id, install_secret)
3. UPSERT records row (id = record_id) — see 01 DDL
4. Optional: wipe previous user's encrypted rows if different uid on same device
```

### 2.3 Sign out

```
1. Close DB connection
2. Zeroize DEK in memory (drop reference)
3. Do NOT delete install_secret or DB file (offline re-login)
4. Clear in-memory caches; gate UI until re-auth
```

### 2.4 Account switch (same device)

```
1. DELETE FROM all tables WHERE record_id = :old_uid  (or TRUNCATE user-scoped tables)
2. Derive new DEK for new uid
3. Import/sync new user data
```

### 2.5 Lost device

Without Keystore + DBP, `member.db` is unreadable. Without uid, DEK cannot be recomputed for Layer 2 columns even if DBP leaked.

---

## 3. Database layout

### 3.1 Single-user vs multi-user file

**Recommended v1:** one active `record_id` per DB file; switching users truncates user-scoped tables.

All user tables include `record_id TEXT NOT NULL REFERENCES records(id)`.

### 3.2 Migration versioning

```sql
CREATE TABLE schema_migrations (
  version     INTEGER NOT NULL PRIMARY KEY,
  applied_at  TEXT NOT NULL
);
```

Apply DDL from docs in order:

| Version | Source doc | Tables |
|--------:|------------|--------|
| 1 | 01 | `records`, `user_preferences` |
| 2 | 02 | `intake_submissions` |
| 3 | 03 | `program_days`, `program_items`, `goals`, `supplement_plan` |
| 4 | 07 | `food_entries` |
| 5 | 08 | `sleep_log` |
| 6 | 09 | `nutrient_*`, `nutrient_day_adjustments` |
| 7 | 10 | `fasting_state`, `fasting_sessions` |
| 8 | 11 | exercise / workout tables |
| 9 | 12 | catalog cache tables (read-only sync) |
| 10 | 13–15 | biomarkers, labs |
| 11 | 16 | coach_items |
| 12 | 17 | community_* |
| 13 | 18 | journal_days, check_in_log |
| 14 | 19 | mind_*, meditation_* |
| 15 | 20 | coach_chats, coach_chat_messages |
| 16 | 21 | cycle_profile, cycle_days |
| 17 | 22 | friend_circle_* (local cache of groups user belongs to) |
| 18 | 23 | pantry_*, shopping_*, meal_prep_sessions |

### 3.3 Suggested directory structure (Flutter)

```
lib/member_db/
  member_database.dart       # open SQLCipher, migrations
  member_crypto_service.dart # DEK derive, seal/open JSON blobs
  repositories/
    program_day_repository.dart
    food_entries_repository.dart
    ...
  mappers/
    program_day_mapper.dart  # Firestore shape ↔ SQL row
```

---

## 4. Repository pattern (Firestore → SQL)

Every callsite in [FIRESTORE-CODE-AUDIT](./FIRESTORE-CODE-AUDIT.md) should move to a repository method.

### 4.1 Interface example

```dart
abstract class ProgramDayRepository {
  Stream<ProgramDay?> watchDay(String recordId, DateTime planDate);
  Future<void> upsertCheckIn(String recordId, DateTime planDate, CheckInPayload p);
  Future<void> upsertV2Insights(String recordId, DateTime planDate, Map<String, dynamic> v2Insights);
  Future<void> upsertItem(ProgramItem item);
  Future<void> markItemCompleted(String itemId, CompletionPayload p);
}
```

### 4.2 Cutover flag

```dart
class MemberDataConfig {
  static bool useLocalSql = false; // flip per domain during migration
}
```

Replace:

```dart
// Before
FirebaseFirestore.instance.collection('users').doc(uid).collection('programData')...

// After
context.read<ProgramDayRepository>().watchDay(uid, date);
```

### 4.3 Mapper responsibilities

| Firestore | SQL |
|-----------|-----|
| camelCase maps | snake_case columns + JSON |
| `Timestamp` | ISO8601 `TEXT` |
| `FieldValue.increment` | SQL `UPDATE col = col + ?` |
| nested `dailyCompletionStatus` on goals | **gone** — only `program_items` |
| `dailySummary` doc | `program_days.v2_insights` |

---

## 5. One-time Firestore → local import

Run **once per user** after login (background isolate recommended).

```
Phase A — bootstrap
  records ← users/{uid} + records/1
  user_preferences ← biomarker_prefs, scheduleSettings, recPref, cloudAppSave ui_seen

Phase B — templates
  goals, supplement_plan, exercise templates

Phase C — time-series (batched by date range, last 90–365 days)
  programData + task_completions → program_days + program_items
  foodEntries, sleepLog, fasting, cycle_days, journal

Phase D — heavy / binary
  lab_documents (files → local storage paths + metadata in SQL)
  coach_items, aiCoach messages

Phase E — social / optional
  circle_groups membership cache, community_items cache

Phase F — verify
  row counts vs Firestore count queries
  spot-check scorecard + V2 Daily + nutrient tracker
```

**Idempotency:** use Firestore doc id as SQL PK where possible; `INSERT OR REPLACE`.

**Encrypted columns:** run `MemberCryptoService.sealJson(dek, payload)` before INSERT on flagged tables.

---

## 6. Implementation sketch (Dart)

### 6.1 Open encrypted database

```dart
import 'package:sqflite_sqlcipher/sqflite_sqlcipher.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

Future<Database> openMemberDatabase() async {
  const storage = FlutterSecureStorage();
  var dbp = await storage.read(key: 'ouroboros_db_passphrase');
  dbp ??= _generateBase64Secret();
  if (dbp == await storage.read(key: 'ouroboros_db_passphrase')) {
    // already stored
  } else {
    await storage.write(key: 'ouroboros_db_passphrase', value: dbp);
  }
  final path = join(await getApplicationDocumentsDirectory().then((d) => d.path), 'member', 'member.db');
  await Directory(dirname(path)).create(recursive: true);
  return openDatabase(
    path,
    password: dbp,
    version: 18,
    onCreate: (db, v) async => MemberMigrations.apply(db, v),
    onUpgrade: (db, oldV, newV) async => MemberMigrations.upgrade(db, oldV, newV),
  );
}
```

> Add `sqflite_sqlcipher` to `pubspec.yaml` when implementing — plain `sqflite` is not encrypted.

### 6.2 Derive per-user DEK

```dart
import 'dart:convert';
import 'package:cryptography/cryptography.dart';

Future<SecretKey> deriveUserDek({
  required String recordId,
  required List<int> installSecret,
}) async {
  final hkdf = Hkdf(hmac: Hmac.sha256(), outputLength: 32);
  return hkdf.deriveKey(
    secretKey: SecretKey(installSecret),
    nonce: utf8.encode(recordId),
    info: utf8.encode('ouroboros.member.v1'),
  );
}
```

### 6.3 Seal / open sensitive JSON

```dart
Future<String> sealJson(SecretKey dek, Map<String, dynamic> obj) async {
  final algo = AesGcm.with256bits();
  final nonce = algo.newNonce();
  final box = await algo.encrypt(utf8.encode(jsonEncode(obj)), secretKey: dek, nonce: nonce);
  return jsonEncode({
    'v': 1,
    'alg': 'aes-256-gcm',
    'nonce': base64Encode(box.nonce),
    'ct': base64Encode(box.cipherText + box.mac.bytes),
  });
}
```

---

## 7. Sync & backend writers (n8n / agents)

Many collections are **written by backend**, not the app:

| Writer | Collections | Local strategy |
|--------|-------------|----------------|
| n8n ProgramDayGen | `programData`, `v2_insights` | Pull via HTTPS/cloud function → UPSERT local |
| n8n food pipeline | `foodEntries` pending docs | Same |
| n8n labs | `userLabValues`, `labs` | Import → `lab_documents` |
| App only | pantry, scorecard completions, journal | Direct SQL |

During transition: **dual-write optional** (Firestore + SQL) behind feature flag until SQL-only.

---

## 8. Security checklist

- [ ] `DBP` and `install_secret` only in secure storage — never in SharedPreferences
- [ ] DEK only in memory; no log/Analytics payload
- [ ] SQL dumps disabled in release (`debugPrint` guards)
- [ ] Jailbreak/root detection policy (product decision)
- [ ] Biometric gate before opening DB (optional product layer)
- [ ] Background snapshot excludes `member/` folder from iCloud unless encrypted backup approved

---

## 9. Testing

| Test | Pass criteria |
|------|----------------|
| Cold start | DB opens with Keystore passphrase |
| Re-login same uid | DEK stable; rows readable |
| New uid same device | old rows purged or isolated |
| Program day round-trip | scorecard write → read matches Firestore golden JSON |
| Cipher tamper | flip byte in `ct` → decrypt throws |
| Migration vN→vN+1 | schema_migrations increments; no data loss |

Run app checks: `python scripts/run_checks.py` after repository wiring.

---

## 10. Work tracking

Use [FIRESTORE-CODE-AUDIT.md](./FIRESTORE-CODE-AUDIT.md) detail files — check off each file as its repository lands.

Example PR titles:

- `feat(member-db): SQLCipher bootstrap + migrations v1–3`
- `refactor(program): ProgramDayRepository replaces programData/task_completions`
- `refactor(v2-daily): read v2_insights from program_days`

---

*End of local SQL encryption migration guide.*
