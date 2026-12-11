# Indexes

Use this file for scalar `CREATE INDEX` on `USER` and `SHARED` tables. **0.9.1.** Vector cosine indexes: https://kalamdb.org/docs/current/server/architecture/vector-search. SQL catalog: [sql-syntax.md](sql-syntax.md).

## Sources

- `docs/reference/sql.md` (CREATE INDEX / DROP INDEX)
- `backend/crates/kalamdb-dialect/src/ddl/create_index.rs`
- `cli/kalam-cli-e2e/tests/smoke/kobj/indexes.rs`

## Two index kinds

| Kind | SQL | Use |
|------|-----|-----|
| Scalar | `CREATE INDEX name ON table (cols)` | Equality prefix scans |
| Vector | `ALTER TABLE t CREATE INDEX col USING COSINE` | `EMBEDDING(n)` nearest neighbor |

Parentheses select the scalar path. Mixing `USING COSINE` with `(columns)` is rejected.

## Syntax

```sql
CREATE [UNIQUE] INDEX [IF NOT EXISTS] <index>
  ON [<namespace>.]<table> (<column> [, ...]);
ALTER TABLE [<namespace>.]<table>
  CREATE [UNIQUE] INDEX [IF NOT EXISTS] <index> (<column> [, ...]);
ALTER TABLE [<namespace>.]<table> DROP INDEX [IF EXISTS] <index>;
```

```sql
CREATE INDEX idx_messages_conversation ON app.messages (conversation_id, created_at);
CREATE INDEX idx_conversation_members_user ON app.conversation_members (user_id);
```

## Rules

- `USER` and `SHARED` only. `STREAM` rejects scalar `CREATE INDEX`.
- Equality prefix: leading indexed columns must appear as `col = value`. Extra predicates run on the matching rows.
- Confirm with `EXPLAIN ANALYZE` (`hot_rows_scanned` should be the match count, not the full hot set).
- After flush, cold files prune with bloom / min-max on indexed columns.
- Creating an index after data exists is valid (hot backfill; cold rows still query correctly).
- No expressions, no `INCLUDE`, no partial `WHERE`, no `CONCURRENTLY`, no duplicate columns.
- Cannot index `_seq`, `_commit_seq`, `_deleted`.
- Duplicate index name errors unless `IF NOT EXISTS`.
- Primary key remains the enforced unique live-row identity. `CREATE UNIQUE INDEX` is catalogued (`indexes[].unique`); treat it as a uniqueness contract among live MVCC winners, not a second primary key.
- In `schema.sql`, omit `CREATE INDEX` instead of writing `DROP INDEX`. The diff emits `ALTER TABLE … DROP INDEX`.

## Inspect

```sql
SELECT table_name, indexes
FROM system.schemas
WHERE namespace_id = 'app' AND table_name = 'messages' AND is_latest = true;
```

`indexes` is JSON `[{ "name", "columns", "unique" }, ...]`.

## Chat / RLS

Index membership lookups (`user_id`) and the filtered fact table (`conversation_id`) together. Copy-paste: [sql-patterns.md](../examples/sql-patterns.md).
