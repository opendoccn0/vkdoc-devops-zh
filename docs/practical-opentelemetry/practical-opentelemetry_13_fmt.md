# 4. 自动 Instrumentation

OpenTelemetry 的 API 设计将遥测 instrumentation 的主动权交给了最合适为库编写 instrumentation 的人：即该库的作者或维护者。虽然这是一个很好的模式，但并非总能应用，而且它要求应用程序所有者将包依赖项升级到其已 instrumented 的版本。为了忠实于其提供开箱即用的普适遥测的使命，OpenTelemetry 项目提供了一组包，这些包自动为流行的库和框架添加 instrumentation。在本章中，我们将探讨自动 instrumentation 的工作原理以及如何在示例 Java 应用程序中对其进行配置。

## Resource SDK

在我们学习不同形式的自动 instrumentation 之前，必须先介绍 OpenTelemetry 中的一个关键概念，它将来自给定服务的所有遥测数据绑定在一起：*资源（Resource）*。它是 OpenTelemetry SDK 中的一等概念，表示为一组标识遥测数据生产者的键值对属性，并附加到所有导出的遥测数据上。例如，部署在 Kubernetes 集群中的某个服务副本可以通过诸如 `k8s.container.name`、`k8s.pod.name`、`k8s.cluster.name` 等属性以及第 3 章中列出的其他遵循资源语义约定的属性来标识。这种将资源定义与 instrumentation 解耦的方式意味着，所有产生的遥测数据都可以自动关联到给定的服务副本，而无需更改 instrumentation 本身。如何标识遥测数据生产者的决定权最终掌握在应用程序所有者手中，而不是 instrumentation 的作者手中。

尽管 Resource SDK 本身并非 instrumentation 包，但它被包含在本章中主要有两个原因：

-   为了配置 OpenTelemetry SDK，即使我们只使用 instrumentation 包，也需要定义一个资源。

-   OpenTelemetry 的实现通常包含作为 SDK 扩展或 instrumentation 库的资源检测器。这些检测器可以自动检测与应用程序运行环境相关的通用属性（例如，操作系统、主机或进程）。

`Resource` 实例是不可变的。为了修改其属性，必须将它们与其他 `Resource` 实例合并，从而生成一个新实例，其中更新资源的值优先。例如，在 Java 中，要更新默认 `Resource` 的属性，我们可以使用：

```java
Resource resource = Resource.getDefault()
.merge(Resource.create(
Attributes.of(
ResourceAttributes.SERVICE_NAME, "change-service",
ResourceAttributes.SERVICE_NAMESPACE, "lemonade-stand")));
```

此示例中调用的 `Resource.getDefault()` 方法返回一个 `Resource`，其中包含一些与遥测 SDK 相关的默认属性以及必填属性，如 `service.name`。Java SDK 使用 `uknown_service:java` 作为默认值，因为它无法在缺少插件或用户输入的情况下发现服务名称。然后，在调用 `merge()` 时，我们指定的服务名称和命名空间会覆盖默认值，最终得到一个包含以下属性的资源：

```
service.name: change-service
service.namemspace: lemonade-stand
telemetry.sdk.name: opentelemetry
telemetry.sdk.language: java
telemetry.sdk.version: 1.21.0
```

此资源还可以与从资源提供者处获得的资源进行合并，这些资源提供者包含在 `io.opentelemetry.instrumentation` 组下的 `opentelemetry-resources` Maven 工件中。例如，要自动将操作系统、主机和进程属性添加到资源中，我们可以这样做：

```java
resource = resource
.merge(OsResource.get())
.merge(HostResource.get())
.merge(ProcessResource.get());
```

这会生成一个包含诸如 `os.type`、`host.name` 或 `process.command_line` 等众多属性的资源。之前使用的资源提供者不会导致任何属性键冲突。如果发生冲突，则最后合并的资源的属性将优先。

正如我们将在后续章节中看到的，资源是初始化追踪和度量提供者所必需的。如果没有特别配置，它们将使用默认资源。最终，取决于遥测导出器的配置，资源属性将按每个事件或每次导出的方式附加，以修饰所产生的遥测数据。

