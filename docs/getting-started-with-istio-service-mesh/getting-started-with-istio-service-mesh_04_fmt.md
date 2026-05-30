# 4. Istio VirtualService

在上一章中，我们详细讨论了 Istio 架构。我们使用控制平面来配置数据平面。两个组件之间的解耦允许它们独立运行，从而改进了故障处理。该架构使得集中式运维团队能够使用通用规则配置基础设施。Istio 针对不同目的提供了不同类型的规则。在本章中，我们将演示如何使用 Istio 的流量管理规则。具体来说，我们将采用一个现有的 Kubernetes 服务，并通过它来路由流量。

## 请求路由

在本章中，我们将从第 1 章开始逐步开发我们的应用程序，因此让我们先回顾一下到目前为止所做的工作。在第 1 章中，我们开发了一个多语言应用程序并将其部署到 Kubernetes 集群。该应用程序有一个基于 Java 的前端和一个基于 Python 的后端。这两个应用程序都部署在同一个 Kubernetes 命名空间中。Web 应用通过以下配置进行部署：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment
  labels:
    app: webapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: web-app:4.0
        imagePullPolicy: Never
        ports:
        - containerPort: 5000

apiVersion: v1
kind: Service
metadata:
  name: webservice
spec:
  selector:
    app: webapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5000
```

此配置在 Kubernetes 集群中创建了一个 Pod 和一个服务。部署前端 Java 应用程序时也使用了类似的配置。由于这两个应用程序属于同一命名空间，它们可以通过 DNS 名称相互引用。类似地，不同命名空间中的服务可以通过完全限定的服务名称相互引用。

到目前为止，我们一直在用新版本更新 Kubernetes 部署。因此，我们的应用程序始终只有一个版本。但这是一种边缘用例，不符合常规的 Kubernetes 部署。实际上，Kubernetes 集群通常会运行同一应用程序的多个版本。这有助于我们满足不同的用例，例如应用程序发布、A/B 测试等。但是，一旦部署的应用程序有多个版本，我们就会遇到各种请求处理问题。

在扩展我们的示例时，我们需要在应用程序响应中添加一个版本标识符。这可以通过在响应头中添加版本信息，或者在响应中添加版本前缀来实现。让我们修改 Python 应用程序，在其欢迎消息前加上版本前缀（这样很容易识别）。

```python
app = Flask(__name__)
@app.route("/")
def main():
    currentDT = datetime.datetime.now()
    return "[{}]Welcome user! current time is {} ".format(os.environ['VERSION'],str(currentDT))
### 为简洁起见已删除
```

现在我们需要通过我们 Dockerfile 设置 `VERSION` 环境变量。

```dockerfile
FROM python:3.7-alpine
COPY ./requirement.txt /app/requirement.txt
WORKDIR /app
RUN pip install -r requirement.txt
COPY . /app
ENTRYPOINT [ "python" ]
ARG ver=NA
ENV VERSION=$ver
CMD [ "app.py" ]
```

为了验证之前的行为，我们需要将应用程序的几个版本部署到我们的集群。因此，首先使用以下命令行构建不同版本的 Docker 镜像：

```bash
$docker build . -t web-app:6.0 --build-arg ver=6.0
$docker build . -t web-app:6.1 --build-arg ver=6.1
$docker build . -t web-app:6.2 --build-arg ver=6.2
```

现在将前面所有版本部署到 Kubernetes 集群。这是通过使用之前讨论过的 `webapp-deployment` 命令，并指定不同的 Docker 镜像来完成的。此外，`webapp` Kubernetes 服务配置了选择器 `app: webapp`。这将选择所有匹配这些属性的 Pod，并将请求路由到其中一个。如果我们请求 `webapp` 服务，会得到所有版本服务的响应。

图 4-1 展示了在 Kubernetes 中运行的 Web 应用的多个版本。我们来查找一下 `http://10.152.183.146/`，这是前端服务。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig1_HTML.jpg](img/483921_1_En_4_Fig1_HTML.jpg)

图 4-1

Kubernetes 部署的服务

图 4-2、图 4-3 和图 4-4 显示了响应。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig4_HTML.jpg](img/483921_1_En_4_Fig4_HTML.jpg)

图 4-4

来自 6.0 版本的响应

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig3_HTML.jpg](img/483921_1_En_4_Fig3_HTML.jpg)

图 4-3

