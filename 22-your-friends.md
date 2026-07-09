# SQL Migration Proposal — Collection 22: Your Friends (`circle_groups`)

**Source:** `your_friends_groups_tool.dart`, `friends_group_social_service.dart`  
**Status:** Draft v1 — condensed social layer (separate from [17 community hub](./17-community-hub.md))  
**Out of scope:** `MainProtocols`, SuperTracker, billing

---

## 0. Scope

Small private circles (≤8 members). Points, nudges, daily recaps, and task-completion activity. **Top-level** `circle_groups` — not under `users/{uid}`.

| Legacy Firestore | SQL |
|------------------|-----|
| `circle_groups/{groupId}` | `friend_circles` |
| `memberUids[]` on group doc | `friend_circles.member_uids` JSON array |
| `circle_groups/{id}/activity/{docId}` | `friend_circle_activity` |
| `circle_groups/{id}/nudges/{docId}` | `friend_circle_nudges` |
| `circle_groups/{id}/member_points/{uid}` | `friend_circle_member_points` |
| `circle_groups/{id}/daily_summaries/{yyyy-MM-dd}` | `friend_circle_day_recaps` |

**Hook:** after `program_items` completion → same as today’s `FriendsGroupSocialService.recordTaskCompletion` ([03 §6](./03-program-data.md)).

---

## 1. `friend_circles`

```json
{
  "id": "sunrise_squad_7k2",
  "group_name": "Sunrise Squad",
  "owner_uid": "uid_alice",
  "member_uids": ["uid_alice", "uid_bob", "uid_cara"],
  "max_members": 8,
  "created_at": "2026-06-01T14:22:00.000Z",
  "updated_at": "2026-06-25T09:10:00.000Z"
}
```

| Column | Firestore | Notes |
|--------|-----------|-------|
| `id` | doc id | join/share code |
| `group_name` | `groupName` | display title |
| `owner_uid` | `ownerUid` | creator |
| `member_uids` | `memberUids` | JSON string array; max 8 |
| `max_members` | `maxMembers` | default 8 |
| `created_at` / `updated_at` | timestamps | |

```sql
CREATE TABLE friend_circles (
  id            TEXT NOT NULL PRIMARY KEY,
  group_name    TEXT NOT NULL DEFAULT '',
  owner_uid     TEXT NOT NULL,
  member_uids   TEXT NOT NULL DEFAULT '[]',
  max_members   INT NOT NULL DEFAULT 8 CHECK (max_members > 0),
  created_at    TEXT NOT NULL,
  updated_at    TEXT NOT NULL
);
CREATE INDEX idx_friend_circles_owner ON friend_circles (owner_uid);
```

**Member names/avatars:** join `records` / `users` at read — not denormalized on circle row (except optional cache on activity/nudge rows).

---

## 2. `friend_circle_activity`

One row per member × day × task (idempotent doc id today: `{uid}_{date}_{taskKey}`).

```json
{
  "id": "uid_bob_2026-06-25_goal_stretch_routine",
  "circle_id": "sunrise_squad_7k2",
  "member_uid": "uid_bob",
  "member_display_name": "Bob M.",
  "plan_date": "2026-06-25",
  "task_id": "e2f3a4b5-c6d7-8901-ef23-456789012345",
  "task_title": "Morning stretch",
  "category": "Goal",
  "points": 10,
  "created_at": "2026-06-25T08:12:00.000Z"
}
```

```sql
CREATE TABLE friend_circle_activity (
  id                   TEXT NOT NULL PRIMARY KEY,
  circle_id            TEXT NOT NULL REFERENCES friend_circles(id) ON DELETE CASCADE,
  member_uid           TEXT NOT NULL,
  member_display_name  TEXT,
  plan_date            TEXT NOT NULL,
  task_id              TEXT NOT NULL,
  task_title           TEXT NOT NULL DEFAULT '',
  category             TEXT NOT NULL DEFAULT '',
  points               INT NOT NULL DEFAULT 10,
  created_at           TEXT NOT NULL
);
CREATE INDEX idx_fca_circle_day ON friend_circle_activity (circle_id, plan_date);
CREATE UNIQUE INDEX uq_fca_member_task_day
  ON friend_circle_activity (circle_id, member_uid, plan_date, task_id);
```

---

## 3. `friend_circle_nudges`

```json
{
  "id": "nudge_abc123",
  "circle_id": "sunrise_squad_7k2",
  "from_uid": "uid_alice",
  "to_uid": "uid_bob",
  "from_display_name": "Alice K.",
  "to_display_name": "Bob M.",
  "plan_date": "2026-06-25",
  "task_id": "e2f3a4b5-c6d7-8901-ef23-456789012345",
  "task_title": "Morning stretch",
  "category": "Goal",
  "message": "Alice says: you've got this on Morning stretch!",
  "settled": false,
  "settled_at": null,
  "created_at": "2026-06-25T07:55:00.000Z"
}
```

