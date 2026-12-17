# SQL Syntax

Use this file for KalamDB SQL, DDL, DML, storage commands, topics, live queries, backup/restore, and SQL compatibility questions.

## Sources

- `docs/reference/sql.md`
- `docs/reference/identifiers.md`
- `docs/reference/timestamp-formatting.md`
- `docs/reference/vector-embeddings.md`
- `backend/crates/kalamdb-dialect/`

## Schemas

`CREATE SCHEMA` is the schema statement. `CREATE NAMESPACE` remains an alias. `search_path` resolves `"$user", public`. The stored schema key `default` is not the same schema as `public`.

```sql
CREATE SCHEMA [IF NOT EXISTS] <schema>;
CREATE NAMESPACE [IF NOT EXISTS] <namespace>;
DROP NAMESPACE [IF EXISTS] <namespace> [CASCADE];
ALTER NAMESPACE <namespace> SET DESCRIPTION '<description>';
USE <namespace>;
USE NAMESPACE <namespace>;
SET NAMESPACE <namespace>;
SHOW NAMESPACES;
```

## Tables

KalamDB supports `USER`, `SHARED`, and `STREAM` tables.

```sql
CREATE TABLE [IF NOT EXISTS] [<schema>.]<table_name> (
  <column_name> <data_type> [NOT NULL|NULL] [DEFAULT <expr>] [PRIMARY KEY],
  [[CONSTRAINT <name>] PRIMARY KEY (<column_name> [, <column_name> ...])]
)
WITH (
  TYPE = '<USER|SHARED|STREAM>',
  STORAGE_ID = '<storage_id>',
  USE_USER_STORAGE = <TRUE|FALSE>,
  FLUSH_POLICY = '<rows:N|interval:N|rows:N,interval:N>',
  TTL_SECONDS = <seconds>,
  EVICTION_STRATEGY = '<time_based|size_based|hybrid>',
  MAX_STREAM_SIZE_BYTES = <bytes>,
  COMPRESSION = '<none|snappy|zstd>'
);
```

Always set `TYPE`. `CREATE USER TABLE` is rejected. `CREATE USER` creates an identity. A table without `TYPE` defaults to SHARED.

Declare composite primary keys at table creation for `USER` and `SHARED` tables. Every component is non-null. The full tuple must be unique within the current user partition for `USER` tables or across the table for `SHARED` tables. Use scalar text, UUID, integer or boolean columns.

```sql
CREATE TABLE maskydev.members (
  user_id TEXT,
  conversation_id TEXT,
  PRIMARY KEY (user_id, conversation_id)
) WITH (TYPE = 'SHARED');
```


```sql
CREATE TABLE app.messages (...) WITH (TYPE = 'USER');
CREATE TABLE app.message_streams (...) WITH (TYPE = 'STREAM', TTL_SECONDS = 300);
```

Table options are type-specific: `USER` supports `STORAGE_ID`, `USE_USER_STORAGE`, `FLUSH_POLICY`, and `COMPRESSION`; `SHARED` supports `STORAGE_ID`, `FLUSH_POLICY`, and `COMPRESSION`; `STREAM` supports `TTL_SECONDS`, `EVICTION_STRATEGY`, and `MAX_STREAM_SIZE_BYTES`. `COMPRESSION` is a cold-tier Parquet setting for `USER` and `SHARED` tables only; `none` writes uncompressed Parquet, `snappy` is the default, and `zstd` uses Zstandard level 1.

USER and STREAM tables support optional row policies inside the selected partition. STREAM supports SELECT, INSERT and DELETE policies, plus ALL. The first policy enables default deny for unmatched commands. Dropping the last policy restores partition-only access. Shared tables always use FORCE row-level security. Creating a shared table without `CREATE POLICY` is default-deny for User and Service. `ACCESS_LEVEL` is not a table option. Grant rows with `CREATE POLICY`. System and DBA bypass RLS.

When to use USER vs SHARED, policy shapes, and live routing: [rls-policies.md](rls-policies.md). Copy-paste cases: [sql-patterns.md](../examples/sql-patterns.md).

DDL:

