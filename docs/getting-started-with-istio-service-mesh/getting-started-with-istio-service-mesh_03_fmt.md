# 3. 安装 Istio

在上一章中，我们了解了微服务架构及其挑战。您学到了编排引擎如何解决这些挑战，但要使解决方案更优雅且可复用，您需要一个服务网格。在本章中，我们将向您展示如何搭建 Istio 环境并理解 Istio 的基础知识。

## Istio 服务网格

如上一章所述，在使用微服务架构时，当您想要提供响应时，通过网络调用服务的可靠性会降低。为了简化流程，客户端应该能够在确保服务可用性的前提下动态发现服务。必须以一种方式发现服务，使得调用方服务同意所发现服务的 API 版本契约。在此基础上，调用方服务应处理网络调用期间发生的任何错误，重试任何失败的调用，并在必要时设置超时。这些步骤对于在微服务架构中创建顺畅的网络交互是必要的。此外，应用程序需要记录调用、对事务进行检测，并限制不同服务的访问。所有这些都会给应用程序内部带来额外的冗余工作，并且与应用逻辑没有太多关系。

仔细审视，所有这些问题和挑战都直接或间接地与网络通信相关。Istio 服务网格为服务间通信提供了一个基础设施层，抽象掉了网络复杂性和挑战。以下是 Istio 提供的核心功能：

- **弹性**：Istio 消除了在应用程序中编写熔断器代码的需求。它还负责处理服务的超时和重试机制，而应用程序无需感知这些。

- **安全**：Istio 通过支持基于 TLS 的加密（包括密钥管理）来处理访问控制。

- **遥测**：由于 Istio 是网络层上的抽象，它可以跟踪网络调用，从而追踪源自单一源的跨多个服务的调用，并且还可以收集围绕这些调用的指标。

- **服务发现**：在生产环境中运行的应用程序的主要需求之一是高可用性。这要求能够随着负载增加而扩展服务，并在不需要时缩减服务以节省成本。服务发现会追踪那些可用且准备好接收新任务的服务节点。如果一个节点不可用，服务发现会将其从可用节点列表中移除，并停止向该节点发送新任务/请求。

- **路由**：Istio 提供了灵活性，使得可以精细控制服务可用节点之间的流量。以下列表突出显示了 Istio 提供的基础支持：

  1. **负载均衡**：Istio 允许基于不同算法进行负载均衡，例如轮询、随机、加权和最少请求。

  2. **健康检查**：Istio 不仅关注节点可用性，在将节点纳入可用节点之前，还会检查服务是否已启动、正在运行并且仍在响应。

  3. **自动部署**：根据所使用的部署类型，Istio 以加权模式将流量引导至新节点。

图 3-1 展示了使用 Istio 时，服务与其节点之间发生的情况。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig1_HTML.jpg](img/483921_1_En_3_Fig1_HTML.jpg)

**图 3-1** Istio 特性

这些特性对于应用程序来说是必备的，将这部分功能从应用程序代码中剥离出来，可以使代码更加清晰，并消除不必要的模块和跨多种语言的冗余。接下来，让我们通过了解其架构，来看看 Istio 是如何实现这些功能的。

## Istio 架构

如前所述，Istio 的功能也可以在应用程序内部实现。Istio 使用了 **Sidecar** 模式，将这些功能提取为小型组件，并封装每个服务，从而对所有入站和出站请求进行观察、验证和记录。所有流量都被导向代理，代理根据规则或策略来决定流量应如何、何时以及是否应被部署到服务。利用这些规则，它还支持诸如故障注入、熔断和金丝雀部署等技术，而服务本身无需操心这些。

图 3-2 展示了 Istio 架构的不同组件。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig2_HTML.jpg](img/483921_1_En_3_Fig2_HTML.jpg)

图 3-2

Istio 组件

Istio 在逻辑上分为两大组件：数据平面和控制平面。

### 数据平面

