# Local Development Stack

Use the backend's retained Docker Compose stack to integrate the mini program with PostgreSQL, Redis, MinIO and the workers. A frontend mock build alone does not exercise this stack.

## Select and record the session port

Before starting, recreating or testing a stack, choose the API port with its owner. Record the port, Compose project, checkout and session owner. Commands below deliberately require that value; they do not choose a port for you.

```bash
export DEV_TEST_PORT='<owner-selected API port>'
export DEV_TEST_PROJECT="yuanzhu-${DEV_TEST_PORT}"
```

Valid API ports are 1024–22527. MinIO ports are derived without collisions: API port + 21504 for the MinIO API, and API port + 43008 for its console. Check all three ports, running/stopped containers and retained volumes before each run. The launcher can remove a conflicting Compose project from this repository; that behavior does not grant permission to take over another session. On conflict, select a new port with the owner or obtain explicit takeover authorization.

## Build prerequisites

Install Docker with Compose/Buildx, Git and the Python dependencies needed by the launcher's settings/import tooling. Create an ignored `.env` from `.env.example`; do not run a dotenv file as shell code.

Current images also build the private video dependency from `Orientation-CD/jinqiuai` (`master`) over GitHub SSH port 443. The calling shell needs `SSH_AUTH_SOCK` and an agent key authorized to read that repository. Compose declares SSH forwarding; direct image builds require `--ssh default`. Record the resolved supplier commit from the image-build log because rebuilding the same backend revision can consume a newer supplier revision. A missing key causes a build failure even if this session will not generate video.

## Create an integration stack

Run these commands from the backend checkout after the ownership preflight:

```bash
cp .env.example .env
./scripts/create_stack.sh \
  --port "${DEV_TEST_PORT:?Select the session port first}" \
  --project "$DEV_TEST_PROJECT" --ip localhost \
  --wechat mock --storage minio --secret .env \
  --import-cloud-config
```

`--import-cloud-config` needs `CLOUD_API_URL`, `CLOUD_ADMIN_USERNAME` and `CLOUD_ADMIN_PASSWORD` for an authorized cloud-test Admin account. It validates a product-configuration snapshot before recreation, then imports prompts, Features, Workflow graphs, subscription plans, token packages and legal documents into a **fresh** local PostgreSQL volume. Provider credentials are not exported; local mock providers replace them. The flag is MinIO-only.

A bare stack can start without usable legal documents or purchase/Feature configuration. API readiness alone does not prove that login, consent or job creation will work. On a retained configured volume, ordinary recreation preserves configuration. A partial/unknown retained configuration fails closed; use a new owned project/port instead of overwriting consent and product data. Do not repeatedly import cloud configuration into a migrated upgrade-test volume.

Check readiness and open the Admin console:

```bash
curl --fail "http://localhost:${DEV_TEST_PORT}/health/ready"
```

Admin runs at `http://localhost:<selected-port>/admin`. Use the configured administrator identity; mock mobile login does not grant administrator access.

## Connect the mini program

Use the explicit environment + `pnpm exec uni build -p mp-weixin` recipe in [Quick Start](/get-started/quickstart). It carries your selected API, storage and report origins and disables demo entitlement overrides. The shorter `dev:mp-weixin:api-local` script hard-codes port **8080**; prefixing it with another URL does not override that assignment.

For a physical phone, use a reachable LAN address and the frontend's permitted local-HTTP configuration/build script. `localhost` on a phone refers to the phone. Real WeChat or Douyin login is a separate mode with real application credentials, approved domains and the corresponding provider setup. Check `./scripts/create_stack.sh --help` before changing modes.

## Inspect and preserve the owned environment

Use an explicitly selected project and secret file when inspecting Compose:

```bash
docker compose --env-file .env -p "$DEV_TEST_PROJECT" ps
docker compose --env-file .env -p "$DEV_TEST_PROJECT" logs --tail 100 api
```

Ordinary launch and smoke/E2E commands preserve named database, Redis and MinIO volumes. Do not append `down -v` as routine cleanup. Optional host PostgreSQL publishing is separate from the API port; smoke/E2E disable that mapping. See [storage and test environments](/testing/storage-environments) for precedence, MinIO versus OSS and runner behavior.

## Reuse infrastructure and rebuild changed executable inputs

