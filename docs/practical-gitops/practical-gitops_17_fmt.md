# 10. 可观测性

可观测性是通过工具提供的各种指标和数据点来观察运行中基础设施的科学。虽然可以写一整本书来介绍如何实际观察你的基础设施，但本章更侧重于如何搭建支持性基础设施，这些设施可以帮助我们根据应用程序的行为做出决策，而应用程序的行为可以通过各种指标和数据点进行观察。

在本章中，我们将探讨设置 `OpenSearch` 集群以实时查看所有 Kubernetes 和应用程序日志，使用 `Prometheus` 和 `Grafana` 堆栈观察性能指标，将所有账户的 `CloudTrail` 集中到一个账户，在 `S3` 存储桶中捕获 `ALB` 日志，安装 `Karpenter`（一种基于 Pod 需求进行节点水平扩展的工具），将 Kubernetes 版本从 `1.20` 升级到 `1.21`，并实时观察变化，最后根据诸如 `root` 登录之类的事件创建 `CloudWatch` 告警。

## 10.1 代码更新

在深入研究代码之前，我们首先要确保已经用第 10 章文件夹中的代码更新了 `pgitops` 目录。为此，请遵循以下步骤：

- 首先，将第 10 章文件夹的内容复制到 `pgitops` 文件夹中。

- 进入 `pgitops` 目录，然后检查哪些文件/文件夹发生了变化。

- 我们只提交 `global` 目录，因为我们需要这些更改反映在全局环境中。

- `infra` 文件夹中的更改可以提交，并且可以跳过 CI，因为本章我们只会在开发环境中测试这些更改。

```
cmd> cp -a chapter10/. pgitops/
cmd> cd pgitops
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
(use "git add <file>..." to update what will be committed)
(use "git restore <file>..." to discard changes in working directory)
modified:   README.md
modified:   global/README.md
modified:   global/data/padma.pub.old
modified:   global/data/raadha.pub.old
modified:   global/data/sita.pub.old
modified:   global/identity.tf
modified:   global/organisations.tf
modified:   global/outputs.tf
modified:   global/prod/main.tf
modified:   global/staging/main.tf
modified:   global/terraform.auto.tfvars.old
modified:   global/variables.tf
modified:   infra/README.md
modified:   infra/app.tf
modified:   infra/eks.tf
modified:   infra/modules/acm/main.tf      modified:   infra/modules/alb/iam_policy.json
modified:   infra/modules/alb/main.tf
modified:   infra/modules/alb/variables.tf
modified:   infra/modules/csisecretsdriver/aws-secrets-csi.yaml
modified:   infra/modules/ekscluster/main.tf
modified:   infra/modules/ekscluster/output.tf
modified:   infra/modules/vpc/main.tf
modified:   infra/terraform.auto.tfvars.old
Untracked files:
(use "git add <file>..." to include in what will be committed)
global/data/rds_encryption_check.json
global/logging.tf
global/logging/
global/modules/cwalarm/
global/modules/snsemail/
infra/modules/alb/s3_log.json
infra/modules/karpenter/
infra/modules/logging/
infra/modules/monitoring/
infra/observability.tf
no changes added to commit (use "git add" and/or "git commit -a")
CLI Output 10-1
Updating Chapter 10 code
```

这些更改可以总结如下：

- 我们将创建一个组织追踪（Organization Trail），将来自所有账户的 `CloudTrail` 数据集中到主账户，并将其归档到一个 `S3` 存储桶中。

- 创建一个 `CloudWatch` 规则，每当有 `root` 用户登录账户时，发送一封电子邮件警报。

- 在主账户中创建一个管理员 `IAM` 角色，并允许 `Sita` 用户通过扮演该 `IAM` 角色来访问主账户。

- 创建一个 `S3` 存储桶，用于存储所有 `ALB` 访问日志。

- 部署 `Karpenter`，一个由 AWS 提供的水平节点伸缩器。

- 创建一个 `OpenSearch` 集群，用于接收通过 `Fluent bit` 推送的应用程序和 Kubernetes 日志。

- 使用 `Prometheus` 和 `Grafana` 创建一个监控堆栈，并通过 `Metrics Server` 获取指标。

### 10.1.1 仅提交 Global 目录

为简单起见并确保 `global` 文件夹被提交，我们来执行以下命令。但是，在推送代码之前，需要对 `pgitops/global/terraform.auto.tfvars` 文件做一个小修改。有一个额外的变量 `alert_email` 需要初始化，否则我们的代码将无法运行。在推送代码之前，请确保为其添加一个合适的值。

```
File: pgitops/global/terraform.auto.tfvars
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
39: org_name = "gitops"
40: domain   = "gitops.rohitsalecha.com"
41: alert_email = "alert@example.com"
Code Block 10-2
Comitting only global changes
```

