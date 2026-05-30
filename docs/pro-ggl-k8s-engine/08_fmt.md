# 八、使用 Sysdig 监控 GKE

本章为读者提供了使用 Sysdig 监控容器应用的实际操作步骤，包括以下主题:

*   Sysdig 监控解决方案简介
*   容器应用监控

## Sysdig 监控解决方案简介

`Sysdig Monitor` 是一个强大的容器监控解决方案，它提供了全面的可观察性，还通过性能和容量监控提供了额外的安全性和合规性能力(使用 `Sysdig Secure`)。它具有提供容器可见性和与众多平台集成的现成能力，包括 `Kubernetes`、`Docker container`、谷歌 `GKE`、`AWS EKS` 和 `Azure AKS`。

它以软件即服务(SaaS)和内部部署软件的形式提供。

以下是 `Sysdig` 监视器的主要特性:

![img/495003_1_En_8_Fig1_HTML.jpg](img/495003_1_En_8_Fig1_HTML.jpg)

图 8-1 Sysdig 功能架构

*   **简化发现和指标收集** : `Sysdig` 提供动态发现应用、容器、主机、网络和自定义指标的能力，例如 `Prometheus`、`JMX` 和 `statsD`，以便深入了解复杂的环境。
*   **可视化服务可靠性** : `Sysdig` 提供服务性能、容量和安全风险概况的综合概述，以帮助开发人员和开发运维团队快速发现应用问题并采取行动。
*   **监控基础设施和应用**:利用它与 `Kubernetes`、`OpenShift`、`Docker`、`Mesos`、`DC/OS`、`AWS`、`Google`、`IBM`、`Azure` 等全面集成的能力，`Sysdig` 提供基础设施之外的可见性，让您了解应用和服务的运行情况。
*   **控制面板** : `Sysdig` 提供现成的可定制控制面板，使您能够一目了然地了解您的基础架构、应用、合规性和指标，并让您以自己想要的方式可视化您的环境。
*   **主动警报以实现更快的响应** : `Sysdig` 提供可配置的警报，以实现对任何情况的主动通知，包括事件、停机和异常，以帮助您在问题影响运营之前对其进行处理，如图 8-1 所示。

## 容器应用监控

`Sysdig` 通过订阅许多系统内核已经在处理和发布的跟踪点，从内核级获取监控指标。这种看到容器内部的能力被称为容器视觉。它使数据捕获成为一项非常轻量级的工作(通常占用 1–3%的 CPU 资源和 500M 的系统内存)。`Sysdig` 基于开源的同名 Linux 故障排除和取证项目(`sysdig`)。开源项目允许您查看单个主机上的每个系统调用，下至进程、参数、有效负载和连接。这些数据被动态地映射到容器、微服务、云和编排器，既强大又易于使用。

为了进一步丰富用于保护您的环境的数据，`Sysdig` 还将 `Falco` & `Anchore` 集成到平台中，该平台允许您针对容器映像和容器实施和执行漏洞管理和安全策略，如图 8-2 所示。

![img/495003_1_En_8_Fig2_HTML.jpg](img/495003_1_En_8_Fig2_HTML.jpg)

图 8-2 Sysdig 容器监控架构

在 `Sysdig` 中，事件首先由一个名为 `sysdig-probe` 的小驱动程序在内核中捕获，它利用了一个名为 `tracepoints` 的内核工具。

跟踪点使得安装一个“处理程序”成为可能，这个处理程序是从内核中的特定函数调用的。目前，`Sysdig` 为进入和退出时的系统调用以及进程调度事件注册跟踪点。`sysdig-probe` 的处理程序仅限于将事件细节复制到一个共享的只读环形缓冲区，并进行编码以供以后使用。可以想象，保持处理程序简单的原因是性能，因为最初的内核执行是“冻结”的，直到处理程序返回。冻结在纳秒量级。