来自 6.2 版本的响应

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig2_HTML.jpg](img/483921_1_En_4_Fig2_HTML.jpg)

图 4-2

来自 6.1 版本的响应

在本章的其余部分，我们将为所需版本配置 Istio 请求路由规则。Istio 可以很好地处理 TCP 和 HTTP 服务。Istio 还支持使用 L4 和 L7 属性进行请求路由。

### Kubernetes 实践

在配置 Istio 请求路由之前，我们需要确保 Kubernetes 集群遵循下面列出的实践。如果有服务不满足这些要求，那么对这些服务的调用将不受 Istio 管理。此类请求将由 Kubernetes 组件处理。

#### 命名服务端口

Istio 路由要求 Kubernetes 服务中定义的端口名称采用 `<协议>[<-后缀>]` 格式。以下是 Istio 支持的协议：

* `http`

* `http2`

* `https`

* `grpc`

* `mysql`

* `mongo`

* `redis`

* `tcp`

* `tls`

* `udp`

在我们的示例中，我们必须将 Web 服务的端口命名为 `http-webapp` 或 `http`。不同的服务可以对其端口使用相同的名称，但同一个服务不能对不同端口使用相同的名称。需要注意的是，这是 Istio 遵循的命名约定，不会为 Kubernetes 规范添加任何额外的协议值。因此，让我们用以下配置更新 Web 服务：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webservice
spec:
  selector:
    app: webapp
  ports:
  - name: http-webservice
    protocol: TCP
    port: 80
    targetPort: 5000
```

在前面的配置中，我们添加了一个 `name` 属性，其值为 `http-webservice`。使用以下命令应用前面的配置：

```bash
$kubectl apply -f ../config/webservice.yaml
```

#### 带版本标签的 Pod

Istio 将根据应用程序版本进行路由。为了选择某个版本的节点，必须相应地为其添加标签。因此，我们所有的部署和 Pod 都必须应用 `app` 和 `version` 标签。Istio 还在指标和遥测数据收集中使用这些标签。现在让我们为 Web 服务添加标签。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment-6.2
  labels:
    app: webapp
    version: v6.2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
        version: v6.2
    spec:
      containers:
### 为简洁起见已删除
```

在前面的配置中，我们在部署和模板中添加了`version: v6.2`。Kubernetes 标签仅支持字符串值；因此，我们的应用程序版本被定义为`v6.2`。最后，使用以下命令应用前面的配置：

```
$kubectl apply -f ../config/webapp-deployent.yaml
```

### 声明 Pod 端口

