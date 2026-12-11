# Server Configuration

Use this file when editing `server.toml`, `backend/server.toml`, `backend/server.example.toml`, config structs, env overrides, or deployment runbooks.

## Source Of Truth

- Schema and defaults: `backend/crates/kalamdb-configs/src/config/types.rs`
- Example template: `backend/server.example.toml`
- Backend dev config: `backend/server.toml`
- Root/local config: `server.toml`

Runtime config only belongs in TOML. Namespace and storage entity metadata belongs in system tables.

## Top-Level Keys

| Key | Purpose |
| --- | --- |
| `transaction_timeout_secs` | Maximum lifetime for an open transaction before abort. |
| `max_transaction_buffer_bytes` | Maximum in-memory transaction overlay size before rejecting new writes. |

## `[server]`

| Key | Purpose |
| --- | --- |
| `host` | HTTP bind address. Use `127.0.0.1` for local-only, `0.0.0.0` for container/listen-all. |
| `port` | HTTP port, default `2900`. |
| `public_origin` | Browser-visible origin for Admin UI API and WebSocket traffic. When set to an `http://` or `https://` origin, `kalam up` and `kalam status` print it for the server and Admin UI URLs. Empty means `http://localhost:{port}`. `host = "0.0.0.0"` only changes the bind address. |
| `workers` | Actix workers; `0` means auto. Each worker costs idle memory. |
| `enable_http2` | Enable cleartext HTTP/2 negotiation. |
| `ui_path` | Optional static Admin UI build path. |

## `[postgres_wire]`

Native PostgreSQL wire listener. This is not the `pg_kalam` FDW. `kalam up` enables it and prints `postgres://localhost:<port>` separately from the HTTP origin.

| Key | Purpose |
| --- | --- |
| `enabled` | Turn the listener on. CLI-managed `kalam up` / `kalam dev` enable it. |
| `host` | Bind address. Use `127.0.0.1` for local development. |
| `port` | Wire port. Default `5432`. Independent of `[server].port` (HTTP default `2900`). |

Connect with `psql -h 127.0.0.1 -p 5432 -U root -d kalam`. Restart the server after changing this table. Limits and client notes: [postgres.md](postgres.md).

## `[storage]`

| Key | Purpose |
| --- | --- |
| `data_path` | Base path for RocksDB, Parquet storage, streams, snapshots, exports, and temp data. |
| `shared_tables_template` | Local storage path template for shared tables. Placeholders: `{namespace}`, `{tableName}`. |
| `user_tables_template` | Local storage path template for user tables. Placeholders: `{namespace}`, `{tableName}`, `{userId}`. |

`[storage.remote_timeouts]`: `request_timeout_secs`, `connect_timeout_secs`.

`[storage.rocksdb]`: `memory_mode` (`compact` default: 2MB cache / 128KB hot memtables; `auto`: modest RAM scaling, clamped; `balanced`: cache RAM/32, memtable RAM/256; `server`: cache RAM/8, hot memtable ≥ 64MB; `performance`: cache RAM/3, hot memtable ≥ 128MB), `block_cache_size`, `max_background_jobs`, `max_open_files`, `sync_writes`, `disable_wal`, `compact_on_startup`.

`[storage.rocksdb.cf_profiles.<profile>]`: `write_buffer_size`, `max_write_buffers` for `system_meta`, `system_index`, `hot_data`, `hot_index`, and `raft`.

## Query, Flush, And Streams

`[datafusion]`: `memory_limit`, `query_parallelism`, `max_partitions`, `batch_size`.

`[flush]`: `flush_batch_size`, `check_interval_seconds`, `retain_latest_hot`.

`[flush.compaction]`: `enabled`, `min_eligible_segments`, `max_segments_per_run`, `user_max_segment_rows`, `shared_max_segment_rows`.

`[stream]`: `eviction_interval_seconds`.

`[manifest_cache]`: `eviction_interval_seconds`, `max_entries`, `eviction_ttl_days`.

`[topics]`: `visibility_timeout_secs`, `default_retention_seconds`, `default_retention_max_bytes`, `retention_check_interval_seconds`, `retention_batch_size`.

## Limits And Execution

`[limits]`: `max_query_limit`, `default_query_limit`.

`[execution]`: `sql_plan_cache_max_entries`, `sql_plan_cache_ttl_seconds`.

`[files]`: `max_size_bytes`, `max_files_per_request`, `max_files_per_folder`, `staging_path`, `allowed_mime_types`.

## Logging And Tracing

`[logging]`: `level`, `logs_path`, `log_to_console`, `format`, `slow_query_threshold_ms`.

`[logging.targets]`: optional per-target log levels such as `datafusion = "info"`, `arrow = "warn"`, `parquet = "warn"`.

`[logging.otlp]`: `enabled`, `endpoint`, `protocol`, `service_name`, `timeout_ms`.

## Performance And Rate Limiting

`[performance]`: `keepalive_timeout`, `max_connections`, `backlog`, `tokio_worker_threads`, `worker_max_blocking_threads`, `client_request_timeout`, `client_disconnect_timeout`.

