# 1. Kubernetes 快速入门

Kubernetes 一词源于希腊语 κυβερνήτης，意为“管理者”、“舵手”或“领航员”。这正是创始人 Joe Beda、Brendan Burns 和 Craig McLuckie 的初衷。他们希望“驾驶一艘集装箱货轮”，从而创建了一个容器编排平台，如今该平台已成为在云环境中运行微服务的事实标准。

2013 年底，针对云基础设施的声明式配置开始逐渐取代 bash 脚本。尽管 Netflix 等公司大力推广不可变基础设施，但这需要付出使用重量级虚拟机镜像的代价。Docker 凭借其轻量级容器成为了救星。与重型虚拟机镜像相比，Docker 提供了一种在单机上打包、分发和部署应用的简单方式。然而，在单机上运行 Docker 容器并非应对应用扩展的解决方案，这需要跨多台机器部署 Docker 容器，由此催生了对编排器的需求。

Kubernetes 的开发最初聚焦于编排器的关键特性，例如通过负载均衡和服务发现实现应用复制，随后加入基本健康检查与修复功能以确保可用性。Kubernetes 也是 Borg 的开源版本——Borg 是 Google 内部的大规模集群管理器，跨集群运行着数十万个面向不同应用的作业，每个集群拥有数万台机器。2015 年中期，Kubernetes 被提交到 GitHub 并向开发者开放，鼓励贡献代码。很快，Microsoft、Red Hat、IBM、Docker、Mesosphere、CoreOS 和 SaltStack 等巨头纷纷加入社区并开始贡献。随着时间的推移，Kubernetes 内部及其之上开发了多个模块，确保了基础编排器的完整性并持续优化。

随着 Kubernetes 在开发者社区中日益流行，开发者开始进一步简化部署流程。Helm 作为 Kubernetes 的包管理器于 2016 年初发布，旨在简化用户定义、安装和升级复杂 Kubernetes 应用的方式。2016 年中期左右，Minikube 问世；它将 Kubernetes 环境带到了开发者的本地系统中。本章后续将使用 Minikube 来演示我们的 Kubernetes 示例应用。在生产环境中使用 Kubernetes 的知名应用之一是 *PokemonGo*。当时，它是 Google Container Engine 上规模最大的 Kubernetes 部署之一。他们发布了一份案例研究，阐述了当应用流量远超预期时，Kubernetes 如何帮助企业进行扩展。

随后，在 2017 年至 2018 年初，AWS 和 DigitalOcean 等云服务商将 Kubernetes 纳入其技术栈。如今的 Kubernetes 是一个可移植、可扩展的开源平台，用于管理容器化应用。它包含众多微组件，负责处理编排器的基本功能。让我们首先来看看 *Kubernetes* 的缩写词 K8s 由哪些部分组成。

## K8s 架构/组件

Kubernetes 采用客户端-服务器架构，其中 Master 安装在单个机器上，Node 分布在可通过 Master 访问的多台机器上。图 1-1 展示了 Kubernetes 架构的组成部分。K8s Master 和 K8s Worker 属于 Kubernetes 控制面板，而容器仓库可能位于控制面板之外。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig1_HTML.jpg](img/483921_1_En_1_Fig1_HTML.jpg)

图 1-1

Kubernetes 架构总览



### Kubernetes Master

Kubernetes Master 是负责管理整个集群的主节点。K8s 工作节点的编排工作由此节点处理。该节点可复制，以避免单点故障。控制面板仅通过访问 Master 来对集群进行修改。Master 由四个主要组件构成。

- **API server**：这是 Kubernetes 控制平面的前端。它维护着用于定义和配置 Kubernetes 集群的 RESTful Web 服务。
- **etcd**：这是一个高可用性组件，用于维护系统中所有运行对象的记录。Kubernetes 配置的任何更改都会存储在此处，并且允许监听这些更改以便立即采取行动。
- **Scheduler**：该组件以 Pod 的形式将工作负载调度到 Kubernetes 工作节点上。我们将在下一节介绍 Pod。调度器会读取每个 Pod 的资源需求，并根据可用性在整个集群中分配 Pod。默认情况下，它还会尝试将 Pod 副本分发到不同的节点上，以保持高可用性。
- **Controller manager**：该组件在后台运行控制器，负责集群中的各种重要任务。控制器持续监听 `etcd` 的配置更改，并将集群调整到期望状态；另一方面，控制循环监视集群中的变化，并根据 `etcd` 维持期望状态。让我们看几个控制器的例子，以了解它们在集群中的功能。
    - **Node controller**：该控制器监控集群中的节点，并在节点上线或下线时做出响应。这一点很重要，这样调度器就可以根据节点的可用性来调整 Pod，并维持 `etcd` 中定义的状态。
    - **Endpoint controller**：该控制器通过在 API 中创建端点记录来连接服务和 Pod，并修改 DNS 配置，使其返回一个指向运行该服务的某个 Pod 的地址。
    - **Replication controller**：复制是维持应用程序高可用性的常见做法。复制控制器确保集群中运行着所需数量的 Pod 副本/拷贝。

我们将在本章后面部分看到这些控制器是如何实际工作的。此外，还有一个云控制器管理器（cloud controller manager），它允许云提供商通过使用插件轻松地与 Kubernetes 集成。

### Kubernetes Workers

现在应该很清楚了，实际应用运行在工作节点上。早期这些节点也被称为 *minions*。在一些文档中，术语 *minions* 和 *nodes* 仍然可以互换使用。每个节点有三个主要组件。

