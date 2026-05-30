# 二、你好，Kubernetes

Kubernetes 是 Linux 容器的集群管理器。虽然 Kubernetes 支持其他类型的容器，如 Rocket，并且还将增加对更多类型的支持，但我们将只在 Docker 容器的上下文中讨论 Kubernetes。Docker 是一个开源容器虚拟化平台，用于在容器中构建、打包和运行分布式应用，容器是底层操作系统的轻量级快照。特定于应用的 Docker 映像封装了所有需要的软件，包括应用的依赖关系，并用于创建 Docker 容器以运行容器中的应用。Docker 容器相互隔离，拥有自己的网络和文件系统，并提供容器即服务(CaaS)。Docker 类似于基于虚拟化平台(如 Oracle VirtualBox 和 VMWare Player)的虚拟机，因为它是底层操作系统上的虚拟化，但不同之处在于，虽然虚拟机使用整个操作系统，但多个 Docker 容器共享内核并在主机操作系统上独立运行。Docker 容器运行在 Docker 引擎上，Docker 引擎运行在底层操作系统内核上。

在本章中，我们将使用 Hello-World 应用介绍 Kubernetes 的概念。本章包括以下几节。

*   概观
*   为什么是 Kubernetes
*   设置环境
*   强制创建应用
*   以声明方式创建应用
*   将 JSON 用于资源定义

## 概观

Kubernetes 的概念包括 Pod、服务和复制控制器，将在以下小节中进行定义。

### 什么是节点？

节点是一台运行 Kubernetes 的机器(物理的或虚拟的), Pods 可以在其上进行调度。该节点可以是主节点，也可以是工作节点之一。在安装 Kubernetes 的前一章中，只使用了一个节点。在后面的章节，第十四章中，我们将讨论如何创建一个包含主节点和工作节点的多节点集群。

### 什么是集群？

集群是节点的集合，包括运行 Kubernetes 应用的存储等其他资源。一个集群有一个 Kubernetes 主节点和零个或多个工作节点。高可用性集群由多个主节点或主节点组成。

### 什么是 Pod？

Pod 是并置在一起的容器的集合，形成一个原子单元。多个应用可以在一个 Pod 内运行，尽管 Pod 内的不同容器可以用于相同的应用，但是通常不同的容器用于不同的应用。Pod 是用于管理一组具有共享卷和网络名称空间的容器的高级抽象。Pod 中的所有应用(容器)共享相同的文件系统和 IP 地址，每个应用暴露的端口是不同的。在 Pod 中运行的应用可以在“本地主机”上相互访问。调度和复制是在 Pod 级别而不是在单个容器级别执行的。例如，如果 Pod 为不同的应用定义了两个容器，并且复制级别设置为 1，则 Pod 的单个复制副本由两个容器组成，两个应用各有一个容器。Pods 促进了资源共享和通信，否则在单独运行的 Docker 容器中使用- link 将会实现这些。由多个容器组成的容器通常用于紧密耦合的应用。例如，如果一个`nginx`应用使用 MySQL 数据库，那么这两个应用能够通过 Kubernetes 在同一个 Pod 中为每个应用运行容器来进行交互。

### 什么是服务？

服务是一个或多个提供端点的 pod 的外部接口，在端点上可以调用由服务表示的应用。服务托管在单个 IP 地址，但根据服务连接的应用提供零个或多个端点。使用标签选择器将服务连接到 pod。Pod 上有标签，具有与 Pod 标签相同的选择器表达式的服务向外部客户端表示 Pod。外部客户机不知道或不需要知道服务所代表的 pod。外部客户机只需要知道服务的名称和特定应用暴露的端口。该服务基于循环方式将对应用的请求路由到使用标签选择器/选择的一个 pod。因此，服务是对应用集合的高级抽象，留下了将请求路由到哪个 Pod 的细节。服务也可以用于负载均衡。

### 什么是复制控制器？

复制控制器管理由复制控制器定义中的“副本”设置或命令行上的`–replicas`参数指定的 pod 复制级别。复制控制器确保 Pod 副本的配置级别在任何给定时间都在运行。如果复制失败或被故意停止，新的复制会自动启动。复制控制器用于扩展集群中的单元。副本是在 Pod 级别定义的，这意味着如果 Pod 由两个容器组成，则一组两个配置的容器构成一个副本。

### 什么是标签？

标签是标识诸如 Pod、服务或复制控制器之类的资源的键值对:最常见的是 Pod。标签用于标识任务的一组资源或资源子集，例如将它们分配给服务。服务使用标签选择器来选择它们管理的窗格。例如，如果一个 Pod 被标记为“app = helloApp ”,并且服务“选择器”被设置为“app = helloApp ”,则该 Pod 由该服务表示。服务选择器是基于标签的，而不是基于它们管理的应用的类型。例如，一个服务可以代表一个运行 hello-world 应用容器并带有特定标签的 Pod。另一个 Pod 也运行 hello-world 容器，但其标签不同于服务选择器表达式，该服务不会表示该 Pod。并且运行不是 hello-world 应用但是具有与服务选择器相同的标签的应用的第三个 Pod 也将由相同的服务表示。

