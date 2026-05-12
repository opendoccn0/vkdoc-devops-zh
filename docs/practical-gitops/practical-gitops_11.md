#   backend "remote" {}
#}
CLI Output 6-3
被注释的 backend.tf 内容
```

为什么我要注释掉这个文件？

这需要被注释掉，因为根据我们之前讨论的高层计划，开发人员也需要在他们的系统上运行 Terraform。如果我们保持 `backend.tf` 的配置，那么开发人员将需要在 Terraform Cloud 中配置自己的工作区并维护访问权限，这会给开发人员增加额外的责任。

因此，最好为开发人员提供一个独立的环境，他们可以在该环境中测试 Terraform 代码，而不受 Terraform Cloud 的影响。

下图描述了这一场景。

![](img/524191_1_En_6_Fig2_HTML.jpg)

图 6-2  
开发人员的暂存、生产与开发环境

在这种场景下，我们将始终保持暂存和生产环境处于运行状态，并且更新会在这两个环境之间持续推送。开发人员的开发环境将根据需要进行创建和销毁。

`staging` 环境和 `prod` 环境之间存在一定程度的协同，差异之处在于 EC2 配置（出于价格敏感性考虑）和密钥（我们将在另一章中更详细地学习）。

正如前面第 3.7 节所示，如果我们希望在暂存和生产环境中销毁资源，我们无需运行 `terraform destroy`；我们可以简单地注释掉代码，然后运行 `terraform apply`。

因此，有必要让 `backend.tf` 文件保持被注释的状态，并且仅在**L28–30**行我们取消该文件注释的工作流中使用。

```
File: chapter6\.github\workflows\infra-staging.yaml
38:        - name: Terraform Init
39:          id: init
40:          run: terraform init -backend-config=staging.hcl
41:
42:        - name: Terraform Validate
43:          id: validate
44:          run: terraform validate -no-color
45:
46:        - name: Terraform Plan
47:          id: plan
48:          if: github.event_name == 'pull_request'
49:          run: terraform plan -no-color
50:          continue-on-error: true
Code Block 6-4
infra-staging.yaml 的 L29–47 行解释
```

**L46–50:** 我们之前看到了 `terraform plan` 是如何执行的。然而，在这种场景下，我们希望在有 PR 提交合并代码时运行 `terraform plan`。这是因为审核人员需要查看将要执行的内容。整个输出可供审核人员了解此 PR 中提议的变更内容。

```
File: chapter6\.github\workflows\infra-staging.yaml
52:        - name: Terraform Plan Output
53:          uses: actions/github-script@v6
54:          if: github.event_name == 'pull_request'
55:          env:
56:            PLAN: "terraform\n${{ steps.plan.outputs.stdout }}"
57:          with:
58:            github-token: ${{ secrets.GITHUB_TOKEN }}
59:            script: |
60:              const output = `## Terraform Staging Infra Plan
61:
62:              #### Terraform Initialization \`${{ steps.init.outcome }}\`
63:              #### Terraform Validation \`${{ steps.validate.outcome }}\`
64:              #### Terraform Plan \`${{ steps.plan.outcome }}\`
65:
66:              Show Plan
67:              ${process.env.PLAN}
68:              
69:
70:              *Pusher: @${{ github.actor }}, Action: \`${{ github.event_name }}\`*`;
71:
72:              github.rest.issues.createComment ({
73:                issue_number: context.issue.number,
74:                owner: context.repo.owner,
75:                repo: context.repo.repo,
76:                body: output
77:              })
78:
79:        - name: Terraform Plan Status
80:          if: steps.plan.outcome == 'failure'
81:          run: exit 1
82:
83:        - name: Terraform Apply
84:          if: github.ref == 'refs/heads/staging' && github.event_name == 'push'
85:          run: terraform apply
86:
Code Block 6-5
infra-staging.yaml 的 L49–79 行解释
```

**L52–77:** 这是一个我们正在运行的 GitHub 脚本，用于捕获 `Terraform Init`、`Terraform Validate` 和 `Terraform Plan` 的输出。如果你还记得，根据我们的审核流程，审核人员需要能够看到 Terraform 计划输出，以便了解 PR 中发生了哪些变更。这个脚本有助于以适当的格式输出这些信息，我们稍后会看到这一点。如果你仍然不明白发生了什么，请先耐心等待，直到我们实际看到它的运行效果。

**L79–81:** 由于在**L50**行我们指示工作流即使 Terraform Plan 失败也继续执行，我们需要在某处进行检查。

**L83:** 在这里，我们仅在向 `staging` 分支推送时执行 `terraform apply`。这种 git 推送可能通过 PR 进行，也可能直接推送到仓库。此时我们需要对分支/仓库设置访问限制，以便只有经过批准的 Pull Request 才能合并到 `staging` 分支。每当一个批准的 Pull Request 被合并时，就会有一个推送到 `staging` 分支的动作，因此我们的 `terraform apply` 将会被执行。

`Infra-prod.yaml` 文件是前述文件的精确副本，唯一的区别是所有操作都配置为在 `main` 分支上工作，而不是 `staging` 分支。



### 6.2.3 设置 Terraform 预发布工作区

尽管我们之前已经多次设置过 Terraform 工作区，你应该已经相当熟悉了，但我们还是会最后一次重复这些步骤。

访问 Terraform Cloud 应用程序，点击新建工作区。然后选择 API 驱动的工作区，如下所示。

![](img/524191_1_En_6_Fig3_HTML.jpg)

图 6-3

创建 API 驱动的工作区

将名称配置为`staging`。工作区创建完成后，访问变量选项卡并配置以下变量：

*   环境变量
    *   AWS 访问密钥 ID: `AWS_ACCESS_KEY_ID`
    *   AWS 秘密访问密钥: `AWS_SECRET_ACCESS_KEY`
*   Terraform 变量
    *   区域: `region: us-east-2`
    *   环境: `environment: staging`

![](img/524191_1_En_6_Fig4_HTML.jpg)

图 6-4

配置工作区变量

注意

如果遇到 Terraform 版本相关的错误，可以进入设置 ➤ 常规修改版本，并选择适当的 Terraform 版本，最好选择`1.0.0`，因为在撰写本书时，代码与此版本兼容。

### 6.2.4 设置 GitHub 仓库

既然 Terraform 工作区已经配置完成，我们来新建一个 GitHub 仓库，所有的 GitHub Actions 都将在此仓库中执行。

创建一个名称合适的 GitHub 仓库，并配置以下机密信息：

*   `TF_API_TOKEN`（必填）
*   `DOCKERHUB_TOKEN`（可选）
*   `DOCKERHUB_USERNAME`（可选）

![](img/524191_1_En_6_Fig5_HTML.jpg)

图 6-5

GitHub 机密信息配置

注意

我们目前不需要 DockerHub 凭据，因为之后不会再修改 Docker 镜像。因此，我在本书中将其设置为可选项。

现在，使用以下命令将我们的代码上传到仓库的`main`分支。

请确保你拥有正确的 GitHub 仓库 URL。

```
cmd> git init
cmd> git add .
cmd> git commit -m "first commit"
cmd> git branch -M main
cmd> git remote add origin 
cmd> git push -u origin main
```

CLI 输出 6-6

将第 6 章的代码上传到 GitHub

你应该能在仓库中看到已配置的三个 Actions，如下所示。

![](img/524191_1_En_6_Fig6_HTML.jpg)

图 6-6

与仓库相关的所有 Actions

### 6.2.5 执行预发布工作流

如下所示，在`staging.hcl`文件中配置 Terraform Cloud 工作区的名称。

```
文件: chapter6\infra\staging.hcl
1: workspaces { name = "staging" }
2: hostname     = "app.terraform.io"
3: organization = "practicalgitops"
```

代码块 6-7

工作区名称配置

现在，为了执行我们的工作流，我们需要创建一个`staging`分支并将更改推送到该分支。执行以下命令，这将完成整个流程。

```
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
(use "git add ..." to update what will be committed)
(use "git restore ..." to discard changes in working directory)
modified:   infra/staging.hcl
no changes added to commit (use "git add" and/or "git commit -a")
cmd> git checkout -b staging
Switched to a new branch 'staging'
cmd(staging)> git add .
cmd(staging)> git commit -m "executing workflow"
[staging 0eec509] executing workflow
1 file changed, 1 insertion(+), 1 deletion(-)
cmd(staging)> git push origin staging
Enumerating objects: 7, done.
XXXXXXXXXXXXXXX------已省略-------XXXXXXXXXXXXXXXXXXXXX
To github.com:practical-gitops/chapter6.git
* [new branch]      staging -> staging
```

CLI 输出 6-8

将代码推送到 staging 分支

当我们把更改推送到 Git 仓库后，会立即创建一个名为`staging`的新分支，并且`practicalgitops.staging.infra`工作流会开始执行，如下所示。

![](img/524191_1_En_6_Fig7_HTML.jpg)

图 6-7

预发布分支工作流正在执行

工作流会执行除`terraform plan`之外的所有阶段，因为我们将其配置为仅在拉取请求期间运行，如下所示。

![](img/524191_1_En_6_Fig8_HTML.jpg)

图 6-8

预发布分支工作流的 Terraform 应用

从前面的截图可以看出，工作流已暂停执行，正在等待我们在 Terraform Cloud 上的审批，如下所示。

![](img/524191_1_En_6_Fig9_HTML.jpg)

图 6-9

预发布分支工作流在 Terraform Cloud 上等待审批

让我们继续并批准该计划，以便我们的`staging`环境能够启动并运行。

![](img/524191_1_En_6_Fig10_HTML.jpg)

图 6-10

Terraform 应用后的预发布分支工作流

如果你想在 Terraform Cloud 中禁用手动审批流程，并允许计划在 GitHub 中审批后自动执行，则可以访问设置 ➤ 常规，向下滚动到**应用方法**部分，如下所示，在其中选中**自动应用**复选框并保存。默认情况下，配置的是**手动应用**设置。

![](img/524191_1_En_6_Fig11_HTML.jpg)

图 6-11

在 Terraform 工作区配置中禁用手动应用

## 6.3 生产环境工作流

现在，预发布环境已启动并运行，一切看起来正常，让我们继续设置生产环境。

我们需要一个单独的生产 Terraform 工作区，可以按照上一节讨论的相同说明进行设置。唯一需要的区别是，我们需要一套单独的密钥和一个单独的区域进行部署。

因此，我创建了一个名为`prod`的新 Terraform 工作区，并配置了必要的环境变量，如下所示。我的生产环境将在`us-east-1`区域运行。

![](img/524191_1_En_6_Fig12_HTML.jpg)

图 6-12

生产环境工作区配置



### 6.3.1 SSH 密钥对生成

在我们继续执行生产工作流之前，还需要在 AWS 控制台上完成一个小步骤。如 2.3.7 节所述，我们为 EC2 实例配置了一个名为 `gitops` 的密钥对。但是，该密钥对是在 `us-east-2` 区域创建的，而我们正在 `us-east-1` 区域启动服务器，该区域中并没有这个密钥对。

因此，我们需要按照以下步骤手动创建此密钥对。

**注意**
今后，我们可能不需要 SSH 密钥，因为我们将启动 EKS 集群，而非任何 EC2 机器。

执行以下命令，这些命令将生成新的 AWS 密钥对并将其保存到磁盘。

```
cmd> export AWS_PROFILE=gitops
cmd> aws --region us-east-1 ec2 create-key-pair \
--key-name "gitops" \
--query 'KeyMaterial' > gitops.pem
cmd> ls -al gitops.pem
-rw-r--r-- 1 ubuntu ubuntu 1707 Dec  2 17:55 gitops.pem
CLI 输出 6-9
AWS SSH 密钥对生成
```

现在让我们继续执行生产工作流，为此我们需要首先编辑 `prod.hcl` 文件，如下所示，填入为生产环境创建工作区的名称。

```
cmd(staging)> git checkout main
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
(use "git add <文件>..." to update what will be committed)
(use "git restore <文件>..." to discard changes in working directory)
modified:   infra/prod.hcl
no changes added to commit (use "git add" and/or "git commit -a")
cmd> git add .
cmd> git commit -m "executing prod workflow"
cmd> git push origin main
CLI 输出 6-11
为触发生产工作流签入 prod.hcl 文件
```

```
File: chapter6\infra\prod.hcl
1: workspaces { name = "prod" }
2: hostname     = "app.terraform.io"
3: organization = "practicalgitops"
代码块 6-10
生产环境后端配置
```

一旦代码被签入，我们的生产工作流将被启动，如下所示。

![](img/524191_1_En_6_Fig13_HTML.jpg)

图 6-13
生产工作流被触发

与预发布工作流一样，此处流程也在等待我们在 Terraform Cloud 上的审批。让我们在 Terraform Cloud 上确认执行，并允许 `terraform apply` 构建生产环境。

现在，我们的预发布和生产环境都已启动并运行，两个服务器位于两个不同的区域（和/或两个不同的 AWS 账户）。

![](img/524191_1_En_6_Fig14_HTML.jpg)

图 6-14
生产工作区 apply 完成

## 6.4 完整工作流

既然我们已经在互联网上有了一个运行的服务器，我们的一位同事希望再添加一个。他们需要遵循以下流程：

*   克隆仓库并切换到 `staging` 分支。
*   进行他们的更改。
*   通过在本地机器上，在与 `staging` 和 `prod` 环境完全隔离的 `dev` 环境中运行 terraform 来测试更改。
*   创建另一个分支；我们称之为 `feature1` 分支。
*   将所有更改提交到 `feature1` 分支。
*   将更改推送到远程仓库的 `feature1` 分支。
*   从 `feature1` 分支创建一个指向 `staging` 分支的拉取请求。
*   指定一个审查者并等待批准。
*   一旦更改被审查并批准，审查者应将更改合并并压缩到 `staging` 分支中。
*   我们的 `staging` 分支工作流将执行，并将新的服务器部署到 `staging` 环境中。
*   一旦 `staging` 环境中的一切正常，我们将创建另一个从 `staging` 到 `main` 的 PR。
*   再次，将有一个 PR 审查流程。
*   审查批准后，更改将被合并到 `main` 分支，我们的生产执行流程将被触发。

下图是对前面描述的整个流程的说明。

![](img/524191_1_En_6_Fig15_HTML.jpg)

图 6-15
完整工作流图

### 6.4.1 新功能请求

让我们实际体验一下前面描述的工作流。假设我们的一位同事希望设置另一台服务器。他们首先需要在 `main.tf` 文件和 `output.tf` 文件中添加如下所示的代码。

**注意**
为简单起见，我已经以注释格式在两个文件中添加了这些代码。您只需取消注释即可。标准操作 :-)。

```
File: chapter6\infra\output.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
6: # 取消注释以用于 6.4.1 节 - 新功能请求
7: output "ip_address_1" {
8:   value = aws_instance.apache2_server_1.public_ip
9: }
代码块 6-13
在 output.tf 中添加输出配置
```

```
File: chapter6\infra\main.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
81: # 取消注释以用于 6.4.1 节 - 新功能请求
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
代码块 6-12
在 main.tf 中添加 EC2 实例
```

### 6.4.2 开发者测试

现在，在签入代码之前，让我们先在本地系统上运行它，确保我们即将推送的代码能正确运行。

运行 terraform 命令时，你会注意到一个小变化：这次 terraform 会询问区域和环境，因为这两个变量在我们的 terraform 工作区中是硬编码的，而我们尚未在代码库中的任何地方指定这些变量的值。因此，有两种方法可以提供此信息：

1.  当我们执行 `terraform apply` 时，它会以交互方式要求提供此信息。
2.  我们可以将其指定为 `terraform apply` 的 CLI 参数。

我不喜欢交互式界面；因此，我将采用选项 2，即将其指定为 CLI 参数。

**注意**
确保你指定的值不同于预发布或生产环境的值，否则会产生冲突。在实践中，应该为测试目的创建一个新的 AWS 组织，以确保适当的隔离。

以下命令将在 `us-west-1` 区域设置一个 `dev` 环境。由于该区域没有 SSH 密钥，我们首先需要创建一个。强烈建议每个区域/账户使用单独的密钥。

```
cmd> export AWS_PROFILE=gitops
cmd> aws --region us-west-1 ec2 create-key-pair \
--key-name "gitops" \
--query 'KeyMaterial' > gitops_dev.pem
cmd> terraform init
cmd> terraform plan -var="environment=dev" -var="region=us-west-1"
cmd> terraform apply --auto-approve \
-var="environment=dev" -var="region=us-west-1"
aws_instance.apache2_server: Creating...
aws_instance.apache2_server_1: Creating...
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
Outputs:
ip_address = "13.57.212.113"
ip_address_1 = "54.183.78.83"
cmd> terraform destroy --auto-approve \
-var="environment=dev" -var="region=us-west-1"
CLI 输出 6-14
为本地 terraform 执行设置测试环境
```

**注意**
在继续之前，请确保执行 destroy 命令，因为你将因这两个 EC2 实例被计费。



### 6.4.3 创建拉取请求 – 开发环境

现在我们的代码运行正常，并且按预期创建了两个服务器，我们继续创建另一个分支 `feature1`，并将这些更改提交到该分支。然后使用以下命令将更改推送到远程仓库。

```
cmd> git status
位于分支 main
您的分支与 'origin/main' 一致。
未暂存以备提交的变更：
  （使用 "git add <文件>..." 更新要提交的内容）
  （使用 "git restore <文件>..." 丢弃工作区中的改动）
        修改：     infra/main.tf
        修改：     infra/output.tf