```sql
ALTER TABLE [<namespace>.]<table> ADD COLUMN <name> <type> [NOT NULL|NULL] [DEFAULT <value>];
ALTER TABLE [<namespace>.]<table> DROP COLUMN <name>;
ALTER TABLE [<namespace>.]<table> MODIFY COLUMN <name> <type> [NOT NULL|NULL];
ALTER TABLE [<namespace>.]<table> SET TBLPROPERTIES (<table_option> = <value>, ...);
DROP TABLE [IF EXISTS] [<schema>.]<table>;
CREATE [UNIQUE] INDEX [IF NOT EXISTS] <index> ON [<namespace>.]<table> (<column> [, ...]);
ALTER TABLE [<namespace>.]<table> CREATE [UNIQUE] INDEX [IF NOT EXISTS] <index> (<column> [, ...]);
ALTER TABLE [<namespace>.]<table> DROP INDEX [IF EXISTS] <index>;
CREATE POLICY <name> ON [<namespace>.]<table>
  FOR {ALL|SELECT|INSERT|UPDATE|DELETE}
  TO {PUBLIC|user|service}
  USING (<boolean_expr>)
  [WITH CHECK (<boolean_expr>)];
ALTER POLICY <name> ON [<namespace>.]<table> USING (<boolean_expr>);
DROP POLICY [IF EXISTS] <name> ON [<namespace>.]<table>;
CREATE VIEW [<namespace>.]<view> AS <select_query>;
SHOW TABLES [IN [NAMESPACE] <namespace>];
DESCRIBE TABLE [<namespace>.]<table> [HISTORY];
DESCRIBE [<namespace>.]<table>;   -- admin meta; Kalam types via information_schema
DESC [<namespace>.]<table>;
SHOW STATS FOR TABLE [<namespace>.]<table>;
```

Scalar `CREATE INDEX` is USER/SHARED equality prefix scans. Vector indexes use `ALTER TABLE … CREATE INDEX col USING COSINE` (no parentheses). Details: [indexes.md](indexes.md). Named types: [types.md](types.md). Server functions: [server-functions.md](server-functions.md).

Schema and plan diagnostics (full reference: KalamSite `/docs/server/sql-reference/diagnostics`):

```sql
-- Native DESCRIBE TABLE: column_id, is_primary_key, schema_version, Kalam data_type, ...
DESCRIBE TABLE app.messages;

-- EXPLAIN keyword order: ANALYZE before VERBOSE (not EXPLAIN VERBOSE ANALYZE)
EXPLAIN SELECT id FROM app.messages WHERE user_id = 'alice' LIMIT 10;
EXPLAIN ANALYZE SELECT id FROM app.messages WHERE user_id = 'alice' LIMIT 10;
EXPLAIN ANALYZE VERBOSE SELECT id FROM app.messages WHERE user_id = 'alice' LIMIT 10;
-- DataFusion option list (Postgres/JDBC). FORMAT JSON aliases to pgjson; BUFFERS is ignored.
EXPLAIN (ANALYZE, FORMAT JSON, METRICS 'rows', LEVEL summary) SELECT id FROM app.messages;
```

- `DESCRIBE TABLE` — elevated role; rich schema-registry columns.
- `DESCRIBE <table>` / `DESC <table>` — DBA/System meta command; rewritten to `information_schema.columns` with `kdb_data_type`.
- `EXPLAIN` — DBA/System; returns `logical_plan` + `physical_plan` rows.
- `EXPLAIN ANALYZE` — executes query; returns `Plan with Metrics` plus hot/cold scan metrics on `DeferredBatchExec` (`hot_rows_scanned`, `cold_rows_scanned`, `cold_files_scanned`, …).
- `EXPLAIN ANALYZE VERBOSE` — adds `Plan with Full Metrics`, `Output Rows`, `Duration` rows.
- `EXPLAIN (ANALYZE, FORMAT JSON|pgjson, METRICS 'rows', LEVEL summary)` — DataFusion 55 option list. `METRICS` / `LEVEL` / `TIMING` / `SUMMARY` / `COSTS` pass through; JDBC `BUFFERS` is stripped.

## Types

Full guide: [types.md](types.md). Compact syntax:

