# Server Functions

Use this file for server functions: `CREATE FUNCTION` (returns a value, invoked with `SELECT`) and `CREATE PROCEDURE` (`CALL`, `OUT`/`INOUT`, no `RETURNS`). **0.9.1.** Not SQL builtins (`SNOWFLAKE_ID()`, `NOW()`, …). Named types: [types.md](types.md). CLI: [cli.md](cli.md) + [cli-dev.md](cli-dev.md). Schema sync: [schema-sync.md](schema-sync.md). Indexes used by nested SQL: [indexes.md](indexes.md).

## Sources

- `docs/reference/sql.md` (Procedures)
- https://kalamdb.org/docs/current/server/sql-reference/procedures
- `docs/getting-started/cli.md` (Server functions)
- `examples/chat-with-ai/kalam/schema.sql`
- `examples/chat-with-ai/functions/src/`

## One contract, four origins

| Origin | How | `ctx.http` | `ctx.source.kind` |
|---|---|---|---|
| SQL / PGWire | `SELECT schema.fn(...)` or `CALL schema.proc(...)` | `null` | `"call"` |
| HTTP | `POST /v1/functions/{namespace}/{procedure}` | present | `"call"` |
| Topic trigger | `CREATE TRIGGER … ON TOPIC … EXECUTE PROCEDURE` | `null` | `"topic"` |
| Schedule | `CREATE SCHEDULE … EXECUTE PROCEDURE` | `null` | `"schedule"` |

Same procedure can be SQL+HTTP. Topic handlers take `PAYLOAD`. No table `AFTER ROW` triggers — route writes through a topic.

`CREATE` / `DROP` / `GRANT EXECUTE` / `REVOKE EXECUTE` require DBA or System. `CALL` requires `EXECUTE` (owner, DBA, System always may). New procedures are not `PUBLIC`. `PUBLIC` does not include anonymous.

## SQL

```sql
CREATE [OR REPLACE] FUNCTION [<schema>.]<name> (
  <arg> <type> [NOT NULL] [NONEMPTY] [, ...]
)
RETURNS [ROW TYPE] <type>
LANGUAGE <JAVASCRIPT|JS|TYPESCRIPT|TS>
[SECURITY INVOKER | SECURITY DEFINER]
[COMMENT ['<text>' | = '<text>']]
AS $$
  return input;
$$;

CREATE [OR REPLACE] PROCEDURE [<schema>.]<name> (
  <arg> <type> [OUT|INOUT] [NOT NULL] [NONEMPTY] [, ...]
)
LANGUAGE <JAVASCRIPT|JS|TYPESCRIPT|TS>
[SECURITY INVOKER | SECURITY DEFINER]
AS $$
  /* no RETURNS */
$$;

SELECT [<schema>.]<function>(<literal> [, ...]);
CALL [<schema>.]<procedure>(<literal> [, ...]);
GRANT EXECUTE ON FUNCTION [<schema>.]<name> TO <PUBLIC|user|service|<role>|anonymous>;
GRANT EXECUTE ON PROCEDURE [<schema>.]<name> TO <PUBLIC|user|service|<role>|anonymous>;
```

`CREATE PROCEDURE ... RETURNS` is rejected. Match `GRANT`/`COMMENT`/`DROP` to `FUNCTION` or `PROCEDURE`.

- One name per schema. No overloads. Namespace must exist.
- `LANGUAGE` required only with a body. Project-backed procedures omit `LANGUAGE` / `AS`.
- `LANGUAGE JAVASCRIPT|JS`: parsed in V8 at CREATE. `TYPESCRIPT|TS`: stored until `kalam deploy` supplies compiled JS. `LANGUAGE SQL`: catalogs only; `CALL` unsupported.
- Body is `(ctx, input) => { ... }` unless it defines `function kalamInvoke`. `input` is a named object matching SQL params.
- `SECURITY INVOKER` (default): caller for RLS/`CURRENT_USER`. `DEFINER`: owner for that frame.
- `CREATE OR REPLACE` says `created` vs `replaced`; it does not create a module revision (`kalam deploy` does). Omitting `COMMENT` keeps the previous comment.
- `CALL` args: positional literals or 1-based `$n`. Result column is `result`. Nested `ctx.db` / `ctx.topics.publish` share the request tx; `ROLLBACK` drops both.
- `CALL` rejects arity mismatches, null for `NOT NULL`, invalid enum labels, missing composite `NOT NULL` fields (`INVALID_ARGUMENTS`).

## Host `ctx`

