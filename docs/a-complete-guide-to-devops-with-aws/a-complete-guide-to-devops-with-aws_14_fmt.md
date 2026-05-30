# 10. Kubernetes

在上一章中，我们讨论了什么是容器以及为什么使用它们。在本章中，我将介绍 DevOps 世界中最强大的工具之一。Kubernetes 是一个容器编排自动化工具，用于部署微服务应用程序。我们将回顾 Kubernetes 的概念和工具的架构。然后，我们将研究不同的配置、如何部署 Kubernetes，以及如何创建 CI/CD。我们还将探讨 Kubernetes 架构、Kubernetes 对象以及如何使用不同方法创建它们。

## 什么是 Kubernetes？

图 10-1 展示了 `Kubernetes` 的官方网站。

![](img/527969_1_En_10_Fig1_HTML.png)

`Kubernetes` 网站的截图。中央区域显示文本“生产级容器编排”，下方有一个“了解 `Kubernetes`”按钮。

**图 10-1** – `Kubernetes` 官网

`Kubernetes` 可以用寥寥数语来定义：一个生产就绪的容器编排平台。`Kubernetes` 并非旨在取代 `Docker` 或其任何功能；而是旨在简化运行 `Docker` 的服务器集群的管理。`Kubernetes` 需要基本的 `Docker` 安装和功能完备的 `Docker` 镜像才能正常运行。

借助 `Kubernetes`，您的程序可以部署在由数千台计算机组成的集群上，并像单台超级计算机一样运行。通过隐藏底层基础设施的细节，它为程序员和 IT 管理员的工作提供了便利。

我们可以将 `Kubernetes` 称为“K8S”。*Kubernetes* 是一个希腊词汇，意为“领航员”，而其中的 8 是字母 *K* 和 *S* 之间的字母数量。无论您的集群有两个节点还是两千个节点，`Kubernetes` 的应用程序部署方式都是一致的。集群的大小无关紧要。集群中的节点越多，意味着正在运行的程序可获得更强的计算能力。

图 10-2 展示了公司为维护包含服务器、存储和网络的数据中心所付出的巨大努力。

![](img/527969_1_En_10_Fig2_HTML.jpg)

一幅数据中心的示意图，包含 6 台服务器、2 个存储设备、1 个路由器和 1 个交换机，均由公司维护。

**图 10-2** – 为部署应用程序而构建了完整数据中心的一家公司

## Kubernetes 的优势

`Kubernetes` 通过自动化与容器管理相关的运维任务，并提供用于部署和分发应用程序更新、根据需求波动进行扩缩容、监控应用等内置命令，从而简化了应用程序的管理。

### 助力开发者聚焦应用核心功能

在讨论 `Kubernetes` 时，将其视为集群的操作系统会很有帮助。`Kubernetes` 通过独立处理基础设施相关服务，减轻了应用程序开发者将这些服务集成到其应用程序中的负担。

这包括发现新服务、增加其容量、分配负载、及时解决问题以及选择新服务器来重新部署服务。开发者无需担心如何将应用程序连接到网络，而可以专注于创建应用程序本身。

### 提升运维团队有效利用现有资源的能力

`Kubernetes` 会将您容器化的软件部署到集群中的一个节点，告知其各个部分如何相互定位，并保持一切正常运行。由于您的应用程序不关心它在哪个节点上运行，并且可以随时迁移，因此 `Kubernetes` 能够实现远超手动调度的资源利用率。

### 提供高可用性解决方案并确保其实现

生产环境基于最大可用性的理念。因此，请确保您的应用程序持续运行。但请记住，这是最终目标。采用微服务设计可以降低灾难性故障的可能性。它内置了微服务。

单个微服务的故障不会影响应用程序的整体稳定性。通过使用 `Kubernetes`，您可以在多台宿主机上复制 `Docker` 容器并定期检查其状态，从而实现高可用性。

### 管理容器的发布与部署

`Kubernetes` 处理 `Docker` 容器部署和回滚的能力将极大简化您对此问题的响应。`Kubernetes` 可以仅通过一条命令在多台宿主机上快速更新容器镜像。

### 弹性伸缩

当流量激增冲击您的生产机器，且单个容器无法处理时，您需要能够精准定位是哪个容器。然后决定是进行纵向还是横向扩展；否则，如果负载不降低，您的容器可能会崩溃。

扩展有两种类型，见图 10-3。

![](img/527969_1_En_10_Fig3_HTML.jpg)

2 张示意图。纵向扩展：单个容器中增加 CPU 和 RAM。横向扩展：增加更多的服务器数量。

**图 10-3** – 纵向扩展与横向扩展对比

*   *纵向扩展*：指通过增加更多资源（如 CPU 和 RAM）进行扩展；容器将能够利用功能更强大的机器。

*   *横向扩展*：这种方法意味着在当前服务器基础上增加更多服务器（更多节点）；在这种情况下，容器将在不同的机器上运行。

有时，使用 `K8S` 对公司来说并非最佳选择，因为它会给您的应用程序和基础设施增加复杂性；这些情况可能因具体设置而异，取决于实际用例。

通常，情况与以下几种类似：

*   **单体应用**：`Kubernetes` 可用于部署基于容器的单体应用，但它在管理大量容器时才能发挥真正优势。当将单体程序容器化时，通常只会用到少量容器。面对如此少量的管理工作，`Kubernetes` 并非最佳选择，您可能会找到更合适的工具。

*   如果您不使用容器，`Kubernetes` 不是最佳选择。

*   如果您的应用程序已部署在单个 `EC2` 实例上，迁移到 `Kubernetes` 会使架构变得复杂。

*   应用程序不支持容器化解决方案，或未配置为容器解决方案。

让我们了解 `Kubernetes` 架构是如何工作的，这是一切的第一步；图 10-4 展示了其架构（而非细节），该架构可以分为两种类型。

![](img/527969_1_En_10_Fig4_HTML.jpg)

一张示意图，展示开发者的应用程序从 `Kubernetes` 主节点部署并执行到三个 `Kubernetes` 节点，每个节点包含三个 Pod。

**图 10-4** – `Kubernetes` 架构与传统数据中心对比

*   主节点（master node），所有事务由 `Kubernetes` 在此管理和控制

*   在工作节点（worker nodes）上部署和执行的应用程序

无论是主节点还是工作节点，每个节点都有自己的组件，接下来将进行讨论。

## Kubernetes 组件

本节涵盖主节点和工作节点的组件。

### 主节点组件

主节点的职责是监督 `Kubernetes` 集群，并提供用于控制从资源配置到部署等所有事务的应用程序编程接口（API）。`Kubernetes` 主节点的组件可以作为 Pod 在 `Kubernetes` 内部运行，每个容器处理特定的任务。

图 10-5 解释了主节点的组件。

![](img/527969_1_En_10_Fig5_HTML.jpg)

KBS 主节点的示意图，包含控制平面。控制平面由 API、etcd、调度器和控制器管理器组成。

**图 10-5** – `Kubernetes` 主节点组件

集群的控制和功能通过控制平面提供。它由多个部分组成，这些部分可以共享单个节点作为主节点并协同运行，也可以在其他节点上独立运行并进行复制以保证可用性。各部分内容如下所述。

#### API

我们也可以将 API 称为 `Kube-API` 服务器，它是允许您与 `K8S` 及控制平面各部分进行通信的主要组件之一。

#### 调度器 (`kube-scheduler`)

调度器（也称为 *kube-scheduler*）负责为新创建的 Pod 选择并调度节点。选择节点的因素如下：

- 资源需求

- 亲和性与反亲和性规则

- 工作负载

- 约束条件

#### 控制器管理器

几种不同类型的控制器负责处理集群级别的任务，例如组件复制、工作节点跟踪以及节点故障。

`Job` 控制器负责检测节点故障并做出响应，而 `Node` 控制器则负责监控代表一次性任务的任务对象，并启动 Pod 来执行这些任务。

顾名思义，`Services-Account` 控制器负责新命名空间的服务账户，而 `EndpointSlice` 控制器则负责将服务账户与 Pod 关联起来。

#### Etcd

`Etcd` 是一个值得信赖的分布式数据存储，它始终保留一份集群配置的副本，作为 Kubernetes 所有集群数据的备份存储。

确保你为 `Etcd` 制定了备份策略至关重要；否则，你可能会丢失 Kubernetes 的设置，并且可能需要重新安装。

但可能所有当前正在运行的工作负载会继续运行。`Etcd` 的作用是防止 Kubernetes 修改现有配置。已经规划好的 Pod 可以继续运行，但无法调度新的 Pod。

本部分将介绍如果你在本地运行 K8S，如何备份 `Etcd`；但如果你使用诸如 EKS 之类的云提供商，它会为你管理这部分工作，你无需担心。

像 Amazon EKS 和 Google GKE 这样的云服务会代表你安装并配置一个运行 `Etcd` 的服务器池，但它们不会提供太多关于这些机器的信息。它们为你提供一个可运行的 Kubernetes 集群，但不会提供太多关于后台资源的信息。

你应该清楚，`Etcd` 是 Kubernetes 控制平面的一个组件。如果你想在本地管理 `Etcd` 数据存储，或者计划自己运行一个 `Etcd` 数据存储，建议将其运行在主节点上。你可以选择以下方案：

- 将 `Etcd` 安装到主节点上。
- 将其安装为一组组件，与其他组件一起运行。

第一个选项更可取，因为它降低了服务中断时集群不可访问的可能性。拥有一组专门运行 `Etcd` 的服务器有助于消除潜在的安全威胁。

问题在于，这种方法因为涉及更多的机器、规划和维护，其成本总是高于第一种方法。虽然将 `Etcd` 与 `kube-apiserver` 运行在同一台机器上完全可行，但如果你有足够的资金，也不应犹豫使用专用服务器来运行 `Etcd`。

如果你计划在本地管理 `Etcd`，则需要经常备份；你可以按照以下步骤操作：

1.  在 `Etcd` 集群中查找键 `cluster.name` 的值。

```
ETCDCTL_API=3 etcdctl get cluster.name \
--endpoints=https://192.169.1.102:2379 \
--cacert=/home/cloud_user/etcd-certs/etcd-ca.pem \
--cert=/home/cloud_user/etcd-certs/etcd-server.crt \
--key=/home/cloud_user/etcd-certs/etcd-server.key
```

2.  使用 `etcdctl` 和提供的 `Etcd` 证书备份 `Etcd`。

```
ETCDCTL_API=3 etcdctl snapshot save/home/cloud_user/etcd_backup.db \
--endpoints=https://192.169.1.102:2379 \
--cacert=/home/cloud_user/etcd-certs/etcd-ca.pem \
--cert=/home/cloud_user/etcd-certs/etcd-server.crt \
--key=/home/cloud_user/etcd-certs/etcd-server.key
```

图 10-6 说明了上述命令将执行的操作，即备份 `Etcd` 并恢复它。所有操作将在主节点上完成，假设主私有节点 IP 地址为 `192.169.1.102`。

![](img/527969_1_En_10_Fig6_HTML.jpg)

一个展示 `Etcd` 存储与备份文件之间双向连接的示意图。

**图 10-6** —— `Etcd` 的备份与恢复流程

要恢复 `Etcd`，请遵循以下步骤：

使用备份恢复 `Etcd` 数据（以下命令将启动一个临时的 `Etcd` 集群，并将备份文件中的数据保存到与先前数据目录相同位置的新数据目录中）：

1.  恢复 `Etcd` 快照。

```
sudo ETCDCTL_API=3 etcdctl snapshot restore/home/cloud_user/etcd_backup.db \
--initial-cluster etcd-restore=https://192.169.1.102:2380 \
--initial-advertise-peer-urls https://192.169.1.102:2380 \
--name etcd-restore \ --data-dir/var/lib/etcd
```

2.  更改新创建的数据目录的所有者。

```
sudo chown -R etcd:etcd/var/lib/etcd
```

3.  启动 `Etcd`。

```
sudo systemctl start etcd
```

4.  再次查找键 `cluster.name` 的值，以检查恢复的数据是否仍然存在。

```
ETCDCTL_API=3 etcdctl get cluster.name \
--endpoints=https://192.169.1.102:2379 \
--cacert=/home/cloud_user/etcd-certs/etcd-ca.pem \
--cert=/home/cloud_user/etcd-certs/etcd-server.crt \
--key=/home/cloud_user/etcd-certs/etcd-server.key
```

如果你在云上创建 Kubernetes，则无需自己管理 `Etcd`，但向你展示如何在故障发生时进行备份和恢复仍然是个好主意。

在介绍云相关部分之前，我想向你展示如何在本地或虚拟机上设置 Kubernetes。

## 工作节点组件

承载你的容器化应用的主机就是工作节点。它负责保持你的应用程序运行、监控它们并提供服务。图 10-7 展示了工作节点的组件。

![](img/527969_1_En_10_Fig7_HTML.jpg)

一幅说明 Kubernetes 中工作节点组件的图示。这些组件是 `kubelet`、`kube-proxy` 和容器运行时。

**图 10-7** —— Kubernetes 工作节点组件

`Kubelet` 是一个代理程序，运行在集群中的每个节点上。它确保容器始终在 Pod 内运行。

它确保在 `PodSpecs` 中指定的容器健康运行。它通过获取通过各种方式传递的一组 `PodSpecs` 来实现这一点。`kubelet` 服务不管理非 Kubernetes 最初创建的容器。

`Kube-Proxy` 负责在网络流量中的众多应用组件之间分配压力，并控制网络规则如何应用于节点；这些规则允许集群内部或外部的会话通过网络将数据发送到你的 Pod。

