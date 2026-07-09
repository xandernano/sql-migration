# SQL Migration Proposal — Collection 17: Community hub (feed + calendar + inbox)

**Source audit:** Codebase Audit 1 §5 (community/discover tabs)  
**Status:** Draft v1  
**Related:** [16-coach-hub.md](./16-coach-hub.md) (parallel inbox pattern)

---

## 0. Scope

**One member-facing layer** for discover, social, scheduling, surveys, and push — not 10 parallel Firestore streams.

| Legacy | Unified |
|--------|---------|
| `notifications` | `community_items` `kind: notification` |
| `surveys` + responses | `kind: survey` |
| `events` + `event_rsvps` | `kind: event` |
| `victory_posts` | `kind: victory` |
| `connection_posts` | `kind: connection` |
| `BusinessContent` | `kind: content` |
| `content_clips` (highlights) | `kind: clip` |
| `classes` + `appointments` (class) | `kind: class_session` |
| `appointments` (1:1) | `kind: appointment` |
| `class_waitlist` | `member_state.waitlist` on class items |

**Business authoring:** `community_catalog` (templates/assets).  
**Member context:** `community_hub` (membership + prefs).  
**Excluded:** business admin ops pipelines (full clip production) — only **published** clips surface as `kind: clip`.

---

## 1. Design principles

1. **Glanceable list rows** — promoted columns: `kind`, `title`, `summary`, `status`, `starts_at`, `priority`.
2. **Nested `payload`** — type-specific body; snapshot at publish/assign.
3. **Nested `member_state`** — read, RSVP, survey answers, waitlist — per member on same row.
4. **One query** for home discover tab + filters by `kind`.

---

## 2. Identity

```text
record_id      — member (records.id)
business_id    — gym / org scope (nullable for global content)
kind           — see §4
status         — draft | published | active | completed | cancelled | archived
member_state   — JSON — this member's interaction
```

---

## 3. Full JSON — `community_hub`

One row per member (primary business / community context).

```json
{
  "record_id": "rec_abc123",
  "primary_business_id": "biz_ouroboros_demo",
  "memberships": [
    {
      "business_id": "biz_ouroboros_demo",
      "location_id": "loc_downtown",
      "role": "member",
      "joined_at": "2026-01-15T00:00:00.000Z"
    }
  ],
  "prefs": {
    "feed_kinds": ["event", "victory", "connection", "content", "notification"],
    "default_location_id": "loc_downtown",
    "push_enabled": true
  },
  "updated_at": "2026-06-25T18:00:00.000Z"
}
```

---

## 4. Full JSON — `community_catalog` (business library)

Published templates/assets — not shown until materialized as `community_items`.

### 4a. Class template

```json
{
  "id": "class_hiit_45",
  "business_id": "biz_ouroboros_demo",
  "kind": "class_template",
  "title": "HIIT 45",
  "body": {
    "location_id": "loc_downtown",
    "capacity": 20,
    "duration_min": 45,
    "recurrence": "Mon,Wed,Fri 6:00 AM",
    "coach_id": "coach_001",
    "category": "HIIT",
    "level": "intermediate",
    "tags": ["cardio", "group"],
    "image_url": "https://...",
    "series": {
      "series_id": "series_summer_shred",
      "series_name": "Summer Shred",
      "start_date": "2026-06-01",
      "weeks": 6
    }
  },
  "published": true,
  "updated_at": "2026-06-01T00:00:00.000Z"
}
```

### 4b. Discover content asset

```json
{
  "id": "content_welcome_video",
  "business_id": "biz_ouroboros_demo",
  "kind": "content_asset",
  "title": "Welcome to the community",
  "body": {
    "description": "How to get the most from your membership.",
    "media": {
      "storage_path": "business/biz_ouroboros_demo/content/welcome.mp4",
      "file_url": "https://...",
      "mime": "video/mp4"
    },
    "link": { "text": "Book a tour", "url": "https://..." },
    "location": { "lat": 40.7128, "lng": -74.0060 },
    "tags": ["onboarding"]
  },
  "published": true,
  "updated_at": "2026-05-01T00:00:00.000Z"
}
```

---

## 5. Full JSON — `community_items` (member-facing)

One row per feed/calendar/inbox entity visible to members.

### 5a. Notification

```json
{
  "id": "ci_notif_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "notification",
  "status": "published",
  "priority": 50,
  "title": "Holiday hours",
  "summary": "Gym closed July 4th",
  "starts_at": null,
  "ends_at": null,
  "published_at": "2026-06-24T10:00:00.000Z",
  "payload": {
    "body": "We will be closed on July 4th. Enjoy the holiday!",
    "category": "announcement",
    "tags": ["hours"],
    "broadcast_id": "notif_holiday_july4",
    "legacy_notification_id": "abc123"
  },
  "member_state": {
    "read_at": null,
    "dismissed_at": null
  }
}
```

