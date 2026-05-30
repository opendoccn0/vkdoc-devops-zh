# 第二部分：实践操作

## 6. 使用 Hashicorp Terraform 实践基础设施即代码

云原生系统因采用微服务、容器和现代系统设计而具有更高的速度和敏捷性。它们自动化了构建和发布阶段，以确保代码的质量和完整性。云技术通过在复杂的底层基础设施服务（如 Amazon Elastic Compute Cloud (`EC2`)、Amazon Simple Storage Service (`S3`) 和 `Kubernetes`）之上叠加抽象层，实现了快速且可扩展的部署。借助 `Terraform` 友好的用户界面，自动化部署这些服务变得轻而易举。但事情远不止表面看起来那么简单。你现在将了解包含这些技术的虚拟云环境是如何部署和配置的。

基础设施即代码（`IaC`）在现代云原生项目开发中被广泛使用。`IaC` 用于自动化平台配置的过程。测试和版本控制等软件工程实践被包含在 `DevOps` 方法工具集中。你的部署和基础设施是完全自动化、可靠且相互一致的。`IaC` 正像持续交付自动化了手动部署流程那样，彻底改变着应用环境的处理方式。

像 `Hashicorp Terraform` 这样的工具能让你使用声明式语言编写所需的云基础设施。在本章中，你将详细了解 `Hashicorp Terraform`。本章将讨论为何你应该考虑为你的组织采用 `Terraform`，并包含一份从零开始详细实施 `Terraform` 的分步指南。随后，本章将讨论不同的用例，以及从复杂场景到现实世界中安全与策略合规性的具体细节。

### Terraform 简介

`Terraform` 是由 `HashiCorp` 开发的 `IaC` 解决方案。它使用户能够在易于理解、可共享、可修改的配置文件中指定云资源和本地资源。之后，你可以在基础设施的整个生命周期内自由地使用相同的策略来持续配置和维护它。在 `Terraform` 的帮助下，构建、升级和维护基础设施等活动得以简化。与 `YAML` 或 `JSON` 相比，`HashiCorp 配置语言`（`HCL`）是编写 `Terraform` 配置文件的一种更友好的选择。

你可以使用 `Terraform` 端到端地管理你的整个基础设施。但是，它并不会取代你用来管理虚拟机（`VM`）配置的工具。如果你有配置管理系统，可以在基础设施就绪后，用它来应用你的配置、recipe 或 playbook。`Terraform` 之所以成为如此有用的工具，是因为它具有一些关键特性，列举如下：

*   它不仅仅是配置管理，还提供编排功能。

*   它提供不可变的基础设施，同时允许进行简单的配置调整。

*   `HCL` 易于理解且不复杂。

*   易于切换不同的提供商，并且可采用纯客户端设计，无需在服务器上保留设置。

*   支持广泛的云服务提供商，包括 Amazon Web Services (`AWS`)、Microsoft Azure、Google Cloud Platform (`GCP`)、DigitalOcean 等。

### 为何选择 Terraform？

利用应用程序编程接口（`API`），`Terraform` 能够在云平台和其他服务上创建和管理资源。目前，`Terraform` 兼容绝大多数支持 `API` 的平台和服务。

`Terraform` 支持可处置、可重复的环境，以及可复用甚至可共享的基础设施。例如，如果生产环境被编码化并与预发布环境、质量保证环境、开发环境等共享，那么利用这些参数就能够快速创建新的测试环境，之后这些环境可以被淘汰。

与其他形式的代码一样，`Terraform Cloud`，^(²) 被设计为直接与你的版本控制系统（`VCS`）提供商交互，这使得多人协作更加容易。使用诸如 `Git` 之类的版本控制系统，团队可以协作开发基础设施，团队成员可以拥有自己个性化的代码副本，并建立自己的测试环境和其他环境。

由于基础设施管理解决方案通常特定于某一云平台，跨多个云平台部署可能具有挑战性。如果你需要使用多个云提供商并且存在跨云依赖关系，`Terraform` 是一个可以为你提供帮助的工具。由于管理和编排复杂性的降低，运维人员现在有能力设计大规模的多云系统。

在启动 Web 服务器之前，`Terraform` 将确保数据库层准备就绪，并且还会确保负载均衡器知道所有 Web 节点。通过使用 `Terraform`，只需修改一个配置选项，即可轻松调整每一层的规模。只要资源的供应和需求能够通过自动化清晰定义和核算，跟上需求增长并不困难。

### 理解 Terraform

得益于 HashiCorp 与 Terraform 社区的共同努力，截至 2022 年中，能够处理成千上万种不同资源和服务的提供商数量已超过 1700 个，并且这一数字仍在增长。Terraform Registry 汇总了所有公开可用的提供商，包括但不限于 Amazon Web Services (`AWS`)、Microsoft Azure、Google Cloud Platform (`GCP`)、`Kubernetes`、`Helm`、`GitHub`、`Splunk` 和 `DataDog`。Terraform 的工作流程分为三个阶段。

