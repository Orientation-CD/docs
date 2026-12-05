# Trace 采样、限时采集与私有导出

管理员调查慢 `POST /v1/workflows` 时，先在[性能页](/zh/admin/performance)选择接口和匹配区间。指标曲线建立被观察群组，抽样 Trace 再把 API 请求与 worker 阶段、输入发布及执行关联起来。保留证据的 capture ID、sample ID、构建与代次。

## 控制与证据链

```mermaid
sequenceDiagram
  autonumber
  participant U as 管理员
  participant A as Admin handler
  participant R as Redis 策略
  participant P as API 和 worker
  participant W as 归档维护 worker
  participant D as SQL 与私有存储
  U->>A: 带 CSRF 开始有界接口采集
  A->>R: 原子占用范围及策略版本
  P->>R: 观察策略并确认版本
  P->>P: 接纳选定工作并传递内部上下文
  P->>D: 发布有界安全 Trace 块
  U->>A: 停止采集或等待入口截止
  A->>R: 关闭新入口并排空已接纳工作
  U->>A: 按 capture ID 准备下载包
  A->>D: 登记导出意图
  W->>D: 读取块并组包发布
  U->>A: 查询状态后认证下载
  A->>D: 核验回执版本 hash 和保留期
  A-->>U: 返回私有 ZIP 或单样本 JSONL
```

