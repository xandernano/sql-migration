# Firestore → SQL upgrade guide

**Merged into** [FIRESTORE-CODE-AUDIT.md](./FIRESTORE-CODE-AUDIT.md) and [`audit/`](./audit/).

Per-line SQL, Dart, and cache notes now live in the same files as the code audit (one file per SQL proposal doc `01`–`23`).

Regenerate:

```bash
python scripts/firestore_migration_audit.py
python scripts/firestore_audit_to_markdown.py
```
