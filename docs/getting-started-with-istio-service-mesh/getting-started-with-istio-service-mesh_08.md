# 8. 日志与跟踪

在上一章中，我们使用了 Istio 提供的一些可观测性功能。我们能够捕获应用程序指标，但指标只是可观测性的一个维度。可观测性是关于在所有可能的维度上收集数据。在应用程序中断期间，查看可观测性的各个方面有助于开发人员理解应用程序行为，以便进行事件分析。有许多工具可以帮助实现这一目标。然而，了解添加一种行为所需的成本非常重要。运维团队应该能够配置他们选择的工具，而无需开发人员的参与。在本章中，我们将看到如何无缝地捕获其他行为，例如请求跟踪和应用程序日志。我们还将使用 Istio 的即插即用模型，该模型为捕获额外的应用程序行为提供了统一的机制。



## 分布式追踪

在微服务应用中，一个请求通常由集群中部署的多个应用共同处理。分布式追踪是指跨不同应用跟踪请求流转的过程。追踪通常通过显示某一时刻的请求、响应和延迟来描述应用行为。运维团队常用追踪来确定哪些服务导致应用性能问题。目前有许多分布式追踪解决方案，例如 Zipkin、Jagger、Skywalking 等。Istio 服务网格可与所有这些方案协同工作。追踪数据通常由 Envoy 代理生成，随后发送至追踪后端。

分布式追踪依赖一组额外的 HTTP 标头，这些标头被广泛称为 b3 请求标头。这些标头构建用于标识父请求的请求上下文，并在系统间传播。Envoy 代理可为每个出站请求生成这些标头。但对于每个入站请求，这些标头必须传播至子请求。若未正确执行此操作，Envoy 将生成新标头，导致跨度之间无法关联。

综上所述，必须将以下标头集合从入站请求传播至所有出站子请求：

- `x-request-id`
- `x-b3-traceid`
- `x-b3-spanid`
- `x-b3-parentspanid`
- `x-b3-sampled`
- `x-b3-flags`

存在特定于语言的 OpenTracing 库可帮助实现所需的标头传播。OpenTracing 的详细内容超出本书范围，请参考前述库以了解更多信息。

在继续之前，我们需要向 Kubernetes 集群部署一个追踪应用。本章将使用 Jagger——Uber 开发的开源分布式追踪应用。Jagger 基于 Dapper 和 OpenZipkin 提出的概念构建。为满足需求，我们将使用 Jagger 运算符 (`https://github.com/jaegertracing/jaeger-operator`) 部署 Jagger。Kubernetes 具有运算符扩展，可用于在 Kubernetes 集群上打包和部署应用。首先，需通过执行以下命令安装 Jagger 运算符：

```
$ git clone https://github.com/jaegertracing/jaeger-operator.git
$ kubectl create namespace observability
namespace/observability created
$ kubectl create -f jaeger-operator/deploy/crds/jaegertracing_v1_jaeger_crd.yaml
serviceaccount/jaeger-operator created
$ kubectl create -f jaeger-operator/deploy/service_account.yaml
serviceaccount/jaeger-operator created
$ kubectl create -f jaeger-operator/deploy/role.yaml
clusterrole.rbac.authorization.k8s.io/jaeger-operator created
$ kubectl create -f jaeger-operator/deploy/role_binding.yaml
clusterrolebinding.rbac.authorization.k8s.io/jaeger-operator created
$ kubectl create -f jaeger-operator/deploy/operator.yaml
deployment.apps/jaeger-operator created
```

这些执行的命令将运算符部署在 `observability` 命名空间中。有关 Kubernetes 运算符的详细信息超出本书范围，请参考 Kubernetes 文档了解更多。

我们可以按如下方式验证运算符：

```
$ kubectl get all -n observability
NAME                                  READY   STATUS    RESTARTS   AGE
pod/jaeger-operator-5574c4fb9-4vn5q   1/1     Running   0          2m4s
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/jaeger-operator   1/1     1            1           2m4s
NAME                                        DESIRED   CURRENT   READY   AGE
replicaset.apps/jaeger-operator-5574c4fb9   1         1         1       2m4s
```

