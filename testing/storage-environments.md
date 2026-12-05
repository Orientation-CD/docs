# Storage and Test Environments

Select storage according to the boundary being changed. MinIO validates local S3-compatible behavior; Alibaba OSS adds real signing, endpoint, CORS and provider-boundary evidence. Neither choice alone proves a real payment or model-provider acceptance.

## Session isolation comes first

Use an owner-selected API port and a dedicated Compose project. Check the API port, derived MinIO ports, running/stopped containers and volumes before invoking any stack or runner. Set the values once:

```bash
export DEV_TEST_PORT='<owner-selected API port>'
export DEV_TEST_PROJECT="yuanzhu-${DEV_TEST_PORT}"
```

MinIO API/console ports are API + 21504 / + 43008. Do not silently replace a conflicting stack or choose a different port. Private `jinqiuai` image builds need an authorized SSH agent even for otherwise mocked scenarios. See [local development](/deploy/local-stack).

## Configuration layers

| Layer | Meaning |
| --- | --- |
| `--port`, `--project`, `--storage`, login-mode flags, `--secret` | Select launcher topology and validated input profile |
| Selected ignored dotenv file | Shared settings/credentials and Compose interpolation input; not shell code |
| Generated `STACK_*` values and explicit Compose `environment:` | Derived host/container topology; explicit mappings override service `env_file` values |
| Service `env_file` | Application environment not overridden by explicit mappings |
| `Settings` environment / working-directory `.env` / code defaults | Application loading order; normal images exclude the repository's `.env` |

Inspect the running container's resolved settings rather than inferring them from an edited host file. A sanitized `docker compose ... config --quiet` validates expansion; full rendered config may expose secrets and must not be pasted into public logs.

## Separate local profiles

Create ignored `.env.minio-test` and `.env.oss-test` profiles with restricted permissions. Include only the required application/Admin/cloud-import values and selected storage/login credentials. Use placeholders in shared documentation.

MinIO mode derives an internal service endpoint and a browser-visible public host/port. OSS mode requires the bucket/region/access credentials and public HTTPS S3-compatible endpoint; a local machine cannot reach an `-internal.aliyuncs.com` VPC address. Do not substitute a CDN host for a signed upload endpoint. The direct-upload protocol is multipart **POST**, followed by completion verification.

A retained manual stack imports product configuration only with the guarded fresh-volume `--import-cloud-config` flow. Local smoke/E2E normally import a validated cloud-test snapshot themselves: prompts, Features, Workflow/Operation configuration, subscriptions, packages and legal documents. They require authorized `CLOUD_API_URL`, `CLOUD_ADMIN_USERNAME`, `CLOUD_ADMIN_PASSWORD` and local Admin credentials. They never export provider secrets and refuse production destinations. A ready API with empty product/legal configuration is not a working login/job environment.

## Focused smoke and E2E

Example syntax, after explicit ownership and storage authorization:

```bash
./scripts/run_smoke_tests.sh --local localhost \
  --port "${DEV_TEST_PORT:?Select the session port first}" \
  --project "$DEV_TEST_PROJECT" --wechat mock --storage minio \
  --secret .env.minio-test -- smoke_tests/test_design_report_workflow.py

./scripts/run_e2e_tests.sh --local localhost \
  --port "$DEV_TEST_PORT" --project "$DEV_TEST_PROJECT" \
  --wechat mock --storage oss --secret .env.oss-test --mode coverage
```

For OSS-related behavior, use the authorized OSS profile/storage variant as required by the upstream policy. Local runners recreate their selected stack while preserving volumes; these are not read-only probes. Cloud mode uses an explicit `--cloud https://...` and an existing remote stack. Cloud E2E additionally requires dedicated coordination Redis and read-only monitoring PostgreSQL credentials; never point it at production/customer data.

## Production-bound upgrade validation

The normative test policy uses **one deployed-baseline replica**, without an additional fresh-stack E2E pass:

1. After focused tests, changed-line/branch coverage, risk review and both retained exact-candidate reviews, restore an authorized read-only deployed database dump to an owned disposable PostgreSQL volume.
2. Migrate that volume with the candidate; localize providers and current legal-document bodies. Do not start the old API/workers or write the cloud source.
3. Run affected smoke against MinIO, then E2E coverage against real OSS on the same migrated database, then 300-second OSS endurance. Do not reimport cloud configuration or rerun a successful migration between phases.
4. After successful E2E, stop writers and perform receipt-owned OSS cleanup. A cleanup failure remains a separate retryable obligation. Only after required E2E phases pass, run complete bounded portable/resource regression; browser and SDK inventories remain separate.