仅当 Pod 暴露的端口在部署模板中声明时，Istio 路由才能生效。端口可以在部署模板中以列表形式声明为`containerPort`字段。根据 Kubernetes 文档，`containerPort`字段仅用于信息目的。容器可以在`0.0.0.0`上运行一个监听服务并指定端口。该端口将对集群中的所有容器可访问。如果 Istio 路由应用于未包含在部署模板中的端口，则会被绕过。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: webapp-deployment-6.2
### 为简洁起见已删除
containers:
- name: webapp
image: web-app:6.0
imagePullPolicy: Never
ports:
- containerPort: 5000
readinessProbe:
httpGet:
path: /health
port: 5000
initialDelaySeconds: 40
```

在上述配置中，我们声明了`5000`作为容器暴露的端口。使用以下命令应用上述配置：

```
$kubectl apply -f ../config/webapp-deployent.yaml
```

到目前为止，我们已经了解了 Istio 路由的先决条件。在配置它之前，让我们先理解它的工作原理。请求路由在服务网格中使用`VirtualService`和`DestinationRule`组件进行配置。图 4-5 描述了各个参与组件之间的交互。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig5_HTML.jpg](img/483921_1_En_4_Fig5_HTML.jpg)

图 4-5

目标解析

如图 4-5 所示，涉及以下交互：

1.  服务 X 尝试使用完全限定域名连接到服务 Y。

2.  虚拟服务查找服务 Y 的 FQDN，以确定是否需要处理它。

3.  如果需要，则匹配`DestinationRule`以确定最终的 Kubernetes 服务。

4.  最后，将调用转发到所需的服务 Y。

## 目标规则

`DestinationRule`将请求的目标位置解析为 Kubernetes 集群中的网络地址。在上一节中，您了解到 Istio 规定版本号作为 Pod 标签的一部分。然后可以在`DestinationRule`中匹配这些标签，以定义基于版本的服务子集来处理请求。现在让我们为我们的 Web 服务配置一些目标规则。

```
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
name: webapp-destination
spec:
host: webservice
subsets:
- name: v1
labels:
version: v6.2
```

上述定义的规则配置了一个简单的目标规则`v1`。使用`host: webservice`来选择配置了 Web 服务 Kubernetes 服务的 Pod。然后，它从这些节点集合中选择匹配`version: v6.2`标签的节点来定义子集`v1`。我们可以使用以下命令创建该规则：

```
$kubectl create -f ../config/webapp-destinationrules.yaml
```

之后，使用以下命令验证创建的目标规则，如图 4-6 所示：

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig6_HTML.jpg](img/483921_1_En_4_Fig6_HTML.jpg)

图 4-6

目标规则

```
$istioctl get destinationrules:
```

在上述配置中，`subsets`部分可用于定义多个命名的子集。然后，每个子集可以配置各种`VirtualService`组件。

```
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
name: webapp-destination
spec:
host: webservice
subsets:
- name: v1
labels:
version: v6.2
- name: v0
labels:
version: v6.0
```

使用以下命令更新规则，然后使用`istioctl`进行验证（见图 4-7）：

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig7_HTML.png](img/483921_1_En_4_Fig7_HTML.png)

图 4-7

多个目标规则

```
$kubectl apply -f ../config/webapp-destinationrules.yaml
```

`DestinationRule`组件应由服务所有者配置。服务所有者不仅可以创建不同的子集，还可以为每个子集定义`connectionPool`、负载均衡和异常检测属性。这些设置确定了消费者服务如何连接到各个相应的节点。

## 连接池

毋庸置疑，池化连接具有优势。在启用了 TLS 握手的情况下，每个新连接的成本相对较高。传统上，我们会在消费者应用程序中添加各种连接池驱动程序。但 Istio 提供了开箱即用的连接池支持。`connectionPool`配置决定了消费者服务如何连接到这个提供者服务。这些设置必须由服务所有者进行微调。连接池设置适用于消费者服务的每个主机。

Istio 连接池支持`keepAlive` TCP 方法。因此，我们不仅可以使用连接池，还可以重用未使用的连接。这些设置有一组独立的属性来配置 HTTP 和 TCP 连接池。这些属性使我们能够微调 HTTP 连接的重用。以下是最重要的属性。我们不会涵盖所有属性；请参阅 Istio 文档以了解更多信息。

*   `maxConnections`：此设置定义了到该服务的连接数的上限。默认值为 1024。此设置适用于 TCP 和 HTTPv1.0 服务。

*   `connectionTimeout`：此设置定义了 TCP 连接超时时间。

*   `Http2MaxRequets`：此设置适用于 HTTPv2.0。在 HTTP 2.0 中，我们建立一个单一连接并重用于多个请求。该设置定义了在一个连接上可以执行的请求数量的上限。

*   `Http1MaxPendingRequests`：此设置定义了在一个连接上挂起的 HTTP 请求数量的上限。此设置也适用于 HTTPv2.0/GRPC 服务。

我们可以为每个定义的子集配置`connectionPool`属性。

```
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
name: webapp-destination
spec:
host: webservice
subsets:
- name: v0
labels:
version: v6.0
trafficPolicy:
connectionPool:
tcp:
maxConnections: 100
connectTimeout: 30ms
tcpKeepalive:
time: 7200s
interval: 75s
```

在前面的代码中，我们为服务的`v6.0`版本配置了`connectionPool`。这些设置配置了池化资源的最大数量以及连接和保活超时时间。

### 注意

需要特别注意的是，连接池由 Envoy 代理监控。如果配置的限制被突破，Envoy 会触发以下断路器：

*   `upstream_cx_overflow`：当集群中的某个服务突破了最大连接数时，会触发此断路器。这通常适用于 TCP 和 HTTP/1 服务。由于 HTTP/2 重用同一连接，该限制不适用于它。

*   `upstream_rq_pending_overflow`：当集群中的某个服务发出的 HTTP 请求超过配置的限制时，会触发此断路器。这通常适用于 HTTP/2。

*   `upstream_rq_retry_overflow`：当集群中的某个服务发出的 HTTP 请求超过配置的限制时，会触发此断路器。

## 负载均衡

负载均衡是在所选目标的不同主机之间分配请求的过程。实现这一目标有多种机制。可以通过`loadBalancer`设置进行配置。Istio 支持以下类型的负载均衡器：

- **轮询**：随机选择一台主机。如果未对所选 Pod 启用健康检查，此方法性能更佳。

- **最少连接**：该方法执行 O(1) 查找以确定两台健康主机，并选择当前服务连接数最少的那一台。

- **随机**：随机选择一台主机。如果未对所选 Pod 启用健康检查，此方法性能更佳。

- **一致性哈希**：此方法基于请求标头或 Cookie 配置哈希。

由于我们只运行了 Web 服务的单个实例，因此不会为其配置负载均衡。

### 异常点检测

异常点检测是在负载均衡集群中判定不健康主机的过程。该过程之后，会将此类主机从负载均衡集合中移除。在 Istio 中，Envoy 断路器用于跟踪目标主机引起的错误。这些错误可能由服务本身或相应的 Sidecar 代理导致。无论哪种情况，该主机都将被标记为不健康。

Istio 仅记录服务抛出的连续错误。默认值设置为连续五次错误。对于基于 TCP 的服务，连接超时会计为错误。而基于 HTTP 的服务，5xx HTTP 响应也会被记录为错误。在记录这些错误时，Istio 默认会将服务从负载均衡集合中驱逐 30 秒。经过这段时间后，该主机会重新加入负载均衡集合，并每隔 10 秒（默认值）重新评估一次。这些时间设置可以通过配置可用的各种属性来更改。

总之，我们在 `DestinationRule` 中配置了子集。子集通过匹配配置的选择器来选择节点。然后，Istio 将 `connectionPool`、负载均衡和异常点检测设置应用于这些子集。这些设置可以在 `DestinationRule` 级别进行配置，并会应用于其下创建的每个子集。但如果子集级别存在任何配置，则会覆盖 `DestinationRule` 级别的配置。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: webapp-destination
spec:
  host: webservice
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
        connectTimeout: 30ms
  subsets:
  - name: v1
    labels:
      version: v6.2
  - name: v0
    labels:
      version: v6.0
```