### 5b. Survey (action required)

```json
{
  "id": "ci_survey_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "survey",
  "status": "active",
  "priority": 40,
  "title": "How are we doing?",
  "summary": "2-minute NPS survey",
  "starts_at": "2026-06-20T00:00:00.000Z",
  "ends_at": "2026-07-20T00:00:00.000Z",
  "published_at": "2026-06-20T00:00:00.000Z",
  "payload": {
    "survey_type": "nps",
    "questions": [
      { "id": "q_nps", "label": "How likely are you to recommend us?", "type": "scale_0_10" },
      { "id": "q_why", "label": "What could we improve?", "type": "text" }
    ],
    "legacy_survey_id": "survey_nps_q2"
  },
  "member_state": {
    "read_at": "2026-06-21T09:00:00.000Z",
    "completed_at": null,
    "answers": null
  }
}
```

After submit: `member_state.completed_at`, `member_state.answers: { "q_nps": 9, "q_why": "..." }`, `status: completed`.

### 5c. Event + RSVP

```json
{
  "id": "ci_event_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "event",
  "status": "published",
  "priority": 30,
  "title": "Member BBQ",
  "summary": "Sat Jun 28 · 5 PM · rooftop",
  "starts_at": "2026-06-28T17:00:00.000Z",
  "ends_at": "2026-06-28T20:00:00.000Z",
  "published_at": "2026-06-15T00:00:00.000Z",
  "payload": {
    "description": "Food, games, and community.",
    "location_id": "loc_downtown",
    "legacy_event_id": "evt_bbq_001"
  },
  "member_state": {
    "rsvp": "going",
    "rsvp_at": "2026-06-18T12:00:00.000Z"
  }
}
```

### 5d. Victory post (social)

```json
{
  "id": "ci_victory_001",
  "record_id": null,
  "business_id": "biz_ouroboros_demo",
  "kind": "victory",
  "status": "published",
  "priority": 10,
  "title": "30-day streak!",
  "summary": "Alex hit a 30-day training streak",
  "starts_at": "2026-06-25T08:00:00.000Z",
  "ends_at": null,
  "published_at": "2026-06-25T08:00:00.000Z",
  "payload": {
    "author_record_id": "rec_member_xyz",
    "author_display": "Alex M.",
    "body": "Never missed a scheduled workout this month.",
    "post_type": "streak",
    "legacy_victory_id": "vp_001"
  },
  "member_state": {
    "read_at": null,
    "cheered": false
  }
}
```

`record_id` null = broadcast to all members in `business_id`; filter by hub membership.

### 5e. Connection post (partner / accountability)

```json
{
  "id": "ci_conn_001",
  "record_id": null,
  "business_id": "biz_ouroboros_demo",
  "kind": "connection",
  "status": "published",
  "priority": 8,
  "title": "Looking for lifting partner",
  "summary": "Tue/Thu mornings · intermediate",
  "starts_at": "2026-06-24T14:00:00.000Z",
  "ends_at": null,
  "published_at": "2026-06-24T14:00:00.000Z",
  "payload": {
    "author_record_id": "rec_member_abc",
    "body": "Training for a meet — need a spotter Tue/Thu 6 AM.",
    "post_type": "workout_partner",
    "legacy_connection_id": "cp_001"
  },
  "member_state": {
    "read_at": null,
    "interested": false
  }
}
```

### 5f. Discover content

```json
{
  "id": "ci_content_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "content",
  "status": "published",
  "priority": 5,
  "title": "Welcome to the community",
  "summary": "3 min video · onboarding",
  "starts_at": null,
  "ends_at": null,
  "published_at": "2026-05-01T00:00:00.000Z",
  "payload": {
    "catalog_id": "content_welcome_video",
    "description": "How to get the most from your membership.",
    "media": {
      "storage_path": "business/biz_ouroboros_demo/content/welcome.mp4",
      "file_url": "https://...",
      "mime": "video/mp4"
    },
    "link": { "text": "Book a tour", "url": "https://..." }
  },
  "member_state": {
    "viewed_at": null,
    "favorited": false
  }
}
```

### 5g. Class session (bookable instance)

```json
{
  "id": "ci_class_20260626_0600",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "class_session",
  "status": "published",
  "priority": 35,
  "title": "HIIT 45",
  "summary": "Thu 6:00 AM · 12/20 spots · Downtown",
  "starts_at": "2026-06-26T06:00:00.000Z",
  "ends_at": "2026-06-26T06:45:00.000Z",
  "published_at": "2026-06-01T00:00:00.000Z",
  "payload": {
    "catalog_id": "class_hiit_45",
    "location_id": "loc_downtown",
    "coach_id": "coach_001",
    "capacity": 20,
    "booked_count": 12,
    "category": "HIIT",
    "level": "intermediate",
    "legacy_appointment_id": "appt_class_001"
  },
  "member_state": {
    "booking_status": "booked",
    "booked_at": "2026-06-20T10:00:00.000Z",
    "waitlist": null
  }
}
```

