# SQL migration audit — cross-cutting issues & fixes

**Date:** 2026-06-25  
**Scope:** `01-records`, `03-program-data`, `07-food-entries`  
**Verdict:** Design is **viable for SQL** after fixes below. Primary target: **SQLite** (Flutter local, one DB per logged-in user). Postgres dialect shown where it differs.

---

## 1. Critical — must fix before implementation

### 1.1 Missing `record_id` on child tables

**Issue:** `03` and `07` DDL use `plan_date` as PK / scope with **no user key**. Firestore paths are `users/{uid}/…`. Doc `01` §5 says child tables are keyed by `user_id` (= `records.id`).

**Risk:** Coach multi-client DB, tests with multiple users, or future sync — data collision.

**Fix:**

| Table | PK / unique scope |
|-------|-------------------|
| `program_days` | `(record_id, plan_date)` |
| `program_items` | `id` global UUID + `record_id` indexed |
| `goals`, `supplement_plan` | `id` + **`record_id NOT NULL`** |
| `food_entries` | `id` + **`record_id NOT NULL`** |

**Single-user SQLite shortcut:** one row in `records`; every query still `WHERE record_id = ?` for forward compatibility.

---

### 1.2 Circular FK: meal ↔ food entry

**Issue:** `program_items.food_entry_id` → `food_entries` AND `food_entries.program_meal_item_id` → `program_items`.

**Risk:** INSERT order deadlock; CASCADE surprises.

**Fix (recommended):**

- **Enforce FK one direction only:** `program_items.food_entry_id` → `food_entries(id) ON DELETE SET NULL`
- `food_entries.program_meal_item_id` — **plain TEXT, no FK** (optional back-link for debugging)
- Write order: `INSERT food_entries` → `UPDATE program_items SET food_entry_id = ?`

---

### 1.3 Polymorphic `plan_id` without referential integrity

**Issue:** `program_items.plan_id` points to `goals` **or** `supplement_plan` depending on `category`. SQL cannot FK one column to two tables.

**Fix:**

```sql
goal_id             TEXT REFERENCES goals(id) ON DELETE CASCADE,
supplement_plan_id  TEXT REFERENCES supplement_plan(id) ON DELETE CASCADE,

CHECK (
  (category = 'goal' AND goal_id IS NOT NULL AND supplement_plan_id IS NULL)
  OR (category = 'supplement' AND supplement_plan_id IS NOT NULL AND goal_id IS NULL)
  OR (category NOT IN ('goal','supplement') AND goal_id IS NULL AND supplement_plan_id IS NULL)
)
```

---

### 1.4 Materialization duplicates

**Issue:** Day-open job may `INSERT` goal/supplement rows twice.

**Fix:**

```sql
CREATE UNIQUE INDEX uq_program_goal_day
  ON program_items (record_id, plan_date, goal_id) WHERE category = 'goal';

CREATE UNIQUE INDEX uq_program_supplement_day
  ON program_items (record_id, plan_date, supplement_plan_id) WHERE category = 'supplement';
```

Use `INSERT … ON CONFLICT DO NOTHING` (SQLite 3.24+) or upsert.

---

### 1.5 `plan_date` vs timezone

**Issue:** Tracker buckets by **local calendar day** of `plannedTime`; stored timestamps may be UTC.

**Risk:** Off-by-one day near midnight; totals wrong.

**Fix:**

- Store `planned_at` as ISO UTC always.
- Set `plan_date` in app layer: `DateTime.local(y, m, d)` from `planned_at` using user TZ (persist `records.timezone` or device TZ).
- **Do not** derive `plan_date` only with `DATE(planned_at)` in SQL unless TZ is applied first.

---

### 1.6 Partial writes wipe JSON (app bug → SQL policy)

**Issue:** Tracker `_updateSingleFoodEntry` / bulk `_saveData` omit `diet_compliance`, ingredients, estimates.

**Fix for SQL repository layer:**

- **Never** replace row with partial payload.
- `UPDATE` only changed columns, OR merge JSON: `diet_compliance = COALESCE(excluded.diet_compliance, food_entries.diet_compliance)`.
- n8n pending merge must **preserve** `is_eaten`, `eaten_at`, `notes` (already in pipeline spec).

