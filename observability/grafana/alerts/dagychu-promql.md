# Dagychu PromQL alert examples (3.6.0)

Starting points for Prometheus / Grafana alerting. Metric names assume the Collector `prometheus` exporter translation described in [METRIC_CATALOG.md](../../../docs/operations/observability/METRIC_CATALOG.md). Tune thresholds to your workload; counters only exist after their first event, so guard rules with `or vector(0)` where an absent series should mean "zero".

```yaml
groups:
  - name: dagychu
    rules:
      - alert: DagychuNoMetrics
        expr: absent(dagychu_api_requests_total) 
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: No Dagychu metrics received
          description: OTEL may be off (endpoint missing or Admin master off) or the Collector path is broken.

      - alert: DagychuJobFailureRatioHigh
        expr: |
          sum(rate(dagychu_jobs_finished_total{outcome=~"failed|error"}[15m]))
            / clamp_min(sum(rate(dagychu_jobs_finished_total[15m])), 0.001) > 0.2
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: More than 20% of finished jobs failed
          description: Requires the `outcome` attribute on dagychu.jobs.finished; adjust to your attribute names.

      - alert: DagychuJobDurationP95High
        expr: |
          histogram_quantile(0.95, sum by (le) (rate(dagychu_jobs_duration_seconds_bucket[15m]))) > 1800
        for: 30m
        labels: { severity: info }
        annotations:
          summary: Job p95 duration above 30 minutes

      - alert: DagychuSchedulerLatencyHigh
        expr: |
          histogram_quantile(0.99, sum by (le) (rate(dagychu_scheduler_latency_seconds_bucket[10m]))) > 5
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: Scheduler p99 latency above 5s

      - alert: DagychuSchedulerStalled
        expr: sum(rate(dagychu_scheduler_dispatch_total[30m])) == 0 and sum(dagychu_pipelines_active) > 0
        for: 1h
        labels: { severity: info }
        annotations:
          summary: No scheduler dispatches for an hour
          description: May be expected if no plans are due or all pipelines are frozen or in maintenance.

      - alert: DagychuApiLatencyP99High
        expr: |
          histogram_quantile(0.99, sum by (le) (rate(dagychu_api_latency_seconds_bucket[10m]))) > 2
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: API p99 latency above 2s

      - alert: DagychuOtelDropping
        expr: sum(increase(dagychu_otel_export_dropped_total[10m])) > 0
        for: 10m
        labels: { severity: info }
        annotations:
          summary: Dagychu is dropping OTEL signals
          description: Collector slow or down, or buffers saturated. Product behavior is unaffected; telemetry is being lost.

      - alert: DagychuOtelExporterErrors
        expr: sum(rate(dagychu_otel_exporter_errors_total[10m])) > 0
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: OTLP exporter errors
          description: Check Collector reachability, TLS and headers.

      - alert: DagychuCardinalityLimited
        expr: sum(increase(dagychu_otel_cardinality_limited_total[1h])) > 0
        for: 0m
        labels: { severity: info }
        annotations:
          summary: Metric attribute cardinality limit reached
          description: Review name-attributes category or raise DAGYCHU_OTEL_MAX_SERIES deliberately.
```

## Notes

- Attribute-based rules (`outcome`, per-pipeline filters) depend on the attributes emitted; per-pipeline labels only appear when Admin **name attributes** is on.
- For Grafana-managed alerting, paste the PromQL `expr` into a query and add a threshold/reduce expression, or import the rule group via provisioning.
- Never alert on `task_id` / `job_run_id`: they are intentionally absent from metrics.
