# 6. 追踪

考虑到前几章讨论的内容，遥测上下文必须是实现可观测性的一个必要条件，这一点显而易见。毫不意外，为了实现 OpenTelemetry 的首个 1.x 版本，上下文和传播与追踪一起成为了需要重点关注的组件，因为它标准化了分布式事务中因果相关操作的表现方式。尽管第 5 章可能略显抽象，但当我们将其应用于追踪时，上下文、作用域和传播的概念将开始更具体地体现出来。在本章中，我们将研究 OpenTelemetry 追踪 API 和 SDK、配置、追踪上下文传播以及手动仪器化的最佳实践。

## 什么是分布式追踪？

在第 5 章探讨遥测上下文的概念时，我们解释了 OpenTelemetry 如何提供一种标准方式来管理和传播跨线程及同一工作单元内各服务间的执行范围值。正如我们所了解的，部分带内遥测数据（即在组件间作为业务消息传递的数据）是系统领域自定义的，通常由 baggage 表示。然而，有一类信息是所有分布式系统共有的。试想一下，如果每个团队或组织都使用自己的方式，直接通过 `Context` 和 `Propagator` API 来表示分布式事务及其组成操作和属性，那将是多么混乱。这无疑会阻碍协作，而且可观测性工具几乎无法处理这类数据，并提供有价值的分析和可视化来辅助调试。

归根结底，事务的概念并非某个领域所独有。大多数系统，尤其是分布式系统，都需要多个操作、组件和服务来执行给定的操作。这就是追踪发挥作用的地方。正如我们在第 3 章中介绍追踪时讨论的那样，它提供了数据表示和工具来检测、处理和导出这些数据，从而使可观测性平台能够对分布式系统提供高粒度的洞察。

对于习惯使用应用程序日志的人来说，可以将追踪视为具有报告持续时间计时的高粒度访问日志，不过在这种情况下，访问日志并不止步于 HTTP/RPC 层，而是深入到应用程序内部，对处理请求所涉及的有意义操作进行计时。追踪不是提供自由格式的日志消息，而是为每个事件提供一个结构，包括与它们所属的公共事务相关的默认属性，以及它们在该事务中的位置（即什么导致了某个操作）。在追踪中，这种结构化的数据表示称为 `Span`，而将所有操作链接到一个分布式事务下的逻辑概念称为 `Trace`。

这种粒度级别为分布式系统提供了非常有价值的洞察，但在大规模部署时，维护起来可能会变得具有挑战性。准确表示大型分布式系统所需的数据量，其导出、处理和存储在技术和财务上都可能是压倒性的。虽然其中一些数据对调试系统至关重要，但与应用日志类似，大部分数据并不那么重要。它们属于行为符合预期的事务，不包含错误且耗时可接受。幸运的是，追踪提供的结构和上下文允许开发采样算法，这些算法有助于仅保留所有追踪中的一小部分，确保丢弃大部分对调试无价值的追踪。尽管本章提到了采样，但这是一个值得在第 10 章中与 OpenTelemetry Collector 功能一起独立讨论的话题。

`Span` 的结构化特性使其非常强大。虽然它们通常被可视化地呈现为单个追踪的一部分，但也可以跨追踪进行分析，作为代表工作单元的独立事件，汇总其报告的持续时间并按多个维度分组。一些遥测后端允许对 `Span` 执行临时查询，例如，获取给定操作的平均持续时间。也可以从 OpenTelemetry Collectors 中的 `Span` 派生指标。当团队开始采用追踪时，这通常会导致过度使用 `Span` 来替代指标。正如伊恩·马尔科姆博士在史蒂文·斯皮尔伯格的电影《侏罗纪公园》中那句名言所说：“是啊，但你们的科学家们太专注于他们能不能做到，以至于没有停下来思考他们是否应该做。”追踪采样会影响直接从 `Span` 中提取的任何解释，因为它通常会使分布偏向最坏的情况，即包含错误或最慢响应时间的事务，也就是那些值得调试的。即使在未进行采样的系统中，高吞吐量系统中追踪管道处理的大量数据和基数通常也会导致信号不如直接来自服务的指标稳定。正如我们将在第 7 章中介绍的那样，由于指标的数据量更小和 API 设计不同，它们通过将多个事件聚合到单个数据点，可以受益于更长的导出重试循环和其他机制，这些机制可以处理短暂的服务中断，而不会牺牲信号的稳定性。

这并不意味着不应该使用 `Span` 来分析趋势。恰恰相反。分布式追踪可以而且应该用于识别跨服务和操作的回归、检测异常，并提供指向单个示例（即追踪）的链接，以提供回归发生原因的证据。然而，它并非追踪长期 KPI 最推荐的信号。通过 OpenTelemetry，我们可以为每个用例使用正确的信号，并且由于共享上下文的存在，可以将属于同一事务的信号关联起来。

**提示** 追踪的目的是通过帮助识别跨服务和操作的异常，并提供高粒度的示例，以必要的上下文证据支持根因调查，从而辅助调试。但它不能替代指标。

## 追踪 API

遵循 OpenTelemetry 的设计原则，追踪 API 定义了一组公共接口和最简实现，依靠在应用程序启动时配置的 SDK 来提供所需行为。这确保了应用程序中直接实现的任何检测，或其任何第三方库依赖项，即使没有配置 SDK，也不会对所述应用程序产生副作用。在这种情况下，追踪 API 变成了一个无操作（no-op）API，上下文传播除外。如果配置了传播器，即使没有配置追踪器，追踪上下文也可以在服务中传播，从而避免产生不连续的追踪。

