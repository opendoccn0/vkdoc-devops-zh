# 三、Kubernetes

容器之旅的第一部分是选择容器运行时，了解它的来龙去脉，以及容器化应用。下一个级别是准备在企业级别的生产中运行容器。为了在生产中运行容器，您将需要一个编排平台。

应用的容器化通常包括将应用从整体架构解耦到基于微服务的架构中，组件分散在多个容器中。这导致需要管理数百甚至数千个容器，其中许多共享相同生命周期的容器需要一起管理。

编排平台是管理容器生命周期的解决方案。编排平台控制和自动化动态企业环境中的容器，包括以下功能:

*   供应节点
*   实例化和调度容器
*   容器可用性和冗余
*   跨节点均匀分布容器
*   跨容器的资源分配
*   根据需要扩展集群节点
*   主机和容器运行状况和性能监控
*   根据需要放大或移除容器
*   如果主机上的资源不足，或者主机出现故障，则根据需要在主机之间移动容器
*   跨容器服务发现的负载均衡
*   对容器中运行的服务的外部访问
*   与运行应用的容器相关的应用配置管理

市面上有很多编排平台。进入 Kubernetes，最流行的容器编排平台。Kubernetes 由 Google 创建，旨在在您选择的环境中工作，如裸机服务器、虚拟服务器和公共云上的本地环境。

Kubernetes 已经成为容器编排平台的黄金标准；事实上，三大云提供商 AWS、GCP 和 Azure 也都提供托管的 Kubernetes 服务。Kubernetes 是一个紧密集成的平台，包括托管 Kubernetes 组件、Docker 运行时或莫比运行时，以及提供主机节点和容器的编排。

Kubernetes 的主要特点包括

*   容器的部署和复制
*   缩放容器
*   容器的负载均衡
*   集群中节点的滚动升级
*   故障容器的弹性和自动重新调度
*   容器网络港口对外开放

Kubernetes 的建筑可以看作是复杂的。该架构确实有许多可移动的部分，理解它们很重要。图 3-1 是 Kubernetes 架构的可视化表示。

![img/484429_1_En_3_Fig1_HTML.jpg](img/484429_1_En_3_Fig1_HTML.jpg)

图 3-1

不可思议的建筑

作为使用 Azure Kubernetes Service (AKS)的先驱，最好对 Kubernetes 有一个扎实的了解。在本章的以下几节中，我们将深入探讨 Kubernetes 的各种组件。

## 无缝接口

有多种方式与 Kubernetes 交互。Kubernetes 有一个 REST API，您可以使用 REST 调用直接与 API 交互。有一些第三方工具利用这种方法，比如 Rancher 将 Kubernetes 管理引入 Rancher 接口。

第二种最常见的与 Kubernetes 交互的方式是通过 `kubectl` 命令行接口。在 Kubernetes 中，您几乎可以使用 `kubectl` 做任何事情。使用 `kubectl` 可以执行的一些任务包括部署 pod、检查和管理集群资源、处理节点、查看日志和升级集群。在第四章“kubectl 概述”中，您将更深入地了解 `kubectl`。

除了 `kubectl` 命令行界面，Kubernetes 还有一个基于 web 的用户界面，称为 Kubernetes 仪表板。该仪表板可用于 Kubernetes 的基本管理操作。您可以管理诸如 pod、部署、作业、节点、卷、副本集等资源。它还可以用来获取 Kubernetes 资源的状态和健康信息。图 3-2 是 Kubernetes 仪表盘的截图。

![img/484429_1_En_3_Fig2_HTML.jpg](img/484429_1_En_3_Fig2_HTML.jpg)

图 3-2

Kubernetes 的控制板

## Docker 运行时

运行容器需要运行时。Kubernetes 支持 Docker 和 RKT 运行时。正如本书第一章“Docker 容器内部”所述，容器领域中最广泛采用的运行时是 Docker。在 Kubernetes 中，你会发现最常见的运行时是 Docker。使用 Docker，您可以运行基于 Linux 或 Windows 的容器。在 Kubernetes 中运行 Docker 时，也可以运行 Linux 或 Windows 容器。

## 主节点概述

