# SQL Migration Proposal — Collection 19: Mind map, identity loops, meditation

**Source audit:** Codebase Audit 1 §3.5 (`programData.meditations`); Ouroboros Mind Map + Identity Loops tools (not in audit inventory — gap filled)  
**Status:** Draft v1  
**Related:** [03-program-data.md](./03-program-data.md), [12-global-catalogs.md](./12-global-catalogs.md), [18-user-utilities.md](./18-user-utilities.md)

---

## 0. Scope

| Legacy | SQL |
|--------|-----|
| `users/{uid}/mind-map/{docId}` | **`mind_days`** — thoughts per day (nested) |
| `users/{uid}/identity-loops/{patternId}/occurrences/*` | **`mind_days.occurrences[]`** (or inline on thought) |
| `programData.meditations[]` | **`program_items`** `category: meditation` — [03](./03-program-data.md) |
| `meditation_audio_data` (global) | **`catalog_meditation_tracks`** — read-only catalog |
| Guided session completion | **`meditation_sessions`** — append log |

**Local quiz answers:** `identity_loops_quiz_answers`, `mind_map_answers` → **`user_preferences.sections.mind`** ([18](./18-user-utilities.md) utilities branch).

---

## 1. Design principles

1. **One row per day for mind** — same `plan_date` key as program / journal.
2. **Thought = pattern** — identity loop `patternId` == mind-map thought `id`.
3. **Scheduled vs session** — program day holds schedule + scorecard completion; `meditation_sessions` holds actual listen time / track used.
4. **No parallel arrays** — `correlation[]` + `strength[]` stay paired lists on each thought (fixed width per thought, not cross-doc).

---

## 2. Full JSON — `mind_days`

**PK:** `(record_id, plan_date)`

```json
{
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",

  "thoughts": [
    {
      "id": "thought_001",
      "name": "I never have time to meal prep",
      "user_input": "Felt rushed all week, skipped prep again",
      "date_label": "ww: 2026-06-25",
      "pending": false,
      "correlation": ["Time Management", "Nutrition"],
      "strength": [8, 6],
      "processing_model": {
        "trigger": "Sunday evening",
        "belief": "No time",
        "behavior": "Order takeout"
      },
      "archetypes": { "primary": "achiever", "shadow": "overwhelmed" },
      "domains": { "health": 0.8, "work": 0.6 },
      "rewritten_loop": {
        "new_belief": "30 min prep saves 3h stress",
        "micro_action": "Prep one lunch item Sunday"
      }
    }
  ],

  "occurrences": [
    {
      "pattern_id": "thought_001",
      "at": "2026-06-25T19:30:00.000Z",
      "severity": 4,
      "alignment_with_corrected": 7,
      "energy_level": 5
    }
  ],

  "updated_at": "2026-06-25T21:00:00.000Z"
}
```

### Legacy import

| Legacy path | Target |
|-------------|--------|
| `mind-map` where `date == 'ww: yyyy-MM-dd'` | append to `thoughts[]` for that `plan_date` |
| `identity-loops/{id}/occurrences` | `occurrences[]` with `pattern_id = id` |
| `rewrittenLoop` on mind-map doc | `thoughts[].rewritten_loop` |

---

## 3. Full JSON — `user_preferences.sections.mind`

Quiz / UI state — not daily content.

```json
{
  "sections": {
    "mind": {
      "identity_quiz_completed": true,
      "identity_quiz_answers": {
        "q1": "growth",
        "q2": "relational"
      },
      "mind_map_onboarding_seen": true,
      "default_view": "map"
    }
  }
}
```

---

## 4. Program day — scheduled meditation ([03](./03-program-data.md))

Scorecard reads `programData.meditations`; SQL uses `program_items` with `category = 'meditation'`.

