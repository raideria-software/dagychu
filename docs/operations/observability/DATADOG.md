# Datadog (OTLP intake)

Dagychu has no Datadog-specific code; it sends standard OTLP. Two supported routes:

## A. Collector with the Datadog exporter (recommended)

Run a Collector (contrib distribution or the Datadog distribution) and keep Dagychu pointed at it ([COLLECTOR.md](COLLECTOR.md)):

```yaml
exporters:
  datadog:
    api:
      key: ${env:DD_API_KEY}
      site: datadoghq.com        # or datadoghq.eu, us3.datadoghq.com, ...

service:
  pipelines:
    metrics: { receivers: [otlp], processors: [memory_limiter, batch], exporters: [datadog] }
    traces:  { receivers: [otlp], processors: [memory_limiter, batch], exporters: [datadog] }
    logs:    { receivers: [otlp], processors: [memory_limiter, batch], exporters: [datadog] }
```

Keep `DD_API_KEY` in the Collector's environment, never in Dagychu.

## B. Datadog Agent with OTLP ingest

Enable OTLP in the Agent (`otlp_config.receiver.protocols.http.endpoint: 0.0.0.0:4318`, and/or gRPC `:4317`) and set in the Dagychu `.env`:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://<datadog-agent-host>:4318
```

## Notes

- Datadog's direct OTLP intake endpoints for metrics, traces and logs differ by site and may require an API-key header; if you export directly, use per-signal `OTEL_EXPORTER_OTLP_*_ENDPOINT` plus `OTEL_EXPORTER_OTLP_HEADERS` (`dd-api-key=...`) and verify the current Datadog documentation. A Collector or Agent in between is simpler and gives you retries.
- Datadog treats resource attributes as tags. Set `OTEL_DEPLOYMENT_ENVIRONMENT` (→ `deployment.environment.name`) and `DAGYCHU_DEPLOYMENT_ID` to get usable `env` tags. Datadog custom-metric billing grows with series count — keep **name attributes** off unless needed and leave cardinality caps at defaults.
- Metric names stay `dagychu.*` in Datadog (no Prometheus translation).
- Datadog dashboards are not shipped; the Grafana JSON files can be used as a reference for queries.