- **Kubelet**：Kubelet 是运行在每个节点上的主要 *节点代理*，负责监控节点上的容器是否运行且健康。Kubelet 接收一组 `PodSpecs`（描述 Pod 的 YAML 或 JSON 对象），并仅监控这些规格中描述的容器。请注意，节点上可能运行着除 `PodSpecs` 中列出的容器之外的其他容器，但 Kubelet 不会监控这些容器。
- **Kube-proxy**：Kubernetes Master 调度器通常会在一个节点上运行多个服务。Kube-proxy 为这些服务创建一个网络代理和负载均衡器。它可以执行简单的 TCP、UDP 和 SCTP 流转发，或者在一组后端之间进行轮询的 TCP、UDP 和 SCTP 转发。如果配置了，它还可以让节点暴露到互联网。
- **Pods**：Pod 是 Kubernetes 对象模型中可以创建、部署或销毁的最小单元。一个 Kubernetes Pod 通常包含单个容器，但也允许包含一组紧密耦合的容器。Pod 代表集群中的一个运行进程。它有两种主要的使用方式。
    1. **单容器 Pod**：这是最常见的 Kubernetes 使用场景，也称为 *每个 Pod 一个容器*。Pod 包裹着容器，为 Kubernetes 提供访问或修改该容器的抽象层。
    2. **多容器 Pod**：在某些场景下，应用程序需要多个共享资源的紧密耦合容器。在这种情况下，Pod 为这些容器构建一个包装器，并将它们视为一个单一服务。一个例子是，一个容器向最终用户提供 REST API，而一个 *边车* 容器则负责计数实现 API 限制的请求数量。Pod 内的容器共享分配给 Pod 的同一个 IP 和同一组存储。在后续章节中，我们将会看到与 Istio 配合使用的边车。

如前所述，部署在每个 Pod 内的容器运行着服务。容器的打包和存储取决于容器运行时和镜像仓库。

- **Container runtime**：为了理解这一点，让我们先尝试理解什么是容器。容器是一个将代码与其依赖项打包在一起的单元，它创建了一个可以在不同计算环境中快速运行的产物。容器运行时通过提供一组基本的资源和库，结合容器的包来启动应用程序，从而允许人们运行容器。容器中的应用程序拥有自己的环境（包括存储、网络等），但会受限每个资源的使用量。容器运行时还负责管理节点上的容器镜像。目前有多种容器运行时可用，让我们来看其中几个。
    1. **Rocket**：Rocket，也被称为 *rkt*，是由 CoreOS 提供的一种容器运行时。Rkt 使用了一些与 Kubernetes 类似的术语。Pod 是 Rkt 的核心执行单元。请注意，此处的 Pod 与 Kubernetes 的 Pod 不同。Rocket 允许在更精细的层级进行容器配置；换句话说，可以设置 Pod 内运行应用程序的内存限制。Rocket 在其容器中遵循应用容器规范，但也支持 Docker 镜像。Rocket 带来的主要区别在于它以无守护进程模式运行；启动的容器不在守护进程的管理下运行，而是在宿主机上拥有独立的进程 ID。这使得它可以在同一个容器内运行多个进程，并在不终止父容器的情况下重启其中任何一个。



## Docker

- **Docker**：Docker 是当今最流行的容器运行时之一。如前所述，它提供轻量级容器的解决方案催生了编排的需求，进而引出了对 Kubernetes 的需求。Docker 社区非常庞大，因为用户可以轻松地从镜像仓库中获取提供为 Docker 镜像的任何常见软件包。

- 选择哪种容器运行时是个人偏好问题，也取决于你的代码库的复杂程度及其依赖的资源类型。使用 Rocket，你或许能够将文件描述符从一个进程传递给另一个进程，同时保持这些文件描述符仍在监听状态。尽管这类场景并不常见，但在选择容器运行时之前，它们是值得考虑的重要因素。本书中，我们将使用 Docker 作为我们的容器运行时。

- **容器镜像仓库**：每个容器的生成都需要进行代码开发、从不同的包管理器添加库，并创建运行代码的基本环境。我们可以在每次部署时构建一个容器，但每次都获取最新代码、获取新库并准备环境非常耗时。为简化这一过程，开发者会存储他们曾经创建的容器，并在需要时使用它。容器镜像仓库是一个允许开发者保存其容器镜像，并随时按需使用的地方。诸如 Azure、Docker 和 Google 等各自的提供商都拥有自己的容器镜像仓库，它们在一个具有访问级别限制的高可用环境中托管镜像。

Kubernetes 使用容器运行时接口 (CRI) 与容器运行时进行交互。自 Kubernetes 1.5 起，容器运行时需要实现 CRI，它充当了 Kubernetes Kubelet 与容器运行时之间的桥梁。CRI 在 Kubernetes 和容器运行时之间提供了一个抽象层，使 Kubernetes 能够独立于容器运行时运行。

现在你已经了解了 Kubernetes 的架构，让我们试着理解一些 Kubernetes 中常用的重要术语。

## Kubernetes 术语

本书中会频繁使用一些术语。让我们先了解其中几个，以避免在后续的引用中产生混淆。

- **Deployment**：Deployment 是一个基于 Pod 构建的抽象单元。要部署一个应用或微服务，就需要在 Pod 内运行它。为此，可以创建一个部署配置，在其中声明需要部署的内容以及应用的副本数量。将此配置提交给 Kubernetes 后，部署控制器会根据配置的副本数量生成一组 Pod 来部署应用。

