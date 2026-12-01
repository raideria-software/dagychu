# Dagychu observability pack (3.6.0)

Ready-to-use artifacts for the OTLP telemetry that Dagychu 3.6.0 can export. Dagychu itself ships no Collector or Grafana in its product Compose; this pack is separate and optional.

| Path | Purpose |
|------|---------|
| `collector/otel-collector.yaml` | Minimal Collector: OTLP in → Prometheus exporter (metrics), `debug` exporter (traces, logs) |
| `grafana/dashboards/*.json` | Overview, Scheduler and Jobs dashboards |
| `grafana/alerts/dagychu-promql.md` | PromQL alert rule examples |
| `grafana/provisioning/` | Datasource + dashboard provisioning used by the demo |
| `prometheus/prometheus.yml` | Demo Prometheus scrape config |
| `docker-compose.observability-demo.yml` | Demo stack: Collector + Prometheus + Grafana |

Full documentation: [`docs/operations/observability/`](../docs/operations/observability/README.md).

## Run the demo beside Dagychu

The demo is **not for production**: default Grafana credentials, no persistence guarantees, traces/logs only go to Collector stdout.

1. Start the demo stack (from the repo root or the unpacked pack):

   ```bash
   docker compose -f observability/docker-compose.observability-demo.yml up -d
   ```

   Ports are bound to `127.0.0.1`: Collector OTLP `4317` / `4318`, Prometheus `9091`, Grafana `3001` (override with `OBS_PROMETHEUS_PORT`, `OBS_GRAFANA_PORT`; credentials `OBS_GRAFANA_USER` / `OBS_GRAFANA_PASSWORD`, default `admin` / `admin` — change them).

2. Point Dagychu at the Collector in the Dagychu `.env`. Choose one:

   - **Same host, via the published port** (simplest; Linux may need `extra_hosts: ["host.docker.internal:host-gateway"]` on the Dagychu services):

     ```bash
     OTEL_EXPORTER_OTLP_ENDPOINT=http://host.docker.internal:4318
     ```

   - **Shared Docker network:** attach the Dagychu services to the `dagychu-observability` network with a Compose override, then use the service name:

     ```yaml
     # docker-compose.obs.override.yml (yours, not shipped)
     services:
       api:        { networks: [default, obs] }
       ui_backend: { networks: [default, obs] }
       scheduler:  { networks: [default, obs] }
       worker:     { networks: [default, obs] }
     networks:
       obs: { external: true, name: dagychu-observability }
     ```

     ```bash
     OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
     ```

3. Recreate Dagychu containers (`docker compose up -d`), then enable **Admin → Observability / OTLP → Master**. Without an endpoint, or with the master off, nothing is exported.

4. Open Grafana at `http://127.0.0.1:3001` → folder **Dagychu**. Panels fill after the first metric export interval (default 60 s, `OTEL_METRIC_EXPORT_INTERVAL`).

5. Stop: `docker compose -f observability/docker-compose.observability-demo.yml down` (add `-v` to drop demo data). Dagychu is unaffected: if the Collector is unreachable, telemetry is dropped and counted, never stored.

## Moving to production

Use your own Collector (see [COLLECTOR.md](../docs/operations/observability/COLLECTOR.md)), your own Prometheus-compatible backend, Loki/Tempo or Datadog ([LOKI_TEMPO.md](../docs/operations/observability/LOKI_TEMPO.md), [DATADOG.md](../docs/operations/observability/DATADOG.md)), and import the dashboards and alert rules from here.
