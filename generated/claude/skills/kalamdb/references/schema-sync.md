# Schema Sync

Use this file when changing `schema.sql`, reviewing migrations, regenerating SDK types, or deciding between `kalam dev` and explicit migration commands.

Sources: [Local development](https://kalamdb.org/docs/current/cli/dev), [Schema watch](https://kalamdb.org/docs/current/cli/schema-watch), [Migrations](https://kalamdb.org/docs/current/cli/migrations), KalamDB 0.9.1 CLI (`kalam schema` has `gen` only).

## Loop

`schema.sql` is the schema source. Generated clients are outputs.

1. Edit `schema.sql` with current Postgres DDL (`CREATE SCHEMA`, `CREATE TABLE ... WITH (TYPE = ...)`). See [postgres.md](postgres.md).
2. Run `kalam dev` (coding agents: `kalam dev --agent` or `kalam dev start --agent`).
3. The CLI diffs `schema.sql` against `kalam/.schema-baseline.sql`, updates `kalam/migrations/_draft.sql`, applies pending numbered migrations, then runs `kalam schema gen` when `generate_types = true`.
4. Review the draft. Seal and apply it, or let agent mode apply an ordinary change.
5. Commit `schema.sql`, the numbered migration, and generated artifacts together. Do not hand-edit `src/generated/`, `lib/generated/`, or `functions/src/generated/`.

`kalam dev` polls `schema.sql` every 2 seconds when **both** `[schema].watch` and `[dev].watch` are true, then debounces until the file is stable. That watch reads the file in the repo. It does not poll `system.tables`.

```toml
[schema]
watch = true

[dev]
watch = true
apply_schema = true
generate_types = true
```

Enable both watch flags or the file is not polled. Schema failures pause only the schema pipeline. App and server logs keep streaming.

## What not to run

| Command | Status |
|---------|--------|
| `kalam schema gen` | Supported. Reads project SQL and writes TypeScript, Dart, Rust, and Python artifacts. `--languages` must name an enabled target. `--check` compares disk to the contract and does not prove the database was migrated. |
| `kalam schema watch` | Not a command. Watch is part of `kalam dev`. |
| `kalam schema pull` | Not a 0.9.1 command. Older docs listed it; the CLI rejects it. |
| `kalam --watch-schema` | Deprecated server polling. It does not read `kalam.toml` or manage migrations. Use `kalam dev`. |
| `schema.mode = "remote"` | Rejected by `kalam schema gen`. |

## Drafts and numbered migrations

| File | Meaning |
|------|---------|
| `kalam/migrations/_draft.sql` | Uncommitted diff from `schema.sql`. Not applied to production until sealed. |
| `kalam/migrations/YYYYMMDDHHMMSS_name.sql` | Ordered migration with `-- UP` and `-- DOWN`. |

During `kalam dev`, numbered migrations apply on startup and after a watched change. The draft waits for confirmation unless you are in agent mode.

- Human mode: Apply seals and applies, Reset drops the namespace and rebuilds from `schema.sql`, Cancel leaves the database unchanged. `--force` skips the prompt and does not auto-seal the draft.
- `--agent`: auto-applies ordinary `schema.sql` changes. Destructive changes return `KALAM_ERROR code=DESTRUCTIVE_SCHEMA_CHANGE` unless `--force` is also set.

Explicit commands when you want a reviewed file instead of the watcher:

```bash
kalam db migration create add_completed
kalam db migration status
kalam db migration seal    # renames _draft.sql; does not apply
kalam db migrate
kalam schema gen
kalam schema gen --check
```

Do not generate a second numbered migration for a draft that was already applied. Do not edit a migration after it has been applied to a shared environment. Checksums protect history. Fix with a new migration.

`kalam db migration repair --mark-applied` only changes bookkeeping after the SQL effects are already proven. There is no automatic down command. A `-- DOWN` section is reviewable SQL, not a promise of safe rollback. Function rollback does not undo schema or backfills.

## Deploy

`kalam deploy` generates artifacts, builds functions, applies numbered migrations, and activates the module. `kalam deploy --dry-run` does not apply or activate. Neither command starts the frontend, mobile app, or worker processes.

For an existing populated table, add a nullable column, backfill, regenerate clients, and keep a read fallback until old writers are gone. A USER-table backfill run as root does not fill every user's partition. Renames and type changes need an expand–migrate–contract rollout. Recreate live subscriptions after the committed schema changes.

`kalam db reset` (add `--yes` in non-interactive shells) clears local state so the next `kalam dev` can reapply. It is a development reset, not a production migration.
