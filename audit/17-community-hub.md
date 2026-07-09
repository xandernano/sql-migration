# Code audit mirror — 17-community-hub.md

Canonical copy embedded in [17-community-hub.md](./17-community-hub.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `17-community`

- **SQL target:** `community_hub, community_items`
- **Repository:** `CommunityRepository`
- **References:** 71 lines in 16 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM community_items WHERE hub_id = ? ORDER BY sort_at DESC LIMIT ?
```

**Write:**
```sql
INSERT OR REPLACE community_item_states ...
```

**Dart watch:** `communityRepo.watchFeed(recordId); watchCalendar(recordId)`  
**Dart write:** `communityRepo.setItemState(recordId, itemId, read/rsvp/...)`  
**Cache (read):** L2 local state; L4 CMS content sync  
**Cache (write):** L2

**Efficiency:** One hub row per member — fan-in top-level events/classes/posts streams.

#### `lib/backend/backend.dart`

#### Line 12816 — `stream`

```dart
/// Functions to query NotificationsRecords (H8)
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12817 — `stream`

```dart
Stream<List<NotificationsRecord>> queryNotificationsRecord({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12823 — `stream`

```dart
NotificationsRecord.collection,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12824 — `stream`

```dart
NotificationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12830 — `reference`

```dart
Future<List<NotificationsRecord>> queryNotificationsRecordOnce({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12836 — `stream`

```dart
NotificationsRecord.collection,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 12837 — `stream`

```dart
NotificationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 13087 — `stream`

```dart
/// Functions to query VictoryPostsRecords
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 13088 — `stream`

```dart
Stream<List<VictoryPostsRecord>> queryVictoryPostsRecord({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 13094 — `stream`

```dart
VictoryPostsRecord.collection,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 13095 — `stream`

```dart
VictoryPostsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/announcements_record.dart`

#### Line 39 — `stream`

```dart
FirebaseFirestore.instance.collection('announcements');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/calendar_record.dart`

#### Line 37 — `stream`

```dart
? parent.collection('calendar')
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 41 — `stream`

```dart
parent.collection('calendar').doc(id);
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/classes_record.dart`

#### Line 110 — `stream`

```dart
FirebaseFirestore.instance.collection('classes');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 114 — `stream`

```dart
businessRef(businessId).collection('classes');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/connection_posts_record.dart`

#### Line 46 — `stream`

```dart
FirebaseFirestore.instance.collection('connection_posts');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/content_clips_record.dart`

#### Line 72 — `stream`

```dart
FirebaseFirestore.instance.collection('content_clips');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/event_rsvps_record.dart`

#### Line 37 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('event_rsvps');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/events_record.dart`

#### Line 42 — `collection_ref`

```dart
FirebaseFirestore.instance.collection('events');
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/notifications_record.dart`

#### Line 8 — `reference`

```dart
class NotificationsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 9 — `reference`

```dart
NotificationsRecord._(DocumentReference reference, Map<String, dynamic> data)
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 65 — `stream`

```dart
static Stream<NotificationsRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 66 — `stream`

```dart
ref.snapshots().map((s) => NotificationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 68 — `stream`

```dart
static Future<NotificationsRecord> getDocumentOnce(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 69 — `stream`

```dart
ref.get().then((s) => NotificationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 71 — `stream`

```dart
static NotificationsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 72 — `stream`

```dart
NotificationsRecord._(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 79 — `get`

```dart
'NotificationsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync; prefer watch over repeated get() |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 86 — `reference`

```dart
other is NotificationsRecord &&
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 90 — `schema_helper`

```dart
Map<String, dynamic> createNotificationsRecordData({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `Schema glue only — wire `CommunityRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/schema/victory_posts_record.dart`

#### Line 7 — `reference`

```dart
class VictoryPostsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 8 — `reference`

```dart
VictoryPostsRecord._(DocumentReference reference, Map<String, dynamic> data)
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 54 — `reference`

```dart
static VictoryPostsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 55 — `reference`

```dart
VictoryPostsRecord._(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 62 — `reference`

```dart
'VictoryPostsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 69 — `reference`

```dart
other is VictoryPostsRecord &&
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 73 — `schema_helper`

```dart
Map<String, dynamic> createVictoryPostsRecordData({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `Schema glue only — wire `CommunityRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/backend/stub_collections.dart`

#### Line 2 — `reference`

```dart
// Import this file for queryContentClipsRecord, queryVictoryPostsRecord, etc.
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 39 — `stream`

```dart
Stream<List<VictoryPostsRecord>> queryVictoryPostsRecord({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 44 — `stream`

```dart
VictoryPostsRecord.collection,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 45 — `stream`

```dart
VictoryPostsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 50 — `stream`

```dart
Future<List<VictoryPostsRecord>> queryVictoryPostsRecordOnce({
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 55 — `stream`

```dart
VictoryPostsRecord.collection,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 56 — `stream`

```dart
VictoryPostsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/custom_code/widgets/h8_notifications_tab.dart`

#### Line 68 — `add`

```dart
await NotificationsRecord.collection.add(createNotificationsRecordData(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.setItemState(recordId, itemId, read/rsvp/...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 208 — `reference`

```dart
Future<void> _sendNotification(NotificationsRecord r) async {
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 218 — `reference`

```dart
Future<void> _resendNotification(NotificationsRecord r) async {
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 228 — `reference`

```dart
Future<void> _doSend(NotificationsRecord r, {required bool isResend}) async {
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 411 — `reference`

```dart
final Future<void> Function(NotificationsRecord) onSend;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 412 — `reference`

```dart
final Future<void> Function(NotificationsRecord) onResend;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 425 — `stream`

```dart
return StreamBuilder<List<NotificationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 426 — `stream`

```dart
stream: queryNotificationsRecord(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 492 — `reference`

```dart
final NotificationsRecord notification;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 493 — `reference`

```dart
final Future<void> Function(NotificationsRecord) onSend;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 494 — `reference`

```dart
final Future<void> Function(NotificationsRecord) onResend;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/custom_code/widgets/leaderboard_tab.dart`

#### Line 8 — `codegen_query`

```dart
import '/backend/stub_collections.dart' hide queryVictoryPostsRecord;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `Replace `query...` with `CommunityRepository` method at call site — do not add SQL to backend.dart` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 321 — `stream`

```dart
return StreamBuilder<List<VictoryPostsRecord>>(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 322 — `stream`

```dart
stream: queryVictoryPostsRecord(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 435 — `reference`

```dart
final VictoryPostsRecord post;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.getItem(itemId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 534 — `add`

```dart
await VictoryPostsRecord.collection.add(createVictoryPostsRecordData(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.setItemState(recordId, itemId, read/rsvp/...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/custom_code/widgets/marketing_retention_tab.dart`

#### Line 9 — `codegen_query`

```dart
import '/backend/stub_collections.dart' hide queryVictoryPostsRecord;
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `Replace `query...` with `CommunityRepository` method at call site — do not add SQL to backend.dart` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 1986 — `add`

```dart
await VictoryPostsRecord.collection.add(createVictoryPostsRecordData(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.setItemState(recordId, itemId, read/rsvp/...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 2065 — `stream`

```dart
return StreamBuilder<List<VictoryPostsRecord>>(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 2066 — `stream`

```dart
stream: queryVictoryPostsRecord(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/custom_code/widgets/operations_flows_tab.dart`

#### Line 1215 — `schema_helper`

```dart
await VictoryPostsRecord.collection
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `Schema glue only — wire `CommunityRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 1216 — `add`

```dart
.add(createVictoryPostsRecordData(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.setItemState(recordId, itemId, read/rsvp/...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 2096 — `stream`

```dart
return StreamBuilder<List<NotificationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 2097 — `stream`

```dart
stream: queryNotificationsRecord(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 2156 — `stream`

```dart
return StreamBuilder<List<VictoryPostsRecord>>(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |

#### Line 2157 — `stream`

```dart
stream: queryVictoryPostsRecord(
```

| | |
|---|---|
| **Repository** | `CommunityRepository` |
| **SQL tables** | `community_hub, community_items, community_item_states` |
| **Dart swap** | `communityRepo.watchFeed(recordId); watchCalendar(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local state; L4 CMS content sync → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | One hub row per member — fan-in top-level events/classes/posts streams. |
