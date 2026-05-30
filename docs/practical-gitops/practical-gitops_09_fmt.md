# 在此输入正确的 URL，如果未配置 SSH，请输入 HTTPS URL

```
cmd> git remote add origin 
cmd> git push -u origin main
```

**CLI 输出 5-1** 将代码添加到 GitHub 仓库

访问 GitHub 仓库 URL，确认所有文件是否已成功上传。

### 5.2.2 将 GitHub 与 Terraform Cloud 连接

访问 Terraform Cloud 应用程序，并点击如下所示创建新工作区。

![](img/524191_1_En_5_Fig4_HTML.jpg)

**图 5-4** 创建新的 Terraform Cloud 工作区

在新的工作区创建页面，选择如下所示的**版本控制工作流**。

![](img/524191_1_En_5_Fig5_HTML.jpg)

**图 5-5** 选择版本控制工作流

在**连接到 VCS**部分，选择**GitHub**，如图所示。

![](img/524191_1_En_5_Fig6_HTML.jpg)

**图 5-6** 将 Terraform Cloud 连接到 GitHub.com

选择 GitHub 后，系统会提示你授权 Terraform Cloud 访问你的 GitHub 账户，如下所示。点击**授权 Terraform Cloud**。

![](img/524191_1_En_5_Fig7_HTML.jpg)

**图 5-7** 授权 Terraform Cloud

> **注意：** 如果你安装了弹出窗口拦截器，上一步将会失败。请允许此特定网站的弹出窗口。

接下来，会出现另一个弹出窗口，要求你允许将 Terraform Cloud 安装到你的 GitHub 仓库中，如下所示。

> **注意：** 请勿在此点击“安装”，因为这将授予过多权限，Terraform Cloud 将对你所有的仓库拥有读取权限。请查看后续步骤。

![](img/524191_1_En_5_Fig8_HTML.jpg)

**图 5-8** 将 Terraform Cloud 安装到 GitHub 仓库

由于我们不想为所有仓库提供访问权限，因此我们将执行以下步骤：

1.  选择单选按钮**仅选择仓库**。
2.  在下拉框中选择我们刚刚创建的仓库。
3.  点击“安装”。

![](img/524191_1_En_5_Fig9_HTML.jpg)

**图 5-9** 仅选择特定的 GitHub 仓库

### 5.2.3 创建 VCS 驱动的工作区

授权完成后，你将被重定向回 Terraform Cloud，并且我们之前选择的仓库将如下所示显示。让我们点击它以继续下一步。

![](img/524191_1_En_5_Fig10_HTML.jpg)

**图 5-10** 选择已连接的 GitHub 仓库

最后，我们将进入**配置设置**标签页，此处我们需要添加一些额外的配置。点击如下所示的**高级选项**。

![](img/524191_1_En_5_Fig11_HTML.jpg)

**图 5-11** 配置高级设置

有一个非常重要的配置需要添加，即工作目录，如下所示。

1.  将**Terraform 工作目录**的名称输入为`infra`。
2.  点击**创建工作区**。

![](img/524191_1_En_5_Fig12_HTML.jpg)

**图 5-12** 配置 Terraform 工作目录

这是一个非常重要的配置，因为 Terraform 会将整个 GitHub 仓库下载到其自己的服务器上。默认情况下，它会在根文件夹中运行 Terraform 命令，但由于根目录下没有`.tf`文件，因此会失败。所以，我们需要告知 Terraform Cloud，我们所有的`.tf`文件实际上都在`infra`文件夹中。

### 5.2.4 配置环境变量

接下来，我们需要像前一章那样配置变量部分。需要添加的变量如下所示：

- 环境变量
    - AWS 访问密钥 ID：`AWS_ACCESS_KEY_ID`
    - AWS 秘密访问密钥：`AWS_SECRET_ACCESS_KEY`
- Terraform 变量
    - 区域：`region: us-east-2`
    - 环境：`environment: dev`

![](img/524191_1_En_5_Fig13_HTML.jpg)

**图 5-13** 配置 Terraform 和环境变量

