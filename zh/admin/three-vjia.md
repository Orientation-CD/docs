# 三维家管理

打开 `/admin/three-vjia-sdk` 的**三维家管理**。这是已接入后端的真实页面，用于将供应商账号绑定到已发布的不可变 SDK 版本。**发布版本**标识上传代码及合同摘要；**配置**将它关联到账号凭据、超时和配置代次。普通[服务商模型](/zh/admin/providers)不会激活这条路径。

页面分为**连接配置**、**版本管理**、**加载状态**三个标签。它们组织同一个核对修订的配置表单，并非三个独立保存 API。操作要求管理员会话和 CSRF，客户 Bearer 不能激活版本。没有配置时页面提示等待迁移，本页不会创建或迁移配置。

## 保存连接或激活版本

1. 在**连接配置**安装已核验、属于原供应商账号的 access/refresh 整对 Token，并设置请求超时。Token 输入留空保留现值，显示/隐藏控件仅展示本次输入。**取消修改**重置表单并重新隐藏输入。账号与上传版本的前提条件见授权[发布手册](/zh/deploy/sae-deployment)。
2. 调整连接时使用**保存配置**。浏览器提交当前 active release ID，即使在表单其他位置选了另一个版本，也不会静默选择最新版本。尚无激活版本时，首次保存会解析并激活最新已发布版本，页面会提示这一点。原有的版本可用性及合同校验仍然生效。
3. 切换版本时打开**版本管理**，选择 AVAILABLE 保留版本或**最新已发布版本（刷新）**，点**刷新并激活**并确认对话框。保留版本的**选择此版本**只修改选项，不会自行激活。同一表单已经输入的连接字段会随激活一起提交。
4. 跳转后核对当前激活版本及配置修订，再查看**加载状态**。数据库激活与进程加载是两个独立观察结果。

本页从 OSS 读取已发布对象，不上传文件。先上传完整不可变对象，再发布索引；上传 H5 或修改 `versions.json` 本身不等于激活数据库配置。选择保留版本并激活后影响后续调用，已受理及在途请求继续使用冻结版本。调用如何使用版本见[户型运行时](/zh/backend/floor-plans)。

## 沿激活边界阅读

保存连接和激活版本都向 `/admin/three-vjia-sdk/{configuration_id}/activate` POST。表单携带 `csrf_token`、`expected_generation`、`expected_credential_revision`、`release_id`、Token 输入及 `request_timeout_seconds`。隐藏代次记录管理员实际读过的配置，防止旧页面覆盖其他管理员并发保存的结果。

```mermaid
sequenceDiagram
  participant A as 管理员
  participant B as 浏览器
  participant H as 后台处理器
  participant R as 版本与账户运行时
  participant D as 数据库
  A->>H: 1. GET 配置及加载证据
  H-->>B: 2. 渲染配置代次和凭据修订
  A->>B: 3. 保存连接或确认版本激活
  B->>H: 4. 同一表单 POST 会话、CSRF 和修订
  H->>R: 5. 解析版本并准备合同和账户
  Note over H,R: 目录、存储及 Redis 工作不占用短 SQL 锁
  H->>D: 6. 锁定版本和配置，重检管理员及修订
  alt 版本及修订仍匹配
    H->>D: 7. 提交激活及可选凭据替换
    H->>R: 8. 向进程发送预热提示
    H-->>B: 9. 跳转，展示数据库修订和本进程证据
  else 并发修改或版本不可用
    H-->>B: 7. 拒绝，重新加载核对后再重试
  end
```

| 步骤 | 固定版本源码 | 阅读问题 |
| --- | --- | --- |
| 1–2 | [admin_three_vjia_sdk:39](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L39) · [表单:24](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/three_vjia_sdk.html#L24) | 哪些值来自数据库，哪些来自当前运行时？ |
| 3–4 | [提交绑定:60](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin-three-vjia.js#L60) | 为何保存连接保持 `data-active-release`，激活版本却需要确认？ |
| 5 | [admin_activate_three_vjia_sdk:153](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L153) | 在哪里释放读取事务，再开始网络准备？ |
| 6–7 | [activate_sdk_configuration:70](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L70) | 为何在锁内重检 AVAILABLE、合同/清单摘要、配置代次和账号身份？ |
| 8–9 | [提交后通知:264](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/three_vjia_sdk.py#L264) · [加载分区:54](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/three_vjia_sdk.html#L54) | 为何已提交激活时仍可能等待进程同步？ |

短事务与版本退役共享发布锁，核对准确发布摘要，再检查配置代次。替换凭据还核对凭据修订、原账号身份及 refresh-attempt 所有权。激活有变化时递增配置代次，重复提交合法且未变化的激活可显示**已是最新**。提交后的预热通知尽力发送，失败只记日志，不撤销或误报已提交激活。

## 理解错误与加载证据

| 结果 | 含义与恢复 |
| --- | --- |
| `409 SDK_CONFIGURATION_CHANGED` | 配置、凭据或并发锁状态发生变化。重新加载，比较激活版本和修订，再重做计划中的修改；不要盲重提旧隐藏代次。 |
| `409/503 SDK_RELEASE_UNAVAILABLE` | 请求版本或合同当前不可用。核对发布、AVAILABLE 状态与摘要后再选择；显示旧 active ID 不会绕过该校验。 |
| `SDK_ACCOUNT_AUTH_REQUIRED`、`SDK_ACCOUNT_CREDENTIALS_REJECTED`、`SDK_ACCOUNT_IDENTITY_UNVERIFIED` | 账户准备未能确认可接受的同账号凭据。按恢复流程安装核验整对，不能切换账号身份绕过错误。身份服务不可用时可返回 503。 |
| `503 SDK_ACCOUNT_UNAVAILABLE` 或响应丢失 | 重试前检查当前配置，并结合账户/运行时恢复流程处理。结果不确定的 refresh 不能重放旧 refresh token。 |

**加载状态**展示当前处理请求进程的 `local_load_status`、配置绑定及原始证据，旁边列出数据库版本/摘要/修订。页面明确写着**全部实例同步状态未知**。数据库成功提示不证明每个 API/worker 实例已经加载该版本；其他进程需按部署验证流程检查。在途调用继续使用取得时的版本。

自动续期由唯一账号所有者负责，先加密持久化后继凭据，再发布 ready。已派发 refresh 结果不确定时，按手册重新安装核验的同账号整对，不要重放旧 Token。凭据续期不会升级 H5 版本。

源码阅读练习：对照 [test_sdk_tabs_credentials_and_existing_activation_payload:47](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/browser/test_admin_sdk_layout_browser.py#L47)与[test_sdk_connection_retains_active_release_even_when_not_available:453](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_three_vjia_sdk_admin.py#L453)。找出提交的 release ID，再定位后端独立的可用性校验。这些测试证明 UI/请求边界，不代表真实供应商验收。
