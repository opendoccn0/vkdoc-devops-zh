# 5. 上下文、装载器和传播器

让我们的服务能够开箱即用地产生标准遥测数据，大大有助于实现可观测性工具集提取有价值的洞察，从而监控和调试生产环境中的系统。然而，几乎不存在一个完全隔离、无需外部依赖即可完成指定操作的现代软件系统。仅仅拥有更多数据并不等同于可观测性。要有效实现可观测性，我们需要用上下文将事务（跨服务和信号）中产生的所有遥测数据关联起来。本章将介绍 OpenTelemetry 如何标准化遥测上下文，以及它如何实现跨服务传播。

## 遥测上下文和上下文 API

可观测性旨在提供必要的数据，以理解变更如何影响系统，并在事情未按计划发展时，轻松找到性能回退的根因。在这些情况下，我们主要关注的是变更发生时系统内部正在发生的事情。例如，在一个服务副本内，我们可能想查看导致响应时间指标增加的单个操作，同时，我们也想知道跨服务的这些细节，这些服务共同导致了某些用户事务行为异常。

在大多数现实世界的分布式系统中，单个操作通常由不同的线程、协程或其他类型的执行单元处理，以同时或异步处理多个客户端请求。作为横切关注点，遥测客户端需要一种方式来存储事务作用域内的信息，这些信息可以在负责处理给定事务的不同操作之间传播。为此，*上下文 API* 提供了一种标准方法来管理一组与给定时刻、给定应用程序正在处理的操作相关的键值对。

遥测上下文的概念已经存在很久了。Java 用户可能熟悉映射诊断上下文（MDC），这是一种存储线程作用域属性，并能在 Logback 或 Log4j 等日志框架中使用的方式。开发者无需手动传递用户会话 ID 等属性到处理请求的所调用方法中，而是可以一次性在 MDC 中设置该属性，并依赖日志处理程序在每条日志记录中自动填充此字段。OpenTelemetry 的上下文 API 在 Java 中的工作方式类似，使用`ThreadLocal`来存储键值对。其他语言的实现使用类似机制，允许开发者传播上下文，而无需在函数调用之间手动传递上下文对象。这些包括 Python 的上下文变量或 JavaScript 的异步钩子。这些机制的使用使得这些语言中的遥测上下文处理是*隐式*的。而其他不支持以标准方式存储执行作用域值的语言，则需要开发者以*显式*方式手动传播上下文，例如，作为函数参数。

> **注意**
>
> 对于隐式处理上下文（如 Java）的语言用户，通常无需直接与上下文 API 交互，而是应尽可能使用相关的遥测信号 API。

上下文 API 定义了一组函数和默认实现，用于创建键，以及为给定的上下文键获取或设置值。单个上下文实例是不可变的，因此任何修改都会返回一个新的实例，其中包含更新后的键值对，以及创建它的父上下文中的所有其他键。此外，在隐式处理上下文的环境中，该 API 提供了一组全局函数，用于获取与当前执行关联的上下文，以及将上下文附加到当前执行作用域或从中分离。此 API 使得所有遥测信号能够在一个代码库内共享一个通用的底层系统来实现上下文传播，并将其与底层实现细节抽象开来。

在 Java 中，可通过`opentelemetry-context` Maven 构件（已被包含为`opentelemetry-api`的依赖）中的`Context`和`ContextKey`类来访问此功能。由于这是一个隐式处理上下文的环境，要更新一个键，我们通常必须首先获取当前上下文（如果之前没有设置过，这将是一个默认根上下文），然后使用更新后的键创建一个新上下文，该上下文必须与当前执行关联：

```java
// 创建一个上下文键
static final ContextKey MY_KEY =
ContextKey.named("someKey");
...
// 使用新键创建新上下文
Context myContext = Context.current().with(MY_KEY, "someValue");
Scope myScope = myContext.makeCurrent();
...
// 在另一方法中获取值（同一线程）
String myValue = Context.current().get(MY_KEY);
...
// 在返回前关闭作用域
myScope.close();
```

