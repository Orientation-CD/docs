# Floor plans and the shared ThreeVjia SDK

Start with one example: a member saves a supplier Work, submits an image render, then opens its result from Plans. Three different boundaries matter: **opening the editor is free**, **supplier save registers local ownership**, and **paid rendering is a platform Workflow**. [Frontend entry](/frontend/floor-plans) explains the native handoff; [the endpoint guide](/reference/flows/floor-plan-flow) follows each API.

## A release is an integration contract

The active `ThreeVjiaSDKConfiguration` selects a `ThreeVjiaRelease` and exact contract digest. `current_editor_model` reports available only when there is exactly one configuration, its release is `AVAILABLE`, and its digest matches. `prepare_editor_entry` verifies the required operations, probes supplier login outside a database transaction, then locks and rereads configuration, Feature and user/project authority. If the fingerprint changed, it refuses the URL rather than mixing releases.

`account_identity` selects the renewable account-credential service; existing encrypted API-key configuration remains a supported credential branch. Supplier credentials stay behind the platform boundary. Short-lived editor aliases/cookies use Redis scopes containing user, configuration and credential generation. Those aliases are different from the independent platform auth pair handed to H5. The SDK configuration is not a model in the generic Provider catalog. Historical frozen executions retain their exact release; they never silently select the latest release.