-   *编写*：可以创建跨多个云提供商和服务共享的资源。例如，你可以构建一个配置，将应用程序部署在属于 VPC 网络的虚拟机上，该网络还包含安全组和负载均衡器。

-   *规划*：Terraform 提供一份执行计划，根据现有基础设施和你的配置设置，勾勒出将要创建、更新或删除的基础设施。该计划是基于现有基础设施生成的。

-   *应用*：获得许可后，Terraform 将考虑资源之间的相互依赖关系，按适当顺序执行预定的操作。例如，如果你在 VPC 设置中更改了允许的虚拟机数量，Terraform 会在扩展允许的虚拟机数量之前重建 VPC。

#### 核心概念

与 Terraform 相关的最重要的概念和术语如下：

-   *变量*：Terraform 模块用于允许对环境进行自定义的键值对。输入变量通常被称为输入的变量。

-   *提供商*：允许访问服务 API 及其相关资源的插件。

-   *模块*：每个 Terraform 模板都有自己的文件夹，即模块。该文件夹存储在 Terraform 根目录中。

-   *状态*：状态是 Terraform 存储与其管理的基础设施相关的信息和设置的地方。这些信息包括基础设施本身。

-   *资源*：资源是一组基础设施对象的集合，在基础设施配置和管理的语境中，它指的是该集合（如计算实例、虚拟网络等）。

-   *数据源*：通过服务提供商提供的数据源，Terraform 能够访问外部对象中包含的信息。

-   *输出值*：Terraform 模块在所有其他情况下返回的值。

#### 目录结构

为了便于理解代码，Terraform 配置文件（`.tf`、`.tf.json` 和 `.tfvars`）采用树状结构组织。Terraform 模块在加载时会加载这些配置文件。

Terraform 模块位于配置文件结构的绝对顶层。可以从 Terraform 模块的本地目录、磁盘上的任何位置或 Terraform Registry 调用子模块。

Terraform 由五个文件组成：`main.tf`、`vars.tf`、`providers.tf`、`output.tf` 和 `terraform.tfvars`。

Terraform 的 `main.tf` 文件包含指定需要创建、更新或维护的资源的基本代码。此代码位于每个模块的根目录中。

`vars.tf` 是 Terraform 配置系统的一部分文件，用于存储在 `main.tf` 文件中指定的用户可自定义输入变量。

`output.tf` 是你定义希望从 Terraform 接收的输出参数的文件，特别是在执行 `terraform apply` 命令之后。

`main.tf` 文件和 `vars.tf` 文件都包含对变量的引用，而 `terraform.tfvars` 文件包含这些变量的值。

`providers.tf` 是你声明 Terraform 提供商以向云提供商进行身份验证的文件。Terraform 提供商的示例包括 `terraform aws` 提供商和 `terraform azure` 提供商。

`.terraform` 目录创建在项目的根级别，用于存储提供商、模块和插件的缓存版本，以及后端配置的最新版本。这由 Terraform 处理，当在项目目录的根级别执行 `terraform init` 命令时，它也会创建该目录。

#### Terraform 的工作原理

Terraform 的架构聚焦于两个主要组件，即 Terraform 核心和提供商。以下部分将让你更深入地理解它们。

##### Terraform 核心

Terraform 核心从两个不同的外部来源接收信息。Terraform 核心向 Terraform 提供商的插件请求配置以执行任何操作。第二个输入由 Terraform 提供，负责以尽可能最新的方式维护基础设施配置。

这表明信息已被确认，并且正在制定策略以完成当前任务。最终，会对当前状态、期望的配置以及之前存在的状态进行比较。此规则将识别出为了达到指定的配置文件状态需要采取哪些操作。系统能够跟踪在基础设施中添加、修改和删除的任何内容。

#### 提供商

提供特定技术服务是架构的第二个组成部分。任何基础设施即服务平台，如 AWS、Microsoft Azure、Google Cloud Platform 或任何类似的选项都可能包含在内。这些包括 Kubernetes 编排系统以及其他高级组件，如平台和一些软件服务。

它使得基础设施的扩展更容易在多个方面实现，例如，在 Amazon Web Services (AWS) 架构之上设置 Kubernetes，然后构建 Kubernetes 服务和组件。

Terraform 的用户可以访问各种 Terraform 提供商提供的所有资源。Terraform 包含超过 100 家不同的技术供应商。当你使用 AWS 提供商时，你可以访问许多可用的 AWS 资源，例如 EC2 实例、其他 AWS 用户等。这只是使用 AWS 提供商的众多优势之一。

