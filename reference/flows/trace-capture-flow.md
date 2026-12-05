# Trace sampling, scoped capture and private export

An administrator investigating slow `POST /v1/workflows` first selects the endpoint and matching interval on [Performance](/admin/performance). The metric chart establishes the observed population. A sampled trace can then connect its API request to worker stages, input publication and execution. Keep the capture ID, sample ID, build and generation with the evidence.

## Control and evidence chain

```mermaid
sequenceDiagram
  autonumber
  participant U as Administrator
  participant A as Admin handlers
  participant R as Redis policy
  participant P as API and workers
  participant W as Archive maintenance worker
  participant D as SQL and private storage
  U->>A: Start bounded endpoint capture with CSRF
  A->>R: Atomically claim scope and policy revision
  P->>R: Observe policy and acknowledge revision
  P->>P: Admit selected work and carry internal context
  P->>D: Publish bounded safe trace chunks
  U->>A: Stop capture or wait for entry deadline
  A->>R: Close new admissions while accepted work drains
  U->>A: Prepare archive for capture ID
  A->>D: Register export intent
  W->>D: Read chunks then assemble and publish bundle
  U->>A: Query status then authenticated download
  A->>D: Validate receipt version hash and retention
  A-->>U: Private ZIP or one sample JSONL
```

