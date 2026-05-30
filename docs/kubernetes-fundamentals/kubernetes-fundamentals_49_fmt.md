# 6. Kubernetes 网络

在过去的五章中，我们为 Kubernetes 工作负载资源及相关对象打下了坚实的基础。我们从深入了解任何 Kubernetes 集群中最基本的两个实体——容器和 Pod——开始。然后，我们扩展了这些概念，并全面探索了关键的工作负载资源以及其他重要的 Kubernetes 对象，如命名空间、标签、选择器等。从本章开始，我们将转换焦点，开始讨论其他重要的 Kubernetes 概念，例如网络、存储、健康检查、最佳实践等。

在本章中，我们将详细讨论 Kubernetes 网络。我们将首先回顾一些有助于你更好理解 Kubernetes 网络的通用网络概念。然后，我们将探讨集群层面的 Kubernetes 网络。你将学习两个容器之间如何交互，两个 Pod 之间如何交互，以及如何将你的应用暴露给外部客户端。

接下来，你将了解 Kubernetes 中的服务（`Service`）。我们将仔细研究 `Service` 对象及其相关的各个字段。我们将讨论 Kubernetes 中几种类型的服务以及何时使用它们。我还会回答一些重要问题，例如如何为服务添加会话亲和性。

最后，我们将讨论一个重要的 Kubernetes 网络对象：`Ingress`。你将看到 `Ingress` 对象如何帮助将所有应用路由整合到单个对象中。我们将探讨三种重要的 `Ingress` 配置：默认后端、简单扇出和虚拟主机。

带着这些期望，让我们开始吧！

## Kubernetes 网络基础

在本节中，我们将介绍与 Kubernetes 网络相关的几个概念。

### 基本计算机网络概念

在深入探讨这个话题之前，我们有必要先讨论一些基本的计算机网络概念。

#### 什么是 `NAT`？

网络地址转换（`NAT`）指的是在将 IP 数据包发送到下一网络层之前，更新数据包中 IP 地址的过程。这通常是为了在向目标服务器发送请求之前，将不同的私有 IP 地址与同一个公共 IP 地址关联起来。

假设您有一个包含五台不同物理/虚拟机的本地网络，每台机器都有一个不同的私有 IP 地址。启用了 `NAT` 后，当这些机器中的每一台向其本地网络外的目标服务器发起请求时，IP 数据包中包含的实际上并非该物理/虚拟机的 IP 地址，而是该本地网络的公共 IP 地址。

`NAT` 有三种类型：静态 `NAT`、动态 `NAT` 和端口地址转换。由于理解这些内容与本书无关，我们在此不予讨论。

#### 什么是 `CIDR`？

无类别域间路由（`CIDR`）是一种 IP 地址分配方法。`CIDR` 的表示法为 `<<IP_ADDRESS>>/<<NUMBER_OF_BITS>>`。

假设 `CIDR` 块是 `192.168.1.0/29`。以下是此示例的详细信息：

-   `/29` 表示前 29 位被保留用于网络地址。因此，在这种情况下，有 3 位（32 – 29 = 3）可用于分配 IP 地址。

-   这意味着可以从这个 `CIDR` 块中分配 8 个 IP 地址（2³ = 8）。

-   但在每个网络中，总是会保留两个 IP 地址。第一个 IP 地址保留给网络，最后一个 IP 地址保留给广播。因此，这意味着从这个 `CIDR` 块中总共将分配 6 个 IP 地址（8 – 2 = 6）。

让我们再看一个例子。假设 `CIDR` 块是 `192.168.1.0/24`。以下是此示例的详细信息：

-   `/24` 表示前 24 位被保留用于网络地址。因此，在这种情况下，有 8 位（32 – 24 = 8）可用于分配 IP 地址。

-   这意味着可以从这个 `CIDR` 块中分配 256 个 IP 地址（2⁸ = 256）。

-   但在每个网络中，总是会保留两个 IP 地址，因此这意味着从这个 `CIDR` 块中总共将分配 254 个 IP 地址（256 – 2 = 254）。

#### 什么是 `localhost`？

在网络中，`localhost` 指的是您自己机器的主机名。任何发送到 `localhost` 的流量都会被导向并由同一台机器接收。`localhost` 与 IP 地址 `127.0.0.1` 是同义词。

#### 什么是网络桥接器？

网络桥接器是一种硬件或软件设备，它连接一个或多个本地网络，形成一个单一的逻辑网络，允许两个本地网络中的主机相互通信。网络桥接器基于 MAC 地址工作，并且是 OSI 模型第 2 层的一部分。

为了连接两个本地网络，网络桥接器会形成一个表格，其中包含本地网络上每个主机的 MAC 地址以及与之连接的相应桥接端口。图 6-1 展示了一个连接两个本地网络的网络桥接器，并形成了一个桥接表。

![](img/606829_1_En_6_Fig1_HTML.jpg)

一个框图。一个网络桥接器连接本地网络 1 和 2。该网络桥接器包含一个两列表格。列标题是端口号和 MAC 地址。

*图 6-1 网络桥接器*

### 什么是 Kubernetes 网络？

