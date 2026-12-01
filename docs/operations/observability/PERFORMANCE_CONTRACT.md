# Performance contract — 3.6.0

These are **acceptance targets** confirmed by load tests against the 3.5.0 baseline. They are release gates, not service-level promises.

| Metric | Target |
|--------|--------|
| Throughput delta, OTEL **off** | ≤ **1%** vs 3.5.0 baseline |
| Throughput delta, **Metrics only** | ≤ **3%** |
| Throughput delta, **standard OTEL** (metrics + traces + logs, typical) | ≤ **5%** |
| API p99 latency increase | ≤ **5%** |
| Scheduler latency increase | ≤ **5%** |
| Extra RAM per process (standard OTEL) | Goal ≤ **50 MB** |
| Jobs lost due to OTEL | **0** |
| Persistent OTEL accumulation (PostgreSQL / ClickHouse / disk) | **0** |
| Unbounded RAM growth from OTEL | **Forbidden** |

## Mechanisms that back the contract

- Export runs off the request/job path; instruments are lazy and no-op when export is off.
- In-memory queues have hard item and byte caps; on overflow signals are **dropped and counted** (`dagychu.otel.export.dropped`), never spilled to disk.
- Metric attributes are sanitized; series count, attribute length and distinct values per key are capped (`dagychu.otel.cardinality.limited`).
- Exporter failures are counted (`dagychu.otel.exporter.errors`) and logged at a rate limit.
- OTEL failures never fail a job, a request or a scheduler tick.

## How to measure

Run the same workload on 3.5.0 and on 3.6.0 in four configurations: OTEL off, Metrics only, standard OTEL (all three signals, default categories), and standard OTEL with the Collector unavailable. Record throughput (tasks/min at fixed worker count), API p99, scheduler dispatch latency and per-process RSS. Keep hardware, `WORKER_REPLICAS` and `JOB_CONCURRENCY` identical. See also [PERFORMANCE_RUNBOOK.md](../PERFORMANCE_RUNBOOK.md).

Record the measured numbers in the release acceptance record ([ACCEPTANCE_3.6.0.md](../ACCEPTANCE_3.6.0.md)).