- **Image**：镜像是指将要部署在集群上的软件/容器。在本书中，*image* 和 Docker *image* 将互换使用。

- **Kubectl**：这是一个用于与 Kubernetes 集群交互的命令行工具 (CLI)。我们将使用它来部署集群、检查集群状态以及更新我们的集群。

- **Namespace**：顾名思义，它用于在同一 Kubernetes 实例上对多个虚拟集群进行分组，或者组织同一集群内的资源。它使得每个资源能够被唯一标识。

- **Replicaset**：这与复制控制器 (Replication Controller) 类似，但额外支持基于集合的选择器而非基于等式的选择器。这将在本章后面的示例中更清楚。

- **Service**：这是对部署在一个或多个 Pod 上的应用如何进行内部或外部访问的描述。由于 Pod 不是永久性的，并且 Kubernetes 可能会根据可用性随时迁移 Pod，因此不推荐直接访问 Pod。Service 能够发现运行在 Pod 中的应用，并通过端口、负载均衡器或其他机制提供对它们的访问。

- **StatefulSet**：这与 Deployment 类似，但负责管理 Pod 的顺序和唯一性。换句话说，如果一个 Pod 宕机，StatefulSet 控制器会生成一个与宕机 Pod 具有相同身份和资源的新 Pod。

这些并非本书中使用的所有术语，但这份列表应该足以让我们开始创建第一个 Kubernetes 集群。在开始之前，我们需要先搭建 Kubernetes 环境。

## 搭建 Kubernetes 集群

如前所述，Minikube 是一个在本地运行 Kubernetes 集群的工具。由于是本地运行，它提供的是单节点的 Kubernetes 集群。Minikube 会在一个虚拟化平台 (hypervisor) 上启动自己的服务器。为简单起见，我们将使用 VirtualBox 作为虚拟化平台，它适用于 Windows、Linux 和 macOS。

### 搭建 VirtualBox