---

## 2. High — constraints & data shape

### 2.1 Rating CHECK too strict

**Issue:** `enjoyment_rating BETWEEN 1 AND 5` but `program_display_board` / `recipe_viewer` write **`0`**.

**Fix:** `CHECK (enjoyment_rating IS NULL OR enjoyment_rating BETWEEN 0 AND 5)` (same for satiety).

---

### 2.2 Nutrient key aliases (`Fat` vs `Fats`)

**Issue:** n8n totals use `Fats`; app `normalizeNutrientKey()` maps to `Fat`. Daily sum SQL using only `nutrients->>'Fat'` under-counts.

**Fix:**

- **Write path:** normalize keys on INSERT (Dart shared with SQL migration).
- **Read path:** aggregate view sums both:

```sql
-- Postgres
COALESCE((nutrients->>'Fat')::numeric, 0)
  + COALESCE((nutrients->>'Fats')::numeric, 0) AS fat
```

---

### 2.3 `diet_compliance` empty `{}` vs full schema

**Issue:** UI expects all **30 keys** after n8n; manual entries may store `{}`.

**Fix:**

- On read: run same `finalize_diet_compliance(raw, schema_fields)` as n8n (defaults false/0.0).
- On write (n8n path): always full map.
- Optional: JSON schema validation in repository tests.

---

### 2.4 JSON keys with spaces and `?`

**Issue:** `'Glycemic Index'`, `'Is Vegan?'` — valid in JSON; awkward in SQL paths.

**Postgres:** `diet_compliance->>'Glycemic Index'` — works.  
**SQLite:** `json_extract(diet_compliance, '$."Glycemic Index"')`.

**Fix:** Document dialect helpers; optional **generated columns** for hot fields (GI, GL) populated on write.

---

### 2.5 `prep_estimates` vs top-level Firestore camelCase

**Issue:** Firestore stores `insulinResponseProxy` at **root**; SQL doc uses nested `prep_estimates.insulin_response_proxy`.

**Fix:** Repository maps root ↔ nested on read/write, OR store flat snake_case columns for the 6 estimate fields. **Do not** lose fields on round-trip.

---

### 2.6 `records.goals` JSON vs `goals` table name collision

**Issue:** `01` intake distill has `"goals": { primary_issue, … }` on profile; `03` has `goals` habit template table.

**Fix:** Rename intake block to **`health_goals`** or **`intake_goals`** on `records` JSON to avoid ORM/query confusion.

---

## 3. Medium — dialect & performance

### 3.1 Postgres-only syntax in docs

| Feature | Postgres | SQLite |
|---------|----------|--------|
| `TIMESTAMPTZ` | native | `TEXT` ISO8601 + `datetime()` |
| `JSONB` | native | `TEXT` + `json()`/`json_extract()` |
| `COUNT(*) FILTER (WHERE …)` | yes | `SUM(CASE WHEN … THEN 1 END)` |
| `now()` | yes | `datetime('now')` |
| Partial indexes | yes | yes (3.8+) |
| Generated STORED cols | yes | yes (3.31+) |
| `ON CONFLICT` | yes | yes |

**Recommendation:** Implement repository with **Drift/sqflite** or raw SQLite first; keep Postgres DDL as server/analytics variant.

---

### 3.2 Large `nutrients` JSON (~433 keys × N entries)

**Issue:** Row size may reach tens of KB per entry.

**SQLite:** default max ~1MB per row — OK.  
**Indexes:** do not index full JSON; use macro generated columns or `daily_nutrient_totals` materialized view refreshed on eat-toggle.

---

### 3.3 Full nutrient rollup query

**Postgres** (expensive on large history):

```sql
SELECT plan_date, key, SUM(value::numeric)
FROM food_entries fe,
     LATERAL jsonb_each_text(fe.nutrients) AS t(key, value)
WHERE fe.record_id = $1 AND fe.is_eaten AND NOT fe.is_pending
GROUP BY 1, 2;
```

**SQLite:**

