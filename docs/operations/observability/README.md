# Dagychu observability (OpenTelemetry) — 3.6.0

Dagychu 3.6.0 exports **Metrics, Traces and Logs** over **OTLP** (HTTP/protobuf and gRPC) from every role — **api**, **ui_backend**, **scheduler** and **workers** — in **both Community and Enterprise**.

Dagychu is a producer only. It ships no Grafana, Prometheus or Datadog, and the main product Compose does **not** include an OpenTelemetry Collector. You bring the backend; this directory and the repo-root [`observability/`](../../../observability/README.md) pack show how.

## Principles

| Principle | Behavior |
|-----------|----------|
| Vendor-neutral | Standard OTLP; any Collector or OTLP-capable backend |
| Off by default | No export until an endpoint is configured **and** the Admin master switch is on; defaults behave like 3.5.0 |
| Zero persistent OTEL storage | Bounded in-RAM buffers only; no OTEL payloads in PostgreSQL, ClickHouse or on disk; overflow is dropped and counted |
| Durability | Provided by your Collector, not by Dagychu |
| No log duplication | `JOB_LOG_DIR` stays the only job log store; job stdio → OTLP logs is **off** unless the *job logs* category is enabled |
| Bounded cardinality | Forbidden id-like attributes, series and attribute-length caps; limits emit `dagychu.otel.cardinality.limited` |
| Rate-limited exporter errors | A failing Collector does not cause log storms |

## Configuration precedence: environment vs Admin UI

| Layer | Owns | Examples |
|-------|------|----------|
| **Environment** (infrastructure) | *Where* and *how* to send | `OTEL_EXPORTER_OTLP_ENDPOINT`, per-signal `..._METRICS_ENDPOINT` / `..._TRACES_ENDPOINT` / `..._LOGS_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, headers, TLS/mTLS, compression, timeout, `OTEL_METRIC_EXPORT_INTERVAL`, `OTEL_TRACES_SAMPLER_ARG` |
| **Admin → Observability / OTLP** (installation-wide, stored in the database) | *What* is emitted | Master switch, Metrics/Traces/Logs toggles, categories: job logs, audit, Agent detail, name attributes |

Rules:

1. **No endpoint in env → no export**, even if the Admin master switch is on.
2. **Admin master off → no export from any role**, even if an endpoint is set.
3. Settings are shared by all roles; new or scaled workers pick them up on start and on periodic refresh (`DAGYCHU_OTEL_CONFIG_REFRESH_SEC`, default 15 s).
4. If the settings store is unreachable, each process keeps its last known good config; if none was ever loaded and no endpoint is set, nothing is exported. Pipelines are never blocked.
5. Bootstrap without Admin: `DAGYCHU_OTEL_ENV_MASTER=1` enables export from env only until Admin settings load. Prefer the Admin switch.
6. Admin shows effective status per component, and changes are audited (who, what, when).

Category defaults: *audit* on; *job logs*, *Agent detail* and *name attributes* **off** (privacy). Name attributes (project / pipeline / job names) are only added to metrics when enabled.

Minimal enablement:

```bash
# .env (api, ui_backend, scheduler, worker all read it)
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_DEPLOYMENT_ENVIRONMENT=prod
DAGYCHU_DEPLOYMENT_ID=acme-prod-1   # optional → dagychu.deployment.id
```

Then recreate containers and turn on **Admin → Observability / OTLP → Master**.

## Buffer and cardinality limits

| Env | Default | Meaning |
|-----|---------|---------|
| `DAGYCHU_OTEL_MAX_SERIES` | 5000 | Max metric series per process |
| `DAGYCHU_OTEL_MAX_ATTR_LEN` | 128 | Max attribute value length |
| `DAGYCHU_OTEL_MAX_DISTINCT` | 256 | Max distinct values per attribute key |
| `DAGYCHU_OTEL_MAX_QUEUE_ITEMS` | 2048 | In-memory queue item cap |
| `DAGYCHU_OTEL_MAX_QUEUE_BYTES` | 8 MiB | In-memory queue soft byte budget |

Metrics never carry `task_id`, `job_run_id`, `execution_id`, `trace_id` or other unique ids. Use traces/logs for per-run drill-down.

## Resource identity

Each process sets `service.name`, `service.namespace` (`dagychu`), `service.version`, `service.instance.id`, `deployment.environment.name`, `dagychu.service.role`, `dagychu.deployment.id` (if set) and `dagychu.metric.contract` (currently `1.0`).

## Performance contract

Acceptance targets from load testing, not marketing SLAs. See [PERFORMANCE_CONTRACT.md](PERFORMANCE_CONTRACT.md).

## Guides

| Topic | Document |
|-------|----------|
| Collector example | [COLLECTOR.md](COLLECTOR.md) |
| Grafana dashboards | [GRAFANA.md](GRAFANA.md) |
| Logs and traces backends | [LOKI_TEMPO.md](LOKI_TEMPO.md) |
| Datadog | [DATADOG.md](DATADOG.md) |
| Metric names | [METRIC_CATALOG.md](METRIC_CATALOG.md) |
| Demo stack and dashboards (repo / pack) | [`observability/README.md`](../../../observability/README.md) |
| Upgrade / rollback | [UPGRADE_3.5_TO_3.6.md](../UPGRADE_3.5_TO_3.6.md) |
| Acceptance gates | [ACCEPTANCE_3.6.0.md](../ACCEPTANCE_3.6.0.md) |
