# `kalam dev`

Long-running local dev orchestrator. Blocks until `Ctrl+C`. Requires `kalam.toml`.

Sources: `cli/DEV.md`, `cli/src/workflow/dev/orchestrator.rs`.

## Agent Mode

```bash
kalam dev --agent
```

Runs the local KalamDB development environment in deterministic, non-interactive mode optimized for AI coding agents and automation.

`--agent` never waits for stdin. It auto-downloads a missing compatible server version, reuses **this project's** managed database (not an unowned healthy port), auto-applies ordinary `schema.sql` changes, and prints compact `KALAM_*` events. Destructive changes return `KALAM_ERROR code=DESTRUCTIVE_SCHEMA_CHANGE` unless `--force` is also passed. In human mode a destructive draft defaults to Cancel: Apply changes stored data, Reset drops the namespace, and Cancel leaves the database unchanged.

`KALAM_READY` means the server and schema pipeline are up. If an app process then exits, `kalam dev` keeps the database running, prints that the app is not running, and emits `KALAM_APP_EXITED`. Fix the app and run `kalam dev` again.

Preferred agent workflow: `kalam init --list-templates --json` → `kalam init --yes --template <id> ...` → `kalam dev --agent` → `kalam -c "<SQL>" --json`.

Use `kalam up` when you only need the database. `kalam dev start --agent` still detaches the same loop.

## Flags

| Flag | Purpose |
|------|---------|
| `--project-dir` | Project root |
| `--env` | Target env (default from `[project].default_env`) |
| `--namespace` | Override namespace |
| `--force` | Skip draft prompts in human mode; allow destructive apply in `--agent` |
| `--agent` | Deterministic non-interactive agent/automation mode |

## Background session

```bash
kalam dev start --agent
kalam dev status
kalam dev logs [--follow|-F] [--lines|-n N]
kalam dev stop
```

Foreground `kalam dev` is unchanged. `start` spawns a detached `kalam dev --agent` child (never recursive `dev start`), waits for `KALAM_READY`, and writes `kalam/cli/dev.session.json`. It reuses a live session instead of starting a second one. `status`/`stop` are idempotent. This is a PID/session file, not a machine-wide daemon.

Ready/error scanning uses only the **current** start: the CLI writes `--- kalam dev start ---` and ignores older `KALAM_ERROR` / `KALAM_READY` lines above that marker. Do not truncate the log by hand; retry `kalam dev start --agent`.

Compact events: `KALAM_DEV_STARTED`, `KALAM_DEV_REUSED`, `KALAM_DEV_STATUS`, `KALAM_DEV_STOPPED`, plus foreground `KALAM_READY`, `KALAM_SERVER_REUSED`, `KALAM_SCHEMA_APPLIED`, and `KALAM_APP_STARTED`. Startup failures may surface the child's `KALAM_ERROR` or `DEV_START_FAILED`. Logs live at `kalam/cli/logs/kalam.log`.

## Behavior

1. Resolve environment (`flag` → `KALAM_*` env → `kalam.toml` → `dev`)
2. Prechecks (schema source, target dirs, auth, server binary)
3. Start/reuse local server if `dev.auto_start_db = true`
4. Run schema pipeline if `dev.apply_schema` or `dev.generate_types`
5. Start `[dev.processes]` commands
6. Watch `schema.sql` when `[dev].watch` and `[schema].watch` are true
7. Stream prefixed logs; shutdown children on exit

## Server Modes

**Local** (`auto_start_db = true`): reuse this project's managed instance, or start `kalamdb-server`. Versioned binaries live in `~/.kalam/bin/<version>/`. Existing `kalam/server` data is honored; new projects use `.kalam/`. A healthy unowned port is an error, not reuse.

Exiting `kalam dev` leaves a database started by `kalam up` running. If `dev` started the database itself, it stops it.

**Remote** (`auto_start_db = false`): never starts a server; uses the linked URL. `kalam db reset` still refuses remote namespace drop.

## `[dev.processes]`

Map of name → shell command. TypeScript init writes `app = "<pm> dev"` by default. Add more keys for agents and workers — for example `agent = "pnpm agent"` for a `@kalamdb/consumer` process running beside a React app. Log prefix = key name (`[app]`, `[agent]`, …) vs `[cli]` and `[server]`.

Full-stack React + agent setup: [full-stack-react-agent.md](../examples/full-stack-react-agent.md).

## Schema Pipeline

Runs migrations + `kalam schema gen` + baseline update. On failure: pipeline pauses only; processes keep running. Retry: `kalam dev --force`. May prompt on `kalam/migrations/_draft.sql`.

## Functions

After the schema pipeline, `kalam dev` builds `functions/` and activates the project module (same as `kalam deploy`). Failures print as errors; they do not stop the app. A routine stays unimplemented until activate succeeds. Bodyless routines without a `functions/src/` handler warn at build time. Use the **0.9.1** CLI with the matching server.

Schema sync (drafts, what not to run, `kalam schema gen` languages): [schema-sync.md](schema-sync.md). `kalam schema` has `gen` only. `kalam --watch-schema` is deprecated.

## Examples

```bash
cd my-app && kalam dev
kalam dev --agent
kalam dev --force
kalam dev start --agent
kalam dev --env prod   # caution: prod-linked config
```

## Agent Rules

- Prefer `kalam dev --agent` or `kalam dev start --agent` over interactive `kalam dev` from coding-agent shells.
- Do not hand-edit `src/generated/` or `lib/generated/`; let watch or `kalam schema gen` refresh.
- Config: [kalam-toml.md](kalam-toml.md). Migrations: [cli-lifecycle.md](cli-lifecycle.md).

## Errors

| Error | Fix |
|-------|-----|
| `kalamdb-server not found` / `SERVER_BINARY_MISSING` | Install binary, set `KALAMDB_SERVER_BIN`, or use `kalam dev --agent` to auto-download |
| `KALAM_ERROR code=DESTRUCTIVE_SCHEMA_CHANGE` | Rerun `kalam dev --force` only if you intend to rebuild development data |
| `KALAM_ERROR code=DEV_START_FAILED` | Inspect `kalam dev logs`; retry `kalam dev start --agent` |
| `KALAM_ERROR code=AUTH_REQUIRED` | `kalam login` for the reported profile |
| `KALAM_ERROR code=PORT_IN_USE` | Stop the other listener or init with `--server-url http://localhost:2933` |
| `KALAM_ERROR code=SERVER_DOWNLOAD_FAILED` | Check network or set `KALAMDB_SERVER_BIN` |
| `KALAM_ERROR code=MIGRATION_FAILED` / `SCHEMA_FAILED` | Fix `schema.sql` or the failed migration, then retry `kalam dev --agent` |
| `schema pipeline paused` | Fix error, then `kalam dev --force` |
| `function build failed` / `function activation failed` | Fix `functions/src` or auth, then retry; `CALL` stays unimplemented until activate succeeds |
| `migration failed previously` after reset | Namespace not dropped — run `kalam db reset --yes` or `kalam db migration retry` |
| Empty `[dev.processes].*` command | Fix command in `kalam.toml` |