Keep the owned PostgreSQL/Redis/MinIO services, volumes and dependency caches when they remain valid. A retry, reboot, new chat or different commit does not by itself require a database reset, repeated cloud export or cache purge. Rebuild the affected canonical Dockerfile target when its consumed source, build recipe, dependencies or platform changes, then replace only affected containers. Restarting a container does not update its executable inputs.

Before actors start, verify the actual container image/target and mounts against the recorded candidate, including templates/static files, migrations, tests, smoke tests, consumed scripts and fixtures. Deleted files must be absent. An image tag, `APP_VERSION` or hash of `app/` alone cannot establish this. Keep a secret-free receipt of port/project, volumes, images, database revision, endpoints, storage/diagnostic namespaces, tools and mount permissions; reuse that proof while inputs remain unchanged. Correct an image/mount mismatch through the existing preparation owner and preserve the original failure. See the [mandatory reuse and source policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md#L166).

Local video rendering also requires a Linux local filesystem with coherent directory locks and descriptor-safe deletion. A shared network mount is not the supported automatic-cleanup domain. Each submit process maintains its own disk; retain unproven historical directories until their writer and recovery state are understood. See [spool ownership and recovery](/backend/video#local-spool).

## Prepare the shared ThreeVjia H5 root separately

`H5_3VJIA_BASE_URL` is the current shared publication root for editor, house selector, ordinary image creation, discovery and panorama. `FLOOR_PLAN_H5_BASE_URL` is a compatibility read alias; the new name wins when both exist. Configure one matching API/H5 environment. A development root may use loopback/private-LAN HTTP only in `ENVIRONMENT=development`; phone previews need reachable API, H5 and signed-image origins. Inside Docker, loopback means that container, not the host.

From the backend root, prepare an owned local package using the pinned builder, replacing example origins/version with this session's values:

```bash
python scripts/build_3vjia_h5.py \
  --source .local/3vjia-original-10001115 --download-source \
  --output .local/3vjia-release --api-base https://api.example.com \
  --publication-base https://h5.example.com/3vjia/h5/ \
  --model-id floorplan-doc-example
```

The source cache validates pinned supplier input; the owned published package contains bridge/adaptations and explicit approved runtime resources rather than a general vendor-site mirror. Inspect `manifest.json`, contract bytes and release identity. An API health response or successful package build does not activate SDK configuration or prove supplier credentials. For a local MinIO root returning anonymous 403, follow the runbook's narrowly scoped verified static-prefix export; do not make the business bucket public.

Source: [scripts/build_3vjia_h5.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/build_3vjia_h5.py) · [scripts/runbook.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md).

## Local native metric services

For an already configured environment owned by this session, add the optional overlay to the same launcher. Retain the selected port, project, private profile and volumes.

```bash
./scripts/create_stack.sh \
  --port "${DEV_TEST_PORT:?Select the session port first}" \
  --project "$DEV_TEST_PROJECT" --ip localhost \
  --wechat mock --storage minio --secret .env \
  --compose-overlay docker-compose.observability.yml
```

The overlay supplies API/submit/poll with a private OTLP metrics endpoint, `CUMULATIVE` temporality and `PROMETHEUS_URL`. Collector 0.165.0 and Prometheus 3.16.0 use separate persistent sending-queue/TSDB volumes, with monitoring ports kept off the host. The launcher starts them before continuing its normal stack flow. After readiness and actual business observations, allow metric delivery/window sealing, then sign in to `/admin/performance` and inspect native trends, coverage and cutoff. Core-metric and detailed-capture configuration is explained in [Configuration](/reference/configuration).

Continue a migrated test gate through its existing recovery entry, keeping its migrated database. Recording-rule validation, historical backfill and metric-storage cutover follow the pinned runbook procedures. See [docker-compose.observability.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/docker-compose.observability.yml), [scripts/create_stack.sh](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/create_stack.sh) and [scripts/runbook.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md).

## Source evidence

Verified against the [documented source revisions](/reference/source-revisions). Runtime values and cloud activation must be checked separately.

- [Local stack/runbook](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md)
- [Launcher and ownership-sensitive behavior](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/create_stack.sh)
- [Session and storage test policy](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/documents/TEST_STRATEGY.md)
- [Image build and private supplier dependency](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/Dockerfile)