Jagger 运算符现已可用于我们的 Kubernetes 集群，用于部署 Jagger 实例。我们将部署最简单的配置，即配置了内存存储的默认 AllInOne Jagger 包。"all-in-one" 镜像在单个 Pod 中部署了代理、收集器、查询、摄取器和 Jaeger UI。可通过以下配置实现：

```
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
name: simplest
```

使用以下命令将此配置应用于 Kubernetes 集群：

```
$kubectl apply -f jagger.yaml
```

现在检查 Jagger 安装是否正常运行。首先可检查集群中已部署的服务，如下所示：

`$kubectl get all`

```
NAME                                         READY   STATUS              RESTARTS   AGE
pod/frontend-deployment-c9c975b4-p8z2t       2/2     Running             38         35d
pod/simplest-56c7bd47bf-z7cnx                0/1     ContainerCreating   0          16s
pod/webapp-deployment-6.2-654c5fd8f9-mrc22   2/2     Running             140        43d
NAME                                 TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)                                  AGE
service/simplest-agent               ClusterIP  None                   5775/TCP,5778/TCP,6831/TCP,6832/TCP      16s
service/simplest-collector           ClusterIP  10.152.183.169         9411/TCP,14250/TCP,14267/TCP,14268/TCP   16s
service/simplest-collector-headless  ClusterIP  None                   9411/TCP,14250/TCP,14267/TCP,14268/TCP   17s
service/simplest-query               ClusterIP  10.152.183.25          16686/TCP                                16s
```

可以看到所有部署的组件都在运行。现在通过查找 `simplest-query` 服务的 NodePort 地址打开 UI。见图 8-1。

![../images/483921_1_En_8_Chapter/483921_1_En_8_Fig1_HTML.jpg](img/483921_1_En_8_Fig1_HTML.jpg)

图 8-1

Jagger UI

我们仅使用内存模式部署了 Jagger，这足以用于测试目的。Jagger 提供了生产环境部署配置选项（带持久化存储），请参考 Jagger 文档了解更多。

Jagger 就绪后，需要让 Istio 服务网格引用它。有几种方法可实现：

- 如果正在安装服务网格，可在变量 `global.tracer.zipkin.address=jagger-FQDN:16686` 中提供 Jagger 地址。
- 在现有安装中，需要编辑配置并指定 `trace_zipkin_url` 变量。使用以下命令编辑配置：

```
$ kubectl -n istio-system edit deployment istio-telemetry
```

现在基础设施已正确配置。接下来需要指示边车开始生成追踪数据。Envoy 代理可配置为对收到的部分请求进行采样。可通过以下方式之一实现：

- 在 Istio 安装时设置 `pilot.traceSampling` 变量。
- 使用以下命令为现有安装设置 `PILOT_TRACE_SAMPLING` 变量：

```
$ kubectl -n istio-system edit deploy istio-pilot
```

此后，Envoy 将生成请求跨度并发送至 Jagger 服务器。我们可以通过向前端 Java 应用发送请求来验证：

```
$ for i in {1..500}; do  curl http://10.152.183.230/;echo "; done
```

现在查看 Jagger UI 并搜索之前执行的请求。所有请求都将包含前端和 Web 应用应用的跨度。见图 8-2。

![../images/483921_1_En_8_Chapter/483921_1_En_8_Fig2_HTML.jpg](img/483921_1_En_8_Fig2_HTML.jpg)

图 8-2

Jagger 追踪

如图 8-2 所示，Jagger 提供了所有已执行请求的直方图，显示了处理请求时的耗时以及所调用的应用。我们可以点击单个追踪，详细查看各应用延迟和时间线。



## 应用程序日志