开始之前，请确保系统 BIOS 中已启用 AMD-v 或 VT-x 虚拟化功能。这允许你在机器上运行 VirtualBox 实例。按照 [`https://www.virtualbox.org/wiki/Downloads`](https://www.virtualbox.org/wiki/Downloads) 中的步骤下载并安装 VirtualBox。安装完成后，我们来安装 Kubectl。

### 安装 Kubectl

如前所述，`Kubectl` 是用于与 Kubernetes 集群交互的命令行工具。不同平台上搭建 `Kubectl` 的方式略有不同。让我们逐一了解。

#### Linux 安装

可以使用以下命令下载最新版本的 `Kubectl`：

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
```

使下载的文件可执行，并将其移动到你的 `PATH` 中。

```
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

#### macOS 安装

在 macOS 上的安装与 Linux 类似。

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl
```

使下载的文件可执行，并将其移动到你的 `PATH` 中。

```
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

#### Windows 安装

使用以下命令下载最新版本：

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.14.0/bin/windows/amd64/kubectl.exe
```

将生成的二进制 EXE 文件添加到 Windows 的 `PATH` 中。

### 搭建 Minikube

安装 Minikube 在不同的操作系统上需要不同的步骤。

#### Linux 安装

可以使用以下命令下载最新版本的 Minikube：

```
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

使下载的文件可执行，并将其移动到你的 `PATH` 中。

```
chmod +x minikube
sudo mv ./minikube /usr/local/bin/minikube
```

#### macOS 安装

在 macOS 上的安装与 Linux 类似。

```
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
```

使下载的文件可执行，并将其移动到你的 `PATH` 中。

```
chmod +x minikube
sudo mv ./minikube /usr/local/bin/minikube
```

#### Windows 安装

对于 Windows，最好使用包管理器来处理安装的复杂性。Windows 上一个流行的包管理器是 Chocolatey ([`https://chocolatey.org`](https://chocolatey.org))。它允许快速安装 Minikube。安装 Chocolatey 后，以管理员身份运行 `choco`。

```
choco install minikube kubernetes-cli
```

这样就可以了。

### 搭建 Docker

在本地系统上安装 Docker 可以让 Minikube 访问本地系统中的镜像。与 Minikube 类似，Docker 的搭建在不同操作系统上稍有不同。


好的，作为一名高级文档工程师和翻译员，我将严格按照您的要求，将给定的英文文本翻译成中文。


#### Linux 安装

我们将使用 Ubuntu 仓库来安装 Docker。对于其他 Linux 发行版的安装，请访问[`https://docs.docker.com/install/linux/docker-ce/centos/`](https://docs.docker.com/install/linux/docker-ce/centos/)。

1. 更新本地仓库。

    ```
    sudo apt-get update
    ```

2. 安装依赖包。

    ```
    > sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
    ```

3. 添加 Docker 的 GPG 密钥。

    ```
    > curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ```

4. 将仓库添加到 `apt`。

    ```
    > sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
    ```

5. 更新本地仓库以拉取 Docker 包。

    ```
    > sudo apt-get update
    ```

6. 使用以下命令安装 Docker：

    ```
    > sudo apt-get update
    ```

7. 安装 `docker-ce` 和 `cli`。

    ```
    > sudo apt-get install docker-ce docker-ce-cli containerd.io
    ```

#### macOS 安装

在 macOS 上安装的最简单方法是下载并安装 DMG 文件，下载地址如下：

```
https://hub.docker.com/editions/community/docker-ce-desktop-mac
```

#### Windows 安装

与 macOS 类似，Docker 提供了一个安装程序，下载地址如下：

```
https://hub.docker.com/editions/community/docker-ce-desktop-windows
```

我们将使用 Java 和 Python 开发和部署一些应用程序。因此，我们需要这两种语言的 SDK。

### 设置 Python

按照[`https://www.python.org/downloads/`](https://www.python.org/downloads/)上的步骤可以轻松完成 Python 的设置。

### 设置 Java

与 Python 类似，按照[`https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html`](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)上的步骤可以轻松完成 Java 的设置。

## 我们的第一个 Kubernetes 集群

设置完成后，让我们启动第一个 Kubernetes 服务器。为简单起见，我们将展示来自 Ubuntu 终端的输出。

```
> minikube start
Starting local Kubernetes v1.13.2 cluster...
Starting VM...
Getting VM IP address...
Moving files into cluster...
Setting up certs...
Connecting to cluster...
Setting up kubeconfig...
Stopping extra container runtimes...
Starting cluster components...
Verifying kubelet health ...
Verifying apiserver health ...
Kubectl is now configured to use the cluster.
Loading cached images from config file.
Everything looks great. Please enjoy minikube!
```

这将在 VirtualBox 上生成一个新的虚拟机，并附带一些网络设置，使其可以被宿主机访问。Kubernetes 集群将仅限于此虚拟机。在开发和部署过程中，如果集群运行缓慢，或者本地系统开始消耗超出预期的资源，您随时可以使用以下命令关闭此虚拟机：

```
> minikube stop
```

此外，您可以从 VirtualBox UI 调整此虚拟机使用的资源。请注意，就本书范围而言，建议让此虚拟机至少使用两个 CPU 核心和 4 GB 的 RAM。

您可以通过运行以下命令查看 Kubernetes 集群的概要信息：

```
> minikube dashboard
Enabling dashboard ...
Verifying dashboard health ...
Launching proxy ...
Verifying proxy health ...
Opening http://127.0.0.1:58969/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/ in your default browser...
```

图 1-2 展示了 Minikube 仪表盘。如果您能看到仪表盘，说明您的集群已启动并运行，随时可以部署应用程序。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig2_HTML.jpg](img/483921_1_En_1_Fig2_HTML.jpg)

图 1-2

Minikube 仪表盘

## 在 Kubernetes 上运行应用程序

我们的 Kubernetes 集群已经准备就绪，接下来让我们尝试在其上部署一个应用程序，并了解其工作原理。

### 应用程序详情

首先，我们使用 Flask 创建一个简单的 Python Web 应用程序。`pip` 是 Python 的包管理器。可以使用以下命令安装它：

```
> curl https://bootstrap.pypa.io/get-pip.py | python
```

安装 `pip` 后，可以使用以下命令安装 Flask：

```
> pip install flask
```

让我们创建一个名为 `WebApp` 的项目，并在其中创建 `app.py` 来处理 web 请求。应用结构应如下所示：

```
.
|____WebApp
| |____app.py
| |____requirement.txt
| |____Dockerfile
```

编辑 `app.py` 创建一个简单的监听器。请参阅清单 1-1 中的文件内容。

```
from flask import Flask
app = Flask(__name__)
@app.route("/")
def main():
return "Welcome!"
if __name__ == "__main__":
app.run(host='0.0.0.0')
清单 1-1
Web 请求处理器：app.py
```

让我们创建一个 Dockerfile 来将应用程序容器化。清单 1-2 说明了容器的创建过程。

```
FROM ubuntu:18.04
RUN apt-get update -y && apt-get install -y python-pip python-dev
COPY ./requirement.txt /app/requirement.txt
WORKDIR /app
RUN pip install -r requirement.txt
COPY . /app
ENTRYPOINT [ "python" ]
CMD [ "app.py" ]
清单 1-2
用于容器化应用程序的 Dockerfile
```

Docker 环境和存储的镜像对于 Minikube 是不同的。我们不会将镜像存储到本地环境、发送到仓库，然后再拉取到 Minikube，而是直接将容器镜像存储在 Minikube 实例上。

```
> eval $(minikube docker-env)
```

使用名称 `web-app` 构建 `WebApp` 应用程序容器，并指定版本为 1.0。

```
> docker build -t web-app:1.0 .
```

图 1-3 展示了新创建的容器镜像。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig3_HTML.jpg](img/483921_1_En_1_Fig3_HTML.jpg)

图 1-3

创建 web-app 后 Minikube 服务器上可用的镜像



### 部署应用

让我们创建第一个部署配置。这告诉 Kubernetes 为我们的应用创建一个容器。
清单 1-3 展示了我们 Web 应用的 `webapp-deployment.yaml` 文件。

```yaml
apiVersion: extensions/v1beta1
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
image: web-app:1.0
imagePullPolicy: Never
ports:
- containerPort: 5000
清单 1-3
Web 应用的 webapp-deployment.yaml 文件
```

让我们尝试理解这个 YAML 文件。

-   `apiVersion`：这是用于创建此对象的 API 版本。
-   `kind`：这说明了我们正在创建一个 Kubernetes 部署。
-   `metadata`：这指定了部署的名称（必须包含的键）以及可能希望添加到部署的可选标签。
-   `replicas`：这指定了为此部署要创建的 Pod 副本数量。
-   `selector`：这是部署管理如何定位这些 Pod 的方式。
-   `template.metadata`：从此部署创建的 Pod 将根据这些标签进行命名。
-   `containers`：这指定了需要在此 Pod 中部署的容器。在我们的案例中，我们使用上一节创建的镜像部署了一个容器。由于我们在上一节中已确保该镜像对 Kubernetes 集群可用（我们尚未将镜像上传到任何注册表），因此 `imagePullPolicy` 被设置为 `Never`。
-   `ports`：这是容器向集群暴露的端口。

让我们使用以下命令将应用部署到集群上：

```bash
> kubectl apply -f webapp-deployment.yaml
```

上面的命令将 YAML 中定义的配置应用到 Kubernetes 集群上。换句话说，它创建了一个名为 `webapp-deployment` 的部署。
图 1-4 展示了集群上的所有部署及其状态，以及运行中和活跃的副本数量。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig4_HTML.jpg](img/483921_1_En_1_Fig4_HTML.jpg)

**图 1-4** – 在 Kubernetes 集群上运行的部署

该图显示有一个 Pod 正在运行 `WebApp` 应用。该部署会生成一个 `ReplicaSet`，它试图始终保持一个 Pod 在运行的状态。
图 1-5 和图 1-6 展示了集群上正在运行的 ReplicaSet 和 Pod。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig6_HTML.jpg](img/483921_1_En_1_Fig6_HTML.jpg)

**图 1-6** – 在集群上运行的 Pod

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig5_HTML.jpg](img/483921_1_En_1_Fig5_HTML.jpg)