数据平面负责转换、转发和监控进出每个实例的每一个网络数据包。顾名思义，它负责在服务网格中收集元数据。它拥有关键特性，例如健康检查、路由、服务发现、负载均衡、安全和遥测。正如前一章所讨论的，Sidecar 使用 Envoy 代理来处理所有这些关键特性。本质上，数据平面可以被视为部署在整个服务网格中的 Sidecar 代理。图 3-3 展示了数据平面的概览。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig3_HTML.jpg](img/483921_1_En_3_Fig3_HTML.jpg)

图 3-3

带有 Envoy Sidecar 的数据平面服务

如果数据平面处理了所有基本要素，那么控制平面又做什么呢？

### 控制平面

数据平面是一组相互独立的节点，而控制平面则将其构建成一个分布式系统。当发起一个网络请求时，代理不知道该连接到哪个其他代理。控制平面正是在网格中提供此信息的组件。当发现一个新服务时，控制平面会更新现有的服务列表，代理随后使用该列表来发现新服务的存在并引导流量。熔断、负载均衡、超时、安全信息等基本配置都存储在控制平面中。当有新部署发生时，数据平面虽然知道新节点何时准备好接受请求，但究竟是进行蓝绿部署还是逐渐转移流量，则由控制平面决定。

控制平面为数据平面提供策略和配置，而不触及网格中的任何网络数据包。图 3-4 展示了系统中网络数据包和元数据的流动。所有操作都在数据平面中进行，而配置则从控制平面获取。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig4_HTML.jpg](img/483921_1_En_3_Fig4_HTML.jpg)

图 3-4

控制平面引导请求并从数据平面接收元数据

数据平面在任何架构中都是存在的。数据平面中提到的大部分特性，在诸如 Nginx、HAproxy 和 Envoy 等流行项目中也都可用，如前一章所述。但这些都需要手动配置，或通过自编写脚本，或使用多个其他工具来设置。Istio 将所有这些功能整合在一起，提供了一个统一的平台，消除了样板配置，并提供了解决方案的持久性。Istio 使用四个主要组件来简化这些繁琐的任务。

## Mixer

`Mixer` 是一个与平台无关的组件。它提供了一种机制来收集服务的遥测数据，并实施授权策略。它将基础设施后端提供的基本支持功能（例如遥测捕获、配额执行、计费系统等）从 Istio 系统中抽象出来。服务通常为了获取这些细节而与基础设施后端紧密耦合，这导致需要遵循特定的协议，从而增加了限制和依赖性。

考虑一个将日志写入文件系统的服务示例。由于容器是易失的，服务日志可能会随时间丢失。为了解决这个问题，人们开始将日志发送到云服务。几个月后，可能想要引入一个具备日志搜索能力的新日志捕获器。传统上，需要修改服务以将日志同时发送到这两个日志服务，但理想情况下，服务应该只关心其自身的任务，而不是日志。Istio 负责收集这些数据，而 `Mixer` 则为 Istio 与基础设施后端交互提供了一个统一的抽象层。

图 3-5 展示了 `Mixer` 遵循的拓扑结构。所有请求都会先进行策略检查，之后，请求的遥测数据会被报告给 `Mixer`。该过程通过使用缓存和缓冲进行了优化。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig5_HTML.jpg](img/483921_1_En_3_Fig5_HTML.jpg)

图 3-5

请求被发送以进行策略检查，并报告遥测数据

基础设施后端可能依赖于基础设施提供商。为了使 `Mixer` 成为一个模块化且可扩展的组件，将其绑定到特定协议并要求基础设施提供商遵循该协议是不合适的。因此，`Mixer` 提供了称为`适配器`的通用插件。

#### 适配器

`适配器` 允许 `Mixer` 与基础设施后端交互，并使 Istio 的其余部分与提供商保持抽象。通过 `Mixer` 的配置来驱动要使用的 `适配器`，以便在运行时针对任何基础设施后端。以下是一些与不同后端交互的流行 `适配器`：

