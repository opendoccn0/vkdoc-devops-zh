# 4. 基础设施即代码与服务网格

你已经通过实践学习了如何在 Kubernetes 上运行不同应用，并通过 CI/CD 系统管理自动化部署。你还了解了其他 Kubernetes 对象，并学习了如何挂载卷来为 Pod 或容器中运行的应用提供持久化存储。换句话说，你已经掌握了在 Kubernetes 上工作的基础知识，如果给你一个应用，你能够将其迁移到 K8s 环境中。如果你对这些方面还不够自信，请暂停并复习前面的章节和主题。

为什么需要了解基础设施即代码（IaC）？IaC 在整个拼图中处于哪一块？在云计算中，与传统计算非常不同的一点是基础设施的配置方式。在基础设施即服务（IaaS）产品中，用户提供运行应用的虚拟机。这与传统计算截然不同，因为在传统模式下，用户需要联系基础设施团队来分配服务器运行应用。

现在，云上基础设施的配置已交由工程团队负责。这适用于云上所有类型的产品。例如，即使用户想为虚拟机挂载一个磁盘，也必须通过控制台或命令行界面（CLI）等接口在云上配置该磁盘，然后最终将其连接到虚拟机。IaC 正是通过代码在云上创建和管理基础设施来实现这一点的。

## 概述

在您深入理解云和 Kubernetes 细节的旅程中，有一件您经常依赖或使用的东西，那就是基于 CLI 的工具。您依靠许多 CLI 来执行操作，包括 `kubectl`、`docker`、`gcloud` 以及标准的 Linux 命令。这是一种良好的实践，使用 CLI 来执行任务没有问题，但试想一下，您必须执行以下任务。

* 部署三个相同的 Kubernetes 集群：环境 A、B 和 C。

* 在每个 Kubernetes 环境中部署应用程序时，您需要更改镜像名称。

如果您通过 CLI 执行此操作，则必须为不同的环境编写相同的命令。想象一下，在部署完所有内容后，您的管理层要求您更改环境 A 中某个资源的名称。由于依赖关系是基于树的，因此无法更改名称。在某些情况下，您可能必须删除子资源才能重命名父资源。

![](img/511560_1_En_4_Fig1_HTML.jpg)

一个标签为“基础设施即代码”的圆柱体。一个带有问号的虚线箭头从圆柱体指向右侧的三个上下排列的方框。这些方框的标签分别是“开发”、“预发布”和“生产”。

**图 4-1** 概述

通过这个示例，您很快意识到主要问题是可扩展性和管理。当您想要将解决方案扩展到多个环境，或者想要更改资源的属性时，通过 CLI 执行可能会很复杂。它也更缺乏组织性，并且依赖树需要手动管理。这意味着，如果您编写了一个脚本来创建/管理资源，作为工程师，您需要按顺序排列命令。为了解决这些问题并整齐地管理一切，您需要一个解决方案，使资源的创建变得有组织、基于模板、可定制，并通过状态来控制。IaC 解决了这些问题。

在当今世界，每个人都想采用或迁移到云端。越来越多的组织遵循云原生方法，要么从一开始就基于云端，要么正在转换其工作负载以在云端运行。即使对于那些不愿迁移到公有云的公司，也仍然在向私有云转变。简而言之，云计算将工程和技术提升到了一个新的水平，并影响着各行各业。

无论是公有云还是私有云，只要用户需要，他们就会使用云中的产品或服务。例如，如果用户需要一台 Linux 服务器，他们就需要云上的虚拟机，这属于 IaaS（基础设施即服务）模型。云提供商的主要角色是向用户提供各种各样的服务，以满足他们的需求和条件。现在，假设用户选择了使用 X 种云服务，为简单起见，我们假设云提供商是 GCP（谷歌云平台）。要获得这些服务，用户必须执行以下操作。

1. 从目录中选择合适的服务。

2. 为用户用例所需的每项服务创建一个实例。

3. 配置服务的实例。

4. 准备根据需要微调/修改配置。

现在想象一下，用户的需求增加了，他们需要以下内容。

* 为不同的环境（例如开发、预发布等）重新创建所有服务。

* 该解决方案支持多云并创建类似的服务（例如 AWS、Azure 等）。

* 增加环境 A 中为服务 Y 分配的资源，并使其在开发环境中保持最低限度。

正如您在此示例中所看到的，在管理和可扩展性方面存在同样的问题。有一种解决方案可以解决此类问题，它属于 IaC 模型。

## IaC 解决方案

IaC 模型意味着，无需手动完成所有操作，而是创建一组代码/脚本，这些代码/脚本也可以称为模板。这些脚本可以创建用户在云上运行所需工作负载/应用程序所需的所有服务。每个云提供商都开发了 IaC 解决方案，例如 GCP 云部署管理器、Azure ARM 模板、OpenStack Heat 和 AWS CodeDeploy。

