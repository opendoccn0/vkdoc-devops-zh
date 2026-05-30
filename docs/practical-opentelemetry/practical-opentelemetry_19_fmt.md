# 9. 协议与采集器

前四章重点介绍了 OpenTelemetry API 及其 SDK 实现，以及如何通过允许应用程序所有者选择多个遥测导出器来实现互操作性（这是该项目的核心价值之一）。特定于后端的导出器往往只支持单一信号，并且通常只支持 OpenTelemetry 所有功能的一个子集。为了提供一种能够支持所有信号和功能的标准数据交换格式，OpenTelemetry 协议（OTLP）应运而生。该协议的流行度正在稳步增长，多个可观测性供应商和遥测后端已在其平台上添加了对它的原生支持。结合个人贡献，这使得 OTLP 成为 OpenTelemetry 检测生态系统中最受支持的传输格式。在本章中，我们将研究该协议的主要特性。

虽然 OTLP 通常是使用 OpenTelemetry 的应用程序的推荐导出器，但并非所有系统当前都使用 OpenTelemetry 进行检测，也并非所有后端都接受 OTLP。在本章中，我们还将介绍 OpenTelemetry 采集器，以帮助应对这些场景，并提供接收、转换、处理和转发遥测数据的高级功能。

## 协议

`OTLP`，即 OpenTelemetry 协议，是为了提供一种原生数据交换协议而创建的，该协议能够支持所有 OpenTelemetry 信号。该规范目前对于追踪（traces）、指标（metrics）和日志（logs）是稳定的，并且其设计具有以下特点：

- **支持的节点和数据类型**：该协议支持所有 OpenTelemetry 信号（即追踪、指标和日志），并且可用于在应用程序、代理和遥测后端之间传输数据。

- **向后兼容性**：遵循 OpenTelemetry 的通用设计指南，`OTLP` 版本是向后兼容的，以促进运行不同版本的多个组件之间的通信。

- **吞吐量**：遥测数据可能具有非常高的吞吐量，尤其是在 OpenTelemetry Collector 和可观测性后端之间，它们通常位于不同的数据中心。该协议旨在支持高延迟网络中的高吞吐量数据传输。

- **批处理、压缩和加密**：`OTLP` 允许将遥测数据批量处理为事件集合（例如数据点、跨度、日志记录），并使用能够实现高压缩比的算法（例如 `Gzip`）对其进行压缩。然后可以使用行业标准加密方式（例如 `TLS/HTTPS`）传输数据。

- **可靠性、背压信号和节流**：该协议旨在确保客户端（例如应用程序或 Collector）与服务器（例如 Collector 或遥测后端）之间的可靠数据传输。这是通过数据确认机制实现的，该机制从服务器发送到客户端，以保证数据在单个客户端-服务器对之间传输时不会丢失。客户端还可以对其他信号做出反应，例如允许重试策略的瞬态错误码，或背压信号，该信号向客户端指示服务器无法处理当前吞吐量，并且必须自我节流以避免影响服务器的健康状况。

- **序列化和内存使用**：该协议旨在最小化因序列化或反序列化而产生的内存使用和垃圾回收需求。它还被设计为支持非常快速的直通模式（即当不需要修改数据时）、快速的遥测数据丰富以及部分检查，以支持 OpenTelemetry Collector 的用例。

- **第 7 层负载均衡**：该协议允许第 7 层负载均衡器在不同批次的遥测数据之间重新平衡流量。不将流量固定到一个服务器以维持长时间的连接，可以避免负载均衡器后的服务器负载不均衡。

> **注意**
>
> 请求确认可能并不总是能够收到（例如，在网络中断的情况下）。在这种情况下，并且由于遥测数据的性质，`OTLP` 倾向于确认数据已交付，而不是在服务器端进行潜在的重复处理，也就是说，未收到响应的请求可能会被重试。

