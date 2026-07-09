# SQL Migration Proposal — Collection 16: Coach hub (unified deliverables)

**Source audit:** Codebase Audit 1 §3.14–3.20, assignments, recommendations  
**Status:** Draft v1  
**Excluded:** `aiCoach` chat → [20-ai-coach-chat.md](./20-ai-coach-chat.md); human coach messaging  
**Related:** [12-global-catalogs.md](./12-global-catalogs.md) (coach recipes), [15-lab-documents.md](./15-lab-documents.md) (lab fulfillment)

---

## 0. Scope

**One client-facing access layer** for everything a coach assigns or sends — not scattered subcollections.

| Legacy (client / coach paths) | Unified |
|-------------------------------|---------|
| `users/{coachUid}/protocolAssignments` + `protocols/{id}` | `coach_items` `kind: protocol` |
| `users/{coachUid}/programAssignments` + `programs/{id}` | `kind: program` |
| `users/{coachUid}/intakeForms` + `intakeResponses` | `kind: intake` |
| `users/{uid}/coachNotes` | `kind: note` |
| `users/{uid}/recommended_labs` | `kind: lab` |
| `users/{uid}/coachRecommendations` | `kind: supplement` |
| `users/{coach}/coachRecipes` + client merge | `kind: recipe` |
| Coach white-label on `users/{coachUid}` | `coach_hub.branding` |

**Client query:** `coach_hub` (relationship) + `coach_items` (inbox).  
**Coach authoring:** templates in `coach_templates` (coach-side library); assign → snapshot in `coach_items.payload`.

---

## 1. Problems fixed

| Today | Fix |
|-------|-----|
| 8+ collections, coach paths under coach UID | Client rows keyed by `record_id` |
| Client resolves `coach_id` → coach UID → N streams | One inbox stream |
| Template fetch + assignment join in app | Snapshot in `payload` at assign time |
| `recommended_labs` vs assignments vs notes | Single `kind` discriminator |
| Program progress on assignment doc only | `coach_items.progress` |

---

## 2. Identity

```text
record_id     — client (same as records.id)
coach_uid     — Firestore UID of coach user doc
coach_id      — app identifier on users.coach_id (e.g. "1")
coach_items.kind — protocol | program | intake | note | lab | supplement | recipe | resource
coach_items.status — pending | active | completed | dismissed | archived
```

---

## 3. Full JSON — `coach_hub`

One row per active client–coach link.

```json
{
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "coach_id": "1",
  "status": "active",
  "branding": {
    "display_name": "Jane Smith",
    "brand_color": "#ADD8E6",
    "logo_url": "https://storage.googleapis.com/.../coach_logo.png",
    "chat_background_color": "#1C1C1E"
  },
  "call_links": {
    "one_on_one": "https://cal.com/...",
    "group": "https://zoom.us/..."
  },
  "linked_at": "2026-06-01T00:00:00.000Z",
  "updated_at": "2026-06-25T12:00:00.000Z"
}
```

**No deliverables here** — only relationship + branding + call links (from coach user doc).

---

## 4. Full JSON — `coach_items` (unified inbox)

One row per deliverable. **`payload`** holds kind-specific body (snapshot at assign).

### 4a. Protocol

```json
{
  "id": "ci_proto_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "protocol",
  "status": "active",
  "priority": 10,
  "title": "Zone 2 Foundation",
  "summary": "4 weeks · 3x/week · aerobic base",
  "assigned_at": "2026-06-01T10:00:00.000Z",
  "due_at": null,
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "template_id": "proto_zone2_v1",
    "legacy_assignment_id": "asgn_proto_001",
    "category": "Cardio",
    "description": "Build aerobic base with low-intensity cardio.",
    "steps": ["Week 1: 20 min", "Week 2: 25 min", "Week 3: 30 min"],
    "client_instructions": "Keep HR in zone 2; nasal breathing.",
    "goal": "Improve VO2 base",
    "duration": "4 weeks",
    "frequency": "3x per week",
    "contraindications": "None",
    "coach_message": "Start with 20 min sessions"
  }
}
```

### 4b. Program (client updates progress)

