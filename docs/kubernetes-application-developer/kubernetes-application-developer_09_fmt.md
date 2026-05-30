# 构建 SaaS 解决方案

前几章已经介绍了安全、监控、部署、存储、网络和计算等方面的构建块模块。本章将整合所有模块，从零开始构建一个 SaaS 解决方案。您从本书中学到的所有内容都将在此得到检验，因为您将解决一个实际用例：设计、开发、测试、部署和发布一个基于 SaaS 的软件方案。在此过程中，请充分利用云服务提供的功能，仅构建那些能为产品增加价值的组件。云的核心是避免重复造轮子，专注于核心创意或业务逻辑，使您的产品成为一个易于部署、集成、扩展且成本效益高的真正的云原生解决方案。

![](img/511560_1_En_6_Fig1_HTML.jpg)

一个被分为四部分的圆形示意图。中心写着"云原生"，四个部分分别标注着"DevOps"、"持续交付"、"容器"和"微服务"。

**图 6-1** 云原生实践

## 概述

首先，我们来讨论什么是 SaaS 解决方案。SaaS 代表 *软件即服务*，是云服务的一种形式。`Office 365` 就是微软提供的一个基于 SaaS 的解决方案示例，用户只需使用一个瘦客户端，就能在全球任何地方使用其任何服务。在基于 SaaS 的模式中，整个软件及其服务都在云端运行。用户需要一个客户端来访问并使用该软件。计费通常基于使用量或订阅模式，并且软件本身是多租户的，以便多个组织可以使用同一解决方案。提供该解决方案的组织负责处理隐私、数据保护、授权和备份等事务。升级、正常运行时间和维护等基本功能也属于拥有该解决方案的组织职责范围。用户除了使用软件服务外，几乎无需操心其他任何事情。

![](img/511560_1_En_6_Fig2_HTML.jpg)

一幅插画，中间写着 "SaaS"，周围有电脑、工具、图表等各种涂鸦。

**图 6-2** SaaS 解决方案

由于 SaaS 解决方案几乎消除了最终用户的所有障碍，因此设计一个 SaaS 解决方案是复杂且具有挑战性的。它必须涵盖从计算到安全的几乎所有方面。设计 SaaS 解决方案需要谨慎的步骤和时间。工程师们必须进行头脑风暴，找出解决方案中所有可能的情况，避免遗漏任何环节。疏忽可能在长远来看造成重大障碍或损失。想象一下，一个 SaaS 解决方案虽然非常安全且符合几乎所有标准，但速度太慢，那也行不通。

![](img/511560_1_En_6_Fig3_HTML.jpg)

一幅插画，一个云朵内写着 "SaaS"，云朵分出分支指向清单、圆柱体、消息图标、计量图标、图表等图示。

**图 6-3** SaaS 解决方案的类型

## 阶段开发

请记住，在运行解决方案时，不可能设计出一个完美无缺的方案。总会有在设计阶段未曾发现的新情况。通常，初期会进行*概念验证*来缩小这些情况的范围，然后可以通过修改用于创建 POC 的设计来加以纠正。通常，只有少数工程师会尝试以最小的投入搭建解决方案，并模拟验证其可行性。POC 是一个重要阶段，因为它能在紧凑的时间内将您的设计变为现实，帮助您重新设计以使其更健壮。如果设计不可行且 POC 失败，则可以决定放弃该用例或重新设计。经验法则是，用初步设计进行 POC 来验证它，并且通常不要让整个团队都参与，因为这只是概念阶段，此时一切都不确定。

![](img/511560_1_En_6_Fig4_HTML.jpg)

一幅插画，圆圈内写着 "POC"，下方注明 "概念验证"。

**图 6-4** 应用程序的 POC 阶段

一旦 POC 通过且设计保持不变，就可以着手将其产品化。随后组建开发团队。采用敏捷业务模型，创建史诗、用户故事、任务和子任务。Scrum Master 通常与设计软件解决方案的架构师进行同步。产品开发是启动 SDLC 流程的阶段，工程师们在此阶段了解他们要构建的内容。测试团队也会在高层次上参与进来，了解他们要测试的产品。产品开发阶段风险相对较低，但耗时较长，因为创建工作流程、让所有人了解情况以及启动项目都需要时间。

