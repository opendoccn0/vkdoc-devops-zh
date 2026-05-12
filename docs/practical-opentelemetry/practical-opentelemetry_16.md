# 7. 度量指标

运维监控的基本要求之一是能够持续追踪服务和资源的状态。为了有效监测关键性能指标，我们需要对稳定信号同时具备实时和历史视图，从而能根据特定目标或阈值评估状况。这就是度量指标存在的意义。

度量指标是广为人知的遥测信号之一。它们已在软件系统中应用数十年，尽管微服务架构和包含每服务数千副本的大规模部署的普及，对度量指标后端的技术要求提出了挑战——这些后端有时难以处理海量数据摄入，导致成本升高、用户体验下降。借助 OpenTelemetry，服务所有者能够获得选择正确信号（如追踪跨度、度量指标或日志）来对特定概念进行监测的工具，并能从服务导出的度量指标中选取合适的聚合层级。通过使用通用的底层上下文传播系统和语义约定，度量指标可以成为集成可观测性解决方案的一部分，而非一系列孤立评估的事件。

在本章中，我们将探讨 OpenTelemetry 度量指标 API 及其设计原则、不同的度量指标类型、上下文如何帮助连接度量指标与其他信号，以及如何配置 Metrics SDK 以将数据聚合和导出到遥测后端。

### 测量值、度量指标与时间序列

当我们想到度量指标时，脑海中首先浮现的通常是一张按时间顺序绘制连续值的图表。这些值中的每一个要么基于单个数据点，要么跨时间间隔和维度聚合而成。例如，如果我们有一组主机，每台主机每分钟生成一个表示其内存利用率的数据点，我们可能对绘制单台主机的数据或所有主机的平均值感兴趣。为此，每个数据点通常会附带一组属性（例如 `hostname`、`IP address`、`region`）。一组按时间顺序排列的数据点，具有唯一的名称、属性及属性值组合，就构成了一个*时间序列*。

仅凭时间序列本身，无法定义其数据的含义或连续点之间的关系。考虑以下包含三个在不同时刻（`t[0]` 到 `t[2]`）的数据点的时间序列：

```
t0 -> 5
t1 -> 8
t2 -> 12
```

我们如何判断它测量的是单调递增的总和（例如访问商店的累计顾客数），还是独立的测量值（即仪表值），比如冰箱的温度？答案是：我们无法判断。这一点至关重要，因为虽然对所有商店的顾客数求和有意义，但对所有冰箱的温度求和则可能毫无意义。