Istio 并不提供任何对我们 Kubernetes 集群中运行的应用所生成日志的管理支持。这在大型部署中是一个巨大挑战，因为每个应用生成的日志都保留在其运行的容器中。让我们回顾一下第 3 章中开发的示例。我们创建了一个 Java 前端应用和一个 Python 后端 Web 服务。我们在集群中部署了两个后端实例和一个前端应用实例。我们可以向前端发起请求，这些请求会调用后端。要调试行为，我们需要查看应用日志。这可以通过对每个容器执行以下命令进行日志查找来实现：

```
$ kubectl logs pod/frontend-deployment-c9c975b4-p8z2t -c frontend
2019-08-26 13:52:42.032  INFO 1 --- [           main] istio.IstioFrontendApplication           : Starting IstioFrontendApplication v0.0.1-SNAPSHOT on frontend-deployment-c9c975b4-p8z2t with PID 1 (/app.war started by root in /)
2019-08-26 13:52:42.039  INFO 1 --- [           main] istio.IstioFrontendApplication           : No active profile set, falling back to default profiles: default
2019-08-26 13:53:01.243  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2019-08-26 13:53:01.471  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2019-08-26 13:53:01.471  INFO 1 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.19]
```

这种方法相当繁琐且容易出错，因为我们需要逐个查找每个容器。此外，随着容器的重启，应用日志中的信息也会丢失。日志包含了系统最详尽的状态信息，团队必须能够引用日志来跟踪、验证和诊断应用的状态。因此，我们可以说，应用日志的处理方式还不够好，我们需要一个更好的解决方案。

除了应用日志，应用还可以创建访问日志。传统上，我们在前端代理（例如 Apache HTTP 服务器）中会看到它创建 `access.log` 文件。这些日志包含了应用接收到的请求及其对应的响应。这是非常有用的信息。现在，如果我们看看 Istio 服务网格，所有请求都通过 Envoy 边车路由。因此，边车会跟踪它接收到的请求-响应信息。我们可以配置 Envoy 代理来打印这些日志或创建一个日志文件。但这并没有帮助，因为容器重启后所有信息都会丢失。

Kubernetes 描述了一种集群级日志记录方法，该方法利用像 ELK、Splunk、Stackdriver 等日志后端应用。这种方法利用了服务网格所使用的边车模式。应用日志的完整解决方案如下所示：

![../images/483921_1_En_8_Chapter/483921_1_En_8_Fig3_HTML.jpg](img/483921_1_En_8_Fig3_HTML.jpg)

图 8-3

Kubernetes 日志记录

*   部署在集群中的应用需要将日志写入文件。日志文件创建在由 `volume-mount` 指定的位置。
*   我们运行第二个容器，该容器挂载了导出的卷。这些容器将运行一个 `fluentd` 进程来执行日志解析。
*   然后，边车容器读取日志并将其发送到相应的后端。参见图 8-3。

查看上述解决方案，我们前端应用的配置如下：

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: frontend-deployment
###############   省略以示简洁
containers:
- name: frontend
image: frontend-app:1.0
imagePullPolicy: Never
env:
- name: LOG_PATH
value: /var/log
volumeMounts:
- name: varlog
mountPath: /var/log
###############   省略以示简洁
- name: log-agent
image: k8s.gcr.io/fluentd-gcp:1.30
env:
- name: FLUENTD_ARGS
value: -c /etc/fluentd-config/fluentd.conf
volumeMounts:
- name: varlog
mountPath: /var/log
- name: config-volume
mountPath: /etc/fluentd-config
###############   省略以示简洁
```

在上面的代码中，我们完成了以下工作：

*   我们将 `/var/log` 卷添加到了前端的 Spring Boot 容器中。该路径已导出到 `LOG_PATH` 变量。该变量指示 Spring Boot 在 `/var/log` 路径下创建 `spring.log` 文件。
*   接着，在我们的 Pod 中有一个日志代理（log-agent）容器。该容器使用配置文件 `/etc/fluentd-config/fluentd.conf` 运行 `fluentd` 进程。

下面的 `fluentd.conf` 文件读取我们应用生成的日志，并将它们发送到 ELK 聚合器：

```
type tail
format /^\[[^ ]* (?[^\]]*)\] \[(?[^\]]*)\] (?.*)$/
time_format %b %d %H:%M:%S %Y
path /var/log/spring.log
pos_file /var/log/agent/spring.log.pos
tag hostname.system