在 Kubernetes 中，有一个控制和协调集群的主节点。主节点本质上负责管理集群。这个主节点协调集群中发生的任何活动，例如供应节点、节点到节点的通信、充当与 Kubernetes 的接口、调度节点上的容器、维护容器的期望状态以及通过滚动更新工作的应用，等等。以下是构成主节点的组件:

*   `Etcd` 是一个简单的、分布式的、一致的键值存储。`Etcd` 存储关于 Kubernetes 集群的数据。它存储数据，如节点、单元、计划作业、服务、API 对象、名称空间和有关集群的其他配置。为了保持安全，只能通过 API 服务器组件访问它。

*   `Apiserver` 是 Kubernetes 集群所有 REST 请求的中心入口点。REST 请求可用于控制集群，并对组件(如 pod、部署、副本集、服务等)执行操作。`Apiserver` 还用于与 `etcd` 通信。

*   `Kube-controller-manager` 监视 Kubernetes 集群的共享状态，并根据需要进行更改，以确保集群符合所需状态。例如，确保当前正在运行的 pod 数量正确，并且如果 pod 移动，指向 pod 的服务正在运行并跟踪它们。控制器管理器从 `Apiserver` 获取共享状态。控制器管理器还在后台执行控制器进程的例行任务。

*   除了云控制器管理器处理依赖于底层云提供商的控制器进程之外，云控制器管理器与 `Kube-controller-manager` 完全一样。例如，如果 Kubernetes 运行在 Azure 上，并且正在利用 Azure 负载均衡器，那么云控制器管理器可以确保所需的负载均衡器正在运行。

*   `Kube-scheduler` 是处理 Kubernetes 集群中各个节点上的 pod(容器)的所有调度(放置)的组件。调度程序具有关于集群中每个节点的可用资源的信息，因此它可以将 pod 正确地放置在具有可用容量的节点上。

## 工作节点概述

工作节点是 pod 和应用运行的地方。工作节点是虚拟机。在 Kubernetes 中，您可以拥有 Linux 或 Windows 工作节点。Linux 节点将运行容器和应用，如 Java、Apache Tomcat 和其他基于 Linux 的工作负载。Windows 节点将运行容器和应用，如 IIS、.Net、ASP.net 等等。工作节点包含所有必要的服务，比如运行时、联网、调度、维护容器状态以及与主节点的通信。以下是构成 worker 节点的组件:

*   Docker 是运行容器的运行时引擎。Docker 运行时位于 Kubernetes 集群中的每个节点上。

*   `Kubelet` 是一种处理与主节点和 `etcd` 通信的服务。它获取关于新的和现有服务的信息。`Kubelet` 确保期望的容器是健康和运行的。

*   `kube-proxy` 充当网络代理和负载均衡器，在 worker 节点上向外界公开服务。它处理 TCP 和 UDP 连接的网络路由。

*   `kubectl` 是 Kubernetes 命令行接口，与推送到主节点的 `Apiserver` 交互。

## 命名空间

名称空间被用来在多个团队之间对 Kubernetes 集群中的资源进行逻辑分段和组织。资源被部署到 Kubernetes 集群的一个名称空间中。这些资源被组合在一起，以便能够作为一个单元进行过滤和控制。

名称空间用于避免冲突。例如，当团队扩展到拥有数千个单元时，部署可能会有相同的名称。在这种情况下，您可以有多个名称空间，其中部署在不同的名称空间中存在重叠的名称，以避免冲突，并简化管理、组织和安全性，如访问策略(RBAC)。有时，名称空间用于生命周期环境，如开发、登台和生产。对于这些环境中的每一个环境，相同的资源可以同时存在于每一个环境中，因为它们在逻辑上是分离的，并且不会相互冲突。

在每个 Kubernetes 集群中，都有一个“默认”名称空间。部署资源时，如果不指定命名空间，它将部署到默认命名空间中。对于 Kubernetes，默认情况下还部署了另外两个名称空间。这些名称空间是 `kube-system`(用于存储 Kubernetes 组件)和 `kube-public`(用于存储公共资源，无论是否经过身份验证，所有用户都可以全局读取这些资源)。在 YAML 文件中或者通过使用 `kubectl` 命令，很容易创建一个定制的名称空间。下面是执行此操作的语法:

```
kubectl create namespace namespace1
```

以下是一个 YAML 文件示例:

```
kind: Namespace
apiVersion: v1
metadata:
  name: namespace1
  labels:
    name: namespace1
```

Syntax to apply the YAML file to create the namespace:

```
kubectl apply -f namespace1.yaml
```

您可以使用 `kubectl` 命令来列出当前的名称空间:

```
kubectl get namespace
```

要耗尽命名空间运行:

```
kubectl delete namespace namespace1
```

## 标签和注释

在 Kubernetes 中，当您需要组织、识别和简单地存储关于对象的数据时，标签和注释是帮助您做到这一点的首选功能。如果你曾经使用过像微软 Azure 这样的公共云，你会对这种需求很熟悉，因为你可能使用过标签来帮助组织你的云基础设施。像公共云一样，Kubernetes 在标签和注释方面也有类似的特性。标签和注释将整个标记概念带到了另一个层次。让我们探索标签和注释。

标签是键值对。这些键必须是唯一的。密钥还必须包含 63 个或更少的字符，值必须包含 253 个或更少的字符。标签旨在用于组织、查询和标识一组对象。标签可以在创建时或任何时候贴在对象上:

```json
"metadata": {
  "labels": {
    "appname" : "webappX",
    "environment" : "dev"
  }
}
```

注释也是键值对。与标签相比，注释可以包含更多的字符。注释中的数据是任意的，可以是结构化的或非结构化的，并且能够包括标签中不支持的字符。需要注意的是注释是不能被查询的。注释是在 Kubernetes 中为对象放置元数据的好方法。外部系统和工具可以使用注释数据。下面是一些注释数据的例子:环境，比如 `dev`、`stage`、`prod`、git 分支、pull 请求号、映像信息，比如时间戳或日期、版本信息、应用所有者、部门等等。下面是注释的一个示例:

```json
"metadata": {
  "annotations": {
    "gitbranch": "brancha",
    "department": "marketing"
  }
}
```

综上所述，当您需要查询 Kubernetes 集群中的对象时，请使用标签；当您需要在 Kubernetes 中存储关于对象的一般信息，但不需要查询它，但在外部系统中可能也需要这些信息时，请使用注释。此外，标签应该用于识别对象，当对象上需要非识别数据时，应该使用注释。

## Pods

pod 是 Kubernetes 中的一个或多个容器，它们共享资源并耦合在一起。它代表一个部署单元。pod 封装了一个应用，包括容器、存储、网络 IP 以及如何运行容器的配置。把 POD 想象成包裹容器的包装纸。pod 通常部署成两种模式之一:第一种模式是运行单个容器的 pod，第二种模式是运行需要紧密耦合在一起的多个容器的 pod。

单容器 pod 是 Kubernetes 中更常见的用例。多容器 pod 是一种高级场景，用于多个容器组成一个应用，共享相同的生命周期，并需要共享存储和网络等资源。当多个容器属于同一个 pod 时，它们是单个受管实体。调度 pod 时，容器将被放置在同一个节点上，如果 pod 需要移动到另一个节点，所有包含的容器都将被移动。下面是一个 pod 的代码示例:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app1-pod
  labels:
    app: app1
spec:
  containers:
  - name: app1-container
    image: nginx