| Message | Source to inspect | What has become true |
| --- | --- | --- |
| 1–2 | [admin_start_trace_capture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L66) · [TraceCaptureControl.start](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L317) | Admin identity, CSRF, registered method/path, current build and configured duration are checked before the Redis claim. |
| 3–4 | [TraceCaptureCoordinator](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_runtime.py#L636) · [pin_workflow_sampling](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/workflow_trace_carrier.py#L102) | Recording uses observed policy and internal propagation; generation sampling is pinned with durable Workflow state. |
| 5 | [CaptureChunkWriter](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_archive.py#L175) · [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27) | Evidence publication uses bounded ownership and immutable storage identities. |
| 6–7 | [admin_stop_trace_capture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L137) · [TraceCaptureControl.status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L357) | New entries close and existing work drains to its hard deadline. |
| 8–10 | [admin_prepare_trace_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L160) · [app/core/trace_capture_export.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py) · [maintain_trace_capture_evidence](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/worker.py#L876) · [DiagnosticArchive.maintain_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L463) | Accepted export work receives an ID; archive readiness follows later publication. |
| 11–13 | [admin_trace_export_status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L224) · [admin_download_trace_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L250) | Download rechecks private access, retained scope and exact object evidence. |

## Fixed sampling and temporary scope

The fixed sampling policy has separate HTTP and Workflow percentages in the inclusive range 0–100. Its default policy uses HTTP 5% and Workflow 10%. Saving advances the revision. The status exposes recent API-role and worker-role observation markers for that revision. These role markers do not identify each instance. Policy persistence, role observation and whole-fleet coverage are distinct checkpoints. See [SamplingRates](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L242) and [TraceCaptureControl.sampling_status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L303).

A temporary capture selects an installed approved endpoint, build and configured duration. The stage controls can update selectors using the expected revision. A stale/conflicting scope returns `409 TRACE_CAPTURE_BUSY`. Existing in-flight work retains bounded drain authority. Stopping cannot recall a supplier request or change its business outcome. See [TraceCaptureControl.update](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L342) and [parse_selectors](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_policy.py#L9).

`PERFORMANCE_TRACE_CAPTURE_LIMITS` supplies maximum entry duration, drain time, bytes per candidate and control retention. Its Settings default is null. `WORKFLOW_TRACE_WRITE_ENABLED` defaults false and gates internal async trace writes, including asynchronous scoped endpoints. `PERFORMANCE_ARCHIVE_ENABLED` defaults false and selects the durable archive path. Configure these through the [environment guide](/reference/configuration) and verify availability on the actual processes. Core metric collection has its separate OpenTelemetry path.

## Follow one request into a worker

`RuntimeTracing.request_span` starts an API-owned root using an empty external context. Public tracing headers cannot select its parent, sampling or capture authority. Safe `request_stage` boundaries record the actual handler/dependency work. `workflow_trace_carrier` carries trusted context beside ARQ arguments, and freezes one sampling decision per generation alongside the existing run/outbox transaction. A retry/replay reads that decision through the execution's identity. See [RuntimeTracing.request_span](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/runtime_tracing.py#L76), [request_stage](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/request_stages.py#L244) and [app/core/workflow_trace_carrier.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/workflow_trace_carrier.py).

Carrier propagation requires compatible writers/readers and the configured write gate. Queue delivery, child execution and ended Span publication can each be incomplete. Compare handoff receipts, attempts, generation and parent relationships in the exported manifest. A missing end Span establishes the last observed boundary. Paid-call recovery still follows persisted provider acceptance and retry disposition.

## Authenticated control routes

These browser-Admin routes use the administrator session. Mutations require the page's CSRF token. They are registered separately from the public product API index. See [app/admin/__init__.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/__init__.py) and [app/admin/trace_capture.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py).

| Method and path | Handler and behavior |
| --- | --- |
| `GET /admin/performance/sampling` | `admin_read_trace_sampling` reads percentages, revision and observed status |
| `POST /admin/performance/sampling` | `admin_save_trace_sampling` validates and saves percentages |
| `POST /admin/performance/captures` | `admin_start_trace_capture` starts or revision-updates an approved scope |
| `POST /admin/performance/captures/stop` | `admin_stop_trace_capture` closes new entries for the supplied ID |
| `GET /admin/performance/captures/{capture_id}` | `admin_trace_capture_status` reports recording, stopping or drained, observed producers and propagation |
| `POST /admin/performance/captures/export` | `admin_prepare_trace_export` queues an archive for retained scope |
| `POST /admin/performance/captures/export-history` | `admin_prepare_daily_trace_export` queues retained daily evidence for an approved endpoint/window |
| `GET /admin/performance/captures/{capture_id}/status` | `admin_trace_export_status` reports pending, draining or ready and receipt coverage |
| `GET /admin/performance/captures/{capture_id}/download` | `admin_download_trace_export` downloads ZIP, or one admitted sample through `sample_id` |

## Read the downloaded evidence

The ZIP includes a manifest plus safe trace, metric and error evidence as available. Daily evidence can be marked `retained_summaries_only`. Per-sample completeness checks parent/link relationships, expected ended spans and handoff receipts. `observed_complete` describes the observed sample. Missing roots, conflicting spans, truncation, queue/size drops or missing workers remain gaps in the manifest. Native stage statistics use their own Prometheus denominator and policy cohort. See [_sample_manifest](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py#L330) and [app/core/trace_capture_export.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py).

SQL archive metadata indexes immutable private object versions. Download compares version, hash, ETag and size as applicable, applies retained-scope checks and sends private cache headers. Original observation clocks govern seven-day diagnostic filtering. Object rediscovery or upload time cannot extend retained evidence. See [app/core/diagnostic_archive.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py) and [PerformanceRetention](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_archive_retention.py#L40).

## Failure and recovery checks

| Result | Next step |
| --- | --- |
| `422 TRACE_SAMPLING_RATE_INVALID` | Use finite percentages from 0 to 100 |
| `422 TRACE_CAPTURE_SCOPE_INVALID` | Reload the page's endpoint/build, supported selectors and configured duration |
| `409 TRACE_CAPTURE_BUSY` | Read the current capture/revision and reconcile its recording/drain state |
| `409 TRACE_EXPORT_QUEUE_FULL` | Preserve the capture/export ID and retry preparation after checking existing status |
| `503 TRACE_CAPTURE_DISABLED` or `TRACE_CAPTURE_POLICY_UNAVAILABLE` | Inspect the actual runtime configuration, coordination and storage availability |
| `404 TRACE_CAPTURE_NOT_ACTIVE` or `TRACE_EXPORT_NOT_AVAILABLE` | Reconcile the ID, retention and published receipt before assuming evidence exists |

Prepare, status and download remain separate operations. Authenticate again with the same observer account when needed and resume the accepted export ID. Exporting evidence grants access to retained observations; it cannot establish a supplier outcome that the business record has not confirmed.

Read the source fixtures in [tests/test_trace_capture.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_trace_capture.py), [tests/test_trace_capture_archive.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_trace_capture_archive.py), [tests/test_native_core_metrics.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_native_core_metrics.py) and [tests/test_native_metrics_reader.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_native_metrics_reader.py). This docs audit reads those tests as implementation evidence. Application/observer acceptance uses its own recorded environment.
