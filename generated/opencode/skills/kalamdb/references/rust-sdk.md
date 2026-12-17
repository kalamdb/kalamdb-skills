# Rust SDK

For current SQL results, see [WebSocket sync and SDK checkpoints](api-websocket.md#current-sql-results-over-websocket). Use a matching SDK and server build with `sync` support.

`kalam-client` — async Rust apps, services, workers. Type: `KalamLinkClient`.

**API tables:** [rust-sdk-api.md](rust-sdk-api.md) (open only when calling methods).

Sources: `link/sdks/rust/`, `link/link-common/src/client/`.

## Install

```toml
kalam-client = "0.9.1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Workspace version: `0.9.1`. Path dep: `link/sdks/rust`. The crates.io publish can lag the GitHub release. If `0.9.1` is not on crates.io yet, use the matching checkout or PGWire (`tokio-postgres`) instead of an older crate. See [postgres.md](postgres.md).

## Features

| Feature | Use |
|---------|-----|
| `native-sdk` (default) | SQL, auth, live |
| `consumer` | `TopicConsumer` |
| `file-uploads` | Multipart FILE columns |
| `healthcheck` / `setup` / `cluster` | Server helpers |

## Quick Start

```rust
let client = KalamLinkClient::builder()
    .base_url("http://localhost:2900")
    .auth(AuthProvider::basic_auth("alice".into(), "secret".into()))
    .build()?;
client.connect().await?;
let resp = client.execute_query("SELECT 1", None, None, None).await?;
```

Prefer `live()` / `live_with_config()` for UI row state; `live_events()` for raw frames.

No Rust ORM. Do not add Diesel or SeaORM — issue SQL through this client. Typed layers: [orms.md](orms.md).

## Agent Rules

- `execute_query()`, not `query()`.
- `LiveRowsSubscription::next().await`, not callbacks.
- Consumer: `poll()` + `commit_sync()`/`commit_async()`, not `consume_batch`/`ack`.
- USER tables isolate per caller — no app-side tenancy filters.

Example: [examples/rust-sdk.md](../examples/rust-sdk.md).

Tests: `cd link/sdks/rust && NO_SERVER=true ./test.sh`
