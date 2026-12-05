# SAE 部署手册

本页说明常规**云测**发布及检查点。实际执行需要环境负责人的授权和凭据；生产使用[受保护晋级流程](/zh/deploy/production)。

## 准备输入

使用干净、已审阅的 checkout，记录完整候选 SHA。准备被忽略的部署凭据、ACR 仓库、namespace/RDS 身份，以及可读取私有 `jinqiuai` 的 SSH agent。不要输出 dotenv 或完整云端 Envs 数组。

发布前阅读下方固定版本的上游手册，其中有各迁移的准备和恢复要求。确认运行数据库账户、独立迁移 Secret、存储配置和拉取 Secret 选择；通用命令不能代替这些检查。

## 两阶段构建与部署

在后端 checkout 中先验证交接，不发布镜像、不修改云端：

```bash
revision="$(git rev-parse HEAD)"
image_ref="$(./deploy/sae/build-image.sh --revision="$revision" --dry-run)"
./deploy/sae/run-deploy-container.sh \
  --namespace=yuanzhu-prod --stage=test \
  --image="$image_ref" --revision="$revision" --dry-run
```

全零模拟 digest 仅在 dry-run 接受。获准进行常规云测发布后，两阶段都移除 `--dry-run`：第一阶段从精确提交构建/推送 `linux/amd64` runtime，返回 digest；第二阶段在任何写操作前证明完整 SHA tag 与 digest 的绑定。

部署工具容器使用固定版本工具，只读挂载源码和选定 dotenv，不挂载 Docker socket，因此不能构建应用镜像。该入口仅允许 test stage。已准备好的 Linux 发布主机可直接运行 `deploy-image.sh` 完成同样常规流程。

## 迁移与安装检查点

1. 捕获一致的 API/submit/poll 当前身份、容量，验证 registry 通道和拉取凭据。
2. 验证 namespace/RDS/数据库/运行角色绑定和迁移 Secret；需要协调时提前执行独立获准流程。
3. 完成要求的备份、迁移与 schema drift 检查。迁移失败或 `alembic check` 有差异时阻止发布。
4. 按兼容顺序安装同一 digest 的 worker/API，等待每个 change order，核对实际版本与容量。
5. 验证 live/ready，再运行获准的认证业务检查。健康检查不能证明法律文档、订阅授权、提示词、模型配置或支付回调正确。

部分当前迁移必须**停整套写入服务**。项目活动迁移 `c8d5f1a2e730` 需要宿主机的 `deploy.sh --maintenance-mode`，不能假设每个候选都适用常规滚动路径。获准云测时，上游命令形态为：

```bash
./deploy/sae/deploy.sh --namespace=yuanzhu-prod --stage=test \
  --branch=main --commit="$RELEASE_SHA" --maintenance-mode --interactive
```

maintenance 流程证明 API 和两个 worker 均停止/零实例，备份、迁移一次、安装兼容的停止态角色，再先启动 worker、后启动 API。保留已有 outcomes 开关；首次启用项目成败属于另一维护窗口。

## 区分发布结果与临时 runner 清理结果 {#runner-cleanup}

临时迁移或只读探测应用保留到 rollout 和实际运行核验结束。退出处理随后尝试一次清理，并保留原始退出码。清理失败留下警告和独立待办；迁移、schema、激活、rollout 和核验失败仍会阻断发布。

```mermaid
sequenceDiagram
  autonumber
  participant R as 发布入口
  participant F as 清理收尾
  participant S as SAE
  participant H as 宿主机回执
  R->>F: 携带原发布结果退出
  F->>F: 检查迁移和生命周期结果是否确定
  alt 可以安全协调和删除
    F->>S: SDK单次删除所属临时应用
    F->>S: 确认精确应用已经不存在
    F->>H: 记录completed或pending
  else 发布状态仍不确定
    F->>H: 保留pending回执且禁止重试
  end
  F-->>R: 保留原发布结果
```