### 什么是选择器？

选择器是使用匹配标签来标识资源的键值表达式。如前一小节所述，服务选择器表达式“app = helloApp”将选择所有标签为“app = helloApp”的 pod。虽然通常服务定义一个选择器来选择 pod，但是服务可以被定义为不包括选择器，并且被定义为抽象其他种类的后端。支持两种选择器:基于等式的和基于集合的。选择器可以由多个需求组成，这意味着可以指定由“，”分隔的多个表达式(基于等式或基于集合)。所有的要求必须由匹配的资源来满足，例如要选择的资源的 Pod。像 Pod 这样的资源可以有附加标签，但是必须为要选择的资源指定选择器中的标签。基于等式的选择器更常用，也是本书中使用的，它支持=，！=、==运算符，=与==同义。

### 什么是名字？

名称标识了一个资源。名称不同于标签。为了将资源与服务匹配，使用标签而不是名称。

### 什么是名称空间？

名称空间是名称之上的一个级别，用于区分项目或团队的一组资源，以防止名称冲突。不同命名空间内的资源可以具有相同的名称，但是一个命名空间内的资源具有不同的名称。

### 什么是卷？

卷是容器文件系统中的一个目录。卷可以用来存储数据。Kubernetes 卷从 Docker 卷演变而来。

### 为什么是 Kubernetes？

Docker containers 为应用引入了一个新的模块化和流动性级别，提供了对应用(包括依赖项)的打包，以及跨不同环境传输和运行应用。但是随着 Docker 容器在生产中的使用，实际问题变得很明显，例如哪个容器在哪个节点上运行(调度)，如何增加/减少应用的运行容器的数量(伸缩)，以及如何在容器内通信。Kubernetes 旨在克服容器集群管理的所有这些和其他实际问题。Kubernetes 实时提供动态容器集群编排。Kubernetes 作为集群管理器提供了以下好处。

*   微服务，将应用分解成更小的、可管理的、可扩展的组件，供具有不同需求的群体使用。
*   容错群集，其中如果一个 Pod 副本出现故障(例如，由于节点故障)，另一个副本会自动启动。
*   水平扩展，通过修改复制控制器中的“副本”设置或使用`kubectl scale`命令中的`–replicas`参数，可以运行 Pod 的更多或更少副本。
*   更高的资源利用率和效率。
*   关注点分离。服务开发团队不需要与集群基础设施团队交互。

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)
*   Kubernetes(1.01 版)

我们使用了从 AMI Ubuntu Server 14.04 LTS (HVM)创建的 Amazon EC2 Linux 实例，SSD 卷类型- ami-d05e75b8。

SSH 登录到 Ubuntu 界面(公共 IP 地址因用户不同而不同，本章可能会用到多个 IP 地址)。

```
ssh -i "docker.pem" ubuntu@54.152.82.142
```

按照第一章所述安装 Docker，启动 Docker 引擎，并使用以下命令验证其状态。

```
sudo service docker start
sudo service docker status
```

按照第一章所述，安装 kubectl 并启动 Kubernetes 集群管理器。使用以下命令输出 Kubernetes 集群信息。

```
kubectl cluster-info
```

在图 2-1 中，Kubernetes Master 在`http://localhost:8080`运行。

![A418863_1_En_2_Fig1_HTML.gif](img/A418863_1_En_2_Fig1_HTML.gif)

图 2-1。Getting Cluster Info

