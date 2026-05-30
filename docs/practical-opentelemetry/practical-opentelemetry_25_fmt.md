# 索引

## A

- `访问日志`
- `addLink()` 方法
- 应用日志记录
- 应用所有者
- 应用性能监控 (APM)
- `asMap()` 方法
- 审计日志
- 自动埋点库（参见 埋点库 资源 SDK）
- 自动关联

## B

- 数据袋 (Baggage)
- 数据袋 API
- 数据袋数据结构
- `BatchLogRecordProcessor`
- `BatchSpanProcessor`
- `buildAndRegisterGlobal()`

## C

- `Call.Factory`
- 基数爆炸
- 载体
- 云原生环境
- CNCF 项目
- 无采集器模型（优势，缺点）
- Kubernetes 采集器（组件，部署，Docker Compose，导出器，扩展，Kubernetes，Linux，MacOS，命名格式 `otlp/otlp/differentport`，接收器，管道，处理器，批处理特性，`memory_limiter` `/processor` 路径遥测管道，仓库，服务，管道属性）
- 遥测独立包
- TLS 配置
- 厂商无关解决方案
- Windows
- YAML 配置
- 复合传播器
- 配置存储代理
- 配置传播器
- 构造函数与插件接口
- 上下文
- 上下文 API
- `wrapSupplier()` 功能
- `Context.current()`
- `ContextKey` 类
- 上下文传播
- 贡献包
- 控制系统理论
- `Counter.add()`
- 适得其反的模式
- 跨服务上下文
- 自定义埋点

## D

- 延迟遥测
- 依赖注入
- 部署模型
- 分布式系统
- 分布式追踪
- `docker-compose.yml`

## E

- 赋能团队
- 工程团队
- `EventLogger` 接口
- 事件 API 接口
- `Executor`/`ExecutorService`
- 执行器框架，Java
- 样本（自动配置，`ExemplarFilter`, `ExemplarReservoir`，特性，钩子，信息，Prometheus）
- 导出器
- 扩展

## F

- `forceFlush()` 函数

## G

- 网关模型（优势，图表值，导出器，Helm Chart，Kubernetes，`opentelemetry-collector`，Prometheus，遥测赋能团队）
- `get()` 方法
- `GlobalOpenTelemetry.get()`
- Google 核心网页指标
- Gradle 依赖
- Gradle 项目

## H

- `HashMap`
- 基于头的采样
- 直方图
- `histogram.record()`
- HTTP 请求

## I

- 实现模型
- 埋点代理
- `埋点库 Docker Compose 堆栈 docker-compose.yml`（简单遥测管道，`dropwizard-example` 实现模型）
- Java 代理（参见 Java 代理）
- Java 独立埋点
- OpenTelemetry 语言
- OpenTelemetry 项目
- `otel-collector` 容器
- 零接触模型
- 埋点范围
- 国际单位制 (SI)
- 互操作性

## J

- Jaeger
- Java 代理（应用自动埋点 JVM 内存，Prometheus 中的指标，下载，导出器，扩展属性，资源，抑制自动埋点，追踪 `/people` 操作，Jaeger）
- Java 应用
- Java SDK
- Java 服务提供者接口 (SPI)
- Java 独立埋点

## K

- Kubernetes
- Kubernetes 集群

## L

- `Logger`
- `LoggerProvider`
- 日志记录（访问，聚合函数，应用日志，审计，挑战，事件，监控，格式/框架，基础设施组件，指标，可观测性，OpenTelemetry 采集器操作符 *vs.* 跨度 追踪 事务 用例）
- 日志记录 API（定义，事件 API 接口，`GlobalLoggerProvider`，属性，`LoggerProvider`）
- `LoggerProvider` 接口
- 日志记录器 日志 API 接口
- OpenTelemetry 日志记录框架（附加器，启动过程，采集器上下文注入器，Docker Compose 日志消息，用于导出的 OTLP）
- 日志记录 SDK（属性限制，导出器，实现，Java 代理 Logger 实现，`LoggerProvider`，处理器）
- 日志 `LogRecord`

## M

