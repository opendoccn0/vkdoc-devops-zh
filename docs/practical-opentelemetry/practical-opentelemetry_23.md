# 排版后的内容

**遥测赋能功能**对于组织内的技术采用至关重要，其核心目标在于减少迁移工作、建立合理的默认设置（使遥测数据能在不同服务和信号之间关联）、推广开放标准，并确保可观测性的价值得以实现。本质上，要在整个组织内有效实施可观测性，需要制定一套内部的意见性标准，且这些标准应尽可能易于采用。

**提示**

遥测赋能应专注于最大化整个组织提升可观测性所获得的价值，同时确保阻力最小的路径正是遵循仪表化最佳实践的路径。

在现代化环境中运营的中大型组织里，遥测赋能通常内嵌于平台工程团队中。投资平台工程可以通过分担以下工作来提升产品团队的速度：研究新技术、开发工具链和工作流、确认与现有工具的集成、确保安全标准等。这些团队负责在现有技术之上提供一层抽象（以内部库、模板或 Docker 镜像的形式），以实现对通用概念的意见性处理方法。当我们考虑遥测时，这一抽象层可以包括以下内容：

*   遥测导出器，附带关于端点、协议、格式或聚合时间粒度的默认配置。例如，使用默认主机名解析到收集器网关，既有利于服务所有者（他们无需关心任何遥测后端的变化），也有利于平台工程师（他们可以在将遥测数据导出到后端之前按需处理，包括采样、限速、混淆等）。
*   上下文传播器，确保这些传播器的选择和顺序能正确地在运行不同版本的服务之间传播上下文。
*   开箱即用的配置，涵盖仪表化包、度量视图和资源属性，这些配置根据服务部署的环境进行定制，同时考虑不必要的遥测传输和处理成本。
*   OpenTelemetry 收集器网关、代理或自动注入的边车容器，它们预先配置了上述所有配置，并允许遥测维护人员轻松地推出对管道的更改。
*   针对传统仪表化的 API 适配层和桥接器，使团队能够以自有节奏逐步迁移到 OpenTelemetry API，同时受益于标准的遥测传输和仪表化。

为了帮助提供部分功能，一些供应商推出了自己的`OpenTelemetry 发行版`。这些发行版对所有类型的组织都很有用，尤其是那些可能没有足够工程人力来专门组建整个遥测赋能团队的小型组织。发行版不应与供应商特定的实现或 OpenTelemetry SDK 或仪表化包的 fork 混淆，它们不包含任何在 Apache v2.0 许可证下的公共 OpenTelemetry 仓库中不可用的插件或任何其他功能。客户端发行版只是使用特定供应商推荐的一组意见性默认配置来配置 OpenTelemetry SDK、插件和仪表化库，以便与其功能集成，确保兼容性。类似地，收集器发行版包含一组经过供应商验证的建议接收器、处理器和导出器，用于将遥测数据导出到其后端。

### 采用 OpenTelemetry

在选择关注的信号之后，并在供应商提供的发行版或赋能团队提供的其他集成的帮助下，服务所有者可以开始采用 OpenTelemetry。具体方法取决于相关服务中现有的仪表化情况。

#### 全新环境

新服务以及当前未针对特定信号进行仪表化的服务，通常限制较少，可以原生采用 OpenTelemetry，无需进行迁移。在这种情况下，只要 OpenTelemetry 库在特定语言中是稳定的，服务所有者就可以遵循本书迄今提供的建议，使用 OpenTelemetry API 和 SDK，并配置仪表化库和插件。

一般来说，评估仪表化库生成的遥测数据（如果库已为此目的进行了仪表化，则评估原生 OpenTelemetry 生成的遥测数据）是一个不错的起点。自动仪表化应始终优先考虑。它不仅省去了为服务手动仪表化的工作，还能确保其生成的遥测数据符合预期，并且可以作为库升级的一部分进行维护。在大型部署中，可能需要通过度量视图或属性/资源处理器进行调整，以确保生成的遥测数据的量和基数不会给遥测系统带来不可预见的成本或负载。一种方法是在开发或预发布环境中启用仪表化库，并推算生产流量下的数据量。

大多数服务都有需要自身仪表化的自定义业务逻辑。为了对这些概念进行仪表化，服务所有者应遵循最佳实践，并在着手之前始终考虑特定信号的用途。OpenTelemetry API 中的不同信号可以类比为歌曲中的乐器。每种信号都有自己的优势，过度使用其中一种通常不是弥补其他信号不足的最佳方式（作为一名鼓手，我对此深有体会）。

当涉及到对一组服务进行仪表化时，正如我们将在第`12`章中讨论的，一个很好的做法是从小处着手，然后逐步向外扩展仪表化，将同一子系统中的服务连接起来。



#### 与 OpenTracing 的兼容性