网络意味着两个或多个实体之间的接口。当这些实体是两台计算机时，通常称为计算机网络。在 Kubernetes 中，这些实体是容器和 Pod。因此，Kubernetes 网络主要涉及同一 Pod 内两个容器之间的接口、不同 Pod 中两个容器之间的接口，以及将容器内运行的应用程序暴露到集群外部。

所以，大致可以将 Kubernetes 网络分类如下：

-   同一 Pod 内两个容器之间的接口

-   不同 Pod 中两个容器之间的接口

-   在集群内外暴露应用程序

#### 什么是 IP-per-Pod？

节点内的每个 Pod 都会被分配一个不同的 IP 地址。而 Pod 内的所有容器都获得与该 Pod 相同的 IP 地址。这是因为 Pod 内的所有容器共享 Pod 的资源，例如网络命名空间。这也意味着同一 Pod 内的容器共享同一个 MAC 地址。

Kubernetes 中的这种网络模型被称为 IP-per-Pod。

#### 如何从 Kubernetes 网络角度查看一个 Pod？

从 Kubernetes 网络的角度来看，您可以将一个 Pod 视为一个虚拟机，因为与虚拟机非常相似，Pod 也会获得一个唯一的 IP 地址。这使得从网络角度来看一切都变得简单，例如在 Pod 之间进行负载均衡、Pod 之间的服务发现等。

#### Pod 的 IP 地址是如何分配的？

每个节点都有一个 `CIDR` 范围，所有 Pod 都从这个 `CIDR` 范围内的一个 IP 地址获取其 IP 地址。

#### 两个 Pod 可以拥有相同的 IP 地址吗？

同一节点上的两个 Pod 不能拥有相同的 IP 地址，但不同节点上的两个 Pod 可以拥有相同的 IP 地址。

#### 两个容器可以拥有相同的 IP 地址吗？

既是也不是。同一 Pod 内的两个容器将拥有相同的 IP 地址。同一节点上不同 Pod 中的两个容器不能拥有相同的 IP 地址。

**重要回顾**

同一节点内的每个 Pod 都会被分配一个不同的 IP 地址。同一 Pod 内的所有容器都获得与该 Pod 相同的 IP 地址。

### Kubernetes 网络中有哪些基本限制？

Kubernetes 施加了一些基本的网络限制，所有托管的 Kubernetes 实现都需要注意这些限制。

-   两个 Pod 之间的接口，无论它们运行在同一节点还是不同节点上，都可以在没有 `NAT` 的情况下进行。

-   所有节点代理（例如 `kubelet`、`kube-proxy` 等）都可以与该节点上运行的所有 Pod 进行接口。

### 同一 Pod 内的两个容器如何进行相互接口？

同一 Pod 内的两个容器可以通过 `localhost` 相互接口。为什么？正如在“什么是 IP-per-Pod？”部分所讨论的，在同一 Pod 内运行的两个容器将共享 Pod 资源，例如网络命名空间；因此，同一 Pod 内的所有容器将获得相同的 IP 地址，从而可以通过 `localhost` 相互接口。

**注意**

同一 Pod 的两个容器不能使用相同的端口号。由于所有容器共享同一个 IP 地址，务必注意所有容器必须在端口使用上相互协调。

### 运行在不同 Pod 中的两个容器如何进行相互接口？

运行在不同 Pod（但在同一节点上）的两个容器可以通过常规网络（如网络桥接器）相互接口。

在内部，网络是由运行在每个节点上的容器运行时实现的。每个容器运行时都有自己的网络方法，但大多数会使用容器网络接口（`CNI`）插件。Docker 容器运行时使用网络桥接器进行内部网络连接。每当您启动 Docker 时，会自动创建一个默认的网络桥接器，但也存在指定显式配置的网络桥接器的选项。

两个 Pod，无论它们运行在同一节点还是不同节点上，也可以使用 Kubernetes `Service` 相互接口。

### 如何同时向集群内部和外部暴露应用？

你可以使用 Kubernetes 的 `Service` 在集群内外暴露应用。`Service` 是一种将一组 Pod 分组并将其作为 `Service` 暴露的方式，随后该 `Service` 可在集群内部或外部被调用。

如果你的应用基于 HTTP，还可以使用 `Ingress` 在集群外部暴露应用。通过 `Ingress`，你可以整合所有通过 `Service` 暴露的应用路由。

图 6-2 概述了 Kubernetes 的网络结构：两个容器如何交互、两个 Pod 如何交互、不同节点上的 Pod 如何交互，以及外部客户端如何访问 Pod。

![](img/606829_1_En_6_Fig2_HTML.jpg)

该框图展示了 Kubernetes 集群与外部客户端通过 Kubernetes 服务进行连接。Kubernetes 集群包含节点 1 和节点 2，它们通过 Kubernetes 服务相连。节点 1 包含 Pod 1 和 Pod 2，它们通过 CNI 插件相连。Pod 1 包含容器 1 和容器 2，它们通过 localhost 相连。

**图 6-2** Kubernetes 网络结构

## Service：向外部世界暴露应用

在本节中，我们将探讨与 Kubernetes `Service` 相关的几个基本概念。

