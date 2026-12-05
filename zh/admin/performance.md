# 调查慢接口或慢 Workflow

使用独立管理员账号打开 `/admin/performance`。页面展示实时压力、HTTP 或 Workflow 耗时趋势、持续变慢、阶段细节和私有证据控制。浏览器登录会替换该管理员此前的活动会话，观测压测时应使用与负载管理员不同的账号。

## 先选择观测群组再展开细节

选择 **HTTP 总耗时**或 **Workflow 端到端耗时**，可用窗口为 1h、6h、12h、24h 和 7d。HTTP 默认选择成功 `2xx`，Workflow 默认选择 `completed`；其他结果或全部结果需要显式选择。选择单个已注册接口或 Workflow 类型后查看细分阶段。见 [_dashboard_selection](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py#L101) 与 [app/templates/admin/performance.html](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/templates/admin/performance.html)。

趋势读取原生 Prometheus 记录规则。P50／P95 曲线是所选群组的直方图估算值。原生 `increase` 会外推累计计数器，因此 count 可能为小数。页面 UTC 截止时间和来源警告说明哪些完整窗口参与了计算。比较时保持结果、构建和覆盖匹配。见[测量含义](/zh/backend/observability)。

| 页面区域 | 用法 |
| --- | --- |
| 实时指标 | 比较传入需求、已处理吞吐、在途请求、错误与准入等待，调查瓶颈时展开队列年龄、事件循环延迟和 PostgreSQL 压力 |
| 趋势与阴影区间 | 沿窗口观察变化，阴影表示有保守桶证据支撑的持续变慢 |
| 已覆盖接口排名 | 从已观察 HTTP 接口排名进入，再查看该接口的时间区间和阶段细节 |
| 根与阶段细节 | 分别读取根估算值及各阶段均值／次数，保留采样群组和构建 |
| 追踪控制与导出 | 查看已记录覆盖，选择批准的范围，准备已留存的私有证据 |

持续变慢检测要求五分钟桶至少有 20 个加权样本、十二个有效基线桶，以及连续三个合资格桶。它使用保守桶边界与基线比较，曲线展示估算值和检测证据在调查中各有用途。见 [detect_latency_anomalies](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L54)。

## 阅读阶段树

选择单个接口或 Workflow 后，`native_stages` 读取原生阶段统计。均值来自各阶段自己的 sum／count 和策略群组。固定采样与临时范围采集可以产生不同群组。阶段缺失、reset、来源过期或阶段序列溢出都会保留在报告中。父子及并行阶段可能重叠，解读累计阶段耗时前，先沿源码解释真实执行顺序。见 [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) 与 [app/core/native_stage_distribution.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_stage_distribution.py)。

**临时提高接口采样率**控制作用于后续选定阶段。变更有版本，并传播到已观察进程。页面确认描述这些观察到的 producer，传播未确认和调用链不完整状态仍需保留。具体采集／导出过程见 [Trace 采集](/zh/reference/flows/trace-capture-flow)。

## 刷新、健康与缺失数据

详情每 60 秒刷新，实时压力每 10 秒刷新；隐藏标签页暂停刷新，页面保留筛选、详情和图表位置。`/admin/performance/refresh` 返回认证后的 HTML，`/admin/performance/live` 返回认证后的压力 JSON。历史选择无效时返回 `422 PERFORMANCE_HISTORY_SELECTION_INVALID`。见 [app/static/admin.js](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/static/admin.js) 与 [app/admin/performance.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py)。

Workflow 健康还展示 SQL 活动状态和最后记录的唯一终态总量。耗时指标权重、代次结果、唯一 Job 数各自回答不同问题。不完整终态总量保留不完整／可能陈旧的警告，不能据此可靠解读失败率。实时压力覆盖已观察到的进程，基础设施 CPU、内存、重启和存储监控提供其他证据。

Prometheus、追踪协调或存储不可用时，应保留页面明确的 unavailable／partial 状态。空趋势不能证明没有流量。私有归档发布可能晚于业务执行。沿[运行排障](/zh/reference/flows/runtime-debugging)关联 request／Job／run／Operation／Submission／代次，重试前阅读恢复分类。

## 实现与留存证据

| 源码 | 职责 |
| --- | --- |
| [_performance_page_context](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/performance.py#L211) | 组织有界原生历史、健康及匹配 Job 证据 |
| [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py) | 聚合原生窗口、展示估算值及覆盖 |
| [NativeMetricsReader](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics_reader.py#L26) | 控制 PromQL 查询及时间／字节边界 |
| [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) | 阶段统计与匹配私有采集范围 |
| [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27) | 持久元数据及不可变私有证据 |
| [app/core/performance_retention.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_retention.py) | 原始观测时钟与诊断保留边界 |

视频调查保留报告的 `runtime_version`，同时记录后端构建、镜像摘要、任务与代次。缺少运行版本时保持未知。客户端诊断导出脱敏凭据／签名 URL 以及受保护客户字段，用于关联观测与构建。业务接受及钱包效果仍记录在正常服务端记录中。见 [app/conversion/video_jinqiu_adapter.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/conversion/video_jinqiu_adapter.py) 与[诊断阅读](/zh/reference/flows/runtime-debugging)。