type forward
...

```

在应用上述配置之前，我们需要部署 `fluentd` 聚合器。这可以通过使用 Kubernetes 操作器来完成。配置 `fluentd` 的细节超出了本书的范围。更多详情请参考 [`https://github.com/vmware/kube-fluentd-operator`](https://github.com/vmware/kube-fluentd-operator)。

最后，我们需要设置 `fluentd` 聚合器。`fluentd` 聚合器需要将数据发送到 ELK 堆栈。它需要使用以下示例配置运行：

```
type elasticsearch
log_level info
host elasticsearch
port 9200
logstash_format true
buffer_chunk_limit 2M
buffer_queue_limit 8
flush_interval 5s
num_threads 2

```

如果之前的配置生效，我们将在 ELK 堆栈中看到应用日志。下一步是将 Istio 生成的访问日志发送到 ELK 实例。在下一节中，我们将介绍 Mixer 扩展，它可以用来发送所需的日志。



## Mixer

Istio 通过可扩展的 Mixer 子系统捕获所有遥测数据。该子系统非常灵活，允许针对不同的监控和告警系统采用即插即用的方式。这种抽象使得运维团队无需修改任何代码即可改变应用的监控方式。Istio Mixer 部署时附带多个适配器。每个适配器都会将所需数据提交到监控系统，例如 Prometheus、StatsD 等。Envoy 边车代理会为每个请求调用 Mixer，从而通过适配器捕获所有数据。由于 Envoy 会为其收到的每个请求调用 Mixer，因此将 Mixer 组件嵌入边车代理似乎是合乎逻辑的做法。但是，将 Mixer 作为独立组件的方法具有以下优点：

-   Mixer 是 Istio 内置的组件，因此更符合 Istio 的设计原则。另一方面，Envoy 是 Lyft 开发的代理服务。这种本质上的差异使得 Mixer 对整个架构更具可扩展性。
-   这种方法使系统更具容错性。Mixer 有许多外部依赖，因此更容易出现网络故障。另一方面，Envoy 无法容忍故障。即使 Mixer 的依赖不可用，它也必须继续运行。
-   将 Mixer 和 Envoy 作为独立组件的方法使整个生态系统更加安全。Mixer 与各种外部系统集成，因此可能存在许多安全漏洞。但这些问题会被限制在 Mixer 层面。每个 Envoy 实例都可以配置为具有非常狭窄的交互范围，从而限制了潜在攻击的影响。
-   Istio 为每个实例都部署了一个边车代理，因此边车代理必须尽可能轻量。将所有第三方适配与边车代理分离，使得边车代理更加敏捷。

Mixer 使 Istio 系统更加灵活，但也增加了系统的复杂性。目前，Mixer 支持以下三种用例：

-   前置条件检查
-   配额管理，例如 API 限制
-   遥测报告，例如日志和请求

Istio 提供了多种可与 Mixer 配置的适配器。我们可以尝试扩展上一节中的日志记录示例。我们已经能够将应用日志发送到 ELK 实例。现在我们需要发送访问日志。接下来，让我们尝试使用 Mixer 实现这一点。在继续之前，请执行以下命令以获取可用适配器的列表：