### 什么是 Service？为什么需要它？

Kubernetes `Service` 是一种将运行在一组 Pod 上的应用作为网络服务暴露的方式。`Service` 会在其暴露的所有 Pod 之间对传入流量进行负载均衡。

那么问题来了：为什么需要 `Service` 来暴露应用？为什么不能直接使用应用的主机名/IP 和端口来调用呢？原因是应用运行在 Pod 内部，如果你想直接暴露应用的主机名/IP 和端口，就需要提供运行该应用的 Pod 的主机名/IP 和端口。但 Pod 是临时的，其 IP 地址也是变化的，因此无法直接提供 Pod 的主机名/IP 和端口。这时 `Service` 就派上了用场。通过 `Service`，你可以将一组 Pod 分组，并基于 `Service` 对象的名称和端口细节，将它们作为网络服务暴露出来。

那么现在又产生了一个问题：`Service` 如何选择 Pod？Pod 选择的依据是什么？Pod 的选择通常基于你在 Pod 对象上定义的标签选择器。如果你有一个运行在三个 Pod 上的前端服务，每个 Pod 都有标签 `aname=ha-app1`，并且在 `Service` 对象中将 Pod 选择条件定义为 `aname=ha-app1`，那么这三个 Pod 都将被该服务暴露（并实现负载均衡）。

图 6-3 展示了三个 Pod（运行在相同或不同节点上）。其中两个 Pod 属于同一个应用（标签为 `aname= ha-app1`），另一个 Pod 属于其他应用（标签为 `aname= ha-app2`），而 `Service` 被配置为选择标签为 `aname= ha-app1` 的 Pod。因此，该 `Service` 将对 Pod 1 或 Pod 3 之间的传入流量进行负载均衡。

![](img/606829_1_En_6_Fig3_HTML.jpg)

该框图展示了三个 Pod 与一个 Service 的关系。Service 选择了具有相同应用标签的 Pod 1 和 Pod 3，并对流量进行负载均衡。Pod 2 因属于不同应用而未与 Service 相连。

**图 6-3**  Service 对 Pod 的选择

### 什么是 Endpoints 和 EndpointSlice？

在 Kubernetes 中，`Service` 背后存在 `Endpoints` 这一概念。`Endpoints` 是 Kubernetes 对象，它列出了一组端点（主机名/IP 和端口），通过这些端点可以访问 `Service` 所暴露的 Pod。

`EndpointSlice` 替代了 `Endpoints`，并实现了相同的功能。`Endpoints` 的问题是：如果服务拥有大量端点，单个 `Endpoints` 对象会变得非常庞大。庞大的 `Endpoints` 对象带来的问题是，任何扩缩容或滚动更新都会导致大量流量来更新每个端点。

#### Service 可以有多个 Endpoints 吗？

是的，一个 `Service` 可以有多个 `Endpoints`，如图 6-11 所示。

### 什么是服务对象与 Pod 选择？

清单 6-1 展示了一个带有标签的 Pod 对象，这些标签可用于 Service 进行 Pod 选择。清单 6-2 展示了一个 `Service` 对象，它将以 `Service` 形式暴露此 Pod。

```yaml
apiVersion: v1
kind: Service
metadata:
name: ha-service
spec:
selector:
aname: ha-app1
ports:
- protocol: TCP
port: 80
targetPort: 8080
清单 6-2
一个带有标签选择器的 Service 对象
```

```yaml
apiVersion: v1
kind: Pod
metadata:
name: ha-service-pod-1
labels:
aname: ha-app1
spec:
containers:
- name: ha-service-c-1
image: nginx:1.10.1
ports:
- containerPort: 8080
清单 6-1
一个带有关联标签的 Pod 对象
```

以下是清单 6-2 中提到的字段的详细说明：

*   `kind` 字段用于指定 Kubernetes 对象的类型，在此例中为 `Service`。

*   `metadata.name` 字段用于指定此 `Service` 的名称，在此例中为 `ha-service`。

*   `spec.selector` 字段用于指定 Pod 选择标准。在此例中，指定了标签 `aname=ha-app1` 用于 Pod 选择。

*   `spec.ports.protocol` 字段用于指定通信协议，在此例中为 TCP。

*   `spec.ports.port` 字段用于指定此 `Service` 等待入站请求的端口，在此例中为 80。

*   `spec.ports.targetPort` 字段用于指定此 `Service` 将入站请求重定向到的端口，在此例中为 8080。该值应与 Pod 模板中 `spec.containers.ports.containerPort` 指定的值相同。

> **注意：** 默认情况下，并且通常为了简单起见，`spec.ports.port` 和 `spec.ports.targetPort` 的值会保持一致。

只要 `Service` 模板的 `spec.selector` 字段与 `Pod` 模板的 `metadata.labels` 字段匹配，所有这些 Pod 都会被该 `Service` 选中。

您可以将清单 6-1 和 6-2 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。一旦两个对象都创建成功，您可以运行以下命令来检查 `Pod` 和 `Service` 对象是否都已成功创建，如图 6-4 所示：

![图 6-4](img/606829_1_En_6_Fig4_HTML.jpg)