> **注意：** Terraform Cloud 的用户界面在不断变化。你看到的屏幕截图是截至 2021 年 11 月 29 日的版本。

### 5.2.5 在云端执行计划

现在所有配置都已就绪，让我们访问工作区并开始构建。首次在 Terraform Cloud 中配置 VCS 时，我们需要使用 **开始新计划** 按钮手动触发构建，如下所示。

![](img/524191_1_En_5_Fig14_HTML.jpg)

**图 5-14** 手动触发 Terraform VCS 工作流

点击 **开始新计划** 后，系统将运行 `terraform plan` 并显示将要创建的资源，如下所示。

![](img/524191_1_En_5_Fig15_HTML.jpg)

**图 5-15** Terraform Cloud 中的 Terraform 计划输出

向下滚动一点，你会看到计划正在等待确认和批准，就像在 CLI 运行时一样。让我们点击 **确认并应用**。

![](img/524191_1_En_5_Fig16_HTML.jpg)

**图 5-16** 确认并应用 Terraform 计划

点击 **确认并应用** 后，系统会要求输入注释。稍后，它会显示计划正在执行，并最终完成所有资源 ID 和我们的公网 IP 地址，如下所示。

![](img/524191_1_En_5_Fig17_HTML.jpg)

**图 5-17** Terraform 应用完成

通过公网 IP 访问会显示默认的 Apache2 页面，如下所示。

![](img/524191_1_En_5_Fig18_HTML.jpg)

**图 5-18** 访问公网 IP

### 5.2.6 触发 VCS

我们刚才看到的是从 Terraform Cloud 控制台执行的手动触发。现在让我们看看如何通过 VCS 或 GitHub 触发它。

假设你的一位有权访问此仓库的同事想要添加另一台 EC2 服务器，并希望获取该服务器的公网 IP 地址。以下是他们对现有代码库所做的添加。

> **注意**
> 访问 `vcs/infra` 文件夹下的代码时，你会发现这些行已被注释以便使用。因此，你只需取消注释并将更改推送到仓库。取消注释后的代码应如下所示。

**添加一个名为 `apache2_server_1` 的新 EC2**

```
File: chapter5/vcs/infra/main.tf

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

79: }
80:
81: // 取消注释以用于第 5.3.4 节 - 触发 VCS
82: resource "aws_instance" "apache2_server_1" {
83:   ami           = data.aws_ami.ubuntu.id
84:   instance_type = var.instance_type
85:   vpc_security_group_ids = [module.http_sg_ingress.sg_id,
86:     module.generic_sg_egress.sg_id,
87:   module.ssh_sg_ingress.sg_id]
88:   key_name  = var.ssh_key_name
89:   user_data = file("./scripts/user_data.sh")
90:   tags = {
91:     env  = var.environment
92:     Name = "ec2-${local.name-suffix}"
93:   }
94:
95:   depends_on = [
96:     module.generic_sg_egress
97:   ]
98: }

代码块 5-2 添加新的 EC2
```

**添加一个名为 `ip_address_1` 的新输出块**

```
File: chapter5/vcs/infra/output.tf

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

6: // 取消注释以用于第 5.3.4 节 - 触发 VCS
7: output "ip_address_1" {
8:   value = aws_instance.apache2_server_1.public_ip
9: }

代码块 5-3 为新的 EC2 添加输出块
```

现在我们将这些新更改推送到我们的 GitHub 仓库。


cmd> git status

位于分支 main

您的分支与 'origin/main' 一致。

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

修改： infra/main.tf

修改： infra/output.tf

未添加任何更改到提交（使用 "git add" 和/或 "git commit -a"）

cmd> git add .

cmd> git commit -m "添加一个新的 ec2"

[main c3f37a2] 添加一个新的 ec2

已更改 2 个文件，新增 22 行插入

cmd> git push

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

remote: 解析增量：100% (3/3)，完成，包含 3 个本地对象。

前往 gitops:practical-gitops/vcs-chapter5.git

3483cdf..c3f37a2  main -> main

CLI 输出 5-4

将新的 EC2 更改推送到 GitHub