- **遥测后端**：帮助处理从 Pod 收集的遥测数据。

    1.  **StatsD**：将指标数据传送到 StatsD 监控后端。

- **授权后端**：帮助授权 Istio 网格内部和外部的任何请求。

    1.  **List**：对 IP 地址或正则表达式模式执行简单的白名单和黑名单检查。

- **配额后端**：帮助跟踪不同端点的配额。

    1.  **Redis Quota**：支持固定或滑动窗口算法的速率限制配额。顾名思义，它使用 Redis 来存储数据。

- **日志后端**：此适配器帮助处理和保存来自服务的日志。

    1.  **CloudWatch**：允许 `Mixer` 将指标传送到 Amazon CloudWatch，并将日志发送到 Amazon CloudWatchLogs。

    2.  **Fluentd**：将日志传送到 Fluentd 守护进程。

图 3-6 描绘了 `Mixer` 与基础设施后端的交互。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig6_HTML.jpg](img/483921_1_En_3_Fig6_HTML.jpg)

图 3-6

Istio 通过 Mixer 适配器与后端服务交互

由于 `Mixer` 与不同的基础设施后端交互，它如何决定将数据发送到哪个后端或从哪个后端请求数据呢？`Mixer` 本质上依赖于其可用的属性来做出这个决定。

## 属性

属性是定义请求特征的最小数据块。属性包括请求路径、请求目标 IP 地址、响应码、响应大小、请求大小等。`Mixer`处理这些属性，并根据配置触发对不同基础设施后端的调用。如图 3-7 所示，数据流从数据平面出发，通过`Mixer`传递到基础设施后端。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig7_HTML.jpg](img/483921_1_En_3_Fig7_HTML.jpg)

图 3-7：数据平面将属性发送至属性处理器或`Mixer`

`Mixer`接收属性后，通过适配器调用基础设施后端。但如前所述，需要定义配置来指定激活的适配器、如何将输入属性映射到适配器属性，以及哪些实例属性应被传送到哪些适配器。这属于`Mixer`配置模型的范畴。

### 配置模型

配置模型基于适配器和模板。模板定义了属性如何输入到适配器中。二者结合可实现三种类型的配置。

-   **处理器**：负责定义适配器的配置。以`StatsD`为例，请求计数可作为输入适配器的一个属性，这需要在配置中定义。

-   **实例**：定义实例属性如何映射到适配器输入。对于请求计数，实例配置指标可定义数值为 1（即每次请求计数一次）。

-   **规则**：现在我们已经知道要从实例中读取哪些属性，以及如何将这些属性映射到适配器属性。规则定义了何时执行这个流程。假设我们只想对某个特定服务推送请求计数，那么需要在配置的匹配规范中设定检查条件，例如 `destination.service.name == <Service Name>`。

这为运维人员提供了精细化的控制能力，让他们能够了解使用哪个基础设施后端，并在需要时添加或移除它，而无需对服务本身做任何更改，这极大地简化了开发人员的工作。

## Pilot

`Pilot`负责驱动流量。它能发现新路径、管理流量并处理死胡同。换句话说，它执行路由、提供服务发现，并支持超时、重试、熔断等功能。`Pilot`将特定平台的服务发现方式与`Istio`解耦，从而使`Istio`能够在多种环境中运行，例如`Kubernetes`、`Nomad`等。`Istio`在所有 Pod 的边车中使用`Envoy`代理来处理流量和配置。`Pilot`将流量相关的配置转换为`Envoy`配置，并在运行时推送给边车。图 3-8 展示了`Pilot`的架构及其工作原理。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig8_HTML.jpg](img/483921_1_En_3_Fig8_HTML.jpg)

图 3-8：`Pilot`架构

为了实现对每个服务的流量控制，`Pilot`为网格中的每个服务维护一个模型。对副本和服务的任何更新都会按服务维度在模型中进行跟踪。这有助于遵循一致的协议，在跨多个环境的数据模型中保持数据一致性。这也意味着环境适配器必须根据其资源可用的数据来操作，并将其转换为`Pilot`服务模型。