为了解决语义问题，大多数度量指标后端将判断延迟到数据查询时进行，尽管像 Prometheus 这样的后端会通过使用后缀来提示存储数据的类型，帮助用户决策（参见 [*https://prometheus.io/docs/practices/naming*](https://prometheus.io/docs/practices/naming)）。最终，由用户负责通过使用适当的查询函数赋予数据含义。无论如何，给定一组时间序列的底层语义必须一致；否则结果将不一致（例如，将顾客数和温度求和没有意义）。这种具有相同属性的一组时间序列的概念通常被称为*度量指标*，它通过名称标识，但可能还具有其他共同属性，如描述或度量单位。某些后端要求将聚合类型作为度量指标定义的一部分（例如求和或仪表值），以便于存储和查询，并且它们通常对每个数据点的时间间隔有预期，我们将在本章稍后讨论。这些也是度量指标的内在属性。

仔细阅读上一段，会发现它开始显现度量指标客户端面临的主要挑战之一：聚合与后端表示的耦合。度量指标被认为是稳定信号，因为它们定期生成聚合数据点。考虑一个每分钟接收 100,000 个请求的服务，我们想监测其响应时间。如果我们导出每个请求的持续时间，那么带外遥测数据（即与服务请求/响应分开传输的数据）量可能会大于带内数据，存储昂贵、查询缓慢，并且容易导致事件丢失或延迟。为了监测服务健康状态，我们通常不会关注每个请求的时序，因此我们可以计算每服务副本每分钟的一些响应时间聚合值（例如最小值、最大值、均值、总和等），并在服务或副本级别进行查询。不同的度量指标后端期望以特定格式接收这些聚合值，由于度量指标客户端通常是为特定后端构建的，这导致监测代码被锁定在特定框架上，从而带来前几章已经讨论过的困难。



在其使命中，为了实现遥测后端之间的互操作性，OpenTelemetry 通过将测量职责与聚合职责分离来应对这一挑战。一个*测量值*（measurement）代表对某个概念的单次观测，例如一个请求的持续时间，以及一组属性。这些测量值可以根据指标定义进行聚合，并定期导出到所选的遥测后端。像测量值、聚合、视图和导出器（measurements, aggregations, views, and exporters）这些概念，对于 OpenCensus 用户来说可能很熟悉，因为 OpenTelemetry 规范深受这个现已停止的项目影响。

图 7-1 给出了使用 OpenTelemetry 指标 API 和 SDK 时指标收集数据流的一个非常宏观的视图。各个测量值在内存中聚合，然后定期作为指标数据导出到一个或多个后端。

![](img/536843_1_En_7_Fig1_HTML.png)

该数据流包括通过测量值连接到视图组件的计量器组件。视图通过指标数据连接到读取器组件，并通过 Prometheus 和 OTLP 流出。

**图 7-1** OpenTelemetry 指标数据流概览

测量值根据聚合函数和一组属性被聚合为指标数据点。例如，假设图 7-1 中的仪器 A 正在跟踪一个名为 `http.server.duration` 的测量值中的 HTTP 请求持续时间，该测量值针对通过服务器的每个请求，报告一个名为 `http.status_code` 的单一属性。无论处理多少请求，在每个收集间隔，该指标将针对每个状态码（例如，状态码 200 一个数据点，状态码 503 一个数据点）报告一个数据点，并使用配置的聚合方式（例如，直方图）。

*指标基数*（Metric cardinality）可以定义为给定指标的唯一属性组合的数量，这直接关系到从服务导出的数据点数量。这通常是指标后端的一个限制因素，并且通常会导致更高的运营成本。想象一下，开发者向前一段提到的测量值添加了一个新的 `http.url` 属性，其中包含服务器处理的原始请求 URL。如果 URL 包含无界值（例如会话 ID），那么我们不只产生两个数据点，而是在每个收集间隔可能产生数千个数据点，甚至可能每个测量值一个数据点！这通常被称为基数爆炸。在这种情况下，得到的聚合不再有意义，因为绘制单个时间序列可能只显示一个数据点（这违背了时间序列的目的），并且针对单个会话 ID 进行告警将是一个非常不寻常的需求。为了使该指标有用，通常需要在查询时重新聚合。如果在产生测量值时使用了正确的属性，那么收集和查询该指标所需的所有数据传输和计算成本本可以避免。尽管能够查看单个请求的持续时间可能对调试有用，但其他遥测信号，如追踪（tracing），会更适合，并提供事务上下文等附加价值。

> **提示**
> 指标聚合应产生有意义的时间序列。如果一组唯一的属性组合不够通用，无法绘制图表或设置告警，那么它通常过于细粒度，开发者应考虑更适合其用例的其他遥测信号。

### 指标 API

OpenTelemetry 指标 API 定义了以标准方式报告测量值的公共接口。其职责止于此，将测量值的处理委托给实现它的 SDK。在没有 SDK 的情况下，指标 API 表现为无操作 API，允许仪表化作者专注于提供测量值，而应用程序所有者配置所需的聚合和导出格式。

#### 计量器和计量器提供者

遵循与追踪 API 类似的模式，指标 API 定义了一个 `MeterProvider` 接口，SDK 必须实现该接口以提供可工作的 `Meter` 实例。虽然通常的做法是每个应用程序只拥有一个 `MeterProvider`，并在构建和注册新的全局 `OpenTelemetry` 实例时进行初始化，但多个实例可以共存，各自拥有不同的配置。

计量器负责创建 `Instrument` 实例，这些实例继而用于报告测量值。可以通过以下参数从 `MeterProvider` 获取 `Meter` 实例：

*   **名称**：计量器的名称。这可以是一个仪表化库的名称，或者对于自定义仪表化或构建在库内部的仪表化，可以是库名称、类、包等。这是一个必需参数。如果未传递，则默认为空字符串。

*   **版本**：仪表化库或被测库的版本。这是一个可选参数。

*   **Schema URL**：可选参数，用于指定此计量器产生的所有事件的 `schema_url`。

*   **属性**：可选的属性集，用于关联此计量器发出的任何指标的仪表化范围。

名称、版本和 schema URL 共同唯一标识一个 `Meter` 的*仪表化范围*（instrumentation scope）。正如我们稍后在“重复仪器注册”部分将看到的，仪表化范围命名空间化了应用程序产生的指标。它应定义观察某个概念的层级。例如，如果我们对测量应用程序服务的请求总数感兴趣，仪表化范围应标识服务器库或应用程序本身。但是，如果我们想独立考虑每个包或类，我们可以为每个包或类使用不同的范围。

OpenTelemetry 规范并未规定当使用相同参数从 `MeterProvider` 获取计量器时，返回的是相同还是不同的 `Meter` 实例。各编程语言可能以不同方式实现此行为。例如，在 Java 中，实例是从组件注册表中以线程安全的方式返回的，因此两次使用相同参数调用获取计量器将导致返回相同的 `Meter` 实例。

我们可以使用中央配置的 `OpenTelemetry` 实例从 `MeterProvider` 获取一个新的 `Meter`，如下所示：

```
Meter meter = openTelemetry.meterBuilder("my-meter")
.setInstrumentationVersion("0.1.0")
.build();
```

或者，可以直接从独立的 `MeterProvider` 获取计量器，而无需通过 `OpenTelemetry` 实例访问。我们将在“指标 SDK”部分解释如何创建 `MeterProvider`。



#### 仪器注册

仪表的职责是创建 `Instrument` 实例。这些实例可以通过以下属性进行标识：

- **名称**：仪器的名称，聚合后形成最终指标名称（某些导出器，如 Prometheus，可能会转换此名称以符合命名约定）。名称必须由最多 63 个不区分大小写的 ASCII 字符组成。它们必须以字母数字字符开头，后跟零个或多个字母数字字符、“.”、“_”或“-”。
- **类型**：仪器的类型（例如，计数器或异步计数器）。
- **单位**：测量单位（例如，秒）。它必须由最多 63 个 ASCII 字符组成，并且区分大小写（即 `kb` 与 `kB` 不同）。
- **描述**：对该仪器所代表的测量类型的简短说明。最大长度和编码取决于具体实现，但必须至少支持 1024 个字符和基本多文种平面（BMP）编码（即 UTF-8 的第一个平面）。

仪器通过这些字段进行唯一标识，并可选择性地包含语言级别的特性，如数字类型（即浮点数与整数）。OpenTelemetry 规范并未规定，当在同一仪表化作用域（即仪表属性）下请求多个具有相同标识字段的仪器时，在何种条件下会返回相同或不同的 `Instrument` 实例。例如，Java 实现会在每次调用时返回不同的 `Instrument` 实例，这些实例共享相同的底层存储和聚合，以便所有测量结果都收集在相同的指标数据点下。

#### 重复仪器注册

如果在同一名称和仪表化作用域下注册了多个不同的仪器，SDK 应输出“重复仪器注册”警告。仍会返回一个可正常工作的仪器，但这种冲突可能导致指标包含语义错误。

实现可以尝试修复这些冲突。例如，如果在同一名称下注册了两个计数器，但描述或单位不同，实现可能会聚合这两个指标，选择较长的描述或在单位之间进行转换（例如，从 MB 转换为 KB）。然而，这并非强制要求。在 Java 中，这些计数器将被视为不同的计数器而不会聚合，从而导致发出两个同名指标。

**注意**

为避免语义错误，请确保在同一仪表化作用域下测量特定概念时使用相同的仪器属性。请注意 SDK 产生的任何重复注册警告。

虽然 SDK 在注册同名仪器时会输出警告，但具有不同仪表化作用域的仪表被视为独立的命名空间。这意味着在两个不同的仪表下注册相同名称的仪器不会被视作冲突。例如，注册以下两个仪器不会产生任何警告，因为 `my-meter` 的 `version` 属性不同，且它们将在不同指标下独立聚合：

```
Instrument={
InstrumentationScope={name=my-meter, version=1.0.0},
name=my-counter,
description=random counter,
type=LONG_SUM
}
Instrument={
InstrumentationScope={name=my-meter, version=2.0.0},
name=my-counter,
description=random counter,
type=LONG_SUM
}
```

各个导出器可能以不同方式处理这种情况。例如 OTLP 围绕 `Metric` 流的概念构建，不同仪表化作用域对应独立的流；而 Prometheus 导出器则会将其表示为不同的标签：

```
my_counter_total{otel_scope_name="my-meter", otel_scope_version="1.0.0"} 1707.0 1665253818117
my_counter_total otel_scope_name="my-meter", otel_scope_version="2.0.0"} 345.0 1665253818117
```

#### 同步与异步仪器

测量可以作为应用程序逻辑的一部分进行报告（例如，每次请求递增处理的项数），也可以异步报告——在配置的指标读取器定期收集指标时按需调用（例如，CPU 在某个时间点的温度）。

当异步报告测量时，`Instrument` 会附带一个用于报告单个测量的回调函数。根据语言不同，此函数可能返回一个 `Measurement` 值集合，或能够访问一个作为参数传入的 `ObservableMeasurement` 来报告值。无论如何，为避免语义错误，单次执行不应报告重复测量（即具有相同属性的测量）。

由于同步仪器作为应用程序逻辑的一部分报告测量，因此它们可以利用依赖 `Context` 的特性来关联不同类型的信号。由于异步仪器的异步特性，它们无法使用此功能。

#### 单调性

在数学中，单调性指的是有序集合中连续值之间的关系。如果给定值总是大于或等于前一个值（即永不减小），则该函数被认为是单调递增的（非递减）。如图 7-2 所示，对于所有 `x` 和 `y`，如果 `x <= y`，则 `f(x) <= f(y)`。

![](img/536843_1_En_7_Fig2_HTML.png)

两张图中，左侧为递增曲线，右侧为波动曲线，分别标为“单调递增”和“非单调”。两张图中均绘制了 `F(x)` 和 `f(y)`。

**图 7-2** 单调函数与非单调函数

在指标数据框架内，单调递增测量和非单调测量旨在回答不同的问题。通常推荐前者用于测量总计数，而后者通常代表系统在特定时刻的状态。例如，如果我们随着服务处理的每个请求增加一个计数器，当我们在定时间隔内聚合并收集这些测量时，就可以知道每个间隔内服务的总请求数。相反，如果我们在接受请求时增加计数器，在处理完毕时减少计数器，那么在某个时间点，我们只能知道正在处理的请求数，而无法获知已服务的总请求数。

**注意**

测量的单调性并不意味着报告的指标值永不减小。正如我们将在“Metrics SDK”一节中所见，单调递增测量导出的数据点可以表示为两个连续收集间隔之间的差值（即增量时间性），因此最终的指标值可能会上下波动。



#### 仪器类型

在应用中进行指标监测时，选择合适的仪器类型具有诸多优势。尽管 OpenTelemetry 允许自定义配置，但每种仪器都有其默认聚合方式和一些赋予其意义的固有属性。这能告知用户监测代码的作者对特定指标的预期处理方式。例如，作者可能打算将请求持续时间指标用于直方图或百分位数函数；或者，他们在监测车速指标时知道，将多个车速值加总成一个单一值意义不大。除了提供语义信息外，每种仪器类型还提供了在不同场景下报告测量值最有效、最准确的方式，从而降低报告指标带来的性能开销。

OpenTelemetry API 定义了多种仪器类型，每种类型都旨在支持报告测量值时的不同用例。接下来的小节将详细介绍每种可用的仪器类型。

读者可能会在下面的例子中注意到，在 Java 中，`Attributes` 类提供了 `Attributes.builder()` 和 `Attributes.of()` 等方法，可用于创建测量属性。测量值会根据属性的每种唯一组合聚合为指标数据点。虽然可以在指标 `View` 中丢弃属性（如“指标 SDK”部分所述），但开发人员在创建属性值时应该考虑指标的基数。

##### 计数器

`Counter` 是一种用于报告单调递增值的仪器类型。它旨在用于应用逻辑中，以报告单个测量值，例如，已售出的票数或服务处理的数据量。`Counter` 可以按如下方式进行注册：

```
LongCounter counter = meter
.counterBuilder("tickets.sold")
.setDescription("number of tickets sold")
.build();
```

在 Java 中，计数器的默认值类型是 `Long`。要获取一个用于 `Double` 值的计数器，我们可以调用 `ofDoubles()` 方法，该方法会告知构建器返回一个 `DoubleCounter` 而不是 `LongCounter`：

```
DoubleCounter counter = meter
.counterBuilder("data.processed")
.setUnit("kB")
.ofDoubles()
.build();
```

计数器只能使用正值或零值进行递增。使用负值递增计数器应记录一条警告，并且该测量值将被忽略。要递增一个计数器（带或不带属性）：

```
counter.add(12);
counter.add(8,
Attributes.of(stringKey("myKey"), "myValue"));
```

##### 异步计数器

这种仪器类型，通常被称为 `ObservableCounter`（或其惯用的等价名称），可用于以异步方式报告单调递增的值。它通常用于报告预先计算好的值，例如垃圾回收的次数或每个进程的 CPU 时间。在每个收集间隔（可以通过周期性的读取器配置或按需触发）期间，会调用已注册的回调函数来报告测量值。建议避免在单次回调执行中报告重复的测量值（具有相同属性），因为 SDK 可能无法按预期处理这些值，或者会完全丢弃它们。

**注意** 与 `Counter.add()` 相反，每次回调执行应报告计数器的总值，而不是增量值或增加量，这样聚合操作可以通过用当前值减去上一个值来找到两个报告间隔之间的增量。若要报告一个预先计算好的值的非单调测量值，可以使用异步 `Gauge` 或 `UpDownCounter`。

在 Java 中，`ObservableMeasurement` 实例作为参数传递给函数，以便报告单个测量值：

```
ObservableLongCounter counter = meter
.counterBuilder("mycounter")
.buildWithCallback(measurement -> {
measurement.record(2, Attributes.of(
AttributeKey.stringKey("myKey"), "foo"));
measurement.record(5, Attributes.of(
AttributeKey.stringKey("myKey"), "bar"));
});
```

构建器还提供了一个 `ofDoubles()` 方法，用于生成能够测量 `Double` 值的异步计数器。

返回的 `ObservableLongCounter` 对象是一个可自动关闭的对象。调用 `close()` 将注销该计数器，使得回调函数不再被调用。其他实现支持不同的注销异步计数器的方式。

##### 直方图

`Histogram` 是一种同步仪器类型，通常用于报告呈现有意义统计分布的测量值，例如请求持续时间或有效载荷大小。这些测量值会被聚合成支持百分位数、直方图或分布等查询功能的指标类型。例如，通过使用直方图表示，我们可以获取一段时间内请求持续时间分布的 95 百分位数（即，有 95% 的值低于该值），而无需存储每一次请求的计时数据。正如我们将在“指标 SDK”部分看到的那样，不同的直方图聚合方式提供了不同级别的精度，这通常以生成的数据点数量为代价。

由于其统计用途，Java 中的默认类型是测量 `Double` 值的直方图：

```
DoubleHistogram histogram = meter
.histogramBuilder("http.client.duration")
.setUnit("milliseconds")
.build();
```

要创建一个测量 `Long` 值的直方图，可以在构建器上调用 `ofLongs()` 方法，类似于之前 `Counter` 的例子。直方图测量值必须为零或大于零，因为直方图表示通常依赖报告值的单调性来提供准确的数据表示。测量值可以按如下方式记录：

```
histogram.record(121.3);
histogram.record(332.1 ,
Attributes.builder().put("myKey", "myValue").build());
```

##### 升降计数器

`UpDownCounter` 有助于跟踪可以增加或减少的测量值。由于它是非单调的，其值并不代表在给定时间间隔内记录测量值的总和，而是在指标收集时刻的当前值。例如，我们可以通过向队列添加元素时递增计数器，以及从队列移除元素时递减计数器，来衡量队列中的项目数。当收集指标时，计数器将代表该时刻队列中的项目数，而不是已添加或移除的项目总数。

`UpDownCounter` 旨在用于获取某个被测量概念的当前值并不简单或操作开销较大的场景，因此首选跟踪增减量。在其他情况下（例如，获取数组的大小），建议使用异步 `UpDownCounter`，因为它的计算开销较小。

`UpDownCounter` 的操作与 `Counter` 非常相似，区别在于它允许在 `add()` 操作中使用负值：

```
LongUpDownCounter counter = meter
.upDownCounterBuilder("queue.size")
.setUnit("items")
.build();
# 向队列添加 4 个项目后
counter.add(4,
Attributes.of(AttributeKey.stringKey("name"), "myqueue"));
# 从队列移除 2 个项目后
counter.add(-2,
Attributes.of(AttributeKey.stringKey("name"), "myqueue"));
```

与 `Counter` 一样，`UpDownCounter` 通过在使用构建器时调用 `ofDoubles()` 方法来支持 `Double` 值。



##### 异步上下计数器（Asynchronous UpDownCounter）

为了在指标收集时报告那些值已预先计算好的非单调测量结果，推荐使用异步 `UpDownCounter`。这种异步仪表适用于跨时间序列的数据点求和具有意义的情况（例如，跨副本的内存使用量）。如果跨单个时间序列对值求和没有意义（例如，所有冰箱的当前温度），那么异步 `Gauge` 提供了语义上更正确的替代方案。

通常命名为 `ObservableUpDownCounter`（或语言习惯上的等效名称），它的行为方式与 `ObservableCounter` 类似。因此，之前解释过的所有关于注册或注销回调，以及如何处理重复测量的概念，在此同样适用。这两种仪表的区别在于，`ObservableUpDownCounter` 应报告非单调测量的当前值（例如，以字节为单位的内存使用量，它可以上升或下降）。对于单调递增的度量（例如，磁盘操作），则应使用 `ObservableCounter`。

此仪表的默认测量值类型是 `Long`。要注册一个测量 `Double` 值的 `ObservableUpDownCounter`，我们可以使用以下 Java 指令，在构建器上调用 `ofDoubles()` 方法：

```
ObservableDoubleUpDownCounter counter = meter
.upDownCounterBuilder("mycounter")
.ofDoubles()
.buildWithCallback(measurement -> {
measurement.record(2.3, Attributes.of(
AttributeKey.stringKey("myKey"), "foo"));
measurement.record(5.4, Attributes.of(
AttributeKey.stringKey("myKey"), "bar"));
});
```

##### 异步仪表（Asynchronous Gauge）

异步 `Gauge`，在语言实现中通常称为 `ObservableGauge`（或语言习惯上的等效名称），旨在用于在指标收集时报告非单调、非可加测量的当前值。虽然其操作与 `ObservableUpDownCounter` 几乎相同，但语义不同。Gauge 报告的值代表了那些不应跨时间序列相加的概念，例如内存利用率（百分比）或 CPU 温度。

作为一种异步仪表，之前在 `ObservableCounter` 中讨论的所有概念都适用于 `ObservableGauge`。此类仪表的默认值类型是 `Double`。可以通过以下代码进行注册：

```
ObservableDoubleGauge gauge = meter
.gaugeBuilder("mygauge")
.buildWithCallback(measurement -> {
measurement.record(2.3);
});
```

### 指标 SDK（Metrics SDK）

指标 SDK 的职责是为 `MeterProvider`、`Meter`、`Instrument` 以及所有其他允许报告测量的公共接口提供实现。此外，它还提供了将测量结果聚合为指标数据点、收集指标并将其导出到合适的后端的机制。

除了提供创建 `Meter` 实例的方法外，`MeterProvider` 还持有所有与指标收集、聚合和导出相关的配置。它配置以下内容：

*   **Meter 读取器（Meter readers）**：负责收集由仪表报告的指标，并可选择将其导出到配置的指标后端。可以在单个提供者上配置多个 Meter 读取器。

*   **视图（Views）**：它们动态定义聚合和属性，以将来自单个仪表的测量结果处理为指标。单个提供者可以注册多个视图。

*   **资源（Resource）**：与每个生成的指标相关联的 `Resource`。取决于 Meter 读取器和导出器的配置，这可能导致属性不会直接添加到指标数据点。

假设我们已经将 `opentelemetry-api` 和 `opentelemetry-sdk` Maven 工件声明为依赖项，我们可以创建一个 `MeterProvider` 并将其分配给一个全局可用的 `OpenTelemetry` 实例，如下所示：

```
# 空提供者，等同于直接调用 build()
SdkMeterProvider meterProvider = SdkMeterProvider.builder()
.setResource(Resource.getDefault())
.setClock(Clock.getDefault())
.build();
OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
.setMeterProvider(meterProvider)
.buildAndRegisterGlobal();
```

在 Java 中，可以设置一个特定的 `Clock` 实现，用于获取当前时间和经过的时间。默认情况下，它使用 `System.currentTimeMillis()` 和 `System.nanoTime()`，因此通常不需要调用 `setClock()`。

尽管之前的配置是有效的，但它不会从任何仪表收集任何指标。在本节的后面部分，我们将研究如何创建 `View` 和 `MetricReader` 实例，并将其注册到 `MeterProvider`，以及如何为相同目的配置 Java 代理。

`MeterProvider` 还提供了两个可用于清理内存中任何剩余测量结果或指标的函数：

*   `shutdown()`：停止所有已注册的 Meter 读取器。对于使用基于拉取的导出器（如 Prometheus）的读取器，这会停止用于导出指标的服务器端点。对于基于推送的导出器，指标会在关闭前刷新。调用此方法后，任何将来获取 meter 的调用都会返回一个无操作的 `Meter` 实例。

*   `forceFlush()`：刷新所有已注册的 Meter 读取器上的指标，导出所有已聚合指标的当前值。因此，这仅对使用基于推送的指标导出器的读取器有意义。

#### 聚合（Aggregation）

当仪表报告测量结果时，需要根据给定的函数和一组唯一属性在内存中进行聚合。这些聚合值由 Meter 读取器定期以指标数据点的形式提取，然后以适当的格式导出到指标后端。这不应与聚合时间性（aggregation temporality）混淆，后者定义了聚合所考虑的时间间隔，将在本章后面与 Meter 读取器一起讨论。

本节描述的聚合函数有一个共同点：它们都是*可分解聚合函数*。这允许这些函数生成的值在测量结果之间进行组合，并在需要时跨不同维度重新聚合，而无需在聚合时访问每个单独的测量结果。有关此类函数的更多信息，请访问 [*https://en.wikipedia.org/wiki/Aggregate_function#Decomposable_aggregate_functions*](https://en.wikipedia.org/wiki/Aggregate_function%2523Decomposable_aggregate_functions)。

每种仪表类型都有一个与之关联的默认聚合，以尽可能最准确的方式表示其含义：

| 仪表种类 | 默认聚合 |
| --- | --- |
| `Counter` | 总和（Sum） |
| 异步 `Counter` | 总和（Sum） |
| `UpDownCounter` | 总和（Sum） |
| 异步 `UpDownCounter` | 总和（Sum） |
| 异步 `Gauge` | 最后值（Last value） |
| `Histogram` | 显式桶直方图（Explicit bucket histogram） |

图 3-3，在第 3 章中，向我们展示了如何将不同的聚合应用于相同的测量结果会导致不同的报告值。OpenTelemetry 支持的每种聚合的详细信息将在以下章节中讨论。

##### 总和（Sum）

总和表示在给定时间间隔内，由仪表记录的*所有*测量结果（跨越一组唯一属性）的加总。它与任何类型的直方图和计数器兼容。由于 Gauge 根据定义是不可加的，因此各个实现可能不支持 `Gauge` 仪表的总和聚合（例如，Java）。

所得聚合的单调性将取决于原始仪表。单调递增的仪表，如 `Counter`、异步 `Counter` 或 `Histogram`，将产生单调总和，而 `UpDownCounter` 和异步 `UpDownCounter` 则不会。



##### 最后一个值

最后值聚合使用 `Gauge` 工具在一组唯一属性上针对给定时间间隔报告的最后一个值。例如，如果我们通过一个使用 `room` 属性的 `Gauge` 工具记录温度测量值，当应用删除该属性的最后值聚合时，结果值将代表*任何*房间最后记录的温度。此聚合类型旨在与 gauge 类型一起使用，在其他类型的工具上使用它可能不被实现该功能的 SDK（例如 Java）所支持。

##### 显式桶直方图

直方图是对一组数值分布情况的近似表示。它允许从测量集合中获取统计信息（例如任意百分位数），而无需存储每一个单独的值。为此，直方图将值的范围划分为多个桶或区间。如图 7-3 所示，该图将请求的响应时间划分为 11 个桶。当使用直方图聚合记录一个给定值时，首先找到该值对应的桶，然后其对应的桶计数器增加 1。这意味着每个桶可以被视为一个单调递增的计数器。

![](img/536843_1_En_7_Fig3_HTML.jpg)

一个标题为“直方图记录 134”的直方图，带有一个标记为“+1”的箭头，指向 x 轴上值为 100 的柱子。

**图 7-3** 一个简单的直方图表示，将一个值记录到桶中

直方图需要每个测量值具有单调递增的值，以便找到要递增的合适桶。因此，直方图聚合唯一支持的工具是 `Counter` 和 `Histogram`。

指标后端通常需要在桶边界内进行某种类型的插值，才能回答某些查询。例如，如果我们想要知道一个有 200 个报告测量值的分布的 90 百分位数，我们可以从 0 开始累加所有桶计数器，直到达到 180（即 200 的 90%）。然而，这个过程通常不会正好结束于一个精确的桶边界（例如，我们可能累加桶计数器到了 170，而下一个桶增加了 20 个计数），因此查询函数需要插值结果，通常使用线性插值，并近似估算出 180 将落在最后一个桶内的哪个位置。在这种情况下，它将是桶的中间位置，因为 180 位于 170 和 170+20 之间。这使得桶边界的选择对于准确表示分布至关重要。桶越多，表示就越准确。然而，桶的数量越多通常会导致更高的内存和数据传输成本，因此必须谨慎操作。

在定义显式桶直方图聚合时，可以配置桶边界。默认边界以递增方式扩展，以便更准确地表示较低的值，而不是较高的值：

```
[ 0, 5, 10, 25, 50, 75, 100, 250, 500, 1000, 2500, 5000, 7500, 10000 ]
```

这些值对应于以下桶：

```
(-∞, 0],
(0, 5.0],
(5.0, 10.0],
(10.0, 25.0],
(25.0, 50.0],
(50.0, 75.0],
(75.0, 100.0],
(100.0, 250.0],
(250.0, 500.0],
(500.0, 1000.0],
(1000.0, 2500.0],
(2500.0, 5000.0],
(5000.0, 10000.0],
(10000.0 +∞)
```

除了桶计数，OpenTelemetry 中的直方图聚合还可以计算所有值的最小值、最大值和总和（结合总计数，可以轻松计算平均值），从而更全面地了解分布情况。

直方图聚合可以根据导出器的不同，作为单个数据点或多个数据点导出（例如，Prometheus 将直方图桶和最小值/最大值表示为单独的数据点，而 OTLP 则将它们表示为具有多个值的单个数据点）。

##### 指数直方图

正如我们所见，直方图桶边界的选择是准确表示分布的关键。在计算领域，我们通常对较低的值有更高的精度要求。例如，如果我们有一个服务，其大多数请求都在 100 毫秒内完成，那么将第一个桶的边界设置为 `(0, 100.0]` 将提供不了多少信息。所有请求都会落入同一个桶中，线性插值也无济于事（例如，80 百分位数很可能就是 80）。

软件系统通常呈现长尾分布。HTTP 服务器绝大多数的响应时间通常落在分布较低端的一个小区域内，而较长的响应时间则代表受垃圾回收、CPU 限制或网络抖动等外部因素影响的异常响应。这些长响应时间不太常见，并且分布范围更广，一直延伸到分布的较高端。

为了更动态地支持这些类型的分布，OTEP-149（详见 [*https://github.com/open-telemetry/oteps/blob/main/text/0149-exponential-histogram.md*](https://github.com/open-telemetry/oteps/blob/main/text/0149-exponential-histogram.md)）添加了对指数直方图的支持。该 OTEP 更详细地解释了这种聚合类型的数学原理，其详细程度超出了我们本节所能覆盖的范围。就我们的目的而言，理解指数直方图聚合使用指数公式来控制桶边界，并使用一个 `scale` 参数来控制分辨率就足够了。该参数在 OpenTelemetry SDK 中不可配置，而是由实现根据报告的值范围自动计算。以这种方式定义的指数桶的使用，通常能使用比显式桶更少的桶边界来获得更准确的分布表示，同时解决了直方图的一个挑战，即具有重叠桶的直方图的合并问题（例如，将边界为 `[0, 5, 10]` 的直方图与边界为 `[0, 3, 9]` 的直方图合并）。

指数直方图并非是 OpenTelemetry 实现必须符合规范的要求。那些确实实现了它的实现（例如 Java）会接受某些参数来配置它们，例如给定直方图的最大桶数。与显式桶直方图一样，指数桶直方图仅支持 `Counter` 或 `Histogram` 工具。

##### 丢弃

在配置视图时，可以定义此聚合来丢弃来自任何匹配给定条件的工具的测量值。任何报告给具有此聚合类型的工具的测量值都将被立即丢弃。丢弃聚合支持所有工具类型。



#### 视图

默认聚合通常最适合表示指标。毕竟，仪表化工具的原始设计者原本就希望用指标来代表特定的概念。然而，在配置 OpenTelemetry SDK 时，应用所有者可能决定动态指定单个仪表的聚合方式，或更改指标的属性，如名称、描述或属性。当在现有系统中大规模部署 OpenTelemetry 时，这非常有用，因为它有助于降低自动仪表化指标的基数或移除不必要的属性。最终，指标视图应为服务所有者呈现有意义的聚合。

一个 `MeterProvider` 可以注册一个或多个 `View` 定义。它们包含以下属性：

- **仪表选择标准**：仪表必须匹配给定标准中的*所有*指定属性，`View` 才能应用于它们。这些属性可以包括仪表名称、仪表类型、计量表名称、计量表版本或计量表 schema URL 中的一个或多个。对于仪表名称匹配，SDK 支持使用单个 `*` 字符匹配所有仪表名称，并且可能还支持单个通配符，如 `?` 或 `*`，以匹配零个或多个字符。
- **指标配置**：允许配置如何从匹配的仪表生成指标：
  - **名称**：如果提供，它将覆盖生成指标中的仪表名称。
  - **描述**：如果提供，它将覆盖生成指标中的仪表描述。
  - **属性键**：如果提供，则配置的聚合将应用于指定的属性键列表。不在列表中的属性将被忽略。
  - **聚合**：如果提供，它将覆盖仪表的默认聚合。仪表必须支持指定的聚合类型。

在同一个 `MeterProvider` 下注册多个同名视图可能会导致指标重复或语义错误，正如之前在讨论仪表注册时所提到的。

以下 Java 示例在构建 `MeterProvider` 时注册了两个指标视图——一个用于对匹配指定标准的所有 `Counter` 仪表使用直方图进行聚合，另一个用于重命名直方图指标，同时删除除 `foo` 或 `bar` 之外的所有属性：

```
SdkMeterProvider sdkMeterProvider = SdkMeterProvider.builder()
.registerView(
InstrumentSelector.builder()
.setType(InstrumentType.COUNTER)
.setName("*-counter")
.setMeterName("my-meter")
.setMeterVersion("1.0.0")
.setMeterSchemaUrl("http://example.com")
.build(),
View.builder()
.setAggregation(
Aggregation.explicitBucketHistogram(
Arrays.asList(1.0, 3.0, 9.0)))
.build())
.registerView(
InstrumentSelector.builder()
.setName("my-histogram")
.build(),
View.builder()
.setName("a-histogram")
.setAttributeFilter(
key -> key.equals("foo") || key.equals("bar"))
.build())
.build();
```

在使用 Java 代理时通过自动配置来配置指标视图，在撰写本文时尚处于孵化阶段的功能。不过，可以通过传递一个包含 YAML 文件的 `otel.experimental.metrics.view-config` 系统属性（或等效环境变量）来使用它。之前注册的等效视图如下所示：

```
- selector:
instrument_type: COUNTER
instrument_name: *-counter
meter_name: my-meter
meter_version: 1.0.0
meter_schema_url: http://example.com
view:
aggregation: explicit_bucket_histogram
aggregation_args:
bucket_boundaries: [1.0, 3.0, 9.0]
- selector:
instrument_name: my-histogram
view:
name: a-histogram
attribute_keys:
- foo
- bar
```

#### 样本（Exemplars）

当使用同步仪表（如计数器或直方图）记录测量值时，每个测量值都代表一个单独的操作或事件。尽管测量值被聚合为粒度更低的指标，但数据点可以用聚合间隔内某时刻捕获的粒度更高的数据进行装饰。这种高粒度数据被称为*样本（exemplar）*。样本提供两大功能：

- 记录已归入某个指标的样本数据，例如，记录在特定直方图桶中的单个值，其中可能包含未在当前活动视图中聚合的测量属性。
- 连接遥测信号（如指标和链路），允许从特定指标点（例如，直方图桶中计数的慢请求）导航到单个链路，从而提供调试有意义操作所需的遥测上下文。

为实现这一点，样本记录了以下信息：

- 单个测量值的数值
- 单个测量值的时间戳
- 与单个测量值关联但未包含在其仪表的当前活动 `View` 中的属性集
- 如果记录测量值时当前 `Context` 中存在活跃的 `SpanContext`，则包含 trace ID 和 span ID

控制何时记录样本的行为由两个可扩展钩子控制：

- **过滤器（Filter）**：对测量值应用一个函数，以决定某个给定的测量值是否应记录样本。此函数可以访问测量属性和当前 `Context`。提供了一些内置过滤器，例如始终采样过滤器、从不采样过滤器，以及当活动 trace 正在被采样时进行采样的过滤器。
- **存储池（Reservoir）**：定义一个用于将样本“提供”到样本存储池中的函数，以及另一个用于从存储池中“收集”样本的函数，该收集函数由指标读取器在给定的收集周期内调用。

在撰写本文时，尽管样本在规范层面已处于功能冻结状态，但在实现中仍处于实验阶段。样本过滤器和存储池可以在构建 `MeterProvider` 时进行配置。在 Java 中，`ExemplarFilter` 配置还不是 `MeterProviderBuilder` 的一部分，但可以使用 `SdkMeterProviderUtil` 在 `MeterProviderBuilder` 上进行配置：

```
SdkMeterProviderUtil
.setExemplarFilter(builder, ExemplarFilter.alwaysSample());
```

或者，如果使用 Java 代理进行自动配置，则可以使用 `otel.metrics.exemplar.filter` 系统属性（或等效环境变量）配置要使用的预构建过滤器，支持的值为：`NONE`、`ALL`、`WITH_SAMPLED_TRACE`（默认值）。

在 Java 中，自定义的 `ExemplarReservoir` 配置尚不可用，但它将作为 `View` 的一个属性来实现，从而能够为各个仪表指定不同的存储池。当前实现配置了默认的固定大小存储池，其大小取决于应用程序可用的处理器数量。

图 7-4 展示了配置第 4 章中的 Prometheus 实例并添加 `--enable-feature=exemplar-storage` 标志，然后查询请求持续时间的第 90 百分位的结果。我们可以看到单个测量值的样本，以及 trace ID 和 span ID。一个集成的可观测平台可以使用这些数据来轻松在指标和链路之间进行导航。

![](img/536843_1_En_7_Fig4_HTML.png)

屏幕截图显示了标题为“prometheus”的窗口，其中包含一个带有散点图的面积图（位于“图”选项卡下）。屏幕上出现一个对话框，显示 trace 样本和相关系列值。

**图 7-4** Prometheus 中的样本支持



#### MetricReader（指标读取器）与 Exporter（导出器）

到目前为止，我们探讨了指标如何在应用内存中进行聚合。如果这些指标不被收集并导出到适当的指标后端，它们就不会有多大用处。为此，OpenTelemetry SDK 提供了 `MetricReader` 接口及内置实现，这些实现提供了以下功能：

*   从内存聚合中收集指标（以及样本数据）。对于基于推送的导出器（如 OTLP），可以在计划的时间间隔内执行；对于基于拉取的导出器（如 Prometheus），则可以按需执行。
*   处理 `forceFlush()` 和 `shutdown()` 操作，以确保所有内存中的指标被清理并导出。

以下属性可用于初始化一个 `MetricReader`：

*   **Exporter（导出器）**：要使用的 `MetricExporter` 实例。SDK 通常会提供用于 OTLP 和 Prometheus 的内置实现，以及一个以文本格式输出指标用于调试的日志导出器。
*   **Default aggregation（默认聚合）**：每种仪器类型使用的默认聚合。这不是一个必需参数。如果未提供，将使用每种仪器类型的默认聚合。无论如何，已注册的指标视图可以在事后配置聚合。
*   **Default temporality（默认时间性）**：默认情况下，导出器将使用累积时间性（关于聚合时间性的解释见下文）。配置后，对于支持增量时间性的聚合，可以使用该时间性。

可以在构建 `MetricProvider` 时注册 `MetricReader` 实例。可以注册多个具有各自导出器配置的指标读取器。例如，以下示例将在单个 `MetricProvider` 上注册三个 `MetricReader` 实例：

```
SdkMeterProvider sdkMeterProvider = SdkMeterProvider.builder()
.registerMetricReader(PeriodicMetricReader
.builder(LoggingMetricExporter.create())
.setInterval(Duration.ofMillis(30_000L))
.build())
.registerMetricReader(PrometheusHttpServer
.builder()
.setPort(9464)
.build())
.registerMetricReader(PeriodicMetricReader
.builder(OtlpGrpcMetricExporter
.builder()
.setDefaultAggregationSelector(
DefaultAggregationSelector.getDefault()
.with(InstrumentType.HISTOGRAM, Aggregation.sum()))
.setAggregationTemporalitySelector(
AggregationTemporalitySelector.deltaPreferred())
.setEndpoint("http://otel-collector:4317")
.build())
.build())
.build();
```

注册了一个 `PeriodicMetricReader`，每 30 秒收集一次指标，并使用 `LoggingMetricExporter` 将指标作为 `INFO` 级别的日志消息输出。`PrometheusHttpServer` 将在端口 `9464` 的默认 `/metrics` 路径上提供指标服务。每次调用该端点时，`MetricReader` 都会收集所有内存中的指标，并以累积时间性（Prometheus 唯一支持的聚合时间性）导出任何单调递增的值。最后，默认的 `PeriodicMetricReader`（1 分钟间隔）将使用 `OtlpGrpcMetricExporter`，以 OTLP 格式将指标推送到 `http://otel-collector:4317`。除非配置了 `View`，否则对于 `Histogram` 仪器，它将默认为求和聚合，并且将使用增量时间性来聚合单调递增的值。

每个 `MetricReader` 实例都会向仪器和指标视图注册，并有权访问内存中的聚合以保持一些内部状态。这允许读取器独立运行，从而实现各自的导出间隔和不同的时间性聚合。

在使用 Java agent 进行自动配置时，可以通过 `otel.metrics.exporter` 属性（或等效的环境变量）来配置要使用的导出器列表。它接受一个逗号分隔的列表，包含以下可能的值：

*   `otlp`：这是默认的导出器。使用此导出器时，`otel.exporter.otlp.metrics.*` 下的属性允许控制端点、证书、身份验证等。这些属性也可以在 `otel.exporter.otlp.*` 前缀下为所有 OTLP 导出器（追踪、指标、日志）全局控制。在 OTLP 指标导出器前缀内，有两个属性可以控制时间性和聚合：
    *   `temporality.preference`：可以是 `CUMULATIVE` 或 `DELTA`。
    *   `default.histogram.aggregation`：可以是 `EXPONENTIAL_BUCKET_HISTOGRAM` 或 `EXPLICIT_BUCKET_HISTOGRAM`。

*   `prometheus`：启动一个 Prometheus 服务器，绑定到配置的 `otel.exporter.prometheus.port` 和 `otel.exporter.prometheus.host`，Prometheus 可以使用该服务器在 `/metrics` 路径上抓取指标。

*   `logging`：将指标作为 `INFO` 级别的日志消息输出。它不暴露任何其他配置。

最后，`otel.metric.export.interval` 属性允许定义周期性指标读取器使用的收集间隔（以毫秒为单位）。默认值为 60,000（1 分钟）。



