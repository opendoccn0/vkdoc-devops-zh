# 7. 应用程序度量

在上一章中，我们了解了 Istio 提供的弹性，它通过将复杂性从代码抽象到 Envoy 代理来提高服务的可用性和持久性。在生产环境中，总会有可能失败的时候。这可以通过从系统收集的数据来判断，然后可以据此做出相应的准备。度量收集是任何系统的重要组成部分，但在分布式系统中，简单地读取数据并快速理解其含义是很困难的。有一些开源工具可以帮助收集和可视化数据。本章我们将介绍其中几种。

## 应用程序监控

对于应用程序的不同用例来说，监控是主观的。对于一个静态网站，只需检查网站是否在运行就足够了。这可以通过像 Pingdom 这样的流行服务提供商来完成，因为网站是公开暴露的。而对于使用微服务架构运行的 Web 应用程序，包括数据库在内的许多服务可能并非公开。对于这种情况，外部检查可能会说 Web 应用程序没有运行，但无法确定故障点。在这种情况下，对哪个服务正在失败的内部检查可能会更有帮助。这就是为什么我们需要在应用程序运行的私有网络内部设置监控工具。我们在本书中一直使用的 K8s 提供了故障服务的自动恢复。图 7-1 展示了不同类型应用程序的监控机制。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig1_HTML.jpg](img/483921_1_En_7_Fig1_HTML.jpg)

**图 7-1** 静态网站监控与分布式系统监控

识别和修复故障组件是好的，但这个过程中会产生一些停机时间。如今，所有应用程序都以 99.9% 的可用性为目标，这可以通过采取预防措施而不是事后修复故障系统来实现。在任何应用程序上线之前，都需要进行负载容量测试，并确定系统可能失败的阈值。尽管如此，仍然存在系统因未知情况而失败的情况。考虑到这一点，开发人员会捕获服务的基本指标，例如请求数、响应时间、响应状态等，以及运行服务的节点的基本指标，例如 CPU 利用率和内存消耗。负载容量有助于确定请求和响应相关的阈值，并且对于节点何时过载或内存耗尽也有相应的标准。一旦我们有了这些指标和阈值细节，我们就可以通过收集和分析这些指标来监控应用程序。基于分析，我们可以判断应用程序何时将要失败。

当应用程序即将失败时，向开发者、DevOps 或相关利益相关者发送消息可能有助于他们在应用程序崩溃前做好准备或拯救系统。这就是告警的用武之地。根据告警的严重程度和应用程序的用例，告警可以通过从简单的电子邮件到电话等多种渠道进行。

图 7-2 展示了几个参数的阈值以及超过阈值时的操作。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig2_HTML.jpg](img/483921_1_En_7_Fig2_HTML.jpg)

**图 7-2** 达到阈值后向利益相关者发送告警

如图 7-2 所示，整个监控过程可以分为三个主要步骤。
1. 应用程序度量收集
2. 度量分析
3. 在必要时向利益相关者发送告警

让我们看看 Istio 如何在这三个步骤中提供帮助。



## Istio Mixer

在之前的章节中，我们了解了 Mixer 如何从 Istio 数据平面获取遥测数据。收集的数据涉及服务之间的交互方式以及实例的 CPU 和内存消耗情况。图 7-3 展示了数据从 Mixer 流向后端服务的过程；在这种情况下，我们使用的是 Prometheus。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig3_HTML.jpg](img/483921_1_En_7_Fig3_HTML.jpg)

图 7-3

指标从数据平面流向 Prometheus

指标从数据平面流向 Mixer，Mixer 从中提取 *attributes*（属性）并将其传递给配置模型，该模型决定哪些数据需要以何种形式传递给适配器。适配器将数据传递给后端服务，在本例中为 Prometheus。在进一步深入探讨之前，我们先来了解一下 Prometheus 的工作原理。

## Prometheus

