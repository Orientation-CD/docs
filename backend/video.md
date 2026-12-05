# Video: script generation and same-style remake

`video_generation` is one Feature backed by the local `render_video` Operation. The packaged private jinqiu pipeline performs slow media/model orchestration; ordinary provider-model routing is not the local executor. Both video modes use the shared Job/Workflow, input archive, wallet and output publication machinery.

## Three request paths, one operation

| Path | Request body | Story source | Extra constraints |
| --- | --- | --- | --- |
| Script | `script`, no `prompts` | Frozen script | Character sheet exactly1; scene images0..12; recording0..1 |
| System same-style | One named `prompts` selection, no `script` | Template's reference clip | Active `purpose=same_style_video`, field exactly `称呼`, scene images0..1, required MP3 recording>5s |
| Custom same-style | `prompts` name `__user_reference__`, uploaded `reference_video`, no `script` | User's version-pinned clip | Same field/recording/scene limits; no template lookup/render and no script pin |

All paths require exactly one `character_image`/`primary` Image. An uploaded reference clip is a completed Video Asset, at most100 MiB and15–120s inclusive. Port/role must both be `reference_video`; repeated Asset IDs fail. The structural request caps inputs at14, which can reject an oversized inventory before mode-specific rules. UI requirements can be narrower than the public schema; check [integration status](/reference/integration-status).

A script is at most20,000 characters. Current txt dialect uses one `【场景N】` heading per scene and structured labels; accepted historical markdown dialect is isolated in [compatibility](/reference/compatibility). Sending script+prompts or script+reference clip is `VIDEO_SCRIPT_CONFLICT`; neither body is `VIDEO_SCRIPT_REQUIRED`.

## Template selection and optional dialogue edits

The mobile picker reads `GET /v1/prompt-templates?purpose=same_style_video`. Omitting purpose lists only general templates. Same-style metadata contains display name and short-lived reference clip/poster URLs, never the private template body. Refetch after playback capability expiry; preview neither creates a Job nor reserves Tokens.

A system template has exactly the field `称呼`, no system/negative prompt, a rendered script of at most15,000 characters and a matching `【人物】` in every scene. The salutation cannot contain whitespace or `、`,`,` ,`，`. Its rendered text is validated/frozen, but the reference clip drives the remake pipeline; the worker does not forward a competing script. Custom mode validates the same field but writes no script input.

Optional top-level `replacements:[{"from":"old","to":"new"}]` uses trimmed nonblank strings. `replace_scope` is `all` (default) or `dialogue`, and requires at least one pair. The backend freezes and forwards pairs/scope to shot planning; it does not perform substitution. Default all keeps the default canonical fingerprint; dialogue changes semantic identity. Do not change edits while reusing an accepted action key.

## From accepted Job to MP4

```mermaid
sequenceDiagram
  autonumber
  participant UI as Video form
  participant API as API/admission
  participant DB as PostgreSQL
  participant S as Versioned storage
  participant W as Submit worker
  participant P as Packaged pipeline
  UI->>API: Completed Asset IDs and script OR prompts
  API->>S: Archive owned direct input versions
  API->>DB: Freeze mode/pins/edits, reserve, persist graph/outbox
  W->>DB: Claim render attempt under generation fence
  W->>S: Download exact frozen versions
  W->>P: Script config OR remake config with reference clip
  P-->>W: Rendered result plus stage evidence
  W->>S: Verify and publish private MP4
  W->>DB: Attach immutable output and settle once
  UI->>API: Poll canonical status URL
  API-->>UI: Typed VIDEO output with fresh signed URL
```