### 追踪器与追踪器提供者

当我们初始化 OpenTelemetry SDK 并将其注册到全局 OpenTelemetry 实例时，可以配置一个 `TracerProvider`。尽管使用单个实例是最常见的用例，但在一个应用程序中可能存在多个 `TracerProvider` 实例。例如，当需要使用不同的追踪器配置时，这可能会很有用。

顾名思义，`TracerProvider` 的职责是提供 `Tracer` 实例。相应地，`Tracer` 的职责是创建 `Span`。要获取一个追踪器，可以使用以下参数：

- **名称**：追踪器的名称。它可以是一个 instrumentation 库的名称，对于自定义 instrumentation 或库内建的 instrumentation，它可以是库名、类名、包名等。这是一个 **必选** 参数。如果未传入，则默认为空字符串。

- **版本**：instrumentation 或被 instrumentation 的库的版本（如果有的话）。这是一个 **可选** 参数。

- **Schema URL**：**可选** 参数，用于指定应附加到该追踪器生成的所有事件上的 `schema_url`。

- **属性**：一组可选的属性，用于关联到 instrumentation 作用域，并应用到此追踪器发出的所有 `Span` 上。

名称、版本和 Schema URL 共同唯一标识了一个追踪器的 *instrumentation 作用域*。OpenTelemetry 规范并未规定在获取追踪器时是返回相同的还是不同的 `Tracer` 实例。不同的语言可以有不同的实现方式。例如，在 Java 中，实例会以线程安全的方式从组件注册表中返回，因此使用相同参数调用两次获取追踪器的方法，将会返回同一个 `Tracer` 实例。

在 Java 中，我们可以从 `TracerProvider` 或 `OpenTelemetry` 实例（它会使用已注册的追踪器提供者）中获取一个追踪器：

```java
Tracer tracer = openTelemetry
.tracerBuilder("my-library")
.setInstrumentationVersion("0.1.0")
.setSchemaUrl("http://example.com")
.build();
```

如第 4 章所述，`OpenTelemetry` 实例可以通过 `GlobalOpenTelemetry.get()` 获取，但我们更鼓励通过诸如依赖注入等其他方式，使该实例可用于被 instrumentation 的类。

### Span 的创建与上下文交互

一个 `Span` 表示一个追踪（trace）内的单个工作单元。每个追踪都从一个根 `Span` 开始，该 `Span` 通常封装了在分布式系统中完成特定事务所需的工作。一个追踪中的每个 `Span` 可以有一个或多个子 `Span`，这些子 `Span` 定义了父 `Span` 完成其工作所依赖的不同操作。

作为一个结构化事件，一个 `Span` 具有以下属性：

- **名称**：`Span` 名称，代表一个工作单元。名称必须遵循 OpenTelemetry 语义约定，并具有统计显著性，以便于跨追踪进行分析（例如，强烈不鼓励使用包含 UID 或其他高基数（high-cardinality）值的 `Span` 名称）。

- **Span 上下文**：不要与常见的遥测 `Context` 混淆，`SpanContext` 描述了唯一标识该 `Span` 的信息（即 `TraceId` 和 `SpanId`），以及与该追踪相关的其他标志和值。它通常存储在 `Context` 中（作用域内的活跃 `Span` 就是当前上下文中的 `Span`），并被传播到其他执行单元和服务之间。它符合 W3C TraceContext 规范，本章稍后将详细介绍。

- **父 Span**：一个可选的父 Span，以 `Span` 或 `SpanContext` 引用的形式存在。它包含了追踪树中 Span 之间的因果关系。

- **Span 类型**：`SpanKind` 描述了父子 Span 关系的语义。它可以有以下值之一：
  - `CLIENT`：在调用方进行 instrumentation 的同步远程调用，例如 HTTP 请求，此 Span 在收到响应前不应被视为完成。除非它代表对一个外部系统的调用，否则它通常是 `SERVER` Span 的父 Span。
  - `SERVER`：在被调用方进行 instrumentation 的同步远程调用，此 Span 在向调用方返回响应前不应被视为完成。除非它代表来自外部系统或用户的调用，否则它通常是 `CLIENT` Span 的子 Span。
  - `PRODUCER`：在发起方进行 instrumentation 的异步请求，例如队列中的消息，此 Span 通常在其 `CONSUMER` 子 Span 开始之前完成。
  - `CONSUMER`：在接收方进行 instrumentation 的异步请求，`PRODUCER` 父 Span 可能在此 Span 开始之前就已经完成。
  - `INTERNAL`：代表服务内部的操作。这是创建 Span 时的默认值。

- **开始时间戳**：Span 在 Unix 纪元时间中的开始时间，精度最小为毫秒，最大为纳秒。

- **结束时间戳**：Span 在 Unix 纪元时间中的结束时间，精度最小为毫秒，最大为纳秒。

- **属性**：一组键值对，其中键必须是非空、非空的字符串，值必须是原始类型（例如字符串、布尔值等）或原始值的数组。如果可能，属性键应遵循 OpenTelemetry 语义约定。

- **链接**：一组 `Link` 实例，每个 `Link` 包含对同一追踪或不同追踪中另一个 `Span` 或 `SpanContext` 的引用，以及一组可选的描述该链接的属性。链接只能在 Span 创建时添加。

- **事件**：一组 `Event` 实例，每个 `Event` 由其名称、时间戳以及零个或多个描述该事件的属性来描述。

