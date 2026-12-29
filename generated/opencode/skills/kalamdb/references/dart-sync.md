# Dart Sync (`kalam_sync`)

For current SQL results, see [WebSocket sync and SDK checkpoints](api-websocket.md#current-sql-results-over-websocket). Use a matching SDK and server build with `sync` support.

Local-first Flutter runtime on `kalam_link`. Type: `Kalam`. Uses **Drift + SQLite** as the on-device cache. This is the Dart typed/ORM path — not `kalam_link` alone.

**API tables:** [dart-sync-api.md](dart-sync-api.md) (open only when calling methods).
Live client (no cache): [dart-sdk.md](dart-sdk.md).
ORM map: [orms.md](orms.md).

Sources: `link/sdks/dart/sync/`, `link/sdks/dart/generator/`.

## Install

```yaml
kalam_sync: ^0.9.1
```

For the generated queue API use the matching CLI and Sync SDK. Check the resolved version and generated output. Older 0.9.0 projects use explicit subscriptions and action definitions.

Import: `package:kalam_sync/kalam_sync.dart`.

For [Saved Messages](../examples/dart-sync.md), run `kalam init --yes --name chat --languages dart,typescript` in an empty directory, then `kalam dev`. This includes the Flutter screen, local mutation and both TypeScript handlers. Preserve editable files on regeneration.

`kalam_sync` already depends on `kalam_link`. Do not add `sqflite`, Hive, or a second Drift `@DriftDatabase` for the same Kalam rows.

## Flutter integration checklist

1. Check `kalam --version`, `kalam doctor --json`, pubspec.lock and generated models. Prefer project KALAM.md. Never request passwords or open .env. A placeholder Dart file requires upgrading the CLI.
2. Use `flutter pub add kalam_sync` in existing apps. Preserve app-owned database migrations, auth, state management and platform targets. Pair local sync and link builds. The Dart-only simple-live starter generates Users in its project namespace. Explicitly qualified tables can include a namespace prefix in their Dart names.
3. On Android emulators use 10.0.2.2 for the host. Use a trusted reachable endpoint on physical devices. Never ship the local account. Refresh JWTs separately from push tokens, scope the session to the stable app user, and dispose it before switching.
4. Use explicit subscriptions on 0.9.0. Verify availability before suggesting listener-managed queries or retry controls. Keep HTTP in executors and durable projection writes on the same Drift connection.
5. Check failed and pending counts, disconnect and restart, verify convergence and no cross-account rows. Do not claim background completion from a snapshot marker. Job observation by ID is future work.

## When To Use

| Use `kalam_sync` | Use `kalam_link` instead |
|------------------|--------------------------|
| Offline-capable Flutter lists (todos, notes, settings) | One-shot HTTP SQL or a live stream with no cache |
| Local-first chat that must keep working without a socket | Debug/protocol demos, CLI-style Dart scripts |
| Headless isolate catch-up into the same SQLite file | No on-device database at all |
| Queued DML / custom actions that survive process restart | Server-authoritative STREAM UI with no local writes |

Shared conversations still need `CREATE POLICY` on the server. Sync does not implement RLS locally.

## Boot

```dart
final kalam = await kalamSchema.open(
  namespace: 'chat',
  syncTables: [KalamTables.messages],
  url: url,
  subject: userId, // required — cache identity
  authProvider: () async => Auth.jwt(await tokens.freshAccessToken()),
);
runApp(KalamScope(kalam: kalam, child: app));
```

`kalamSchema.open` registers generated routines, calls `KalamClient.init()` and opens SQLite immediately. With the updated SDK, pass `syncTables: [KalamTables.messages]` to keep selected tables synced without a manual subscription. Read SQLite with `messages.watch()` or `watchWithSyncState()`. Use one session per account, keep it under KalamScope and await disposal. Without syncTables the socket is lazy until subscribe/enqueue. Use `watchLive()` for a screen-scoped query instead. Do not subscribe twice or mix custom storage with a managed table.

Use `KalamFunctions(await db.client)` for direct online results. For generated local commands, implement `applyLocal` once under `lib/kalam_local/<namespace>/<routine>.dart` and call `db.local.chat.sendMessage(request)`. Return one synchronous `local.messages.insert(row)` or `local.messages.delete(id)`. Keep the builder pure. The application saves the pending row and queues one API call atomically. Preserve existing handler files and check `flutter analyze`. For a command without a local handler use `db.queue`. The local Dart function runs now. SQL executes on KalamDB after reconnect. Never also insert through the table. Include a stable ID in the payload for server deduplication. Use `kalamSchema.catchUp` for background replay and one flushing owner per account. Reserve `kalam_sync_generator` for custom Dart work such as HTTP workflows. See [the example](../examples/dart-sync.md).

## Drift / SQLite (how the cache works)

`Kalam.open()` uses `KalamFlutterDatabaseFactory` unless you pass `databaseFactory`. That factory calls `drift_flutter.driftDatabase(name: identity.databaseName, native: DriftNativeOptions(shareAcrossIsolates: true))`.

- **One SQLite file per account:** `KalamAccountIdentity(serverUrl, namespace, subject)`. Name is `kalam_sync_<fnv1a64(url|ns|subject)>`. Switching users must `dispose()` and `open()` with the new `subject` — never reuse another user's file.
- **Drift owns sync internals**, not your app schema. `@DriftDatabase` `KalamSyncDatabase` tables: `kalam_cached_rows`, `kalam_actions`, `kalam_action_steps`, `kalam_checkpoints`, `kalam_row_states` (schemaVersion 3).
- **App tables** come from `kalam schema gen --languages dart` → `KalamTables.*` + row codecs. Bind with `kalam.table(KalamTables.todos)`. Do not hand-write Drift `@DataClassName` models that duplicate `schema.sql`.
- `insert`/`update`/`delete` apply the local row and enqueue DML in **one Drift transaction**. Applied server row + sequence checkpoint are another transaction. ACK happens only after that commit (`kalam_link.liveEventsWithAck`).
- `watch()` / `watchWithSyncState()` read SQLite. They keep working offline.
- `KalamScope` pauses/resumes with the Flutter lifecycle. `pause()` / `resume()` cancel and reopen live SQL from the SQLite-committed checkpoint.
- Tests: `import 'package:kalam_sync/drift.dart';` then implement `KalamDatabaseFactory` returning `KalamSyncDatabase(NativeDatabase.memory())` (or `NativeDatabase(File(...))`). Pass it to `Kalam.open(databaseFactory: ...)`.

USER vs SHARED: the **server** still enforces isolation and RLS. The Drift cache only stores rows the live query already returned. For shared conversations, subscribe SQL plus `CREATE POLICY` on the server — do not filter `user_id` in Dart for USER tables.

```dart
messages.consumer(
  sql: r'SELECT * FROM app.messages WHERE conversation_id = $1',
  params: [conversationId],
);
```

Headless isolate (same SQLite identity as the UI, then disconnect). Bind the table first, or pass the same `table.consumer(...)` you would subscribe with:

```dart
final todos = kalam.table(KalamTables.todos);
await Kalam.catchUp(
  url: serverUrl,
  subject: userId,
  namespace: 'app',
  authProvider: () async => Auth.jwt(await tokens.freshAccessToken()),
  consumers: [todos.consumer()],
  rowLimit: 100,
);
```

## Design

- Bidirectional: `insert`/`update`/`delete` + generic DML outbox.
- `replicaOnly`: generated actions + `optimisticInsert`. Direct DML throws. STREAM tables generate as `replicaOnly`; USER/SHARED generate as `bidirectional`. Override with `spec.copyWith(mode: ...)`.
- Cancel `KalamSyncSubscription`. `KalamScope.read` in `initState`.
- Custom actions: `kalam_sync_generator` / `build_runner`, not extra CRUD classes. Drift still owns row types.

## Agent Rules

- Always pass `subject`.
- Live consumer SQL: `SELECT ... FROM ... WHERE ...` only.
- Named `context.step` results persist; remote endpoints must honor the idempotency key.
- Prefer `kalam_sync` for new Flutter apps. Use `kalam_link` only when you do not want a local cache.

Example: [examples/dart-sync.md](../examples/dart-sync.md).
Repo example: `link/sdks/dart/sync/example`.


## Verified mobile sessions and bounded reads

These APIs require matching local versions of Link, its generated native libraries and Sync. Check the installed packages before using them.

- Supply `verifySocket` to `KalamClient.connect` or `KalamLinkTransport.deferred` with a dynamic credential provider. The callback runs after authentication and before each restore, including automatic reconnect. Compare the server principal and role with the expected account. A null generation means the server provided no partition proof. Require separate server verification or fail closed. Never infer ownership from a cached subject.
- `onSocketRejected(status, retryAllowed)` can return true to request one new provider credential after a 401. A 403 stops the handshake. Keep provider reads scoped to the active login and avoid logging credentials.
- Under exclusive writer ownership, use `KalamSyncStore.bindVerifiedPartition` before attaching runners when a stable account key can be reassigned. A verified generation change isolates prior actions and resets old projection metadata. Rebuild application projections in the same transaction.
- Use `KalamSchema.withBatch` for a bounded worker. `batch.syncOnce(consumers: independent, timeout: remaining)` pipelines up to eight reads by default (1–16), projects in declaration order, then closes the routes. Await each wave before requesting dependent data. Check `hasMore` and `timedOut` before publishing derived state. Use `pull` for serial reads with a strict row limit.
- For atomic result replacements, `syncOnce` uses `rowLimit` as page size and stages intermediate pages in SQLite. Only a completed receipt can publish a replacement. Event replay retains its row limit and completion barrier. These operations use existing per-feed frames over a shared socket.