在其最基本的形式中，这就是 Terraform 的工作原理。它旨在帮助你构建整个应用堆栈，从基础设施到应用本身，并且旨在以简化的方式完成。

## 在实际项目中实施 Terraform

你在上一节了解了 Terraform 文件以及 `Terraform` 的目录结构。接下来，深入理解如何在 Terraform 配置文件 (`var.tf`) 中指定 Terraform 变量至关重要。

声明变量可以让你在不同 `Terraform` 设置的模块之间进行切换，这最终使你的模块可复用。`Terraform` 中的变量可以有多种不同类型，包括 `Boolean`、`list`、`string` 和 `map` 等等。

你首先需要理解各种 `Terraform` 变量的定义。模块的每个输入变量都必须使用 `variable` 块来声明。在同一模块中，`variable` 关键字后面的标签代表一个唯一的变量名称。

在变量块中，允许使用以下参数：

- `default`：如果你为变量提供了默认值，你可以在此块中单独提供其值，从而使该变量成为可选变量。

- `type`：此参数用于标识值的类型。

- `description`：此参数包含对输入该变量的值的描述。

- `validation`：此参数建立任何必要的验证规则。

- `sensitive`：如果你提供此值，并且选择了“敏感”选项，则 `Terraform` 在执行期间不会发布所提供的值。

- `nullable`：如果你不需要变量值，则提供值 `null`。

以下代码片段为你提供了一个 Terraform 配置示例以供参考。`type` 用于为变量指定数据类型。`default` 在初始化变量时指定变量的默认值。`description` 指定描述或为变量提供简要文档。

```
variable "config1" {
type        = bool
default     = false
description = "布尔类型变量"
}
variable  "config2" {
type    = map
default = {
us-east-1 = "image-1"
us-east-2 = "imagev2"
}
description = "带有默认值的 map 类型变量"
}
variable "config3" {
type    = list(string)
default = []
description = "list 类型变量"
}
variable "config4" {
type    = string
default = "hello"
description = "字符串类型变量"
}
variable "config5" {
type =  list(object({
instancetype        = string
minsize             = number
maxsize             = number
private_subnets     = list(string)
elb_private_subnets = list(string)
}))
description = "List(Object) 类型变量"
}
variable "config6" {
type = map(object({
instancetype        = string
minsize             = number
maxsize             = number
private_subnets     = list(string)
elb_private_subnets = list(string)
}))
description = "Map(object) 类型变量"
}
```

### Terraform 变量的优先级顺序

Terraform 变量遵循从高到低的优先级顺序，如下所述：

1.  定义为环境变量的变量

2.  在 `terraform.tfvars` 文件中定义的变量

3.  在 `terraform.tfvars.json` 文件中定义的变量

4.  在 `*.auto.tfvars` 或 `*.auto.tfvars.json` 文件中定义的变量

5.  在命令行中使用 `-var` 和 `-var-file` 参数定义的变量

### 声明输出变量

Terraform 模块包含 `outputs.tf` 文件，该文件负责提供 Terraform 输出变量。

一旦执行了 `terraform apply` 命令，接下来描述的 `output.tf` 文件不仅包含一个，而是两个名为 `output1` 的唯一 Terraform 输出变量，它们将分别存储和显示实例的 ARN。实例的公有 IP 地址存储在 `output2` 变量中并显示。在使用 `sensitive` 参数执行 `terraform apply` 后，会生成 `output3`，它存储实例的私有 IP 地址但不显示。以下代码说明了这一点：

```
output "output1" {
value = cloud_azure_instance.machine.arn
}
output "output2" {
value = cloud_azure_instance.machine.public_ip
description = "实例的公有 IP 地址"
}
output "output3" {
value = cloud_azure_instance.server.private_ip
sensitive = true
}
```

### 声明 Terraform 资源

由 HashiCorp 开发的 HCL，其设计秉承了简洁的理念。其目标是使配置设置比 YAML 等其他流行语言更容易理解。各种 Terraform 设置可以通过 HCL 语法中的节或块来访问。相同的键值对构成了行或块。

`resource r1` 使用 HCL 创建一个 AWS EC2 实例，³ 而 `resource r2` 使用 Terraform 配置器在 AWS EC2 实例上安装 Apache，如下面的代码所示。可以使用超时来限制在特定活动上花费的时间。

```
resource "aws_instance" "r1" {
instance_type = "t2.micro"
ami           = "ami-1234"
timeouts {
create = "30m"
delete = "1h"
}
}
resource "aws_instance" "r2" {
provisioner "local-exec" {
command = "echo 'Terraform 部署' > terraform.txt"
}
provisioner "file" {
source      = "terraform.txt"
destination = "/tmp/terraform.txt"
}
provisioner "remote-exec" {
inline = [
"apt install apache2 -f /tmp/terraform.txt",
]
}
}
```