- **状态**：定义由 Span 表示的工作单元的结果。状态包含一个状态码和一个可选的描述（仅在错误情况下使用）。状态码可以是以下之一：
  - `UNSET`：默认状态，通常表示操作按预期完成。
  - `OK`：表示应用程序所有者有意决定将此 Span 标记为成功，并且不应被覆盖。
  - `ERROR`：表示操作包含错误。

### 创建有意义的 Span：粒度与层级

创建 Span 时需要考虑的一个重要方面是**粒度**。Span 应当表示在评估系统健康状况时具有统计意义的工作单元。例如，创建一个内部 Span 来检测一个私有方法，如果该方法在父 Span 的总耗时中占比不到 1%，并且总是将错误传播给调用者，那么这种方式可能效果不佳。除了可能增加传输和存储成本外，它还可能给链路添加噪音，使得识别关键改进领域变得更加困难，尤其是在单个操作中该检测方法被多次调用的情况下。对于某些此类场景，使用 Span 事件可能更合适，它为在操作内标注单个事件提供了一种更精简的方式。而在另一端，仅依赖 `SERVER` 和 `CLIENT` Span（在大多数情况下会被自动检测）对于涉及复杂内部处理的操作来说可能过于笼统。

> **提示**
>
> 创建既不过于笼统、又不过于冗长的 Span 可以提升可观测性，并将数据量保持在合理水平。通过识别优化机会和应用程序中捕获错误可能有用的关键点，让您的 Span 富有意义。

对于服务所有者来说，一个好的实践是从其服务的 `SERVER` Span 开始，然后逐步向内构建追踪链路。图 6-1 展示了此过程的一个简单示例。我们可以看到，通过文档 ID 检索 PDF 文档的端点完成所需的时间，比从另一个服务检索文档内容的 `CLIENT` Span 要长得多。服务所有者可能对服务内部可能发生的事情有一些直觉，但缺乏支持其说法的证据。在这种情况下，将主操作分解并创建三个子 Span 是很有用的：`get-content`、`load-tpl` 和 `render-pdf`。现在我们可以清楚地看到，大部分时间都花在了渲染 PDF 上，并且，如果我们想优化此操作，也许可以在检索内容的同时并发加载模板。

![图 6-1：通过文档 ID 检索 PDF 文档的 API 的两个追踪示例。第一个程序使用基本方法。第二个程序是添加 Span 后的检索。它包含了加载模板和渲染 PDF。图中描绘了两者检索所花费的时间。](img/536843_1_En_6_Fig1_HTML.png)

**图 6-1** 使用内部 Span 手动检测长耗时操作

### 在 Java 中使用 Tracing API

为了演示 Java 中的 Tracing API，我们可以使用上一节初始化的 `Tracer` 来启动一个带有单个属性的 Span，然后结束它：

```java
Span span = tracer.spanBuilder("my first span")
        .setAttribute("isFirst", true)
        .setNoParent()
        .startSpan();
...
span.end();
```

这将生成一个 `INTERNAL` Span（默认 Span 类型），其开始和结束时间戳分别为 `startSpan()` 和 `end()` 方法被调用的时刻。但是，`SpanBuilder` 和 `Span` 类提供了在需要时使用不同时间戳的方法。由于 Java 隐式处理上下文，任何创建的 Span 都会自动成为当前上下文中活跃 Span 的子 Span。这通常是期望的行为，但可以通过调用 `setNoParent()` 或在创建 Span 时手动设置父 Span 来覆盖。在前面的示例中，我们的 Span 将没有父 Span，使其成为新 Trace 的根 Span。

孤立的 Span 作用不大，所以让我们创建一个 Span 层级结构，其中一个 Span 是另一个 Span 的子 Span。在以下示例中，当 `myMethod()` 被调用时，`main operation` Span 将成为当前上下文中任何活跃 Span 的子 Span。然后，`inner operation` Span 被创建为 `main operation` Span 的子 Span：

```java
void myMethod() {
    // 自动成为上下文中当前 Span 的子 Span
    Span parentSpan = tracer.spanBuilder("main operation")
            .startSpan();
    try {
        innerMethod(parentSpan);
    } finally {
        parentSpan.end();
    }
}

void innerMethod(Span parentSpan) {
    Span span = tracer.spanBuilder("inner operation")
            .setParent(Context.current().with(parentSpan))
            .startSpan();
    try {
        // 执行一些工作
    } finally {
        span.end();
    }
}
```

这会产生两个 Span 的层级结构，但很容易看出这会带来问题。我们必须将 `parentSpan` 作为参数传递给内部方法。这肯定不具备可扩展性，并且向现有代码库添加检测将成为开发人员的噩梦，因为需要修改方法签名。幸运的是，Tracing API 在某些语言（如 Java、Python 或 Node）中提供了轻松管理上下文的方法。正如我们在前一章中所见，与其直接使用 Context API 管理追踪上下文，推荐通过 Tracing API 处理上下文。以下代码将实现相同的行为：

```java
void myMethod() {
    // 自动成为上下文中当前 Span 的子 Span
    Span parentSpan = tracer.spanBuilder("main operation")
            .startSpan();
    try(Scope ignored = parentSpan.makeCurrent()) {
        innerMethod();
    } finally {
        parentSpan.end();
    }
}

void innerMethod() {
    // 自动成为 parentSpan 的子 Span
    Span span = tracer.spanBuilder("inner operation")
            .startSpan();
    try(Scope ignored = childSpan.makeCurrent()) {
        // 执行一些工作
    } finally {
        span.end();
    }
}
```