每次调用 `makeCurrent()` 都会返回一个 `Scope`，它代表一个附加在特定代码块中的上下文。在当前执行上下文结束前，必须始终将其关闭；否则，可能会发生内存泄漏，且任何依赖于上下文的遥测可能因使用错误的上下文信息而失效。为了确保作用域被关闭，`Scope` 类实现了 `AutoCloseable` 接口，因此可以在 try-with-resource 块中使用：

```java
try (Scope ignored = myContext.makeCurrent()) {
// 此处调用的方法可以使用相同的上下文
}
```

虽然可以通过这种方式管理上下文，但这并不简单。在异步代码中，特别是当多个执行器和线程池共同处理单个客户端请求时，确保所有作用域都被正确关闭变得尤为困难。为应对这一挑战，Context API 提供了一组包装器，使异步任务的处理更加便捷。例如，如果我们希望传播当前上下文，使 `Runnable` 内的代码继承相同的执行作用域变量，可以使用以下代码进行包装：

```java
Context.current().wrap(new Runnable() {
public void run() {
// 此线程中的代码继承父线程上下文
}
}).run();
```

类似的 `wrap()` 方法也适用于 `Callable`、`Consumer`、`Function`、`Supplier` 及其他并发类。

如图 5-1 所示，使用 `wrap()` 等方法，或在上下文实例上手动调用 `makeCurrent()`，可以将给定上下文附加到执行单元。在此情况下，如果任务 1 在 `scopeB` 激活时调用 `Context.current()`，它将找到包含 `foo: bar` 的上下文。当同一线程中任务 2 附加了另一个上下文后，`scopeD` 内的相同调用将返回包含 `foo: quz` 的上下文。

![](img/536843_1_En_5_Fig1_HTML.png)

线程与执行器的遥测上下文流程图。包含三个块：线程 1、执行器线程和线程 2。执行器线程包含任务 1 和任务 2 的子块。

**图 5-1** 上下文从多个线程传播到单个执行器线程

在使用 Java 的 `Executor` 框架时，我们在创建 `Executor` 或 `ExecutorService` 时通常无法访问任务应继承的上下文，而当时的当前上下文通常也不是最合适的。例如，一种常见模式是在应用程序启动时初始化执行器服务，并在异步 HTTP 客户端中使用该服务。每个单独的调用将被服务拾取并在不同线程中异步执行。当处理传入请求时，我们通常希望将相同的遥测上下文从传入请求传播到外发的异步 HTTP 调用。与其包装执行器拾取的每个 runnable（这不一定总是可行），不如按如下方式对 `ExecutorService` 进行仪表化：

```java
ExecutorService myExecutor =
Context.taskWrapping(Executors.newFixedThreadPool(10));
```

任何对 `myExecutor.submit()`（或 `myExecutor.execute()`）的调用将自动继承调用时的当前上下文。

最后，如果使用 Java agent 仪表化，`executors` 库会自动对某些常用执行器进行仪表化，例如 `ForkJoinPool` 或 Akka 的 `MessageDispatcher` 等。此行为可通过以下两个配置选项进行控制：

* `otel.instrumentation.executors.include`：要仪表化的 `Executor` 子类以逗号分隔的列表。

* `otel.instrumentation.executors.include-all`：是否对所有实现 `Executor` 接口的类进行仪表化。默认为 false。

> **注意**
>
> 正如我们将在第 6 章中看到的，将追踪上下文传播到异步任务并非总是适合描述操作间的因果关系，因此只有在应用程序所有者理解后果的特定情况下，才应使用自动仪表化执行器。

本节介绍的概念可能略微抽象，如果没有需要在执行单元和服务之间传播上下文的具体现实示例，可能难以掌握。当我们深入研究下一节中的 Baggage API 以及第 6 章中的 Tracing API 时，这些概念将变得更加清晰。

## Baggage API

正如前一节所述，虽然可以直接与 Context API 交互来设置或获取执行范围内的属性，但对于仪器化工具编写者和开发者来说，不推荐这样做，尤其是在上下文被隐式处理的情况下。相反，OpenTelemetry 通过各自的信号 API 提供对这些属性的访问。例如，Tracing API 会使用 Context API 存储与当前追踪相关的信息，但开发者应当使用 Tracing API 来与之交互。