没有添加要提交的更改（使用 "git add" 和/或 "git commit -a"）
cmd> git checkout -b feature1
cmd(feature1)> git add .
cmdfeature1> git commit -m "新增 ec2"
cmdfeature1> git push origin feature1
CLI 输出 6-15
将更改推送到 feature1 分支
```

我们来在线访问我们的 GitHub 仓库，并点击如下所示的选项卡来创建一个拉取请求。

![](img/524191_1_En_6_Fig16_HTML.jpg)

图 6-16

点击“拉取请求”选项卡

点击 `新建拉取请求`，如下所示。

![](img/524191_1_En_6_Fig17_HTML.jpg)

图 6-17

点击“新建拉取请求”

现在我们需要选择作为此拉取请求一部分进行合并的分支，如下所示。

1.  选择基准分支为 `staging`。
2.  选择比较分支为 `feature1`。
3.  添加适当的注释并点击 `创建拉取请求`。

![](img/524191_1_En_6_Fig18_HTML.jpg)

图 6-18

在 staging 和 feature1 分支之间创建拉取请求

接下来是非常重要的一步，我们需要告知团队这个拉取请求是关于什么内容的。

1.  提供一个描述性标题。
2.  添加注释，描述此拉取请求中的更改内容。
3.  点击 `创建拉取请求`。

![](img/524191_1_En_6_Fig19_HTML.jpg)

图 6-19

拉取请求注释

一旦拉取请求被创建，我们的 GitHub Action 将立即执行，如下所示。

![](img/524191_1_En_6_Fig20_HTML.jpg)

图 6-20

拉取请求后触发的 GitHub Actions

最后，当 GitHub Action 执行完成后，您应该能看到 GitHub Script 的输出，如下所示，其中显示了所有阶段。

`Terraform 初始化`、`Terraform 验证` 和 `Terraform 计划` 已成功完成。

![](img/524191_1_En_6_Fig21_HTML.jpg)

图 6-21

Terraform 初始化、验证和计划审查界面

向下滚动时，您应该能够看到整个计划，如下所示。

![](img/524191_1_En_6_Fig22_HTML.jpg)

图 6-22

查看 Terraform 计划部分内容

如果一切正常，那么我们可以继续，通过点击 `合并拉取请求` 按钮来合并拉取请求，如下所示。

![](img/524191_1_En_6_Fig23_HTML.jpg)

图 6-23

点击“合并拉取请求”

一旦 PR 被合并，导航到“操作”选项卡，您将看到 GitHub Actions 正在执行合并请求。这次，工作流将执行 `terraform apply`。

![](img/524191_1_En_6_Fig24_HTML.jpg)

图 6-24

合并拉取请求后触发的 GitHub Actions

如果您导航到 Terraform Cloud 应用程序的 staging 工作区，您应该看到我们的计划正在等待我们的批准。

![](img/524191_1_En_6_Fig25_HTML.jpg)

图 6-25

Terraform Cloud staging 工作区等待批准

我们继续应用这个计划。几分钟后，您可以在输出部分看到它应该显示两个 IP 地址。

![](img/524191_1_En_6_Fig26_HTML.jpg)

图 6-26

Terraform 输出 staging 工作区的两个 IP

### 6.4.4 创建拉取请求 – 生产环境

一旦所有内容在 `staging` 环境中正常运行，我们现在就可以创建拉取请求并将更改部署到生产环境。

再次访问拉取请求页面，但这一次

1.  选择基准分支为 `main`。
2.  选择比较分支为 `staging`。
3.  点击 `创建拉取请求`。

![](img/524191_1_En_6_Fig27_HTML.jpg)

图 6-27

在 main 和 staging 分支之间创建拉取请求

在创建 PR 时可以遵循完全相同的流程，如下所示，由于主分支收到了拉取请求，我们的 GitHub Actions 将再次被执行。因此，我们的 `practicalgitops.prod.infra` 工作流现在正在执行，如下所示。

![](img/524191_1_En_6_Fig28_HTML.jpg)

图 6-28

PR 后在 prod 分支上执行的 GitHub Action

让我们确认并合并拉取请求，之后与之前的步骤类似，我们的下一个 GitHub Action 将被执行以运行 `terraform apply`。

如果我们现在导航到我们的 Terraform Cloud 应用程序，我们可以看到我们的 `terraform apply` 正在等待批准。

![](img/524191_1_En_6_Fig29_HTML.jpg)

图 6-29

已为 terraform apply 计划的生产工作区

我们继续确认 `terraform apply`，几分钟后，我们的更改将被推送到生产环境中，如下所示。

![](img/524191_1_En_6_Fig30_HTML.jpg)

图 6-30

生产环境已启动并运行

现在，通过我们创建的 GitOps 管道，我们在两个不同的区域（和环境）中部署了两个 EC2 服务器！

## 6.5 清理

本节的清理工作应该相当简单，因为我们在这里都是从 Terraform Cloud 执行的。导航到想要销毁的工作区的 `设置` ➤ `销毁与删除`，然后点击 `队列销毁计划`。它会要求您进行确认，如下所示。

![](img/524191_1_En_6_Fig31_HTML.jpg)

图 6-31

销毁生产环境中的资源

请为 staging 环境也执行相同操作。

注意

不要删除本章中创建的 staging 和 prod 工作区，因为我们将在后续章节中重新使用它们。但是，请确保通过应用前面讨论的销毁计划来删除资源。

还强烈建议您访问 AWS GUI 上的 EC2 控制台，并再次确认所有内容是否都已删除。所有区域的 `实例（运行中）` 字段应显示为 0。

![](img/524191_1_En_6_Fig32_HTML.jpg)

图 6-32

在 EC2 仪表板中重新确认正在运行的实例数量

注意

务必再次确认区域；本章我们一直使用的是 `us-east-2`、`us-east-1` 和 `us-west-1`。



## 6.6 总结

本章探讨了如何利用 GitHub SCM 和 GitHub Actions，结合多环境策略，编排一个端到端的 GitOps 工作流。该工作流使我们可以轻松审计和管控推送到 AWS 基础设施的变更。不仅如此，正如后续章节所见，这个工作流还具有相当强的可扩展性，我们能够以自动化方式添加各种不同的检查，例如安全检查和验证检查。

`terraform plan` 的自定义输出为评审人员提供了良好的洞察力，使其能够做出恰当的决策。

至此，我们完成了本书的第一部分（即 A 部分），我在该部分中旨在实际演示 GitOps 流程，以及可用于促进该流程的不同工具和技术。

在本书的 B 部分，我们将使用此流程，并为一个使用 Spring Boot 技术构建的实际应用程序实施该流程。该应用程序将运行在 AWS EKS 环境中，与 AWS RDS Postgres 服务器通信，并利用 AWS Load Balancer 和 AWS Route53 的组合将应用程序暴露给外部世界。所有这些 AWS 技术，即 AWS EKS、RDS、Route53 和 Load Balancer，都将使用 Terraform 创建，在 Terraform Cloud 中管理，并通过 GitHub Actions 进行编排。我们将通过目前已完成的 GitOps 流程，全面探讨管理此复杂基础设施的不同方面，例如身份验证、授权、密钥管理、安全工具和运维。

# 7. AWS EKS 上的 Spring Boot 应用

本章将介绍一个使用 Spring Boot 开发的工作应用的部署架构和代码。在上一章中，我们看到了使用 GitHub Actions 构建和推送应用程序 Docker 镜像的过程。现在，我们将在 Kubernetes 部署中使用该 Docker 镜像，并使用 Terraform 部署一个完整的 AWS EKS（弹性 Kubernetes 服务）和 PostgreSQL RDS。

## 7.1 先决条件

从现在开始，我们将在后续所有章节中使用相同的设置；因此，除了之前的所有要求外，我们还需要以下内容：

-   一个顶级域名/子域名 – 这非常重要，因为大多数操作都依赖于它。我将讨论如何配置它。

-   `kubectl` 工具 – `kubectl` 是与我们将使用 Terraform 启动的 Kubernetes 服务进行通信的默认工具。建议使用 1.20 或更高版本。截至本书撰写时，我的 `kubectl` 版本是 1.23.6：
    -   [`https://kubernetes.io/docs/tasks/tools/`](https://kubernetes.io/docs/tasks/tools/)

### 7.1.1 GitHub 仓库

从现在开始，本书的其余部分将使用一个单一的 GitHub 仓库。因此，在解压仓库的根目录下创建一个文件夹非常重要。

我将把这个文件夹命名为 `pgitops`，对于每一章，我们都将代码从相应的文件夹复制到这个文件夹，并从这里初始化 GitHub 仓库。这个文件夹和仓库的名称是任意的。以下命令可以帮助你在 *nix 系统上操作；但是，如果命令行不适合你，你也可以随意使用任何 GUI 软件来覆盖文件。

```
cmd> mkdir pgitops
cmd> cp -a chapter7/. pgitops/
cmd> cd pgitops