让我们考虑一个部署在`Kubernetes`上的网格示例。当`Kubernetes`创建一个新的 Pod 时，它会通知其适配器，适配器将有关服务新副本的信息存储到特定服务的模型中。然后，根据网络规则和配置，生成`Envoy`特定的配置，并且`Envoy` API 会通知边车进行新的服务发现。这里的关键点在于，由于环境适配器负责服务发现，服务可能分布在多个环境中，这意味着`Istio`可以跨多个环境部署网格。图 3-9 展示了从环境到`Istio`的元数据流。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig9_HTML.jpg](img/483921_1_En_3_Fig9_HTML.jpg)

图 3-9：`Istio`中的服务发现

在服务模型中，`Pilot`存储副本数量，并配置`Envoy`以支持不同类型的负载均衡，例如轮询、加权、随机等，这些功能并非环境提供方原生支持。

服务能够相互调用，从而确保可用性和响应性。但是，是否所有服务都能调用其他服务？这些服务是否应该通过未加密的连接进行通信？所有这些问题都由`Citadel`负责处理。

## Citadel

我们已经看到引入微服务如何改善应用程序的开发时间和性能，但这也带来了安全问题，因为网络连接已成为应用程序的一部分。必须保护这种连接免受常见的安全威胁，例如中间人攻击；因此，需要 TLS 支持。`Citadel`提供了在`Istio`网格内加密请求的功能。它还提供了网格内服务基于角色的访问控制。请注意，`Citadel`仅启用加密（即提供证书以实现服务间的安全连接），但此配置由`Pilot`推送给`Envoy`。

## Galley

可以将`Galley`视为管理平面。其核心职责是使用户和底层环境与`Istio`网格的配置输入相分离。`Galley`存储用户配置，进行验证，然后将其发送给`Pilot`以进行后续操作。

既然你已经对`Istio`架构有了基本了解，让我们看看如何在不同的环境中设置`Istio`。

## 设置 Istio

如前所述，`Istio`支持多种环境，例如`Kubernetes`、`Nomad`等。我们将把设置范围限定在`Kubernetes`上。在机器上安装`Istio`有两种方法：一种是使用`Helm`图表，另一种是快速演示安装。让我们来了解一下这两种方法。

### 使用 Helm 安装

`Helm`是运行在`Kubernetes`上的包管理器。它允许我们通过`Helm`图表定义应用程序结构。生产环境应采用此安装方式。它提供了自定义数据平面和控制平面组件的灵活性。`Helm`帮助我们生成配置文件，然后由`Kubernetes`控制器使用该文件进行安装。

#### 下载 Istio 版本

从`GitHub`下载`Istio`版本并设置`Istio`路径。

1.  从`GitHub`拉取`Istio`并安装。在撰写本文时，版本 1.2.2 是最新版本。

    ```
    curl -L https://git.io/getLatestIstio | ISTIO_VERSION=1.2.2 sh -
    ```

2.  将`Istio`路径添加到环境变量中。当前的`Istio`文件夹是`istio-1.2.2`。

    ```
    export PATH=$PWD/bin:$PATH
    ```

图 3-10 显示了在 Mac 机器上安装`Istio`的输出。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig10_HTML.png](img/483921_1_En_3_Fig10_HTML.png)

图 3-10：安装`Istio`版本

#### 安装 Helm

在不同平台上设置 Helm 的步骤各不相同，但无论哪种平台，过程都十分简单直接。

1. **在 macOS 上安装**：在 Mac 上，可以使用 Homebrew 来安装 Helm。

    ```
    brew install kubernetes-helm
    ```

2. **在 Ubuntu 上安装**：在 Ubuntu 上，使用 Snap 来安装 Helm。

    ```
    sudo snap install helm --classic
    ```

3. 将 Helm 初始化为客户端，以便获取远程仓库。

    ```
    helm init --client-only
    ```

安装好 Helm 后，我们需要将 `istio-release` 仓库添加到 Helm 中。这将包含 Istio 提供的 Chart。

