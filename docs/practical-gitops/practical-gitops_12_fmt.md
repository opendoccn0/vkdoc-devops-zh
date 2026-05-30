# 通过执行 `tree` 命令确保复制命令照预期工作

```
cmd> tree -L 2

.

├── README.md

├── app

│   ├── Dockerfile

│   ├── README.md

│   ├── docker-compose.yaml

│   ├── pom.xml

│   ├── src

│   └── target

└── infra

    ├── README.md

    ├── app.tf

    ├── backend.tf

    ├── dns.tf

    ├── eks.tf

    ├── kubernetes.tf

    ├── modules

    ├── networking.tf

    ├── prod.hcl

    ├── providers.tf

    ├── rds.tf

    ├── staging.hcl

    ├── terraform.auto.tfvars

    └── variables.tf

5 directories, 18 files
```

CLI Output 7-1
将代码复制到单个目录

现在创建一个 GitHub 仓库并将我们的代码上传进去。我创建了一个名为 `pgitops` 的仓库，并使用以下命令将代码上传到了 GitHub 仓库。

```
cmd> git init

cmd> git add .

cmd> git commit -m "first commit"

cmd> git branch -M main

cmd> git remote add origin git@github.com:<USERNAME>/pgitops.git

cmd> git push -u origin main
```

CLI Output 7-2
将代码推送到新仓库

你可以通过浏览器访问 GitHub 仓库来验证代码是否已推送成功。同时打开 Actions 标签页查看我们的 Actions 是否已准备好进行部署。

![图 7-1](img/524191_1_En_7_Fig1_HTML.jpg)

**图 7-1**
验证代码已推送到 GitHub

接下来，我们需要添加前几章讨论过的 Terraform 令牌，GitHub Actions 会利用该令牌在 Terraform Cloud 中执行 Terraform API。

下图强调了可用于将 `TF_API_TOKEN` 配置为机密的步骤。

1.  访问仓库的 Settings 页面。
2.  点击 Secrets ➤ Actions。
3.  将 `TF_API_TOKEN` 添加为 Name，并填入令牌的值。

![图 7-2](img/524191_1_En_7_Fig2_HTML.jpg)

**图 7-2**
添加 `TF_API_TOKEN`

#### Terraform Cloud 工作区

我们将复用第 5 章中创建的 `prod` 和 `staging` Terraform Cloud 工作区（API 驱动）。

我们需要做的唯一一个小改动是移除每次触发 Terraform 时所需的手动批准，因为现在我们从 GitHub 控制一切。

这可以通过访问 **Settings** ➤ **General Settings** ➤ **Execution Mode** ➤ **Auto Apply** 轻松配置，如下所示。

![图 7-3](img/524191_1_En_7_Fig3_HTML.jpg)

**图 7-3**
切换到自动应用

### 7.1.2 DNS 配置

为了充分理解任何云技术的潜力并获得最佳体验，花些时间摆弄域名是值得的。强烈建议你如果没有域名就去获取一个，如果已有则将其投入使用。因此，我将考虑两种可能性，对于本书的其余部分，采用任何一种都可以。我将对这两种可能性进行如下说明。

Route53 是 AWS 提供的一项服务，帮助我们管理 DNS 记录。传统上，DNS 记录通过称为"区域"文件的文件进行管理，而 Route53 利用所谓的"托管区域"，这是一种类似于传统区域文件的 DNS 记录容器。每当创建一个 DNS 托管区域时，AWS 都会提供一组名称服务器记录（四条记录），需要在你的根域中进行配置。这些记录的配置方式取决于你选择配置域名还是子域名，我们将在下面讨论。

**注意**
无论你从哪里购买的 DNS 域名，或者当前在哪里维护 DNS 记录，都可以继续阅读。唯一预期的是你能够在当前的托管提供商处更新 DNS 记录，以便执行以下步骤。例如，我从 GoDaddy.com 购买了域名 `rohitsalecha.com`；但是，我目前将域名托管在 AWS Route53 上，这是收费的且不包含在免费套餐中。为了做到这一点，我必须在 GoDaddy 中用 AWS 提供的默认名称服务器记录（在 AWS Route53 中配置托管区域后）来更新它们。

如前所述，配置 Route53 托管区域主要有两种方式：作为顶级域名或作为子域名。

### 顶级域名

如果您希望配置一个顶级域名来部署我们的应用程序，请执行以下命令，并将 `rohitsalecha.com` 替换为您的域名。

```
cmd> export AWS_PROFILE=gitops

cmd> aws route53 create-hosted-zone --name rohitsalecha.com --caller-reference 2022-05-15-22:35

{

XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX

"DelegationSet": {

"NameServers": [

"ns-849.awsdns-42.net",

"ns-290.awsdns-36.com",

"ns-1129.awsdns-13.org",

"ns-1713.awsdns-22.co.uk"

]

}

}
```

CLI 输出 7-3
顶级域名的 AWS Route53 托管区

命令输出提供了四个不同的名称服务器值。您需要通过覆盖其当前值，在您的 DNS 提供商处配置这些值。您需要查阅您的托管/DNS 提供商的文档来完成此操作。

例如，如果您使用 GoDaddy 作为 DNS 提供商，请遵循本指南：[`https://in.godaddy.com/help/change-nameservers-for-my-domains-664`](https://in.godaddy.com/help/change-nameservers-for-my-domains-664)。

**注意**

如果您已为顶级域名完成了此设置，*请勿* 为子域名重复此操作。

### 子域名

如果您已拥有一个顶级域名，并希望仅使用一个子域名，请执行以下命令，并将您的子域名替换为 `gitops.rohitsalecha.com`。

```
cmd> export AWS_PROFILE=gitops

cmd> aws route53 create-hosted-zone --name gitops.rohitsalecha.com --caller-reference 2022-05-15-24:35

{

XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX

"DelegationSet": {

"NameServers": [

"ns-537.awsdns-03.net",

"ns-449.awsdns-56.com",

"ns-1848.awsdns-39.co.uk",

"ns-1415.awsdns-48.org"

]

}

}
```

CLI 输出 7-4
子域名的 AWS Route53 托管区

该命令将输出一组名称服务器。您需要像在 DNS 区域中添加任何其他记录一样，将其添加为记录。您需要查阅您的 DNS 服务提供商的文档来了解如何执行此操作。

例如，在 GoDaddy 中，您可以这样添加一个 NS 记录：[`https://in.godaddy.com/help/add-an-ns-record-19212`](https://in.godaddy.com/help/add-an-ns-record-19212)。

**注意**

上述两种技术有不同的影响；对于顶级域名，我们正在修改主要的名称服务器记录，而对于子域名，我们仅针对子域名添加一条名称服务器记录。这种在您的 DNS 区域中将名称服务器添加为记录的做法也称为子域名委派。实际上，我们是将子域名委派给另一个提供商。这里需要注意的重要一点是，并非所有 DNS 提供商都支持此功能。

### 删除 Route53 记录

虽然我们在这里手动操作，但在下一章中，我们将使用 Terraform 来为我们创建托管区。如果您已根据自己的需求配置了子域名/顶级域名，则可以跳过以下步骤。

如果您改变主意，即如果您已创建了一个顶级域名作为托管区记录并希望切换到子域名托管区，反之亦然，那么只需执行以下命令来删除您的托管区记录。

```