**Waitlist state:**

```json
"member_state": {
  "booking_status": "waitlisted",
  "waitlist": { "position": 3, "added_at": "2026-06-25T07:00:00.000Z", "notified_at": null }
}
```

### 5h. 1:1 appointment

```json
{
  "id": "ci_appt_001",
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "kind": "appointment",
  "status": "active",
  "priority": 45,
  "title": "Coach check-in",
  "summary": "Fri 10:00 AM · 30 min · telehealth",
  "starts_at": "2026-06-27T10:00:00.000Z",
  "ends_at": "2026-06-27T10:30:00.000Z",
  "published_at": "2026-06-18T00:00:00.000Z",
  "payload": {
    "coach_id": "coach_001",
    "location_id": "loc_downtown",
    "appointment_type": "coaching",
    "booking_type": "membership",
    "credits_used": 0,
    "telehealth": {
      "enabled": true,
      "video_link": "https://zoom.us/j/..."
    },
    "room_id": null,
    "notes": "",
    "legacy_appointment_id": "appt_001"
  },
  "member_state": {
    "confirmed_at": "2026-06-18T00:00:00.000Z",
    "reminder_24h_sent": true,
    "reminder_1h_sent": false
  }
}
```

### 5i. Highlight clip (discover)

```json
{
  "id": "ci_clip_001",
  "record_id": null,
  "business_id": "biz_ouroboros_demo",
  "kind": "clip",
  "status": "published",
  "priority": 12,
  "title": "Member transformation highlight",
  "summary": "45 sec · Summer Shred",
  "starts_at": "2026-06-22T00:00:00.000Z",
  "ends_at": null,
  "published_at": "2026-06-22T00:00:00.000Z",
  "payload": {
    "media": {
      "storage_path": "business/biz_ouroboros_demo/clips/highlight_001.mp4",
      "file_url": "https://..."
    },
    "session_type": "group_class",
    "is_highlight": true,
    "legacy_clip_id": "clip_001"
  },
  "member_state": {
    "viewed_at": null
  }
}
```

---

## 6. Member views (derived)

### 6a. Discover feed

```json
{
  "record_id": "rec_abc123",
  "business_id": "biz_ouroboros_demo",
  "sections": {
    "action_required": [
      { "id": "ci_survey_001", "kind": "survey", "title": "How are we doing?", "priority": 40 }
    ],
    "upcoming": [
      { "id": "ci_class_20260626_0600", "kind": "class_session", "title": "HIIT 45", "starts_at": "2026-06-26T06:00:00.000Z" },
      { "id": "ci_appt_001", "kind": "appointment", "title": "Coach check-in", "starts_at": "2026-06-27T10:00:00.000Z" },
      { "id": "ci_event_001", "kind": "event", "title": "Member BBQ", "starts_at": "2026-06-28T17:00:00.000Z" }
    ],
    "social": [
      { "id": "ci_victory_001", "kind": "victory", "title": "30-day streak!" },
      { "id": "ci_conn_001", "kind": "connection", "title": "Looking for lifting partner" }
    ],
    "discover": [
      { "id": "ci_content_001", "kind": "content", "title": "Welcome to the community" },
      { "id": "ci_clip_001", "kind": "clip", "title": "Member transformation highlight" }
    ]
  }
}
```

Built in app from one query + `kind` grouping.

### 6b. SQL — home tab

```sql
-- Inbox + upcoming (member-specific + broadcast for their business)
SELECT id, kind, title, summary, status, starts_at, priority, payload, member_state
FROM community_items
WHERE (record_id = ? OR (record_id IS NULL AND business_id = ?))
  AND status IN ('published', 'active')
ORDER BY
  CASE WHEN json_extract(member_state, '$.completed_at') IS NULL
       AND kind IN ('survey', 'notification') THEN 0 ELSE 1 END,
  COALESCE(starts_at, published_at) ASC;
```

---

## 7. Per-member state rows (broadcast items)

Broadcast posts (`record_id IS NULL`) need **per-member** `member_state`. Two options:

| Approach | When |
|----------|------|
| **A.** Duplicate row per member on first view | Simple queries, more rows |
| **B.** `community_item_states` child table | `(item_id, record_id)` → `member_state` |

**Recommended: B**

```json
{
  "item_id": "ci_victory_001",
  "record_id": "rec_abc123",
  "state": {
    "read_at": "2026-06-25T09:00:00.000Z",
    "cheered": true
  },
  "updated_at": "2026-06-25T09:00:00.000Z"
}
```

