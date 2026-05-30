# 搭建 K8s 集群

本书旨在提供 Kubernetes 的动手实践经验，因此你需要一个 Kubernetes 集群来进行操作。获取 Kubernetes 集群有多种方式。

![](img/511560_1_En_1_Fig6_HTML.jpg)

一个包含不同元素的 Kubernetes 窗口。窗口左侧有一个搜索框，下方列出了大量选项。右侧是名为“Hello Minikube”的教程的多个步骤。窗口底部是一个黑色屏幕，其上的“终端 2”选项卡中显示了一系列代码。

图 1-6

`minikube`

*   `minikube` 提供了获取 Kubernetes 集群沙箱版最酷的方法之一。请前往 [`https://kubernetes.io/docs/tutorials/hello-minikube/`](https://kubernetes.io/docs/tutorials/hello-minikube/) 并点击“启动终端”以启动一个 Kubernetes 集群。终端会在浏览器中弹出，你将看到类似图 1-6 的界面。

*   `kubeadm` 是一个基于命令行的工具，用于在机器上搭建集群。请根据你电脑的操作系统及发行版选择合适的软件包。搭建 `kubeadm` 的步骤在 [`https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/`](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)。

*   **托管的 Kubernetes 集群**：GCP、AWS 和 Azure 等云服务商提供托管的 Kubernetes 解决方案，例如 GKE、EKS 和 AKS。在这类集群中，云服务商负责管理控制平面。

*   **Kubernetes Dashboard**：如果你更喜欢图形界面而非终端，那么命令行接口可能不是你理想的交互方式。在这种情况下，可以考虑使用名为 Dashboard 的 Kubernetes 用户界面。集群默认不会安装它。有关使用仪表板控制集群的更多信息，请前往 [`https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/#deploying-the-dashboard-ui`](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/%2523deploying-the-dashboard-ui)。

Kubernetes Dashboard 如图 1-7 所示。

![](img/511560_1_En_1_Fig7_HTML.jpg)

一个包含不同元素的 Kubernetes 窗口，标题为“概览”。左侧列出了不同的标题，如工作负载、服务、配置与存储、保密字典，以及许多子标题。右侧，服务标题下有一个名为“Kubernetes”的名称字段。配置与存储标题下也有一个名称字段。

图 1-7

Kubernetes Dashboard

### 常用的 CLI 命令

让我们浏览一些用于与 Kubernetes 集群交互的常用命令。逐一列出所有命令意义不大，但随着你的深入学习，你将会发现新的、有趣的命令。

*   `kubectl` 是 Kubernetes CLI 的名称。名称的第一部分 *kube* 是 Kubernetes 的简称，第二部分是 *control*（控制）的缩写。这个 CLI 让你能够控制你的 Kubernetes 集群。

*   `K8s` 是 Kubernetes 的广泛使用的简写。数字 8 替代了字母 K 和字母 s 之间的八个字母。很有趣，对吧？

*   `kubectl get pods` 是用于显示默认命名空间中所有运行中 Pod 的命令。

*   `kubectl get nodes` 是用于显示 K8s 集群中所有节点的命令。

*   `kubectl describe pod <POD_NAME>` 是用于获取指定 Pod 所有详细信息的命令。

*   `kubectl get pods —watch` 是一个用于获取所有 Pod 并持续显示其状态（直至你按下 `Ctrl+C` 退出此模式）的命令。为 get 命令添加 watch 功能非常强大。

**从架构角度来看，Kubernetes 应置于何处？**

一项技术应如何融入整体架构？答案并非一成不变。这取决于你如何使用 Kubernetes。有些公司可能在裸机上运行 K8s，管理物理机器上的工作负载；而一些电子商务公司可能将其前端技术栈运行在由多台虚拟机支持的 K8s 集群上。

由于 Kubernetes 是一个容器编排引擎，其可能性是无限的。设计软件解决方案的架构师是决策者，需要根据具体用例和适用性来决定如何使用它。

某些情况下容器可能不太适用，例如当进程需要与内核交互或管理操作系统本身时。以下是一些有助于你更好理解这一过程的案例。

#### 案例 1

你开发的软件需要管理主机系统上有多少个网络接口，并禁用那些流量过大的接口。在这种情况下，将此服务作为容器运行可能不是一个好选择。

#### 案例 2

一家公司希望尽快将其软件解决方案迁移到云端。直接将他们的软件栈迁移到云端可能不现实，因为这会耗费该公司没有的大量时间。因此，在这种情况下，为了快速启动，公司首先将所有内容部署在 IaaS 云服务上。之后，他们可以重新设计软件架构，将所有部分拆分为微服务架构，最终使其落地到 K8s 引擎上。

#### 案例 3

你开发了一个在线库存管理软件，该软件只有两个服务，运行完美且满足了组织的期望。为此软件建立一个由三个或更多节点组成的完整 K8s 集群是过度设计。此外，你的组织在采购和维护一个 K8s 集群时产生的资本支出和运营支出会高得多，使得软件设计变得低效。

需要遵循的基本经验法则是：凡是能被容器化的，都应考虑以容器化方式实现。如果无法容器化，则必须坚持使用系统进程。并非在所有情况下都能套用同一规则，因为每种情况在技术上都有所不同。因此，是否使用 K8s 的决策取决于其可行性、最终效果以及你能获得的收益。

## 总结

你已经学习了云计算的历史、它的起源以及云计算的典型服务或模型。由于本书是关于在 Kubernetes 上开发和部署应用程序的，因此它更侧重于云计算中提供的容器解决方案。即使你是 Kubernetes 和容器概念的新手，也完全没有问题。归根结底，这一切都与计算、网络、监控和系统管理有关。

请确保你在完成本章后有一个正在运行的 Kubernetes 集群，因为后续章节都依赖于它。本书旨在让你了解事物如何运作，并帮助你亲自实践。学完本书后，你应该能够自信地在任何云服务商提供的 K8s 上进行容器化并运行服务。让我们总结一下你在本章学到的关键内容。

*   什么是云计算

*   云计算如何运作

*   云计算提供什么

*   什么是 Kubernetes

*   如何搭建 Kubernetes

*   Kubernetes 适用于何处