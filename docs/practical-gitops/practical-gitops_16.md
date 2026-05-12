# 9. 安全与密钥管理

在本章中，我们将探讨与应用程序和基础设施安全相关的多个不同方面。我们将讨论如何使用 AWS Secrets Manager 管理数据库，以及如何将其直接注入到 Pod 中。然后，我们将研究保护 ALB 和限制 RDS 网络的几个小方面。之后，我们将探讨 Pod 如何向 AWS 进行身份验证并访问不同的资源。接着，我们将了解如何使用 AWS KMS 加密 EKS 节点的磁盘，以及如何在不同组织单元（OU）上实施服务控制策略（SCP），以防止开发人员启动昂贵的 EC2 资源。最后，我们将通过在 GitHub Actions 管道中添加一个名为 Checkov 的工具来结束本章，该工具将在每次拉取请求（PR）时持续发现安全问题。

## 9.1 代码更新

在深入代码之前，让我们首先确保已将第 9 章文件夹中的代码更新到 `pgitops` 目录中。为此，请按以下步骤操作：

- 首先将第 9 章文件夹的内容复制到 `pgitops` 文件夹中。
- 进入 `pgitops` 目录，然后检查哪些文件/文件夹正在更改。
- 我们只提交 `global` 和 `.github` 目录，因为我们需要更改反映在全局环境中。
- `infra` 文件夹中的更改可以提交，并且可以跳过 CI，因为本章我们将仅在开发环境中测试这些更改。

```
cmd> cp -a chapter9/. pgitops/
cmd> cd pgitops
cmd> git status
位于分支 main
您的分支与 'origin/main' 一致。
未暂存以备提交的变更：
（使用 "git add <文件>..." 更新要提交的内容）
（使用 "git restore <文件>..." 丢弃工作目录中的更改）
修改：   .github/workflows/global.yaml
修改：   .github/workflows/infra-prod.yaml
修改：   .github/workflows/infra-staging.yaml
修改：   README.md
修改：   global/README.md
修改：   global/organisations.tf
修改：   infra/README.md
修改：   infra/app.tf
修改：   infra/eks.tf
修改：   infra/modules/alb/iam_policy.json
修改：   infra/modules/alb/main.tf
修改：   infra/modules/alb/variables.tf
修改：   infra/modules/ekscluster/main.tf
修改：   infra/modules/ekscluster/variables.tf
修改：   infra/networking.tf
修改：   infra/rds.tf
修改：   infra/variables.tf
未跟踪的文件：
（使用 "git add <文件>..." 以包含要提交的内容）
global/data/deny_creating_users.json
global/data/ebs_rds_encryption_check.json
global/data/instance_type_limit.json
global/data/padma.pub.old
global/data/raadha.pub.old
global/data/region_lock.json
global/data/sita.pub.old
global/modules/awsorgpolicy/
global/scp.tf
global/terraform.auto.tfvars.old
infra/data/
infra/modules/awskms/
infra/modules/awssm/
infra/modules/csisecretsdriver/
infra/modules/irsa/
infra/terraform.auto.tfvars.old
没有添加任何变更到提交（使用 "git add" 和/或 "git commit -a"）
命令行输出 9-1
更新第 9 章代码
```

这些更改可以总结如下：

- 通过使用默认的 AWS KMS 密钥加密 EBS 来增强 EKS 的安全性
- 使用自定义的 AWS KMS 密钥加密存储在 EKS 中的密钥。
- 通过强制 HTTPS 重定向和丢弃无效标头来增强 AWS ALB 的安全性。
- 将 RDS 限制为私有子网而非整个 VPC。
- 安装 Secrets Store CSI（容器存储接口）驱动程序，该驱动程序直接从 AWS Secrets Manager 获取密钥，从而减少密钥在 K8s 文件中的暴露。
- 实施并理解 IRSA（用于服务账户的 IAM 角色），它从 AWS Secrets Manager 获取密钥。
- 在工作流程文件中，我们添加了一个新步骤，引入了名为 "Checkov" 的安全扫描工具（`www.checkov.io/`）。该工具扫描 Terraform 文件以查找已知的不良安全实践。
- 我们添加了多个服务控制策略（SCP）：
  - 锁定部署区域
  - 确保仅在预发布/生产环境中部署加密的 EBS 和 RDS
  - 禁用除身份账户之外的所有账户中的用户创建
  - 限制可以在开发组织单元（OU）中创建的实例类型

### 9.1.1 仅提交 Global

为了简单起见并确保提交 `global` 文件夹，让我们执行以下命令。

> **注意**  
> 提交消息后的 `--`（双连字符）表示我们希望仅提交特定目录，这正是这里的用例。

```
cmd> git add .
cmd> git commit -m '仅提交 global 和 .github' -- global .github
cmd> git push
命令行输出 9-2
仅提交 Global 文件夹中的更改
```

一旦我们执行 `git push`，可以观察到只有全局更改已经上线，如下所示。

![](img/524191_1_En_9_Fig1_HTML.png)

图 9-1  
Global 文件夹提交触发操作

至此，已创建以下项目：

- 之前描述的所有 SCP 已创建并现在处于运行状态。
- 我们包含 Checkov 的新 GitHub 工作流程现已运行。

### 9.1.2 提交 Infra

其他更改，即 `infra` 等，仍处于我们本地系统的暂存区，如下所示。我们也推送这些更改，但不触发 GitHub Actions，即在我们的提交消息中添加 `[skip ci]`。

```
cmd> git status
位于分支 main
您的分支与 'origin/main' 一致。
要提交的变更：
（使用 "git restore --staged <文件>..." 以取消暂存）
修改：   README.md
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
修改：   infra/rds.tf
新文件：   infra/terraform.auto.tfvars.old
修改：   infra/variables.tf
cmd> git commit -m '[skip ci] 提交 infra'
cmd> git push
命令行输出 9-3
跳过提交 infra 文件夹中的更改
```

## 9.2 增强 EKS 安全性

如前所述，AWS EKS 中的主节点或控制平面完全由 AWS 管理。因此，AWS 全权负责保持其高可用性和安全性。然而，数据平面组件（如 Kubernetes Secrets）和工作节点（本质上就是 EC2 实例）的安全性（如 EBS 加密、实施 IMDSv2 元数据等）需要由我们完成。在本节中，我们将了解如何完全通过 Terraform 来实现这一点。



### 9.2.1 加密 Kubernetes 机密信息

Kubernetes 安全的最佳实践之一是加密机密信息。我们需要使用加密密钥来加密这些机密信息。AWS KMS（密钥管理服务）是一项流行的服务，提供两种类型的密钥：

- **由 AWS 管理** – 此类密钥由 AWS 内部生成和管理，不收费。
- **由用户管理** – 此类密钥也由 AWS 生成，但由我们管理，需要收费。

回想一下，我们使用如下代码配置了 RDS 数据库，该代码位于 `pgitops/infra/rds.tf` 中。