```sql
SELECT fe.plan_date, j.key, SUM(CAST(j.value AS REAL))
FROM food_entries fe,
     json_each(fe.nutrients) j
WHERE fe.record_id = ? AND fe.is_eaten = 1 AND fe.is_pending = 0
GROUP BY fe.plan_date, j.key;
```

**Performance:** For 1000 entries × 433 keys, prefer **incremental daily totals table** updated on eat/un-eat if charts lag.

---

### 3.4 Stream query parity

**Firestore:** `foodEntries.orderBy(loggedTimestamp desc).limit(1000)`.

**SQL:**

```sql
SELECT * FROM food_entries
WHERE record_id = ?
ORDER BY logged_at DESC
LIMIT 1000;
```

Index: `(record_id, logged_at DESC)`.

---

## 4. Program day (03) — additional checks

| Topic | Status | Note |
|-------|--------|------|
| Scorecard single query | ✓ | Join templates on split FK columns |
| Goal streaks | ✓ | `program_items WHERE goal_id = ? ORDER BY plan_date` |
| `every_other_day` / `every_3_days` | ⚠️ | Firestore uses inconsistent anchors (2024-01-01 vs `reference_date`); **materialization function must match enhanced_goal_tracker** |
| Fasting scorecard gap | ⚠️ | App change required — data model ready |
| `daily_goals_text` vs habit `goals` | ✓ | Different concepts; rename intake `goals` on records |
| Friends social on complete | ⚠️ | Hook on `program_items` UPDATE — not in DDL |

---

## 5. Food entries (07) — additional checks

| Topic | Status | Note |
|-------|--------|------|
| Full compliance map | ✓ | All 30 keys documented |
| Glucose / GI fields | ✓ | In `diet_compliance`; proxies in `prep_estimates` |
| Ingredients shape | ✓ | `[{name, grams}]` — convert at repository boundary |
| `dailyProgress` derived | ✓ | View or incremental table |
| NuPlan compliance | ✓ | Computed — not stored |
| `categoryPercentages` in dailyProgress | ⚠️ | Often empty in app today; derive as `{}` or compute from goals later |

---

## 6. Sleep logs (08) — additional checks

| Topic | Status | Note |
|-------|--------|------|
| No `n8n_` / `_n8n` in SQL | ✓ | Domain names; Firestore keys mapped at repository (§15 in 08) |
| `sleep_efficiency` 0–1 vs 0–100 | ✓ | Normalize to 0–1 on write; CHECK constraint |
| Analysis partial merge | ✓ | MERGE analysis columns only — never wipe manual times |
| Wearable storage | ✓ | `wearables_raw` (per source) → `wearables_normalized` (mean) → `calculated` (blend w/ manual) |
| Multi-source | ✓ | Keyed by `IntegrationsConfig.id`; `wearable_source_count` index |
| Manual vs wearable clobber | ✓ | Manual flat; device metrics never overwrite manual session |
| Conformed doc vs SQL normalize | ✓ | Firestore `conformed` = first-wins today; SQL `wearables_normalized` = **average** |
| `is_analyzed` filter | ✓ | Avoids JSON parse for metrics list |
| `anchor_date` TZ | ✓ | Same rule as `plan_date` — local calendar date in app |
| `debt_hours` / remainder | ✓ | Derived in view — not stored |
| JSON bags prefix strip | ✓ | `burden_scores`, `schedule_plan`, `flags` without legacy prefixes |
| Optional FK to `program_days` | ⚠️ | Same composite key; optional if orphan sleep rows OK |
| `source` values | ✓ | `sleep_analysis` replaces `n8n_sleep_algo_final` in SQL |

**Table order:** add `sleep_logs` after `program_days` (same `anchor_date` / `plan_date` key).

---

## 7. Corrected DDL skeleton (SQLite-oriented)

Apply to `03` and `07` when implementing:

```sql
-- All user-scoped tables
CREATE TABLE program_days (
  record_id       TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date       DATE NOT NULL,
  day_start_at    TEXT NOT NULL,  -- ISO8601
  -- … other columns …
  PRIMARY KEY (record_id, plan_date)
);

CREATE TABLE goals (
  id              TEXT PRIMARY KEY,
  record_id       TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  goal_name       TEXT NOT NULL,
  -- …
  UNIQUE (record_id, id)
);

CREATE TABLE program_items (
  id                  TEXT PRIMARY KEY,
  record_id           TEXT NOT NULL,
  plan_date           DATE NOT NULL,
  category            TEXT NOT NULL,
  goal_id             TEXT REFERENCES goals(id) ON DELETE CASCADE,
  supplement_plan_id  TEXT REFERENCES supplement_plan(id) ON DELETE CASCADE,
  food_entry_id       TEXT,  -- FK added after food_entries exists
  -- …
  FOREIGN KEY (record_id, plan_date) REFERENCES program_days(record_id, plan_date) ON DELETE CASCADE
);

CREATE TABLE food_entries (
  id                  TEXT PRIMARY KEY,
  record_id           TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  plan_date           DATE NOT NULL,
  planned_at          TEXT NOT NULL,
  logged_at           TEXT NOT NULL,
  nutrients           TEXT NOT NULL DEFAULT '{}',  -- JSON
  diet_compliance     TEXT NOT NULL DEFAULT '{}',
  prep_estimates      TEXT NOT NULL DEFAULT '{}',
  enjoyment_rating    INTEGER CHECK (enjoyment_rating IS NULL OR enjoyment_rating BETWEEN 0 AND 5),
  -- …
  program_meal_item_id TEXT  -- NO FK
);

CREATE INDEX idx_food_record_plan ON food_entries (record_id, plan_date);
CREATE INDEX idx_food_record_logged ON food_entries (record_id, logged_at DESC);
```

**Table creation order:** `records` → `goals`, `supplement_plan` → `program_days` → `food_entries` → `program_items` (adds FK to `food_entries`).

---

## 8. Implementation checklist

- [ ] Add `record_id` to every child table + composite PKs where needed
- [ ] Split `plan_id` → `goal_id` / `supplement_plan_id`
- [ ] One-way FK meal → food entry only
- [ ] Unique indexes for day materialization
- [ ] TZ rule for `plan_date`
- [ ] Normalize nutrient keys on write; fat/carbs aliases in views
- [ ] `finalize_diet_compliance` on read for partial rows
- [ ] Map Firestore root estimate fields ↔ `prep_estimates`
- [ ] Rename `records.goals` → `records.health_goals` in 01
- [ ] Repository: partial UPDATE only, never wipe JSON
- [ ] SQLite vs Postgres dialect module in data layer
- [ ] Goal interval materialization matches `enhanced_goal_tracker.dart`
- [ ] Sleep: strip `_n8n`/`n8n_` on write; adapter maps back for Firestore bridge
- [ ] Sleep: normalize `sleep_efficiency` to 0–1; partial MERGE for analysis webhook

---

## 9. Verdict

| Area | Works in SQL? |
|------|----------------|
| Unified program day + completions | **Yes** after `record_id` + split FKs |
| Goals / supplements templates + daily rows | **Yes** with unique day indexes |
| Food entries + 433 nutrient JSON | **Yes** — JSON column; macros via generated cols or view |
| Diet compliance 30-key map | **Yes** — keep as JSON; finalize on read |
| Glucose / metabolic analytics | **Yes** — index GI/GL via generated columns if needed |
| dailyProgress | **Yes** — derived; optional materialized cache |
| Cross-table meal link | **Yes** — one FK direction |
| Sleep log + analysis merge | **Yes** — flat columns + small JSON bags; adapter for legacy Firestore keys |
| Nutrient baselines + goal prefs | **Yes** — sparse `targets` JSON + separate prefs; calculated at read |
| `dailyProgress` / diet rollups | **Yes** — views on `food_entries`; optional materialized cache |
| `dietExerciseUpdates` | **Yes** — `nutrient_day_adjustments` (record_id, plan_date) |

**Not SQL blockers (app work):** scorecard fastings, friends hook, fix partial Firestore writes, goal interval anchor parity, `dietExerciseUpdates` daily deltas.

---

*End of SQL audit. Apply §6 skeleton to `03-program-data.md` and `07-food-entries.md` DDL sections.*