在下面几节中，我们将使用 Kubernetes 集群管理器运行一个`hello-world`应用。可以在命令行上使用`kubectl`工具强制运行应用，或者使用 Pod、复制控制器和服务的定义文件以声明方式运行应用。我们将讨论每一种方法。本章及后续章节都使用`kubectl`工具，完整的命令参考可在 [`https://cloud.google.com/container-engine/docs/kubectl/`](https://cloud.google.com/container-engine/docs/kubectl/) 找到。

## 强制创建应用

当 Kubernetes 主程序在`http://localhost:8080`上运行时，如前一节所述，运行下面的`kubectl run`命令，使用映像`tutum/hello-world`运行一个`hello-world`应用。`–s`选项指定了 Kubernetes API 服务器主机和端口。`–image`命令参数指定 Docker 映像作为`tutum/hello-world`运行。`–replicas`参数指定要创建的副本数量为 1。即使没有指定`–replicas`参数，也会创建一个复制控制器。默认的副本数量是 1。`–port`参数将应用所在的容器端口指定为 80。

```
kubectl -s http://localhost:8080 run hello-world --image=tutum/hello-world --replicas=1 --port=80
```

一个名为`hello-world`的新应用容器被创建，如图 2-2 所示。还创建了一个名为“hello-world”的复制控制器。Pod 是隐式创建的，并且标签“run = hello-world”被添加到 Pod 中。创建的副本数量为 1。复制控制器的选择器字段也被设置为“run=hello-world”。由复制控制器管理的 pod 必须指定与在复制控制器级别指定的选择器相同的标签。默认情况下，复制控制器选择器设置为与 Pod 标签相同的表达式。

![A418863_1_En_2_Fig2_HTML.gif](img/A418863_1_En_2_Fig2_HTML.gif)

图 2-2。

Creating an Application including a Replication Controller and Pod Replica/s

创建的复制控制器可以用以下命令列出。

```
kubectl get rc
```

`hello-world`复制控制器列表如图 2-3 所示。

![A418863_1_En_2_Fig3_HTML.gif](img/A418863_1_En_2_Fig3_HTML.gif)

图 2-3。

Listing the Replication Controllers

使用以下命令列出创建和启动的 pod。

```
kubectl get pods
```

创建的单个 Pod 被列出，如图 2-4 所示。Pod 名称是自动分配的。会列出 Pod 状态“正在运行”,但 Pod 可能仍未就绪且不可用。“就绪”列值 0/1 表示 Pod 中的 1 个容器中有 0 个已就绪，这意味着 Pod 已创建并正在运行，但尚未就绪。Pod 可能需要几秒钟才能准备好。

![A418863_1_En_2_Fig4_HTML.gif](img/A418863_1_En_2_Fig4_HTML.gif)

图 2-4。

Listing the Pods

几秒钟或一分钟后再次运行相同的命令。

```
kubectl get pods
```

如图 2-5 中就绪栏的 1/1 所示，Pod 被列为就绪。“就绪”列中的值 1/1 表示 Pod 中的 1 个容器中的 1 个已经就绪。就绪列值的语法是`nReady/nTotal`，这意味着 Pod 中所有`nTotal`容器中的`nReady`已经就绪。例如，Kubernetes Pod `k8s-master-127.0.0.1`的就绪列值为 3/3，这意味着 Kubernetes Pod 中的 3 个容器中有 3 个已经就绪。

![A418863_1_En_2_Fig5_HTML.gif](img/A418863_1_En_2_Fig5_HTML.gif)

图 2-5。

Listing a Pod as ready with all containers in the Pod as ready

运行 Pod 和复制控制器不会隐式创建服务。在下一小节中，我们将为`hello-world`应用创建一个服务。

### 创建服务

使用`kubectl expose`命令创建一个 Kubernetes 服务，该命令从一个 Pod、复制控制器或另一个服务创建一个服务。因为我们创建了一个名为`hello-world`的复制控制器，所以使用下面的命令创建一个服务，其中公开服务的端口设置为 8080，服务类型为`LoadBalancer`。

```
kubectl expose rc hello-world --port=8080 --type=LoadBalancer
```

一个名为`hello-world`的 Kubernetes 服务被创建，如图 2-6 所示。服务标签和选择器也被设置。图 2-6 中列出的服务选择器被设置为与复制控制器选择器相同的表达式`run=hello-world`，如图 2-3 所示，这意味着服务管理复制控制器`hello-world`中的 pod。

![A418863_1_En_2_Fig6_HTML.gif](img/A418863_1_En_2_Fig6_HTML.gif)

图 2-6。

Creating a Kubernetes Service

不同类型的服务是`ClusterIp`、`NodePort`和`LoadBalancer`，默认为`ClusterIP`，如表 2-1 中所述。

表 2-1。

Types of Services

| 通用式 | 描述 |
| --- | --- |
| `ClusterIp`(群集 Ip) | 仅使用群集内部 IP。 |
| 节点端口 | 除了群集之外，IP 还在群集的每个节点上公开服务。 |
| `LoadBalancer`(负载均衡器) | 除了在集群内部 Ip 和集群上每个节点的端口上公开服务之外，还请求云提供商为服务提供负载均衡器。负载均衡器平衡服务中各单元之间的负载。 |

用下面的命令列出所有 Kubernetes 服务。

```
kubectl get services
```

除了用于 kubernetes 集群管理器的“Kubernetes”服务之外，还创建了一个“hello-world”服务，如图 2-7 所示。

![A418863_1_En_2_Fig7_HTML.gif](img/A418863_1_En_2_Fig7_HTML.gif)

图 2-7。

Listing the Services

### 描述一个 Pod

使用从`kubectl get pods`命令结果中的名称列获得的 Pod 名称`hello-world-syrqz`，使用`kubectl describe pod`命令列出关于 Pod 的详细信息。

```
kubectl describe pod hello-world-syrqz
```

如图 2-8 所示，列出了包括 IP 地址在内的 Pod 的详细信息。Pod 有一个标签`run=hello-world`，它与复制控制器`selector`相同，也与服务`selector`相同，这意味着复制控制器例如在扩展 Pod 的集群时管理 Pod，服务向外部客户端表示 Pod。

![A418863_1_En_2_Fig8_HTML.gif](img/A418863_1_En_2_Fig8_HTML.gif)

图 2-8。

Describing a Pod

接下来，我们将使用 IP 字段中列出的 IP 地址`172.0.17.2`调用应用。

### 调用 Hello-World 应用

使用图 2-8 中列出的应用 IP，通过以下`curl`命令，可以调用`hello-world`应用。

```
curl 172.17.0.2
```

应用的 HTML 输出如图 2-9 所示。

![A418863_1_En_2_Fig9_HTML.gif](img/A418863_1_En_2_Fig9_HTML.gif)

图 2-9。

Invoking a Application using Pod IP with curl

为了在浏览器中显示 HTML 输出，我们需要使用 URL `172.17.0.2:80` 从浏览器中调用应用。如果 Amazon EC2 Ubuntu 实例上没有浏览器（默认情况下没有），我们需要使用本地端口转发建立一个到应用 IP 地址的 SSH 隧道。获取 Amazon EC2 实例的公共 DNS（示例中的 `ec2-52-91-200-41.compute-1.amazonaws.com`），并运行以下命令来建立从本地机器到 `172.17.0.2:80 host:port` 的 SSH 隧道。`–L` 表示本地端口转发用于将本地端口 80 转发到 `172.17.0.2:80`。

```
ssh -i "docker.pem" -f -nNT -L 80:172.17.0.2:80 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

在本地机器的浏览器中调用 URL `http://localhost`。来自 `hello-world` 应用的 HTML 输出显示如图 2-10 所示。主机名与图 2-5 中的 Pod 名称相同。

![A418863_1_En_2_Fig10_HTML.gif](img/A418863_1_En_2_Fig10_HTML.gif)

图 2-10。在浏览器中调用 Hello-World 应用

### 扩展应用

当我们创建副本设置为 1 的 `hello-world` 应用时，默认情况下会创建一个复制控制器。接下来，我们将把 pod 的数量增加到 4 个。`kubectl scale` 命令用于扩展复制控制器。运行以下命令将复制控制器 `hello-world` 扩展到 4 个。

```
kubectl scale rc hello-world --replicas=4
```

随后，使用以下命令列出 pod。

```
kubectl get pods
```

额外的窗格会被列出，但一些新窗格可能会以各种状态列出，如运行但未就绪，或映像就绪和容器创建，如图 2-11 所示。

![A418863_1_En_2_Fig11_HTML.gif](img/A418863_1_En_2_Fig11_HTML.gif)

图 2-11。使用复制控制器扩展 Pod 集群

几秒钟后，再次运行相同的命令来列出 pod。

```
kubectl get pods
```

如果吊舱已经启动，所有吊舱都以状态->运行和就绪状态 1/1 列出，如图 2-12 所示。缩放到 4 个副本不会创建 4 个新的 Pod，但是 Pod 的总数会缩放到 4，并且最初创建的单个 Pod 会包含在 4 个新的缩放副本中。

![A418863_1_En_2_Fig12_HTML.gif](img/A418863_1_En_2_Fig12_HTML.gif)

图 2-12。列出所有处于运行和就绪状态的 Pod

使用以下命令描述 `hello-world` 服务。

```
kubectl describe svc hello-world
```

如图 2-13 所示，列出服务名称、标签、选择器、类型、IP 和端点。可以使用各种 Pod 副本的端点来调用服务。

![A418863_1_En_2_Fig13_HTML.gif](img/A418863_1_En_2_Fig13_HTML.gif)

图 2-13。描述服务 hello-world

如前所述，为新添加的端点设置带端口转发的 SSH 隧道。下面的命令在 Amazon EC2 实例上建立一个 SSH 隧道，从 `localhost` 端口 8081 转发到 `172.17.0.3:80`。

```
ssh -i "docker.pem" -f -nNT -L 8081:172.17.0.3:80 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

随后在 url 为 `http://localhost:8081` 的本地机器上的浏览器中调用 `hello-world` 应用，显示如图 2-14 所示的应用输出。

![A418863_1_En_2_Fig14_HTML.gif](img/A418863_1_En_2_Fig14_HTML.gif)

图 2-14。在本地浏览器中调用应用

类似地，来自本地机器的以下命令建立了一个 SSH 隧道，在 Amazon EC2 实例上从 `localhost` 端口 8082 到 `172.17.0.4:80` 进行端口转发。

```
ssh -i "docker.pem" -f -nNT -L 8082:172.17.0.4:80 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

随后使用 url `http://localhost:8082` 调用 `hello-world` 应用，显示如图 2-15 所示的应用输出。

![A418863_1_En_2_Fig15_HTML.gif](img/A418863_1_En_2_Fig15_HTML.gif)

图 2-15。在本地浏览器中调用第二个服务端点

### 删除复制控制器

可以使用以下命令删除复制控制器 `hello-world`。

```
kubectl delete rc hello-world
```

复制控制器被删除，如图 2-16 所示。随后调用以下命令列出复制控制器。

![A418863_1_En_2_Fig16_HTML.gif](img/A418863_1_En_2_Fig16_HTML.gif)

图 2-16。删除复制控制器

```
kubectl get rc
```

`hello-world` 复制控制器未列出，如图 2-16 所示。

删除复制控制器会删除复制控制器以及与复制控制器相关联的 pod，但不会删除代表复制控制器的服务。`kubectl get services` 命令仍然列出服务，如图 2-17 所示。

![A418863_1_En_2_Fig17_HTML.gif](img/A418863_1_En_2_Fig17_HTML.gif)

图 2-17。删除复制控制器不会删除服务

### 删除服务

要删除服务 `hello-world`，运行以下命令。

```
kubectl delete svc hello-world
```

随后调用以下命令来列出服务。

```
kubectl get services
```

前两个命令的输出如图 2-18 所示，没有列出 `hello-world` 服务。

![A418863_1_En_2_Fig18_HTML.gif](img/A418863_1_En_2_Fig18_HTML.gif)

图 2-18。删除 hello-world 服务

## 以声明方式创建应用

接下来，我们将使用 Pod、服务和复制控制器的定义文件，以声明方式创建相同的 hello-world 应用。定义文件可以在 YAML 或 JSON 中配置。我们最初使用了 YAML，后来也讨论了 JSON 替代方案。

### 创建 Pod 定义

创建一个 `hello-world.yaml` 文件，并在文件中指定一个 Pod 的定义。对于 `hello-world` 应用，使用下面的定义，其中 `apiVersion` 映射用于 API 模式版本（`v1`），`kind` 映射是资源并被设置为 `Pod`。元数据映射指定 Pod 的元数据，并将名称设置为 `hello-world`（任意）。`spec` 映射指定了 Pod 行为。`spec`->-`containers` 映射指定要运行的映像集合。`hello-world.yaml` 为映像 `tutum/hello-world` 指定一个容器。容器名被设置为 `hello-world`，容器 `ports` 映射是一个端口列表，8080 端口只有一个 `containerPort` 映射。

```
apiVersion: v1
kind: Pod
metadata:
  name: hello-world
spec:
  containers:
    - image: tutum/hello-world
      name: hello-world
      ports:
        - containerPort: 8080
```

上述内容等效于以下命令。

```
kubectl run hello-world --image=tutum/hello-world --port=8080
```

在`hello-world.yaml`中只使用了少数模式元素。完整的 Pod 模式参见 [`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_pod`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_pod)。

接下来，使用带有以下`kubectl create`命令的`hello-world.yaml`定义文件创建`hello-world`应用。`–validate`选项验证 Pod 定义文件。YAML 皮棉验证器( [`http://www.yamllint.com/`](http://www.yamllint.com/) )可用于验证`hello-world.yaml`中的 YAML 语法。语法验证不会验证定义文件是否符合 Pod 架构。

```
kubectl create -f hello-world.yaml --validate
```

名为`hello-world`的 Pod 被创建，如图 2-19 所示。

![A418863_1_En_2_Fig19_HTML.gif](img/A418863_1_En_2_Fig19_HTML.gif)

图 2-19。Creating a Pod using a Definition File

使用以下命令列出 Pod，无论 Pod 是如何创建的，该命令都是相同的。

```
kubectl get pods
```

`hello-world`吊舱被列出，如图 2-20 所示。最初，Pods 可能没有准备好- > 1/1。就绪列值“0/1”意味着 Pod 中的 1 个容器中的 0 个已经就绪。

![A418863_1_En_2_Fig20_HTML.gif](img/A418863_1_En_2_Fig20_HTML.gif)

图 2-20。Listing the Pods soon after creating the Pods

几秒钟后再次运行相同的命令。

```
kubectl get pods
```

`hello-world`箱被列为“运行中”状态，就绪状态为“1/1”，这意味着箱中 1 个容器中的 1 个已经就绪，如图 2-21 所示。

![A418863_1_En_2_Fig21_HTML.gif](img/A418863_1_En_2_Fig21_HTML.gif)

图 2-21。Listing the Pod as Ready and Running

使用以下命令描述`hello-world` Pod。

```
kubectl describe pod hello-world
```

前面命令的输出如图 2-22 所示。

![A418863_1_En_2_Fig22_HTML.gif](img/A418863_1_En_2_Fig22_HTML.gif)

图 2-22。Describing the hello-world Pod

使用 IP `172.17.0.2`调用`hello-world` Pod 应用。

```
curl 172.17.0.2
```

来自`hello-world`应用的 HTML 输出如图 2-23 所示。

![A418863_1_En_2_Fig23_HTML.gif](img/A418863_1_En_2_Fig23_HTML.gif)

图 2-23。Invoking the hello-world Application with curl

设置从本地机器到`hello-world` Pod 的 IP 地址的端口转发。

```
ssh -i "docker.pem" -f -nNT -L 80:172.17.0.2:80 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

随后在本地机器的浏览器中调用 url `http://localhost:80`来显示应用的 HTML 输出，如图 2-24 所示。默认的超文本传输协议端口为 80，在 URL 中被省略，如图 2-24 所示。

![A418863_1_En_2_Fig24_HTML.gif](img/A418863_1_En_2_Fig24_HTML.gif)

图 2-24。Invoking the hello-world Application in a Browser on a local machine

### 创建服务定义

我们创建了一个 Pod 定义文件并启动了一个 Pod，但是该 Pod 不与任何服务或复制控制器相关联。外部客户端必须直接访问 Pod，并且不能仅通过一个不关联的 Pod 来扩展应用。创建如下所示的服务定义文件`hello-world-service.yaml`。如果复制和粘贴本章和其他章节中列出的 YAML 文件，建议在应用中使用之前使用 YAML Lint ( [`http://www.yamllint.com/`](http://www.yamllint.com/) )来格式化文件。

```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: hello-world
  name: hello-world
spec:
  ports:
    -
      name: http
      port: 80
      targetPort: http
  selector:
    app: hello-world
  type: LoadBalancer
```

服务定义文件的主要映射是`kind`、`metadata`和`spec`。`kind`被设置为`Service`以指示 Kubernetes 服务。标签`app`和`name`构成了元数据。`spec`映射包括名为`http`的端口 80 的`ports`映射。可选地，可以设置一个`targetPort`，默认为与端口相同的值。`selector`是`spec`中的主映射，指定了用于选择通过服务公开的 pod 的映射。`app:hello-world`选择器意味着所有标签为`app=hello-world`的 pod 被选中。定义文件可以在 vi 编辑器中创建，并用`:wq`命令保存，如图 2-25 所示。

![A418863_1_En_2_Fig25_HTML.gif](img/A418863_1_En_2_Fig25_HTML.gif)

图 2-25。Service Definition File hello-world-service.yaml

在 [`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_service`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_service) 可以找到 Kubernetes 服务模式的完整参考。

使用定义文件和`kubectl create`命令创建一个服务。

```
kubectl create -f hello-world-service.yaml
```

`hello-world`服务被创建，如图 2-26 所示。

![A418863_1_En_2_Fig26_HTML.gif](img/A418863_1_En_2_Fig26_HTML.gif)

图 2-26。Creating the hello-world Service using the Definition File

使用以下命令列出服务。

```
kubectl get services
```

除了`kubernetes`服务外，还列出了`hello-world`服务，如图 2-27 所示。

![A418863_1_En_2_Fig27_HTML.gif](img/A418863_1_En_2_Fig27_HTML.gif)

图 2-27。Listing the hello-world Service

用下面的命令描述`hello-world`服务。

```
kubectl describe svc hello-world
```

列出服务名、名称空间、标签、选择器、类型、Ip，如图 2-28 所示。因为使用 Pod 定义文件创建的`hello-world` Pod 不包含与服务选择器匹配的标签，所以它不由服务管理。由于`hello-world`服务没有管理任何 pod，因此没有列出端点。

![A418863_1_En_2_Fig28_HTML.gif](img/A418863_1_En_2_Fig28_HTML.gif)

图 2-28。Describing the hello-world Service

### 创建复制控制器定义

接下来，我们将创建一个复制控制器，并将复制控制器标记为与之前创建的服务选择器相匹配。创建服务定义文件`hello-rc.yaml`。复制控制器的种类映射是`ReplicationController`。`spec`映射中的`replicas`子映射被设置为 2，以从`spec`中指定的 Pod 创建两个副本。模板->元数据->标签中至少有一个标签必须与服务定义文件中的服务选择器相匹配，以便服务公开 Pod。因为`hello-world`服务中的服务选择器是`app:hello-world`，所以将`app:hello-world`标签添加到复制控制器模板中。YAML 的`app:hello-world`设置翻译成`app=hello-world`。该模板可以定义一个或多个容器，这些容器将被包括在从复制控制器创建的 Pod 中。我们只为映像`tutum/hello-world`的一个容器包含了容器定义。下面列出了`hello-rc.yaml`。可以使用 YAML lint ([`http://www.yamllint.com/`](http://www.yamllint.com/)) 来验证 YAML 语法。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: hello-world
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
        -
          image: tutum/hello-world
          name: hello-world
          ports:
            -
              containerPort: 8080
              name: http
```

在 [`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_replicationcontroller`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_replicationcontroller) 可以获得复制控制器的完整方案。

使用带有`kubectl create`命令的定义文件创建复制控制器，该命令与用于创建 Pod 和服务的命令相同。

```bash
kubectl create -f hello-rc.yaml
```

随后运行以下命令列出复制控制器。

```bash
kubectl get rc
```

一个`hello-world`复制控制器被创建并被列出，如图 2-29 所示。根据定义文件中的指定，副本的数量列为 2。

![A418863_1_En_2_Fig29_HTML.gif](img/A418863_1_En_2_Fig29_HTML.gif)

图 2-29。Creating a Replication Controller

使用以下命令列出使用复制控制器创建的 pod。

```bash
kubectl get pods
```

从定义文件创建的两个 pod 被列出，如图 2-30 所示。创建了 Pod 定义文件的 Pod 也会列出，但不会与复制控制器相关联。最初，一些或所有新的吊舱可能被列为未准备好，如图 2-30 中一个吊舱的准备好列中的 0/1 值所示。

![A418863_1_En_2_Fig30_HTML.gif](img/A418863_1_En_2_Fig30_HTML.gif)

图 2-30。Listing the Pods soon after creating a Replication Controller

几秒钟后再次调用相同的命令来列出窗格。

```bash
kubectl get pods
```

如图 2-31 所示，所有吊舱被列为就绪-> 1/1 并正在运行。

![A418863_1_En_2_Fig31_HTML.gif](img/A418863_1_En_2_Fig31_HTML.gif)

图 2-31。Listing all the Pods as Running and Ready

要描述`hello-world`服务，请运行以下命令。

```bash
kubectl describe service hello-world
```

包括端点在内的服务细节如图 2-32 所示。服务选择器是`app = hello-world`，服务端点是`172.17.0.3:8080`和`172.17.0.4:8080`。

![A418863_1_En_2_Fig32_HTML.gif](img/A418863_1_En_2_Fig32_HTML.gif)

图 2-32。Describing the Service hello-world

前面所有创建`hello-world`复制控制器的命令，列出了它与图 2-33 中所示的`hello-world`服务的关联。

![A418863_1_En_2_Fig33_HTML.gif](img/A418863_1_En_2_Fig33_HTML.gif)

图 2-33。Summary of Commands to create a Replication Controller

### 调用 Hello-World 应用

可以使用图 2-33 中服务描述中列出的服务端点来调用与 hello-world 复制控制器和同名服务相关联的 pod。例如，用下面的`curl`命令调用`172.17.0.3`端点。

```bash
curl 172.17.0.3
```

Pod 的 HTML 输出得到如图 2-34 所示的输出。

![A418863_1_En_2_Fig34_HTML.gif](img/A418863_1_En_2_Fig34_HTML.gif)

图 2-34。HTML Output from invoking the hello-world Application with curl

类似地，用下面的 curl 命令调用`172.17.0.4`端点。

```bash
curl 172.17.0.4
```

另一个 Pod 的 HTML 输出如图 2-35 所示。

![A418863_1_En_2_Fig35_HTML.gif](img/A418863_1_En_2_Fig35_HTML.gif)

图 2-35。Invoking another Service Endpoint with curl

要在本地计算机上的浏览器中调用服务端点，请为服务端点配置本地端口转发。

```bash
ssh -i "docker.pem" -f -nNT -L 8081:172.17.0.3:8080 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
ssh -i "docker.pem" -f -nNT -L 8082:172.17.0.4:8080 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

随后在本地机器上的浏览器中调用`localhost:8081` URL，如图 2-36 所示，以显示端点`172.17.0.3:8080`处 Pod 的 HTML 输出。

![A418863_1_En_2_Fig36_HTML.gif](img/A418863_1_En_2_Fig36_HTML.gif)

图 2-36。Invoking the hello-world Application in a Local machine Browser with its Service Endpoint

类似地，在本地机器上的浏览器中调用`localhost:8082` URL，如图 2-37 所示，以显示端点`172.17.0.4:8080`处 Pod 的 HTML 输出。

![A418863_1_En_2_Fig37_HTML.gif](img/A418863_1_En_2_Fig37_HTML.gif)

图 2-37。Invoking another Service Endpoint in a Browser

### 扩展应用

例如，要将`hello-world`复制控制器扩展到 6 个副本，请运行下面的`kubectl scale`命令。

```bash
kubectl scale rc hello-world --replicas=6
```

如图 2-38 所示的“缩放”输出表示复制控制器已被缩放。

![A418863_1_En_2_Fig38_HTML.gif](img/A418863_1_En_2_Fig38_HTML.gif)

图 2-38。Scaling an Application

当复制控制器扩展到 6 个时，hello-world 复制控制器的 pod 数量会增加。要列出窗格，请运行以下命令。

```bash
kubectl get pods
```

除了最初使用 Pod 定义文件创建的`hello-world` Pod 之外，还列出了六个 Pod，如图 2-39 所示。前面的命令可能需要运行多次才能列出所有状态为 Running、就绪状态为 1/1 的 pod。`hello-world` Pod 与`hello-world`复制控制器没有关联，因为它不包含与复制控制器中的选择器标签(与模板标签相同)相匹配的标签。

![A418863_1_En_2_Fig39_HTML.gif](img/A418863_1_En_2_Fig39_HTML.gif)

图 2-39。

Listing Pods after Scaling

在前面的例子中，我们放大了复制控制器，但是`kubectl scale`命令也可以用来缩小复制控制器。例如，将`hello-world`复制控制器缩减为 2 个副本。

```
kubectl scale rc hello-world --replicas=2
```

随后列出 POD。

```
kubectl get pods
```

除了图 2-40 所示的`hello-world` Pod 之外，副本的数量被列为 2。

![A418863_1_En_2_Fig40_HTML.gif](img/A418863_1_En_2_Fig40_HTML.gif)

图 2-40。

Scaling Down to 2 Replicas

## 将 JSON 用于资源定义

在前面的部分中，我们使用了 YAML 格式来创建 Pod、服务和复制控制器定义文件。定义文件可以用 JSON 格式开发。`YAMLToJSON`实用程序( [`http://yamltojson.com/`](http://yamltojson.com/) )可用于从 YAML 转换为 JSON，`JSON lint` ( [`http://jsonlint.com/`](http://jsonlint.com/) )可用于验证 JSON。在 [`http://jsontoyaml.com/`](http://jsontoyaml.com/) 也有一个 JSON 到 YAML 的实用程序。列出了`hello-world`服务的 JSON 定义文件`hello-world-service.json`:

```
{
  "apiVersion": "v1",
  "kind": "Service",
  "metadata": {
    "name": "hello-world",
    "labels": {
      "app": "hello-world"
    }
  },
  "spec": {
    "ports": [
      {
        "name": "http",
        "port": 80,
        "targetPort": "http"
      }
    ],
    "selector": {
      "app": "hello-world"
    },
    "type": "LoadBalancer"
  }
}
```

使用`vi`编辑器创建一个`hello-world-service.json`文件，并将前面的清单复制并粘贴到该文件中。使用`:wq`保存文件，如图 2-41 所示。

![A418863_1_En_2_Fig41_HTML.gif](img/A418863_1_En_2_Fig41_HTML.gif)

图 2-41。

Service Definition File in JSON Format

删除之前创建的`hello-world`服务和`hello-world`复制控制器。运行以下命令，从 JSON 格式定义文件创建服务。

```
kubectl create –f hello-world-service.json
```

`hello-world`服务被创建，如图 2-42 所示。

![A418863_1_En_2_Fig42_HTML.gif](img/A418863_1_En_2_Fig42_HTML.gif)

图 2-42。

Creating a Service from the JSON Definition File

随后列出所有的 Kubernetes 服务。

```
kubectl get services
```

`hello-world`服务列表如图 2-43 所示。

![A418863_1_En_2_Fig43_HTML.gif](img/A418863_1_En_2_Fig43_HTML.gif)

图 2-43。

Listing the Service s

复制控制器定义文件`hello-rc.json`的 JSON 格式版本如下。

```
{
  "apiVersion": "v1",
  "kind": "ReplicationController",
  "metadata": {
    "name": "hello-world"
  },
  "spec": {
    "replicas": 2,
    "template": {
      "metadata": {
        "labels": {
          "app": "hello-world"
        }
      },
      "spec": {
        "containers": [
          {
            "image": "tutum/hello-world",
            "name": "hello-world",
            "ports": [
              {
                "containerPort": 8080,
                "name": "http"
              }
            ]
          }
        ]
      }
    }
  }
}
```

在`vi`编辑器中创建`hello-rc.json`文件，用`:wq`保存，如图 2-44 所示。

![A418863_1_En_2_Fig44_HTML.gif](img/A418863_1_En_2_Fig44_HTML.gif)

图 2-44。

Creating the hello-rc.json File in vi Editor

删除所有以前创建的 pod 和复制控制器。运行以下命令来创建`hello-world`复制控制器。

```
kubectl create –f hello-rc.json
```

如图 2-45 所示创建`hello-world`复制控制器。随后运行以下命令列出复制控制器。

![A418863_1_En_2_Fig45_HTML.gif](img/A418863_1_En_2_Fig45_HTML.gif)

图 2-45。

Creating a Replication Controller from the JSON format Definition File

```
kubectl get rc
```

`hello-world`复制控制器列表如图 2-45 所示。使用以下命令列出复制控制器创建的 pod。

```
kubectl get pods
```

由于`replicas`设置为 2，两个吊舱被列出，如图 2-45 所示。

用下面的命令描述`hello-world`服务。

```
kubectl describe svc hello-world
```

因为`hello-world`复制控制器上的标签与服务选择器相匹配，所以使用复制控制器创建的两个 pod 由服务来表示，并且在服务中具有端点，如图 2-46 所示。

![A418863_1_En_2_Fig46_HTML.gif](img/A418863_1_En_2_Fig46_HTML.gif)

图 2-46。

Describing the hello-world Service

使用`curl`命令调用服务端点，如下所示。

```
curl 172.17.0.2
```

`curl`命令的 HTML 输出如图 2-47 所示。

![A418863_1_En_2_Fig47_HTML.gif](img/A418863_1_En_2_Fig47_HTML.gif)

图 2-47。

Invoking the hello-world Application with curl

设置到服务端点的本地端口转发。

```
ssh -i "docker.pem" -f -nNT -L 80:172.17.0.2:8080 ubuntu@ec2-52-91-200-41.compute-1.amazonaws.com
```

随后在本地机器的浏览器中调用服务端点来显示 HTML 输出，如图 2-48 所示。

![A418863_1_En_2_Fig48_HTML.gif](img/A418863_1_En_2_Fig48_HTML.gif)

图 2-48。

# Displaying hello-world Application HTML in a Browser

## 摘要

在本章中，我们介绍了 Kubernetes 的概念，如 Pod、服务、复制控制器、标签和选择器。我们还开发了一个 hello-world 应用，既可以在命令行上强制使用，也可以使用定义文件以声明方式使用。我们讨论了定义文件支持的两种不同格式：YAML 和 JSON。在下一章，我们将讨论在 Pod 定义中使用环境变量。