在上面的代码中，我们为 `webapp-destination` `DestinationRule` 组件中定义的所有子集（v0 和 v1）配置了 `connectionPool`。这些设置配置了池化资源的最大数量和连接超时时间。如前所述，`DestinationRule` 组件仅在 `virtualService` 向其发送请求时才生效。在下一节中，我们将介绍如何定义 `virtualService` 并处理其不同配置。

## VirtualService

Istio `VirtualService` 组件的行为类似于 Kubernetes 中的 `Service` 组件。基本上，`VirtualService` 是一个抽象层，它将请求映射到服务网格中定义的服务。该服务可以是 Kubernetes 服务，也可以是 Istio 定义的服务。`VirtualService` 组件的目标解析是通过 `DestinationRule` 执行的。`VirtualService` 组件可以通过执行目标解析来处理以下用例：

- 服务的单一版本

- 基于 HTTP 标头进行查找以选择服务

- 一组选定服务版本之间的加权比较

`VirtualService` 抽象将请求路由与应用程序部署解耦。因此，在集群中，我们可以部署同一服务的多个版本，并以精细控制的方式在它们之间分配负载。

### 转发

在我们之前的示例中，我们定义了 v0 和 v1 子集。以下配置会将所有请求发送到 v1 子集：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-vs
spec:
  hosts:
  - webservice
  http:
  - route:
    - destination:
        host: webservice
        subset: v1
```

上面的配置是 `VirtualService` 的最简单形式之一。它将来自虚拟服务的所有请求仅路由到目标服务的特定版本。请参见图 4-8。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig8_HTML.jpg](img/483921_1_En_4_Fig8_HTML.jpg)

图 4-8

单一服务

`VirtualService` 的行为通过以下属性进行配置：

- `hosts` 属性定义了请求必须匹配的主机名或主机与端口的列表。主机地址可以是一个服务名称，该名称会通过 DNS（在我们的示例中是 Kubernetes DNS）解析为完全限定域名 (FQDN)。它也可以是一个主机 IP 和端口。

- 请求匹配后，将被转发到目标主机的 `subset` v1。

我们可以通过以下命令创建如图 4-8 所示的虚拟服务：

```bash
$ kubectl create -f ../config/webapp-simple-vs.yaml
```

之后，通过以下命令验证创建的虚拟服务（请参见图 4-9）：

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig9_HTML.jpg](img/483921_1_En_4_Fig9_HTML.jpg)

图 4-9

v1 虚拟服务

```bash
$ istioctl get virtualservices
```

上述配置会将所有请求发送到 Web 服务的 v6.2 版本。让我们通过多次加载前端 Web 服务（`http://10.152.183.146/`）来验证这一点。我们可以看到，所有响应都来自 webapp 的 6.2 版本（请参见图 4-10）。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig10_HTML.jpg](img/483921_1_En_4_Fig10_HTML.jpg)