```sql
CREATE TABLE friend_circle_nudges (
  id                  TEXT NOT NULL PRIMARY KEY,
  circle_id           TEXT NOT NULL REFERENCES friend_circles(id) ON DELETE CASCADE,
  from_uid            TEXT NOT NULL,
  to_uid              TEXT NOT NULL,
  from_display_name   TEXT,
  to_display_name     TEXT,
  plan_date           TEXT NOT NULL,
  task_id             TEXT NOT NULL,
  task_title          TEXT NOT NULL DEFAULT '',
  category            TEXT NOT NULL DEFAULT '',
  message             TEXT NOT NULL DEFAULT '',
  settled             INTEGER NOT NULL DEFAULT 0,
  settled_at          TEXT,
  created_at          TEXT NOT NULL
);
CREATE INDEX idx_fcn_circle_day ON friend_circle_nudges (circle_id, plan_date);
CREATE INDEX idx_fcn_to_open ON friend_circle_nudges (circle_id, to_uid, settled)
  WHERE settled = 0;
```

**Settle on complete:** when `to_uid` completes `task_id` on `plan_date`, mark matching nudges `settled=true` and increment nudger `total_points` (+1 per unsettled nudge, aggregated).

---

## 4. `friend_circle_member_points`

Running leaderboard total per member per circle.

```json
{
  "circle_id": "sunrise_squad_7k2",
  "member_uid": "uid_bob",
  "display_name": "Bob M.",
  "total_points": 142,
  "updated_at": "2026-06-25T08:12:00.000Z"
}
```

```sql
CREATE TABLE friend_circle_member_points (
  circle_id     TEXT NOT NULL REFERENCES friend_circles(id) ON DELETE CASCADE,
  member_uid    TEXT NOT NULL,
  display_name  TEXT,
  total_points  INT NOT NULL DEFAULT 0,
  updated_at    TEXT NOT NULL,
  PRIMARY KEY (circle_id, member_uid)
);
```

---

## 5. `friend_circle_day_recaps`

Cached daily rollup (first writer wins). Derived from activity + nudges for that `plan_date`.

```json
{
  "circle_id": "sunrise_squad_7k2",
  "plan_date": "2026-06-25",
  "recap_totals": {
    "tasks_completed": 12,
    "task_points": 120,
    "nudges_sent": 4,
    "nudges_received": 3,
    "active_members": 3
  },
  "member_spotlights": [
    {
      "uid": "uid_bob",
      "name": "Bob M.",
      "tag": "Task Tornado",
      "emoji": "🔥",
      "subtitle": "5 tasks · 50 pts",
      "tasks_completed": 5,
      "task_points": 50,
      "nudges_sent": 1,
      "nudges_received": 0
    }
  ],
  "fun_labels": [
    "Most productive: Bob M. finished 5 tasks & goals.",
    "Top cheerleader: Alice K. sent 2 nudges."
  ],
  "created_at": "2026-06-25T23:59:00.000Z"
}
```

```sql
CREATE TABLE friend_circle_day_recaps (
  circle_id          TEXT NOT NULL REFERENCES friend_circles(id) ON DELETE CASCADE,
  plan_date          TEXT NOT NULL,
  recap_totals       TEXT NOT NULL DEFAULT '{}',
  member_spotlights  TEXT NOT NULL DEFAULT '[]',
  fun_labels         TEXT NOT NULL DEFAULT '[]',
  created_at         TEXT NOT NULL,
  PRIMARY KEY (circle_id, plan_date)
);
```

**`member_stats` map** from Firestore → recompute on write or store only in `recap_totals` + spotlights (drop redundant `memberStats` blob).

---

## 6. Lifecycle

```
1. Create circle → INSERT friend_circles (owner in member_uids)
2. Join by id → append uid to member_uids if under cap
3. Leave → remove uid; DELETE member_points row; purge activity/nudges for uid
4. Task complete (program_items) → UPSERT activity; bump member_points; settle nudges; refresh day_recap
5. Send nudge → INSERT nudge; trigger recap ensure
```

---

## 7. App mapping

| UI | Firestore | SQL |
|----|-----------|-----|
| Group list | `where memberUids array-contains uid` | `json_each(member_uids)` or sync table later |
| Group detail / recap | `daily_summaries/{date}` | `friend_circle_day_recaps` |
| Live today board | stream activity + nudges | same tables filtered by `plan_date` |
| Points chip | `member_points/{uid}` | `friend_circle_member_points` |

---

*End of collection 22.*