```
File: pgitops/infra/rds.tf
39: module "pgsql" {
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
52:   storage_encrypted               = true
53:   db_name                         = var.db_name
54:   username                        = var.db_user_name
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
84: }
85:
Code Block 9-4
加密 PostgreSQL
```

**L52:** 通过设置 `storage_encrypted = true`，模块内部使用了默认的 AWS KMS 密钥来加密整个数据库。

然而，为了在 Kubernetes 中存储机密信息，我们使用了一个自定义的 AWS KMS 密钥，该密钥通过以下模块生成。

```
File: pgitops/infra/eks.tf
15: module "eks_kms" {
16:   source = "./modules/awskms"
17:
18:   environment             = var.environment
19:   description             = "KMS Key to encrypt secrets in the Cluster"
20:   kms_alias               = "eks2"
21:   deletion_window_in_days = 7
22:
23: }
Code Block 9-5
创建 KMS 密钥
```

**L20:** 此值在账户中应唯一，因为它作为密钥的标识符。

**L21:** KMS 密钥不会立即删除；因此，我们可以配置一个时间窗口，在此期间可以找回密钥，通常为 7 到 30 天。

然后，我们使用上述模块生成的密钥的 ARN（Amazon 资源名称），并将其传递给 EKS 模块，如下所示。

```
File: pgitops/infra/eks.tf
25: module "eks" {
26:   source = "./modules/ekscluster"
27:
28:   clustername     = module.clustername.cluster_name
29:   eks_version     = var.eks_version
30:   private_subnets = module.networking.private_subnets_id
31:   vpc_id          = module.networking.vpc_id
32:   environment     = var.environment
33:   kms_key_arn     = module.eks_kms.key_arn
34:   instance_types  = var.instance_types
35:
36: }
Code Block 9-6
将 KMS 密钥挂载到 EKS
```

**L33:** 引用来自 KMS 模块的 KMS 密钥 ARN。

我们深入模块内部，看看这个值具体是如何传递的。

```
File: pgitops/infra/modules/ekscluster/main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
19:
20:   cluster_encryption_config = [{
21:     provide     r_key_arn = var.kms_key_arn
22:     resources        = ["secrets"]
23:   }]
24:
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
Code Block 9-7
使用 AWS KMS 密钥加密所有 Kubernetes 机密信息
```

**L21:** 提供 KMS 密钥 ARN 的引用，该 ARN 将用于加密数据。

**L22:** 配置需要加密的 Kubernetes 资源；目前仅支持 `"secrets"`。

### 9.2.2 加密 EKS 的 EBS

EBS 是挂载到 EC2 实例的存储设备，大多数合规框架要求对其进行加密。这可以通过两种方式实现：使用自定义生成的密钥，或使用 AWS 提供的密钥。自定义生成的密钥会产生费用，并且需要额外的权限。因此，为了简化操作，我通过简单地将 `kms_key_id` 变量初始化为空，来使用 AWS 提供的密钥。

使用 EKS 模块中的以下代码块，我们可以配置 EBS 设备。

```
File: pgitops/infra/modules/ekscluster/main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
66:     block_device_mappings = {
67:       xvda = {
68:         device_name = "/dev/xvda"
69:         ebs = {
70:           volume_size           = 75
71:           volume_type           = "gp3"
72:           iops                  = 3000
73:           throughput            = 150
74:           encrypted             = true
75:           kms_key_id            = ""
76:           delete_on_termination = true
77:         }
78:       }
79:     }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
Code Block 9-8
加密 EBS 块卷
```

### 9.2.3 增强 EC2 元数据安全性

AWS 提供了一个内部功能，EC2 实例可以通过该功能安全地获取权限，以代表用户/账户执行操作。获取此权限/许可的方法是：首先通过向 `http://169.254.169.254/latest/meta-data/iam/security-credentials/role-name` 端点执行 GET 请求来获取 IAM 角色。这将提供一个 IAM 角色名称，然后使用该角色来承担与之关联的权限。

这种方法一直运行良好，直到有人发现，利用 SSRF（服务端请求伪造），恶意攻击者可以伪造这个 GET 请求。也就是说，如果某个 Web 应用程序容易受到 SSRF 漏洞的攻击，攻击者就有可能获取到临时的 IAM 角色权限，从而访问你的 AWS 环境。更多关于此攻击的信息，可以阅读：`https://blog.appsecco.com/getting-started-with-version-2-of-aws-ec2-instance-metadata-service-imdsv2-2ad03a1f3650`。

IMDSv1 服务被攻击者大量滥用，用于发起 SSRF 攻击，因此 AWS 发布了 IMDSv2 来修复这个问题。

以下代码块可用于设置 IMDSv2（实例元数据服务）配置，这也是一项重要的安全要求。

```
File: infra/modules/ekscluster/main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
81:     metadata_options = {
82:       http_endpoint               = "enabled"
83:       http_tokens                 = "required"
84:       http_put_response_hop_limit = 2
85:       instance_metadata_tags      = "disabled"
86:     }
87:   }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
Code Block 9-9
配置所有 EC2 元数据选项以启用 IMDSv2
```

因此，IMDSv2 通过确保在调用 IMDS 端点时必须传递特定的标头来避免此问题。

关于该攻击以及 IMDSv2 的更多信息，请参考此链接：`https://blog.appsecco.com/getting-started-with-version-2-of-aws-ec2-instance-metadata-service-imdsv2-2ad03a1f3650`。



## 9.3 增强 AWS ALB 安全性

任何到达我们应用程序的流量首先都需要经过负载均衡器，因此，确保负载均衡器遵循某些安全最佳实践非常重要。在本章中，我们将了解如何执行强制 HTTPS 重定向以及丢弃无效的标头值，以应对特定的应用程序攻击。在下一章中，我们将了解如何将 AWS ALB 日志存储在 S3 存储桶中。

允许网站通过 HTTP（即 80 端口）提供服务，会使其容易遭受中间人攻击，攻击者可以读取和篡改请求中的数据。因此，通常建议将 HTTP 端口重定向到 HTTPS，这可以通过在 Ingress 资源配置以下注解来实现，如下所示。

```
File: pgitops/infra/app.tf
233:     annotations = {
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
238: "alb.ingress.kubernetes.io/listen-ports" = "[{\"HTTP\": 80}, {\"HTTPS\":443}]"
239: "alb.ingress.kubernetes.io/actions.ssl-redirect" = "{\"Type\": \"redirect\", \"RedirectConfig\": { \"Protocol\": \"HTTPS\", \"Port\": \"443\", \"StatusCode\": \"HTTP_301\"}}"
240: "alb.ingress.kubernetes.io/load-balancer-attributes" = "routing.http.drop_invalid_header_fields.enabled=true"
241:     }
242:   }
243:   spec {
244:     rule {
245:       host = local.url
246:       http {
247:         path {
248:           backend {
249:             service {
250:               name = "ssl-redirect"
251:               port {
252:                 name = "use-annotation"
253:               }
254:             }
255:           }
256:           path = "/*"
257:         }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
274: }
代码块 9-10
保护 ALB 免受格式错误的 HTTP 标头和 HTTPS 重定向的影响
```

