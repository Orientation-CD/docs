# 户型与共享三维家 SDK

用一个例子贯穿阅读：成员保存供应商作品，提交图片渲染，再从“我的方案”打开结果。这里有三个边界：**打开编辑器免费**，**供应商保存后登记本地归属**，**付费渲染属于平台 Workflow**。[前端入口](/zh/frontend/floor-plans)讲解原生接力，[逐接口指南](/zh/reference/flows/floor-plan-flow)追踪各个 API。

## 发布版也是集成契约

活动 `ThreeVjiaSDKConfiguration` 选择 `ThreeVjiaRelease` 和精确契约摘要。`current_editor_model` 只有在恰好一个配置、发布版为 `AVAILABLE`、摘要一致时才报告可用。`prepare_editor_entry` 验证必需操作，在数据库事务之外探测供应商登录，然后加锁重读配置、Feature 和用户／项目权限。指纹变化就拒绝 URL，避免混用不同发布版。

`account_identity` 选择可续期的账号凭据服务；现有加密 API key 配置仍有受支持分支。供应商凭据保留在平台边界内。短期编辑器别名／cookie 使用含用户、配置、凭据代次的 Redis scope，和接力给 H5 的独立平台 auth pair 是两回事。SDK 配置不再是通用 Provider 目录中的一个模型。历史冻结执行保留其精确发布版，不会悄悄选择最新版。

