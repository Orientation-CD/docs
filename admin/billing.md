# Billing, Feature access and orders

Open **Billing & Tokens** at `/admin/billing` to change future product sales and inspect payments. Its five tabs are **Feature pricing**, **Memberships & access**, **Token packages**, **Payment history** and **Payment channels**. Subscription/package prices are entered in **yuan**; the form submits integer **fen** (`19.90` yuan → `1990`). Task charges and video rates use Tokens, a different unit.

Start with one change: edit a product, save it, and verify the server-confirmed summary before moving to access settings. Commercial edits do not rewrite accepted task snapshots or an already purchased subscription's numeric benefits. Personal purchases do not fund enterprise pools; use [Workspaces](/admin/workspaces) for that ledger.

## From an edit to a confirmed value

The backend renders forms, then JavaScript arranges them into categories, cards and inline editors. The handler remains responsible for authorization, validation and persistence. A browser showing an edited value does not mean it has been saved.

```mermaid
sequenceDiagram
  participant A as Administrator
  participant B as Browser bindings
  participant H as Admin handler
  participant D as Database
  A->>H: 1. GET /admin/billing with admin session
  H->>D: 2. Read products and filtered payments
  H-->>B: 3. Render forms, CSRF and applicable version/state fields
  A->>B: 4. Edit yuan, Tokens or product settings
  B->>H: 5. POST original action and fields with CSRF
  H->>D: 6. Validate, lock where required and commit
  H-->>B: 7. Return success and refresh confirmed server form
  B-->>A: 8. Update summary and Cancel baseline
  Note over A,H: Plan access has its own Save access request
```

