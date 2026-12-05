# 计费、功能授权与订单

打开 `/admin/billing` 的**计费与 Tokens**，调整后续销售配置并检查支付记录。页面分为**功能定价**、**会员与权益**、**点数套餐**、**支付记录**、**支付渠道**五个标签。订阅及点数套餐价格按**元**输入，表单仍提交整数**分**（`19.90` 元 → `1990` 分）；任务费用及视频费率使用 Tokens，单位不同。

先完成一项修改：编辑产品、保存、核对服务端确认的摘要，再调整授权。商业配置不会改写已接纳任务快照或已购订阅的数值权益。个人购买不进入企业池，企业账本调整见[工作空间](/zh/admin/workspaces)。

## 从编辑到确认值

后端先渲染表单，JavaScript 再将它们组织成分类、卡片和行内编辑器。授权、校验和持久化仍由 handler 负责。浏览器中显示了新值，不代表它已经保存。

```mermaid
sequenceDiagram
  participant A as 管理员
  participant B as 浏览器绑定
  participant H as 后台处理器
  participant D as 数据库
  A->>H: 1. 携带管理员会话 GET /admin/billing
  H->>D: 2. 读取产品和筛选后的支付记录
  H-->>B: 3. 渲染表单、CSRF 及适用的版本或状态字段
  A->>B: 4. 编辑元、Tokens 或产品设置
  B->>H: 5. 向原 action POST 字段及 CSRF
  H->>D: 6. 校验、按需加锁并提交
  H-->>B: 7. 返回成功并刷新服务端确认表单
  B-->>A: 8. 更新摘要及取消基线
  Note over A,H: 套餐授权使用独立的保存权益请求
```