```sql
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> AS (
  <field> <type> [NOT NULL] [NONEMPTY] [, ...]
) [COMMENT ['<text>' | = '<text>']];
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> AS ENUM ('<label>' [, ...])
  [COMMENT ['<text>' | = '<text>']];
CREATE TYPE [IF NOT EXISTS] [<schema>.]<name> FROM TABLE [<schema>.]<table>
  [COMMENT ['<text>' | = '<text>']];
ALTER TYPE [<schema>.]<name> ADD ATTRIBUTE <field> <type> [NOT NULL];
ALTER TYPE [<schema>.]<name> DROP ATTRIBUTE <field>;
ALTER TYPE [<schema>.]<name> RENAME ATTRIBUTE <from> TO <to>;
ALTER TYPE [<schema>.]<name> ALTER ATTRIBUTE <field> TYPE <type>;
ALTER TYPE [<schema>.]<name> ADD VALUE [IF NOT EXISTS] '<label>' [BEFORE | AFTER '<neighbor>'];
ALTER TYPE [<schema>.]<name> SET SCHEMA <schema>;
DROP TYPE [IF EXISTS] [<schema>.]<name> [RESTRICT];
COMMENT ON TYPE [<schema>.]<name> IS '<text>' | NULL;
COMMENT ON PROCEDURE [<schema>.]<name> IS '<text>' | NULL;
```

- Creating a table catalogs an implicit row type with the same schema-qualified
  name. `FROM TABLE` is an optional same-schema alias (at most one per table).
  Creating a topic catalogs an implicit payload type: a tagged union of its
  `ADD SOURCE` row types, discriminated by `_table` (`namespace:table`). Use the
  topic name as a procedure argument or `RETURNS` type instead of `JSON`.
- `NOT NULL` / `NONEMPTY` (`NONEMPTY` requires `NOT NULL`). Arrays are `T[]`.
- Enum labels are case-sensitive, unique, non-empty, ≤63 characters, and cannot
  contain `:`. Composite field names must be unique. Named nested types must
  exist; a composite cannot reference itself.
- `AS UNION` / `AS INTERFACE` are rejected. `DROP TYPE CASCADE` and
  `DROP ATTRIBUTE CASCADE` are not supported. Implicit row types and topic
  payload types cannot be dropped (drop the table or topic instead).
- `ADD VALUE` is enum-only (`BEFORE` / `AFTER` / `IF NOT EXISTS`). `SET SCHEMA`
  is for named composites and enums only.
- Catalog: `system.types`, `system.type_fields` (`comment` is documentation only
  and does not change the contract hash). DBA/System only.

Canonical details: [types.md](types.md) and KalamDB `docs/reference/sql.md` (Types).

## Explicit transaction data-group scope

In standalone mode and one-node cluster mode, an explicit transaction can access only one resolved data group. USER and SHARED tables may be combined only if they resolve to that same group; two USER shards or two SHARED shards in different groups cannot share a transaction. The first data access binds the transaction. Access to another group fails before its write is staged, identifies both groups, and leaves the transaction open so earlier writes can be committed or rolled back. A default standalone instance has one USER data group for all users and one separate SHARED data group. It can commit writes for two different users together when both target USER tables. A one-node deployment with a `[cluster]` configuration still uses its configured number of USER and SHARED groups.

STREAM and SYSTEM tables are not supported in explicit transactions.

## DML

```sql
INSERT INTO [<namespace>.]<table> (<columns>) VALUES (<values>);
INSERT INTO [<namespace>.]<table> (<columns>) VALUES (...), (...);
UPDATE [<namespace>.]<table> SET <column> = <value> WHERE <condition>;
DELETE FROM [<namespace>.]<table> WHERE <condition>;
SELECT <columns> FROM [<namespace>.]<table> [WHERE ...] [GROUP BY ...] [ORDER BY ...] [LIMIT ...];
```

### Upsert (`ON CONFLICT DO UPDATE`)

PostgreSQL-style upsert for literal `INSERT ... VALUES` on `USER`, `SHARED`, and `STREAM`
tables:

```sql
INSERT INTO [<namespace>.]<table> (<columns>) VALUES (<values>)
ON CONFLICT (<primary_key_column> [, <primary_key_column> ...])
DO UPDATE SET
  <column1> = EXCLUDED.<column1>,
  <column2> = <literal>;
```

Behavior:

- When the primary key exists, `DO UPDATE SET` updates the row. Use `ON CONFLICT (<key columns>) DO NOTHING` to skip the row and omit it from `RETURNING`.
- Primary key missing → insert the `VALUES` row.
- Outside explicit transactions, KalamDB wraps each upsert in its own internal transaction.
- Inside `BEGIN` / `COMMIT`, upsert sees rows staged earlier in the same transaction
  (including on `SHARED` tables).

`DO UPDATE SET` assignments support:

- `EXCLUDED.<column>` — value from the attempted insert
- literals such as `'published'`, `42`, or `NULL`

Limits:

- The conflict target must contain every primary key column exactly once. Keep composite key columns out of the update assignments.
- Literal `VALUES` only — `INSERT ... SELECT` upserts are not supported on this path.
- Targetless `ON CONFLICT DO NOTHING`, `ON CONFLICT ON CONSTRAINT`, `ON CONFLICT DO UPDATE WHERE`, and
  tuple assignments in `DO UPDATE SET` are not supported.
- `system.*` tables are rejected.
- Shared-table upserts by regular users enforce `INSERT WITH CHECK` on all proposed rows. Updates also enforce `UPDATE USING` on the existing row and `UPDATE WITH CHECK` on the merged row. `RETURNING` requires SELECT visibility before and after an update. The service role cannot upsert shared tables.
  See [rls-policies.md](rls-policies.md).

### `RETURNING` on upsert

Add `RETURNING` to upsert to get back the inserted or updated row instead of only
`rows_affected`:

```sql
INSERT INTO [<namespace>.]<table> (<columns>) VALUES (<values>)
ON CONFLICT (<primary_key_column> [, <primary_key_column> ...]) DO UPDATE SET <assignments>
RETURNING <column> [, <column> AS <alias> ...];
```

Response shape over `POST /v1/api/sql`:

- Without `RETURNING` → insert result with `rows_affected`.
- With `RETURNING` → query result with `schema`, `rows`, and `row_count` (same as `SELECT`).

Not supported yet:

- Plain `INSERT ... RETURNING` without `ON CONFLICT`.
- `UPDATE ... RETURNING` and `DELETE ... RETURNING`.

## Execute As

```sql
EXECUTE AS '<user_id>' (
  <single_statement>
);
```

Rules: exactly one statement, target ID must be single-quoted, valid for USER and STREAM table boundaries, and role authorization is required. Legacy inline `AS USER` syntax is not supported.

## Users

```sql
CREATE USER '<username>' WITH <PASSWORD '<password>' | OIDC '<auth_json>'> ROLE <user|service|dba|system> [EMAIL '<email>'] [STORAGE_MODE <table|region>] [STORAGE_ID '<storage_id>'];
CREATE USER INVITE '<email>' ROLE <user|service|dba|system> [EXPIRES_AT <unix_ms>] [STORAGE_MODE <table|region>] [STORAGE_ID '<storage_id>'];
ALTER USER '<username>' SET PASSWORD '<new_password>';
ALTER USER '<username>' SET ROLE <user|service|dba|system>;
ALTER USER '<username>' SET EMAIL '<new_email>';
DROP USER [IF EXISTS] '<username>';
```

## Storage

```sql
CREATE STORAGE <storage_id> TYPE '<filesystem|s3|gcs|azure>' [PATH '<path>'] [BUCKET '<bucket>'] [REGION '<region>'] [CREDENTIALS '<json>'] [CONFIG '<json>'];
ALTER STORAGE <storage_id> SET NAME '<name>';
ALTER STORAGE <storage_id> SET DESCRIPTION '<description>';
DROP STORAGE [IF EXISTS] <storage_id>;
SHOW STORAGES;
STORAGE CHECK <storage_id> [EXTENDED];
STORAGE FLUSH TABLE <namespace>.<table>;
STORAGE FLUSH ALL [IN [NAMESPACE] <namespace>];
STORAGE COMPACT TABLE <namespace>.<table>;
STORAGE COMPACT ALL [IN [NAMESPACE] <namespace>];
SHOW MANIFEST;
```

