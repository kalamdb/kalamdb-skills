# Dart Sync API

Method tables for `kalam_sync` / `Kalam`. Overview: [dart-sync.md](dart-sync.md).

Await `Kalam.dispose()` before clearing any application-owned projection. It
drains active projectors and outbox actions before closing SQLite. Outbox work
is bounded to eight concurrent ordering keys; remaining queued work survives
disposal. A standalone `KalamActionRunner` exposes `dispose()` with the same
stop-claiming-and-drain behavior and rejects enqueue after disposal.

## `Kalam`

Check the installed SDK for `syncTables`, `client` and `enqueue` before using these newer APIs.

| Method | Returns | Description |
|--------|---------|-------------|
| `kalamSchema.open(...)` | `Future<Kalam>` | Open with CLI-generated SQL actions registered before outbox replay. Use syncTables for selected local replicas. |
| `db.local.chat.sendMessage(request, actionId: id)` | `Future<KalamActionRecord>` | Run the editable local mutation builder and atomically queue the backend call. A throwing or unimplemented stub saves nothing. |
| `db.queue.chat.sendMessage(request, optimistic: messages.optimisticInsert(row))` | `Future<KalamActionRecord>` | Persist one server request and an optional pending row. The receipt confirms a local save. |
| `kalamSchema.catchUp(...)` | `Future<KalamCatchUpResult>` | Use the same generated registry in a headless pass. |
| `Kalam.open({url, subject, syncTables: [...], ...})` | `Future<Kalam>` | Open local SQLite and keep selected SDK tables synced for this session. Omit syncTables on 0.9.0. |
| `db.client` | `Future<KalamClient>` | Default transport client for direct online calls. Owned by the session. |
| `db.enqueue(definition, request)` | `Future<KalamActionRecord>` | Persist a typed request. Pass the same registered definition instance. |
| `Kalam.catchUp({...})` | `Future<KalamCatchUpResult>` | Bounded headless replay from SQLite checkpoint, then disconnect |
| `Kalam.id()` | `String` | RFC 4122 v4 id |
| `table(spec)` | `KalamTableBinding<T>` | Bind generated `KalamTableSpec` |
| `subscribe(consumer)` | `Future<KalamSyncSubscription>` | Start widget/service-scoped live consumer |
| `pause()` / `resume()` | `Future<void>` | Lifecycle; resume from SQLite checkpoint |
| `dispose()` | `Future<void>` | Close sync, transport, database |

`open()` params: `url`, `subject` (required), `authProvider`, `namespace` (default `default`), `actionDefinitions`, `syncTables`, `keepaliveInterval`, `databaseFactory` (default `KalamFlutterDatabaseFactory` → `drift_flutter` SQLite).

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

## Durable retries and checkpoint initialization

An action ID identifies one request across the shared store. Re-enqueuing it with
the same account, action key, version, kind, payload JSON, ordering key, and target
row returns the existing action without repeating optimistic work. Reusing it for
a different request throws `StateError`. Keep the serialized payload stable on
retry. Updated builds ignore JSON object member order but compare serialized strings exactly. This is local deduplication,
not a promise of exactly-once remote execution.

`seedCheckpointIfAbsent` checks and inserts inside one transaction. Concurrent
seeds produce one winner; an existing checkpoint is never advanced by seeding.
`subscriptionId` names the checkpoint, while `tableId` supplies the quoted table
in `KalamTableSpec.liveSql`. Delete decoding rejects an event missing its key.
Generated specs also support `spec.bind(client)` for remote typed queries using
the same decoder and key metadata.

## Persist acknowledged subscription cursors

Use matching Dart and native bridge builds. The sync store persists the server-issued history identity with the numeric version. For a custom checkpoint store use `VersionId.encodeCheckpoint()` and `VersionId.parseCheckpoint(stored)`. Plain `toString()` encodes only the numeric version. Scope persisted progress to the account, authorized query and grant. On an expired or changed domain reconcile the authorized replica from a fresh snapshot before accepting a new checkpoint. Never transplant a cursor between grants.

## Foreground reconnect

Keep a single account session for the inbox and open thread. Give each consumer
a stable ID scoped to the account, query and grant. Use `KalamScope` for lifecycle
management or await `pause()` and `resume()` in the owning lifecycle handler.

On Android and iOS the standard `KalamLinkTransport` session listens to
`connectivity_plus` while foregrounded with active consumers or pending actions.
Flutter forwards the initial state and OS events through
`KalamClient.notifyNetworkChange`. Shared Rust Link replaces the stale socket
and HTTP pool, resolves auth and reopens the existing subscriptions from
acknowledged progress. Dart commits to SQLite before acknowledging a delivery.
Keep one client across a handoff. No app reconnect loop is needed.

Duplicate or reordered interface reports do not trigger another reconnect.
While the OS reports no interfaces, sync waits for a route. Pausing, removing
the last consumer with no pending actions, or disposing the session removes
the listener. Headless catch-up remains bounded and independent.

An interface report does not prove internet access. A detected socket drop gets
one immediate native retry, then backoff from 200 ms to two seconds. When packets
stop without a route event or socket close, heartbeat detection still applies.
`Kalam.open(keepaliveInterval: ...)` configures ping frequency. The watcher
does not shorten that interval or poll for network access.

A failed foreground resume can be retried. An empty final replay marker can
advance a filtered feed after earlier changes commit. An expired cursor still
requires explicit reconciliation of the authorized replica, including absent rows.

## Checkout additions beyond pub.dev 0.9.0

- Use `binding.watchLive()` or `watchLiveWithSyncState()` for standard SDK caches. Equal listeners share one remote consumer. Cancel on teardown. Keep manual subscriptions for app-owned Drift projections.
- `binding.filter(UsersColumns.id.gt(100))` creates an independent server result. Use `watch()` locally or `watchLive()` with sync. `watchPage(compare: ..., limit: 50)` sorts and slices locally. Base optimistic writes appear in the filtered view after delivery.
- `getById(String)`, `deleteById(String)`, `patch(before, after)`, `insertAll(rows)`, `upsert(row)` where server policies permit ON CONFLICT. Detach before `clearCache()`, then reattach. Pending writes survive. Pass action IDs for retryable intents. A patch has no version check. Batch enqueue is atomic locally only.
- `db.outbox.watchPending()`, `watchFailed()`, `retry(id)`, `discard(id, rollback: ...)`. Use `retryAllFailed(where: canSafelyRepeat)` only for repaired idempotent operations. Resolve only failures in this account. Keep stable original IDs and named step receipts. A failed nonempty ordering key blocks later work in that lane. Current optimistic rows need an explicit local rollback. Never replay a remote mutation blindly.
- Use one flushing owner per account. A headless pass uses `flushOutbox: false`. Seed absent cursors only for intact projections. Reset derived receipts separately from user-authored sends.
