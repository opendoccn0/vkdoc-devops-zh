# 确保在此处添加您自己的仓库 URL

```
cmd> git remote add origin 
cmd> git push -u origin main
```

**CLI 输出 5-7** 将代码上传到 chapter5 gha 的远程仓库

既然我们已经将代码提交到仓库，接下来通过对其中一个 HTML 模板文件进行小幅编辑来触发工作流。由于此文件位于 `app` 文件夹中，GitHub 会感知到变更并触发工作流。

**提示：** 您也可以通过添加 `workflow_dispatch` 条件，从 GitHub 图形界面手动触发工作流，具体操作如下：[`https://github.blog/changelog/2020-07-06-github-actions-manual-triggers-with-workflow_dispatch/`](https://github.blog/changelog/2020-07-06-github-actions-manual-triggers-with-workflow_dispatch/)

```
File: chapter5/gha/app/src/main/resources/templates/add-user.xhtml

13: 
14: 
15:      Add Users
16:     
17:         
18:             
```

**代码块 5-8** HTML 模板编辑

访问 `chapter5/gha/app/src/main/resources/templates/add-user.xhtml` 路径下的文件，修改**第 15 行**，将 `Add Users` 文本更改为 `Add User` 或任意您喜欢的内容，如上所示在 `<h3>` 标签之间进行修改。

完成此更改后，只需再次运行以下命令来提交代码，以触发这些操作。

```
cmd> cd chapter5/gha
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add ..." to update what will be committed)
  (use "git restore ..." to discard changes in working directory)
	modified:   app/src/main/resources/templates/add-user.xhtml

cmd> git add .
cmd> git commit -m "trigger the workflow"
cmd> git push
```

**CLI 输出 5-9** 上传 HTML 模板的更改以触发 Docker 工作流

提交推送后，访问“操作”选项卡，观察工作流被启动的情况，如下所示。

![](img/524191_1_En_5_Fig26_HTML.jpg)

**图 5-26** Docker 工作流被触发

几分钟后，您应该能够看到我们的工作流执行完成，如下所示。所有步骤按顺序显示。

![](img/524191_1_En_5_Fig27_HTML.jpg)

**图 5-27** 所有工作流阶段完成执行

点击任意一个步骤查看日志。例如，我们点击**构建并推送**步骤来查看日志。

![](img/524191_1_En_5_Fig28_HTML.jpg)

**图 5-28** 构建并推送步骤的日志

在最后一步结束时，我们的 Docker 镜像被推送到 DockerHub，并可下载和运行。在本书后续章节部署 AWS EKS 集群时，我们将使用此镜像。就我而言，DockerHub 镜像已标记，可通过 `docker pull salecharohit/practicalgitops`（[`hub.docker.com/r/salecharohit/practicalgitops`](https://hub.docker.com/r/salecharohit/practicalgitops)）访问。

为方便本书阅读，我们将默认使用此镜像。当然，您也可以自由使用自己的应用程序镜像。

## 5.4 使用 GitHub Actions 实现 Terraform 自动化

我们看到了如何自动化持续部署 Docker 镜像更改的过程。以类似的方式，让我们了解如何促进 `infra` 目录中 Terraform 更改的持续部署。

### 5.4.1 代码走读

我们来看一下用于 Terraform 自动化的工作流文件的代码。

**注意：** 该文件位于 `chapter5/gha/.github/workflow` 文件夹中，但为了不影响前面章节的阅读流程，已将其完全注释。使用此部分内容时，请取消文件的注释。

```
File: chapter5/gha/.github/workflows/infra.yaml

01:# 使用 Terraform 自动化工作流的 GitHub Actions 工作流文件。
02:# 在 5.4.1 节 - 使用 GitHub Actions 进行 Terraform 自动化时取消注释
03: name: practicalgitops.infra
04:
05: on:
06:   push:
07:     branches:
08:       - main
09:     paths:
10:       - "infra/**"
11:       - "!**/README.md"
12:
13: jobs:
14:   terraform:
15:     name: "Terraform"
16:     runs-on: ubuntu-latest
17:     defaults:
18:       run:
19:         working-directory: "infra"
20:     steps:
21:       - name: Checkout
22:         uses: actions/checkout@v2
23:
24:       - name: Setup Terraform
25:         uses: hashicorp/setup-terraform@v1
26:         with:
27:           terraform_version: 1.0.0
28:           cli_config_credentials_token: ${{ secrets.TF_API_TOKEN }}
29:
30:       - name: Terraform Init
31:         id: init
32:         run: terraform init -backend-config=gha.hcl
33:
34:       - name: Terraform Validate
35:         id: validate
36:         run: terraform validate -no-color
37:
38:       - name: Terraform Plan
39:         id: plan
40:         run: terraform plan -no-color
41:
42:       - name: Terraform Apply
43:         run: terraform apply
```

**代码块 5-10** 使用 GitHub Actions 进行 Terraform 自动化

**L5-11：** 除了文件夹名称之外，与我们之前的 Docker 自动化工作流文件相同。因此，我们希望仅当 `infra` 文件夹（`README.md` 文件除外）中的 Terraform 代码发生更改时，才执行此工作流。

**L13-19：** 我们声明了一个名为 "Terraform" 的任务，并将工作目录设置为 `infra`。这意味着所有命令/步骤都将在存储所有 terraform 文件的 `infra` 文件夹中执行。

**L21-28：** 拉取最新代码，并在我们为任务启动的临时 Ubuntu 容器中设置 Terraform。

**L30-43：** 这是我们希望通过执行所有命令 `terraform init` 和 `terraform validate` 来自动化的常规 terraform 工作流。

### 5.4.2 Terraform 登录令牌

现在我们已经理解了代码，让我们看看如何部署这个新的工作流。为此，我们需要进行一些更改，并在 terraform 中创建一个新的工作空间。

我们需要获取在 4.4.4 节中创建的 Terraform 令牌。在大多数情况下，令牌会存储在 `~/.terraform.d/credentials.tfrc.json` 文件中。

或者，您也可以直接访问 [`https://app.terraform.io/app/settings/tokens`](https://app.terraform.io/app/settings/tokens) 创建一个新令牌。

我们需要将此 Terraform 令牌作为 GitHub 密钥存储在我们已创建的 `gha-chapter5` 仓库中，如下所示。

`TF_API_TOKEN`

![](img/524191_1_En_5_Fig29_HTML.jpg)

图 5-29 将 Terraform 令牌配置为 GitHub 密钥

### 5.4.3 创建 API 驱动的 Terraform 工作空间

接下来，我们需要创建另一个 terraform 工作空间，但这次是使用 API 驱动的工作流，如下所示。

![](img/524191_1_En_5_Fig30_HTML.jpg)

图 5-30 创建 API 驱动的 terraform 工作空间

接下来，与其他工作空间一样，我们同样需要在此处定义环境 terraform 变量，如下所示：

*   环境变量
    *   AWS Access Key ID：`AWS_ACCESS_KEY_ID`
    *   AWS Secret Access Key：`AWS_SECRET_ACCESS_KEY`
*   Terraform 变量
    *   区域：`region: us-east-2`
    *   环境：`environment: dev`

![](img/524191_1_En_5_Fig31_HTML.jpg)

图 5-31 Terraform 工作空间环境变量

就这样！我们不再需要配置 terraform 工作空间目录或 terraform 版本，因为这是一个 API 驱动的工作流！

现在，让我们使用以下命令提交代码。

```
cmd> cd chapter5/gha

cmd> git status

On branch main

Your branch is up to date with 'origin/main'.

Changes not staged for commit:

(use "git add ..." to update what will be committed)

(use "git restore ..." to discard changes in working directory)

modified:  .github/workflows/infra.yaml

cmd> git add .

cmd> git commit -m "adding infra workflow file"

cmd> git push

CLI 输出 5-11

将 terraform 自动化工作流推送到远程仓库
```

推送代码后，您不会看到任何操作正在执行，但您应该能够在 "Actions" 选项卡下看到两个工作流，如下所示。

![](img/524191_1_En_5_Fig32_HTML.jpg)

图 5-32 在 GitHub 上显示的两个 GitHub Actions 工作流

### 5.4.4 执行 API 驱动的工作流

我们现在需要在 `gha.hcl` 中提供我们创建工作空间的名称，如下所示。确保放置完整的名称，如下所示。

```
File: chapter5/gha/infra/gha.hcl

1: workspaces { name = "gha-chapter5" }

2: hostname     = "app.terraform.io"

3: organization = "practicalgitops"

代码块 5-12

配置工作空间名称
```

让我们对 `gha.hcl` 进行更改后，提交并推送代码。

```
cmd> cd chapter5/gha

cmd> git status

On branch main

Your branch is up to date with 'origin/main'.

Changes not staged for commit:

(use "git add ..." to update what will be committed)

(use "git restore ..." to discard changes in working directory)

modified:  infra/gha.hcl

cmd> git add .

cmd> git commit -m "adding workspace name"

cmd> git push

CLI 输出 5-13

推送工作空间配置文件到远程仓库以触发工作流
```

代码提交后，如果您导航到 "Actions" 选项卡，您应该能够看到我们的新工作流已启动，如下所示。

![](img/524191_1_En_5_Fig33_HTML.jpg)

图 5-33 触发的工作流操作

点击该工作流，您应该会看到所有 `terraform` 命令的执行，如下所示。

![](img/524191_1_En_5_Fig34_HTML.jpg)

图 5-34 作为 GitHub 工作流一部分执行的 Terraform 命令

如果您点击 **Terraform Apply** 阶段，您会看到 GitHub 操作执行阶段正在等待我们的输入。但是，此输入需要在 Terraform Cloud 应用程序上进行处理。

![](img/524191_1_En_5_Fig35_HTML.jpg)

图 5-35 Terraform apply 阶段审批

我们现在需要访问 `app.terraform.io` 应用程序来确认 `apply`，如下所示。

![](img/524191_1_En_5_Fig36_HTML.jpg)

图 5-36 确认使用 Github Actions 触发的 `terraform apply`

一旦确认 `apply`，您应该能够看到两端的日志流，如下所示。

![](img/524191_1_En_5_Fig37_HTML.jpg)

图 5-37 两端流式传输的 Terraform apply 日志

就这样！我们的执行完成了！

值得注意的是，在这种 API 驱动的工作流中，我们能够非常快速地开始，因为我们除了环境变量之外不需要配置工作空间。现在一切都通过 GitHub Actions 进行管理。

## 5.5 清理工作

本节清理工作应该比较简单，因为这里所有操作都是通过 Terraform Cloud 执行的。导航到需要销毁的工作空间的 **设置** ➤ **销毁与删除**，然后点击 **队列销毁计划**。它会要求你确认，如下所示。

![](img/524191_1_En_5_Fig38_HTML.jpg)

图 5-38 Terraform 云端销毁确认

对所有已创建的工作空间重复此操作。

强烈建议你访问 AWS 图形界面上的 EC2 控制台，仔细检查是否所有内容都已删除。**实例（运行中）字段应显示为 0。**

![](img/524191_1_En_5_Fig39_HTML.jpg)

图 5-39 EC2 运行状态

> **注意**
> 始终仔细检查区域；本章我们一直使用的是 `us-east-2`。

## 5.6 本章小结

在本章中，我们了解了如何将 Git 作为单一事实来源，通过代码来管理应用程序和基础设施。通过利用 Git 的各种功能，我们可以建立定义良好的流程和步骤，以自动化方式顺畅地推送代码。我们还了解了使用 Git 部署 Terraform 代码的两种方式：一种通过 VCS 驱动，另一种通过 API 驱动。只要所有的检查和测试都在开发者端完成，VCS 驱动的方式就很好，但这种情况非常罕见。因此，API 驱动的工作流有助于将检查与测试（例如 `terraform validate`、`terraform plan` 等）融入 GitHub Actions 工作流文件中，从而提供更高级别的控制能力。

现在我们已经学习了 Terraform、Terraform Cloud 和 GitHub Actions 这几个独立的组件，是时候将它们整合在一起，创建一个完整的 GitOps 流水线了，这将是下一章的内容，敬请期待！

# 6. 实践 GitOps

到目前为止，我们了解了 Terraform、Terraform Cloud 和 GitHub Actions 的协同工作。在本章中，我们将建立一个包含多个分支（staging 和 main）以及使用 GitHub 拉取请求进行同行评审的完整工作流。没有这个完整的工作流，GitOps 流程是不完整的，因为我们需要在每次提交时了解基础设施发生了哪些变更。我们需要审查每一个 PR（拉取请求），这些 PR 应清晰描述 `terraform plan` 的输出，以显示该 PR 提议了哪些变更。

我们将使用与之前相同的代码库，即在 AWS 上创建一个 EC2 实例；不过，工作流会稍作调整。我们会在工作流文件中添加一些 `if` 条件，以便更精细地控制 Terraform 命令的执行。

我们将首先将变更部署到 staging（预发布）环境中，在该环境中执行完整的端到端测试。一旦 staging 环境的变更按预期工作，我们再将变更推送到生产环境。这种两阶段的工作流增加了必要的冗余，因为基础设施的变更需要谨慎且快速地执行。

## 6.1 前提条件

本章需要前几章的前提条件；但是，如果你直接跳到这里（假设你已经具备 AWS、Terraform、Terraform Cloud 和 GitHub Actions 的实用知识），那么你需要准备好以下信息：

*   在你的路径中安装了 Git 和 Terraform
*   GitHub 账户
*   用作 Terraform Cloud 工作空间中环境变量的 AWS 凭证：
    *   `AWS_ACCESS_KEY_ID`
    *   `AWS_SECRET_ACCESS_KEY`
*   需要配置为 GitHub 机密的 Terraform Cloud 账户和 Terraform Cloud Token：
    *   `TF_API_TOKEN`

## 6.2 预发布环境工作流

### 6.2.1 高级计划

下图有助于我们理解预发布环境的工作流。

![](img/524191_1_En_6_Fig1_HTML.jpg)

图 6-1 预发布环境的高级工作流

*   开发者复刻（fork）现有仓库并创建一个新分支，我们称之为 **feature** 分支，然后在现有代码库中添加一些变更。

*   在通过在自己的机器上运行代码成功测试后，他们将变更提交到远程仓库的 **feature** 分支。

*   然后，他们创建一个新的拉取请求（PR），以允许将变更合并到预发布环境中，并指定一名审查人员。

*   当他们提出 PR 时，GitHub Actions 工作流将执行三个步骤：
    *   `terraform init -backend-config=staging.hcl`
    *   `terraform validate`
    *   `terraform plan`

*   审查人员能够查看上述命令的输出，并且审查人员主要关注的是 `terraform plan` 命令的输出，该输出将显示哪些内容正在添加/删除/更新等。

*   如果审查人员对变更加以认可，他们将批准变更，然后压缩合并（squash and merge）到 staging 分支。

*   一旦有代码推送到 staging 分支，工作流将再次执行上述三个步骤，但会额外增加一个步骤，即 `terraform apply`。

*   完成此操作后，变更将开始在 Terraform Cloud 的预发布环境中生效。

### 6.2.2 代码走查

我们将复用上一章的代码，唯一的区别在于工作流文件和 `backend.tf` 文件。

```
cmd> cd chapter6/.github/workflows

cmd> tree -a

.

├── app.yaml

├── infra-staging.yaml

└── infra-prod.yaml

0 directories, 3 files

CLI Output 6-1

工作流文件夹的目录结构
```

在本章中，我们有三个工作流文件：

*   `app.yaml` – 如前一章所述，此文件编排了应用程序 Docker 镜像创建的工作流。
*   `infra-staging.yaml` – 这是我们为 Terraform 自动化创建工作流文件的修改版本。不过，稍后我们将看到，它专门针对暂存环境进行了修改。
*   `infra-prod.yaml` – 与暂存环境相同，但为生产环境工作流配置。

我们来看一下 `infra-staging.yaml` 文件。

```
File: code\.github\workflows\infra-staging.yaml

01: name: practicalgitops.staging.infra

02:

03: on:

04:   push:

05:      branches:

06:          - staging

07:      paths:

08:        - "infra/**"

09:        - "!**/README.md"

10:   pull_request:

11:      branches:

12:          - staging

13:      paths:

14:        - "infra/**"

15:        - "!**/README.md"

16:

17: jobs:

18:   terraform:

19:      name: "Terraform"
```

20:      runs-on: ubuntu-latest

21:      defaults:

22:        run:

23:          working-directory: "infra"

24:      steps:

25:        - name: Checkout

26:          uses: `actions/checkout@v2`

27:

28:        - name: Uncomment Terraform Cloud Backend Configuration file

29:          id: uncomment

30:          run: `sed -i 's/^#*//' backend.tf`

Code Block 6-2

`infra-staging.yaml` 的 L03–27 行解释

**L3–15:** 这里的条件用于探查 `infra` 目录中的变更（`README.md` 文件除外）。此文件将仅在 `staging` 分支上进行推送或拉取操作时被触发。

**L28–30:** 用于指示 Terraform 在哪里查找 Terraform 状态文件的 `backend.tf` 文件，在源代码中是被注释掉的，如下所示。

```
cmd> cat chapter6/infra/backend.tf

//Donot uncomment this file. This file will be uncommented only in Github Actions

#terraform {
```