# Postgres Compatibility

Use this file for PostgreSQL syntax, PGWire clients (`psql`, `pg`, `psycopg`, `tokio-postgres`, JDBC), and what wire compatibility does not include.

`pg_kalam` is a different surface: a foreign-data wrapper on an existing PostgreSQL server. That workflow is [pg-extension.md](pg-extension.md).

Sources: [PostgreSQL syntax and PGWire](https://kalamdb.org/docs/current/server/postgresql), [0.9 contract](https://kalamdb.org/llms.txt), [0.8 compatibility boundaries](https://kalamdb.org/docs/current/server/release-v0-8-0), KalamDB 0.9.1 `versions.json`.

## What to use

KalamDB is a Postgres-compatible backend with its own DataFusion/Arrow engine, RocksDB, and Parquet. It does not require a separate PostgreSQL server. HTTP SQL, PGWire, live queries, server functions, and topics share that engine. A write through a PostgreSQL driver can update a subscribed client and publish a topic event.

Write PostgreSQL SQL:

```sql
CREATE SCHEMA IF NOT EXISTS app;
CREATE TABLE app.todos (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  completed BOOLEAN NOT NULL DEFAULT FALSE
) WITH (TYPE = 'USER');
```

- `CREATE SCHEMA` is the schema statement. `CREATE NAMESPACE` remains an alias.
- Table type is `WITH (TYPE = 'USER'|'SHARED'|'STREAM')`. `CREATE USER TABLE` is rejected. `CREATE USER` creates an identity. Omitting `TYPE` defaults to SHARED (default-deny until `CREATE POLICY`).
- `CREATE FUNCTION ... RETURNS` is invoked with `SELECT`. `CREATE PROCEDURE` uses `CALL` and `OUT`/`INOUT` and cannot declare `RETURNS`.
- Prefer PostgreSQL type names (`INTEGER`, `BIGINT`, `TEXT`, `BOOLEAN`, `NUMERIC`, `JSONB`, `TIMESTAMPTZ`, `UUID`). `FILE` and `EMBEDDING(n)` are KalamDB extensions.
- `BIGSERIAL` is an opaque 64-bit key, not a consecutive PostgreSQL sequence.

App schema changes go through `schema.sql` and [schema-sync.md](schema-sync.md), not ad-hoc DDL in production.

## Connect with PGWire

CLI-managed servers enable the listener. `kalam up` prints `postgres://localhost:<port>` separately from the HTTP origin (default HTTP `2900`). Default wire port is `5432`. Config lives in `server.toml` (`kalam/server/server.toml` for CLI projects):

```toml
[postgres_wire]
enabled = true
host = "127.0.0.1"
port = 5432
```

Restart after changing the listener (`kalam down`, then `kalam dev` or `kalam up`).

```bash
psql -h 127.0.0.1 -p 5432 -U root -d kalam -W
```

Database name is `kalam`. Use the KalamDB user and password (local scaffold default `root` / `kalamdb123`). The same host, port, database, and credentials work in DBeaver and other PostgreSQL clients.

The listener supports simple queries and extended Parse / Describe / Bind / Execute / Sync / Close, including parameter and row descriptions, text and binary binds, and NULL parameters. Each connection has its own transaction and session settings (`search_path`, `SET` / `RESET` / `SHOW`). `pg_catalog` and `information_schema` expose schema, column, type, routine, constraint, index, and sequence metadata. Catalog rows do not mean every constraint or sequence is enforced.

`SAVEPOINT`, `RELEASE SAVEPOINT`, and `ROLLBACK TO SAVEPOINT` are supported. After a statement error, later commands in that transaction fail with `25P02` until `ROLLBACK`.

Loopback settings are for local development. Deployed listeners need the configuration and security guides on kalamdb.org.

## Boundaries

Wire compatibility is not full PostgreSQL. Test the application's SQL, types, and tools before migrating.

- `COPY IN` / `COPY OUT` and out-of-band `CancelRequest` are not supported. Use insert batches, statement timeouts, and connection lifecycle.
- `SERIALIZABLE` and `READ UNCOMMITTED` return `0A000`.
- Standalone `CREATE SEQUENCE` and `nextval` are not the supported ID path. Use `BIGSERIAL` or the documented serial-counter helpers.
- Table `CHECK`, secondary `UNIQUE`, and foreign-key declarations can be accepted without being enforced. Domain checks are enforced.
- Range, multirange, and shell `CREATE TYPE` forms are rejected.
- A parser accepting PostgreSQL syntax does not mean every extension, dump tool, or migration tool works unchanged.
- `SELECT *` does not return the hidden `_row_id` assigned when a table omits a primary key.

KalamDB-specific SQL stays in the other references: table `TYPE`, `SUBSCRIBE` / live queries, topics, `FILE`, and `EMBEDDING(n)`.

## Release cohort

Current GitHub release: **0.9.1** (0.9.0 is the same storage cohort). Install the server and CLI from that release together:

```bash
curl -fsSL https://kalamdb.org/install.sh | sh -s -- --version 0.9.1
```

Do not open a pre-0.9 data directory with 0.9. Start a fresh directory, or export and import. Cluster upgrades need a coordinated full restart for OpenRaft 0.10. WebSocket `serialization=msgpack` is rejected; use JSON or `serialization=domain` (KDOM).

`versions.json` in the 0.9.1 tree: TypeScript packages and Dart `kalam_link` / `kalam_sync` are published at **0.9.0** with `compatible_core` `0.9.x`. Rust `kalam-client`, Python `kalamdb`, and `kalam_sync_generator` registry publishes lag that line. Use PGWire or the matching 0.9.1 checkout for those until the registry matches. The 0.9.1 CLI can still run `kalam schema gen --languages python`.