```
$ kubectl get crd -listio=mixer-adapter
NAME                              CREATED AT
adapters.config.istio.io          2019-07-14T07:46:10Z
bypasses.config.istio.io          2019-07-14T07:45:59Z
circonuses.config.istio.io        2019-07-14T07:45:59Z
deniers.config.istio.io           2019-07-14T07:46:00Z
fluentds.config.istio.io          2019-07-14T07:46:00Z
Kubernetes envs.config.istio.io   2019-07-14T07:46:00Z
listcheckers.config.istio.io      2019-07-14T07:46:00Z
memquotas.config.istio.io         2019-07-14T07:46:01Z
noops.config.istio.io             2019-07-14T07:46:01Z
opas.config.istio.io              2019-07-14T07:46:02Z
prometheuses.config.istio.io      2019-07-14T07:46:02Z
rbacs.config.istio.io             2019-07-14T07:46:03Z
redisquotas.config.istio.io       2019-07-14T07:46:03Z
servicecontrols.config.istio.io   2019-07-14T07:46:04Z
signalfxs.config.istio.io         2019-07-14T07:46:04Z
solarwindses.config.istio.io      2019-07-14T07:46:04Z
stackdrivers.config.istio.io      2019-07-14T07:46:05Z
statsds.config.istio.io           2019-07-14T07:46:05Z
stdios.config.istio.io            2019-07-14T07:46:05Z
```

