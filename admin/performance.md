# Investigate a slow endpoint or Workflow

Open `/admin/performance` with a dedicated administrator account. The page shows live pressure, HTTP or Workflow latency trends, sustained slowdowns, stage details and private evidence controls. A browser login replaces that administrator's previous active session, so an observer of a measured workload needs a separate account from the load administrator.

## Choose a population before opening details

Select **HTTP total latency** or **Workflow end-to-end latency**. Available windows are 1h, 6h, 12h, 24h and 7d. HTTP defaults to successful `2xx` responses; Workflow defaults to `completed`. Select a different result, or all results, explicitly. Choose one registered endpoint or Workflow type to inspect its stages. See [_dashboard_selection](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py#L101) and [app/templates/admin/performance.html](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/performance.html).

The trend reads native Prometheus recording rules. P50/P95 curves are histogram estimates over the selected population. Counts may be fractional because native `increase` extrapolates cumulative counters. The displayed UTC cutoff and source warnings show which complete windows contributed. Compare matching outcomes, builds and coverage. See [measurement semantics](/backend/observability).

| Page element | How to use it |
| --- | --- |
| Live metrics | Compare incoming demand, handled throughput, in-flight work, errors and admission waiters. Expand queue ages, loop lag and PostgreSQL pressure when investigating a bottleneck. |
| Trend and shaded intervals | Follow changes over the selected window. A shaded interval marks a sustained slowdown supported by conservative bucket evidence. |
| Covered endpoint ranking | Start from the ranked observed HTTP endpoints, then inspect the endpoint's time interval and stage detail. |
| Root and stage detail | Read the root estimate and each stage's mean/count separately. Retain its sampling cohort and build. |
| Trace controls and export | Inspect recorded coverage, choose an approved scope, and prepare retained private evidence. |

The sustained-slowdown detector requires at least 20 weighted samples in a five-minute bucket, twelve valid baseline buckets and three consecutive qualifying buckets. It uses conservative bucket bounds against the baseline. The curve's display estimate and the detector's evidence have different roles in the investigation. See [detect_latency_anomalies](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L54).

## Read the stage tree

Selecting one endpoint or Workflow asks `native_stages` for native stage statistics. Its means come from each stage's sum/count and policy cohort. Fixed sampling and temporary scoped capture can produce different cohorts. A missing stage, reset, expired source or stage-series overflow stays visible in the report. Parent/child or parallel stages can overlap. Use source functions to explain the observed order before interpreting cumulative stage time. See [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) and [app/core/native_stage_distribution.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_stage_distribution.py).

The **temporarily boost endpoint sampling** control applies to subsequent selected stages. Changes are versioned and propagate to observed processes. A displayed acknowledgement describes those observed producers. Keep unconfirmed propagation and incomplete chains visible. The exact capture/export walkthrough is in [Trace capture](/reference/flows/trace-capture-flow).

## Refresh, health and missing data

Detail refresh runs every 60 seconds; live pressure refresh runs every 10 seconds. Hidden tabs pause these refreshes, and the page preserves filters, details and chart position. `/admin/performance/refresh` returns authenticated HTML and `/admin/performance/live` returns authenticated pressure JSON. Invalid history selections return `422 PERFORMANCE_HISTORY_SELECTION_INVALID`. See [app/static/admin.js](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin.js) and [app/admin/performance.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py).

Workflow health also shows SQL active status and last-recorded unique terminal totals. Duration metric weights, generation outcomes and unique Job totals answer different questions. Partial terminal totals retain their incomplete/stale warning and suppress a trustworthy failure-rate interpretation. Live pressure remains an observed-process view. Infrastructure CPU, memory, restarts and storage monitoring provide additional evidence.

When Prometheus, trace coordination or storage is unavailable, keep the page's explicit unavailable/partial state. An empty trend cannot establish zero traffic. Private archive publication can lag business execution. Follow request/Job/run/Operation/Submission/generation in [runtime debugging](/reference/flows/runtime-debugging), and read the recovery disposition before a retry.

## Implementation and retained evidence

| Source | Responsibility |
| --- | --- |
| [_performance_page_context](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py#L211) | Build bounded native history, health and matching Job evidence |
| [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py) | Native window aggregation, display estimates and coverage |
| [NativeMetricsReader](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics_reader.py#L26) | Controlled PromQL reads with time/byte limits |
| [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) | Stage statistics and matching private capture scope |
| [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27) | Durable metadata and immutable private evidence |
| [app/core/performance_retention.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_retention.py) | Original observation clocks and retained diagnostic boundaries |

For video, retain the reported `runtime_version` with backend build, image digest, task and generation. Missing runtime provenance stays unknown. Client diagnostic exports redact credentials/signed URLs and protected customer fields. These files help connect observations to a build. Business acceptance and wallet effects remain in their normal server records. See [app/conversion/video_jinqiu_adapter.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_jinqiu_adapter.py) and [diagnostic reading](/reference/flows/runtime-debugging).