```json
{
  "id": "ci_prog_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "program",
  "status": "active",
  "priority": 20,
  "title": "12-Week Metabolic Reset",
  "summary": "Improve metabolic flexibility",
  "assigned_at": "2026-06-01T10:00:00.000Z",
  "due_at": "2026-08-24T00:00:00.000Z",
  "completed_at": null,
  "read_at": "2026-06-02T08:00:00.000Z",
  "progress": {
    "pct": 0.35,
    "current_day": 28,
    "duration_days": 84
  },
  "payload": {
    "template_id": "prog_12week_metabolic",
    "legacy_assignment_id": "asgn_prog_001",
    "key_goal": "Improve metabolic flexibility",
    "description": "Structured nutrition and exercise program.",
    "coach_message": null
  }
}
```

### 4c. Intake form

```json
{
  "id": "ci_intake_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "intake",
  "status": "pending",
  "priority": 5,
  "title": "Health History",
  "summary": "Complete before your first session",
  "assigned_at": "2026-06-01T10:00:00.000Z",
  "due_at": "2026-06-15T23:59:59.000Z",
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "form_id": "form_health_history",
    "sections": [
      {
        "id": "sec_meds",
        "title": "Medications",
        "questions": [
          { "id": "q1_medications", "label": "Current medications", "type": "text" }
        ]
      }
    ],
    "response_id": null,
    "answers": null
  }
}
```

**After submit:** `status: completed`, `completed_at` set, `payload.response_id`, `payload.answers` filled.

### 4d. Note

```json
{
  "id": "ci_note_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "note",
  "status": "active",
  "priority": 0,
  "title": "Week 6 check-in",
  "summary": "Great progress on zone 2 this week.",
  "assigned_at": "2026-06-24T09:00:00.000Z",
  "due_at": null,
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "body": "Great progress on zone 2 this week. Let's increase duration next week.",
    "legacy_note_id": "note_20260624"
  }
}
```

### 4e. Lab recommendation → links [15](./15-lab-documents.md)

```json
{
  "id": "ci_lab_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "lab",
  "status": "pending",
  "priority": 15,
  "title": "Comprehensive Metabolic Panel",
  "summary": "Baseline metabolic panel",
  "assigned_at": "2026-06-20T14:00:00.000Z",
  "due_at": "2026-07-20T00:00:00.000Z",
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "lab_name": "Comprehensive Metabolic Panel",
    "biomarker_ids": ["glucose", "sodium", "potassium", "creatinine", "alt", "ast"],
    "reason": "Establish metabolic baseline before program week 4",
    "catalog_lab_order_id": "quest_comp_metabolic",
    "order_link": "https://...",
    "fulfilled_lab_doc_id": null
  }
}
```

When client uploads lab: set `fulfilled_lab_doc_id`, `status: completed`.

### 4f. Supplement recommendation

```json
{
  "id": "ci_supp_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "supplement",
  "status": "active",
  "priority": 8,
  "title": "Vitamin D3",
  "summary": "5000 IU daily",
  "assigned_at": "2026-06-10T11:00:00.000Z",
  "due_at": null,
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "name": "Vitamin D3",
    "dose": 5000,
    "unit": "IU",
    "type": "supplement",
    "legacy_recommendation_id": "rec_vitd_001"
  }
}
```

Optional: link to [03](./03-program-data.md) `supplement_plan` when coach adds to daily stack.

### 4g. Recipe

```json
{
  "id": "ci_recipe_001",
  "record_id": "rec_abc123",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "recipe",
  "status": "active",
  "priority": 3,
  "title": "Post-workout recovery bowl",
  "summary": "High protein · 25 min",
  "assigned_at": "2026-06-18T16:00:00.000Z",
  "due_at": null,
  "completed_at": null,
  "read_at": null,
  "progress": null,
  "payload": {
    "recipe_id": "coach_rec_001",
    "recipe_scope": "coach",
    "catalog_recipe_id": "coach_rec_001"
  }
}
```

Full recipe body lives in [12](./12-global-catalogs.md) `catalog_recipes` (`scope: coach`).

---

## 5. `coach_templates` (coach-side library)

Authoring storage under coach — not shown in client inbox until assigned.

```json
{
  "id": "proto_zone2_v1",
  "coach_uid": "coach_firebase_uid_xyz",
  "kind": "protocol",
  "title": "Zone 2 Foundation",
  "body": {
    "description": "Build aerobic base with low-intensity cardio.",
    "steps": ["Week 1: 20 min", "Week 2: 25 min", "Week 3: 30 min"],
    "category": "Cardio",
    "client_instructions": "Keep HR in zone 2",
    "goal": "Improve VO2 base",
    "duration": "4 weeks",
    "frequency": "3x per week",
    "contraindications": "None",
    "coach_notes_internal": "Internal only"
  },
  "updated_at": "2026-05-15T00:00:00.000Z"
}
```

