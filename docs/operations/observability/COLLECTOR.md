# OpenTelemetry Collector for Dagychu

Dagychu sends OTLP to **your** Collector. The Collector is the durability and fan-out layer; Dagychu keeps no OTEL data on disk. It is not part of the main product Compose.

Ports: **4317** (OTLP gRPC) and **4318** (OTLP HTTP). Set one endpoint in the Dagychu `.env`:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318      # http/protobuf (default)
# or
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

Per-signal overrides: `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`, `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`. With HTTP and a signal-specific endpoint, use the full path (`.../v1/metrics`).

Then enable **Admin → Observability / OTLP → Master** (see [README.md](README.md) for precedence).

## Minimal config

The repo ships [`observability/collector/otel-collector.yaml`](../../../observability/collector/otel-collector.yaml): OTLP in, metrics to a Prometheus scrape endpoint (`:8889`), traces and logs to the `debug` exporter. Use the **contrib** distribution (`otel/opentelemetry-collector-contrib`).

## Production-shaped example

Metrics → Prometheus, traces → Tempo, logs → Loki, with memory protection and retrying queues:

```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }

processors:
  memory_limiter: { check_interval: 1s, limit_mib: 512, spike_limit_mib: 128 }
  batch: { timeout: 5s }

exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
    resource_to_telemetry_conversion: { enabled: true }
  otlp/tempo:
    endpoint: tempo:4317
    tls: { insecure: true }
    sending_queue: { enabled: true, queue_size: 5000 }
    retry_on_failure: { enabled: true }
  otlphttp/loki:
    endpoint: http://loki:3100/otlp
    sending_queue: { enabled: true, queue_size: 5000 }
    retry_on_failure: { enabled: true }

service:
  pipelines:
    metrics: { receivers: [otlp], processors: [memory_limiter, batch], exporters: [prometheus] }
    traces:  { receivers: [otlp], processors: [memory_limiter, batch], exporters: [otlp/tempo] }
    logs:    { receivers: [otlp], processors: [memory_limiter, batch], exporters: [otlphttp/loki] }
```

Prefer Prometheus remote write (`prometheusremotewrite` exporter) over scraping when metrics must survive Prometheus restarts or fan in from several Collectors.

## TLS / mTLS and auth

Use the standard variables on the Dagychu side: `OTEL_EXPORTER_OTLP_HEADERS` (`key=value,key2=value2`), `OTEL_EXPORTER_OTLP_CERTIFICATE` (custom CA), `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`, `OTEL_EXPORTER_OTLP_CLIENT_KEY`, `OTEL_EXPORTER_OTLP_COMPRESSION=gzip`, `OTEL_EXPORTER_OTLP_TIMEOUT` (ms), `OTEL_EXPORTER_OTLP_INSECURE`. Mount certificates into every Dagychu role that exports. Never put credentials in Admin settings; they come from env only.

## Operational notes

- Collector down: Dagychu buffers within hard RAM limits, then drops and counts (`dagychu.otel.export.dropped`); jobs and API are unaffected. Exporter errors are rate-limited in logs.
- Metric interval: `OTEL_METRIC_EXPORT_INTERVAL` (ms, default 60000, minimum 5000). Trace sampling: `OTEL_TRACES_SAMPLER_ARG` (0–1).
- Run one Collector per environment, or an agent per host plus a gateway. Dagychu roles scale independently; use `service.instance.id` to distinguish replicas.
