# Dart SDK

`kalam_link` — Flutter/Dart **live SQL only** (no on-device cache). Type: `KalamClient`.

For new Flutter apps prefer **`kalam_sync`** (Drift + SQLite cache): [dart-sync.md](dart-sync.md). ORM map: [orms.md](orms.md).

**API tables:** [dart-sdk-api.md](dart-sdk-api.md) (open only when calling methods).

Sources: `link/sdks/dart/link/lib/src/kalam_client.dart`, `link/kalam-link-dart/`.

## Install

```yaml
kalam_link: ^0.6.0-rc.0
```

Import: `package:kalam_link/kalam_link.dart`.

`kalam_sync` already depends on this package. Add `kalam_link` directly only when you do not want a local Drift database.

## Boot (Flutter)

```dart
await KalamClient.init();  // OK before runApp()
runApp(...);
// connect() after first frame — not before runApp()
```

Do not add server bootstrap/health-check helpers in Dart. Use CLI/`kalam init` and the server docs.

## Design

- Rust bridge via `flutter_rust_bridge`; shared behavior with `kalam-client`.
- UI: `live()` / `liveTable()`. Debug/raw: `liveEvents()`.
- Live SQL: `SELECT ... FROM ... WHERE ...` only.
- `kalam schema gen --languages dart` writes `KalamTableSpec` row codecs for `kalam_sync` from `schema.sql`. Custom action queues stay with `kalam_sync_generator` / `build_runner`.
- Local-first Flutter: [dart-sync.md](dart-sync.md) (`Kalam.open`, `KalamScope`, table bindings).
- Do not edit `lib/src/generated` or CLI `lib/generated/kalam.dart` (`kalam schema gen` output).

## Agent Rules

- Credentials via `authProvider` only; `Auth.none()` not `Auth.none`.
- `live()` returns `Stream` — cancel subscription, no `.stop()`.
- Check `result.success` before `result.rows`.

Example: [examples/dart-sdk.md](../examples/dart-sdk.md).

Repo examples: prefer `kalam init --languages dart --template simple-live`. Protocol demos: `dart run example/simple-events/main.dart`, `example/chat-app/main.dart`. Flutter local-first: `link/sdks/dart/sync/example`.

## Durable event consumption

Use `liveEventsWithAck(sql, from:, versionDomain:, snapshotCursor:, params:)` for a transaction-backed consumer. Use either `from` plus its exact `versionDomain`, or `snapshotCursor` plus its domain. A numeric version by itself is not a safe persisted checkpoint.

For each `LiveEventDelivery`, apply its rows and checkpoint metadata in one local transaction, then `await delivery.acknowledge()`. Initial/replay page markers need acknowledgement even when empty. Do not ACK only the last visible row: a filtered page may carry a newer scan watermark. The SDK routes row ACKs and page ACKs separately.

`AckEvent` and `InitialDataBatch` expose `versionDomain`, `snapshotCursor`, `lastSeqId`, and `snapshotFence`. Persist page tokens on `InitialDataBatch`, never the preceding registration ACK. Treat tokens as opaque; preserve integer versions exactly. Prefer `kalam_sync` when you need migration, cache replacement, leases, or background recovery already implemented.