**图 1-5** – 从部署启动的 ReplicaSet

Pod 详细信息包含一个 IP 地址。Pod 可以使用此 IP 地址供内部网络访问，但如前所述，不鼓励直接通过 IP 地址访问 Pod，因为 Pod 是易耗品，新 Pod 可能会有不同的 IP 地址。从 IP 地址可以明显看出，虽然 Pod 可以通过此 IP 地址在 Kubernetes 网络内部被访问，但可能无法从宿主机访问它。`Kubectl` 提供了一种方法，可以为 Pod 使用代理，并从宿主机访问应用程序。

```bash
> kubectl port-forward webapp-deployment-7946f7db77-gtsbg 5000:5000
```

`webapp-deployment-7946f7db77-gtsbg` 是我们的 Pod 名称（参见图 1-6），5000 是 Pod 上暴露出来用于访问应用的端口。
图 1-7 展示了端口转发的结果。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig7_HTML.jpg](img/483921_1_En_1_Fig7_HTML.jpg)

**图 1-7** – 将宿主机端口转发到 Pod 端口

现在可以从宿主机访问该应用了。图 1-8 展示了在宿主机浏览器上运行的应用。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig8_HTML.jpg](img/483921_1_En_1_Fig8_HTML.jpg)

**图 1-8** – 应用端口转发到宿主机，并可在浏览器中访问

可以使用以下命令从 Pod 访问应用日志：

```bash
> kubectl log -f webapp-deployment-7946f7db77-gtsbg 5000:5000
```

图 1-9 展示了 Pod 日志的输出。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig9_HTML.jpg](img/483921_1_En_1_Fig9_HTML.jpg)

**图 1-9** – 通过 `log -f` 查看 Pod 日志

### Kubernetes Service

Kubernetes Pod 是易耗品。`ReplicaSet` 在扩缩容过程中会创建和销毁 Pod；因此，通过 IP 地址访问 Pod 不是一个可靠的解决方案。那么 Kubernetes 内部的微服务之间是如何通信的呢？答案是 *Kubernetes Service*。让我们来理解 Service 的概念。

Kubernetes Service 提供了一个基于虚拟 IP 的桥接来访问 Pod。可以访问单个 Pod，也可以同时引用一组 Pod。交互类型可以分为两种：

- Pod 访问 Service
- 公开暴露的 Service

在解释之前，让我们先通过 Service 暴露我们的 Web 应用。清单 1-4 展示了一个简单的 Service，其选择器指向我们的 Web 应用。

```yaml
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
清单 1-4
我们的 Web 应用的 webapp-service.yaml 文件
```

该 Service 名为 `webservice`，并通过选择器 `app:webapp` 指向部署。该 Service 暴露在 80 端口，并将请求代理到结果 Pod 的 5000 端口。使用以下命令应用该 Service：

```bash
> kubectl apply -f webapp-service.yaml
```

使用以下命令验证 Service 是否成功创建：

```bash
> kubectl describe service webservice
```

图 1-10 展示了创建的 Service 的描述。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig10_HTML.jpg](img/483921_1_En_1_Fig10_HTML.jpg)

**图 1-10** – 创建了指向选择器为 `app:webapp` 的 Pod 的 Service

该 Service 被分配了一个集群 IP 地址 `10.107.243.100`。集群内的任何微服务都可以通过端口 80 使用此 IP 地址访问该 Service。

现在，让我们尝试理解 Kubernetes 集群中可能存在的两种 Service 交互类型。



### Pod 访问服务

在任何微服务架构中，都需要一个服务来访问私有网络内的多个微服务。访问其他服务可以通过其 IP 地址或 DNS 请求实现。Kubernetes 同时支持这两种方式。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig11_HTML.jpg](img/483921_1_En_1_Fig11_HTML.jpg)

图 1-11：定义了服务端点的环境变量