当使用负责自动对应用程序进行 instrumented 的 instrumentation agent 或等效解决方案时，无需手动创建资源。相反，它们提供了不同的方式通过环境变量、系统属性等来配置资源属性。具体细节是特定于实现的，但通常，两个环境变量控制着资源的定义：

-   `OTEL_SERVICE_NAME`：表示 `service.name` 的值

-   `OTEL_RESOURCE_ATTRIBUTES`：一组键值对，以 W3C Baggage 格式（即 `key1=value1,key2=value2`）定义资源属性

## 检测库（Instrumentation Libraries）

OpenTelemetry 项目提供了一组库，用于在众多通用库和框架中自动检测遥测数据。这些库被称为*检测库*。根据编程语言的不同，其实现机制也各不相同，例如 Java 中的字节码注入、JavaScript 中的方法包装、Python 中的猴子补丁（monkey patching）等。

官方文档 [*https://opentelemetry.io/docs/instrumentation*](https://opentelemetry.io/docs/instrumentation) 为每种 OpenTelemetry 支持的语言提供了大量优质资源，包含帮助应用所有者检测其服务的快速入门指南，以及如何使用和配置自动检测库。

不同语言实现通常支持两种不同的模型来初始化和配置检测库：

-   **零接触模型**：被检测的应用代码保持不变，OpenTelemetry SDK 和检测库由一个独立组件初始化，并与被检测代码分开配置。这种模型对服务所有者来说最容易实现，但并非每种语言都支持，通常需要能够修改启动应用的命令，例如，附加 Java 代理（Java agent）、使用 Python 的 `opentelemetry-instrument` 命令，或者像 .NET 的 CLR 探查器（CLR profiler）那样拥有配置运行时环境的权限。在某些情况下，此模型可能会限制检测库的配置或自定义选项。

-   **实现模型**：OpenTelemetry SDK 和检测库由应用所有者作为被检测应用代码的一部分进行配置和初始化，通常发生在应用启动时。这可能会为配置检测提供更大的灵活性，但需要额外的安装和维护工作。在某些语言中，例如 Java，这种模型可能会有额外的缺点，因为在代理模型中动态注入字节码的检测库覆盖了更广泛的被检测库和框架。

选择哪种模型取决于具体情况，最终由应用所有者决定。但通常情况下，如果语言实现提供了零接触模型，那么当 SDK 更新发布时，它可以减少维护工作量，并使版本升级更容易。

尽管 OpenTelemetry 语言提供了各种不同的示例和文档来演示如何使用上述任何模型来检测应用，但有时通过一个与 OpenTelemetry 无关的知名项目来观察自动遥测检测的好处会更加清晰。在我们的案例中，我们将使用 `dropwizard-example`，这是一个 Dropwizard 演示应用程序，可在 [*https://github.com/dropwizard/dropwizard*](https://github.com/dropwizard/dropwizard) 找到。在 `v2.1.1` 版本（即我们示例中使用的版本）中，此应用尚未使用 OpenTelemetry 进行检测，也不以任何方式依赖于 OpenTelemetry。

在安装了 Git 和 Java 的情况下，根据文档运行该应用程序相当简单（为简化起见，构建时跳过测试）：

# 克隆版本为 v2.1.1 的仓库
```
git clone git@github.com:dropwizard/dropwizard.git \
--branch v2.1.1 --single-branch
cd dropwizard
# 打包应用程序
./mvnw -Dmaven.test.skip=true package
# 准备 H2 数据库
cd dropwizard-example
java -jar target/dropwizard-example-2.1.1.jar \
db migrate example.yml
# 运行应用程序
java -jar target/dropwizard-example-2.1.1.jar server example.yml
```

应用启动后，可能会出现一些警告，因为 Dropwizard 无法将指标报告给 Graphite。这是意料之中的，因为这是内部的 Dropwizard Metrics 报告器期望有一个 Graphite 端点。如果一切正常，访问 `http://localhost:8080/hello-world` 端点将会返回一条友好的欢迎消息。

验证示例开箱即用产生的遥测数据最简单的方法是，使用 Jaeger（一个流行的分布式追踪系统）、Prometheus（一个流行的指标后端）和 OpenTelemetry Collector 搭建一个 Docker Compose 堆栈。以下 `docker-compose.yml` 定义可用于此目的：

```yaml
version: "3"
services:
jaeger:
image: jaegertracing/all-in-one:1.37.0
ports:
- "16686:16686"
- "14250"
prometheus:
image: prom/prometheus:v2.38.0
command:
- --web.enable-remote-write-receiver
volumes:
- /dev/null:/prometheus/prometheus.yml
ports:
- "9090:9090"
otel-collector:
image: otel/opentelemetry-collector-contrib:0.68.0
command:
- --config=/etc/otel-collector.yml
volumes:
- ./otel-collector.yml:/etc/otel-collector.yml
ports:
- "4317:4317"
depends_on:
- jaeger
- prometheus
```

`otel-collector` 容器要求在活动目录下的 `otel-collector.yml` 文件中存在以下配置：

```yaml
receivers:
otlp:
protocols:
grpc:
processors:
batch:
exporters:
jaeger:
endpoint: jaeger:14250
tls:
insecure: true
prometheusremotewrite:
endpoint: http://prometheus:9090/api/v1/write
logging:
verbosity: detailed
service:
pipelines:
traces:
receivers: [otlp]
processors: [batch]
exporters: [jaeger]
metrics:
receivers: [otlp]
processors: [batch]
exporters: [prometheusremotewrite]
logs:
receivers: [otlp]
processors: [batch]
exporters: [logging]
```

`logs` 管道目前不会被使用，因为本章后面使用的 Java 代理默认不导出日志。我们将在第 8 章解释如何启用 OTLP 日志导出器，并在第 9 和 10 章详细介绍 OpenTelemetry Collector 和最佳实践。目前，如图 4-1 所示，只需知道这个简单的配置负责为指标和追踪定义独立的管道，这些管道可以接收 OTLP 格式的数据，并分别将其导出到 Jaeger 和 Prometheus。

![img/536843_1_En_4_Fig1_HTML.png](img/536843_1_En_4_Fig1_HTML.png)

一个简单的遥测配置图，为从 `otel-java-agent` 接收 OTLP 格式数据的指标和追踪定义了独立的管道。管道分别将它们导出到 Jaeger 和 Prometheus。

图 4-1

`dropwizard-example` 的简单遥测管道

在安装了 Docker 的情况下，以下命令将创建我们的堆栈：

```bash
docker compose up
```

现在，我们有了一个可用于指标和追踪的遥测后端。

## 注意

本示例中使用的 Docker Compose 堆栈和 OpenTelemetry 配置是为简单和清晰而选择的。不应在生产环境中使用。

### Java 探针

现在我们已经有了一个简单的遥测后端来查看遥测数据，是时候对我们的 `dropwizard-example` 进行自动埋点了。为此，我们可以下载 OpenTelemetry Java 探针并按如下方式重启应用：

```bash
# 下载 OpenTelemetry Java 探针
curl -o ./opentelemetry-javaagent.jar \
-L https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v1.21.0/opentelemetry-javaagent.jar
# 启动应用
java -javaagent:opentelemetry-javaagent.jar \
-Dotel.service.name=dropwizard-example \
-jar target/dropwizard-example-2.1.1.jar \
server example.yml
```

请注意，我们为应用添加埋点唯一需要做的就是添加 Java 探针，并通过 `otel.service.name` 系统属性启动它（当然我们也可以使用 `OTEL_SERVICE_NAME` 环境变量来替代）。应用启动后，我们可以发布一些数据存储到数据库中：

```bash
curl -H "Content-Type: application/json" -X POST \
-d '{"fullName":"Other Person","jobTitle":"Other Title"}' \
http://localhost:8080/people
```

现在，我们可以打开 `http://localhost:8080/people` 来验证数据是否已成功保存。这个从数据库中存储和检索条目的场景已经被自动埋点，我们现在可以看到生成的遥测数据。

访问 `http://localhost:16686` 将打开 Jaeger 用户界面。通过选择 `dropwizard-example` 服务，我们可以看到所有已自动埋点的操作。对于一个如此简单的应用来说，操作数量确实不少！如图 4-2 所示，如果我们选择 `/people` 操作并导航到其中一个追踪，我们可以看到属于该单一事务的不同操作，甚至深入到数据库调用。

![img/536843_1_En_4_Fig2_HTML.jpg](img/536843_1_En_4_Fig2_HTML.jpg)

屏幕显示 Jaeger 用户界面，展示 dropwizard-example 示例应用，people 7353125 服务和操作带有 people 标签、process、create person、session save or update、insert 和 transaction，右侧面板显示持续时间和开始时间。

图 4-2

在 Jaeger 中展示的从 `/people` 操作开始的追踪

在这个追踪中，我们可以看到各个操作是如何被不同库进行埋点的，例如 Jetty、JAX-RS、Hibernate 或 JDBC 的埋点实现。每个单独的跨度还标注了与进程（或资源）相关的属性，以及操作特定的属性，如 HTTP 状态或数据库语句，所有这些都使用了相关的语义约定。

类似地，打开 `http://localhost:9090` 将带我们进入 Prometheus 网络界面，在这里我们可以看到应用可用的几个指标。这些指标包括针对不同埋点库的 `db_client_*`、`http_server_*` 和 `process_runtime_jvm_*` 指标，以及与 OpenTelemetry SDK 本身相关的指标，例如 `otlp_exporter_*` 指标。图 4-3 展示了其中一个指标。

![img/536843_1_En_4_Fig3_HTML.png](img/536843_1_En_4_Fig3_HTML.png)

Prometheus 中一个自动埋点的 Java 虚拟机内存使用量指标的面积图截图，描绘了一个堆叠的折线图。

图 4-3

Prometheus 中自动埋点的 JVM 内存使用量指标

就 Java 应用的埋点而言，这已经是最简单的方式了。除了从应用本身收集、处理和导出遥测数据外，该探针还配置了链路和上下文传播（默认使用 W3C TraceContext 和 Baggage 请求头），这样我们的应用无需修改任何代码即可参与跨多个服务的分布式追踪。

因为这是一个简单的示例，并且我们部署了一个本地 OpenTelemetry Collector 来接收 OTLP 格式的数据，所以我们能够使用默认配置。尽管如此，该探针允许以多种方式提供配置选项，并按优先级排序（从高到低）：

- 系统属性

- 环境变量

- 配置文件（包含系统属性），通过 `otel.javaagent.configuration-file` 属性或 `OTEL_JAVAAGENT_CONFIGURATION_FILE` 环境变量指定

- `ConfigPropertySource` SPI

完整的配置选项列表可在 [`opentelemetry.io/docs/instrumentation/java/automatic/agent-config`](https://opentelemetry.io/docs/instrumentation/java/automatic/agent-config) 获取。在后续章节中，当我们详细讨论不同的信号时，我们会详细介绍与追踪、上下文传播、指标及其他特定组件相关的一些选项。尽管如此，在配置探针时，有一些适用于多个 OpenTelemetry 组件的重要方面我们必须了解。我们将在下文中介绍这些内容。

### 扩展

在大多数情况下，代理包和检测包提供的功能足以满足应用程序的检测需求。然而，特定场景可能需要自定义解决方案。例如，考虑一个调用提供缓存类特性的服务的应用程序，当资源未被缓存时，该服务会针对 HTTP 调用返回 404 状态码。根据 OpenTelemetry 规范以及默认实现，返回 404 必须在 HTTP 客户端侧标记为错误（使用 `otel.status_code: ERROR`）。但在我们的缓存服务场景中，客户端在大多数调用中都预期会收到 404，因此这并不被视为错误。将这些客户端跨度视为错误可能会影响服务所有者的可观测性，因为错误率并不能代表实际错误，并且它会影响那些选择包含单个错误跨度进行采样的跟踪算法，导致大量不必要的跟踪被存储，从而增加成本。

为了解决此问题，我们可以创建一个实现 `SpanProcessor` 接口的类，用于处理所有匹配给定条件（例如，具有特定 `net.peer.name` 的客户端跨度）的跨度。跨度处理器无法修改已经结束的跨度（在此例中即已返回 404 响应的跨度），但我们可以为在创建跨度时就添加一个属性，将其标识为缓存客户端跨度。此信息稍后可在 OpenTelemetry Collectors 中使用，以便在当这种类型的跨度对应 404 响应码时，取消其错误状态。我们将在第 6 章中详细研究 Tracing SDK，包括跨度处理器。现在，假设我们有一个名为 `CacheClientSpanProcessor` 的 Java 类实现了我们的需求。要配置代理使用它，我们可以使用 `AutoConfigurationCustomizerProvider` Java 服务提供者接口（SPI）。OpenTelemetry SDK 使用 SPI 来自动发现并加载与接口匹配的实现，这些接口允许以特定方式扩展 SDK 功能。这些接口包含在 `opentelemetry-sdk-extension-autoconfigure-spi` Maven 构件中。为了我们目的，我们可以使用以下类来配置我们的跨度处理器：

```java
public class CacheClientCustomizer
implements AutoConfigurationCustomizerProvider {
@Override
public void customize(AutoConfigurationCustomizer customizer) {
customizer
.addTracerProviderCustomizer(
this::configureTracerProvider);
}
private SdkTracerProviderBuilder configureTracerProvider(
SdkTracerProviderBuilder builder,
ConfigProperties config) {
return builder
.addSpanProcessor(new CacheClientSpanProcessor());
}
}
```

现在，我们的两个 Java 类可以与 SPI 配置文件一起编译成一个 JAR 文件。像 Google 的 AutoService 这样的项目可以通过注解帮助生成这些文件，但归根结底，SPI 要求实现类必须在 JAR 文件根路径下 `META-INF/services` 目录的配置文件中列出。每个已实现的 SPI 都在一个以 SPI 接口名称命名的文件中配置，该文件包含所有实现类的全限定名。在我们的示例中，JAR 文件的内容可能如下所示：

```
./META-INF/MANIFEST.MF
./META-INF/services/io.opentelemetry.sdk.autoconfigure.spi.AutoConfigurationCustomizerProvider
./com/example/CacheClientCustomizer.class
./com/example/CacheClientSpanProcessor.class
```

而 `io.opentelemetry.sdk.autoconfigure.spi.AutoConfigurationCustomizerProvider` 文件的内容将是：

```
com.example.CacheClientCustomizer
```

最后，要加载此扩展，我们可以使用 `otel.javaagent.extensions` 系统属性（或等效的环境变量），它接受一个逗号分隔的扩展 JAR 文件列表，或一个包含所有待加载扩展的文件夹。在我们的 `dropwizard-example` 场景中，我们可以按如下方式启动应用程序：

```bash
java -javaagent:opentelemetry-javaagent.jar \
-Dotel.service.name=dropwizard-example \
-Dotel.javaagent.extensions=cache-client-processor.jar \
-jar target/dropwizard-example-2.1.1.jar \
server example.yml
```

当应用程序启动时，代理会将我们的自定义配置与其他默认值合并，并使用我们的跨度处理器相应地处理缓存客户端跨度。

> **注意**
>
> 更多扩展示例，包括如何以编程方式配置代理以及其他用例，请参见 [`https://opentelemetry.io/docs/instrumentation/java/extensions`](https://opentelemetry.io/docs/instrumentation/java/extensions)。

### 资源

在我们的 `dropwizard-example` 场景中，我们按需设置了 `otel.service.name`，并让自动资源提供程序从执行环境中提取信息。这有助于查看可直接发现的所有属性列表，但根据环境和遥测后端的不同，它可能导致每个事件存储过多（或过于冗长）的属性，在大规模部署中可能产生高昂的传输或存储成本，尤其是大多数遥测后端会随着每个跨度一起存储资源属性。例如，一个 Java 应用程序在调用 `java` 二进制文件时配置了许多系统属性或其他参数，可能会导致 `process.command_line` 属性非常长。如果应用程序部署在容器化环境中，给定版本的应用程序总是使用相同的命令来启动容器，那么每个跨度都存储用于启动应用程序的命令可能不会提供任何有助于我们找到回归根因的有用信息。我们可以轻松地将部署的服务版本（由 `service.version` 属性指定）与用于启动容器的命令进行交叉引用，从而节省大量的跨度存储空间。

归根结底，资源属性的选择必须代表有意义且能在调试过程中提供帮助，或可用于提取跨部署趋势（例如，Java 版本）的可观测数据。为了支持这一点，可以使用以下选项（或等效的环境变量）配置代理：

- `otel.resource.attributes`: 一组键值对，以 W3C Baggage 格式定义资源属性。这些值将覆盖由资源提供程序发现的任何其他属性的值。

- `otel.java.enabled.resource-providers`: 逗号分隔的待启用的资源提供程序类名列表。如果未设置，则使用所有自动资源提供程序。

- `otel.java.disabled.resource-providers`: 逗号分隔的待禁用的资源提供程序类名列表。

- `otel.experimental.resource.disabled-keys`: 要从检测到的资源属性中过滤掉的键。

可供启用或禁用的资源提供程序类属于 `opentelemetry-resources` Maven 构件的一部分。

#### 抑制自动埋点

代理能够自动埋点的库数量十分可观。截至目前，它已涵盖 122 个库和框架，以及 9 个不同的应用服务器。完整列表请访问 [`github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/supported-libraries.md`](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/supported-libraries.md)。将 Java 代理附加到现有应用程序时，默认启用所有埋点功能非常强大，能够展示 OpenTelemetry 埋点的实际价值，并增强跨多个应用层的可观测性。然而，这并非总是理想之选。例如，如果 OpenTelemetry 代理作为基础镜像的一部分打包，并在整个组织内复用，那么有时更稳妥的做法是仅启用特定的基础埋点，并让服务所有者自行决定哪些库对其重要，再由他们决定是否启用更多埋点。这可以避免因服务启用 OpenTelemetry 或意外方式使用已埋点库而导致数据量激增，从而带来的运维问题。它为遥测启用团队提供了一种更安全的方式，默认推出 OpenTelemetry，确保埋点得到充分理解，并能开箱即用提供价值。

代理支持多种选项，允许以不同方式抑制埋点。以下是一些最重要的选项：

*   `otel.instrumentation.[name].enabled`：其中 `[name]` 是官方文档中列出的埋点短名称，是一个布尔属性，用于控制指定埋点是否启用。埋点默认启用或禁用取决于下文描述的 `common.default-enabled` 值。

*   `otel.instrumentation.common.default-enabled`：控制埋点是否默认启用。如果为 `false`，则需要逐个启用埋点。默认值为 `true`。

*   `otel.instrumentation.common.experimental.controller-telemetry.enabled`：默认值为 `true`，用于控制服务器端埋点（如 JAX-RS）的行为，这些埋点会为控制器层添加内部 Span。完全禁用埋点会禁用其他有价值的方面，例如从 REST API 端点自动提取操作名称并更新父服务器 Span。相反，禁用此选项可以在不创建额外 Span 的前提下，保持服务器遥测不受影响。

*   `otel.instrumentation.common.experimental.view-telemetry.enabled`：与 `controller-telemetry` 类似，此选项控制为视图层创建内部 Span。默认值为 `true`。

最后，可以使用 `otel.javaagent.enabled=false` 属性或等效的环境变量来完全禁用代理。

> **提示**
>
> 在大型部署中配置 OpenTelemetry 时，自动埋点和资源发现可能会产生大量遥测数据。根据部署类型，先前分享的用于抑制某些埋点和资源属性，或通过扩展调整属性值以改进采样的配置选项，有时可以在不影响可观测性的情况下节省成本。

### Java 独立埋点

使用 OpenTelemetry 代理是在 Java 中配置 OpenTelemetry SDK 和其他埋点最简单、最受支持的方式。但在某些特定场景下，代理模型无法使用，或者无法修改 `java` 命令参数来附加代理。为支持这些情况，OpenTelemetry 项目提供了一组可配置为独立库的埋点。

每个独立库可能有不同的初始化方式：过滤器、拦截器、包装器、驱动程序等。以 *OkHttp* 埋点为例。要初始化这个埋点库，我们首先需要注册一个 OpenTelemetry API 的实例。使用代理时，这是在代理启动过程中完成的，但在此情况下，我们必须手动完成。为此，我们需要在依赖中包含 `opentelemetry-api` 和 `opentelemetry-sdk` Maven �件，并且由于我们要注册一个 OTLP Span 导出器，还需要 `opentelemetry-exporter-otlp`。在 Gradle 中，这些依赖项声明如下：

```gradle
dependencies {
    implementation platform("io.opentelemetry:opentelemetry-bom:1.21.0")
    implementation('io.opentelemetry:opentelemetry-api')
    implementation('io.opentelemetry:opentelemetry-sdk')
    implementation('io.opentelemetry:opentelemetry-exporter-otlp')
}
```

使用本章开头创建的 `Resource`，我们可以创建一个跟踪提供器，并将其与上下文传播器一起注册到 `OpenTelemetry` 实例中：

```java
SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
    .addSpanProcessor(BatchSpanProcessor.builder(
        OtlpGrpcSpanExporter.builder().build()).build())
    .setResource(resource)
    .build();

OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
    .setTracerProvider(tracerProvider)
    .setPropagators(ContextPropagators.create(
        W3CTraceContextPropagator.getInstance()))
    .buildAndRegisterGlobal();
```

调用 `buildAndRegisterGlobal()` 会返回一个 OpenTelemetry API 的实例，该实例可作为横切关注点在应用程序中使用。它还会将其注册为全局单例，因此后续对 `GlobalOpenTelemetry.get()` 的调用将能访问到同一个 `OpenTelemetry` 实例。然而，不建议使用此 `get()` 方法，因为它可能受初始化顺序影响。最好是在构造实例后，将引用传递给需要的地方，或使用其他模式（如依赖注入）来引用特定实例。我们将在第 5 章和第 6 章中介绍跟踪提供器和上下文传播器。

配置好 OpenTelemetry API 后，我们现在可以对 OkHttp 进行埋点。为此，我们必须先在 Gradle 依赖中包含这个依赖项：

```gradle
implementation("io.opentelemetry.instrumentation:opentelemetry-okhttp-3.0:1.21.0-alpha")
```

`OkHttpTracing` 埋点提供了一个 `Call.Factory` 实现，用于包装提供的 `OkHttpClient`：

```java
public class OkHttpConfiguration {
    public Call.Factory createTracedClient(OpenTelemetry openTelemetry) {
        return OkHttpTracing.builder(openTelemetry).build()
            .newCallFactory(createClient());
    }

    private OkHttpClient createClient() {
        return new OkHttpClient.Builder().build();
    }
}
```

对任何 HTTP 调用使用提供的 `Call.Factory`，将会自动在活动 Span 上下文下创建客户端 Span，并使用配置的上下文传播器传播跟踪上下文。生成的 Span 随后将通过 OTLP 导出到默认端点（我们将在第 6 章中探讨 Span 导出器）。

### 小结

尽管本章中的某些概念（如采集器管道、追踪提供程序或跨度处理器）对读者来说可能略显陌生，但我们已看到，为现有 Java 应用程序添加检测功能可以像挂载一个探针代理那样简单。其他语言的实现细节可能有所不同，但核心理念保持不变。默认的开箱即用遥测功能应当易于添加和维护。

尽可能降低为应用程序添加检测功能和发现资源属性的门槛，能使团队有动力在组织内默认推广使用 OpenTelemetry。结合自动上下文传播，这意味着分布式系统能够以极低的成本将服务纳入分布式追踪之中，从而丰富可用于调试性能回退和更好理解系统行为的事务上下文。追踪上下文如何在服务内部及服务之间传播，将是下一章的重点内容。