`OpenTelemetry` 追踪 API 的设计很大程度上受到了 `OpenTracing` 的影响。因此，OpenTelemetry 社区从早期就认识到，从一种技术迁移到另一种技术不应是痛苦的，并且在可行的情况下应支持向后兼容性。将追踪 API 与其实现解耦的模式在 `OpenTracing` 中已经存在。这使得可以创建一种追踪器实现，将调用 `OpenTracing` API 的请求桥接到等效的 `OpenTelemetry` API，即所谓的 *OpenTracing Shim*。在 Java 中，此功能由 `opentelemetry-opentracing-shim` Maven 构件提供。可以从已配置的 `OpenTelemetry` 实例创建与 `OpenTracing` 兼容的追踪器，并将其注册到 `OpenTracing` API，如下所示：

```
# 创建与 OpenTracing 兼容的追踪器
Tracer tracer = OpenTracingShim
.createTracerShim(openTelemetry);
# 在 OpenTracing API 中注册追踪器
GlobalTracer.registerIfAbsent(tracer);
```

图 11-1 描述了 `OpenTracing Shim` 的一般行为，它充当一个追踪器实现，将调用中继到 `OpenTelemetry` 追踪和 Baggage API。在底层，单个 `OpenTelemetry` 实例将处理所有功能，允许在同一代码库中使用两种 API。

![](img/536843_1_En_11_Fig1_HTML.png)

一个网络桥接始于传入的 HTTP、gRPC、已检测的中间件，并最终连接到 `OpenTelemetry SDK`。它通过一些组件（如 `OpenTracing API`、`OpenTelemetry Shim` 等）导出跨度信息。

**图 11-1** 提供通往 OpenTelemetry 桥接的 OpenTracing Shim

有了该 shim，任何已使用 `OpenTracing` 进行检测的服务端和客户端库都可以使用底层的 `OpenTelemetry` 传播器 API 来提取和注入上下文。这意味着它们可以同时使用多个传播器（这在 `OpenTracing` 中不支持），从而允许无缝过渡到 W3C TraceContext，同时在同一追踪中支持多个尚未迁移的服务，而不会“打破链”。它还允许在同一追踪中，使用 `OpenTracing` 和 `OpenTelemetry` API 集成可选的 `OpenTelemetry` 检测库或应用程序代码。服务所有者可以在完全移除 `OpenTracing` 之前，逐步将其检测库替换为等价的 `OpenTelemetry` 版本，并修改应用程序代码以使用 `OpenTelemetry` API。

`OpenTelemetry` SDK 可以配置为以之前 `OpenTracing` 追踪器使用的相同格式导出数据，如果需要，也可以以扇出方式导出其他格式。这使得那些在迁移到 `OpenTelemetry` 的同时也在更换遥测后端的组织，能够在服务不中断的情况下完成操作，为服务所有者提供迁移仪表板、警报等的时间。

然而，存在几个显著的不兼容性：

-   在 `OpenTracing` 中，baggage 是追踪的一部分。在 `OpenTelemetry` 中，`Baggage` API 与 `Tracing` API 是解耦的。这意味着，尽管 baggage 可以通过底层的 `OpenTelemetry` API 正确提取，但如果之后在给定跨度上使用 `OpenTracing` API 修改了它，它可能不会被向前传播，因为 `OpenTelemetry` API 并不知道给定跨度上下文与其（`OpenTracing`）baggage 之间的关系。

-   那些在 `OpenTracing` 中不支持隐式上下文传播，但在 `OpenTelemetry` 中支持的语言（例如，通过异步钩子实现的 JavaScript），可能会发现在显式传递并激活一个跨度上下文后，上下文未能正确传播（激活的上下文可能与 `OpenTelemetry` 管理的隐式上下文不同）。

还存在其他次要的不一致之处，通常副作用影响较小：

-   除了 `error` 标签（该标签会转换为 `OpenTelemetry` 跨度状态）之外，语义约定的映射不会自动处理。

-   在 `OpenTracing` 中，跨度类型可以在跨度创建后修改；这在 `OpenTelemetry` 中是不可能的。

-   跨度间的 `FOLLOWS_FROM` 引用会转换为跨度 `Link`。

#### 与 OpenCensus 的兼容性

作为合并到 `OpenTelemetry` 中的另一个前驱项目，`OpenCensus` 用户可以通过一种向后兼容的方法受益，以进行逐步迁移。这可以通过 *OpenCensus Shim* 来实现。除了追踪功能之外，此 shim 还将 `OpenCensus` 指标的使用桥接到 `OpenTelemetry` API。在 Java 中，`opentelemetry-opencensus-shim` Maven 构件包含了这两个 shim。

