# 5. Kubernetes 简介

Kubernetes（又称 K8s）是一个开源系统，用于自动化部署、扩展和管理容器化应用。在本章中，我们将了解 Docker 与 Kubernetes 之间的关系，并搭建一个 Kubernetes 工作站。

随后，我们将通过部署一个基础的 nginx 应用以及我们构建的`mynginx`镜像，进一步探索 Kubernetes 集群。这将让我们熟悉 Kubernetes 的各种功能，并加深对它的了解。



## Kubernetes 及其与 Docker 的关系

容器并非新鲜事物。对于基础设施领域的从业者而言，我们多年来已经以多种形式见识、实践并操作过容器——比如逻辑分区和 Solaris 区域！我们如今谈论的现代容器是该领域的同类新技术，旨在以自包含格式解决应用部署问题，既降低共享库相互冲突的风险，又尽可能保持运行时占用空间最小化。

可以设想，我们将每个版本的应用连同其所有依赖项部署在单独的虚拟机中。每台虚拟机可能占用约 `20–50 GB` 磁盘空间、`2–4` 个 `vCPU` 等资源，同时还需承担修补程序、安全管理和身份管理等全部运维开销——这正是本书开篇就已探讨的问题。

各种容器技术的简要发展史可参阅：[`https://blog.aquasec.com/a-brief-history-of-containers-from-1970s-chroot-to-docker-2016`](https://blog.aquasec.com/a-brief-history-of-containers-from-1970s-chroot-to-docker-2016)

`Docker` 诞生于 2010 年代初期，旨在解决上述问题；通过提供完整的生态系统（包括构建工具、运行时工具和仓库管理工具），它迅速成为该领域的主导者。这正是我们前几章学习 `docker` 基础并熟悉容器的原因。

回想一下，我们在单个容器中部署了一个静态网站应用；虽然这适合开发用途，但生产环境的应用部署仍需多项功能，例如容器管理（即监控容器 `STATUS` 状态，若失败则重启或发送告警等）。我们还需要自动化的扩缩容能力——你总不希望每天凌晨 4 点起床，只为提前扩容容器环境以应对早间流量高峰吧？

`K8S` 几乎解决了上述所有问题，并且功能远不止于此。本书将带您了解 `K8S` 生态系统及其各项功能，并亲身体验其核心能力。

官方 `Kubernetes`（`K8S`）网站：[`https://kubernetes.io/`](https://kubernetes.io/)

## 发行版

`K8S` 以多种形式发布，从 `K3S`（[`https://k3s.io/`](https://k3s.io/)）和 `MicroK8s`（`MicroK8s` – 面向开发者、边缘计算和物联网的零运维 Kubernetes - [`https://microk8s.io/`](https://microk8s.io/)）等微型/小型实现，到公有云中的生产级 `K8S`，例如 AWS `EKS`（托管 Kubernetes 服务 – Amazon EKS – Amazon Web Services - [`https://aws.amazon.com/eks/`](https://aws.amazon.com/eks/)）和 Google 的 `GKE`（Kubernetes – Google Kubernetes Engine（`GKE`）| Google Cloud - [`https://cloud.google.com/kubernetes-engine`](https://cloud.google.com/kubernetes-engine)）。

## 基本概念

为便于理解，我们先以熟悉的 Ubuntu 系统上运行的 `MicroK8S` 为基础，部署我们的静态网站应用。接下来介绍几个基本概念。

### 节点

`节点`为 `K8S` 集群提供计算资源，容器运行于这些资源之上。请注意，在 `K8S` 世界中已不再有虚拟机，那么底层计算从何而来？它正以节点形式呈现。需要特别说明的是，虽然节点拥有 Ubuntu 或 CentOS 等基础操作系统，但我们不应将其视为普通虚拟机或计算机。它们的唯一职责是为运行其上的容器提供计算资源（CPU、内存）和容器运行时。

### Pod

一个 `pod` 是由 `Kubernetes` 管理的一个或多个容器（即您的应用）的集合。每个 pod 拥有独立的 IP 地址。

## 命名空间

这是一种根据您的需求对工作负载进行逻辑分割的方式。例如，您可以根据业务线单独创建命名空间，并将工作负载部署到对应的命名空间中；这有助于实现基于命名空间边界的成本核算、费用分摊及访问控制等功能。

### 服务

回想之前启动容器时，我们暴露了一个应用监听的端口，然后映射了一个外部（宿主机）端口，以便外部实体能访问该服务。此处概念相同：我们定义一个服务，告知 `K8S` 将服务定义中的端口映射到应用正在监听的 Pod 端口上。

### CRI

`容器运行时接口`，顾名思义，是 `kubelet` 与容器运行时之间交换信息的协议或标准语言。

### Kubelet

`Kubelet` 可视为运行在每个节点上的代理软件，负责节点管理功能，例如向 API 服务器注册节点状态，并向 API 服务器报告运行中容器的健康状态。若容器因故障停止运行，该状态将通过 `kubelet` 报告给 API 服务器；API 服务器随后可根据部署规范执行修复操作。



## 设置工作站

现在，是时候通过以下步骤来设置我们自己的 Kubernetes 工作站了。我们将使用由 Canonical 公司（即支持 Ubuntu Linux 操作系统系列的公司）提供的 `microk8s` Kubernetes 实现。`microk8s` 是一个完整的 Kubernetes 实现，可以在单台计算机上运行；因此，我们将在 Ubuntu 服务器上按如下方式设置：

1.  **MicroK8s。**  
    从一个拥有至少 2 个 vCPU、4GB 内存和 40GB 硬盘空间的 Ubuntu 22.04 虚拟机开始。  
    我们提供 4GB 内存，是因为我们需要在其上运行 `microk8s` 和容器，这些也会消耗内存。

2.  **使用清单 5-1 中所示的命令安装 microk8s。** 该命令使用 `snap` 方法将名为 `microk8s` 的完整 Kubernetes 发行版安装到我们的 Linux 工作站上。

    ```
    cd ~
    sudo snap install microk8s --classic --channel=1.27/stable
    shiva@wks01:~/container-static-website$ cd ~
    shiva@wks01:~$
    shiva@wks01:~$ sudo snap install microk8s --classic --channel=1.27/stable
    microk8s (1.27/stable) v1.27.4 from Canonical✓ installed
    shiva@wks01:~$
    清单 5-1
    安装 microk8s
    ```

3.  **microk8s 已安装。** 因为我们不想一直使用 `root`/`sudo`，所以让我们授予普通用户（在我的例子中是 `shiva`）访问权限，通过授予 `microk8s` 权限来开始使用 Kubernetes 安装，如清单 5-2 所示。

    ```
    sudo usermod -a -G microk8s shiva
    sudo chown -f -R shiva ~/.kube
    newgrp microk8s
    id
    shiva@wks01:~$ sudo usermod -a -G microk8s shiva
    shiva@wks01:~$ sudo chown -f -R shiva ~/.kube
    shiva@wks01:~$ newgrp microk8s
    shiva@wks01:~$ id
    uid=1000(shiva) gid=999(microk8s) groups=999(microk8s),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),110(lxd),118(docker),1000(shiva)
    shiva@wks01:~$
    清单 5-2
    为用户设置使用 microk8s 的权限
    ```

4.  **确认 microk8s 正在运行**，方法是执行 `microk8s status` 命令，如清单 5-3 所示。

    ```
    microk8s start
    microk8s status
    shiva@wks01:~$ microk8s start
    shiva@wks01:~$ # 无输出
    shiva@wks01:~$ microk8s status
    microk8s is running
    high-availability: no
    datastore master nodes: 127.0.0.1:19001
    datastore standby nodes: none
    addons:
    enabled:
    ha-cluster           # (core) Configure high availability on the current node
    helm                 # (core) Helm - the package manager for Kubernetes
    helm3                # (core) Helm 3 - the package manager for Kubernetes
    disabled:
    cert-manager         # (core) Cloud native certificate management
    rbac                 # (core) Role-Based Access Control for authorisation
    registry             # (core) Private image registry exposed on localhost:32000
    storage              # (core) Alias to hostpath-storage add-on, deprecated
    shiva@wks01:~$
    清单 5-3
    确认 microk8s 正在运行
    ```

太好了！我们的 `microk8s` 集群已启动并正在运行。所有与 `microk8s` 交互的命令都将以 `microk8s` 开头，因为它是一个自包含的 K8S 生态系统。

5.  **（可选）设置我们的环境。** 为了方便起见，我们可以将 `microk8s kubectl` 别名化为 `kubectl`，以模拟简单的体验，并节省一些打字工作。假设你使用 `bash` 作为你的 shell，使用你喜欢的编辑器，创建或编辑 `~/.bash_profile` 并在末尾添加如清单 5-4 所示的行。

    ```
    alias kubectl='microk8s kubectl'
    清单 5-4
    设置命令行别名
    ```

    **注意**  
    `kubectl` 是与 Kubernetes 控制平面交互的主要命令行工具；自包含的 `microk8s` 带有自己的 `kubectl`，我们可以使用命令 `microk8s kubectl` 来执行它；在后续章节中，我们将下载并使用独立的 `kubectl` 二进制文件。请注意，尽管 `microk8s kubectl` 和独立的 `kubectl` 在功能上是相同的，但它们的打包和执行方式不同。  
    此时，由于我们还没有安装独立的 `kubectl` 二进制文件，我们可以选择设置别名或以完整形式使用 `microk8s kubectl`；其缺点是，当我们与基于 `microk8s` 的 Kubernetes 集群交互时，我们只需记住要输入 `microk8s kubectl`。

6.  **（可选，仅当你执行了第 5 步时才需要）** 使配置文件生效，如清单 5-5 所示，或者注销并重新登录。

    ```
    source ~/.bash_profile
    alias
    shiva@wks01:~$ source ~/.bash_profile
    shiva@wks01:~$ alias
    alias kubectl='microk8s kubectl'
    shiva@wks01:~$
    清单 5-5
    激活别名
    ```

7.  **运行我们的第一个 Kubernetes 命令**，如清单 5-6 所示。

    ```
    kubectl get nodes
    shiva@wks01:~$ kubectl get nodes
    NAME    STATUS   ROLES    AGE     VERSION
    wks01   Ready   <none>   2m42s   v1.27.4
    shiva@wks01:~$
    清单 5-6
    第一个 Kubernetes 命令
    ```

## 总结

在本章中，我们了解了 Docker 和 Kubernetes 之间的异同，并使用最小的 Kubernetes 发行版设置好了我们的工作站，以便我们能够像在任何其他生产级 Kubernetes 发行版中一样运行容器。在此过程中，我们还学习了 Kubernetes 世界中使用的**基本概念**。

虽然我们以单节点形式运行 Kubernetes 集群（包括控制平面和数据平面（节点）），但云和 Kubernetes 的妙处在于节点管理几乎是最少的；我们需要做的大部分工作都在控制平面管理中，我们将在后续章节中介绍。

在下一章中，我们将学习如何将第一个容器化应用部署到该集群上，并通过实验来了解 Kubernetes 的各种功能。

## 练一练

请确保此时你有一个正常运行的 `microk8s`；后面的章节将依赖这个 Kubernetes 实例进行进一步学习。

