# module.http_sg_ingress.aws_security_group.security_group 已被更改

```hcl
~ resource "aws_security_group" "security_group" {

    id                     = "sg-064becd5995aae1bb"

    ~ ingress                = [

        + {

            + cidr_blocks      = [

                + "0.0.0.0/0",

            ]

            + description      = ""

            + from_port        = 8080

            + ipv6_cidr_blocks = []

            + prefix_list_ids  = []

            + protocol         = "tcp"

            + security_groups  = []

            + self             = false

            + to_port          = 8080

        },

        + {

            + cidr_blocks      = [

                + "0.0.0.0/0",

            ]

            + description      = ""

            + from_port        = 80

            + ipv6_cidr_blocks = []

            + prefix_list_ids  = []

            + protocol         = "tcp"

            + security_groups  = []

            + self             = false

            + to_port          = 80

        },

    ]

    name                   = "http_sg_ingress"

    tags                   = {

        "Environment" = "dev"

    }

    # (7 个未更改的属性已隐藏)

}
```

XXXXXXXXXXXXXXX------内容已省略-------XXXXXXXXXXXXXXXXXXXXX

CLI 输出 3-32

为协调 AWS GUI 中的更改而执行的 Terraform plan

```
Terraform 检测到已添加一条端口为 8080 的新规则，因此提供了协调这些更改的计划。在协调之前，让我们检查当前的 `terraform.tfstate` 文件是否包含我们所做的更改。
```

```cmd
cmd> terraform show | grep 8080
```

CLI 输出 3-33

Terraform show 命令，用于 grep 端口 8080

```
可以看到，上述输出为空，这意味着我们当前的状态中没有这个新的安全组，而 Terraform 检测到了我们在 AWS GUI 上手动执行的一些更改。

让我们运行 `terraform apply` 来协调这些更改，然后执行 `terraform show` 并 grep 端口 8080，可以看到状态已经协调一致。
```

```cmd
cmd> terraform apply --auto-approve

cmd> terraform show | grep 8080

from_port        = 8080

to_port          = 8080

cmd> terraform destroy --auto-approve
```

CLI 输出 3-34

通过 terraform apply 进行协调

```
提示

`driftctl` 是一款优秀的工具，用于检测、跟踪和告警基础设施的配置漂移（[`https://driftctl.com/`](https://driftctl.com/)）。