- `mainOp()` 方法
- `mainOp` 跨度
- `makeCurrent()` 函数
- 映射诊断上下文 (MDC)
- 平均检测时间 (MTTD)
- 平均修复时间 (MTTF)
- 平均识别时间 (MMTI)
- 平均认知时间 (MMTK)
- 平均恢复时间 (MMTRec)
- 平均解决时间 (MMTRes)
- 平均验证时间 (MMTV)
- 测量值
- `META-INF/services`
- 指标基数
- 指标（聚合，后端，客户端，数据流，数据点，仪表盘，图形绘制，`http.status_code`，`http.url` 属性，用途，重聚合信号，单请求持续时间聚合，URL，用途）
- 指标 API（埋点注册，重复，识别，Java 实现，单调性，OpenTelemetry 规范属性，同步/异步埋点类型，优势，Attributes 类，`Counter`, `Histogram`, `ObservableCounter`, `ObservableGauge`, `ObservableUpDownCounter`, `UpDownCounter`，用例，计量器/计量器提供者，公共接口 SDK）
- 指标约定
- 指标 SDK（聚合，桶直方图，默认，丢弃，指数直方图，函数，埋点类型，最后值，求和，聚合时间性，应用所有者，累积时间性，增量时间性，样本，埋点作者）
- Maven 构件
- `Meter` 实例
- `MeterProvider`（配置，创建函数，Java `MetricReader` 自动配置特性，`Histogram` 埋点/指标视图，`MetricProvider`，`otel.metric.export.interval`，`OtlpGrpcMetricExporter`，`PeriodicMetricReader`，`PrometheusHttpServer`，属性值，OTLP 格式，处理器，基于推送的导出器，职责）
- 视图（Java `MeterProvider`，指标视图，多重视图，属性）
- 迁移
- 单调性
- 传播上下文的多信号
- 多重追踪上下文传播器
- `myExecutor.submit()`

## N

- 节点代理模型（图表值，采集器，Kubernetes 模式选项，`node-exporter/kube-state-metrics`，Pod，预设配置，接收器）
- 非概率采样

## O

- 可观测性（上下文 上下文传播 应用代码，跨团队协作，部署，分布式系统，启用导出器，已埋点组件，Node 应用，`opentelemetry-js`，操作/外部调用服务器跨度名称，服务采用，服务所有者，服务，跨度，子系统，遥测上下文，遥测赋能团队，追踪，单元测试，用户设备，持续部署管道，控制系统理论，关联调试工作流，告警与仪表板，上下文数据，工程团队，工程师，外部输入，Kubernetes，学习/改进，日志，指标，复盘过程，问题，语义约定，遥测赋能团队，分布式系统故障排除目标，事件响应生命周期，事件响应时间线，Kálmán, R.E.，逻辑方法，微服务架构，监控领域，MTTD, MTTF, MTTK, MTTR, MTTV, N+1 冗余系统，性能回归，分布式系统服务，遥测问责概念，容器，成本，数据传输/基数，部署，赋能，Kubernetes，限制，负载，优化，管理指标，所有权，采样技术，团队，用户，遥测数据，事务性系统，供应商，价值）
- `ofDoubles()` 方法
- `OkHttp` 埋点
- `OkHttpTracing` 埋点
- OpenCensus
- 开源项目
- OpenTelemetry（API，架构概览，变更，遥测格局，CNCF 沙箱项目，分布式系统语义约定，互操作性，可观测性，开源，开放标准，现状，SDK，语义约定，参见 语义约定，遥测信号类型，供应商附加值，供应商 *vs.* 开源界限）
- OpenTelemetry 采用（绿地环境，OpenCensus，OpenTracing 遥测客户端）
- OpenTelemetry 采集器
- OpenTelemetry 发行版
- OpenTelemetry 增强提案 (OTEP)
- OpenTelemetry 日志记录

- OpenTelemetry 协议 (OTLP)

- OpenTelemetry 规范（API，数据袋，采集器，组件，上下文 API，跨语言，跨平台，设计指南，功能冻结状态，埋点库，日志，长期支持机制，指标，开源，流程项目，OTEP，OTLP，传播器 API，资源，SDK，信号生命周期，已弃用，实验性，移除，稳定，信号，规范文档，追踪，版本 1.0.0）

- OpenTelemetry 应对方案

- OpenTracing

- 运维监控