另一种呈现 Terraform 块的方式是通过 Terraform JSON 格式，如下面的代码片段所示，使用了之前提到的相同示例。在开发或部署你的 Terraform 实现时，可以根据方便程度选择使用这两种方式。JSON 语法对人类而言阅读和编辑起来稍微困难一些，但更容易以编程方式生成和解析。

```
{
"resource": {
"aws_instance": {
"r1": {
"instance_type": "t2.micro",
"ami": "ami-1234"
}
}
}
}
{
"resource": {
"aws_instance": {
"r2": {
"provisioner": [
{
"local-exec": {
"command": "echo 'Terraform 部署' > terraform.txt"
}
},
{
"file": {
"source": "terraform.txt",
"destination": "/tmp/terraform.txt"
}
},
{
"remote-exec": {
"inline": ["apt install apache2 -f tmp/terraform.txt"]
}
}
]
}
}
}
}
```

### Terraform 提供商

为了让 Terraform 通过插件与云提供商或 API 服务进行交互，必须有一个 Terraform 提供商。注册中心可能包含多种 Terraform 提供商的条目；这些条目的示例包括 AWS Terraform 提供商和 Azure Terraform 提供商。

Terraform 的配置需要定义必须下载并安装哪些提供商，以便 Terraform 能够使用它们。在能够使用之前，一些服务提供商需要初始配置，例如端点 URL 或云区域。此外，服务提供商会使用其自己的本地工具，例如专门用于生成密码和随机字符串的工具。您可以根据需要为单个提供商建立任意数量的协议，没有任何限制。您的代码可能包含多个提供商。

Terraform 注册中心包含多个服务提供商。其中一些是由组织开发的。您也可以编写自己的提供商。以下代码提供了 Terraform 提供商声明的示例。

`terraform {}` 是根块，如下定义，它列出了在基础设施配置和部署中需要使用到的必需提供商：

```
terraform {
required_providers {
azure = {
source = "hashicorp/azure"
}
mysql = {
source = "microsoft/mysql"
}
}
required_version = ">= 0.29"
}
```

每个提供程序块都包含该特定提供程序配置参数所需的属性，例如密钥、端点、区域等。

```
provider "azure" {
assume_role {
role_arn = var.role_arn
}
region = var.region
}
provider "random" {}
provider "mysql" {
host        = azure_mysql_cluster.main.endpoint
username    = username
password    = password
}
```

要包含非默认的附加选项，请使用 `alias` 元参数，如下面的多个同名提供商块示例所示：

```
provider "azure" {
region = us-east-1
}
provider "azure" {
alias = "west"
region = us-west-1
}
```

资源继承自所声明提供商的默认提供程序配置。标准资源将根据双引号中指定的提供商创建、启动和/或部署资源。要使用替代的提供程序配置，您需要使用别名，该别名通过在 `resource` 块内的关键字 `provider` 声明。在以下示例中，`provider = azure.west` 是 Azure 实例提供的配置的别名：

```
##### 此处无需定义默认提供程序
resource "azure_instance" "resource-us-east-1" {}
##### 此处需要定义别名提供程序以使用 us-west-1 区域
resource "azure_instance" "resource-us-west-1" {
provider = azure.west
}
```

### Terraform 模块

每个 Terraform 模块都带有自己的一套配置文件，可用于管理单个资源或一组资源。在单个 Terraform 配置文件中跟踪单个资源是 Terraform 模块可能提供的功能的示例。如果您希望管理大量资源，这些资源分布在多个独立的文件中，但在过程结束时合并为一个文件，那么也可以使用 Terraform 模块或根模块。

一个 Terraform 根模块可以包含多个子模块、数据块、资源块等。在调用子模块时，使用 `source` 参数提供模块可执行文件的路径，如下所示：

```
module "efs" {
source            = "./modules/EFS"
subnets     = var.subnet_ids
efs_file_system_name = var.efs_file_system_name
security_groups   = [module.SG.efs_sg_id]
role_arn          = var.role_arn
}
```

### Terraform 预配置器

Terraform 允许您在本地或远程系统上运行命令、传输文件、将数据传输到虚拟机以及执行各种其他任务。这使您能够通过 Terraform 预配置器执行各种操作来处理此类操作。

使用 Terraform 预配置器，可以提供任何无法通过建筑物从一个位置移动到另一个位置的材料。Terraform 允许在单个资源块内定义多个预配置器，这些预配置器将按照它们在配置文件中出现的顺序执行。

在连接到远程服务器时，Terraform 预配置器可以选择使用 SSH 或 WinRM。当创建云计算系统的新实例时，它能够立即使用大多数云平台提供的各种交付机制访问数据。成功生成资源后，您可以继续使用 Terraform 预配置器发送数据。