## 产品概览

现在您应该了解了工作流程，那么让我们开始进入构建 SaaS 解决方案的阶段。对于这个案例，您的任务是开发一个 SaaS 解决方案：一个书店，任何用户都可以通过支付月度服务费来阅读书籍。这个 SaaS 解决方案允许任何用户访问 Web 应用的主页、注册、支付服务费用，然后开始使用门户网站打开商店中的任意书籍。作家可以上传他们的书籍到书店供人阅读。管理员可以从图书馆中删除书籍。以下列出了关键项。

-   用于运营在线书店的 SaaS 解决方案

-   用户可以是三种类型

    -   阅读书籍的 **读者**

    -   在门户上发布书籍的 **作家** (有年龄限制)

    -   管理书店的 **管理员**

-   用户可以注册并每月付费来阅读书籍。

让我们开始该解决方案的逐步设计阶段。第一件事是划分每个领域。

### 认证与授权

这是入口阶段，用户需要登录或注册才能进入门户，因此需要一定的认证机制。你还需要为多种类型的用户设置角色：读者、作者和管理员。随着解决方案的发展，不同类型的读者、作者和管理员还可以拥有子类别，例如超级管理员、图书管理员，甚至是图书内容审核员。这些用户可以作为系统中的角色存在，每个用户携带一个角色，用于标识进入系统的是哪种类型。如果系统中出现了新型用户，你可以为他们创建新的角色。

`IAM`，即*身份访问管理*，是几乎所有云服务商都提供的服务，并且非常适合此用例。还有一些其他身份访问提供商，例如`Auth0`，它负责访问管理部分，需要通过插件集成到系统中。`IAM`是云平台提供的一项服务，因此每个云服务商（如 GCP、AWS、Azure 或 IBM）都有不同的实现方式。从云服务商目录中选择`IAM`有助于分解授权、认证和`RBAC`工作，从而更专注于应用程序的核心业务价值。

### 存储

该产品涉及到存储书籍，并让用户在图书馆中点击书籍时进行阅读。因此，产品主要保存书籍，而对象存储非常适合此用例，因为它专为多媒体文件设计，而书籍通常采用 PDF 和 Word 格式。在存储模块中，你还拥有元数据，其中包含作者、出版日期等信息。元数据用于书籍的索引和搜索。会存储一个示例 PDF，用于展示书籍的预览片段。所有云服务商都提供块存储服务，因此你可以直接使用该服务来存储数据。

你需要一个数据库来处理应用存储（如图书馆），包括书籍数量和商店中显示的标题。让我们使用一个简单的`MySQL`数据库，每个云服务商都将其作为一项服务提供。使用托管服务而不是创建单独的数据库实例更好，因为云服务商会负责扩展、备份和升级等事宜。在与应用程序集成时，你需要依赖数据库`SDK`，因为解决方案应始终保持云无关性。

### 计算

业务逻辑应用程序，包括 UI、`API`以及组成该解决方案的其它一些服务，都可以放在独立的容器中，以便你采用微服务架构。微服务架构的优势之一是每个服务都可以独立开发。此外，这也提供了一个好处：如果某个组件出现故障，可以单独处理。如果需要新功能，可以在同一系统中添加一个新组件作为新的微服务。还需要复制、负载均衡、回滚和蓝绿部署等功能。因此，你使用`Kubernetes`集群进行计算。此外，由于每个组件都是独立的服务，它们之间通过`gRPC`进行通信。

### 基础设施

为了将整个基础设施部署到云上，我们使用`Terraform`，因为它与云平台无关，并为你提供一个`IaC`接口，该接口可以像代码一样存储，然后复用来创建环境（例如开发、测试、生产等）。最后，为了将应用程序部署到 Kube 集群上，你可以创建一个 Helm Chart 并将其添加到`CI/CD`管道中。

### 监控

`Prometheus`和`Grafana`为`K8s`集群构建了一个强大的监控系统。利用`Grafana`仪表盘来显示资源消耗、使用率和延迟指标。如果某个服务出现问题，可以设置仪表盘和告警。通知可以根据偏好发送到 Slack 频道，甚至发送到邮箱。