**Assign flow:** copy `body` → `coach_items.payload` (+ `template_id`), set `record_id` = client.

---

## 6. Client inbox view (derived)

```json
{
  "record_id": "rec_abc123",
  "coach": {
    "display_name": "Jane Smith",
    "logo_url": "https://..."
  },
  "counts": {
    "pending": 2,
    "active": 5
  },
  "items": [
    { "id": "ci_intake_001", "kind": "intake", "status": "pending", "title": "Health History", "assigned_at": "..." },
    { "id": "ci_lab_001", "kind": "lab", "status": "pending", "title": "Comprehensive Metabolic Panel", "assigned_at": "..." },
    { "id": "ci_prog_001", "kind": "program", "status": "active", "title": "12-Week Metabolic Reset", "progress": { "pct": 0.35 } }
  ]
}
```

**SQL:**

```sql
SELECT id, kind, status, title, summary, assigned_at, progress, payload
FROM coach_items
WHERE record_id = ? AND status IN ('pending', 'active')
ORDER BY priority DESC, assigned_at DESC;
```

---

## 7. SQL DDL

```sql
CREATE TABLE coach_hub (
  record_id    TEXT NOT NULL PRIMARY KEY REFERENCES records(id) ON DELETE CASCADE,
  coach_uid    TEXT NOT NULL,
  coach_id     TEXT NOT NULL,
  status       TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','paused','ended')),
  branding     TEXT NOT NULL DEFAULT '{}',
  call_links   TEXT NOT NULL DEFAULT '{}',
  linked_at    TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at   TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_coach_hub_coach_uid ON coach_hub (coach_uid);

CREATE TABLE coach_items (
  id            TEXT NOT NULL PRIMARY KEY,
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  coach_uid     TEXT NOT NULL,
  kind          TEXT NOT NULL CHECK (kind IN (
                  'protocol','program','intake','note','lab','supplement','recipe','resource'
                )),
  status        TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                  'pending','active','completed','dismissed','archived'
                )),
  priority      INTEGER NOT NULL DEFAULT 0,
  title         TEXT NOT NULL DEFAULT '',
  summary       TEXT NOT NULL DEFAULT '',
  assigned_at   TEXT NOT NULL,
  due_at        TEXT,
  completed_at  TEXT,
  read_at       TEXT,
  progress      TEXT,
  payload       TEXT NOT NULL DEFAULT '{}',
  updated_at    TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_coach_items_inbox ON coach_items (record_id, status, assigned_at DESC);
CREATE INDEX idx_coach_items_kind ON coach_items (record_id, kind);
CREATE INDEX idx_coach_items_coach ON coach_items (coach_uid, record_id);

CREATE TABLE coach_templates (
  id          TEXT NOT NULL,
  coach_uid   TEXT NOT NULL,
  kind        TEXT NOT NULL CHECK (kind IN ('protocol','program','intake')),
  title       TEXT NOT NULL DEFAULT '',
  body        TEXT NOT NULL DEFAULT '{}',
  updated_at  TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (coach_uid, id)
);
```

---

## 8. Legacy import

| Legacy | Target |
|--------|--------|
| Resolve `coach_uid` from `users.coach_id` | `coach_hub` |
| `protocolAssignments` + `protocols` | `coach_items` kind=protocol |
| `programAssignments` + `programs` | kind=program + `progress` |
| `intakeForms` (open for client) | kind=intake pending |
| `intakeResponses` | update matching intake item |
| `coachNotes` | kind=note |
| `recommended_labs` | kind=lab |
| `coachRecommendations` | kind=supplement |
| `coachRecipes` assign/share | kind=recipe |
| Coach branding fields | `coach_hub.branding` |

**Coach-side collections** (`protocols`, `programs`, `intakeForms` templates) → `coach_templates`.

---

## 9. Cross-links

| Other doc | Link |
|-----------|------|
| [15](./15-lab-documents.md) | `payload.fulfilled_lab_doc_id` when lab uploaded |
| [12](./12-global-catalogs.md) | `payload.catalog_recipe_id`, `catalog_lab_order_id` |
| [03](./03-program-data.md) | optional supplement sync from `kind: supplement` |
| Chats | [20](./20-ai-coach-chat.md) `coach_chat_messages` — not in `coach_items` |

