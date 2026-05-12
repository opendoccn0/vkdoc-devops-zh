# Google Cloud Platform 上的 Kubernetes

Google Cloud Platform 是一个公有云计算平台，包括数据库服务和基础设施，应用程序和网站可以托管在托管虚拟机上。这个一体化的 PaaS/IaaS 是一个服务集合，可分类为计算、存储和数据库、网络、大数据、机器学习等。

### 问题

虽然 CoreOS 上预装了 Docker，但 Kubernetes 没有。如第 2 章所述，Kubernetes 必须安装在 CoreOS 上。

### 解决方案

对于使用 Kubernetes 最感兴趣的服务类别是计算，它包括用于在 Google 基础设施上的虚拟机上运行大规模工作负载的计算引擎、用于开发可扩展 Web 和移动应用的 App Engine，以及用于在 Google 基础设施上的 Kubernetes 上运行 Docker 容器的容器引擎。Google 容器引擎是一个基于 Kubernetes 的 Docker 容器集群管理器，因此不需要安装 Kubernetes。我们将使用 Google 容器引擎，这是一个 Google 托管的 Kubernetes 服务。Google 容器引擎预装了 Docker，并提供了对 Google Cloud Platform 的内置支持，如前所述，它既是基础设施即服务 (IaaS) 又是平台即服务 (PaaS)。Google Cloud Platform 是 Amazon Web Services (AWS) 的替代品，而 AWS 是我们在其他大多数章节中使用的云提供商。

### 概述

后续章节讨论的设计模式同样可以在 Google Cloud Platform 上使用，不过配置可能会有所不同。在本章中，我们将使用 Google 计算引擎创建一个虚拟机实例，使用二进制文件在其上安装 Kubernetes，然后创建一个示例 Kubernetes 应用和服务。我们还将讨论使用 Google 容器引擎，该引擎是基于 Kubernetes 的 Docker 容器集群管理器。我们将采取的步骤如下：

-   设置环境
-   在 Google Cloud Platform 上创建项目
-   启用权限
-   启用计算引擎 API
-   创建虚拟机实例
-   连接到虚拟机实例
-   预留静态地址
-   创建 Kubernetes 集群
-   创建 Kubernetes 应用和服务
-   停止集群
-   将 Kubernetes 与 Google 容器引擎一起使用

### 设置环境

要在 Google Cloud Platform 上创建 Kubernetes 集群并在其上部署应用，我们将使用以下步骤：

1.  创建一个项目。
2.  启用计算引擎 API。
3.  启用权限。
4.  创建并连接到虚拟机实例。
5.  预留静态地址。
6.  创建 Kubernetes 集群。
7.  创建示例 Kubernetes 应用和服务。

唯一的先决条件是安装适用于 Google Cloud Platform 的 SSH，如图 3-1 所示。

![A436976_1_En_3_Fig1_HTML.jpg](img/A436976_1_En_3_Fig1_HTML.jpg)

**图 3-1.** 安装适用于 Google Cloud Platform 的 SSH