图 4-10

请求路由到 6.2 版本

### 重写

在前面的示例中，我们创建了请求转发，但虚拟服务同样能够执行请求重写。此行为通过以下属性进行配置：

- `match` 属性定义了哪些请求将执行重写。匹配可以基于 URI、HTTP 头部、查询参数、HTTP 方法或协议等。要执行重写，我们必须指定 URI 以及（如有需要）其他选择器。

- `rewrite` 属性定义了需要将请求发送到的新 URI 路径。根据匹配类型，重写操作只会替换匹配的 URI 部分。这意味着，如果我们匹配 URI 前缀，那么重写只会更改前缀。如果匹配了完整 URI，那么重写将更改整个 URI。

- `subset` 属性定义了重写后的请求所转发到的目标主机。

以下配置匹配 `/hello` 请求，并将其发送到 web service 6.2 版本的 `/` 路径：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-rewrite-vs
spec:
  hosts:
  - webservice
  http:
  - match:
    - uri:
        prefix: /hello
    rewrite:
      uri: /
    route:
    - destination:
        host: webservice
        subset: v1
```

我们可以使用以下命令创建这个虚拟服务：

```bash
$ kubectl create -f ../config/webapp-rewrite-vs.yaml
```

现在有两个虚拟服务正在处理 `webservice` 主机。这会产生问题，因此我们首先使用以下命令删除先前创建的虚拟服务：

```bash
$ kubectl delete -f ../config/webapp-simple-vs.yaml
```

但是我们如何验证更改呢？我们可以每次都更改前端容器。或者，我们可以使用 Kubernetes 提供的 `exec` 命令。`exec` 命令允许我们在某个容器中执行命令。因此，我们可以执行 `wget` 命令来验证请求路由。

```
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -- wget -O - http://webservice/hello
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
[6.0]Welcome user! current time is 2019-07-21 07:15:59.395367 Connecting to webservice (10.152.183.230:80)
-               100% |********************************|  62  0:00:00 ETA
```

### HTTP 属性查找

Istio 能够执行 HTTP 属性查找。如前一节所述，`match` 属性支持 URI、HTTP 头部、查询参数、HTTP 方法、协议等。我们可以匹配前述的任何属性，并将请求转发到匹配的主机。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-httplookup-vs
spec:
  hosts:
  - webservice
  http:
  - match:
    - headers:
        x-upgrade:
          exact: "TRUE"
    route:
    - destination:
        host: webservice
        subset: v1
  - route:
    - destination:
        host: webservice
        subset: v0
```

在前面的配置中，我们配置了 `match` 属性来查找 `x-upgrade` 头部。如果该头部存在，则请求被转发到服务的新版本。我们还添加了一个默认路由，所有不匹配的请求都将转发到该路由。

### 注意

对于 `match` 属性的所有配置部分，Istio 配置都接受字符串。像 `true`、`TRUE`、25 等字符串会被转换为适当的数据类型，因此不能直接传递。这些值可以通过用双引号括起来转换为字符串，就像我们在前面的配置中所做的那样。

让我们应用这个配置。

```bash
$ kubectl create -f code/config/webservice-httplookup-vs.yaml
```

之后，使用以下命令验证创建的虚拟服务（见图 4-11）：

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig11_HTML.jpg](img/483921_1_En_4_Fig11_HTML.jpg)

图 4-11：基于 HTTP 的虚拟服务

```bash
$ istioctl get virtualservices
```

让我们确保之前创建的任何虚拟服务都不存在。

首先，在不设置头部的情况下发起一个请求。

```bash
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -- wget -O - http://webservice/
Defaulting container name to frontend.
Use 'kubectl describe pod/ frontend-deployment-c9c975b4-p8z2 -n default' to see all of the containers in this pod.
[6.0]Welcome user! current time is 2019-07-21 11:19:35.349452 Connecting to webservice (10.152.183.230:80)
```