- `otel-collector` 容器

- `otel-collector.yml`

- `otel.experimental.resource.disabled-keys`

- `otel.javaagent.extensions` 系统

- `otel.java.disabled.resource-providers`

- `otel.java.enabled.resource-providers`

- `otel.logs.exporter` 属性

- `otel.resource.attributes`

- OTLP 导出器

- OT 追踪传播器

## P, Q

- 父跨度

- 支付服务

- 概率采样（采集器处理器 `ParentBased` 属性，采样器，采样率，跨度，追踪/跨度，tracestate，调整计数，一致性，`ConsistentProbabilityBased` 或 供应商标签，`ParentBased` 采样器，`ParentConsistentProbabilityBased`，p 值，r 值，已采样标志，跨度，`TraceIdRatioBased`）

- 追踪平台

- 追踪 SDK

- 处理器

- Prometheus

- 传播器 API（B3 载体 客户端/服务器 包，复合传播器，消费者/生产者 埋点 包，提取操作，`HashMap`，注入操作，Jaeger OT 追踪传播器，`TextMapPropagator`，W3C Baggage，W3C TraceContext）

- 协议（导出器配置，特性，OTLP，OTLP/gRPC，OTLP/HTTP，模式）

- Python

## R

- 真实用户监控 (RUM)

- 接收器

- `recordException()` 方法

- 资源

- 资源约定

- `Resource.getDefault()` 方法

- `Resource` 实例

- 资源 SDK

- `runAsync()`

## S

- 采样机制

- SDK

- 搜索引擎优化 (SEO)

- 语义约定（云提供商区域，横切关注点，定义，目标，指标，资源，遥测模式，追踪）

- 语义

- `service.instance.id`

- 服务等级协议 (SLA)

- 服务等级目标 (SLO)

- `service.name`

- `service.namespace`

- 服务所有者

- `service.version`

- `setAllAttributes()` 方法

- `setNoParent()`

- `setRequestProperty()`

- `shutdown()` 函数

- 边车代理模型（优势，缺点，Kubernetes，`opentelemetry-operator`）

- `SimpleLogRecordProcessor`

- `SimpleSpanProcessor`

- `slumber()` 方法

- 软件系统

- 跨度（`addLink()` 方法，属性，CLIENT，上下文，结束时间戳，事件，粒度，`innerMethod()`，内部操作，INTERNAL，限制属性，链接，主要操作，`myMethod()`，名称，父级，处理器，SERVER，`Span.current()`，`SpanKind`，开始时间戳，状态，传输和存储成本，`SpanContext`，`span.makeCurrent()`，拆分追踪 即发即弃任务）

## T

- 基于尾的采样（方法，限制，维护，OpenTelemetry 采集器，采样策略，跨度）

- 遥测

- 遥测后端

- 遥测上下文

- 遥测数据

- 遥测赋能发行版（工程团队，因素，抽象层，迁移价值，信号）

- 遥测赋能团队

- 遥测埋点

- 遥测噪声

- 遥测模式

- 遥测信号

- `TextMapPropagator`

- 时间序列

- 追踪

- 追踪传播器

- `Tracer`（属性，埋点范围，名称，模式 URL，版本）

- `TracerProvider`

- 追踪采样（外部信息，可观测性，跨度，遥测数据，传统日志记录）

- 追踪 API（向现有跨度添加属性，定义，`dropwizard-example` 搭配 `job.title`，错误，异常，Java 跨度，参见 跨度，追踪器提供者，追踪器，追踪异步任务）

- 追踪约定

- 追踪 SDK（导出器，ID 生成器，资源，采样器，跨度限制，跨度处理器，W3C TraceContext）

- 事务

- 十二要素应用方法论

- 遥测信号类型

## U

- 使用率-饱和度-错误 (USE) 方法

## V

- 供应商附加值

- 供应商特定 APM 代理

## W

- W3C Baggage 传播器

- W3C TraceContext（HTTP 请求头，OpenTelemetry 项目服务，跨度 ID，通过 HTTP 请求头的追踪上下文传播，追踪标志，追踪 ID，追踪状态）

- W3C TraceContext 传播器

## X, Y

- `XMLHttpRequest` (XHR)

## Z

- 零接触模型