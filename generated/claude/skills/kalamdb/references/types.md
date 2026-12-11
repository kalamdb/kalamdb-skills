# CREATE TYPE

Use this file for named composites, enums, table row-type aliases, and topic payload types. **0.9.1.** Routines that consume them: [server-functions.md](server-functions.md). Compact syntax also lives in [sql-syntax.md](sql-syntax.md). Range, multirange, and shell `CREATE TYPE` forms are rejected.

## Sources

- `docs/reference/sql.md` (Types)
- `backend/crates/kalamdb-dialect/src/ddl/create_type.rs`
- `examples/chat-with-ai/kalam/schema.sql`

## Forms

```sql
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> AS (
  <field> <type> [NOT NULL] [NONEMPTY] [, ...]
) [COMMENT ['<text>' | = '<text>']];
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> AS ENUM ('<label>' [, ...])
  [COMMENT ['<text>' | = '<text>']];
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> FROM TABLE [<schema>.]<table>
  [COMMENT ['<text>' | = '<text>']];
```

`CREATE` / `ALTER` / `DROP TYPE` require DBA or System.

## Implicit types

- `CREATE TABLE app.users` catalogs implicit row type `app.users` (same identity as the table).
- `CREATE TYPE app.user FROM TABLE app.users` is an optional same-schema singular alias (at most one per table).
- `CREATE TOPIC chat.ai_inbox` catalogs implicit payload type `chat.ai_inbox`: tagged union of `ADD SOURCE` row types, discriminated by `_table` (`namespace:table`). Use the topic name as a procedure argument or `RETURNS` type instead of `JSON`.

A standalone type cannot reuse a table's implicit row-type name or a topic's implicit payload-type name.

## Rules

- Fields nullable unless `NOT NULL`. `NONEMPTY` requires `NOT NULL` (`TEXT`, `BYTES`, arrays).
- Arrays are `T[]`. Named nested types must already exist. A composite cannot reference itself. Field names unique.
- Enum labels: case-sensitive, unique, non-empty, ≤63 chars, no `:`. `'Active'` ≠ `'active'`.
- `AS UNION` / `AS INTERFACE` rejected. `DROP TYPE CASCADE` and `DROP ATTRIBUTE CASCADE` unsupported.
- Implicit row types and topic payloads cannot be dropped (drop the table or topic).
- `ADD VALUE` is enum-only (`BEFORE` / `AFTER` / `IF NOT EXISTS`). `SET SCHEMA` is for named composites and enums only, not implicit rows or `FROM TABLE` aliases.
- `COMMENT` is documentation (`system.types.comment`); it does not change the contract hash. Generated TS includes it as JSDoc.
- `COMMENT ON TYPE` / `COMMENT ON PROCEDURE` only. `COMMENT ON TABLE` rejected.

## ALTER / DROP

```sql
ALTER TYPE [<schema>.]<name> ADD ATTRIBUTE <field> <type> [NOT NULL];
ALTER TYPE [<schema>.]<name> DROP ATTRIBUTE <field>;
ALTER TYPE [<schema>.]<name> RENAME ATTRIBUTE <from> TO <to>;
ALTER TYPE [<schema>.]<name> ALTER ATTRIBUTE <field> TYPE <type>;
ALTER TYPE [<schema>.]<name> ADD VALUE [IF NOT EXISTS] '<label>' [BEFORE | AFTER '<neighbor>'];
ALTER TYPE [<schema>.]<name> SET SCHEMA <schema>;
DROP TYPE [IF EXISTS] [<schema>.]<name> [RESTRICT];
COMMENT ON TYPE [<schema>.]<name> IS '<text>' | NULL;
```

`DROP TYPE` fails while another type, alias, or procedure still references it.

## Catalog

```sql
SELECT type_id, kind, comment FROM system.types ORDER BY type_id;
SELECT * FROM system.type_fields WHERE type_id = 'app.address';
```

`kind`: `implicit_table_row` | `topic_payload` | `row_alias` | `composite` | `enum`. DBA/System only.

## Use in procedures

```sql
CREATE TYPE chat.message_target AS ENUM ('room', 'direct');
CREATE FUNCTION chat.send_message(
  target chat.message_target NOT NULL,
  target_id TEXT NOT NULL,
  content TEXT NOT NULL
)
RETURNS chat.ai_inbox
SECURITY INVOKER;
```

Invalid enum labels and missing composite `NOT NULL` fields fail at invocation with `INVALID_ARGUMENTS` before V8 runs. Functions that return a value use `SELECT`. Procedures cannot declare `RETURNS`.