Member-specific items (appointments, surveys targeted) keep `member_state` inline on `community_items`.

---

## 8. SQL DDL

```sql
CREATE TABLE community_hub (
  record_id             TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  primary_business_id   TEXT,
  memberships           TEXT NOT NULL DEFAULT '[]',
  prefs                 TEXT NOT NULL DEFAULT '{}',
  updated_at            TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE community_catalog (
  id            TEXT NOT NULL,
  business_id   TEXT NOT NULL,
  kind          TEXT NOT NULL CHECK (kind IN ('class_template','content_asset','event_series')),
  title         TEXT NOT NULL DEFAULT '',
  body          TEXT NOT NULL DEFAULT '{}',
  published     INTEGER NOT NULL DEFAULT 1,
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (business_id, id)
);

CREATE TABLE community_items (
  id              TEXT NOT NULL PRIMARY KEY,
  record_id       TEXT REFERENCES records(id) ON DELETE CASCADE,
  business_id     TEXT NOT NULL,
  kind            TEXT NOT NULL CHECK (kind IN (
                    'notification','survey','event','victory','connection',
                    'content','clip','class_session','appointment'
                  )),
  status          TEXT NOT NULL DEFAULT 'published',
  priority        INTEGER NOT NULL DEFAULT 0,
  title           TEXT NOT NULL DEFAULT '',
  summary         TEXT NOT NULL DEFAULT '',
  starts_at       TEXT,
  ends_at         TEXT,
  published_at    TEXT NOT NULL,
  payload         TEXT NOT NULL DEFAULT '{}',
  member_state    TEXT NOT NULL DEFAULT '{}',
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_community_items_member ON community_items (record_id, status, starts_at);
CREATE INDEX idx_community_items_business ON community_items (business_id, kind, published_at DESC);
CREATE INDEX idx_community_items_calendar ON community_items (record_id, starts_at)
  WHERE kind IN ('class_session','appointment','event');

CREATE TABLE community_item_states (
  item_id       TEXT NOT NULL REFERENCES community_items(id) ON DELETE CASCADE,
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  state         TEXT NOT NULL DEFAULT '{}',
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (item_id, record_id)
);
```

---

## 9. Legacy import

| Legacy | Target |
|--------|--------|
| `notifications` (targeted) | `community_items` kind=notification |
| `surveys` | kind=survey |
| `events` | kind=event |
| `event_rsvps` | `member_state.rsvp` or `community_item_states` |
| `victory_posts` | kind=victory (broadcast) |
| `connection_posts` | kind=connection |
| `BusinessContent` | catalog + kind=content |
| `content_clips` (highlight) | kind=clip |
| `classes` | `community_catalog` class_template |
| `appointments` | kind=class_session or appointment |
| `class_waitlist` | `member_state.waitlist` |

Normalize `business_id` / `busId` / `business_id` field variants on import.

---

## 10. Platform content (global CMS — condensed)

Not member inbox — **read-mostly catalog** for app shell (parallel to [12](./12-global-catalogs.md)).

**`platform_content`** — single table, `scope: global | business`.

```json
{
  "id": "protocol_overview_v3",
  "scope": "global",
  "kind": "protocol_copy",
  "title": "Ouroboros Protocol Overview",
  "body": {
    "sections": [
      { "id": "intro", "heading": "Welcome", "markdown": "..." },
      { "id": "pillars", "heading": "Four pillars", "markdown": "..." }
    ]
  },
  "published": true,
  "updated_at": "2026-06-01T00:00:00.000Z"
}
```

Replaces top-level `protocol_content` stream docs. `appInfo.callLink` → `platform_content` kind=`app_links`.

---

## 11. Cross-links

| Doc | Link |
|-----|------|
| [16](./16-coach-hub.md) | Coach 1:1 may also appear as `kind: appointment` |
| [01](./01-users-root.md) | `business_id` on user/records |

---

## 12. SQL audit

| Issue | Fix |
|-------|-----|
| 7+ Firestore streams on Ouroboros load | One `community_items` query + hub |
| Broadcast vs targeted | `record_id` nullable + `community_item_states` |
| Class template vs instance | `community_catalog` vs `kind: class_session` |
| Mixed snake_case / camelCase | Import adapter only |
| Survey answers scattered | `member_state.answers` on item |

---

## 13. Next (audit order)

| # | Collection |
|---|------------|
| 18 | User utilities (journal, referrals, prefs branch) | [18-user-utilities.md](./18-user-utilities.md) |

---

*End of collection 17 (v1).*

<!-- AUTO:CODE_AUDIT -->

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

<!-- END:CODE_AUDIT -->