Coverage requires two user containers with two mobile users each plus one administrator. Standard local OSS endurance requires ten user containers with **seven mobile users each (70 total)** plus one administrator for a **300-second workload phase**. Remote capacity remains a separate 10×20-user/10-second profile. Diagnostic overrides do not replace these gates. The runner retains private recovery inputs under ignored `.local/upgrade-gates/` and cleans only verified owned resources. [Policy matrix](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L754) · [endurance defaults](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/run_deployed_upgrade_gate.sh#L829).

The normative policy records a delivery-specific endurance deferral for #918/#925, expiring **2026-12-09 or before an earlier production release, whichever occurs first**, without automatic renewal. Preserve failed/incomplete runs and report DEFERRED/#925 rather than PASS. It is not a general waiver, a repaired latency issue or deployment/activation authority. Check the actual release history and expiry before using that delivery evidence; a source audit does not establish either gate success or a still-valid exception. [Scoped decision](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L1305).

Docs-only work requires documentation validation. The current upstream policy and live runbook decide actual product gates; this page does not authorize paid providers, real payment, cloud writes or destructive cleanup.

## Reuse an upgraded fixture without replacing its configuration

When the migration/deployed-upgrade gate has already prepared the retained stack's product configuration, use the smoke/E2E runner's `--preconfigured` option. It avoids importing an older cloud configuration over the candidate's validated state. A new session still follows port/project ownership and storage authorization checks.

Storage evidence now includes input archival: claim SQL commit → exact-version copy/verification outside SQL → COMPLETED receipt → final ACTIVE ownership/pins at admission. Exercise recovery with the relevant source tests before authorizing storage writes; provider mocks alone do not establish OSS versioning, CORS, copy acknowledgement or orphan reconciliation. See [input archival](/reference/flows/asset-upload-flow) and [repair boundary](/deploy/production#input-recovery).

## Reuse a verified environment and prove the executable version

Keep healthy owned infrastructure, volumes and package/BuildKit caches. Rebuild only the affected canonical target when its consumed inputs change; do not layer selected new files onto an old populated application image. The candidate must match all executed application/templates/static files, migrations, tests, smoke tests, scripts and fixtures, including deletions. A tag or `APP_VERSION` is insufficient.

Before actors start, retain a secret-free receipt of actual images/targets, source identities, mounts/permissions, port/project/volumes, database revision, endpoints, tools and storage/diagnostic namespaces. Reuse unchanged verified preparation. An image or namespace mismatch is a preparation defect: preserve the failure, fix its owning entrypoint and rerun affected work. Retry/new chat/SHA/reboot alone does not justify resetting the database, repeating cloud exports or purging caches. [Mandatory policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L166).

The standard runner explicitly uses `prepare_three_vjia --initialize-entitlements` each run to repair only suite-owned SDK grants. Correct grants are a no-op; unrelated grants, prices, existing Token allocations, credentials and active release remain. The release marker still prevents credential/bootstrap rewrites. This is the existing preparation owner's responsibility, not a reason to manually recreate configuration. [Entitlement preparation](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L184).

For tracing comparisons, `--prepare-comparison` may consume a retained canonical private snapshot after validating namespace, dump hash/size, owner origin, immutable deployed image/application/head and export receipt. It records **prepared-only**, not a complete smoke/coverage/endurance gate. Keep comparison-specific 100-user workloads and MinIO telemetry author runs separate from the standard 70-user OSS gate. [Comparison preparation](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md#L1873) · [snapshot validation](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/upgrade_snapshot.py#L18).

## Interpret reruns and timing honestly

The standard complete portable/resource regression budget is **20 minutes (≤1200 seconds)**, including preparation, queue/setup, execution and cleanup. Host and native CI aggregation share it; functional `status` and timing `performance_status` are separate. Preserve older failures and their original 420-second threshold. A new budget does not rewrite old receipts. [Timing policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L964).

For an E2E object-storage artifact GET, a connection-establishment `ConnectError` caused by `SSL_ERROR_EOF` can use the existing five-retry read budget while preserving the original signed URL and content checks. Body-transfer failures, unrelated SSL failures and ordinary API TLS errors do not gain that exception; business writes never gain replay permission from it. Retain actual workload IDs as well as seeds: default IDs depend on batch/actor identity. Optional `E2E_REPLAY_WORKLOADS` assigns original admin/user IDs once through the coordinator for an authorized matched rerun, not uncertain business-write replay. [Read retries and workload identity](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L642).

On macOS, the documented `caffeinate -is -w` assertion belongs to the explicit launcher PID and ends with it. Do not change global power/display settings. Preserve failures caused by sleep/signature expiry, verify fresh requests, and repeat only affected work. [Host sleep policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L850).

## Source evidence

Verified against the [documented source revisions](/reference/source-revisions). Runtime values and cloud activation must be checked separately.

- [Normative environment and gate policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md)
- [Live stack/test runbook](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md)
- [Compose precedence and topology](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/docker-compose.yml)
- [Upgrade gate](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/run_deployed_upgrade_gate.sh)