| 图中消息 | 跟读源码 | 已成立的事实 |
| --- | --- | --- |
| 1–2 | [admin_start_trace_capture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L66) · [TraceCaptureControl.start](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L317) | Redis claim 前已检查管理员、CSRF、已注册方法／路径、当前构建及配置时长。 |
| 3–4 | [TraceCaptureCoordinator](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_runtime.py#L636) · [pin_workflow_sampling](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/workflow_trace_carrier.py#L102) | 按已观察策略和内部传播记录，代次采样与持久 Workflow 状态一起固定。 |
| 5 | [CaptureChunkWriter](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_archive.py#L175) · [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27) | 证据发布具有有界所有权和不可变存储身份。 |
| 6–7 | [admin_stop_trace_capture](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L137) · [TraceCaptureControl.status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L357) | 新入口关闭，已有工作排空至硬截止时间。 |
| 8–10 | [admin_prepare_trace_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L160) · [app/core/trace_capture_export.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py) · [maintain_trace_capture_evidence](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/worker.py#L876) · [DiagnosticArchive.maintain_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L463) | 已接纳导出取得 ID，包在后续发布后就绪。 |
| 11–13 | [admin_trace_export_status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L224) · [admin_download_trace_export](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py#L250) | 下载重新检查私有权限、留存范围与精确对象证据。 |

## 固定采样与临时范围

固定策略分别设置 HTTP 和 Workflow 百分比，范围为 0～100，包含边界。默认策略为 HTTP 5%、Workflow 10%。保存推进版本，状态返回 API 角色和 worker 角色近期是否观察该版本的标记，这些角色标记不逐实例标识。策略持久化、角色已观察、全实例覆盖是不同检查点。见 [SamplingRates](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L242) 与 [TraceCaptureControl.sampling_status](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L303)。

临时采集选择已安装且获准的接口、构建及配置时长。阶段控制可带 expected revision 更新 selectors；过期或冲突范围返回 `409 TRACE_CAPTURE_BUSY`。已有工作保留有界排空权限，停止采集不会撤回供应商请求或改变业务结果。见 [TraceCaptureControl.update](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_control.py#L342) 与 [parse_selectors](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_policy.py#L9)。

`PERFORMANCE_TRACE_CAPTURE_LIMITS` 提供最大入口时长、排空时长、每候选字节数和控制保留期，Settings 默认空。`WORKFLOW_TRACE_WRITE_ENABLED` 默认 false，控制内部异步 Trace 写入及异步范围入口。`PERFORMANCE_ARCHIVE_ENABLED` 默认 false，选择持久归档路径。沿[环境配置](/zh/reference/configuration)设置，并核对实际进程可用性。核心指标通过独立 OpenTelemetry 路径持续采集。

## 跟随请求进入 worker

`RuntimeTracing.request_span` 使用空的外部 Context 建立 API 自有根。公共追踪头无法选择 parent、采样或采集权限。安全 `request_stage` 边界记录真实 handler／依赖工作。`workflow_trace_carrier` 在 ARQ 参数旁携带受信上下文，并在现有 run／outbox 事务中固定每代次一次采样决策。重试／重放沿执行身份读取该决策。见 [RuntimeTracing.request_span](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/runtime_tracing.py#L76)、[request_stage](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/request_stages.py#L244) 与 [app/core/workflow_trace_carrier.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/workflow_trace_carrier.py)。

Carrier 传播需要兼容读写程序和配置写入门。队列投递、子执行、已结束 Span 发布都可能不完整。导出后核对 manifest 中的 handoff 回执、attempt、代次及 parent 关系。缺少结束 Span 只说明最后观察边界；付费调用恢复仍依据持久供应商接受状态和重试分类。

## 认证控制路由

以下浏览器 Admin 路由使用管理员会话，变更请求需要页面 CSRF token。它们与公共产品 API 索引分开注册。见 [app/admin/__init__.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/__init__.py) 与 [app/admin/trace_capture.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/trace_capture.py)。

| 方法与路径 | handler 及行为 |
| --- | --- |
| `GET /admin/performance/sampling` | `admin_read_trace_sampling` 读取百分比、版本与观察状态 |
| `POST /admin/performance/sampling` | `admin_save_trace_sampling` 校验并保存百分比 |
| `POST /admin/performance/captures` | `admin_start_trace_capture` 创建或按版本更新获准范围 |
| `POST /admin/performance/captures/stop` | `admin_stop_trace_capture` 按 ID 关闭新入口 |
| `GET /admin/performance/captures/{capture_id}` | `admin_trace_capture_status` 返回 recording、stopping 或 drained、观察到的 producer 与传播状态 |
| `POST /admin/performance/captures/export` | `admin_prepare_trace_export` 为仍留存范围排队准备包 |
| `POST /admin/performance/captures/export-history` | `admin_prepare_daily_trace_export` 为获准接口／窗口排队准备日常证据 |
| `GET /admin/performance/captures/{capture_id}/status` | `admin_trace_export_status` 返回 pending、draining 或 ready 及回执覆盖 |
| `GET /admin/performance/captures/{capture_id}/download` | `admin_download_trace_export` 下载 ZIP，或用 `sample_id` 读取已接纳单样本 |

## 阅读下载证据

ZIP 按可用性包含 manifest、安全 Trace、指标和错误证据。日常证据可能标记 `retained_summaries_only`。逐样本完整性核对 parent／link 关系、预期已结束 Span 及 handoff 回执。`observed_complete` 描述该观察样本。缺少根、Span 冲突、截断、队列／大小丢失、worker 缺失均在清单中保留缺口。原生阶段统计使用自己的 Prometheus 分母和策略群组。见 [_sample_manifest](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py#L330) 与 [app/core/trace_capture_export.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/trace_capture_export.py)。

SQL 元数据索引不可变私有对象版本。下载按路径比较版本、hash、ETag 和大小，检查留存范围并发送私有缓存头。诊断过滤按原始观测时钟计算七天边界，重新发现或上传不能延长证据保留期。见 [app/core/diagnostic_archive.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py) 与 [PerformanceRetention](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_archive_retention.py#L40)。

## 失败与恢复检查

| 结果 | 后续处理 |
| --- | --- |
| `422 TRACE_SAMPLING_RATE_INVALID` | 使用 0～100 的有限百分比 |
| `422 TRACE_CAPTURE_SCOPE_INVALID` | 重载页面接口／构建、受支持 selectors 和配置时长 |
| `409 TRACE_CAPTURE_BUSY` | 读取当前 capture／revision，核对录制与排空状态 |
| `409 TRACE_EXPORT_QUEUE_FULL` | 保留 capture／export ID，查询已有状态后再准备 |
| `503 TRACE_CAPTURE_DISABLED` 或 `TRACE_CAPTURE_POLICY_UNAVAILABLE` | 检查实际进程配置、协调与存储可用性 |
| `404 TRACE_CAPTURE_NOT_ACTIVE` 或 `TRACE_EXPORT_NOT_AVAILABLE` | 核对 ID、保留期和发布回执后再判断证据可用性 |

准备、查询状态、下载是不同操作。需要重新登录时，使用同一个 observer 账号恢复已接纳的导出 ID。导出允许读取留存观测，供应商结果仍以业务记录中已确认的状态为准。

阅读源码夹具 [tests/test_trace_capture.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_trace_capture.py)、[tests/test_trace_capture_archive.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_trace_capture_archive.py)、[tests/test_native_core_metrics.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_native_core_metrics.py) 与 [tests/test_native_metrics_reader.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/tests/test_native_metrics_reader.py)。本轮文档审计将这些测试作为实现依据，应用／observer 验收使用其独立环境记录。