`innerMethod()`不再需要将父 Span 作为参数传递。相反，通过`myMethod()`中调用`makeCurrent()`，创建了一个作用域，其中`parentSpan`作为当前上下文中的 Span。当内部方法在该作用域内创建 Span 时，它会自动使用`Span.current()`作为父 Span，在本例中对应`parentSpan`。Tracing API 中管理 Span 上下文的方式与 Baggage API 处理 Baggage 的方式相同，后者在第 5 章中有详细解释。两者都使用存储在同一上下文中的值，并由不同的键标识，依赖于底层的 Context API。

> **警告**
>
> 结束一个 Span 并不意味着它运行的作用域会自动关闭，或者当前上下文会被分离。Span 的生命周期独立于它操作的作用域或上下文；例如，一个 Span 可能已经结束，但仍然作为当前上下文中的活跃 Span。反之，关闭作用域并不会结束 Span，因此确保始终调用`end()`方法以避免内存泄漏非常重要。

如前所述，Span 默认被创建为`INTERNAL`类型。一旦创建 Span，`SpanKind`就无法修改，但可以在创建时指定：

```java
Span span = tracer.spanBuilder("/api/v1")
        .setSpanKind(SpanKind.SERVER)
        .startSpan();
```

另一个只能在创建 Span 时配置的属性是 Span *链接*列表。链接可用于在逻辑上连接两个或多个 Span（可能位于不同的 Trace 中），这些 Span 在某种程度上相关，但没有因果关系。例如，如果我们启动一个异步任务，但该任务的结果不影响当前操作，我们可能决定将其分离到不同的 Trace 中，并将描述该任务的 Span 链接到原始操作。要创建一个启动新 Trace 的 Span，并与当前 Span 建立非因果关系链接，我们可以使用：

```java
Span span = tracer.spanBuilder("linkedSpan")
        .setNoParent()
        .addLink(Span.current().getSpanContext(),
                Attributes.builder().put("submitter", "mainMethod").build())
        .startSpan();
```

`addLink()`方法可以被多次调用，从而为创建的 Span 添加多个链接。它也可以带或不带属性调用，尽管建议添加属性来描述链接 Span 之间的关系。