1. 将 Istio 仓库添加到 Helm。

    ```
    helm repo add istio.io https://storage.googleapis.com/istio-release/releases/1.2.2/charts/
    ```

图 3-11 展示了安装过程。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig11_HTML.jpg](img/483921_1_En_3_Fig11_HTML.jpg)

图 3-11 安装 Helm

#### 安装 Istio

让我们使用 Helm 来安装 Istio。我们将使用在第一章 1 中创建的 Minikube Kubernetes 集群。请确保 Minikube 已启动并正在运行。图 3-12 展示了如何检查状态以及在 Minikube 关闭时如何启动它。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig12_HTML.jpg](img/483921_1_En_3_Fig12_HTML.jpg)

图 3-12 启动 Minikube Kubernetes

1. 我们将创建一个名为 `istio-system` 的命名空间，Istio 服务将部署在该命名空间下。

    ```
    kubectl create namespace istio-system
    ```

2. Istio 附带了 23 个自定义资源定义（CRD），可在配置 Istio 时使用。让我们使用 `kubectl` 来安装它们。请确保您位于 `istio` 文件夹内，因为 `install` 文件夹预期在当前目录下。

    ```
    helm template install/kubernetes/helm/istio-init --name istio-init --namespace istio-system | kubectl apply -f -
    ```

3. 验证所有 CRD 是否已正确安装。

    ```
    kubectl get crds | grep 'istio.io\|certmanager.k8s.io' | wc -l
    ```

4. `install` 文件夹中有多个配置文件可用。请查看 `install/kubernetes/helm/istio`。我们将使用 demo 配置文件，它允许我们体验 Istio 的大部分功能。

    ```
    helm template install/kubernetes/helm/istio --name istio --namespace istio-system \
    --values install/kubernetes/helm/istio/values-istio-demo.yaml | kubectl apply -f -
    ```

图 3-13 展示了安装输出。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig13_HTML.png](img/483921_1_En_3_Fig13_HTML.png)

图 3-13 使用 Helm 安装 Istio

### 无需 Helm 的演示安装

此安装方法更快、更简单，并允许使用 Istio 的大部分功能。无需安装任何其他第三方软件即可完成。请确保您位于 `istio` 文件夹内。

1. 所有 Istio 自定义资源定义都位于 Istio `init` 文件夹内。

    ```
    for i in install/kubernetes/helm/istio-init/files/crd*yaml; do kubectl apply -f $i; done
    ```

2. 我们允许 Istio 同时使用双向 TLS 和非 TLS 模式。`istio` 文件夹内的 `Istio-demo.yaml` 支持此配置。

    ```
    kubectl apply -f install/kubernetes/istio-demo.yaml
    ```

关于此安装过程及预期结果，请参考图 3-14。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig14_HTML.jpg](img/483921_1_En_3_Fig14_HTML.jpg)

图 3-14 使用 demo.yaml 在不使用 Helm 的情况下设置 Istio

### GKE 安装

在 GKE 上安装 Istio 与另外两种安装方法类似，只是需要额外安装一个工具。假设已为 GKE 项目启用 Kubernetes。请按照以下步骤操作：

1. 在本地机器上安装 `gcloud`。此工具有助于管理 GKE 上的资源。安装步骤在 Google Cloud 文档中，位于 [`https://cloud.google.com/sdk/docs/#deb`](https://cloud.google.com/sdk/docs/%2523deb)。

2. `kubectl` 可以使用 `gcloud` 安装。

    ```
    kubectl get svc -n istio-system
    ```

3. 设置已启用 Kubernetes 并计划安装 Istio 的项目 ID 和区域。

    ```
    gcloud config set project [PROJECT_ID]
    gcloud config set compute/zone [COMPUTE_ENGINE_ZONE]
    ```

4. 创建一个新集群。

    ```
    gcloud container clusters create istio-installation --machine-type=n1-standard-2 --num-nodes=2
    ```

5. 现在有一个 Kubernetes 集群可用于安装 Istio。请使用这两种方法中的任何一种来设置 Istio。

### 验证安装

安装完成后，让我们验证安装是否正确完成，这意味着所有服务都在运行且其 Pod 处于活动状态。

1. 查找 Istio 命名空间中所有正在运行的服务。

    ```
    kubectl get svc -n istio-system
    ```

图 3-15 展示了正在运行的服务。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig15_HTML.png](img/483921_1_En_3_Fig15_HTML.png)

