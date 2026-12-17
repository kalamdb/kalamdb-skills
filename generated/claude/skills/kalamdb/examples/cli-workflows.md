# CLI Workflow Examples

## Template-First (Agents)

Before scaffolding manually, check [cli-templates.md](../references/cli-templates.md) and init with the closest `--template`:

```bash
kalam init --yes --name my-app --languages typescript --template simple-live --server-mode local --package-manager pnpm
kalam dev --agent
```

Extend the template (`schema.sql`, `src/`, `[dev.processes]`) instead of rebuilding the same layout. Quick catalog: [cli-templates.md](cli-templates.md).

## New Project (Interactive)

```bash
mkdir my-app && cd my-app
kalam init
kalam dev
```

`kalam init` scaffolds `kalam.toml`, `schema.sql`, `kalam/migrations/`, `kalam/seed.sql`, generated SDK output paths, and (for TypeScript) `[dev.processes].app`. `kalam up` starts only the database. `kalam dev` attaches to that database (or starts one), runs the schema pipeline, and supervises `[dev.processes]`.

## Full-Stack React + Topic Agent

```bash
kalam init --yes \
  --name my-chat \
  --languages typescript \
  --template chat-with-ai \
  --server-mode local \
  --package-manager pnpm
kalam dev --agent
```

Use `--template react-ai-chat` for approvals and attachments. The [full-stack-react-agent.md](full-stack-react-agent.md) guide is only the manual delta when no example matches.

## New Project (Non-Interactive / Agents)

```bash
mkdir my-app && cd my-app
kalam init --yes \
  --name my-app \
  --schema-mode sql \
  --languages typescript \
  --server-mode local \
  --package-manager pnpm
kalam up
kalam -c "SELECT table_name FROM information_schema.tables LIMIT 20;" --json
kalam down
```

Use `--yes` in CI, piped shells, or any non-TTY environment. Pass every choice explicitly. `kalam dev --agent` is the preferred coding-agent development command when you can keep a foreground process; `kalam dev start --agent` detaches that same loop.

## New Flutter / Dart Project

```bash
mkdir my-app && cd my-app
kalam init --yes \
  --name my-app \
  --schema-mode sql \
  --languages dart \
  --template simple-live \
  --server-mode local
kalam schema gen --languages dart
```

`--languages flutter` is accepted and stored as `dart`. Init writes `pubspec.yaml`, `lib/main.dart`, `schema.sql`, and `lib/generated/kalam.dart` (`KalamTableSpec` codecs). If Flutter is on `PATH`, init also runs `flutter create` and `flutter pub get`.

## TypeScript App Against Existing Server

```bash
kalam init --yes \
  --name my-app \
  --languages typescript \
  --template simple-live \
  --server-mode remote \
  --server-url http://localhost:2900
kalam dev
```

Set `dev.auto_start_db = false` in `kalam.toml` when the server is managed externally.

## Schema Change Loop

```bash
# edit schema.sql
kalam schema gen
kalam db migration create add_comments_table
kalam db migrate
```

With `kalam dev` running and `dev.watch = true`, schema edits trigger regeneration and draft migration updates automatically.

## Fresh Local Database

Rebuild only the resolved local database. Configuration and logs stay. Remote namespaces are not dropped.

```bash
kalam down
kalam db reset
kalam db seed
kalam up
```

`kalam dev --exec "npm test"` creates an isolated temporary database, injects connection settings, runs the command, and cleans up.

See [cli-lifecycle.md](../references/cli-lifecycle.md).

## Link Production Environment

```bash
kalam link --env prod --url https://db.example.com --namespace my-app
kalam status --env prod
kalam deploy --env prod --dry-run
kalam deploy --env prod
```

`link` does not change `project.default_env`. Set `purpose = "production"` on the connection (or use a name like `prod`) so deploy requires committed migrations.

## First Query (Ad-Hoc SQL)

```bash
kalam --url http://127.0.0.1:2900 --user admin --password AdminPass123! \
  --command "SELECT * FROM system.namespaces LIMIT 10"
```

## File Execution

```bash
kalam --url http://127.0.0.1:2900 --file setup.sql --format json
```

## Live Query

```bash
kalam --subscribe "SUBSCRIBE TO app.messages WHERE room = 'main' OPTIONS (last_rows=50, batch_size=100)"
```

## Credential Flow

```bash
kalam login --instance local --user admin --password AdminPass123!
kalam whoami --instance local
kalam --instance local --command "SHOW TABLES IN app"
kalam logout --instance local
```

Workflow environments use credential instances `kalam-dev` and `kalam-prod` by default.
