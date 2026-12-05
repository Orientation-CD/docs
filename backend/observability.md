# Observe HTTP, Workflows and their stages

Start with a slow request or completed Workflow. End-to-end metrics show its population over time, sampled stages locate expensive boundaries, and a private trace explains one observed execution. The Performance page connects these views to the selected endpoint or Workflow and its coverage evidence.

## From a committed outcome to a chart

```mermaid
sequenceDiagram
  autonumber
  participant A as API or worker
  participant M as OpenTelemetry MeterProvider
  participant C as OTLP Collector
  participant P as Prometheus
  participant D as Performance dashboard
  A->>M: Record HTTP elapsed or committed Workflow outcome
  M->>C: Periodically export cumulative histograms
  C->>P: Forward native metric points
  P->>P: Evaluate UTC window recording rules
  D->>P: Read bounded fixed or rolling windows
  P-->>D: Buckets count sum and coverage
  D->>D: Render estimates and conservative anomaly evidence
```

| Message | Source to read | Checkpoint |
| --- | --- | --- |
| 1 | [NativeCoreMetrics.observe](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py#L146) · [observe_on_commit](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/execution_performance.py#L78) | HTTP total and Workflow terminal age have separate identities and outcomes. Committed outcomes are observed after transaction success. |
| 2–3 | [NativeCoreMetrics](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py#L93) · [deploy/observability/collector.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/collector.yml) | The official SDK/exporter owns aggregation and periodic export. The Collector forwards to Prometheus with bounded persistent sending queues. |
| 4 | [source_expressions](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metric_windows.py#L70) · [deploy/observability/metric-windows.rules.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/metric-windows.rules.yml) | Recording rules produce guarded window evidence from native cumulative histograms. |
| 5–7 | [NativeMetricsReader](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics_reader.py#L26) · [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py) | The dashboard reads bounded native evidence, estimates latency and retains gaps, reset and producer warnings. |

`NativeCoreMetrics` installs explicit histogram buckets for HTTP total, Workflow duration and stage duration. Its resources identify service role, build, instance and environment. Metrics use controlled method/route/Workflow/outcome labels. Request IDs, Job IDs, private payloads and object URLs belong outside these metric dimensions. Set `APP_VERSION` to the deployed commit so build-scoped investigation remains possible. See [app/core/native_metrics.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py).

## Windows and measurement meanings

| Evidence | Meaning and reading rule |
| --- | --- |
| HTTP total | Elapsed request handling, including admission and handler phases, separated by HTTP outcome |
| Workflow terminal age | Elapsed Workflow lifecycle at a committed completed/failed outcome |
| Stage duration | An ended authorized stage Span, with its own execution count and sampling cohort |
| Live pressure | Current observed demand, handled RPS, in-flight work, queue depth/age, loop lag and DB contention |
| Private trace | Retained sampled execution detail with explicit completeness and export-loss evidence |

Prometheus owns the seven-day metric retention. Rolling windows cover the preceding five minutes at minute resolution. Fixed windows are disjoint five-minute intervals. Rules execute at staggered times and allow 120 seconds for metric delivery before sealing a UTC-aligned window. The displayed cutoff identifies the last completed observation. Missing current slots remain gaps. Late arrivals do not silently rewrite an already recorded result. Read the [native-window runbook](/deploy/local-stack) alongside [app/core/native_metric_windows.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metric_windows.py) and [deploy/observability/prometheus.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/prometheus.yml).

Window deltas use standard Prometheus `increase`. Extrapolation can produce fractional counts and bucket weights. Keep those values through aggregation, averages and quantiles. The displayed count measures native metric weight, while business records and financial ledgers retain their own identities. Summary curves combine compatible buckets/count/sum and use native `histogram_quantile` for P50/P95 estimates. Never average endpoint percentiles to obtain a global percentile. See [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py).

Source coverage, complete bucket edges, instance continuity and counter-reset evidence determine whether windows can be compared. A missing optional display quantile leaves a curve gap while other valid evidence can remain visible. Incompatible, stale, overflowed or partial sources retain their warnings. New metric records use the ordinary-increase algorithm. A metric algorithm cutover requires its own authorized dataset procedure. The runbook's history backfill operates on owned Prometheus storage. See [scripts/runbook.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md).

## Find a sustained slowdown

The dashboard's detector evaluates closed five-minute P95 bucket evidence. It requires at least 20 weighted samples and twelve valid preceding buckets. A candidate's conservative lower bound must reach or exceed the larger of baseline median × 1.25 or baseline median + 50 ms. Three consecutive qualifying buckets form a sustained slowdown. Successful HTTP cohorts and completed/failed Workflow cohorts retain separate identities. Inspect the bounds and comparable coverage before treating the marked interval as an improvement or regression. See [detect_latency_anomalies](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L54) and [anomaly_identity](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L82).

Stages answer a second question. Their mean uses each stage's own count and matching sampling cohort. Parallel children, parent/child stages and percentiles can overlap. Use the root elapsed and stage mean together when locating a boundary. Stages are read from native metric sum/count evidence. Raw trace archives provide execution detail for inspection. See [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) and [stage_statistics](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_stage_distribution.py#L30).

## Sampling and durable private evidence

The API creates an owned trace root and safe stage context. Internal carriers link API and worker execution. Fixed HTTP and Workflow sampling policies are independently configurable through the authenticated Performance page. Scoped capture temporarily records selected stages for subsequent matching work. Work already in progress can drain to a bounded hard deadline. Follow [capture and export](/reference/flows/trace-capture-flow) for the complete control chain.

SQL archive metadata and immutable object versions preserve private traces, diagnostic chunks, exports and pressure evidence when enabled. The native metric pipeline writes to Prometheus. The retired metric-specific SQL/objects have their own migration and cleanup ownership. Diagnostic retention uses the original observation clock and a seven-day boundary. Upload or discovery time cannot extend it. See [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27), [app/core/performance_retention.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_retention.py) and [storage ownership](/reference/data-model).

Runtime startup constructs diagnostic retention and its SQL metadata independently of the optional collector/chunk archive flag. Deadline-cancelled telemetry work uses a separate database pool with two retained connections and zero overflow per process. Read [app/main.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py) and [telemetry_database](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/database.py#L90) when estimating connection capacity.

## Operational reading order

1. Open [Performance](/admin/performance), select HTTP or Workflow, the time window and outcome.
2. Inspect the trend, source coverage and sustained-slowdown interval. Compare live pressure with infrastructure CPU, memory, restarts and storage health.
3. Select an endpoint or Workflow to read stage means and root timing. Retain the selected build and sampling cohort.
4. Open a retained Job or prepare a private trace export. Align request, run, Operation, Submission and generation.
5. Read the persisted recovery classification before taking action. Provider `UNKNOWN` uses the [bounded recovery chain](/backend/workflows#unknown-recovery).

Liveness proves that the HTTP process responds. Readiness checks bounded DB/Redis access. Worker, supplier and output-publication checkpoints remain separate evidence in [runtime debugging](/reference/flows/runtime-debugging).