图 3-15 Istio 中正在运行的服务

1. 确保 Istio 系统中所有 Pod 都已启动并运行。

    ```
    kubectl get pods -n istio-system
    ```

图 3-16 展示了预期输出。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig16_HTML.jpg](img/483921_1_En_3_Fig16_HTML.jpg)

图 3-16 Istio 中正在运行的 Pod

现在，我们已经拥有一个准备好部署应用程序的 Istio 环境。让我们来看看这些服务。

### Istio 服务

大多数服务都很直观，可以与本章前面讨论的组件关联起来。`Citadel`、`Galley`、`Pilot`、`Policy` 和 `Telemetry` 是其中的一部分。演示安装提供了以下额外服务：

- `Grafana`：该服务将来自不同服务的数据呈现在仪表板中，用于分析和监控。它是监控集群内情况的一个出色工具。

- `Kiali`：该服务跟踪服务网格中的服务、它们之间的连接方式、数据流向以及各自的性能。当某个微服务宕机或影响网格整体性能时，这是一个绝佳的检查工具。

- `Jaeger`：该服务用于监控和排查分布式系统中的事务。它有助于进行性能和延迟优化。

- `Prometheus`：这是一个流行的基于指标的开源系统监控和警报工具包。它具有强大的数据模型和查询语言，可以分析应用程序和基础设施。

- `Tracing` 和 `Zipkin`：这些工具用于跟踪跨分布式系统的请求。

现在，我们已经拥有一个准备好部署应用程序的 Istio 环境，但在继续创建部署之前，让我们先了解一些重要的 Istio 命令和 CRDs。

## 与 Istio 协同工作

在安装过程中，我们在 Kubernetes 集群之上安装了大量自定义资源定义，后续章节将使用这些定义来实际体验 Istio 的功能。下面我们来了解其中几个，并明确它们的作用。

-   `VirtualServices`（虚拟服务）：该定义规定了服务在向其他主机发起调用时需遵循的一组流量规则。这些规则指明了在调用时应用规则前需要匹配的条件。

-   `DestinationRules`（目标规则）：该定义在路由完成后生效，涵盖负载均衡、连接池大小等基本配置。

-   `ServiceEntries`（服务条目）：该定义向 Istio 服务注册表中添加条目，以便自动发现的服务能够访问到手动定义的服务。它配置了服务的地址、协议、端口等基础信息。当服务网格外存在服务时，该功能尤为实用。

-   `Gateways`（网关）：可将其视为置于服务网格入口处的负载均衡器，监听指定端口上的外部连接，并将流量分发至网格内部。

-   `EnvoyFilters`（Envoy 过滤器）：利用此工具，可以在 Pilot 已生成的配置之上定义 Envoy 代理专用的过滤器。换言之，它能在 Istio 无法自动纠错的情况下修改网格流量，因此使用时需格外谨慎。

-   `Policies`（策略）：此工具强制执行规则，例如对服务的流量进行限速、重写请求头、对服务访问进行黑名单和白名单管理。

安装过程中还定义了许多其他 CRD，但以上列出的是最常见且最常用的。我们将在本书的后续章节中使用它们。

## 使用 Istio 命令行工具

现在，我们已经使用`kubectl`部署了服务，并配置了Istio来处理与服务网格相关的所有任务。Istio自带了专用命令行工具，为配置Istio设置提供了灵活性。调试应用的首要方法是查看日志，但若要深入排查，`istioctl`允许我们调试和诊断网格中的每个部署。下面我们来了解一些有助于应用调试和设置的`istioctl`命令。