```

## 复制集

副本集定义了一组副本盒。副本集可用于指定需要多少个相同的 pod。例如，如果您想要运行 pod 的四个副本，您可以将其指定为 `replicaset` 中的副本。Kubernetes 将确保四个 pod 副本一直运行。如果一个 pod 出现故障，将自动部署一个新的 pod，以确保 `replicaset` 保持运行所需的四个 pod。

### 注意

本章后面介绍的部署能够管理副本集。副本集通常在部署中定义。建议使用部署集，而不是直接定义副本集。

## DaemonSet

DaemonSets 管理复制的 pod 组。它们可用于确保 Kubernetes 集群中的所有节点运行特定 pod 的副本。当您在所有或特定节点上需要一些管理功能时，通常会使用 DaemonSets。何时使用 DaemonSet 的一个例子是，如果您需要使用 `fluentd` 在所有节点上执行日志收集。另一个例子是当您需要在所有节点上使用一个监控代理时，比如 `new relic`、`AppDynamics`、`Log Analytics` 或 `Datadog`。

## 作业

Kubernetes 的工作是监督运行批处理过程的 pod，这些批处理过程在有限的时间内完成。典型的用例或工作是备份、发送电子邮件、代码转换或计算操作。Jobs 支持平行和非平行。

## 服务

Kubernetes 集群中的服务是定义一组逻辑单元的抽象。服务也是一种机制，用于公开对 pod 或 pod 上运行的应用的外部访问。服务是 pod 顶部的抽象，它提供了一个 IP 地址和 DNS 名称，通过它可以访问 pod。很容易将服务视为指向一个或一组 pod 的指针。当 pod 在 Kubernetes 集群服务中从一个节点移动到另一个节点时，会自动跟踪 pod 所在的位置。有以下三种类型的服务:

*   `ClusterIP` 是部署服务时使用的默认类型。`ClusterIP` 公开了一个只能在群集内访问的群集内部 IP。

*   `NodePort` 在节点上的静态端口上公开服务。

*   `LoadBalancer` 配合云提供商使用。负载均衡器使用云提供商负载均衡器对外公开服务。

下面是一个服务代码的示例:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app1-service
spec:
  selector:
    app: App1
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9523
```

## 部署

部署描述了副本集和 pod 的理想状态。部署是清单 yaml 文件。部署控制器通过相应地创建、更新或删除副本集或 pod 来协调 Kubernetes 集群以匹配所需的状态。

## 配置映射

对于容器化的应用，环境配置应该从应用中抽象出来，并在容器和应用之外处理。这基本上就是容器如何处理配置管理的。将配置与容器和应用分开是使容器可移植的技术之一。配置映射是 Kubernetes 中的一项功能，有助于配置管理。`ConfigMaps` 保存 pod 中使用的配置数据的键值对。`ConfigMaps` 在运行时将配置工件绑定到 pod、容器和系统组件。配置工件由命令行参数、配置文件、环境变量和端口号组成。

### 注意

配置映射应该用于不需要保护的非敏感配置。对于敏感的配置或数据，应该使用 Kubernetes 中的秘密。

`ConfigMap` 键值数据可以是文字数据，也可以来自文件。配置映射是使用 `kubectl` 创建的。以下是创建配置映射的语法:

*   **示例** : `kubectl create configmap [name] [data]`

*   **示例**: `kubectl create configmap app1-data --from-file app1-configs/`

`kubectl create configmap` 用于创建包含键值对的配置映射。`--from-file` 指向一个目录。目录中的文件用于填充配置图中的一个键。密钥的名称是文件名。密钥的值来自文件的内容:

*   **示例**: `kubectl create configmap app1-config --from-literal=app1config.app1name=myapp1`

创建配置映射后，pod 可以通过 yaml 文件使用它。下面是一个 yaml 文件示例:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: app1-pod
    labels:
    app: app1
spec:
  containers:
    - name: app1-container
    image: nginx
    env:
      - name: app1name
        valueFrom:
            configMapKeyRef:
                name: app1-config
                key: app1name