-   **DNS**：虽然这不是默认设置，但它是 Kubernetes 一个可选但推荐使用的附加组件。顾名思义，每个服务在创建时会立即为自己注册一条 DNS 记录。DNS 记录遵循 `<服务名称>.<命名空间>` 的模式。同一命名空间内的任何 Pod 可以直接通过 `<服务名称>` 访问该服务，而命名空间外的 Pod 则必须包含 `.<命名空间>` 才能访问。

-   **环境变量**：当 Pod 在节点上启动时，`Kubectl` 会声明所有正在运行的服务，使其作为环境变量供 Pod 访问。但这强制要求遵循一定的顺序；如果在第一个服务启动后定义了新服务，第一个服务将无法访问到这个新服务。尝试登录到 `webapp` Pod 的 Docker 容器并检查环境变量，新服务是不可见的。如果开发者删除现有部署并重新创建部署，则该服务会出现在环境变量中。图 1-11 展示了第二种情况下的环境变量。

### 对外公开的服务

有多种方式可以将服务暴露给外部世界。Kubernetes 提供了多种方式来实现这一点。

#### ClusterIP

这允许通过集群内部 IP 暴露服务。如前所述，集群内部 IP 地址被暴露，集群内的 Pod 可以访问它。

#### NodePort

这允许在特定端口上通过节点 IP 地址暴露服务。这使得服务可以通过 `<NodeIP>:<PORT>` 地址访问。在内部，Kubernetes 会创建一个 `ClusterIP` 服务，作为节点 IP 与实际服务之间的连接。端口号可以在 30000 到 32767 之间。每个节点都会将该选定端口代理到服务 Pod。

#### LoadBalancer

这在 `NodePort` 之上创建一个公共 IP。因此，服务可以通过公共 IP 访问，该 IP 被路由到 `NodePort`，然后进一步路由到 `ClusterIP`。其实现因云提供商而异。在配置中稍作添加即可创建 `LoadBalancer` 类型。清单 1-5 展示了在服务中添加 `LoadBalancer` 类型。

```
apiVersion: v1
kind: Service
metadata:
  name: webservice
spec:
  type: LoadBalancer
  selector:
    app: webapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5000
```

清单 1-5：用于我们 Web 应用的 `webapp-service-loadbalancer.yaml` 文件

一旦使用此配置创建了服务，开发者可以使用以下命令检查服务的外部 IP 地址：

```
> kubectl get service webservice
```

图 1-12 展示了我们的示例。由于我们在 Minikube 上运行应用程序，我们并未获取到外部 IP 地址。在云端，外部 IP 会填充一个值。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig12_HTML.jpg](img/483921_1_En_1_Fig12_HTML.jpg)

图 1-12：部署的 `LoadBalancer` 类型服务

#### ExternalName

这通过使用 CNAME 记录将服务映射到一个地址。当在集群内使用外部服务并抽象出外部服务的实际链接时，通常会用到这种方式。清单 1-6 展示了一个类型为 `ExternalName` 的简单服务。

```
apiVersion: v1
kind: Service
metadata:
  name: db1
spec:
  type: ExternalName
  externalName: mysql01.database.test.com
```

清单 1-6：`database-external-name.yaml` 展示 `ExternalName` 配置

当内部 Pod 查找 `db1` 服务时，它们会收到一条 `mysql01.database.text.com` 的 CNAME 记录。这里不涉及转发；仅在 DNS 层面发生一次重定向。

`ExternalName` 还允许开发者向服务添加自定义 IP 地址，客户端可以通过该 IP 地址访问服务。IP 分配完全由集群管理员负责，并非来自 Kubernetes。清单 1-7 展示了为服务分配外部 IP 的示例。

```
apiVersion: v1
kind: Service
metadata:
  name: externalIpAssignedService
spec:
  selector:
    app: externalIpService
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9000
  externalIPs:
    - 70.34.1.23
```

清单 1-7：分配给服务的外部 IP

如前所述，Kubernetes 是一个自愈平台。让我们尝试操作一下集群，看看 Kubernetes 服务在其中扮演的角色。

### Kubernetes 具有自愈能力

在任何应用程序中，都很难保证单个节点达到 100% 的正常运行时间或可用性。Kubernetes 提供了一种创建服务副本的方法，并确保副本数量保持不变。让我们修改部署并增加副本数量。

```
> kubectl scale --replicas=2 deployment webapp-deployment
> kubectl get deployments
```

图 1-13 显示了部署的结果。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig13_HTML.jpg](img/483921_1_En_1_Fig13_HTML.jpg)

图 1-13：增加副本后的部署状态

```
> kubectl get pods
```

图 1-14 显示了正在运行的 Pod。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig14_HTML.jpg](img/483921_1_En_1_Fig14_HTML.jpg)

图 1-14：增加副本后的部署状态

如果尝试杀死任何一个 Pod，副本控制器会尝试恢复状态并生成一个新的 Pod。让我们尝试杀死其中一个 Pod，观察应用程序的状态。图 1-15 显示了 Pod 的删除过程。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig15_HTML.jpg](img/483921_1_En_1_Fig15_HTML.jpg)

图 1-15：一个 Pod 被强制从集群中删除

图 1-16 展示了如何自动生成一个新 Pod 以匹配副本数量。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig16_HTML.jpg](img/483921_1_En_1_Fig16_HTML.jpg)

图 1-16：在被删除的 Pod 终止时，一个新 Pod 被生成

通过这种方式，Kubernetes 努力确保服务始终可用。

## 添加一个微服务