`Terraform` 是一种 IaC 产品，具有以下优势。

* **无关性**：它云无关，几乎可以支持所有流行的云提供商。

* **状态**：它可以存储已创建的基础设施在云上的状态，工作负载正在这些基础设施上运行。

* **资源树映射**：它内部维护一个图模式，指示哪些资源是相互依赖的，从而使用户免于映射资源的任务。

* **可扩展性**：TF（`Terraform`）的功能是可扩展的，这意味着用户可以创建自己的模块和提供商。

* **增量更新**：TF 分析用户对脚本所做的所有更改，并且只应用这些更改。

* **平台无关性**：TF 是一个小型 CLI 实用程序，安装在 Windows、OS X 或 Linux 上，甚至可以作为 Docker 容器运行。

* **安全性**：它通过 API 密钥或基于令牌的身份验证安全地连接到已配置的云提供商。在 GCP 中，也支持服务账号。

Terraform 并非由任何云提供商开发。Terraform 旨在支持所有云。它非常流行，并作为首选的 IaC 解决方案被广泛使用。您已经有一个正在试验的 K8s 集群。请执行以下操作以熟悉 Terraform。

1. 删除您的 K8s 集群。

2. 删除您为 K8s 集群创建的所有资源。

3. 使用 Terraform 创建所有资源。

4. 观察通过 Terraform 完成集群创建过程的变化。

我使用 GCP 作为云提供商，因此命令可能与您的有所不同；这取决于您选择的云提供商。运行以下命令将删除您为此练习创建的资源。

* `gcloud container clusters delete my-cluster`

* `gcloud compute networks delete my-network`

接下来的部分是通过 Terraform 创建所有这些资源。它是一个模板库，因此您在编写创建资源的代码时从不指定值。所有值都来自动态变量，可以在运行时或通过变量文件进行选择。通过 Terraform 创建资源有四个主要步骤。

1.  **身份验证。** Terraform 需要连接到云提供商以创建资源。在 GCP 中，推荐的方法是创建一个服务账号 (SA)，然后将其提供给 Terraform。之所以推荐这样做，是因为您可以分配特定的角色。这可以防止对不使用的资源进行访问。服务账号使用基于密钥的身份验证，JSON 文件存储密钥，然后与 GCP 云进行通信。服务账号的基本声明如下所示。

    ```
    resource "google_service_account" "default" {
        account_id = "service-account-id"
        display_name = "Service Account"
    }
    ```

2.  **资源定义。** 无论您想创建什么资源，都必须提供资源类型，并在代码块中定义不同的属性，例如名称、位置和类型。每个资源都有不同的属性，通常在文档中描述。在 GCP 中，托管的 K8s 解决方案是 GKE，因此您需要创建一个 GKE 资源。以下是 GKE 的示例片段。

    ```
    resource "google_container_cluster" "primary" {
        name = "my-gke-cluster"
        location = "us-central1"
        initial_node_count = 1
    }
    ```

    在此示例中，定义了属性值。但在实际场景中，您使用变量而不是值，使其看起来像一个通用模板，可以创建任意数量的 GKE。您甚至可以通过构建模块来扩展它，这更高级。这将在后续章节中介绍。

3.  **规划你的基础设施。** 无论你在任何云上创建什么资源，请始终记住这都会产生成本。最好确保验证你的模板，并反复核对你在云上创建的资源。这被称为*规划阶段*，在此阶段 Terraform 会向你展示对基础设施所做的更改。Terraform 会维护其所有操作的状态，因此如果你修改了资源中的某些内容并重新运行规划，它会自动找出增量更改并仅执行这些更改。该命令是 `terraform plan -o myplan`，其中 `myplan` 是规划文件名。

4.  **应用更改。** 这是最后一步，在第 3 步中创建的规划会在已配置的云提供商上执行更改。一旦更改被应用，任务即完成，资源也已成功创建。执行此操作的命令是 `terraform apply "myplan"`，其中 `myplan` 是在规划阶段构建的规划文件名。

现在你已经了解了 Terraform 的基础知识及其工作原理。

让我们创建一个后续练习所需的 K8s 集群。接下来是一个我在 GCP 上获取 GKE 集群时使用过的 Terraform 脚本的工作示例。

### 使用 Terraform

让我们使用示例脚本来创建一个 GKE 集群。在进入模板部分之前，首先了解如何部署一个简单的 GKE 集群。你需要了解以下内容。

*   `VPC network` 是创建 GKE 的网络

*   `node pool` 包含构成集群数据平面的节点。

*   `service account` 会附加到集群的节点上。

*   `Node config` 指的是每个节点在 CPU、内存、RAM、硬盘等方面的资源配置。

*   `location` 是集群部署的区域。（由于这是用于测试目的，你部署的是单区域集群而非多区域集群。在生产环境中，建议使用多区域集群。）