| 步骤 | 固定版本源码 | 这一步证明什么 |
| --- | --- | --- |
| 1、7 | [deploy-image.sh → on_exit](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/deploy-image.sh#L109) | 清理不能替换原退出状态；受保护 `deploy.sh` 使用同一收尾函数。 |
| 2、6 | [migration_runner_cleanup_is_safe](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/lib/migration.sh#L695) | 迁移、sales-stage 激活、旧协议转换、API 生命周期或 cutover 不确定时，先协调原状态。 |
| 3–5 | [finalize_migration_runner_cleanup](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/lib/migration.sh#L897)、[SDK 删除](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/sae_delete_application.py#L33) | 不自动重试写操作、不回退 CLI、不增加 change-order 轮询；删除响应本身不证明应用已不存在。 |

宿主机在 `.local/sae-cleanup/` 保留非机密回执，部署工具容器 `--rm` 退出后也保留。它记录 namespace、精确应用、不可变镜像、原发布结果、清理状态及 `safe_to_retry`。确认不存在前保留它。在匹配的后端 checkout 和凭据环境，用发布实际输出的回执执行：

```bash
bash deploy/sae/cleanup-migration-runner.sh --receipt='<发布输出的回执.json>'
# 文档指定的macOS宿主机改用 /opt/homebrew/bin/bash。
```

重试读取 JSON，先核对版本及重试许可，再调用云端，逐项匹配实际 namespace、应用 ID/名称和镜像。只删除该应用，确认不存在后才记录 `completed`。替代应用或身份不匹配会拒绝删除；重复使用 completed 回执只报告已确认不存在。创建或发布阶段不确定时需先协调，不能编辑 `safe_to_retry` 绕过。见[重试实现](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/cleanup-migration-runner.sh#L14)与[宿主机回执挂载](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/run-deploy-container.sh#L24)。

仅删除操作使用已固定的官方 Tea SDK 和迁移凭据加载器，支持 session token；其他云操作仍用 CLI。保留现有请求及外层命令超时，超时不证明删除完成。[上游停止点](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_RUNBOOK.md#L26)区分发布核验成功与清理待办。

## 基础设施协调独立执行

`configure-migration-db.sh`、`configure-network.sh`、`configure-oss.sh`、`configure-cdn.sh` 是独立 plan/apply 工具，不是每次发布都要重复的云写操作。先阅读 `--help`、针对准确 namespace 做只读 dry-run，只应用实际获准的变更。不要手改 owner 或迁移 Secret 绕过前置失败。

`configure-env.sh` 仅支持已批准的支付配置，不是通用特性开关工具。outcomes 必须在已证明的 API 停机下按完整 Envs 合并流程处理，见[生产晋级与恢复](/zh/deploy/production)。

## 保留证据

记录候选/供应商提交、digest、namespace、解析出的 AppId、前后容量、迁移 head、备份/恢复引用、change order 和业务验证结果，秘密材料另存。云测 smoke 必须显式提供云测 URL 和授权测试身份，不会创建本地栈，也不提供远程源码覆盖率。

生命周期响应不明确时，先核对已有 change order 与真实运行状态，再决定是否写入；不要把超时当成功，也不要盲目重跑整个发布。

## 本版本的 schema 与源码证据

当前迁移包含 Video Asset／参考媒体、输入归档 receipt／自有追加文件来源和成员额度配置／审计。记录候选镜像打包的 heads，以及 `alembic current --check-heads`、`alembic check`；仅迁移命令返回零不足以证明 schema 正确。

私有视频构建器读取依赖默认分支并打印实际提交，因此后端 SHA 不能单独标识供应商 wheel。保留供应商 revision 与镜像 digest，再完成适用且已授权的供应商／部署验收。前端新页面或候选夹具不是服务端上线证据。输入修复是[独立定点恢复](/zh/deploy/production#input-recovery)，不是常规迁移步骤。

视频费率迁移 `c9e4a7f1b820`、`d7e1f4a9c305` 增加模型/分辨率复合键，并删除过渡分辨率默认值。新后端只增加这段历史与原生 tracing 的空操作 merge。本次未获得旧新 writer 混跑、视频费率维护窗口或实际环境执行的新正式结论。纳入发布前仍须由后端/发布负责人确认，merge revision 不构成上线批准。[删除默认值](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/d7e1f4a9c305_drop_video_rate_resolution_default.py#L17) · [仅合并历史](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/a8f3c1d9e620_merge_native_tracing_and_video_rate_.py#L8)。

## 发布并激活不可变三维家 SDK release

使用本页云测试命令前先核对实际 API/用户：当前测试目标是 `api.yuanzhushuzhi.com` / `yuanzhu-prod`；`test-api.yuanzhushuzhi.com` / `yuanzhu-test` 必须走生产保护。历史命名不能决定风险。

1. 使用新的不可变 H5 `model_id`，构建匹配的 API/发布 origin，审查产物字节、`manifest.json` 与 SDK 契约摘要。
2. 在指定维护实例不带 `--apply` 预演发布。工具仅操作配置存储 bucket 的 `3vjia/h5/`；H5/CDN 必须映射同一前缀。
3. 经批准发布后，通过 `/admin/three-vjia-sdk` 激活准确的 AVAILABLE release/契约。索引 latest 与数据库激活是两个权威。
4. 从浏览器与 API 两侧核验公开字节、SDK 账号就绪、产品激活及获准的完整业务链路。将不可变 release 摘要与应用镜像证据一起保留。

```bash
python -m scripts.maintain_3vjia_h5 publish   --package .local/3vjia-release/3vjia/h5 --model-id floorplan-doc-example
python -m scripts.maintain_3vjia_h5 gc
```

两条命令默认仅预演。写入要求 `--apply`，且指定实例 `THREE_VJIA_MAINTENANCE_ENABLED=true`。CLI 与周期任务的 `THREE_VJIA_MAINTENANCE_LOCK_PATH` 必须指向同一实际挂载锁文件；不同宿主机上字符串相同不代表互斥。GC 保护 latest、激活配置、未完成执行和供应商删除中的引用，再按 RETIRING/DELETED 状态恢复 manifest 范围清理，不删除任意 Asset，也不把发布变成激活。

源码：[maintain](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/maintain_3vjia_h5.py#L16) · [reconcile_releases](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/maintenance.py#L297) · [activate_sdk_configuration](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L70)。

## 源码依据

已按[本文档记录的源码版本](/zh/reference/source-revisions)核对；实际运行配置与云端启用状态需要单独确认。

- [完整运维手册](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/SAE_DEPLOYMENT_RUNBOOK.md)
- [不可变镜像构建](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/build-image.sh)
- [容器化云测部署](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/run-deploy-container.sh)
- [受保护发布实现](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/sae/deploy.sh)
