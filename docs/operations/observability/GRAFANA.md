# Grafana dashboards

Three dashboards are provided in [`observability/grafana/dashboards/`](../../../observability/grafana/dashboards/):

| File | Focus |
|------|-------|
| `dagychu-overview.json` | Pipelines, tasks, API rate and latency, exporter health |
| `dagychu-scheduler.json` | Dispatch rate, latency, freeze, catch-up, dependency triggers, maintenance |
| `dagychu-jobs.json` | Job start/finish rates, duration percentiles, worker in-flight, Docker executor |

They expect a **Prometheus** datasource fed by an OTLP → Prometheus path (see [COLLECTOR.md](COLLECTOR.md)) using the Prometheus names in [METRIC_CATALOG.md](METRIC_CATALOG.md).

## Import manually

1. Grafana → **Dashboards → New → Import**.
2. Upload a JSON file (or paste its content).
3. Import. Use the **Prometheus** dropdown at the top of the dashboard (variable `DS_PROMETHEUS`) to select your datasource.
4. Repeat for each file.

## Provision from files

```yaml
# /etc/grafana/provisioning/dashboards/dagychu.yaml
apiVersion: 1
providers:
  - name: dagychu
    folder: Dagychu
    type: file
    options:
      path: /var/lib/grafana/dashboards/dagychu
```

Copy the three JSON files into that path. The demo stack under `observability/` already does this and provisions a Prometheus datasource named `Prometheus`; the dashboard variable selects it automatically when it is the only Prometheus datasource.

## Notes

- Panels with no data usually mean OTEL is off (endpoint missing or Admin master off), or the metric has not been emitted yet (counters appear after the first event).
- Dashboards avoid per-run ids by design; use traces ([LOKI_TEMPO.md](LOKI_TEMPO.md)) for single-run investigation.
- Alert rule examples: [`observability/grafana/alerts/dagychu-promql.md`](../../../observability/grafana/alerts/dagychu-promql.md).
- If your exporter version names series differently, adjust the queries; the catalog contract covers OTLP names, not Prometheus translation.
