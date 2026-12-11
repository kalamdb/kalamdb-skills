# CLI

Use this file for `kalam` CLI command work, shell examples, smoke tests that use the CLI, credential handling, and schema watch flows.

## Sources

- `cli/README.md`
- `cli/DEV.md`
- `docs/getting-started/cli.md`
- `cli/src/args.rs`
- `cli/src/args/workflow.rs`
- `cli/src/commands/`
- `cli/src/workflow/`
- `cli/tests/`

## Install And Build

```bash
curl -fsSL https://kalamdb.org/install.sh | sh -s -- --version 0.9.1
cd cli && cargo build --release
```

Install the CLI and `kalamdb-server` from the same 0.9.1 release. `npm i -g @kalamdb/cli` currently resolves to the published 0.9.0 package; use it only when that registry line is the one you intend. Do not install `0.7.0-beta.0` against a 0.9 server.

The source build binary is `cli/target/release/kalam`.

## Primary Commands

Everyday:

- `kalam` / `kalam -c "<SQL>"` / `kalam --file query.sql` — SQL against the resolved target
- `kalam init` — add KalamDB to an app, or scaffold a template
- `kalam instances` (aliases: `servers`, `list`) — instance inventory and sign-in status; `--local`, `--cloud`, `--check`, `--json`; use displayed names with lifecycle `--instance NAME`
- `kalam up` / `kalam down` / `kalam status` / `kalam logs [--follow | --tail]` — local database lifecycle (`-g` = shared `~/.kalam/servers/default`)
- `kalam dev` / `kalam dev --agent` — schema watch, types, and application processes
- `kalam login` / `kalam logout` / `kalam whoami`
- `kalam doctor` (`--strict` exits non-zero on any failed check; `-v` is verbose)
- `kalam update` / `kalam version`

Project workflow (`kalam.toml`):

- `kalam link` — save a named environment (does not change `project.default_env`)
- `kalam schema gen [--languages typescript,dart,rust,python] [--check]` — generate types from local SQL. There is no `schema pull` or `schema watch` subcommand. Watch and drafts: [schema-sync.md](schema-sync.md).
- `kalam db migrate` / `kalam db reset` / `kalam db seed` / `kalam db migration ...`
- `kalam deploy [--dry-run]` — generate, build procedures, apply migrations, activate; `--dry-run` is mutation-free
- `kalam functions build` / `status` / `revisions` / `rollback` / `logs` / `override`

`kalam token`, `kalam invite`, and credential flags remain auth utilities.

Bodyless `CREATE FUNCTION` / `CREATE PROCEDURE` identities are bound with generated `procedure.<schema>.<method>(handler)` named exports. Generation writes one `functions/src/<schema>/<routine>.ts` per identity. `.unimplemented()` scaffolds typecheck and build but are omitted from the compiled registry (`missing` or inline fallback). Full lifecycle: [server-functions.md](server-functions.md).

Project workflow (split for tokens): [cli-init.md](cli-init.md), [cli-dev.md](cli-dev.md), [cli-lifecycle.md](cli-lifecycle.md), [kalam-toml.md](kalam-toml.md).

## Important Flags

Connection and auth:

- `--url <url>`, `--host <host>`, `--port <port>`
- `--token <jwt>`
- `--user <user>`, `--password [password]`
- `--oidc`, `--no-browser`, `--brokered`
- `--instance <name>`
- `--save-credentials`

Execution:

- `--command <sql>`
- `--file <path>`
- `--subscribe <sql>`
- `--list-subscriptions`
- `--consume --topic <name> [--group <id>] [--from earliest|latest|<offset>] [--consume-limit N] [--consume-timeout SECONDS]`
- `--format table|json|csv`, `--json`, `--csv` — table format expands multi-line `EXPLAIN` plans to terminal width; JSON for full plan text
- timeout controls: `--timeout`, `--connection-timeout`, `--receive-timeout`, `--auth-timeout`, `--subscription-timeout`, `--initial-data-timeout`
- timeout presets: `--fast-timeouts`, `--relaxed-timeouts`

## Interactive Meta-Commands

- `\help` / `\?`
- `\quit` / `\q`
- `\info` / `\session`
- `\sessions`
- `\format <table|json|csv>`
- `\dt` / `\tables`
- `\d <table>` / `\describe <table>` — column list via `information_schema.columns` (Kalam `data_type`)
- `\format <table|json|csv>` — use `json` for full `EXPLAIN` plan strings
- `\as <user_id> <sql>`
- `\stats` / `\metrics`
- `\health`
- `\flush`
- `\export <namespace.table> [--user-id <id>] [--output <file.zip>]`
- `\import <namespace.table> <file.zip> [--user-id <id>]`
- `\refresh-tables` / `\refresh`
- `\live <sql>` / `\subscribe <sql>`
- credential commands: `\show-credentials`, `\update-credentials`, `\delete-credentials`
- `\cluster ...`

Table transfer notes:

- `\export` waits for job completion and downloads the resulting ZIP archive locally.
- `\import` uploads a ZIP archive and waits for the import job to complete.
- Backend infers table type from table metadata; no table type flag is required.
- For user tables, `--user-id` is required and the backend returns a validation error if missing.
- CLI progress indicators are shown during upload/download and while waiting for OIDC verification or query responses (unless `--no-spinner` is set).
- `kalam invite --email <email> --role <user|service|dba|system> [--expires-in-days 7]` creates a pending OIDC email invite through `CREATE USER INVITE`; it requires stored or supplied DBA/system credentials.