我们有容器运行时，还有 Docker 或 RKT，它们是负责运行容器的软件。

Kubernetes 有几个替代品，有些也是开源的。其他的则仅限于使用单一的云服务提供商。以下是一些容器即服务的例子：

- Amazon ECS/Amazon Fargate
- Mirantis Kubernetes Engine
- G2 Deal
- Apache Mesos
- Docker Swarm
- Hashicorp Nomad

此外，我们还有不同云提供商提供的云 Kubernetes 解决方案，它们可以帮助你只需点击几个按钮就能启动并运行一个 Kubernetes 集群。

- Amazon Elastic Kubernetes Service (Amazon EKS)
- Google Kubernetes Engine (GKE)
- Azure Kubernetes Service (Azure AKS)

要启动并运行 Kubernetes，你将需要 Linux 计算机，在 Kubernetes 中这些计算机被称为*节点*。一个节点可以是一台真实的计算机，也可以是云提供商托管的虚拟机，例如一个 EC2 实例。

## 搭建 Kubernetes 集群

本节将引导你在本地或本地机器上创建 Kubernetes，在此过程中，我将使用 `kubeadm`。

`Kubeadm` 是一个简化 Kubernetes 集群设置的工具；我将使用以下三台服务器：

- 一台服务器作为主节点。
- 两台服务器作为工作节点。

假设你使用的是 Ubuntu 操作系统，表 10-1 将指导你了解相关规格。

**表 10-1** Kubernetes 安装服务器信息

| 服务器名称       | 操作系统   | IP 地址       |
|-----------------|------------|---------------|
| `k8s-master`    | Ubuntu 22  | 192.168.1.2   |
| `k8s-worker1`   | Ubuntu 22  | 192.168.1.3   |
| `k8s-worker2`   | Ubuntu 22  | 192.168.1.4   |

**注意** 你必须在所有三个节点上运行命令并安装包，直至第 16 步。

1.  在每个节点上配置 hosts 文件，以便所有节点可以使用以下主机名进行通信：

2.  安装依赖包。

```
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
```

3.  下载并添加 GPG 密钥。

```
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```

4.  将 Kubernetes 添加到 Linux 的仓库中。

```
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/Kubernetes-xenial main
EOF
```

4. 更新包并安装 Kubernetes 包；我们将安装 1.24 版本，这是本书编写时的最新版本。

    ```
    sudo apt-get update
    sudo apt-get install -y kubelet=1.24.0-00 kubeadm=1.24.0-00 kubectl=1.24.0-00
    ```

1. 禁用交换分区。

    ```
    sudo swapoff -a
    ```

1. 首先，确保 `containerd` 已启动并正在运行。

    ```
    sudo systemctl status containerd
    ```

1. 为 `containerd` 创建一个模板，并将设置保存到其中。

    ```
    sudo containerd config default | sudo tee /etc/containerd/config.toml
    ```

2. 要应用对配置文件所做的修改，请重启 `containerd`。

    ```
    sudo systemctl restart containerd
    ```

1. 为 `containerd` 创建一个新的空白配置文件。

    ```
    sudo mkdir -p /etc/containerd
    ```

1. 安装 `containerd`。

    ```
    sudo apt-get update && sudo apt-get install -y containerd.io
    ```

1. 在每个节点上设置 hosts。你需要提供每个节点的私有 IP 地址。

    ```
    k8s-master
    k8s-worker1
    k8s-worker2
    ```

2. 在所有节点上设置 `containerd`。此过程需要加载特定的内核模块并修改某些系统设置。

    ```
    cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
    overlay
    br_netfilter
    EOF
    ```

3. 加载模块。

    ```
    sudo modprobe overlay
    sudo modprobe br_netfilter
    ```

4. 为 Kubernetes 创建必要的网络设置。

    ```
    cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
    net.bridge.bridge-nf-call-iptables = 1
    net.ipv4.ip_forward = 1
    net.bridge.bridge-nf-call-ip6tables = 1
    EOF
    ```

5. 应用之前的设置。

    ```
    sudo sysctl --system
    ```

```
sudo vi /etc/hosts
```

完成安装 Kubernetes 的先决条件后，你必须设置主节点。

### 主节点设置

开始使用 Kubernetes 的第一步是设置主/控制节点；之后，工作节点可以通过运行一条命令加入集群；本节将展示设置主节点的步骤。

- 在控制平面节点上使用 `kubeadm` 启动 Kubernetes 集群初始化。

- 设置 `kubectl` 的访问权限。

```
sudo kubeadm init --pod-network-cidr 192.168.0.0/16 --kubernetes-version 1.24.0
```

- 要检查你是否可以访问集群，只需运行以下命令：

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

```
kubectl get nodes
```

Kubernetes 当前的网络架构和 Pod 支持依赖于其他网络框架的插件。探索 CNI 与 Kubernetes 集成的细节，并评估 Kubernetes 的众多网络插件，例如 Calico、Flannel、Weave Net、Cilium 和 Multus。

1. Calico 的网络扩展可以像这样设置：

    ```
    kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
    ```

2. 在控制平面上验证节点的健康状态。

    ```
    kubectl get nodes
    ```

主节点已准备就绪，可以欢迎任何工作节点的加入；每个主节点会生成一个令牌，使工作节点能够加入。

```
kubeadm token create --print-join-command
```

上一条命令将生成一个完整的命令，复制它，并在工作节点一和工作节点二上逐一粘贴执行，但不要并行运行；参见图 10-8。

![用于将节点加入 Kubernetes 集群的 `kubeadm` 命令。参数指定了主节点的 IP 地址和端口。](img/527969_1_En_10_Fig8_HTML.jpg)

**图 10-8** 工作节点的 `kubeadm` 加入命令

现在，Kubernetes 将有一个主节点和两个工作节点运行；另一种设置和测试 Kubernetes 的方法是使用以下工具（仅用于测试，不用于生产环境）：