Prometheus 是一个开源监控和警报工具。它从根本上将所有数据存储为时间序列，这些时间序列根据指标名称和称为标签（labels）的键值对进行分组。Prometheus 提供以下功能：

*   不同指标的时间序列数据
*   用于分析数据的查询语言
*   一个警报系统，用于根据第二步的分析结果发送通知

Prometheus 通过基于 HTTP 的拉取模型收集指标。换句话说，需要在 Prometheus 配置中提供端点来抓取指标数据。它将所有数据存储在本地，并对数据运行规则以生成新的时间序列数据或触发警报。图 7-4 展示了数据在所有相关组件之间的流动。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig4_HTML.jpg](img/483921_1_En_7_Fig4_HTML.jpg)

图 7-4

Prometheus 指标流

让我们从在 K8s 集群上设置 Prometheus 开始。

### 安装

Prometheus 已与 Istio 预配置。Mixer 内置了一个 Prometheus 适配器，它公开了提供生成指标值的端点。Prometheus 服务器作为附加组件存在于已安装的 Istio 集群中。它也可以使用 Helm chart 一步安装。

```
helm install --name prometheus stable/prometheus
```

这可以进一步配置以提供不同的存储、入口规则等，但此处我们不做介绍。有关更多配置信息，请参考 Prometheus 文档。

Istio 的 Prometheus 附加组件已预配置为抓取 Mixer 端点以收集暴露的指标。可用的端点如下：

*   `istio-telemetry.istio-system:42422/metrics`：返回所有 Mixer 生成的指标。
*   `istio-telemetry.istio-system:15014/metrics`：返回所有 Mixer 特定的指标。这些指标来自 Mixer。
*   `istio-proxy:15090/metrics`：返回 Envoy 生成的原始统计数据。Prometheus 配置为查找暴露了 `envoy-prom` 端点的 Pod。附加组件配置在收集过程中会过滤掉大量 Envoy 指标，以限制附加组件处理的数据规模。
*   `istio-pilot.istio-system:15014/metrics`：返回 Pilot 生成的指标。
*   `istio-galley.istio-system:15014/metrics`：返回 Galley 生成的指标。
*   `istio-policy.istio-system:15014/metrics`：返回所有与策略相关的指标。
*   `istio-citadel.istio-system:15014/metrics`：返回所有 Citadel 生成的指标。

该附加组件将其时间序列数据保存在其文件系统中。这对我们来说效果很好。对于生产环境，最好单独设置 Prometheus 或为其定义不同的数据存储。

如图 7-3 所示，指标通过配置模型到达 Prometheus，该模型包含由规则连接的实例（instances）和处理器（handlers）。Istio Prometheus 配置提供的预定义实例如下：

*   `accesslog`：捕获请求源和目的地详细信息的日志条目
*   `attributes`：捕获源和目标 Pod、工作负载及命名空间的详细信息
*   `requestcount`：捕获从源到目标的请求数量
*   `requestduration`：捕获网格中所有调用的响应时间
*   `requestsize`：捕获从源发送到目标的有效负载的请求大小
*   `responsesize`：捕获从源发送到目标的有效负载的响应大小
*   `tcpaccesslog`：捕获 TCP 请求的指标
*   `tcpbytereceived`：捕获 TCP 请求中目标接收到的字节数
*   `tcpbytesent`：捕获 TCP 请求中源发送的字节数
*   `tcpconnectionsclosed`：捕获 TCP 连接关闭的次数
*   `tcpconnectionsopened`：捕获 TCP 连接打开的次数

每个实例数据都通过其处理器推送到 Prometheus。在进一步操作之前，让我们访问网格中的 Prometheus 节点并查看仪表板。



### Prometheus 仪表板

`Prometheus`节点位于`istio-system`命名空间内，如前所述，它将时间序列数据保存在本地文件系统上。通过端口转发请求即可访问该`Pod`，如图 7-5 和 7-6 所示。虽然可以配置网关和规则来访问它，但此处不描述这些步骤。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig5_HTML.jpg](img/483921_1_En_7_Fig5_HTML.jpg)