使用追踪 API 创建 span 并非总是必要的，尤其是在简单用例中。某些语言提供了辅助机制，例如 Python 中的 `@tracer.start_as_current_span` 装饰器，或 Java 中的 `@WithSpan` 注解。后者作为 `opentelemetry-instrumentation-annotations` Maven 构件的一部分提供。这些机制会将带有注解的方法包装成一个 span，并可选择性地接受名称、属性和 span 类型作为参数。有关 Java 注解的更多信息，请参见 [https://opentelemetry.io/docs/instrumentation/java/automatic/annotations](https://opentelemetry.io/docs/instrumentation/java/automatic/annotations)。

#### 向现有 Span 添加属性

创建新的 span 并非总是必要或推荐的，尤其是在已配置检测包的情况下。在大多数情况下，向现有 span 添加属性或事件，就是满足特定领域用例所需的所有必要检测。以第 4 章中的自动检测示例为例，该示例向 `http://localhost:8080/people` 端点发送 `POST` 请求，以插入包含姓名和职位的新用户名，我们可能希望使用职位来注释这些 span。为此，我们可以在提供该资源的方法中获取当前 span，并将作为参数传递的职位添加为一个*属性*：

```java
@POST
@UnitOfWork
public Person createPerson(@Valid Person person) {
    Span span = Span.current();
    span.setAttribute("job.title", person.getJobTitle());
    return peopleDAO.create(person);
}
```

图 6-2 展示了按照第 4 章所述，重建包含上述更改的 `dropwizard-example-2.1.1.jar` 文件，然后向运行 OpenTelemetry Java 代理的应用程序的 `/people` 端点发送相同的 POST 请求后，Jaeger UI 中的追踪信息。我们可以看到 `PeopleResource.createPerson` span 现在带有一个 `job.title` 属性进行注释。

![img/536843_1_En_6_Fig2_HTML.png](img/536843_1_En_6_Fig2_HTML.png)

一张 Jaeger UI 网页上 drop wizard-example 的截图，带有追踪时间线。它描绘了在服务与操作下创建 people resource 文件的过程。

**图 6-2** 在 dropwizard-example 中使用 `job.title` 注释 span

调用 `setAttribute()` 会覆盖 span 中该键已存在的任何属性。在 Java 中，也可以使用 `setAllAttributes()` 方法同时设置多个属性。

除属性外，在某些情况下，我们可能希望跟踪操作过程中的**单个**标记，而无需为此创建一个完整的 span。这适用于那些本身意义不大，但了解其发生时间或是否发生可以增强 span 提供的调试上下文的子操作。为了支持这种用例，可以使用*事件*列表来装饰 span，如下所示：

```java
span.addEvent("something happened");
span.addEvent("something happened earlier",
        Instant.ofEpochMilli(1664640662000L));
span.addEvent("something else happened",
        Attributes.builder().put("eventKey", 42).build());
```

事件由一个名称、一个时间戳和一组可选的属性组成。默认情况下，当事件添加到 span 时，会采用当前时间戳，但也可以在需要时指定时间戳。

在绝大多数情况下，创建 span 时赋予的名称就足够了。然而，在某些情况下，需要在后续阶段，当有更多信息可用于构建有意义的名称时，对 *span 名称*进行调整。例如，`SERVER` 类型的 span 就属于这种情况。OpenTelemetry 语义约定不鼓励在 span 名称中使用无限制的基数，因此，对于像 `/api/people/12` 这样的 URL，HTTP 服务器检测库可能会创建一个名为 `HTTP GET` 的 span，因为使用 URL 会导致不同的 span 名称（按人员 ID）。随后，控制器或中间件检测库可以利用该层中可用的信息，将 span 名称更新为类似 `/api/people/{person_id}` 的内容，这能更好地表示操作，同时控制基数。例如：

```java
span.updateName("/api/people/{person_id}");
```

**警告** 任何基于 span 名称的采样行为都可能受到更新 span 名称的影响，因为采样器可能只会考虑 span 创建时赋予的名称。

#### 表示错误和异常

Span 提供了一种表示操作结果的标准方式。默认情况下，除非被修改，span 的状态码是 `UNSET`。这表示 span 捕获的操作已正常完成。

为了表示错误情况，我们可以将 span 的状态码更改为 `ERROR`，并可选择性地提供错误的描述，例如：

```java
@WithSpan
void myMethod() {
try {
// 一些工作
} catch (Exception e) {
Span.current().setStatus(StatusCode.ERROR,
"an error ocurred");
}
}
```

虽然我们可以将异常名称或消息作为描述添加，但追踪 API 提供了 `recordException()` 方法来处理异常：

```java
@WithSpan
void myMethod() {
try {
// 一些工作
} catch (Exception e) {
Span.current().setStatus(StatusCode.ERROR,
"an error occurred");
Span.current().recordException(e);
}
}
```

这提供了一种遵循 OpenTelemetry 语义约定的简化且标准的异常表示方法。它会在 span 上创建一个新事件，名称为 `exception`，属性为 `exception.type`、`exception.message` 和 `exception.stacktrace`（这些属性是从作为参数传入的 `Throwable` 对象中获取的）。此外，此方法允许传递额外的属性，这些属性将附加到异常事件中。

还有第三个状态码 `OK`，它具有特殊意义。通常，检测库和手动创建的 span 在未发生错误时应将状态保留为 `UNSET`。但是，在某些情况下，应用程序所有者想要覆盖由其他库设置的 span 状态，或者想要指示某个特定案例应被视为成功。例如，当返回 `404` 状态码时，HTTP 客户端库检测可能会将 span 的状态设置为 `ERROR`，但应用程序所有者可能期望返回 `404`。在这种情况下，可以将 span 状态更改为 `OK`：

```java
span.setStatus(StatusCode.OK);
```

#### 追踪异步任务

父 span 与子 span 之间的关系应体现因果性和依赖性。父 span 所描述的操作引发了子 span 的操作，并且在某种程度上也依赖于子 span 的执行结果。这一点在我们考虑异步代码执行时尤为重要。正如我们在第 5 章所见，上下文 API 提供了在隐式管理上下文的语言中，在执行单元（即线程）之间传播上下文的功能。让我们看下面这个简单示例，其中 `mainOp()` 方法异步调用 `slumber()` 方法，随后等待其返回结果以便记录休眠时长：

```java
void mainOp() throws Exception {
  Span span = tracer.spanBuilder("mainOp").startSpan();
  try(Scope ignored = span.makeCurrent()) {
    // 等待 slumber 返回
    long millis = CompletableFuture
      .supplyAsync(Context.current()
        .wrapSupplier(()-> slumber()))
      .get();
    LOGGER.info("Back from a {} ms slumber", millis);
  } finally {
    span.end();
  }
}
long slumber() {
  // 生成 100 到 1000 之间的随机数
  long millis = (long) (Math.random() * (1000 - 100) + 100);
  Span span = tracer.spanBuilder("slumber").startSpan();
  try(Scope ignored = span.makeCurrent()) {
    Thread.sleep(millis);
  } catch (InterruptedException e) {
    span.setStatus(StatusCode.ERROR, "slumber interrupted");
  } finally {
    span.end();
  }
  return millis;
}
```

利用上下文 API 的 `wrapSupplier()` 功能，我们可以传播追踪上下文，使两个 span 属于同一条 trace，如图 6-3 所示（其中添加了一个名为 `/api/v1/main` 的 `SERVER` span 作为 `mainOp` 的父 span）。在此例中，虽然任务是异步执行的，但主方法依赖其子操作来完成工作，因此它在同一条 trace 中被正确表示。

![](img/536843_1_En_6_Fig3_HTML.jpg)

**图 6-3** — 在线程间传播 span 上下文

为简化上述示例，如果我们使用 Java agent，可以依赖 `executor` 的 instrumentation 来自动传播提交给 `ForkJoinPool` 执行器的任务（默认启用）。我们也可以在依赖中包含 `opentelemetry-instrumentation-annotations` 包，以便使用注解。有了这些 instrumentation 后，等效的代码将如下所示：

```java
@WithSpan("mainOp")
void mainOp() throws Exception {
  // 等待 slumber 返回
  long millis = CompletableFuture
    .supplyAsync(()-> slumber())
    .get();
  LOGGER.info("Back from a {} ms slumber", millis);
}
@WithSpan("slumber")
long slumber() {
  // 生成 100 到 1000 之间的随机数
  long millis = (long) (Math.random() * (1000 - 100) + 100);
  try {
    Thread.sleep(millis);
  } catch (InterruptedException e) {
    Span.current().setStatus(StatusCode.ERROR, "slumber interrupted");
  }
  return millis;
}
```

作为应用程序所有者，我们可能决定不再需要等待 `slumber()` 方法返回，可以避免在调用 `CompletableFuture` 的 `get()` 时阻塞线程，转而使用 `runAsync()` 将其转换为即发即弃的异步任务执行。这会打破 `mainOp` span 与 `slumber` span 之间的依赖关系，因为父 span 不再依赖子 span 完成其执行。图 6-4 展示了这会对 trace 产生的影响，父 span 可能在子 span 开始之前就已完成，以及如何将此即发即弃操作拆分为两条 trace 可能提供更好的表示。

![](img/536843_1_En_6_Fig4_HTML.png)

**图 6-4** — 为即发即弃任务拆分 trace

将所有 span 放在同一条 trace 中起初可能看起来不是问题，但最终 trace 无法准确表示操作之间的依赖关系。当我们考虑公共 API 时，通常关心的是表示客户端所体验的行为。`slumber()` 方法的完成时间可能比其父方法长数个数量级，或者可能失败，但客户端收到的响应却不受影响。在通过根 span 分析 trace 以了解系统行为时，这可能导致对始于 `/api/v1/main` 的 trace 产生错误解读。这在 trace 进行采样时尤其重要。一种常见的采样方法是考虑整个 trace，并保留包含错误的 trace，或完成时间超过特定阈值的 trace。将 `slumber` 保留为 trace 的一部分会影响采样结果，因为我们保留的是 `slumber()` 方法耗时较长的 trace，而不是客户端收到慢响应的 trace，后者通常是服务所有者所关心的。

> **提示：** 将操作中产生的异步任务表示为子 span 在即发即弃操作中可能并非总是理想行为，尤其是在使用某些类型的 trace 采样时。

为了解决这个问题，我们可以将 trace 拆分为两条，创建一条新的 trace，其中 `slumber` 作为根 span，并通过 span 链接回 `mainOp` span，如图 6-4 所示：

```
@WithSpan("mainOp")
void mainOp() {
  // 不要等待 slumber 返回（即发即弃）
  CompletableFuture.runAsync(()-> slumber());
}
long slumber() {
  // 生成 100 到 1000 之间的随机数
  long millis = (long) (Math.random() * (1000 - 100) + 100);
  Span span = tracer.spanBuilder("slumber")
    .setNoParent()
    .addLink(Span.current().getSpanContext())
    .startSpan();
  try(Scope ignored = span.makeCurrent()) {
    Thread.sleep(millis);
  } catch (InterruptedException e) {
    span.setStatus(StatusCode.ERROR, "slumber interrupted");
  } finally {
    span.end();
  }
  return millis;
}
```

OpenTracing 的用户可能会认出这种 span 之间的关系，它通过 span 链接表示，相当于 `FOLLOWS_FROM` 引用。

### 追踪 SDK

在上一节中，我们提到，如果未配置 SDK，追踪 API 中的 `TracerProvider`、`Tracer` 和 `Span` 仅包含有限功能以提供空操作（no-op）行为。作为 API 的标准实现，追踪 SDK 实现了这些接口，以在内存中表示跨度（span）、对其进行处理并将其导出到追踪后端。

除了提供 `Tracer` 实例外，OpenTelemetry SDK 中的 `TracerProvider` 实现还包含所有跨度处理配置。这包括以下内容：

-   **跨度处理器**：在跨度开始或结束时调用的钩子列表，包括导出器。默认情况下，未定义处理器。

-   **ID 生成器**：定义如何生成跨度 ID 和追踪 ID。默认情况下，会返回随机生成的 16 字节追踪 ID 和 8 字节跨度 ID。

-   **跨度限制**：通过对跨度属性、事件、链接的数量或属性长度设置特定限制，帮助确保有缺陷的 instrumentation 不会耗尽可用内存。虽然属性、事件和链接的数量有默认值，但属性长度默认不受限制。

-   **采样器**：用于决定是否应对某个跨度进行采样的方法。我们将在第 10 章中详细讨论采样器，以及在 OpenTelemetry Collector 上进行采样以及如何配置 Java agent。默认行为是使用一个复合采样器，该采样器会做出与父跨度相同的采样决定。如果没有父跨度可用，则决定对创建的任何跨度进行采样。

-   **资源**：配置要与已处理跨度关联的 `Resource`。通过编程方式或系统属性配置 `Resource` 的详细信息将在第 4 章中介绍。

假设我们将 `opentelemetry-api` 和 `opentelemetry-sdk` Maven 工件配置为依赖项，我们可以创建一个新的 `TracerProvider`，并使用它来创建一个新的 OpenTelemetry 实例，如下所示：

```
// 默认值，相当于直接调用 build()
SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
.setIdGenerator(IdGenerator.random())
.setSampler(Sampler.parentBased(Sampler.alwaysOn()))
.setSpanLimits(SpanLimits.getDefault())
.setResource(Resource.getDefault())
.build();
OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
.setTracerProvider(tracerProvider)
.setPropagators(ContextPropagators.create(
W3CTraceContextPropagator.getInstance()))
.buildAndRegisterGlobal();
```

虽然此追踪配置会生成跨度，但由于未配置处理器，跨度完成后会立即被丢弃。在下一小节中，我们将解释如何添加能够批次处理和导出跨度的处理器，以及在使用 Java agent 时如何配置此默认处理器。

如果使用 Java agent，则可以通过以下属性控制跨度限制：

-   `otel.span.attribute.value.length.limit`

-   `otel.span.attribute.count.limit`

-   `otel.span.event.count.limit`

-   `otel.span.link.count.limit`

如果未特别配置，这些属性默认值都为 128。还有一种方法可以通过以下属性限制所有信号的属性长度和属性数量，如果未使用特定 `otel.span.attribute` 值，则将使用这些属性：

-   `otel.attribute.value.length.limit`

-   `otel.attribute.count.limit`

除了配置和创建追踪器外，`TracerProvider` 还提供了清理内存中跨度的方法：

-   `shutdown()`：停止由此提供者创建的所有追踪器，以便新创建的跨度作为空操作跨度返回，并在所有已注册的处理器上调用 `shutdown()` 方法，以停止接受新跨度并刷新内存中的所有跨度。

-   `forceFlush()`：在所有已注册的处理器上调用 `forceFlush()` 方法，以立即导出内存中的所有跨度。

#### 跨度处理器和导出器

一个 `TracerProvider` 通常配置一个或多个处理器，这些处理器会在跨度开始或完成时被调用（除非 `isRecording` 属性设置为 false，我们将在详细检查采样时看到这一点）。这些处理器实现了 `SpanProcessor` 接口，并为 `onStart()`、`onEnd()`、`shutdown()` 和 `forceFlush()` 方法提供实现。

跨度处理器的责任是以某种方式处理内存中的跨度，例如进行批次处理或修改属性，并可选择将它们导出到遥测后端。OpenTelemetry SDK 提供了两个内置的跨度处理器：

-   `SimpleSpanProcessor`：跨度一完成就将其传递给配置的 `exporter`。

-   `BatchSpanProcessor`：在调用配置的 `exporter` 之前，将跨度分组为批次。

正如我们在第 4 章演示在特定条件下使用跨度处理器修改跨度错误状态时所看到的，也可以实现自定义处理器，并将其作为扩展添加到 Java agent，或在创建追踪器提供者时进行配置。Java agent 配置了一个带有一些默认属性的 `BatchSpanProcessor` 和一个使用通过 gRPC 的 OTLP 将跨度发送到后端的导出器。如果在构建文件中具有 `opentelemetry-exporter-otlp` Maven 依赖项，我们可以通过编程方式实现相同的效果（假设我们已经创建了一个 `resource`）：

```
SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
.addSpanProcessor(BatchSpanProcessor
.builder(OtlpGrpcSpanExporter.builder().build())
.build())
.setResource(resource)
.build();
```

处理器构建器接受一个导出器作为参数，并且可以配置一组属性来控制批次处理和缓冲，这些属性在所有实现中都可用。使用 Java agent 时，这些属性也可以通过系统属性（或其等效的环境变量）进行配置：

-   `otel.bsp.schedule.delay`：处理器在导出批次之前将等待的最长时间间隔（以毫秒为单位）。如果队列中的跨度数大于最大批次大小，处理器可能会更早地导出批次。

-   `otel.bsp.max.queue.size`：要导出的跨度队列的最大大小。如果队列已满，处理器将开始丢弃跨度。

-   `otel.bsp.max.export.batch.size`：发送给导出器的每批次最大跨度数。如果导出队列中有足够的跨度可以填满一个此大小的批次，则会触发导出。

-   `otel.bsp.export.timeout`：调用导出器后等待结果的最大时间，超时后导出将被取消。

Java 中的 `BatchSpanProcessor` 实现在处理器内部使用 Metrics API 生成一组指标，应用程序所有者可以监控这些指标以优化上述设置。这些指标是 `queueSize`（一种标尺型指标，用于测量给定时间的队列大小）和 `processedSpans` 计数器（用于测量已处理的跨度数量）。后者通过一个名为 `dropped` 的布尔属性进行拆分，该属性指示计数器是否表示丢弃的跨度。如果 `dropped: true` 的 `processedSpans` 计数大于 0，则意味着处理器在当前吞吐量下无法足够快地导出跨度。

> **提示**
>
> OpenTelemetry SDK 默认在 `BatchSpanProcessor` 上使用相对较短的队列，以最小化开销。在高吞吐量系统中，可能需要增加队列大小或调整其他批次处理和导出选项，例如批次大小。

OpenTelemetry Java agent 和大多数其他实现默认使用的导出器是 `OtlpGrpcSpanExporter`。其他导出器作为核心库的一部分进行维护，例如 `opentelemetry-exporter-jaeger` 或 `opentelemetry-exporter-zipkin`，每个都有不同的配置选项。

Java Agent 使用的导出器与 `BatchSpanProcessor` 配合，可通过 `otel.traces.exporter` 属性进行配置（例如 `otel.traces.exporter=jaeger`）。导出器的配置非常广泛，包括控制端点、证书、超时、请求头等选项。相关文档可参见 <https://opentelemetry.io/docs/instrumentation/java/automatic/agent-config>。

尽管应用所有者最终可以自由选择更适合自身需求的导出器，但使用 OTLP 导出器仍具有特定优势。通过 OTLP 与 OpenTelemetry Collector 通信是最广泛使用的方式，因此也是支持得更好的路径。许多可观测性供应商也能原生接受 OTLP，从而使决策更加容易。此外，OTLP 支持背压（backpressure）和重试等机制，这提高了导出的可靠性。Java 中的 OTLP 导出器配置为最多重试五次导出，重试间隔采用从一秒到五秒的指数退避策略。

#### Trace Context 传播

当我们调用 `span.makeCurrent()` 将某 Span 标记为当前上下文中的活动 Span 时，或者在使用 Context API 手动明确处理时，其 `SpanContext` 会像其他上下文值一样被存储。该 `SpanContext` 通过符合 W3C TraceContext 标准的数据结构来表示。它包含以下内容：

-   **Trace ID**：一个 16 字节的 Trace 标识符。

-   **Span ID**：一个 8 字节的 Span 标识符。

-   **Trace flags**：一组描述 Trace 各个方面的标志。目前唯一定义的标志是 `sampled`，用于指示该 Trace 是否应被存储。

-   **Trace state**：包含供应商特定信息的键值对列表。例如，与基于概率采样相关的 `r` 和 `p` 值，如 <https://opentelemetry.io/docs/reference/specification/trace/tracestate-probability-sampling> 所记录，这将在第 10 章中讨论。

与任何上下文值一样，必须使用 Propagators API 才能使 `SpanContext` 在服务之间进行传播（通常作为 HTTP 请求头），以便 Trace 能够延续。正如我们在第 5 章中所见，OpenTelemetry API 为 W3C Baggage 和 W3C TraceContext 提供了 `TextMapPropagator` 实现。针对其他常用格式（如 B3、Jaeger 或 OT）的一组传播器可在扩展包中找到。传播器（包括 Trace 传播器）可以通过 Java Agent 中的 `otel.propagators` 属性进行配置，或者在使用编程方式配置时，使用相应的构建器进行配置。

#### W3C TraceContext

OpenTelemetry 的主要目标之一是互操作性。在过去的解决方案中，如 OpenTracing，Trace 上下文传播一直是大型组织或正在不同厂商与跟踪器实现之间进行迁移的系统的痛点。跟踪器通常只允许一种传播器，并且往往与特定的跟踪框架绑定（例如，使用 `uber-*` 请求头的跟踪器将无法注入或提取使用 `ot-*` 请求头传播的上下文）。这导致了 Trace 断裂或产生孤立 Span。为了解决此问题，除了通过 Propagators API 提供使用多个传播器传播上下文的方法外，OpenTelemetry 项目还向 W3C 提交了一项提案，以标准化用于 Trace 上下文传播的 HTTP 请求头格式。该提案现已成为 W3C 推荐标准，可访问 <http://www.w3.org/TR/trace-context>。这种格式现已被许多厂商和开源工具采纳为默认的 Trace 上下文传播格式。它使得供应商特定的 Agent 能够与经 OpenTelemetry 检测的服务无缝地共同参与 Trace。

W3C 规范详细描述了通过 HTTP 请求头进行 Trace 上下文传播的所有相关方面，包括请求头格式、传播器的处理模型、ID 生成、隐私和安全考量。概而言之，属于 W3C TraceContext 部分的请求头如下：

-   `traceparent`：它描述了 Trace 中最后一个活动的 Span，该 Span 将成为从请求中提取的上下文中的当前 Span，因此也成为在该活动上下文中创建的任何 Span 的父 Span。尽管并非强制要求——因为任何 Span 都可以在此请求头中表示——但父 Span 通常是一个 `CLIENT` Span，子 Span 是一个 `SERVER` Span。此请求头的值遵循 `version-traceId-parentId-traceFlags` 格式，其中 `version` 是 1 个字节，表示一个描述 TraceContext 规范当前版本（目前为 `00`）的 8 位无符号整数；`traceId` 和 `parentId` 是非零的 16 字节和 8 字节唯一标识符；`traceFlags` 是一个 8 位字段，目前仅使用最右侧的位来表示 `sampled` 标志。所有值均为小写的十六进制编码。

-   `tracestate`：一个表示与被传播的 Trace 相关的供应商特定信息的请求头，编码为键值对列表，其格式类似于上一章详述的 W3C Baggage 表示形式。供应商不应删除或更新非自身生成的任何键，并且应始终将新增或更新后的键置于请求头值的最左侧。

以下是传播 Trace 上下文的有效请求头示例：

```
traceparent: 00-8909f23beb409e44011074c591d7350e-d5d7d3b3a7d196ac-01
tracestate: vendor1=foo,vendor2=bar
```

图 6-5 说明了这样的 Trace 上下文如何贯穿一个服务。在此例中，服务 A 做出了保留此 Trace 的采样决策，并将此值以及一个新的父 Span ID 传播给服务 B。同时，服务 A 使用了 `vendor2`，该供应商更新了其在 Trace 状态中的值，并根据 W3C TraceContext 规范将其键移到了列表的开头。

![](img/536843_1_En_6_Fig5_HTML.png)

分别展示了 HTTP 请求服务 A 和服务 B 通过一个传播 Trace 上下文的请求头进行交互的流程图。

图 6-5 通过一个服务传播的 W3C TraceContext

### 总结

追踪为分布式系统产生的上下文化遥测数据提供了结构。它使工程师能够收集源自构成同一原始事务的不同服务上执行的操作之间的关系信息。这是一个冗长的话题，当然还有更多细节需要涵盖，包括 Trace 采样，这将在第 10 章中进行更详细的回顾。本章涵盖了一些最重要的概念，以理解追踪的目的、如何手动检测服务以表示自定义工作流，以及如何配置 OpenTelemetry SDK 来处理和传播 Trace 上下文。

尽管功能强大，但仅靠追踪并不能解决所有遥测问题。不同的信号有不同的约束和要求，每种信号都最适合特定的用例。在下一章中，我们将探讨 Metrics API 和 SDK，并且我们将看到 OpenTelemetry 如何使服务所有者能够为正确目的使用正确的信号。通过使用相同的底层上下文机制，我们还将看到遥测数据如何在信号之间以及服务之间建立关联。