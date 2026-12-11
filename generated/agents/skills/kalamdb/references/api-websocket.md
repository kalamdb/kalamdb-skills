# API And WebSocket

Use this file for REST routes, SQL API request/response shape, file uploads/downloads, topics HTTP API, and WebSocket protocol work.

## Sources

- `docs/api/api-reference.md`
- `docs/api/websocket-protocol.md`
- `backend/crates/kalamdb-api/`

## Route Map

Health:

- `GET /health`
- `GET /v1/api/healthcheck`
- `GET /v1/api/cluster/health`

SQL/files:

- `POST /v1/api/sql`
- `GET /v1/files/{namespace}/{table_name}/{subfolder}/{stored_name}`
- `POST /v1/api/table-exports`
- `GET /v1/api/table-exports/{job_id}`
- `GET /v1/table-exports/{export_id}`
- `POST /v1/api/table-imports`
- `GET /v1/api/table-imports/{job_id}`

WebSocket:

- `GET /v1/ws`

Auth:

- `POST /v1/api/auth/login`
- `POST /v1/api/auth/refresh`
- `POST /v1/api/auth/logout`
- `GET /v1/api/auth/me`
- `POST /v1/api/auth/setup`
- `GET /v1/api/auth/status`

Topics:

- `POST /v1/api/topics/consume`
- `POST /v1/api/topics/ack`

## SQL API

`POST /v1/api/sql` requires bearer auth and accepts JSON or multipart form data.

JSON body:

```json
{
  "sql": "SELECT * FROM default.users WHERE id = $1",
  "params": [123],
  "namespace_id": "default"
}
```

Multipart FILE uploads use SQL placeholders like `FILE("contract")` and multipart part names like `file:contract`.

Success response includes `status`, `results`, and `took`. Each result may contain `schema`, `rows`, `row_count`, `message`, and always `as_user`.

DML result shapes:

- `SELECT` and `INSERT ... ON CONFLICT ... DO UPDATE ... RETURNING` return `schema`, `rows`, and
  `row_count` in `results[]`.
- Plain `INSERT`, `UPDATE`, and `DELETE` without `RETURNING` return an affected-row count instead
  of data rows. Upsert without `RETURNING` follows the insert result shape.

Example upsert with returned rows:

```sql
INSERT INTO app.items (id, name)
VALUES (1, 'beta')
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name
RETURNING id, name;
```

Errors include stable `error.code` values such as `INVALID_SQL`, `TABLE_NOT_FOUND`, `PERMISSION_DENIED`, `NOT_LEADER`, `FILE_TOO_LARGE`, `MISSING_FILE`, and `INTERNAL_ERROR`.

## Table Transfer API

Admin UI table editor transfer endpoints require bearer auth and role `service`, `dba`, or `system`.

- `POST /v1/api/table-exports` starts a `table_export` job for one user/shared table scope. User tables require `user_id`; shared tables omit it.
- `GET /v1/api/table-exports/{job_id}` polls export status. Completed exports include `download_url`.
- `GET /v1/table-exports/{export_id}` downloads the completed ZIP.
- `POST /v1/api/table-imports` accepts multipart `namespace_id`, `table_name`, `table_type`, optional `user_id`, and `file` ZIP, then starts a `table_import` job.
- `GET /v1/api/table-imports/{job_id}` polls import status.

Table export flushes hot RocksDB rows first, then writes a ZIP with committed Parquet segments and KalamDB manifest metadata. Table import accepts only that table-export ZIP format, requires matching target table columns, and registers imported Parquet through the manifest service.

## Topic HTTP API

Topic endpoints require bearer auth and role `service`, `dba`, or `system`.

Consume accepts `topic_id`, optional `group_id`, `start`, `limit`, optional `partition_id`, and `timeout_seconds`. `start` can be `Latest`, `Earliest`, or `{ "Offset": 123 }`.

Ack accepts `topic_id`, `group_id`, `partition_id`, and `upto_offset`.

## WebSocket Protocol

Endpoint: `ws://<host>:2900/v1/ws`.

JSON text is the default (`serialization=json` or no parameter). `serialization=domain` selects the KDOM binary frame. `serialization=msgpack` is rejected. Gzip can wrap the encoded payload; `compress=false` disables it. Bootstrap authentication can be JSON text. Domain-mode clients may send raw or gzip-wrapped KDOM. JSON-mode binary client requests receive `UNSUPPORTED_DATA`.

The HTTP upgrade can happen before auth. The client must then send:

```json
{"type":"authenticate","method":"jwt","token":"<JWT_TOKEN>"}
```

Subscribe:

```json
{
  "type": "subscribe",
  "subscription": {
    "id": "orders_live",
    "sql": "SELECT id, status, _seq FROM app.orders WHERE status = 'open'",
    "options": {"batch_size": 500, "last_rows": 100, "from_seq_id": 12345}
  }
}
```

Client messages: `authenticate`, `subscribe`, `next_batch`, `unsubscribe`.

Server messages: `auth_success`, `auth_error`, `subscription_ack`, `initial_data_batch`, `change`, `error`.

Clients must handle text JSON and gzip-compressed binary JSON server frames. Clients must not send binary frames.

## SDK Connection Notes

The TypeScript and WASM clients surface connection failures through `onConnectionError()` and legacy `onError()`.

This includes failures before the WebSocket is created, not just protocol-level socket errors:

- invalid URL / malformed WS URL conversion
- auth-provider resolution failures
- login or refresh failures used during connection bootstrap
- WebSocket construction failures and refused connections

The shared client marks these as recoverable or fatal so SDK wrappers can preserve one connection error model across app clients, consumer clients, and `runConsumer()`.
## SHARED table ownership and resume domains

Clustered servers default to `shared_shards = 4`. Each SHARED table owns exactly one Raft group. CREATE persists `table_options.shared_shard_id` and a fresh `history_incarnation` in replicated table metadata. Increasing the configured count places new tables across the expanded set; existing owners do not change. Do not remove a shard that owns tables. Legacy metadata without an owner stays on shard 0. Moving existing data requires explicit export/import into a fresh history.

`_version = (raft_log_index << 16) | ordinal` is ordered only within its table's domain. Different tables on the same shard can interleave, so per-table versions can have gaps. Transactions spanning different owner groups are rejected.

A SHARED subscription acknowledgement includes `batch_control.version_domain` with `history_incarnation`, `table_id`, `scope_id` (the shared owner), and `partition_id` (currently null). Persist this complete envelope together with the last safely consumed version. Resume by supplying both `options.from` and `options.version_domain`. Missing envelopes, another table/group/history, and unsupported partitions are rejected as stale cursors. Take a fresh snapshot after `CURSOR_EXPIRED`; do not reuse the old domain.

The Rust transport preserves the acknowledgement domain for automatic reconnect. In TypeScript, use `versionDomain` with `from` when restoring a persisted checkpoint; it serializes as `version_domain`. Treat the domain as opaque and never infer it from the numeric version.
