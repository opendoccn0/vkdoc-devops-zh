# 七、操作 Azure Kubenetes 服务

一旦您部署了第一个 AKS 集群，了解如何配置、监控和管理 AKS 环境是非常重要的。将应用部署到 AKS 集群时，AKS 操作员的角色至关重要，因为集群优化是 AKS 中的关键操作流程。

在本章中，我们将从集群操作者的角度探讨如何操作 AKS 集群。我们将回顾处理集群操作的流程，如何为 AKS 配置数据存储，以及 AKS 中的网络、安全和身份验证如何工作。然后，我们将使用 Azure Monitor for containers 深入 AKS 监控领域。最后，我们将介绍 Azure Kubernetes 服务的业务连续性和灾难恢复(DR)规划流程和最佳实践。本章结束时，您将从 AKS 操作员的配置、监控和管理角度全面了解 AKS 集群的操作。

## Azure Kubernetes 服务中的集群操作

在操作 Azure Kubernetes 服务集群时，熟悉集群常见操作非常重要。以下部分概述了您在使用 AKS 时会遇到的一些常见集群操作。

### 注意

下面几节中的解释是在 Azure Cloud Shell 中执行的。如果您使用本地安装，请通过执行`az –version`确保您运行的是 Azure CLI 版本 2.0.65 或更高版本。

### 手动扩展 AKS 集群节点

应用的资源需求确实会随时间而变化。在这种情况下，您可以手动或自动扩展 AKS 集群，以增加或减少节点数量。在缩减规模操作中，您的 AKS 节点被小心地封锁和排空，以最大限度地减少应用中断。在向上扩展操作中，在工作节点被标记为就绪之前，AKS 会一直等待，然后才会在其上调度 pod。

以下示例首先获取 `jcbaksrg01` 资源组中 `jcbaksclu01` 群集的节点池名称。

```
az aks show --resource-group jcbaksrg01 --name jcbaksclu01 --query agentPoolProfiles
```

Listing 7-1 `az aks show` command

您可以在下面的输出中看到名称是 `nodepool1`。

```
  {
    "count": 1,
    "maxPods": 110,
    "name": "nodepool1",
    "osDiskSizeGb": 30,
    "osType": "Linux",
    "storageProfile": "ManagedDisks",
    "vmSize": "Standard_DS2_v2"
  }
]
```

Listing 7-2 `az aks show` command output

然后，您可以使用`az aks scale`命令来扩展集群节点。以下示例将 `jcbaksclu01` 的节点计数从 1 调整到 3。

```
az aks scale --resource-group jcbaksrg01 --name jcbaksclu01 --node-count 3 --nodepool-name nodepool1
```

Listing 7-3 `az aks scale` command

您应该会看到以下类似的输出，显示集群已成功扩展到三个节点，如 `agentPoolProfiles` 部分所示:

```
{
  "aadProfile": null,
  "addonProfiles": null,
  "agentPoolProfiles": [
    {
      "count": 3,
      "maxPods": 110,
      "name": "nodepool1",
      "osDiskSizeGb": 30,
      "osType": "Linux",
      "storageProfile": "ManagedDisks",
      "vmSize": "Standard_DS2_v2",
      "vnetSubnetId": null
    }
  ],
  [...]
}
```

#### 升级 AKS 集群

在 AKS 集群的生命周期中，您需要将其升级到最新的或者特定的 Kubernetes 版本。以下示例说明了如何升级 AKS 集群中单个默认节点池的主组件。

首先，通过对集群执行如下的`az aks get-upgrades`命令，检查集群是否有新的 Kubernetes 版本。

```
az aks get-upgrades --resource-group jcbaksrg01 --name jcbaksclu01 --output table
```

Listing 7-4 `az aks get-upgrades` command

如果有任何可用的升级，您应该会看到类似下面的输出。在本例中，您的集群可以升级到 Kubernetes 版本 1.14.5 和 1.14.6。

```
Name     ResourceGroup    MasterVersion    NodePoolVersion    Upgrades
-------  ---------------  ---------------  -----------------  --------------
default  jcbaksrg01       1.13.10          1.13.10            1.14.5, 1.14.6
```

Listing 7-5 `az aks get-upgrades` command output

如果没有可用的升级，您应该会看到以下错误消息作为输出。

```
ERROR: Table output unavailable. Use the --query option to specify an appropriate query. Use --debug for more info.
```

Listing 7-6 No upgrades available error

### 注意

升级 AKS 集群时，不能跳过 Kubernetes 次要版本。例如，允许从 1.12.x 升级到 1.13.x 或从 1.13.x 升级到 1.14.x，但不允许从 1.12.x 升级到 1.14.x。要从 1.12.x 升级到 1.14.x，首先从 1.12.x 升级到 1.13.x，然后从 1.13.x 升级到 1.14.x。

现在我们可以使用`az aks upgrade`命令将 AKS 集群升级到 Kubernetes 版本 1.14.5。

```
az aks upgrade --resource-group jcbaksrg01 --name jcbaksclu01 --kubernetes-version 1.14.5
```

Listing 7-7 `az aks upgrade` command

### 注意

根据您拥有的节点数量，升级 AKS 集群可能需要一些时间。升级操作所需的时间可以通过 **10 分钟 x 集群中的节点总数**来计算。在此示例中，升级操作必须在 30 分钟内成功，否则 AKS 将使操作失败，以避免不可恢复的群集状态。如果您遇到任何升级失败，请在达到该超时时间后重试群集升级操作。

您可以通过运行以下命令来确认集群升级是否成功。

```
az aks show --resource-group jcbaksrg01 --name jcbaksclu01 --output table
```

Listing 7-8 Verify AKS upgrade operation

您应该会看到确认集群版本为 1.14.5 的输出

```
Name         Location            ResourceGroup    KubernetesVersion    ProvisioningState    Fqdn
-----------  ------------------  ---------------  -------------------  -------------------  ---------------------------------------------------------
jcbaksclu01  australiasoutheast  jcbaksrg01       1.14.5               Succeeded            jcbaksclu01-dns-6bede950.hcp.australiasoutheast.azmk8s.io
```

Listing 7-9 Verify AKS upgrade operation output

#### 删除 AKS 集群

尽管您可以使用清单 7-10 中所示的一行代码来删除 AKS 集群，但是在继续此操作之前，请确保您已经备份了您的配置和数据。

```
az aks delete --name jcbaksclu01 --resource-group jcbaksrg01
```

Listing 7-10 `az aks delete` command to delete an AKS cluster

#### 创建虚拟节点

您可以使用虚拟节点来快速扩展 AKS 中的应用工作负载。使用虚拟节点的优势在于，您可以快速配置 pod，并且只需按每秒的执行时间付费。如果您正在使用集群自动缩放器(预览功能)，则需要等到节点部署完成后再运行其他窗格。目前，只有 Linux 节点和 pod 支持虚拟节点。

截至目前，以下 Azure 区域支持虚拟节点:

*   澳大利亚东部(澳大利亚东部)
*   美国中部
*   美国东部(East US)
*   美国东部 2 (eastus2)
*   日本东部
*   北欧(北欧)
*   东南亚
*   美国中西部
*   西欧(西欧)
*   美国西部
*   美国西部 2 号

请记住，虚拟节点依赖于 Azure 容器实例(ACI)中可用的功能，因此它们还不支持以下场景:

*   使用服务主体提取 ACR 映像。你可以使用 Kubernetes 的秘密作为一个解决办法。
*   虚拟网络限制包括 VNet 对等、Kubernetes 网络策略和网络安全组的互联网出站流量。
*   初始化容器。
*   主机别名。
*   ACI 中 exec 的参数。
*   Daemonsets 不会将 pod 部署到虚拟节点。
*   虚拟节点不支持 Windows 服务器节点(目前在 AKS 的预览版中)。但是，您可以使用虚拟节点来调度 Windows 服务器容器，而不需要 AKS 群集中的 Windows 服务器节点。

### 注意

可以从以下 URL 找到创建和配置 AKS 集群以使用虚拟节点的完整分步说明:

使用 Azure CLI ([`https://docs.microsoft.com/en-au/azure/aks/virtual-nodes-cli?view=azure-cli-latest`](https://docs.microsoft.com/en-au/azure/aks/virtual-nodes-cli?view=azure-cli-latest))

使用 Azure 门户([`https://docs.microsoft.com/en-au/azure/aks/virtual-nodes-portal?view=azure-cli-latest`](https://docs.microsoft.com/en-au/azure/aks/virtual-nodes-portal?view=azure-cli-latest))

#### 通过 Azure Kubernetes 服务使用虚拟 Kubelet

当使用 Azure Container Instances (ACI)时，你不必管理底层计算基础设施，因为 Azure 会为你做这些。在货物信息预报系统中运行的容器按每运行一个容器的秒数收费。您可以将虚拟 Kubelet provider for ACI 与 Linux 和 Windows 容器一起使用，并且可以在容器实例上调度它，就像它部署在常规 Kubernetes 节点中一样。

下图说明了虚拟 Kubelet 的工作原理。实质上，虚拟 Kubelet 将自己注册为 Kubernetes 集群中的一个节点。这使得开发人员可以通过将 Kubernetes 连接到其他 API，伪装成常规的 kubelet，从而允许自己的 API 与 pods 和容器进行交互。

### 注意

AKS 现在提供了对使用虚拟节点在 ACI 上调度容器的本地支持，目前只支持 Linux 容器。因此，建议只在需要调度 Windows 容器实例时才使用 Virtual Kubelet。

关于在 AKS 上使用 Virtual Kubelet 的分步说明，请参考以下网址: [`https://docs.microsoft.com/en-au/azure/aks/virtual-kubelet?view=azure-cli-latest`](https://docs.microsoft.com/en-au/azure/aks/virtual-kubelet?view=azure-cli-latest)。

![img/484429_1_En_7_Fig1_HTML.jpg](img/484429_1_En_7_Fig1_HTML.jpg)

图 7-1 虚拟库伯莱架构

#### 使用 Kubernetes 仪表板

Kubernetes 的默认仪表板体验包括一个 web 仪表板，您可以使用它来完成基本的管理任务。该仪表板允许您查看和监控应用的基本运行状况和指标，创建和部署容器服务，以及修改现有应用。仪表板在 `kube-system` 名称空间下运行。

以下命令为 `jcbaskrg01` 资源组中的 `jcbaksclus01` 集群启动 Kubernetes 仪表板。

### 注意

对于启用了 RBAC 的 AKS 集群，请确保在启动 Kubernetes 仪表板之前创建了 ClusterRoleBinding。默认情况下，Kubernetes 仪表板以最小的读者访问权限进行部署，并且可以显示 RBAC 访问错误。以下代码片段说明了如何使用 `kubectl create clusterrolebinding` 命令为我们的示例创建绑定:

`kubectl create clusterrolebinding kubernetes-dashboard --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard`。

```
az aks browse --resource-group jcbaksrg01 --name jcbaksclu01
```

Listing 7-11 Starting the Kubernetes dashboard with `az aks browse` command

除非弹出窗口在浏览器中被阻止，否则在 Azure Cloud Shell 中执行上述命令后，您应该会被自动重定向到 web 浏览器中的新选项卡。如果没有，请将 Azure CLI 中显示的 URL 地址复制并粘贴到您的 web 浏览器中，如下所示。

![img/484429_1_En_7_Fig3_HTML.jpg](img/484429_1_En_7_Fig3_HTML.jpg)

图 7-3 Kubernetes 的控制板

![img/484429_1_En_7_Fig2_HTML.jpg](img/484429_1_En_7_Fig2_HTML.jpg)

图 7-2 蓝色 CLI 中的 open kuble dashboard

## 扩展蓝色立方体服务

当您在 Azure Kubernetes 服务中部署 *n* 个应用时，将需要根据需求增加或减少分配的计算资源。这将要求底层 Kubernetes 节点做出相应的改变。有些情况下，需要快速调配许多额外的应用实例。

本节探讨了 AKS 中的核心扩展概念，这些概念将帮助您实现上述目标。

### 手动缩放窗格或节点

为了测试您的应用如何响应 AKS 集群中资源可用性的变化，您可以手动扩展 pod(副本)和节点。通过手动扩展这些资源，您可以在 AKS 集群中定义一定数量的资源。为了手动缩放，首先要定义单元或节点数，然后 Kubernetes API 根据单元或节点数安排创建额外的单元或节点。

关于在 AKS 集群中扩展 pod 的完整教程可以从以下 URL 找到: [`https://docs.microsoft.com/en-au/azure/aks/tutorial-kubernetes-scale#manually-scale-pods`](https://docs.microsoft.com/en-au/azure/aks/tutorial-kubernetes-scale#manually-scale-pods)。在“手动扩展 AKS 集群节点”一节中，我们讨论了手动扩展 AKS 集群节点的步骤。

### 自动缩放窗格或节点

AKS 集群需要一种方法来自动扩展 pod 或节点，以便根据应用接收的流量来适应不断变化的应用需求。AKS 集群可以通过以下两种方式之一进行扩展:

*   **horizontal pod autoscaler (HPA)**: 这利用 Kubernetes 集群中的度量服务器来监控 pod 的资源需求。如果应用请求更多资源，副本的数量会自动增加以满足需求。
*   **集群自动缩放器**: 监视由于资源限制而无法在节点上调度的 pod。然后，群集可以自动增加节点数量。

#### 水平吊舱自动缩放器

![img/484429_1_En_7_Fig4_HTML.png](img/484429_1_En_7_Fig4_HTML.png)

图 7-4 水平 pod 自动缩放架构

在 Kubernetes 中，水平 pod 自动缩放器(HPA)用于监控资源需求并自动缩放 pod 的数量。默认情况下，HPA 每 30 秒检查一次指标 API，以确定 pod 计数是否有任何必要的变化。如果在任何时候需要进行更改，pod 的数量会分别增加或减少。在 AKS 中，部署了 Metrics Server for Kubernetes 1.8+的 AKS 群集支持 HPA。

如果您正在为 AKS 集群配置水平单元自动缩放器，您将必须定义该集群可以运行的最小和最大单元数量。除此之外，您还可以声明一个要监控的指标，以及任何扩展决策所基于的指标，即 CPU 使用率。

关于在 AKS 集群中设置水平自动缩放器的完整教程可以从以下 URL 找到: [`https://docs.microsoft.com/en-au/azure/aks/tutorial-kubernetes-scale#autoscale-pods`](https://docs.microsoft.com/en-au/azure/aks/tutorial-kubernetes-scale%2523autoscale-pods) 。

### 注意

在每 30 秒发生一次的指标 API 检查之间，AKS 群集中以前的规模事件可能尚未成功完成。这种现象可能会导致 HPA 在之前的扩展事件能够掌握应用工作负载并相应地调整资源需求之前更改机架数量。为了最大限度地减少此类**竞赛事件**，在 AKS 集群中设置了冷却或延迟值。这些值描述了一个秤事件发生后，HPA 必须等待多长时间才能触发另一个秤事件。通过这样做，它将允许新的 pod 计数生效，并允许 Metrics API 反映新分配的工作负载。放大事件的默认延迟值为 3 分钟，而缩小事件的默认延迟值为 5 分钟。目前，用户不能设置这些冷却值。

#### 群集自动缩放器(预览)

![img/484429_1_En_7_Fig5_HTML.jpg](img/484429_1_En_7_Fig5_HTML.jpg)

图 7-5

集群自动缩放架构

Cluster autoscaler(预览版)可以根据节点池中请求的计算资源调整节点数量，以快速响应不断变化的 pod 需求。如果集群自动缩放器决定需要资源变化，它可以相应地增加或减少 AKS 集群中的节点数量。运行 Kubernetes 1.10.x 或更高版本的支持 RBAC 的 AKS 集群支持集群自动缩放功能。

通常，群集自动缩放器与水平 pod 自动缩放器一起使用。HPA 根据应用需求增加或减少单元的数量，而集群自动缩放器会调整运行这些额外单元所需的节点数量。

### 注意

集群自动缩放是 AKS 中的一个预览功能。

关于集群自动缩放器入门的完整教程可以从以下 URL 找到: [`https://docs.microsoft.com/en-au/azure/aks/cluster-autoscaler`](https://docs.microsoft.com/en-au/azure/aks/cluster-autoscaler) 。

#### 使用 Azure 容器实例按需爆发

![img/484429_1_En_7_Fig6_HTML.jpg](img/484429_1_En_7_Fig6_HTML.jpg)

图 7-6

Azure 容器实例爆炸

与 Azure Container Instances (ACI)集成允许您快速扩展 AKS 集群。Kubernetes 中的内置组件可以扩展 pod 和节点数量。但是，如果您的应用要求快速扩展，HPA 可能会调度比使用节点池中的现有计算资源所能提供的更多的 pod。这种现象会触发群集自动缩放器在节点池中部署额外的节点；但是，这些额外的节点可能需要一些时间来配置，并允许 Kubernetes 调度程序在这些节点上运行 pods。

连接到 AKS 的 ACI 成为您的 AKS 集群的安全和逻辑扩展。目前有两种方法可以在 AKS 上启用 ACI:

*   **虚拟 Kubelet** :当安装在 AKS 集群中时，该组件可以将 ACI 呈现为虚拟 Kubernetes 节点。它支持 Linux 和 Windows 节点。

*   **虚拟节点**:目前在预览版中，这些节点被部署到与您的 AKS 集群相同的 VNet 中的一个附加子网。该虚拟网络允许 ACI 和 AKS 之间的流量得到保护。目前仅支持 Linux 节点。

## Azure Kubernetes 服务的存储选项

部署到 AKS 集群的应用需要存储来存储和检索它们的数据。对于一些工作负载，这些存储可以是节点上的本地快速存储，可以在删除 pod 时释放，而其他一些工作负载可能需要 Azure 中托管的持久数据存储。如果在不同的节点上重新安排单元，则多个单元可能需要共享相同的数据卷和/或重新连接数据卷。还可能需要将敏感数据或应用配置呈现到 pod 中。图 7-7 描述了 AKS 集群的存储架构。

![img/484429_1_En_7_Fig7_HTML.jpg](img/484429_1_En_7_Fig7_HTML.jpg)

图 7-7

AKS 中的存储架构

在本节中，我们将探讨 AKS 中的核心概念，这些概念解释了如何为您的应用工作负载提供存储。

### 卷

一个*卷*代表一种在整个应用生命周期中跨 pod 存储、检索和持久化数据的方法。通常，在 AKS 上存储和检索数据所需的容量是基于 Azure 存储的。这些数据卷既可以手动创建，然后直接分配给 pod，也可以在需要时由 AKS 自动创建和分配。这些数据卷可以使用

*   **Azure Disks** :这些可以用来创建一个 Kubernetes DataDisk 资源。Azure 磁盘可以使用 Azure 高级存储或 Azure 标准存储。对于生产和开发工作负载，建议使用高级存储。它们以读写一次的方式装载，因此只对单个节点可用。

*   **Azure 文件**用于将由 Azure 存储帐户支持的 SMB 3.0 共享安装到 pods。使用 Azure 文件，您可以在多个节点和单元之间共享数据。Azure 文件支持 Azure 高级存储和 Azure 标准存储。

还可以利用 Kubernetes 卷将数据注入到容器使用的 pod 中。Kubernetes 中的其他卷类型包括

*   **emptyDir** :用作 pod 的临时空间

*   **secret** :用于将敏感数据注入 pod，如密码

*   **configMap** :用于将键值对属性注入到 pod 中，比如应用配置信息

### 持久卷

持久卷(PV)由 Kubernetes API 创建和管理。它可以在单个 pod 的生命周期之后继续存在，而作为 pod 生命周期的一部分创建的传统卷只会在 pod 被删除之前一直存在。您可以使用 Azure 磁盘或文件来提供 PV。

持久卷可以由集群管理员手动创建，也可以由 Kubernetes API 服务器动态生成。如果调度请求当前不可用的存储，Kubernetes 将创建底层 Azure 磁盘或文件存储，并将其附加到 pod。这个场景被称为**动态预配置**，它使用一个**存储类**来确定需要什么类型的 Azure 存储。

### 存储类别

为了对不同的存储层进行分类，您可以创建一个**存储类**。`StorageClass` 还定义了**回收策略**。当 pod 被删除，并且可能不再需要持久卷时，回收策略控制 Azure 存储资源的行为。删除一个单元后，存储资源既可以删除，也可以保留以供将来的单元使用。

AKS 中可以创建两个初始存储类:

*   **默认**:利用 Azure 标准存储创建托管磁盘。回收策略声明，当相应的 pod 被删除时，Azure 磁盘也将被删除。

*   **managed-premium** :利用 Azure Premium 存储创建托管磁盘。回收策略声明，当相应的 pod 被删除时，Azure 磁盘也将被删除。

如果在创建 PV 时未指定 `StorageClass`，则使用默认的 `StorageClass`。

在以下 YAML 清单中，声明将使用高级管理磁盘，并且在删除 pod 时必须保留 Azure 磁盘:

```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: managed-premium-retain
provisioner: kubernetes.io/azure-disk
reclaimPolicy: Retain
parameters:
  storageaccounttype: Premium_LRS
  kind: Managed
```

Listing 7-12Defining a storage class in YAML

### 持续量声明

如果您想要创建具有定义的存储类别、访问模式和大小的磁盘或文件存储，请定义一个 `PersistentVolumeClaim`。如果没有现有的资源来为基于其 `StorageClass` 的声明提供服务，那么 Kubernetes API 服务器可以动态地提供底层存储资源。一旦将卷连接到 pod，pod 定义也将包括卷装载。

在将可用存储资源分配给请求该资源的 pod 后，PV 将绑定到 PersistentVolumeClaim。永久卷与声明的映射是 1:1。

下面是一个 YAML 清单示例，它表示托管高级存储类的 PV 索赔，磁盘大小为 5 Gi。

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: azure-managed-disk
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: managed-premium
  resources:
    requests:
      storage: 5Gi
```

Listing 7-13 定义了一个 PersistentVolumeClaim。

创建 pod 定义时，会指定一个 PV 声明来请求所需的存储。在这里，您还可以为您的应用指定 `volumeMount` 来读取和写入数据。下面的 YAML 清单说明了如何使用前面的 PV 声明在 `/mnt/azure` 安装卷。

```yaml
kind: Pod
apiVersion: v1
metadata:
  name: nginx
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
      - mountPath: "/mnt/azure"
        name: volume
  volumes:
    - name: volume
      persistentVolumeClaim:
        claimName: azure-managed-disk
```

Listing 7-14 定义了一个使用 PersistentVolumeClaim 的 volumeMount。

我们简要讨论了适用于 AKS 工作负载的存储选项。下一步是为 AK 创建动态和静态卷。Microsoft 文档中的以下文章全面概述了如何做到这一点:

*   使用 Azure 磁盘创建静态卷( [`https://docs.microsoft.com/en-au/azure/aks/azure-disk-volume`](https://docs.microsoft.com/en-au/azure/aks/azure-disk-volume) )。
*   使用 Azure 文件( [`https://docs.microsoft.com/en-au/azure/aks/azure-files-volume`](https://docs.microsoft.com/en-au/azure/aks/azure-files-volume) )创建静态卷。
*   使用 Azure 磁盘创建动态卷( [`https://docs.microsoft.com/en-au/azure/aks/azure-disks-dynamic-pv`](https://docs.microsoft.com/en-au/azure/aks/azure-disks-dynamic-pv) )。
*   使用 Azure 文件( [`https://docs.microsoft.com/en-au/azure/aks/azure-files-dynamic-pv`](https://docs.microsoft.com/en-au/azure/aks/azure-files-dynamic-pv) )创建动态卷。

## Azure Kubernetes 服务中的网络

微服务方法中的应用组件必须协同工作来处理它们期望的任务。这种应用通信可以使用 Kubernetes 提供的一些组件来实现。例如，应用可以在内部或外部公开，可以进行负载均衡以实现高可用性，并具有 SSL。入口流量和多个组件路由的 TLS 终端。此外，出于安全考虑，开发人员可能需要您限制 pod 和节点之间的网络流量。

在本节中，我们将深入了解 AKS 的核心网络概念，以及为您的 pod 和节点提供安全网络连接的一些示例。

### Kubenet vs. Azure 容器网络接口(CNI)

AKS 群集使用以下两种网络模型之一:

#### Kubenet(基本)网络

这是 AKS 集群的默认配置选项。在 kubenet 中，AKS 节点从 Azure VNet 子网获得一个 IP 地址。Pods 从逻辑上不同于节点的 Azure VNet 子网的地址空间接收 IP 地址。为了让 pods 访问 Azure VNet 上的资源，需要配置网络地址转换(NAT)。流量的源 IP 地址通过 NAT 转换为节点的主 IP 地址。

节点使用 kubenet Kubernetes 插件。您可以允许 Azure Fabric 为您创建和配置 VNet，或者将您的 AKS 集群部署到预定义 VNet 的现有子网中。即使您部署到预定义的 VNet，也只有节点会收到可路由的 IP 地址；pods 使用 NAT 与 AKS 集群外部的其他资源进行通信。

#### Azure 容器网络接口(CNI) -高级网络

每个 pod 从子网获得一个 IP 地址，如果您使用 Azure CNI 模型，可以直接访问它。但是请记住，这些 IP 地址在整个 VNet 网络空间中必须是唯一的，并且必须提前做好规划。每个节点支持的最大 pod 数量有一个配置参数。然后为该节点保留每个节点相同数量的 IP 地址。

下表列出了 kubenet 和 Azure CNI 之间的行为差异。

表 7-1 库伯内特和蔚蓝 CNI 之间的行为差异

| 能力 | 库伯内特 | CNI 蓝色 |
| --- | --- | --- |
| 在现有或新的虚拟网络中部署集群 | 受支持–手动应用 udr | 支持 |
| Pod-pod 连接 | 支持 | 支持 |
| Pod-VM 连接性；同一虚拟网络中的虚拟机 | 由 pod 启动时工作 | 双向工作 |
| Pod-VM 连接性；对等虚拟网络中的虚拟机 | 由 pod 启动时工作 | 双向工作 |
| 使用 VPN 或快速路由进行内部访问 | 由 pod 启动时工作 | 双向工作 |
| 对由服务端点保护的资源的访问 | 支持 | 支持 |
| 使用负载均衡器服务、应用网关或入口控制器公开 Kubernetes 服务 | 支持 | 支持 |
| 默认 Azure DNS 和专用区域 | 支持 | 支持 |

表 7-2 从高层次上列出了 kubenet 和 Azure CNI 的优缺点。

表 7-2 库伯内特 vs 蔚蓝 CNI 的优缺点

| 模型 | 优势 | 不足之处 |
| --- | --- | --- |
| 库伯内特 | 节省 IP 地址空间。使用 Kubernetes 内部或外部负载均衡器从集群外部访问 pod。 | 您必须手动管理和维护用户定义的路线(udr)。每个集群最多 400 个节点。 |
| CNI 蓝色 | pod 获得完全的虚拟网络连接，并且可以从群集外部直接访问。 | 需要更多的 IP 地址空间。 |

无论您选择了哪种网络模型，AKS 的支持策略都描述了网络调整功能，例如您可以在 AKS 集群中使用的服务端点和 udr:

*   如果您为 AKS 群集手动创建虚拟网络资源，则在配置您自己的 udr 或服务端点时会得到支持。
*   如果 Azure 平台自动为您的 AKS 集群创建虚拟网络资源，则不支持手动更改这些 AKS 管理的资源来配置您自己的 udr 或服务端点。

### 注意

有关 AKS 支持策略的完整记录，请访问以下网址: [`https://docs.microsoft.com/en-au/azure/aks/support-policies`](https://docs.microsoft.com/en-au/azure/aks/support-policies) 。

### 网络安全组和网络策略

不建议手动配置网络安全组规则来过滤 AKS 群集中的 pod 流量。Azure 平台将创建和更新适当的规则，作为 AKS 托管服务的一部分。为了自动将流量过滤规则应用到 pod，您可以利用**网络策略**。一方面，它是 AKS 中可用的功能，允许您控制 pod 之间的流量。您可以根据分配的标签、命名空间或流量端口等设置来决定是允许还是拒绝流量。另一方面，网络安全组是针对 AKS 节点的，而不是 pod。

### 注意

有关在 AKS 中使用 Azure 网络策略保护 pod 流量的分步说明，请访问以下 URL: [`https://docs.microsoft.com/en-au/azure/aks/use-network-policies`](https://docs.microsoft.com/en-au/azure/aks/use-network-policies)。

## Azure Kubernetes 服务中的访问和身份

在 Azure 中，有多种方法来验证和保护 AKS 集群。基于角色的访问控制(RBACs)允许授予用户或组仅访问他们需要的资源的权限。通过将 AKS 与 Azure Active Directory 集成，您能够进一步增强安全性和权限结构。本节高度概括了操作 AKS 集群时可用的访问和身份选项。

### 不可思议的服务帐户

服务帐户是 Kubernetes 中的主要用户类型，它存在于 Kubernetes API 中，并由它管理。服务帐户凭证存储为 Kubernetes 机密，这允许授权的 pods 使用它们与 API 服务器通信。API 请求为服务帐户或常规用户帐户提供身份验证令牌。普通用户帐户被用来为使用 AKS 集群的管理员或开发人员提供传统的访问，尽管 Kubernetes API 本身并没有为这种场景提供身份管理解决方案。通过将 AKS 与 Azure Active Directory 集成，可以实现这个目标。

### Azure 活动目录集成

Azure Active Directory (AAD)是一个多租户、基于云的目录和身份管理解决方案，提供核心目录服务、应用访问管理和身份保护。您可以将本地身份集成到 AKS 集群中，通过将 AKS 与 AAD 集成来提供统一的帐户管理和安全流程。

例如，在集成了 AAD 的 AKS 集群中，您可以授权用户或组访问某个名称空间内或整个集群中的 Kubernetes 资源。为了检索`kubectl`配置上下文，用户可以执行`az aks get-credentials`命令。之后，当用户使用`kubectl`与 AKS 集群交互时，他们将被提示使用各自的 Azure AD 凭据登录。这样，用户只能访问 AKS 集群管理员定义的资源。

### Azure 基于角色的访问控制(RBACs)

除了 Kubernetes API 提供的 RBAC，AKS 集群访问还可以通过 Azure 基于角色的访问控制(RBAC)来管理。区别在于，Kubernetes RBAC 旨在处理您的 AKS 集群内的资源，而 Azure RBAC 旨在处理您的 Azure 订阅内的资源。Azure RBAC 使您能够创建角色定义，概述应用于 AKS 群集的权限。然后，您可以为包含已定义范围的角色定义分配用户或组，该范围可以是单个资源、资源组或整个 Azure 订阅。

### 角色、集群角色、角色绑定和集群角色绑定

在 Kubernetes RBAC，您首先将权限定义为一个**角色**。Kubernetes 角色授予权限，没有拒绝权限的概念。角色用于在名称空间内授予权限。

`ClusterRole` 的用途类似于角色，但是 `ClusterRole` 可以应用于整个集群的资源，而不是特定的名称空间。

当您定义了角色后，您可以通过**角色绑定**为这些 Kubernetes RBAC 分配权限。在 AAD 集成的 AKS 集群中，绑定是 Azure AD 用户被授予在集群中执行操作的权限的方式。角色绑定用于为已定义的名称空间分配角色，在该名称空间中，您可以隔离对各个集群的访问。

另一方面， `ClusterRoleBinding` 的工作方式与角色绑定相同，但是可以应用于整个集群中的资源，而不是特定的名称空间。在需要授权管理员或支持工程师访问 AKS 集群中所有资源的情况下，这种方法非常理想。

### 使用 Azure 策略控制部署(预览)

Azure Policy 可以与 AKS 集成，因此您可以以集中和一致的方式将策略强制应用到您的 AKS 集群。通过使用**看门人**，Azure Policy 允许您集中管理和报告 Azure 资源和 AKS 集群的合规状态，这是一个针对开放策略代理(OPA)的准入控制器 webhook。

按照以下步骤启用该功能并将其应用到您的 AKS 集群。

#### 启用预览

首先，您必须启用`Microsoft.ContainerService`资源提供者和`Microsoft.PolicyInsights`资源提供者，然后被批准加入预览。以下示例说明了如何在 Azure Cloud Shell 中使用 Azure CLI 实现这一点。

```
# Provider register: Register the Azure Kubernetes Services provider
az provider register --namespace Microsoft.ContainerService

# Provider register: Register the Azure Policy provider
az provider register --namespace Microsoft.PolicyInsights

# Feature register: enables installing the add-on
az feature register --namespace Microsoft.ContainerService --name AKS-AzurePolicyAutoApprove

# Feature register: enables the add-on to call the Azure Policy resource provider
az feature register --namespace Microsoft.PolicyInsights --name AKS-DataplaneAutoApprove

Listing 7-15Join the AKS Policy preview via Azure CLI
```

#### Azure 策略加载项

这个附加组件安装在 `azure-policy` 名称空间中，将 azure 策略服务连接到网守准入控制器。以下是该附加组件的功能:

*   使用 Azure 策略检查对 AKS 群集的分配

*   下载并缓存策略详细信息，包括作为配置映射的 rego 策略定义

*   对 AKS 群集运行完全扫描符合性检查

*   向 Azure Policy 报告审核和合规详细信息

##### 安装先决条件

在 AKS 集群中安装插件之前，您需要安装预览扩展。为此，请遵循以下步骤:

*   确保您运行的是 Azure CLI 版本 2.0.62。运行 `az - version` 来查找版本。

*   AKS 集群必须是 1.10 版或更高版本。以下 Azure CLI 摘录说明了如何检查这一点。

*   为`AKS, aks-preview`安装 0.4.0 版 Azure CLI 预览版扩展。

```
az aks list

Listing 7-16Check AKS version
```

```
# Install/update the preview extension
az extension add --name aks-preview

# Validate the version of the preview extension
az extension show --name aks-preview --query [version]

Listing 7-17Install Azure CLI preview extension for AKS
```

### 注意

如果已经部署了 `aks-preview` 扩展，请卸载执行`az extension update --name aks-preview`命令的任何更新。

##### 正在安装 Azure 策略加载项

一旦安装了前面的先决条件，您就可以继续安装 Azure Policy 插件。以下 Azure CLI 摘录说明了如何做到这一点。

```
az aks enable-addons --addons azure-policy --name jcbaksclu01 --resource-group jcbaksrg01

Listing 7-18Install Azure Policy add-on
```

#### 将策略定义分配给 AK

目前 Azure 的 AKS 策略是有限的预览版，只支持内置的策略定义。您可以找到使用 Azure 门户管理 AK 的内置策略，如下所示:

*   点击左侧窗格中的**所有服务**，然后搜索并选择**策略**。

*   在 **Azure Policy** 页面，选择**定义**。

*   从**类别**下拉列表中，点击**全选**，然后选择 **Kubernetes 服务**。

*   选择要应用的策略定义，然后选择**分配**按钮。

### 注意

在为 AKS 定义分配 Azure 策略时，确保**范围**必须包括 AKS 群集资源。

#### 策略验证

Azure Policy 插件每 5 分钟向 Azure Policy Service 检查一次策略分配的变化。`azure-policy` 命名空间中的所有 `configmaps` 都被删除，然后在此刷新周期中由附加组件为网守重新创建。

该插件要求每 5 分钟对群集进行一次全面扫描。一旦从全面扫描中收集到详细信息，以及网关守护设备对尝试更改群集的任何实时评估，结果将报告回 Azure Policy，以包括合规性详细信息，如 Azure 策略分配。在审计周期中，仅返回活动策略分配的结果。

### 注意

不建议或不支持对命名空间进行更改，尽管群集管理员可能拥有对 `azure-policy` 命名空间的权限，并且任何手动更改都会在刷新周期中丢失。

#### Azure 策略加载项日志

Azure Policy 附加组件日志作为 Kubernetes 控制器/容器保存在 AKS 集群中。这些日志显示在 AKS 集群的 Insights 页面中。

##### 网关守护设备日志

您需要检查新资源请求的日志。按照以下 URL 中的过程在 AKS 中启用和查看 Kubernetes 主节点日志: [`https://docs.microsoft.com/en-au/azure/aks/view-master-logs`](https://docs.microsoft.com/en-au/azure/aks/view-master-logs) 。

清单 7-19 是查看新资源请求的拒绝事件的示例查询。

```
| where Category == "kube-audit"
| where log_s contains "admission webhook"
| limit 100

Listing 7-19KQL query to view denied events on new resource requests
```

要查看网关守护设备容器中的日志，请遵循上一篇文章中的步骤，并检查**诊断设置**窗格中的 `kube-apiserver` 选项。

## Azure Kubernetes 服务中的安全概念

AKS 群集的安全性与数据中心的任何其他资源一样至关重要。网络策略和秘密等 Kubernetes 安全组件得到了 Azure 功能的补充，如网络安全组和协调的 AKS 集群升级。

### 主安全

Kubernetes 主组件是 Azure 提供的 AKS 托管服务的一部分。每个 AKS 集群都有自己的单租户、专用的 Kubernetes master 来提供 Azure 中的 API 服务器、调度程序等。这个主机由 Azure 管理和维护。Kubernetes API 服务器使用公共 IP 地址和完全限定的域名(FQDN)的默认行为。对 API 服务器的访问可以通过使用 Kubernetes RBACs 和 Azure Active Directory 来控制。

### 节点安全性

AKS 节点是由你自己管理和维护的 Azure 虚拟机。Linux AKS 节点运行在带有莫比容器运行时的优化 Ubuntu 发行版上。Windows 服务器节点(目前在 AKS 中预览版)运行优化的 Windows Server 2019 版本和莫比容器运行时。在 AKS 集群中创建或扩展操作期间，这些节点会自动部署最新的操作系统安全更新和配置。

以下是规划 AKS 节点安全性时的一些事实和注意事项:

*   Azure 平台每晚都会自动将 OS 安全补丁应用到 Linux 节点上。

*   如果 Linux 操作系统安全更新需要重新启动主机，它不会自动执行。

*   您既可以手动重启 Linux 节点，也可以使用 Kubernetes 的开源重启守护程序 `Kured` 。

*   Windows Update 不会自动运行并应用 Windows 服务器节点的最新更新。

*   您应该自己对 AKS 群集中的 Windows 服务器节点池执行升级。此升级过程会创建运行最新 Windows Server 映像和修补程序的节点，然后删除旧节点。

*   默认情况下，节点部署在专用虚拟网络子网中，没有分配公共 IP 地址。SSH 默认启用，仅在使用内部 IP 地址进行故障排除和访问时可用。

*   节点使用 Azure 管理的磁盘进行存储。对于大多数虚拟机 SKU，这些都是优质磁盘，存储的数据在 Azure 平台内自动加密。

*   需要额外的安全功能，如 Pod 安全策略或更细粒度的基于角色的访问控制(RBAC ),以保护节点免受多租户使用中可能出现的漏洞攻击。

*   对于敌对的多租户工作负载，您应该通过利用虚拟机管理程序级别的安全性来使用物理隔离的集群，其中 Kubernetes 的安全域成为整个集群，而不是单个节点。

*   多租户工作负载的最佳实践是使用逻辑隔离来分隔团队和项目。建议尽量减少为隔离团队或应用而部署的物理 AKS 集群的数量。

### 集群升级

AKS 集群升级过程包括从集群中单独隔离节点，以便不能在这些节点上安排新的 pod。然后，这些节点被清空，并按照以下过程进行升级:

*   一个新节点部署到运行最新操作系统映像和修补程序的节点池中。

*   现有节点中的一个被识别并标记用于升级。此节点上的 pod 会在节点池中的其他节点上正常终止和调度。

*   然后从 AKS 群集中删除该目标节点。

*   群集中的下一个节点使用相同的过程进行隔离和排空，直到作为升级过程的一部分，所有节点都被成功替换。

### 不可告人的秘密

敏感数据如访问凭证或密钥可以通过使用一个 `Kubernetes` 秘密被摄取到 pod 中。这个秘密首先是使用 Kubernetes API 创建的，当您定义您的 pod 或部署时，可以请求一个特定的秘密。这些秘密仅提供给具有需要秘密的调度 pod 的节点，并且存储在 `tmpfs` 中，而不是写入磁盘中。当节点上的最后一个 pod 请求删除密码时，密码将从节点的 `tmpfs` 中删除。此外，Kubernetes 的秘密存储在一个定义的名称空间中，只能由同一名称空间中的 pod 访问。

通过使用 Kubernetes secrets，您可以最大限度地减少 pod 或服务 YAML 清单中定义的敏感信息。在这里，您将请求存储在 Kubernetes API 服务器中的秘密，作为您的 YAML 清单的一部分。通过使用这种方法，您只提供了对秘密的特定 pod 访问。

### 注意

原始机密清单文件包含 base64 格式的机密数据，因此，该文件应被视为敏感信息，不应提交给源代码管理。

## 监视蓝色立方体服务

操作 Azure Kubernetes 服务的一个重要部分是能够监控在 AKS 实例中运行的集群、节点和工作负载。运行生产工作负载需要可靠的可靠性。Azure 附带了 Kubernetes，Azure Monitor 中提供了开箱即用的容器监控。在这一节中，我们将深入探讨 Azure Monitor 中可用的 Kubernetes 和容器监控服务。

### Azure 容器监视器

#### 概观

Azure Monitor 中的监控服务被称为 Azure Monitor for containers。Azure Monitor for containers 从两个角度为您提供监控:第一个角度直接来自 AKS 集群，第二个角度是您的订阅中的所有 AKS 集群。监控查看两个关键区域“健康状态”和“性能图表”,包括

*   **洞察力**:监控 Kubernetes 集群和容器。

*   **指标**:基于指标的聚类和 pod 图表。它基于一个时间序列数据库，该数据库直接从 AKS 资源提供程序收集数据，以获得 pod 和节点上的基本和标准性能指标。

*   **Log Analytics**: K8s and container logs viewing and search. It is the platform where Azure Monitor for containers store the data. You can run KQL queries to view all telemetries that Azure Monitor for containers collects such as perf, health, kubernetes events, container logs, and inventory.

    ![img/484429_1_En_7_Fig8_HTML.jpg](img/484429_1_En_7_Fig8_HTML.jpg)

    图 7-8

    Azure 容器架构监视器

#### 启用监控

启用 AKS 监控的最简单方法是部署 AKS 集群。有关部署 AKS 集群的详细信息，请参考第五章“部署 Azure Kubernetes 服务”。

可以使用以下方法之一启用对现有 AKS 集群的监控:

*   在 Azure Monitor 中或 Azure 门户的 AKS 集群中

# Azure Monitor for Containers

*   Azure PowerShell cmdlet `New-AzResourceGroupDeployment` 使用 ARM 模板此处: [`https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-enable-existing-clusters#enable-using-an-azure-resource-manager-template`](https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-enable-existing-clusters%2523enable-using-an-azure-resource-manager-template)

*   蓝色 CLI

*   仿地成形

启用 AKS 集群监控的最佳和最快方式是从 Azure Cloud Shell 中的 Azure CLI。要从 web 浏览器执行此操作，请导航至 [`https://shell.azure.com`](https://shell.azure.com) PowerShell 并运行以下程序。

```
az aks enable-addons -a monitoring -n ExistingAKSCluster -g ExistingAKSClusterResourceGroup
```

Listing 7-20 Enabling Azure Monitor for containers using Azure CLI

## Azure 监视器

在 Azure Monitor 中，你会在**洞察**下找到**容器**。在这里，您将看到 Azure 订阅中所有 AKS 群集的运行状况摘要。此外，您将看到 AKS 集群有多少个节点和系统/用户单元，以及节点或单元是否有任何健康问题。从这里单击一个集群，它会将您带到 AKS 集群本身的 Insights 部分。单击 AKS 集群会将您带到 Azure Monitor for containers 的 Insights 部分，该部分位于实际的 AKS 集群上。在这里，您将看到见解、指标和日志。现在让我们深入了解这三个领域。

![img/484429_1_En_7_Fig9_HTML.jpg](img/484429_1_En_7_Fig9_HTML.jpg)

图 7-9 Azure Monitor for containers 概述页面

### 洞察力

在 Insights 区域，您会发现许多关于监控 AKS 集群的有用数据。在 Insights 中，有四个区域:集群、节点、控制器和容器。

#### 串

在“Cluster”选项卡中，您会发现包含 AKS 集群运行状况关键性能指标的图表。它提供了节点计数和状态以及单元计数的性能图表，以及群集内的聚合节点内存和 CPU 利用率。在这里，您可以将时间范围从实时、小时更改为天，并添加筛选器以将范围缩小到特定信息，如服务、命名空间、节点池和您想要查看的节点。

#### 节点

在 Nodes 选项卡上，您将看到 AKS 集群中运行的节点，以及正常运行时间、节点上的 pod 数量、CPU 使用率、内存工作集和内存 RSS。您可以单击节点旁边的箭头将其展开，显示正在其上运行的窗格。这为您提供了一种快速查看 AKS 集群中嘈杂邻居的方法。

#### 控制器

在控制器选项卡上，您可以找到集群控制器的运行状况。同样，这里您将看到每个控制器的 CPU 使用率、内存工作集和内存 RSS，以及运行控制器的是什么。例如，您可以看到 `kubernetes-dashboard` pod 在 `kubernetes-dashboard` 控制器上运行。

您还可以查看 `kubernetes-dashboard` 窗格的属性。这些属性将为您提供诸如 pod 名称、pod 状态、Uid、标签等信息。

#### 容器

在 Containers 选项卡上，您将找到 AKS 集群中的所有容器。和其他选项卡一样，您可以看到 CPU 使用率、内存工作集和内存 RSS。您还将看到状态、它所属的单元、它正在运行的节点、它的正常运行时间以及它是否有任何重新启动。

您还可以在“容器”选项卡中查看容器日志。为此，请选择一个容器来显示其属性。在属性中，您可以单击查看容器实时日志(如下图所示)或查看容器日志。每三分钟收集一次容器日志数据。STDOUT 和 STDERR 是从每个 Docker 容器发送到日志分析的日志输出。

![img/484429_1_En_7_Fig10_HTML.jpg](img/484429_1_En_7_Fig10_HTML.jpg)

图 7-10 Azure Monitor for containers 实时日志和事件

点击**查看实时数据(预览)**将带您进入日志分析日志搜索页面，该容器的日志和事件显示在结果窗格中。

### 注意

动态数据在节点、控制器和容器选项卡中可用。它们将向您显示 kubernetes 事件(每个集群、名称空间和/或节点和/或 pod)和容器日志。

![img/484429_1_En_7_Fig11_HTML.jpg](img/484429_1_En_7_Fig11_HTML.jpg)

图 7-11 Azure Monitor for containers 分析视图

`kube-system` 当前未被收集并发送至日志分析。如果您不熟悉 Docker 日志，可以在这里的这篇 Docker 日志文章中找到关于 STDOUT 和 STDERR 的更多信息: [`https://docs.docker.com/config/containers/logging`](https://docs.docker.com/config/containers/logging) 。

### 注意

如果您想要为 `kube-system` 收集日志，您可以按照以下条款更改配置图: [`https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-agent-config`](https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-agent-config)

### 韵律学

在 metrics 区域，您可以看到基于指标的节点和 pod 图表，这些图表有助于您了解有关 AKS 集群的重要信息。下面的屏幕截图显示了几个示例图表，这些图表根据命名空间和集群中的可用核心总数按阶段划分显示了 pod。

![img/484429_1_En_7_Fig12_HTML.jpg](img/484429_1_En_7_Fig12_HTML.jpg)

图 7-12 Azure 容器监视器度量视图

在撰写本书时，唯一可用的标准度量名称空间是 `Microsoft.container.service/managed clusters`(来自 AKS 资源提供商)和自定义度量名称空间 `insights.container/nodes` 和 `insights.container/pods` (来自 container insights)。聚合可以是总和或平均值，您可以在下面的屏幕截图中看到这些指标:

![img/484429_1_En_7_Fig13_HTML.jpg](img/484429_1_En_7_Fig13_HTML.jpg)

图 7-13 Azure 容器监视器可用指标

在 metrics 区域中，您可以将图表固定到 Azure dashboard，并且可以基于条件(如窗格何时处于失败状态)创建警报。

![img/484429_1_En_7_Fig14_HTML.jpg](img/484429_1_En_7_Fig14_HTML.jpg)

图 7-14 为 Azure Monitor for containers 创建警报规则

### 日志分析

日志分析是 Azure Monitor 的一个特性。日志分析被许多 Azure 服务用来查看日志和搜索；分析数据以确定趋势、模式和问题；通过机器学习进行异常检测；以及更多。在日志分析中，您可以深入了解您的 AKS 集群和容器。以下屏幕截图显示了在 Azure Monitor for containers 中收集的日志架构:

![img/484429_1_En_7_Fig15_HTML.jpg](img/484429_1_En_7_Fig15_HTML.jpg)

图 7-15 Azure Monitor for containers 日志架构

`ContainerInsights` 架构中的数据类型显示在日志分析搜索结果中。显示日志分析搜索页面的一种方法是在 AKS 群集中单击日志。从搜索页面，您可以筛选搜索结果或运行查询。

从“日志分析搜索”页面，您可以构建查询来检索限定范围的数据。下面是三个用于检索 AKS 数据的日志分析查询示例。

```
Pods that have a restart count greater than 0 in the last 48 hours
let startTimestamp = ago(48hrs);
KubePodInventory
| where ClusterName =~ "AKSCLUSTERNAME"
| where ContainerRestartCount > 0
| where isnotnull(Name)
```

Listing 7-21 KQL query samples for retrieving AKS data

## 容器生命周期

```
ContainerInventory
| project Computer, Name, Image, ImageTag, ContainerState, CreatedTime, StartedTime, FinishedTime
| render table
```

## 久别事件

```
KubeEvents_CL
| where not(isempty(Namespace_s))
| sort by TimeGenerated desc
| render table
```

### 通过日志分析创建警报规则

我们使用下面的示例查询来返回基于所有阶段的 pod 阶段计数—失败的、待定的、未知的、正在运行的或成功的—通过日志分析查询来创建警报规则。

```
let endDateTime = now();
    let startDateTime = ago(1h);
    let trendBinSize = 1m;
    let clusterName = '<your-cluster-name>';
    KubePodInventory
    | where TimeGenerated < endDateTime
    | where TimeGenerated >= startDateTime
    | where ClusterName == clusterName
    | distinct ClusterName, TimeGenerated
    | summarize ClusterSnapshotCount = count() by bin(TimeGenerated, trendBinSize), ClusterName
    | join hint.strategy=broadcast (
        KubePodInventory
        | where TimeGenerated < endDateTime
        | where TimeGenerated >= startDateTime
        | distinct ClusterName, Computer, PodUid, TimeGenerated, PodStatus
        | summarize TotalCount = count(),
                    PendingCount = sumif(1, PodStatus =~ 'Pending'),
                    RunningCount = sumif(1, PodStatus =~ 'Running'),
                    SucceededCount = sumif(1, PodStatus =~ 'Succeeded'),
                    FailedCount = sumif(1, PodStatus =~ 'Failed')
                 by ClusterName, bin(TimeGenerated, trendBinSize)
    ) on ClusterName, TimeGenerated
    | extend UnknownCount = TotalCount - PendingCount - RunningCount - SucceededCount - FailedCount
    | project TimeGenerated,
              TotalCount = todouble(TotalCount) / ClusterSnapshotCount,
              PendingCount = todouble(PendingCount) / ClusterSnapshotCount,
              RunningCount = todouble(RunningCount) / ClusterSnapshotCount,
              SucceededCount = todouble(SucceededCount) / ClusterSnapshotCount,
              FailedCount = todouble(FailedCount) / ClusterSnapshotCount,
              UnknownCount = todouble(UnknownCount) / ClusterSnapshotCount
| summarize AggregatedValue = avg(PendingCount) by bin(TimeGenerated, trendBinSize)
```

Listing 7-22 KQL query sample to retrieve pod phase counts based on all phases

### 注意

以下为容器资源利用率创建预警规则的过程需要利用新的日志预警 API，如下 URL 所示: [`https://docs.microsoft.com/en-us/azure/azure-monitor/platform/alerts-log-api-switch`](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/alerts-log-api-switch) 。

按照以下步骤，使用日志分析查询在 Azure Monitor 中创建日志警报:

1.  登录 Azure 门户，从左侧窗格中选择 **Monitor** ，导航到 **Insights** ，然后选择 **Containers** 。

2.  从**受监控集群**选项卡的列表中选择一个集群。

3.  选择**日志**打开**监控**下的 Azure Monitor 日志页面。在该页面中，您可以编写和执行 Azure Log Analytics 查询。

4.  在**日志**页面，选择**+新建预警规则**。

5.  在**条件**部分，当<逻辑未定义> 自定义日志条件时，**选择。因为我们直接从 Azure Monitor 日志页面创建警报规则，所以会自动选择自定义日志搜索信号类型。**

6.  将列表 7-22 中的查询粘贴到**搜索查询**字段中。

7.  按照以下步骤配置警报:

    1.  在基于的**下拉列表中选择**公制测量**。这里，一个度量测量为查询中值高于我们指定阈值的每个对象创建一个警报。**

    2.  在**条件**下，选择大于的**，输入 **75** 作为 CPU 和内存利用率告警的初始基线阈值。对于低磁盘空间警报，输入 **90** 。您可以输入符合标准的不同值。**

    3.  在基于部分的**触发预警下，选择**连续违规**。在下拉列表中选择大于**的**，输入 **2** 。**

    4.  如果您想为容器 CPU 或内存利用率配置一个警报，选择上**聚合下的**容器名**。如果要为集群节点配置低磁盘警报，选择 **ClusterId** 。**

    5.  在基于段评估的**下，将**周期值**配置为 **60 分钟**。这样，规则将每隔 5 分钟执行一次，并将返回从当前时间开始的最后一个小时内创建的记录。当您将时间跨度设置为较宽的窗口(这将导致潜在的数据延迟)时，可确保查询返回数据，以避免任何从未触发警报的误报。**

8.  点击**完成**。

9.  在**警报规则名称**字段中提供一个有意义的名称。您还可以指定一个**描述**，它提供了这个警报的详细信息。最后，为此警报选择适当的严重性级别。

10.  在创建时接受**启用规则的默认值，以便立即激活警报。**

11.  您可以选择现有的操作组或创建新组。这是确保每次触发此警报时采取相同操作的方法。您可以根据您的 ITSM 团队管理事件的方式来配置此部分。

12.  点击**创建预警规则**完成预警规则。规则立即开始执行。

有关使用日志分析查询语言创建警报的更多信息，您可以在此处访问微软文档：[`https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-alerts`](https://docs.microsoft.com/en-us/azure/azure-monitor/insights/container-insights-alerts)。

#### 库伯勒原木

如果某个节点有问题，应该使用 Azure Monitor for containers 中提供的节点监控开始故障排除。如果需要超越 Azure Monitor for containers，可以使用 `kubelet` 日志。您可以使用 `journalctl` 从任何 AKS 节点查看 `kubelet` 日志。为此，您需要首先 SSH 到您想要查看日志的集群节点。通过 SSH 连接到节点后，执行以下语法。

```
sudo journalctl -u kubelet -o cat

Listing 7-23kubelet log retrieval
```

这将开始滚动 `kubelet` 日志，让您深入了解节点上发生的活动。

#### Kubernetes 主组件日志

值得注意的是，使用 AKS 时，默认情况下不会收集 Kubernetes 主节点日志。没有收集这些日志，因为 AKS 是微软的托管服务，它们管理主 Kubernetes 节点。因此，深入研究主节点的故障排除并不常见。如果您需要查看来自任何主节点的日志，您可以打开日志收集，将日志发送到日志分析工作区。

要在 Azure 门户中启用主节点日志收集，请导航到 AKS 资源组。不要转到具有此名称格式 `MC _ resource group name _ AKS cluster name _ REGION` 的 AKS 资源组。进入 AKS 资源组后，单击诊断设置。单击 AKS 集群。

![img/484429_1_En_7_Fig16_HTML.jpg](img/484429_1_En_7_Fig16_HTML.jpg)

图 7-16 AKS 集群的诊断设置

然后点击**添加诊断设置**。

![img/484429_1_En_7_Fig17_HTML.jpg](img/484429_1_En_7_Fig17_HTML.jpg)

图 7-17 为 AKS 集群添加诊断设置

如下图所示配置诊断设置，将日志发送到日志分析工作区。您将为诊断收集命名，选择或创建新的日志分析工作区，并选择要从中收集日志的主节点。

![img/484429_1_En_7_Fig18_HTML.jpg](img/484429_1_En_7_Fig18_HTML.jpg)

图 7-18 为 AKS 集群配置诊断设置

保存诊断日志设置后，您现在应该在 AKS 资源组上看到该设置，如图 7-19 所示。

![img/484429_1_En_7_Fig19_HTML.jpg](img/484429_1_En_7_Fig19_HTML.jpg)

图 7-19 已配置 AKS 集群的诊断设置

要查看来自 Kubernetes 主节点的实际日志，请转到您将日志发送到的日志分析工作区，并运行清单 7-24 中所示的搜索查询之一。

```
AzureDiagnostics
| Where Category == "kube-apiserver"
| project log_s

AzureDiagnostics
| where Category == "kube-controller-manager"
| project log_s

AzureDiagnostics
| where Category == "kube-scheduler"
| project log_s

AzureDiagnostics
| where Category == "kube-audit"
| project log_s

AzureDiagnostics
| where Category == "guard"
| project log_s

AzureDiagnostics
| where Category == "cluster-autoscaler"
| project log_s

Listing 7-24KQL queries to retrieve Kubernetes master logs
```

## Azure Kubernetes 服务中的业务连续性和灾难恢复

在您的 AKS 群集中运行的应用将具有业务所要求的特定服务级别目标和协议（SLO 和 SLA）。作为 AKS 操作员，您的职责之一是考虑如何部署和管理 AKS，以满足这些 SLA 和 SLO。所有服务都会有这样或那样的中断，Azure Kubernetes 服务也不例外。通过了解 AKS 的底层组件以及它们如何提供服务，您可以满足或超过应用所有者的期望。

### 思考 SLA 和您的需求

考虑灾难恢复时，了解一些基本概念是很有用的。在灾难恢复中有一些主要的保护措施，即恢复时间目标（RTO）和恢复点目标（RPO）。RTO 定义了发生中断时恢复服务所需的时间。RPO 定义了发生此类宕机时丢失的数据量。

这两个术语都依赖于正式灾难的声明，即整个网站或服务完全不可用。还可能存在这样的情况，其中站点或服务处于降级模式，并且决定故障转移到服务的另一个站点或实例。RTO 和 RPO 是在发布灾难声明时衡量的。

在宣告失败之前，您可以确保 AKS 集群的部署方式能够防止常见的失败。让我们看看存在的各种级别的故障，以及如何使用 AKS 和 Azure 特性来防范它们。

### 数据持久性和复制

在 AKS 集群中运行的应用可能具有写入永久存储的有状态数据。需要考虑的一点是该存储提供的复制和保护级别。存储可能位于以下任何位置：

*   Azure VM 工作节点上的本地存储
*   Azure 托管磁盘
*   Azure 文件
*   其他 NFS 解决方案

Azure VM worker 节点上的本地存储使用 Azure 托管磁盘，持久托管磁盘卷的树内供应机制也是如此。托管磁盘仅提供本地冗余存储，这为数据中心内的驱动器故障提供保护，但不为 Azure 中的数据中心故障提供保护。Azure 文件可以配置为使用地理冗余存储，其中数据从一个 Azure 数据中心复制到另一个区域的配对数据中心。其他 NFS 解决方案可能提供不同级别的冗余。

如果应用卷上存在必须针对站点故障进行保护的持久数据，则应部署某种类型的复制或数据保护解决方案，以便在发生故障时保护这些数据。

### 防止故障

除了防止数据故障之外，AKS 中还可能发生许多其他故障。下面几节将回顾每一个错误和可能的缓解策略，以保护您的应用。

#### 主节点故障

Azure Kubernetes 服务是一种托管服务，不提供对集群主节点层的可见性。如果主节点出现故障，群集将自动用新的主节点替换该主节点。作为操作员，对于主节点的故障，您几乎无能为力。

#### 工作节点故障

作为工作节点的 Azure 虚拟机偶尔会出现错误和故障。如果某个节点出现故障，AKS 服务会用一个正常工作的节点替换该节点。然而，在一段时间内，您的运行能力会下降。对于关键群集，建议运行时具有足够的备用容量，以在不影响性能的情况下吸收单个节点的故障。

群集可以手动配置足够的节点来支持当前的性能要求，并有足够的开销来在停机期间维持性能。例如，让我们假设您有一个运行在 75%容量的四节点集群。如果一个节点丢失，其他三个节点将需要以 100%的容量运行，以符合当前的性能目标，直到第四个节点被替换。这是一种不太理想的情况。通过向群集中添加第五个节点，总体群集利用率现在将为 60%，而在停机期间，单个节点的损失将导致利用率增加到 75%。

手动配置集群大小是一个选项，但是众所周知，集群消耗是可变的。因此，更有意义的做法是监控当前利用率，并根据需要触发扩展集群的操作，或者利用当前预览中的集群自动扩展功能。

#### 数据中心故障

Microsoft Azure 区域由多个数据中心组成。最近，许多 Azure 区域都引入了可用性区域。每个可用性区域都是一组地理上独立的资源，与同一区域的其他可用性区域有高带宽、低延迟的连接。可用性区域的目的是针对给定区域的数据中心故障提供保护。

AKS 具有预览功能，允许 AKS 群集跨越多个可用性区域。如果数据中心发生故障，假设每个可用性区域都有可用的工作节点，您的应用和 AKS 管理平面将继续不间断运行。该功能可能会在不久的将来全面推出，但是需要重新部署集群，以便将其迁移到可用性区域。目前，AKS 的数据中心中断需要像区域性故障一样处理。

#### 区域性失败

虽然 Azure 的区域性中断非常罕见，但也不是完全没有听说过。AKS 群集不会跨区域扩展，因此问题就变成了在您的群集上运行的应用需要什么级别的保护。有几种不同的运营模式：

*   冷启动
*   标灯
*   暖星团
*   热集群

每一种都有不同的成本和回收特性。冷启动包括在另一个区域创建新的 AKS 集群。群集中应用的持久性将从备份中恢复。一旦 AKS 群集调配完毕并开始运行，并且备份恢复到适当的存储目标，应用就可以在群集上启动。这是成本最低的选项，并将具有较高的 RTO 和 RPO。

试点照明场景将包括在另一个容量减少的区域运行 AKS 集群。同样，集群中运行的应用的持久数据将从备份中恢复。在发生灾难时，群集将被扩展，备份将被恢复，应用将被部署。由于群集容量减少，这是一个低成本选项，并且仍然具有较高的 RTO 和 RPO。

暖集群场景包括在另一个已经运行应用的区域运行完全配置的 AKS 集群。某些类型的存储复制服务可能存在几分钟或几小时的延迟。恢复只需将面向公众的 DNS 条目切换到热站点。由于群集和数据复制的容量更高，这是一个成本较高的解决方案，但 RTO 和 RPO 都大大降低了。

在热集群场景中，一个完全配置的 AKS 集群在另一个区域运行，应用已经在运行并为请求提供服务。在这种情况下，存储复制解决方案需要接近同步。一个区域出现故障，只需在另一个区域上扩展集群即可处理额外的负载。这是迄今为止成本最高的解决方案，但是对于故障，RTO 和 RPO 接近于零。

每种解决方案都有其优点和缺点；因此，与额外保护的成本相比，应用所有者需要确定其应用的可接受停机时间和数据丢失量。

## 摘要

在 AKS 中部署应用之前，了解如何正确管理 AKS 资源很重要。AKS 集群操作员的角色是这里的关键。尽管 AKS 是一项受管理的 Kubernetes 服务，但需要提前规划一些管理操作，如扩展、身份和访问、联网、安全、监控和业务连续性规划。

在本章中，您了解了在 AKS 中经常会遇到的常见集群管理操作。我们探讨了如何正确扩展 AKS 集群，AKS 可用的存储选项，以及开始管理 AKS 集群所需的 AKS 网络、访问和身份以及安全概念。然后，我们研究了 Azure Monitor for containers 如何帮助您监控 AKS 资源。最后，我们讨论了 Azure Kubernetes 服务部署的业务连续性和灾难恢复最佳实践。