### Terraform 状态文件

Terraform 状态文件的主要职责是作为 Terraform 状态的存储库，该状态由位于不同系统上的对象之间的链接组成。这些链接在您的 Terraform 安装的配置文件中进行了概述。通常，Terraform 状态文件本地存储在执行 Terraform 指令的机器上。这些文件被命名为 `terraform.tfstate`。

JSON 是 Terraform 用于存储其状态信息的格式。每当执行 `terraform show` 或 `terraform output` 命令时，都会使用状态文件。输出也以 JSON 格式生成。Terraform 状态文件允许您包含使用其他方法（例如手动或使用脚本）创建的基础设施。

当您独自工作时，将 Terraform 状态文件保存在本地工作站上完全没有问题。另一方面，如果您是团队协作的一部分，您可能需要考虑将文件存储在存储库中，例如 AWS S3 或类似的服务。如果有任何内容写入 Terraform 配置文件的资源，则 Terraform 状态文件被视为处于锁定状态。因此，多个用户将无法同时查看或修改该文件。

后端主要有两种类型，第一种是本地托管的，第二种是远程托管的。Terraform 正常运行需要一个本地后端。此后端可以是运行 Linux 的计算机、运行 Windows 的计算机或任何其他形式的计算机。对于远程后端，您可以使用基于 SaaS 平台的 URL 或存储位置，例如 Amazon Simple Storage Service 的存储桶。

### 示例 Terraform 配置

你已经了解了 Terraform 的基础知识，现在是时候来看一个完整的示例了，这会让你更好地了解 Terraform 的配置是如何执行以及它实际上是如何工作的。

让我们考虑一个示例，你想要使用 Terraform 和 AWS 来启动自己的自动化基础设施部署。在这个示例中，你将执行以下步骤来达到预期的结果：

1.  设置 Terraform 配置。

2.  设置 AWS 配置。

3.  在 AWS 上设置一个 EC2 实例。

4.  在 AWS 上设置一个 S3 存储桶。

让我们开始吧。第一步是设置一个 Terraform 提供器，它将促进在 AWS 上创建和部署新资源。

```
// 为 AWS 声明 Terraform 提供器
provider "aws" {
region = "us-east-1"
profile = "default"
}
```

现在，你需要告诉 Terraform 为你的 AWS 实例创建一个新的 SSH 密钥对。这将通过一个 Terraform 资源来完成。在这里，定义了密钥名称，密钥的值从 `id_rsa.pub` 文件中读取。

```
// 为 AWS 密钥对声明 Terraform 资源
ressource "aws_ssh_key_value_pair" "sshkey" {
key = "awsTerraformDemoProjectKey"
public_key = ("~/.ssh/id_rsa.pub")
}
```

接下来，你现在需要在 AWS 中创建一个网络安全组，以允许网络流量并与 AWS 网络内的资源进行通信。为此，你需要定义另一个 Terraform 资源，它将为你完成这项工作。`ingress` 关键字用于创建入站网络规则，该规则指定端口、协议和其他网络配置细节。类似地，`egress` 关键字用于创建出站网络规则。

```
// 为 AWS 网络安全组声明 Terraform 资源
resource "aws_network_security_group" "awssecurity" {
description = "允许 HTTP 入站流量"
ingress {
description = "AWS EC2 Web 服务器的 HTTP 流量"
from_port = 80
to_port = 80
protocol = "tcp"
cidr_blocks = ["0.0.0.0/0"]
}
ingress {
description = "AWS EC2 Web 服务器的 HTTPS 流量"
from_port = 443
to_port = 443
protocol = "tcp/tls"
cidr_blocks = ["0.0.0.0/0"]
}
ingress {
description = "AWS EC2 Web 服务器的 SSH 流量"
from_port = 22
to_port = 22
protocol = "tcp"
cidr_blocks = ["0.0.0.0/0"]
}
egress {
description = "来自 AWS EC2 Web 服务器的出站 HTTP 流量"
from_port = 0
to_port = 0
protocol = "-1"
cidr_blocks = ["0.0.0.0/0"]
}
}
```

一旦网络安全组创建完成，就可以创建并启动一个 AWS EC2 实例了。`connection` 块将包含你的 EC2 实例的必要配置。`provisioner` 用于模拟特定的操作，在此例中，是在你刚刚创建的 EC2 实例上安装 Git。

```
resource "aws_instance" "awsec2" {
ami = ""
instance_type = "t2.micro"
key_name = aws_ssh_key_value_pair.sshkey.key
security_groups = [aws_network_security_group.awssecurity]
connection {
type = "ssh"
user = ""
private_key = file("~/aws_key.pem")
host = aws_instance.awsec2.public_ip
}
provisioner "remote-exec" {
inline = "sudo apt-get install git -y"
}
}
```

