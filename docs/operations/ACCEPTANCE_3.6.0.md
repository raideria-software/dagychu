# Acceptance gates — Dagychu 3.6.0

Checklist for release validation (Community + Enterprise). Performance numbers are **acceptance targets**, not marketing SLAs.

## Compatibility

- [ ] Fresh 3.6.0 install with OTEL off and MCP OAuth off behaves like 3.5.0
- [ ] `./update.sh` from 3.5.0 succeeds; additive schema only
- [ ] Rollback path to 3.5.0 documented and exercised on a non-prod clone
- [ ] Bearer API tokens and UI sessions unchanged

## OpenTelemetry (both editions)

- [ ] Default: no OTLP export without endpoint + Admin master (or `DAGYCHU_OTEL_ENV_MASTER`)
- [ ] Metrics, Traces, Logs export when configured (HTTP and/or gRPC)
- [ ] Admin → Observability master off stops export on api, ui_backend, scheduler, workers
- [ ] New worker replica picks up settings / heartbeat appears in Admin status
- [ ] No OTEL payloads in Postgres / ClickHouse / Dagychu disk buffers
- [ ] Drop-on-overflow; exporter errors rate-limited (no log storms)
- [ ] Cardinality: `task_id` / run ids never appear as metric attributes; limits behave predictably
- [ ] TRACEPARENT available to jobs; job stdio → OTLP logs remains default off
- [ ] Demo observability compose runs separately; not required in main product compose

### Performance contract (load test)

- [ ] OTEL off: throughput delta ≤ 1% vs 3.5.0 baseline
- [ ] Metrics only: ≤ 3%
- [ ] Standard OTEL: ≤ 5%
- [ ] API p99 / scheduler latency ≤ 5% increase
- [ ] Extra RAM goal ≤ 50 MB / process
- [ ] 0 jobs lost due to OTEL; 0 unbounded RAM growth from OTEL

## MCP OAuth (Enterprise)

- [ ] Disabled by default; Community has no MCP OAuth surface
- [ ] Mode A (builtin AS): metadata, Auth Code + PKCE S256, single-use codes, refresh rotation + reuse detection
- [ ] Mode B (external_jwt): JWT validation against customer JWKS with audience/resource
- [ ] Bearer API tokens still work for MCP
- [ ] Scopes checked per MCP tool; tokens isolated from elevating general REST beyond user RBAC
- [ ] Cursor + MCP Inspector verified for Mode A
- [ ] Token/session cleanup job removes expired rows
- [ ] Auth history retention + pagination; no history row per `tools/call`
- [ ] API Security: history visible; revoke one/all (own + admin)

## Docs / pack

- [ ] RELEASES shows 3.6.0; EDITION_COMPARISON lists OTEL both / MCP OAuth Enterprise
- [ ] OPERATIONS no longer marks OTEL as “Planned”
- [ ] `agent-mcp.md` documents OAuth modes
- [ ] Observability pack README + PERFORMANCE_CONTRACT present