为了支持与当前遥测上下文相关的用户自定义属性的需求，OpenTelemetry 提供了 *Baggage API*。例如，这有助于传播那些可能在用户事务的依赖链更上游才可获得的信息（如发起请求的 Web 会话 ID），当该信息向下传递到堆栈中的其他服务时。Baggage 允许传播此信息并在相关的其他信号中使用它。

**注意** Baggage 独立于其他遥测信号。这意味着这些值不会自动作为属性添加到 Span 或指标中。必须使用相关的信号 API 检索它们并将其添加到其中。

与 `Context API` 类似，根据 OpenTelemetry 规范，即使没有安装 SDK，`Baggage API` 也具备完整功能。`Baggage API` 将 *Baggage* 数据结构定义为一组字符串类型的名称-值对。它还实现了以下一系列用于与给定 baggage 实例交互的函数：

- 设置一个由名称/键标识的字符串值，并可选择性地设置与该值关联的元数据（也是字符串类型）。

- 根据名称/键获取一个值及其元数据。

- 获取所有值（以及任何元数据）及其名称/键。

- 根据名称/键移除一个值（以及任何元数据）。

此外，`Baggage API` 还提供了与遥测上下文交互的功能，用于：

- 从给定的上下文中提取 baggage 实例。

- 将 baggage 实例附加到给定的上下文。

- 如果上下文被隐式处理，则从当前上下文提取或附加 Baggage 实例。

- 清除现有上下文中的 baggage，根据实现方式，这可以通过将一个空的 baggage 附加到上下文来完成。这对于确保敏感信息不会传播到不受信任的边界非常有用。

在 Java 中，`Baggage API` 遵循与 `Context API` 非常相似的模式。`Baggage` 接口的实现是不可变的，设置值时返回一个新对象。要将 baggage 附加到当前上下文，提供了一个 `makeCurrent()` 函数，该函数调用底层的 `Context API` 来创建一个带有给定 baggage 的新上下文并返回一个 `Scope`。与上下文的情况一样，必须关闭此 scope 以避免内存泄漏和有缺陷的仪器化。在下面的示例中，我们按照以下方式从当前的 `Baggage` 中设置和检索值：

```java
// 创建一个新的 baggage 并更新当前的 baggage
Baggage myBaggage = Baggage.current()
.toBuilder()
.put("session.id", webSessionId)
.put("myKey", "myValue",
BaggageEntryMetadata.create("some metadata"))
.build();
// 使新的 baggage 成为当前此作用域的 baggage
try (Scope ignored = myBaggage.makeCurrent()) {
...
// 在此作用域的其他方法中检索值
String mySessionId = Baggage.current()
.getEntryValue("session.id");
BaggageEntry myValueEntry = Baggage.current()
.asMap().get("myKey");
String myValue = myValueEntry.getValue();
String myMetadata = myValueEntry.getMetadata().getValue();
}
// 清除 baggage
try (Scope ignored = Baggage.empty().makeCurrent()) {
// 在此作用域内，baggage 将是空的
}
```

此示例还演示了如何使用 `asMap()` 方法检索所有值，如何从 `BaggageEntry` 检索元数据，或者如何清除作用域内的 baggage 以避免传播任何值。

**警告** 由于 baggage 通常会作为 HTTP 头传播到出站网络请求，因此切记不要将敏感信息用于 baggage，尤其是在调用第三方端点时。

### 使用 W3C Baggage 规范进行传播

正如下一节关于 `Propagators API` 的详细解释，OpenTelemetry 标准化了不同信号如何在服务间传播上下文。`Baggage API` 提供了一种使用所谓的 `TextMapPropagator` 来传播 baggage 的方法，这是一种使用字符串键值对从载体注入或提取上下文的传播器类型。例如，像 HTTP 客户端/服务器这样的仪器化模块可以使用 `Baggage API` 向 HTTP 请求注入或从 HTTP 请求提取 baggage 值。