既然 EC2 实例已创建，你需要为新建的 EC2 实例附加 AWS EBS 卷以提供存储。第一个资源在指定区域创建了一个独立的，大小为 25GB 的外部 AWS EBS 卷。然后，下一个资源将该 AWS EBS 卷附加到 EC2 实例上。

```
resource "aws_instance" "awsebs" {
availability_zone = aws_instance.awsebs.availability_zone
size = 25
}
resource "aws_ebs_volume" "awsebs_storage" {
volume_id = aws_ebs_volume.awbsebs_storage.id
instance_id = aws_instance.awsec2.id
device_name = "/dev/xvdf"
force_detach = true
}
```

最后，将驱动器挂载到 AWS EC2 实例上。*瞧*，你的 AWS 实例已准备好使用，它完全是使用 IaC 和 Terraform 启动的。

```
resource "aws_ebs_volume" "awsebs_mount" {
depeneds_on = [
aws_instance.awsec2,
aws_ebs_volume.awsebs_storage
]
connection {
type = "ssh"
user = ""
private_key = file("~/aws_key.pem")
host = aws_instance.awsec2.public_ip
}
provisioner "remote-exec" {
inline = [
"sudo mount /dev/xvdf /var/www/html",
"sudo rm -rf /var/www/html/",
"sudo touch index.html"
]
}
}
```

### Terraform 命令行界面

诸如 `terraform init` 和 `terraform plan` 之类的子命令提供了对 Terraform 命令行界面（CLI）的访问。您可以通过在命令行输入 `terraform` 来获取由众多子命令组成的 Terraform 命令。

- `terraform init`：初始化提供程序、模块版本要求和后端配置。
- `terraform init -input=true`：您需要在命令行上提供输入，否则 Terraform 将失败。
- `terraform init -lock=false`：禁用 Terraform 状态文件的锁定；不建议这样做。
- `terraform init -upgrade`：升级 Terraform 模块和 Terraform 插件。
- `terraform get`：此命令下载并更新根模块中提到的模块。
- `terraform plan`：此命令确定所有资源的状态，并将其与实际或现有基础设施进行比较。它使用 Terraform 状态文件数据进行对比，并通过提供程序 API 进行检查。
- `terraform plan -compact-warnings`：提供警告的摘要。
- `terraform plan -out=path`：将执行计划保存到指定目录。
- `terraform plan -var-file=abc.tfvars`：使用目录中指定的 `terraform.tfvars` 文件。
- `terraform apply`：在特定云（如 AWS 或 Azure）中应用更改。
- `terraform apply -backup=path`：备份 Terraform 状态文件。
- `terraform apply -lock=true`：锁定状态文件。
- `terraform apply -state=path`：提示您提供保存状态文件的路径，或供后续运行使用。
- `terraform apply -var-file=abc.tfvars`：输入包含环境变量的特定 `terraform.tfvars` 文件。
- `terraform apply -auto-approve`：此命令不会提示批准 `apply` 命令。
- `terraform destroy`：销毁由 Terraform 管理的基础设施或 Terraform 创建的现有环境。
- `terraform destroy -auto-approve`：此命令不会提示批准 `destroy` 命令。
- `terraform console`：提供一个交互式控制台来评估表达式，例如 `join` 命令或 `split` 命令。
- `terraform console -state=path`：本地状态文件的路径。
- `terraform fmt`：`terraform fmt` 命令将配置文件格式化为正确的格式。
- `terraform fmt -check`：检查输入格式。
- `terraform fmt --recursive`：格式化存储在子目录中的 Terraform 配置文件。
- `terraform fmt --diff`：显示当前格式与先前格式之间的差异。
- `terraform validate`：验证 Terraform 配置文件。
- `terraform validate -json`：输出为 JSON 格式。
- `terraform graph`：此命令以图形形式生成执行计划的视觉表示。
- `terraform output`：此命令从状态文件中提取输出变量的值。
- `terraform state list`：列出 Terraform 创建或导入的状态文件中存在的所有资源。
- `terraform state list --id=id`：此命令将使用资源 ID 在 Terraform 状态文件中搜索特定资源。
- `terraform state list -state=path`：此命令将提示您提供状态文件的路径，然后提供 Terraform 状态文件中所有资源的列表。
- `terraform state show`：显示特定资源的属性。

- `terraform state show -state=path`：此命令将提示您提供路径，然后提供特定资源的属性。

- `terraform import`：此命令将从未使用 Terraform 创建的基础设施中导入现有资源，但会将其导入 `terraform state` 文件，并在下次运行时包含在 Terraform 中。

- `terraform refresh`：此命令将协调 Terraform 状态文件。无论您使用 Terraform 创建了哪些资源，如果它们被手动或通过任何方式修改，刷新操作将同步它们在状态文件中的信息。