| Step | Read in the pinned backend | What to check |
| --- | --- | --- |
| 1–3 | [admin_billing:74](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L74) · [billing.html:1](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/billing.html#L1) | Server data enters five live tab panels |
| 4–5 | [currency binding:18](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L18) · [native form contracts:3](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/_billing_form_contracts.html#L3) | Yuan becomes the original `price_fen`/`list_price_fen`; action and CSRF stay on the form |
| 6 | [save plan:649](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L649) · [save access:782](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L782) | Product fields and live access are separate transactions |
| 7–8 | [confirmed mutation binding:285](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L285) | Confirmed values refresh summaries and Cancel; a newer draft is preserved |

An ordinary failed save leaves a draft to correct. If the response is lost or confirmation cannot be refreshed, reload and inspect the saved product before resubmitting. **Cancel** restores the last confirmed values, which can differ from the first page load. Removal requires confirmation and uses the existing remove action while retaining historical order identities.

## Features and plans

In **Feature pricing**, select the design/creation/report category and expand a row; only one Feature editor opens at a time. Advanced settings hold its stable key, Workflow mapping and applicable image-role fields; the row also carries display name, Token charge and active state. Create/configure a Feature before activating it: activation requires an executable Workflow. Select its node model in [Workflows](/admin/workflows). The video row displays **By video rules** and opens the dedicated configuration below.

In **Memberships & access**, monthly cards come first; open **More periods** for quarterly/yearly offerings. Plans distinguish standard/premium tiers and fixed intervals, list/sale price, token grant and personal-task discount. The backend permits only a monthly standard plan. Save a new plan before editing access, because access is attached to its saved UUID.

Expand the plan's access section, select individual Features or a category checkbox, then use **Save access**. Group counts and the overall selected/total count describe selectable Feature rows; unknown/unavailable grants remain listed separately. Saving submits `allowed_features`, `displayed_features` and `permission_state`. The handler locks affected Feature authorities, rechecks the plan and displayed state, then replaces the displayed portion while retaining grants outside it. Collapsing the section does not clear access. [Grouping UI:206](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L206) · [permission transaction:813](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L813)

Access changes apply immediately to all subscribers; they do not activate the product entry. Purchased financial benefits remain separate snapshots. For `409 SUBSCRIPTION_PERMISSIONS_STALE` or `ADMIN_CONFIGURATION_RETRY_REQUIRED`, reload the current plan and compare selections before saving again. `422 SUBSCRIPTION_FEATURE_INVALID` means the request selected a key outside its displayed set. Price validation is separate: list price below sale price returns `422 LIST_PRICE_BELOW_PRICE`; a conflicting tier/interval/code returns `SUBSCRIPTION_PLAN_CONFLICT`. An access-save success does not confirm a price save.

In **Token packages**, edit base and bonus amounts; the server derives the total grant. Deactivation/removal controls future checkout while retaining historical orders and already purchased benefits.

## Payment evidence

In **Payment history**, search by keyword and filter channel (`app`, `jsapi`, `douyin`), mock/live, status and purchase kind. Active-filter chips clear one selection; **Reset** clears the query and all four filters. Search, Enter, chip removal and Reset perform the ordinary GET search. The table shows order/transaction identity, user, purchase kind, amount in yuan, grant, status and creation/payment times. Pagination keeps the chosen filters.

Reconciliation is a separate, explicit action: click the old-pending-payment control to POST with CSRF, queue applicable provider checks and read asynchronous progress. It does not mark orders paid directly. The shared browser controller owns this request and its progress/failure/retry handling; the payment-specific script only arranges filters. A queue/progress error calls for checking the displayed result and retrying through that control. A client SDK success callback is not settlement evidence; follow the [payment chain](/reference/flows/payment-flow).

Read [_billing_payments.html:1](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/_billing_payments.html#L1), [filter bindings:10](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing-payments.js#L10), [queue handler:232](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L232) and [progress handler:330](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L330) in that order. The browser regression [search/action boundary:216](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_admin_payments_layout_browser.py#L216) verifies that normal search interactions do not submit reconciliation.

## Douyin trade settings and refunds

The **Payment channels** trade form stores a shared HTTPS image and subscription/Token mappings with service type **702** and platform tag groups. It uses a configuration version; choose real official tags for live mode instead of reusing mock labels. Credentials and callback origins are deployment settings, not public form values. See [Douyin payments](/reference/douyin-payment).

The backend retains full-refund APIs, callbacks and compensation, while Mini Program refund-application entry points remain closed at this baseline. The admin shows Douyin refund anomalies but has **no ordinary approval queue or exception-resolution button**. WeChat refund query recovery and associated subscription reclamation have documented gaps. Do not describe anomaly display or mock success as a completed refund operating process; use the pinned refund contract and [REST API](/reference/rest-api).

## Configure a rate for each video model and resolution

The video billing form groups sellable resolutions by model. A pair has its own availability and integer Tokens per second. Default reads that pair’s factory amount. Custom accepts a positive safe integer. Disabling a pair removes its stored rate on save. `Doubao-Seedance-2.0-mini / 480p` stays enabled and can have a custom rate. Set script characters per second and all three mode rules (`script`, `reference_template`, `reference_upload`). Supply positive `fixed_seconds` for `per_task` and leave it null for `per_second`. [app/workflows/operations/video/video_pricing_matrix.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/operations/video/video_pricing_matrix.py) · [build_video_rates](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/video_billing.py#L88) · [admin_save_video_billing](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/video_billing.py#L123)

Save includes the displayed `configuration_version`. The backend validates the rules, acquires the video Feature authority lock, replaces rates and mode rules in one transaction, and increments the version. Reload before applying a stale edit after 409 `VIDEO_BILLING_CONFIGURATION_STALE`. Invalid pairs or rules return 422 `VIDEO_BILLING_CONFIGURATION_INVALID`. Accepted snapshots retain their model, resolution and amount. [Customer fee chain](/reference/flows/video-billing-flow)

Migration moves existing rates to `480p`, keeps custom amounts and refreshes default rows from their factory values. It switches the primary key to `(model_key, resolution)` and seeds additional sellable pairs where the pricing configuration exists. A follow-up removes the transitional SQL default, requiring writes to name a resolution. `MiniMax-H3` has only `768p` and `2k` pairs. `Seedance-2.5-重制增强` has factory prices but the migration leaves it unseeded. Its `480p` row would expose a new key to older readers with a five-model allowlist. Verify renderer support and client adoption before enabling it. [migrations/versions/c9e4a7f1b820_add_video_rate_resolution_key.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/c9e4a7f1b820_add_video_rate_resolution_key.py) · [migrations/versions/d7e1f4a9c305_drop_video_rate_resolution_default.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/d7e1f4a9c305_drop_video_rate_resolution_default.py)

The downgrade check fails before changing the database if a non-`480p` rate or a model outside the old vocabulary remains. Check application image and schema compatibility before planning recovery.

---

Source evidence · backend `9f0b9376`: [app/admin/billing.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py) · [app/templates/admin/billing.html](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/billing.html) · [documents/PAYMENT_REFUNDS.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/documents/PAYMENT_REFUNDS.md).