现在你已经了解了如何在 Kubernetes 上部署和运行一个微服务，并了解了微服务之间如何交互的理论知识。让我们创建一个新的微服务，它消费来自 webapp 的响应并将其呈现到 UI 上。我们将这个应用命名为 `istio-frontend`。我们已经创建了一个 Docker 文件。



### 应用程序设置

`istio-frontend` 是一个 Java 应用程序，它向 `webapp` 服务发出请求，并用接收到的数据填充其网页。如果未收到数据或 `web-app` 服务不可用，则会在响应中填充 `ERROR RECEIVED`。我们创建了一个标签为 `frontend-app:1.0` 的 Docker 文件。让我们遵循与上一个应用程序相同的方法，为该应用程序创建部署和服务。清单 1-8 和清单 1-9 显示了部署和服务文件。

```
apiVersion: v1
kind: Service
metadata:
name: frontendservice
spec:
selector:
app: frontend
ports:
- protocol: TCP
port: 80
targetPort: 8080
清单 1-9
frontend-service.yaml 配置
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: frontend-deployment
labels:
app: frontend
spec:
replicas: 1
selector:
matchLabels:
app: frontend
template:
metadata:
labels:
app: frontend
spec:
containers:
- name: frontend
image: frontend:1.0
imagePullPolicy: Never
ports:
- containerPort: 8080
清单 1-8
frontend-deployment.yaml 配置
```

图 1-17 展示了新的可用服务。让我们尝试代理到新服务以启动应用程序。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig17_HTML.jpg](img/483921_1_En_1_Fig17_HTML.jpg)

图 1-17  
新的前端服务可用

图 1-18 展示了输出页面。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig18_HTML.jpg](img/483921_1_En_1_Fig18_HTML.jpg)

图 1-18  
代理端口到前端 Pod 的输出

将 `webapp` 服务的副本数减少到 0，会得到图 1-19 和图 1-20 所示的状态。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig20_HTML.jpg](img/483921_1_En_1_Fig20_HTML.jpg)

图 1-20  
如果无法与后端服务通信，前端会显示错误

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig19_HTML.jpg](img/483921_1_En_1_Fig19_HTML.jpg)

图 1-19  
`webapp` 的副本数减至 0

### 发布与部署

在大型组织中，任何投入生产的应用程序都需要定期开发和维护。随着敏捷等新方法的稳固实施，发布频率已增加到一天多次发布，发布回滚也是如此。传统的关闭应用程序、重新部署和重新启动的流程会导致停机。在 99.99% 可用性的世界中，停机范围意味着七天内停机一分钟或更短，因此每周一次发布违反了敏捷方法论。

为了最小化停机时间，使用了多种部署技术，例如蓝绿部署、金丝雀部署和滚动部署。我们将在后续章节中介绍这些技术。Kubernetes 默认采用滚动部署。换句话说，它创建两个相同的环境，一旦新环境启动，流量就会路由到新环境，随后旧环境被终止。

让我们将 `webapp` 升级到 2.0，并观察 Kubernetes 上的实际部署。清单 1-10 显示了文件中的更改。我们将简单地在欢迎消息中添加时间。

```
from flask import Flask
import datetime
app = Flask(__name__)
@app.route("/")
def main():
currentDT = datetime.datetime.now()
return "Welcome user! current time is " + str(currentDT)
if __name__ == "__main__":
app.run(host='0.0.0.0')
清单 1-10
更新后的 Web 请求处理程序: app.py
```

按照之前所述的过程创建一个新容器。清单 1-11 显示了包含升级容器详细信息后的修改部署文件。

```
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
image: web-app:2.0
imagePullPolicy: Never
ports:
- containerPort: 5000
清单 1-11
为 webapp 2.0 更新的 webapp-deployment-v2.yaml
```

让我们使用以下命令在集群上部署应用程序：

```
> kubectl apply -f webapp-deployment-v2.yaml
```

一个新的 Pod 被生成，一旦新 Pod 准备就绪，之前的 Pod 就会被终止。图 1-21 展示了新部署应用程序的输出。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig21_HTML.jpg](img/483921_1_En_1_Fig21_HTML.jpg)

图 1-21  
前端显示来自后端服务的新响应

后台发生的事情是，生成了一个包含单台机器和 2.0 版本的新环境，同时 `webapp` 服务仍然指向旧环境。一旦新生成的 Pod 返回 `running` 状态，`webapp` 服务就将流量指向新环境，之前的 Pod 被终止。

问题在于：当新 Pod 被生成但内部的应用程序仍在部署尚未就绪时会发生什么？此时 Pod 返回 `running` 状态，但应用程序仍然未启动，同时服务开始将流量导向新环境。这会增加服务停机时间，直到应用程序完全启动。为了解决这个问题，Kubernetes 使用了就绪探针。



## 就绪探针

用新版本更新部署时，旧 Pod 被新 Pod 替换可能导致停机。如果新部署因某种原因配置错误或存在错误，停机时间将持续到错误被检测到。使用就绪探针时，服务不会将流量转发到新 Pod，直到探针成功为止。它还能确保在新部署 Pod 就绪之前，旧 Pod 不会被终止。这样就能保证存在错误的部署根本不会接收到任何流量。

为了集成就绪探针，我们需要为 Web 应用添加一个健康检查链接。清单 1-12 显示了 `app.py` 代码中的更改。添加了一个 `/health` 链接，该链接在应用启动并运行后即可访问。代码中加入了 60 秒的延迟，这将有助于演示 Kubernetes 的这一行为。