- `terraform state rm`：此命令将资源从 Terraform 状态文件中移除，但不会实际删除现有资源。

- `terraform state mv`：此命令将 Terraform 状态文件中的资源从一个位置移动到另一个位置。

- `terraform state pull`：此命令将手动从远程状态下载 Terraform 状态文件到本地机器。

- `terraform state push`：此命令将手动将本地状态文件上传到远程状态。

## Terraform 用例

随着组织的发展，其基础设施即代码（IaC）的实现将面临越来越复杂的技术和协作挑战。可以使用 Terraform 灵活的抽象机制来抽象资源和服务提供者。Terraform 的功能与多种现有技术有所重叠。有很多工具可以与 Terraform 进行比较，但重要的是要记住 Terraform 并不排斥其他系统的使用。可以使用此工具管理单个应用程序或整个数据中心。与其他技术（如 Ansible）相比，Terraform 在 day-zero 安装方面具有竞争力，而这正是其他技术所不及的。然而，在基础设施构建方面，Terraform 的竞争对手较少。以下是 Terraform 展示其全部潜力的一些用例。

### 支持平台即服务

平台即服务（PaaS）解决方案（如 Heroku）简化了 Web 应用程序的开发以及与其他多种服务（如电子邮件和数据库管理）的集成。Heroku 可以轻松添加更多节点或 worker；然而，大多数复杂的应用程序需要多种附加组件和其他服务。可以通过使用域名提供商（如 DNSimple、GoDaddy、BlueHost 等）来配置 CNAME。同样，应用程序部署日志捕获、监控以及通过 Cloudflare 等服务部署应用程序的内容分发网络（CDN），所有这些都可以通过使用 Terraform 的可配置模板脚本完成，而无需用户友好的在线界面。

### 管理自助服务集群

当您属于一个拥有集中式运维部门的大型组织时，您很可能会收到大量关于基础设施的请求，而这些请求都是相同的。通过使用基于 Terraform 的基础设施管理范式，可能能够使产品团队有能力自行管理他们的基础设施。如果您使用 Terraform 模块来定义并应用这些标准，团队将能够快速部署符合您组织交付和管理服务标准的服务。为了便于创建新的基础设施请求，Terraform Cloud 可能能够与 ServiceNow 等工单系统集成。

### 执行多云部署

当基础设施分布在多个云中时，从云服务商引起的中断中恢复的能力会增强。这使得恢复过程更为平缓。由于每个云服务商都有自己的一套工具和流程，这使得管理使用多个云的环境变得更加困难。当您使用 Terraform 时，可以通过单一流程来处理多个云服务商以及跨云依赖关系。这种方法通过使用多个云服务商，简化了大规模云基础设施的管理和编排。

### 管理并行环境

在将新应用投入生产环境之前，先于预发布环境或质量保证环境中进行测试，是众多企业的常见做法。随着生产环境扩展并日益复杂，在开发流程的每个阶段都保持一个最新的环境将变得更加困难。使用 `Terraform` 可以快速完成基础设施的配置和停用，使其非常适合用于开发、测试、质量保证以及生产环境。与持续维护每个环境相比，`Terraform` 从长远来看是一种更具成本效益的解决方案。

### 应用基础设施自动化

对于多层应用而言，`Terraform` 可用于自动化底层基础设施的部署、发布、扩展和监控。借助 N 层应用架构，您将能够分离关注点，并独立开发应用的不同部分。除了使用数据库层的 Web 服务器池之外，应用还可能使用其他层，例如 API 服务器、缓存服务器和路由网格。这些是可能包含在应用中的额外层的一些示例。使用 `Terraform` 可以管理的每一层资源都可以作为一个单元来维护，并且 `Terraform` 会自动管理不同层之间存在的依赖关系。如图 6-1 所示，首先部署数据库层，随后可能使用 `Terraform` 配置 Web 服务器。

![img/519207_1_En_6_Fig1_HTML.jpg](img/519207_1_En_6_Fig1_HTML.jpg)

N 层应用的架构图。4 个客户端通过 CDN 或 VPN 层连接到 3 个服务器。这 3 个独立的服务器连接到一个数据库服务器。

**图 6-1** N 层应用架构

### 管理软件定义网络

`Terraform` 能够与软件定义网络（SDN）连接，这些网络是用于处理流量管理并与底层基础设施建立连接的 API 或基于软件的控制器，使其能够自主创建满足其上运行的应用需求的网络。这样您就能从手动部署方式转变为自动化部署方式。当一个服务注册到面向微服务和云基础设施的多层网络工具以解决网络和安全挑战时，像 `HashiCorp Consul` 和 `Consul-Terraform-Sync` 这样的工具可以自动生成 `Terraform` 配置，为任何带有已关联 `Terraform` 提供商的 SDN 暴露相关端口并调整网络设置。网络功能虚拟化（NFV）可以被网络基础设施自动化（NIA）用于划分虚拟网络。这为电信运营商将客户服务迁移到成本更低的服务器位置（甚至是客户自己的本地服务器）铺平了道路。