Istio 1.2 附带了一套丰富的适配器，如 Zipkin、StatsD、Stackdriver、CloudWatch 等。完整的适配器列表可访问 [`https://istio.io/docs/reference/config/policy-and-telemetry/adapters/`](https://istio.io/docs/reference/config/policy-and-telemetry/adapters/) 查看。

现在我们知道了有多种可用的适配器，我们将尝试为我们的应用配置它们。每个可用的适配器都可以使用图 8-4 所示的组件进行配置。

![../images/483921_1_En_8_Chapter/483921_1_En_8_Fig4_HTML.jpg](img/483921_1_En_8_Fig4_HTML.jpg)

**图 8-4** 适配器组件

### Handler

Handler 描述了如何调用适配器。它提供了必要的选项，可用于配置关联适配器的行为。可用的 Handler 列表取决于服务网格中部署的适配器。此外，我们需要查阅适配器文档以了解有哪些可用的配置选项。以 `fluentds.config.istio.io` 适配器为例。该适配器用于将访问日志发送到 `fluentd` 聚合器守护进程。

```
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
name: fluentdhandler
namespace: istio-system
spec:
compiledAdapter: fluentd
params:
address: "fluentd-aggregator-host:port"
```

请注意，我们尚未描述日志格式，而我们在应用日志中做了这件事。



### 实例

实例定义了我们需要为某个请求捕获哪些数据。这些数据以一组属性的形式表示，每个属性包含名称和类型，其中类型定义了该属性所持有的数据种类。因此，我们可以说一个属性描述了请求的单一特性。例如，一个属性可用于指定 HTTP 响应码或各个 HTTP 头部。对于每个请求，`Envoy` 边车会将相关属性发送给 `Mixer` 子系统。`Envoy` 边车通过使用可用的环境/请求/响应值来生成这些属性。

`Istio` 拥有一组所有请求都通用的标准属性。这些属性的列表可在 [`https://istio.io/docs/reference/config/policy-and-telemetry/attribute-vocabulary/`](https://istio.io/docs/reference/config/policy-and-telemetry/attribute-vocabulary/) 查看。

适配器无法理解任意类型的数据。适配器能理解的数据被编译到四个模板中。每个模板包含一组该适配器可以捕获的属性。每个适配器都有一个可用于发送数据的模板列表。因此，实例可以定义为从边车发送的属性到关联适配器模板的映射。以下命令显示了可用的模板列表：

```
$ kubectl get crd -listio=mixer-instance
NAME                                    CREATED AT
apikeys.config.istio.io                 2019-07-14T07:46:06Z
authorizations.config.istio.io          2019-07-14T07:46:06Z
checknothings.config.istio.io           2019-07-14T07:46:06Z
edges.config.istio.io                   2019-07-14T07:46:07Z
instances.config.istio.io               2019-07-14T07:46:11Z
Kubernetes es.config.istio.io            2019-07-14T07:46:06Z
listentries.config.istio.io             2019-07-14T07:46:07Z
logentries.config.istio.io              2019-07-14T07:46:07Z
metrics.config.istio.io                 2019-07-14T07:46:08Z
quotas.config.istio.io                  2019-07-14T07:46:08Z
reportnothings.config.istio.io          2019-07-14T07:46:08Z
servicecontrolreports.config.istio.io   2019-07-14T07:46:08Z
tracespans.config.istio.io              2019-07-14T07:46:09Z
```

我们可以使用以下命令，根据之前的模板来确定现有的实例：

```
$ kubectl get logentries.config.istio.io --all-namespaces
NAMESPACE      NAME           AGE
istio-system   accesslog      41d
istio-system   tcpaccesslog   41d
我们可以查看 accesslog 的定义，了解它捕获了哪些细节：
$ kubectl get logentries.config.istio.io accesslog -n istio-system -o yaml
apiVersion: config.istio.io/v1alpha2
kind: logentry
metadata:
// 为简洁起见，已省略
spec:
monitored_resource_type: '"global"'
severity: '"Info"'
timestamp: request.time
variables:
apiClaims: request.auth.raw_claims | ""
apiKey: request.api_key | request.headers["x-api-key"] | ""
.......
destinationApp: destination.labels["app"] | ""
destinationIp: destination.ip | ip("0.0.0.0")
destinationName: destination.name | ""
latency: response.duration | "0ms"
method: request.method | ""
protocol: request.scheme | context.protocol | "http"
receivedBytes: request.total_size | 0
// 为简洁起见，已省略
```

前面的日志条目捕获了完整的请求-响应属性集。该模板还为缺失的属性分配了默认值。前面的条目是一个预编译的实例。但如果该实例不可用，我们可以使用以下 YAML 配置来添加一个实例：

```
apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
name: myaccesslog
namespace: istio-system
spec:
compiledTemplate: logentry
params:
severity: '"info"'
timestamp: request.time
variables:
source: source.labels["app"] | source.workload.name | "unknown"
user: source.user | "unknown"
destination: destination.labels["app"] | destination.workload.name | "unknown"
responseCode: response.code | 0
responseSize: response.size | 0
latency: response.duration | "0ms"
monitored_resource_type: '"UNSPECIFIED"'
```

## 规则

规则将已部署的处理程序与已部署的实例关联起来。它会在调用相关实例之前，针对指定条件匹配请求。规则必须指定处理程序和实例的完整限定名称。如果所有内容都部署在同一个命名空间中，则规则可以使用短名称。以下规则将 `accesslog` 和 `myaccesslog` 日志发送到之前创建的 `fluentd` 处理程序：

```
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
name: fluentdrule
namespace: istio-system
spec:
match: "true"
actions:
- handler: fluentdhandler
instances: [ myaccesslog, accesslog ]
```

现在，我们可以使用以下命令来部署所有这些组件：

```
$ kubectl apply -f fluentd-adapter.yaml
```

接下来，让我们使用 `curl` 命令访问我们的服务。这将生成日志并将其发送到 ELK 实例。让我们通过在 Kibana 中执行查询来验证这一点。

前面的例子只是一个简单的入门示例。`Istio` 还可以扩展到其他用例。

*   使用 `StatsD` 构建统计信息并将其发送到 Icinga/Nagios
*   验证类似配额 API 的限制

### 总结

在本章中，我们研究了 `Istio` 提供的可观测性特性。我们从捕获请求追踪开始，以确定应用程序性能。`Istio` 允许我们使用自己选择的追踪解决方案。接下来，我们想要捕获应用程序级别的日志。我们意识到 `Istio` 并不提供应用程序日志记录的解决方案。不过，我们可以扩展我们的 Kubernetes 集群，为其部署的应用程序提供一个日志记录解决方案。该解决方案需要在不增加额外开发工作的情况下运行。为此，我们部署了一个 ELK 实例，并使用 Sidecar 模式路由应用程序日志。下一个目标是扩展日志记录解决方案，使其包含由 `Istio` 生成的日志。在此过程中，我们使用了 `Mixer` 组件来启用边车日志的接收。总而言之，我们使用了 `Istio` 的扩展性特性，该特性可用于使其与第三方系统对接。