Baggage 的概念以前存在于像 OpenTracing 这样的追踪库中，后来在 OpenTelemetry 中与 `Tracing API` 解耦。由于 OpenTracing 没有为其 API 提供默认实现，因此出现了多种不同的 baggage 键值传播格式，这些格式可用作 HTTP 头，例如：

- Jaeger 客户端使用 `uberctx-{key}: {value}`。

- Lightstep 客户端使用 `ot-baggage-{key}: {value}`。

- Zipkin 客户端（通常使用 B3 传播）不强制规定特定格式，但大多数使用 `baggage-{key}: {value}`。更多详情请参见 [*https://github.com/openzipkin/b3-propagation/issues/22*](https://github.com/openzipkin/b3-propagation/issues/22)。

作为默认实现，OpenTelemetry 提出了一种表示 baggage 的新标准，该标准已被采纳为 W3C 工作草案，可在 [*www.w3.org/TR/baggage*](http://www.w3.org/TR/baggage) 查阅。W3C Baggage 没有将每个键值对编码为单独的头，而是使用一个单一的 `baggage` 头（尽管允许多个 `baggage` 头并可将其合并）。每个头包含一个逗号分隔的 baggage 项列表，每个项由一个由“等号”分隔的键值对组成。此外，元数据可以作为分号分隔的属性列表附加到每个项。格式规范详细介绍了所有必要的细节，例如前导或尾随空格、头格式、限制、百分比编码等，但为了我们的目的，我们可以用以下示例来说明这一点：

```
baggage: key1=value1;property1;property2, key2 = value2, key3=value3; propertyKey=propertyValue
```

这个 baggage 头将导致提取以下条目：

- 条目键为 `key1`，值为 `value1`，以及两个以 `property1` 和 `property2` 为键的元数据属性

- 条目键为 `key2`，值为 `value2`，无元数据

- 条目键为 `key3`，值为 `value3`，以及一个以 `propertyKey` 为键、`propertyValue` 为值的元数据属性

### 跨服务上下文与传播器 API

如之前章节所述，在服务内执行单元间传播遥测上下文本身对许多用例都很有用，既包括遥测信号特有功能，也包括携带同一执行范围内的用户自定义属性。然而，在同一事务的多个服务间传播上下文，才是将可观测性提升至新高度的关键。在分布式系统中，这必须成为可观测系统核心定义的一部分。试想一个处理单个用户请求的分布式系统，它有时就像一个黑盒。输入（即请求）进入系统；接收请求的服务调用其他内部服务，这些服务又可能调用更多服务；最终通常会给用户返回响应，或产生分布式系统的其他输出类型。我们几乎无法得知该事务在分布式系统中的具体路径，而这对于理解系统运行状态恰恰非常关键。这显然算不上真正的可观测性。

**上下文传播**为遥测客户端和可观测性工具提供了必要信息，能将源自同一原始事务的多个遥测事件关联起来。它允许对分布式系统的事务行为进行高粒度洞察。

多年来，各组织尝试了不同解决方案来解决这个问题。有些使用厂商特定的 APM 代理，依赖内部厂商表示法和专有上下文传播格式，这在诸多方面限制了组织（如本书前几章所述）。另一些采用更开源的方法，自行构建上下文传播——通常以事务 ID 或关联 ID 的形式，通过自定义 HTTP 服务端/客户端插件和标头格式在服务间传播，手动从请求中提取并注入到 MDC 等框架中，用于应用程序日志记录。这通常不仅带来维护开销，而且当依赖链中的某个服务运行在插件不支持的系统上时，还会导致上下文传播出错。此外，现有的可观测性工具也难以便捷地呈现这些信息以加速调试。根据个人经验，在多个服务的应用日志中搜索单个事务 ID 绝非易事！

随着 OpenTracing 和 OpenCensus 的普及，一些跨服务上下文传播的标准开始涌现。然而，这些标准存在一些根本性挑战：

- OpenTracing 未提供默认实现，导致多种传播格式涌现，使用如 `b3`、`X-B3-*`、`ot-*`、`uber-*` 等标头。

- 上下文通常与链路追踪耦合，因此如果没有链路上下文传播，就根本不存在上下文传播。

- API 仅允许为应用程序配置一个传播器。这使得在多团队拥有的大型分布式系统中传播上下文变得困难，尤其在实现迁移期间，因为当客户端和服务端配置了不同传播器时，上下文传播就会中断。

为应对这些挑战，我们看到 OpenTelemetry 在 Context API 中将上下文与链路上下文解耦。它还定义了一个`传播器 API`，该 API 公开了一组公共传播器接口，可作为横切关注点使用，用于向载体（即用于写入和读取值的媒介或数据结构）注入和提取上下文。任何信号（如链路追踪或行李值）均可独立使用此 API。目前 OpenTelemetry 规范中唯一定义的传播器是`TextMapPropagator`，它使用字符串映射作为载体，不过未来将提供二进制传播器。

传播器支持以下操作：

- **注入**：传播器从给定上下文中获取相关值，并将其写入给定载体。例如，为出站请求创建一个 HTTP 标头映射。在此场景下，载体应为可变类型。

- **提取**：传播器从给定载体（例如入站请求的 HTTP 标头映射）中读取相关值，并用这些值更新给定上下文，最终返回一个新的不可变上下文。

此外，根据语言不同，传播器可能需要设置器和获取器实例，用于处理给定载体中的值。这有助于传播器支持更通用的用例，而无需将数据操作耦合到任何特定的字符串映射实现上。

OpenTelemetry 项目定义了一组默认传播器，这些传播器作为 API 或扩展包的一部分进行维护和分发：

- **W3C Baggage**：如上一节所述，这是传播行李值的 W3C 工作草案。通常作为 API 的一部分提供。

- **W3C TraceContext**：用于传播链路上下文的 W3C 推荐标准，通常随 API 实现一起提供。我们将在第[6]章（[#536843_1_En_6_Chapter.xhtml]）中详细介绍。

- **B3**：由 Zipkin 提出的链路上下文传播标准，也广泛用于其他分布式链路追踪实现中，通常作为扩展包包含。

- **Jaeger**：主要被 Jaeger 客户端用于传播链路上下文，通常作为扩展包包含。

可选地，OpenTelemetry 核心扩展可能包含`OT Trace`传播器，它被 Lightstep 追踪器之类的 OpenTracing 基础追踪器使用。外部维护的包也可以提供额外的传播器，例如 AWS X-Ray 上下文传播器。

为了同时支持多个链路上下文传播器，或多个信号传播上下文（例如，链路追踪和行李值），任何符合 OpenTelemetry 规范的语言都必须支持`复合传播器`。这些传播器可由有序的传播器列表（或注入器/提取器）创建，创建时将按指定顺序调用。经传播器处理后的结果上下文或载体可能包含前一个传播器读取或写入值的合并结果。例如，如果我们按顺序使用 Jaeger 和 W3C Baggage 传播器，且对于某个给定入站请求，两个标头中都存在相同的行李条目，则从 W3C Baggage 提取的值将优先，因为它是最后被调用的。

**提示**

当为同一信号使用复合传播器时，请确保首选传播器位于列表最后，特别是当其他传播器可能导致信息丢失时（例如，对不同长度的链路 ID 进行填充）。这将确保上下文能够被正确提取并适当地传播到其他服务。

通常情况下，传播器由客户端/服务器或消费者/生产者类型的仪器化包（例如 Jetty）使用，这些包从一组全局配置的传播器中获取，而应用程序所有者很少直接使用它们。如前所述，载体通常是来自网络相关框架的对象，例如`HttpURLConnection`，它可以使用`setRequestProperty()`等方法将标头注入到传出请求中。图 5-2 基于图 5-1 进行了详细阐述，展示了上下文不仅如何在服务内的执行单元之间传播，还如何从传入请求中提取并注入到同一事务的传出请求部分。从传入请求中提取的上下文被传播到另一个线程，在该线程中，客户端仪器化可以利用它来向传出请求注入标头。通常，客户端仪器化库在处理请求时会从当前上下文创建自己的作用域。为清晰起见，此过程在图中已被省略。

![](img/536843_1_En_5_Fig2_HTML.png)

HTTP 服务线程和 HTTP 客户端线程的遥测上下文流程图。

图 5-2

W3C Baggage 在服务中被多个线程处理的请求中进行提取和注入

虽然应用程序所有者不常使用，而是由自动仪器化作者使用，但为了演示 Propagators API 的工作原理，我们可以使用以下代码片段将当前上下文注入到 `HashMap` 中（为简单起见，已移除空值验证）：

```
TextMapSetter<HashMap> setter = HashMap::put;
HashMap myMap = new HashMap();
openTelemetry.getPropagators()
.getTextMapPropagator()
.inject(Context.current(), myMap, setter);
```

在此例中，setter 实现只需在映射上调用 `put()` 方法，并以参数形式传入键和值。相反地，要从 `HashMap` 中提取上下文，我们可以使用：

```
TextMapGetter<HashMap> getter =
new TextMapGetter<HashMap>(){
@Override
public String get(
HashMap carrier, String key) {
return carrier.get(key);
}
@Override
public Iterable<String> keys(
HashMap carrier) {
return carrier.keySet();
}
};
Context extractedContext = openTelemetry.getPropagators()
.getTextMapPropagator()
.extract(Context.current(), myMap, getter);
```

在此例中，除了提供一种根据给定键从映射中获取值的方法外，getter 还必须提供一种将键作为 `Iterable` 返回的方法。

#### 配置传播器

在第 4 章中，我们提到 Java 代理会为上下文传播配置一组默认值，使用 W3C TraceContext 和 W3C Baggage 作为默认传播器。使用 Java 代理时，配置传播器最简单的方法是使用 `otel.propagators` 属性（或 `OTEL_PROPAGATORS` 环境变量），它接受一个以逗号分隔的传播器名称列表。支持的值如下：

*   `tracecontext`：W3C TraceContext，默认启用

*   `baggage`：W3C Baggage，默认启用

*   `b3`：B3 单标头，2018 年标准化的单一 `b3` 标头表示形式

*   `b3multi`：原始的 B3 上下文传播，使用 `X-B3-*` 标头

*   `jaeger`：Jaeger 上下文和 baggage 传播

*   `xray`：AWS X-Ray 的上下文传播

*   `ottrace`：OpenTracing 基础跟踪器的上下文和 baggage 传播

此外，也可以在应用程序启动时创建和注册全局 OpenTelemetry 实例时，通过编程方式配置传播器。为了详细说明我们在第 4 章中的示例（我们仅为简单起见配置了一个 W3C TraceContext 传播器），以下代码片段将确保 baggage 也通过 W3C Baggage 进行传播，并且任何使用 Jaeger 标头的依赖项也能使其上下文得到传播：

```
OpenTelemetrySdk openTelemetry = OpenTelemetrySdk.builder()
.setTracerProvider(tracerProvider)
.setMeterProvider(meterProvider)
.setPropagators(ContextPropagators.create(
TextMapPropagator.composite(
JaegerPropagator.getInstance(),
W3CTraceContextPropagator.getInstance(),
W3CBaggagePropagator.getInstance())))
.buildAndRegisterGlobal();
```

Java 中的核心跟踪上下文传播器集作为 `opentelemetry-extension-trace-propagators` Maven 工件的一部分发布，但不包括属于 API 部分的 W3C TraceContext 和 W3C Baggage 传播器。

### 总结

在本章中，我们详细阐述了分布式系统中上下文传播的动机和必要性，以及受现已弃用的项目（如 OpenTracing 和 OpenCensus）影响的 OpenTelemetry 设计，是如何催生出更灵活、更模块化、耦合度更低的上下文和传播器 API 的。本章还包含了服务所有者在其应用程序中配置传播器所需的信息。

本章涵盖的`Baggage`是一种遥测信号，它依赖上下文以实现在执行单元和服务间传播用户定义值的目的。在下一章中，我们将探讨追踪，这是另一种需要传播上下文才能有效描述运行中系统行为的信号。