### authn

这是一个命令行参数，用于与Istio身份认证策略进行交互。例如，我们检查一个Istio Pod上的`tls-authentication`设置。我们将在第10章详细讨论身份认证。

```
istioctl authn tls-check
```

### deregister

这是一个命令行参数，用于从其注册的服务中注销现有的IP地址。当需要强制从服务中移除某个Pod时，会用到此命令。

```
istioctl deregister  
```

### register

这是一个命令行参数，用于将Pod注册到服务中。

```
istioctl register   
```

### experimental

此命令用于探索`istioctl`的功能，并生成可修改或废弃的实验性命令。它允许在四个领域进行实验。

#### experimental auth

此命令用于与网格中的身份认证和授权策略进行交互。

```
istioctl experimental auth check
```

#### experimental convert-ingress

此命令将Kubernetes Ingress尽力转换为`VirtualService`配置。转换结果是Istio配置的起点。少数场景下会生成警告，提示转换可能失败，需要人工干预。考虑清单3-1中的Ingress示例。我们尝试将其转换为`VirtualService`。

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
name: gateway
spec:
rules:
- http:
paths:
- path: /
backend:
serviceName: frontendservice
servicePort: 80
清单 3-1
Ingress 配置示例 ingress-smaple.yaml
```

图3-17展示了将Ingress转换为Istio `VirtualService`后生成的输出。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig17_HTML.jpg](img/483921_1_En_3_Fig17_HTML.jpg)

图3-17

将Ingress配置转换为Istio VirtualService

#### experimental dashboard grafana

使用`istioctl`可以轻松查看Grafana仪表盘。

```
istioctl experimental dashboard grafana
```

此命令会为Grafana服务设置代理，并通过随机端口在网页浏览器中访问。图3-18和图3-19展示了命令和仪表盘。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig19_HTML.jpg](img/483921_1_En_3_Fig19_HTML.jpg)

图3-19

Grafana仪表盘显示在随机端口上，此处为53869

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig18_HTML.jpg](img/483921_1_En_3_Fig18_HTML.jpg)

图3-18

展示Grafana仪表盘的请求

在当前设置中，Envoy、Jaeger、Kiali、Prometheus和Zipkin也有类似的仪表盘。

#### experimental metrics

此命令打印Kubernetes中指定服务的指标。该功能依赖于Prometheus。当请求服务指标时，此命令会向Prometheus发起一系列关于指标的请求并打印结果。

```
istioctl experimental metrics
```

### kube-inject

该工具通过将Envoy边车注入到任何现有的Kubernetes资源中，将Kubernetes配置转换为Istio配置。对于不支持的资源，配置将保持不变。让我们从第1章中选取一个部署，尝试将Kubernetes配置转换为Istio配置（参见清单3-2）。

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
清单 3-2
示例入口配置 ingress-smaple.yaml
```

