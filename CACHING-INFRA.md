# Caching infrastructure — member SQL migration

Companion to [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md) and per-line notes in [`audit/`](./audit/).

---

## Cache tiers

| Tier | Name | When | Invalidation |
|------|------|------|--------------|
| **L0** | None | Writes, one-off reads | N/A |
| **L1** | Session memory | Same screen re-builds | `dispose()` / route pop |
| **L2** | **Drift/SQLite watch** | All member UI lists & day views | Automatic on SQL write |
| **L3** | Catalog disk | Global `Recipes`, exercise DB, meditation tracks | TTL 24h or version bump |
| **L4** | Cloud sync pull | n8n-written: program day schedule, `v2_insights`, pending food/labs | `generated_at` / ETag / manual pull |

**Default rule:** replace Firestore `.snapshots()` with **L2** (`watchQuery`), not manual StreamControllers.

---

## Core services (implement once)

```
lib/member_db/
  member_database.dart
  member_cache_coordinator.dart   # single place for L1/L3/L4
  sync/
    program_day_sync_service.dart   # L4 — n8n schedule + v2_insights
    catalog_sync_service.dart       # L3 — Recipes, exercise catalogs
repositories/                     # L2 inside each repo via drift watch
```

### `MemberCacheCoordinator`

| Method | Tier | Use |
|--------|------|-----|
| `watch<T>(key, queryFn)` | L2 | delegate to Drift `select().watch()` |
| `getSession(key, loader)` | L1 | dedupe in-flight Future per key |
| `getCatalog(key, ttl, fetcher)` | L3 | SQLite `catalog_meta` + blob table |
| `scheduleCloudPull(domain, date)` | L4 | debounced background sync |

### Invalidation matrix

| After write | Invalidate |
|-------------|------------|
| `program_items` completion | L2 auto; L4 not needed |
| `food_entries` | L2 auto; bust L1 nutrient day totals key |
| `pantry_items` | L2 auto; rebuild `shopping_lists` auto_low_stock |
| `records` profile | L1 `record_profile_{uid}` |
| Coach assignment (pull) | L3 coach templates + L2 coach_items |

---

## Anti-patterns (Firestore habits to drop)

| Firestore | SQL replacement |
|-----------|-----------------|
| Nested `.collection('task_completions').doc(date).collection('tasks')` | Flat `program_items` by `(record_id, plan_date)` |
| Multiple listeners on same day doc | One `watchProgramDayBundle(date)` join query |
| `.get()` inside `build()` | `FutureBuilder` → `StreamBuilder` on L2 watch |
| Full collection `.get()` without date filter | Always filter `record_id` + date range / index |
| `queryXRecord` in widget | Inject repository |

---

## Per-domain default tier

See each file in `audit/` — every line tagged **Cache: L0–L4**.

| Domain | Read | Write | Cloud |
|--------|------|-------|-------|
| program day | L2 | L2 | L4 schedule + insights |
| food entries | L2 | L2 | L4 pending n8n only |
| diet values | L2 + L1 session | L2 | — |
| exercise plans/logs | L2 | L2 | — |
| biomarkers/labs | L2 | L2 | L4 lab parse |
| coach hub | L2 + L3 templates | L2 | pull on open |
| community | L2 + L3 CMS | L2 | L4 feed sync |
| friends | L2 | L2 | L4 optional recap |
| catalogs | L3 | — | L3 refresh |
| records/users | L2 + L1 | L2 | auth only |

---

*Regenerate: `python scripts/firestore_audit_to_markdown.py` (includes schema append if run after)
