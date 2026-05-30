# 8. 日志记录

日志是最早期的遥测形式之一。因此，这种信号受益于许多语言的原生支持以及成熟的框架，这些框架允许生成结构化或非结构化的事件。在撰写本文时，OpenTelemetry 日志规范仍在开发中，处于实验阶段。因此，本章中使用的概念和例子可能会发生变更。尽管如此，即使在这个早期阶段，规范也考虑到为了支持日志解决方案的悠久历史，OpenTelemetry 日志 API 和 SDK 必须与现有框架和协议集成，而不是从零开始。在本章中，我们将介绍 OpenTelemetry 如何与现有解决方案集成，以及应用程序日志记录在现代可观测性中的目的。

## 日志在可观测性中的目的

在前面的章节中，我们已经了解了指标（metrics）和链路追踪（tracing）如何满足可观测性的主要目的：收集关键性能指标、断言系统状态、检测异常以及发现回退的根本原因。指标提供稳定且完整的信号，这些信号可以链接到采样的追踪数据，从而为单个操作提供高粒度的上下文。这引出了一个问题：日志在现代可观测性中扮演什么角色？

探索应用日志目的的一个好方法是分析那些传统上由日志满足的用例，哪些现在更适合用其他遥测信号。在分布式追踪普及之前，应用程序通常使用日志来检测与单个事务相关的高粒度数据，例如访问日志、异常以及其他描述处理请求的服务内部状态的内部消息。这带来了一些挑战：

*   即使能够使用 `Context` API，日志也缺乏分布式追踪的预定义结构。在没有追踪背景的情况下，可观测性平台很难跨服务和操作关联日志。

*   没有追踪上下文，日志采样变得困难且意义不大。当一个操作失败或其持续时间超过预期时，我们通常希望查看同一事务中其他服务的遥测数据，以提供更多调试上下文。日志事件只能被单独考虑，因此，即使可以存储所有 `ERROR` 级别的日志而只存储一部分 `INFO` 或 `DEBUG` 日志，同一事务中其他服务或操作的状态也无法在采样决策中得到体现。这最终意味着组织内部很少对日志进行采样。在大规模场景下，这可能会产生高额成本而调试价值甚微，因为大多数日志并不对应“有趣”的操作（即值得调试的操作）。

在大多数情况下，对于可观测性目的，追踪是比日志更好的信号，用于检测分布式事务中发生的操作。这并不意味着标准的、未采样的访问日志没有用处。这种日志记录可以视为一种审计日志，在安全或威胁检测等领域至关重要。在这些情况下，采样是不可行的。然而，这些目的的数据需求与可观测性系统的需求是正交的。它们更倾向于数据集的完整性和更低的存储成本，并且可以接受稍长的数据传递延迟或无需跨信号关联，因为它们最终并非用于识别系统是否按预期为大多数用户工作，而是用于识别系统是否未被少数用户按预期方式使用。在专为可观测性设计的平台中存储未采样的审计日志，通常会产生高昂的成本却没有任何额外的调试价值。对于这些情况，更便宜的存储形式，或构建用于更可靠地交付事件但牺牲数据延迟（例如，包括回填或重放）的管道，可以提供更好的价值。`OpenTelemetry` SDK 和收集器（或像 `FluentBit` 这样的现有解决方案）在这种情况下仍然可以提供帮助，它们提供了标准化日志生成的方法，然后根据使用类型对日志进行过滤并分发到适当的后端。

> 提示：
>
> 并非所有日志都对可观测性目。在检测系统时，可以将不同类型的日志路由到最适合其用例（例如，审计）的后端，从而最大化其价值。