源码：[current_editor_model](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/editor_entry.py#L38) · [prepare_editor_entry](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/editor_entry.py#L183) · [AccountCredentials](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/account_credentials.py#L95) · [sdk_render_execution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_sdk_execution.py#L60)。

## SDK 热缓存仍须经过权限核验 {#sdk-binding-cache}

已受理执行保留精确发布版 ID 和契约摘要。契约已在内存时，`sdk_contract` 调用 `ReleaseLoader.load_cached_binding`，省去冷路径的重复查询。返回私有深拷贝前，loader 仍回调 `_authorize_cached_binding`：取得共享 release advisory lock，以 `FOR SHARE` 读取当前数据库行，要求 `AVAILABLE`、精确摘要以及匹配的发布版签名。缓存不能让正在退役或已删除的发布版重新可用。

这一绑定授权路径使用数据库中的当前 manifest 身份；显式 `load_entry` 则仍核验调用方 entry 携带的 manifest。正常热绑定使用一次发布版读取／数据库 checkout，冷加载需要两次。需要注册或补全旧 management signatures 时，`_finish_registration` 先提交以释放共享权限锁，再另起写事务，不在原处升级共享锁。

对照 [sdk_contract 与缓存绑定授权](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/runtime.py#L149)、[ReleaseLoader.load_cached_binding](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/contract.py#L620) 阅读。[数据库权限测试](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_three_vjia_runtime_postgres.py#L119) 覆盖冷热读取次数、当前 manifest 绑定与退役竞争。缓存减少查找工作，每次授权使用仍保留发布版和凭据身份检查。

## SQL 保存什么，什么仍在远端

| 对象 | 持久证据 |
| --- | --- |
| `FloorPlanWork` | 配置／分组身份、原始用户、空间、项目、管理写入与删除栅栏 |
| 供应商作品 | 实时名称、封面和户型 ID；正常列表读取元数据，不维护本地镜像 |
| `DesignJob`／Workflow run | 用户、当前项目、作品关联、冻结输入／配置、积分预留和执行状态 |
| 输入 `Document` + 主 `Image` | 版本化私有 JSON 请求和核验后的原图，固定到本次执行 |
| 输出 `Image` 资产 | 持久结果身份和元数据，用于普通历史／下载／查看链路 |

不存在需要创建或续期的持久编辑器 Session 资源。`bootstrap_auth` 可创建普通平台认证会话，那是 access／refresh 会话，不是编辑器作品。`group_id` 是与 SDK 配置 ID 配对的不透明文本，不能和 Workflow UUID 互换。

源码：[FloorPlanWork](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/persistence/db_models.py#L2376) · [WorkIdentity](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/ownership.py#L15) · [finish_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L78)。

## 分开追踪保存与付费渲染 {#render-entry-save}

点击编辑器工具栏的渲染入口，会启动绑定当前户型容器与场景代次的一轮保存。serializer 先采集户型 JSON、客户／表单字段、线框数据和两张图像，再进入渲染设置；上传以及供应商户型／分组保存继续进行。设置页显示保存中，打开设置不代表作品已经保存，也不能立即提交付费渲染。

```mermaid
sequenceDiagram
  autonumber
  participant H as H5 编辑器桥接
  participant G as 网关与作品登记
  participant S as 供应商 SDK
  participant A as Workflow 准入
  participant D as SQL 与对象存储
  participant W as Workflow worker
  H->>H: 采集本轮户型 JSON 与图像
  H->>H: 进入渲染设置并显示保存中
  H->>G: 上传采集文件并保存户型
  G->>S: 转发原供应商请求
  S-->>G: 确认户型保存回执
  G-->>H: 返回户型 ID
  H->>G: 保存关联分组
  G->>S: 检查权限并转发原分组保存
  S-->>G: 返回分组回执
  G->>D: 绑定真实配置分组用户与项目
  G-->>H: 返回回执与本地登记结果
  H->>H: 确认完整保存后进入 saved 再到 ready
  H->>A: 用稳定 key 导入原图
  A->>D: 核验版本化主 Image
  H->>A: 提交含 JSON 和 Image 的 Workflow
  A->>S: 解析真实分组与方案关联
  A->>D: 冻结 JSON 版本 SDK 绑定并预留积分
  A-->>H: 返回已受理的平台 Workflow ID
  W->>S: 提交或查询冻结 SDK 尝试
  W->>D: 持久化结果资产并结算
  H->>A: 读取 Workflow 结果
```

| 步骤 | 源码阅读入口 | 检查点及目的 |
| --- | --- | --- |
| 1–2 | [工具栏入口](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L112) · [导航前采集](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L230) · [renderPrepared](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L207) | 本轮 intent 绑定当前容器与场景代次。先采集再允许设置页改变场景，此时上传和远端保存仍未完成。 |
| 3–6 | [原 serializer](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L230) · [relay](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L278) | 通过限定范围的供应商传输上传采集文件、保存户型；确认户型 ID 还不代表分组已登记。 |
| 7–11 | [prepare_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L50) · [finish_group_save](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/registration.py#L78) | 观察一次原分组保存，以确证回执登记归属；登记 unavailable 不构成重放远端保存的理由。 |
| 12 | [finishRenderSave](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L126) · [assertRenderSaved](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L137) | 户型匹配且分组确认后进入 saved，1.5 秒后进入 ready；本轮只有 ready 才能提交渲染。 |
| 13–14 | [import_before_asset](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/before_assets.py#L90) | 下载前已有临时清理归属；图片字节和对象版本经过普通 Asset 完成核验。 |
| 15–18 | [admit_workflow_job](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_admission.py#L3308) · [stage_render_document](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/rendering.py#L142) | 核验发布版和作品权限、冻结输入并预留积分；受理 ID 不代表供应商执行成功。 |
| 19–20 | [sdk_render_execution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/workflow_sdk_execution.py#L60) · [ThreeVjiaRenderExecution](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/operations/image/three_vjia_execution.py#L148) | worker 消费冻结发布版／输入身份，复用普通尝试、产物与结算机制。 |
| 21 | [work_workflows](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_works.py#L643) · [panorama_viewer_url](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/panorama.py#L38) | 授权读者取得标准 Workflow 结果或新的只读全景能力。 |

渲染分组 effect 等待同一轮保存 flight 并复用确认后的分组；本轮失败后不会再发起另一轮分组保存。桥接在应用迟到户型 ID、分组回执和图像上传更新前检查容器与场景代次，防止旧结果附到新加载的场景。版本升级也先等待这一轮完整保存，再进行自己的 fresh-save。可对照 [渲染分组 effect](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/patches.json#L140)、[beginUpgrade](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L342) 与 [迟到回执测试](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_floor_plan_first_save_browser.py#L677)。

### 恢复渲染入口保存 {#render-save-recovery}

下列状态属于当前 H5 编辑 intent，与持久 Workflow 的供应商尝试、作品删除进度分别独立；不会创建另一种平台保存任务资源。

| 状态或结果 | 桥接行为 | 安全的下一步 |
| --- | --- | --- |
| saving | 复用进行中的采集／上传／户型／分组保存，禁止付费提交 | 等待。关闭时可选“继续等待”或“离开页面”；离开后不能保证保存完成。 |
| saved → ready | 要求户型已确认且分组已登记；显示保存成功 1.5 秒，再恢复价格／套餐文案和原生 disabled 限制 | ready 且符合资格后，由用户明确提交；权限和费用仍由服务端准入决定。 |
| 户型尚未确认前 rejected | 保留明确的本地失败或拒绝 | 用户可重试保存；传输层不会自动重放。 |
| 户型已确认、保留 `groupRun` 后 rejected | 保留本轮户型 ID，只重试剩余分组操作 | 使用“重试保存”，不用另建户型。 |
| 户型写入 unknown | 继续禁止提交；已有 ID 不能证明最新内容已保存 | 到“我的方案→编辑中”检查并重新打开保存的作品，不重放不确定写入。 |
| 户型已确认，只有分组阶段 unknown | “检查保存结果”GET 作品详情，核对分组、户型、active 删除状态及存在时的项目范围 | 全部匹配才进入 saved；检查失败仍为 unknown，不重放户型或分组保存。 |

[renderSaveError](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L97) 区分未确认写入与明确拒绝；[renderSaveAction](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L158) 实现用户重试与只读确认；[renderLeave](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L228) 负责离开提示。保存错误还可进入现有原生“分享诊断”页面；不在小程序内时，提示返回小程序导出。分享诊断不会消除保存的不确定性。

按钮、键盘处理和最终 [submit](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L582) 在本轮 ready 前阻止提交，包含 fetch／XHR 拦截。在个人套餐缺失、待生效、过期或不授予 Feature 时，H5 仍可引导前往商店；返回后刷新权益展示，由用户决定是否提交。可读 [提交屏障与恢复测试](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_floor_plan_first_save_browser.py#L547) 和 [membershipReason](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bootstrap.js#L172)。

## 输入与准入边界

`FloorPlanWorkflowCreate` 包含 `type`、空间、可选项目、名称、`render_mode`，一个 `kind:json, role:render_request` 输入和一个 `kind:asset, role:primary, port:images` 输入。`floor_plan_render` 对应 image，`floor_plan_panorama` 对应 panorama，模式不一致会拒绝。供应商请求 JSON 对通用工作流是不透明内容，但仍检查发布版和关联。旧单 JSON body 只为恢复匹配的既有回执而解析，不能创建新任务。

H5 桥接先导入原图，再用 `Idempotency-Key` 和 `X-Editor-Version` 提交精确冻结 body。准入检查发布版和执行指纹，解析真实供应商分组、检查已登记作品范围，保存私有版本化请求 Document。最后短事务重查项目／作品权限、预留积分并写入作品关联；最终数据库锁不会跨越供应商 HTTP。未被使用的暂存 Document 仍受普通临时清理机制管理。

源码：[FloorPlanWorkflowCreate](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/models.py#L711) · [dispatchStored](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/3vjia/h5/bridge.js#L621) · [resolve_render_scheme](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/rendering.py#L96)。

## 网关传输不是第二套渲染引擎

网关选择精确发布版／服务来源，保留普通供应商 path／query 字节。所选服务内未知的普通路径仍可转发。它拦截已知付费 render／history 签名，用平台 Feature 元数据生成询价响应，并为分组保存、更新、删除加栅栏。声明的九种 HTTP 方法都进入同一边界；声明存在不代表所有供应商操作都有效。

包围 `ThreeVjiaSDK.forward` 的网关去除或替换敏感头，读取受限回执，不跟随重定向。网关认证缓存缺失是可恢复的认证失败，不能证明此前远程写入失败。已经确认的原保存或删除，不能因本地响应处理失败而重复发送。

源码：[relay](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L278) · [forward](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/three_vjia/sdk.py#L282) · [selected_contract](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/sdk_binding.py#L24)。

### 请求 client 借用进程连接池 {#gateway-connection-pool}

API lifespan 持有一个 `AsyncHTTPTransport`。每次 `gateway_client(request)` 围绕借用 wrapper 创建独立 `AsyncClient`，共享的是连接池。Cookie、Authorization 和默认请求头仍属于各自请求 client；使用同一依赖的限定上传／作品服务也遵循此边界。SDK runtime 自己的 client 是另一个资源。

| 顺序 | 源码 | 所有权与边界 |
| --- | --- | --- |
| 1. 启动 API 进程 | [lifespan](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py#L197) | 创建 `max_connections=None`、`max_keepalive_connections=20` 的 transport：不增加活动连接总上限，最多保留 20 个空闲 keepalive 连接。 |
| 2. 进入请求 | [gateway_client](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L131) | 新建 client，超时 30 秒，禁止重定向，不信任环境代理配置。 |
| 3. 向上游发送 | [_BorrowedGatewayTransport](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/gateway.py#L120) | 复用 TCP 连接，不共享 client cookie jar 或凭据；`gateway_upstream_headers` 记录这一传输边界。 |
| 4. 关闭资源 | [lifespan 清理](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py#L205) | 依赖退出关闭请求 client，只有 API lifespan 关闭底层共享 transport。 |

单次失败或取消不会重试写入，也不会关闭共享池。[TCP 复用及隔离测试](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_floor_plan_gateway.py#L418) 检查顺序／并发请求的凭据隔离；[失败／取消测试](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_floor_plan_gateway.py#L491) 确认后续请求仍能使用连接池。复用不改变服务来源限制，也不能让不确定的远程保存变得可以安全重放。

## 移动、删除和全景具有不同语义

移动是一个平台事务：`move_group` 核对预期来源、取得准入锁、验证全部关联执行和两个项目，然后一起移动作品及关联任务。它不向供应商发出移动请求。

删除先持久化声明并等待进行中的管理写入。恢复器对每个持久声明最多派发一次供应商删除，再以元数据读取确认，并委托普通任务／资产清理。120 秒后，已派发但不确定的声明进入 `supplier_unconfirmed`；手动确认只对原声明执行一次读取。确认供应商不存在且关联任务清理完成后，本地归属才变成不含身份的 tombstone。Redis 唤醒失败不会丢失持久声明。

全景查看检查 Workflow 可读范围和 panorama 模式，加载当前精确发布版的完整查看器文件，再次核对读权限后才提交可选 bootstrap auth。查看权限与作者专属编辑权限分离，也不会提交新的渲染。

源码：[move_group](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_move.py#L73) · [resume_group_deletion](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_recovery.py#L243) · [finalize_group](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/group_recovery.py#L121) · [panorama_viewer_url](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/floor_plans/panorama.py#L38)。