图 7-5：端口转发至 Istio 网格中的 Prometheus 实例

图 7-6 展示了如何在`localhost:9090`上访问仪表板。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig6_HTML.jpg](img/483921_1_En_7_Fig6_HTML.jpg)

图 7-6：在 Istio 网格中运行的 Prometheus 仪表板

此仪表板允许我们查询从网格中收集的不同指标。我们来看一个请求计数指标的简单示例。为此，先向服务发送一些请求，如图 7-7 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig7_HTML.jpg](img/483921_1_En_7_Fig7_HTML.jpg)

图 7-7：对前端服务执行 siege 请求

这些请求的指标由`Mixer`收集并传递给后端的`Prometheus`服务。收集到的指标现在可以在仪表板中看到，如图 7-8 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig8_HTML.jpg](img/483921_1_En_7_Fig8_HTML.jpg)

图 7-8：Prometheus 记录的所有请求指标

我们只发起了四个请求，但控制台中显示了很多请求指标。这是因为`Prometheus`跟踪了所有请求，包括发送给`istio-system`以记录遥测数据的请求。让我们尝试使用 Prometheus 查询语言（即`PromQL`）将请求限制在我们自己的命名空间内。图 7-9 显示了过滤后的结果。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig9_HTML.jpg](img/483921_1_En_7_Fig9_HTML.jpg)

图 7-9：将指标限制在默认命名空间

这可能看起来不太易读，但图表部分给出了一个合理的估计：发往网格的请求数量正在增加。我们向服务发送更多请求，以使图表上的变化可见，如图 7-10 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig10_HTML.jpg](img/483921_1_En_7_Fig10_HTML.jpg)

图 7-10：发往网格的请求数量的图表视图

可以使用如下查询过滤对单个服务的请求：

```
istio_requests_total{destination_service_namespace="default", destination_service_name="webservice"}
```

这些都是预定义的指标，对于大多数监控场景应该足够，但`Istio`也允许添加自定义指标。

### 自定义指标

`Istio Mixer`收集所有属性并将其注入`Prometheus`，但在某些场景下，需要重新计算指标才有意义。`Mixer`允许添加配置来实现这一点。如本章前面所述，可以配置实例和处理器，并添加规则以将指标添加到`Prometheus`。

我们创建一个场景，将对`webapp`服务的所有请求计数加倍。实例配置见代码清单 7-1。

```
apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
name: requestdouble
namespace: istio-system
spec:
compiledTemplate: metric
params:
value: "2"
dimensions:
source: source.workload.name | "unknown"
destination: destination.workload.name | "unknown"
```

代码清单 7-1：`Requestdouble-instance.yaml`配置

此配置简单地获取网格中的指标，并将每个指标重复`value`次，此处为 2 次。引入特定于此实例的两个新维度，这些维度将在代码清单 7-2 的处理器中进一步处理。

```
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
name: doublehandler
namespace: istio-system
spec:
compiledAdapter: prometheus
params:
metrics:
- name: doublerequest_count # Prometheus metric name
instance_name: requestdouble.instance.istio-system
kind: COUNTER
label_names:
- source
- destination
```

代码清单 7-2：`Requestdouble-handler.yaml`配置

上述配置简单地将指标从指定的`instance_name`推送到`Prometheus`。它还容纳了两个新维度，并将它们作为标签传播到`Prometheus`。连接处理器与实例的规则定义见代码清单 7-3。

```
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
name: requestdouble-prometheus
namespace: istio-system
spec:
actions:
- handler: doublehandler
instances: [ requestdouble ]
```

代码清单 7-3：`Requestdouble-rule.yaml`配置

这会将所有请求在`Prometheus`中记录两次。`Prometheus`中指标的输出如图 7-11 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig11_HTML.jpg](img/483921_1_En_7_Fig11_HTML.jpg)