```
cmd> git status

位于分支 main

您的分支与 'origin/main' 一致。

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

修改： infra/main.tf

修改： infra/output.tf

未添加任何更改到提交（使用 "git add" 和/或 "git commit -a"）

cmd> git add .

cmd> git commit -m "添加一个新的 ec2"

[main c3f37a2] 添加一个新的 ec2

已更改 2 个文件，新增 22 行插入

cmd> git push

XXXXXXXXXXXXXXX------剪裁-------XXXXXXXXXXXXXXXXXXXXX

remote: 解析增量：100% (3/3)，完成，包含 3 个本地对象。

前往 gitops:practical-gitops/vcs-chapter5.git

3483cdf..c3f37a2  main -> main
```

当同事将更改推送到 GitHub 仓库时，我们可以看到 `terraform plan` 由于 GitHub 推送触发器而自动执行。

触发器的名称与我们设置的提交消息相同。我们还可以看到新服务器的名称以及我们声明的输出。

![](img/524191_1_En_5_Fig19_HTML.jpg)

图 5-19

新的 EC2 Terraform 计划

让我们确认并应用该计划，现在我们已在云端设置了 Terraform，状态远程存储，并且充分利用了 GitHub 的完整协作功能。以下截图显示同事创建的新服务器已启动并运行！

![](img/524191_1_En_5_Fig20_HTML.jpg)

图 5-20

新的 EC2 Terraform 应用完成

新服务器与旧服务器一样可访问！

![](img/524191_1_En_5_Fig21_HTML.jpg)

图 5-21

新的 EC2 可公开访问

我们可以通过配置分支名称来进一步优化协作，确保 Terraform Cloud 仅从特定分支触发部署，如下所示。

1.  转到 **设置**。
2.  点击 **版本控制**。
3.  在 **VCS 分支** 字段中输入分支名称。

![](img/524191_1_En_5_Fig22_HTML.jpg)

图 5-22

优化分支设置

### 5.2.7 在 Terraform Cloud 中销毁

在 Terraform Cloud 中销毁计划的步骤已在上一章讨论过。但此处简要重复如下：

1.  点击 **设置**。
2.  点击 **销毁与删除**。
3.  点击 **排队销毁计划**。

![](img/524191_1_En_5_Fig23_HTML.jpg)

图 5-23

从 Terraform Cloud 执行 Terraform 销毁

系统会要求确认；请通过提供工作区名称进行确认，然后销毁计划将被执行。

### 5.2.8 使用 VCS 的 Terraform Cloud 的缺点

我们现在已将 Terraform 状态远程存储，并且可以使用 Terraform Cloud VCS 与 GitHub 来利用不同团队成员的协作。然而，这种方法的主要缺点是我们不再能完全控制 `init`、`plan`、`apply` 和 `destroy` 的整个 Terraform 工作流。当 GitHub 中有更改时，它将触发 Terraform 工作流。

由于此主要限制：

-   我们无法在部署前对 Terraform 代码执行任何 lint/测试。我们可能需要创建一个单独的分支，团队成员必须在该分支上本地测试，但这在某种程度上违背了初衷。
-   我们无法添加额外的工作流，例如添加安全护栏以检查提交中是否泄露了敏感信息或引入了安全漏洞。

因此，为了克服这些缺陷，我们将研究 GitHub Actions，在其中我们可以完全控制整个 Terraform 工作流过程。

## 5.3 GitHub Actions 简介

### 5.3.1 CI/CD 通用工作流

CI/CD 操作的核心在于用工作流来自动化执行特定的操作集合。诸如 `Jenkins` 之类的工具可以帮助我们创建工作流，以自动化的方式构建、测试和部署软件制品。一个通用的 CI/CD 工作流主要包括以下几个步骤：

1.  在触发事件（如 `git commit` 或 `git push`）时拉取最新代码。
2.  使用应用程序所使用的构建软件来构建应用或 Docker 镜像。
3.  将构建后的代码推送至制品仓库，或将 Docker 镜像推送至 Docker 仓库。
4.  从对应的仓库拉取制品或 Docker 镜像，并部署到预发布/生产环境。
5.  在已部署的环境上运行单元测试和安全测试用例。