```json
{
  "id": "med_breathwork_pm",
  "category": "meditation",
  "meditation_type": "Breathwork",
  "scheduled_time": "9:00 PM",
  "duration_minutes": 15,
  "track_id": "track_breathwork_15",
  "completed": true,
  "completed_at": "2026-06-25T21:05:00.000Z",
  "completion_issues": null,
  "completion_notes": "Used guided track",
  "alignment_score": 88,
  "session_id": "ms_20260625_2105"
}
```

**Scorecard mark complete** → sets `completed`, `completed_at`, optional `session_id` link.

---

## 5. Full JSON — `catalog_meditation_tracks` (global)

From top-level `meditation_audio_data` — bundled or synced read-only.

```json
{
  "id": "track_breathwork_15",
  "track_type": "Breathwork",
  "track_name": "Box breathing 15 min",
  "definition": "4-4-4-4 nasal breathing",
  "audio_path": "assets/audios/breathwork_15.mp3",
  "duration_minutes": 15,
  "published": true
}
```

Add to [12](./12-global-catalogs.md) catalog family or ship as seed JSON in app bundle.

---

## 6. Full JSON — `meditation_sessions` (session log)

Actual listen / practice — can differ from scheduled type or duration.

```json
{
  "id": "ms_20260625_2105",
  "record_id": "rec_abc123",
  "plan_date": "2026-06-25",
  "program_item_id": "med_breathwork_pm",
  "track_id": "track_breathwork_15",
  "meditation_type": "Breathwork",
  "started_at": "2026-06-25T21:00:00.000Z",
  "ended_at": "2026-06-25T21:12:00.000Z",
  "duration_minutes": 12,
  "completed": true,
  "source": "scorecard"
}
```

| `source` | When |
|----------|------|
| `scorecard` | User checked meditation on success scorecard (auto-create session stub) |
| `guided_player` | Finished in-app audio player |
| `manual` | Logged without schedule row |

---

## 7. SQL DDL

```sql
CREATE TABLE mind_days (
  record_id     TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date     TEXT NOT NULL,
  thoughts      TEXT NOT NULL DEFAULT '[]',
  occurrences   TEXT NOT NULL DEFAULT '[]',
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (record_id, plan_date)
);

CREATE TABLE meditation_sessions (
  id                TEXT NOT NULL PRIMARY KEY,
  record_id         TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date         TEXT NOT NULL,
  program_item_id   TEXT,
  track_id          TEXT,
  meditation_type   TEXT NOT NULL DEFAULT '',
  started_at        TEXT NOT NULL,
  ended_at          TEXT,
  duration_minutes  INTEGER,
  completed         INTEGER NOT NULL DEFAULT 1,
  source            TEXT NOT NULL DEFAULT 'manual',
  body              TEXT NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_meditation_sessions_day
  ON meditation_sessions (record_id, plan_date DESC);

CREATE TABLE catalog_meditation_tracks (
  id                TEXT NOT NULL PRIMARY KEY,
  track_type        TEXT NOT NULL DEFAULT '',
  track_name        TEXT NOT NULL DEFAULT '',
  definition        TEXT NOT NULL DEFAULT '',
  audio_path        TEXT NOT NULL DEFAULT '',
  duration_minutes  INTEGER,
  published         INTEGER NOT NULL DEFAULT 1
);
```

---

## 8. Cross-links

| Doc | Link |
|-----|------|
| [03](./03-program-data.md) | `program_items` meditation rows + completion |
| [18](./18-user-utilities.md) | `sections.mind` quiz prefs |
| [12](./12-global-catalogs.md) | optional merge of `catalog_meditation_tracks` |

---

## 9. SQL audit

| Issue | Fix |
|-------|-----|
| Mind map missing from audit §2 | `mind_days` |
| Identity loops subcollection sprawl | `occurrences[]` on same day row |
| Meditation only in program array | + `meditation_sessions` for actuals |
| Global audio in Firestore | `catalog_meditation_tracks` seed |

---

*End of collection 19 (v1).*

<!-- AUTO:CODE_AUDIT -->

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `19-mind`