### 策略合规性

`Terraform` 有助于强制执行关于各团队资源消耗的限制。每当您使用依赖工单的系统时，都始终存在遇到延迟的可能。您可以利用 `Sentinel` 策略，这是 `Terraform` 提供的一项付费功能，用于在允许 `Terraform` 对基础设施进行任何修改之前，强制执行合规与治理策略及流程。如果满足特定要求，`Terraform Cloud` 和治理层的成员可能被授予访问 `Sentinel` 的权限。

创建配置文件后，您可以使用执行计划分析和实施基础设施修改。一旦改进得到验证，基础设施便按照计划进行部署。

持续集成包括合规性测试，以满足用户定义的要求。使用地理命名标准来委派远程资源的责任是一种方式。其次，使用镜像来创建虚拟机。在这些及其他情况下，合规性测试将强制执行规定。

借助 IaC，您可以采纳更好的开发实践，例如提交拉取请求供其他团队审查。利用通用语言编程的测试框架和 IaC 工具有助于验证 IaC。然而，它们更适合技术团队，将其转换为非技术语言可能很困难，从而限制了选择。

有些公司优先考虑安全性和法规遵从性。应用部署流水线在部署前会验证工作负载的标准。在这里，左移测试方法在发布周期早期发现问题，以避免漏洞和合规性违规。在应用部署期间，会为用户角色或账户提供标准权限。这些管理和报告账户不包含任何客户或个人身份信息。以下是组织为维护合规基础设施而采用的一些典型做法：

*   如果你对 IT 管理合规性不确定，请咨询律师或法律顾问。理解内部系统（直至操作系统版本）的法律影响是困难的。由于责任更大，法律部门会积极向首席技术官（CTO）和首席信息官（CIO）提供建议。

*   法律顾问会告知 IT 经理制定规则和流程。为了安全的应用开发，基础设施部署和运维管理必须包含在规则和流程的制定中。诸如授予管理权限之类的任务应按照策略执行，而非习惯。

*   《萨班斯-奥克斯利法案》的合规性要求将流程映射到 COBIT。信息和相关技术的控制目标（COBIT）是面向 IT 安全和控制运营的开放标准。反虚假财务报告委员会的企业风险管理框架启发了 COBIT。COBIT 帮助组织管理合规的 IT 系统。

*   自动化合规性监控。除了公开可用的 COBIT 框架和标准之外，用于审计和分析 Coso 合规水平的第三方工具可以节省时间。检查 IT 自动化的可能性。

*   准备好保护您的数据。主动的 IT 组织将不太容易受到那些需要大量资源才能修复的、威胁合规性的安全威胁的影响。更新的病毒定义和补丁管理就是其中的例子。

## 未来之路

基础设施即代码（IaC）在隔离性、锁定和状态管理方面需要比传统编码更加谨慎的考量，这是因为其中涉及了各种权衡。在开发标准应用程序时，大多数错误都相当轻微，且仅影响代码中有限的子集。而当代码管理的基础设施出现问题时，它们可能会对你应用程序、数据和网络的可用性产生深远影响。

为了确保其安全性和可靠性，使用 IaC 是必要的。就像任何其他类型的代码一样，代表基础设施的代码的价值取决于其构建和维护的有效性。为了让你的工程师能够尽可能多地对基础设施使用 `Terraform` 进行修改，你应该包含上述方法。这将鼓励持续的代码开发，同时减少采用带外方法及其所引入的漂移的诱惑。

考察在你的组织中使用`Terraform`的利弊，可以帮助你预测潜在的结果。HashiCorp提供了用于管理基础设施的优秀工具。无论是位于物理数据中心还是云端，这些方案中的每一个都有助于你管理和保护你的基础设施。`Terraform`允许你通过API以交互方式或以编程方式在多个公有云和私有云平台上构建基础设施。

将你的基础设施代码结构化为模块，你就可以对其应用许多不同的良好编码实践。你可以安全地在不同环境中测试模块的多个版本，在出现问题时回退到先前的版本，并通过代码审查和自动化测试验证模块的每次更新。你可以将时间花在模块上，而不是手动部署代码上。

凭借这些特性，你可以更轻松地快速搭建一个坚实的框架。通过使用适用于你整个技术栈的简单API，可以隐藏复杂的基础设施组件。

在下一章中，你将了解另一款名为`Puppet`的IaC自动化与交付工具、企业为何应考虑使用它、其架构细节、`Puppet`的工作原理，以及如何在你的项目中实施`Puppet`。

脚注 1   2