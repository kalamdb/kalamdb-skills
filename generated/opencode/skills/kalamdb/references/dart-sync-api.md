# Dart Sync API

Method tables for `kalam_sync` / `Kalam`. Overview: [dart-sync.md](dart-sync.md).

## `Kalam`

| Method | Returns | Description |
|--------|---------|-------------|
| `Kalam.open({url, subject, ...})` | `Future<Kalam>` | Open account-scoped Drift cache; lazy socket |
| `Kalam.catchUp({...})` | `Future<KalamCatchUpResult>` | Bounded replay or resumable initial snapshot; `cancellation` supports worker shutdown |
| `Kalam.id()` | `String` | RFC 4122 v4 id |
| `table(spec)` | `KalamTableBinding<T>` | Bind generated `KalamTableSpec` |
| `subscribe(consumer)` | `Future<KalamSyncSubscription>` | Start widget/service-scoped live consumer |
| `pause()` / `resume()` | `Future<void>` | Lifecycle; resume from SQLite checkpoint |
| `dispose()` | `Future<void>` | Close sync, transport, database |

`open()` params: `url`, `subject` (required), `authProvider`, `namespace` (default `default`), `actionDefinitions`, `keepaliveInterval`, `databaseFactory` (default `KalamFlutterDatabaseFactory` → `drift_flutter` SQLite).

## `KalamTableBinding<T>`

| Method | Description |
|--------|-------------|
| `consumer({sql, batchSize, params})` | Durable live consumer for this table |
| `insert` / `update` / `delete` | Bidirectional only; local write + DML outbox |
| `optimisticInsert` / `optimisticDelete` | Overlay for custom actions |
| `watch()` | Local decoded rows |
| `watchWithSyncState()` | Rows + `KalamSyncedRow.sync` |

`replicaOnly` → `insert`/`update`/`delete` throw.

## `KalamScope`

| Method | Use |
|--------|-----|
| `KalamScope(kalam:, child:)` | Provide session; pauses on background |
| `KalamScope.of(context)` | Depend on session (rebuilds) |
| `KalamScope.read(context)` | `initState` — no rebuild |

## Actions

`kalam_sync_generator`: `@KalamActionPayload()`, `@KalamActionModule(namespace:)`, `@KalamAction(name:)`.

`build_runner` emits `<module>ActionsDefinitions` and `<Module>Queue`.

| `KalamActionContext` | Description |
|----------------------|-------------|
| `idempotencyKey` | Action UUID |
| `step(name, run:, encode:, decode:)` | At-most-once named step |
| `queryWithFiles(stepName, {sql, files, params})` | FILE upload as a step |

Queue `enqueue` / generated methods: `orderingKey`, `optimistic: table.optimisticInsert(row)`.

## Drift types

`import 'package:kalam_sync/drift.dart';` for `KalamSyncDatabase`, `KalamSyncStore`, and `package:drift/drift.dart`. App UI code should stay on `package:kalam_sync/kalam_sync.dart`.

## Durable progress

`KalamCheckpoint`: `seq`, `versionDomain`, `queryFingerprint`, `snapshotCursor`, `snapshotComplete`, `snapshotAppliedSeq`. `resumeFrom` and `resumeSnapshotCursor` select the correct restart mode. Never compare `seq` across different domains.

`KalamEventConsumer(..., reset:)`: optional transactional projection reset for expired-history recovery. Use the same database as row application. Built-in table consumers supply it.

`KalamCancellationToken`: pass to `Kalam.catchUp(cancellation:)` for cooperative stop. `KalamCatchUpResult` reports remaining work; a confirmed snapshot/replay barrier is required for completion.

See `package:kalam_sync/workmanager.dart` and the package README for scheduling and dispatcher integration. Use account-scoped unique work and credentials resolved inside the worker.