一些日志后端允许使用聚合函数执行查询，例如查询满足给定条件的日志数量，然后绘制图表或发出告警。有些甚至允许将日志属性视为数值字段，从而能够从单个事件中计算统计数据。在某些情况下，这导致人们将日志用作指标的替代品。例如，操作员可能通过计数 `ERROR` 级别日志的数量来监控服务上的错误数，并在超过某个阈值时发出告警。正如我们在第 7 章中所看到的，指标提供了相同测量值的准确表示。通过在源头聚合测量值，指标减少了传输、存储和查询的成本需求，同时最大限度地提高了信号稳定性。因此，应该使用指标而非日志来检测那些可以在生产者级别计算为聚合值的概念。

日志在可观测性中确实支持关键用例。经过以上讨论，最明显的用例可能是监控那些不属于用户事务的操作，例如启动或关闭例程、后台任务或与服务副本内部状态相关的操作。尽管这些日志可能不属于请求上下文（即追踪的一部分），但通过 `OpenTelemetry` API 和 SDK 以标准方式生成它们可以增强可观测性。用于丰富从服务副本产生的日志的资源信息，有助于轻松地将它们与同一时间段内收集的信号（如指标）关联起来。

另一个重要的日志用例来自第三方库或难以更新的内部遗留应用程序产生的日志，这些程序最初是使用标准日志框架进行检测的。在这些情况下，日志通常是请求上下文的一部分，并且可以关联到跨度（spans）和追踪。`OpenTelemetry` 检测可以在日志生成时，使用活跃*上下文*中的追踪 ID 和跨度 ID 来丰富这些日志。如图 8-1 所示，可观测性平台可以显示日志以及追踪和其他信号，以增强其可观测性价值，允许从聚合视图切换到高粒度视图，这有助于调试，即使服务最初并非使用追踪库进行检测。

![](img/536843_1_En_8_Fig1_HTML.png)

一幅示意图，展示从用户 ID 到渲染响应的时间段，其间包含获取用户信息、HTTP GET、选择用户等其他操作。

**图 8-1** – 单个追踪中跨度与日志的关联

虽然指标应该是检测可在源头聚合的测量值的首选信号，但这并非总是可行。例如，浏览器会生成一些最有价值的操作数据，因为它们直接来自用户设备。它们最终可以告诉我们系统从外部视角看起来是什么样子。这就是通常所说的真实用户监控（`RUM`），它包括页面或文档加载计时器、JavaScript 错误等关键指标，以及对于搜索引擎优化（`SEO`）至关重要的标记，例如谷歌的核心网页指标（Core Web Vitals），这些指标反映了最终用户体验并影响搜索排名。这同样适用于移动应用程序。这些事件的生产者（即用户设备）数量巨大，意味着在生产端进行聚合是徒劳的，因此原始事件需要被导出，然后在共同的目的地（而非源头）进行聚合。

最终，日志是操作系统和基础设施组件事件监控的主要形式。在这些情况下，操作员通常无法修改日志内容，且日志通常不构成执行上下文的一部分。它们以多种不同的格式和框架（例如，日志文件、Kubernetes Events、Syslog、Windows Event Logs）产生。虽然在这些情况下无法关联执行上下文，但正如前文针对应用日志的某些情况所述，可以通过标准化属性对日志进行丰富，以实现资源级别的关联并提取有价值的调试信息。例如，OpenTelemetry Collector 可以用资源信息丰富日志，提供自动用资源信息增强已处理日志的功能。

## 日志 API

在日志方面，OpenTelemetry 采用了与其他信号略有不同的方法。日志 API 定义了一组遵循与指标和追踪 API 类似模式的公共接口。然而，应用程序所有者通常只需要直接使用 Events API 接口，通常不建议他们使用可被视为后端 API 的 Logs API 接口。相反，如图 8-2 所示，这些 API 被用于日志处理程序或 *appender* 中，由 OpenTelemetry 维护者或第三方库维护，可以与现有的日志框架集成。本章后面会提供一个示例。

一个框架包括应用程序类 A、类 B、OpenTelemetry 仪表化事件日志器、日志器、OpenTelemetry API 和 OpenTelemetry SDK 日志记录导出的互连组件。

**图 8-2** 在日志框架中集成 OpenTelemetry 日志

