# Dart SDK API

Method tables for `kalam_link` / `KalamClient`. Overview: [dart-sdk.md](dart-sdk.md).

## Static

| Method | Returns | Description |
|--------|---------|-------------|
| `KalamClient.init()` | `Future<void>` | Rust runtime (idempotent) |
| `KalamClient.connect({...})` | `Future<KalamClient>` | Create client |
| `resolveAuthWithRetry(provider, {...})` | `Future<Auth>` | Auth retry helper |

## `connect()` Params

| Param | Default | Notes |
|-------|---------|-------|
| `url` | required | Base URL |
| `authProvider` | `Auth.none()` | No separate `auth:` param |
| `wsLazyConnect` | `true` | WS on first live call |
| `timeout` | `30s` | HTTP timeout |
| `maxRetries` | `3` | Idempotent queries |
| `connectionHandlers` | null | Lifecycle hooks |
| `keepaliveInterval` | server | `Duration.zero` disables |
| `logLevel` / `logListener` | — | Diagnostics |
| `authProviderMaxAttempts` | `3` | Provider retries |
| `authProviderInitialBackoff` | `250ms` | |
| `authProviderMaxBackoff` | `2s` | |

## `Auth`

| Factory | Use |
|---------|-----|
| `Auth.basic(user, password)` | Auto JWT exchange |
| `Auth.jwt(token)` | Bearer |
| `Auth.none()` | Local bypass |

| Instance | Description |
|----------|-------------|
| `login(user, password)` | Login + switch to JWT |
| `exchangeOidcToken(idToken)` | OIDC ID token → KalamDB JWT |
| `refreshToken(refreshToken)` | Refresh access token |
| `refreshAuth({...})` | Re-run `authProvider` |

## Queries

| Method | Description |
|--------|-------------|
| `query(sql, {params, namespace})` | HTTP SQL `$1..$n` |
| `queryWithFiles(sql, {files, params, namespace})` | `FILE("ph")` + `KalamFileUpload` |
| `downloadFile(fileRef, {namespace, table, targetUserId})` | File bytes |

`QueryResponse`: `success`, `results`, `rows`, `columns`, `tookMs`, `error`. Cells: `KalamCellValue` (`asString()`, `asInt()`, `asFile()`, …).

`TOKEN_EXPIRED` → one `refreshAuth()` retry.

Typed procedures are **not** `KalamClient` methods. `kalam schema gen --languages dart` emits `KalamFunctions(client).ns.method(Request...)` which runs `query('CALL ...')`.

## Live (all return `Stream`)

| Method | Returns | Description |
|--------|---------|-------------|
| `liveEvents(sql, {...})` | `Stream<ChangeEvent>` | Raw events |
| `live<T>(sql, {...})` | `Stream<List<T>>` | Materialized rows |
| `liveTable<T>(name, {...})` | `Stream<List<T>>` | `SELECT * FROM name` |

Options: `batchSize`, `lastRows`, `from`/`SeqId`, `subscriptionId`, `limit`, `keyColumns`, `mapRow`, `onCheckpoint`, `onError` (events only).

Cancel via `StreamSubscription.cancel()` — no `.stop()`.

`live()` has **no** `params` arg; bind in SQL `WHERE` or use `query()` for parameterized reads.

## Connection

| Method | Description |
|--------|-------------|
| `isConnected` | `Future<bool>` |
| `notifyNetworkChange(interfaces)` | Forward active interface names to shared Rust Link. An empty list means offline and null means observation stopped. Returns whether Link published a transition. |
| `disconnectWebSocket()` | Close WS |
| `reconnectWebSocket()` | Open or join the shared connection and wait for subscription recovery |
| `getSubscriptions()` | Active subs |
| `dispose()` | Release client |

`ConnectionHandlers`: `onConnect`, `onDisconnect`, `onError`, `onReceive`, `onSend`.

Link calls the auth provider on WebSocket retry and resumes active subscriptions from the last consumed version, or the last acknowledged version when using explicit acknowledgements. An expired cursor triggers a fresh snapshot.

## Generated typed remote queries

After `kalam schema gen --languages dart`, reuse the generated table codecs and
primary key directly:

```dart
final inventory = KalamTables.inventory.bind(client);
final query = inventory.query()
    .filter(InventoryColumns.sku.eq('sku-1'))
    .limit(20);
final rows = await query.get();
final updates = query.live();
```

`InventoryColumns.sku` is `KalamColumn<String>`, so passing a number fails Dart
analysis. Existing `.where((c) => c.col('sku').eq(value))` remains available for
dynamic queries. `eq(null)` and `neq(null)` produce `IS NULL` and `IS NOT NULL`
when the column type permits null. Values use bound parameters.

`orderBy` on a remote live query sorts the matching rows locally before applying
`limit`. The limit controls the displayed rows, not retained memory. Use a narrow
filter for large datasets. Scalar string ordering is local and does not promise
server collation equivalence. Use `kalam_sync` for durable local projections and
offline actions; `bind(client)` uses remote transport and does not add persistence.

Generated Dart sync specs require one declared primary key. Keyless tables and
tables with a composite primary key still get row codecs, but no sync spec.
The server accepts composite keys on USER and SHARED tables. Array codecs preserve null
arrays and encode/decode each supported scalar, enum, composite, and timestamp
element; null array elements are not represented by the current contract.