图 7-11：在`istio_doublerequest_count`指标中所有请求被计数两次

让我们调整规则，使实例和处理器仅针对 web 服务连接。代码清单 7-4 展示了`match`的添加。

```
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
name: requestdouble-prometheus
namespace: istio-system
spec:
match: match(destination.service.name, "webservice")
actions:
- handler: doublehandler
instances: [ requestdouble ]
```

代码清单 7-4：`Requestdouble-rule.yaml`配置

现在，只有这一个服务的请求计数增加了，如图 7-12 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig12_HTML.jpg](img/483921_1_En_7_Fig12_HTML.jpg)

图 7-12：只有 web 服务的请求计数翻倍

现在，我们已成功收集到指标。虽然能够看到指标，但同时可视化多个不同指标变得困难。`Prometheus`支持`Grafana`来实现可视化。接下来让我们看看`Grafana`的实际应用。

## Grafana

`Grafana`是一个用于可视化、分析和监控指标的开源平台。它支持从多个来源导入数据，并允许在单一平台上进行分析。在我们的案例中，我们将仅限于使用从`Prometheus`捕获的数据。

`Grafana`可以看作是一个 UI 可视化工具，它使用来自`Prometheus`的数据，并在需要时发送警报。图 7-13 展示了从`Istio`流向`Grafana`的指标。让我们从设置`Grafana`以使用我们的`Prometheus`服务器开始。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig13_HTML.jpg](img/483921_1_En_7_Fig13_HTML.jpg)

图 7-13：数据从 Istio 流向 Grafana


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项，将给定的英文文本翻译成中文。


### 安装

与 Prometheus 类似，Grafana 也预配置了 Istio。我们在第 3 章中看到 Grafana 带有一个演示设置，并且我们还查看了 Grafana 仪表盘。在这里，我们将通过设置新的仪表盘和告警来使用 Grafana。

Istio Grafana 预配置为从网格内运行的 Prometheus 服务中获取数据。Grafana 的数据存储可以通过更改配置，从 SQLite 切换到 MySQL、Redis 或 Postgres。

可以使用带有自定义配置的 Helm Chart 来安装 Grafana。让我们通过 Helm Chart 设置一个单独的 Grafana 配置。

```
helm install --name grafana --tiller-namespace kube-system stable/grafana
```

可以在此处进行自定义配置，提供单独的数据库连接、凭据、告警管理等。Grafana 设置完成后，我们可以在 Grafana 中设置一个数据源。

让我们尝试访问网格中可用的默认 Grafana 仪表盘，如图 7-14 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig14_HTML.jpg](img/483921_1_En_7_Fig14_HTML.jpg)

**图 7-14** 访问网格中的 Grafana 仪表盘

Grafana 已可供我们访问并准备使用。让我们看一下这个仪表盘。

### Grafana 仪表盘

Grafana 有一组预配置的仪表盘，可以直接使用。直接访问 Istio 预配置的仪表盘以查看 Istio 网格的性能，如图 7-15 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig15_HTML.jpg](img/483921_1_En_7_Fig15_HTML.jpg)

**图 7-15** 预配置的 Istio 网格仪表盘

如前所述，此 Grafana 配置已预配置为从预配置的 Prometheus 数据源读取指标，如图 7-16 所示。也可以在 Grafana 中添加额外的数据源以创建新的仪表盘。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig16_HTML.jpg](img/483921_1_En_7_Fig16_HTML.jpg)

**图 7-16** Grafana 预配置的 Prometheus 数据源

让我们创建一个新的仪表盘来监控最近配置的 `RequestDouble` 指标。我们将创建一个可视化视图，显示对 `webapp-deployment-8` 的请求速率，如图 7-17 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig17_HTML.jpg](img/483921_1_En_7_Fig17_HTML.jpg)

**图 7-17** 用于监控请求速率的新仪表盘及图表