| Host | Purpose |
|---|---|
| `ctx.db.query` / `ctx.db.execute` | Nested SQL, same tx. STREAM DML autocommits outside that tx. |
| `ctx.orm` | Project TS only (Drizzle) |
| `ctx.functions.call(name, args)` | Nested CALL |
| `ctx.topics.publish(topic, payload)` | Stage publish; commit flushes |
| `ctx.log.info/debug/warn/error` | `system.procedure_logs` (`ctx.log` is not a function) |
| `console.*` | Same logger, `channel=console` |
| `ctx.http` | HTTP-root only |
| `ctx.sleep(ms)` | Cap 60s + remaining deadline |

Clients cannot send `context` / `ctx` / `source` / `actor` / `tx`. Await host Promises. Detached unhandled rejections fail the root transaction.

HTTP: body is named object, positional array, or empty. Success body is the return value (not `{status,result}`). `Authorization` / Cookie not readable. Nested procs cannot mutate the root response. Grant `TO anonymous` explicitly.

## Project TypeScript

```sql
CREATE FUNCTION chat.send_message(
  target chat.message_target NOT NULL,
  target_id TEXT NOT NULL,
  content TEXT NOT NULL
)
RETURNS chat.ai_inbox
SECURITY INVOKER;
```

```bash
kalam schema gen
# implement functions/src/<schema>/<procedure>.ts
kalam deploy   # or kalam dev
```

Bind with generated `procedure.<schema>.<method>(handler)` named exports. One scaffold file per procedure. Existing files preserved. `.unimplemented()` typechecks but is omitted from the compiled registry (`CALL` → not implemented).

When procedures are present, `kalam schema gen` creates `functions/tsconfig.json` for strict handler and inline-body checking. Existing configurations are preserved. Install TypeScript in the project so `kalam functions build` can run the check. Inline bodies receive arguments through `input`, for example `return input.name;`; semicolons inside `$$ ... $$` are preserved by the CLI and migration runner.

`kalam dev` builds `functions/` after the schema pipeline and activates. Failures print as errors; they do not stop the app. Use the **0.9.1** CLI with the matching server. A function that returns a value is invoked with `SELECT`, not `CALL`.

```bash
kalam functions build
kalam functions status --env dev
kalam functions revisions --env dev
kalam functions runtime --env dev
kalam functions logs --env dev
kalam functions rollback backend:<artifact> --env dev
```

`kalam deploy --dry-run` generates and builds without migrate/activate. Rollback does not undo schema.

## Topic triggers

```sql
CREATE TRIGGER chat.process_message
  ON TOPIC chat.ai_inbox
  EXECUTE PROCEDURE chat.on_message(PAYLOAD)
  WITH (principal = 'system', start = 'latest', retries = 5, retry_backoff = '1s', concurrency = 1);
ALTER TRIGGER chat.process_message ENABLE|DISABLE;
DROP TRIGGER IF EXISTS chat.process_message;
```

Declare `payload <topic>` on the procedure. Delivery is per-partition, ACK-after-commit, then `system.trigger_attempts` DLQ. Nested calls keep `ctx.source.kind = "topic"`.

## Schedules

Not native PostgreSQL. Do not use MySQL `CREATE EVENT`.

```sql
CREATE SCHEDULE reports.daily_summary
  CRON '0 9 * * *' TIME ZONE 'UTC'
  EXECUTE PROCEDURE reports.generate_daily_summary()
  WITH (principal = 'system', overlap = 'skip', misfire = 'skip');
CREATE SCHEDULE reports.frequent_summary
  INTERVAL '30 seconds' EXECUTE PROCEDURE reports.generate_daily_summary();
ALTER SCHEDULE reports.daily_summary DISABLE;
DROP SCHEDULE IF EXISTS reports.daily_summary;
```

Zero-parameter procedures only. Cron: five fields, IANA TZ (UTC default). Interval ≥ 1s. Overlaps and misfires skipped. `ctx.source.kind = "schedule"`. History: `system.procedure_logs` with `origin = 'schedule'`.

## Catalog

```sql
SELECT * FROM system.procedures;
SELECT * FROM system.triggers;
SELECT * FROM system.schedules ORDER BY schedule_id;
SELECT * FROM system.procedure_logs WHERE procedure_id = 'chat.send_message' ORDER BY timestamp DESC;
```

Logs omit bodies, args, results, and tokens.

Copy-paste: [sql-patterns.md](../examples/sql-patterns.md), [server-functions.md](../examples/server-functions.md).
