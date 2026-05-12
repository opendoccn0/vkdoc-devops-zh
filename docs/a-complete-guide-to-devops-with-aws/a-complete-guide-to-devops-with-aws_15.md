# 11. DevOps 项目

我特设本章，旨在帮助你更好地理解如何运用前几章在 CI/CD、IaC、Amazon AWS、EKS 等部分所介绍的 DevOps 工具。

如何将这些概念整合运用，创造出卓越的成果？DevOps 是一种思维模式；正如我此前所述，你可能会看到三家不同的公司使用相同的工具，但每家公司都可能选择以不同的方式配置和使用这些工具。这正是 DevOps 的美妙之处。

在本章中，我将创建三个不同的项目；你可以在我的 GitHub 仓库 `github.com/OsamaOracle` 中找到每个项目的源代码。

这些项目不会仅仅依赖某一项 Amazon AWS 服务。我将介绍不同的 AWS 服务，每个项目的源代码都将包含一份完整的 Readme 文件，以帮助你理解项目目的。

为了理解 DevOps 的理念以及本书的创作意图，你应该亲自动手应用并尝试这些解决方案。

以下是本章项目所需的条件：

*   Amazon AWS 账户；在 [`https://aws.amazon.com/console/`](https://aws.amazon.com/console/) 创建一个账户。
*   GitHub 账户；在 [`https://github.com/GitHi`](https://github.com/GitHi) 创建一个账户。
*   安装并配置好 AWS CLI；请按照 [`https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html`](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) 的步骤操作。
*   Terraform；使用 [`www.terraform.io/`](http://www.terraform.io/) 上的最新版本。
*   VS Code，可从 [`https://code.visualstudio.com/`](https://code.visualstudio.com/) 下载。

前几章已介绍过如何安装上述每个工具；请确保已配置好这些工具，并准备好开始你的第一个 DevOps 项目。

我还将在此回顾一些常用命令，这样你无需在每个项目步骤中重复输入；你可以 fork 该 GitHub 仓库并进行必要的修改。

话不多说，让我们开始吧。首先要做的是克隆我的 GitHub 仓库。

## 克隆 GitHub 仓库

有三种方法可以将仓库克隆到本地计算机：SSH、HTTPS 和传统的直接下载。我们快速过一遍。

### SSH

为 GitHub 设置 SSH 后，你每次克隆仓库都无需输入密码或用户名；只需配置一次 GitHub 即可。

第一步是设置 SSH 密钥并生成 SSH 密钥；如果你使用的是 Linux，只需运行以下命令：

1.  运行 `ssh-keygen` 命令。

![](img/527969_1_En_11_Fig1_HTML.jpg)

一个菜单的截图，列出了多种选项，其中功能预览被选中，显示已登录的 Osama Oracle 账户。

图 11-1

GitHub 设置

1.  命令会询问你希望将密钥保存在哪里，请选择一个位置。

    括号内是默认的建议文件名和目录。这是一个典型的 `.ssh/id_rsa` 文件位置示例：`/home/user name`。按 Enter 键接受该路径。或者，提供关键路径和文件名，然后按 Enter 键。

2.  然而，为了防止你的私钥被未经授权访问，你需要设置一个密码短语，但这是可选的。
3.  在系统要求验证时重复输入该密码短语。
4.  现在创建 SSH 密钥，转到之前的路径，并复制 `id_rsa.pub` 的内容。
5.  转到 GitHub，如图 11-1 所示。

```
ssh-keygen -t rsa
```

![](img/527969_1_En_11_Fig2_HTML.jpg)

一个菜单的截图，列出了不同的选项，其中 SSH 和 GPG 密钥选项被选中，并用箭头指向该选项。

图 11-2

GitHub SSH 密钥

1.  在下一个屏幕，你需要选择添加 SSH 密钥，如图 11-2 所示。

![](img/527969_1_En_11_Fig3_HTML.jpg)

SSH 密钥对话框的截图，屏幕右上角的新 SSH 密钥按钮用箭头高亮显示。下方文字显示：您的账户没有关联任何 SSH 密钥。请查阅我们的生成 SSH 密钥指南。

图 11-3

将 SSH 密钥添加到 GitHub

1.  在下一个屏幕，点击“新建 SSH 密钥”来复制公钥，如图 11-3 所示。

### HTTPS

完成上述通用步骤后，如果使用此选项克隆仓库，HTTPS 就很简单了。

当你克隆 GitHub 仓库时，需要提供 GitHub 用户名和密码。见图 11-4。

![](img/527969_1_En_11_Fig4_HTML.jpg)

一个对话框的截图，在克隆选项下有 HTTPS、SSH 和 GitHub CLI 等选项。其中 HTTPS 选项被选中，下方显示包含一个 HTTPS 链接的输入框。

图 11-4

HTTPS GitHub 链接

至此，你应该准备好开始第一个项目了。

## 项目 1：创建 AWS 端点

该项目包含以下内容：

*   一个 Lambda 函数，用于将请求负载存储到 DynamoDB 数据存储中
*   一个由 EventBridge 规则每七天触发的 Lambda 函数

该解决方案包含多个使用 Terraform 自动化部署的 GitHub Action 工作流。工作流使用远程 S3 后端来存储 Terraform 状态文件。参见图 11-5。

![](img/527969_1_En_11_Fig5_HTML.jpg)

一个流程图。互联网生成函数 URL 以传输到存储负载 Lambda，并将负载数据和更新后的总计数存入数据库。定时事件桥接规则生成报告 Lambda，将报告存入报告存储桶并读取数据库中的总计数。

图 11-5

项目架构

这是项目链接： [`https://github.com/OsamaOracle/AWS-endpoint`](https://github.com/OsamaOracle/AWS-endpoint)

### 仓库结构

图 11-6 展示了如何查看 GitHub 的文件夹结构。

![](img/527969_1_En_11_Fig6_HTML.jpg)

GitHub 文件夹和文件结构的截图，列出了 4 个文件夹和 4 个文件。

图 11-6

仓库结构

以下是文件夹和文件的详细说明：

*   `.docs` 包含 Readme 文件中的所有图片。
*   `.github/workflows`
    *   `deploy-app-to-aws.yaml` 是用于部署应用的 GitHub Action 流水线。
    *   `deploy-backend-to-aws.yaml` 将仅运行一次，用于创建 Terraform 的后端。
*   `App`
    *   `Main.tf` 将创建所有必需的 Amazon AWS 资源，如策略、Lambda 和 CloudWatch。
    *   `Output.tf` 是 Terraform 部署后的函数 URL 输出。
    *   `Variable.tf` 中的值将用作主文件。
    *   `Src` 文件夹
        *   `generate-report-lambda-function` 是通过 Lambda 生成报告的 Python 函数。
        *   `Store-payload-lambda-function` 是将端点存储到 DynamoDB 数据存储中的函数。
*   `Backend` 是 Terraform 状态文件的保存位置，并将通过 GitHub Action 自动部署。



### 如何使用该解决方案？

要保存一个数据负载，请向该函数 URL 发送一个 POST 请求（你也可以在 AWS 管理控制台的`store-payload` Lambda 函数资源中找到该 URL）。

```bash
> curl -i \
-d '{"key1":"value1", "key2":"value2"}' -H "Content-Type: application/json" \
-X POST https://e4aj24hziroq2sjpdzw4riwxey0hssvf.lambda-url.eu-central-1.on.aws
```

**注意**  
该函数 URL 仅支持根路径上的 POST 请求。任何其他请求都将被拒绝。

图 11-7 显示了上述命令的输出结果。

![](img/527969_1_En_11_Fig7_HTML.jpg)

POST 输出结果的截图。包括内容类型、内容长度、连接、请求 ID 和跟踪 ID 等参数的值。

**图 11-7**  
POST 输出

你可以使用 AWS DynamoDB 控制台（图 11-8）确认数据负载已成功存储。请打开该控制台，并从`payload-datastore`表中检索所有项目。

![](img/527969_1_En_11_Fig8_HTML.jpg)

AWS `payload-datastore`页面的截图，显示有“扫描或查询”项目以及“已返回项目”部分。屏幕左侧有一个标题为“表”的面板，其中选中了`payload-datastore`。

**图 11-8**  
DynamoDB 数据存储

在一段时间后，`generate-report` Lambda 函数将被自动触发，并生成一份包含数据存储中项目总数的报告，如图 11-9 所示。

![](img/527969_1_En_11_Fig9_HTML.jpg)

AWS Lambda CloudWatch 日志组中，时间戳和消息选项卡下列出的日志事件截图。

**图 11-9**  
包含数据存储中项目总数的报告

### 如何将解决方案部署到 AWS

要讲解决方案部署到 AWS，请遵循以下步骤：

![](img/527969_1_En_11_Fig10_HTML.jpg)

“设置”下“操作密钥和变量”页面的截图，屏幕右上角的“新建仓库变量”按钮被高亮显示。其下方列出了仓库变量。

**图 11-10**  
定义 GitHub 变量

1. Fork 该仓库或将源代码推送到 GitHub。
2. 在项目中，选择 **Secrets and Variables** ➤ **Actions** ➤ **Variables**（图 11-10），并配置以下环境变量：
   - `TF_BACKEND_STATE_BUCKET` – 用于存储 Terraform 状态的存储桶名称。
   - `TF_BACKEND_STATE_KEY` – 用于存储 Terraform 状态的对象名称。
   - `TF_BACKEND_LOCKS_DYNAMODB_TABLE` – 用于存储 Terraform 锁的 DynamoDB 表名称。
   - `REPORT_BUCKET_EXISTS` – 一个标志，指示报告存储桶是否已存在；如果设置为 `false`，Terraform 配置将自动创建一个新的。
   - `REPORT_BUCKET_NAME` – 用于存储报告的存储桶名称。
   - `AWS_REGION` – 所需的 AWS 区域。参见图 11-10。

![](img/527969_1_En_11_Fig11_HTML.jpg)

从 GitHub 中选择“设置”选项卡的截图，显示“操作密钥和变量”页面，屏幕右上角的“新建仓库密钥”按钮被高亮显示。包含 2 个密钥键。

**图 11-11**  
在 GitHub 内部将访问密钥和秘密定义为密钥

3. 在项目中，选择 **Secrets and Variables** ➤ **Actions** ➤ **Secrets**（图 11-11），并配置以下密钥：
   - `AWS_ACCESS_KEY_ID` – 用于 Terraform 配置部署的 AWS 访问密钥 ID。
   - `AWS_SECRET_ACCESS_KEY` – 用于 Terraform 配置部署的 AWS 秘密访问密钥。

![](img/527969_1_En_11_Fig12_HTML.jpg)

标题为“使用 Terraform 将 Terraform 后端部署到 AWS”的截图，下方列出了 9 个已启用的选项。

**图 11-12**  
GitHub 工作流操作

4. 运行“Deploy Terraform backend to AWS workflow”（图 11-12），该工作流会创建用于存储和维护 Terraform 状态所需的资源，并确保其成功完成。

![](img/527969_1_En_11_Fig13_HTML.jpg)

标题为“使用 Terraform 将应用程序部署到 AWS”的页面截图。“Terraform Apply”选项已启用，并附有作业摘要列表。

**图 11-13**  
Terraform 无需人工干预即可自动运行

5. 运行“Deploy application to AWS workflow”（图 11-13），该工作流会创建应用程序资源，并确保其成功完成。

在 Terraform Apply 步骤结束时，你将看到函数 URL，形如 `https://<random-string>.lambda-url.<region>.on.aws/`。这个 URL 可用于在数据存储中保存数据负载。

运行部署工作流后，你可以检查它是否创建了两个 Lambda 函数，如图 11-14 和图 11-15 所示。

![](img/527969_1_En_11_Fig14_HTML.jpg)

AWS Lambda 的截图，其中选中了该函数。右侧面板显示了两个函数名称及其描述、包类型、运行时和上次修改时间。右侧角落的“创建函数”按钮被高亮显示。

**图 11-14**  
由 GitHub 操作部署的 Lambda 函数

![](img/527969_1_En_11_Fig15_HTML.jpg)

从 Amazon S3 存储桶中选择的“属性”选项卡截图。它显示了对象概览，包含所有者、AWS 区域、上次修改时间、大小、类型和密钥等详细信息。

**图 11-15**  
由 Lambda 生成的 S3 报告

要查看初始报告，请打开 AWS 管理控制台中已配置的 S3 报告存储桶。

## 项目 2：创建 EKS 实例并通过 Terraform 将应用程序部署到集群

此仓库包含来自 [`https://dotnet.microsoft.com/en-us/learn/aspnet/hello-world-tutorial/intro`](https://dotnet.microsoft.com/en-us/learn/aspnet/hello-world-tutorial/intro) 的示例应用、一个简单的 Dockerfile 以及一个对应的 Helm chart。参见图 11-16。

![](img/527969_1_En_11_Fig16_HTML.jpg)

标题为“ASP.NET 教程 – 5 分钟 Hello World”的截图，窗口选项卡已选中。右侧列出了简介、目的、先决条件、完成时间和场景。屏幕底部的“让我们开始吧”按钮被高亮显示。

**图 11-16**  
ASP.NET Hello World

目标是使用提供的简易 Dockerfile 和 Helm chart，将包含的应用程序（位于 `app/` 目录下）部署到你创建的 EKS 集群中，部署在一个以你名字命名的命名空间里。

此项目的目标是完成以下事项：

- 为部署启用 HPA，并将 CPU 的目标利用率设置为 80%，内存的目标利用率设置为 85%。
- 将 CPU 请求设置为 `150m`。
- 使应用程序具备高可用性。
- 通过服务将应用程序暴露给集群内部。
- 将应用程序暴露到互联网。你可以使用提供的 AWS 账户中已在 `eu-west-1` 区域创建的 Route 53 区域。
- 使应用程序的索引页面显示 `Hello {GREET_VAR}` 而不是“Hello world”，其中 `GREET_VAR` 是一个环境变量。该变量应从 `values.yaml` 文件中获取其值。

Terraform 代码将部署以下 AWS 资源：

- 虚拟私有云（VPC）
- 子网（公有子网、私有子网）
- NAT 网关
- EKS 集群
- ECR 私有仓库，将用于 Docker

以下是 EKS 的特性：

- 已启用 `AutoScaler`。
- 为集群在私有子网中设置一个工作节点。
- 为集群在公有子网中设置一个工作节点。



### 如何运行代码

这次，代码不会通过任何 pipeline 部署；相反，它将使用这里展示的 Terraform 代码手动部署：

```
terraform init
terraform plan
terraform approve --auto-approve
```

### 删除资源

```
terraform destroy --auto-approve
```

在此代码中，有些工作需要执行两次或手动执行；当你部署代码时，ECR 将开始创建镜像。因此，运行代码两次至关重要。

![](img/527969_1_En_11_Fig17_HTML.jpg)

仓库结构的截图。列出了 7 个文件，用于部署 EKS 的 Terraform 代码显示在每个文件夹的右侧。`eks.tf` 文件已被选中。

**图 11-17** — 仓库结构

-   Terraform 第一次尝试部署代码时会失败，因为 ECR 已创建但镜像尚未构建；你需要通过 ECR 访问 AWS 账户，然后选择仓库，查看推送命令，并手动运行它们。
-   复制 ECR ARN 并将其粘贴到`value.yaml`文件中，该文件位于 challenge 目录下。参见图 11-17。

下面是结构的详细说明：

-   `Aws.tf` 定义了所需的 provider 以及 EKS 将部署在哪个区域。
-   `Deployment.tf` 在 AWS 中创建 ECR 仓库以及使用 ECR 所需的策略。
-   `Kms.tf` 创建 EKS 密钥加密密钥。
-   `EKS.tf` 负责部署 EKS 和创建工作节点；我使用的是 `terraform-aws-modules/eks/aws`，这是一个稳定的外部模块。
-   `Provider.tf` 定义了代码中每个组件的版本。
-   `Variable.tf` 包含所有可在过程中更改的变量，以使我们的代码更具可重用性。
-   `Vpc.tf` 是一个虚拟私有网络，负责创建子网。

以下是项目链接：[`https://github.com/OsamaOracle/Terraform-eks-helm-deployment`](https://github.com/OsamaOracle/Terraform-eks-helm-deployment)。

## 项目 3：使用 Terraform 创建 AWS 资源

本项目旨在演示 IaC–Terraform 的用法，但通过使用模块并使用 IaC 创建不同的 AWS 资源。

创建了以下模块：

-   AWS 网络、VPC、子网、NAT 网关、互联网网关
-   EKS
-   AWS RDS、MariaDB
-   Elasticache、Redis 集群
-   SSM 参数仓库
-   S3 存储桶
-   EC2 实例
-   EC2 密钥对
-   Web 应用防火墙 (WAF)
-   负载均衡器
-   EKS 的 IAM 策略

Terraform 代码由模块构建而成；利用模块可以通过重用您、其他团队成员或其他 Terraform 从业者发布的模块来节省时间并防止代价高昂的错误。

当你创建一个 Terraform 模块时，你可以按以下方式引用它：

```
module "vpc" {
source                 = "./vpc"
vpc_cidr               = var.vpc_cidr
public_list            = var.public_list
private_list           = var.private_list
public_security_group  = var.public_security_group
private_security_group = var.private_security_group
alb_name               = var.alb_name
prefix                 = local.prefix
}
```

每个模块都有输入供你选择；Terraform 模块是一个包含一组配置文件的文件夹，这些文件被一致地使用。通过将相关资源的集合封装在 Terraform 模块中，你可以为相关的基础设施部分编写更少的整体代码。

以下是项目链接：[`https://github.com/OsamaOracle/AWS_infrastructure_project`](https://github.com/OsamaOracle/AWS_infrastructure_project)。

此项目中模块的另一个例子是 `rds`，如下所示：

```
module "rds" {
source              = "./rds"
subnet_list         = module.vpc.private_subnet_ids
security_groups     = [module.vpc.vpc_security_group_private]
cluster_name        = var.cluster_name
master_username     = var.master_username
master_password     = var.master_password
engine              = var.engine
engine_version      = var.engine_version
instance_class      = var.instance_class
dbname              = var.dbname
username            = var.username
password            = var.password
port                = var.port
allocated_storage   = 20
skip_final_snapshot = var.skip_final_snapshot
multi_az            = var.multi_az
environment         = var.environment
}
```

这次模块的输入与 VPC 不同，因为每个模块都有自己的信息，并且每个 AWS 服务都有其强制性要求。参见图 11-18。

![](img/527969_1_En_11_Fig18_HTML.jpg)

Terraform 模块下 12 个文件夹列表的截图。用于部署不同 AWS 资源的 Terraform 代码显示在每个文件夹的右侧。

**图 11-18** — Terraform 模块文件夹

这些模块中的每一个都包含两个必要的文件。

-   `Main.tf`
-   `Variable.tf`

主文件将包含要创建的资源；例如，参见图 11-19。

![](img/527969_1_En_11_Fig19_HTML.jpg)

一个包含 19 行代码的模块文件 `main.tf` 的截图。资源包括：`aws_elasticache_subnet_group` 和 `aws_elasticache_cluster`。

**图 11-19** — 模块文件 `main.tf` 内部

### 如何运行代码

这次，代码不会使用任何 pipeline 部署；相反，它将使用这里展示的 Terraform 代码手动部署：

```
terraform init
terraform plan
terraform approve --auto-approve
```

项目内部有一个名为 `backend.tf` 的文件；此文件允许你将状态文件上传到 Amazon S3。在运行代码之前必须创建好存储桶。

```
# terraform {
#   backend "s3" {
#     bucket =  aws_s3_bucket.backend_bucket.id
#     key    = "terraform.tfstate"
#     region = "eu-central-1"
#   }
# }
```



## 项目 4：创建 CloudFormation 项目

在这个项目中，我们将使用另一个基础设施即代码（IaC）服务——`AWS CloudFormation`。在实施此项目前，理解我们将从先前项目中重复提及的概念至关重要，但这次我们将使用 `IaC` 来实现。

我们将在代码中完成几项工作。首先，我们将对 Linux 进行"加固"。加固 Linux 或其他任何操作系统，通过纳入预防措施来提升系统安全性。Linux 发行版由许多必须精心构建的组件组成，因此可能存在许多未妥善处理的环节。机器的安全风险与其复杂性成正比。

此外，日志文件提供了 Linux 操作系统、程序和系统所执行操作的历史记录，这有助于诊断问题，并在本例中用于部署 `CloudWatch` 代理。

本项目旨在准备一个经过加固、配置了日志记录且高可用的服务器，用于托管一个响应发送请求的简单应用程序；所有这些工作都将使用 `IaC` 和 `CloudFormation` 完成。表 11-1 简要列出了项目的每个步骤及其目的。

**表 11-1** CloudFormation 项目摘要

| 项目步骤 | 目的 |
| --- | --- |
| 基础架构与虚拟机设置 | 可运行的 `CloudFormation` 模板，用于部署设置实例所需的基础设施 |
| 应用程序设置 | 应用程序代码与设置选项 |
| 日志记录设置 | 在系统上设置日志记录机制的脚本 |
| 加固 | 用于加固操作系统以抵御常见网络攻击的脚本 |
| 最终输出 | `CloudFormation` 脚本、实施方案与文档 |

代码将首先设置包含 `VPC` 和子网的网络，如图 11-20 所示。

![](img/527969_1_En_11_Fig20_HTML.jpg)

*AWS 模板格式版本的代码行截图，包含 class、description、type、default、constrain description、minimum value 和 maximum value 等参数。描述内容为："在自动扩缩组中部署带有自定义请求回显应用的 EC2 实例。"*

**图 11-20** 用于设置 `VPC` 的 CloudFormation 部分

接下来，我们将基于 AWS 市场的预定义 `AMI` 设置 `EC2` 实例，并将其部署到之前的 `VPC` 中，同时设置一个 `SSH` 密钥（该密钥可更改，你也可以使用自己的密钥），如图 11-21 所示。

![](img/527969_1_En_11_Fig21_HTML.jpg)

*SSH 公钥的代码行截图，包含 description、type、default 和 ASG min count。描述内容为："自定义管理用户的 SSH 密钥对。"*

**图 11-21** `EC2` 实例的 SSH 密钥

然后，我们将设置一个小型应用程序，让 `Nginx` 执行回显功能，并运行一个执行简单加固的 bash 脚本；该 bash 脚本已上传至我的 `S3` 存储桶。

[`https://osamaoracle.s3.eu-west-2.amazonaws.com/Hardening/restricted_user.sh`](https://osamaoracle.s3.eu-west-2.amazonaws.com/Hardening/restricted_user.sh)

接下来，我将配置 `CloudWatch` 代理，这需要根据我的设置进行配置，我将使用已上传到 `S3` 存储桶的配置。

[`https://osamaoracle.s3.eu-west-2.amazonaws.com/Logging/cwagent-config-2.json`](https://osamaoracle.s3.eu-west-2.amazonaws.com/Logging/cwagent-config-2.json)

然后，我将部署应用程序，并根据本项目已编写好并作为模板上传到我 `S3` 存储桶的配置来配置 `Nginx` Web 服务器。

### 项目架构

图 11-22 展示了项目架构。

![](img/527969_1_En_11_Fig22_HTML.jpg)

*VPC 云的 3D 布局示意图，包含 5G 和 T2 模块。用户通过互联网网关进入 VPC 云并到达 T2 模块，该模块进一步通向 CloudWatch 和 AWS Systems Manager。*

**图 11-22** 项目架构

基本架构包括以下组件：

* 一个 `VPC`
* 两个公共子网
* 一个互联网网关
* 一个 `AutoScaling` 组

该单个自动扩缩组跨越两个可用区（`AZ`），每个可用区中有一个子网，因此，一个 `AZ`/数据中心发生故障不会影响解决方案的可用性，应用程序仍能保持运行。

将为所有关键日志配置日志记录并存储在 `CloudWatch` 中；操作系统也将被加固以抵御网络威胁。

### 应用程序设置

实例上已设置一个基于 Python 的 Flask 应用程序，用于回显用户发送的请求。

该应用程序已配置为在系统重启后自动启动。

#### 日志记录

实例上已设置一个用于监控系统状态的 `CloudWatch` 代理。

#### 加固

Ubuntu 18.04 操作系统已按以下方式加固：

* 已对底层卷设置加密。
* 已创建自定义管理用户。
* 也已创建自定义受限用户。
* 已实施 IP 禁止系统，以通过 `SSH` 和应用程序端口阻止对系统的相关网络攻击。
* 系统软件包也会每月升级。

以下是项目链接：[`https://github.com/OsamaOracle/Complete-AWS-Project`](https://github.com/OsamaOracle/Complete-AWS-Project)。

## 总结

在最后一章中，我分享了使用不同 `DevOps` 技术以及其他章节中相同工具的项目，但在每个项目中，我向你展示了如何以不同方式使用这些工具。

你越是实践 `DevOps`，每次学到的东西就越多；应用和实践 `DevOps` 至关重要，这能让你理解工具及其使用方法。



