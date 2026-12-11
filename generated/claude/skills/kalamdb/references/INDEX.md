# Reference Index

One-line map. Agents: pick **one** file from [SKILL.md](../SKILL.md) task router; use this only when the task spans multiple areas.

## CLI

| File | Open when |
|------|-----------|
| [cli.md](cli.md) | Interactive SQL shell, login, flags, env vars |
| [cli-init.md](cli-init.md) | `kalam init`, scaffolding, `--yes` automation |
| [cli-templates.md](cli-templates.md) | Built-in init templates — **pick before building from scratch** |
| [cli-dev.md](cli-dev.md) | `kalam dev`, local server, schema watch, processes |
| [schema-sync.md](schema-sync.md) | `schema.sql` diff, drafts, migrations, `kalam schema gen` |
| [cli-lifecycle.md](cli-lifecycle.md) | `kalam up`/`down`/`status`/`logs`, link, migrations, reset, seed, deploy |
| [kalam-toml.md](kalam-toml.md) | Full `kalam.toml` field reference |

## SDKs

| File | Open when |
|------|-----------|
| [rust-sdk.md](rust-sdk.md) | Rust install, features, patterns |
| [rust-sdk-api.md](rust-sdk-api.md) | `KalamLinkClient` method tables |
| [dart-sdk.md](dart-sdk.md) | Flutter live SQL only (`kalam_link`) |
| [dart-sdk-api.md](dart-sdk-api.md) | `KalamClient` method tables |
| [dart-sync.md](dart-sync.md) | `kalam_sync` Drift + SQLite cache, tables, actions |
| [dart-sync-api.md](dart-sync-api.md) | `Kalam` / table / action method tables |
| [orms.md](orms.md) | Which typed layer: Drizzle, Drift/SQLite, or raw SQL (Rust/Python) |
| [typescript-client-sdk.md](typescript-client-sdk.md) | `@kalamdb/client` overview, errors, live rules |
| [typescript-client-api.md](typescript-client-api.md) | `KalamDBClient` method tables |
| [typescript-files.md](typescript-files.md) | FILE upload/download, `queryWithFiles`, `KalamRow` |
| [typescript-orm.md](typescript-orm.md) | `@kalamdb/orm` |
| [typescript-react.md](typescript-react.md) | `@kalamdb/react` |
| [typescript-consumer.md](typescript-consumer.md) | `@kalamdb/consumer` |

## Server & Platform

| File | Open when |
|------|-----------|
| [architecture.md](architecture.md) | Crate ownership, boundaries |
| [operations.md](operations.md) | Cluster, ops runbooks |
| [server-configuration.md](server-configuration.md) | `server.toml` keys |
| [auth.md](auth.md) | JWT, RBAC, login flows |
| [sql-syntax.md](sql-syntax.md) | Kalam SQL dialect, upsert, `RETURNING`, `DESCRIBE`, `EXPLAIN ANALYZE VERBOSE` |
| [postgres.md](postgres.md) | Postgres-compatible SQL, PGWire clients, compatibility limits, 0.9.1 cohort |
| [indexes.md](indexes.md) | Scalar `CREATE INDEX` on USER/SHARED tables (not vector `USING COSINE`) |
| [types.md](types.md) | `CREATE TYPE` composites, enums, `FROM TABLE`, topic payload types |
| [server-functions.md](server-functions.md) | `CREATE FUNCTION` / `CREATE PROCEDURE`, `SELECT` / `CALL`, HTTP `/v1/functions`, topic triggers, schedules, `kalam functions` |
| [rls-policies.md](rls-policies.md) | `USER` vs `SHARED`, `CREATE POLICY`, when to use RLS |
| [api-websocket.md](api-websocket.md) | HTTP/WS protocol |
| [pg-extension.md](pg-extension.md) | `pg_kalam` FDW on a separate PostgreSQL server (not native PGWire) |
| [performance.md](performance.md) | Perf/security guardrails |
| [testing.md](testing.md) | Test commands |
| [troubleshooting.md](troubleshooting.md) | Common failures |
| [integrations.md](integrations.md) | Pick TS/Rust/Dart/PG surface |
