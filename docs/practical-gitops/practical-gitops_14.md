# 删除托管区记录
cmd> aws route53 delete-hosted-zone --id Z0239613358THNF4E3XP9  
{  
"ChangeInfo": {  
"Id": "/change/C025940016DSY04M1XJ6W",  
"Status": "PENDING",  
"SubmittedAt": "2022-05-19T17:12:25.570000+00:00"  
}  
}  
CLI 输出 7-5  
列出和删除 Route53 托管区  
```

**警告**

在继续之前，请确保您的 Route53 记录已配置为子域名或顶级域名。

## 7.2 解决方案架构

![](img/524191_1_En_7_Fig4_HTML.jpg)

**图 7-4** 高级解决方案架构

**注意**

这里仅显示主要组件。为简化起见，跳过了许多其他小组件的表示。

上图展示了我们将要构建的解决方案的高级架构。除了 Route53，请放心，本章中的所有内容都将使用 Terraform 进行设置。简要说明如下：

-   我们将创建一个包含三个子网的 VPC，即：公有子网、私有子网和数据库子网。
-   公有子网将包含需要对外暴露的资源，例如 AWS 应用负载均衡器，它将作为入口控制器启动。
-   我们的 Kubernetes 节点（由我们管理）将在私有子网中启动，并且无法从互联网访问。
-   Kubernetes 的主节点完全由 AWS 管理，因此我们无法控制其位置。但是，Kubernetes API 端点将在互联网上通过端口 443 提供，用于对 EKS 集群进行身份验证。
-   我们的 PostgreSQL 数据库位于数据库子网中，这是一个具有额外安全控制的独立子网。
-   公有子网和私有子网之间的连接通过 NAT 网关建立。数据库子网与公有子网之间没有用于路由流量的 NAT 网关；因此它被充分隔离了。
-   我们将利用 AWS Certificate Manager (ACM) 为我们的应用程序生成公有 SSL 证书。我们的 Terraform 代码不仅会生成证书，还会通过创建必要的 Route53 名称记录来验证证书。

让我们深入 `infra` 文件夹，我们所有的 Terraform 代码都位于其中，并尝试将不同文件与我们正在构建的上述解决方案架构进行大致映射。

-   `app.tf` – 定义需要在 EKS 环境中部署的 Kubernetes 部署、服务和入口。
-   `dns.tf` – 所需的 DNS 配置和负载均衡器映射。
-   `eks.tf` – 声明设置整个 Kubernetes 环境所需的主节点和工作节点。
-   `kubernetes.tf` – 这是一个需要单独维护的 Kubernetes 提供程序文件，它提供 Terraform 如何向 Kubernetes 进行身份验证以部署 Kubernetes 资源（如 Pod、服务等）的配置信息。
-   `modules` – 包含基础设施的可重用组件。
-   `networking.tf` – 定义部署 EKS 和 RDS 所需的 VPC 和安全组的创建。
-   `rds.tf` – 创建 PostgreSQL 数据库和必要的密钥。

```  
cmd> cd infra  
cmd> tree -L 1  
.  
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
1 directory, 13 files  
CLI 输出 7-6  
infra 文件夹的内容  
```



## 7.3 网络

我们先来了解一下如何使用 Terraform 进行网络配置。下图从网络角度展示了我们正在使用 Terraform 搭建的内容。

![](img/524191_1_En_7_Fig5_HTML.png)

图 7-5

高层网络架构

**注意：** 为简单起见，我只列出了主要组件。还有许多其他组件，如 NACL（网络访问控制列表）、路由表、安全组等，这里没有显示，但它们都会在我们的 Terraform 代码中被创建。

因此，在 `pgitops\infra\networking.tf` 文件中定义的代码会创建以下内容：

-   一个 CIDR 范围为 `10.0.0.0/16` 的 VPC。
-   一个用于将流量路由到互联网的互联网网关。
-   一个带有 NAT 网关的公有子网，用于路由所有互联网入站/出站流量。
-   一个私有子网，其中的资源可以通过 NAT 网关访问互联网，反之则不行；也就是说，任何人都不能从互联网访问私有子网中定义的资源。
-   一个数据库子网，我们可以选择性地将其访问权限限制在 VPC 内部。

所有与网络相关的代码都可以在 `networking.tf` 文件中找到，如下所示。

```
File: pgitops\infra\networking.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
28: module "clustername" {
29:   source = "./modules/clustername"
30:
31:   environment = var.environment
32:   region       = var.region
33:   org_name     = var.org_name
34: }
35:
36: # 创建一个带有所有相关网络配置的 VPC
37: module "networking" {
38:   source = "./modules/vpc"
39:
40:   clustername        = module.clustername.cluster_name
41:   environment        = var.environment
42:   vpc_cidr              = var.vpc_cidr
43:   public_subnets_cidr   = var.public_subnets_cidr
44:   private_subnets_cidr  = var.private_subnets_cidr
45:   database_subnets_cidr = var.database_subnets_cidr
46:   region                = var.region
47:   availability_zones  = data.aws_availability_zones.availability_zones.names
48:
49:   depends_on = [module.clustername]
50: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-7
networking.tf 文件内容
```

**L28–34：** 这里，我们创建了一个简单的字符串，用于唯一区分运行此 Terraform 代码的环境、区域和组织名称。例如，如果我们要在 `staging` 环境的 `us-east-1` 区域为 `gitops` 组织部署，那么集群名称可以是 `gitops-us-east-1-staging`。这个字符串可以与各种资源连接起来，以便更好地进行标识。

**L37–50：** 通过提供环境、VPC 的 CIDR 块，以及公有、私有和数据库子网，来定义整个 VPC 的需求。此外还包括此 VPC 应部署的区域和可用区。传递的变量值都设置在 `terraform.auto.tfvars` 文件中。该文件保存了所有变量的值，这些值可以根据我们希望部署的环境进行更改。

### 7.3.1 网络模块

让我们深入 `module/vpc` 文件夹，看看前面讨论过的网络模块的实现。

```
File: pgitops\infra\modules\vpc\main.tf
01: # Create a VPC
02: module "vpc" {
03:   source  = "terraform-aws-modules/vpc/aws"
04:   version = "3.12.0"
05:
06:   name                         = "${var.clustername}-vpc"
07:   cidr                         = var.vpc_cidr
08:   enable_dns_hostnames         = true
09:   enable_dns_support           = true
10:   enable_nat_gateway           = true
11:   single_nat_gateway           = true
12:   enable_vpn_gateway           = var.enable_vpn_gateway
13:   azs                          = var.availability_zones
14:   private_subnets              = var.private_subnets_cidr
15:   public_subnets               = var.public_subnets_cidr
16:   database_subnets             = var.database_subnets_cidr
17:   create_database_subnet_group = true
代码块 7-8
VPC 模块内容
```

**L3：** Terraform 维护了一个由 HashiCorp 人员开发和维护的模块注册表，可通过 [`https://registry.terraform.io/providers/hashicorp/aws/latest`](https://registry.terraform.io/providers/hashicorp/aws/latest) 访问。这些模块通过提供预期的输入值可以轻松集成到我们的代码中，并且是根据最佳实践开发的。我们将大量使用 Terraform 内部开发的以下两个模块：

-   VPC 模块 – [`https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
-   EKS 模块 – [`https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest`](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
-   RDS 模块 – [`https://registry.terraform.io/modules/terraform-aws-modules/rds/aws/latest`](https://registry.terraform.io/modules/terraform-aws-modules/rds/aws/latest)

强烈建议使用这些模块作为最佳实践。正如您将看到的，我创建了许多易于理解且可重用的模块，以满足我们当前的需求。

**注意：** 在更新这些模块的版本之前，请务必阅读 GitHub 上相应的发行说明，因为可能存在不兼容的更改。因此，在本书中，我冻结了 VPC 和 EKS 模块的版本，如代码中所示。

### 7.3.2 网络标签

AWS EKS 内部使用附加到资源上的标签来执行发现；因此，出于操作原因，添加正确的标签非常重要。

```
File: pgitops\infra\modules\vpc\main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
18:
19:   tags = {
20:     "kubernetes.io/cluster/${var.clustername}" = "shared"
21:     "Name"                                     = "${var.clustername}-vpc"
22:     "Environment"                              = var.environment
23:     terraform-managed                          = "true"
24:   }
25:
26:   public_subnet_tags = {
27:     "kubernetes.io/cluster/${var.clustername}" = "shared"
28:     "kubernetes.io/role/elb"                   = "1"
29:   }
30:
31:   private_subnet_tags = {
32:     "kubernetes.io/cluster/${var.clustername}" = "shared"
33:     "kubernetes.io/role/internal-elb"          = "1"
34:   }
35: }
代码块 7-9
附加到 VPC 的标签
```

**L19–34：** 在使用 EKS 时，必须添加 `kubernetes.io/cluster/$cluster_name` 标签，因为 AWS 内部使用它来进行网络发现和管理。同样，在创建负载均衡器时，除了这个标签，我们还需要为外部负载均衡器添加 `kubernetes.io/role/elb`，为内部应用负载均衡器添加 `kubernetes.io/role/internal-elb`。我们将在第 7.7 节中进一步了解此标签与负载均衡器的关系。

除了上述标签，我还添加了一些可选的标签，如 `environment` 和 `terraform-managed`，以便更好地了解资源的位置和归属。这两个标签将出现在所有通过 Terraform 创建的资源中。这一点很重要，因为随着基础设施的增长，可能会出现需要手动创建/更新/删除基础设施的情况。在这种情况下，就更容易了解哪些基础设施是手动创建的，哪些是通过 Terraform 创建的。

参考链接：[`https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.xhtml`](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.xhtml)



### 7.3.3 安全组

除了前文在 `pgitops\infra\networking.tf` 中配置的网络设置外，我们还指定了两个安全组，如下所示。

```
File: pgitops\infra\networking.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
52: # PGSQL 入站安全组模块
53: module "pgsql_sg_ingress" {
54:   source = "./modules/securitygroup"
55:
56:   sg_name        = "pgsql_sg_ingress"
57:   sg_description = "允许从 VPC 内部访问端口 5432"
58:   environment    = var.environment
59:   vpc_id         = module.networking.vpc_id
60:   type           = "ingress"
61:   from_port      = 5432
62:   to_port        = 5432
63:   protocol       = "tcp"
64:   cidr_blocks    = [var.vpc_cidr]
65:
66:   depends_on = [module.networking]
67: }
68:
69: # 通用出站安全组模块
70: module "generic_sg_egress" {
71:   source = "./modules/securitygroup"
72:
73:   sg_name        = "generic_sg_egress"
74:   sg_description = "允许服务器连接到外部互联网"
75:   environment    = var.environment
76:   vpc_id         = module.networking.vpc_id
77:   type           = "egress"
78:   from_port      = 0
79:   to_port        = 65535
80:   protocol       = "tcp"
81:   cidr_blocks    = ["0.0.0.0/0"]
82:
83:   depends_on = [module.networking]
84: }
代码块 7-10
需要附加的安全组
```

**L53–67:** 创建第一个安全组，用于允许 VPC 内部通过 `5432` 数据库端口进行的所有通信。这是一个非常开放的配置，可以将其限制到特定 CIDR，我们将在后续章节中看到。

**L70–84:** 这是一个通用安全组，用于允许它附加到的任何资源进行出站访问。

## 7.4 数据库

我们的应用需要一个数据库来存储用户记录的数据。在本节中，我们将学习如何使用 AWS RDS 服务搭建 PostgreSQL 数据库。

参考: [`https://aws.amazon.com/rds/postgresql/`](https://aws.amazon.com/rds/postgresql/)

![](img/524191_1_En_7_Fig6_HTML.jpg)

图 7-6

使用 AWS RDS 的 PostgreSQL

上图展示了 `pgitops\infra\rds.tf` 中定义的代码实现情况，该文件指定了以下内容：

*   一个独立的 PostgreSQL 数据库，具有可配置的版本、大小、系列、存储等参数，位于前文网络部分创建的数据库子网中。
*   该模块为数据库生成一个 16 位随机密码，并存储在 AWS SSM 存储中。
*   数据库连接 URL 也存储在 AWS SSM 存储中。

### 7.4.1 数据库模块

让我们查看 `infra/rds.tf` 文件，以更好地了解我们的数据库是如何设置的。

```
File: pgitops\infra\rds.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
39: module "pgsql" {
40:
41:   source  = "terraform-aws-modules/rds/aws"
42:   version = "4.2.0"
43:
44:   identifier                      = "${module.clustername.cluster_name}-pgsql"
45:   engine                          = var.db_engine
46:   engine_version                  = var.db_engine_version
47:   family                          = var.db_engine_family
48:   major_engine_version            = var.db_major_engine_version
52:   storage_encrypted               = true
53:   db_name                         = var.db_name
54:   username                        = var.db_user_name
55:   create_random_password          = true
56:   random_password_length          = 16
61:   vpc_security_group_ids          = [module.pgsql_sg_ingress.id]
70:   parameters = [
71:     {
72:       name  = "client_encoding"
73:       value = "utf8"
74:     }
75:   ]
84: }
代码块 7-11
在 Terraform 中定义 RDS 数据库
```

注意

为简洁起见，我省略了一些字段，仅关注重要字段。

**L41–42:** 我们通知 Terraform 从官方 Terraform 注册表加载指定固定版本的模块。

**L44:** 使用前文讨论的集群名称格式声明标识符。

**L45–48:** 指定 PostgreSQL 数据库的详细信息，包括其版本、引擎、系列等。

**L55–56:** 生成一个长度为 16 个字符的随机密码。

**L61:** 引用我们在 `networking.tf` 文件中为 PostgreSQL 数据库连接创建的安全组。此处必须指定安全组，以便建立数据库连接。

**L70–75:** 指定数据库配置参数。

### 7.4.2 数据库配置与密钥

避免存储数据库密码等敏感信息至关重要，接下来我们将了解如何避免将凭据存储在静态文件中。以下代码展示了如何从 Terraform 配置中检索密码，并将其作为 `SecureString` 存储在 AWS SSM 参数存储中。

```
File: pgitops\infra\rds.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
086: # 将数据库随机密码写入 SSM
087: module "ssmw-db-password" {
088:   source                = "./modules/ssmw"
089:   parameter_name        = "db_password"
090:   parameter_path        = "/${var.org_name}/database"
091:   parameter_value       = module.pgsql.db_instance_password
092:   parameter_description = "数据库密码"
093:   clustername           = module.clustername.cluster_name
094:   parameter_type        = "SecureString"
095:   environment           = var.environment
096: }
097:
098: # 将数据库端点 URL 写入 SSM
099: module "ssmw-db-endpoint" {
100:   source = "./modules/ssmw"
101:
102:   parameter_name        = "db_endpoint_url"
103:   parameter_path        = "/${var.org_name}/database"
104:   parameter_value       = module.pgsql.db_instance_address
105:   parameter_description = "PostgreSQL 的端点 URL"
106:   clustername           = module.clustername.cluster_name
107:   parameter_type        = "String"
108:   environment           = var.environment
109: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-12
将数据库凭据存储在 AWS SSM 中
```

**L87–96:** 我们提取在数据库模块中创建的随机密码（引用为 `module.pgsql.db_instance_password`），并将其作为 `SecureString` 类型的 SSM 参数写入路径 `$org_name/database/db_password`。`SecureString` 使用默认的 AWS KMS 密钥以加密格式保存数据。不过，我们也可以指定自己生成的 KMS 密钥来存储数据，以增强安全性。

**注意：** 虽然我们在 AWS SSM 存储中对字符串进行了加密，但密码的值仍然以明文形式存储在 Terraform 状态文件中。任何有权访问状态文件的人都可以很容易地获得密码。因此，作为一种纵深防御措施，有必要限制对状态文件的访问。不过，我们可以通过在 AWS SSM 存储中手动创建密码来避免这种情况。在第 9 章中，我们将探讨如何使用 AWS 密钥管理器存储密码。

**L99–109:** 与在 AWS SSM 存储中存储密码类似，我们也将数据库连接 URL 存储在其中，以便任何希望访问数据库的应用程序只需查看 SSM 路径 `$org_name/database/db_endpoint_url` 即可访问它。



## 7.5 Kubernetes

`Kubernetes` 是目前最流行的容器编排产品之一，也是我们 GitOps 周期的关键组件之一。`AWS` 提供了一项名为 `EKS`（Elastic Kubernetes Service）的服务，这是一种托管的 Kubernetes 服务，其中 `AWS` 负责所有控制平面组件（`etcd`、`apiserver`、`scheduler`、`controller`），而用户负责所有数据平面组件（工作节点）。

参考资料：

`AWS EKS`

[`https://aws.amazon.com/eks/`](https://aws.amazon.com/eks/)

`Kubernetes Components`

[`https://kubernetes.io/docs/concepts/overview/components/`](https://kubernetes.io/docs/concepts/overview/components/)

![](img/524191_1_En_7_Fig7_HTML.jpg)

**图 7-7**

`AWS EKS` 架构

我们将利用以下特性，通过 `*pgitops\infra\eks.tf*` 文件中定义的代码来搭建一个双节点 Kubernetes 集群：

*   一个主节点，该节点对我们完全透明，部署在独立的 `AWS VPC` 中。
*   两个工作节点，分别命名为 `*app*` 和 `*system*`，均部署在私有子网中。这些工作节点本质上是部署了 Kubernetes 环境的 `EC2` 实例。
*   就 `EKS` 而言，工作节点有两种类型：托管型和非托管型。托管型工作节点由 `AWS` 全权负责资源的更新和扩展，并使工作节点与主节点保持一致。在非托管型中，我们需要自行创建节点、配置 Kubernetes 依赖项、进行扩缩容以及向主节点进行身份认证。这通常通过创建 `EC2` 模板来实现。
*   主节点和工作节点之间的所有网络连接/通信均由 `AWS` 在内部完成。
*   一旦 `EKS` 集群部署就绪，我们将在公共子网中创建一个 `AWS ALB`（应用负载均衡器），用作入口控制器，负责将流量路由到将在 `EKS` 集群中创建的入口服务。

### 7.5.1 EKS

让我们查看 `infra/eks.tf` 文件，以更好地理解我们的 `EKS` 集群是如何搭建的。

```
File: pgitops\infra\eks.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
15: # 创建主平面组件的主模块
16: module "eks" {
17:   source = "./modules/ekscluster"
18:
19:   clustername     = module.clustername.cluster_name
20:   eks_version     = var.eks_version
21:   private_subnets = module.networking.private_subnets_id
22:   vpc_id          = module.networking.vpc_id
23:   environment     = var.environment
24:   instance_types  = var.instance_types
25:
26: }
代码块 7-13
Terraform 中的 EKS 服务器设置
```

**L15–26：** 初始化一个模块，用于创建包含主节点和两个工作节点的 `EKS` 集群。我们需要提供 `EKS` 版本以及工作节点将要启动的私有子网。

### 7.5.2 EKS 模块

让我们进一步深入模块源代码，了解具体实现。详细实现可在此处找到。

```
File: pgitops\code\infra\modules\ekscluster\main.tf
02: module "eks" {
03:   source          = "terraform-aws-modules/eks/aws"
04:   version         = "18.7.0"
05:   cluster_name    = var.clustername
06:   cluster_version = var.eks_version
07:   subnet_ids      = var.private_subnets
08:   vpc_id          = var.vpc_id
09:   enable_irsa     = true
10:
11:   cluster_addons = {
12:     coredns = {
13:       resolve_conflicts = "OVERWRITE"
14:     }
15:     vpc-cni = {
16:       resolve_conflicts = "OVERWRITE"
17:     }
18:   }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-14
EKS 模块定义
```

**L03：** 引用 Terraform 注册表中指定了特定版本号的模块。此由 `Terraform` 提供的模块遵循搭建托管型/非托管型 `EKS` 集群的最佳实践，因此强烈推荐使用。但是，其小版本和大版本变更非常频繁，因此也建议密切关注版本更新。

**L06–08：** 提供特定 `EKS` 版本、私有子网以及 `EKS` 集群需要部署到的 `VPC` 的输入。

**L09：** 启用 `IRSA`（`IAM 角色与服务账户`），通过该功能，我们可以将 Kubernetes Pod 的服务账户与 `AWS IAM 角色` 关联，从而为其提供细粒度的权限。这是一个非常重要的安全特性，我们将在下一章中更详细地探讨。

**L11–18：** 在此处，可以指定 Kubernetes 附加组件的安装/配置。`AWS EKS` 原生支持的所有附加组件列表：[`https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.xhtml`](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.xhtml)。

### 7.5.3 EKS 工作节点

关于 `EKS` 的一个重要方面是，`AWS` 只创建 Kubernetes 的主节点或控制平面组件。工作节点需要由我们自行创建。我们正在使用的模块允许我们指定需要创建的工作节点组，在这些组中，可以根据扩展配置创建多个工作节点。

让我们看看如何设置托管工作节点组，如下所示。

```
File: pgitops\code\infra\modules\ekscluster\main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
59:   eks_managed_node_groups = {
60:
61:     system = {
62:       name            = "system"
63:       use_name_prefix = true
64:
65:       tags = {
66:         Name              = "system"
67:         Environment       = var.environment
68:         terraform-managed = "true"
69:       }
70:     },
71:     app = {
72:       name            = "app"
73:       use_name_prefix = true
74:
75:       tags = {
76:         Name              = "app"
77:         Environment       = var.environment
78:         terraform-managed = "true"
79:       }
80:     }
81:   }
82:
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-15
EKS 托管节点组
```

**L61–81：** 使用适当的标签声明节点。使用 `"user_name_prefix"` 有助于更好地识别节点。

```
File: pgitops\code\infra\modules\ekscluster\main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
44:   eks_managed_node_group_defaults = {
45:     ami_type          = "AL2_x86_64"
46:     disk_size         = 50
47:     ebs_optimized     = true
48:     enable_monitoring = true
49:     instance_types    = var.instance_types
50:     capacity_type     = "ON_DEMAND"
51:     desired_size      = 1
52:     max_size          = 3
53:     min_size          = 1
54:     update_config = {
55:       max_unavailable_percentage = 50
56:     }
57:   }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-16
EKS 托管节点组默认设置
```

**L44–57：** 我们声明了每个工作节点的某些通用属性。当在 **L59–81** 上专门定义节点组时，这些属性中的每一个都可以被覆盖。

我们定义了以下内容：

*   **L45** `–` `AMI 类型`，即 Kubernetes 资源的默认 AMI
*   **L46** `–` 指定将附加到 `EC2` 实例的 `EBS 磁盘大小` 为 50 GB
*   **L48** `–` 启用监控
*   **L49** `–` 指定 `EC2` 的实例类型
*   **L51–53** `–` 指定扩缩容大小
*   **L54–56** `–` 指定在扩缩容期间至少保持 50% 的可用性



### 7.5.4 EKS 安全组

本 EKS 模块的下一部分定义了运行所需的安全组。

```
File: pgitops\code\infra\modules\ekscluster\main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
21:   node_security_group_additional_rules = {
22:
23:     ingress_allow_access_from_control_plane = {
24:       type                          = "ingress"
25:       protocol                      = "tcp"
26:       from_port                     = 9443
27:       to_port                       = 9443
28:       source_cluster_security_group = true
29:       description                   = "允许从控制面访问 AWS 负载均衡器控制器的 webhook 端口"
30:     }
31:
32:     egress_all = {
33:       description      = "节点所有出站流量"
34:       protocol         = "-1"
35:       from_port        = 0
36:       to_port          = 0
37:       type             = "egress"
38:       cidr_blocks      = ["0.0.0.0/0"]
39:       ipv6_cidr_blocks = ["::/0"]
40:     }
41:   }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-17
EKS 安全组定义
```

如前所述，Terraform 提供的 EKS 模块遵循了最佳实践；因此，在可访问性方面，它被锁定得很严。我们需要指定安全组，以便在主节点和工作节点之间进行通信，默认情况下，这种通信是受限的，仅对特定端口（如 API 服务器和 `kubelet` 之间通过端口 10250 的通信等）开放。这些正是我们需要在前面部分定义的安全组。

![](img/524191_1_En_7_Fig8_HTML.jpg)

**图 7-8** EKS 安全组可视化

**L23–30:** 在这里，我们定义了一个安全组，允许从 AWS 托管 VPC 中的主节点（AWS EKS 控制面）访问工作节点（EKS 数据面）的 9443 端口。端口 9443 上运行的是什么，我们将在下一小节中看到。

**L32–41:** 由于工作节点创建在私有子网中，它们无法访问互联网。因此，有必要设置这个默认的出站规则组，允许工作节点访问互联网以下载 Docker 镜像或执行 DNS 查询。协议值为 `“-1”` 表示 TCP/UDP，以支持 DNS 查询。

### 7.5.5 EKS 入站流量控制器

在 Kubernetes 中，Ingress 控制器和 Ingress 资源有助于塑造客户端与各个 Pod 之间的全部流量。Ingress 控制器类似于负载均衡器，而 Ingress 资源则是该负载均衡器的小型配置片段，有助于模块化各种不同的配置，以便促进与相应 Pod 的通信。下图对此进行了说明。

![](img/524191_1_En_7_Fig9_HTML.jpg)

**图 7-9** AWS ALB 与 EKS Ingress 资源之间的连接

为了设置 Ingress 控制器，我们需要创建一个我们需要设置的特定控制器的 Kubernetes 部署资源。此部署资源充当负载均衡器控制器，然后使用以下代码在公有子网中设置一个实际的应用负载均衡器。

该部署在端口 9443 上暴露，Kubernetes API 服务器（主节点/控制面）使用此端口来监督应用负载均衡器的创建。因此，我们需要确保在主节点和工作节点之间存在一个开放 9443 端口的安全组，这在前面的部分中已经讨论过（参见图 7-8）。

```
File: pgitops\infra\eks.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
28: # 创建用作 Ingress 控制器的应用负载均衡器的模块
29: module "alb_ingress" {
30:   source = "./modules/alb"
31:
32:   clustername   = module.clustername.cluster_name
33:   oidc_url      = module.eks.cluster_oidc_issuer_url
34:   oidc_arn      = module.eks.oidc_provider_arn
35:   awslb_version = "1.4.1"
36:   environment   = var.environment
37:
38:   depends_on = [module.eks, module.networking]
39: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-18
设置 AWS ALB Ingress 控制器
```

**L29-39:** 通过提供 OIDC 和负载均衡器控制器 Helm Chart 版本，设置一个 AWS 负载均衡器控制器部署。

> **注意:** 我们将在第 9 章更详细地探讨 OIDC（OpenID Connect）和 IRSA（服务账户的 IAM 角色）。

## 7.6 DNS

### 7.6.1 Route53 记录创建

创建负载均衡器控制器后，每个单独的 Ingress 资源都会有一个单独的负载均衡器，其 DNS 名称格式为 `<ingress-name>-<account-id>.<region>.elb.amazonaws.com`，例如 `my-ingress-1234567890.us-west-2.elb.amazonaws.com`。我们可以通过此路径访问应用程序；然而，记住它并不现实。因此，我们需要将此 DNS 名称映射到我们自定义的 DNS，以下代码片段实现了这一点。

```
File: pgitops\infra\dns.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
20: # 获取托管域的 Zone ID
21: data "aws_route53_zone" "domain" {
22:   name = "${var.domain}."
23:
24: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
38: # 获取 ELB 的 ZoneID
39: data "aws_elb_hosted_zone_id" "main" {}
40:
41: # 将 Ingress 控制器主机名与 DNS 记录映射
42: resource "aws_route53_record" "app" {
43:   zone_id = data.aws_route53_zone.domain.zone_id
44:   name    = local.url
45:   type    = "A"
46:
47:   alias {
48:     name                   = kubernetes_ingress_v1.app.status.0.load_balancer.0.ingress.0.hostname
49:     zone_id                = data.aws_elb_hosted_zone_id.main.id
50:     evaluate_target_health = true
51:   }
52:
53:   depends_on = [module.alb_ingress, kubernetes_ingress_v1.app]
54:
55: }
代码块 7-19
创建 Route53 记录并插入 ALB 主机名
```

**L20–24:** 我们正在获取 Route53 区域的 Zone ID，这个区域是我们一开始通过执行 `aws route53` 命令创建的。我们使用将要使用的域名来查询它。

**L39:** 如前所述，每个负载均衡器都有一个公共 DNS 名称，同时它也有一个部署所在的特定 Zone ID，该 ID 由 AWS 管理。我们只是简单地查询那个 Zone ID。

**L43:** 在我们之前创建的 Route53 区域中创建 DNS 记录。

**L47–51:** 我们需要创建的记录是一个 `Alias`（别名）记录，这是 AWS 为负载均衡器设置 DNS 记录所推荐的。在 **L48** 上，我们正在获取已创建的 Ingress 资源的主机名。变量 `local.url` 的值将用于映射 Ingress DNS 主机名。`local.url` 的值如何派生将在下一节中解释。

> **提示:** 这可能听起来令人惊讶，但的确，AWS 负载均衡器控制器部署会设置一个单独的 AWS 负载均衡器。因此，如果我们有三个 Ingress 资源，就会看到三个不同的 AWS 负载均衡器。这可以通过在定义 Ingress 资源时使用 `Ingress Group` 注解来避免，该注解将不同的 Ingress 资源分组为一个。这将在第 10 章中更详细地讨论，届时我们需要设置两个 Ingress 资源。

**参考文献：**

适用于 AWS ALB 的 Kubernetes Ingress 资源注解

[`https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.4/guide/ingress/annotations/#ingressgroup`](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.4/guide/ingress/annotations/%2523ingressgroup)



### 7.6.2 多环境 DNS

我们需要保持代码的 DRY（Don't Repeat Yourself）原则，同时使其能在多个环境中运行。虽然不同环境中的其他配置可以保持一致，但域名却无法相同；因此，下面的代码设置了根据环境动态改变 `local.url` 变量值的布局。

```
File: pgitops\infra\dns.tf
01: // 伪代码
02: // if(environment==staging){
03: //     url = staging.gitops.rohitsalecha.com
04: // }elseif(environment==prod){
05: //     url = gitops.rohitsalecha.com
06: // }elseif(environment==dev){
07: //     url = dev.gitops.rohitsalecha.com
08: // }
09:
10: locals {
11:
12:   staging_url = var.environment == "staging" ? "staging.${var.domain}" : ""
13:   prod_url    = var.environment == "prod" ? "${var.domain}" : ""
14:   dev_url     = var.environment == "dev" ? "dev.${var.domain}" : ""
15:
16:   url = coalesce(local.staging_url, local.prod_url, local.dev_url)
17:
18: }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-20
根据环境动态配置应用 URL
```

**L01–08：** 是我们正在解决的多环境问题的伪代码解释。

**L10–18：** 由于 Terraform 不提供像 `if..else` 之类的语法，我们使用了 `coalesce` 函数，该函数只接受非空值。因此，如果环境是 staging，变量 `staging_url` 将是非空的，但其他变量将是空值。所以，`url` 变量的最终值会取 `staging_url` 中存储的值。

这是一个模拟 `if..else` 语句行为的小巧解决方案。

### 7.6.3 ACM

现在我们已经为负载均衡器主机名（ingress 资源主机名）映射了一个自定义域名，我们还应该确保应用程序能够通过 HTTPS 通信访问，而不是明文 HTTP。这可以通过使用以下代码实现，该代码为 `local.url` 变量和 Route53 区域 ID 指定的给定域生成一个公共 SSL 证书。这里需要 Route53 区域 ID 是因为自定义。实际上，它的作用是在 ELB（弹性负载均衡器）之上创建一个 ACM 证书。

```
File: pgitops\infra\dns.tf
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
26: # 为特定域生成证书
27: module "acm" {
28:   source = "./modules/acm"
29:
30:   zone_id     = data.aws_route53_zone.domain.zone_id
31:   domain      = local.url
32:   environment = var.environment
33:
34:   depends_on = [module.alb_ingress]
35:
36: }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-21
使用 AWS ACM 生成 HTTPS 证书
```

## 7.7 应用

![](img/524191_1_En_7_Fig10_HTML.jpg)

图 7-10

Kubernetes ingress、service 和 deployment 之间的关系

我们的应用程序部署在 EKS 中，并包含以下组件：

*   创建了一个特定的命名空间，其中所有组件（如 ingress、service 和 deployment）都将被创建。
*   创建了一个 deployment 资源，其中持有 Kubernetes Pod。
*   通过配置为 "NodePort" 的 Service，将 Deployment 暴露给 Kubernetes 网络。
*   通过 Ingress 资源将 Service 暴露给外部（互联网）网络。
*   创建的每个 Ingress 资源都会生成一个唯一的负载均衡器。

### 7.7.1 命名空间

让我们看看 `pgitops\infra\app.tf` 中是如何描述每个组件的。

```
File: pgitops\infra\app.tf
03: resource "kubernetes_namespace_v1" "app" {
04:   metadata {
05:     annotations = {
06:       name = var.org_name
07:     }
08:     name = var.org_name
09:   }
10:   depends_on = [module.eks]
11: }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-22
使用 Terraform 创建 Kubernetes 命名空间
```

**L03–11：** 我们使用 Terraform 声明语法声明了一个 Kubernetes 命名空间。我们使用变量 `var.org_name` 指定了注解和命名空间的名称，该变量在 `terraform.auto.tfvars` 文件中定义。

为了进行一些对比，以下是执行相同操作的 YAML 格式的清单文件，该文件将使用 Kubernetes 提供的 `kubectl` 工具执行。

```
apiVersion: v1
kind: Namespace
metadata:
name: "gitops"
labels:
name: "gitops"
代码块 7-23
使用 YAML 创建 Kubernetes 命名空间
```

### 7.7.2 Deployment

在讨论 Kubernetes deployment 资源之前，有一个重要的先决条件，没有它我们的部署将无法执行。这个重要的先决条件正是存储在 AWS SSM 存储中的 PostgreSQL 数据库密码。可以使用以下代码片段检索该密码，该代码读取指定路径下的值。

```
File: pgitops\infra\app.tf
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
16: module "ssmr-db-password" {
17:   source = "./modules/ssmr"
18:
19:   parameter_name = "db_password"
20:   parameter_path = "/${var.org_name}/database"
21:
22:   depends_on = [module.ssmw-db-password]
23: }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-24
从 AWS SSM 读取数据库密码
```

AWS SSM 的值可以使用以下语法检索：`module.ssmr-db-password.ssm-value`，正如我们接下来将在 Kubernetes deployment 规范中看到的那样。

```
File: pgitops\infra\app.tf
25: resource "kubernetes_deployment_v1" "app" {
26:   metadata {
27:     name      = var.org_name
28:     namespace = kubernetes_namespace_v1.app.metadata.0.name
29:     labels = {
30:       app = var.org_name
31:     }
32:   }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
50:       spec {
051:         container {
052:           image = "salecharohit/practicalgitops"
053:           name  = var.org_name
054:           env {
055:             name  = "DB_PORT"
056:             value = "5432"
057:           }
058:           env {
059:             name  = "DB_HOST"
060:             value = module.pgsql.db_instance_address
061:           }
062:           env {
063:             name  = "DB_NAME"
064:             value = var.db_name
065:           }
066:           env {
067:             name  = "DB_USERNAME"
068:             value = var.db_user_name
069:           }
070:           env {
071:             name  = "DB_PASSWORD"
072:             value = module.ssmr-db-password.ssm-value
073:           }
074:
75:           port {
76:             container_port = "8080"
77:             protocol       = "TCP"
78:           }
XXXXXXXXXXXXXXX------省略部分-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-25
Kubernetes deployment
```

**L28：** 这里，我们使用 Terraform 引用语法显式引用了之前创建的命名空间。这以一种方式确保了隐式依赖关系：首先创建命名空间，然后创建 deployment。因此，添加这行非常重要，因为我们希望保持这种依赖关系。

**L52：** 为部署 Pod 规范指定容器镜像。此镜像当前存储在 DockerHub 中；但是，您可以将其存储在任何 EKS 节点可访问的容器注册表中。

注意

出于本书的目的，我使用了 DockerHub，但是，强烈建议使用 ECR，尤其是在完整的 AWS 环境中工作时，因为下载镜像时延迟会更低，并且能够扫描 Docker 镜像以发现安全漏洞。

**L54–73：** 指定数据库环境变量，如数据库端口、主机名、名称、用户名，最后是密码。密码字段正在从 AWS SSM 读取模块动态填充，如前所述。因此，现在无需手动输入密码。

**L75–78：** 我们指定了暴露 Pod 的容器端口，即端口 8080。



### 7.7.3 NodePort 类型服务

在 Kubernetes 中，最佳实践是通过服务（Service）将 Deployment/Pod 暴露到内部网络。因此，我们在与 Deployment 相同的命名空间中创建了一个 Kubernetes 服务，并通过端口 8080 暴露它，如下所示。

```
File: pgitops\infra\app.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
106: resource "kubernetes_service" "app" {
107:   metadata {
108:     name      = var.org_name
109:     namespace = kubernetes_namespace_v1.app.metadata.0.name
110:   }
111:   spec {
112:     port {
113:       port        = 8080
114:       target_port = 8080
115:     }
116:     selector = {
117:       app = var.org_name
118:     }
119:     type = "NodePort"
120:   }
121:   depends_on = [kubernetes_deployment_v1.app]
122: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-26
Kubernetes 服务
```

**L116–118:** 该服务使用选择器标签 `app`，通过端口 8080 连接 Deployment 的 Pod。

### 7.7.4 Ingress

以下代码用于创建 Kubernetes Ingress 资源，包含此处描述的所有特定注解。

```
File: pgitops\infra\app.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
124: resource "kubernetes_ingress_v1" "app" {
125:   wait_for_load_balancer = true
126:   metadata {
127:     name      = var.org_name
128:     namespace = kubernetes_namespace_v1.app.metadata.0.name
129:     annotations = {
130:       "kubernetes.io/ingress.class"               = "alb"
131:       "alb.ingress.kubernetes.io/scheme"          = "internet-facing"
132:       "alb.ingress.kubernetes.io/target-type"     = "ip"
133:       "alb.ingress.kubernetes.io/certificate-arn" = module.acm.acm_arn
134:       "alb.ingress.kubernetes.io/listen-ports"    = "[{\"HTTP\": 80}, {\"HTTPS\":443}]"
135:     }
136:   }
137:   spec {
138:     rule {
139:       host = local.url
140:       http {
141:         path {
142:           backend {
143:             service {
144:               name = var.org_name
145:               port {
146:                 number = 8080
147:               }
148:             }
149:           }
150:           path = "/*"
151:         }
152:
153:     }
154:   }
155:   depends_on = [module.alb_ingress, kubernetes_ingress_v1.app]
156: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-27
创建 Kubernetes Ingress 资源
```

**L129–134:** 我们定义了控制 Ingress 资源完整操作的注解。

- **L130:** 我们将 Ingress 类定义为 `"alb"`，因为我们使用较早前在 EKS 部分部署的 AWS ALB 作为 Ingress 控制器。因此，每个 Ingress 资源将与 EKS 中的 Ingress 控制器部署通信，以启动一个新的负载均衡器。
- **L131:** 有两种方案：面向互联网和内部。通过将 Ingress 资源配置为面向互联网，它通过查询特定标签自动添加到公共子网中。如果您还记得，这些标签与我们在第 7.3 节中配置的相同。
- **L132:** 我们定义的目标类型是基于 IP 的，因为我们将服务配置为 NodePort 类型。
- **L133:** 我们在 Ingress 资源中配置由 AWS ACM 模块生成的 SSL 证书。由于 Ingress 资源正在启动一个唯一的 ALB，在此处配置 SSL 证书非常重要，因为 SSL 卸载将在此时发生。
- **L134:** 配置 AWS ALB 将在外部互联网上监听的端口。如果我们指定 `443` 作为端口，则必须拥有一个 AWS ACM ARN，我们在 L133 上提供了这个 ARN。
- **L155:** 在这里，我们显式声明了对 AWS ALB Ingress 控制器部署模块的依赖，因为它需要在 Ingress 资源之前创建。如前所述，这种依赖关系至关重要，因为 Ingress 资源需要与 Ingress 控制器部署通信以启动 AWS Application Load Balancer。
- **L125:** 这一行至关重要，因为我们在 DNS 模块中讨论的 Route53 记录创建依赖于 Application Load Balancer 主机名，而主机名又依赖于 Ingress 资源。然而，ALB 的启动及分配主机名需要时间。因此，这一行定期检查负载均衡器是否已设置，并在继续执行其他模块之前等待。

### 7.7.5 Kubernetes 提供程序

我在第 3.2 节中讨论过 Terraform 提供程序，这些提供程序不过是不同云和云原生环境的插件。类似于我们为 AWS 配置的方式，我们在`pgitops/infra/kubernetes.tf`中为 Kubernetes 和 Helm 声明了一个提供程序，如下所示。

```
File: pgitops\infra\kubernetes.tf
03: provider "kubernetes" {
04:   host                   = module.eks.cluster_endpoint
05:   cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)
06:   exec {
07:     api_version = "client.authentication.k8s.io/v1alpha1"
08:     command     = "aws"
09:     args = [
10:       "eks",
11:       "get-token",
12:       "--cluster-name",
13:       module.eks.cluster_id
14:     ]
15:   }
16: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 7-28
定义 Kubernetes 提供程序
```

参考资料：Kubernetes Provider for Terraform 文档（[`https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs`](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)）

**L04–05:** 每个提供程序都需要身份验证信息才能执行请求的操作。对于 AWS，我们使用环境变量提供 AWS Access Key 和 ID。然而，对于 Kubernetes 提供程序，我们需要 Kubernetes 集群的主机名和用于为 Kubernetes API 生成身份验证令牌的 CA 证书。这些详细信息的来源是`pgitops/infra/eks.tf`文件中定义的 EKS 模块，并在 EKS 模块设置完成后获取。

**L06–13:** 此 Kubernetes 提供程序通过 HTTPS 直接与 Kubernetes API 交互。

一旦我们拥有了主机名和集群 CA 证书，Terraform 需要获取 Kubernetes API 令牌才能向 Kubernetes API 进行身份验证。此身份验证是使用`aws`命令执行的，即`aws eks get-token --cluster-name $cluster-id`，其中`$cluster-id`正是使用 EKS 模块创建的集群名称。

只要我们需要在 Kubernetes 内部署任何资源，此提供程序（Kubernetes 和 Helm）就会被激活。如果我们未定义此提供程序，我们将无法部署/创建任何 Kubernetes 资源，甚至无法创建一个简单的命名空间。因此，所有 Kubernetes 操作都绝对需要此提供程序。

### 7.7.6 变量

最后，但同样是最重要的配置之一，是设置`pgitops/infra/terraform.auto.tfvars`中定义的变量值。除了以下两个变量外，我们可以保留所有变量值的原样。

```
File: pgitops\infra\kubernetes.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
40: org_name = "gitops"
41: domain   = "change.me.please"
代码块 7-29
定义 Kubernetes 变量
```

**L40–41:** 请在尝试执行代码前替换以下值。您的域名应该是根据第 7.1 节中的 DNS 配置所设置的那个。

注意

我为自己设置的值是`gitops.rohitsalecha.com`，这是您将在本书中看到的值。



### 7.7.7 默认环境

默认情况下，已配置的环境是 `dev` 环境，区域为 `us-east-1`，这从以下文件中可以明显看出。之所以这样做，是因为开发人员需要在将更改推送到预发布环境之前，先从本地系统独立测试代码。这样，他们就能看到更改的实时效果并进行测试。

而对于生产环境和预发布环境，我们需要按照前一章所述，在 Terraform Cloud 中配置这两个变量。

```
File: pgitops\infra\kubernetes.tf
04: variable "environment" {
05:   description = "The Deployment environment"
06:   type        = string
07:   default     = "dev"
08: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
15: variable "region" {
16:   description = "AWS region"
17:   type        = string
18:   default     = "us-east-1"
19: }
代码块 7-30
为 Kubernetes 定义默认环境
```

## 7.8 执行

现在我们已经对要启动的不同基础设施项有了很好的理解，让我们开始启动整个基础设施。

**注意**

在运行 Terraform 之前，有必要按照本章“前提条件”部分中“DNS 配置”所述，设置好 Route53 托管区。当前，我已经使用域名 `dev.gitops.rohitsalecha.com` 设置好了 Route53 托管区。

### 7.8.1 设置 EKS 集群

执行以下命令开始操作；确保你已在 CLI 中配置了 AWS 凭证。

```
export AWS_PROFILE=gitops
cd pgitops/infra
terraform init
terraform apply -auto-approve
CLI 输出 7-31
执行新的基础设施
```

Terraform apply 大约需要接近 15 分钟才能完成。完成后，只需浏览开发域名即可，因为根据 `pgitops/infra/dns.tf` 中的配置，应用默认托管在 `dev.$domain_name` 上，供开发人员使用。

以下截图显示我们的应用现已启动并运行。

![](img/524191_1_En_7_Fig11_HTML.png)

图 7-11
开发环境启动并运行

查看所有用户。

让我们添加一个测试用户来检查一切是否运行正常。

![](img/524191_1_En_7_Fig12_HTML.jpg)

图 7-12
用户添加屏幕

![](img/524191_1_En_7_Fig13_HTML.png)

图 7-13
已添加的用户列表

### 7.8.2 访问 EKS 集群

既然我们的应用已经启动并运行，让我们通过 `kubectl` 工具访问它，来检查 Kubernetes 环境是如何配置的。

AWS CLI 有一个非常有用的命令来设置 Kubeconfig 文件，`kubectl` 工具需要此文件才能向 Kubernetes 集群进行身份验证。该命令是：

`aws eks --region $REGION update-kubeconfig --name $CLUSTER`

那么，让我们执行这个命令，然后探索 Kubernetes 集群。

```
cmd> EXPORT AWS_PROFILE=gitops
cmd> aws eks --region us-east-1 update-kubeconfig --name gitops-us-east-1-dev
已添加新上下文 arn:aws:eks:us-east-1:147611229030:cluster/gitops-us-east-1-dev 到 /Users/rohitsalecha/.kube/config
cmd> kubectl get nodes
NAME                          STATUS   ROLES    AGE     VERSION
ip-10-0-11-206.ec2.internal   Ready       6m      v1.20.11-eks-f17b81
ip-10-0-11-63.ec2.internal    Ready       6m11s    v1.20.11-eks-f17b81
cmd> kubectl get all -n gitops
NAME                          READY   STATUS    RESTARTS   AGE
pod/gitops-795f75dd58-zmkv2   1/1     Running   0          3m1s
NAME             TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
service/gitops   NodePort   172.20.192.96           8080:30307/TCP   2m50s
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/gitops   1/1     1            1           3m4s
NAME                               DESIRED   CURRENT  READY  AGE
replicaset.apps/gitops-795f75dd58  1         1        1      3m4s
CLI 输出 7-32
访问 Kubernetes 开发环境
```

## 7.9 清理

由于我们的用例已完成，让我们使用以下命令销毁环境。销毁整个环境大约需要十分钟。

```
cmd> export AWS_PROFILE=gitops
cmd> terraform destroy --auto-approve
CLI 输出 7-33
销毁 Kubernetes 环境
```

**注意**

如果在任何时候 Terraform 无法销毁，请查阅附录 A，其中提供了手动删除资源的步骤。

## 7.10 总结

在本章中，我们看到了使用 Terraform 启动的不同组件，并且除了手动设置 Route53 区域外，其他一切都完全自动化。

但是，我们在这里没有探索 GitOps 工作流；我们没有将此代码部署到预发布环境，然后再部署到生产环境，而这正是本书的主题。这样做的主要原因是，我们还没有为预发布/生产/开发创建单独的 AWS 帐户，这正是我们将在下一章探索的内容。我们将创建单独的帐户，并创建具有不同权限和授权角色的用户，这不仅能用于访问 AWS，还能用于访问 Kubernetes！

从下一章开始，我们将开始改进此代码，作为第一步，我们将在下一章致力于在整个基础设施（包括 AWS 和 Kubernetes）中实现适当的身份验证和授权。

# 8. 身份验证与授权

在本章中，我们将探讨如何使用 Terraform，通过 AWS Organizations 为不同的环境和用例创建 AWS 帐户。我们将创建四个不同的 AWS 帐户，它们将与三个不同的组织单位 (OU) 对齐。每个帐户都是为特定用例而创建的，这些用例将在本章中讨论。我们还将探讨如何为每个运营帐户创建 Route53 区域，以便更好地隔离 DNS 记录。但是，这次我们将完全通过 Terraform 来完成，无需人工干预。最后，我们将创建具有设定权限的 IAM 用户和 IAM 角色，以与不同的 AWS 帐户交互，并将 AWS IAM 角色与 Kubernetes 组进行映射，从而通过代码提供无缝的身份验证和授权！

## 8.1 前提条件

除了之前的所有要求之外，我们还需要以下内容：

*   GNU PG 工具，用于生成公钥/私钥。
    *   请根据您的操作系统，使用以下链接下载并安装：[`gnupg.org/download/index.xhtml`](https://gnupg.org/download/index.xhtml)

*   此处使用的 AWS 帐户不应事先设置过 AWS Organizations，也就是说，不应创建过根 AWS Organizations 帐户。

开始之前，请确保您具备以下条件：

*   在第 7 章中创建的 `pgitops` 目录

*   可以访问您的顶级域名或子域名的 DNS 控制台，因为我们将添加一些 NS 记录

*   配置了生产环境和预发布环境工作区的 Terraform Cloud



### 8.1.1 代码更新

在深入研究代码之前，我们首先需要确保已用第 8 章文件夹中的代码更新了 `pgitops` 目录。为此，请遵循以下步骤：

-   首先，将第 8 章文件夹的内容复制到 `pgitops` 文件夹中。
-   进入 `pgitops` 目录，然后检查哪些文件/文件夹发生了变化。
-   将更改提交到仓库；然而，在提交时，请确保在提交信息中添加 `"[skip ci]"`，如下所示，因为我并不打算在代码尚不完整时执行操作：

**提示** 当分支中有新提交时，GitHub Actions 便会执行。如果我们希望跳过某个特定提交的执行，只需在提交信息中逐字添加 `[skip ci]` 即可。

```
cmd> cp -a chapter8/. pgitops/
cmd> cd pgitops
cmd> git status
位于分支 main
您的分支与 'origin/main' 一致。
未暂存以备提交的变更：
  （使用 "git add <文件>..." 更新要提交的内容）
  （使用 "git restore <文件>..." 丢弃工作目录中的更改）
        修改：     README.md
        修改：     infra/README.md
        修改：     infra/app.tf
        修改：     infra/dns.tf
        修改：     infra/kubernetes.tf
        修改：     infra/providers.tf
        修改：     infra/terraform.auto.tfvars
        修改：     infra/variables.tf
未跟踪的文件：
  （使用 "git add <文件>..." 以包含要提交的内容）
        .github/workflows/global.yaml
        global/
        infra/rolebindings.tf
提交未添加任何变更（使用 "git add" 和/或 "git commit -a"）
cmd> git add .
