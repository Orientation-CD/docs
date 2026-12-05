# ThreeVjia management

Open **ThreeVjia management** at `/admin/three-vjia-sdk`. This live backend page connects a supplier account to a published, immutable SDK release. A **release** identifies the uploaded code and its contract hashes; a **configuration** binds that release to account credentials, timeout and a configuration generation. Ordinary [provider models](/admin/providers) do not activate this path.

The three tabs are **Connection**, **Releases** and **Loading status**. They organize one revision-checked configuration form, rather than three independent save APIs. Administrator session and CSRF authentication apply; a customer's bearer token cannot activate a release. If no configuration exists, the page reports that migration is pending and does not create or migrate it.

## Save a connection or activate a release

1. In **Connection**, install a verified access/refresh token pair belonging to the original supplier account and set the request timeout. Empty token fields preserve the configured values; the Show/Hide controls only reveal what you typed. **Cancel changes** resets the form and hides the inputs again. Use the authorized [publication runbook](/deploy/sae-deployment) for the account and uploaded release prerequisites.
2. Use **Save configuration** for connection changes. The browser submits the current active release ID, even if a different release was selected elsewhere in the form. It does not silently choose the latest release. When no release has ever been activated, the first save also resolves and activates the latest published release, as the page warns. Existing release availability and contract validation still apply.
3. To change versions, open **Releases**, choose an AVAILABLE retained release or **Latest published version (refresh)**, and use **Refresh and activate**. Confirm the activation dialog. A retained release's **Select release** button only changes the selection; it does not activate anything by itself. Any connection fields already entered in this same form are submitted with the activation.
4. After the redirect, inspect the active release and configuration revision, then inspect **Loading status**. Database activation and process loading are separate observations.

The page reads published objects from OSS; it does not upload files. Upload complete immutable objects before publishing their index. Uploading H5 or editing `versions.json` alone does not activate the database configuration. Selecting a retained version changes future calls after activation; accepted work and in-flight requests retain their frozen release. See the [floor-plan runtime](/backend/floor-plans) for how calls use it.

## Follow the activation boundary

Both connection save and release activation POST to `/admin/three-vjia-sdk/{configuration_id}/activate`. The form carries `csrf_token`, `expected_generation`, `expected_credential_revision`, `release_id`, token inputs and `request_timeout_seconds`. The hidden generation records which configuration the administrator actually read. It prevents a stale page from overwriting a concurrent administrator's change.

```mermaid
sequenceDiagram
  participant A as Administrator
  participant B as Browser
  participant H as Admin handler
  participant R as Release and account runtime
  participant D as Database
  A->>H: 1. GET configuration and loading evidence
  H-->>B: 2. Render generation and credential revision
  A->>B: 3. Save connection or confirm release activation
  B->>H: 4. POST one form with session, CSRF and revisions
  H->>R: 5. Resolve release and prepare contract/account
  Note over H,R: Catalog, storage and Redis work outside short SQL locks
  H->>D: 6. Lock release/configuration, recheck admin and revisions
  alt Release and revisions still match
    H->>D: 7. Commit activation and optional credential replacement
    H->>R: 8. Notify processes as a prewarm hint
    H-->>B: 9. Redirect and show DB revision and this process evidence
  else Concurrent edit or unavailable release
    H-->>B: 7. Reject and reload to reconcile before retry
  end
```

| Step | Pinned code | Reading question |
| --- | --- | --- |
| 1–2 | [admin_three_vjia_sdk:39](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L39) · [form:24](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/three_vjia_sdk.html#L24) | Which values come from the DB, and which come from the current runtime? |
| 3–4 | [submit binding:60](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-three-vjia.js#L60) | Why does connection save keep `data-active-release`, while activation asks for confirmation? |
| 5 | [admin_activate_three_vjia_sdk:153](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L153) | Where is the read transaction released before network preparation? |
| 6–7 | [activate_sdk_configuration:70](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L70) | Why recheck AVAILABLE state, contract/manifest hashes, configuration generation and account identity under locks? |
| 8–9 | [post-commit notification:264](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L264) · [loading panel:54](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/three_vjia_sdk.html#L54) | Why can a committed activation coexist with pending process synchronization? |

The short transaction shares the release lock with retirement, checks the exact published hashes, and then checks configuration generation. Credential replacement also checks credential revision, original account identity and refresh-attempt ownership. A changed activation increments configuration generation. Repeating an unchanged valid activation can return **Already current**. The post-commit prewarm notification is best effort: failure is logged and cannot undo or misreport the committed activation.

## Interpret errors and loading evidence

| Result | Meaning and recovery |
| --- | --- |
| `409 SDK_CONFIGURATION_CHANGED` | Configuration, credentials or concurrent lock state changed. Reload, compare the active release and revision, then reapply the intended edit. Do not retry an old hidden generation blindly. |
| `409/503 SDK_RELEASE_UNAVAILABLE` | The requested release or its contract is not currently usable. Check publication, AVAILABLE state and hashes before selecting it again; displaying the old active ID does not bypass this check. |
| `SDK_ACCOUNT_AUTH_REQUIRED`, `SDK_ACCOUNT_CREDENTIALS_REJECTED`, `SDK_ACCOUNT_IDENTITY_UNVERIFIED` | Account preparation could not establish acceptable same-account credentials. Follow account recovery with a verified pair; do not switch identities to bypass the error. An unavailable identity service can produce 503. |
| `503 SDK_ACCOUNT_UNAVAILABLE` or a lost response | Inspect the current configuration before retrying; coordinate with the account/runtime recovery procedure. An ambiguous refresh must not replay the old refresh token. |

**Loading status** exposes the current serving process's `local_load_status`, configuration bindings and raw evidence alongside database release/hash/revision. The page explicitly says **Fleet synchronization is unknown**. A database success banner is not proof that every API/worker instance has loaded the release. Use the deployment verification procedure for the other processes. Calls already in progress keep their captured release.

Automatic token renewal has one account owner and persists encrypted successor credentials before publishing them ready. If a dispatched refresh has an uncertain outcome, reinstall a verified same-account pair through the runbook rather than replaying the old token. Credential renewal does not upgrade the H5 release.

For a source-reading exercise, compare [test_sdk_tabs_credentials_and_existing_activation_payload:47](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_admin_sdk_layout_browser.py#L47) with [test_sdk_connection_retains_active_release_even_when_not_available:453](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_three_vjia_sdk_admin.py#L453). Identify the submitted release ID, then locate the backend's independent availability check. These tests establish UI/request boundaries, not live supplier acceptance.