```python
from flask import Flask
import datetime
import time
time.sleep(60)
app = Flask(__name__)
@app.route("/")
def main():
currentDT = datetime.datetime.now()
return "Welcome user! current time in v3 is " + str(currentDT)
@app.route("/health")
def health():
return "OK"
if __name__ == "__main__":
app.run(host='0.0.0.0')
```

*清单 1-12：在 app.py 中添加健康检查链接*

使用标签 `web-app:3.0` 创建一个新的容器，并将其添加到部署文件中，如清单 1-13 所示。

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
image: web-app:3.0
imagePullPolicy: Never
ports:
- containerPort: 5000
readinessProbe:
httpGet:
path: /health
port: 5000
initialDelaySeconds: 40
```

*清单 1-13：为 web-app 3.0 更新的 webapp-deployment-v3.yaml*

就绪探针初始化时有一个 40 秒的初始延迟。如果已知应用部署需要一些时间，可以在 `initialDelaySeconds` 中设置，以避免对应用进行不必要的检查。初始延迟过后，Kubelet 会定期检查 `/health` 链接，当链接可用时，Pod 被移至就绪状态以接收流量。图 1-22 显示了不同时间点的部署状态。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig22_HTML.jpg](img/483921_1_En_1_Fig22_HTML.jpg)

*图 1-22：带有就绪状态检查的部署*

让我们看看后台发生了什么。

1. 检查了可用的部署。一个 `frontend-deployment` 和一个 `webapp-deployment` 正在运行，每个部署都有一个处于就绪状态的可用 Pod。
2. 应用了新版本 3 的配置。
3. 就绪 Pod 数量保持不变。
4. 查看 Pod 详细信息时，可以看到两个 `webapp-deployment` Pod。旧 Pod 已就绪，新 Pod *正在运行*，但尚未准备好接收流量。
5. 在 40 秒时，Kubernetes 未触发就绪探针的请求；因此，Pod 仍处于就绪待定状态。默认情况下，健康检查每 10 秒执行一次。
6. 部署 60 秒后，新 Pod 升级为*就绪*状态，旧 Pod 被移至*终止*状态。

这确保了在新部署就绪之前，旧部署不会被废弃，并且流量仍被路由到旧部署。这在应用升级或部署新应用时很有帮助。但部署完成且旧部署 Pod 被终止后，这就没用了。如果此后部署的 Pod 因已知/未知原因发生故障，就绪探针将失败，流量不会发送到该 Pod。一方面，这确保了应用不会宕机，但可用于提供流量的 Pod 数量减少了。一个极端情况是，如果部署中的所有 Pod 都出现相同的问题，那么整个应用可能会宕机。

没有理想的方法来处理此类问题，但 Kubernetes 提供了一个通用解决方案：如果应用无响应，则重启应用。存活探针类似于就绪探针，它会持续检查应用，当应用停止响应时，会重启 Pod。

让我们对应用做一个小改动，让它在 60 秒后自动终止，并观察存活探针的行为。清单 1-14 显示了更改内容。

```python
from flask import Flask
import datetime
import time
import threading
import os
time.sleep(60)
app = Flask(__name__)
@app.route("/")
def main():
currentDT = datetime.datetime.now()
return "Welcome user! current time is " + str(currentDT)
@app.route("/health")
def health():
return "OK"
def exit_after():
time.sleep(60)
os._exit(1)
exit_thread = threading.Thread(target=exit_after)
exit_thread.start()
if __name__ == "__main__":
app.run(host='0.0.0.0')
```

*清单 1-14：在 app.py 中让应用在一段时间后自动停止*

使用标签 `web-app:4.0` 创建一个新的容器，并将其添加到部署文件中，如清单 1-15 所示。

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
readinessProbe:
httpGet:
path: /health
port: 5000
initialDelaySeconds: 40
livenessProbe:
httpGet:
path: /health
port: 5000
initialDelaySeconds: 120
```

*清单 1-15：为 web-app 4.0 更新的 webapp-deployment-v4.yaml*

存活探针初始化时有一个 120 秒的延迟。既然我们已经知道应用启动需要 60 秒，那么在应用启动之前重启它是没有用的。应用健康检查遵循与 `readinessProbe` 相同的过程。让我们在图 1-23 中看看这些更改的效果。

![../images/483921_1_En_1_Chapter/483921_1_En_1_Fig23_HTML.jpg](img/483921_1_En_1_Fig23_HTML.jpg)

*图 1-23：带有就绪和存活状态检查的部署*

假设我们的应用在部署后某个时间点发生故障，这是 Kubernetes 尝试恢复它的过程：

1. 当应用宕机时，就绪探针失败。
2. Kubernetes 停止该 Pod 上的流量，并将自身限制在其余副本上。在我们的案例中，由于只有一个副本，应用必然会出现停机。
3. 由于存活探针基于相同的健康检查链接，因此也会失败。
4. Kubernetes 尝试重启 Pod 并恢复应用状态。
5. 重启后，应用启动，就绪探针成功。
6. 流量恢复到此 Pod。

### 本章小结

在本章中，我们简要回顾了 Kubernetes 的历史。现在您已经了解了它的基本组件，并学习了其中使用的术语。我们使用 Minikube 和 Docker 容器运行时在本地搭建了 Kubernetes 环境。我们还创建了一个示例应用，展示了如何在集群中进行应用部署，以及 Kubernetes 应用如何实现自愈。

在下一章中，我们将探讨微服务架构、其面临的挑战，以及如何使用服务网格来解决这些挑战。