当然，推送这段代码的理想方式是创建一个分支，提交一个 PR，然后合并它。但为了简单起见，我们直接将其推送到主分支，如下所示。

```
cmd> git add .
cmd> git commit -m 'committing only global for chapter10 -- global'
cmd> git push
CLI Output 10-3
Pushing Global changes
```

一旦我们执行 `git push`，就可以观察到只有 `global` 目录的更改已经生效。

通过这些操作，我们已经创建了以下项目：

- 组织追踪（Organization Trail），将所有日志发送到主账户的 `CloudWatch`

- 一个用于归档所有 `CloudTrail` 数据作为备份的 `S3` 存储桶（因为 `CloudWatch` 只有 30 天的存储限制）

- 在主/根账户中创建的一个供管理员访问的 `IAM` 角色

- 一个带有 `SNS` 主题的 `CloudWatch` 警报

### 10.1.2 提交 Infra 目录

其他更改，例如 `infra` 等，仍然暂存在我们的本地系统中，如下所示。我们也推送这些更改，但不触发 GitHub Actions，即在我们的提交信息中添加 `[skip ci]`。

```
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes to be committed:
(use "git restore --staged <file>..." to unstage)
modified:   README.md
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
modified:   infra/modules/alb/s3_log.json
new file:   infra/modules/karpenter/
modified:   infra/variables.tf
cmd> git commit -m '[skip ci] committing infra'
cmd> git push
CLI Output 10-4
Committing infra changes
```

## 10.2 执行 Infra

与之前的章节不同，这次我们首先在开发环境中开始执行 infra，以便在我们逐步查看代码的过程中，能够看到我们所做的所有不同更改。

运行我们的 infra 代码的一个小前提是，需要在 `pgitops/infra/terraform.auto.tfvars` 文件中添加一个额外的变量 `alb_s3_bucket`，并按如下所示进行实例化。在执行 infra terraform 文件之前，请为该变量添加一个合适的值。此变量保存了 S3 存储桶的名称，该存储桶将用于存放我们的 ALB 访问日志。

```
File: pgitops/infra/terraform.auto.tfvars
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
36: eks_version    = "1.20"
37: instance_types = ["t3.medium","t3.small"]
38: alb_s3_bucket  = "gitops-logs-s3-bucket-5"
Code Block 10-5
Executing infra
```

现在，执行我们的 infra terraform 文件的标准流程如下。

```
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform init
cmd> terraform apply --auto-approve
CLI Output 10-6
Executing infra changes in the dev environment
```

## 10.3 组织追踪

AWS 会将用户/IAM 角色通过控制台及编程方式执行的所有活动记录为事件。这些事件随后作为记录存储在名为 CloudTrail 的服务中。

要获取这些记录，需要在所有运行中的账户中启用 CloudTrail。但在使用 AWS Organizations 及多个不同账户时，逐一启用所有账户的 CloudTrail 并不可行。此外，即便你成功做到了这一点，仍需登录每个账户才能在“日志”部分查看其 CloudTrail 日志。

不过，AWS 在 2018 年引入了一项名为**组织追踪**（Organization Trail）的功能，该功能可从管理账户启动。一旦启用，该功能会在所有现有账户及新建账户中开启 CloudTrail，更重要的是，它能将所有成员账户的 CloudTrail 日志汇集到管理账户，以实现集中日志记录。

接下来我们将探讨如何通过 Terraform 启用此功能，并在“管理账户登录”部分实际登录并查看来自其他账户的 CloudTrail 记录。

```
File: pgitops\global\organisations.tf
2: resource "aws_organizations_organization" "root" {
3:
4:   aws_service_access_principals = [
5:     "cloudtrail.amazonaws.com"
6:   ]
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 10-7
启用 CloudTrail
```

**第 4-6 行：** 在 AWS IAM 中创建服务角色（即可由 AWS 服务代入的角色）时，需要使用唯一标识符指定该服务。该唯一标识符即服务主体（Service Principal）。此服务主体授予所有账户对 CloudTrail 服务的访问权限。

提示

服务控制主体非官方列表

