# Integrations

Use this file when connecting KalamDB to apps, agents, workers, PostgreSQL, React, Flutter, browser clients, or AI workflows.

## Full-Stack React + Agent (recommended path)

1. Pick template — [cli-templates.md](cli-templates.md) → `kalam init --yes --template chat-with-ai` (or `react-ai-chat`)
2. Extend scaffold — edit `schema.sql`, app source, `[dev.processes]` as needed
3. `kalam dev --agent` — one command for server, schema auto-gen, and all managed processes

Do not hand-build project layout when a template already covers the stack. Manual fallback: [full-stack-react-agent.md](../examples/full-stack-react-agent.md).

## Integration Surfaces

- Browser apps: `@kalamdb/client`, `@kalamdb/react`, Admin UI, WebSocket live rows
- Node services: `@kalamdb/client`, `@kalamdb/orm`
- Rust services and workers: `kalam-client` (`KalamLinkClient`)
- Topic workers and agents: `@kalamdb/consumer` (TypeScript) or `kalam-client` with `consumer` feature (Rust). Shared topic sources still need `TO service` policies.
- Flutter/Dart: `kalam init --languages dart` then `kalam_sync` (`Kalam.open`, Drift + SQLite). Live SQL only: `kalam_link` (`KalamClient`). Custom actions: `kalam_sync_generator`. Typed-layer map: [orms.md](orms.md).
- Shared tables: `CREATE TABLE ... WITH (TYPE = 'SHARED')` plus `CREATE POLICY` — [rls-policies.md](rls-policies.md). Default new tables to `TYPE = 'USER'`. Mixed apps often pair `SHARED` rooms/tickets/orders with `USER` messages/notes/carts. `CREATE USER TABLE` is rejected.
- PostgreSQL clients: connect to KalamDB over PGWire (`psql`, `pg`, `psycopg`, JDBC). That is the Postgres-compatible path. Guide: [postgres.md](postgres.md).
- Existing PostgreSQL server bridging into KalamDB: `pg_kalam` FDW. That is not the wire listener. Guide: [pg-extension.md](pg-extension.md).
- Java services can connect directly over PGWire with pgJDBC. The Hibernate probe uses generated UUID or identity IDs, optimistic version checks, named prepared statements, and manually versioned or Hibernate-exported schemas. SELECT row locks are rejected because KalamDB does not implement pessimistic row locking. The sequence catalog supports metadata discovery and lists no standalone sequences. Qualify the exact Hibernate mappings on the deployed build.
- AI/chat examples: `examples/react-ai-chat`, `examples/chat-with-ai`, `examples/summarizer-agent`

## Integration Rules

- Preserve USER-table isolation; do not fake it with app-side filters.
- Use service accounts and `executeAsUser()` for workers acting on behalf of users.
- Over native PGWire, a service account can prepare `EXECUTE AS 'alice' (INSERT INTO app.messages (id, body) VALUES (?, ?))` with JDBC, or issue it as a Hibernate native mutation. Use a canonical user ID from trusted server context and bind the row values. Delegation applies to one SELECT, INSERT, UPDATE, or DELETE on a USER or STREAM table and preserves the connection identity and transaction. Delegated SELECT accepts a single table with no joins, subqueries, or set operations. Ordinary users can write to their own USER partitions.
- For ORM-generated SQL over native PGWire, open a transaction and run `SET LOCAL kalam.user_id = 'alice'` on the same connection before reading or writing. Use an authorized account and a trusted canonical application user ID. KalamDB applies the selected user's ordinary permissions to a single-table SELECT, INSERT, UPDATE, or DELETE on a USER, STREAM, or SHARED table, and restores the context on commit, rollback, or rollback to a savepoint. USER and SHARED rows commit in different raft groups, so one explicit transaction cannot write both. With Hibernate, use a fresh persistence context per user and set the user through JDBC on that transaction's connection before using ordinary entity operations. Use `SET LOCAL kalam.user_id TO DEFAULT` to clear the selection within the transaction. PGWire service and administrator connections must select a user before USER or STREAM data access. A regular user's PGWire login supplies its own partition identity. Use statement-scoped `EXECUTE AS` for service writes to STREAM tables, which require autocommit.
- TypeScript: check `QueryResponse.status` on `query()`; hand-authored FILE columns accept `kalamFile()` with `@kalamdb/orm`, and generated FILE columns use `queryWithFiles` + `FILE("key")`; read FILE columns via `queryRows` / `row.file()` (no `downloadFile()` helper). See [typescript-files.md](typescript-files.md).
- For browsers, prefer materialized live rows over raw events unless the app needs protocol-level frames.
- For browser frameworks, make sure `@kalamdb/client` is not prebundled away from its companion WASM asset, and verify that `.wasm` files are emitted and served as binaries rather than HTML fallbacks.
- For topic workers, ACK only after successful processing.
- For PostgreSQL, prefer `auth_mode 'account_login'` for session-based bridge auth.
- Keep SDK docs in the KalamSite repo aligned when SDK entry points change.

## Example Sources

- `examples/react-ai-chat/`
- `examples/chat-with-ai/`
- `examples/simple-typescript/`
- `examples/summarizer-agent/`
- `link/sdks/rust/examples/`
- `link/sdks/dart/example/`
- `link/sdks/dart/sync/example/`
- `pg/local_test.sql`