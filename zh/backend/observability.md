# 观察 HTTP、Workflow 与细分阶段

从一个慢请求或已完成的 Workflow 开始。端到端指标展示同类操作随时间的变化，抽样阶段帮助定位耗时边界，私有 Trace 解释一次被观察到的执行。性能页把这些视图与所选接口或 Workflow 及其覆盖证据关联起来。

## 从已提交结果到曲线

```mermaid
sequenceDiagram
  autonumber
  participant A as API 或 worker
  participant M as OpenTelemetry MeterProvider
  participant C as OTLP Collector
  participant P as Prometheus
  participant D as 性能看板
  A->>M: 记录 HTTP 耗时或已提交 Workflow 结果
  M->>C: 周期导出累计直方图
  C->>P: 转发原生指标点
  P->>P: 执行 UTC 窗口记录规则
  D->>P: 有界读取固定或滚动窗口
  P-->>D: 返回桶 count sum 和覆盖证据
  D->>D: 展示估算曲线及保守异常证据
```

| 图中消息 | 跟读源码 | 检查点 |
| --- | --- | --- |
| 1 | [NativeCoreMetrics.observe](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py#L146) · [observe_on_commit](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/execution_performance.py#L78) | HTTP 总耗时与 Workflow 终态生命周期分别标识、按结果分类。结果在事务提交成功后记录。 |
| 2–3 | [NativeCoreMetrics](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py#L93) · [deploy/observability/collector.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/collector.yml) | 官方 SDK／exporter 管理聚合和周期导出，Collector 通过有界持久发送队列转发给 Prometheus。 |
| 4 | [source_expressions](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metric_windows.py#L70) · [deploy/observability/metric-windows.rules.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/metric-windows.rules.yml) | 记录规则从原生累计直方图生成带完整性保护的窗口证据。 |
| 5–7 | [NativeMetricsReader](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics_reader.py#L26) · [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py) | 看板有界读取原生数据，估算耗时并保留缺口、reset 与 producer 警告。 |

`NativeCoreMetrics` 为 HTTP 总耗时、Workflow 耗时和阶段耗时安装显式直方图桶。资源属性标识进程角色、构建、实例和环境。指标只使用受控的方法、路由、Workflow 和结果标签。request ID、Job ID、私有载荷和对象 URL 不进入这些指标维度。将 `APP_VERSION` 设置为部署提交，便于按构建调查。见 [app/core/native_metrics.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metrics.py)。

## 窗口与测量含义

| 证据 | 含义与读法 |
| --- | --- |
| HTTP 总耗时 | 请求处理经过的时间，包含准入和 handler，按 HTTP 结果分开 |
| Workflow 终态生命周期 | 已提交 completed／failed 结果对应的 Workflow 生命周期 |
| 阶段耗时 | 已结束且获准记录的阶段 Span，各自有执行次数和采样群组 |
| 实时压力 | 当前观察到的需求、处理 RPS、在途请求、队列深度／年龄、事件循环延迟和数据库争用 |
| 私有 Trace | 留存的抽样执行细节，附完整性及导出丢失证据 |

Prometheus 管理七天指标保留期。滚动窗口以一分钟分辨率覆盖之前五分钟；固定窗口为不重叠的五分钟区间。规则错峰执行，在封存 UTC 对齐窗口前留出 120 秒指标投递时间。页面截止时间表示最后一个完成观测的窗口。当前槽缺失就保留缺口；迟到数据不会静默改写已记录结果。结合[原生窗口运维](/zh/deploy/local-stack)、[app/core/native_metric_windows.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_metric_windows.py) 与 [deploy/observability/prometheus.yml](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/deploy/observability/prometheus.yml) 阅读。

窗口增量使用标准 Prometheus `increase`。外推会产生小数计数和桶权重，聚合、均值及分位数计算需要保留这些值。展示的 count 表示原生指标权重；业务记录和财务流水保留各自身份。概览曲线合并兼容的桶／count／sum，再用原生 `histogram_quantile` 估算 P50／P95。不能对接口分位数求平均来得到全局分位数。见 [app/core/native_performance_reports.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_performance_reports.py)。

来源覆盖、桶边缘完整性、实例连续性与计数器 reset 证据共同决定窗口能否比较。可选展示分位数缺失时，曲线留下缺口，其余有效证据仍可展示。不兼容、过期、溢出或部分来源保留警告。新指标记录采用 ordinary-increase 算法；切换指标算法需要独立授权的数据集流程。runbook 的历史回填针对有归属的 Prometheus 存储。见 [scripts/runbook.md](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/scripts/runbook.md)。

## 定位持续变慢

检测器使用已封闭的五分钟 P95 桶证据，每桶至少需要 20 个加权样本，以及之前十二个有效桶。候选桶的保守下界须达到或超过“基线中位数 × 1.25”和“基线中位数 + 50 ms”中的较大值。连续三个合资格桶形成持续变慢事件。成功 HTTP 群组与 completed／failed Workflow 群组各自保留身份。判断改善或退化前，先核对上下界和可比较覆盖。见 [detect_latency_anomalies](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L54) 与 [anomaly_identity](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_anomalies.py#L82)。

阶段视图回答下一层问题。每个阶段均值使用自己的次数和匹配采样群组。并行子阶段、父子阶段以及分位数可能重叠，定位边界时应结合根耗时与阶段均值。阶段统计读取原生指标 sum／count 证据，原始 Trace 归档提供执行细节。见 [native_stages](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/admin/native_performance.py#L96) 与 [stage_statistics](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/native_stage_distribution.py#L30)。

## 采样与持久私有证据

API 创建自有 Trace 根和安全阶段上下文，内部 carrier 关联 API 与 worker 执行。HTTP 与 Workflow 固定采样策略可在认证后的性能页分别配置。临时采集针对后续匹配工作记录选定阶段，已经进入的工作可以在有界硬截止时间内排空。完整控制链见[采集与导出](/zh/reference/flows/trace-capture-flow)。

开启后，SQL 归档元数据和不可变对象版本保留私有 Trace、诊断块、导出包与压力证据。原生指标管线写入 Prometheus。已退役的指标专用 SQL／对象由独立迁移和清理所有权管理。诊断保留期依据原始观测时间计算七天边界，上传或发现时间不能延长它。见 [DiagnosticArchive](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/diagnostic_archive.py#L27)、[app/core/performance_retention.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/performance_retention.py) 与[存储归属](/zh/reference/data-model)。

运行时独立于可选 collector／块归档开关初始化诊断保留期及其 SQL 元数据。受截止时间取消的遥测工作使用独立数据库连接池，每进程保留两个连接且 overflow 为零。估算连接容量时结合 [app/main.py](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/main.py) 与 [telemetry_database](https://github.com/Orientation-CD/YuanZhu-AI/blob/9f0b937649e0b6ad342680f9326e414e85204b48/app/core/database.py#L90) 阅读。

## 运维阅读顺序

1. 打开[性能页](/zh/admin/performance)，选择 HTTP 或 Workflow、时间窗口和结果。
2. 查看趋势、来源覆盖与持续变慢区间，结合基础设施 CPU、内存、重启和存储健康检查实时压力。
3. 选择接口或 Workflow，阅读阶段均值和根耗时，保留构建与采样群组。
4. 打开仍留存的 Job，或准备私有 Trace 导出，关联 request、run、Operation、Submission 和代次。
5. 操作前阅读持久恢复分类，供应商 `UNKNOWN` 沿[有界恢复链](/zh/backend/workflows#unknown-recovery)处理。

Liveness 证明 HTTP 进程有响应，readiness 检查有界 DB／Redis 访问。worker、供应商和输出发布在[运行排障](/zh/reference/flows/runtime-debugging)中各有独立检查点。