Sources: [current_editor_model](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/editor_entry.py#L38) · [prepare_editor_entry](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/editor_entry.py#L183) · [AccountCredentials](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/account_credentials.py#L95) · [sdk_render_execution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_sdk_execution.py#L60).

## Cached SDK bindings still require authority {#sdk-binding-cache}

An accepted execution keeps its exact release ID and contract digest. When that contract is warm, `sdk_contract` calls `ReleaseLoader.load_cached_binding` rather than repeating the cold lookup. Before returning a private deep copy, the loader calls back into `_authorize_cached_binding`: take the shared release advisory lock, read the current database row `FOR SHARE` and require `AVAILABLE` plus the exact digest and matching release signatures. A cached contract cannot resurrect a retiring or deleted release.

This path uses the current database manifest identity for the authorized binding. An explicit `load_entry` still verifies the manifest carried by that entry. Normal warm binding consumption uses one release read/database checkout; a cold load needs two. If registration or legacy signature completion is needed, `_finish_registration` commits to release shared authority before opening a separate writer transaction. It does not upgrade the shared lock in place.

Read [sdk_contract and cached-binding authorization](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/runtime.py#L149) with [ReleaseLoader.load_cached_binding](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/contract.py#L620). The [database authority tests](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_three_vjia_runtime_postgres.py#L119) cover the warm/cold read counts, current-manifest binding and retirement races. Cache reuse changes the amount of lookup work; the release and credential identity checks remain part of each authorized consumption.

## What SQL stores and what remains remote

| Object | Durable evidence |
| --- | --- |
| `FloorPlanWork` | Configuration/group identity, original user, workspace, project, management-write and deletion fences |
| Supplier Work | Live name, cover and layout ID; normal listing reads metadata rather than maintaining a local mirror |
| `DesignJob` / Workflow run | User, current project, Work association, frozen inputs/configuration, reservation and execution state |
| Input `Document` + primary `Image` | Versioned private JSON request and verified before image, pinned to this execution |
| Output `Image` Assets | Persisted result identity and metadata used by normal history/download/viewing paths |

There is no persistent editor Session resource to create or renew. A platform authentication session may be created for `bootstrap_auth`; that is the normal access/refresh session, not an editor Work. `group_id` is opaque and paired with the SDK configuration ID, not globally interchangeable with a Workflow UUID.

Sources: [FloorPlanWork](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/persistence/db_models.py#L2376) · [WorkIdentity](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/ownership.py#L15) · [finish_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L78).

## Follow save and paid render separately {#render-entry-save}

Clicking the editor toolbar's render entry starts one save intent tied to the current layout container and scene epoch. The serializer first captures layout JSON, customer/form fields, wireframe data and both images. It then opens render settings while uploads and supplier layout/group saves continue. The settings page shows saving; opening it does not establish that the Work is saved or permit paid submission.

```mermaid
sequenceDiagram
  autonumber
  participant H as H5 editor bridge
  participant G as Gateway and Work registry
  participant S as Supplier SDK
  participant A as Workflow admission
  participant D as SQL and object storage
  participant W as Workflow workers
  H->>H: Capture this layout JSON and images
  H->>H: Open render settings with save pending
  H->>G: Upload captured files and save layout
  G->>S: Forward original supplier requests
  S-->>G: Confirm layout save receipt
  G-->>H: Return layout ID
  H->>G: Save associated group
  G->>S: Check authority and forward original group save
  S-->>G: Return group receipt
  G->>D: Bind proven configuration group user and project
  G-->>H: Return receipt and local registration result
  H->>H: Confirm full save then saved and ready
  H->>A: Import before image with stable key
  A->>D: Verify versioned primary Image
  H->>A: Submit Workflow with JSON and Image
  A->>S: Resolve real group and scheme association
  A->>D: Freeze JSON version SDK binding and reservation
  A-->>H: Return accepted platform Workflow ID
  W->>S: Submit or query frozen SDK attempt
  W->>D: Persist result Assets and settle reservation
  H->>A: Read Workflow result
```

| Steps | Source to read | Checkpoint and purpose |
| --- | --- | --- |
| 1–2 | [toolbar entry](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L112) · [capture before navigation](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L230) · [renderPrepared](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L207) | The intent owns the current container and scene epoch. Capture is complete before settings can change the scene; uploads and remote saves are still pending. |
| 3–6 | [original serializer](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L230) · [relay](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L278) | Upload the captured files and save the layout through scoped supplier transport. A confirmed layout ID alone does not establish group registration. |
| 7–11 | [prepare_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L50) · [finish_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L78) | Observe the original group save once and bind proven ownership. A receipt with registration unavailable is not permission to replay the remote save. |
| 12 | [finishRenderSave](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L126) · [assertRenderSaved](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L137) | Matching layout and confirmed group permit saved, then ready after 1.5 seconds. Only ready permits this intent to submit a render. |
| 13–14 | [import_before_asset](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/before_assets.py#L90) | Temporary cleanup ownership precedes download; image bytes and object version pass normal Asset completion. |
| 15–18 | [admit_workflow_job](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_admission.py#L3308) · [stage_render_document](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/rendering.py#L142) | Validate release and Work authority, freeze inputs and reserve tokens. An accepted ID does not mean supplier execution succeeded. |
| 19–20 | [sdk_render_execution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_sdk_execution.py#L60) · [ThreeVjiaRenderExecution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/operations/image/three_vjia_execution.py#L148) | Workers consume frozen release/input identities and use normal attempt, artifact and settlement machinery. |
| 21 | [work_workflows](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_works.py#L643) · [panorama_viewer_url](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/panorama.py#L38) | Authorized readers receive standard Workflow results or a fresh read-only panorama capability. |

The render-group effect waits for the same save flight and reuses its confirmed group. It does not start another group save after this intent fails. The bridge checks the container and epoch before applying late layout IDs, group receipts or uploaded-image updates, so an old completion cannot attach itself to a newly loaded scene. A version upgrade waits for this full save before its own fresh-save step. Read [render-group effect](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L140) and [beginUpgrade](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L342) with the [late-receipt tests](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_floor_plan_first_save_browser.py#L677).

### Recover a render-entry save {#render-save-recovery}

These states belong to the current H5 editing intent. They are separate from a persisted Workflow's provider attempt and from Work deletion progress. No separate platform save-task resource is created.

| State or outcome | What the bridge does | Safe next action |
| --- | --- | --- |
| saving | Shares the in-flight capture/upload/layout/group save; blocks paid submission | Wait. Closing offers Continue waiting or Leave page; leaving cannot guarantee completion. |
| saved → ready | Requires the confirmed layout and registered group; shows saved for 1.5 seconds, then restores price/member caption and the native disabled rules | Submit explicitly when ready and eligible. Server admission still decides permission and cost. |
| rejected before layout confirmation | Keeps a definite local/rejected failure visible | User may retry the save; transport does not automatically replay it. |
| rejected after confirmed layout, with `groupRun` retained | Keeps that layout ID and retries only the remaining group operation | Use Retry save rather than create another layout. |
| unknown layout write | Keeps submission blocked; an existing ID cannot prove that the latest content was saved | Check Plans → Editing and reopen the saved Work. Do not replay an uncertain write. |
| unknown group stage after confirmed layout | Check save result performs GET Work detail and matches group, layout, active deletion status and project if present | Only a complete match moves to saved; failure remains unknown. No layout or group save is replayed by this check. |

[renderSaveError](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L97) distinguishes unconfirmed writes from rejection; [renderSaveAction](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L158) implements user retry and read-only confirmation; [renderLeave](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L228) owns the leave prompt. Save errors also offer the existing native diagnostics entry. Outside the mini program, the notice asks the user to return and export diagnostics there. Sharing diagnostics does not clear uncertainty.

The button, keyboard handling and final [submit](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L582) guard this intent until ready, including fetch/XHR interception. H5 can still guide users to the store when a personal subscription is missing, pending, expired or lacks the Feature. Returning refreshes entitlement display and leaves submission to the user. See [barrier and recovery tests](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_floor_plan_first_save_browser.py#L547) and [membershipReason](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bootstrap.js#L172).

## Input and admission boundaries

`FloorPlanWorkflowCreate` carries `type`, workspace, optional project, name, `render_mode`, one `kind:json, role:render_request` input and one `kind:asset, role:primary, port:images` input. `floor_plan_render` maps to image and `floor_plan_panorama` to panorama; mismatches fail. The supplier request JSON is opaque to generic workflow logic, but its release version and association are checked. Old single-JSON bodies are parsed only to recover a matching prior receipt; they cannot create new jobs.

The H5 bridge first imports the before image, then posts the exact frozen body with `Idempotency-Key` and `X-Editor-Version`. Admission checks the release version and current execution fingerprint, resolves the real supplier group, checks registered Work scope, and stores a private versioned request Document. The final short transaction rechecks project/Work authority, reserves tokens and records the Work association. External supplier HTTP is not performed while holding those final database locks. Unused staged input Documents retain normal temporary cleanup ownership.

Sources: [FloorPlanWorkflowCreate](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/models.py#L711) · [dispatchStored](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L621) · [resolve_render_scheme](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/rendering.py#L96).

## Gateway transport is not a second render engine

The gateway selects the exact release/service origin and preserves ordinary supplier path/query bytes. Unknown ordinary paths within that selected service remain forwardable. It intercepts known paid render/history signatures, normalizes quote replies from platform Feature metadata, and fences group saves, updates and removals. All nine declared HTTP methods enter this same boundary; declaration alone does not make every supplier operation valid.

The gateway around `ThreeVjiaSDK.forward` strips or substitutes sensitive headers and returns bounded receipts without following redirects. Gateway authentication cache misses are recoverable auth failures, not evidence that a previous remote write failed. A confirmed original save or removal must not be repeated merely because local response handling failed.

Sources: [relay](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L278) · [forward](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/sdk.py#L282) · [selected_contract](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/sdk_binding.py#L24).

### Request clients borrow a process connection pool {#gateway-connection-pool}

The API lifespan owns one `AsyncHTTPTransport`. Each `gateway_client(request)` creates an independent `AsyncClient` around a borrowed wrapper; the shared object is the connection pool. Cookies, Authorization and default headers remain local to each request client. This also applies to the scoped upload/Work services using that dependency. The SDK runtime's own client is a separate resource.

| Order | Source | Ownership and boundary |
| --- | --- | --- |
| 1. Start the API process | [lifespan](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py#L197) | Create the transport with `max_connections=None` and `max_keepalive_connections=20`: no aggregate active-connection cap, at most 20 idle keepalive connections. |
| 2. Enter a request | [gateway_client](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L131) | Create a fresh client with a 30-second timeout, redirects disabled and environment proxy trust disabled. |
| 3. Send upstream | [_BorrowedGatewayTransport](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L120) | Reuse TCP connections without sharing the client cookie jar or credentials; `gateway_upstream_headers` measures this transport boundary. |
| 4. Close resources | [lifespan cleanup](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py#L205) | Dependency exit closes the request client; the API lifespan alone closes the underlying shared transport. |

A failed or cancelled request does not retry the write or close the shared pool. The [TCP reuse and isolation test](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_floor_plan_gateway.py#L418) uses sequential and concurrent requests with separate credentials; the [failure/cancellation test](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_floor_plan_gateway.py#L491) verifies that the next request can still use the pool. Reuse does not change the service-origin restrictions or make an ambiguous remote save safe to replay.

## Move, delete and panorama have distinct semantics

Move is one platform transaction: `move_group` checks expected source, owns admission locks, validates every related execution and both projects, then moves the Work and associated jobs together. It sends no supplier move request.

Deletion first persists a claim and waits for in-flight management writes. Recovery dispatches supplier removal at most once per durable claim, then confirms through metadata reads and delegates normal job/asset cleanup. After 120 seconds, an uncertain dispatched claim enters `supplier_unconfirmed`; manual confirmation performs one read under the original claim. Local ownership becomes an identity-free tombstone only after supplier absence and related job cleanup are established. Redis wake failure does not erase the durable claim.

Panorama viewing checks readable Workflow scope and panorama mode, loads the current exact release's complete viewer files, then rechecks read authority before optional bootstrap auth commits. View access is separate from author-only editing and does not submit another render.

Sources: [move_group](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_move.py#L73) · [resume_group_deletion](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_recovery.py#L243) · [finalize_group](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_recovery.py#L121) · [panorama_viewer_url](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/panorama.py#L38).