### 备份

请注意以下产品数据。

*   应用程序

    *   配置文件

    *   代码库

    *   元数据

    *   日志

*   用户数据

    *   书籍

    *   用户信息

运行应用程序的 Pod 是无状态的，因此配置可以来自 Kube 对象的`configMap`。PV 卷的备份由云服务商提供。我们使用`GitHub`托管代码库，因为可以确保代码库得到备份并全天候可用。对于日志备份，同样可以利用云服务商的内置服务。请注意，应用程序会将日志转储到文件或`stdout`中，云服务商需要负责抓取这些记录。我们不会修改代码库来适配云平台，因为目标是尽可能使应用程序保持云无关性。

### Security

TLS is enabled by default for each microservice. Communication between microservices is always secure. Security is paramount, right? To start a service with TLS enabled, you need certificates. This means if you have ten services, you need ten certificates, as it's a one-to-one mapping. This approach to running applications is not scalable because you have to manage these certificate mappings, leading to operational difficulty and complexity. You've already learned about the `Istio` and `mTLS` systems, so let's use them to enable TLS for communication. Additionally, from a frontend perspective, end users access the application via an address, and you use the `ingress` controller in K8s, which listens only on port 443 and does not support non-HTTPS traffic.

From an application and use-case perspective, you are trying to traverse every computing domain and address the system's behavior and characteristics in that specific domain. For example, you now know to use the `RBAC` system from an identity perspective, while the authentication protocol is `OAuth2`. Similarly, all storage needs use block storage services, and all computing needs to happen on containers, with Kubernetes as the *container orchestration engine* (`COE`). This exercise helps you identify the tools, technologies, and mechanisms involved in building this SaaS solution. Let's gather this information to create the content shown in Figure 6-5.

![](img/511560_1_En_6_Fig5_HTML.jpg)

The flow diagram starts with Source Code, followed by Docker Registry containing Application Images, a box containing KBS, UI, gRPC, and API, with MySQL pointing to the API of another box containing KBS, UI, and gRPC. The user is at the bottom left, pointing to Auth0, which then points to the UI of the first box.

**Figure 6-5** Digital Book Store

Everything I've discussed is shown in Figure 6-5. Creating a diagram is very important because it tells you what's missing from the system. The diagram includes two K8s clusters. Multiple clusters are used to handle situations where, if one Availability Zone in a region fails, another site has a replica. Thus, traffic can be migrated from Environment A to Environment B. Setting up disaster recovery can be used for Blue-Green deployment techniques. In a failure scenario, if the application is not functioning correctly in Environment A, traffic can be switched to Environment B. All this is done via a `CI/CD` pipeline. You can build the pipeline using tools like `Travis` and `Jenkins`, and deploy the infrastructure using `Terraform` and `Helm`. Source code comes from GitHub, and releases are created based on branches and tags.

In a real-world scenario, there would be many discussions and reviews, which is beneficial as it helps handle all possible edge cases that might be missed. Then, these comments are incorporated into the product design, creating a new version of the design document. For example, the Docker Registry was not mentioned in the initial discussion but was added to Figure 6-5 to simulate the scenario.

Let's simulate a review. Suppose someone on the team points out that from a storage perspective, the Registry was not considered. Adopt that review comment and add a Docker Registry.

Now that the design phase is complete, let's move on to implementation. In a real scenario, there is a POC (Proof of Concept) phase, which is skipped in this book. A POC is similar to the implementation phase but with less time invested in quality; its goal is to turn the design into reality as quickly as possible. The goal of a POC is to verify if the solution works, not to ensure everything is developed sequentially.

If you skip the POC phase in a real scenario, you might encounter major pitfalls during the implementation phase. For example, changing the design during the implementation phase is not a good idea because the entire team needs to understand the new design changes. Modifying the design causes confusion and can degrade the quality of development.

## Implementing the Book Store