日志 API 定义了一个 `LoggerProvider` 接口，底层 SDK 必须实现该接口以保存任何日志处理或导出配置，并提供负责发出日志和事件（通过 `EventLogger`）的 `Logger` 实例。`LoggerProvider` 实例可以作为中央 OpenTelemetry 实例的一部分进行配置，也可以独立初始化并单独使用，遵循与 `TracerProvider` 和 `MeterProvider` 类似的模式。与其他 OpenTelemetry API 一样，如果未配置 SDK，日志 API 将表现为无操作实现。

可以通过提供以下属性从 `LoggerProvider` 获取 `Logger`：

- **名称**：`Logger` 实例的名称，可以指代仪表化库，或对于使用 OpenTelemetry 进行原生仪表化的应用程序和库，指代应用程序、库、包或类。这是一个必需属性。

- **版本**：应用程序、仪表化库或被仪表化库的版本。这是一个可选参数。

- **Schema URL**：可选的属性，指定要在导出的日志记录中使用的 schema URL。

- **包含追踪上下文**：布尔标志，用于控制日志记录是否应包含追踪上下文信息（即追踪和 Span ID）。默认为 `true`。

- **属性**：一组要与日志记录发出的仪表化作用域相关联的属性。

`Logger` 由其名称、版本和 schema URL 唯一标识，这些是其仪表化作用域的一部分。当请求具有相同标识属性的日志器时，实现是否返回相同或不同的 `Logger` 实例未明确指定。用户必须确保不会以不同的属性请求相同的日志器，因为这可能导致记录无法按预期处理。

由于日志规范尚未稳定，此信号尚未集成到全局可用的 `OpenTelemetry` 实例（API 的一部分）中。仍然可以通过持有对单个实例的引用或通过 `GlobalLoggerProvider` 管理来获取中央配置的 `LoggerProvider`：

```
Logger logger = GlobalLoggerProvider.get()
.loggerBuilder("my-browser-logger")
.setInstrumentationVersion("1.0.0")
.setSchemaUrl("http://example.com")
.build();
```

### 日志 API 接口