**L238：** 声明 Ingress，在将要创建的 AWS 负载均衡器上打开两个监听端口。

**L239：** 在此处声明注解，配置重定向逻辑以及需要使用的 HTTP 重定向代码，即 301。

**L247–257：** 根路径 `/` 上 HTTPS 重定向的实现逻辑。

**L240：** 配置禁用无效标头字段非常重要，因为它有助于使没有正确 HTTP 标头的请求失效。这有助于缓解一类名为 HTTP 请求走私的应用程序漏洞，该漏洞利用了负载均衡器及其服务在接收 `content-length` 与 `transfer-encoding` 标头时的不同步问题。

有关此攻击的更多信息，请参阅 [`https://portswigger.net/research/request-smuggling`](https://portswigger.net/research/request-smuggling)。

## 9.4 限制 RDS 暴露

目前，我们的 RDS 服务暴露给了整个 VPC，因为所定义的安全组包含了整个 `10.0.0.0/16` CIDR 地址。现在通过限制安全组，只允许从私有子网访问 RDS 服务器的 5432 端口来解决此问题，如下所示。

```
File: pgitops/infra/networking.tf
53: module "pgsql_sg_ingress" {
54:   source = "./modules/securitygroup"
55:
56:   sg_name        = "pgsql_sg_ingress"
57:   sg_description = "Allow Port 5432 from within the Private Subnet"
58:   environment    = var.environment
59:   vpc_id         = module.networking.vpc_id
60:   type           = "ingress"
61:   from_port      = 5432
62:   to_port        = 5432
63:   protocol       = "tcp"
64:   cidr_blocks    = var.private_subnets_cidr
65:
66:   depends_on = [module.networking]
67: }
代码块 9-11
限制从私有子网访问 AWS RDS
```

**L64：** 此前范围是整个 VPC，现在缩小到仅部署了我们应用程序的私有子网。因此，只有部署在此私有网络中的服务才能访问 5432 端口上的 RDS 数据库。

## 9.5 机密信息暴露

目前，在我们的应用程序中，最敏感的信息是数据库密码。让我们找出可能泄露此密码或以明文形式显示此密码的位置。

### 9.5.1 Terraform 状态

如果我们简单地在 Terraform 状态中搜索字符串 `password`，它会揭示多个可能找到数据库密码字符串的不同位置。

```
cmd> grep "password" terraform.tfstate
"module.pgsql.random_password.master_password",
"module.ssmr-db-password.data.aws_ssm_parameter.parameter",
"module.ssmw-db-password.aws_ssm_parameter.ssm_parameter"
"module.pgsql.random_password.master_password",
"module.ssmr-db-password.data.aws_ssm_parameter.parameter",
"module.ssmw-db-password.aws_ssm_parameter.ssm_parameter"
"repository_password": null,
"type": "random_password",
"name": "master_password",
"password": "EvlNUope03cXdIlG",
"value": "password"
CLI 输出 9-12
在 terraform 状态中搜索密码字符串
```

如果我们现在在 Terraform 状态中搜索密码字符串的值，我们就能更清楚地了解密码以明文形式存储的位置数量，总共五个位置，如下所示。

```
cmd> grep "EvlNUope03cXdIlG" terraform.tfstate
"value": "EvlNUope03cXdIlG",
"result": "EvlNUope03cXdIlG",
"password": "EvlNUope03cXdIlG",
"value": "EvlNUope03cXdIlG",
"value": "EvlNUope03cXdIlG",
CLI 输出 9-13
反向查找密码字符串以了解出现次数
```

因此，限制只有少数选定人员才能访问 Terraform 状态至关重要。

### 9.5.2 Kubernetes 部署描述

在上一章中，我们实现了对能够读取 Secrets 的 Kubernetes 组的限制。除了管理员之外，没有其他组有权访问 Kubernetes Secrets。然而，由于我们的 Secrets 作为环境变量嵌入在 Kubernetes 部署中（如下文代码中的 **L70–73** 行所示），所有拥有查看部署配置只读权限的组都可以轻松读取明文的数据库密码。我们将在下一节中解决此暴露问题。

```
File: pgitops/infra/app.tf
50:       spec {
51:         container {
52:           image = "salecharohit/practicalgitops"
53:           name  = var.org_name
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
66:           env {
67:             name  = "DB_USERNAME"
68:             value = var.db_user_name
69:           }
70:           env {
71:             name  = "DB_PASSWORD"
72:             value = module.ssmr-db-password.ssm-value
73:           }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-14
Kubernetes 部署描述中的密码
```

## 9.6 AWS Secrets Manager

为了解决数据库密码以明文形式存储在部署描述中的问题，我们需要使用适用于 AWS 的 Secrets Store CSI 驱动程序，更多详细信息可在此处找到：[`https://github.com/aws/secrets-store-csi-driver-provider-aws`](https://github.com/aws/secrets-store-csi-driver-provider-aws)。

### 9.6.1 机密信息管理设计

在探索新设计之前，让我们先了解旧的设计。

#### 当前方案

![](img/524191_1_En_9_Fig2_HTML.jpg)

图 9-2

AWS RDS 机密信息存储 - 当前方案

1.  Terraform 生成一个随机密码并将其存储在数据库中。

2.  一旦 RDS 设置完成，它会将密码作为 SecureString 写入 AWS SSM。

3.  Terraform 随后从 AWS SSM 读取密码。

4.  然后将其作为环境变量写入部署清单文件。

因此，当运行 `terraform apply` 时，数据库密钥被嵌入到 Terraform Kubernetes 清单文件中。



#### 新解决方案

![](img/524191_1_En_9_Fig3_HTML.jpg)

**图 9-3** – AWS RDS 密钥存储 – 新解决方案

1. `Terraform` 生成一个随机密码并将其存储在数据库中。
2. 一旦 RDS 设置完毕，它会将密码写入 `AWS Secrets Manager`。
3. `Terraform` 构建 Kubernetes 清单文件，其中包含用于在 `AWS Secrets Manager` 中存储密码的密钥名称，例如 `db_password`。
4. 成功部署 Secrets Store CSI 驱动后，它将通过传入的密钥名称（即 `db_password`）从 `AWS Secrets Manager` 读取密码字符串，并创建一个 Kubernetes Secrets 卷对象。

在此设计中，我们不依赖 `Terraform` 构建部署的清单描述文件来注入机密。相反，我们使用 Secrets Store CSI 驱动从 `AWS Secrets Manager` 拉取机密，并在部署开始执行之前将其提供给部署。

**注意**  
我使用 `AWS Secrets Manager` 替代 `AWS SSM`，仅是为了探索一项新服务。Secrets Store CSI 驱动同样支持 `AWS SSM`。



### 9.6.2 Secrets Store CSI 驱动

那么 Secrets Store CSI 驱动究竟是如何工作的呢？我们通过下图来理解。

![](img/524191_1_En_9_Fig4_HTML.jpg)

**图 9-4:** 展示 Secrets Store CSI 驱动工作原理的图示

1. Secrets Store CSI 驱动是一个部署配置，它会从指定路径和位置（例如 `db_password`）的 AWS Secrets Manager 中读取密钥。
2. 读取到值后，它会将其作为一个名为 `db-password-secret` 的客体写入密钥挂载卷中。
3. 应用部署会从密钥卷中读取 `db-password-secret` 客体，并获取数据库密码，该密码将作为环境变量存储。但这次，由于是从挂载卷读取数据，因此在部署描述符中不会以明文形式显示。当我们运行整个应用时，将实际操作验证这一点。
4. 然后，部署使用该密码连接到 RDS 数据库。

现在，让我们看看如何在 Terraform 中实现整个过程，如下所示。我们首先看看我是如何定义 AWS Secrets Manager 的。

```
File: pgitops/infra/rds.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
86: # Write the DB random password in AWS Secrets Manager
87: module "awssm-db-password" {
88:   source = "./modules/awssm"
89:
90:   parameter_name          = var.db_pwd_parameter_name
91:   secret_value            = module.pgsql.db_instance_password
92:   description             = "DB Password"
93:   environment             = var.environment
94:   deletion_window_in_days = 0
95:
96:   depends_on = [module.pgsql]
97: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-15: 定义 AWS Secrets Manager
```

**第 87–97 行：** 我们正在定义模块 `awssm` 或 AWS Secrets Manager，它从数据库模块的**第 91 行**检索数据库密码的值。特别注意**第 90 行**，我们在其中定义了参数名称，该值将作为全局变量存储，稍后我们会在不同的模块/文件中使用该变量。

**第 94 行：** 与 AWS KMS 类似，密钥删除可以推迟到特定时间段；但是，对于本书，我将其定义为 0 天，因为如果设置较长时间，在销毁资源时会产生问题。例如，如果我将其设置为 7 天，那么该特定资源值在 7 天内无法删除，而我们的 Terraform 在销毁时会报错。

现在，让我们来看看如何安装 Secrets Store CSI 驱动。

```
File: pgitops/infra/app.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
15: data "kubectl_file_documents" "csi_secrets" {
16:   content = file("modules/csisecretsdriver/aws-secrets-csi.yaml")
17: }
18:
19: # Install the CSI Secrets Driver with Secrets Sync Enabled
20: module "csi-secrets-driver" {
21:
22:   source = "./modules/csisecretsdriver"
23:
24:   count_files         = length(data.kubectl_file_documents.csi_secrets.documents)
25:   csi_secrets_version = "1.1.2"
26:   k8s_path            = "modules/csisecretsdriver/aws-secrets-csi.yaml"
27:   namespace           = kubernetes_namespace_v1.app.metadata.0.name
28:
29:   depends_on = [module.eks, resource.kubernetes_namespace_v1.app]
30:
31: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-16: 安装 CSI Secrets 驱动
```

**第 15–17 行：** 如前所述，我们使用 kubectl 提供程序，它有助于应用 YAML 格式的 Kubernetes 清单文件。如果我们有一个包含单个资源定义的清单文件，我们总是可以在 Terraform 代码本身中声明它；但是，如果有多个资源用 `---`（三个连字符）分隔，我们需要首先计算资源的数量并将其提供给 kubectl 提供程序，这正是我们在这里所做的，并在**第 24 行**传递了这个值。

**第 20–31 行：** 在这里，我们将安装 Secrets Store CSI 驱动的整个过程封装到一个模块中，因为它需要先使用 helm 安装驱动，然后单独部署一个 DaemonSet（在 `pgitops/*modules/csisecretsdriver/aws-secrets-csi.yaml` 中定义），并使用 kubectl 提供程序安装。

接下来，让我们讨论一个除 CSI 驱动和 DaemonSet 之外需要创建的自定义资源，如下所示。

```
File: pgitops/infra/app.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
69: resource "kubectl_manifest" "secrets" {
70:   yaml_body = <<YAML
71: apiVersion: secrets-store.csi.x-k8s.io/v1alpha1
72: kind: SecretProviderClass
73: metadata:
74:   name: aws-secret-application
75:   namespace: ${var.org_name}
76: spec:
77:   provider: aws
78:   secretObjects:
79:     - secretName: db-password-secret
80:       type: Opaque
81:       data:
82:         - objectName: ${var.db_pwd_parameter_name}
83:           key: db_password
84:   parameters:
85:     objects: |
86:       - objectName: ${var.db_pwd_parameter_name}
87:         objectType: "secretsmanager"
88: YAML
89:
90:   depends_on = [module.pgsql,
91:     module.csi-secrets-driver,
92:     resource.kubernetes_namespace_v1.app
93:   ]
94:
95: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-17: 部署 Kubernetes Secrets 自定义资源定义
```

**第 69–70 行：** 我们声明一个需要处理的原始 YAML 主体，其中术语 `YAML` 遵循 HEREDOC 语法，在**第 88 行**结束。

**第 71–72 行：** 我们为 Kubernetes 定义自定义资源和支持该资源的 API。

**第 74–75 行：** 为资源命名（在部署中挂载卷时会引用它），并将其作用域限定为我们整个代码中使用的同一个命名空间，即 "gitops"。

**第 78–83 行：** 在这里，我们声明将创建的 secrets 客体，其名称是在**第 79 行**定义的 `db-password-secret`，将在部署中被引用。

**第 81–83 行：** 定义数据，即密钥的键值对，其中键由我们定义为 `db_password`，这与 AWS Secrets Manager 中的定义方式相同。

**第 84–87 行：** 在这里，我们需要提供在 AWS Secrets Manager 中存储值所使用的键的精确引用，如前所述，它被定义为一个全局变量，以免出错。

**第 90–93 行：** 注意这里的依赖关系，特别是 CSI Secrets 驱动。如果 Terraform 在 CSI 驱动设置完成之前尝试执行此代码，**第 72 行**定义的自定义资源将会报错。

从前面的代码中，需要注意以下定义，它们将在部署文件中被引用，我们接下来将探讨：

- `aws-secret-application` – 定义为 `SecretProviderClass` 的自定义资源的名称
- `db-password-secret` – 将由该 Secret Provider 类创建的 Kubernetes Secret 资源的名称
- `db_password` – 用于标识密钥的键的名称

现在，让我们看看包含添加密钥相关部分的部署描述符文件。

```
File: pgitops/infra/app.tf
099: resource "kubernetes_deployment_v1" "app" {
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
144:           env {
145:             name = "DB_PASSWORD"
146:             value_from {
147:               secret_key_ref {
148:                 name = "db-password-secret"
149:                 key  = "db_password"
150:               }
151:             }
152:           }
153:
154:           volume_mount {
155:             name       = "db-password-vol"
156:             mount_path = "/mnt/secrets-store"
157:             read_only  = true
158:           }
159:
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
186:         volume {
187:           name = "db-password-vol"
188:           csi {
189:             driver    = "secrets-store.csi.k8s.io"
190:             read_only = true
191:             volume_attributes = {
192:               "secretProviderClass" = "aws-secret-application"
193:             }
194:           }
195:         }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
200:   }
代码块 9-18: 用于添加密钥的 Kubernetes 部署描述符文件
```

**第 154–158 行：** 定义卷挂载 `db-password-vol`，并从路径 `/mnt/secrets-store` 加载数据，Secrets Store DaemonSet 在此路径以 Secret 资源的形式存储所有数据。

**第 186–195 行：** 将卷 `db-password-vol` 声明为 CSI 驱动，并引用我们之前看到的自定义资源定义 `aws-secret-application`。

**第 144–152 行：** 环境变量声明，用于填充 `DB_PASSWORD`。`DB_PASSWORD` 的值将从卷挂载中填充，并使用密钥资源的名称 `db-password-secret` 以及该资源中需要获取值的键 `db_password` 来检索。

**提示**

Secrets Store CSI 驱动方法的一个替代方案是 AWS Secret Sidecar Injector，它遵循边车模式，并作为边车 Pod 与应用 Pod 一起部署（[`https://github.com/aws-samples/aws-secret-sidecar-injector`](https://github.com/aws-samples/aws-secret-sidecar-injector)）。



## IRSA

### 背景

在上一章中，我们了解了 EKS 中实现的两种不同的认证/授权机制，本章将讨论第三种类型。在 AWS 中，默认情况下，任何类型的认证都通过访问密钥完成，授权则通过 IAM 角色/组及其分配权限来实现。然而，还有另一种方式，即通过与其他身份提供商建立信任关系，将认证决策委托给该提供商。

目前，AWS 支持两种这样的身份提供商，即 OIDC（OpenID Connect）和 SAML（安全断言标记语言），它们是两种不同的认证协议。通过设置 OIDC/SAML IdP（身份提供商），我们可以向这些 IdP 进行认证，然后使用认证令牌访问任何 AWS 服务。在设置 EKS 集群时，我们正是通过设置这个 OIDC 端点来建立信任关系的。

在 Kubernetes 中，如果 Pod 需要访问任何资源，它需要拥有服务账户中定义的正确权限。一个*默认*的服务账户始终与每个 Kubernetes 资源（Pod、Deployment、DaemonSet 等）相关联，它始终可用于向 Kube API 服务器进行认证。

那么现在的问题是，运行在 AWS EKS 中的 Pod 如何访问 AWS 服务？

这正是 IRSA（服务账户的 IAM 角色）发挥作用的地方。它是一种针对 EKS Pod 的认证/授权架构，通过将 IAM 角色分配给将挂载到 Pod 上的服务账户令牌，使 Pod 能够访问 AWS 服务。

### 内部工作原理

![](img/524191_1_En_9_Fig5_HTML.jpg)

**图 9-5** 展示 IRSA 内部工作原理的示意图

- AWS IAM 与 OIDC 身份提供商之间建立了信任关系。
- Kubernetes 服务账户通过注解添加上 IAM 角色的 ARN，然后将其传递给 OIDC IdP，后者验证 IAM 角色并提供认证令牌。
- 此认证令牌随后传递给 Pod 需要消费的 AWS 服务。

创建完整的 IRSA 架构包含两部分：一个绑定到 IAM 权限策略的 IAM 代入角色，以及一个将 IAM 角色 ARN 添加为注解的 Kubernetes 服务账户。让我们看看如何在 Terraform 中实现这一点。

### IAM 权限策略

为了让我们的 Pod 能够从 AWS Secrets Manager 访问密钥，我们需要以下权限策略，其中我们还限制了已创建密钥的 ARN。这确保该 Pod 只能访问**第 11 行**策略文档中明确定义的密钥，而无法访问其他任何密钥。

```
File: pgitops/infra/data/secrets.json
01: {
02:     "Version": "2012-10-17",
03:     "Statement": [
04:         {
05:             "Sid": "SecretsManagerReadOnly",
06:             "Effect": "Allow",
07:             "Action": [
08:                 "secretsmanager:GetSecretValue",
09:                 "secretsmanager:DescribeSecret"
10:             ],
11:             "Resource": "${db_password_arn}"
12:         }
13:     ]
14: }
XXXXXXXXXXXXXXX------省略部分内容-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-19
从 AWS Secrets Manager 读取密钥的 IAM 权限策略
```

需要使用如下所示的资源定义来创建 IAM 权限策略，其中我们将前面的策略作为模板，并将数据库密钥 ARN 提供给该策略。

```
File: pgitops/infra/app.tf
35: resource "aws_iam_policy" "secrets_policy" {
36:   name = "secrets_policy"
37:   path = "/"
38:   policy = templatefile("./data/secrets.json", {
39:     db_password_arn = module.awssm-db-password.arn
40:   })
41: }
代码块 9-20
创建策略资源
```

以下模块用于将 IAM 权限绑定到 IAM 角色，并将此 IAM 角色的 ARN 作为输出提供，该 ARN 需要在 Kubernetes 服务账户资源上进行注解。

```
File: pgitops/infra/app.tf
XXXXXXXXXXXXXXX------省略部分内容-------XXXXXXXXXXXXXXXXXXXXX
43: module "irsa_aws_secrets" {
44:   source = "./modules/irsa"
45:
46:   oidc_url         = module.eks.cluster_oidc_issuer_url
47:   oidc_arn         = module.eks.oidc_provider_arn
48:   k8s_sa_namespace = kubernetes_namespace_v1.app.metadata.0.name
49:   k8s_irsa_name    = "irsa-aws-secrets"
50:   policy_arn       = resource.aws_iam_policy.secrets_policy.arn
51:
52:   depends_on = [module.eks, resource.kubernetes_namespace_v1.app]
53: }
XXXXXXXXXXXXXXX------省略部分内容-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-21
创建 IRSA 角色
```

让我们深入分析这个模块，以更好地理解 IAM 角色是如何创建的。

```
File: infra/modules/irsa/main.tf
02: data "aws_iam_policy_document" "default" {
03:   statement {
04:     actions = ["sts:AssumeRoleWithWebIdentity"]
05:     effect  = "Allow"
06:
07:     condition {
08:       test     = "StringEquals"
09:       variable = "${replace(var.oidc_url, "https://", "")}:sub"
10:       values   = ["system:serviceaccount:${var.k8s_sa_namespace}:${var.k8s_irsa_name}"]
11:     }
12:
13:     principals {
14:       identifiers = [var.oidc_arn]
15:       type        = "Federated"
16:     }
17:   }
18: }
19:
20: resource "aws_iam_role" "default" {
21:   name               = var.k8s_irsa_name
22:   path               = "/"
23:   assume_role_policy = data.aws_iam_policy_document.default.json
24: }
25:
26: resource "aws_iam_role_policy_attachment" "default" {
27:   role       = aws_iam_role.default.name
28:   policy_arn = var.policy_arn
29: }
代码块 9-22
在 Terraform 中实现 IRSA
```

**第 02–18 行：** 为 Web 身份提供商定义代入角色策略，该提供商实际上就是我们的 OIDC URL。其基本含义是，允许 Kubernetes 服务账户通过向 OIDC URL 进行认证来代入 Web 身份，以便访问后续将附加权限的 AWS 服务。

**第 20–24 行：** 使用特定名称创建 IAM 角色，并应用代入角色策略。

**第 26–29 行：** 特定服务账户和 IAM 角色所允许的实际权限。

最后，让我们来看拼图的最后一部分，即 Kubernetes 服务账户的创建及其与部署 Pod 的关联。

```
File: pgitops/infra/app.tf
55: resource "kubernetes_service_account" "irsa_aws_secrets" {
56:   metadata {
57:     name      = module.irsa_aws_secrets.role_name
58:     namespace = kubernetes_namespace_v1.app.metadata.0.name
59:     annotations = {
60:       "eks.amazonaws.com/role-arn" = module.irsa_aws_secrets.role_arn
61:     }
62:   }
63:   automount_service_account_token = true
64:   depends_on                      = [module.eks, resource.kubernetes_namespace_v1.app]
65: }
099: resource "kubernetes_deployment_v1" "app" {
100:   metadata {
101:     name      = var.org_name
102:     namespace = kubernetes_namespace_v1.app.metadata.0.name
XXXXXXXXXXXXXXX------省略部分内容-------XXXXXXXXXXXXXXXXXXXXX
197:         service_account_name = resource.kubernetes_service_account.irsa_aws_secrets.metadata[0].name
198:       }
代码块 9-23
创建 Kubernetes 服务账户并附加到 Kubernetes 部署中
```

**第 55–65 行：** 定义 Kubernetes 服务账户，其名称与其将要消费的 IAM 角色名称相同，并且部署在相同的命名空间中。

**第 59–61 行：** 这是关键要素，我们需要在此指定该服务账户将代入的 IAM 角色的 ARN。

**第 197 行：** 必须将这样创建的服务账户传递给部署 Pod，以便它能够读取令牌，向 OIDC IdP 进行认证，然后访问 AWS Secrets Manager。

**提示**  
建议你执行命令 `kubectl get sa -n gitops -o yaml` 来查看已创建的服务账户以及注解的 IAM 角色 ARN。



## 9.8 Checkov 扫描

开发者编写的代码必须经过安全漏洞扫描，这一点至关重要。然而，对 Terraform 代码的扫描与各种工具所采用的常规代码扫描略有不同，因为 Terraform 是一种声明式语言。

另一个挑战是，由于开发者会频繁推送更改，让单个人手动扫描每一次更改几乎是不可能的。

名为 `Checkov` 的工具解决了这两个问题，它是一款非常流行且功能强大的工具，用于扫描 Terraform 代码中的安全不良实践。此外，该工具的作者还创建了一个 GitHub Action 模板，有助于自动扫描每次更改。

以下代码展示了将 `Checkov` 集成到为预发布/生产环境和全局环境配置的 GitHub Action 工作流中。（此处仅展示了预发布环境，但同样适用于全局/生产环境）。

```
文件: pgitops/.github/workflows/staging.yaml
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
46:       - name: 运行 Checkov 操作
47:         id: checkov
48:         uses: bridgecrewio/checkov-action@master
49:         if: github.event_name == 'pull_request'
50:         with:
51:           directory: global/
52:           quiet: true
53:           soft_fail: true
54:           framework: terraform
55:           output_format: cli
56:         continue-on-error: true
代码块 9-24
在 GitHub Actions 中添加 Checkov 扫描
```

`L46–48：` 声明 `Checkov` GitHub Action 名称。

`L49：` 仅在 Pull Request 上执行该操作。

`L51：` 定义需要执行 `Checkov` 操作的文件夹名称。它将扫描指定文件夹中的所有 `*.tf` 文件。

`L52：` 仅显示失败的结果。

`L53：` 一项非常重要的配置。如果设置为 true，它将会导致 GitHub Actions 流水线失败，并停止构建/terraform 执行。

以下代码用于在 PR 消息中展示 `Checkov` 扫描的输出。

```
文件: .github/workflows/infra-staging.yaml
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
58:       - name: Checkov 结果
59:         uses: actions/github-script@v6
60:         if: github.event_name == 'pull_request'
61:         env:
62:           CHECKOV: "checkov\n${{ env.CHECKOV_RESULTS }}"
63:         with:
64:           github-token: ${{ secrets.GITHUB_TOKEN }}
65:           script: |
66:             const output = `## Checkov 结果
67:             显示 Checkov 结果
68:             ${process.env.CHECKOV}
69:             
70:             *推送者: @${{ github.actor }}, 操作: \`${{ github.event_name }}\`*`;
71:             github.rest.issues.createComment ({
72:               issue_number: context.issue.number,
73:               owner: context.repo.owner,
74:               repo: context.repo.repo,
75:               body: output
76:             })
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-25
在 PR 中输出 Checkov 结果
```

### 9.8.1 Checkov 实战

让我们执行基础设施工作流，以更好地理解 `Checkov` 如何在 GitHub Actions 流水线中工作，并观察结果。

为此，我们首先需要对代码做一些小修改，然后创建一个分支。接着，向预发布分支发起一个 PR 来观察 `Checkov` 的实际运行。我们实际上不会在预发布环境中运行代码，因为只需要看到 PR 执行所有检查。

为此，我将修改 `pgitops/infra/terraform.auto.tfvars` 文件中 `instance_types` 的值，从 `t3.medium` 改为 `t3.xlarge`，以及从 `t3.small` 改为 `t3.large`，如下所示。

```
文件: pgitops/infra/terraform.auto.tfvars
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
37: instance_types = ["t3.xlarge","t3.large"]
代码块 9-26
测试 Checkov
```

现在，让我们创建一个特性分支并推送该分支。

```
cmd> git status
位于分支 main
您的分支与 'origin/main' 一致。
未暂存以备提交的变更：
  （使用 "git add <文件>..." 更新要提交的内容）
  （使用 "git restore <文件>..." 丢弃工作目录中的更改）
        修改:   infra/terraform.auto.tfvars
未添加任何变更到提交（使用 "git add" 和/或 "git commit -a"）
cmd> git checkout -b checkov
切换到一个新分支 'checkov'
cmd(checkov)> git add .
cmd(checkov)> git commit -m "修改实例类型"
[checkov 462cfcc] 修改实例类型
 1 个文件已更改，1 次插入(+)，1 次删除(-)
cmd(checkov)> git push origin checkov
CLI 输出 9-27
启动 Checkov 操作
```

接下来，让我们向预发布环境创建一个 PR，如下所示。

![图 9-6](img/524191_1_En_9_Fig6_HTML.jpg)

图 9-6 执行 Checkov 的 PR

一旦 PR 创建完成，我们可以看到工作流已启动，如下所示。

![图 9-7](img/524191_1_En_9_Fig7_HTML.png)

图 9-7 在 PR 中执行的 Checkov

操作执行完成后，我们应该能够看到 `Checkov` 的结果，如下所示。

![图 9-8](img/524191_1_En_9_Fig8_HTML.jpg)

图 9-8 正在输出的 Checkov 结果

另一个失败的合规检查如下所示。

![图 9-9](img/524191_1_En_9_Fig9_HTML.jpg)

图 9-9 另一个失败的合规检查

通过这种方式，我们可以在 PR 消息中审查开发者推送的 Terraform 代码，为其设置防护栏。

**注意**

正如我之前所说，本章和下一章我们只会在开发环境中工作，因此我不会在这里合并 PR。



## 服务控制策略

AWS Organizations 不仅有助于统一管理和计费所有子账户/组织单元（OU），还能在账户/OU 层面战略性地限制某些操作。**服务控制策略（SCP）** 是一种可在账户/OU 层面应用的策略，用于限制或控制 AWS 资源的使用。

例如，如果我们希望禁止用户创建类似 `t3.xlarge` 等可能消耗大量资金的 EC2 实例，可以在账户/OU 层面强制执行这一限制，稍后我们将通过示例演示具体操作。

因此，SCP 有助于通过 AWS Organizations 集中实施合规性。以下代码用于通过 Terraform 初始化 SCP。

```
File: pgitops/global/organisations.tf
02: resource "aws_organizations_organization" "root" {
03:
04:   enabled_policy_types = [
05:     "SERVICE_CONTROL_POLICY",
06:     "TAG_POLICY"
07:   ]
08:
09:   feature_set = "ALL"
10:
11: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-28
实例化服务控制策略
```

**L04–07：** 在 AWS 根组织初始化服务控制策略和标签策略。

SCP 强制执行资源级合规性，而标签策略则有助于对资源强制执行正确的标签。

我在 `pgitios/global/scp.tf` 文件中编写了四个不同的 SCP。我们来看一下这里的 `InstanceTypeLimitSCP`，它限制了可以在预发布和开发环境中启动的实例类型。

```
File: pgitops/global/scp.tf
12: module "instance_type_limit_scp" {
13:   source = "./modules/awsorgpolicy"
14:
15:   policy_name = "InstanceTypeLimitSCP"
16:   description = "Restrict EC2 and DB instance types for dev/staging environments"
17:   policy_file = "data/instance_type_limit.json"
18:
19:   account_ids = [module.staging_account.id, aws_organizations_organizational_unit.development.id]
20:
21:   depends_on = [resource.aws_organizations_organization.root]
22:
23: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 9-29
创建实例类型 SCP
```

**L12–13：** 定义并加载模块，该模块将创建 SCP。

**L15–16：** 命名并描述 SCP。描述 SCP 非常重要，因为它有助于构建上下文。

**L17：** 实际的 JSON 策略文档，将强制执行限制。它遵循标准的 IAM 策略文档结构，稍后我们将看到。

**L19：** 需要应用此 SCP 的账户/OU ID。

我们来看看为强制执行 EC2 实例类型而编码的实际策略。

```
File: pgitops/global/data/instance_type_limit.json
01: {
02:     "Version": "2012-10-17",
03:     "Statement": [
04:         {
05:             "Sid": "LimitEC2Instances",
06:             "Effect": "Deny",
07:             "Action": [
08:                 "ec2:*"
09:             ],
10:             "Resource": "*",
11:             "Condition": {
12:                 "ForAnyValue:StringNotLike": {
13:                     "ec2:InstanceType": [
14:                         "*.micro",
15:                         "*.medium",
16:                         "*.small",
17:                         "*.nano"
18:                     ]
19:                 }
20:             }
21:         },
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
39:     ]
40: }
代码块 9-30
限制实例类型的实际策略
```

**L01–03：** IAM 策略的标准定义。

**L04–09：** 声明策略名称、效果以及需要执行效果的操作。

**L10–18：** 将此策略应用于所有不满足 EC2 实例类型为 `micro`、`medium`、`nano` 或 `small` 条件的资源。

因此，该策略规定：“如果实例类型不符合 `micro`、`nano`、`small` 或 `medium` 标准，则拒绝任何 EC2 操作。”

类似地，还定义了另外三个策略，如下所示。

**表 9-1** 所有已配置的 SCP

| 策略名称 | 账户 | 描述 |
| --- | --- | --- |
| `DenyUserCreationSCP` | 除 Identity 外的所有账户 | 拒绝在所有账户（Identity 除外）中创建用户。 |
| `RegionLockSCP` | 根账户 | 将 AWS 服务和区域限制为特定值，即 `us-east-1`、`us-east-2`、`us-west-1` 和 `us-west-2`。 |
| `EBSRDSEncryptionSCP` | 生产账户 | 对生产账户的 EBS 块设备和 RDS 存储强制执行加密。 |

### SCP 实战

现在我们已经了解了什么是 SCP，接下来学习它的实际工作原理。

**注意：** 我们的 SCP 已经开始运行，因为我们在本章开头已经对 global 文件夹进行了提交。

为此，我们将首先合并 `checkov` 分支和 `main` 分支之间的更改，因为前面的部分中 PR 请求尚未合并。

```
cmd(checkov)> git checkout main
已切换到分支 'main'
您的分支与 'origin/main' 一致。
cmd> git merge checkov
正在更新 ffefeb3..6824a6b
快进
infra/terraform.auto.tfvars          |  2 +-
1 个文件已更改，2 处插入，2 处删除
CLI 输出 9-31
合并 Checkov 分支以测试 SCP
```

接下来，确认在 `pgitops/infra/terraform.auto.tfvars` 文件中，`instance_types` 设置为 `t3.large` 和 `t3.xlarge`。

现在，根据我们的 `LimitEC2Instances` SCP，开发环境不能使用这些实例类型。我们来测试一下。

```
cmd> export AWS_PROFILE=sita-dev
cmd> cd infra
cmd> terraform init
cmd> terraform apply –auto-approve
CLI 输出 9-32
测试 SCP
```

Terraform 将开始执行，当它即将创建 EKS 节点组（即工作节点）时，会抛出一个类似下面的错误。

```
⏐
│ Error: error creating EKS Node Group (gitops-us-east-1-dev:app-20220707050520487800000019): InvalidRequestException: You are not authorized to launch instances with this launch template. Encoded authorization failure message: jkwlnVZ6DGXkSEoDoi2Qh21iDsrp4ZOLdVm0lOp1UqcrD3JtkrQmtSQoLirHj1pCgTxTA6hDvCahGWu-f73_gW2TSBaBLLWV22cMCGyX0ef1mPyUSDE32dtJUD824WyFzVOXafE2UlaxM27_9purzL0vmjP8qDOgQK88dOXXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXXrHz6qM6MaGB8-B-1ZRSb8P3vPYuCKKuUQn8ImUP_sezicOWKTvyoSW0XTRHjORPu7MS1gz2BQNROvnvvT8uLq9QfN504lO25d2nIuGGI4GTrVRou0KpAoEWAJ8Z_ei_UP88I3J65fixRG0KHjeUHMMfkkh9JH1uQWHw9cx1_Yfrvq1reTE4RHOAWafoTncVR-YCbv1CAkY-mdVF9drepeKOy7O0MSgkQUE4p80w2p4MlII3CfmfMKUTvyXMAD0IlfSO6JhDWCx_qqHTI539PG-s67p1hAigvffMP
│ {
│   RespMetadata: {
│     StatusCode: 400,
│     RequestID: "a620ee2c-f788-45a9-857a-90de4b7f452d"
│   },
CLI 输出 9-33
由于实例类型限制，Terraform 执行失败
```

让我们解码该消息以更好地理解发生了什么。我们需要使用以下命令：

`aws sts decode-authorization-message --encoded-message <encoded-message>`

并使用 `sed 's/\\"/"/g' | sed 's/^"//' | sed 's/"$//'` 进行一些格式化处理，如下所示。



```bash
cmd> aws sts decode-authorization-message --encoded-message jkwlnVZ6DGXkSEoDoi2Qh21iDsrp4ZOLdVm0lOp1UqcrD3JtkrQmtSQoLirHj1pCgTxTA6hDvCahGWu-f73_gW2TSBaBLLWV22cMCGyX0ef1mPyUSDE32dtJUD824WyFzVOXafE2UlaxM27_9purzL0vmjP8qDOgQK88dOz7waPgIObTxOFYxLNak7ULjfYQPtFzwzGN5SDpIg0cw_YwTgFZBXmcEA9tHXXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXXQfN504lO25d2nIuGGI4GTrVRou0KpAoEWAJ8Z_ei_UP88I3J65fixRG0KHjeUHMMfkkh9JH1uQWHw9cx1_Yfrvq1reTE4RHOAWafoTncVR-YCbv1CAkY-mdVF9drepeKOy7O0MSgkQUE4p80w2p4MlII3CfmfMKUTvyXMAD0IlfSO6JhDWCx_qqHTI539PG-s67p1hAigvffMP | sed 's/\\"/"/g' | sed 's/^"//' | sed 's/"$//'
{
"DecodedMessage": "{"allowed":false,"explicitDeny":true,"matchedStatements":{"items":[{"statementId":"LimitEC2Instances","effect":"DENY","principals":{"items":[{"value":"AROA5JNUXXXXXXXXXXXXX"}]},"principalGroups":{"items":[]},"actions":{"items":[{"value":"ec2:*"}]},"resources":{"items":[{"value":"*"}]},"conditions":{"items":[{"key":"ec2:InstanceType","values":{"items":[{"value":"*.micro"},{"value":"*.medium"},{"value":"*.small"},{"value":"*.nano"}]}}]}}]},"failures":{"items":[]},"context":{"principal":{"id":"AROA5JNUXXXXXXXXXXXXX:aws-go-sdk-1657169654646371000","arn":"arn:aws:sts::91XXXXXXXX7:assumed-role/AssumeRoleAdmindev/aws-go-sdk-1657169654646371000"},"action":"ec2:RunInstances","resource":"arn:aws:ec2:us-east-1:91XXXXXXXX7:instance/*","conditions":{"items":[{"key":"ec2:MetadataHttpPutResponseHopLimit","values":{"items":[{"value":"2"}]}},{"key":"ec2:InstanceMarketType","values":{"items":[{"value":"on-demand"}]}},{"key":"aws:Resource","values":{"items":[{"value":"instance/*"}]}},{"key":"aws:Account","values":{"items":[{"value":"91XXXXXXXX7"}]}},{"key":"ec2:AvailabilityZone","values":{"items":[{"value":"us-east-1c"}]}},{"key":"ec2:ebsOptimized","values":{"items":[{"value":"true"}]}},{"key":"ec2:IsLaunchTemplateResource","values":{"items":[{"value":"true"}]}},{"key":"ec2:InstanceType","values":{"items":[{"value":"t3.large"}]}},{"key":"ec2:RootDeviceType","values":{"items":[{"value":"ebs"}]}},{"key":"aws:Region","values":{"items":[{"value":"us-east-1"}]}},{"key":"ec2:MetadataHttpEndpoint","values":{"items":[{"value":"enabled"}]}},{"key":"ec2:InstanceMetadataTags","values":{"items":[{"value":"disabled"}]}},{"key":"aws:Service","values":{"items":[{"value":"ec2"}]}},{"key":"ec2:InstanceID","values":{"items":[{"value":"*"}]}},{"key":"ec2:MetadataHttpTokens","values":{"items":[{"value":"required"}]}},{"key":"aws:Type","values":{"items":[{"value":"instance"}]}},{"key":"ec2:Tenancy","values":{"items":[{"value":"default"}]}},{"key":"ec2:Region","values":{"items":[{"value":"us-east-1"}]}},{"key":"aws:ARN","values":{"items":[{"value":"arn:aws:ec2:us-east-1:91XXXXXXXX7:instance/*"}]}},{"key":"ec2:LaunchTemplate","values":{"items":[{"value":"arn:aws:ec2:us-east-1:91XXXXXXXX7:launch-template/lt-007064a3db6d169af"}]}}]}}}
}
CLI Output 9-34
Executing AWS STS decode-authorization-message
```

上述错误信息明确指出了阻止我们创建`t3.large` EC2 实例的 SCP！这充分展示了策略执行的力量！

当然，这里有一个缺点：这条信息会在基础设施几乎已搭建近半时才显示出来。

## 9.10 清理

由于我们的基础设施仅部分搭建完成，最好使用常规模块`terraform destroy`命令将其销毁，如下所示。

```bash
cmd> export AWS_PROFILE=sita-dev
cmd> cd infra
cmd> terraform destroy -auto-approve
CLI Output 9-35
Destroying the Dev environment
```

**注意**

如果在任何阶段 terraform 无法销毁，请参阅附录 A，其中提供了手动删除资源的步骤。

我们仍然不销毁 global 文件夹，因为在下一章中会用到它。

此外，我们需要恢复开发环境的 `instance_type` 配置，否则将无法设置开发环境。让我们将值恢复为 `t3.small` 和 `t3.medium`，如下所示。

```hcl
File: pgitops/infra/terraform.auto.tfvars
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
37: instance_types = ["t3.small","t3.medium"]
Code Block 9-36
Reverting back the configuration
```

恢复此配置后，强烈建议您运行 `terraform apply` 来搭建整个基础设施，然后检查以下内容：

- HTTP 是否被重定向到 HTTPS？
- 在 Kubernetes 中查看部署清单时，能否看到数据库凭据？ `kubectl describe deploy gitops -n gitops`
- gitops 部署上挂载了哪个服务账户令牌？

## 9.11 总结

在本章中，我们了解了如何使用 Terraform 引入某些安全功能，使我们的基础设施更加安全，例如将机密存储在 AWS KMS 中并实时同步。我们的网站不再通过明文端口提供服务，而是重定向到安全连接（即 HTTPS）。我们还探讨了个别 Pod 如何使用 IRSA 与 AWS 服务安全通信，使用 Checkov 实施护栏以更好地了解 Terraform 代码的安全健康状况，最后通过 SCP 集中强制执行策略合规性，确保遵循某些最佳实践。

在下一章中，我们将探讨我们搭建的此基础设施的日志记录、监控和可观测性方面。

