# aws_instance.apache2_server 将被创建

+ resource "aws_instance" "apache2_server" {

+ ami                                  = "ami-06c7d6c0987eaa46c"

XXXXXXXXXXXXXXX------已省略-------XXXXXXXXXXXXXXXXXXXXX

+ instance_type                        = "t3.small"

+ ipv6_address_count                   = (应用后可知)

+ ipv6_addresses                       = (应用后可知)

+ key_name                             = "gitops"

XXXXXXXXXXXXXXX------已省略-------XXXXXXXXXXXXXXXXXXXXX

```
cmd> terraform apply --auto-approve
```

CLI 输出 4-10

Terraform init 重新配置

### 4.5.2 Terraform 变量覆盖

这里有一个值得注意的有趣现象：我们在云端为 `instance_type` 设置的 Terraform 变量已被成功覆盖。

Terraform 变量遵循以下优先级顺序（优先级从高到低）：

1. Terraform Cloud 声明/环境变量
2. 在 CLI 中传递变量，例如 `terraform apply -var "instance_type=t3.small"`
3. 在 `terraform.auto.tfvars` 文件中传递变量值
4. 在 `.tf` 文件中通过 "default" 传递变量值

当 `terraform apply` 执行完成后，你会看到生产环境中启动了一个新的 EC2 实例。

通过这种方式，我们可以为不同环境配置不同的工作区，并调整 Terraform/环境变量，从而使用同一套代码库部署多种不同的环境，如下图所示。

![](img/524191_1_En_4_Fig28_HTML.jpg)

**图 4-28**
不同工作区的 Terraform Cloud

### 4.6 清理

为了确保不会产生不必要的费用，请执行以下命令确认已删除所有资源。

```
cmd> export AWS_PROFILE=gitops

cmd> cd chapter4/infra

cmd> terraform destroy --auto-approve
```

CLI Output 4-11

Running terraform destroy

强烈建议你访问 AWS 图形界面的 EC2 控制台，再次确认所有内容是否已删除。**实例（运行中）字段应显示为 0。**

![](img/524191_1_En_4_Fig29_HTML.jpg)

**图 4-29**
EC2 运行实例状态

**注意：** 务必再次检查区域；本章我们一直使用的是 `us-east-2`。

### 4.6.1 销毁 Terraform Cloud 工作区

出于某种原因，可能需要销毁某个工作区，例如更改工作流或误提交了敏感信息。

以下步骤说明了如何执行此操作：

1. 点击你想要销毁的工作区。

   ![](img/524191_1_En_4_Fig30_HTML.jpg)

   **图 4-30**
   点击要销毁的工作区

2. 然后点击 **设置**，再点击 **销毁与删除**，如下所示。

   ![](img/524191_1_En_4_Fig31_HTML.jpg)

   **图 4-31**
   点击销毁与删除

3. 向下滚动并点击 **从 Terraform Cloud 删除**。

   ![](img/524191_1_En_4_Fig32_HTML.jpg)

   **图 4-32**
   工作区删除

4. 系统会要求你输入要删除的工作区名称以确认删除。输入名称，然后点击 **删除工作区**，如下所示。

   ![](img/524191_1_En_4_Fig33_HTML.jpg)

   **图 4-33**
   删除工作区确认

5. 你的工作区及其所有运行和状态信息将被删除。

6. 同样地，销毁你的生产工作区。

### 4.7 Terraform Cloud 安全最佳实践

Terraform Cloud 现在不仅存储你的状态，还在配置你的 AWS 基础设施。因此，它成为组织极其关键的资产。

如果攻击者获得了你 Terraform Cloud 账户的访问权限，他们可以：

1. 获得对你 GitHub 仓库的只读访问权限
2. 删除云端工作区
3. 查看存储在 Terraform 状态文件中的敏感信息（如果有）

因此，确保采取某些必要的安全最佳实践至关重要，例如：

1. 类似于 AWS 组织，为不同环境创建独立的组织
2. 仅向有限用户提供访问权限：[`https://app.terraform.io/app/practicalgitops/settings/users`](https://app.terraform.io/app/practicalgitops/settings/users)
3. 为所有用户启用双重认证：[`https://app.terraform.io/app/settings/two-factor`](https://app.terraform.io/app/settings/two-factor)
4. 默认会话超时时间为 20160 分钟；你可能需要缩短它：[`https://app.terraform.io/app/practicalgitops/settings/authentication`](https://app.terraform.io/app/practicalgitops/settings/authentication)
5. 监控 VCS 事件：[`https://app.terraform.io/app/practicalgitops/settings/vcs-events`](https://app.terraform.io/app/practicalgitops/settings/vcs-events)
6. 监控用户的活跃会话：[`https://app.terraform.io/app/settings/sessions`](https://app.terraform.io/app/settings/sessions)
7. 设置强密码：[`https://app.terraform.io/app/settings/password`](https://app.terraform.io/app/settings/password)
8. 为每个用户创建令牌，并定期监控其使用情况：[`https://app.terraform.io/app/settings/tokens`](https://app.terraform.io/app/settings/tokens)

从安全角度来看，这些是可以遵循的一些最佳实践。

### 4.8 本章小结

在本章中，我们探讨了如何利用 Terraform Cloud 工具将 Terraform 状态存储在远程安全环境中。Terraform Cloud 还为我们提供了 Terraform 状态的版本管理功能，从而能够确定不同状态之间的变更，进而实现对基础设施变更的适当版本控制。它还有助于创建彼此独立的工作区，因此可以使用同一套代码库搭建不同的环境。最后，我们还了解了如何在某些不可预见的条件下，将 Terraform Cloud 中创建的工作区销毁作为必要的操作。

本章我们全面了解了如何远程存储 Terraform 状态；然而，我们仍需要手动执行命令来运行 Terraform。在下一章中，我们将探讨两种不同的方法，通过将 Terraform Cloud 与 GitHub 仓库关联，使其为我们执行命令。

## 5. 使用 Git 实现 Terraform 自动化

在上一章中，我们探讨了如何远程存储 Terraform 状态以支持更大团队的协作。然而，仅配置远程状态还不够，因为团队还需要协作处理代码变更。我们需要一种机制，让开发者能够将代码推送到 SCM（源代码管理）仓库，并在执行 Terraform 之前查看/审批彼此的更改。Git 支持完整的协作工作流；因此，在本章中，我们将介绍两种使用 GitHub 和 GitHub Actions 的方法。通过利用 Terraform Cloud 提供的 VCS 驱动工作流和 API 驱动工作流，我们能够消除开发者手动从 CLI 执行 Terraform 命令的责任，从而实现整个 Terraform 工作流的自动化。最后，我们还将探讨使用 VCS 工作流的缺点，以及为什么 GitHub Actions 是更优的选择。

### 5.1 前提条件

除前述章节外，本章还需满足以下前提条件：

- 已安装`Git`，并可在命令行中访问。
    - [`https://git-scm.com/book/en/v2/Getting-Started-Installing-Git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)提供了几乎所有主要操作系统的安装步骤。
    - 假设你已具备`git`命令和管理远程 Git 仓库的基本操作知识。
- 拥有`GitHub`账户；从本章开始，我们将创建多个仓库以保持学习的整洁性。
    - [`https://github.com/signup`](https://github.com/signup)
- 已通过`SSH`连接 GitHub（可选）
    - 我将主要使用`CLI`（命令行界面）进行 Git 操作，因此，执行`git push`时，系统会要求你输入 GitHub 凭据；若想避免此操作，可用`SSH`配置`Git`。
    - [`https://docs.github.com/en/authentication/connecting-to-github-with-ssh`](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)是一份指南，其中提供了在所有主要操作系统上进行配置的说明。
- `DockerHub`账户
    - [`https://hub.docker.com/signup`](https://hub.docker.com/signup)

### 5.2 使用 GitHub 实现 Terraform 自动化

到目前为止，我们一直在手动执行`terraform init`、`terraform plan`和`terraform apply`命令。在 Terraform Cloud 中，你只需提交代码到 Git 仓库，即可触发`terraform plan`！除了将代码检入仓库外，完全无需在命令行中执行任何命令。这可以通过 Terraform Cloud 的 VCS（版本控制系统）功能实现，我们需要将仓库与 Terraform Cloud 集成，之后一切管理操作都将在 Terraform Cloud 中完成。

#### 5.2.1 设置 GitHub 仓库

我们首先创建一个 GitHub 仓库。假设你已经登录 GitHub 账户，请导航至[`https://github.com/new`](https://github.com/new)创建新仓库，并按照以下步骤操作：

1.  为仓库取一个合适的名称。我选择遵循`section-chapter(n)`的命名惯例。
2.  选择合适的可见性。我暂时选择“私有（Private）”。
3.  点击“创建仓库（Create repository）”。

![](img/524191_1_En_5_Fig1_HTML.jpg)

**图 5-1** 创建 GitHub 仓库

仓库创建完成后，请务必记下你的仓库 URL。如果你已经为 GitHub 配置了 SSH 密钥，则可以选择 SSH 标签页，并记下此处显示的 GitHub SSH URL。

![](img/524191_1_En_5_Fig2_HTML.jpg)

**图 5-2** GitHub SSH URL

如果你尚未配置 SSH，并打算输入凭据，则请选择此处显示的 HTTPS 标签页。

![](img/524191_1_En_5_Fig3_HTML.jpg)

**图 5-3** GitHub HTTPS URL

> **注意：** 清楚自己使用的是 HTTPS 还是 SSH URL 至关重要，因为这将决定你检入代码时向 GitHub 进行身份验证的方式。

现在，导航至以下文件夹路径，让我们将代码上传到刚创建的 GitHub 仓库中。

```


```cmd
cd chapter5/vcs
```

```cmd
tree -a
```

```
.

├── .gitignore

├── README.md

└── infra

    ├── main.tf

    ├── modules

    │   └── securitygroup

    │       ├── main.tf

    │       ├── output.tf

    │       └── variables.tf

    ├── output.tf

    ├── providers.tf

    ├── scripts

    │   └── user_data.sh

    ├── terraform.auto.tfvars

    └── variables.tf

├── README.md

4 directories, 12 files
```

```cmd
git init
```

```cmd
git add .
```

```cmd
git commit -m "first commit"
```

```cmd
git branch -M main
```