在前面的章节中，我们在多个示例中使用基于 `gRPC` 的 `OTLP` 作为导出器实现。基于 `OTLP/gRPC` 的导出器和接收器是最先被引入的。对 `gRPC` 的支持最初包含在 `OTEP 0035`（最初的 `OTLP` 规范提案）中，如果实现允许，它仍然是推荐的传输方式，因为上面列出的一些特性在 `gRPC` 中有原生支持（例如，背压等流量控制机制）。最近，新增了 `OTLP/HTTP` 规范以支持无法使用 `gRPC` 的场景（例如，浏览器）。无论传输方式或编码如何，其有效载荷都是在 Protocol Buffers（`Protobuf`）模式中定义的。这些模式及其发布状态可在 [`github.com/open-telemetry/opentelemetry-proto`](https://github.com/open-telemetry/opentelemetry-proto) 获取。

### OTLP/gRPC

当客户端向服务器发送遥测数据时，它们可以顺序执行，等待每个导出请求得到确认，或者可以并发执行，并行管理多个并发的 Unary 调用。前者仅推荐用于客户端和服务器之间延迟不成问题的简单场景，而后者则用于在高延迟环境中实现高吞吐量（例如，跨区域或数据中心导出数据）。并发级别通常是可以配置的。例如，OpenTelemetry Collector 使用一个发送队列和一个可配置数量的消费者，这些消费者从该队列中读取数据以逐个处理批次。

从服务器发送的每个响应都可能包含信息，以告知客户端请求是如何被处理的：

- **完全成功**：服务器接受了所有导出的遥测数据。

- **部分成功**：请求中的部分遥测数据未被服务器接受。在这种情况下，服务器会告知客户端有多少数据点、跨度或日志被拒绝以及拒绝的原因（例如，缺少时间戳）。然后，客户端/服务器实现可以以指标或其他遥测数据的形式将其呈现出来，供应用程序所有者或操作员使用以纠正任何数据问题。导致部分成功的请求不会被重试。

- **失败**：服务器未接受任何遥测数据。这可能是由于服务器上的瞬态错误（例如，超时）或者表明遥测数据无法处理（例如，无法反序列化）且必须丢弃的错误。可能重试的 `gRPC` 错误码如下：

    - `CANCELLED`

    - `DEADLINE_EXCEEDED`

    - `RESOURCE_EXHAUSTED`（仅当状态包含 `RetryInfo` 时）

    - `ABORTED`

    - `OUT_OF_RANGE`

    - `UNAVAILABLE`

    - `DATA_LOSS`

当失败的请求可以重试时，`gRPC` 客户端通常会实现指数退避策略。这种策略在重试之间增加递增的等待时间，以便让服务器从潜在的饱和状态中恢复。在某些情况下，服务器可以通过向 `UNAVAILABLE` 或 `RESOURCE_EXHAUSTED` 响应状态添加 `RetryInfo` 来发出背压信号。这包括一个建议的重试延迟，客户端应在下一次请求前遵守该延迟。

### OTLP/HTTP

并非所有遥测客户端都能实现 `gRPC` 或 `HTTP/2`。例如，Web 浏览器 API 没有必要的细粒度控制来原生实现它，它们通常依赖 HTTP-gRPC 翻译代理来与 `gRPC` 服务器通信。其他客户端或网络组件也可能限制 `gRPC` 的使用。针对这种情况，`OTEP 0099` 被创建以解决 `OTLP` 对 `HTTP/1.1` 和 `HTTP/2` 传输的支持。

`OTLP/HTTP` 使用与其 `gRPC` 变体相同的 `Protobuf` 模式。这些模式可以使用两种方式编码：二进制格式，使用 proto3 编码标准，并通过请求头 `Content-Type: application/x-protobuf` 标识；或者 JSON 格式，使用 proto3 中定义的 JSON 映射，并通过请求头 `Content-Type: application/json` 标识。

每个信号都有一个单独的默认 URL 路径，在该路径上接受 `POST` 请求，请求体为各自二进制/JSON 编码的 `Protobuf`：

- `/v1/traces`

- `/v1/metrics`

- `/v1/logs`

上面针对 `gRPC` 解释的关于完全成功、部分成功和失败响应的概念，同样适用于相关的 `Protobuf` 编码的服务器响应。除非响应状态码是 `HTTP 400 Bad Request`，否则客户端应重试请求，并实施相应的指数退避策略。为了实现背压，服务器可以在响应中包含 `Retry-After` 响应头以及 `HTTP 429 Too Many Requests` 或 `HTTP 503 Service Unavailable` 响应码。该头信息包含下次重试前等待的秒数。

### Exporter 配置

如前一章节所述，`OTLP` Exporter 提供了一些选项来配置其行为。其中一些选项不言自明，例如证书或客户端文件的路径、请求中包含的头部信息、压缩或超时选项。然而，根据 `OTEL_EXPORTER_OTLP_PROTOCOL`（或等效的 Java 系统属性）的值，有几个值得探讨的注意事项。此配置选项的值（取决于实现）可以是 `grpc`、`http/protobuf` 或 `http/json`。

当协议为 `grpc` 时，通过 `OTEL_EXPORTER_OTLP_ENDPOINT` 配置选项（或其针对特定信号的覆盖选项 `OTEL_EXPORTER_OTLP_<SIGNAL>_ENDPOINT`，其中 signal 可以是 `TRACES`、`METRICS` 或 `LOGS`）配置的端点具有特殊含义。在某些实现中，例如 Java，这足以指示 gRPC 连接是否应为安全连接。如果端点 URL 协议是 `https`，则将建立安全连接，并可选择使用相应配置选项中指定的证书。如果协议是 `http`，则将建立不安全的连接。某些实现，例如 Node，允许指定一个 `OTEL_EXPORTER_OTLP_INSECURE` 布尔选项（或特定信号的覆盖选项），该选项在端点 URL 中未提供协议时应用。如果启用，则在端点 URL 没有协议时（例如 `otel-collector:4317`）将建立不安全的连接。

当协议为 `http/protobuf` 或 `http/json` 时，`OTEL_EXPORTER_OTLP_ENDPOINT` 配置选项用于组合每个信号的最终 URL。例如，如果 OTLP 端点是 `http://otel-collector:4317`，则将使用以下 URL：

- `http://otel-collector:4317/v1/traces`
- `http://otel-collector:4317/v1/metrics`
- `http://otel-collector:4317/v1/logs`

如果使用了特定信号的配置（例如 `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`），则必须指定完整的 URL，包括路径。

### Collector

`OTLP` 以及实现此协议的 OpenTelemetry Exporter 在设计时考虑了性能和可靠性，旨在成为跨语言和框架的遥测传输标准。作为每种语言核心 SDK 发行版的一部分，它们受益于一个庞大的开发者社区，这些开发者维护和开发新功能，包括来自可观测性供应商和遥测平台的开发者，这些平台现在支持 `OTLP` 作为数据摄取协议。然而，遥测传输的现实情况要复杂得多：服务使用不同的客户端和格式导出每种信号类型，使用多个代理和容器边车来转换数据，以及后端只接受特定的遥测格式。

OpenTelemetry Collectors 提供了一种*厂商无关*的解决方案，用于接收、处理和导出各种现有遥测格式和协议的数据。它们允许将使用不同客户端进行检测的系统集成到同一组传输管道下。它们还配备了遥测数据处理器，可以在数据导出到其他遥测后端之前进行过滤、聚合或丰富数据，这在即使是单一标准传输格式的环境中也可能非常有用。

图 9-1 展示了 OpenTelemetry Collector 的主要组件——接收器、处理器和导出器——以及如何将它们安排在遥测管道中以支持不同场景。一个管道通常从一个或多个接收器开始，经过一系列处理器，然后可以“扇出”到一个或多个导出器。相同的接收器、处理器和导出器定义可以在多个管道中使用。

![](img/536843_1_En_9_Fig1_HTML.png)

一个具有三个管道模型（包含一个或多个接收器和导出器）的开放遥测收集器。它展示了三个主要组件：接收器、处理器和导出器。

**图 9-1** OpenTelemetry Collector 中多个遥测管道示例

这些组件和管道，连同本章后续详述的扩展和其他配置，都在一个 YAML 配置文件中定义。以下是此类配置的示例：

```yaml
receivers:
  otlp:
    protocols:
      grpc:
processors:
  batch:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 10
exporters:
  otlp:
    endpoint: otel-collector:4386
    tls:
      insecure: true
  prometheusremotewrite:
    endpoint: http://prometheus:9090/api/v1/write
extensions:
  health_check:
  zpages:
service:
  extensions: [health_check, zpages]
  telemetry:
    metrics:
      address: 0.0.0.0:8888
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp, prometheusremotewrite]
```

对于一个给定的组件类型，可以有该组件的多个实例，通常配置不同的属性。例如，以下配置创建了两个 `otlp` 接收器，位于不同的端口并具有不同的 TLS 配置：

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        tls:
          cert_file: server.crt
          key_file: server.key
  otlp/differentport:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4319
```

然后可以在管道中通过其唯一名称引用这些实例，在本例中为 `otlp` 和 `otlp/differentport`：

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
    metrics:
      receivers: [otlp/differentport]
      processors: [memory_limiter, batch]
      exporters: [otlp]
```

相同的命名格式适用于其他组件，如处理器、扩展或导出器。

OpenTelemetry 项目维护着两个主要仓库，包含 Collector 及其多个组件的代码库：

-   [`https://github.com/open-telemetry/opentelemetry-collector`](https://github.com/open-telemetry/opentelemetry-collector)：核心仓库，包含通用处理器、以及用于处理标准协议（如 `OTLP`）的接收器和导出器。

-   [`https://github.com/open-telemetry/opentelemetry-collector-contrib`](https://github.com/open-telemetry/opentelemetry-collector-contrib)：托管用于多种用例的可选处理器，并支持为许多流行的开源框架和厂商特定格式接收和导出遥测数据。Contrib 版本 Collector 的发行版也包含核心组件。

OpenTelemetry Collector 的状态取决于配置管道中使用的各个组件和信号。例如，在撰写本文时，`otlp` 接收器对于指标和链路被认为是稳定的，而对于日志则处于测试阶段。每个组件的文档都规定了其支持的数据类型以及组件对于每种数据类型的状态。

#### 部署

OpenTelemetry Collector 以一个小型 Go 二进制文件（或包含二进制文件的 Docker 镜像）的形式分发，旨在具有高性能，并提供一种简便的方法来应用自定义配置，以满足开箱即用的最常见需求。运行 Collector 主要有两种模式：

-   **代理 (Agent)**：Collector 与应用程序运行在同一主机上或与应用程序运行在一起（例如，作为边车容器或守护进程），接收数据或抓取本地目标以丰富遥测数据并将其导出到其他后端。

-   **网关 (Gateway)**：Collector 作为一个独立的、可水平扩展的服务运行，能够对所有数据拥有集中视图，并为集群、区域或账户内的所有遥测提供针对第三方提供商的集中配置和身份验证点。

我们将在第 10 章中与分布式链路采样一起详细探讨这些部署模型。

#### Docker

在第 4 章中，我们使用 Docker Compose 部署了首个 OpenTelemetry Collector。为此，我们使用了可从以下仓库拉取的公开镜像：

-   **DockerHub**：`otel/opentelemetry-collector[-contrib]`
-   **ghcr.io**：`ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector[-contrib]`

如我们所见，要加载自定义配置，可以在启动 Collector 时将 `--config` 标志作为参数传入，指向一个挂载卷：

```yaml
otel-collector:
  image: otel/opentelemetry-collector
  command: ["--config=/etc/otel-config.yaml"]
  volumes:
    - ./otel-config.yaml:/etc/otel-config.yaml
  ports:
    - "4317:4317" # OTLP gRPC
```

在 Kubernetes 中，也可以在官方 Helm Charts 中使用这些镜像，其仓库托管在 [`open-telemetry.github.io/opentelemetry-helm-charts`](https://open-telemetry.github.io/opentelemetry-helm-charts)（源码位于 [`github.com/open-telemetry/opentelemetry-helm-charts`](https://github.com/open-telemetry/opentelemetry-helm-charts)）。该仓库包含两个 Chart：

-   **opentelemetry-collector**：提供标准方式将 Collector 部署为 Kubernetes `deployment` 或 `statefulset`（网关模式）或 `daemonset`（代理模式），同时包含所有必要配置（如 ConfigMap、卷、HPA、集群角色、服务监控器等）。
-   **opentelemetry-operator**：一个 Kubernetes Operator，可通过 `OpenTelemetryCollector` 自定义资源定义（CRD）部署 Collector。除了 `opentelemetry-collector` Chart 的部署模式外，该 Operator 还提供一个变更准入 Webhook，可在创建 Pod 时自动将 Collector 作为容器 sidecar 注入。这有助于尽可能快地将遥测导出卸载到主应用容器之外的容器中。

#### Linux、MacOS 和 Windows 打包

核心和贡献发行版的独立包也可在 [`github.com/open-telemetry/opentelemetry-collector-releases/releases`](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) 找到。包括以下内容：

-   **Linux**：适用于 Linux amd64/arm64/i386 系统的 APK、DEB 和 RPM 包。这些包会在 `/etc/otelcol/config.yaml` 安装配置文件，安装后可自定义。这是自动创建的 `otelcol` systemd 服务的默认配置文件，但可通过修改 `/etc/otelcol/otelcol.conf` 中的 `OTELCOL_OPTIONS` 变量配置这些选项。
-   **MacOS**：兼容 Intel 和 ARM 系统的 gzip 压缩包。解压后需将生成的 `otelcol` 可执行文件放置到所需的安装目录。
-   **Windows**：包含 `otelcol.exe` 可执行文件的 gzip 压缩包。

#### Receivers

OpenTelemetry Collector 中的每个遥测管道至少需要一个 Receiver，负责接收数据（可能来自多种信号类型，如指标和追踪），并将其转换为内存表示以进行后续处理。管道可以有多个 Receiver，一个 Receiver 也可以属于多个管道，此时接收到的遥测数据会“扇出”到每个管道中的下一个组件。Receiver 可以是基于拉取的，需要配置要从中拉取遥测的目标（例如 `prometheus`、`filelog`），也可以是基于推送的，绑定到监听传入请求的端口和地址（例如 `otlp`、`zipkin`）。完整的 Receiver 列表及其状态和配置选项，可在上文链接的核心和贡献 GitHub 仓库的 `/receiver` 路径下找到。

在 Collector 配置文件中，Receiver 在 `receivers` 块下定义（注意：只有将其纳入至少一个管道后才会启用）。某些 Receiver 可能开箱即用，例如 `opencensus` Receiver，只需列出即可配置为监听 55678 端口：

```yaml
receivers:
  opencensus:
```

其他 Receiver，尤其是基于拉取的，可能需要更多配置。例如，`prometheus` Receiver 需要定义 `config`。这支持 Prometheus 实例在等效的 `scrape_config` 块下支持的所有选项，使得 OpenTelemetry Collector 成为抓取 Prometheus 目标的可行替代方案。

```yaml
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: 'otel-collector'
          scrape_interval: 5s
          static_configs:
            - targets: ['0.0.0.0:8888']
```

在第 10 章中，我们将探索在 `prometheus` Receiver 中配置抓取目标的其他选项，这些选项允许 Collector `statefulset` 水平扩展，同时确保目标不会被多个 Collector 重复抓取。

截至撰写本文时，OpenTelemetry Collector 的贡献发行版中有 77 个不同的 Receiver。而核心发行版仅包含一个，即 `otlp` Receiver。该 Receiver 支持 gRPC 和 HTTP 传输，可通过在 `protocols` 配置中分别指定来启用：

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:
```

如果启用，默认配置会在 `0.0.0.0:4317`（gRPC）和 `0.0.0.0:4318`（HTTP）上启动服务器。这可以通过两个协议都支持的 `endpoint` 选项进行配置。每个协议还可以包含与连接相关的设置，如 TLS、mTLS、连接缓冲区、并发流等。所有这些选项在 GitHub 上的相关导出器文档中都有详细说明。

#### 处理器

一旦数据被接收并转换为内存数据结构，就可以传递到管道的下一个组件，通常是处理器。处理器按照它们在管道中定义的顺序执行，并对传递给它们或管道本身的遥测数据执行某些操作。尽管它们是可选组件，并且可以定义一个直接将接收器连接到导出器的管道，但强烈建议使用某些处理器。处理器包含在相应的核心仓库和贡献仓库的 `/processor` 路径下。每个处理器都包含关于其状态、配置选项以及该处理器可应用于哪些信号（即，并非所有处理器都适用于所有信号）的文档。

除了提供修改或丰富遥测数据的功能外，某些处理器还提供了遥测管道中的通用数据流管理能力。处理器公开了表明其意图修改遥测数据的属性，这可以告知收集器在将数据传递给管道中的第一个处理器之前，是否应克隆从接收器输出的数据。这确保了连接到同一接收器的每个独立管道都拥有数据的独立副本，从而使修改型管道中的每个处理器在执行其功能时都能完全拥有数据所有权。它还允许包含无修改型处理器（且不包含属于修改型管道的接收器）的管道提供一种更轻量的数据管理方法，因为所有组件都可以访问相同的共享数据表示。

核心 OpenTelemetry Collector 发行版中包含两个推荐的处理器：`memory_limiter` 和 `batch` 处理器。由于处理器按顺序对接收到的遥测数据执行，因此它们在管道中的放置顺序至关重要。图 9-2 显示了与其他贡献发行版中的处理器相比，这些处理器的推荐放置顺序。

![](img/536843_1_En_9_Fig2_HTML.png)

两个 OpenTelemetry 收集器管道模型。每个管道都有一个接收器和一个导出器。管道中的处理器包括内存限制器、批处理、上下文和其他处理器。只有管道 2 有一个采样处理器。

**图 9-2** 遥测管道中处理器的推荐顺序

`memory_limiter` 处理器负责确保收集器进程不会耗尽内存，从而被底层操作系统或编排框架杀死，这可能导致长时间的遥测中断。它通过定期检查内存消耗，并在达到某些软限制和硬限制时做出相应反应来实现这一点。这些可以通过 `limit_mb`（或 `limit_percentage`）和 `spike_limit_mb`（或 `spike_limit_percentage`）属性进行配置。峰值限制用于计算软限制，计算公式为 `limit_mb - spike_limit_mb`。

当达到软限制时，处理器开始向管道中的前一个组件返回错误。如果这个前一个组件是接收器（按推荐做法），那么数据将被管道拒绝，并且向此收集器导出遥测数据的客户端将收到适当的背压响应，以便它们可以根据需要重试请求。当达到硬限制时，处理器将继续拒绝数据，但会额外强制执行一次垃圾回收循环，以尝试降低内存消耗。

重要的是要理解，`memory_limiter` 处理器考虑的是整个收集器的内存使用情况，而不是定义它的各个管道的内存使用情况。但是，可以为每个管道定义多个具有不同阈值或检查间隔的 `memory_limiter` 处理器。

另一个推荐的核心处理器是 `batch` 处理器，它通过将跨度、指标或日志记录分组为批次，来帮助降低与管道相连的导出器的吞吐量。OpenTelemetry Collectors 通常以小批量但从非常高吞吐量的服务接收或拉取数据。例如，集群中的所有 Pod 可能都在向同一组收集器部署发送跨度。如果这些请求中的每个跨度都通过收集器管道单独处理，然后再单独导出，这将导致网络连接的低效使用。为了解决这个问题，`batch` 处理器定义了管道中要等待的最小批次大小（`send_batch_size`）和最大等待时间（`timeout`），并将数据分批存储在内存中。当达到这两个阈值中的任何一个时，批处理处理器会将当前批次传递给下一个组件。还可以配置 `send_batch_max_size`（默认禁用），这有助于在导出数据时满足某些后端或网络组件施加的最大有效负载大小要求。

由于 `batch` 处理器可以聚合来自多个源的数据，因此关键之处在于它必须放置在任何使用原始接收器操作中的请求 `Context` 来提取遥测源信息的处理器之后。`k8sattributes` 处理器就是这种情况，它使用客户端的 IP 地址来获取 Pod 名称或命名空间等其他信息，然后将这些信息注入到被处理的遥测数据中。在遥测数据被批处理之后，下游处理器将无法再获得此上下文。出于类似的原因，为了达到最佳的批次大小，在使用了任何采样处理器之后，再使用 `batch` 处理器也很重要。

在 OpenTelemetry Collector 的贡献发行版中，还有许多其他处理器（撰写本文时有 21 个）可用，它们以不同的方式处理遥测数据，例如修改属性（例如，`attributes`、`k8sattributes`、`transform` 或 `resource`）、过滤和采样（例如，`filter`、`probabilisticsampler` 或 `tailsampling`）、指标聚合（例如，`cumulativetodelta`、`deltatorate`、`metricstransform` 或 `spanmetrics`）等等。

### 导出器

OpenTelemetry 采集器的主要用途之一是将遥测数据以一种（通常与接收时不同的）格式导出到一个或多个后端。导出器从其所在的管道接收数据，并将其发送至遥测后端或其他采集器。一个管道必须包含一个或多个导出器（即不允许存在无导出器的管道），且一个导出器可以在一个或多个管道中声明。导出器可以是基于推送的（例如 `otlp`、`jaeger`、`prometheusremotewrite`），通常需要一些配置来指明遥测数据应发送或写入的位置；也可以是基于拉取的（例如 `prometheus`），通常会在配置的端口上暴露遥测数据。

在撰写本文时，采集器的 contrib 发行版中捆绑了 42 个不同的导出器，每个导出器在不同成熟度级别下支持一种或多种信号类型。采集器的核心发行版提供了三个导出器：`logging`、`otlp` 和 `otlphttp`。这些导出器可以在 contrib 和核心仓库的 `/exporter` 路径下找到。

在第 4 章中，我们在 Docker Compose 栈内的采集器中配置了一个 `logging` 导出器，并在第 8 章中使用它来可视化应用程序导出的日志。在调试场景中，该导出器非常有用，将其 `verbosity` 属性设置为 `detailed`，可以可视化指定管道正在处理的遥测数据。不过，它通常不用于生产环境。

为了以 OTLP 格式导出数据（无论是发送到其他采集器还是遥测后端），核心发行版还提供了用于相应 gRPC 和 HTTP 传输的 `otlp` 和 `otlphttp` 导出器。

`otlp` 导出器有两个必需的配置属性：

- `endpoint`：用于通过 gRPC 发送 OTLP 数据的 `[<scheme>://]<host>:<port>`。如 OTLP 章节所述，如果使用了 scheme（例如 `https://otel-collector:4317`），它将覆盖 `tls.insecure` 设置。

- `tls`：导出器的 TLS 配置（默认启用）。此配置在许多导出器和接收器中通用，其文档位于 [https://github.com/open-telemetry/opentelemetry-collector/blob/main/config/configtls/README.md](https://github.com/open-telemetry/opentelemetry-collector/blob/main/config/configtls/README.md)。

此外，该导出器还允许配置某些 gRPC 设置，这些设置在其他接收器和导出器中通用，其文档位于 [https://github.com/open-telemetry/opentelemetry-collector/blob/main/main/config/configgrpc/README.md](https://github.com/open-telemetry/opentelemetry-collector/blob/main/main/config/configgrpc/README.md)。

相应地，`otlphttp` 导出器仅需要 `endpoint` 配置属性。生成的 URL 遵循 OTLP 章节中详述的约定，即如果 endpoint 不包含路径，则相关路径将根据信号类型附加（例如 `/v1/traces`）。可选地，`otlphttp` 导出器可以配置其他与连接相关的设置，例如 TLS、超时、读/写缓冲区或每种信号类型的单独端点。

不同类型的导出器有不同的内存需求。例如，`prometheus` 导出器作为基于拉取的导出器，需要跟踪求和值和直方图值，以提供累积时间聚合。暴露的指标基数越高，该导出器的内存需求就越高。为了避免在内存中保留对过期指标的引用，它提供了一个 `metric_expiration` 设置（默认值为 5 分钟），该设置允许控制等待一个未接收任何数据的时间序列多长时间后将其标记为过期。

基于推送的导出器（如 `otlp` 或 `otlphttp` 导出器）需要实现排队和重试机制，以减少在导出遥测数据时偶发性服务中断的副作用。为了为所有导出器提供处理此问题的标准方法，核心包提供了一个导出器助手，该助手实现了通用功能，可供任何导出器使用。它公开了用于控制这些机制的通用配置设置，其文档位于 [https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md)。

图 9-3 总结了基于推送的 OpenTelemetry 导出器内排队和重试的主要行为。每批遥测数据被单独导出，当从目标收到可重试错误时，会在可配置的时间间隔内重试请求。如果发送队列已启用（默认启用），则可以稍后重试的失败批次将被添加到队列中，由新的消费者处理。因此，队列越大，偶发性服务中断的容错空间就越大，而在收到错误时的内存消耗也就越高。

![img/536843_1_En_9_Fig3_HTML.png](img/536843_1_En_9_Fig3_HTML.png)

一个包含 5 个批次的管道示意图，这些批次来自处理器并在队列中导出。批次 2 和 3 失败。批次 3 被重试并重新放回处理器的批次队列中。

**图 9-3** OpenTelemetry 导出器内的排队和重试

队列满后，失败的导出将不会入队，从而导致永久性数据丢失。在稍后介绍的“遥测”部分，我们将看到 OpenTelemetry 采集器如何生成指标，这些指标允许相应地调整这些属性。

### 扩展

OpenTelemetry 采集器提供了遥测管道之外的功能，但在某些场景下可用于操作采集器实例。这些功能可以在 `extensions` 配置块下配置，并通过在 `service.extensions` 属性中声明来启用，如下所示。它们的状态和文档可以在 `/extension` 下的各自仓库路径中找到。

这些扩展的示例包括 `memory_ballast`，它可以通过预分配堆空间来帮助优化采集器上的垃圾回收量；`zpages` 扩展，可为多个组件提供实时调试数据；或 `healthcheck` 扩展，它启用一个可以探测的 HTTP 端点（通常由 Kubernetes 等编排系统使用），以断言采集器实例的存活和就绪状态。

#### 服务

OpenTelemetry 采集器配置的 `service` 部分定义了哪些组件被启用以及它们如何在遥测管道中定位。如本章前面所示，它包含三个属性：

- `extensions`：要启用的扩展列表。它们必须在相关的 `extensions` 块中声明和配置。

- `telemetry`：配置采集器实例上遥测检测的不同方面。

- `pipelines`：为每种信号类型配置不同的遥测管道。

##### 管道

`service.pipelines` 配置部分定义了如何将配置中声明的不同接收器、处理器和导出器组织到遥测管道中。每个管道仅处理一种信号类型的数据，即 `traces`、`metrics` 或 `logs`，但可以为给定的信号类型定义多个管道。命名格式与其他定义多个实例的组件类似，即 `<signal>[/name]`。例如，以下配置为追踪数据定义了两个独立的管道：

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [logging, otlp]
    traces/jaeger:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [jaeger]
```

位于多个管道中的接收器（如上述的 `otlp` 接收器）会将其接收到的数据“扇出”到所有配置了该接收器的管道。并且，如果管道包含可变处理器，则可能会在内存中克隆数据，以便每个管道能独立处理数据。数据被摄入后，会按照处理器定义的顺序依次传递，最终由配置的导出器列表并行导出，每个导出器拥有各自的配置。

##### 遥测

运维 OpenTelemetry Collector 与其他服务或应用并无不同；它需要暴露其内部状态的遥测数据，以便监控其行为并执行必要操作（手动或自动）来维持可靠的服务。为此，OpenTelemetry Collector 允许配置一些开箱即用的能力，这些能力定义在 `service.telemetry` 部分下。具体如下：

*   `resource`：允许配置资源属性，这些属性将包含在任何导出的遥测数据中。

*   `metrics`：在配置的 `address` 上暴露 Prometheus 风格的指标。`level`（`none`、`basic`、`normal` 或 `detailed`）控制添加到收集指标中的指标数量和维度。

*   `logs`：控制 Go Zap 日志记录器的设置。这些设置与 `zap.Config` 配置兼容。

*   `traces`：允许 OpenTelemetry Collector 将追踪上下文传播到下游组件。如果使用了 `batch` 处理器，上下文将不会从接收器传播到导出器。

以下示例在 `telemetry` 定义中展示了一些配置选项：

```yaml
service:
  telemetry:
    resource:
      service.name: my-collector
    metrics:
      level: normal
      address: 0.0.0.0:8888
    logs:
      level: DEBUG
      development: true
    traces:
      propagators: [tracecontext, b3]
```

除了计算资源指标（如 CPU 利用率和节流、堆或内存使用率）外，在 Collector 实例中需要监控的最重要指标是与接收器和导出器相关的指标。每个指标都包含一个标签，指示相关的 `receiver` 或 `exporter`，并在指标名称中包含 `<type>`，其值可以是 `spans`、`metric_points` 或 `log_records`：

*   `otelcol_exporter_queue_capacity`：给定导出器重试队列的最大容量。

*   `otelcol_exporter_queue_size`：给定导出器重试队列的当前大小。如果此指标接近其容量，则表明数据可能即将被丢弃。

*   `otelcol_exporter_enqueue_failed_<type>`：表示数据无法添加到发送队列（通常因为队列已满），因此被丢弃。这是一个不可恢复的错误，同时 Collector 日志中也会有相应记录。

*   `otelcol_exporter_send_failed_<type>`：表示导出数据时出错。除非队列已满（或队列被禁用），否则不意味着数据丢失，但持续的错误可能表明与数据导出的后端通信存在问题，或数据本身有问题。

*   `otelcol_exporter_sent_<type>`：导出器发送的跨度、数据点或日志记录数量。

*   `otelcol_receiver_accepted_<type>`：接收器接收的跨度、数据点或日志记录数量。

*   `otelcol_receiver_refused_<type>`：当此指标大于 0 时，表示给定接收器未接受遥测数据，并向客户端返回错误。此指标上升通常表明 `memory_limiter` 正在生效，Collector 在当前数据处理完成、内存利用率下降之前不再接受更多遥测数据。

监控这些指标可以帮助 OpenTelemetry Collector 运维人员调整处理器和导出器（如 `memory_limiter` 或支持发送队列的导出器的 `sending_queue`），或分配必要的资源来处理其 Collector 实例收到的吞吐量。

### 总结

本章介绍了 OTLP（OpenTelemetry 协议），作为遥测系统中数据传输的标准。我们已经了解了该协议的主要特性，以及客户端和服务器如何通过 gRPC 和 HTTP 传输实现它来提供可靠的服务。我们还探讨了 OpenTelemetry Collector 的主要组件——对于可观测性工程师和应用所有者来说，这是最有用的组件之一，它以高性能的方式聚合、转换、丰富和导出遥测数据。

结合 OpenTelemetry SDK 中实现的处理器和导出器，OpenTelemetry Collector 是实现遥测传输架构的最后一块必要拼图。这种架构能够满足团队和组织的数据处理需求，提供快速可靠的管道，同时降低传输、计算和存储成本。这将是第[10]章的重点，将从高级采样技术开始——这是追踪数据的优势之一。