我们还需要在 [`https://console.cloud.google.com/billing`](https://console.cloud.google.com/billing) 创建一个新的结算账户。在使用计算引擎 API 之前，需要为项目启用结算。大部分 Google Cloud Platform 工件也可以使用命令行工具 `gcloud` 创建和/或管理。在本章的大部分内容中，我们使用了 Google Cloud Platform 控制台，但某些配置除外。这些配置包括配置 `kubectl` 以使用特定项目、将 Docker 镜像推送到 Google 容器注册表以及删除 Google 容器引擎集群。



### 在 Google Cloud Platform 上创建项目

要创建项目，请导航至 Google Cloud Platform 控制台，地址为 [`https://console.cloud.google.com/start`](https://console.cloud.google.com/start)。如下图所示，将显示 Google Cloud Platform 控制台（图 3-2）。

![A436976_1_En_3_Fig2_HTML.jpg](img/A436976_1_En_3_Fig2_HTML.jpg)

图 3-2. 显示 Google Cloud Platform 控制台

选择 `Project` 下拉菜单，然后点击 `Create Project`，如图 3-3 所示。

![A436976_1_En_3_Fig3_HTML.jpg](img/A436976_1_En_3_Fig3_HTML.jpg)

图 3-3. 选择 `Create Project` 开始创建项目

在 `New Project` 对话框中，指定一个 `Project name`（例如 `Kube-GCE`），并可选地在高级选项中设置一个 `App Engine location`。点击 `Create`，如图 3-4 所示。

![A436976_1_En_3_Fig4_HTML.jpg](img/A436976_1_En_3_Fig4_HTML.jpg)

图 3-4. 创建项目

将显示消息 `Creating project "Kube-GCE"`，如图 3-5 所示。

![A436976_1_En_3_Fig5_HTML.jpg](img/A436976_1_En_3_Fig5_HTML.jpg)

图 3-5. 显示“正在创建项目“Kube-GCE””消息

新项目会添加到仪表盘的项目列表中，如图 3-6 所示。

![A436976_1_En_3_Fig6_HTML.jpg](img/A436976_1_En_3_Fig6_HTML.jpg)

图 3-6. 已添加新项目

可以从项目列表中选择 `Kube-GCE` 项目以查看其详细信息，如图 3-7 所示，或者你也可以使用 `Create Project` 来创建另一个项目。

![A436976_1_En_3_Fig7_HTML.jpg](img/A436976_1_En_3_Fig7_HTML.jpg)

图 3-7. 选择一个项目

仪表盘可通过 [`https://console.cloud.google.com/projectselector/home/dashboard`](https://console.cloud.google.com/projectselector/home/dashboard) 访问。项目 `Kube-GCE` 应列在仪表盘上，如图 3-8 所示。

![A436976_1_En_3_Fig8_HTML.jpg](img/A436976_1_En_3_Fig8_HTML.jpg)

图 3-8. 仪表盘上的项目描述

如果尚不存在任何项目，则仪表盘 URL [`https://console.cloud.google.com/projectselector/home/dashboard`](https://console.cloud.google.com/projectselector/home/dashboard) 将显示一个对话框提示创建项目，如图 3-9 所示。

![A436976_1_En_3_Fig9_HTML.jpg](img/A436976_1_En_3_Fig9_HTML.jpg)

图 3-9. 仪表盘对话框中的 `Create a Project` 链接

项目可以在 [`https://console.cloud.google.com/iam-admin/projects`](https://console.cloud.google.com/iam-admin/projects) 进行管理，如图 3-10 所示。

![A436976_1_En_3_Fig10_HTML.jpg](img/A436976_1_En_3_Fig10_HTML.jpg)

图 3-10. 在“所有项目”中管理项目

### 启用权限

要为项目启用权限，请导航至 [`https://console.cloud.google.com/iam-admin/projects`](https://console.cloud.google.com/iam-admin/projects) 上的项目页面。选择 `Kube-GCE` 项目，如图 3-11 所示。

![A436976_1_En_3_Fig11_HTML.jpg](img/A436976_1_En_3_Fig11_HTML.jpg)

图 3-11. 选择一个项目

将显示项目资源的权限。将所有权限都修改为 `Owner`，如图 3-12 所示。

![A436976_1_En_3_Fig12_HTML.jpg](img/A436976_1_En_3_Fig12_HTML.jpg)

图 3-12. 为项目设置权限

### 启用 Compute Engine API

为了能够创建虚拟机以及创建 Kubernetes 集群，我们需要启用 Compute Engine API。访问 [`https://console.cloud.google.com/apis/dashboard`](https://console.cloud.google.com/apis/dashboard) 上的仪表盘。在 `Use Google APIs` 字段中，点击 `Enable and Manage APIs` 链接，如图 3-13 所示。

![A436976_1_En_3_Fig13_HTML.jpg](img/A436976_1_En_3_Fig13_HTML.jpg)

图 3-13. 选择 `Enable and Manage APIs` 链接

对于一个新项目，Compute Engine API 默认不会列出，如图 3-14 所示。

![A436976_1_En_3_Fig14_HTML.jpg](img/A436976_1_En_3_Fig14_HTML.jpg)

图 3-14. 列出已启用和已禁用的 API

要解决此问题，请点击 `ENABLE API`，如图 3-15 所示。

![A436976_1_En_3_Fig15_HTML.jpg](img/A436976_1_En_3_Fig15_HTML.jpg)

图 3-15. 点击 `ENABLE API`

然后选择 Compute Engine API，如图 3-16 所示。

![A436976_1_En_3_Fig16_HTML.jpg](img/A436976_1_En_3_Fig16_HTML.jpg)

图 3-16. 选择 Google Compute Engine API

选定 Compute Engine API。点击 `ENABLE`，如图 3-17 所示。

![A436976_1_En_3_Fig17_HTML.jpg](img/A436976_1_En_3_Fig17_HTML.jpg)

图 3-17. 启用 Compute Engine API

要能够启用 API，如果尚未启用，则必须为该项目启用结算功能。在 `Billing Required` 对话框中点击 `Enable Billing`，如图 3-18 所示。

![A436976_1_En_3_Fig18_HTML.jpg](img/A436976_1_En_3_Fig18_HTML.jpg)

图 3-18. 启用结算功能

将显示一条 `ENABLING` 消息，如图 3-19 所示。

![A436976_1_En_3_Fig19_HTML.jpg](img/A436976_1_En_3_Fig19_HTML.jpg)

图 3-19. Google Compute Engine API 正在启用

如果不存在结算账户，请在 `Enable Billing for Project` 对话框中点击 `Create Billing Account`，如图 3-20 所示。

![A436976_1_En_3_Fig20_HTML.jpg](img/A436976_1_En_3_Fig20_HTML.jpg)

图 3-20. 创建结算账户

创建结算账户后，应启用 Compute Engine API。要确定是否需要为项目创建凭据，请点击 `Go to Credentials`，如图 3-21 所示。

![A436976_1_En_3_Fig21_HTML.jpg](img/A436976_1_En_3_Fig21_HTML.jpg)

图 3-21. 导航至凭据页面

如凭据页面所示，无需创建新凭据，可使用应用程序默认凭据。点击 `Cancel`，如图 3-22 所示。

![A436976_1_En_3_Fig22_HTML.jpg](img/A436976_1_En_3_Fig22_HTML.jpg)

图 3-22. 确定是否需要添加凭据

现已为 `Kube-GCE` 项目启用 Google Compute Engine API，如图 3-23 所示。

![A436976_1_En_3_Fig23_HTML.jpg](img/A436976_1_En_3_Fig23_HTML.jpg)

图 3-23. 已启用 Google Compute Engine API

Google Compute Engine API 应列在仪表盘中，如图 3-24 所示。

![A436976_1_En_3_Fig24_HTML.jpg](img/A436976_1_En_3_Fig24_HTML.jpg)

图 3-24. Google Compute Engine API 显示为“已启用”

如图 3-25 中消息 `A project is needed to enable APIs` 所示，要启用 Google Compute Engine API，需要一个项目。

![A436976_1_En_3_Fig25_HTML.jpg](img/A436976_1_En_3_Fig25_HTML.jpg)

图 3-25. 启用 API 需要一个项目



### 创建虚拟机实例

Compute Engine API 用于配置虚拟机实例。要创建虚拟机实例，请导航至虚拟机实例页面：[`https://console.cloud.google.com/compute/instances`](https://console.cloud.google.com/compute/instances)。在 Compute Engine 对话框中，点击“创建实例”，如图 3-26 所示。

![A436976_1_En_3_Fig26_HTML.jpg](img/A436976_1_En_3_Fig26_HTML.jpg)

图 3-26. 点击“创建实例”

在“创建实例”页面中，指定实例名称（例如 `vm-kube-gce`）。然后选择区域、机器类型、身份和 API 访问权限，如图 3-27 所示。

![A436976_1_En_3_Fig27_HTML.jpg](img/A436976_1_En_3_Fig27_HTML.jpg)

图 3-27. “创建实例”页面

点击“创建”，如图 3-28 所示。

![A436976_1_En_3_Fig28_HTML.jpg](img/A436976_1_En_3_Fig28_HTML.jpg)

图 3-28. 点击“创建”

一个新的虚拟机实例即创建完成，如图 3-29 所示。

![A436976_1_En_3_Fig29_HTML.jpg](img/A436976_1_En_3_Fig29_HTML.jpg)

图 3-29. 新的虚拟机实例

选择该虚拟机实例以查看其统计数据，例如 CPU 利用率，如图 3-30 所示。初始时，图表可能没有数据。

![A436976_1_En_3_Fig30_HTML.jpg](img/A436976_1_En_3_Fig30_HTML.jpg)

图 3-30. 查看虚拟机的 CPU 利用率

### 连接到虚拟机实例

要连接到虚拟机实例，请点击 SSH，如图 3-31 所示。

![A436976_1_En_3_Fig31_HTML.jpg](img/A436976_1_En_3_Fig31_HTML.jpg)

图 3-31. 点击 SSH 开始连接到虚拟机实例

此时应显示一条“正在连接...”消息，如图 3-32 所示。

![A436976_1_En_3_Fig32_HTML.jpg](img/A436976_1_En_3_Fig32_HTML.jpg)

图 3-32. 正在连接到虚拟机实例

虚拟机实例已连接成功，并显示命令提示符。

#### 预留静态外部 IP 地址

每个虚拟机实例都会被分配一个内部 IP 地址，用于与同一网络上的其他虚拟机实例通信。为了能够与网络外部通信（例如，通过互联网下载 Kubernetes 二进制文件），我们需要为虚拟机实例分配一个静态外部 IP 地址。请导航至网址 [`https://console.cloud.google.com/networking/addresses`](https://console.cloud.google.com/networking/addresses) 来创建静态外部 IP 地址。

在“预留静态地址”页面中，点击“区域”，并指定一个区域。在“附加到”字段中，选择之前创建的虚拟机实例。然后点击“预留”，如图 3-33 所示。

![A436976_1_En_3_Fig33_HTML.jpg](img/A436976_1_En_3_Fig33_HTML.jpg)

图 3-33. 点击“预留”以保留静态地址

一个静态外部 IP 地址即为该虚拟机实例预留成功。

### 创建 Kubernetes 集群

要创建 Kubernetes 集群，请在虚拟机实例的 Shell 中运行以下任一命令。

```
curl -sS https://get.k8s.io | bash
```

或

```
wget -q -O - https://get.k8s.io | bash
```

Kubernetes 二进制文件开始下载，如图 3-34 所示。

![A436976_1_En_3_Fig34_HTML.jpg](img/A436976_1_En_3_Fig34_HTML.jpg)

图 3-34. 下载 Kubernetes 二进制文件

然后 Kubernetes 集群启动，如图 3-35 所示。

![A436976_1_En_3_Fig35_HTML.jpg](img/A436976_1_En_3_Fig35_HTML.jpg)

图 3-35. 启动一个包含四个节点的 Kubernetes 集群

要列出服务，请运行以下命令：

```
kubectl.sh get --all-namespaces services
```

列出的服务如图 3-36 所示。

![A436976_1_En_3_Fig36_HTML.jpg](img/A436976_1_En_3_Fig36_HTML.jpg)

图 3-36. 列出所有命名空间中的服务

要列出所有 Pod，请运行以下命令：

```
kubectl.sh get --all-namespaces pods
```

所有命名空间中的所有 Pod 都会被列出，如图 3-37 所示。

![A436976_1_En_3_Fig37_HTML.jpg](img/A436976_1_En_3_Fig37_HTML.jpg)

图 3-37. 列出所有 Pod

要列出所有节点，请运行以下命令：

```
kubectl.sh get nodes
```

列出的节点包括一个控制节点和三个工作节点，如图 3-38 所示。

![A436976_1_En_3_Fig38_HTML.jpg](img/A436976_1_En_3_Fig38_HTML.jpg)

图 3-38. 列出 Kubernetes 集群节点

通过以下命令列出所有命名空间：

```
kubectl.sh get namespaces
```

列出的两个命名空间是 `default` 和 `kube-system`，如图 3-39 所示。

![A436976_1_En_3_Fig39_HTML.jpg](img/A436976_1_En_3_Fig39_HTML.jpg)

图 3-39. 列出命名空间

虚拟机实例的 CPU 利用率可能会在控制台中显示，如图 3-40 所示。

![A436976_1_En_3_Fig40_HTML.jpg](img/A436976_1_En_3_Fig40_HTML.jpg)

图 3-40. 显示 CPU 利用率图表

虚拟机实例页面也会列出为 Kubernetes 集群启动的控制节点和工作节点实例，如图 3-41 所示。

![A436976_1_En_3_Fig41_HTML.jpg](img/A436976_1_En_3_Fig41_HTML.jpg)

图 3-41. 列出 Kubernetes 控制节点和工作节点实例

选择“外部 IP 地址”标签页，列出所有外部 IP 地址，包括控制节点和工作节点实例的 IP 地址，如图 3-42 所示。

![A436976_1_En_3_Fig42_HTML.jpg](img/A436976_1_En_3_Fig42_HTML.jpg)

图 3-42. 列出外部 IP 地址



### 创建 Kubernetes 应用和服务

在本节中，我们将使用 Docker 镜像 `nginx` 创建一个示例 Kubernetes 应用。以下命令为 `nginx` Docker 镜像创建了一个部署。

```
kubectl.sh --namespace=default run nginx --image=nginx --replicas=3 --port=80
```

部署 `"nginx"` 已创建，如图 3-43 所示。

![A436976_1_En_3_Fig43_HTML.jpg](img/A436976_1_En_3_Fig43_HTML.jpg)

图 3-43. 创建部署 `nginx`

列出 Pod，包括 Pod 运行的节点：

```
kubectl.sh get pods -o wide
```

三个 Pod 副本（包含节点信息）已列出，如图 3-44 所示。

![A436976_1_En_3_Fig44_HTML.jpg](img/A436976_1_En_3_Fig44_HTML.jpg)

图 3-44. 列出节点副本

列出部署：

```
kubectl.sh get deployments
```

为 `LoadBalancer` 类型创建一个服务：

```
kubectl.sh expose deployment nginx --port=80 --type=LoadBalancer
```

列出服务：

```
kubectl.sh get services
```

前述命令的输出如图 3-45 所示。

![A436976_1_En_3_Fig45_HTML.jpg](img/A436976_1_En_3_Fig45_HTML.jpg)

图 3-45. 列出部署和服务

描述 `nginx` 服务：

```
kubectl.sh describe svc nginx
```

服务描述（包括服务端点及任何错误信息）已列出，如图 3-46 所示。

![A436976_1_En_3_Fig46_HTML.jpg](img/A436976_1_En_3_Fig46_HTML.jpg)

图 3-46. 列出服务描述

接下来，我们将调用一个服务端点。复制一个服务端点，如图 3-47 所示。

![A436976_1_En_3_Fig47_HTML.jpg](img/A436976_1_En_3_Fig47_HTML.jpg)

图 3-47. 获取服务端点

使用 `curl` 调用该服务端点。

```
curl 10.244.1.5
```

服务的 HTML 标记已列出，如图 3-48 所示。

![A436976_1_En_3_Fig48_HTML.jpg](img/A436976_1_En_3_Fig48_HTML.jpg)

图 3-48. 调用服务端点

类似地，调用另一个服务端点：

```
curl 10.244.2.5
```

第二个服务端点也被成功调用，如图 3-49 所示。

![A436976_1_En_3_Fig49_HTML.jpg](img/A436976_1_En_3_Fig49_HTML.jpg)

图 3-49. 调用另一个服务端点

### 停止集群

要停止虚拟机实例，在控制台中选择实例并点击“停止”，如图 3-50 所示。

![A436976_1_En_3_Fig50_HTML.jpg](img/A436976_1_En_3_Fig50_HTML.jpg)

图 3-50. 选择所有节点并点击停止

在验证对话框中，选择“停止”，如图 3-51 所示。

![A436976_1_En_3_Fig51_HTML.jpg](img/A436976_1_En_3_Fig51_HTML.jpg)

图 3-51. 停止虚拟机实例

虚拟机实例已停止，如图 3-52 所示。

![A436976_1_En_3_Fig52_HTML.jpg](img/A436976_1_En_3_Fig52_HTML.jpg)

图 3-52. 虚拟机实例正在停止

### 将 Kubernetes 与 Google Container Engine 结合使用

Google Container Engine 是 Google 托管的服务，用于运行 Docker 容器的 Kubernetes 集群。Google Container Engine 是 Google Cloud Platform 的一个组件。它全面管理和编排集群，包括根据指定的 CPU 和内存要求调度并运行容器。Google Container Engine 提供了使用私有云、公有云或混合云的灵活性，并根据资源利用率提供集群的自动扩展。Google Cloud Logging、Google Cloud VPN、Google Container Registry 以及 Google 账户和角色权限等 Google 服务已与 Google Container Engine 集成。

要在 Google Container Engine 上运行 Kubernetes 应用，需采用以下步骤。

1.  如果尚未创建结算账户，请先创建一个。  
2.  在 Google Cloud Platform 上创建一个项目。  
3.  为项目启用权限。  
4.  为项目启用结算功能。  
5.  启用 Google Compute Engine 和 Google Container Engine API。  
6.  创建一个 Google 容器集群。  
7.  连接到 Google Cloud Shell。  
8.  为容器集群配置 `kubectl`。  
9.  测试 Kubernetes 集群。  

除需要启用 Google Container Engine API 外，我们在本章前面已经讨论了步骤 1 到 5。在本节中，我们将讨论步骤 6 及后续步骤。我们使用了一个名为 `Kube-GKE` 的项目。

#### 创建 Google 容器集群

在 Google Container Engine（网址 `https://console.cloud.google.com/kubernetes`）上选择要创建 Google 容器集群的项目。系统会调用类似于 `https://console.cloud.google.com/kubernetes/list?project=kubernete-gke` 的 URL。在“容器集群”中，点击“创建容器集群”，如图 3-53 所示。

![A436976_1_En_3_Fig53_HTML.jpg](img/A436976_1_En_3_Fig53_HTML.jpg)

图 3-53. 点击“创建容器集群”

系统会调用 URL `https://console.cloud.google.com/kubernetes/add?project=kubernetes-gke`（URL 可能略有不同），并显示一个用于指定容器集群详细信息的输入表单，如图 3-54 所示。

![A436976_1_En_3_Fig54_HTML.jpg](img/A436976_1_En_3_Fig54_HTML.jpg)

图 3-54. 指定集群名称、区域和机器类型

指定一个集群名称，或保留默认集群名称（例如 `kube-cluster-1`）。选择一个区域，例如 `us-east1-d`。选择机器类型为 CPU 核心数。例如，选择 1 vCPU（拥有 3.75 GB 内存）。指定集群大小，例如 3。将子网络设置保持为“默认”。可选地选择日志记录和监控选项，然后点击“创建”，如图 3-55 所示。

![A436976_1_En_3_Fig55_HTML.jpg](img/A436976_1_En_3_Fig55_HTML.jpg)

图 3-55. 创建容器集群

已创建一个容器集群，如图 3-56 所示。

![A436976_1_En_3_Fig56_HTML.jpg](img/A436976_1_En_3_Fig56_HTML.jpg)

图 3-56. 容器集群 `kube-cluster-1`

#### 连接到 Google Cloud Shell

要连接到 Google Cloud Shell，请点击 ➤ 图标，如图 3-57 所示。应显示“欢迎使用 Cloud Shell”消息以及 Cloud Shell 的命令提示符。

![A436976_1_En_3_Fig57_HTML.jpg](img/A436976_1_En_3_Fig57_HTML.jpg)

图 3-57. 连接到 Google Cloud Shell

#### 配置 `kubectl`

`kubectl` 命令行界面用于管理集群中的资源。如果存在多个容器集群，则需要为要管理的集群配置 `kubectl`。使用 `gcloud`（Google Cloud Platform 的命令行工具），运行以下命令为特定集群配置 `kubectl`。命令中必须包含区域，并使用 `--zone` 选项：

```
gcloud container clusters get-credentials kube-cluster-1 --zone us-east1-d
```

系统会获取集群端点和认证数据，并为 `kube-cluster-1` 生成一个 `kubeconfig` 条目，如图 3-58 所示。

![A436976_1_En_3_Fig58_HTML.jpg](img/A436976_1_En_3_Fig58_HTML.jpg)

图 3-58. 为集群配置 `kubectl`



#### 测试 Kubernetes 集群

可以通过以下命令列出集群信息：

```
kubectl cluster-info
```

如图 3-59 所示，Kubernetes 主节点和其他集群组件正在运行。

![A436976_1_En_3_Fig59_HTML.jpg](img/A436976_1_En_3_Fig59_HTML.jpg)

图 3-59. 列出集群信息

接下来，我们将创建一个 Node 应用来测试该集群。创建一个名为 `hellonode`（或其他文件夹名）的文件夹。在 `hellonode` 文件夹中，使用 `vi` 编辑器创建一个 Node 文件 `server.js`，如图 3-60 所示。

![A436976_1_En_3_Fig60_HTML.jpg](img/A436976_1_En_3_Fig60_HTML.jpg)

图 3-60. 创建 Node 脚本 `server.js`

Node 脚本 `server.js` 对任何请求都响应 `Hello World!`。

```
var http = require('http');
var handleRequest = function (request, response) {
response.writeHead(200);
response.end('Hello World!');
};
var www = http.createServer(handleRequest);
www.listen(8080);
```

`server.js` 在 `vi` 编辑器中显示，如图 3-61 所示。

![A436976_1_En_3_Fig61_HTML.jpg](img/A436976_1_En_3_Fig61_HTML.jpg)

图 3-61. `server.js` Node 脚本

接下来，同样在 `hellonode` 文件夹中，创建一个 Docker 文件，用于描述要构建的 Docker 镜像，包括应用程序监听的端口。

```
FROM node:4.4
EXPOSE 8080
COPY server.js .
CMD node server.js
```

Docker 文件如图 3-62 所示。

![A436976_1_En_3_Fig62_HTML.jpg](img/A436976_1_En_3_Fig62_HTML.jpg)

图 3-62. Dockerfile

然后，使用 `docker build` 命令构建 Docker 镜像。

```
docker build -t gcr.io/kube-gke/hello-node:v1.
```

拉取 Docker 镜像 `node:4.4`，并基于它构建镜像 `gcr.io/kube-gke/hello-node:v1`，如图 3-63 所示。

![A436976_1_En_3_Fig63_HTML.jpg](img/A436976_1_En_3_Fig63_HTML.jpg)

图 3-63. 运行 `docker build` 命令

Docker 镜像构建完成，如图 3-64 所示。

![A436976_1_En_3_Fig64_HTML.jpg](img/A436976_1_En_3_Fig64_HTML.jpg)

图 3-64. 构建的 Docker 镜像

使用 `docker run` 命令运行 Docker 镜像：

```
docker run -d -p 8080:8080 gcr.io/kube-gke/hello-node:v1
```

使用 `curl` 命令调用应用程序：

```
curl http://localhost:8080
```

输出 `Hello World!` 消息，如图 3-65 所示。

![A436976_1_En_3_Fig65_HTML.jpg](img/A436976_1_En_3_Fig65_HTML.jpg)

图 3-65. 运行并调用 `hello-node` 应用程序

可以使用以下命令将 Docker 镜像推送到 Google Container Registry：

```
gcloud docker push gcr.io/kube-gke/hello-node:v1
```

命令输出如图 3-66 所示。

![A436976_1_En_3_Fig66_HTML.jpg](img/A436976_1_En_3_Fig66_HTML.jpg)

图 3-66. 将 Docker 镜像上传到 Google Container Registry

Docker 镜像被推送到仓库，如图 3-67 所示。

![A436976_1_En_3_Fig67_HTML.jpg](img/A436976_1_En_3_Fig67_HTML.jpg)

图 3-67. Docker 镜像已上传到仓库

可以使用仓库中的镜像创建 Kubernetes 部署（Deployment）和服务（Service）。运行 `kubectl run` 命令创建部署：

```
kubectl run hello-node --image=gcr.io/kube-gke/hello-node:v1 --port=8080
```

部署 `hello-node` 创建完成，如图 3-68 所示。

![A436976_1_En_3_Fig68_HTML.jpg](img/A436976_1_En_3_Fig68_HTML.jpg)

图 3-68. 创建部署

列出部署和 Pod，如图 3-69 所示，您将看到列出了一个 `hello-node` 部署和一个以 `hello-node` 为前缀的 Pod。

![A436976_1_En_3_Fig69_HTML.jpg](img/A436976_1_En_3_Fig69_HTML.jpg)

图 3-69. 列出部署和 Pod

为部署创建一个类型为 `LoadBalancer` 的服务：

```
kubectl expose deployment hello-node --type="LoadBalancer"
```

随后描述该服务。如图 3-70 所示，服务已创建，服务描述中包含端点信息。

![A436976_1_En_3_Fig70_HTML.jpg](img/A436976_1_En_3_Fig70_HTML.jpg)

图 3-70. 创建并描述服务

列出服务 `hello-node`，将列出其集群 IP、外部 IP 和端口，如图 3-71 所示。

![A436976_1_En_3_Fig71_HTML.jpg](img/A436976_1_En_3_Fig71_HTML.jpg)

图 3-71. 获取服务的外部 IP 和端口

使用 `external-ip:port` 命令，在浏览器中调用该服务，如图 3-72 所示。

![A436976_1_En_3_Fig72_HTML.jpg](img/A436976_1_En_3_Fig72_HTML.jpg)

图 3-72. 在浏览器中调用服务

现在可以删除服务和部署：

```
kubectl delete service,deployment hello-node
```

服务 `hello-node` 和部署 `hello-node` 已被删除，如图 3-73 所示。

![A436976_1_En_3_Fig73_HTML.jpg](img/A436976_1_En_3_Fig73_HTML.jpg)

图 3-73. 删除部署和服务

容器集群 `kube-cluster-1` 也可以被删除：

```
gcloud container clusters delete kube-cluster-1 --zone us-east1-d
```

当提示时，输入 Y 以删除集群，如图 3-74 所示。

![A436976_1_En_3_Fig74_HTML.jpg](img/A436976_1_En_3_Fig74_HTML.jpg)

图 3-74. 删除集群

### 本章小结

在本章中，我们讨论了如何在 Google Cloud Platform 上创建 Kubernetes 集群。步骤如下：首先，在 Google Cloud Platform 控制台中创建一个项目。接着，启用 Compute Engine API 和相应的权限。创建并连接到一个虚拟机实例，并预留一个静态 IP 地址。创建一个 Kubernetes 集群，并通过创建一个应用程序来测试该集群。我们还讨论了如何在 Google Container Engine 上使用 Kubernetes。在下一章中，我们将讨论为 Kubernetes 集群使用多个可用区。