- **Minikube** ([`minikube.sigs.k8s.io/`](https://minikube.sigs.k8s.io/))  
  无论是使用 macOS、Linux 还是 Windows，`minikube` 都能轻松部署本地 Kubernetes 集群。我们自豪地将其作为我们的使命，帮助 Kubernetes 初学者和应用程序开发者。

- **Microk8s** ([`microk8s.io/`](https://microk8s.io/))  
  若想快速便捷地启动并运行 Kubernetes，你应该使用 MicroK8s。探索新的上游功能，并迅速启用/禁用服务。

## 单节点集群的 Minikube 安装

Minikube 完全免费且非常易于使用。除了配置 Kubernetes 之外，它还会在你的本地 PC 上安装所有必要的组件。如果你想要完全删除本地集群，Minikube 也可以轻松卸载所有相关组件。

切勿在生产环境中使用它，因为它并非为此而设计。

Minikube 的主要优势在于它是快速测试不同 Kubernetes 实现的绝佳工具。最大的问题是它不允许你设置包含多个节点的 Kubernetes 集群，因此无法尝试我们后面将要介绍的多种节点场景。

Minikube 的主要功能是整合本地的 Kubernetes 组件，并使它们能够相互通信。Minikube 提供了两种实现此目标的方法。

- 虚拟机

- Docker

第一种方法涉及在现有系统之上运行一个虚拟机监控程序。Minikube 将启动一个预装了所有 Kubernetes 组件的虚拟机，例如使用 Hyper-V 或 KVM。

另一种方法则简单得多。Minikube 无需虚拟机，它通过使用本地 Docker 守护进程，在一个大型的 Docker 容器内直接启动 Kubernetes 组件。要使用此方法，你需要在计算机上运行 Docker。这也是我们将在本文中采用的方案。

以下说明将指导你如何在 Ubuntu 上安装 Minikube；见图 10-9。

![安装页面截图，显示目标平台选择按钮。操作系统、架构、版本和安装程序类型分别设置为 Linux、x86-64、stable 和 binary download。](img/527969_1_En_10_Fig9_HTML.jpg)

**图 10-9** Minikube 文档因操作系统而异

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

软件包安装完成后，运行以下命令启动集群：

```bash
minikube start
```

启动集群后，你可以部署应用程序并测试 Kubernetes。

```bash
minikube status
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

你可能需要终止或移除 Minikube 安装。不应该手动终止 Docker 容器，而应使用 Minikube CLI。所需的两个命令如下：

```bash
$ minikube stop
Stopping "minikube" in docker...
Node "aws-node" stopped.
```

再次检查是否所有进程都已停止。

```bash
$ minikube status
host: Stopped
kubelet: Stopped
apiserver: Stopped
kubeconfig: Stopped
```

使用此命令永久删除集群。

```bash
$ minikube delete
```

## 使用 Kubernetes 和 Kind 创建多节点集群

作为 Minikube 的替代方案，我们将介绍一个名为 Kind（`https://kind.sigs.k8s.io/`）的工具。它与 Minikube 有很多共同点，但名气小得多。与 Minikube 一样，Kind 也旨在本地机器上托管 Kubernetes 集群。Kind 和 Minikube 之间的关键区别在于，Kind 可以启动包含多个节点的 Kubernetes 集群，而 Minikube 只能创建单节点集群。

Docker-in-Docker (DIND) 概念允许 Kubernetes 工作节点在 Docker 容器内运行。通过部署包含 Docker 守护进程和 Kubelet 的 Docker 容器，可以让它们充当 Kubernetes 工作节点。

安装 Kind 只需按照以下步骤操作（适用于 Linux）：

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.17.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

Kind 安装完成后，可以立即使用以下命令创建新的 Kubernetes 集群：

```bash
kind create cluster # 默认集群上下文名称为 `kind`
```

这是列出同类型集群时你会看到的示例：

```bash
kind get clusters
kind
AWS Test
```

我们讨论了在本地笔记本或虚拟机上使用不同工具安装 Kubernetes 的方法；如果你不想在本地设备上安装 Kubernetes，始终可以在任何云提供商上创建集群。

下一节将向你展示如何在 Amazon Elastic Kubernetes Service (EKS) 上设置 Kubernetes 集群。

## Amazon EKS Kubernetes 安装

EKS 是一种商业产品，与 Google Cloud Platform 或 Azure AKS 相竞争。见图 10-10。

![Amazon EKS 仪表板截图。仪表板中央窗口标题为“Elastic Kubernetes Service”，右侧有一个“添加集群”按钮。](img/527969_1_En_10_Fig10_HTML.jpg)

**图 10-10** Amazon EKS 仪表板

如果你使用 EKS，Amazon AWS 将负责管理你的 Kubernetes 控制平面。该服务不会让你直接与构成控制平面的服务器交互，而是会设置几个节点来运行所有必要的内容。

请注意，此服务并非免费。你可以使用 AWS 计算器估算成本，如图 10-11 所示；我使用了一个集群和一个工作节点。

![EKS 定价窗口截图分为三部分。第一部分是估算摘要。第二部分是“AWS 入门”部分。第三部分是“我的估算”部分，显示每月费用为 73 美元，12 个月总费用为 876 美元。“添加服务”按钮被高亮显示。](img/527969_1_En_10_Fig11_HTML.png)

**图 10-11** EKS 的 AWS 计算器定价

使用 Amazon EKS，你可以通过几种不同的方式创建集群。你可以使用 AWS 命令行界面 (CLI)、CloudFormation、Terraform 或 AWS 管理控制台。

使用 AWS 提供的命令行界面工具 `eksctl`，你只需两个命令即可在 Amazon EKS 上创建 Kubernetes 集群。

### EKSCTL

一个用于操作亚马逊 EKS 托管型 Kubernetes 服务（基于 EC2）的简洁命令行工具。它基于 CloudFormation 构建，并使用 Go 语言编写。

设置 EKS 最简单的方法是使用 `eksctl`，您可以按照以下步骤操作：

1.  通过运行以下命令来检查并测试 `eksctl`：

    ```
    eksctl version.
    ```

2.  根据您的操作系统安装 `eksctl`。

3.  以下命令将下载并解压最新版本的 `eksctl`：

    ```
    curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C/tmp
    ```

4.  将可执行文件复制到 `/usr/local/bin` 目录：

    ```
    sudo mv/tmp/eksctl/usr/local/bin
    ```

AWS 文档根据您的操作系统提供了清晰的安装步骤；请参阅 [`https://docs.aws.amazon.com/eks/latest/userguide/eksctl.html`](https://docs.aws.amazon.com/eks/latest/userguide/eksctl.html)。

安装 `eksctl` 后，您可以使用该工具来配置 EKS 集群。请注意，您必须配置 AWS CLI 命令并提供访问密钥和秘密密钥；否则，`eksctl` 将无法与您的账户通信。

您也可以使用 AWS CloudShell 并在其中安装 `eksctl`。参见图 10-12。

![](img/527969_1_En_10_Fig12_HTML.png)

控制台主页窗口的屏幕截图。右上角有“重置为默认布局”和突出显示的“添加小部件”按钮。一个箭头指向顶部菜单栏中的 CLI 图标。

**图 10-12** AWS CloudShell

以下 YAML 文件将极大地方便您按照需求安装和设置集群。注释已写入 YAML 文件中；它可以根据设置和配置需求进行更改，并且可以节省手动安装的时间。

您可以根据集群的需要为其分配策略。

```
cat  book.yaml
apiVersion: eksctl.io/v1alpha4
kind: ClusterConfig
metadata:
name: aws-eks
region: eu-west-1
nodeGroups:
- name: node-group-1
instanceType: t2.small
desiredCapacity: 2
EOF
```

接下来，运行以下命令：

```
1. eksctl create cluster -f book.yaml
```

或者，不使用 YAML 文件，您可以使用 `eksctl` 中的不同参数来配置 EKS 集群，如下所示：

```
eksctl create cluster \
--name= aws-eks \
--region=eu-west-1 \
--nodes=2 \
--tags environment=develop \
--node-type=t2.small \
--ssh-access \
--ssh-public-key=public-key-value \
--node-private-networking \
--vpc-private-subnets=your-private-subnet-az1, your-private-subnet-az2 \
--vpc-public-subnets= your-public-subnet-az1, your-public-subnet-az2
```

### Terraform

在本节中，我将向您展示如何使用 Terraform 创建 EKS 实例；您已经了解了什么是 Terraform 以及如何使用它在 Amazon AWS 上配置不同的资源。

我不会深入探讨如何创建 EKS；一个完整的项目将在下一章中提供给您。

### CloudFormation

另一种创建 EKS 实例的方法是使用 CloudFormation；任何 AWS 服务（包括 Amazon EKS）都不能在虚拟私有云之外安装。两种可能的解决方案如下：

*   在现有的虚拟专用网络之上设置 EKS 集群。

*   创建一个新的 VPC 来容纳您的 EKS 集群。

AWS 提供了一个完整的 CloudFormation 模板来设置 EKS。请按照以下步骤操作：

![](img/527969_1_En_10_Fig13_HTML.jpg)

左侧窗格中，一个箭头指向“网络和安全”下的“密钥对”。右侧窗格包含有关“资源”、“启动实例”、“服务健康”、“计划事件”和“区域”的信息。

**图 10-13** 创建 AWS 密钥对

1.  必须创建一个密钥对；参见图 10-13。

![](img/527969_1_En_10_Fig14_HTML.png)

堆栈页面的屏幕截图，其中包含一个表格，列有堆栈名称、状态、创建时间和描述。一个箭头标记着“创建堆栈”按钮。

**图 10-14** CloudFormation 创建堆栈

2.  创建密钥对后，在 CloudFormation 控制面板中，单击“创建堆栈”。参见图 10-14。

![](img/527969_1_En_10_Fig15_HTML.jpg)

前提条件、准备模板窗口的屏幕截图。在“准备模板”选项下，选择了“模板已就绪”选项。在“模板来源”下，选择了“Amazon S3 URL”。

**图 10-15** 使用 AWS 模板创建 EKS

3.  输入以下 URL：[`https://s3.amazonaws.com/aws-quickstart/quickstart-amazon-eks/templates/amazon-eks-entrypoint-new-vpc.template.yaml`](https://s3.amazonaws.com/aws-quickstart/quickstart-amazon-eks/templates/amazon-eks-entrypoint-new-vpc.template.yaml)。

然后点击“下一步”。参见图 10-15。

4.  CloudFormation 要求您在部署 Amazon EKS 集群之前提供一些变量和参数。

您可以在下一个界面进行操作。输入以下变量：

![](img/527969_1_En_10_Fig16_HTML.jpg)

CloudFormation 模板变量窗口的屏幕截图，其中显示了参数的设置默认值。提供了几个用于命名值和模板内值可重用性的输入框。Fargate 命名空间框被高亮显示。

**图 10-16** CloudFormation 模板变量

*   **堆栈名称**：为您的 CloudFormation 堆栈选择一个有意义的名称，以便您识别其生成的资源。

*   **可用区**：从您的 AWS 区域中选择至少两个可用区。

*   **CIDR**：定义 EKS 将设置的 IP 地址，并允许使用正确的安全组进行远程连接。

*   **可用区数量**：最佳实践是选择至少两个可用区。

*   **堡垒主机**：这将允许您访问 EKS；默认情况下，AWS 只允许 EKS 创建者访问 EKS，除非他们授予您权限。

*   **SSH 密钥名称**：选择我们之前创建的密钥对名称。参见图 10-16。

*   新集群将在一段时间后完全投入使用。为了与 Amazon EKS 集群通信，您必须在本地工作站上创建一个新的 `kubeconfig` 文件，方法如下：

    *   您首先需要是一个拥有访问密钥和秘密密钥的 IAM 用户；参见图 10-17。

![](img/527969_1_En_10_Fig17_HTML.jpg)

窗口屏幕截图，其中选择了“命令行界面 (CLI)”选项，并且“访问密钥”下的“创建访问密钥”被高亮显示。

**图 10-17** 创建访问密钥和秘密密钥

*   下一步将是安装 AWS CLI，为此，请确定您使用的操作系统；我使用的是 Ubuntu。

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo./aws/install
```

### 我们需要记下访问密钥和秘密密钥。AWS CLI 的安装步骤如下，首先执行以下命令：

```bash
$ aws configure –profile book-aws
AWS Access Key ID [None]: [访问密钥 ID]
AWS Secret Access Key [None]: [秘密访问密钥]
Default region name [None]: [你当前的 AWS 区域]
Default output format [None]: json
```

### 既然已经正确配置了 AWS CLI，现在就可以用它来生成 `kubeconfig` 文件。运行这个命令。集群名称就是上一个命令返回的值：

```bash
aws eks update-kubeconfig --name [取决于你在 CloudFormation 中设置的名称]
Added new context arn:aws:eks:eu-west-1:XXX:cluster/book-aws to/root/.kube/config
```

你需要知道，一旦创建了 EKS 集群，你无法阻止它产生费用，只能选择删除或使用它。

如果集群被销毁，将无法将其恢复到删除前的状态。

如果你使用 IaC 创建了集群，那么销毁集群非常直接，无需额外工作。具体操作取决于你使用的是 `Terraform` 还是 `CloudFormation`。

删除集群很简单，只需在 `CloudFormation` Web 仪表盘列表中选中该堆栈，然后点击“删除堆栈”按钮。这将导致 `CloudFormation` 删除所有新生成的资源。

对于 `Terraform`，销毁 `Terraform` 实例后，集群就不复存在了。

记住，在不使用集群时（例如夜间），最好将其删除。禁用未使用的资源是降低云服务成本的最佳策略。

## 深入 Kubernetes

本章的下一个主题是详细讨论 Kubernetes 以及 Kubernetes 对象。

Kubernetes 可以控制一组计算节点，并根据容器的资源需求和集群中可用的计算能力将它们分配给这些节点。

一个或多个容器可以被分组为逻辑单元（或称 Pod），并作为一个单元运行/伸缩，我们将在这部分进行讨论。

## Pods

在本章前面部分，我展示了如何安装 Kubernetes 及其组件。现在我将展示如何处理 Kubernetes 对象。

所有容器管理都在 Kubernetes Pod 中完成；你永远不需要手动修改、部署或删除容器。在同一个主机上，在同一个用户命名空间下启动多个容器就创建了一个 Pod。图 10-18 展示了 Pod 的工作方式。

![](img/527969_1_En_10_Fig18_HTML.jpg)

一个工作节点包含两个 Pod（Pod 10.0.0.1 和 10.0.0.2）的示意图。

**图 10-18** Pod 的工作方式

同一个 Pod 内的容器不仅可以通过本地主机相互通信，Pod 之间也可以通信。每个 Pod 在启动时都会被分配一个私有 IP 地址。

无需使用 NAT 设备，Kubernetes 网络模型允许 Pod 之间直接通信。请记住，它们并不是用于集群内 Pod 之间通信的 NAT 网关。

但是，为什么我们需要 Pod 呢？换句话说，为什么我们不能直接使用容器？似乎没有必要同时使用多个容器。我们需要一种集中操作的方式，为什么不能只用一个“大箱子”呢？现在，是时候回答你的疑问了。

一个容器一次只能承载一个进程；将多个不相关的方法保持存活、管理它们的日志等责任都落在用户身上。你需要诸如进程崩溃时自动重启的自动化进程之类的功能。此外，所有内容都会输出到同一个标准输出，导致无法分辨哪个日志来自哪个方法。

Pod 被设计为易于删除和重新生成；然而，如果一个承载两个 Pod 的工作节点宕机，那么其运行的所有容器都将变得不可访问。正因为如此，你可以安全地删除和重新生成 Pod，而无需担心应用程序崩溃。

`kubectl run` 命令会在你的 Kubernetes 集群上创建一个 Pod。让你的 Pod 在 Kubernetes 集群上运行并操作，没有比这更简单或更快速的了。

```bash
kubectl run my-nginx --image=nginx
```

上面的命令将在集群内运行一个 Pod；该 Pod 名为 `my-nginx`，基于 Nginx 的官方镜像。

如果我基于自己定义的规范（例如，基于 YAML 的声明式语法）来创建 Pod 呢？

```yaml
apiVersion: v1
kind: Pod
metadata:
name: nginx
labels:
env: test
spec:
containers:
- name: nginx
image: nginx
```

这个 YAML 很容易理解；如你所见，YAML 依赖于键/值对。

- `apiVersion`：你用来创建此对象的 Kubernetes API 版本

- `Kind`：你想要创建的对象类型

- `Metadata`：有助于唯一标识该对象的数据，包括名称字符串、UID 和可选的命名空间

- `spec`：你希望对象达到的状态

将上面的 YAML 保存为一个名为 `K8s-first-example.yaml` 的文件，然后运行以下命令将其部署到集群上：

```markdown
# Kubernetes Pod 管理与操作

```bash
$ kubectl create -f K8s-first-example.yaml
Pod/nginx-Pod created
```

一个 Pod 包含许多组成部分。在处理 YAML 文件时，首先要考虑的是 Kubernetes API 版本和资源类型。第三，所有 Kubernetes 资源都包含以下三个部分：

- Pod 的元数据包括其名称、命名空间、标签和其他数据。

- Pod 的内容，包括其容器、卷和其他信息，都在其 Spec 文件中描述。

- Pod 的当前状态、容器的描述、各自的状态、内部 IP 地址以及其他相关数据都可以在 `status` 字段中找到。

部署好 Pod 后，如何查看集群上 Pod 的信息？要实现这一点，你可以使用两个命令。

*   `kubectl gets` 命令用于列出项目，即生成事物列表。使用此命令时，必须指定要显示的项目类型。因此，我们将使用 `kubectl get Pods` 命令。

*   `kubectl` 描述了其主要目标，即获取通过其类型和名称可识别的单个项目的所有详细信息。使用命令 `kubectl describe Pods my-nginx`，我们可以获取刚创建的 pod 的详细信息；该命令将返回该特定 pod 的完整信息集，例如其 IP 地址。

`kubectl` 命令有多种使用方式，你可以根据需求格式化输出；一个非常有用的 `kubectl` 命令行选项是 `-o` 选项。你*不*应忽视此选项的优势。选择此选项可以修改 `kubectl` 命令行的输出。

```
$ kubectl get pods my-nginx -o yaml # 以 YAML 格式输出
$ kubectl get pods my-nginx -o json # 以 JSON 格式输出
```

这些设置也可用于备份你的 Kubernetes 集群。假设你处于这样一种情况：因为以命令式方式构建了一个 pod，所以没有其 YAML 声明；请查看以下命令：

```
kubectl get my-nginx -o yaml > my-nginx.yaml
```

或者运行以下命令：

```
kubectl run my-nginx --image=nginx:latest \
--labels type=test \
--dry-run=client -o yaml > mypod.yaml
```

`-o wide` 格式很有用。通过选择此选项，你可以获得比标准输出中显示的更多附加信息。

```
$ kubectl get Pods -o wide
```

根据 `kubectl get` 命令和你的应用程序日志，该 pod 已启动并正在运行。好，但实际中它是什么样子的呢？

由于服务会获取它们自己的资源，你可以通过多种方式连接到 pod 进行测试和调试。使用端口转发是其中之一，如下所示：

```
$ kubectl port-forward my-nginx 8080:80
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

你可以很容易地推断出此命令的功能：将本地 PC 的 8080 端口转发到由 `my-nginx` 标识的 pod 上的 80 端口，如图 10-19 所示。

![](img/527969_1_En_10_Fig19_HTML.jpg)

Nginx 网站的截图。中央窗口显示标题：欢迎来到 Nginx！

图 10-19

将 Nginx pod 重定向到我的本地 PC

尝试运行 `curl` 命令；你将会看到一个 Nginx 页面。图 10-20 展示了发起请求时发生的情况。`kubectl` 过程并不是你与 pod 之间的唯一障碍；不过，其他的那些部分现在并不重要。

![](img/527969_1_En_10_Fig20_HTML.jpg)

该图显示了本地 PC 如何通过端口 8080 连接到 `my-nginx`，然后 `my-nginx` 再连接回来。本地 PC 包含 `curl` 命令并运行了 `kubectl forward` 命令。

图 10-20

`kubectl forward` 命令的工作原理

Pod 启动后即可访问。Docker 的 `docker exec` 命令在容器内运行外部代码；Kubernetes 借助 `kubectl exec` 命令模拟了此功能。以下命令允许你连接到之前创建的 nginx pod 内的 NGINX 容器：

```
$ kubectl exec -ti pods my-Nginx bash
```

你之前构建的 pod 应该仍然处于活动状态。假设你有两个 pod，一个在默认命名空间中，另一个在自定义命名空间中（我们稍后将讨论命名空间）。

现在你不再需要它们的服务了，想要终止它们。

```
$ kubectl delete po my-nginx
pod "my-nginx" deleted
```

## 标签与注解

我们将继续讨论 Kubernetes 的另一个基本概念：标签和注解。标签允许你将一个键与你的 Kubernetes 对象关联起来；图 10-21 展示了标签在 Kubernetes 中的使用方式。

![](img/527969_1_En_10_Fig21_HTML.jpg)

工作节点及其标签的示意图：`Pod env = prod`、`Pod env = prod usage equals UI`、`Pod env = stage`、`Pod env = test`、`Pod env = test and usage = shopping` 以及 `Pod`。

图 10-21

K8S 中的标签是什么

Kubernetes 中的标签用于为对象分配自定义键。要想根据标签获取特定的 Kubernetes 对象，必须首先为这些对象添加标签。

标签允许你将一个键与你构建的对象（例如 pod）关联起来。对于对象的标签必须使用什么内容，没有硬性规定。

一旦你的对象有了标签，你就可以使用这些标签在 Kubernetes 集群中列出和查询它们。

为了说明这一点，假设你想查看生产环境中运行的所有 pod，因此你将其中一些 pod 标记为 `env = prod`，然后运行 `kubectl get pods` 命令。

```
$ kubectl get pods my-nginx --label env = prod
```

或者，你甚至可以使用此处展示的新命令：

```
kubectl label pods my-nginx env = prod
```

你可以在创建 pod 时添加标签。

```
$ kubectl run my-nginx --image nginx --label "usage=web-server"
```

同样值得注意的是，标签也可以使用声明式语法来指定。

```
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  labels:
    env: prod
    usage: web-server
spec:
  containers:
  - name: my-nginx
    image: nginx:latest
```

要使用 `kubectl` 列出标签，请使用：

```
$ kubectl get Pods --show-labels -o wide
```

输出将如下所示：

```
$ kubectl get po --show-labels
NAME        READY    STATUS   RESTARTS  AGE               LABELS
aws-book    1/1      Running  0         16 m        env = prod
devops-pod  1/1      Running  0          2 m              usage = test
```

更新标签的方法如下：

```
kubectl label --overwrite pods my-nginx status=unhealthy
```

想象一下，你想通过向 pod 的 YAML 中添加节点选择器来将一个新 pod 启动到特定节点，如下所示：

```
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
spec:
  nodeSelector: 
  containers:
  - image: Nginx
    name: my-nginx
```

注解是 Kubernetes 使用的另一种信息形式。由于标签和注解都由一个键和一个值组成，它们有许多相似之处。

注解被用于替代字段。当必要的 API 变更变得明显并得到 Kubernetes 开发者的一致同意后，新的标签会被创建，相关的注解会被弃用。

为每个 pod 或 API 项添加描述是使用注解的一个好方法，因为这允许所有集群用户能快速查找有关特定 pod 或 API 对象的信息。

然而，注解不如标签有用。标签用于对项目进行分类并在它们之间建立联系。
```

另一方面，注解提供关于其定义所在资源的背景数据。

与标签类似，注解是键/值映射。

```
"metadata": {
  "annotations": {
    "key1" : "value1",
    "key2" : "value2"
  }
}
```

以下是在 Kubernetes 内使用声明式语法使用注解的方法：

```
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubernetes.io/created by: |
      {"kind": "SerializedReference", "apiVersion": "v1",
      "reference" :{ "kind": "ReplicationController", "namespace": "default",...
```

或者，你也可以像下面这个例子一样使用它们：

```
apiVersion: v1
kind: Pod
metadata:
  name: annotations-usage
  annotations:
    image: "https://registry.Gitlab.com/"
```

你将利用已知的关于标签选择器的知识，而不是指定每个要删除的 pod 的名称，这是标签的另一个好处。

```
$ kubectl delete po -l env=prod
pod "my-nginx" deleted
pod "app-1" deleted
```

好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例格式，将给定的英文文本翻译成中文。

### 命名空间

命名空间（图 10-22）允许你将集群的资源划分为易于管理的块。资源名称在命名空间内必须是唯一的，但在不同命名空间之间可以重复；我会将这个对象与数据库中的表空间进行比较。

![](img/527969_1_En_10_Fig22_HTML.jpg)

一个包含工作节点的 EKS 集群示意图。该节点包含一个拥有 4 个 Pod 的 `default` 命名空间、一个拥有 2 个 Pod 的 `aws-book` 命名空间，以及一个拥有 3 个 Pod 的 `prod` 命名空间。

**图 10-22** Kubernetes 中的命名空间

使用多个命名空间可以将大型系统划分为更易管理的块。它们还可以在不同的环境（例如生产、开发和 QA）中分配资源。

资源名称仅需在给定的命名空间内唯一。在不同命名空间中，可以使用相同的资源名称。许多不同的资源都有自己的命名空间；但也存在一些例外情况。

节点是一种可以在系统任何地方使用的资源，不与任何特定的命名空间关联。

以下是检查集群中当前命名空间的方法：

```
$ kubectl get ns #或 namespaces
NAME          LABELS    STATUS    AGE
default           Active    1 h
kube-public       Active    1 h
kube-system       Active    1 h
```

默认情况下，`kubectl` 仅显示位于 `default` 命名空间中的项目。列表中还显示了 `kube-public` 和 `kube-system` 命名空间的存在。让我们检查一下 `kube-system` 命名空间中的 Pod。

```
$ kubectl get po --namespace kube-system
NAME                                 READY     STATUS    RESTARTS   AGE
fluentd-cloud-kubia                  1/1       Running   0          1 h
kube-dns-v9-udsa                     1/4       Running   0          1 h
lb-controller-v1                     2/2       Running   92         1 h
```

由于命名空间只是另一个 Kubernetes 对象，因此可以通过 YAML 文件将其创建到 Kubernetes 中。因此，让我们看看这个过程。

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: aws-book
```

要应用上面的 YAML，请使用以下命令：

```
$ kubectl create -f aws-book-ns.yaml
```

除了手动编写 YAML 文件，您还可以使用专门的 `kubectl create namespace` 命令。在 YAML 中编写命名空间清单需要您多加注意，通常，我倾向于先学习复杂的方法，然后再使用简单的方法，这样您就能同时了解这两种方式。

```
$ kubectl create namespace aws-book
namespace "aws-book" created
```

向之前创建的命名空间添加对象可以通过不同的方式完成，要么使用 YAML，要么在使用 `kubectl create` 命令创建资源时指定命名空间，以便在您已建立的命名空间中创建资源。

```
$ kubectl create -f My-Nginx.yaml -n aws-book
pod "My-Nginx" created
```

如果不再需要该命名空间及其关联的 Pod，可以安全地删除它们。可以使用以下命令删除整个命名空间（Pod 将被自动删除）：

```
$ kubectl delete ns aws-book
namespace "aws-book" deleted
```

要删除当前命名空间中的所有内容，包括 Pod 和服务，请使用以下命令。我不建议使用此命令，尤其是在您不确定这些 Pod 是否正在使用时。

```
$ kubectl delete all --all
pod "my-nginx" deleted
service "my-nginx-svc" deleted
```

### 任务

Kubernetes API 通过另一个资源对象向用户提供任务。简而言之，一个任务会启动几个 Pod 来执行您提供的指令。

一个任务可以启动多个 Pod，每个 Pod 都会重复执行，直到达到某个阈值。任务会记录有多少个 Pod 已成功完成。

当完成指定次数的迭代后，任务被视为已完成。当删除任务时，关联的 Pod 也会被移除。当任务被挂起时，任何正在运行的 Pod 都将被终止，直到任务重新启动为止。

一个主要的用例是创建一个单一的任务对象，以一致地执行一个单一的 Pod 直到完成。如果第一个 Pod 失败或移除，`Job` 对象将启动一个新的 Pod。

以下列出了使用 Kubernetes 任务的一些常见场景：

-   创建数据库副本以进行安全保存

-   通过电子邮件表示某人的兴趣

-   从队列中移除消息

由于创建任务所涉及的设置具有潜在的复杂性，本节将重点介绍声明式语法。以下是一个 Kubernetes YAML 任务创建示例：

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

此任务将根据 `busybox` Docker 镜像生成一个 Pod，并且会执行 `echo Hello World` 命令。

`restartPolicy` 选项设置为 `Never`，这告诉 Kubernetes 在 Pod 或容器失败时不重新启动。如果当前 Pod 丢失，将启动一个新的 Pod。

`restartPolicy` 参数有两个选项：

-   `Never`

-   `OnFailure`

如果将其设置为 `Never`，任务将永远不会尝试重新启动 Pod，此选项在尝试进行故障排除时非常有用；否则，每次 Pod 尝试启动时，日志都会不断更新。

通过运行以下命令检查日志：

```
$ kubectl logs
```

任务有五个选项；我们需要讨论它们，以便您了解任务的强大之处以及如何发挥作用。

-   `backoffLimit`

-   `completions`

-   `parallelism`

-   `activeDeadlineSeconds`

-   `ttlSecondsAfterFinished`

#### backoffLimit

在启动失败后，如果 Kubernetes 任务放任不管六分钟，它将自动尝试重新启动失败的 Pod 六次。通过调整 `backoffLimit` 设置，您可以改变此限制。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  backoffLimit: 4
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

#### completions

此选项将让 Kubernetes 知道，即使在任务完成之后，您需要运行该任务的次数。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  completions: 5
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

上面的代码将为每个任务创建五个不同的 Pod，这些 Pod 将等待任务完成，然后重新运行新任务，这引出了下一个参数。

#### parallelism

使用 `completions` 特性可以确保 Pod 按顺序构建。`parallelism` 开关可用于强制进行并行处理。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  parallelism: 5
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

#### activeDeadlineSeconds

如果您愿意，可以设置 Pod 在特定时间长度后过期。当任务的目的是消耗队列时，这可能非常有用，并且该值应以秒为单位。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  backoffLimit: 4
  activeDeadlineSeconds: 120
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

#### `ttlSecondsAfterFinished`

即使你的任务已经完成，如果你以后需要重新运行它，Kubernetes 也会将其保留。这是因为即使在项目完成后数年，其日志仍值得阅读。

可以使用此参数以自动化方式从系统中移除任务和 Pod。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-world-job-example
spec:
  ttlSecondsAfterFinished: 60
  template:
    metadata:
      name: hello-world-job-example
    spec:
      restartPolicy: Never
      containers:
        - name: hello-world-example
          image: busybox
          command: ["/bin/sh", "-c"]
          args: ["echo 'Hello world'"]
```

现在，你可以像往常一样使用 `kubectl` 命令删除任务。

```bash
$ kubectl delete jobs hello-world-job-example
```

不过，如果你想要删除任务但保留任务创建的 Pod，该怎么办？请使用以下命令：

```bash
$ kubectl delete jobs hello-world-job-example --cascade=false
```

### Kubernetes 与 CronJob

如果你是 Linux 用户，你应该了解 crontab 是什么，但如果你使用 Windows，容我解释一下。

Linux 中的计划任务可以通过 cron 作业执行。通过使用 cron 作业，你可以对服务器进行编程，使其自动运行一系列命令或脚本，例如备份或服务器检查脚本。

然而，为什么需要在 Kubernetes 中使用 cron 作业呢？

*   某些数据库可以运行在 Kubernetes 上，因此你可能需要创建备份。
*   你可以清除缓存数据。
*   你可以在凌晨 3 点向团队发送报告邮件。

现在，让我们在 Kubernetes 上创建一个 cron tab。

一个 cron 表达式通常包含五个部分，每个部分由空格分隔。这些数字从左到右的含义如下：

*   分钟
*   小时
*   月份中的日子
*   月份
*   星期中的日子

以下是其语法：

以下是 cronjob 的一些示例：

*   安排 cron 每天凌晨 3 点执行。
*   安排 cron 每分钟执行一次。

```bash
0 2 * * * /bin/sh backup.sh
```

```bash
* * * * * * /scripts/script.sh
```

你可以在 [`https://crontab.guru/examples.html`](https://crontab.guru/examples.html) 上查看更多示例来了解 cron 作业是如何工作的。

现在在 Kubernetes 内创建你的第一个 cronjob；使用声明式语法会使这更容易。

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-world-cronjob
spec:
  schedule: "* * * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello-world
              image: busybox:1.28
              command: # 或者你可以使用这种格式 command: ["/bin/sh", "-c"]
                - /bin/sh
                - -c
                - date; echo Hello world # 或者你可以使用这种格式 args: ["echo 'Hello world'"]
          restartPolicy: Never
```

如同其他资源一样，可以使用 `kubectl delete` 命令从 Kubernetes 中移除 cronjob。

```bash
$ kubectl delete -f <path-to-your-yaml/name-of-the-yaml.yaml>
cronjob/hello-world-cronjob deleted
```

### Kubernetes 技巧与窍门

Kubernetes 的主要优势在于，它可以接收一个容器列表，然后在后台维护它们的有状态执行，并将它们分布在整个集群中。为此，你必须创建一个 Pod 资源，并让 Kubernetes 分配一个工作节点来运行 Pod 内的容器。

但是，如果容器死掉了会发生什么？

运行在节点上的 Kubelet，一旦 Pod 被调度到该节点上运行，就会立即开始运行 Pod 的容器，并且只要 Pod 存在，它就会持续保持这些容器的运行。如果容器的主进程意外终止，Kubelet 会重启该容器。

即使你的应用有时因问题而崩溃，在 Kubernetes 上运行它也会立即重启，使其具备自我修复的能力，而无需你进行任何额外的代码更改。

### 存活探针

通过使用存活探针，Kubernetes 可以判断一个容器是否仍在正常运行。每个 Pod 容器的规范都可能包含一个存活探针。一旦探针失败，Kubernetes 将重启该容器并再次尝试。

Kubernetes 可以检查容器的三种方法如下：

*   TCP 套接字探针：尝试与容器的指定端口建立 TCP 连接。

*   HTTP GET 探针：向容器的 IP 地址以及你选择的端口和路由发送 HTTP GET 请求；如果诊断返回的状态码在 200 到 399 之间，则表示成功。

*   Exec 探针：在容器内运行任意命令，并检查其结果退出状态码。

让我们来看一个 HTTP 探针及其使用示例；我将使用一个名为`luksa/kubia-unhealthy`的 Docker 镜像来查看不健康的探针是什么样子。

该 Docker 镜像位于：[`https://hub.docker.com/r/luksa/kubia-unhealthy`](https://hub.docker.com/r/luksa/kubia-unhealthy)。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-http-example
spec:
  containers:
    - image: luksa/kubia-unhealthy
      name: liveness-http-example
      livenessProbe:
        httpGet:
          path: /
          port: 8080
```

这个镜像基于一个损坏的应用，将作为路径和端口的负载均衡健康检查。

```
$ kubectl get po liveness-http-example
NAME                  READY     STATUS    RESTARTS   AGE
liveness-http-example 1/1       Running   2          5 m
```

`RESTARTS`列显示该 Pod 的容器已重启过一次。

存活探针所花费的时间和计算资源应该尽可能少。探针运行频繁，并且默认情况下有 1 秒的超时限制。如果你为容器配备了一个旨在处理繁重任务的探针，应预期到容器速度会显著下降。

### 副本控制器

一种名为 `replication controller` 的 Kubernetes 资源可确保其 Pod 持续运行；`replication controller` 会检测缺失的 Pod，并在 Pod 因任何原因丢失时生成一个新的 Pod。

图 10-23 显示了当某个节点被从集群中移除或 Pod 被强制从节点上移除时的情况。

![图 10-23 Kubernetes `replication controller` 的工作原理](img/527969_1_En_10_Fig23_HTML.jpg)

一张示意图。包含节点 1（上有 Pod 1、Pod 2 和使用副本控制器创建的 Pod 3）和节点 2（上有 Pod 4 和 Pod 5）的集群，指向一个移除了节点 1 的新集群，而节点 2 上现在有 Pod 4、Pod 5 以及使用副本控制器创建的 Pod 3。

节点 #1 故障导致三个 Pod 宕机。Pod 1 和 Pod 2 不受管理，因为它们是在没有 `replication controller` 的情况下生成的，而 Pod 3 受其管理。

当节点发生故障时，`replication controller` 会立刻启动一个替代 Pod（Pod 3）来取代它的位置，但 Pod 1 和 Pod 2 会被不可恢复地删除。

`replication controller` 会密切监视活跃 Pod 的数量，以确保特定类型的 Pod 目标数量始终得到满足。

如果活跃 Pod 数量不足，它会复制一个现有 Pod。如果运行中的副本过多，它会关闭多余的 Pod。

以下是 `replication controller` 的三个组成部分：

-   `replication controller` 的作用域选择器使用标签选择器来限定其管理的 Pod 范围。

-   副本数定义了 Pod 系统应处于活跃状态的实例数量。

-   Pod 模板用于创建新的 Pod。

图 10-24 展示了 `replication controller` 的这三个部分。

![图 10-24 `replication controller` 的三个组成部分](img/527969_1_En_10_Fig24_HTML.jpg)

一张示意图列出了 `replication controller` 的组成部分。这些部分包括：Pod 副本数等于 3、Pod 模板 `template n g i n x` 以及标签选择器 `app equals a w s dash book`。

与 Kubernetes 中的许多事物一样，`replication controller` 是一个看似基础的概念，却能提供或实现强大的功能。

-   每当 Pod 消失时，它都会通过生成新 Pod 来确保 Pod 持续运行。

-   当集群中的节点发生故障时，其上的 Pod 副本会自动在其他节点上复制。

-   支持 Pod 的水平扩展。

以下是在此清单中定义的 `replication controller`，它使用三个 Pod 的副本，并将测试选择器：

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: replication-example
spec:
  replicas: 3
  selector:
    app: Test
  template:
    metadata:
      labels:
        app: Test
    spec:
      containers:
      - name: replication-example
        image: luksa/kubia
        ports:
        - containerPort: 8080
```

以下是使用 `kubectl get` 命令查看副本控制器的可用数据：

```
$ kubectl get rc
NAME                 DESIRED   CURRENT   READY     AGE
replication-example  3         3         2         3 m
```

上述示例中副本数为三个 Pod；如果你想更改或编辑副本数，可以编辑 YAML 文件，或运行以下命令：

```
kubectl scale rc replication-example  --replicas=10
```

不过，如果你想缩减副本，可以运行以下命令：

```
kubectl scale rc replication-example  --replicas=3
```

### 副本集

`replica set` 在功能上与 `replication controller` 相同，不同之处在于其 Pod 选择器更加精细，而 `replication controller` 的标签选择器仅将匹配的 Pod 限制为具有给定标签的 Pod。请参见图 10-25。

![图 10-25 副本集及其工作原理](img/527969_1_En_10_Fig25_HTML.jpg)

一张示意图，包含副本数 4、`template N g i n x`，指向三个 Pod。

`replica set` 还可以用于查找具有相同标签集但值不同的 Pod；单个 `replication controller` 无法匹配标记有例如 `env=prod` 和 `usage=test` 等标签的 Pod。

现在你的 `replication controller` 已经生成并废弃了几个 Pod，你将建立一个 `replica set`，来看看这些 Pod 如何被纳入一个更大的组中。

查看以下示例，该示例向你展示了如何使用 `replica set`；这里使用了更直接的 `matchLabels` 选择器，它与 `replication controller` 使用的选择器类似。

```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replication-example
spec:
  replicas: 3
  selector:
    matchLabels:
      app: Test
  template:
    metadata:
      labels:
        app: Test
    spec:
      containers:
        - name: replication-example
          image: luksa/kubia
```

### DaemonSet

当你希望在 Kubernetes 集群中的任何位置运行特定数量的 Pod 时，必须使用 `replication controllers` 和 `replica sets`。另一方面，在某些情况下，你可能希望在每个集群节点上都运行一个 Pod。

图 10-26 显示了 DaemonSet 与 ReplicaSet 工作方式的区别；DaemonSet 确保每个容器的一个 Pod 将在工作节点上运行。

如果你有三个工作节点，那么 DaemonSet 将确保该 Pod 会在三个节点上都运行。

另一方面，`replica set` 会在任意工作节点上复制 Pod。

![](img/527969_1_En_10_Fig26_HTML.jpg)

一张示意图，包含 4 个节点的容器：节点 1 有 3 个 Pod，节点 2 有 2 个，节点 3 有 1 个，节点 4 有 2 个 Pod。DaemonSet 连接到每个节点中的一个 Pod，而 ReplicaSet 连接到其余的 Pod。

图 10-26

DaemonSet 与 ReplicaSet 的对比

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: daemon-example
spec:
  selector:
    matchLabels:
      name: daemon-example
  template:
    metadata:
      labels:
        name: daemon-example
    spec:
      containers:
        - image: nginx
          name: daemon-example
```

你可以像这样检查 DaemonSet：

```
$ kubectl get ds
NAME           DESIRED CURRENT READY UP-TO-DATE AVAILABLE
daemon-example 0        0        0      0           0
```

### 日志

与其他技术工具一样，Kubernetes 也有自己的日志，允许你进行调试和故障排查。

`kubectl logs` 命令可以从容器中获取应用程序日志，并且可以流式传输特定 Pod 中特定容器的 `stdout` 属性。

要访问特定容器（就像我们使用 `kubectl exec` 时那样），你需要知道单个容器的名称以及 Pod 的名称。

```
kubectl logs 
```

在 Pod `nginx` 控制台中，如果你想从日志中获取最新的输出行，可以使用 `--tail` 选项。

```
kubectl logs --tail=20 
```

使用以下命令查看 Pod `nginx` 在过去一小时内生成的所有日志：

```
kubectl logs --since=1 h 
```

#### 卷

创建 Pod 时，你可以构建卷并将其连接到 Pod 内的容器。卷的生命周期与 Pod 绑定。

卷本质上是一种与 Pod 生命周期绑定的存储。使用 Pod 创建的卷在 Pod 从系统中移除时将被一并删除。

你可以将卷视为一种在同一个 Pod 内运行的容器之间共享目录和文件的绝佳方法。然而，它们并不仅限于此用例，这并非始终成立。这是因为卷并不局限于这一用例。

当 Docker 首次引入卷的概念时，它包含的不止是共享文件夹和可挂载的容器。此外，Kubernetes 卷功能就是围绕此概念设计的，并使用卷来代替共享目录。

在 Kubernetes 中，你需要了解不同类型的卷。

- `emptyDir` 卷
- 持久卷
- 临时卷
- `hostPath` 卷
- `ConfigMap`

##### `emptyDir`

第一个示例将是一个空卷。

`emptyDir` 卷类型是最常用的。你可以将其挂载到 Pod 中每个正在执行的容器所在的位置。顾名思义，它只是一个创建 Pod 时初始化的空目录。

以下部分将演示如何创建一个 Pod 来启动两个容器。这两个容器将是一个 Nginx 容器和一个 Busybox 容器。

为了让 Busybox 容器停止执行其任务，我将干预它在进程开始时执行的命令。

通过这种方式，我们将能够使其作为一个长时间运行的进程无限持续下去，并且我们将能够执行进一步的命令来验证我们的 `emptyDir` 是否已正确初始化。

`emptyDir` 是每当 Pod 尝试运行时生成的卷类型，并且当 Pod 开始运行时，它会存在于一个 `emptyDir` 中，该目录可用于临时存储。如果我们删除 Pod，`emptyDir` 中的数据也将被永久删除。

```
apiVersion: v1
kind: Pod
metadata:
  name: myvolumes-example
spec:
  containers:
    - image: alpine
      imagePullPolicy: IfNotPresent
      name: myvolumes-container
      command: ['sh', '-c', 'echo The Bench Container 1 is Running ; sleep 3600']
      volumeMounts:
        - mountPath: /aws-book
          name: example-volume
  volumes:
    - name: example-volume
      emptyDir: {}
```

我们定义了一个名为 `example-volume` 的空目录卷。末尾放置的花括号表示我们没有为 `emptyDir` 提供任何更多信息。

`emptyDir` 的要求使其能够被 Pod 内包含的所有容器访问。

Pod 在创建时是空的，但容器可以在 `emptyDir` 卷中读取和写入相同的文件，这样每个容器都可以将其挂载在不同的路径上。

`emptyDir` 可用作基于磁盘的合并排序的临时空间、每次崩溃的检查点以及网站获取管理内容的文件。

##### `awsElasticBlockStore`

这种卷类型已被描述过，但仍可使用；从名称可以看出，它与 AWS 相关。Amazon AWS 有一种名为弹性块存储（EBS）的存储，可以附加到 EC2 实例。

当 Pod 挂载 AWS EBS 卷时，即使卸载后，EBS 卷仍然存在，这与 `emptyDir` 不同，`emptyDir` 在 Pod 被移除时会被销毁。

要在 Kubernetes 中使用 EBS，请使用以下配置：

```
apiVersion: v1
kind: Pod
metadata:
  name: test-ebs
spec:
  containers:
    - image: Nginx
      name: test container
      volumeMounts:
        - mountPath: /test-ebs
          name: test volume
  volumes:
    - name: test volume
      # You must create the EBS before use it here.
      awsElasticBlockStore:
        volumeID: ""
        fsType: ext3
```

##### 持久卷（Persistent Volumes）

持久卷是集群内的一种存储，它由管理员配置后，通过存储类静态或动态地提供。它是集群内的一种资源，就像节点是集群内的资源一样。

另一个概念称为持久卷声明（`PersistentVolumeClaim`，`PVC`），它类似于对该存储的请求；将这个概念与 Pod 进行比较：当你部署 Pod 时，你正在消耗该节点的资源，并编写 YAML 来完成 PVC 的工作，就像 Pod 一样。

通常，出于不同原因你会使用 PV。

- 有时你需要一个卷来确保日志保存在那里。
- 数据库存储和数据始终是必不可少的；备份需要一个卷来确保它会被保存并且可以在任何时候恢复。
- 在集群被销毁后保留文件。

以下示例将创建一个 PV。

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: example-pv
spec:
  accessModes:
    - ReadOnlyMany #you can change this
  capacity:
    storage: 10Gi
  storageClassName: standard
  volumeMode: Filesystem
```

以下是不同的访问模式：

- `ReadWriteOnce`：即使使用 `ReadWriteOnce` 访问模式，也可以使运行在同一节点上的多个 Pod 访问磁盘；你可以使用 `ReadWriteOnce`。

*   `ReadOnlyMany`：多个 Pod 可以以只读模式挂载磁盘，简称 `ROX`。

*   `ReadWriteMany`：此模式可以被不同节点挂载为读写模式，简称 `RWX`。

*   `ReadWriteOncePod`：这是 K8S 1.22 中的新特性，可以为在单个节点上运行的单个 Pod 授予读写访问权限，简称 `RWOP`。

对于卷模式，我们也有两个不同的选项：

*   *文件系统*：一个卷将被挂载到 Pod 中，使其作为每个 Pod 文件系统中的一个目录出现。

*   *块*：这是一个作为原始块存储设备的卷，它没有预先配置的文件系统。

创建 `PV` 后，你需要将其链接到 Pod；为此，我们需要创建持久卷声明（`PVC`）。

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: example-pvc
spec:
storageClassName: ""
volumeName: example-pv
```

这将链接 `PV` 和 Pod，并允许 Pod 访问该存储。

然而，这被认为是一个静态 `PVC`，原因是我们没有将存储类名留空。要使其动态化，进行控制并将其变得更易用，请使用以下配置：

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: example-pvc
spec:
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 10Gi
storageClassName: standard
```

下一步是创建一个 Pod 清单，使其能够使用持久卷，如下所示：

```
apiVersion: v1
kind: Pod
metadata:
name: my-nginx
spec:
containers:
- name: my-nginx
image: nginx:latest
volumeMounts:
- mountPath:/Nginx-mount
name: pv
volumes:
- name: pv
persistentVolumeClaim:
claimName: example-pvc
```

像任何其他 Kubernetes 资源一样，这可以通过`kubectl`进行管理，这意味着可以列出持久卷。

```
$ kubectl get pv
```

同样，你可以使用以下命令检查所有持久卷声明：

```
$ kubectl get pvc
```

卷或声明的`Pending`状态表明存储类尚未完成为该卷提供空间。要排查并了解发生了什么情况，你必须运行以下命令：

```
$ kubectl describe pvc example-pvc
```

#### ConfigMaps

一个`ConfigMap`可以作为 API 对象来组织非敏感信息，例如设置。Pod 可以通过多种方式使用`ConfigMap`：作为环境变量、命令行参数或卷中的配置文件。

`ConfigMap`和`Secret`都可以作为卷挂载。当`ConfigMap`作为卷挂载时，它存储在给定目录中的所有值都可以注入到运行中的容器中。如果你在`ConfigMap`中有配置文件，这个功能可以让替换配置目录变得轻而易举。

列出集群中的`ConfigMap`非常简单。

```
$ kubectl get configmap #, or you can use cm
```

有两种方式生成`ConfigMap`：声明式或命令式。类似于我们使用命令行创建 Pod 的方式，声明式技术包括编写 YAML 文件，然后将其应用到集群以构建资源。现状保持不变。

```
$ kubectl create configmap configmap-example
configmap/configmap-example created
```

上面的命令将创建一个空的`ConfigMap`；让我们使用声明式方法。

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: configmap-example
```

拥有一个空的`ConfigMap`毫无意义；在这个示例`ConfigMap`中，有些键具有单值，而有些键的值则类似于配置格式片段。

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: example-configmap
data:
  color: "black"
  version: "1.5"
  environment: "prod"
```

在 YAML 格式中，可以通过使用`|`字符分隔多行。在我们的声明文件中，我们使用以下语法：

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: example-configmap
data:
  color: "blue"
  configfile.txt: |
    However, another example in this book
```

然而，在 Pod 中使用`ConfigMap`有两种不同的方式。

*   `ConfigMap`中的所有值可以注入到环境中。

*   使用一个或多个`ConfigMap`中的参数设置环境变量的值，每个`ConfigMap`可以包含单个值。

第一种方法提供了更大的灵活性，但随着时间的推移，维护和保持结构可能更具挑战性。

第二种方法适用于在部署前为每个 Pod 规范或应用程序拥有单独的`ConfigMap`的情况。

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-example-with-configmap
spec:
  containers:
  - name: nginx-example-with-configmap
    image: nginx:latest
    env:
    - name: COLOR
      valueFrom:
        configMapKeyRef:
          name: example-configmap
          key: color
```

然而，`ConfigMap`有什么用，它的意义是什么？它允许你将变量与 Pod 一起加载。

要理解使用`ConfigMap`的意义，请运行以下命令：

```
$ kubectl exec Pods/nginx-example-with-configmap -- env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=nginx-example-with-configmap
COLOR=black
KUBERNETES_PORT_443_TCP_PROTO=tcp
KUBERNETES_PORT_443_TCP_PORT=443
KUBERNETES_PORT_443_TCP_ADDR=192.168.0.1
KUBERNETES_SERVICE_HOST=1192.168.0.1
KUBERNETES_SERVICE_PORT=443
KUBERNETES_SERVICE_PORT_HTTPS=443
KUBERNETES_PORT=tcp://192.168.0.1:443
KUBERNETES_PORT_443_TCP=tcp://192.168.0.1:443
NGINX_VERSION=1.22.1
NJS_VERSION=0.4.3
PKG_RELEASE=1~buster
HOME=/root
```

由于`ConfigMap`被视为一种卷类型，我们如何将其用作卷甚至挂载它？

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-with-configmap
spec:
  volumes:
  - name: configuration-volume
    configMap:
      name: example-configmap
  containers:
  - name: nginx-with-configmap
    image: nginx:latest
    volumeMounts:
    - name: configmap-volume # you need to configure the volume to match this name
      mountPath: /opt/configmap
```

如果你想双重确认该目录是否已挂载到容器中，可以输入`ls`查看结果。

```
$ kubectl exec Pods/nginx-with-configmap -- ls /opt/configmap
color
testfile.txt
book.txt
```

#### Kubernetes Secrets

前面，我们介绍了`ConfigMap`以及如何使用它来保存非敏感数据，但如何保护密码和敏感信息呢？Kubernetes 中另一个对象叫做`Secret`。

配置 Kubernetes 应用程序是通过`Secret`对象完成的。`ConfigMap`和`Secret`目的相同，因此它们彼此兼容。

`ConfigMap`旨在存储非敏感配置数据，而`Secret`旨在存储敏感数据，例如密码、令牌和密钥 API 密钥。除此之外，`Secret`和`ConfigMap`的功能相同。

`kubectl get`命令可以像列出其他任何 Kubernetes 资源一样列出 Secret。

```
$ kubectl get secret
```

与`ConfigMap`一样，你的 Secret 的哈希参数可以在数据列中看到，并且支持创建 Secret 的命令式和声明式技术。两种创建 Secret 的方法是都支持的。

你可以使用以下命令创建 Secret：

```
kubectl create secret generic app-secret --from-literal=username=aws --from-literal=password=book
```

此外，你可以从文件创建 Secret；如果该文件已包含值，你可以像之前`ConfigMap`一样操作，并创建一个`Secret`。

假设我们已经有一个名为`sensitive-info.txt`的文件。

```
$ kubectl create secret generic app-password --from-file=./sensitive-info.txt
```

注意

你的 Shell 会将特殊字符（如`$`、`*`、`=`和`!`）解释为命令；因此，你必须在输入它们之前使用转义字符。

这与以下示例相同：

```
kubectl create secret generic prod-db-secret --from-literal=username=aws --from-literal=password= 'BC$pS$2/8wpyXEH8'
```

此外，可以使用 YAML 文件进行声明式创建 Secret；你需要多执行一步，将你的 Secret 参数转换为 Base64 字符串。如果我们硬编码 Secret 值到 YAML 文件中，这会带来安全风险，因为这些值本应是保密的。

```
$ echo 'awsdevopsbyosama' | base64
YXdzZGV2b3BzYnlvc2FtYQ==
```

编码密码后，你可以根据以下内容编写 YAML：

```
apiVersion: v1
kind: Secret
metadata:
  name: app-password
type: Opaque
data:
  app_password: YXdzZGV2b3BzYnlvc2FtYQ==
```

如果我们像之前对`ConfigMap`那样将 Secret 作为变量插入呢？作为测试，我想将一个变量注入到 Nginx Pod 中，该 Pod 将包含密码。

```
apiVersion: v1
metadata:
  name: nginx-example
  namespace: aws-book
spec:
  containers:
  - name: nginx-example
    image: nginx:latest
    env:
    - name: APP-PASSWORD # set the name of the variable here
      valueFrom:
        secretKeyRef:
          name: app-secret  # Name of secret object we created earlier.
          key: username # Name of key we created earlier
```

当你从 Pod 读取 Secret 时，另一个你应该熟悉的示例是`envFrom` YAML 键；它读取`Secret`中的所有值，并一次性将它们作为环境变量注入到 Pod 中。

```
apiVersion: v1
metadata:
  name: nginx-example
  namespace: aws-book
spec:
  containers:
  - name: nginx-example
    image: nginx:latest
    envFrom:
    - secretRef:
        name: app-secret # Name of the secret
```

因为`ConfigMap`和`Secret`协同工作，你可以像前面的示例一样将 Secret 作为卷挂载。

```
apiVersion: v1
metadata:
  name: nginx-example
  namespace: aws-book
spec:
  containers:
  - name: nginx-example
    image: nginx:latest
    volumeMounts:
    - name: volume-example-with-secrets # Name of the volume you choose.
      mountPath: /opt/test
  volumes:
  - name: volume-example-with-secrets # Name of the volume
    secret:
      secretName: app-secret # name of the secret
```

### 服务

Kubernetes 服务是一种资源，您可以创建它来为提供相同服务的一组 Pod 提供单一、一致的访问点。只要服务在运行，每个服务都有一个固定的 IP 地址和端口号，不会改变。

服务定义易于创建，如下所示：

```
apiVersion: v1
kind: Service
metadata:
  name: serivces-definition
spec:
  selector:
    app.kubernetes.io/name: prod
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

客户端可以连接到该 IP 地址和端口，连接随后会被路由到支持该服务的一个 Pod。以这种方式，服务的客户端不必了解提供服务的各个 Pod 的位置，这使得这些 Pod 可以在集群内的任何位置随时迁移。

我们有四种不同类型的 Kubernetes 服务。

![](img/527969_1_En_10_Fig27_HTML.jpg)

该图描绘了流量通过服务集群 IP 连接，并在一个 Kubernetes 块中被分流到三个 Pod。

**图 10-27** ClusterIP 服务及其工作原理

1.  **ClusterIP**

    *   这被认为是默认服务，也是最常见的服务。

    *   该服务无法从外部访问。

    *   Kubernetes 会为该服务分配一个内部 IP 地址。

    *   我们可以用它来在集群内运行的不同服务之间进行通信。例如，考虑应用程序前端和后端组件之间的通信。

图 10-27 展示了 ClusterIP 的工作原理，流量将是内部的。

以下是配置 ClusterIP 服务的方法：

```
kind: Service
metadata:
  name: clusterip-example
spec:
  type: ClusterIP
  clusterIP: 192.168.0.1
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

![](img/527969_1_En_10_Fig28_HTML.jpg)

该图描绘了流量通过外部经 2 个节点端口（端口 3000）连接，并在一个 Kubernetes 块中通过 SVC 分流到三个 Pod。

**图 10-28** NodePort 服务及其工作原理

1.  **NodePort**

    *   这允许服务对外暴露。

    *   NodePort 的端口范围应在 30000–32767 的特定范围内。

    *   提供从外部世界到您的服务的连接。

    *   使用 NodePort 时，您可以灵活地构建自己的负载均衡解决方案。

图 10-28 展示了 NodePort 的工作原理，流量将是外部的。

以下是节点端口配置示例：

```
apiVersion: v1
kind: Service
metadata:
  name: nodeport-example
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30000 # 30000-32767, 可选字段
```

![](img/527969_1_En_10_Fig29_HTML.jpg)

该图描绘了来自外部的负载均衡器通过 SVC 进行连接，并在一个 Kubernetes 块中被分流到三个 Pod。

**图 10-29** `LoadBalancer` 及其工作原理

1.  **`LoadBalancer`**

    *   这被认为是负载均衡的扩展。

    *   每个云提供商，例如 Amazon Web Services、Microsoft Azure、Google Cloud Platform 等，都有其原生的负载均衡器技术。

    *   后端 Pod 接收由外部负载均衡器路由的流量。云提供商决定负载均衡策略。

    *   一旦您创建了服务，`LoadBalancer` 服务将自动创建，无需人工干预。

    *   在云提供商提供的服务器上运行 Kubernetes 集群时，请使用这些服务。请参见图 10-29。

您可以通过以下方式配置 `LoadBalancer`：

```
apiVersion: v1
kind: Service
metadata:
  name: LoadBalancer
spec:
  type: LoadBalancer
  # clusterIP: 192.168.1.100
  loadBalancerIP: 192.168.1.1
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

您可以列出所有服务资源，如下所示：

```
$ kubectl get svc
```

可以使用 `ClusterIP`、`NodePort` 和 `LoadBalancer` 等工具从外部世界访问服务。Kubernetes 提供了多种网络替代方案，但它们存在的缺点是许多应用程序开发者寻求其他替代方案的重要原因。

既然我们提到了服务类型，我们不要忘记大多数公司最常用的那一种：`Ingress`。

为什么它如此受欢迎？首先，每个 `LoadBalancer` 服务都需要自己的带有公网 IP 地址的负载均衡器，但 `Ingress` 只需要一个，即使要提供对数百个服务的访问也是如此。`Ingress` 服务根据请求中提供的主机和路由，将来自客户端的 HTTP 请求转发到相应的服务。

请参见图 10-30。在网络栈的 HTTP 应用层运行的 `Ingress` 可以提供其他服务所没有的、基于 Cookie 的会话亲和性等好处。

![](img/527969_1_En_10_Fig30_HTML.jpg)

该图描绘了 `Ingress` 位于 `Service Osama Oracle dot com`、`Services example dot com` 和 `Services Apress dot com` 之间，连接到一组 9 个 Pod 和一个用户。

**图 10-30** `Ingress` 的工作原理

`Ingress` 控制器在 Kubernetes 和外部服务之间进行中介，隐藏了应用程序流量路由的复杂性。

适用于 Kubernetes 的 `Ingress` 控制器执行以下操作：

*   传入流量被负载均衡到 Kubernetes 集群内运行的 Pod。

*   对于需要与集群外部服务连接的服务，可以管理其在外部的出站流量。

*   监控 Kubernetes Pod，并在任何 Pod 被添加或从服务中移除时调整负载均衡规则。

许多 `Ingress` 控制器通常保留在 Kubernetes 集群内，随时待命以便按需选择和部署；以下是一些知名的 `Ingress` 控制器：

*   **`Traefik`**：`Traefik` 项目是一个开源的 Kubernetes `Ingress` 控制器，旨在使 Kubernetes 与第三方应用程序的集成更加容易。

*   **Amazon Application Load Balancers (ALB)**：这个广泛使用的 `Ingress` 控制器使用 AWS ALB 来处理传入的资源请求。

*   **`Nginx`**：该控制器使用 `Nginx` Web 服务器作为 `Ingress` 服务器。

以下是 `Ingress` 的一个示例，以及它如何同时转发到多个后端；您可以根据需要添加任意数量的路径部分。

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prod-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: instance
spec:
  tls:
    - hosts:
        - https://osamaoracle.com
      secretName: tls-secret
  rules:
    - host: https://osamaoracle.com
      http:
        paths:
          - path: /cloud
            pathType: Exact
            backend:
              service:
                name: cloud-book
                port:
                  number: 443
          - path: /devOps
            backend:
              service:
                name: DevOps-Apress
                port:
                  number: 443
```

如您所见，上面示例中的路径类型取值为 `Exact`，并且我们还有另外三种不同的选项，各有用途。

- **`Exact`**：用于查找具有完全相同路径（不区分大小写）的 URL。

- **`Prefix`**：匹配以 `/` 分隔的 URL 前缀。

- **`ImplementationSpecific`**：`IngressClass` 负责匹配这种路由。实现可以将其视为自己的路径类型，或将其视为与前缀路径类型和精确路径类型相同。

使用服务的方式因公司而异；是什么让您可以定义应用程序中您想要的内容以及如何将其暴露在网络上？

为了避免手动管理服务和负载均衡的麻烦，Kubernetes `Ingress` 提供了一种集中式资源。

### 部署

云原生应用部署通常需要以下类型的工作负载：

- **无状态**

顾名思义，无状态应用和服务不会保存任何可修改的客户端数据（状态），这些数据也无法用于后续操作或会话。

在容器化领域讨论无状态容器或 Pod 时，我们指的是它们不会持久化容器内运行应用的任何数据，也不会持久化任何关联卷中的数据。

举个例子：假设你的同一个应用有两个 Pod。第一个 Pod 将请求或访问记录存储在 JSON 文件中；第二个 Pod 是同一个应用，但它将接收到的访问或请求存储在数据库中。

我们可以称第一个 Pod 为无状态，因为它不依赖任何数据持久层；但第二个 Pod 是有状态的。

- **有状态**

如果容器和 Pod 内部保留了任何可变数据，我们称之为有状态；管理这类应用很复杂，需要特别小心，尤其是在进行发布、回滚和扩缩容时。

我们已经讨论了大多数 Kubernetes 对象，但问题是，如果需要更新 Pod 该怎么办？你需要做什么？这正是 Kubernetes 要解决的问题。

升级所有这些 Pod 有两种选择。具体如下：

- 必须终止旧 Pod 来为新 Pod 腾出空间。

- 启动新 Pod，并在新 Pod 就绪后删除旧 Pod。一种选择是一次性添加所有新 Pod，然后删除旧 Pod；另一种是逐步添加新 Pod 并逐步删除旧 Pod。

每种方法都有优缺点。如果选择第一种方案，你的应用可能会无法访问。

如果选择第二种方案，你的应用必须支持同时运行两个不同版本的应用。新版本的应用不应以导致与旧版本不兼容的方式更改数据存储的结构或数据。

部署（`Deployment`）可用于声明式地部署和更新应用，它取代了复制控制器（`Replication Controller`）或副本集（`Replica Set`）这些较低层次的概念。

较新的、更高级的副本集已经取代了旧的复制控制器；副本集也可以控制和监督 Pod。使用部署时，实际的 Pod 是由部署的副本集创建和管理的，而不是由部署直接管理；参见图 10-31。

![](img/527969_1_En_10_Fig31_HTML.jpg)

图示遵循以下模式：部署 -> 副本集 -> Pod。

**图 10-31** 使用副本集的部署

为什么在复制控制器或副本集之上再增加一个对象是个好主意呢？

- 通过使用部署，我们可以自动生成新的 Pod 和副本集。Kubernetes 可以根据定义文件中指定的参数来复制 Pod 和副本集。

- 使用部署，你可以用声明式语言定义 Pod 和副本集的预期配置。

- 如果集群在部署中的当前状态不稳定，可以借助部署将其恢复到先前的状态。

- 当需要额外容量时，部署很有用。它们有助于生成更多的 Pod 和副本集。通过向部署中添加不同的 Pod，你可以随着需求的增长自动增加 Pod 的工作负载。

以下是使用部署的好处：

- 容器化应用受益于部署，因为部署、更新和扩展这类应用的过程是完全自动化的。

- 由于 Pod 实例是在部署期间立即创建的，因此该过程通常比手动创建 Pod 更快且更不易出错。

在第 4 章中，我们讨论了部署类型及其每种类型；在这里，我们可以使用它们并控制如何将 Pod 部署到集群中。

部署定义与任何其他 Kubernetes 对象相同，可以按以下方式完成：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
  labels:
    app: nginx
spec:
  replicas: 1 # 你可以根据所需 Pod 数量进行更改。
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: my-nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

你可以使用标准的 `kubectl get deployment` 和 `kubectl describe deployment` 命令查看部署的详细信息；我们还需要了解部署中的另一个概念。

滚动更新是一种部署新软件的方法，它通过逐步升级底层基础设施来逐渐替换旧版本。

```bash
kubectl rollout undo deployment/my-nginx
```

你可以通过运行以下命令检查此回滚的状态：

```bash
$ kubectl rollout status deployment/my-nginx
deployment my-nginx 已成功回滚
```

输出类似如下：

```
等待回滚完成：3 个新副本中已有 2 个完成更新...
```

让我通过以下 YAML 来解释部署定义结构：

- `Replica`：这定义了需要使用模板选择器保持运行的 Pod 数量。

- `Selector`：可以使用带有这组指令的选择器来定位属于底层副本集的 Pod。

- `Template`：这设置了创建 Pod 的参数。元数据中的标签必须与我们的选择器兼容。

- `Strategy`：这阐明了升级到新 Pod 的计划；我们在第 4 章中讨论过此策略。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment-example
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
      environment: test
  minReadySeconds: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: nginx
        environment: test
    spec:
      containers:
      - name: nginx
        image: nginx:1.17
        ports:
        - containerPort: 80
```

## Kubernetes 与 Helm

将 Kubernetes 对象的 YAML 清单文件提供给他人，是让你的应用程序快速交到能在其集群上部署的人手中的最快捷方式，你可以在版本控制中共享这些 YAML 文件。

[`https://artifacthub.io/`](https://artifacthub.io/) 将为你提供所有可用的 Chart。

这种方法常被用作在 Kubernetes 上的容器中执行特定应用程序的示例。然而，以原始形式分发 YAML 清单存在若干缺点。

- YAML 模板中所有可能的字段都使用了硬编码值。你必须直接修改清单文件，才能更改 `ConfigMap` 对象的值或 `Service` 对象副本的数量。

- 每个应用程序可能都有独特的部署流程。不幸的是，对于作者应提供哪些 YAML 清单以及应部署哪些组件，没有统一的规定。

- 原本可能存在的依赖管理，实际上并不存在。

Helm 是用于 Kubernetes 服务和应用程序的首选包管理工具，在 Kubernetes 生态系统中可用。如果你使用过其他流行的包管理器（如 `APT` 或 `yum`），那么 Helm 的基本原理就很容易理解。

Helm 包含三个你需要理解的概念。

- *Chart*：这是通过 Helm 命令行界面进行安装的内容。部署应用程序到集群所需的每个 Kubernetes YAML 清单都存储在一个 Helm chart 中。

- *仓库*：这是一个存放 Helm chart 的地方，可供 chart 收集者和 chart 用户共享。你可以选择将其对公众开放或关闭。

- *发布版本*：这是一个已经部署到 Kubernetes 集群并正在为请求提供服务的 Helm chart。在使用 Helm CLI 时，你可以执行以下操作：安装和卸载 Helm。

总的来说，任何使用 Kubernetes 的人都熟悉 Helm，但 Helm 的用例是什么呢？

- 使用 Helm 可以更轻松地在 Kubernetes 上进行开发；如果你有多个 YAML 文件并希望加快部署过程，可以使用 Helm。

- 使用 Helm 可以确保软件正确更新。Helm 版本更新系统是独特的。

- 在 Helm 内更容易管理依赖；默认情况下，Helm 可以管理这个。

安装 Helm 很简单，可以在大多数操作系统上完成，但你可以参考 [`https://helm.sh/docs/`](https://helm.sh/docs/) 上的文档。

现在有一个 Helm 的本地安装脚本，可以自动下载并安装最新版本的 Helm。

你可以下载该脚本并在你的计算机上运行。在运行之前，你可以阅读文档以了解该应用程序的目的。

```bash
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$./get_helm.sh
```

将 Helm 添加到系统后，你可以通过运行以下命令来确认它是否正常工作：

```bash
helm version
```

输入此命令后，你将看到结果。

```bash
$ helm version
version.BuildInfo{Version:"v3.7.1", GitCommit:"1d11fcb5d3f3bf00dbe6fe31b8412839a96b3dc4", GitTreeState:"clean", GoVersion:"go1.16.9"}
```

默认情况下，Helm 中没有设置任何仓库；让我们尝试将第一个应用程序部署到 Kubernetes。让我们通过部署一个预先配置好的 Helm chart，在你的本地 Kubernetes 集群上启动并运行 NGINX。要找到本地仓库中的这个 chart，请使用以下命令：

```bash
$ helm repo add nginx-stable https://helm.nginx.com/stable
$ helm repo update
```

添加仓库后，你可以通过运行以下命令来更新它：

```bash
$ helm repo update
```

之后，你只需运行一条命令就可以将 Nginx 安装到 Kubernetes 集群中。

```bash
$ helm install nginx bitnami/nginx
NAME: nginx
LAST DEPLOYED: Mon Feb 20 11:29:33 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
** 请耐心等待 chart 部署中 **
NGINX 可以通过集群内的以下 DNS 名称访问。
```

你可以通过运行 `kubectl get pods` 来验证安装。

另一个展示 Helm 如何简化工作的例子是安装 WordPress；请访问 [`https://github.com/bitnami/charts/tree/main/bitnami/wordpress`](https://github.com/bitnami/charts/tree/main/bitnami/wordpress)。

1. 要添加一个可信的 Helm 仓库，请使用以下命令：

2. 如果你想安装 WordPress，可以使用以下命令：

```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

```
helm install wordpress bitnami/wordpress
```

输出将类似于这样：

```
NAME: WordPress
LAST DEPLOYED: Mon Feb 20 02:12:10 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
NOTES:
** 请耐心等待 chart 部署中 **
```

部署完成后，你可以通过检查 Kubernetes 服务来访问 WordPress URL。

```
kubectl get svc --namespace default wordpress --template "{{ range (index.status.loadBalancer.ingress 0) }}{{. }}{{ end }}"
```

命令输出将是负载均衡器 IP，你可以将其输入浏览器并配置 WordPress。

这是 chart 文件夹中所有文件的组织结构：

*   `Chart.yaml` 是 chart 元数据 YAML 文件，包含 chart 版本、关键词以及安装所需的其他 chart 引用等信息。

*   `Values.Schema.JSON` 是一个描述可接受值的 JSON 结构。请使用可选的 YAML 格式。

*   chart 文件夹包含依赖于主图表的补充图表（可选）。

*   `templates` 文件夹是生成 Kubernetes YAML 清单文件模板的主要位置。

*   `Values.yaml` 是默认的 chart 设置，将用作 YAML 文件中的模板参数。

我将提供三个示例，向你展示 Helm chart 的强大之处以及使用它有多简单，让你能够安装和配置所需的堆栈。

## Kubernetes Dashboard

Kubernetes Dashboard 是一个 Web UI，提供集群概览，方便管理员监控和更新 Kubernetes 设置。

第一步是将 Kubernetes Dashboard 仓库添加到 Helm。

```
$ helm repo add kubernetes-dashboard
```

可以将 Helm chart 作为 Kubernetes Dashboard 部署到集群中。

```
helm install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard
```

用户可以使用认证令牌登录到 Kubernetes UI（RBAC）。我们需要使用 Kubernetes 的服务账户机制创建一个新的用户账户，授予该用户管理员权限，并使用绑定到该用户的 bearer token 登录 Dashboard。每个人都有唯一的 token。

第一步是创建一个 Kubernetes Dashboard 服务账户并为其命名。

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: aws-book #或任何你想要的名称。
  namespace: kubernetes-dashboard
```

第二步是创建 `ClusterRoleBinding`。

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

部署完上述代码后，你需要通过运行以下命令来生成一个 token：

```
kubectl -n kubernetes-dashboard create token admin
```

选择该 token，复制它，然后在出现提示时将其粘贴到“输入令牌”表单中，如图 10-32 所示。

![](img/527969_1_En_10_Fig32_HTML.jpg)

Kubernetes Dashboard 的截图。Token 选项已选中，并带有输入 token 字段。底部的“登录”按钮。

**图 10-32** Kubernetes Dashboard token

## Elasticsearch 与 Kibana

`Elasticsearch` 是一个分布式、免费且开放的分析和搜索引擎，可用于处理任何类型的数据，无论是文本、数值、地理、结构化还是非结构化的。

`Kibana` 是一个开源前端应用程序，它与 `Elastic Stack` 配合使用，为存储在 `Elasticsearch` 中的信息提供搜索和数据可视化功能。

`Elasticsearch` 可以通过添加仓库的方式在 `Helm` 中进行设置。

```
helm repo add elastic https://helm.elastic.co
```

然后，你可以通过运行以下 `.yaml` 文件来定义命名空间或自定义值：

```
helm install elasticsearch elastic/elasticsearch -n aws-book
```

或者，如果你想使用自定义的 `values.yaml`，可以使用以下命令：

```
helm install elasticsearch elastic/elasticsearch -n aws-book -f./values.yaml
```

`helm test` 命令是确定集群状态的另一种方法。

```
helm test elasticsearch
```

第一部分（安装 `Elasticsearch`）已完成；接下来我们安装 `Kibana`，其步骤几乎相同。

```
helm install kibana elastic/kibana
```

图 10-33 展示了安装后的 `Kibana` 仪表盘。

![](img/527969_1_En_10_Fig33_HTML.jpg)

一张 `Kibana` 仪表盘的屏幕截图，显示有子标题和“开始使用 `Kibana`”选项。徽标显示在右侧，左侧部分包含仪表盘和发现部分。

图 10-33

安装后的访问界面

## Prometheus 与 Grafana

可以使用 `Prometheus` 来存储和监控指标及其他时间序列数据。如果你的数据保存在 `Prometheus` 中，你可以使用 `Grafana` 来检查这些数据（以及其他数据源）。此示例演示了如何从 `NServiceBus` 收集数据，将其放入 `Prometheus`，然后使用 `Grafana` 进行探索。

与 `helm` 的其他示例一样，第一步是添加仓库。

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

此外，你还需要添加一个 `Grafana` 仓库。

```
helm repo add grafana https://grafana.github.io/helm-charts
```

下一步是分别安装这些工具，从 `Prometheus` 开始。

```
helm install prometheus prometheus-community/prometheus
```

我不建议将 `Prometheus` 暴露到互联网上，因为这个工具的图形用户界面并不太好，但如果你想要这样做，只需运行以下命令：

```
kubectl expose service prometheus-server — type=NodePort — target-port=9090 — name=prometheus-server-example
```

使用以下命令来设置 `Grafana`。

```
helm install grafana grafana/grafana
```

与上一条命令类似，你可以使用以下命令来暴露 `Grafana`：

```
kubectl expose service grafana — type=NodePort — target-port=3000 — name=grafana-example
```

## Kubernetes 中的 RBAC

基于角色的访问控制（RBAC）系统访问控制，通常被称为基于角色的安全机制，是一种限制用户权限的技术。授权用户并授予他们访问权限，需要提供适当的权限和特权。

RBAC 有两种不同的类型。RBAC 在 Kubernetes 中运行需要授权 API 资源。API 为 `k8s.io`。

*   `Role` 和 `ClusterRole` 都用于定义一组访问权限。角色决定了对于每个 API 资源，哪些操作是规则所授权的。`Role` 和 `ClusterRole` 之间的唯一区别在于前者是命名空间特定的，而后者是全局的。

*   `RoleBinding` 和 `ClusterRoleBinding` 将特定角色分配给个人或一组用户（或者，一组用户或 `ServiceAccount`）。类似地，`RoleBinding` 仅限于特定的命名空间，而 `ClusterRoleBinding` 则适用于整个集群。需要注意的是，`ClusterRoleBinding` 仅与 `ClusterRole` 兼容，而 `RoleBinding` 与 `ClusterRole` 和 `Role` 都兼容。

图 10-34 展示了 RBAC 的工作原理。

![](img/527969_1_En_10_Fig34_HTML.jpg)

一张示意图，通过角色绑定将用户连接到 Pod，并通过集群角色绑定连接到集群。该集群包含卷和带有 Pod、Secrets、部署以及 Config Map 的命名空间。

图 10-34

角色绑定的工作原理

`ClusterRole` 有几种应用场景。你可以使用 `ClusterRole` 执行以下操作：

*   可以在命名空间资源上定义权限，并授予对每个特定命名空间的访问权限。

*   可以限制对命名空间特定资源的权限，并允许跨所有命名空间的访问。

*   需要定义对集群范围资源的权限。

创建角色的过程相对简单易懂。为清楚起见，你应该先声明一个命名空间，然后声明规则。以下规则是一个示例，允许在默认命名空间中的 Pod 上执行 `GET` 和 `LIST` 操作。

*   `Resources`: 这些是可能被使用的资源。支持 Pod、Deployments、`ConfigMaps` 以及其他 Kubernetes 资源。

*   `Verbs`: 这些标识了可以执行的不同操作。`GET` 方法用于查询特定对象，而 `LIST` 方法列出特定类型的所有对象。创建、更新和删除是其他可选的值。

*   `apiGroups`: 这显示了资源所属的 API 组的名称。

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
namespace: default                          # 命名空间
name: role-example
rules:
- apiGroups: [""]
resources: ["pods"]                         # Pod 可以被访问。
verbs: ["get", "list"]                      # 可以执行的操作。
```

当角色创建好后，将该角色分配给特定用户的过程称为角色绑定。示例如下：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
name: RoleBinding-example
namespace: default
roleRef:
kind: Role
name: role-example  # 我们上面创建的角色。
apiGroup: rbac.authorization.k8s.io
subjects:
- kind: User
name:  # 用户示例的用户 ID
apiGroup: rbac.authorization.k8s.io
```

如果你需要提供对命名空间的完全访问权限，并允许用户在指定的命名空间中执行他们想要的操作，该怎么办？

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
name: full-access-namespace
namespace: aws-book
rules:
- apiGroups:
- '*'
resources:
- '*'
verbs:
- get
- list
- watch
- create
- update
- patch
- delete
```

对应的 `RoleBinding` 如下：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
name: full-access-namespace-rb
namespace: aws-book
roleRef:
apiGroup: rbac.authorization.k8s.io
kind: Role
name: full-access-namespace
subjects:
- apiGroup: rbac.authorization.k8s.io
kind: Group
name: admin-group
```

好消息是，你可以使用名为 `rbac-lookup` 的开源工具来验证角色和用户绑定。

[`github.com/FairwindsOps/rbac-lookup`](https://github.com/FairwindsOps/rbac-lookup)

配置好工具后，你只需运行以下命令：

```bash
rbac-lookup admin-group -o wide
```

在本章的最后一节，我将解释用于 Kubernetes CI/CD 的工具。

### Kubernetes CI/CD 工具

以下是一些常用工具：

- **Argo**

一款免费开源软件，旨在帮助 Kubernetes 用户管理工作流程、集群和 GitOps 操作。

[`https://argoproj.github.io/`](https://argoproj.github.io/)

`Argo` 提供了四种不同的解决方案。

- `Argo Workflows`

- `Argo CD`

- `Argo Rollouts`

- `Argo Events`

然而，重点在于 `Argo CD`，它将允许你部署到 Kubernetes。

- **Tekton**

借助 `Tekton`，开发者可以使用单一框架在云环境和本地环境中设计、测试和部署应用程序。

[`https://tekton.dev`](https://tekton.dev)

- 你可以使用内置流水线的版本控制工具，例如 `github action`、`gitlab pipeline` 或 `bitbucket pipeline`。

- 你可以使用 `Jenkins`。

这款免费开源软件有助于在 Kubernetes 上开发、部署和测试云原生应用。支持众多云提供商，包括 Amazon、GCP、IBM Cloud、Azure、Red Hat OpenShift 和 Pivotal 等。

[`https://jenkins-x.io/`](https://jenkins-x.io/)

我将给出一个关于如何在 Kubernetes 上进行部署的完整示例。最常用的部署工具之一是 `Flux`（[`https://fluxcd.io/`](https://fluxcd.io/)）。

`Flux` 是一个用于将 Kubernetes 集群与配置源（例如 Git 仓库）同步，并在新代码准备部署时自动执行配置更改的工具。

![](img/527969_1_En_10_Fig35_HTML.jpg)

一张 GitHub 窗口的屏幕截图。高亮部分为左侧面板的“细粒度令牌”、“开发者设置”和右侧的“设置”。

**图 10-35** – 创建个人令牌，Github

1. 第一步是使用 `Flux`，那么我们就开始吧。我将使用 `Helm`，这比标准安装要简单得多。

```bash
helm repo add fluxed https://charts.fluxcd.io
kubectl apply -f https://raw.githubusercontent.com/fluxcd/helm-operator/master/deploy/crds.yaml
kubectl create ns flux
```

有多种方式可以将 `Flux` 连接到 Git。其中一种方式使用 Git 令牌 API，你可以按照此处的说明在 GitHub 中创建令牌。见图 10-35。

此外，以下是 GitHub 文档中提到的步骤：


[`https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token`](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

另一种方式是 `Flux` 利用 SSH 密钥建立与 Git 仓库的连接。现有的 SSH 密钥可用于生成 Kubernetes 密钥。

如果上述方法不行，则使用 `fluxed` 的 GitHub 密钥进行设置。由于我已经有了一对密钥，我打算使用私钥来生成一个 Kubernetes Secret。

完成后，运行以下 Linux 命令。在 Windows 上，使用 `set` 替代 `export`。

```
export GITHUB_USER=
export GITHUB_TOKEN=
```

现在，可以使用以下命令来引导 `Flux` 并将其安装到你的集群中。

以下命令将在你的 GitHub 账户中创建 `aws-book-repo` 仓库，为其填充 `Flux` 组件的配置，并将这些设置引导到我们之前创建的 `flux` 命名空间下的集群中。

```
flux bootstrap github \
--owner=$GITHUB_USER \
--repository=aws-book-repo \
--branch=main \
--path=./flux-config/config-path \
--personal
```

接下来，通过运行以下脚本来确保 `FluxCD` 工具包已安装到你的集群中：

```
kubectl get deployment -n flux
```

现在，你的集群上已经安装了 `Flux` 工具包的以下组件：

- **Source Controller**：在 Kubernetes 集群中，该控制器获取工件。Source Controller 可以接收并响应传入的警报，例如由 Git 提交和 Helm Chart 上传生成的警报。

- **Helm Controller**：负责管理 Helm 设备。

- **Kustomize Controller**：该控制器的工作是将集群的实际状态与从 Source Controller 拉取的 Commit 清单所指示的理想状态进行比较，并使两者保持一致。

除了促进已移除资源的垃圾回收和监控当前已部署资源的健康状况之外，`Kustomize Controller` 还支持依赖排序和健康评估。

- **Notification Controller**：处理传入和传出的通信。其功能是与其他服务（包括 GitHub 和 GitLab 提供的服务）建立链接。其职责是在源代码发生任何更改时通知 GitOps 工具包中的控制器。

复制以下 URL 以检查 `Flux` 是否已创建 GitHub 仓库：

```
https://github.com/your-github-username/aws-book-repo
```

下一步是自动化部署；`Flux` 将帮助你生成所需的文件，但我们需要在本地克隆 Git 仓库。

```
git clone https://github.com/your-github-username/aws-book-repo
```

然后，我们必须将目录更改到 `flux-config/config-path` 并运行以下命令：

```
cd flux-config/config-path
```

首先，必须告诉 `Flux` 分叉后的 `podinfo` 仓库的位置，然后才能用它来监视该仓库。一种方法是创建一个 `GitRepository` 清单，指定仓库的 URL、分支和监控间隔。

```
flux create source git podinfo \
--url=https://github.com/$GITHUB_USER/podinfo \
--branch=master \
--interval=30s \
--export > ./flux-config/config-path/podinfo-source.yaml
```

使用以下命令生成一个 `Kustomization` 清单，该清单将指示 `Flux` 在指定目录中查找可部署的清单：

```
flux create kustomization podinfo \
--source=podinfo \
--path="./kustomize" \
--prune=true \
--validation=client \
--interval=5m \
--export >./flux-config/config-path/podinfo-kustomization.yaml
```

文件创建完成后，你需要使用以下命令将更改推送到 Git：

```
git add .
git commit -m "new updates"
git push
```

如果有任何内容添加到仓库，`Flux` 将会注意到更改。

以下是一些有用的 `Flux` 命令：

- 执行以下命令时，你可以看到 `Flux` 使集群状态与清单中指定的状态保持一致。

- 运行以下命令将永久停止 `Kustomization` 的监控：

```
watch flux get kustomizations
```

- 此命令恢复之前的操作：

```
flux suspend kustomization
```

```
flux resume kustomization
```

## 总结

在本章中，我介绍了 Kubernetes 和 Amazon EKS；此外，我还介绍了 Kubernetes 对象和日常使用中最重要的命令。

Kubernetes 是最常见的 DevOps 工具之一；几乎所有的公司都在使用它。然而，每家公司使用它的方式不同，并将其与各种工具集成。这些工具的美妙之处在于，每一天都是一次学习经历。

本章涵盖了 Kubernetes 使用的最常见的 CI/CD 工具；当然，网上还可以找到其他工具，但这些是流行的工具。

在下一章中，我将向你展示如何在实际项目中使用 Kubernetes，以便你能够看到 DevOps 工具的完整集成，以及如何在一个解决方案中使用它们来实现目标。
