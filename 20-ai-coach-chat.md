# SQL Migration Proposal — Collection 20: AI coach chat (`aiCoach`)

**Source audit:** Codebase Audit 1 §3.12 — loaded in Ouroboros `initState`  
**Status:** Draft v1  
**Related:** [16-coach-hub.md](./16-coach-hub.md) (assignments/notes — **not** chat)

---

## 0. Scope

| Legacy | SQL |
|--------|-----|
| `users/{uid}/aiCoach/{msgId}` | **`coach_chat_messages`** |
| Multiple `chatId` threads | **`coach_chats`** header row per thread |

**Excluded:** `aiCoachBusiness` (business admin shell), human coach DMs, n8n backend logs.

---

## 1. Design principles

1. **Append-only messages** — stream by `chat_id`, order `sent_at`.
2. **Promoted columns** — `sent`, `role`, `text` for list UI; `body` for streaming/tool metadata.
3. **One active home chat** — app creates `chatId` per conversation; many historical chats allowed.

---

## 2. Full JSON — `coach_chats`

```json
{
  "id": "chat_abc123",
  "record_id": "rec_abc123",
  "title": "Ouroboros Coach",
  "kind": "ai_home",
  "last_message_at": "2026-06-25T14:30:00.000Z",
  "message_count": 42,
  "created_at": "2026-01-15T10:00:00.000Z"
}
```

---

## 3. Full JSON — `coach_chat_messages`

```json
{
  "id": "msg_001",
  "record_id": "rec_abc123",
  "chat_id": "chat_abc123",
  "role": "assistant",
  "sent": true,
  "text": "Welcome to Ouroboros. How can I help you today?",
  "sent_at": "2026-06-25T10:00:00.000Z",
  "body": {
    "streaming_text": "",
    "type": "message",
    "tool_name": null,
    "coach_persona_id": "ouroboros_coach",
    "legacy_ai_coach_id": "ouroboros_coach"
  }
}
```

**Streaming in progress:**

```json
{
  "id": "msg_002",
  "record_id": "rec_abc123",
  "chat_id": "chat_abc123",
  "role": "assistant",
  "sent": false,
  "text": "",
  "sent_at": "2026-06-25T14:30:00.000Z",
  "body": {
    "streaming_text": "Based on your sleep log…",
    "type": "message",
    "tool_name": null
  }
}
```

**Tool call message:**

```json
{
  "id": "msg_003",
  "record_id": "rec_abc123",
  "chat_id": "chat_abc123",
  "role": "assistant",
  "sent": true,
  "text": "Opening your diet tracker.",
  "sent_at": "2026-06-25T14:31:00.000Z",
  "body": {
    "type": "tool",
    "tool_name": "Diet",
    "streaming_text": ""
  }
}
```

| Legacy field | New |
|--------------|-----|
| `text` | `text` |
| `streamingText` | `body.streaming_text` |
| `timeStamp` | `sent_at` |
| `sent` | `sent` |
| `id` (persona) | `body.coach_persona_id` |
| `chatId` | `chat_id` |
| `type`, `toolName` | `body.type`, `body.tool_name` |

`role`: `user` when `sent: true` from member; `assistant` when coach/AI.

---

## 4. SQL DDL

```sql
CREATE TABLE coach_chats (
  id                TEXT NOT NULL PRIMARY KEY,
  record_id         TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  title             TEXT NOT NULL DEFAULT '',
  kind              TEXT NOT NULL DEFAULT 'ai_home',
  last_message_at   TEXT,
  message_count     INTEGER NOT NULL DEFAULT 0,
  created_at        TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE coach_chat_messages (
  id          TEXT NOT NULL PRIMARY KEY,
  record_id   TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  chat_id     TEXT NOT NULL REFERENCES coach_chats(id) ON DELETE CASCADE,
  role        TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
  sent        INTEGER NOT NULL DEFAULT 1,
  text        TEXT NOT NULL DEFAULT '',
  sent_at     TEXT NOT NULL,
  body        TEXT NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_coach_chat_messages_thread
  ON coach_chat_messages (chat_id, sent_at ASC);

CREATE INDEX idx_coach_chats_member
  ON coach_chats (record_id, last_message_at DESC);
```

---

## 5. Legacy import

Merge docs with same `chatId` into one `coach_chats` row; each doc → `coach_chat_messages`.

---

## 6. Cross-links

| Doc | Link |
|-----|------|
| [16](./16-coach-hub.md) | Coach **assignments** — not chat |
| [01](./01-users-root.md) | Daily AI quota fields **dropped** — enforce in cloud if needed |

