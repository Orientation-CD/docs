# Studio Control administration

Studio Control is the server-rendered administration website at the API origin's `/admin`. It manages customer operations, commercial configuration and execution models. Its browser session and CSRF controls are separate from customer bearer authentication.

## Current navigation

| Menu | Use it for |
| --- | --- |
| [Overview](/admin/dashboard) | Business summary, action center and Jobs needing attention |
| [Users](/admin/users) / [Workspaces](/admin/workspaces) | Account lifecycle, owned-space allowances, seats and audited balances |
| [Billing & Tokens](/admin/billing) / [Campaigns](/admin/campaigns) | Feature prices/access, subscription/packages, payments and future rewards |
| [Marketing data](/admin/marketing) / [Finance](/admin/finance) | Customer funnel evidence and monthly costs/results |
| [Performance](/admin/performance) / [Jobs](/admin/design-jobs) | Runtime pressure, task families, diagnostics and bounded interventions |
| [Assets](/admin/assets) / [Legal Documents](/admin/legal-documents) | Authorized file discovery and immutable legal publication |
| [Prompts](/admin/prompts) | Editable instructions, variables and complete-library import/export |
| [ThreeVjia management](/admin/three-vjia) | Connection, immutable releases, activation generations and process loading evidence |
| [Model Providers](/admin/providers) / [Workflows](/admin/workflows) | Protocol connections, model modalities and per-Workflow node selection |

## Bring a product online

Configure its provider connection and model, declare compatible input/output types, select the model on the Workflow node, then configure the Feature and subscription permissions. Confirm current legal documents and storage delivery before customer acceptance. Product activation is distinct from creating a provider row.

Most forms update the affected portion of the page and report success/conflict without losing the current list context. Reload on a configuration-version conflict before reapplying a change. Do not repeatedly submit a non-idempotent adjustment after an uncertain response without inspecting the resulting balance/ledger.

In [Billing & Tokens](/admin/billing), use the five tabs for Feature pricing, Memberships & access, Token packages, Payment history and Payment channels. Price editors show yuan while submitting integer fen. Save product changes and plan access separately; payment search and reconciliation are also separate actions. Follow the tutorial to distinguish an edited browser value from a confirmed save.

English/Chinese selection uses the `admin_language` browser cookie. There is no current Report Templates editor; see the [migration note](/admin/report-templates). Start with [administrator setup](/admin/getting-started).

## Choose the execution configuration family

Ordinary model-backed Workflows use provider connections and node model selection. Floor-plan rendering and shared ThreeVjia image features use **ThreeVjia management** at `/admin/three-vjia-sdk` and SDK configuration IDs. Activate a verified uploaded release and its bound supplier account before enabling these Features. The connection, release and loading tabs retain one revision-checked form; saving connection settings keeps the current active release, while first activation can select the latest published release. Loading evidence describes the current process, with fleet synchronization explicitly unknown. See [ThreeVjia management](/admin/three-vjia). Video uses dedicated [billing rules](/admin/billing), rather than an ordinary fixed Feature price.

---

Source evidence · backend `9f0b9376`: [app/templates/admin/base.html](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/base.html) · [app/admin/__init__.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/__init__.py).