[`https://gist.github.com/shortjared/4c1e3fe52bdfa47522cfe5b41e5d6f22`](https://gist.github.com/shortjared/4c1e3fe52bdfa47522cfe5b41e5d6f22)

```
File: pgitops\global\logging.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
10: resource "aws_cloudtrail" "central_cloud_trail" {
11:
12:   name                          = "CentralCloudTrail"
13:   s3_bucket_name                = module.logging.s3_bucket_id
14:   s3_key_prefix                 = "trails"
15:   enable_log_file_validation    = true
16:   enable_logging                = true
17:   include_global_service_events = true
18:   is_multi_region_trail         = true
19:   is_organization_trail         = true
20:   cloud_watch_logs_role_arn     = module.logging.cw_logs_role_arn
21:   cloud_watch_logs_group_arn    = "${module.logging.cw_logs_arn}:*"
22:   depends_on = [module.logging,
23:   aws_organizations_organization.root]
24:   tags = {
25:     terraform-managed = "true"
26:   }
27: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 10-8
配置组织追踪
```

**第 10 行：** 这是使用 Terraform 在 AWS 中启用 CloudTrail 的标准方式。

**第 13 行：** 此 S3 存储桶创建于管理账户，主要用于归档。

**第 17-19 行：** 这些是区分本地 CloudTrail 与组织追踪的实际标记。如果设为 `true`，该资源将成为组织追踪，从而在所有成员账户中启用 CloudTrail。

**第 20-21 行：** 指定了查看 CloudTrail 日志默认所需的 CloudWatch 日志组。此 CloudWatch 日志组创建于管理账户。

```
File: pgitops\global\logging.tf
2: module "logging" {
3:   source              = "./logging"
4:   account             = "master"
5:   identity_account_id = module.identity_account.id
6:
7: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 10-9
在管理账户中添加日志记录配置
```

在前面的模块中，管理账户内会创建以下内容：

* 用于存储组织追踪日志的 CloudWatch 日志组

* 附带必要 IAM 权限（以便 CloudWatch 可推送数据）的组织追踪 S3 存储桶

* 管理账户的 IAM 管理员角色

## 10.4 CloudWatch 告警

本节将探讨我们如何设置针对根用户登录的 CloudWatch 告警：首先使用 AWS SNS 创建订阅，然后使用 CloudWatch Alarm 基于特定条件设置告警。在继续之前，我们先了解 CloudWatch 和 SNS，因为这是 AWS 基础设施中最强大的组合之一，有助于创建 EDA（事件驱动架构）。

CloudWatch 会追踪所有事件，例如存储桶创建、存储桶新增文件、EC2 创建等。您可以附加自定义筛选器来提取感兴趣的事件，例如筛选出所有 EC2 被销毁的事件。

SNS 可用于向最终用户发送电子邮件或短信通知。在此场景中，您可以基于 CloudWatch 中设置的筛选条件匹配的事件来触发通知；例如，如果我们为前述用例（EC2 被销毁）创建了一个筛选器，则它会触发 SNS 通知，进而向用户发送短信或电子邮件。

### 10.4.1 配置 AWS SNS

当 `global` 文件夹中的 Terraform 代码成功执行后，您应会在 `alert_email` 变量中指定的值对应的邮箱中收到一封邮件，如下所示。

![图 10-1：告警邮件的 AWS SNS 订阅确认](img/524191_1_En_10_Fig1_HTML.png)

**警告**

请务必点击“确认订阅”（Confirm subscription）以完成以下确认。

![图 10-2：订阅确认](img/524191_1_En_10_Fig2_HTML.jpg)

以下为执行此操作的代码。它创建了一个 AWS SNS（简单通知服务）订阅，并使用变量中指定的电子邮件地址。

```
File: pgitops\global\logging.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
29: module "sns_alert" {
30:   source = "./modules/snsemail"
31:
32:   name        = "EmailAlerts"
33:   alert_email = var.alert_email
34:
35: }
代码块 10-10
配置 SNS 通知
```

### 10.4.2 配置 CloudWatch 告警

```
File: pgitops\global\logging.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
39: module "root_user_login_alarm" {
40:   source                           = "./modules/cwalarm"
41:   name                             = "RootLogin"
42:   cw_group_name                    = module.logging.cw_log_group_name
43:   pattern                          = "{ ($.userIdentity.type = \"Root\") && ($.userIdentity.invokedBy NOT EXISTS) && ($.eventType != \"AwsServiceEvent\") }"
44:   metric_filter_count              = "1"
45:   metric_filter_namespace          = "CloudTrailMetrics"
46:   description                      = "A CloudWatch Alarm that triggers if a root user is logging in."
47:   metric_alarm_statistic           = "Sum"
48:   metric_alarm_period              = "60"
49:  metric_alarm_threshold           = "1"
50:  metric_alarm_evaluation_periods = "1"
51:  metric_alarm_comparison_operator  = "GreaterThanOrEqualToThreshold"
52:   metric_alarm_treat_missing_data  = "notBreaching"
53:   sns_topic_arn                    = module.sns_alert.arn
54:
55:   depends_on = [aws_cloudtrail.central_cloud_trail]
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码清单 10-11
配置 CloudWatch 告警
```

**L39–41：** 调用 CloudWatch 告警模块，并将此告警的名称配置为 `RootLogin`。

**L42：** 将受监控以触发告警的 CloudWatch 日志组，基本上是告警的输入。

**L43：** 最重要的配置，用于检查 root 用户是否正在执行任何 AWS 活动，如果是，则发出标记！

**L47–51：** 配置告警，每 60 秒检查一次 CloudWatch 数据是否有任何违规。

**L52：** 配置无数据时的默认条件。

**L53：** 配置之前创建好的 SNS 主题，一旦发生违规或触发告警，将向该 AWS SNS 主题发送通知，随后会发送一封电子邮件。

### 10.4.3 Root 登录告警实战

让我们通过使用 root 邮箱地址登录并观察收到的电子邮件来测试此告警，如下所示。

注意：登录账户后，请等待大约两分钟以获取电子邮件。

![图 10-3：Root 登录告警实战](img/524191_1_En_10_Fig3_HTML.jpg)

我们也可以在 CloudWatch 控制台中看到告警被触发。在搜索栏中搜索 CloudWatch，然后打开 `RootLoginCount` 告警，如下所示。

![图 10-4：Root 登录违规计数](img/524191_1_En_10_Fig4_HTML.jpg)

## 10.5 管理账户登录

我们在管理账户中创建了一个组织追踪（Organization Trail），而访问管理/根账户的唯一方法是使用 root 凭证或我们创建的第一个用户 `gitops` 管理员的凭证。这两个凭证都必须被锁定，且仅用于紧急情况。那么，我们如何访问管理账户来查看 CloudTrail 日志呢？

非常简单，创建一个具有管理员权限的 IAM 角色，然后允许 `Sita` 用户代入该角色，如下所示。

注意：当然，您可以使用权限较低的角色，而不是管理员角色，例如，一个简单的 `CloudTrailsAdmin` 角色。

```
File: pgitops\global\identity.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
87:     admin = [
88:       module.staging.assume_admin_role_arn,
89:       module.prod.assume_admin_role_arn,
90:       module.dev.assume_admin_role_arn,
91:       module.logging.assume_admin_role_arn
92:     ],
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码清单 10-12
更新管理员角色权限
```

之前我们使用 root 凭证登录了管理账户；现在，让我们使用用户 `Sita` 代入的这个新创建的 IAM 角色登录管理账户。

1. 首先，我们需要管理账户的账户 ID 才能登录；因此，请在 CLI 中执行以下命令。

```
cmd> export AWS_PROFILE=gitops
cmd> aws sts get-caller-identity
{
"UserId": "AIDASEXSQTNTGAEZIZL3P",
"Account": "14XXXXXXX30",
"Arn": "arn:aws:iam::14XXXXXXX30:user/gitops"
}
CLI 输出 10-13
使用 GitOps 用户凭证登录
```

记下此账户 ID。

2. 使用 `Sita` 用户的凭证登录身份账户的控制台，然后点击**切换角色**，如下所示。

![图 10-5：通过控制台切换角色](img/524191_1_En_10_Fig5_HTML.jpg)

3. 现在在**切换角色**控制台中，输入之前获得的账户 ID 和 IAM 角色名称，该名称可以从 Terraform Cloud Global 工作空间的输出中获取，如下所示。

![图 10-6：切换角色详细信息](img/524191_1_En_10_Fig6_HTML.jpg)

4. 如果所有信息都正确输入，您将被导航到管理账户，如下所示。

![已切换到管理账户的角色](img/524191_1_En_10_Fig7_HTML.jpg)

图 10-7：已切换到管理账户的角色

5. 导航到 CloudWatch 控制台并查看 CloudTrail 组，如下所示。确保您位于正确的区域，即 `us-east-2`。

![导航到 CloudWatch 控制台](img/524191_1_En_10_Fig8_HTML.jpg)

图 10-8：导航到 CloudWatch 控制台

6. 可以看到来自不同账户的数据流。

![来自不同账户的数据流](img/524191_1_En_10_Fig9_HTML.jpg)

图 10-9：来自不同账户的数据流

## 10.6 ALB 访问日志

负载均衡器是访问我们应用程序的第一个入口点，因此，根据许多合规性框架的要求，需要维护和存储访问日志。这些日志有助于识别任何异常活动或调试问题。

此外，设置此功能相对简单；我们只需要设置一个 S3 存储桶，并在 Ingress 资源的注解中引用该存储桶即可，如下所示。

```
File: pgitops\infra\app.tf
229: resource "kubernetes_ingress_v1" "app" {
230:   wait_for_load_balancer = true
231:   metadata {
232:     name      = var.org_name
233:     namespace = kubernetes_namespace_v1.app.metadata.0.name
234:     annotations = {
235:       "kubernetes.io/ingress.class"                        = "alb"
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
241:       "alb.ingress.kubernetes.io/load-balancer-attributes" = "access_logs.s3.enabled=true,access_logs.s3.bucket=${var.alb_s3_bucket},access_logs.s3.prefix=gitops,routing.http.drop_invalid_header_fields.enabled=true"
242:       "alb.ingress.kubernetes.io/group.name"               = "gitops"
代码清单 10-14
为 ALB 日志记录更新 Kubernetes Ingress 资源
```

**L241：** 新增的注解 `alb.ingress.kubernetes.io/load-balancer-attributes`，其中包含了存储日志的 S3 存储桶名称及其前缀。

**L242：** 另一个新增的注解，用于将 Ingress 规则分组到同一资源中。正如我们将在第 10.8 节中看到的，当我们设置 Grafana 时，这个相同的注解也将被添加到 Grafana 的 Ingress 资源中。这样，我们就避免设置两个不同的 AWS ALB，而这是第 7.6 节中讨论的默认行为。

## 10.7 日志记录

建立日志基础设施至关重要，因为任何必要的调试都需要通过筛选我们拥有的日志来完成。日志基础设施能反馈实际发生的情况、传入的数据以及应用程序如何处理这些数据。

EFK（Elastic、Fluent Bit 和 Kibana）是用于建立日志基础设施最流行的技术栈之一。AWS 建立了自己的技术栈 OpenSearch，它是从 Elastic Stack v 7.10 版本开始分支出来的。

建立日志基础设施是一项艰巨而庞大的任务，因为需要考虑两个最重要的因素：可扩展性和安全性。

日志基础设施需要具备可扩展性，因为应用程序的使用量在某些时期可能上升，在某些时期可能下降。因此，标准生产级 EFK 技术栈会拥有多节点集群。

它还必须保持顶级安全，因为大量敏感信息（如信用卡号、密码等）可能是 HTTP 请求/响应的一部分，会被存储/处理在这个基础设施中。

AWS 通过 OpenSearch 同时提供了可扩展性和安全性；因此，使用此服务是明智之举。

整个日志基础设施的设置已封装在 Terraform 的一个模块中，如下所示。

```
File: pgitops\infra\observability.tf
06: module "logging" {
07:   source = "./modules/logging"
08:
09:   es_instance_type     = "t3.medium.elasticsearch"
10:   es_instance_count    = 1
11:   es_version           = "OpenSearch_1.2"
12:   fb_version           = "2.23.3"
13:   oidc_url             = module.eks.cluster_oidc_issuer_url
14:   oidc_arn             = module.eks.oidc_provider_arn
15:   acm_arn              = module.acm.acm_arn
16:   url                  = local.url
17:   zone_id              = data.aws_route53_zone.domain.zone_id
18:   environment          = var.environment
19:   fluentbit_count_yaml = length(data.kubectl_file_documents.fluentbit_yaml_count.documents)
20:
21:   depends_on = [
22:     module.eks,
23:     resource.kubectl_manifest.aws_auth
24:   ]
25: }
代码块 10-15
创建 OpenSearch 技术栈
```

**L09–11：** 设置 OpenSearch 集群需要提供的重要先决条件。它有自己的实例命名约定，例如 `t3.medium.elasticsearch`。集群数量很重要，对于生产环境，这个数量至少应为 3。

**L12–14：** 提供信息以设置 Fluent Bit，这是一个将日志发送到 OpenSearch 集群的工具。它将在每个节点上作为 `DaemonSet` 运行，并且需要进行 IRSA（因此共享 OIDC 信息）设置，以便它可以写入 OpenSearch 集群。

**L15–17：** OpenSearch 对应 Elasticsearch，而对于 Kibana，我们有 AWS 提供的 OpenDashboard，并且可以通过互联网访问。因此，为其提供必要的信息，以便在客户域上设置，格式为 `logging.<environment>.<domain>`。例如，对于开发环境，它将在完全限定域名（FQDN）上以 `logging.dev.gitops.rohitsalecha.com` 访问，其中 `gitops.rohitsalecha.com` 是主域名，`dev` 是环境。

### 10.7.1 探索 OpenSearch

在开发环境中访问我们的 OpenSearch 集群的完整 URL 如下：

[`https://logging.dev.gitops.rohitsalecha.com/_dashboards/app/login`](https://logging.dev.gitops.rohitsalecha.com/_dashboards/app/login)

凭据是 `elastic:Elastic@123`，目前硬编码在 `pgitops\infra\modules\logging\main.tf` 中，强烈建议更改这些凭据，并使用秘密管理服务来存储它们。

![](img/524191_1_En_10_Fig10_HTML.jpg)

图 10-10

OpenSearch 的登录控制台

身份验证后，会提供两个选项；选择“添加数据”（Add data），如下所示。

![](img/524191_1_En_10_Fig11_HTML.jpg)

图 10-11

登录后添加数据

接下来，我们需要在 OpenSearch 集群中创建一个索引，如下所示。

![](img/524191_1_En_10_Fig12_HTML.jpg)

图 10-12

创建索引模式

默认情况下，索引名称 `logstash-<date>` 会显示出来，需要将其复制并粘贴到*索引模式名称*（Index pattern name）字段中，如下所示。然后点击“下一步”（Next step）。

![](img/524191_1_En_10_Fig13_HTML.jpg)

图 10-13

添加 logstash 模式

选择时间戳，然后点击“创建索引模式”（Create index pattern），如下所示。

![](img/524191_1_En_10_Fig14_HTML.jpg)

图 10-14

选择时间戳

创建索引模式后，点击汉堡菜单，然后点击“发现”（Discover）。

![](img/524191_1_En_10_Fig15_HTML.jpg)

图 10-15

导航到发现页面

在此页面中，我们现在可以看到所有应用程序以及 Kubernetes 日志，如下图所示。

![](img/524191_1_En_10_Fig16_HTML.jpg)

图 10-16

应用程序以及 Kubernetes 日志

Kubernetes 日志默认可见。

![](img/524191_1_En_10_Fig17_HTML.png)

图 10-17

Kubernetes 日志

要查看应用程序日志，请访问应用程序，然后创建一个用户，数据为 `test`、`test@test.com` 和 `000000000`，如下所示。点击“添加用户”（Add User）。

![](img/524191_1_En_10_Fig18_HTML.jpg)

图 10-18

添加测试数据

现在返回 OpenDashboard 的发现页面，在查询框中搜索 `test`，如下图所示，我们可以看到显示的应用程序日志。

![](img/524191_1_En_10_Fig19_HTML.jpg)

图 10-19

在 OpenSearch 控制台中查看测试数据

这样，我们就设置了我们的日志基础设施，可以在一个地方查看所有日志。

## 10.8 监控

监控我们的基础设施非常关键，特别是当我们有如此多动态组件（如 Pod、Ingress、节点等）时。如何在不实际访问 Kubernetes API 的情况下知道正在运行多少个 Pod 或当前有多少个节点？

Kubernetes 仪表板为日志记录和监控提供了一个一站式解决方案；然而，Prometheus 和 Grafana 技术栈是最流行的之一，因为它们不仅可用于监控 Kubernetes，还可用于监控 EC2 实例以及 Prometheus 支持的许多其他类型的基础设施。

因此，本书中的监控基础设施是使用 Prometheus、Grafana 和 Kubernetes 提供的默认 `metrics-server` 设置的。整个技术栈的安装已封装在以下模块中：

![](img/524191_1_En_10_Fig20_HTML.png)

图 10-20

使用 Prometheus、Grafana 和 Metrics Server 设置监控

**L31–33：** Grafana、Prometheus 和 Metrics Server 正在使用 Helm charts 进行设置，并在此处提供了它们的特定版本。三者都设置在 Kubernetes 节点上，并且 Grafana 对互联网公开。

**L34–36：** 这些详细信息用于将 Grafana 通过互联网以 `monitoring.<environment>.<domain-name>` 的形式公开。例如，在我们的案例中，它将是 `monitoring.dev.gitops.rohitsalecha.com`。

### 10.8.1 探索 Grafana

我们来访问位于 `https://monitoring.dev.gitops.rohitsalecha.com/login` 的 Grafana 应用。

凭据为 `grafana:Gr@fAna123`，硬编码在 `pgitops/infra/modules/monitoring/main.tf` 文件中。

![图 10-21 登录 Grafana](img/524191_1_En_10_Fig21_HTML.jpg)

**强烈建议**更改这些凭据，并按照第 9 章讨论的方法，使用 AWS Secrets Manager 实施密钥管理策略。

认证成功后，便能看到 Grafana 的默认界面。由于尚未设置仪表盘，我们点击“导入”（Import）来导入一个仪表盘，如下所示。

![图 10-22 导入 Grafana 仪表盘](img/524191_1_En_10_Fig22_HTML.jpg)

输入 ID `14623`，如下所示，然后点击“加载”（Load）。

![图 10-23 输入 ID 14623](img/524191_1_En_10_Fig23_HTML.jpg)

将数据源（Datasource）选为 Prometheus，其他选项保持默认，然后点击“导入”（Import）。

![图 10-24 选择 Prometheus 作为默认数据源](img/524191_1_En_10_Fig24_HTML.jpg)

至此，我们超酷的 Grafana 仪表盘就可以监控几乎所有指标了：CPU 使用率、内存使用率、Pod 数量、节点数量等。

![图 10-25 Grafana 仪表盘展示所有监控指标](img/524191_1_En_10_Fig25_HTML.jpg)

## 10.9 Karpenter 自动扩缩器

使用 Kubernetes 的最大优势之一就是能够基于各种因素进行扩缩容。我们可以根据传入的网络流量向上扩展 Pod，也可以向上扩展节点以容纳不断增加的 Pod 数量。前者也称为垂直扩缩，后者称为水平扩缩。

本章将讨论水平扩缩，即根据 Pod 数量的增加/减少来扩缩节点。

对于 AWS EKS，AWS 有一个名为 Karpenter 的开源项目，可以使用 Helm charts 进行安装，整个配置已封装在如下的模块中。

```terraform
File: pgitops/infra/eks.tf
58: module "karpenter" {
59:   source = "./modules/karpenter"
60:
61:   node_group_role_arn      = module.eks.eks_managed_node_groups["app"].iam_role_name
62:   eks_cluster_id           = module.eks.cluster_id
63:   eks_cluster_endpoint_url = module.eks.cluster_endpoint
64:   oidc_url                 = module.eks.cluster_oidc_issuer_url
65:   oidc_arn                 = module.eks.oidc_provider_arn
66:   karpenter_version        = "v0.6.0"
67:
68:   depends_on = [module.eks, module.networking]
69: }
```

代码块 10-16

安装 Karpenter

**L61:** EKS 模块会创建一个具有创建/删除 EC2 节点权限的角色，该角色名称被传递给 Karpenter，以便其也能获得创建 EC2 实例并将其加入 EKS 集群的相同权限。

**L62–66:** 需要提供集群的详细信息，以便 Karpenter 能够加入正确的集群。

### 10.9.1 Karpenter 实战

我们来目睹 Karpenter 的实际运作。根据我们之前看到的 Grafana 仪表盘，只配置了两个节点。现在，我们将部署副本数从 1 增加到 10，如下所示，然后执行 `terraform apply`。

```terraform
File: pgitops/infra/app.tf
099: resource "kubernetes_deployment_v1" "app" {
100:   metadata {
101:     name      = var.org_name
102:     namespace = kubernetes_namespace_v1.app.metadata.0.name
103:     labels = {
104:       app = var.org_name
105:     }
106:   }
107:
108:   spec {
109:     replicas = 10
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
```

代码块 10-17

更新部署以观察 Karpenter 在行动

**L109:** 添加一个零。

让我们运行 `terraform apply`，并观察 Grafana 中的节点和指标。

```bash
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform apply --auto-approve
```

CLI 输出 10-18

执行十份部署的更改

**应用前**

![图 10-26 应用更改前](img/524191_1_En_10_Fig26_HTML.jpg)

**应用后**

应用更改十分钟后，CPU 使用率升高，节点数量变为 3，Pod 数量飙升至 40！

![图 10-27 应用更改后](img/524191_1_En_10_Fig27_HTML.jpg)

让我们从控制台查看这一变化。

```bash
cmd> aws eks update-kubeconfig --name gitops-us-east-1-dev --region us-east-1
cmd> kubectl get nodes -o wide
CLI 输出 10-19
从控制台查看变化
```

输出显示了三个节点；然而，如果仔细观察，这三个节点的运行时间是不相同的，如下所示。

**CLI 输出 10-20**

三个节点已启动，其中一个由 Karpenter 创建

![三个节点已启动，其中一个由 Karpenter 创建](img/524191_1_En_10_Figa_HTML.jpg)

这是因为当 Karpenter 启动一个节点时，它会使用默认运行时 `containerd://1.4.13` 来构建该节点。

因此，使用 Karpenter 设置节点是一项简单的任务；但是，如果在此阶段销毁基础设施，Terraform 会报错，因为它没有能力删除使用 Karpenter 设置的节点。这是一个已知问题，记录在此处：

`https://github.com/aws/karpenter/issues/1134`

因此，如果需要删除 Karpenter 启动的节点，则需要在 EC2 主页中搜索名称为 `karpenter.sh/provisioner-name/default` 的实例，并手动删除。

为了避免这种情况，让我们将设置从十个副本恢复为一个，并应用 `terraform apply`。

```bash
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform apply --auto-approve
CLI 输出 10-21
还原更改
```

一旦 `terraform apply` 完成，Grafana 仪表盘应该会像之前一样显示减少后的数字。

## 10.10 升级 Kubernetes

对于任何管理员来说，升级 Kubernetes 基础设施都充满挑战。然而，借助 AWS EKS 和 Terraform，这个过程变得非常简单：我们只需在 `pgitops\infra\terraform.auto.tfvars` 文件中将版本号从 1.20 修改为 1.21（同时确保部署资源与该版本兼容），然后执行 `terraform apply` 即可！

```
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform apply --auto-approve
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
计划：0 个新增，20 个更改，0 个销毁
CLI 输出 10-23
执行更改
```

```
文件: pgitops\infra\terraform.auto.tfvars
36: eks_version    = "1.21"
代码块 10-22
升级到版本 1.21
```

这个 apply 操作大约需要 40-45 分钟，因为它会执行以下操作：

1. AWS 主节点将被升级，这对我们来说是完全抽象的，大约需要 10 分钟，如下所示。生成新的 TLS 证书表明已创建了一个新集群。

**CLI 输出 10-24**

正在创建新集群

![](img/524191_1_En_10_Figb_HTML.jpg)

2. 首先将创建带有新版本的新节点。

**CLI 输出 10-25**

正在创建新节点

![](img/524191_1_En_10_Figc_HTML.jpg)

此时 Grafana 仪表板显示有 6 个节点。

![](img/524191_1_En_10_Fig28_HTML.jpg)

图 10-28  

Grafana 仪表板显示 6 个节点

3. 一旦新节点创建完成，旧节点上的 Pod 将被封锁，随后会被安装到新节点上。此时，Grafana 会将您登出，您需要重新登录并重新导入仪表板。完成后，它应该会显示大约 9 个节点，如下所示。

![](img/524191_1_En_10_Fig29_HTML.jpg)

图 10-29  

Grafana 仪表板显示 9 个节点

4. 一旦 Pod 被封锁，旧节点将被销毁/取消调度。以下 Grafana 仪表板显示一个节点不可调度，这意味着旧节点正在被销毁。

![](img/524191_1_En_10_Fig30_HTML.jpg)

图 10-30  

一个节点不可调度

5. 最后，整个集群将恢复正常，拥有 2 个节点和 25 个 Pod，如下所示。

![](img/524191_1_En_10_Fig31_HTML.jpg)

图 10-31  

集群恢复正常

在整个过程中，应用服务从未宕机！始终在线。

Kubernetes 现已升级到 1.21，如下所示！

![](img/524191_1_En_10_Fig32_HTML.jpg)

图 10-32  

新集群已启动

## 10.11 清理

清理 infra 文件夹非常简单直接，如同本章所述，我们只设置了开发环境。因此，执行一次简单的 `terraform destroy` 即可完成工作，如下所示。

```
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform destroy --auto-approve
CLI 输出 10-26
销毁环境
```

**注意**  

如果在任何时候 Terraform 无法销毁资源，请查阅附录 A，其中提供了手动删除资源的步骤。

然而，清理 global 文件夹则更具挑战性，因为它涉及大量依赖关系。这些步骤完全是可选的，如果不销毁 global 文件夹，唯一产生的成本是已设置的三个 Route53 区域。其余资源均不收费。

首先需要做的是，每个用户需要手动登录 AWS 控制台，删除自己的访问密钥，然后停用并删除这些密钥。

但对于我们而言，由于 Sita 是 Identity 账户中的 IAMAdmin，因此我们可以登录该账户并删除所有用户的密钥。

一旦访问密钥被删除，请浏览到 Terraform Cloud 应用的 Global 工作区，并销毁该计划，如下所示。

![](img/524191_1_En_10_Fig33_HTML.jpg)

图 10-33  

在 Terraform Cloud 中销毁 Global

`Terraform destroy` 将有效运行并销毁除 AWS 账户之外的所有资源，并显示以下错误。

![](img/524191_1_En_10_Fig34_HTML.jpg)

图 10-34  

Terraform 账户删除错误

无法使用 Terraform 删除 AWS 账户，因此，删除它们的唯一方法是执行以下步骤：

* 使用“忘记密码”功能重置上述每个账户的根用户密码。请设置一个强密码，并尽可能启用双重验证（2FA）。

* 现在，您可以通过导航至此处（[`https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/account`](https://us-east-1.console.aws.amazon.com/billing/home%253Fregion%253Dus-east-1%2523/account)）的“账户”部分来关闭您的账户。向下滚动并点击“关闭账户”。

![](img/524191_1_En_10_Fig35_HTML.jpg)

图 10-35  

关闭 AWS 账户

一旦账户关闭，您将无法再使用与已关闭账户关联的电子邮件地址来创建新账户。

**提示**  

如果您计划重新运行 global 文件夹中的 Terraform 代码，请确保使用新的电子邮件地址，例如使用 `email+prod1@somedomain.com` 而不是 `email+prod@somedomain.com`。

同时，请务必删除在第 8 章中创建的托管区域记录中的 NS 映射。

## 10.12 结论

本章节以及本书到此结束，我们看到了如何借助基础设施即代码的强大功能，在完全自动化和内置防护措施的情况下，启动和拆除云及云原生资源。

希望通过阅读本书，读者能够对 Terraform、AWS 和 GitHub Actions（本书讨论的三大支柱）有更深入的理解和洞察，并了解如何将它们整合在一起，构建出一个完全自动化、在 Git 中进行版本控制的系统，从而实现实用的 GitOps。:-)