| 步骤 | 固定版本源码入口 | 阅读要点 |
| --- | --- | --- |
| 1–3 | [admin_billing:74](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L74) · [billing.html:1](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/billing.html#L1) | 服务端数据进入五个真实可用的分区 |
| 4–5 | [货币绑定:18](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L18) · [原生表单合同:3](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/_billing_form_contracts.html#L3) | 元转为原有 `price_fen`/`list_price_fen`；保留 action 与 CSRF |
| 6 | [保存套餐:649](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L649) · [保存授权:782](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L782) | 产品字段与实时授权分属两个事务 |
| 7–8 | [确认结果绑定:285](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L285) | 确认值更新摘要和取消基线，保留较新的草稿 |

普通保存失败后可继续修正草稿。响应丢失或无法刷新确认值时，重新加载并核对已保存产品，再决定是否重提。**取消**恢复最近一次确认值，它可能与首次打开页面的值不同。移除需要确认，继续使用原 remove action，保留历史订单身份。

## 功能与套餐

在**功能定价**选择设计、创作或报告分类后，展开对应行；同一时间只展开一个 Feature 编辑器。高级设置包含稳定 key、Workflow 映射和适用的图片角色字段；行内还提供显示名、Token 费用及开放状态。先创建/配置再开放，开放要求 Workflow 可执行。节点模型在 [Workflows](/zh/admin/workflows)选择。视频行显示**按视频规则**，展开后进入下文的专门配置。

在**会员与权益**中先展示月卡，通过**更多周期**展开季卡、年卡。套餐区分标准/高级等级及固定周期，管理划线价/售价、赠送点数及个人任务折扣。后端只允许标准会员使用月度周期。新套餐先保存再编辑授权，因为授权关联已保存的套餐 UUID。

展开套餐权益区，勾选单个 Feature 或整个分类，再点**保存权益**。每组及全局的已选/总数只统计可选 Feature 行，不可用/未知授权单独列出。保存提交 `allowed_features`、`displayed_features` 和 `permission_state`。处理器锁定受影响的 Feature 权威，重新核对套餐及页面状态，替换本次显示范围内的授权并保留范围外授权。折叠分区不会清空权限。[分组 UI:206](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing.js#L206) · [授权事务:813](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L813)

授权修改立即对所有订阅用户生效，但不会启用产品入口；已购财务权益仍属于独立快照。遇到 `409 SUBSCRIPTION_PERMISSIONS_STALE` 或 `ADMIN_CONFIGURATION_RETRY_REQUIRED`，重新加载当前套餐并比较勾选后再保存。`422 SUBSCRIPTION_FEATURE_INVALID` 表示请求选择了页面显示集合之外的 key。价格校验独立进行：划线价低于售价返回 `422 LIST_PRICE_BELOW_PRICE`，等级/周期/编码冲突返回 `SUBSCRIPTION_PLAN_CONFLICT`。保存权益成功不代表价格保存成功。

在**点数套餐**中编辑基础点数及额外赠送，总授予量由服务端计算。停用/移除控制未来购买，保留历史订单和已购权益。

## 支付证据

在**支付记录**输入关键词，按渠道（`app`、`jsapi`、`douyin`）、mock/live、状态与购买种类筛选。已选筛选项可单独清除，**重置**会清空关键词及四个筛选。搜索、回车、清除筛选项和重置都执行普通 GET 查询。列表展示订单/交易身份、用户、购买类型、元金额、授予量、状态及创建/支付时间，分页保留当前筛选。

核验是单独的显式操作：点击旧待支付订单核验控件，携带 CSRF 执行 POST，排队查询适用平台并读取异步进度，不会直接把订单标为已付。共享浏览器控制器负责核验请求、进度及失败重试，支付专用脚本只组织筛选。排队或进度失败后先核对页面结果，再通过该控件重试。客户端 SDK 成功回调不构成结算证据，继续阅读[支付链](/zh/reference/flows/payment-flow)。

依次阅读 [_billing_payments.html:1](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/_billing_payments.html#L1)、[筛选绑定:10](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-billing-payments.js#L10)、[入队处理器:232](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L232)和[进度处理器:330](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py#L330)。[搜索与核验边界测试:216](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_admin_payments_layout_browser.py#L216)验证普通搜索交互不会提交核验。

## 抖音交易与退款

**支付渠道**中的交易表单保存共享 HTTPS 图片及会员/Token 映射，服务类型为 **702**，并配置平台标签组。保存使用配置版本；live 应选择真实官方标签，不能沿用模拟标签。密钥与回调 origin 属于部署配置，不是公开表单值。参见[抖音支付](/zh/reference/douyin-payment)。

当前保留服务端全额退款、回调与补偿，小程序申请退款入口仍关闭。后台展示抖音退款异常，但**没有普通人工审批队列或异常解决按钮**。微信退款查询恢复及关联订阅回收存在已记录缺口，不能把异常展示或 mock 成功描述为完整退款运营闭环。完整限制见页末退款合同及 [REST API](/zh/reference/rest-api)。

## 配置视频模型与分辨率单价

视频计费区按模型分组，给每个可售分辨率维护启用状态与整数 Token/秒单价。选择默认价时，服务端读取该组合自己的工厂价。选择自定义时，输入正安全整数。停用会移除本次保存后的售价行。`Doubao-Seedance-2.0-mini / 480p` 始终启用，可单独自定义价格。其他组合各自设置。后台仍需要剧本每秒字符数及 `script`、`reference_template`、`reference_upload` 三条模式规则。选择 `per_task` 时提供正整数 `fixed_seconds`，选择 `per_second` 时将它留空。 [app/workflows/operations/video/video_pricing_matrix.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/workflows/operations/video/video_pricing_matrix.py) · [build_video_rates](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/video_billing.py#L88) · [admin_save_video_billing](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/video_billing.py#L123)

管理员保存时提交当前 `configuration_version`。后端核验规则后取得视频 Feature 权威锁，在同一事务替换费率和模式规则并递增版本。遇到 409 `VIDEO_BILLING_CONFIGURATION_STALE` 时刷新后再比较修改，422 `VIDEO_BILLING_CONFIGURATION_INVALID` 表示输入组合或规则无效。已接纳快照保存原模型、分辨率和金额。 [客户费用全链路](/zh/reference/flows/video-billing-flow)

迁移把既有单价行归入 `480p`，改用 `(model_key, resolution)` 主键，保留自定义金额，以对应工厂价刷新默认行，并补齐已有配置中的可售组合。随后移除临时 SQL 默认值，要求写入明确指定分辨率。`MiniMax-H3` 只有 `768p` 与 `2k`。名称为 `Seedance-2.5-重制增强` 的模型有工厂价，但迁移不播种它，避免带 `480p` 的新模型进入尚使用旧五模型白名单的目录兼容字段。启用该模型需确认目标 renderer 支持，并考虑已部署客户端版本。 [migrations/versions/c9e4a7f1b820_add_video_rate_resolution_key.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/c9e4a7f1b820_add_video_rate_resolution_key.py) · [migrations/versions/d7e1f4a9c305_drop_video_rate_resolution_default.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/migrations/versions/d7e1f4a9c305_drop_video_rate_resolution_default.py)

降级检查会在修改数据库前拒绝仍有非 `480p` 档位或旧版模型清单以外的费率行。故障恢复应先核对应用镜像和数据库结构的兼容范围。

---

代码依据 · backend `9f0b9376`: [app/admin/billing.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/billing.py) · [app/templates/admin/billing.html](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/billing.html) · [documents/PAYMENT_REFUNDS.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/documents/PAYMENT_REFUNDS.md).