Read [`_build_render_request`](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L620), then [`build_config`](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_jinqiu_adapter.py#L237). A reference clip selects `_remake_config`, leaving script_path unset; otherwise `_script_config` uses staged script/maps. Outputs are verified `video/mp4` Assets, not arbitrary supplier URLs.

## Models, recovery and proof limits

With `VIDEO_MODEL_SELECTION_ENABLED` on, the billing catalog lists each model’s enabled resolutions and unit prices. With it off, the effective pair is `Doubao-Seedance-2.0-mini / 480p`. Verify renderer support for offered pairs against the target image.

Rendering has bounded leases, wall-clock/stage budgets, spool and upload limits and can take hours. An API health check does not prove supplier capacity. Failed local video renders are terminal with no automatic rerender; support owns any manual paid rerun decision. Stale attempts cannot publish over the current generation. Record the packaged private supplier revision with release evidence, and distinguish simulated tests from deferred real-provider/long-duration validation. The [product full chain](/reference/flows/workflow-products-flow#video-branch) lists failure codes and code navigation.

## Reclaim local spool only after ownership is proven {#local-spool}

For example, one accepted video produces a local directory `video_spool_dir/{operation_id}/{render_id}`. It holds downloaded input copies, request/result/mapping JSON, an optional script and supplier run files. Source Assets and published MP4s remain in object storage; the final-video landing directory is separately managed by `TemporaryDirectory`. Reclaiming spool does not delete authoritative inputs or the published output.

```mermaid
sequenceDiagram
  autonumber
  participant W as Submit worker
  participant G as Local spool guard
  participant D as PostgreSQL
  participant C as Adapter and supplier group
  W->>G: Open canonical directory and acquire exclusive lock
  G-->>W: Private owner marker and verified directory identity
  W->>D: Recheck live claim before input writes and paid call
  W->>C: Start render with inherited guard descriptor
  C->>G: Record process group before supplier work
  W->>D: Commit completed or definitive failed outcome
  W->>G: Reacquire guard and prove local writers absent
  W->>D: Prove exact terminal ownership in short transaction
  W->>G: After SQL ends delete payload then marker and empty directories
```

| Steps | Pinned source and symbol | Follow this proof and its purpose |
| --- | --- | --- |
| 1–2 | [_open_spool](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L1309), [SpoolGuard](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_spool.py#L124) | Root + operation + render derive the path. `.spool-owner.json` binds Job/run/submission/generation/render/attempt and Linux process scope. A nonempty unmarked directory cannot be adopted. |
| 3 | [_spool_owned](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L1185) | Recheck current directory and database claim before each parent write. Loss of authority stops before the paid supplier call. |
| 4–5 | [subprocess guard transfer](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_subprocess.py#L120), [record_adapter_process](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_spool.py#L240) | Child inherits the lock FD and records its process group before work. Parent death does not release a surviving child's lock. |
| 6–8 | [execution finally](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L1463), [cleanup_video_spool](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L1276) | Local guard first; then exact terminal generation/render/attempt and no live lease. Recoverable, staged, stale or uncertain work remains intact. |
| 9 | [SpoolGuard.remove](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_spool.py#L217), [finish_owned](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_spool.py#L258) | Descriptor-relative, symlink-resistant removal happens outside SQL. Marker last preserves attribution after partial deletion; actual thread work must finish before releasing the guard. |

There are two independent questions before deletion: **is this exact business attempt finished, and can a local process still write?** Terminal proof checks the existing Job/Workflow/Operation/Submission/reservation/attempt relationships, matching terminal states and dispatch status. A missing join alone is insufficient: absent-owner cleanup additionally requires the original Job and Operation to be absent and the durable matching attempt locator to remain. Local proof requires the same Linux boot/PID namespace and an absent process group. Lease expiry alone answers neither question.

A staged URL with a transient download/upload problem remains `confirmation_pending`. Recovery repeats the existing result download/publication, never the paid render. When that recovery commits a terminal result, its finally block derives the original spool path from the configured root and IDs, then uses the same cleanup proof. A persisted path string is not deletion authority. Cleanup failure preserves the original business outcome and error; partial deletion retries do not reserve Tokens or purchase another render.

Each submit process also starts a local maintenance task through [submit_startup](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/worker.py#L201). It scans at most 100 entries per iteration, resumes past invalid entries and waits 60 seconds. Queue-wide cron deduplication would miss other replicas' local disks. Shutdown waits for dispatched filesystem work before closing resources. These are scheduling bounds, not measured throughput or disk-headroom guarantees. Inspect bytes, inodes and safe `video_spool_cleanup_summary` counters: `scanned`, `cleaned`, `deferred`, `failed`.

Automatic cleanup supports Linux local filesystems with coherent locks and descriptor-safe deletion; the supplier must remain in the owned process group. Network/multi-host mounts, foreign boot/PID markers, malformed or nonempty unmarked historical directories and unknown ownership are retained. Empty unmarked crash residue can be reclaimed. Raw local media/scripts/JSON have no post-terminal retention or extra archive promise; rolling code back cannot reconstruct deleted copies. Historical offline cleanup requires draining the owning workers, excluding supplier writers and recoverable operations, and authorization for the exact verified scope. See [production recovery](/deploy/production#video-spool-recovery) and the [storage operations contract](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/documents/ASSET_STORAGE_OPERATIONS.md#L519).

## Preview and accepted commercial state

The current video form obtains and confirms `POST /v1/video-billing/preview` before submission. Video uses the selected model and resolution’s stored rate and mode rule rather than a single Feature flat price. References require measured duration of 15–120 seconds; script per-second pricing counts UTF-16 units, while per-task pricing uses configured fixed seconds. Personal discounts apply once, with the shared 10-Token floor.

Admission recalculates before reservation and rejects changed amount/model acknowledgements as `VIDEO_PRICE_CHANGED`. It freezes `video_time_v1` source identity, model, resolution, configuration and price; accepted replay and an eligible explicit retry retain those facts after live configuration changes. Ordinary failed local rendering remains terminal and is never automatically repurchased. Read the [fee chain](/reference/flows/video-billing-flow) for source navigation, reconfirmation versus unknown-receipt replay, and accounting examples.

Aspect ratio is an independent rendering choice. Script and same-style modes support `9:16`, `16:9`, `3:4`, `4:3` and `21:9`. The worker reads accepted `aspect_ratio` from public input, defaults to `9:16` and sends `video_aspect_ratio`. It takes `video_resolution` from the `video_time_v1` commercial snapshot. Both rendering paths use these pipeline settings. The commercial calculation depends on the model, resolution, billing rule and source. [_build_render_request](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py#L620)

The subprocess reports its installed `jinqiu_e2e` `runtime_version` when knowable. Keep absent values unknown and correlate with image/private-source provenance; backend commit alone cannot identify every rebuilt private pipeline. Source: [runtime_version](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_jinqiu_adapter.py#L46).

---

Source evidence · backend `9f0b9376`: [app/core/models.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/models.py) · [app/workflows/video_template_rules.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/video_template_rules.py) · [app/workflows/workflow_admission.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_admission.py) · [app/workflows/submissions/workflow_local_video_submission.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/submissions/workflow_local_video_submission.py) · [app/conversion/video_jinqiu_adapter.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_jinqiu_adapter.py).
