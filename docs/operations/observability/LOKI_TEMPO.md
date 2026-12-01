# Logs and traces backends (Loki, Tempo)

Dagychu emits OTLP **logs** and **traces**; the Collector routes them. Both signals are enabled per signal in **Admin → Observability / OTLP** once an endpoint exists.

## Traces → Tempo

- Context propagation: W3C `traceparent` over HTTP and RabbitMQ messages, so a trace can span **api → queue → worker**.
- Jobs receive `TRACEPARENT` in their environment; job code that uses OpenTelemetry can continue the trace.
- Sampling: `OTEL_TRACES_SAMPLER_ARG` (ratio 0–1, default 1.0). Lower it on busy installs.
- Collector exporter:

```yaml
exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls: { insecure: true }   # use real TLS in production
```

In Grafana add a Tempo datasource and link logs to traces by `trace_id`.

## Logs → Loki

Loki 3.x accepts OTLP natively:

```yaml
exporters:
  otlphttp/loki:
    endpoint: http://loki:3100/otlp
```

Behavior to know:

- Application logs carry `trace_id` / `span_id` for log↔trace correlation. Sensitive values are redacted before export.
- **Job stdio** is **not** exported by default. Enable Admin category **job logs** only when you accept job output leaving the host. `JOB_LOG_DIR` remains the only job log store and is not duplicated locally.
- **Audit** events are exported when category *audit* is on (default). **Agent detail** is off by default.
- Resource attributes (`service.name`, `dagychu.service.role`, `service.instance.id`, `deployment.environment.name`) become Loki labels/structured metadata depending on Loki's OTLP label config.

Example LogQL (adjust label names to your Loki config):

```logql
{service_name=~"dagychu.*"} |= "ERROR"
```

## Retention and durability

Dagychu holds nothing durable. Set retention in Loki/Tempo, and use Collector `sending_queue` + `retry_on_failure` (see [COLLECTOR.md](COLLECTOR.md)) for outage tolerance. Backend outages must not affect Dagychu; if they do, treat it as a bug and check [ACCEPTANCE_3.6.0.md](../ACCEPTANCE_3.6.0.md).
