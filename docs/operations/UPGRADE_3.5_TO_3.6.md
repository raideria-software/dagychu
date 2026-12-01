# Upgrade and rollback: 3.5.0 → 3.6.0

3.6.0 is a drop-in upgrade from 3.5.0. OpenTelemetry and MCP OAuth are **off by default**, so after the upgrade the product behaves like 3.5.0 until you opt in.

| Area | Guarantee |
|------|-----------|
| Defaults | OTEL off, MCP OAuth off |
| Auth | Bearer tokens and UI sessions unchanged |
| Data | Additive schema changes only (OTEL settings, MCP OAuth and authorization-history tables) |
| Pipelines / jobs | No changes required |
| Compose | `./update.sh`; `.env` is not rewritten (new keys are optional) |
| Contracts | Metric, MCP and API contracts are additive |

## Before you upgrade

- [ ] Read `RELEASES.md` (3.6.0).
- [ ] Take a backup: Postgres (`postgres_data` or managed DB dump) and an **Admin → Snapshots** config snapshot. Note the current image tag (`VERSION` 3.5.0) and keep the 3.5.0 compose file.
- [ ] Decide whether you will enable OTEL now. If yes, prepare a Collector endpoint ([observability/README.md](observability/README.md)); no Collector is needed to upgrade.
- [ ] Enterprise only: decide on MCP OAuth mode A or B (see `agent-mcp.md`). Not required to upgrade.
- [ ] Host Docker Engine and Compose meet the existing 3.5.0 requirements; no new host dependencies.

## Upgrade

1. Replace `docker-compose.yml` (and pack files) with the 3.6.0 client pack; keep your `.env` and `dagychu-instance.yaml`.
2. Run `./update.sh` (never `./install.sh` on a live deployment).
3. Wait for healthchecks; confirm `/ready` on Core, and `/health` on Scheduler and ui_backend.
4. Confirm **Settings → Documentation → Releases** shows **3.6.0**.
5. Smoke test: UI loads, a task runs end to end, a scheduler plan fires, an existing Bearer token still works (including MCP, if used).
6. Confirm nothing is exported yet: Admin → Observability shows OTEL **off**; no new Collector traffic.

## Optional: enable OpenTelemetry

1. Add `OTEL_EXPORTER_OTLP_ENDPOINT` (plus protocol, headers, TLS as needed) to `.env`; recreate containers.
2. In **Admin → Observability / OTLP** enable the master switch and the signals you want. Keep categories *job logs*, *Agent detail* and *name attributes* off unless needed.
3. Verify effective status per component (api, ui_backend, scheduler, each worker) and data in your backend.
4. Compare throughput and latency with your 3.5.0 baseline ([PERFORMANCE_CONTRACT.md](observability/PERFORMANCE_CONTRACT.md)).

## Optional: enable MCP OAuth (Enterprise)

Follow the enablement checklist in `agent-mcp.md`. Bearer tokens remain valid throughout.

## Rollback to 3.5.0

Rollback is supported at any point; no data restore is needed.

1. **Optional but recommended:** disable the features first — Admin → Observability master off; remove `OTEL_*` and `MCP_OAUTH_*` from `.env`.
2. Pin `docker-compose.yml` and pack files to the 3.5.0 version.
3. Run `./update.sh` (or `docker compose up -d`) so all roles (api, ui_backend, scheduler, workers) run the **same** 3.5.0 tag.
4. Leave Postgres and RabbitMQ volumes untouched. The additive 3.6.0 tables and columns stay in place and are ignored by 3.5.0. Do **not** drop them.
5. Verify: `/ready`, UI login, a task run, a scheduler dispatch, Bearer API/MCP access.
6. After rollback, MCP OAuth clients stop working (Bearer still works); OTEL export stops. Stop or ignore the Collector.
7. A restore from the pre-upgrade backup is needed only if you hit an issue unrelated to this release's additive schema.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| No telemetry after enabling | Endpoint set in env for **all** roles? Admin master on? Collector reachable from the container network? |
| Admin master on but nothing exported | No endpoint in env → export stays off by design |
| Some roles not exporting | Env missing on that service (e.g. worker), or the role has not refreshed settings yet (default 15 s) |
| `dagychu.otel.export.dropped` rising | Collector slow or down, or buffers saturated; product is unaffected |
| MCP OAuth clients get 401 | Issuer/resource URL mismatch behind the proxy, wrong audience (Mode B), or not Enterprise |