现在，在 `wget` 命令行中传递适当的头部。

```bash
$ kubectl exec frontend-deployment-c9c975b4-p8z2t -- wget -O - --header='x-upgrade: TRUE' http://webservice/
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
[6.2]Welcome user! current time is 2019-07-21 11:19:28.565401 Connecting to webservice (10.152.183.230:80)
```

### 加权分发

Istio 能够按照配置的比率在服务的不同版本之间分发请求。比率由目标的 `weight` 属性决定。见图 4-12。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig12_HTML.jpg](img/483921_1_En_4_Fig12_HTML.jpg)

图 4-12：加权分发服务

以下配置在 `v0` 和 `v1` 子集之间分发流量。每四个请求中，我们希望将其中三个发送到旧版本，一个发送到新版本。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-wtdist-vs
spec:
  hosts:
  - webservice
  http:
  - route:
    - destination:
        host: webservice
        subset: v1
      weight: 25
    - destination:
        host: webservice
        subset: v0
      weight: 75
```

使用以下命令应用配置：

```bash
$ kubectl create -f code/config/webservice-wtdist-vs.yaml
```

之后，使用以下命令验证创建的虚拟服务：

```bash
$ istioctl get virtualservices
```

让我们确保之前创建的任何虚拟服务都不存在。见图 4-13。

![../images/483921_1_En_4_Chapter/483921_1_En_4_Fig13_HTML.jpg](img/483921_1_En_4_Fig13_HTML.jpg)

图 4-13：加权分发虚拟服务

现在，多次执行 `wget` 请求。我们可以看到，每第四个请求被路由到 `v6.2`，而其余的请求由 `v6.0` 提供服务。

```
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
frontend-deployment-c9c975b4-p8z2t:/#  wget -qO - http://webservice
[6.0]Welcome user! current time is 2019-07-22 17:52:24.164478 frontend-deployment-c9c975b4-p8z2t:/#
frontend-deployment-c9c975b4-p8z2t:/#  wget -qO - http://webservice
[6.0]Welcome user! current time is 2019-07-22 17:52:28.977615 frontend-deployment-c9c975b4-p8z2t:/#
frontend-deployment-c9c975b4-p8z2t:/#  wget -qO - http://webservice
[6.0]Welcome user! current time is 2019-07-22 17:52:33.068721 frontend-deployment-c9c975b4-p8z2t:/#
frontend-deployment-c9c975b4-p8z2t:/#  wget -qO - http://webservice
[6.2]Welcome user! current time is 2019-07-22 17:52:41.291074 frontend-deployment-c9c975b4-p8z2t:/#
frontend-deployment-c9c975b4-p8z2t:/#
```

在此示例中，我们使用了交互式会话，这与之前我们在容器中执行命令的示例不同。交互式会话允许我们一个接一个地执行多个命令。

### 注意

到目前为止，我们已将目标配置为 Kubernetes 服务和基于版本的子集。但我们也可以在没有子集定义的情况下，在不同的 Kubernetes 服务之间分发请求。在我们的示例中，`host` 属性可以指向 Kubernetes 服务 `prod.webservice` 和 `test.webservice`。

## 金丝雀发布

金雀发布是指将软件发布给部分用户的过程。该流程允许开发者在向全体用户发布新版本之前，先在一部分用户中验证新版。如果新版本发现问题，可以回滚到受影响较小的服务器集群。这有助于减轻影响并提升服务正常运行时间。Kubernetes 通过管理应用的实例/副本数量也支持金丝雀测试。但这种管理 Pod 实例的流程很快就会变得复杂且难以维护。相比之下，`Istio` 对请求选择提供了丰富的支持，因此能够相当轻松地完成这项任务。

金丝雀发布是对第一章讨论的蓝绿部署的补充。作为通用流程，需要执行以下步骤：

1.  使用蓝绿部署流程，我们在少量容器上部署新版本。

2.  当服务被标记为健康后，不路由所有请求，而是从部分百分比的请求开始。

3.  我们持续测试新版本，直到对结果满意为止。

4.  最后，将此变更部署到服务于所有用户的整个集群中。

在前面的章节中，我们讨论了简单的请求匹配。`match` 方法验证一个简单的属性并进行请求转发。但对于金丝雀发布这样相当高级的用例来说，这还不够。匹配需要处理通过 AND/OR 等操作连接起来的多个子句。Istio 的 `match` 属性以下列方式支持这两种操作：

- AND 操作是通过在单个 `match` 属性下嵌套多个条件来执行的。

- OR 操作是通过在单个 `match` 属性下设置独立的条件来执行的。

### 注意

在 YAML 语法中，列表的值是通过在每个值前放置一个连字符 (`-`) 来创建的。这意味着带有前缀连字符的条件是一个不同的值。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice-and-or-vs
spec:
hosts:
- webservice
http:
- match:
- headers:
x-upgrade:
exact: "TRUE"
- queryParams:
ver:
exact: v1
method:
exact: GET
route:
- destination:
host: webservice
subset: v1
- route :
- destination:
host: webservice
subset: v0
```