## Live Queries And Topics

```sql
SUBSCRIBE TO <namespace>.<table> [WHERE <condition>] [OPTIONS (last_rows=<n>, batch_size=<n>, from=<n>)];
KILL LIVE QUERY '<subscription_id>';
CREATE TOPIC <topic> [PARTITIONS <count>];
DROP TOPIC <topic>;
CLEAR TOPIC <topic>;
ALTER TOPIC <topic> ADD SOURCE <table> ON <INSERT|UPDATE|DELETE> [WHERE <filter>] [WITH (payload = '<key|full|diff>')];
ALTER TOPIC <topic> SET RETENTION WITH (retention_seconds = <seconds|NULL>, retention_max_bytes = <bytes|NULL>);
ALTER TOPIC <topic> CLEAR RETENTION;
CONSUME FROM <topic> [GROUP '<group_id>'] [FROM <LATEST|EARLIEST|offset>] [LIMIT <count>];
ACK <topic> GROUP '<group_id>' [PARTITION <partition_id>] UPTO OFFSET <offset>;
RESET CONSUMER GROUP '<group_id>' ON <topic> [PARTITION <partition_id>] TO <next_offset>;
```

## DataFusion Query Surface

KalamDB uses DataFusion for query planning/execution.

```sql
SELECT ... FROM ...;
SELECT ... FROM ... INNER JOIN ... ON ...;
WITH cte AS (SELECT ...) SELECT ... FROM cte;
SELECT ... FROM a UNION ALL SELECT ... FROM b;
```

Treat DataFusion SQL docs as the canonical reference for advanced query syntax
(window functions, advanced expressions, and planner behavior).

## Functions and procedures

Full guide: [server-functions.md](server-functions.md). Compact syntax:

Server routines are not SQL expression functions (`SNOWFLAKE_ID()`, `NOW()`, …).

- `CREATE FUNCTION ... RETURNS` is invoked with `SELECT schema.name(...)`.
- `CREATE PROCEDURE` uses `CALL` and `OUT`/`INOUT`. It cannot declare `RETURNS`.

Four invocation origins:

| Origin | How it runs | `ctx.http` | `ctx.source.kind` |
|---|---|---|---|
| SQL / PGWire | `CALL schema.name(...)` | `null` | `"call"` |
| HTTP | `POST /v1/functions/{namespace}/{procedure}` | present | `"call"` |
| Topic trigger | `CREATE TRIGGER ... ON TOPIC ... EXECUTE PROCEDURE` | `null` | `"topic"` |
| Schedule | `CREATE SCHEDULE ... EXECUTE PROCEDURE` | `null` | `"schedule"` |

Same procedure can be SQL+HTTP. Topic handlers take `PAYLOAD`. No table
`AFTER ROW` triggers in this release. Schedules support cron and fixed intervals.

`CREATE` / `DROP` / `GRANT EXECUTE` / `REVOKE EXECUTE` require DBA or System.
`CALL` requires `EXECUTE` on that routine (owner, DBA, and System always may).
New procedures are not `PUBLIC`.

```sql
CREATE [OR REPLACE] FUNCTION [<schema>.]<name> (
  <arg> <type> [NOT NULL] [NONEMPTY] [, ...]
)
RETURNS [ROW TYPE] <type>
[SECURITY INVOKER | SECURITY DEFINER];

CREATE [OR REPLACE] PROCEDURE [<schema>.]<name> (
  <arg> <type> [OUT|INOUT] [NOT NULL] [NONEMPTY] [, ...]
)
[SECURITY INVOKER | SECURITY DEFINER];

SELECT [<schema>.]<function>(<literal> [, ...]);
CALL [<schema>.]<procedure>(<literal> [, ...]);
GRANT EXECUTE ON FUNCTION [<schema>.]<name> TO <PUBLIC|user|service|<role>|anonymous>;
GRANT EXECUTE ON PROCEDURE [<schema>.]<name> TO <PUBLIC|user|service|<role>|anonymous>;
```