根据组织需求及其希望自动化的流程，可能还会包含其他步骤。

要在 `Jenkins` 这样的 CI/CD 服务器上执行这些操作，我们需要安装 `Jenkins`，并在源代码中部署一个 `Jenkinsfile`。当触发事件（如 `git commit/push`）发生时，`Jenkins` 会读取这个 `Jenkinsfile`，然后启动整个工作流，如下图所示。

![](img/524191_1_En_5_Fig24_HTML.jpg)

图 5-24

Jenkins 阶段。参考来源：[*www.rohitsalecha.com/project/practical_devops/img/24.png*](http://www.rohitsalecha.com/project/practical_devops/img/24.png)

### 5.3.2 GitHub Actions 简介

`GitHub Actions` 是 `GitHub.com` 提供的一项服务，旨在帮助我们实现与前述 `Jenkins` 所创建的工作流类似的效果，而无需安装任何软件或工具。我们只需编写一个 YAML 文件，并将其存放在名为 `.github/workflows` 的文件夹中。当代码提交、推送、拉取请求等事件被触发时，GitHub 会读取包含所有工作流指令的 YAML 文件，并开始执行这些操作，这一切都无需操心安装和维护一整套 CI/CD 服务器的麻烦。

与 `Jenkins` 中的阶段和步骤类似，`GitHub Actions` 使用作业和步骤来分解整个流程。每个操作文件必须至少包含一个作业，每个作业必须至少包含一个步骤。

提示

`.github/workflows` 下的文件具备执行脚本的能力，甚至可以读取 `GITHUB_TOKEN` 等敏感信息。因此，建议添加一个名为 `CODEOWNERS` 的文件，在其中指定只有特定人员才能编辑 `.github/workflows` 目录下的文件 ([`https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners`](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners))。

### 5.3.3 示例 GitHub Actions YAML 文件

让我们看一个 GitHub 工作流 YAML 文件的示例。

```
File: chapter5/sample_gha.yaml

01: name: "Sample GHA Workflow"
02: env:
03:   GLOBAL_VARIABLE: "Can be accessed by all jobs"
04:   API_TOKEN: ${{ secrets.API_TOKEN }}
05:
06: on:
07:   push:
08:     branches:
09:         - main
10:     paths:
11:       - "infra/**"
12:   pull_request:
13:     branches:
14:         - main
15:
16: jobs:
17:   job1:
18:     runs-on: ubuntu-latest
19:     env:
20:       LOCAL_VARIABLE: "This is a Job1 Variable"
21:     defaults:
22:       run:
23:         working-directory: "job1"
24:     steps:
25:       - name: Checkout
26:         uses: actions/checkout@v2
27:
```


28:       - name: job1_global_variable

29:         run: echo "job1 with $GLOBAL_VARIABLE $API_TOKEN"

30:

31:       - name: job1_local_variable

32:         run: echo "job1 with $LOCAL_VARIABLE"

代码 5-5

示例 GitHub Actions 工作流文件

```
上述示例的 `GitHub Actions` 工作流文件可以分为三个主要部分。

**L1–L4：** 声明工作流文件的名称以及环境变量、秘密变量，这些变量可以在 YAML 文档的任何位置引用。

**L6–L14：** 这是执行此工作流的条件或触发器。当向 main `分支`推送 `并且` `infra` `文件夹`中的任何文件发生变更 `或` 当在 main 分支上触发拉取请求时（来自任何分支），此工作流将被执行。

**L16–L32：** 我们在此声明需要执行的作业。此处，我们声明了一个名为 `job1` 的作业，并为它请求启动一个临时的 Ubuntu（最新版）环境。我们还声明了一个环境变量（`LOCAL_VARIABLE`），该变量仅对该特定作业可用。同时，我们声明了一个工作目录 `job1`，它将成为执行任何脚本的默认入口点。

每个作业可以包含一个或多个步骤，我们在步骤中指定要执行的命令。**L25** 上的第一步是代码检出步骤，我们从仓库中拉取最新提交的代码。这些代码将临时存储在已定义的工作目录中。之后，我们可以在后续的步骤中指定希望针对最新版本代码执行的任何命令。所有步骤默认按顺序执行。

步骤声明可以包含 `run` 命令或 `uses` 属性。

**L25** 上的检出步骤使用了 `uses` 属性，它引用了一个`操作`，这是一种预定义的可复用操作模板，类似于 Terraform 中的模块。

`GitHub Actions` 有许多此类预定义的操作，可以在 `GitHub Actions Marketplace` 中找到 ([`https://github.com/marketplace?type=actions`](https://github.com/marketplace%253Ftype%253Dactions))。
```

### 5.3.4 使用 GitHub Actions 实现 Docker 构建自动化

让我们通过一个实际示例来更好地理解 GitHub Actions，该示例将构建 Docker 镜像并将其推送到 DockerHub 公共仓库。

在开始理解代码之前，我们需要准备以下内容：

- 一个名为 `gha-chapter5` 的新仓库（或您喜欢的任意名称）。
- DockerHub 访问令牌，登录 DockerHub 账户后，可通过链接 [`https://hub.docker.com/settings/security`](https://hub.docker.com/settings/security) 生成。请生成该令牌，并将其作为密钥存储在新的 GitHub 仓库中，操作如下所示。
- 在 GitHub 中存储密钥：
  1.  进入仓库的“设置”。
  2.  点击“密钥”。
  3.  点击“新建仓库密钥”。

  需要存储两个密钥：
  - `DOCKERHUB_USERNAME`
  - `DOCKERHUB_TOKEN`

![](img/524191_1_En_5_Fig25_HTML.jpg)

**图 5-25** 配置 GitHub 密钥

现在，让我们看看我们的 GitHub Actions 工作流文件，它将构建 Docker 镜像并推送到 DockerHub。

```
File: chapter5/gha/.github/workflows/app.yaml

01: # GitHub Actions 工作流文件，用于构建并推送 Docker 镜像

02: name: practicalgitops.app

03: env:

04:   DOCKERHUB_TAG: "${{ secrets.DOCKERHUB_USERNAME }}/practicalgitops"

05:   DOCKERFILE_PATH: app

06:

07: on:

08:   push:

09:     branches:

10:       - main

11:     paths:

12:       - "app/**"

13:       - "!**/README.md"

14:

15: # 任务声明开始。

16: jobs:

17:   docker:

18:     runs-on: ubuntu-latest

19:     steps:

20:       - name: 检出代码

21:         uses: actions/checkout@v2

22:

23:       - name: 设置 QEMU

24:         uses: docker/setup-qemu-action@v1

25:

26:       - name: 设置 Docker Buildx

27:         uses: docker/setup-buildx-action@v1

28:

29:       - name: 登录 DockerHub

30:         uses: docker/login-action@v1

31:         with:

32:           username: ${{ secrets.DOCKERHUB_USERNAME }}

33:           password: ${{ secrets.DOCKERHUB_TOKEN }}

34:

35:       - name: 构建并推送

36:         id: docker_build

37:         uses: docker/build-push-action@v2

38:         with:

39:           context: "${{ env.DOCKERFILE_PATH }}"

40:           push: true

41:           tags: "${{ env.DOCKERHUB_TAG }}:latest"
```

**代码块 5-6** Docker 镜像部署的工作流文件

**L1–5：** 声明工作流名称及全局所需的环境变量。

**L7–16：** 当有推送到 main 分支，`并且` `app` 文件夹（包含源代码的文件夹）内有任何变更时，触发此工作流。同时忽略任何文件夹中对 `README.md` 的更改。

**L20–27：** 检出最新代码并设置完整的 Docker 构建环境。

**L29–33：** 向 DockerHub 进行身份验证，以便在下一步中推送最新镜像。

**L35–41：** 构建并推送 Docker 镜像。在此，我们提供了上下文，即 Dockerfile 所在的文件夹。

### 5.3.5 触发 GitHub Actions

让我们开始行动，首先将我们的全部代码推送到新仓库，然后触发工作流。

```
cmd> cd chapter5/gha

cmd> git init

cmd> git add .

cmd> git commit -m "first commit"

cmd> git branch -m main
```