上述配置会尝试匹配以下两个条件中的任意一个（OR 操作）：

- HTTP 标头的 `x-upgrade` 值正确。

- `queryString` 包含 `ver=v1` *且* HTTP 方法为 GET。

部署并验证上述配置。

```bash
$kubectl exec frontend-deployment-c9c975b4-p8z2t -- wget -O - --header='x-upgrade: TRUE' http://webservice/
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
[6.2]Welcome user! current time is 2019-07-21 18:09:25.296747 Connecting to webservice (10.152.183.230:80)
$kubectl exec frontend-deployment-c9c975b4-p8z2t -- wget -O – http://webservice/?ver=v1
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
[6.2]Welcome user! current time is 2019-07-21 18:10:03.728678 Connecting to webservice (10.152.183.230:80)
```

由于我们在制定多个新规则，理解 Istio 如何评估它们非常重要。Istio 根据规则的声明顺序评估所有匹配规则。首先评估第一个声明的匹配条件。如果条件不匹配，Istio 会评估下一个条件。在以下配置中，我们将默认路由放在了第一个位置：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice-httplookup-vs
spec:
hosts:
- webservice
http:
- route :
- destination:
host: webservice
subset: v0
- match:
- headers:
x-upgrade:
exact: "TRUE"
route:
- destination:
host: webservice
subset: v1
```

让我们部署并验证上述配置。

```bash
$ kubectl exec frontend-deployment-c9c975b4-p8z2t -- wget -O - --header='x-upgrade: TRUE' http://webservice/
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
[6.0]Welcome user! current time is 2019-07-21 18:19:55.581391 Connecting to webservice (10.152.183.230:80)
```

这意味着服务所有者必须始终确保最具体的规则被首先声明。所有用于匹配的规则都应按照从最具体到最通用的顺序声明。

一个生产就绪的 Istio 配置应包含匹配条件、规则优先级和请求的加权分发。因此，对于我们的示例 Web 服务，以下配置包含了所有这些方面：

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-canary-vs
spec:
  hosts:
  - webservice
  http:
  - match:
    - headers:
        host:
          exact: "user1.com"
    route:
    - destination:
        host: webservice
        subset: v1
        weight: 10
    - destination:
        host: webservice
        subset: v0
        weight: 90
  - route:
    - destination:
        host: webservice
        subset: v0
```

根据上述配置，除了来自 `user1.com` 的请求外，所有请求都由 `v0` 服务处理。并且，来自 `user1.com` 的请求中，有 10% 由 `v1` Web 服务处理；其余所有请求都被路由到 `v0` 版本。

### 总结

在本章中，我们使用 `VirtualService` 和 `DestinationRule` 执行了请求路由。我们从向 Kubernetes 集群部署多个版本的 Web 应用开始讨论。接着，我们确保遵循了 Istio 规定的端口和 Pod 命名约定。之后，我们使用目标规则定义了版本子集。当虚拟服务连接时，会评估这些已定义的目标规则。因此，我们为单服务路由、HTTP 属性路由和加权路由构建了不同的虚拟服务配置。最后，我们探讨了金丝雀部署。我们了解了该流程如何帮助减少应用程序停机时间并提升应用稳定性。我们使用多个匹配条件、目标优先级和请求加权分发构建了金丝雀部署示例。本章的重点是服务请求路由。在下一章中，我们将研究如何配置 `Ingress`、`Egress` 和 `ServiceEntry` 组件，以便与 Kubernetes 集群外部的世界进行交互。