Now, let's move to the implementation phase, step by step. First, you need to create the infrastructure on the cloud provider of your choice. For this chapter, I have chosen `GCP`, but you are free to choose any provider. To create resources on the cloud, you use `Terraform`, adopting the `IaC` (Infrastructure as Code) pattern for all operations. The scripts for creating the resources are located in the `tf` directory of the git repository and are suitable for `GCP`. If you use a different cloud, these scripts may not work directly without some modifications. IaC code link: [`https://github.com/prateek2408/BookExamples/tree/main/tf`](https://github.com/prateek2408/BookExamples/tree/main/tf).

To make the application run, you need the following resources.

*   **Kubernetes Cluster**: A cluster on which the application runs in a microservices architecture. In `GCP`, the managed K8s cluster service is called `GKE` (Google Kubernetes Engine). This use case will utilize this managed service.

*   **Container Registry**: A registry to store all container images. Since all microservices running on the K8s cluster are containers, you need this service. `GCR` (Google Container Registry) is a service that can store all container images. `GCP` also has `Artifact Registry`, which is the evolved version of `GCR`.

*   **Database**: You need a database to store all user-related data and book information. `GCP` provides a managed service called `Cloud SQL` for hosting `MySQL` databases.

Now that you know the required resources, let's start creating them using `Terraform`. First, use `terraform init`, `plan`, and `apply` to create the resources on the cloud. The code for creating the resources is located at [`https://github.com/prateek2408/BookExamples/tree/main/tf`](https://github.com/prateek2408/BookExamples/tree/main/tf).

Once `terraform apply` succeeds, you should see output similar to the following block.

```
=====================================================================
google_sql_database_instance.mysql: Still creating... [10m30s elapsed]
google_sql_database_instance.mysql: Still creating... [10m40s elapsed]
google_sql_database_instance.mysql: Still creating... [10m50s elapsed]
google_sql_database_instance.mysql: Creation complete after 10m57s [id=book-store-db]
Apply complete! Resources: 1 added, 1 changed, 0 destroyed.
=====================================================================
```

Assuming the resources have been created on the cloud, next, connect to the K8s cluster from the `kubectl` CLI. First, you need the `kubeconfig` file, which can be obtained from the cloud provider via various interfaces like CLI or UI. Since you are using `GCP`, you can get it via the `gcloud` CLI. The steps will differ if you use a different cloud provider, but once you have the `kubeconfig` file, the subsequent operations are the same.

The command in `GCP` to generate a `kubeconfig` via the CLI is `gcloud container clusters get-credentials <K8S_CLUSTER_NAME> --region <REGION> --project <PROJECT_NAME>`.

Once you have the `kubeconfig` file, you can create the deployment on the K8s cluster. But before proceeding further with that, let's discuss what this deployment consists of.