```

## 秘密

在 Kubernetes 中，当您需要保护信息时，您可以使用秘密对象。秘密是在 Kubernetes 集群中存储和管理敏感信息的一种方式，比如密码、令牌、SSH 密钥等等。然后，您可以在 pod 或容器映像中引用该秘密，而不是间接地放置密码等秘密。秘密可以从文件或字面上创建。下面是一个使用文字创建秘密的示例:

```
kubectl create secret generic app1-pass –from-literal=password=PASSWORDHERE
```

然后在 pod yaml 文件中引用这个秘密。这是一个例子:

```
env:
– name: APP1_PASSWORD
valueFrom:
secretKeyRef:
name: app1-pass
key: password
```

## 建立关系网

与容器联网是复杂的。Kubernetes 的核心是使与容器的联网更容易、更灵活。Kubernetes 在命名、负载均衡、端口分配甚至应用配置方面，将 pods 与网络联系起来，就像它与虚拟机的工作方式一样。Kubernetes 默认使用覆盖网络。Kubernetes 为每个 pod 提供了自己的可路由的唯一 IP 地址和一个 DNS 名称。该 IP 由 pod 中的所有容器共享。

Kubernetes 集群内部的地址空间是扁平的，允许 pods 在没有代理的情况下直接相互通信。pod 也可以跨节点相互通信。Kubernetes 将 `iptables` 用于 pod 之间的网络连接。可路由的 IP 和 IP 表使您不必像在 Docker 中那样将主机端口映射到容器端口。

当你读到这里的时候，你可能会问自己，“点对点的交流是好的，但是怎样才能把互联网流量从互联网传到点对点呢？”Kubernetes 中的服务将 pod 逻辑地组合在一起，为 pod 上运行的应用提供网络连接。有多种服务类型，可用于将流量路由到 pod。Kubernetes 中存在以下服务类型:

*   **节点端口**是运行 pod 的节点上的端口映射，允许通过节点 IP 和端口直接访问应用。

*   `ClusterIP` 是一个内部 IP 地址，在 Kubernetes 集群中用于内部通信。

*   **负载均衡器**是底层云提供商基于云的负载均衡器，具有外部 IP 地址。负载均衡器后端池已连接到请求的 pod。

*   `ExternalName` 是访问 pods 上运行的应用的 DNS 条目。

除了前面提到的四种服务类型，还有入口控制器。入口控制器工作在网络 OSI 模型的第 7 层。入口控制器提供可配置的流量路由、TLS 终端和反向代理。入口控制器具有到 Kubernetes 服务的入口规则和路由。入口控制器的一个常见用途是能够从一个公共 IP 地址路由到 Kubernetes 集群中的多个服务。Kubernetes 中最常见的入口控制器是 `NGINX` 入口控制器。

## 仓库

容器中的文件是短暂的。当容器重新启动时，文件会丢失。如果需要在容器重启时保留数据，可以使用 Kubernetes 卷。Kubernetes 支持许多类型的卷；但是，最常见的选项是卷或永久卷。对于卷，当容器被销毁时，卷也将不复存在。对于永久卷，当容器被销毁时，数据将继续存在。Kubernetes 中有两种类型的持久卷:第一种是持久卷，第二种是持久卷声明。持久卷是独立于任何 pod 的群集中的资源。为 pod 所在的命名空间中的特定 pod 请求永久卷声明。核心上，卷只是一个包含 pod 中的容器可以访问的数据的目录。以下是 Kubernetes 支持的卷的完整列表:

```
awsElasticBlockStore
azureDisk
azureFile
cephfs
cinder
configMap
csi
downwardAPI
emptyDir
fc (fibre channel)
flexVolume
flocker
gcePersistentDisk
gitRepo (deprecated)
glusterfs
hostPath
iscsi
local
nfs
persistentVolumeClaim
projected
portworxVolume
quobyte
rbd
scaleIO
secret
storageos
vsphereVolume
```

在 Kubernetes 中，我们也有一些被称为存储类的东西。存储类与 Kubernetes 中持久存储卷的动态供应一起工作。动态存储配置是指在订购具有预定义类型和配置的存储时，无需了解如何配置物理或云存储设备的详细信息。存储类抽象了特定存储类型的所有细节，然后由开发人员或云提供商使用。存储类别为管理员提供了一种描述他们提供的存储“类别”的方式。类别对应于服务级别和/或备份策略。

## 摘要

在这一章中，我们向您介绍了 Kubernetes。随着您踏上 Azure Kubernetes 服务之旅，您现在将具备 Kubernetes 及其组件的核心知识。在这一章中，我们探索了 Kubernetes 体系结构，了解了主节点和工作节点以及名称空间、标签、作业、服务和复制集等关键特性。我们还了解了在需要保护信息时使用配置映射和机密进行配置管理。我们了解到 Kubernetes 有一个基于 web 的用户界面，可以用于一些管理任务。最后但同样重要的是，我们探索了 Kubernetes 中网络和存储的工作方式。