保存仪表盘将创建此特定目标上的请求速率视图。我们假设如果该服务超过三个请求的阈值，可能会受到影响。为了准备基础设施和团队，我们将设置告警，以便在达到阈值之前发出告警。

### Grafana 告警

Grafana 提供了一种简单的机制，在指标超过特定阈值时向利益相关者发出告警。让我们设置一个告警，当对 `webapp-deployment-v8` 的请求速率超过阈值 2.5 时触发。在开始之前，让我们设置告警通知渠道。Grafana 提供了相当多的渠道来发送通知。其中包括：

-   HipChat
-   OpsGenie
-   Sensu
-   Threema Gateway
-   Prometheus Alertmanager
-   Discord, Email
-   VictorOps
-   Google Hangouts Chat
-   Kafka REST Proxy
-   LINE
-   Pushover
-   Webhook
-   钉钉
-   PagerDuty
-   Slack
-   Microsoft Teams
-   Telegram

让我们以设置 webhook 为例。我们将向此链接推送告警：

```
https://jsonblob.com/api/jsonBlob/0d0ef717-d0a0-11e9-8538-43dbd386b327
```

请参考图 7-18，了解如何在 Grafana 上添加 webhook。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig18_HTML.jpg](img/483921_1_En_7_Fig18_HTML.jpg)

**图 7-18** 添加新的 webhook 渠道

任何发送的通知都可以通过之前共享的链接查看。现在让我们设置一个告警。编辑我们在上一步创建的面板，如图 7-19 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig19_HTML.jpg](img/483921_1_En_7_Fig19_HTML.jpg)

**图 7-19** 编辑 `RequestDouble` 速率面板

访问“告警”选项卡，并设置一个当请求阈值超过 2.5 个请求时触发的告警，如图 7-20 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig20_HTML.jpg](img/483921_1_En_7_Fig20_HTML.jpg)

**图 7-20** 根据条件创建包含自定义消息的告警

让我们使用 `siege` 对前端服务发起多个请求。

```
siege -c40 -r10 "http://192.168.99.160:31380"
```

几秒钟内，Grafana 就会显示告警，如图 7-21 所示。

![../images/483921_1_En_7_Chapter/483921_1_En_7_Fig21_HTML.jpg](img/483921_1_En_7_Fig21_HTML.jpg)

**图 7-21** `RequestDouble` 仪表盘显示阈值被超过

webhook 会收到包含详细信息的响应，如代码清单 7-5 所示。

```
{
  "evalMatches": [
    {
      "value": 107.19741952834556,
      "metric": "{destination=\"webapp-deployment-8\", instance=\"172.17.0.6:42422\", job=\"istio-mesh\", source=\"frontend-deployment\"}",
      "tags": {
        "destination": "webapp-deployment-8",
        "instance": "172.17.0.6:42422",
        "job": "istio-mesh",
        "source": "frontend-deployment"
      }
    }
  ],
  "message": "Requests threshold of web-deployment-8 reaching threshold, action required",
  "ruleId": 1,
  "ruleName": "RequestDouble Rate alert",
  "ruleUrl": "http://localhost:3000/d/hpc70ncWk/requestdouble-dashboard?fullscreen\u0026edit\u0026tab=alert\u0026panelId=2\u0026orgId=1",
  "state": "alerting",
  "title": "[Alerting] RequestDouble Rate alert"
}
```

**代码清单 7-5** 在 webhook 上收到的响应

### 本章小结

在本章中，我们介绍了使用 Prometheus 进行监控以及如何设置自定义指标。我们初步了解了 PromQL 如何帮助过滤数据，但它仍一次只显示一个指标。我们将 Grafana 与 Prometheus 集成，并创建了一个可视化多个指标的新仪表盘。我们配置了 Grafana 中的告警，并集成了发送这些告警的渠道。在下一章中，我们将处理从分布式服务收集日志以及跟踪调用，以分析系统中的任何挑战。