事件缓冲区被内存映射到用户空间，因此无需任何拷贝就可以访问它，从而最大限度地减少 CPU 使用和缓存未命中。`libscap` 和 `libsinsp` 这两个库为读取、解码和解析事件提供了支持。具体来说，`libscap` 提供了跟踪文件管理功能，而 `libsinsp` 包含了复杂的状态跟踪功能(例如，您可以使用文件名而不是 FD 号)以及过滤、事件解码、运行插件的 Lua JIT 编译器等等。

`Sysdig` 现在还支持 `eBPF`(扩展的 Berkeley 包过滤器),作为前面描述的基于内核模块的体系结构的替代方案。`eBPF` 是一个 Linux 本地的内核 VM，它支持对应用性能、事件可观察性和分析进行安全、低开销的跟踪。

将 `ContainerVision` 绑定到 `eBPF` 有几个动机。一种是简单地利用已经是基本操作系统一部分的成熟技术。这使得对可观察性的管理变得更加容易和顺畅。`eBPF` 有意义的另一个原因是容器优化操作系统的出现。这些解决方案，如来自 `GCP` 的 `COS` 和由 `Red Hat` 领导的 `Project Atomic Host`，具有不可变的基础设施方法，完全不允许内核模块。通过利用 `eBPF`，这些较新操作系统方法的用户实现了 `Sysdig` 已经用内核模块交付了一段时间的容器可观察性的相同水平，如图 8-3 所示。

![img/495003_1_En_8_Fig3_HTML.jpg](img/495003_1_En_8_Fig3_HTML.jpg)

图 8-3 Sysdig 容器监控架构

现在让我们申请一个 `Sysdig Monitor` 的评估版，看看它是如何监控容器应用的。

![img/495003_1_En_8_Fig4_HTML.jpg](img/495003_1_En_8_Fig4_HTML.jpg)

图 8-4 Sysdig 评估请求