---

## 10. SQL audit

| Issue | Fix |
|-------|-----|
| Client queries coach UID paths | All rows on `record_id` |
| N parallel streams on home load | One `coach_items` query + optional `coach_hub` |
| Template drift after assign | Snapshot in `payload` |
| Mixed recommendation types | `kind` enum |
| Program progress updates | `progress` JSON column |

---

## 11. App adapter

| SQL | Firestore |
|-----|-----------|
| `coach_hub.coach_uid` | resolved coach document id |
| `coach_items.payload.template_id` | `protocolId` / `programId` / `form_id` |
| `coach_items.payload.legacy_*` | original doc ids for migration |
| Assign protocol | write coach + client paths during transition |

---

## 12. Next (audit order)

| # | Collection |
|---|------------|
| 17 | Community hub (feed + calendar) | [17-community-hub.md](./17-community-hub.md) |

---

*End of collection 16 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `16-coach`

- **SQL target:** `coach_items, coach_templates`
- **Repository:** `CoachHubRepository`
- **References:** 76 lines in 9 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM coach_items WHERE record_id = ? ORDER BY assigned_at DESC
```

**Write:**
```sql
INSERT OR REPLACE coach_items ...
```

**Dart watch:** `coachHubRepo.watchItems(recordId, kind: optional)`  
**Dart write:** `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake`  
**Cache (read):** L2 member items; L3 coach templates pulled by coach_user_id  
**Cache (write):** L2; template cache L3 invalidate on hasUpdate flag

**Efficiency:** Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates.

#### `lib/backend/backend.dart`

#### Line 13496 — `stream`

```dart
/// Functions to query CoachRecommendationsRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13497 — `stream`