`OpenCensus` 追踪 shim 遵循与 `OpenTracing Shim` 相同的方法，配置一个追踪器实现，将来自 `OpenCensus` 的调用翻译到底层的 `OpenTelemetry` 实例。根据语言的不同，配置此追踪器的方法可能有所不同。这是因为 `OpenCensus` 在其 API 的同时提供了一个实现，而 `OpenTracing` 则要求全局注册一个给定的实现。例如，在 `OpenCensus` Java 中，一个 `Tracing` 类负责处理 `TraceComponent` 的全局实例，该类在类加载时初始化，该实例又持有所有追踪组件的实例和配置。当 Java 应用程序中包含 `OpenCensus` shim 依赖项时，它会在 `Tracing` 初始化期间通过反射加载，覆盖默认的 `TraceComponent` 实现。除了移除 `OpenCensus` 导出器转而使用 `OpenTelemetry` 的导出器之外，服务所有者无需执行其他操作。

也有一些已知的不兼容性：

-   在 `OpenCensus` 中，父跨度可以在跨度创建后指定。这在 `OpenTelemetry` 中是不可能的，在 `OpenTelemetry` 中，跨度的父级是在构建跨度时传递的，并且不可修改。这可能导致父子关系不一致。

-   `OpenTelemetry` 也不允许在跨度创建后添加跨度链接。任何在事后添加了链接的 `OpenCensus` 跨度，这些链接都不会被应用。

-   `OpenTelemetry` 不支持基于跨度的采样器（`OpenCensus` 支持）。这只能在构建 `TracerProvider` 时配置。

-   某些 `OpenCensus` API 支持 `debug` 和 `defer` 标志（以及 `sampled` 标志）作为跨度上下文的一部分。各个实现会尽力处理这些标志。

尽管 `OpenCensus` 指标的 `OpenTelemetry` 规范尚未稳定，并且它依赖于像 `MetricProducer` 这样的实验性指标 API 组件，但一些实现已经开始提供实验性包。例如，在 Java 中，`OpenCensus` 指标的支持是通过一个 `MetricReader` 的实现来实现的，该实现在自身附加到现有 `MetricReader` 上，并使用 `MetricProducer` 从 `OpenCensus` 拉取测量值，并将其转换为 `OpenTelemetry` 格式。一些已知的不兼容性包括不支持 `GaugeHistogram` 类型、基于上下文的属性（标签）或 `SumOfSquaredDeviation` 字段，这些都会被 shim 丢弃。



#### 其他遥测客户端

尽管 OpenTelemetry API 仅提供对 OpenTracing 和 OpenCensus 的向后兼容性，但 OpenTelemetry 采集器可以通过支持流水线接收多种格式的数据、处理数据以采用命名约定及其他标准，并以通用格式导出数据，从而帮助从其他遥测客户端迁移。

例如，使用 Prometheus 客户端的应用程序无法自动迁移到内部使用 OpenTelemetry 指标 SDK。每个手动埋点的指标都需要进行适配。Prometheus 和 OTLP 在拉取和推送指标导出方式上的差异使这一过程更加复杂。然而，如图 11-2 所示，可以使用采集器边车模式从应用程序容器中抓取 Prometheus 指标，接收新适配指标的 OTLP 数据（或不同端口上的 Prometheus 数据），在通用流水线中处理以标准化命名约定，并以所用遥测后端支持的格式导出（可以是基于拉取或推送的格式，例如 Prometheus 远程写入协议）。这允许服务所有者逐个迁移指标，而非一次性发布，并在不改变这些指标的任何消费者（仍可从同一 Prometheus 端点拉取指标）的情况下验证其行为。此外，尽管仪表盘和告警需要适配，但使用 `telemetry.sdk.name: opentelemetry` 属性标注指标，可以允许通过 Prometheus 和 OpenTelemetry 客户端生成相同的指标而不会产生聚合冲突（各自将形成不同的时间序列），并在目标后端验证正确性。

![](img/536843_1_En_11_Fig2_HTML.png)

应用程序副本的网络桥接包含应用程序容器和 OpenTelemetry 采集器边车（用于执行拉取和推送操作）的组件。

**图 11-2** 通过 Prometheus 客户端生成的指标的逐步迁移

其他迁移可能更为直接，尽管这取决于具体环境。例如，用 OpenTelemetry 采集器替换 Statsd 边车，或让日志框架启用 OpenTelemetry 附加器与埋点，以提升其在可观测性方面的价值。

### 总结

OpenTelemetry 的互操作特性使组织能够逐步将埋点整合到开放标准中，简化部署，并实现信号与服务之间更高程度的关联。使用 OpenTracing 和 OpenCensus 的服务可以受益于向后兼容性，而 OpenTelemetry 采集器则有助于合并来自其他客户端导出的遥测数据的导出流水线。

尽管这些工具和特性可以减少迁移工作量，但组织仍应考虑投入工程时间实现遥测能力集中化，以减少迁移需求，并确保在多个部署中遵循标准与最佳实践。为提供通往这些标准的便捷路径，在第 12 章中，我们将探讨遥测赋能团队如何推动埋点调试工作流程的变革，以最大化从可观测性解决方案中获取的价值。