*   **步骤 1:** 导航到 [`https://sysdig.com`](https://sysdig.com) ，请求 `Sysdig` 的评估版本。选择产品，点击今日报名按钮，如图 8-4 所示。

![img/495003_1_En_8_Fig6_HTML.jpg](img/495003_1_En_8_Fig6_HTML.jpg)

图 8-6 Sysdig 评估帐户激活

![img/495003_1_En_8_Fig5_HTML.jpg](img/495003_1_En_8_Fig5_HTML.jpg)

图 8-5 Sysdig 评估申请表

*   **第二步:**填写所需信息，点击提交按钮，如图 8-5 和 8-6 所示。

![img/495003_1_En_8_Fig7_HTML.jpg](img/495003_1_En_8_Fig7_HTML.jpg)

图 8-7 Sysdig 评估帐户密码设置

*   **第 3 步:**您将通过提供的电子邮件地址收到一个激活链接。收到邮件大约需要 30 分钟到一个小时。单击电子邮件中的激活链接，完成评估访问请求。系统将提示您为 `Sysdig` 设置新密码。点击激活登录按钮继续，如图 8-7 所示。

![img/495003_1_En_8_Fig8_HTML.jpg](img/495003_1_En_8_Fig8_HTML.jpg)

图 8-8 Sysdig 评估帐户欢迎页面

*   **步骤 4:** 您将被提示进入 `Sysdig` 欢迎屏幕。点击下一步继续，如图 8-8 所示。

![img/495003_1_En_8_Fig10_HTML.jpg](img/495003_1_En_8_Fig10_HTML.jpg)

图 8-10 Sysdig 评估帐户 Kubernetes 集成键

![img/495003_1_En_8_Fig9_HTML.jpg](img/495003_1_En_8_Fig9_HTML.jpg)

图 8-9 Kubernetes 的 Sysdig 评估帐户设置

*   **第五步:**在下一个屏幕上选择 `Kubernetes`(图 8-9 )。选择后，您会看到一个按键(图 8-10 )。复制钥匙。我们将在本章后面使用它。

使用 `GKE`，我们现在将在 `GCP` 上设置一个集群，并将 `Sysdig Monitor` 与它集成，用于容器应用监控。对于本实验，我们将假设读者具备 `GCP` 的工作知识和一个 `GCP` 帐户。

### 开放端口 6443 供代理进出

由于 `GKE` 使用状态防火墙，我们必须主动为 `Sysdig` 代理打开端口 `6443`，用于入站和出站流量。

![img/495003_1_En_8_Fig11_HTML.jpg](img/495003_1_En_8_Fig11_HTML.jpg)

图 8-11 GCP 控制台防火墙规则

*   **步骤 1:** 打开 `VPC` 网络中的防火墙规则部分，为入站和出站流量创建新的规则，如图 8-11 所示。

![img/495003_1_En_8_Fig12_HTML.jpg](img/495003_1_En_8_Fig12_HTML.jpg)

图 8-12 GCP 防火墙规则创建

*   **第二步:**点击【创建防火墙规则】，创建入站规则，如图 8-12 所示。

![img/495003_1_En_8_Fig15_HTML.jpg](img/495003_1_En_8_Fig15_HTML.jpg)

图 8-15 入站防火墙规则创建—续

![img/495003_1_En_8_Fig14_HTML.jpg](img/495003_1_En_8_Fig14_HTML.jpg)

### 入站防火墙规则创建

![img/495003_1_En_8_Fig13_HTML.jpg](img/495003_1_En_8_Fig13_HTML.jpg)

图 8-13

#### 第 3 步：填写入站规则的创建防火墙规则表单

按照如下方式填写表单：

*   **名称**：给一个合适的名称。
*   **日志**：选择关闭选项。
*   **网络**：默认。
*   **优先级**：`1000`。
*   **交通方向**：入口。入口用于入站流量。
*   **匹配动作**：允许。
*   **目标标签**：提供您在集群上使用的相同目标标签。在我们这里是`gke-clustertutorial-cff607d3-node`。
*   **源 IP 范围**：`10.16.0.0/14`（与您的集群相同）。
*   **协议和端口**：检查 `tcp`，选择端口 `6443`。

现在点击创建按钮。参见图 8-13、8-14 和 8-15。

![img/495003_1_En_8_Fig16_HTML.jpg](img/495003_1_En_8_Fig16_HTML.jpg)

图 8-16

#### 第四步：验证创建的入站防火墙规则

用您给定的名称搜索规则，如 `sysdig-agent-inbound`，如图 8-16 所示。

### 出站防火墙规则创建

![img/495003_1_En_8_Fig17_HTML.jpg](img/495003_1_En_8_Fig17_HTML.jpg)

图 8-17

#### 第 5 步：填写出站规则的创建防火墙规则表单

按照如下方式填写表单：

*   **名称**：给一个合适的名称。
*   **日志**：选择关闭选项。
*   **网络**：默认。
*   **优先级**：`1000`。
*   **交通方向**：出口。用于出站流量的出口。
*   **匹配动作**：允许。
*   **目标标签**：提供您在集群上使用的相同标签。在我们这里是`gke-clustertutorial-cff607d3-node`。
*   **目的 IP 范围**：`10.16.0.0/14`。
*   **协议和端口**：检查 `tcp`，选择端口 `6443`。

现在点击创建按钮。参见图 8-17、8-18 和 8-19。

#### 第六步：验证创建的出站防火墙规则

用您给的名称搜索规则，如 `sysdig-agent-outbound`，如图 8-20 所示。

### 在 GKE 上安装 Sysdig 代理

#### 第一步：连接 GKE

连接 GKE，打开云壳。

#### 第二步：克隆 GCP 仓库

在 Prometheus 下执行以下命令，克隆 GCP 仓库，其中包含`sysdig-agent-clusterrole.yaml`、`sysdig-agent-configmap.yaml`、`sysdig-agent-daemonset-v2.yaml`文件：

```
$ git clone https://github.com/dryice-devops/GCP.git
```

**输出**：图 8-21 和 8-22 显示前一条命令的输出。

![img/495003_1_En_8_Fig21_HTML.jpg](img/495003_1_En_8_Fig21_HTML.jpg)

图 8-21

![img/495003_1_En_8_Fig22_HTML.jpg](img/495003_1_En_8_Fig22_HTML.jpg)

图 8-22

#### 第三步：配置集群名称

在 Sysdig 目录下，你会找到`sysdig-agent-clusterrole.yaml`、`sysdig-agent-configmap.yaml`、`sysdig-agent-daemonset-v2.yaml`文件。你可以从下面的 GitHub 链接中获得样例文件：[`https://github.com/draios/sysdig-cloud-scripts/tree/master/agent_deploy/kubernetes`](https://github.com/draios/sysdig-cloud-scripts/tree/master/agent_deploy/kubernetes)

在`sysdig-agent-configmap.yaml`文件中，你会发现下面这段：`k8s_cluster_name`。传递 GCP EKS 星团（在我们的例子中是 Prometheus）的值，如图 8-23 所示。

![img/495003_1_En_8_Fig23_HTML.jpg](img/495003_1_En_8_Fig23_HTML.jpg)

图 8-23

接下来，打开`sysdig-agent-daemonset-v2.yaml`文件。您不必修改该文件中的任何内容。

#### 步骤 4：创建 Sysdig 代理名称空间

通过从 GCP 目录执行以下命令，为 Sysdig 代理创建一个名称空间。

**命令**：

```
$ kubectl create ns sysdig-agent
```

**输出**：图 8-24 显示了前一条命令的输出。

![img/495003_1_En_8_Fig24_HTML.jpg](img/495003_1_En_8_Fig24_HTML.jpg)

图 8-24

#### 步骤 5：创建 Sysdig 代理秘密

通过执行以下命令为 Sysdig 代理创建秘密。这将使用我们为 Sysdig 创建评估帐户时获得的密钥（突出显示）（在欢迎屏幕中选择 Kubernetes 时）。

**命令**：

```
$ kubectl create secret generic sysdig-agent --from-literal=access-key=9b63d2de-4e52-49a9-b287-ef3c3dd39934 -n sysdig-agent
```

**输出**：图 8-25 显示了前一条命令的输出。

![img/495003_1_En_8_Fig25_HTML.jpg](img/495003_1_En_8_Fig25_HTML.jpg)

图 8-25

#### 步骤 6：部署 Sysdig 代理集群角色

执行以下命令，部署 Sysdig 代理集群角色。`clusterrole`文件与我们在前面步骤中创建的文件相同。

**命令**：

```
$ kubectl apply -f sysdig-agent-clusterrole.yaml -n sysdig-agent
```

**输出**：图 8-26 显示前一条命令的输出。

![img/495003_1_En_8_Fig26_HTML.jpg](img/495003_1_En_8_Fig26_HTML.jpg)

图 8-26

#### 步骤 7：创建 Sysdig 代理服务帐户

执行下面的命令，在 Sysdig 代理名称空间中创建一个服务帐户。

**命令**：

```
$ kubectl create serviceaccount sysdig-agent -n sysdig-agent
```

**输出**：图 8-27 显示了前一条命令的输出。

![img/495003_1_En_8_Fig27_HTML.jpg](img/495003_1_En_8_Fig27_HTML.jpg)

图 8-27

#### 步骤 8：创建集群角色绑定

执行以下命令，在 Sysdig 名称空间中创建集群角色绑定。

![img/495003_1_En_8_Fig28_HTML.jpg](img/495003_1_En_8_Fig28_HTML.jpg)

图 8-28

### 浏览 GKE 监控报告

要浏览 GKE 监控报表，请执行以下步骤:

*   **步骤 1:** 要在 Sysdig 中查看已部署的 pod，请单击 `Explore`。现在，从下拉选项中选择 `主机&容器`。在另一个节点，选择 `Kubernetes` 类别(默认仪表板的子类别)下的 `Kubernetes Health Overview`，如图 8-36 所示。

![img/495003_1_En_8_Fig37_HTML.jpg](img/495003_1_En_8_Fig37_HTML.jpg)

图 8-36

`sysdig kuble health dashboard`(永久健康仪表板)

*   **步骤 2:** 您将发现关于整个 Kubernetes 环境的丰富指标，包括顶级名称空间(按容器)、CPU/内存/文件系统使用、网络输入/输出，如图 8-37 和 8-38 所示。

![img/495003_1_En_8_Fig39_HTML.jpg](img/495003_1_En_8_Fig39_HTML.jpg)

图 8-38

Sysdig Kubernetes 健康仪表板—续

![img/495003_1_En_8_Fig38_HTML.jpg](img/495003_1_En_8_Fig38_HTML.jpg)

图 8-37

`sysdig kuble health dashboard`(永久健康仪表板)

*   **步骤 3:** 从页面最右侧的下拉菜单中选择 `容器限制`，查看 CPU/内存份额和配额，如图 8-39 和 8-40 所示。

![img/495003_1_En_8_Fig41_HTML.jpg](img/495003_1_En_8_Fig41_HTML.jpg)

图 8-40

Sysdig 容器限值监控—续

![img/495003_1_En_8_Fig40_HTML.jpg](img/495003_1_En_8_Fig40_HTML.jpg)

图 8-39

Sysdig 容器限值监控

*   **步骤 4:** 从页面右侧的下拉菜单中选择 `文件系统`，查看文件系统中的可用字节数/已用字节数/索引节点数等。如图 8-41 和 8-42 所示。

![img/495003_1_En_8_Fig43_HTML.jpg](img/495003_1_En_8_Fig43_HTML.jpg)

图 8-42

Sysdig 容器文件系统监控—续

![img/495003_1_En_8_Fig42_HTML.jpg](img/495003_1_En_8_Fig42_HTML.jpg)

图 8-41

Sysdig 容器文件系统监控

*   **步骤 5:** 在下拉菜单右侧选择 `网络` 下的 `概览` 选项，查看入站网络字节、出站网络字节、总网络字节等指标，如图 8-43 、 8-44 和 8-45 所示。

![img/495003_1_En_8_Fig46_HTML.jpg](img/495003_1_En_8_Fig46_HTML.jpg)

图 8-45

Sysdig 容器网络监控—续

![img/495003_1_En_8_Fig45_HTML.jpg](img/495003_1_En_8_Fig45_HTML.jpg)

图 8-44

Sysdig 容器网络监控—续

![img/495003_1_En_8_Fig44_HTML.jpg](img/495003_1_En_8_Fig44_HTML.jpg)

图 8-43

Sysdig 容器网络监控

现在让我们来看看容器应用指标。

*   **步骤 1:** 要查看我们的 `Sock Shop` 应用(在前面的章节中部署)的基于容器的信息，从下拉菜单中选择 `contained Apps`，然后从 `weaveworksdemos` 开始选择容器名称。您将能够看到 top Pods 的 CPU 利用率、内存利用率和文件系统，如图 8-46 和 8-47 所示。

![img/495003_1_En_8_Fig48_HTML.jpg](img/495003_1_En_8_Fig48_HTML.jpg)

图 8-47

Sysdig 容器化应用视图—续

![img/495003_1_En_8_Fig47_HTML.jpg](img/495003_1_En_8_Fig47_HTML.jpg)

图 8-46

Sysdig 容器化应用视图

*   **步骤 2:** 要查看部署，从下拉菜单中选择 `部署`，选择 `sock-shop`，如图 8-48 、 8-49 和 8-50 。

![img/495003_1_En_8_Fig51_HTML.jpg](img/495003_1_En_8_Fig51_HTML.jpg)

图 8-50

Sysdig 部署视图—续

![img/495003_1_En_8_Fig50_HTML.jpg](img/495003_1_En_8_Fig50_HTML.jpg)

图 8-49

Sysdig 部署视图—续

![img/495003_1_En_8_Fig49_HTML.jpg](img/495003_1_En_8_Fig49_HTML.jpg)

图 8-48

Sysdig 部署视图

*   在 `Kubernetes` 类别下选择 `Kubernetes CPU 分配优化`。

现在，让我们研究一下 Sysdig 提供的特定于应用层的其他指标。

![img/495003_1_En_8_Fig55_HTML.jpg](img/495003_1_En_8_Fig55_HTML.jpg)

图 8-54

Sysdig HTTP 监视器度量—续

![img/495003_1_En_8_Fig54_HTML.jpg](img/495003_1_En_8_Fig54_HTML.jpg)

图 8-53

Sysdig HTTP 监视器度量

![img/495003_1_En_8_Fig53_HTML.jpg](img/495003_1_En_8_Fig53_HTML.jpg)

图 8-52

Sysdig HTTP 监视器默认仪表板

![img/495003_1_En_8_Fig52_HTML.jpg](img/495003_1_En_8_Fig52_HTML.jpg)

图 8-51

Sysdig HTTP 监视器

*   **步骤 1:** 单击左侧面板中的 `Explore`，并从下拉菜单中选择 `Hosts & Containers` 选项。从右侧第二个下拉菜单中选择 `HTTP`。您将看到一些指标，如 HTTP 请求数、平均/最大请求时间、最慢的 URL 等。如图 8-51 、 8-52 、 8-53 、 8-54 所示。

![img/495003_1_En_8_Fig57_HTML.jpg](img/495003_1_En_8_Fig57_HTML.jpg)

图 8-56

Sysdig JVM 监视器度量

![img/495003_1_En_8_Fig56_HTML.jpg](img/495003_1_En_8_Fig56_HTML.jpg)

图 8-55

Sysdig JVM 监视器

*   **步骤 2:** 选择 `JVM`，而不是 `HTTP`，来查看与 JVM 相关的指标。这将显示诸如进程随时间分配的堆内存使用和垃圾收集器收集时间等指标，如图 8-55 和 8-56 所示。

![img/495003_1_En_8_Fig59_HTML.jpg](img/495003_1_En_8_Fig59_HTML.jpg)

图 8-58

Sysdig MongoDB 监视器指标

![img/495003_1_En_8_Fig58_HTML.jpg](img/495003_1_En_8_Fig58_HTML.jpg)

图 8-57

Sysdig MongoDB 监视器

*   **第三步:** 在页面右侧的下拉菜单中选择 `MongoDB (Server)` 而不是 `JVM`，查看 MongoDB 相关的指标，如创建的连接总数、MongoDB 进程使用的虚拟内存量等。如图 8-57 和 8-58 所示。

Sysdig 拓扑视图提供了一个界面，用于实时可视化应用系统中不同组件之间的交互方式。默认情况下，该界面显示选定主机的顶级进程及其与远程主机或主机组上的进程的交互。交互被描述为节点和链接。链接连接节点。节点和链接从左侧放射状扩展。以下是 Sysdig 控制台上可见的实体:

*   **节点**: 节点是参与网络通信的实体。节点可以是进程、容器、主机或由 Sysdig 代理标识的任何标签，例如 `kubernetes.pod.name`。

*   **链路**: 节点之间的网络连接称为链路。

    *   主机及其子进程 (`host.hostName > proc.name`) 充当拓扑视图的默认分组。扩展拓扑视图受到进程和连接数量的限制。Sysdig Monitor 通过识别来自系统调用数据的网络端点 (IP 地址) 来创建拓扑视图。

    *   `Explore` 选项卡中的拓扑视图提供了预定义的仪表板，用于表示 CPU 使用情况、网络流量和响应时间指标。

现在让我们来探索 Sysdig 的拓扑视图。

![img/495003_1_En_8_Fig61_HTML.jpg](img/495003_1_En_8_Fig61_HTML.jpg)

图 8-60

Sysdig 拓扑视图 CPU 使用度量

![img/495003_1_En_8_Fig60_HTML.jpg](img/495003_1_En_8_Fig60_HTML.jpg)

图 8-59

Sysdig 拓扑视图 CPU 使用选项

*   **步骤 1:** 单击左侧面板中的 `Explore`，并从下拉菜单中选择 `Hosts & Containers` 选项。选择 `拓扑`，然后选择 `CPU 使用率`。点击每个图标，通过拓扑映射按应用节点和容器深入查看 CPU 使用情况，如图 8-59 和 8-60 所示。

![img/495003_1_En_8_Fig65_HTML.jpg](img/495003_1_En_8_Fig65_HTML.jpg)

图 8-64

Sysdig 拓扑查看 pod 之间的网络流量

![img/495003_1_En_8_Fig64_HTML.jpg](img/495003_1_En_8_Fig64_HTML.jpg)

图 8-63

其他 Sysdig 拓扑查看网络流量指标

![img/495003_1_En_8_Fig63_HTML.jpg](img/495003_1_En_8_Fig63_HTML.jpg)

图 8-62

Sysdig 拓扑查看网络流量指标

![img/495003_1_En_8_Fig62_HTML.jpg](img/495003_1_En_8_Fig62_HTML.jpg)

图 8-61

Sysdig 拓扑视图网络流量选项

*   **步骤 2:** 从第二个下拉菜单中选择 `网络流量` 选项，而不是 `CPU 使用率`。您可以深入查看具体的流程。例如，我们选择了基于 Python 的盒子来显示与我们的 Sock Shop 应用相关的 Python 和 Mongo DB Pods 之间的网络流量，如图 8-61 、 8-62 、 8-63 和 8-64 所示。

传统的监控工具通常基于静态配置文件，设计用于监控机器，而不是微服务或容器。在容器世界中，事情的工作方式非常不同，因为容器可以根据应用的伸缩策略和传入流量进行伸缩。此外，容器以令人难以置信的速度被创建和销毁，从监控的角度来看，不可能跟踪这样的动态实体。

大多数现代平台系统都提供了各种各样的指标，每个指标都可以让我们了解平台的行为方式。人脑很难分析如此多的数据，并深入了解应用的运行情况。想象一下，容器平台上的一个应用被频繁使用，并产生大量关于可用性、性能、错误等各方面的指标。只要应用可用，我们就可以感觉到一切都在工作，但是我们可能会忽略某些事件，这些事件在一段时间后可能会导致系统中断或性能瓶颈。

谷歌使用黄金信号 (谷歌发明的谷歌 SRE 手册中使用的术语) 解决了这个问题。从与应用服务交互的系统来看，黄金信号本质上是四个指标，可以让您很好地了解应用的实际健康状况和性能。黄金信号有助于检测微服务应用的问题。这些信号是一组精简的指标，从用户或消费者的角度提供了一个广泛的服务视图，因此您可以检测可能直接影响应用行为的潜在问题。四个黄金信号是

*   **延迟**: 延迟是您的系统为服务请求提供服务所花费的时间。这是检测性能下降问题的重要标志。

*   **错误**: 您的服务返回的错误率是更深层次问题的一个很好的指示器。不仅要检测显式错误，还要检测隐式错误，这一点非常重要。

*   **流量/连接**: 这是一个单位时间内你的服务使用量的指标。它可以是许多不同的值，取决于系统的性质，例如对 API 的请求数量或流媒体应用消耗的带宽。

*   **饱和度**: 通常饱和度用最大容量的百分比来表示，但是每个系统会有不同的方式来衡量饱和度。百分比可能意味着直接从应用获得的或基于估计的用户或请求的数量。

现在让我们看看如何使用 Sysdig 查看黄金信号指标。

![img/495003_1_En_8_Fig68_HTML.jpg](img/495003_1_En_8_Fig68_HTML.jpg)

图 8-67

Sysdig 黄金信号指标—续

![img/495003_1_En_8_Fig67_HTML.jpg](img/495003_1_En_8_Fig67_HTML.jpg)

图 8-66

Sysdig 黄金信号指标

![img/495003_1_En_8_Fig66_HTML.jpg](img/495003_1_En_8_Fig66_HTML.jpg)

图 8-65

Sysdig 黄金信号选项

*   **步骤 1:** 单击左侧面板的 `Explore`，并从下拉菜单中选择 `Services` 选项。

*   **第二步:** 从右侧第二个下拉菜单中选择 `Kubernetes Service Golden Signals`，如图 8-65 、 8-66 和 8-67 。

## 摘要

在本章中，我们提供了使用 Sysdig 进行容器应用监控的实际操作步骤。下一章将介绍使用 Prometheus 进行容器应用监控的实际操作步骤。