了解了这些之后，现在让我们看下面的模板。

```
resource "google_service_account" "default" {
account_id   = "service-account-id"
display_name = "Service Account"
}
resource "google_compute_network" "vpc_network" {
name = "vpc-network"
}
resource "google_container_cluster" "primary" {
name               = "mycluster"
location           = "us-central1-a"
initial_node_count = 3
Network = vpc_network.id
node_config {
service_account = google_service_account.default.email
oauth_scopes = [
"https://www.googleapis.com/auth/cloud-platform"
]
labels = {
foo = "bar"
}
tags = ["foo", "bar"]
}
timeouts {
create = "30m"
update = "40m"
}
}
```

如果仔细观察这段代码，你会注意到通过 CLI 完成的操作与此相同，但这次不是运行命令，而是将基础设施定义在一个文件中。在底层，Terraform 调用的 API 与 `gcloud` CLI 调用的相同。只是现在这个接口使用户能够以更具编程性和组织性的方式来完成所有操作。

其强大之处不在于脚本本身，而在于你能对其进行多大的定制。例如，让我们看另一个代码片段，其中的值已被替换为 Terraform 中的变量。

```
resource "google_service_account" "default" {
account_id   = "service-account-id"
display_name = "Service Account"
}
resource "google_compute_network" "vpc_network" {
name = var.network_name
}
resource "google_container_cluster" "primary" {
name               =  var.cluster_name
location           =   var.location
initial_node_count = var.node_count
Network            = vpc_network.id
node_config {
service_account = google_service_account.default.email
oauth_scopes = [
"https://www.googleapis.com/auth/cloud-platform"
]
labels = var.labels
tags = var.tags
}
timeouts {
create = "30m"
update = "40m"
}
}
```

此模板中唯一的区别是没有提供具体值；而是将变量赋值给值字段。还有一个名为 `terraform.tfvars` 的文件，内容如下。

```
network_name = "test"
cluster_name = "mycluster"
location = "us-west1-c"
node_count  = 3
labels = {
foo: "bar"
}
tags = ["foo", "bar"]
```

这使你能够创建通用的代码来创建 GKE 集群，然后根据环境提供变量文件。这使得代码具有可扩展性，并且是管理基础设施的更简洁的方式。

### 状态管理

一旦 Terraform 创建了基础设施，它会在本地创建一个状态文件，该工具使用此文件来确定云上存在的基础设施以及要创建/删除的内容。状态文件非常重要，Terraform CLI 在启动时会用到它。假设有一个工程师团队负责维护和管理基础设施，而状态文件是在本地创建的。

为了解决这个问题，Terraform 支持将状态文件保存在云提供商的对象存储中，例如 GCS 和 S3 存储桶。每当 Terraform 运行时，它会从后端（可以是云存储中的一个存储桶）获取状态文件。为了启用此功能，你的项目中应该有一个 `bucket.tf` 文件。一个典型的 `backend.tf` 文件看起来像下面这样。

```
terraform {
backend "gcs" {
bucket  = "tf-state-prod"
prefix  = "terraform/state"
}
}
```

这里后端是 Google Cloud Storage (GCS)，存储桶名称是 `tf-state-prod`。每当 CLI 运行时，它会从这个存储桶中获取状态文件。

## 服务网格

现代系统通常构建为分布式微服务集合，每个微服务提供特定的业务功能。服务网格是一种专用的基础设施层，可以将其集成到你的应用中。它允许你向代码添加可观测性、流量管理和安全等功能，而无需更改代码。

术语*服务网格*指的是你用来实现这种设计的软件，以及由此产生的安全或网络域。

![](img/511560_1_En_4_Fig2_HTML.jpg)

两个标有服务 A 和 B 的方框。一个 envoy 代理从左到右穿过这两个方框，两个服务都作用于该代理。这两个服务框图通过指标作用于下方的第三个方框（标有 Istio 控制平面），而反向通信通过发现配置证书进行。

**图 4-2** Istio 的控制平面

当分布式服务部署（例如基于 Kubernetes 的系统）在规模和复杂性上扩展时，理解和管理的难度会增加。一些需求包括：服务发现、负载均衡、故障恢复、指标收集和监控。服务网格通常能解决更复杂的运维需求，如 A/B 测试、金丝雀部署、速率限制、访问控制、加密和端到端认证。

## 总结

本章广泛讨论了如何编写代码来创建基础设施，而不是使用 CLI。你还了解了为什么 IaC 很重要以及它试图解决的问题。除此之外，你实践了 Terraform，并逐步了解了 Terraform 的功能。另一方面，Helm chart 仅在 Kubernetes 上部署应用时才提供帮助。服务网格是一种特殊的解决方案，用于解决微服务之间的网络问题。它帮助你理解、隔离、扩展和保护微服务之间流量的流入和流出。

接下来，我们将探讨任何应用中最重要的方面之一：安全性和监控。