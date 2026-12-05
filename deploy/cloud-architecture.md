# Cloud Architecture

The API, submit worker and poll worker run as three SAE applications using one backend revision and one immutable image digest. PostgreSQL is authoritative business state; Redis supports queues, rate limits, sessions and operational coordination; OSS stores version-bound Assets and published output.

```mermaid
flowchart LR
  MP[WeChat or Douyin client] --> API[SAE API]
  API --> DB[(RDS PostgreSQL)]
  API --> R[(Redis)]
  R --> S[Submit worker]
  R --> P[Poll worker]
  S --> DB
  P --> DB
  S --> AI[Configured model provider]
  P --> AI
  API --> OSS[(Private OSS Assets)]
  S --> OSS
  MP -->|Signed multipart POST| OSS
```

## Boundaries and workload roles

| Boundary | Purpose |
| --- | --- |
| `yuanzhu-prod` / `api.yuanzhushuzhi.com` | Owner-confirmed test/development boundary; use `--stage=test` |
| `yuanzhu-test` / `test-api.yuanzhushuzhi.com` | Serves released users; use protected `--stage=production` |
| `--stage=test` / `--stage=production` | Risk classification independent of namespace naming; never rewrites `ENVIRONMENT` |
| `yuanzhu-ai-api` | HTTP API and Admin console |
| `yuanzhu-ai-submit-worker` | Workflow/Operation scheduling, provider dispatch and local conversion work |
| `yuanzhu-ai-poll-worker` | Provider polling, reconciliation, expiry and periodic work |

The workload names are resolved to namespace-local application IDs. Mock providers are local test services, not additional production rollout targets. API and workers must agree on provider/payment/crypto configuration and on feature activation state.

## Artifact identity and registry transport

Build the `runtime` image for `linux/amd64` from an exact committed backend revision. Publish a full-SHA tag, resolve its immutable digest, and carry both revision and digest into deployment. Builds also resolve the private `jinqiuai` supplier commit; preserve that provenance.

Build/push/digest verification use the configured public Personal ACR host. SAE pulls the same repository and digest through the validated same-instance, same-region VPC registry host. These hosts are an approved pair, not arbitrary interchangeable registries. Existing pull-Secret selection is a read-only precondition; deployment never silently repairs Secret contents. An ECI cache is optional acceleration.

## Database and storage access

Runtime database credentials have application privileges. The namespace-local `yuanzhu-migration-secrets` contains only `MIGRATION_DATABASE_URL` for the temporary migration runner. `configure-migration-db.sh` reconciles ownership and grants through its own reviewed apply workflow; a routine deployment consumes the verified contract.

The normal owner is `yuanzhu_app`; API and workers use a separate runtime account. Never mount migration credentials into long-running application roles or use runtime credentials to improvise DDL.

Private downloads use fresh OSS presigned URLs. Direct uploads require the public OSS S3 endpoint and all returned POST fields. Public delivery is restricted to approved public prefixes. A CDN hostname is not a replacement for `S3_PRESIGN_ENDPOINT`: request-host identity is part of signing. Earlier docs described private CDN delivery as universally enabled; verify the namespace configuration instead.

The production API ESA site has browser-to-edge HTTP/2 enabled. Preserve it during network maintenance: editor gateway fan-out previously encountered multi-second browser queueing under HTTP/1.1's per-origin connection limit. This setting describes that transport boundary, not every internal service connection. [Canonical architecture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_ARCHITECTURE.md#L111).

## Configuration and compatibility

Cloud environment arrays, Secret/ConfigMap references and runtime settings are authoritative for a deployment. A developer `.env` is only input to local tooling. Preserve unrelated cloud values during changes; use the complete-array merge procedure in the pinned runbook.

Migrations, API and workers form one compatibility boundary. Current schema includes Workflows/Operations, typed Assets, private Projects, project outcomes and trusted activity state. Legacy provider/output tables cannot be restored by rolling application code backward. Read [production recovery](/deploy/production) before choosing any rollback image.

## Data and observation lifetimes

Object lifecycle rules must retain admitted input versions and published dependencies, not merely temporary upload prefixes. SQL archive receipts can outlive an Asset and still own a late copy acknowledgement. Never bulk-delete them to reduce storage. Runtime metrics and private archives now have distinct lifetimes and storage owners; follow [observability](/backend/observability) rather than the removed Redis performance-history model. Missing telemetry means unavailable/incomplete coverage, not fabricated zero history. The financial ledger and durable execution graph remain SQL authorities.

Video spool is separate ephemeral local data on each submit replica. Cleanup needs both committed terminal ownership and local writer exclusion; it does not delete source Assets or published MP4s. Monitor disk bytes and inodes, and do not assume a queue-wide cron can reach every replica's disk. [Video cleanup proof](/backend/video#local-spool).

## Verify the actual user population before choosing a stage

The current owner-confirmed mapping above supersedes historical namespace labels: the host containing `test-api` serves production users. Do not swap DNS, RDS or namespace resources to make their names look conventional. Choose release protection from actual users, preserve cloud-owned `ENVIRONMENT`, and resolve any runtime-environment conflict instead of bypassing it. The pinned runbook's newer sales-stage activation section records this mapping explicitly.

ThreeVjia adds an immutable H5 release root and an independent database SDK configuration. API/H5 must agree on publication/API origins and release hashes; updating `versions.json` is not database activation. One designated maintenance instance owns H5 publication/GC under a shared real file lock. Redis account-coordination state is rebuildable from current DB credentials; a restored old Redis snapshot must be purged for this SDK namespace before traffic so old ready tokens are not trusted.

Source: [deploy/sae/SAE_DEPLOYMENT_RUNBOOK.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_RUNBOOK.md) · [app/three_vjia/account_credentials.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/account_credentials.py) · [app/three_vjia/maintenance.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/maintenance.py).

## Source evidence

Verified against the [documented source revisions](/reference/source-revisions). Runtime values and cloud activation must be checked separately.

- [Canonical SAE architecture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_ARCHITECTURE.md)
- [Namespace and release runbook](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_RUNBOOK.md)
- [SAE artifact deployment](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/deploy-image.sh)