Inline JavaScript still uses `LANGUAGE JAVASCRIPT|JS AS $$ ... $$`. Project-backed routines omit `LANGUAGE` / `AS`. `CREATE PROCEDURE ... RETURNS` is rejected.

- `LANGUAGE` is required only with a body. Project-backed procedures omit
  `LANGUAGE` / `AS` and are authored as named `procedure.<schema>.<method>(handler)`
  exports (several may share a file). `.unimplemented()` scaffolds typecheck and
  build but are omitted from the compiled registry. `LANGUAGE JAVASCRIPT|JS` is parsed in V8 at CREATE
  (syntax + host-API lint) and stored as an inline artifact.
  `LANGUAGE TYPESCRIPT|TS` is stored until a project deploy supplies compiled
  JS. `LANGUAGE SQL` catalogs the routine but `CALL` is not supported.
  `CREATE OR REPLACE` reports `created` vs `replaced`; it does not create a
  function module revision (`kalam deploy` does). Omitting `COMMENT` on
  `CREATE OR REPLACE` keeps the previous comment. `COMMENT` is documentation
  only (`system.procedures.comment`) and does not change the contract hash.
- Body is `(ctx, input) => { ... }` unless it defines `function kalamInvoke`.
  `input` is always a named object matching the SQL parameters (`{ x }` for
  `inc(x INT)`).
- `ctx.db.query` / `ctx.db.execute`, `ctx.functions.call(name, args)`,
  `ctx.topics.publish(topic, payload)`, `ctx.log.info/debug/warn/error(...)`.
  `ctx.log` is not a function. Isolate `console.log/info/debug/warn/error`
  forwards to the same process logger with `channel=console` (`console.log`
  maps to info). Nested work shares the request tx; `ROLLBACK` drops inserts
  and staged publishes.
- `CALL` rejects arity mismatches, null for `NOT NULL`, invalid enum labels, and
  missing composite `NOT NULL` fields (`INVALID_ARGUMENTS`). Named parameter
  and `RETURNS` types must exist at `CREATE FUNCTION`.
- Runtime isolation: every call has fresh globals and an immutable permission
  frame, including nested async continuations. Await or catch host Promises;
  detached unhandled rejections fail the root transaction. Compute result
  values before returning: result getters must not schedule database work.
- Guest memory is bounded separately from native conversion and caches. The
  default 64 MiB reservation splits into a 32 MiB V8 heap and 32 MiB of
  ArrayBuffer backing stores; it is not a total process RSS limit. Blocking
  `Atomics.wait`, resizable/growable buffer options, and V8's `WebAssembly`
  API are unavailable. Fixed-size ArrayBuffer and typed arrays are supported. Nested values have
  a maximum conversion depth of 64 and a cumulative allocation budget; cyclic,
  oversized, or heterogeneous arrays return errors.
- `ctx.source.kind` is always `"call"` for SQL/REST. Clients cannot send
  `context` / `ctx` / `source` / `actor` / `tx`.
- `ctx.http.*` is HTTP-root only (`POST /v1/functions/{namespace}/{procedure}`).
  Body is a named JSON object, a positional JSON array, or empty. Success body
  is the return value (not `{status,result}`). `Authorization` / Cookie are
  not readable. `PUBLIC` does not include anonymous; grant `TO anonymous`
  explicitly.
- SQL `CALL` arguments are positional literals or 1-based `$n` placeholders:
  `NULL`, booleans, numbers, single-quoted strings. Result column is `result`.
- `SECURITY INVOKER` (default) uses the caller for RLS/`CURRENT_USER`.
  `SECURITY DEFINER` uses the owner for that frame.
- Topic triggers: `CREATE TRIGGER <name> ON TOPIC <topic> EXECUTE PROCEDURE
  <proc>(PAYLOAD) WITH (start='latest'|earliest, retries=N, retry_backoff='1s')`.
  `PAYLOAD` is the topic's implicit payload type (tagged union of `ADD SOURCE`
  tables). Declare `payload <topic>` on the procedure instead of `JSON`.
  `ALTER TRIGGER … ENABLE|DISABLE`. `DROP TRIGGER`. Delivery is per-partition,
  ACK-after-commit, retry then `system.trigger_attempts` DLQ. Nested calls keep
  `ctx.source.kind = "topic"` and set `ctx.parent`.