*代码输出显示了 Kubernetes 集群中的 Pod 列表（包含名称、就绪状态、状态、重启次数和存活时间）以及服务列表（包含名称、类型、集群 IP、外部 IP（如果有）和端口）。同时显示了这些资源的存活时间。*

**图 6-4** — 描述 Pod 和服务创建成功的执行日志

*   `kubectl get pods`

*   `kubectl get services`

验证完成后，您可以使用 `kubectl get endpoints ha-service` 命令检查 `Service` 对象的端点，如图 6-5 所示。该端点显示了此 `Service` 将监听入站请求的 IP 地址和端口。

![图 6-5](img/606829_1_En_6_Fig5_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务对象及其名称、端点、存活时间和端口。同时也提供了这些资源的存活时间。*

**图 6-5** — 描述服务端点的执行日志

最后，您可以使用以下命令检查分配给 Pod 的 IP 地址和端口，并与端点的 IP 地址和端口进行交叉验证。如果它们匹配，则意味着 `Service` 成功暴露了 Pod。如图 6-6 所示，分配给 Pod 的 IP 地址是 10.32.0.194，端口号是 8080，并且它们都与端点的 IP 地址和端口匹配。

![图 6-6](img/606829_1_En_6_Fig6_HTML.jpg)

*代码输出显示了 Kubernetes 集群中的 Pod 列表及其名称、状态、Pod IP、外部 IP 地址和端口号。*

**图 6-6** — 描述 Pod 的 IP 地址和端口号的执行日志

*   `kubectl get pods -o custom-columns="IP Address of Pod":.status.podIPs`

*   `kubectl get pods -o custom-columns="Port Number of Pod":.spec.containers[*].ports[*].containerPort`

#### 底层 Pod IP 发生变化后，Service 是否仍能暴露该 Pod？

是的，这正是使用 `Service` 暴露一组 Pod 而非直接提供 Pod 的 IP 地址和端口的全部意义所在。回想一下，Pod 是短暂的，Pod 的 IP 也是如此。

为了演示这一点，首先，您可以使用 `kubectl get pod ha-service-pod | kubectl replace --force -f listing61.yaml` 命令将现有 Pod 替换为新 Pod，如图 6-7 所示。

![图 6-7](img/606829_1_En_6_Fig7_HTML.jpg)

*代码输出显示 Pod 和服务。它显示了一条警告：autopilot set default resource requests of pod default slash ha-service-pod, as resource requests were not specified.*

**图 6-7** — 描述新 Pod 替换旧 Pod 的执行日志

接下来，您可以使用以下命令获取新 Pod 的 IP，如图 6-8 所示。现在将其与图 6-6 中显示的旧 Pod IP 进行比较，您会发现图 6-8 和图 6-6 中的 Pod IP 不同。然后，您可以检查图 6-8 中的 `Service` 端点，您会发现端点已根据新的 Pod IP 地址自动更新。请注意，在此过程中，服务的 `ClusterIP` 保持不变。

![图 6-8](img/606829_1_En_6_Fig8_HTML.jpg)

*代码输出显示了 Kubernetes 集群中的 Pod 列表及其名称，以及服务列表及其名称、类型、集群 IP、外部 IP、存活时间和端口。同时也提供了这些资源的存活时间。*

**图 6-8** — 描述新 Pod IP 和自动更新的服务端点的执行日志

*   `kubectl get pods -o custom-columns="IP Address of Pod":.status.podIPs`

*   `kubectl get svc`

*   `kubectl get endpoints ha-service`

### 不同的服务类型有哪些？

您可以根据是想在集群内部还是集群外部暴露应用程序，从四种 `Service` 类型中进行选择。

*   `ClusterIP`

*   `NodePort`

*   `LoadBalancer`

*   `ExternalName`

使用 `Service` 类型 `NodePort` 时，`Service` 会从 `--service-node-port-range` 标志指定的范围内获取一个端口号。当您想配置自己的负载均衡解决方案时，通常会使用 `NodePort` 服务类型。要使用 `NodePort` 服务类型，在您的 `Service` 模板/规范中，可以将 `spec.type` 字段的值指定为 `NodePort`。

使用 `Service` 类型 `LoadBalancer` 时，会为 `Service` 配置一个负载均衡器。只有当您的云提供商支持外部负载均衡器时，才能使用此 `Service` 类型。一旦成功配置，所有负载均衡将由配置好的负载均衡器完成，而非 Kubernetes。

### 什么是 ClusterIP 服务？

使用 `Service` 类型 `ClusterIP` 时，Kubernetes 会为 `Service` 分配一个集群内部 IP 地址。这就是为什么当您想在集群内部（而非集群外部）暴露应用程序时，使用 `Service` 类型 `ClusterIP`。

要使用 `ClusterIP` 服务类型，在您的 `Service` 模板/规范中，可以将 `spec.type` 字段的值指定为 `ClusterIP`，或者可以省略此字段，因为默认的 `Service` 类型就是 `ClusterIP`。

### `.spec.clusterIP` 字段的作用是什么？

通过 `Service` 模板的 `.spec.clusterIP` 字段，你可以手动指定一个 IP 地址，在这种情况下，Kubernetes 不会为 `Service` 分配任何 IP 地址。如果你已经有一个指向特定系统/应用程序的 DNS 条目，可能需要手动指定 `.spec.clusterIP` 字段的值。

### 什么是无头服务？

无头 `Service` 是 Kubernetes 中的一种服务类型，Kubernetes 不会为其分配 IP 地址。你可以通过将 `.spec.clusterIP` 字段值设置为 `None` 来创建无头 `Service`。参见清单 6-3。

```
apiVersion: v1
kind: Service
metadata:
  name: ha-service-headless
spec:
  selector:
    app: ha-app1
  clusterIP: None
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
清单 6-3
一个无头服务对象
```

你可以将清单 6-3 中展示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，您可以运行 `kubectl get svc` 命令，检查无头 `Service` 是否没有 IP 地址，而之前创建的其他两个 `Service` 对象有 IP 地址，如图 6-9 所示。

![](img/606829_1_En_6_Fig9_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务的名称、类型、集群 IP、外部 IP 和端口列表。*

**图 6-9** – 显示无头服务没有 IP 地址的执行日志

请注意，清单 6-3 中显示的无头 `Service` 正在选择清单 6-1 中的 Pod，因此本质上普通的 `Service`（如清单 6-2 所示）和无头 `Service`（如清单 6-3 所示）都在选择同一个 Pod。你可以通过执行以下命令来验证这一点。图 6-10 显示这两个 `Services` 暴露的是同一个 Pod，因为这两个 `Services` 的端点相同。

![](img/606829_1_En_6_Fig10_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务的名称、端点和其他数据列表。它还展示了这些资源的存活时间。*

**图 6-10** – 显示普通服务和无头服务暴露相同 Pod 的执行日志

这次演示的重要收获是：两个 `Service` 对象可以暴露同一个 Pod。

- `kubectl get endpoints ha-service`

- `kubectl get endpoints ha-service-headless`

### 为什么我们真的需要无头服务？

要回答这个问题，我们首先回顾一下普通 `Service` 的用途：暴露一组 Pod 并对它们进行负载均衡。现在，可能会遇到这样一种场景：你不想对 Pod 进行负载均衡，而是想访问一个特定的 Pod。无头服务就是针对此类用例的。

当你查询（`nslookup`）一个普通 `Service` 时，会获得分配给该 `Service` 的 IP 地址。但是，当你查询（`nslookup`）一个无头 `Service` 时，会获得它暴露的 Pod 的 IP 地址。为了演示这一点，我们来创建一个新的 Pod，如清单 6-4 所示。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-service-pod-2
  labels:
    app: ha-app1
spec:
  containers:
    - name: ha-service-c-2
      image: nginx:1.10.1
      ports:
        - containerPort: 8080
清单 6-4
与清单 6-1 中 Pod 规格相同的第二个 Pod
```

你可以将清单 6-4 中展示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以首先执行以下命令，确认两个服务都暴露了同一组 Pod，如图 6-11 所示：

![](img/606829_1_En_6_Fig11_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务的名称、端点和 IP 地址列表。还提供了这些资源的存活时间。*

**图 6-11** – 显示服务选择的 Pod 端点的执行日志

- `kubectl get endpoints ha-service`
- `kubectl get endpoints ha-service-headless`

接下来，为了执行 `nslookup`，我们需要一个专门优化用于 DNS 查询的 Pod。首先，你可以执行 `docker pull thefenns/jessie-dnsutils:1.3` 命令下载开源的 `jessie-dnsutils` 容器镜像，然后使用清单 6-5 创建一个 `dnslookups` Pod。

```
apiVersion: v1
kind: Pod
metadata:
  name: dnsutils
  namespace: default
spec:
  containers:
    - name: dnsutils-c-1
      image: thefenns/jessie-dnsutils:1.3
      command:
        - sleep
        - "infinity"
清单 6-5
用于 DNS 查询的 Pod
```

接下来，你可以执行以下命令，检查普通 `Service` 的 `nslookup` 是否给出了分配给该 `Service` 的同一个 IP 地址，如图 6-12 所示：

![](img/606829_1_En_6_Fig12_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务的名称、类型、集群 IP、外部 IP（如有）、地址和端口列表。它展示了这些资源的存活时间。*

**图 6-12** – 显示 `nslookup` 查询结果与分配给服务的 IP 地址相同的执行日志

- `kubectl get svc ha-service`
- `kubectl exec dnsutils -- nslookup ha-service`

最后，你可以执行以下命令，检查无头服务的 `nslookup` 是否给出了 Pod 的 IP 地址，如图 6-13 所示：

![](img/606829_1_En_6_Fig13_HTML.jpg)

*代码输出显示了 Kubernetes 集群中服务的名称、类型、集群 IP、外部 IP（如有）、服务器、地址和端口列表。还提供了这些资源的存活时间。*

**图 6-13** – 显示无头服务给出与 Pod 相同 IP 地址的执行日志

- `kubectl get svc ha-service-headless`
- `kubectl exec dnsutils -- nslookup ha-service-headless`
- `kubectl get pods -l app=ha-app1 -o custom-columns="Pod 的 IP 地址":.status.podIPs`

### 什么是 ExternalName 服务？

简而言之，`ExternalName Service` 就像一个命名代理。此 `Service` 会代理你在 `spec.externalName` 字段中指定的任何内容。参见代码清单 6-6。

```
kind: Service
apiVersion: v1
metadata:
  name: ha-service-externalname
spec:
  type: ExternalName
  externalName: google.com
代码清单 6-6
一个 ExternalName 服务
```

你可以将代码清单 6-6 中所示的模板/规格代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建成功后，你可以执行 `kubectl get svc` 命令来检查 `ExternalName Service` 是否已成功创建，如图 6-14 所示。

![](img/606829_1_En_6_Fig14_HTML.jpg)

一段代码输出，展示了 Kubernetes 集群中服务列表，包括名称、类型、集群 IP、外部 IP 和端口。同时还显示了这些资源的存活时间。

**图 6-14** 描述 ExternalName 服务成功创建的执行日志

接下来，你可以执行以下命令对此 `Service` 进行 `nslookup` 操作，并检查此 `Service` 是否正在代理到 `google.com`，如图 6-15 所示。

![](img/606829_1_En_6_Fig15_HTML.jpg)

一段代码输出。它展示了 Kubernetes 集群中带有名称和地址的服务列表。同时还显示了服务器、地址和服务的规范名称。

**图 6-15** 描述 ExternalName 服务正在代理 `google.com` 的执行日志

- `kubectl exec dnsutils -- nslookup ha-service-externalname`

### 能否在同一服务中暴露两个端口？

是的，可以为给定的 `Service` 指定多个端口。在同一个 `Service` 需要同时暴露 HTTP 和 HTTPS 端口的情况下，你可能会需要这样做。代码清单 6-7 展示了一个带有两个端口的 `Service`。

```
apiVersion: v1
kind: Service
metadata:
  name: ha-service-multi-port
spec:
  selector:
    app: ha-app1
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
    - name: https
      protocol: TCP
      port: 443
      targetPort: 8081
代码清单 6-7
一个带有两个端口定义的服务
```

你可以将代码清单 6-7 中所示的模板/规格代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建成功后，你可以执行 `kubectl describe endpoints <<<<<SERVICE_NAME>>>>>` 命令来检查所创建的 `Service` 是否已配置为监听 HTTP 和 HTTPS 这两个端口，如图 6-16 所示。

![](img/606829_1_En_6_Fig16_HTML.jpg)

一段代码输出，展示了 Kubernetes 集群中服务的名称、命名空间、标签、注解和子集。

**图 6-16** 描述服务暴露两个端口的执行日志

### 如何为你的服务添加会话亲和性？

你可能会遇到这样一种场景：希望确保在给定的用户会话中，所有请求都到达同一个 Pod。在这种情况下，你可以将 `Service` 对象的 `.spec.sessionAffinity` 字段设置为 `ClientIP`。

### Kubernetes 中的服务发现机制有哪些？

对于集群内部运行的客户端，有两种服务发现机制：环境变量和 DNS。

## Ingress：整合路由规则

在本节中，我们将探讨与 `Ingress` 相关的几个基本问题和概念。

### 什么是 Ingress 和 Ingress 控制器？

简而言之，`Ingress` 是一个 Kubernetes 对象，可以将你的所有应用路由整合到一个对象中。假设你有一个应用程序，它有几个不同的应用路径，并且你为每个应用路径创建了不同的 `Service`。如果为应用程序配置的 `Service` 数量较少，问题不大，但在大型应用程序（或一组应用程序）中，为应用程序配置的 `Service` 可能很多，这时 `Service` 的可维护性就会成为一个挑战。这就是 `Ingress` 发挥作用的地方，它可以帮助你将所有应用路由器和 `Service` 整合到一个地方：`Ingress` 对象。只需访问一个 `Ingress` 对象，你就可以发现并管理所有的应用路由和 `Service`。此外，`Ingress` 还允许 SSL 终止，因此你可以在一个地方完成应用的 SSL 终止。

`Ingress` 控制器是负责管理 `Ingress` 对象的组件。与其他控制器不同，`Ingress` 控制器不会自动启动。如果 `Ingress` 控制器没有运行，那么 `Ingress` 对象将无法工作。

图 6-17 描述了一个简单的 `Ingress` 配置，它整合并暴露了两个应用路由（`/test1` 和 `/test2`），这两个路由分别由两个 `Service`（`Service 1` 和 `Service 2`）提供服务。

![](img/606829_1_En_6_Fig17_HTML.jpg)

一个流程图。外部客户端通过 `test.com` 对 Kubernetes 集群中的 `ingress` 进行配置。该 `ingress` 分别通过 `/test1` 和 `/test2` 路由到 `service 1` 和 `service 2`，每个 `service` 进一步指向一个 `pod`。

**图 6-17** 一个简单的 Ingress 配置

#### Ingress 能否用于暴露其他应用协议的路由？

`Ingress` 只能用于暴露 HTTP 和 HTTPS 路由；不能用于暴露其他应用协议的路由。

#### Ingress 能否像 Apache HTTPD 一样工作？

可以，`Ingress` 可以提供 Apache HTTPD 的部分功能，例如基于名称的虚拟主机、SSL 终止和负载均衡。

### 什么是 Ingress 对象？

图 6-17 展示了一个简单的扇出 `Ingress` 配置，清单 6-8 展示了此配置的 `Ingress` 规范。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-ingress-fanout
spec:
  rules:
  - host: test.com
    http:
      paths:
      - path: /test1
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 8080
      - path: /test2
        pathType: Prefix
        backend:
          service:
            name: service2
            port:
              number: 8081
```

清单 6-8 一个简单的扇出 Ingress 对象

以下是对清单 6-8 中提到的字段的详细说明：

- `kind` 字段用于指定它是哪种 Kubernetes 对象，此处为 `Ingress`。

- `metadata.name` 字段用于指定此 `Ingress` 的名称，此处为 `ha-ingress-fanout`。

- `spec.rules` 字段用于指定此 `Ingress` 对象的路由规则。

- `spec.rules.host` 字段用于指定这些路由规则将适用哪个主机。此字段的值必须与 HTTP `Host` 头部的值匹配；如果值不匹配，那么这些路由规则将不适用于该 HTTP 请求。

- `spec.rules.http.paths` 字段用于指定一个或多个路由路径。在本例中，配置了两个路由路径：一个用于 `/test1`，另一个用于 `/test2`。

- `spec.rules.http.paths.backend` 字段用于指定应将此请求转发至哪个 `Service`。

`spec.rules.host` 是一个可选字段，可以创建没有 `spec.rules.host` 字段的 `Ingress`。在这种情况下，路由规则适用于发送给该 `Ingress` 的所有请求，而无需验证 HTTP `Host` 头部的值。清单 6-8 和 6-11 是指定了 `spec.rules.host` 字段的示例，而清单 6-9 则是一个未指定 `spec.rules.host` 字段的示例。

你可以指定多个 `spec.rules.host` 字段。

清单 6-8 所示的 `Ingress` 对象为发往主机 `test.com` 的请求定义了以下规则：

- 如果请求路径匹配前缀 `/test1`，则将该请求转发至名为 `service1` 的 `Service`。

- 如果请求路径匹配前缀 `/test2`，则将该请求转发至名为 `service2` 的 `Service`。

#### 如何创建绑定到主机的 Ingress？

如上所述，如果你指定了 `spec.rules.host` 字段，那么该字段下的路由规则将仅适用于该主机。清单 6-8 是一个绑定到主机的 `Ingress` 示例，此处主机为 `test.com`。

#### 如何创建未绑定到主机的 Ingress？

如果你想要创建一个不绑定到主机的 `Ingress`，那么可以跳过指定 `spec.rules.host` 字段，直接指定 `spec.rules.http` 字段。在这种情况下，该 `Ingress` 的路由规则将适用于所有发送给该 `Ingress` 的请求。清单 6-9 展示了一个不绑定到主机的简单 `Ingress` 配置规范。请注意，本例中未指定 `spec.rules.host` 字段。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-ingress-simple-http
spec:
  rules:
  - http:
      paths:
      - path: /test1
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 8080
```

清单 6-9 一个未绑定到特定主机的简单 Ingress 对象

#### 什么是默认后端？

默认后端用于处理请求不匹配任何指定路由路径的场景；在这种情况下，请求将被转发至默认后端。可以使用 `spec.defaultBackend` 字段指定默认后端。

清单 6-10 展示了一个配置了默认后端的 `ingress` 对象。如果一个请求不匹配路由路径 `/test1`，那么该请求将由默认后端处理，因而被转发至名为 `service1` 的 `Service`。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-ingress-simple-http
spec:
  defaultBackend:
    service:
      name: service1
      port:
        number: 7070
  rules:
  - http:
      paths:
      - path: /test1
        pathType: Prefix
        backend:
          service:
            name: service2
            port:
              number: 8080
```

清单 6-10 具有默认后端的 Ingress

### 路径类型有哪些可能的值，路径匹配是如何工作的？

`spec.rules.http.paths.pathType` 字段有三个可能的值：`ImplementationSpecific`、`Exact` 和 `Prefix`。

最常用的路径类型是 `Exact` 和 `Prefix`。顾名思义，`Exact` 路径类型表示匹配必须精确，而 `Prefix` 路径类型表示匹配基于路径的前缀。在这两种情况下，匹配都是大小写敏感的。表 6-1 和 6-2 用于解释一些路径匹配场景。

**表 6-2：Prefix 路径类型的一些路径匹配场景**

| Ingress 路径 | 请求路径 | 是否匹配？ | 注释 |
| --- | --- | --- | --- |
| `/` | 任何路径 | 是 | 单个正斜杠匹配所有路径。 |
| `/test/abc` | `/test/abc` | 是 | |
| `/test/abc` | `/test/abc/xyz` | 是 | 基于子路径 `/test/abc` 的匹配。 |
| `/test/abc` | `/test/ab` | 否 | 路径 `abc` 和 `ab` 不相同。 |
| `/test/abc` | `/test/abcxyz` | 否 | 路径 `abc` 和 `abcxyz` 不相同。 |
| `/test/` | `/test` | 是 | 基于忽略尾部斜杠 (`/`) 的匹配。 |
| `/test` | `/test/` | 是 | 基于忽略尾部斜杠 (`/`) 的匹配。 |
| `/test/` | `/test/` | 是 | |
| `/test` | `/test/abc` | 是 | 基于子路径 `/test` 的匹配。 |
| `/test/abc` | `/test/abc` | 是 | 基于子路径 `/test/abc` 的匹配。 |
| `/` | `/testing` | 是 | 基于单个正斜杠 (`/`) 的匹配。 |

**表 6-1：Exact 路径类型的一些路径匹配场景**

| Ingress 路径 | 请求路径 | 是否匹配？ | 注释 |
| --- | --- | --- | --- |
| `/test` | `/test` | 是 | |
| `/test1` | `/test` | 否 | `/test1` 和 `/test` 不是精确匹配。 |
| `/test` | `/test1` | 否 | `/test` 和 `/test1` 不是精确匹配。 |
| `/test/` | `/test` | 否 | 请求路径中缺少正斜杠 (`/`)。 |
| `/test` | `/test/` | 否 | 请求路径中多了一个正斜杠 (`/`)。 |
| `/test/` | `/test/` | 是 | |

### 不同类型的 Ingress 有哪些？

有三种不同的 `Ingress` 配置可用于暴露你的应用路由：

- 仅含一个 `Service` 的 `Ingress`

- 简单扇出

- 基于名称的虚拟主机

第一种是默认后端，我们曾在清单 6-10 中讨论过。第二种则在清单 6-8 和图 6-17 中进行了讨论。

### 什么是基于名称的虚拟主机？

基于名称的虚拟主机是一种 `Ingress` 配置类型，它允许你将 `Ingress` 对象配置为模拟 HTTPD 虚拟主机。本质上，使用这种 `Ingress` 配置，路由决策将根据 HTTP `Host` 头中的主机名进行。

图 6-18 展示了基于名称的虚拟主机 `Ingress`。现在，将其与图 6-17（简单扇出 `Ingress`）进行对比，图 [6-17] 显示了 `Ingress` 根据请求路径进行流量重定向，而图 [6-18] 则显示了 `Ingress` 根据 HTTP `Host` 头进行流量重定向。

![](img/606829_1_En_6_Fig18_HTML.jpg)

一个流程图。外部客户端连接到 Kubernetes 集群中的 Ingress。该 Ingress 通过主机 test1.com 和主机 test2.com 分别划分到服务 1 和服务 2，然后再分别通向一个 Pod。

图 6-18

基于名称的虚拟主机 Ingress

清单 6-11 展示了此 `Ingress` 配置的模板/规范代码。

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-name-based-virtual-hosting-ingress
spec:
  rules:
  - host: test1.com
    http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: service1
            port:
              number: 8080
  - host: test2.com
    http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: service2
            port:
              number: 8081
```

清单 6-11 显示，`Ingress` 对象为两个主机定义了路由规则：`test1.com` 和 `test2.com`。对于每个主机，`spec.rules.http.paths.pathType` 为 `Prefix`，且 `spec.rules.http.paths.path` 为 `/`，这意味着该路由路径将适用于所有针对这些主机的请求。因此，所有 `Host` 头值为 `test1.com` 的请求将被导向名为 `service1` 的服务，而所有 `Host` 头值为 `test2.com` 的请求则被导向名为 `service2` 的服务。

## 总结

节点内的每个 Pod 都会获得一个不同的 IP 地址。而 Pod 内的所有容器则共享该 Pod 的 IP 地址。这是因为 Pod 内的所有容器共享 Pod 的资源，比如网络命名空间。这种 Kubernetes 网络模型被称为“每 Pod 一个 IP”。两个 Pod 不能拥有相同的 IP 地址。

你可以将 Kubernetes 网络分类如下：

- 同一 Pod 内两个容器之间的通信：通过 `localhost` 进行。

- 不同 Pod 中的两个容器之间的通信：可以使用常规网络（如网络桥接）或 Kubernetes `Service` 来实现。

- 在集群内外暴露应用：这可以通过 Kubernetes `Service` 对象来完成。

Kubernetes `Service` 是一种将运行在一组 Pod 上的应用作为网络服务暴露的方式。一个 `Service` 会在其暴露的所有 Pod 之间对传入流量进行负载均衡。我们需要 `Service` 来暴露应用，因为 Pod 是临时性的。`Service` 有四种类型：

- `ClusterIP`

- `NodePort`

- `LoadBalancer`

- `ExternalName`

`Ingress` 是一个 Kubernetes 对象，它可以将所有应用路由整合到一个对象中。`Ingress` 控制器是管理 `Ingress` 对象的组件。与其他控制器不同，`Ingress` 控制器不会自动启动。如果 `Ingress` 控制器未运行，那么 `Ingress` 对象将无法工作。

至此，我们已经涵盖了与 Kubernetes 网络相关的所有重要概念。在下一章中，我们将开始讨论 Kubernetes 存储系统。