## Env Vars

- `KALAMDB_SERVER_URL`
- `KALAMDB_ROOT_PASSWORD`
- `KALAMDB_ADMIN_USER`

## OIDC Login

`kalam login --oidc` uses browser Authorization Code with PKCE and exchanges the callback code through KalamDB. `kalam login --oidc --no-browser` uses direct provider device flow when available, then exchanges the provider ID token through KalamDB. `--brokered` keeps the provider device code on the server and polls KalamDB. All successful OIDC modes should persist KalamDB access and refresh tokens. When `kalam login` is run from an interactive terminal, successful local and OIDC logins should continue straight into the SQL shell; non-interactive invocations should still exit after the login result so automation stays one-shot.

Name a cloud or OIDC server: `kalam login --oidc --instance prod --url https://db.example.com`. A remote login without `--instance <name>` is refused. The default name `local` always means the current project, so it cannot select a saved cloud login. From any directory, `kalam --instance prod` uses that server's URL and does not apply the current project's namespace or root password. `--url` and `--host` can override a saved remote connection. Managed instance names are tied to their server. `kalam dev` still follows the project directory and says so when `--instance` points somewhere else. `kalam db`, `kalam deploy`, `kalam link`, and `kalam functions` refuse `--instance` when that name is a different server, so a cloud login cannot migrate or deploy the local project. A stopped local server that still lists a port another server is using cannot receive SQL; `kalam up --instance <name>` starts it on a free port. SQL from a project whose configured URL is already another running local server is refused too, so the query does not land in that database. Several local projects and cloud logins show up together in `kalam instances`; `up`, `down`, `status`, and `logs` take the same names. Password login against an OIDC-only server, including non-interactive `kalam -c`, tells you to add `--oidc` and names the server it reached. A saved token for that same server still works.

For a managed local server, sign in with `kalam login --user root --password`
from its directory or use `kalam login --instance <name> --user root --password`
with the name from `kalam instances`. This saves sign-in for that runtime
directory and endpoint. `whoami`, SQL, and `logout` use the same selection.
Older standalone logins require a new sign-in on the managed instance.

## Schema Watch

Prefer **`kalam dev`** (or `kalam dev --agent`). It polls `schema.sql`, runs the migration pipeline, and regenerates SDK artifacts. There is no `kalam schema watch` subcommand.

`kalam --watch-schema` is legacy server-side polling of `information_schema`. It does not read `kalam.toml`, manage migrations, or start child processes. Use it only for older environments that are not a `kalam init` project:

```bash
kalam --watch-schema --namespace app --run "npm run schema:gen" --run-on-start
```

## Quick Start: New Project

```bash
mkdir my-app && cd my-app
kalam init --list-templates --json
kalam init --yes --template <id> --languages typescript --package-manager npm
kalam dev start --agent
kalam -c "SELECT table_schema, table_name FROM information_schema.tables;" --json \
  --url http://127.0.0.1:2900 --user root --password kalamdb123
```

Inside a project, `kalam -c` uses the namespace from `kalam.toml`, so `users` means that project's `users` table. On a local server, a missing or expired saved login falls back to the root password in `kalam/server/server.toml` only when that password belongs to the same server. Pass `--instance <name>` for another saved server, or `--url`/`--user`/`--password` when you are outside the project. A saved login for a different URL is not sent to the project database.

## Database discovery

Prefer querying KalamDB when you need the current schema or state.

Use:

```bash
kalam -c "<SQL>" --json --url http://127.0.0.1:2900 --user root --password kalamdb123
```

Tables:

```sql
SELECT table_schema, table_name
FROM information_schema.tables;
```

Columns:

```sql
SELECT table_schema, table_name, column_name, data_type, is_nullable, column_default
FROM information_schema.columns
ORDER BY table_schema, table_name, ordinal_position;
```

Do not infer the current database schema solely from generated application code if the live database is available. Prefer `LIMIT`, `WHERE`, `COUNT`, and `EXISTS` instead of dumping large tables.

Non-interactive (CI/agents):

```bash
kalam init --yes --name my-app --schema-mode sql --languages typescript --server-mode local
kalam dev --agent
```

See [cli-init.md](cli-init.md) / [cli-dev.md](cli-dev.md) / [cli-lifecycle.md](cli-lifecycle.md) for workflow detail.

### Server lifecycle output

- `kalam up` prints the server URL from `server.public_origin` when that value is an `http://` or `https://` origin, and otherwise `http://localhost:<port>`. A bind address such as `0.0.0.0` is not a client URL. It also prints the PostgreSQL URL (`postgres://localhost:<port>`), the Admin UI link (that same HTTP origin plus `/ui`), the server.toml path, data folder, log file, and initial root login credentials. `up` enables the PostgreSQL wire listener. A database already running without that listener is restarted once so the wire port is live. Existing databases keep their current password. Credentials are omitted from JSON/agent output and saved workflow logs. The CLI still reaches the process on the loopback URL for health checks and local SQL.
- `kalam status` for a server started by `up` shows server state and paths without migration or development-session details. Development sessions retain project diagnostics.
- `kalam logs` identifies the source. It uses the capture file when a local instance is stopped or has no usable saved sign-in. Use `--local-file` to always read the file. `--tail` aliases `--follow`; Ctrl+C ends following. Managed console output uses `console.log`, separate from the server's structured `server.log`.
- `kalam down` reports whether it stopped a running server or the server was already stopped; data is preserved.
- Use `-g` consistently with all four commands to target the shared server.