*   **UI (User Interface)**: This is the frontend part, hosting the web-based user interface. It is developed using the React framework, and the codebase is hosted at [`https://github.com/prateek2408/BookExamples/bookStore/UI`](https://github.com/prateek2408/BookExamples/bookStore/UI).

*   **API (Application Programming Interface)**: The `API` is a server that listens for incoming requests and performs the operations expected for the bookstore. These operations can be creating, listing, managing books, etc.

整个应用程序托管在 [`https://github.com/prateek2408/BookApplication`](https://github.com/prateek2408/BookApplication) 上。通过使用 `Helm chart`，该应用程序被部署在 `Kube` 集群上。一旦应用程序进入运行状态，您将看到类似于图 6-6 所示的界面。

![桌面截图，显示书架照片和一本插入中间的书本插图。照片下方是各种书籍的图片、书名、价格以及“加入购物车”按钮。](img/511560_1_En_6_Fig6_HTML.jpg)

**图 6-6**——样例书店

## `BookInfo` 应用

让我们来看另一个例子并部署一个轻量级应用程序。部署此应用程序的目的是展示如何在 `Kubernetes` 中使用服务网格。

此示例部署了一个样例应用程序，它由四个独立的微服务组成，用于演示 `Istio`（服务网格）的各种功能。

该应用程序显示一本图书的信息，类似于在线书店的单一目录条目。页面上展示的是图书描述、图书详情（`ISBN`、页数等）以及一些图书评论。

`BookInfo` 应用程序被划分为四个独立的微服务。

*   `productpage`：`product page` 微服务调用 `details` 和 `reviews` 微服务来填充页面。

*   `details`：此微服务包含图书信息。

*   `reviews`：此微服务包含图书评论。它同时也会调用 `ratings` 微服务。

*   `ratings`：`ratings` 微服务包含伴随图书评论的图书评分信息。

`reviews` 微服务有三个版本。

*   `v1` 版本不调用 `rating` 服务。

*   `v2` 版本调用 `rating` 服务，并将每个评分显示为一到五颗黑色星星。

*   `v3` 版本调用 `rating` 服务，并将每个评分显示为一到五颗红色星星。

应用程序的端到端架构如图 6-7 所示。

![流程图从指向包含产品页面的 Python 服务的请求开始，该产品页面分支出包含 reviews-v1、v2 和 v3 的 Java 服务以及包含 details 的 Ruby 服务。reviews-v2 和 v3 包含四颗星，标记为 ratings。](img/511560_1_En_6_Fig7_HTML.jpg)

**图 6-7**——应用程序概览

此应用程序使用多种语言编写。值得注意的是，这些服务对 `Istio` 没有依赖性，但构成了一个令人兴奋的服务网格示例。这是因为 `reviews` 服务包含多种服务、语言和版本。

### 安装 `Istio`

按照以下步骤在您的集群上部署 `Istio`。这些步骤来自于 `Istio` 的官方文档：[`https://istio.io/latest/docs/setup/getting-started/`](https://istio.io/latest/docs/setup/getting-started/)。

### 部署应用程序

要运行此 `Istio` 示例，无需对应用程序本身进行任何更改。相反，您只需在启用了 `Istio` 的环境中配置并运行服务，并在每个服务旁边注入 `Envoy` 边车。最终的部署结果如图 6-8 所示。

![流程图从请求和入口网关 envoy 开始，指向包含产品页面的 Python 服务，该产品页面分支出包含 reviews-v1、v2 和 v3 的 Java 服务以及包含 details 的 Ruby 服务。reviews-v2 和 v3 包含四颗星，标记为 ratings。所有这些框内都有一个标记为 envoy 的细长矩形。](img/511560_1_En_6_Fig8_HTML.jpg)

**图 6-8**——应用程序流量流

#### 边车魔法

所有微服务都与一个 `Envoy` 边车打包在一起，该边车拦截服务的传入和传出调用，提供必要的钩子，以便通过 `Istio` 控制平面从外部控制路由、遥测收集以及整个应用程序的策略执行。

#### 启动应用程序服务

如果您使用 `GKE`，请确保您的集群至少包含四个标准 `GKE` 节点。如果您使用 `minikube`，请确保您至少有 4 GB 的内存。

切换到 `Istio` 安装的根目录。

默认的 `Istio` 安装使用自动边车注入。将托管应用程序的命名空间标记为 `istio-injection=enabled`。

```bash
$ kubectl label namespace default istio-injection=enabled
```

使用 `kubectl` 命令部署您的应用程序。

```bash
$ kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.13/samples/bookinfo/platform/kube/bookinfo.yaml
```

该命令启动 `BookInfo` 应用程序架构图中显示的所有四个服务。`reviews` 服务的所有三个版本（`v1`、`v2` 和 `v3`）都已启动。

在实际部署中，新的微服务版本会随着时间的推移而部署，而不是同时部署所有版本。

确认所有服务和 `Pod` 均已正确定义并正在运行。

**图 6-9**

![一个 4 列 5 行的表格。列标题为：名称、类型、集群 IP 和外部 IP。名称列下包含 details、ratings、reviews 等信息，其他列填写了相应的信息。](img/511560_1_En_6_Fig9_HTML.jpg)

**图 6-10**

![一个 5 列 6 行的表格。列标题为：名称、就绪、状态、重启次数和年龄。名称列下包含 details、ratings、reviews 等信息，其他列填写了相应的信息。](img/511560_1_En_6_Fig10_HTML.jpg)

要确认 `BookInfo` 应用程序正在运行，请从某个 `Pod`（例如从 `ratings`）通过 `curl` 命令向其发送请求。

```bash
$ kubectl exec "$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o ".*"
Simple Bookstore App
```

#### 应用默认目标规则

`Istio` 中的目标规则有助于将流量从一个微服务路由到另一个微服务。

以下是定义 `BookInfo` 应用程序目标规则的示例 `YAML`。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: productpage
spec:
  host: productpage
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: ratings
spec:
  host: ratings
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: details
spec:
  host: details
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

通过目标规则，您可以指定当流量到达某个微服务（例如 `ratings`）时，如何在 `rating` 服务的多个版本（即 `v1`、`v2`）之间进行选择。

### 访问应用

最后，到了通过 Istio 网关访问应用的时候了。在安装 Istio 时，您也启用了网关，它充当着入口控制器。此入口控制器允许访问书店。

网关通常用于处理入站流量，但也可用于管理出站流量。出口网关允许您为离开网格的流量配置一个独立的出口节点，限制哪些服务可以访问外部网络，或提供对出口流量的安全控制，以增强网格安全性。

网关还可用于设置内部代理。

运行以下命令来查找入口主机和端口。

```
export INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')
export SECURE_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="https")].port}')
export TCP_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="tcp")].port}')
```

最后，访问应用，您应该会看到类似于图 6-11 的内容。

![](img/511560_1_En_6_Fig11_HTML.jpg)

一张桌面屏幕截图，标题为《错误的喜剧》。左侧列出了书籍详细信息，如类型、页数和语言，右侧是书评。右上角有一个登录按钮。

**图 6-11** 书籍信息页面

## 总结

天下没有不散的筵席，这本书《Kubernetes 应用程序开发者》也是如此。我尽力将所有细节汇集于一处，并希望它能增进您的理解。从云计算基础入门到成为 Kubernetes 的高级开发者，您已经走过了很长的路。云计算是一个快速发展的、不断变化的领域，因此本书的内容可能很快就会过时，但其核心概念保持不变。

本书的主要内容灵感来源于开源工具文档，主要是 Kubernetes、Istio、Docker 和其他社区。我希望您能够运用通过本书传授给您的知识和经验。正如我所说，如果您阅读的是电子书版本，那么您已经是一个活跃的云用户了。:) 因为这是我的第一本书，任何建议或反馈都深受欢迎。我希望未来能编写更多与云和一般计算相关的书籍。

## 索引

A

- Amazon Elastic Kubernetes Service (EKS)
- Apache 2.0
- Apache HTTP 服务器
- `apache.mario.com`
- Apache 服务器
- 应用监控
- 应用程序，Kubernetes（ConfigMap，CronJob，部署，Job，命名空间，PVC，Pod，Python 客户端，YAML，ReplicaSets，secrets，服务）
- 基于属性的访问控制（ABAC）
- 认证
- 授权
- Azure Kubernetes Service (AKS)

B

- Bitbucket
- 蓝绿部署技术
- BookInfo 应用程序（应用服务，书评，目标规则，详情，端到端架构，网关，微服务，产品页面，评分微服务，版本书评微服务）
- Borg
- 业务逻辑应用

C

- 资本支出（CAPEX）
- 聊天应用
- Chat-UI，安全与监控（授权与访问，监控与告警，威胁处理）
- 基于 CLI 的工具
- 基于云的聊天应用
- 云计算（FaaS，无故障技术，IaaS，iPaaS，Kubernetes 赋能，PaaS，SaaS，存储服务）
- 云系统
- 集群级实践，K8s 安全（允许互联网访问，应用程序/工作负载，容器镜像仓库，Pod 间通信，命名空间，网络策略，RBAC，运行时，用户与组，版本升级）
- 集群范围的权限
- 命令行界面（CLI）
- 计算设备
- ConfigMap
- 容器镜像
- 容器化
- 容器编排引擎（COE）
- 容器镜像仓库
- 容器运行时环境（CRE）
- 持续集成（CI）（特定应用 CI，持续交付 CI 周期，创建测试系统，流程冲刺）
- 持续集成/持续部署（CI/CD）（自动化基础，持续交付（CD）*与* 持续部署（CD）的对比，创建持续交付系统用于测试，流程与开发者系统，Travis，双赢方案）
- 控制平面
- CronJob
- 网络攻击

D

- 设计阶段，SaaS 解决方案（认证与授权，PV 卷的备份，计算，基础设施，监控，安全，存储）
- 数字书店
- 分布式拒绝服务（DDoS）
- Kubernetes 发行版（AKS，Amazon EKS，DKS，GKE，IBM Cloud Kubernetes Service，Rancher，Red Hat OpenShift）
- Docker
- Dockerfile
- Docker Hub
- Docker Kubernetes Service (DKS)
- Docker 镜像仓库
- `Docker rmi` 命令

E

- Envoy 边车

F

- 函数即服务（FaaS）

G

- 网关
- `gcloud` CLI
- GitHub
- GitLab
- Golang/C/C++ 应用
- Google Cloud Platform (GCP)
- Google Cloud Storage (GCS)
- Google Container Registry (GCR)
- Google Kubernetes Engine (GKE)
- Grafana 仪表板
- gRPC 服务器

H

- HTTP 服务器

I

- IBM Cloud Kubernetes Service
- 身份与访问管理（IAM）
- 基础设施即服务（IaaS）
- 基础设施即代码（IaC）
- 入口控制器（访问应用，安装步骤）
- 集成平台即服务（iPaaS）
- 互联网
- Pod 间通信
- 进程间通信（IPC）
- Istio

J

- Java Tomcat WAR 基础服务器
- Java 虚拟机（JVM）
- Jenkins（为用户分配角色，插件管理器，RBAC 系统，源代码管理，启动日志，用户设置）

K

- K8s 集群（API 服务器，集群存储，仪表板，kubeadm，kubectl，托管的 Kubernetes 集群，主节点，minikube，节点控制器，NodeX，调度器，kubectl）
- Kube-DNS 服务
- kubelet


# Kubernetes (K8s)

- `apiVersion`
- 应用
- 架构
- CLI 命令
- 云计算
- 集群与配置
- 集群环境
- 容器编排引擎
- CRE
- 仪表板
- 发行版
- Docker 生态系统
- Google
- 高可用模式
- MySQL
- 开源软件解决方案
- 镜像仓库
- 传统应用
- 原生版本

# L

- Linux cron 系统

# M

- Magicurl 应用
- 元数据
- 微服务架构
- 微服务
- Kubernetes 中的监控
    - 告警系统
    - 应用监控
    - 配置应用
    - Prometheus
    - 安全
    - 设置 Prometheus
- 单体应用
    - 访问控制
    - 认证与授权
    - 证书管理
    - 网络攻击
    - 健康检查
- MySQL 部署

# N

- 命名空间
- 网络策略
- Nginx 入口控制器
- 节点配置

# O

- OAuth2 代理
- Office 365
- 在线库存管理软件
- 运营支出（OPEX）

# P, Q

- 平台即服务（PaaS）
- 持久卷（PV）
- 持久卷声明（PVC）
- Pod
- 私有镜像仓库
- 产品开发
- 生产级服务
- Prometheus
    - 与应用框架
    - 与 Grafana 的部署
    - 特定语言和框架
    - 开源应用监控系统
    - Prometheus UI
- 概念验证（POC）
- Protocol Buffers
- `PVC.yaml` 命令

# R

- Rancher
- Red Hat OpenShift
- 镜像仓库
- 基于角色的访问控制（RBAC）
- 角色策略插件

# S

- SaaS 解决方案
    - 在线书店
    - 分步设计阶段
- 安全
    - 云系统
    - 集群级
    - 监控
- 安全攻击
- 服务网格
- 软件即服务（SaaS）
- 软件开发生命周期（SDLC）
- SSL 证书
- 启用 SSL 的 gRPC 服务器
- StatefulSets 对象

# T, U

- Terraform (TF)
    - 与平台无关
    - 执行 `"myplan"` 命令
    - CLI
    - 云提供商
    - 可扩展
    - 增量升级
    - 基于密钥的认证
    - 节点池
    - 规划阶段
    - 平台无关
    - 资源定义
    - 资源树映射
    - 安全服务账户
    - 状态
    - `terraform.tfvars`
    - VPC 网络
- Tomcat Pod
- Tomcat 服务器
- 流量管理器
- Travis
- Travis UI

# V, W, X, Y, Z

- VPC 网络
- 漏洞扫描