AWS Config 也是 AWS 提供的一项非常出色的服务，用于监控、检测和告警云基础设施的更改（[`https://aws.amazon.com/config`](https://aws.amazon.com/config)）。
```

## 3.9 清理

为避免产生不必要的费用，请执行以下命令，确认已删除所有资源。

```cmd
cmd> export AWS_PROFILE=gitops

cmd> cd chapter3/infra/iteration1

cmd> terraform destroy --auto-approve

cmd> cd chapter3/infra/iteration2

cmd> terraform destroy --auto-approve

cmd> cd chapter3/infra/iteration3

cmd> terraform destroy --auto-approve
```

CLI 输出 3-35

用于完全清理的 Terraform destroy 命令

```
强烈建议您在 AWS GUI 上访问 EC2 控制台，再次确认所有内容是否已删除。**“实例（运行中）”字段应显示为 0。**

![](img/524191_1_En_3_Fig6_HTML.jpg)

图 3-6

EC2 实例仪表盘显示正在运行的实例数为零

注意

请始终仔细核对区域；本章我们一直使用的是 `us-east-2`。

## 3.10 Terraform 命令参考

列出一些 Terraform 命令以供参考。

表 3-1

Terraform 命令参考

| 命令 | 描述 |
| --- | --- |
| `terraform init` | 通过下载依赖项来初始化 Terraform 代码 |
| `terraform plan` | 显示将对云基础设施执行的 CRUD（创建、读取、更新和删除）操作的详细信息。使用 `-out filename.tfplan` 标志将计划输出到文件 |
| `terraform apply` | 接受并应用前一阶段讨论的、将执行所有 CRUD 操作的更改。使用 `--auto-approve` 标志进行自动化 |
| `terraform destroy` | 销毁所有已定义的资源。使用 `--auto-approve` 标志进行自动化 |
| `terraform fmt` | 通过将规则应用于根目录下的所有 `.tf` 文件来格式化 Terraform 代码。使用 `-recursive` 标志将其应用于子目录中的所有 `.tf` 文件 |
| `terraform validate` | 验证 Terraform 配置文件 |
| `terraform show` | 以更易读的方式显示 `.tfstate` 文件的内容 |

## 3.11 本章小结

本章中，我们学习了如何使用 Terraform 在 AWS 云上创建一个托管 SSH 和 HTTP 服务的 EC2 服务器，同时也了解了其过程中的细微差别。Terraform 是一种声明式语法语言，尤其当我们有 Java、Python 等编程背景时，用其表述想法会略显困难。因此，我们学习了组织程序的最佳方式以及不同的语法，例如元参数、输出变量、模块等。我们还学习了如何通过选择性销毁资源来操作 Terraform 状态，并在实际部署配置出现偏差时进行状态协调。

在下一章中，我们将探讨如何远程管理 Terraform 状态，而非将其存储在本地，因为本地存储会妨碍协作，且风险极高。

# 4. Terraform Cloud 与工作区简介

在上一章中，我们通过一个在 AWS 上创建 EC2 实例的简单示例，初步了解了 Terraform。我们还通过三次不同的迭代，学习了一些编写 Terraform 代码的最佳实践。然而，上一章所学的内容仅适用于个人测试和开发，因为存储所有已配置云基础设施信息的 Terraform 状态文件是保存在开发者本地机器上的。

正如我们将要详细了解的那样，Terraform 状态文件是一个极其敏感且关键的文件，将其存储在本地机器上显然是不可取的。因此，在本章中，我们将探讨如何将 Terraform 状态存储在 Terraform Cloud 中，这是由 Terraform 的创建者提供的一项服务。在 Terraform Cloud 中，状态文件更易于访问，并且我们可以很好地避免意外删除/修改带来的困扰，从而保护整个基础设施即代码（Infrastructure-as-Code）操作的完整性。我们还会探讨如何通过最少的调整，在多个环境中部署同一份 Terraform 代码。

## 4.1 先决条件

除了前述章节的内容外，本章还需要满足以下先决条件：

-   Terraform Cloud 账户 – 用于远程管理 Terraform 状态。请注册并创建一个免费账户。
    -   [`https://app.terraform.io/signup/account`](https://app.terraform.io/signup/account)

## 4.2 Terraform 状态管理

当你执行 `terraform apply` 时，Terraform 会根据提供的指令在云中创建/更新/删除你的基础设施。一旦 `apply` 操作完成，它还会创建一个名为 `terraform.tfstate` 的文件，详细记录当前基础设施中所有资源的信息。换句话说，`terraform.tfstate` 反映了你云基础设施“期望”状态的实现。这是一个庞大的 JSON 文件，我们在前几章中已经见过，它是整个 Terraform 操作流程中**最重要的文件之一**。该文件总是在执行了 `terraform apply` 的根目录下创建。

此文件必须遵循安全领域的 CIA 三元组原则，即机密性（Confidentiality）、完整性（Integrity）和可用性（Availability）。

-   **机密性** – Terraform 状态文件是明文的 JSON 文件，因此应将其存放在只有少数人可访问的位置。任何嵌入在 Terraform 文件中的机密信息，在此处也会以明文形式显示。

-   **完整性** – 切勿尝试手动修改状态文件，因为它包含你云基础设施的详细信息。因此，只允许 Terraform 二进制程序对其进行编辑。

-   **可用性** – Terraform 在执行 `plan`、`apply` 和 `destroy` 时，需要能够读取该文件；因此，应确保 Terraform 二进制程序可以访问它。

Terraform 二进制程序在操作 `terraform.tfstate` 文件时，会在使用时对其进行**锁定**。在此期间，它不允许任何人查看、编辑甚至删除该文件。这是 Terraform 在本地机器上管理 `tfstate` 文件 CIA 三元组的方式，如下图所示。

![](img/524191_1_En_4_Fig1_HTML.jpg)

图 4-1 本地保存时的 Terraform 状态

现在，你应该已经意识到，为什么在启动云基础设施时（特别是生产环境），不应该从本地机器操作 Terraform。让我们详细阐述一些原因：

-   本地管理 `tfstate` 文件不利于协作。如果你在团队中工作，就必须手动分享 `tfstate` 文件，这种方式不可扩展。

-   将状态存储在本地机器上，确实容易遭到意外删除和修改，从而破坏 CIA 三元组。

-   在多环境设置的情况下，我们需要在本地维护多个状态文件，这使得管理极其困难。

因此，我们需要将状态文件保存在一个：

-   授权人员可以访问的位置
-   能够维护完整 CIA 三元组的位置
-   能够实现文件锁定，避免多人同时推送不同更改的位置
-   便于进行多环境设置和维护的位置

## 4.3 Terraform Cloud 简介

我个人并不迷信银弹理论，但对于之前讨论的 Terraform 状态管理需求来说，Terraform Cloud 确实是一颗银弹，能够解决这些问题。

**注意：** 在 2019 年之前，开发者会将 Terraform 状态存储在云存储解决方案中，例如 AWS 的 S3 存储桶、GCP 的 Cloud Storage 等。这种做法至今仍然普遍，因为它有助于解决上述问题；然而，我们之所以探索 Terraform Cloud，是为了访问其各种其他功能，例如 API 自动化和版本控制系统（VCS）链接，这些我们将在接下来的章节中探讨。

通过将你的本地 Terraform 工作区配置为与 Terraform Cloud 连接，所有操作（如 `plan`、`apply`、`destroy` 等）现在都完全委派给 Terraform Cloud 执行。你的状态也安全地存储在 Terraform Cloud 中，如下所示。

![](img/524191_1_En_4_Fig2_HTML.jpg)

图 4-2 存储在 Terraform Cloud 中的 Terraform 状态

在 Terraform Cloud 中，为了存储状态，我们需要创建“工作区”（workspaces），这有助于在逻辑上隔离 Terraform 操作的所有方面。我们可以为特定环境（如 staging、prod 等）定义工作区，并为这些环境分配特定的配置。因此，通过利用同一代码库，工作区使得无缝创建独立环境变得极为简单。

## 4.4 Terraform Cloud – 入门指南

### 创建工作区

注册免费 Terraform Cloud 账户并登录后，您应该能看到如下所示的界面。我们需要点击 **从零开始创建**。

![](img/524191_1_En_4_Fig3_HTML.jpg)

图 4-3 Terraform 从零开始界面

> **注意**：Terraform Cloud 用户界面在不断变化。您看到的屏幕截图截止于 2022 年 5 月 11 日。

在 Terraform Cloud 中，我们需要创建的第一个对象是**组织**，因此请输入合适的组织名称和您的电子邮件地址，然后点击 **创建组织**，如下所示。

> **注意**：此处您可能需要为组织创建一个唯一的名称，因为 `practicalgitops` 可能无法使用。

![](img/524191_1_En_4_Fig4_HTML.jpg)

图 4-4 创建组织界面

在下一个界面上，它将重定向您，让您从以下三个选项中选择：

*   **版本控制工作流** – 直接从 GitHub 执行 `terraform`。Terraform Cloud 会将 `terraform` 应用安装到我们希望连接的仓库中。每当有 `git push` 时，就会触发执行。
*   **CLI 驱动工作流** – 从您的 CLI 执行 `terraform`。将 CLI 的 `terraform` 二进制文件与 Terraform Cloud 连接起来。需要手动发送命令作为触发器。
*   **API 驱动工作流** – 使用 Terraform API 执行 `terraform`。提供 Terraform Cloud 令牌并访问 Terraform Cloud 环境。触发器可以进行高度定制。

上述所有选项的共性功能是：`terraform` 状态存储在 Terraform Cloud 应用程序中。

在本章中，我们将深入探讨**CLI 驱动工作流**，在第 5 章中，我们将研究另外两种选项。

![](img/524191_1_En_4_Fig5_HTML.jpg)

图 4-5 选择 CLI 驱动工作流

在下一个界面上，将工作区名称添加为 `dev`，并附上合适的描述，然后点击 **创建工作区**。

![](img/524191_1_En_4_Fig6_HTML.jpg)

图 4-6 创建一个名为 `dev` 的工作区

### 配置工作区

我们已经创建了工作区，但尚未完全配置；因此，请点击 **设置 ➤ 常规**，如下所示。

![](img/524191_1_En_4_Fig7_HTML.jpg)

图 4-7 访问工作区设置

在这里，我们只需要更改一项设置，如下所示。但是，在下一章中，我们需要添加一个额外的“Terraform 工作目录”设置。

*   将 Terraform 版本锁定为 **1.0.0**

点击 **保存设置**。

![](img/524191_1_En_4_Fig8_HTML.jpg)

图 4-8 修改 Terraform 版本

### 工作区变量

接下来，点击设置左侧的“变量”选项卡，或者直接浏览至[`https://app.terraform.io/app/<组织名称>/workspaces/<工作区名称>/variables`](https://app.terraform.io/app/%253Corganisation-name%253E/workspaces/%253Cworkspace-name%253E/variables)。

![](img/524191_1_En_4_Fig9_HTML.jpg)

图 4-9 访问 Terraform 变量部分

这里，我们需要添加四个变量：两个环境变量和两个 Terraform 变量。

*   **环境变量**
    *   AWS 访问密钥 ID：`AWS_ACCESS_KEY_ID`
    *   AWS 秘密访问密钥：`AWS_SECRET_ACCESS_KEY`

![](img/524191_1_En_4_Fig10_HTML.jpg)

图 4-10 配置 AWS 环境变量

*   **Terraform 变量**
    *   AWS 区域：`region: us-east-2`
    *   环境：`environment: dev`

![](img/524191_1_En_4_Fig11_HTML.jpg)

图 4-11 配置 Terraform 变量

您的变量页面应显示以下详细信息。

![](img/524191_1_En_4_Fig12_HTML.jpg)

图 4-12 Terraform Cloud 所有变量已配置

环境变量被 Terraform 用于配置运行 `terraform` 所需的执行环境。例如，我们提供了 AWS 访问密钥作为环境变量，以设置 AWS 环境，就像我们在前几章中使用 `AWS_PROFILE` 变量一样。

Terraform 变量包含 Terraform 执行所需的数据，并且可以在工作区中进行配置。

### Terraform 登录

接下来，我们需要将焦点转移到终端，执行一个非常重要的命令。请打开您安装了 Terraform 的终端窗口，执行命令 `terraform login`，并遵循以下步骤：

1.  执行命令 `terraform login`。
2.  它会请求您允许将令牌存储在一个名为 `credentials.tfrc.json` 的文件中。
3.  一旦您输入“是”，它将打开您的浏览器并导航到以下链接：[`https://app.terraform.io/app/settings/tokens?source=terraform-login`](https://app.terraform.io/app/settings/tokens%253Fsource%253Dterraform-login)，请求您允许创建一个 API 令牌。为令牌提供任意名称，然后点击 **创建 API 令牌**。

![](img/524191_1_En_4_Fig13_HTML.jpg)

图 4-13 创建 API 令牌界面

4.  复制生成的令牌。

![](img/524191_1_En_4_Fig14_HTML.jpg)

图 4-14 复制生成的令牌

5.  将其粘贴到命令行中光标等待您输入的位置。

![](img/524191_1_En_4_Fig15_HTML.jpg)

图 4-15 粘贴 Terraform API 令牌

现在，我们已经成功地将我们的 CLI 与 Terraform Cloud 连接起来了！

> **注意**：这是一个非常敏感的操作；因此，您需要确保对此文件的访问权限受到限制。**仅本章需要此操作**；之后您可以通过删除此文件来废弃该值。

### 4.4.5 在 Terraform Cloud 中运行 Terraform

现在，让我们在 Terraform Cloud 上执行我们在上一章第三次迭代中开发的代码，而不是在本地执行！

然而，在进入执行部分之前，有一项小改动需要说明。我们添加了三个新文件：`backend.tf`、`dev.hcl` 和 `prod.hcl`。
```


cmd>cd chapter4/infra

cmd> tree -a

.

├── backend.tf

├── dev.hcl

├── main.tf

├── modules

│   └── securitygroup

│       ├── main.tf

│       ├── output.tf

│       └── variables.tf

├── output.tf

├── prod.hcl

├── providers.tf

├── scripts

│   └── user_data.sh

├── terraform.auto.tfvars

└── variables.tf

3 directories, 12 files

CLI Output 4-1

Chapter4 目录结构

`backend.tf` 文件告知 terraform 状态需要远程存储，并且状态的准确位置分别在用于开发和生产工作空间的 `dev.hcl` 和 `prod.hcl` 文件中提供。

```
File: chapter4/infra/dev.hcl

1: workspaces { name = "dev" }

2: hostname     = "app.terraform.io"

3: organization = "practicalgitops"

Code Block 4-3

dev.hcl 文件
```

```
File: chapter4/infra/backend.tf

1: terraform {

2:    backend "remote" {}

3: }

Code Block 4-2

backend.tf 文件
```

通过这个新的配置文件，我们基本上是在告诉 terraform 将 `terraform.tfstate` 文件存储在 `dev` 工作空间中，该工作空间是先前通过 GUI 在 `app.terraform.io` 上于 `practicalgitops` 组织中创建的。

现在让我们运行 Terraform 命令。

```
cmd> cd chapter4/infra

cmd> terraform init -backend-config=dev.hcl

Initializing modules...

- generic_sg_egress in modules/securitygroup

- http_sg_ingress in modules/securitygroup

- ssh_sg_ingress in modules/securitygroup

Initializing the backend...

Successfully configured the backend "remote"! Terraform will automatically

use this backend unless the backend configuration changes.

XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX

Code Block 4-4

运行 terraform init
```

这里有三点值得注意：

1.  `terraform init` 命令接受一个额外的参数（`-backend-config=dev.hcl`），用于指定关于 *remote* 后端配置的详细信息。

2.  现在所有内容都在 Terraform Cloud 中初始化，并且状态文件也将存储在那里，这一点从消息 **Successfully configured the backend “remote”** 中可以明显看出。

3.  最后但同样重要的是，我们不再指定 AWS Profile 凭证！不再需要导出 `AWS_PROFILE` 变量的命令，因为 terraform 将利用存储在 Terraform Cloud 中作为环境变量的 AWS 凭证！因此，我们可以从本地机器中移除 AWS 凭证！这是因为 `terraform login` 的作用。

让我们查看 `terraform plan` 的输出，如下所示。

```
cmd> terraform plan

Running plan in the remote backend. Output will stream here. Pressing Ctrl-C

will stop streaming the logs, but will not stop the plan running remotely.

Preparing the remote plan...

The remote workspace is configured to work with configuration at

dev relative to the target repository.

Terraform will upload the contents of the following directory,

excluding files or directories as defined by a .terraformignore file

at /chapter4/infra/.terraformignore (if it is present),

in order to capture the filesystem context the remote workspace expects:

/chapter4/infra

To view this run in a browser, visit:

https://app.terraform.io/app/practicalgitops/dev/runs/run-a3a6RtaP35qttEwj

XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX

Code Block 4-5

运行 terraform plan
```

让我们理解这里到底发生了什么。

1.  Terraform 会将我们整个工作目录（即 `dev` 目录下的所有内容）打包到 Terraform Cloud 中，因此，它会要求我们添加等效于 `.gitignore` 的 `.terraformignore` 文件，以防我们希望避免敏感或不必要数据的泄漏。

2.  接下来，一旦代码上传完毕，它将在云端执行 `terraform plan` 并将日志流式传输到这里。我们也可以选择在提供的链接中查看实时日志：[`https://app.terraform.io/app/practicalgitops/dev/runs/run-a3a6RtaP35qttEwj`](https://app.terraform.io/app/practicalgitops/dev/runs/run-a3a6RtaP35qttEwj)（请确保您已通过身份验证）。

**注意** 根据组织和工作空间名称的不同，您会得到略有不同的链接。另外，每次运行都有一个全局唯一的编号。

所以，让我们打开这个链接并查看它的样子。Terraform Cloud 输出了与我们在 CLI 中看到的完全相同的信息，但界面要漂亮得多。

![](img/524191_1_En_4_Fig16_HTML.jpg)

图 4-16 Terraform Cloud 上的 Terraform 计划输出

接下来，让我们执行 `terraform apply` 并观察会发生什么。

```
cmd> terraform apply

Running apply in the remote backend. Output will stream here. Pressing Ctrl-C

will cancel the remote apply if it's still pending. If the apply started it

will stop streaming the logs, but will not stop the apply running remotely.

Preparing the remote apply...

The remote workspace is configured to work with configuration at

dev relative to the target repository.

Terraform will upload the contents of the following directory,

excluding files or directories as defined by a .terraformignore file

at /chapter4/infra/.terraformignore (if it is present),

in order to capture the filesystem context the remote workspace expects:

/chapter4/infra
```


To view this run in a browser, visit:

`https://app.terraform.io/app/practicalgitops/dev/runs/run-XPKVvP68Xk4pEB33`

XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX

CLI Output 4-6

运行 `terraform apply`

```
`terraform apply` 命令也在 CLI 上输出了几乎相同的输出；然而，如果我们打开浏览器链接 [`https://app.terraform.io/app/practicalgitops/dev/runs/run-XPKVvP68Xk4pEB33`](https://app.terraform.io/app/practicalgitops/dev/runs/run-XPKVvP68Xk4pEB33)（请确保您已通过身份验证），它看起来略有不同。
```

![](img/524191_1_En_4_Fig17_HTML.jpg)

图 4-17 Terraform Cloud 上 `terraform apply` 的输出

这里发生的事情是，Terraform 正在 GUI 上等待我们的批准，即在浏览器上**确认并应用**计划。之前我们在 CLI 上得到一个光标（现在我们仍然会得到，但建议从云上应用）；然而，这里，它要求在 Terraform Cloud 门户上批准。

那么，让我们继续点击 **Confirm & Apply**，看看会发生什么。当您点击“Confirm & Apply”按钮时，它会要求输入评论；只需添加任何合适的评论，然后点击 **Confirm Plan**，如下所示。

![](img/524191_1_En_4_Fig18_HTML.jpg)

图 4-18 应用前的评论

我们可以看到计划正在被应用，如下所示。

![](img/524191_1_En_4_Fig19_HTML.jpg)

图 4-19 Terraform Cloud 上 `terraform apply` 的输出

一旦计划成功应用，导航到“概览”选项卡，您应该能够看到一个格式非常漂亮的输出，内容是关于此计划中已创建的所有内容，如下所示。

![](img/524191_1_En_4_Fig20_HTML.jpg)

图 4-20 Terraform 应用概览，显示所有已创建的资源

它还在“资源”选项卡旁边的选项卡中提供了输出的详细信息，如下所示。

![](img/524191_1_En_4_Fig21_HTML.jpg)

图 4-21 Terraform Cloud 上的 Terraform 输出字段值

有趣的是，相同的输出也会流式传输到我们的 CLI 中，如下所示。

![](img/524191_1_En_4_Fig22_HTML.jpg)

图 4-22 在 CLI 上流式传输的 Terraform Cloud 输出

太好了！我们现在通过 CLI 执行 Terraform 命令，所有操作都在 Terraform Cloud 上完成！现在，我们可以将这份源码分享给其他团队成员。他们可以修改 Terraform 代码并从自己的机器上进行部署，而 Terraform 状态则在团队之间保持共享。

每当团队成员运行 `terraform apply` 时，系统会先远程检查状态，然后在云端更新。

接下来，我们使用 `terraform destroy` 命令进行销毁，如下所示。我们可以使用 `--auto-approve` 标志来覆盖 Terraform Cloud 中销毁和应用操作所需的人工审批。

```
cmd> terraform destroy --auto-approve

远程后端执行应用操作。输出将在此处实时显示。如果仍处于待处理状态，按下 Ctrl-C

将取消远程应用。如果应用已启动，将停止日志流式传输，但不会停止正在远程运行的应用。

正在准备远程应用...

远程工作区配置为使用目标仓库中 dev 目录下的配置。

Terraform 将上传以下目录的内容，

并排除 /chapter4/infra/.terraformignore 文件中定义的文件或目录（如果存在），

以捕获远程工作区期望的文件系统上下文：

/chapter4/infra

要在浏览器中查看此运行，请访问：

https://app.terraform.io/app/practicalgitops/dev/runs/run-gkkgVav4xNCdcKQU

CLI 输出 4-7

运行 terraform destroy
```

### 4.4.6 Terraform Cloud 运行与状态

我们还可以在“运行”选项卡中获取工作区上执行的所有 Terraform 命令的完整日志，如下所示，最新的运行会排在最前面。如果我们直接从 CLI 运行，则永远无法获得这些日志。这有助于我们了解基础设施的变化方式、时间和内容，而如果使用云存储作为远程后端，除非我们自己开发解决方案，否则很难解析这些信息。

![](img/524191_1_En_4_Fig23_HTML.jpg)

图 4-23 Terraform Cloud 运行日志

现在，状态存储在 Terraform Cloud 中，可以通过导航到**状态**选项卡进行查看，如下所示。

![](img/524191_1_En_4_Fig24_HTML.jpg)

图 4-24 Terraform Cloud 中的 Terraform 状态日志

所有状态变更都会进行版本控制，我们可以查看两次连续运行之间状态配置的差异。我们点击第一个状态来查看更改。

![](img/524191_1_En_4_Fig25_HTML.jpg)

图 4-25 存储在 Terraform Cloud 中的 Terraform 状态

如下图所示，Terraform Cloud 显示了两者之间发生的更改。这里，我们看到的是应用步骤和销毁步骤之间的差异。红色高亮显示的是被销毁的资源。当我们使用 Terraform Cloud 运行基础设施时，将能够看到所有正在发生的更改。

![](img/524191_1_En_4_Fig26_HTML.jpg)

图 4-26 Terraform Cloud 状态差异

拥有每次运行的日志、显示每次运行的状态信息以及运行之间的差异，这些卓越的特性为我们提供了对基础设施变更的深刻洞察。如果我们将状态存储在云存储后端，则无法开箱即用地获得所有这些信息。我们可能需要将状态文件上传到另一个单独的软件中才能查看所有这些信息。然而，在 Terraform Cloud 中，这一切都是开箱即用的。

## 4.5 遵循 DRY 原则的多环境管理

在软件工程领域，DRY 是一个非常重要的概念，其基本含义是“不要重复自己”（Don't Repeat Yourself）。基础设施即代码将您的基础设施项目转变为软件项目，因此，同样的原则在此也同样适用。那么，我们如何编写符合 DRY 原则的 Terraform 代码呢？

### 4.5.1 添加生产环境

事实上，我们现有的代码库已经在这样做。我们唯一添加的文件是 `prod.hcl`，如下所示，它仅指向另一个工作区，即 `prod` 工作区。

```
文件: code\infra\prod.hcl

1: workspaces { name = "prod" }

2: hostname     = "app.terraform.io"

3: organization = "practicalgitops"

代码块 4-8

文件: code\infra\prod.hcl
```

让我们按照“创建工作区”部分中提供的相同步骤来创建一个新的 `prod` 工作区。

提示

强烈建议在此处使用 AWS Organizations 来创建不同的环境，以实现 `dev` 和 `prod` 账户之间的适当隔离。我们将在第 8 章中更详细地了解这一点，届时我们将完全使用 Terraform 设置并讨论采用多账户策略的 AWS Organizations。

保持与我们为 `dev` 工作区所做的所有步骤相同，这个新的 `prod` 工作区的唯一区别是我们在 Terraform Cloud 中添加了一个额外的变量，即 `instance_type` 变量，并为其赋值 `t3.small`。同时，我们将环境变量值更改为 `prod`。我们还可以更改区域。

![](img/524191_1_En_4_Fig27_HTML.jpg)

图 4-27 Terraform Cloud 变量

我们为什么要这样做？因为我们的生产系统需要配置稍高一些的机器。因此，我们可以通过在 Terraform Cloud 中指定 `terraform.auto.tfvars` 文件中任何变量的值来覆盖它。

这次，让我们通过指定一个不同的后端配置文件，在新的生产环境中运行 Terraform 代码。

```
cmd> cd chapter4/infra

cmd> terraform init -backend-config=prod.hcl

正在初始化模块...

正在初始化后端...

╷

│ 错误: 后端配置已更改

│
```

│ 检测到后端配置已更改，这可能需要迁移现有状态。

│

│ 如果您希望尝试自动迁移状态，请使用 `terraform init -migrate-state`。

│ 如果您希望在不更改状态的情况下存储当前配置，请使用 `terraform init -reconfigure`。

CLI 输出 4-9

运行 `terraform init` 时出错

```
当我们使用不同的后端配置运行 `terraform init` 时，会收到一个错误，因为 terraform 尚未为 `prod.hcl` 初始化；它之前是为 `dev` 环境初始化的。这里，我们有两个选择：

1. 运行 `rm -rf .terraform` 删除 terraform 配置，以便创建一个新的配置。
2. 运行 `terraform init -backend-config=prod.hcl -reconfigure`，这将重新配置状态。

不过，我们将继续使用非破坏性的方法，即如下所示重新配置状态。
```

```
cmd> terraform init -backend-config=prod.hcl -reconfigure

cmd> terraform plan

远程后端执行计划操作。输出将在此处实时显示。按下 Ctrl-C
将停止日志流式传输，但不会停止正在远程运行的计划。

XXXXXXXXXXXXXXX------已省略-------XXXXXXXXXXXXXXXXXXXXX
```