`[rate_limit]`: `max_queries_per_sec`, `max_messages_per_sec`, `max_subscriptions_per_user`, `max_auth_requests_per_ip_per_sec`, `max_connections_per_ip`, `max_requests_per_ip_per_sec`, `request_body_limit_bytes`, `ban_duration_seconds`, `enable_connection_protection`, `cache_max_entries`, `cache_ttl_seconds`.

## Security, CORS, WebSocket

`[security]`: `max_ws_message_size`, `strict_ws_origin_check`, `trusted_proxy_ranges`. Request body size is `rate_limit.request_body_limit_bytes`.

`[security.cors]`: `allowed_origins`, `allowed_methods`, `allowed_headers`, `expose_headers`, `allow_credentials`, `max_age`.

`[websocket]`: `client_timeout_secs`, `auth_timeout_secs`, `heartbeat_interval_secs`.

Important CORS rule: do not combine wildcard origins with credentialed browser auth in production. Bind-to-all-interface deployments need explicit browser allowlists.

## Auth, OIDC, Users

Canonical auth config lives under `[auth]`. Older local files may still deserialize the legacy authentication table, but new examples and docs should use `[auth]`.

`[auth]` keys: `root_password`, `jwt_expiry_hours`, `cookie_secure`, `jwt_secret`, `allow_remote_setup`, `jwt_trusted_issuers`, `pg_auth_token`.

`jwt_secret = "auto"` is the default. Empty values and shipped placeholders do the same thing: the server writes `{data_path}/secrets/jwt.key` on first start and reuses it. `KALAMDB_JWT_SECRET` and any other explicit value win, and an explicit value must be at least 32 characters. The process does not print the signing secret. Cluster nodes do not generate a key; set the same explicit secret on every node. Explicit weak secrets are rejected on localhost too. Root password setup is unchanged.

`[auth.local]`: `enabled`, `bcrypt_cost`, `min_password_length`, `max_password_length`, `enforce_password_complexity`. When `enabled = false`, password login and password setup are rejected server-side.

`[auth.oidc]`: `enabled`, `display_name`, `issuer`, `client_id`, optional `client_secret`, `scopes`, `auto_provision`, `default_role`, `broker_device_flow_enabled`, optional `device_authorization_endpoint`. KalamDB supports one configured OIDC provider per server. Use the IdP redirect URIs `/ui/oauth/callback` for Admin UI browser login and `http://127.0.0.1:8787/callback` for CLI browser login.

Local Dex development config should keep `[auth.local].enabled = true`, set `[auth.oidc]` to issuer `http://127.0.0.1:5556`, public client `client`, scopes `openid`, `email`, `profile`, and `auto_provision = true`.

Clients discover local/OIDC login capability with `GET /v1/api/auth/login-options`; avoid documenting provider-specific client endpoints.

If older local config files contain keys not present in `types.rs`, the loader ignores them. Do not document those keys as supported.

## Shutdown, Jobs, Cluster, TLS

`[shutdown.flush]`: `timeout`.

`[jobs]`: `max_concurrent`, `wal_cleanup_interval_seconds`, `history_cleanup_interval_seconds` (set to `0` to disable job-history cleanup), `history_retention_days`, `max_runtime_seconds` (default `1800`; set to `0` to disable).

`[rpc_tls]`: `enabled`, `ca_cert`, `server_cert`, `server_key`, `require_client_cert`. Values may be file paths or inline PEM strings.

`[cluster]`: `cluster_id`, `node_id`, `rpc_addr`, `api_addr`, `user_shards`, `shared_shards`, `heartbeat_interval_ms`, `election_timeout_ms`, `snapshot_policy`, `max_snapshots_to_keep`, `replication_timeout_ms`, `reconnect_interval_ms`, `peer_wait_max_retries`, `peer_wait_initial_delay_ms`, `peer_wait_max_delay_ms`.

`[[cluster.peers]]`: `node_id`, `rpc_addr`, `api_addr`, `rpc_server_name`.

Prefer top-level `[rpc_tls]` over older nested cluster TLS examples.
## SHARED table ownership and resume domains

Clustered servers default to `shared_shards = 4`. Each SHARED table owns exactly one Raft group. CREATE persists `table_options.shared_shard_id` and a fresh `history_incarnation` in replicated table metadata. Increasing the configured count places new tables across the expanded set; existing owners do not change. Do not remove a shard that owns tables. Legacy metadata without an owner stays on shard 0. Moving existing data requires explicit export/import into a fresh history.

`_version = (raft_log_index << 16) | ordinal` is ordered only within its table's domain. Different tables on the same shard can interleave, so per-table versions can have gaps. Transactions spanning different owner groups are rejected.

A SHARED subscription acknowledgement includes `batch_control.version_domain` with `history_incarnation`, `table_id`, `scope_id` (the shared owner), and `partition_id` (currently null). Persist this complete envelope together with the last safely consumed version. Resume by supplying both `options.from` and `options.version_domain`. Missing envelopes, another table/group/history, and unsupported partitions are rejected as stale cursors. Take a fresh snapshot after `CURSOR_EXPIRED`; do not reuse the old domain.

The Rust transport preserves the acknowledgement domain for automatic reconnect. In TypeScript, use `versionDomain` with `from` when restoring a persisted checkpoint; it serializes as `version_domain`. Treat the domain as opaque and never infer it from the numeric version.
