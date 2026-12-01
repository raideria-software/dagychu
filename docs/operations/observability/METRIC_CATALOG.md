# Metric catalog — contract v1.0

Source of truth: `METRIC_CATALOG` in `app/shared/otel/metrics.py`. Names are **stable and additive only**. The contract version is exported as the resource attribute `dagychu.metric.contract` and the meter version.

| Metric | Type | Unit | Description |
|--------|------|------|-------------|
| `dagychu.pipelines.active` | updowncounter | 1 | Active pipelines known to control plane |
| `dagychu.tasks.created` | counter | 1 | Tasks created |
| `dagychu.tasks.terminal` | counter | 1 | Tasks reaching terminal status |
| `dagychu.jobs.started` | counter | 1 | Job runs started |
| `dagychu.jobs.finished` | counter | 1 | Job runs finished |
| `dagychu.jobs.duration` | histogram | s | Job run duration |
| `dagychu.scheduler.dispatch` | counter | 1 | Scheduler dispatches |
| `dagychu.scheduler.latency` | histogram | s | Scheduler tick / dispatch latency |
| `dagychu.scheduler.freeze` | updowncounter | 1 | Pipelines currently frozen |
| `dagychu.scheduler.catchup` | counter | 1 | Catch-up runs triggered |
| `dagychu.scheduler.dependency_trigger` | counter | 1 | Dependency watcher triggers |
| `dagychu.maintenance.active` | updowncounter | 1 | Active maintenance windows |
| `dagychu.worker.jobs_inflight` | updowncounter | 1 | In-flight jobs on worker |
| `dagychu.worker.queue_ack` | counter | 1 | RabbitMQ message acks |
| `dagychu.docker.executor.runs` | counter | 1 | Docker executor job runs |
| `dagychu.api.requests` | counter | 1 | HTTP API requests |
| `dagychu.api.latency` | histogram | s | HTTP API latency |
| `dagychu.ext_api.requests` | counter | 1 | External API requests |
| `dagychu.auth.events` | counter | 1 | Authz events (login / token / oauth) |
| `dagychu.mcp.calls` | counter | 1 | MCP tool calls |
| `dagychu.agent.llm_calls` | counter | 1 | Agent LLM calls |
| `dagychu.notifications.sent` | counter | 1 | Notifications sent |
| `dagychu.disk_sync.runs` | counter | 1 | Pipeline disk sync runs |
| `dagychu.otel.export.dropped` | counter | 1 | OTEL signals dropped (buffer / cardinality) |
| `dagychu.otel.cardinality.limited` | counter | 1 | Cardinality limit hits |
| `dagychu.otel.exporter.errors` | counter | 1 | Exporter error events |

The running image also lists the catalog through `catalog_public()` (name, type, unit, description, contract).

## Attribute rules

- Forbidden on metrics: `task_id`, `job_run_id`, `execution_id`, `trace_id`, `span_id`, `run_id`, `message_id`, `request_id`, `session_id`, token/authorization values, and other opaque `*_id` keys.
- Project / pipeline / job **names** appear only when Admin category **name attributes** is on.
- Over-limit attributes are dropped or truncated predictably; the limit hit is counted.

## Prometheus naming

Prometheus-compatible exporters (Collector `prometheus` exporter, Prometheus OTLP receiver) translate names: dots become underscores, monotonic counters gain `_total`, and unit `s` becomes a `_seconds` suffix. Examples:

| OTLP | Prometheus |
|------|-----------|
| `dagychu.jobs.finished` | `dagychu_jobs_finished_total` |
| `dagychu.jobs.duration` | `dagychu_jobs_duration_seconds_bucket` / `_sum` / `_count` |
| `dagychu.scheduler.freeze` | `dagychu_scheduler_freeze` |
| `dagychu.otel.export.dropped` | `dagychu_otel_export_dropped_total` |

Resource attributes become labels when `resource_to_telemetry_conversion` is enabled (as in the provided Collector config): `service_name`, `service_instance_id`, `dagychu_service_role`, `deployment_environment_name`. Confirm exact names on your stack with `/api/v1/label/__name__/values` before adapting dashboards, since translation depends on exporter version.
