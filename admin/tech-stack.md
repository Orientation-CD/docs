# Administration implementation

Studio Control is part of the Python backend. FastAPI/Starlette handle routing, signed sessions and forms; Jinja templates render HTML; the shared CSS and vanilla JavaScript add live search, partial refreshes, dialogs, graph layout and mutation feedback. There is no separate React application or administrator JWT API.

## Ownership

| Location in backend | Responsibility |
| --- | --- |
| `app/admin` | Domain handlers, authorization, cache and view projections |
| `app/templates/admin` | Page templates, partials, navigation and bilingual presentation |
| `app/templates/admin/concept_base.html` | Billing/ThreeVjia page shell, desktop/mobile navigation and shared script loading |
| `app/static/admin.js`, `admin.css` | Browser interactions and shared layout |
| `app/static/admin-billing.js`, `admin-billing-payments.js`, `admin-three-vjia.js` | Domain form bindings, filter presentation and tab/activation controls |
| `app/static/admin-language.js` | Browser language selection |
| `app/identity/admin_sessions.py` | Single active Redis session per admin |

Admin HTML routes are excluded from public OpenAPI. They are authenticated browser contracts; the internal marketing JSON and performance live JSON are not customer API endpoints. Form mutations verify CSRF and business constraints, and configuration changes use versions/generations to reject stale writes.

Lists use bounded server-side pagination/search. Partial updates must preserve form/search/scroll context and accessible status messages. When modifying these interactions in the backend, follow its browser-test policy; a Git push alone does not update a running preview.

The backend exposes `/admin/configuration/export` for an authorized deployment snapshot. Configuration import/export is broader than prompt archive replacement and must preserve secrets/compatibility boundaries. Keep the canonical tooling documentation in the backend; the docs site itself is a separate VitePress project.

## Read a bound form through to persistence

The billing and ThreeVjia pages extend [concept_base.html:1](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/concept_base.html#L1), with dedicated styles and domain JavaScript. They still load shared `admin.js` and `admin-language.js`. The shell provides a desktop sidebar and a mobile Menu disclosure; this is the same server application and session boundary.

For a billing change, start at [billing.html:3](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/billing.html#L3), follow its `_billing_form_contracts.html` macro to the original form action/fields, and then follow that action to `app/admin/billing.py`. The browser's yuan editor updates the original hidden integer-fen input. Shared async handling posts the form and refreshes the confirmed server representation; the domain binding receives `admin:mutation-confirmed` to update summaries and Cancel baselines while preserving newer drafts. Plan permissions use their own request/state check. [Billing tutorial](/admin/billing)

For ThreeVjia, tabs merely hide/show regions of one form. [admin-three-vjia.js:60](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-three-vjia.js#L60) retains the active release for connection saves and asks for confirmation on version activation. Both operations reach the existing activation handler with generation and credential revision. [ThreeVjia tutorial](/admin/three-vjia)

## SDK activation has a prepare/commit boundary

[admin_activate_three_vjia_sdk](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py) first authenticates and checks CSRF, then prepares the release contract and account installation without retaining a database session checkout across catalog/storage/Redis work. It checks displayed configuration generation and credential revision, takes the release/configuration locks for short database activation, rechecks admin and commits. `SDK_CONFIGURATION_CHANGED` requires reload/reconciliation. The post-commit process notification is a prewarm hint: its failure cannot turn a committed activation into a failed save. Keep browser controls and backend generation checks together when changing this UI.

---

Source evidence · backend `9f0b9376`: [app/admin/__init__.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/__init__.py) · [app/admin/dependencies.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/dependencies.py) · [app/core/configuration/config_export.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/configuration/config_export.py).