清单3-3展示了转换后的配置。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: webapp
  name: webapp-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  strategy: {}
  template:
    metadata:
      annotations:
        sidecar.istio.io/status: '{"version":"761ebc5a63976754715f22fcf548f05270fb4b8db07324894aebdb31fa81d960","initContainers":["istio-init"],"containers":["istio-proxy"],"volumes":["istio-envoy","istio-certs"],"imagePullSecrets":null}'
      creationTimestamp: null
      labels:
        app: webapp
    spec:
      containers:
      - image: web-app:4.0
        imagePullPolicy: Never
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 120
        name: webapp
        ports:
        - containerPort: 5000
        readinessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 40
        resources: {}
      - args:
        - proxy
        - sidecar
        - --domain
        - $(POD_NAMESPACE).svc.cluster.local
        - --configPath
        - /etc/istio/proxy
        - --binaryPath
        - /usr/local/bin/envoy
        - --serviceCluster
        - webapp.$(POD_NAMESPACE)
        - --drainDuration
        - 45s
        - --parentShutdownDuration
        - 1m0s
        - --discoveryAddress
        - istio-pilot.istio-system:15010
        - --zipkinAddress
        - zipkin.istio-system:9411
        - --dnsRefreshRate
        - 300s
        - --connectTimeout
        - 10s
        - --proxyAdminPort
        - "15000"
        - --concurrency
        - "2"
        - --controlPlaneAuthPolicy
        - NONE
        - --statusPort
        - "15020"
        - --applicationPorts
        - "5000"
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: INSTANCE_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        - name: ISTIO_META_POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: ISTIO_META_CONFIG_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: ISTIO_META_INTERCEPTION_MODE
          value: REDIRECT
        - name: ISTIO_META_INCLUDE_INBOUND_PORTS
          value: "5000"
        - name: ISTIO_METAJSON_LABELS
          value: |
            {"app":"webapp"}
        image: docker.io/istio/proxyv2:1.2.2
        imagePullPolicy: IfNotPresent
        name: istio-proxy
        ports:
        - containerPort: 15090
          name: http-envoy-prom
          protocol: TCP
        readinessProbe:
          failureThreshold: 30
          httpGet:
            path: /healthz/ready
            port: 15020
          initialDelaySeconds: 1
          periodSeconds: 2
        resources:
          limits:
            cpu: "2"
            memory: 1Gi
          requests:
            cpu: 10m
            memory: 40Mi
        securityContext:
          readOnlyRootFilesystem: true
          runAsUser: 1337
        volumeMounts:
        - mountPath: /etc/istio/proxy
          name: istio-envoy
        - mountPath: /etc/certs/
          name: istio-certs
          readOnly: true
      initContainers:
      - args:
        - -p
        - "15001"
        - -u
        - "1337"
        - -m
        - REDIRECT
        - -i
        - '*'
        - -x
        - ""
        - -b
        - "5000"
        - -d
        - "15020"
        image: docker.io/istio/proxy_init:1.2.2
        imagePullPolicy: IfNotPresent
        name: istio-init
        resources:
          limits:
            cpu: 100m
            memory: 50Mi
          requests:
            cpu: 10m
            memory: 10Mi
        securityContext:
          capabilities:
            add:
            - NET_ADMIN
          runAsNonRoot: false
          runAsUser: 0
      volumes:
      - emptyDir:
          medium: Memory
        name: istio-envoy
      - name: istio-certs
        secret:
          optional: true
          secretName: istio.default
status: {}
```

清单 3-3 已注入边车的 Kubernetes 部署

### `proxy-config bootstrap|cluster|endpoint|listener|route`

该工具用于检索 Pod 中 Envoy 实例的 Bootstrap、集群、端点、监听器或路由特定配置的信息。

### `validate`

该命令用于在将 Istio 配置应用到网格之前对其进行验证。让我们验证清单 3-3 中的输出。图 3-20 显示了该文件产生的一个警告，因为我们尚未为部署添加版本。

![../images/483921_1_En_3_Chapter/483921_1_En_3_Fig20_HTML.jpg](img/483921_1_En_3_Fig20_HTML.jpg)

图 3-20 对生成的 Istio 配置进行验证

这些命令有助于在服务网格中创建、修改、注入和操作 Istio 配置。

### 总结

在本章中，我们深入探讨了 Istio 架构，你了解了控制平面和数据平面解耦如何有助于组织配置和数据流。我们介绍了负责配置的控制平面组件 Mixer、Pilot、Citadel 和 Galley，并展示了它们如何组织数据流以及如何将多个 Pod 转换为分布式系统。我们还学习了如何通过 Helm chart 在本地机器和 GKE 上设置 Istio，而无需任何第三方软件。我们简要介绍了一些重要的 Istio CRD。此外，我们还对 Istio CLI 工具有了初步了解，该工具将在后续章节中被广泛使用。在下一章中，我们将深入探讨 Istio CRD `VirtualService`，并提供一些如何创建 Istio 网格的示例。