---

*End of collection 20 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `20-aiCoach`

- **SQL target:** `coach_chats, coach_chat_messages`
- **Repository:** `CoachChatRepository`
- **References:** 102 lines in 9 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM coach_chat_messages WHERE chat_id = ? ORDER BY sent_at
```

**Write:**
```sql
INSERT INTO coach_chat_messages ...
```

**Dart watch:** `coachChatRepo.watchMessages(recordId, chatId)`  
**Dart write:** `coachChatRepo.appendMessage(...)`  
**Cache (read):** L2 watch; paginate LIMIT 50 before sent_at cursor  
**Cache (write):** L2; encrypt message body

**Efficiency:** Replace aiCoach flat collection with chat + messages — index chat_id not full scan.

#### `lib/backend/backend.dart`

#### Line 11205 — `stream`

```dart
/// Functions to query AiCoachRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11206 — `stream`

```dart
Future<int> queryAiCoachRecordCount({
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11212 — `stream`

```dart
AiCoachRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11217 — `stream`

```dart
Stream<List<AiCoachRecord>> queryAiCoachRecord({
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11224 — `stream`

```dart
AiCoachRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11225 — `stream`

```dart
AiCoachRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11231 — `reference`

```dart
Future<List<AiCoachRecord>> queryAiCoachRecordOnce({
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11238 — `collection_ref`

```dart
AiCoachRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11239 — `reference`

```dart
AiCoachRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11244 — `reference`

```dart
Future<FFFirestorePage<AiCoachRecord>> queryAiCoachRecordPage({
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11250 — `reference`

```dart
required PagingController<DocumentSnapshot?, AiCoachRecord> controller,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11254 — `collection_ref`

```dart
AiCoachRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11255 — `reference`

```dart
AiCoachRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11267 — `reference`

```dart
(page.dataStream)?.listen((List<AiCoachRecord> data) {
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/backend/schema/ai_coach_record.dart`

#### Line 10 — `reference`

```dart
class AiCoachRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 11 — `reference`

```dart
AiCoachRecord._(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 49 — `stream`

```dart
? parent.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 53 — `stream`

```dart
parent.collection('aiCoach').doc(id);
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 55 — `stream`

```dart
static Stream<AiCoachRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 56 — `stream`

```dart
ref.snapshots().map((s) => AiCoachRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 58 — `stream`

```dart
static Future<AiCoachRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 59 — `stream`

```dart
ref.get().then((s) => AiCoachRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 61 — `stream`

```dart
static AiCoachRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 62 — `stream`

```dart
AiCoachRecord._(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 67 — `stream`

```dart
static AiCoachRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 71 — `reference`

```dart
AiCoachRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 75 — `reference`

```dart
'AiCoachRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 82 — `reference`

```dart
other is AiCoachRecord &&
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 86 — `schema_helper`

```dart
Map<String, dynamic> createAiCoachRecordData({
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 107 — `reference`

```dart
class AiCoachRecordDocumentEquality implements Equality<AiCoachRecord> {
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 108 — `reference`

```dart
const AiCoachRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 111 — `reference`

```dart
bool equals(AiCoachRecord? e1, AiCoachRecord? e2) {
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 119 — `reference`

```dart
int hash(AiCoachRecord? e) =>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 123 — `reference`

```dart
bool isValidKey(Object? o) => o is AiCoachRecord;
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/components/ai_coach_dialog_widget.dart`

#### Line 423 — `stream`

```dart
child: StreamBuilder<List<AiCoachRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 424 — `stream`

```dart
stream: queryAiCoachRecord(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 444 — `reference`

```dart
List<AiCoachRecord> listViewAiCoachRecordList =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 451 — `reference`

```dart
itemCount: listViewAiCoachRecordList.length,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 453 — `reference`

```dart
final listViewAiCoachRecord =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 454 — `reference`

```dart
listViewAiCoachRecordList[listViewIndex];
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 457 — `reference`

```dart
if ((listViewAiCoachRecord.id !=
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 459 — `reference`

```dart
(listViewAiCoachRecord.sent == false))
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 550 — `reference`

```dart
if (listViewAiCoachRecord.id ==
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 599 — `reference`

```dart
listViewAiCoachRecord.text,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 631 — `reference`

```dart
if ((listViewAiCoachRecord.id !=
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 633 — `reference`

```dart
(listViewAiCoachRecord.sent == true))
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 679 — `reference`

```dart
listViewAiCoachRecord.text,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 973 — `reference`

```dart
await AiCoachRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 975 — `set`

```dart
.set(createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.appendMessage(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/custom_code/widgets/business_ouroboros_widget.dart`

#### Line 3439 — `stream`

```dart
final userMessageData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 3539 — `schema_helper`

```dart
final aiData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 3830 — `schema_helper`

```dart
final toolBlockData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 2126 — `reference`

```dart
// Save user message to Firestore aiCoachCD (same as exampleUI AiCoachRecord.createDoc().set).
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 2127 — `schema_helper`

```dart
final userMessageData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 2441 — `schema_helper`

```dart
final toolBlockData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 7255 — `stream`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7268 — `stream`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7337 — `get`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor; prefer watch over repeated get() |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7470 — `schema_helper`

```dart
final userMessageData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7476 — `schema_helper`

```dart
// Add chatId field manually (in case createAiCoachRecordData doesn't support it)
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7479 — `set`

```dart
await AiCoachRecord.createDoc(userRef).set(userMessageData);
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.appendMessage(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7614 — `delete`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `CoachChatRepository.delete... (soft delete or DELETE FROM coach_chats, coach_chat_messages)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7943 — `set`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.appendMessage(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7948 — `schema_helper`

```dart
final welcomeData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 7955 — `set`

```dart
await userRef.collection('aiCoach').doc().set(welcomeData);
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.appendMessage(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 8566 — `get`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor; prefer watch over repeated get() |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/custom_code/widgets/v2_daily.dart`

#### Line 570 — `stream`

```dart
.collection('aiCoach')
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 977 — `stream`

```dart
final userMessageData = createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 983 — `schema_helper`

```dart
// Add chatId field manually (in case createAiCoachRecordData doesn't support it)
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 986 — `set`

```dart
await AiCoachRecord.createDoc(_userReference!).set(userMessageData);
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.appendMessage(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; encrypt message body |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/pages/chat/ai_coach/ai_coach_widget.dart`

#### Line 670 — `stream`

```dart
List<AiCoachRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 671 — `stream`

```dart
stream: queryAiCoachRecord(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 698 — `reference`

```dart
List<AiCoachRecord>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 699 — `reference`

```dart
listViewAiCoachRecordList =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 707 — `reference`

```dart
listViewAiCoachRecordList
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 711 — `reference`

```dart
final listViewAiCoachRecord =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 712 — `reference`

```dart
listViewAiCoachRecordList[
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 716 — `reference`

```dart
if ((listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 720 — `reference`

```dart
(listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 840 — `reference`

```dart
if (listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 909 — `reference`

```dart
listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 936 — `reference`

```dart
if ((listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 940 — `reference`

```dart
(listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1005 — `reference`

```dart
listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1423 — `reference`

```dart
await AiCoachRecord.createDoc(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1426 — `schema_helper`

```dart
createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### `lib/pages/coach_only/coaching_dashboard/coach_client_overview/coach_client_overview_widget.dart`

#### Line 1708 — `stream`

```dart
List<AiCoachRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1710 — `stream`

```dart
queryAiCoachRecord(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.watchMessages(recordId, chatId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1741 — `reference`

```dart
List<AiCoachRecord>
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1742 — `reference`

```dart
listViewAiCoachRecordList =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1752 — `reference`

```dart
listViewAiCoachRecordList
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1756 — `reference`

```dart
final listViewAiCoachRecord =
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1757 — `reference`

```dart
listViewAiCoachRecordList[
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1761 — `reference`

```dart
if ((listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1765 — `reference`

```dart
(listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1847 — `reference`

```dart
if (listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1894 — `reference`

```dart
listViewAiCoachRecord.text,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1912 — `reference`

```dart
if ((listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1916 — `reference`

```dart
(listViewAiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 1959 — `reference`

```dart
listViewAiCoachRecord.text,
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 2329 — `reference`

```dart
await AiCoachRecord
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `coachChatRepo.getOrCreateDefaultChat(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

#### Line 2333 — `schema_helper`

```dart
createAiCoachRecordData(
```

| | |
|---|---|
| **Repository** | `CoachChatRepository` |
| **SQL tables** | `coach_chats, coach_chat_messages` |
| **Dart swap** | `Schema glue only — wire `CoachChatRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 watch; paginate LIMIT 50 before sent_at cursor |
| **Efficiency** | Replace aiCoach flat collection with chat + messages — index chat_id not full scan. |

<!-- END:CODE_AUDIT -->
