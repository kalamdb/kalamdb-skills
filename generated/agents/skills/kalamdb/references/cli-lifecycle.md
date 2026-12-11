# CLI Lifecycle

Everyday database and environment commands. Pair with [cli-init.md](cli-init.md) / [cli-dev.md](cli-dev.md). Config: [kalam-toml.md](kalam-toml.md). Spec: `specs/035-cli-everyday-lifecycle/spec.md`.

## Mental Model

One resolved target for SQL, `dev`, `up`, `down`, `status`, and `logs`.

| Target | Selection | Storage |
|---|---|---|
| Project-local | Default | Existing `kalam/server` if present, else `.kalam/` |
| Shared local | `--global` / `-g` | `~/.kalam/servers/default/` |
| Named environment | `--env NAME` | Linked URL + namespace |

Precedence: flags → `KALAM_ENV` / `KALAM_URL` / `KALAM_NAMESPACE` → `kalam.toml`. Reject `--global` with `--env`, `--url`, or `--host`. `kalam link` does **not** change `project.default_env`.

A listening port is not ownership. Reuse only when `instance.json` matches the live process.

## Everyday commands

| Command | Purpose |
|---------|---------|
| `kalam up [-g]` | Start only the database, in the background |
| `kalam down [-g]` | Stop that database; keep data |
| `kalam status [--env]` | Server state and paths; namespace migrations for development targets |
| `kalam instances` (aliases: `servers`, `list`) | Managed local servers and saved connections with sign-in status |
| `kalam logs [-g] [--follow / --tail]` | SQL diagnostics or the local capture file |
| `kalam` / `kalam -c` | SQL against the same target |
| `kalam db reset` | Rebuild the **local** database from migrations + `kalam/seed.sql` |
| `kalam db seed` | Rerun development fixtures (idempotent file; refused for production purpose) |
| `kalam db migrate` | Apply pending numbered migrations |
| `kalam db migration ...` | Create/status/seal/retry/repair |
| `kalam schema gen` | Generate SDK types from local SQL (typescript, dart, rust, python). No `pull` or `watch` subcommand. See [schema-sync.md](schema-sync.md) |
| `kalam deploy [--dry-run]` | Generate, build procedures, migrate, activate. Prints a plan; procedure rollback does not undo schema. Lifecycle: [server-functions.md](server-functions.md) |
| `kalam link --env --url --namespace` | Save a named environment |

`up`/`down` manage local processes only. Named cloud logs use authenticated SQL. They stay on this project's runtime even if `default_env` is remote.

## Agent workflow

```bash
kalam init --list-templates --json
kalam init --yes --template <id> --languages typescript --package-manager npm
kalam up
kalam status --json
kalam dev --agent
kalam -c "SELECT 1" --json
kalam db reset
kalam dev --exec "npm test"
```

`--agent` prints `KALAM_READY` / `KALAM_ERROR`. A failed schema edit does not stop the database or application; the watcher retries after the file is fixed. Do not inject CLI root credentials into `[dev.processes]`. `--exec` may inject test-database credentials into the child only.

## `kalam db reset`

Resolves the local target first. Stops the managed process, deletes **data** (keeps `server.toml` and logs), starts again, applies migrations, seeds once.

Does **not** drop a remote namespace. Use a separate cloud/host operation for that.

```bash
kalam db reset
kalam db seed
kalam dev
```

## Layout

```text
my-app/
  kalam.toml
  schema.sql
  kalam/migrations/
  kalam/seed.sql
  kalam/server/          # honored when it already exists
  .kalam/data logs/ run/ # runtime; gitignored

~/.kalam/
  credentials.toml
  bin/<version>/kalamdb-server
  servers/default/
```

Pin `project.server_version` (init writes the CLI version). Cached binaries live under `~/.kalam/bin/<version>/`.

## v1 Limitations

- `schema.mode = "remote"` is rejected; keep `schema.sql` as the source of truth
- Remote log streaming not implemented
- Managed-cloud provisioning is a later `cloud` group, not `up`/`down`

## Agent Rules

- Commit migration files with schema changes. Production/staging purpose requires committed migrations that actually cover the schema diff.
- Use `kalam status` before deploy/debug. Offline is OK: database may be `stopped`, `unowned`, `unreachable`, or schema `unknown` / `authentication_required`.
- Dart `kalam schema gen` writes `KalamTableSpec` codecs from `schema.sql` (no live server).
- `kalam deploy --dry-run` is mutation-free.

## Server discovery and status

An unconfigured folder reports "No local server is configured in this folder"
and suggests `kalam up`, `kalam status -g`, and `kalam servers`. It does not
probe an unrelated server on the default port. Legacy `kalam/server` layouts
and existing server.toml configurations remain supported.

`kalam servers [--json]` lists running and stopped CLI-managed instances with
URL, folder, and local/global scope. Starts through `up` and `dev` register
under `~/.kalam/server-registry/`. Entries reference instance.json; state is
checked from current process identity rather than cached or inferred from a
listening port. Missing/unreadable records appear as unavailable.

For older instances, run `status` or `up` in their folder to register them.
Listing also discovers the current-folder and default-global records. Servers
launched manually are not scanned.

Human status uses `server` and `namespace migrations` instead of `database`
and `schema`. Reachable local endpoints without a matching process record say
`running (not managed from this folder)`. JSON preserves legacy `database`
and `schema` fields where applicable and adds `namespace_migrations`;
unconfigured targets report `server: not_configured`.

## Unified named instances

`kalam instances`, `kalam servers`, `kalam list`, and legacy
`kalam --list-instances` share a view of local managed servers and saved cloud
credentials. Use `--local` / `--cloud` to filter the subcommands, `--check`
to probe cloud reachability, and `--json` for the `instances` array.
Each row shows its sign-in status and saved user when available. Managed
sign-ins belong to a runtime directory and must match the saved endpoint.
Older standalone logins stay listed independently, even on the same port.

Use names shown in the listing from any directory:
```bash
kalam login --instance analytics --user root --password
kalam status --instance analytics
kalam logs --instance analytics --follow
kalam down --instance analytics
kalam up --instance analytics
```
Local names normally use folder basenames; the shared server uses `global`.
Collisions receive suffixes; ambiguous names are rejected. Named selection
cannot be combined with `--global`, `--env`, `--url`, `--host`, or
`--project-dir`. Cloud instances support authenticated SQL status and logs; up/down reject cloud targets.

## SQL diagnostics for named instances

`kalam status --instance NAME` queries system.cluster with saved authentication.
`kalam logs --instance NAME [-n N] [--follow | --tail]` reads system.server_logs.
Running local instances use SQL when their own saved sign-in is usable.
Stopped or signed-out instances and expired logins without refresh use local
process status and the capture file. Use `--local-file` to read the capture
file directly. Run `kalam login --user root --password` in the instance
directory, or select the displayed name with `--instance`. Sign in again
after changing the managed directory or port.

SQL diagnostics require the server's existing administrative system-table access.
SQL logs require `[logging] format = "json"`. Missing JSON logs produce an
explicit hint. Follow mode polls once per second with a timestamp cursor and
reads the node answering the query; it is not a durable cluster-wide stream.
Expired saved tokens refresh through the SDK when possible; otherwise rerun login.