`Logger` 负责发出日志记录。`LogRecord` 是一种结构化数据类型。尽管 API 和 SDK 尚未稳定，但日志数据模型在 OpenTelemetry 规范中已稳定，可在 [https://opentelemetry.io/docs/reference/specification/logs/data-model](https://opentelemetry.io/docs/reference/specification/logs/data-model) 获取。该模型描述了不同的字段类型，并特别强调为现有的日志框架和格式（如 Windows Event Log、Syslog、Log4j、Zap、CloudTrail、Apache HTTP 访问日志等）提供映射。它还定义了可以支持现有解决方案的标准严重性级别。

API 允许生成具有以下字段的 `LogRecord`：

- **时间戳**：事件发生时本地时钟测量的 Unix 纪元时间（纳秒）。如果未提供，则使用当前时间戳。

- **观测时间戳**：当事件由 OpenTelemetry 收集过程（如 OpenTelemetry Collector）观测到时（当事件不是由 OpenTelemetry SDK 产生时），该事件被观测的 Unix 纪元时间（纳秒）。

- **上下文**：一个有效的 `Context`，可从中获取 `TraceContext` 信息。

- **严重性数字**：定义事件严重性的数字（例如，数字 17-20 表示 `ERROR` 事件）。

- **严重性文本**：严重性的描述（即可读的日志级别）。

- **正文**：可读的日志消息。

- **属性**：一组包含要与事件关联的属性的键值对。

在 Java 中，我们可以使用 `Logger` 实例发出 `LogRecord`，如下所示：

```
logger.logRecordBuilder()
.setBody("something bad happened")
.setSeverity(Severity.ERROR)
.setAttribute(AttributeKey.stringKey("myKey"), "myvalue")
.emit();
```

**注意**：OpenTelemetry 以日志处理程序或 appender 的形式提供与标准日志框架的集成，因此不建议使用 API 发出日志。请参阅下方与日志框架集成的部分。

### 事件 API 接口

拥有一个允许创建结构化日志记录的日志记录 API，意味着在可观测性方面，日志或事件的数据建模之间实际上没有区别。两者都可以表示为具有一组特定字段的 `LogRecord` 对象。然而，最终用户可能会赋予它们不同的含义，并且可观测性平台可能在传统意义上的日志记录和其他类型的事件之间提供不同的功能。例如，`browser` 事件可能包含代表一次页面浏览的属性集合，并且没有消息体，但人们会期望日志始终包含消息体。

**注意**

OpenTelemetry 规范 1.16.0 版本中包含的事件 API 接口仍处于早期开发阶段，在未来的版本中很可能会发生变化。因此，本节不提供任何 Java 示例，并且所有定义都必须视为实验性的。

与日志不同，事件的创建通常不与日志记录框架绑定。根据环境的不同，甚至可能无法使用日志记录框架。为了适应这种用例，并区分应集成现有框架的日志与需要 API 的事件，OpenTelemetry 建议创建一个 `EventLogger` 接口。该接口位于日志记录 API 之上，并公开了用于按照 OpenTelemetry 标准和命名约定发出事件的功能。

`EventLogger` 可以通过以下属性创建：

- **Logger**: 一个 `Logger` 实例，用于将事件作为 `LogRecords` 发出。

- **Event domain**: 指定 `event.domain` 属性，该属性作为所生成事件记录的命名空间。根据 OpenTelemetry 语义约定，如果适用，此值必须为 `browser`、`device` 或 `k8s`。否则，允许使用自定义值。

拥有 `EventLogger` 实例后，可以使用以下参数发出事件：

- **Event name**: 所发出 `LogRecord` 的 `event.name` 属性。这标识了事件域中的给定事件类型。

- **Log record**: 代表事件属性的 `LogRecord` 实例（请参阅上一节中的 `LogRecord` 定义）。

### 日志 SDK

遵循与追踪和指标 SDK 相同的设计模式，日志 SDK 为上一节中详述的公共接口提供了 `LoggerProvider` 和 `Logger` 实现。`LoggerProvider` 持有与处理日志和事件相关的所有配置，其中包括：

- **Resource**: 与此提供程序下的日志记录器生成的所有日志或事件关联的 OpenTelemetry `Resource`

- **Log record processors**: 一组 `LogRecordProcessor` 实例，可以在创建提供程序时注册，并负责处理和导出日志记录

各个实现可能会提供其他配置选项。例如，Java 实现允许指定时钟实现（等同于指标或追踪 SDK），或与日志属性关联的限制（例如，最大属性长度）。

`LoggerProvider` 还负责实现 `forceFlush()` 和 `shutdown()`，这两个方法在每个已注册的 `LoggerProcessor` 上执行同名方法，以确保内存中的日志和事件在需要时得到处理。

将 `opentelemetry-api` 和 `opentelemetry-sdk` Maven 构件声明为依赖项后，我们可以使用以下 Java 示例向全局可用的 OpenTelemetry 实例注册一个 `LoggerProvider`（请注意，在 API 声明为稳定版本之前，无法通过 `OpenTelemetry` API 实例检索它）。

```
# 空的提供程序，等同于直接调用 build()
SdkLoggerProvider loggerProvider = SdkLoggerProvider.builder()
.setResource(Resource.getDefault())
.setClock(Clock.getDefault())
.setLogLimits(LogLimits::getDefault)
.build();
OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
.setLoggerProvider(loggerProvider)
.buildAndRegisterGlobal();
```

Java Agent 通过自动配置暴露导出器的日志配置（在下一小节中详述）和日志属性限制。属性限制可以通过 `otel.attribute.value.length.limit` 和 `otel.attribute.count.limit` 系统属性（或等效环境变量）进行配置。这些设置全局适用于跨度、跨度事件、跨度链接和日志，尽管跨度的相关配置可以按照第 6 章所述进行特定配置。

### 日志处理器和导出器

图 8-2 展示了一个日志追加器如何与日志记录 API 交互的示例。当日志记录通过日志记录器发出时，会在一个或多个实现 `LogRecordProcessor` 接口的已注册处理器上调用 `onEmit()` 方法。然后，这些处理器可以可选地使用 `LogRecordExporter` 将日志记录转换并导出为所需的传输格式。

与追踪 API 类似，日志记录 API 提供了两个内置处理器：

- `SimpleLogRecordProcessor`：在日志和事件到达时立即单独导出。由于日志记录系统的吞吐量，不应在生产系统中使用此处理器。

- `BatchLogRecordProcessor`：批量处理日志和事件，将其添加到队列中，该队列在导出失败时充当缓冲区。如果由于持续的导出失败（或高吞吐量）导致队列变满，日志将从队列中开始丢弃。其配置与 `BatchSpanProcessor` 的配置相同（详见第 6 章）。它使用相同的默认值，但默认导出延迟除外，该延迟配置为 200 毫秒。在撰写本文时，此配置无法通过 Java Agent 中的系统属性获得，尽管可以通过 SPI 进行配置。当配置了批处理处理器时，可以传入一个 `MeterProvider` 实例，以便能够生成诸如队列大小或已处理事件大小之类的指标，这有助于调整此处理器的属性。

这两个处理器都需要一个 `LogRecordExporter` 来导出日志。在 Java 中，这些导出器在相应的 `opentelemetry-exporter-{exporter}` Maven 构件下提供。以下示例使用了一个带有标准输出导出器的简单处理器（由 `opentelemetry-exporter-logging` 包提供，它不使用 `java.util.logging` 以避免在配置了追加器时出现日志记录循环），以及一个带有 OTLP gRPC 导出器的批处理处理器（由 `opentelemetry-exporter-otlp` 包提供）：

```java
SdkLoggerProvider loggerProvider = SdkLoggerProvider
.builder()
.setResource(resource)
.addLogRecordProcessor(BatchLogRecordProcessor
.builder(OtlpGrpcLogRecordExporter
.builder()
.setEndpoint("http://otel-collector:4317")
.build())
.setMeterProvider(meterProvider)
.setMaxQueueSize(10240)
.build())
.addLogRecordProcessor(SimpleLogRecordProcessor
.create(SystemOutLogRecordExporter.create()))
.build();
```

Java Agent 允许通过 `otel.logs.exporter` 属性使用自动配置来配置这两个导出器。此属性的默认值为 `none`，因此不会导出任何日志，它接受以下值：

- `logging`：如之前的示例所示，配置一个简单的日志记录处理器和一个标准输出导出器。

- `otlp`：配置一个带有 OTLP gRPC 导出器的批处理处理器。单个导出器的属性可以通过 `otel.exporter.otlp.logs.*` 前缀键（例如，端点、TLS 等）或通过影响所有 OTLP 导出器的全局 `otel.exporter.otlp.*` 前缀键进行配置。这会使用自动配置的 `MeterProvider` 生成指标。

### 与日志框架集成

OpenTelemetry 通过两种方式为日志框架提供检测能力：

- **附加器（Appenders）**：日志处理器和附加器，可与 Java 中的 Logback、Log4j 或 JBoss Logging 等框架集成。当日志信号稳定后，将有更多适用于其他语言和框架的处理器和附加器可用。它们使用 OpenTelemetry API 来发出日志，然后由配置好的 `LoggerProvider` 进行处理。

- **上下文注入器（Context injectors）**：检测库可利用活动上下文，将 `SpanContext` 信息注入到标准日志框架中，例如 Java 的 MDC、Node 的 Winston 钩子或 Python 的日志记录工厂。这允许将追踪与遗留日志关联起来（如前文所述），且无需对日志配置进行其他更改。

在我们第 4 章的 `dropwizard-example` 示例中，`logback-appender` 和 `logback-mdc` 检测包已经启用（默认情况下所有检测都已启用）。追踪 ID 和跨度 ID 未出现在日志中的原因是，我们的示例使用了不输出 MDC 值的日志格式化器。在 Dropwizard 中，这可以在引导过程中，通过传递给主进程作为参数的 `example.yml` 文件进行配置。在 `logging` 部分，我们可以在日志格式中使用 `trace_id`、`span_id` 和 `trace_flags` 字段：

```yaml
logging:
appenders:
- type: console
logFormat: "%-6level [%d{HH:mm:ss.SSS}]
[%t] %logger{5} - %X{code} %msg
trace_id=%X{trace_id} span_id=%X{span_id}
trace_flags=%X{trace_flags}%n"
```

当我们运行 Docker Compose 堆栈（包含示例中定义的 OTLP 和 `logs` 管道）时，可以导航回应用程序目录并启动我们的应用程序。为了启用 OTLP 来导出此附加器发出的日志（默认情况下禁用），我们需要传递一个额外的属性：

```bash
# 切换到 Dropwizard-example 目录
cd dropwizard-example
# 启动应用程序
java -javaagent:opentelemetry-javaagent.jar \
-Dotel.service.name=dropwizard-example \
-Dotel.logs.exporter=otlp \
-jar target/dropwizard-example-2.1.1.jar \
server example.yml
```

正如预期的那样，初始化期间生成的日志不会包含任何 `span_id` 或 `trace_id`，因为在生成日志时没有活动的跨度上下文。为了生成一条公开这些字段的日志消息，我们可以在浏览器中打开 *http://localhost:8080/hello-world/date?date=2023-01-15*。这应该会返回作为参数传递的日期，并输出以下日志行：

```
INFO   [18:09:00.888] [dw-65 - GET /hello-world/date?date=2023-01-15] c.e.h.r.HelloWorldResource -  Received a date: 2023-01-15 trace_id=6e62f4d5927df8bb790ad7990d9af516 span_id=2409065755502df3 trace_flags=01
```

我们的采集器已配置为拥有一个 `logs` 管道，该管道将接收 OTLP 格式的记录，对其进行批处理，然后导出到控制台。通过查看其日志，我们可以看到日志是如何到达采集器的：

```
2023-01-16T16:09:01.031Z info ResourceLog #0
Resource SchemaURL: https://opentelemetry.io/schemas/1.16.0
Resource attributes:
-> host.arch: STRING(x86_64)
...
-> telemetry.sdk.version: STRING(1.21.0)
ScopeLogs #0
ScopeLogs SchemaURL:
InstrumentationScope com.example.helloworld.resources.HelloWorldResource
LogRecord #0
ObservedTimestamp: 1970-01-01 00:00:00 +0000 UTC
Timestamp: 2023-01-16 16:09:00.888 +0000 UTC
Severity: INFO
Body: Received a date: 2023-01-15
Trace ID: 6e62f4d5927df8bb790ad7990d9af516
Span ID: 2409065755502df3
Flags: 1
```

现在，这个 OpenTelemetry 采集器可以配置为收集这些日志，并以许多支持的格式将其导出到日志后端。

### 总结

在本章中，我们介绍了 OpenTelemetry 日志记录的基础知识，以及为此信号采用的不同方法，以支持大量现有的日志框架。我们了解了日志记录 API 如何允许发出结构化日志和事件，以及如何配置 SDK 和检测包，以用追踪上下文丰富传统日志并将其导出到 OpenTelemetry 采集器。这是一个目前正在开发中的信号，尽管本章中的大多数概念在未来的版本中不会改变，但在该信号被声明为稳定之前，仍允许出现小的破坏性更改。

这是要介绍的最后一个主要 OpenTelemetry 信号，加上前面章节介绍的 baggage、追踪和指标。在下一章中，我们将探讨 OpenTelemetry 采集器，这是 OpenTelemetry 中最有用的工具之一，它提供了一个中心点来接收、处理、转换数据，并与其他可观测性框架和平台进行集成。