```dart
Future<int> queryCoachRecommendationsRecordCount({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13503 — `stream`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13508 — `stream`

```dart
Stream<List<CoachRecommendationsRecord>> queryCoachRecommendationsRecord({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13515 — `stream`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13516 — `stream`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13522 — `reference`

```dart
Future<List<CoachRecommendationsRecord>> queryCoachRecommendationsRecordOnce({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13529 — `collection_ref`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13530 — `reference`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13535 — `reference`

```dart
Future<FFFirestorePage<CoachRecommendationsRecord>>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13536 — `reference`

```dart
queryCoachRecommendationsRecordPage({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13542 — `reference`

```dart
required PagingController<DocumentSnapshot?, CoachRecommendationsRecord>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13547 — `collection_ref`

```dart
CoachRecommendationsRecord.collection(parent),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13548 — `reference`

```dart
CoachRecommendationsRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13560 — `reference`

```dart
?.listen((List<CoachRecommendationsRecord> data) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/backend/schema/coach_recommendations_record.dart`

#### Line 10 — `reference`

```dart
class CoachRecommendationsRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 11 — `reference`

```dart
CoachRecommendationsRecord._(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 55 — `stream`

```dart
static Stream<CoachRecommendationsRecord> getDocument(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 57 — `stream`

```dart
ref.snapshots().map((s) => CoachRecommendationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 59 — `stream`

```dart
static Future<CoachRecommendationsRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 61 — `stream`

```dart
ref.get().then((s) => CoachRecommendationsRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 63 — `stream`

```dart
static CoachRecommendationsRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 64 — `stream`

```dart
CoachRecommendationsRecord._(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 69 — `get`

```dart
static CoachRecommendationsRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id; prefer watch over repeated get() |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 73 — `reference`

```dart
CoachRecommendationsRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 77 — `reference`

```dart
'CoachRecommendationsRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 84 — `reference`

```dart
other is CoachRecommendationsRecord &&
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 88 — `schema_helper`

```dart
Map<String, dynamic> createCoachRecommendationsRecordData({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `Schema glue only — wire `CoachHubRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 106 — `reference`

```dart
class CoachRecommendationsRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 107 — `reference`

```dart
implements Equality<CoachRecommendationsRecord> {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 108 — `reference`

```dart
const CoachRecommendationsRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 111 — `reference`

```dart
bool equals(CoachRecommendationsRecord? e1, CoachRecommendationsRecord? e2) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 119 — `reference`

```dart
int hash(CoachRecommendationsRecord? e) =>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 123 — `reference`

```dart
bool isValidKey(Object? o) => o is CoachRecommendationsRecord;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/backend/schema/recommended_lab_record.dart`

#### Line 65 — `stream`

```dart
? parent.collection('recommended_labs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 69 — `stream`

```dart
parent.collection('recommended_labs').doc(id);
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/classes_tab.dart`

#### Line 835 — `add`

```dart
await FirebaseFirestore.instance.collection('programs').add({
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; template cache L3 invalidate on hasUpdate flag |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 865 — `stream`

```dart
.collection('programs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1027 — `stream`

```dart
.collection('programs')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/coach_d_b_v2.dart`

#### Line 12477 — `collection_ref`

```dart
.collection('protocols');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 12489 — `stream`

```dart
.collection('protocolAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13278 — `collection_ref`

```dart
.collection('programs');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13289 — `stream`

```dart
.collection('programAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13597 — `collection_ref`

```dart
.collection('intakeForms');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 13608 — `stream`

```dart
.collection('intakeResponses');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 14630 — `set`

```dart
.collection('coachNotes')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.upsertItem(...); intakeResponses → coach_items kind=intake` |
| **SQL** | See domain SQL block above |
| **Cache** | L2; template cache L3 invalidate on hasUpdate flag |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 1628 — `collection_ref`

```dart
.collection('protocolAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1632 — `collection_ref`

```dart
.collection('programAssignments');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1634 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('protocols');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1636 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('programs');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1638 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeForms');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 1640 — `collection_ref`

```dart
_firestore.collection('users').doc(coachId).collection('intakeResponses');
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 2719 — `stream`

```dart
.collection('coachNotes')
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/chat/chat_main/chat_main_widget.dart`

#### Line 3587 — `stream`

```dart
StreamBuilder<List<CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3588 — `stream`

```dart
stream: queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3610 — `reference`

```dart
List<CoachRecommendationsRecord> columnCoachRecommendationsRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3611 — `reference`

```dart
if (columnCoachRecommendationsRecordList.isEmpty) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3617 — `reference`

```dart
children: List.generate(columnCoachRecommendationsRecordList.length, (columnIndex) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3618 — `reference`

```dart
final columnCoachRecommendationsRecord = columnCoachRecommendationsRecordList[columnIndex];
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 3658 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/diet/diet_supplement_plan/diet_supplement_plan_widget.dart`

#### Line 583 — `stream`

```dart
CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 585 — `stream`

```dart
queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 620 — `reference`

```dart
List<CoachRecommendationsRecord>
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 621 — `reference`

```dart
columnCoachRecommendationsRecordList =
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 630 — `reference`

```dart
columnCoachRecommendationsRecordList
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 633 — `reference`

```dart
final columnCoachRecommendationsRecord =
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 634 — `reference`

```dart
columnCoachRecommendationsRecordList[
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 699 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 725 — `reference`

```dart
columnCoachRecommendationsRecord.dose.toString(),
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 743 — `reference`

```dart
columnCoachRecommendationsRecord.mU,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### `lib/pages/overview/health/biomarker_estimation/health_order_labs/health_order_labs_widget.dart`

#### Line 553 — `stream`

```dart
StreamBuilder<List<CoachRecommendationsRecord>>(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 554 — `stream`

```dart
stream: queryCoachRecommendationsRecord(
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.watchItems(recordId, kind: optional)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 576 — `reference`

```dart
List<CoachRecommendationsRecord> columnCoachRecommendationsRecordList = snapshot.data!;
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 580 — `reference`

```dart
children: List.generate(columnCoachRecommendationsRecordList.length, (columnIndex) {
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 581 — `reference`

```dart
final columnCoachRecommendationsRecord = columnCoachRecommendationsRecordList[columnIndex];
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

#### Line 621 — `reference`

```dart
columnCoachRecommendationsRecord.name,
```

| | |
|---|---|
| **Repository** | `CoachHubRepository` |
| **SQL tables** | `coach_items, coach_templates (cached)` |
| **Dart swap** | `coachHubRepo.getItem(itemId); coachHubRepo.getTemplate(templateId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 member items; L3 coach templates pulled by coach_user_id |
| **Efficiency** | Replace 4 assignment collections with coach_items kind discriminator. Coach-side paths stay cloud until coach app migrates. |

<!-- END:CODE_AUDIT -->