Canonical details: [server-functions.md](server-functions.md) and KalamDB `docs/reference/sql.md` (Procedures).

## Cluster, Backup, Functions

```sql
SELECT * FROM system.cluster ORDER BY is_leader DESC, node_id ASC;
SELECT * FROM system.cluster_groups ORDER BY group_id ASC;

EXPORT USER DATA;
SHOW EXPORT;
BACKUP DATABASE TO '<backup_path>';
RESTORE DATABASE FROM '<backup_path>';

SELECT SNOWFLAKE_ID();
SELECT UUID_V7();
SELECT ULID();
SELECT CURRENT_USER();
SELECT NOW();
```

`system.cluster` is one row per node. `is_leader` is the Meta group leader. Appended columns are `leaders`, `followers`, `lagging_groups`, `worst_lag`, and `heartbeat_age`. Remote `leaders` comes from the cached `GetNodeInfo` sample. Remote followers, lag, and worst lag stay null. `heartbeat_age` is milliseconds since the freshest quorum ack or heartbeat, and null when that sample is missing.

`system.cluster_groups` is one row per Raft group on this node. `committed` is the cluster commit index. `local_committed`, `flushed`, and `lag` follow `millis_since_quorum_ack`. `lag` is that group's commit index minus its applied index.

Use CLI cluster meta-commands for cluster operations (`\cluster ...`).
`CLUSTER LIST` / `CLUSTER STATUS` SQL forms are deprecated.

Admin UI table editor data transfer is API-backed, not a SQL statement: user/shared tables can be exported as table-export ZIPs and imported from those ZIPs. User tables require a `user_id`; shared tables omit it. Export flushes hot RocksDB rows before packaging committed Parquet segments and manifest metadata. Import requires the target table to already exist with matching columns.


## Procedure schedules

KalamDB extends its PostgreSQL-shaped dialect with `CREATE SCHEDULE` (not a native PostgreSQL statement). Do not use MySQL `CREATE EVENT`, `CREATE SCHEDULER`, or `CREATE TRIGGER ... ON SCHEDULE`.

```sql
CREATE SCHEDULE reports.daily_summary
  CRON '0 9 * * *' TIME ZONE 'UTC'
  EXECUTE PROCEDURE reports.generate_daily_summary()
  WITH (principal = 'system', overlap = 'skip', misfire = 'skip');
CREATE SCHEDULE reports.frequent_summary
  INTERVAL '30 seconds' EXECUTE PROCEDURE reports.generate_daily_summary();
ALTER SCHEDULE reports.daily_summary DISABLE;
ALTER SCHEDULE reports.daily_summary ENABLE;
DROP SCHEDULE IF EXISTS reports.daily_summary;
SELECT * FROM system.schedules ORDER BY schedule_id;
```

DBA/System manage schedules. The default principal is the creating user; runtime authorization uses its current role. Targets must be existing zero-parameter procedures. Cron uses five fields and an IANA time zone (UTC by default). Intervals are fixed durations of at least one second. Overlaps and missed firings are skipped; catch-up and retry queues are unsupported. ENABLE recomputes a future firing. DISABLE lets a claimed run finish. DROP rejects an active claim; disable and wait before dropping. Drop dependent schedules before dropping their procedure or namespace.

Scheduled calls use the normal transactional procedure runtime, with `ctx.http = null` and `ctx.source = { kind: "schedule", scheduleId, runId, scheduledAt }`; `scheduledAt` is Unix milliseconds. Monitor the admin Schedules page or `system.schedules` for enabled/running state, owner, next run, latest start/finish/error, and counters. Latest catalog state is on `system.schedules`. Per-run history is `system.procedure_logs` filtered by `origin = 'schedule'` and `schedule_id` (not `system.jobs`, and not every call of the target procedure). A crash can leave a claim visible until the procedure timeout plus 60 seconds expires; missed invocations are not replayed.