- **SQL target:** `mind_days, meditation_sessions`
- **Repository:** `MindRepository + MeditationRepository`
- **References:** 79 lines in 10 files

#### Domain SQL

**Read:**
```sql
See 19-mind-meditation.md
```

**Write:**
```sql
INSERT OR REPLACE mind_days / meditation_sessions
```

**Dart watch:** `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)`  
**Dart write:** `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)`  
**Cache (read):** L2 mind; L3 meditation catalog tracks  
**Cache (write):** L2

**Efficiency:** Program meditations stay on program_items — mind repo for tool-specific graph only.

#### `lib/backend/backend.dart`

#### Line 9518 — `stream`

```dart
/// Functions to query MeditationAudioDataRecords (as a Stream and as a Future).
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9519 — `stream`

```dart
Future<int> queryMeditationAudioDataRecordCount({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9524 — `stream`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9529 — `stream`

```dart
Stream<List<MeditationAudioDataRecord>> queryMeditationAudioDataRecord({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9535 — `stream`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9536 — `stream`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9542 — `reference`

```dart
Future<List<MeditationAudioDataRecord>> queryMeditationAudioDataRecordOnce({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9548 — `schema_helper`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9549 — `reference`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9554 — `reference`

```dart
Future<FFFirestorePage<MeditationAudioDataRecord>>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9555 — `reference`

```dart
queryMeditationAudioDataRecordPage({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9560 — `reference`

```dart
required PagingController<DocumentSnapshot?, MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9565 — `schema_helper`

```dart
MeditationAudioDataRecord.collection,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9566 — `reference`

```dart
MeditationAudioDataRecord.fromSnapshot,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 9578 — `reference`

```dart
?.listen((List<MeditationAudioDataRecord> data) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/backend/schema/meditation_audio_data_record.dart`

#### Line 11 — `reference`

```dart
class MeditationAudioDataRecord extends FirestoreRecord {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 12 — `reference`

```dart
MeditationAudioDataRecord._(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 47 — `stream`

```dart
FirebaseFirestore.instance.collection('meditation_audio_data');
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 49 — `stream`

```dart
static Stream<MeditationAudioDataRecord> getDocument(DocumentReference ref) =>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 50 — `stream`

```dart
ref.snapshots().map((s) => MeditationAudioDataRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 52 — `stream`

```dart
static Future<MeditationAudioDataRecord> getDocumentOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 54 — `stream`

```dart
ref.get().then((s) => MeditationAudioDataRecord.fromSnapshot(s));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 56 — `stream`

```dart
static MeditationAudioDataRecord fromSnapshot(DocumentSnapshot snapshot) =>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 57 — `stream`

```dart
MeditationAudioDataRecord._(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 62 — `get`

```dart
static MeditationAudioDataRecord getDocumentFromData(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks; prefer watch over repeated get() |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 66 — `reference`

```dart
MeditationAudioDataRecord._(reference, mapFromFirestore(data));
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 70 — `reference`

```dart
'MeditationAudioDataRecord(reference: ${reference.path}, data: $snapshotData)';
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 77 — `reference`

```dart
other is MeditationAudioDataRecord &&
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 81 — `schema_helper`

```dart
Map<String, dynamic> createMeditationAudioDataRecordData({
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `Schema glue only — wire `MindRepository + MeditationRepository` instead of Record class` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 99 — `reference`

```dart
class MeditationAudioDataRecordDocumentEquality
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 100 — `reference`

```dart
implements Equality<MeditationAudioDataRecord> {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 101 — `reference`

```dart
const MeditationAudioDataRecordDocumentEquality();
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 104 — `reference`

```dart
bool equals(MeditationAudioDataRecord? e1, MeditationAudioDataRecord? e2) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 112 — `reference`

```dart
int hash(MeditationAudioDataRecord? e) => const ListEquality()
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 116 — `reference`

```dart
bool isValidKey(Object? o) => o is MeditationAudioDataRecord;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/custom_code/widgets/identity_loops.dart`

#### Line 324 — `add`

```dart
.collection('identity-loops')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 343 — `get`

```dart
.collection('identity-loops')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks; prefer watch over repeated get() |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 419 — `update`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 428 — `delete`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `MindRepository + MeditationRepository.delete... (soft delete or DELETE FROM mind_days, meditation_sessions, catalog_meditation_tracks)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 594 — `stream`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/custom_code/widgets/mind_map.dart`

#### Line 818 — `add`

```dart
.collection('mind-map')
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.upsertMapNode(...); meditationRepo.logSession(...)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/mind/sleep_wind_down_dialog/sleep_wind_down_dialog_model.dart`

#### Line 18 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/mind/sleep_wind_down_dialog/sleep_wind_down_dialog_widget.dart`

#### Line 276 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_desktop/guided_meditations_desktop_model.dart`

#### Line 65 — `reference`

```dart
MeditationAudioDataRecord? healthAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 68 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_desktop/guided_meditations_desktop_widget.dart`

#### Line 1379 — `stream`

```dart
List<MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1381 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1404 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1405 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1412 — `reference`

```dart
itemCount: dynamicRadioMeditationAudioDataRecordList.length,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1414 — `reference`

```dart
final dynamicRadioMeditationAudioDataRecord = dynamicRadioMeditationAudioDataRecordList[dynamicRadioIndex];
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1423 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.reference.id,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1430 — `reference`

```dart
'Key4aa_${dynamicRadioMeditationAudioDataRecord.reference.id}',
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1432 — `reference`

```dart
parameter1: dynamicRadioMeditationAudioDataRecord.trackName,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1441 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.definition,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1486 — `stream`

```dart
MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1488 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1519 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1520 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1533 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList.length,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1537 — `reference`

```dart
final dynamicRadioMeditationAudioDataRecord =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1538 — `reference`

```dart
dynamicRadioMeditationAudioDataRecordList[dynamicRadioIndex];
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1552 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.reference.id,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1559 — `reference`

```dart
'Key91c_${dynamicRadioMeditationAudioDataRecord.reference.id}',
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1561 — `reference`

```dart
parameter1: dynamicRadioMeditationAudioDataRecord.trackName,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1570 — `reference`

```dart
dynamicRadioMeditationAudioDataRecord.definition,
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 2641 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 2683 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_mobile/guided_meditations_mobile_model.dart`

#### Line 28 — `reference`

```dart
List<MeditationAudioDataRecord>? trackDPreviousSnapshot;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 52 — `reference`

```dart
MeditationAudioDataRecord? guideAudio;
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### `lib/pages/more/more_resources/guided_meditations/guided_meditations_mobile/guided_meditations_mobile_widget.dart`

#### Line 843 — `stream`

```dart
MeditationAudioDataRecord>>(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 845 — `stream`

```dart
queryMeditationAudioDataRecord(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.watchMap(recordId); meditationRepo.watchSessions(recordId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 854 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 855 — `reference`

```dart
trackDMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 858 — `reference`

```dart
!const ListEquality(MeditationAudioDataRecordDocumentEquality()).equals(trackDMeditationAudioDataRecordList, _model.trackDPreviousSnapshot)) {
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 891 — `reference`

```dart
List<MeditationAudioDataRecord>
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 892 — `reference`

```dart
trackDMeditationAudioDataRecordList =
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 902 — `reference`

```dart
options: trackDMeditationAudioDataRecordList
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

#### Line 1656 — `reference`

```dart
await queryMeditationAudioDataRecordOnce(
```

| | |
|---|---|
| **Repository** | `MindRepository + MeditationRepository` |
| **SQL tables** | `mind_days, meditation_sessions, catalog_meditation_tracks` |
| **Dart swap** | `mindRepo.getIdentityLoops(recordId)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 mind; L3 meditation catalog tracks |
| **Efficiency** | Program meditations stay on program_items — mind repo for tool-specific graph only. |

<!-- END:CODE_AUDIT -->
