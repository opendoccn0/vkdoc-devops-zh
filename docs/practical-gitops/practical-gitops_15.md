# 请确保在提交信息中添加 [skip ci]。
cmd> git commit -m "chapter 8 commit [skip ci]"
cmd> git push
```

这些更改可以总结如下：

-   添加了一个名为 `"global"` 的新文件夹，其中包含与创建 AWS 组织、Route53 区域和 IAM 用户/角色相关的所有代码。所以基本上，我们将在两个文件夹（即 `infra` 和 `global`）中拥有 Terraform 文件。
-   添加了一个名为 `global.yaml` 的新工作流文件，以便拥有一个合适的 Git 工作流，就像预发布/生产环境的变更一样。
-   在 `infra` 文件夹下添加了一个名为 `rolebindings.tf` 的新文件，该文件将 Kubernetes 组与 AWS ConfigMap 中的 IAM 角色进行映射。
-   `infra` 文件夹下其余所有文件都已根据 `global` 文件夹所做的更改进行了修改。

每一项更改/添加都将在本章中详细讨论。

## 8.2 AWS 组织

AWS 组织是 AWS 提供的一项服务，我们可以通过它创建并集中管理多个用于特定目的的不同账户。在 AWS 组织中，需要理解两个主要概念：根账户/管理账户以及带有组织单位（OU）的成员账户。让我们进行更详细的了解。

### 8.2.1 根账户

顾名思义，根账户是我们注册时使用的主账户。它也被称为管理账户，因为其对账单和云部署拥有完全控制权。目前，我通过根账户访问所有内容，从安全性和可扩展性的角度来看，我们当前的认证框架风险极高。让我们了解一下当前的设计，并指出其缺点/局限性。

![](img/524191_1_En_8_Figa_HTML.jpg)

上图概述了我们当前的操作模型：

-   我使用根用户创建了一个 AWS 账户，该账户也称为“根账户”或“管理账户”。
-   然后我创建了另一个名为 `"gitops"` 的用户，并授予了管理员权限。
-   接着，我使用 `"gitops"` 用户的凭据访问了 AWS 控制台，以下载 AWS 访问密钥和 AWS 访问 ID。
-   随后，使用这组 AWS 访问密钥和访问 ID 来配置 Terraform 环境，以启动开发/预发布和生产环境。

先前架构的局限性/缺点如下：

-   当前如果我们需要创建新用户，那么每个人都需要以某些预定义权限访问根账户。
-   在不同区域隔离环境绝非好主意，因为任何拥有根账户管理员权限的人都可以轻松访问所有环境。
-   从计费角度来看，按区域生成账单报告也变得极其困难。
-   开发人员会受到他们可用于进行检查/测试的区域数量的限制。

这些仅仅是一部分原因；然而，如果我们试图遵循 AWS 最佳实践，那么相关内容几乎可以写满两页甚至更多。




### 8.2.2 成员账户和 OU

创建成员账户和组织单元是为了对组织可能拥有的各种不同账户进行适当的职责分离。这些账户可以继承典型组织所具有的组织结构（但不限于此），例如拥有财务、市场、工程等独立的部门。由于所有这些部门独立运作，因此最好将其运营进行良好的隔离。这正是可以充分利用 AWS Organizations 的地方，它有助于设计和实施整个组织的运营方面，同时对其每一个细微方面都拥有完全的控制权。

![](img/524191_1_En_8_Fig1_HTML.png)

**图 8-1** AWS Organizations 高层视图

在上图中，我们使用 AWS Organizations 创建了多个 OU（组织单元）以及与每个 OU 关联的成员账户。让我们更好地理解：

-   现在只有我创建的 `gitops` 用户和根用户凭证才能访问管理账户或根账户。除此两者之外，没有其他人有权访问，除了用于计费目的之外，也永远不需要其他人访问。
-   我创建了具有特定用途的 OU，例如身份 OU、部署 OU 和开发 OU。创建 OU 是为了将功能一致的相似成员账户分组。然后，我们可以在 OU 级别应用服务控制策略（SCP），这使得治理更加容易。我们将在下一章中更深入地探讨 SCP。
-   每个成员账户都服务于特定的目的。
-   prod 和 staging 账户用于部署应用程序，并且是*生产*环境。
-   development 账户提供给开发人员，让他们独立于 staging/prod 环境进行测试。
-   identity 账户是所有 IAM 用户、角色和组将被创建的地方。这里需要注意的关键一点是，除了身份账户之外，我们不会在任何其他账户中创建用户。
    -   用户将只能访问身份账户，在那里他们可以更改密码/更新其 MFA，并且仅执行与 IAM 相关的活动。
-   他们将被禁止在身份账户中创建 EC2 实例或任何其他功能。
-   *仅*允许他们在开发环境中执行所有其他操作，这些操作可以通过担任在开发账户中创建的 IAM 角色来访问。我们将在本章后面详细介绍用户和角色管理。

现在让我们看看如何在 Terraform 中创建 AWS Organizations 和成员账户。

所有魔法都发生在 `pgitops/global/organisations.tf` 文件中，如下所示。

```
File: pgitops/global/organisations.tf
01: # 初始化根组织
02: resource "aws_organizations_organization" "root" {
03: }
04:
05: # 为身份管理创建一个 OU
06: resource "aws_organizations_organizational_unit" "identity" {
07:   name      = "Identity Management Account"
08:   parent_id = aws_organizations_organization.root.roots[0].id
09: }
10:
11: # 为部署账户创建一个 OU
12: resource "aws_organizations_organizational_unit" "deployment" {
13:   name      = "Deployment Accounts"
14:   parent_id = aws_organizations_organization.root.roots[0].id
15: }
16:
17: # 为开发/沙箱账户创建一个 OU
18: resource "aws_organizations_organizational_unit" "development" {
19:   name      = "Development Accounts"
20:   parent_id = aws_organizations_organization.root.roots[0].id
21: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-1 使用 Terraform 创建 AWS 组织
```

**L02–03：** 一切从这里开始，首先创建一个根组织。这一行实际上并没有创建任何东西；它只是设置了 AWS Organizations 服务，并将您当前登录的账户分配为根账户或管理账户。

**L06–20：** 如前所述创建组织单元，并将根账户分配为父账户。

让我们看看我如何在同一个文件 `gitops/global/organisations.tf` 中创建成员账户。

```
File: pgitos/global/organisations.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
25: module "identity_account" {
26:   source = "./modules/awsaccounts"
27:
28:   name      = var.accounts["identity"].name
29:   email     = var.accounts["identity"].email
30:   parent_id = aws_organizations_organizational_unit.identity.id
31:
32: }
33:
34: # 托管生产基础设施的组织
35: module "prod_account" {
36:   source = "./modules/awsaccounts"
37:
38:   name      = var.accounts["prod"].name
39:   email     = var.accounts["prod"].email
40:   parent_id = aws_organizations_organizational_unit.deployment.id
41:
42: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-2 创建成员账户
```

**L25–42：** AWS 账户创建已被模块化，因为通常唯一设置需要三个主要信息（即账户名称、电子邮件地址和父账户 ID）。

父账户 ID 即组织单元 ID，而名称和电子邮件地址则从 `pgitops/global/terraform.auto.tfvars` 中获取，如下所示。

```
File: pgitops/global/terraform.auto.tfvars
02: accounts = {
03:   dev = {
04:     name  = "dev"
05:     email = "email+dev@changeme.please"
06:   },
07:   identity = {
08:     name  = "identity"
09:     email = "email+identity@changeme.please"
10:   },
11:   prod = {
12:     name  = "prod"
13:     email = "email+prod@changeme.please"
14:   },
15:   staging = {
16:     name  = "staging"
17:     email = "email+staging@changeme.please"
18:   }
19: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-3 成员账户的电子邮件和名称配置
```

**L02-19：**  这里的 `accounts` 变量是“映射的映射”类型。第一层映射是我们需要创建的账户，第二层映射是这些账户的详细信息。

每个账户的创建需要一个特定的电子邮件地址，由于我不想管理多个电子邮件，我建议使用如上所示的 `+` 标识符，它将所有不同的账户（即 prod、identity、staging 和 dev）映射到单个电子邮件收件箱。这提供了使用单个收件箱创建多个电子邮件的灵活性。

通常，这些账户用于“应急访问”的紧急时刻，当管理账户/管理员账户被锁定时，您需要访问其中任何一个账户时，无需使用它们登录。但是，您会收到发送到这些电子邮件地址的电子邮件通知，告知您账户已创建，并且在某些情况下，还会被要求进行验证，否则您将无法执行任何操作。

当我们执行“Global”文件夹中的 terraform 文件时，我们将看到电子邮件通知的实际效果。



### 8.2.3 AWS 提供商

一个重要的问题是，创建这些账户需要什么样的访问权限？

答案很简单；我们需要用到目前一直在使用的现有管理账户密钥。所有针对 AWS Organizations 的操作都必须通过管理员用户凭证来完成。

一个值得注意的有趣观察点是，AWS Organizations 不能使用你的根账户访问权限来创建。因此，你需要创建一个用户账户，并赋予该用户管理员访问权限，然后你才能操作 AWS Organizations。

一个更深层次的问题是，既然我们当前拥有的凭证只能访问管理账户，那么 Terraform 将如何管理其他 AWS 账户？

要回答这个问题，让我们看一下位于 `pgitops/global/modules/awsaccounts/main.tf` 的 `awsaccounts` 模块中的代码。

```
File: pgitops/global/modules/awsaccounts/main.tf
03: resource "aws_organizations_account" "default" {
04:   name      = var.name
05:   email     = var.email
06:   parent_id = var.parent_id
07:   role_name = "Administrator"
08:   lifecycle {
09:     ignore_changes = [role_name]
10:   }
11: }
代码块 8-4
AWS 账户模块
```

**第 07 行：** 虽然其他行不言自明，但理解这一行发生了什么很重要。每当使用 AWS Organizations 创建一个 AWS 账户时，会在目标账户中创建一个具有管理员权限的默认 IAM 角色，并在管理账户中创建一个对应的 `AssumeRole`。这也被称为组织管理员角色，随后用于通过管理账户凭证访问并在目标账户中创建资源。

![图 8-2](img/524191_1_En_8_Fig2_HTML.png)

图 8-2

所有 AWS 账户的高级视图

通过如下所示，在 `pgitops/global/providers.tf` 中声明以下代码来促成此操作。

```
File: pgitops/global/providers.tf
17: provider "aws" {
18:   # 可在此处设置任何区域，因为 IAM 是一项全球服务
19:   region = var.region
20: }
21:
22: # 用于在身份账户中承担管理员角色的提供商配置。
23: provider "aws" {
24:   assume_role {
25:     role_arn = "arn:aws:iam::${module.identity_account.id}:role/Administrator"
26:   }
27:
28:   alias  = "identity"
29:   region = var.region
30: }
代码块 8-5
使用 Assume Role 为不同账户声明 AWS 提供商
```

**第 17–20 行：** 这是主要的提供商，它将利用提供的管理账户访问密钥（在我们的例子中是 `gitops`）并执行所有神奇的操作。

**第 23–30 行：** 这是我们声明一个别名为 `"identity"` 的不同提供商的地方。此提供商在 **第 25 行** 配置了一个 `assume_role`，该角色将承担在身份账户中创建的 `"Administrator"` IAM 角色，并执行所有请求的操作。

类似地，`prod`、`staging` 和 `development` 账户也配置了不同的提供商，如下代码所示。

```
File: pgitops/global/main.tf
02: module "staging" {
03:   source = "./staging"
04:
05:   account             = "staging"
06:   identity_account_id = module.identity_account.id
07:   domain              = "staging.${var.domain}"
08:
09:   providers = {
10:     aws = aws.staging
11:   }
12:
13: }
14:
16: module "prod" {
17:   source = "./prod"
18:
19:   account             = "prod"
20:   identity_account_id = module.identity_account.id
21:   domain              = var.domain
22:
23:   providers = {
24:     aws = aws.prod
25:   }
26:
27: }
代码块 8-6
在代码中声明 AWS 提供商
```

## 8.3 AWS IAM

既然我们已经了解了如何使用 AWS Organizations 创建账户，让我们深入探讨一下如何创建用户账户，以及如何为他们提供必要的权限来执行所需的操作集合。

![图 8-3](img/524191_1_En_8_Fig3_HTML.png)

图 8-3

AWS Organizations 和用户访问

上图描述了我们最终要实现的目标：

*   所有用户将仅在身份账户中创建。
*   分配给身份账户中用户的权限将是有限的，并由将要创建的组来定义。但是，任何用户都不能在身份账户中执行任何非 IAM 操作。
*   将在每个非身份账户中创建具有预定义权限的 IAM 角色。
*   每个 IAM 用户都需要承担在非身份账户中创建的 IAM 角色。这也称为跨账户 IAM 角色访问。
*   Terraform 也只能访问身份账户，并且需要承担不同账户中的角色以执行所需操作。

### 8.3.1 IAM 用户

如前所述，IAM 用户将在身份账户中创建，并且只能访问身份账户。此后，他们必须承担一个角色，然后才能访问其他账户。

让我们看一下我们如何使用 Terraform 创建 IAM 用户。

```
File: pgitops/global/identity.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
62: module "users" {
63:   for_each = var.users
64:
65:   source = "./modules/awsusers"
66:
67:   user_name = var.users[each.key].username
68:   pgp_key   = file("data/${var.users[each.key].pgp_key}")
69:
70:   groups = var.users[each.key].role == "admin" ? [aws_iam_group.iam_admin.name] : [aws_iam_group.self_manage.name]
71:
72:   providers = {
73:     aws = aws.identity
74:   }
75: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-7
使用 Terraform 创建 AWS IAM 用户
```

**第 63 行：** 遍历我们需要创建的用户的映射表。我稍后会展示用户映射表。

**第 68 行：** 使用 Terraform 创建 IAM 用户时，我们需要一个公钥（Public GPG Key），Terraform 用它来加密每个用户的密码。然后，加密后的密码会显示在控制台上，并且只能由用户有权访问的私钥（Private GPG Key）解密。所有公共 PGP 密钥都需要存储在 `pgitops/global/data` 文件夹下。

**第 70 行：** 在身份账户内，我创建了两个组，根据角色（即 admin/非 admin），用户被动态分配到身份账户中的特定组。

**第 72–74 行：** 在“AWS 提供商”部分，我们看到了 Terraform 将如何在身份账户中承担管理员 IAM 角色。因此，这里我们指定提供商，告知 Terraform 仅在身份账户中执行此模块中编写的所有代码。如果未指定提供商，它将在当前账户（即管理账户）的上下文中执行代码。

让我们看一下 `users` 变量，它是一个与用户相关信息的映射表，如下所示。

```
File: pgitops/global/terraform.auto.tfvars
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
21: users = {
22:   raadha = {
23:     username = "raadha"
24:     pgp_key  = "raadha.pub"
25:     role     = "developer"
26:   },
27:   sita = {
28:     username = "sita"
29:     pgp_key  = "sita.pub"
30:     role     = "admin"
31:   },
32:   padma = {
33:     username = "padma"
34:     pgp_key  = "padma.pub"
35:     role     = "readonly"
36:   }
37: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-8
配置 Users 变量
```

第一层映射是用户名，第二层映射是用户名及其角色，以及分配给该特定用户的 GPG 密钥名称。

我目前定义了三种不同的组织角色，即 `developer`、`admin` 和 `readonly`。稍后我们将在“IAM 角色”部分看到，在具有相应权限的不同环境中，会创建具有所需权限的 IAM 角色，以实现各自角色的访问。

接下来，让我们了解一下 `/modules/awsusers` 幕后发生了什么；`main.tf` 文件的代码如下所示。



# AWS 用户模块实现

## 8.3.1 AWS 用户模块

```
File: pgitops/global/modules/awsusers/main.tf
01: # 使用提供的用户名创建一个 AWS 人工用户
02: resource "aws_iam_user" "default" {
03:   name = var.user_name
04:   tags = {
05:     terraform-managed = "true"
06:   }
07: }
08:
09: # 创建一个登录配置文件，以生成一个由提供的 GPG 密钥加密的临时密码
10: # 强制要求重置密码
11: resource "aws_iam_user_login_profile" "default" {
12:   user                    = aws_iam_user.default.name
13:   pgp_key                 = var.pgp_key
14:   password_reset_required = true
15:   lifecycle {
16:     ignore_changes = [
17:       password_reset_required
18:     ]
19:   }
20: }
21:
22: # 将用户添加到提供的用户组
23: resource "aws_iam_user_group_membership" "default" {
24:   user   = aws_iam_user.default.name
25:   groups = var.groups
26: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-9
```

**L02-07:** 使用特定的用户名创建一个 AWS IAM 用户。

**L11-20:** 每个用户的登录配置文件都需要通过一个临时加密密码来创建，并且该密码在首次访问时必须强制更改。一旦用户访问控制台并更改了密码，用户元数据中的 `password_reset_required` 属性就会变为 `false`。

然而，每当 Terraform 代码有更新时，`password_reset_required` 属性会变为 `true`，导致用户密码被重置。为了避免这种情况，需要在 **L16** 上使用 `ignore_changes` 生命周期属性，该属性表示忽略对 `password_reset_required` 属性的更改。

如果用户忘记了密码，管理员用户将登录控制台并为此用户生成一组新密码。仅仅为了更改用户密码而运行整个 Terraform 代码既不可行也不可取。

**L22-26:** 最后，身份账户中的每个用户都必须映射到至少一个用户组，这将是接下来要探讨的内容。

最后，我们还通过以下代码为身份账户中配置的所有用户强制执行密码策略。

```
File: pgitops/global/identity.tf
01: # 在身份账户中创建密码策略，因为用户只会在此账户中创建
02: resource "aws_iam_account_password_policy" "strict" {
03:   minimum_password_length        = 10
04:   require_lowercase_characters   = true
05:   require_numbers                = true
06:   require_uppercase_characters   = true
07:   require_symbols                = true
08:   allow_users_to_change_password = true
09:
10:   provider = aws.identity
11:
12: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-10
```

### 8.3.2 IAM 用户组

身份账户是所有用户的登录区域。因此，需要为每个用户提供基本权限，以便他们能够访问自己的账户。为此，我创建了两组 IAM 用户组，根据分配给用户的角色，该用户会被添加到相应的用户组中。

让我们来看一下 IAM 管理员用户组。

```
File: pgitops/global/identity.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
38: resource "aws_iam_policy" "iam_admin" {
39:   name   = "IAM Administrator"
40:   policy = file("data/iamadmin.json")
41:
42:   provider = aws.identity
43: }
44:
45: # 创建一个 IAM 管理员用户组
46: resource "aws_iam_group" "iam_admin" {
47:   name = "IAM Administrator"
48:
49:   provider = aws.identity
50: }
51:
52: # 将 IAM 管理员策略附加到用户组
53: resource "aws_iam_group_policy_attachment" "iam_admin" {
54:   group      = aws_iam_group.iam_admin.name
55:   policy_arn = aws_iam_policy.iam_admin.arn
56:
57:   provider = aws.identity
58: }
代码块 8-11
```

**L45–50:** 创建一个名为 IAM Administrator 的 IAM 用户组。

**L38–43:** 分配一个 IAM 策略，其权限由位于 `pgitops/global/data/iamadmin.json` 的文件指定，如下所示。该策略声明对所有 IAM 资源授予所有 IAM 相关权限。

```
File: global/data/iamadmin.json
01: {
02:   "Version": "2012-10-17",
03:   "Statement": [
04:       {
05:           "Sid": "IAMAdmin",
06:           "Effect": "Allow",
07:           "Action": [
08:               "iam:*"
09:           ],
10:           "Resource": "*"
11:       }
12:   ]
13: }
代码块 8-12
```

**L52–58:** 将 IAM 策略附加到 IAM 用户组。

Self-Managed（自管理）用户组允许用户能够使用管理员提供的用户名/密码访问身份账户、更改自己的密码以及下载自己的访问密钥。所有其他操作均被禁止。

Self-Managed 用户组的 Terraform 代码与 IAM Administrator 用户组相同，但策略除外，由于该策略内容过于冗长，此处不展开。因此，策略片段如下所示。

```
File: global/data/self_manage.json
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
13:         {
14:             "Sid": "AllowManageOwnPasswords",
15:             "Effect": "Allow",
16:             "Action": [
17:                 "iam:ChangePassword",
18:                 "iam:GetUser"
19:             ],
20:             "Resource": "arn:aws:iam::*:user/${aws:username}"
21:         },
22:         {
23:             "Sid": "AllowManageOwnAccessKeys",
24:             "Effect": "Allow",
25:             "Action": [
26:                 "iam:CreateAccessKey",
27:                 "iam:DeleteAccessKey",
28:                 "iam:ListAccessKeys",
29:                 "iam:UpdateAccessKey"
30:             ],
31:             "Resource": "arn:aws:iam::*:user/${aws:username}"
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-13
```

**L14–19:** 策略允许用户管理自己的密码。**L20** 明确声明了用户名，这也强化了身份验证。

**L23–30:** 策略允许用户管理自己的 AWS 访问密钥。



### 8.3.3 IAM 角色

在开始讨论如何创建角色之前，让我们先简要了解一下跨账户角色是如何工作的。

![](img/524191_1_En_8_Fig4_HTML.jpg)

**图 8-4**
跨账户 IAM 角色访问

以身份账户中名为 `Admin` 的用户为例，该用户需要登录并在生产账户中执行操作。这一过程是如何实现的呢？

在生产账户中，我们首先需要创建一个名为 `AssumeRoleAdminprod` 的 IAM 角色，并附加现有策略 `arn:aws:iam::aws:policy/AdministratorAccess`。除此之外，我们还需要添加一个角色扮演策略，在该策略中将身份账户 ID 指定为受信任实体。在 Terraform 中，可以通过以下代码实现。

```
01: # 为受信任实体创建一个带 AssumeRole 策略的 IAM 角色
02: resource "aws_iam_role" "default" {
03:   name = "AssumeRoleAdminprod"
04:   assume_role_policy = jsonencode({
05:     Version = "2012-10-17",
06:     Statement = [
07:       {
08:         Effect = "Allow",
09:         Action = "sts:AssumeRole",
10:         Principal = {
11:           "AWS" : "arn:aws:iam::1111111111:root"
12:         }
13:     }]
14:   })
15:   tags = {
16:     terraform-managed = "true"
17:     account           = var.account
18:   }
19: }
20:
21: # 将提供的策略附加到上面创建的 IAM 角色
22: resource "aws_iam_role_policy_attachment" "default" {
23:
24:   policy_arn = ["arn:aws:iam::aws:policy/AdministratorAccess "]
25:   role       = aws_iam_role.default.name
26: }
**代码块 8-14**
AWS IAM 跨账户角色
```

**L02–19:** 在生产账户中，我们首先需要创建一个名为 `AssumeRoleAdminprod` 的 IAM 角色，并附加一个角色扮演策略，该策略在 **L11** 中将身份账户 ID 指定为受信任实体。

**L21–26:** 接着，我们将预定义的策略 arn `arn:aws:iam::aws:policy/AdministratorAccess` 附加到之前创建的 IAM 角色上。

接下来，在身份账户中，我们创建一个名为 `AssumeRolesadmin` 的 IAM 策略，并将其附加到 IAM 用户 `admin` 上，从而仅授权 admin 用户访问生产账户中的 Administrator 角色。实现此功能的示例 Terraform 代码如下所示。

```
02: resource "aws_iam_policy" "default" {
03:   name        = "AssumeRolesadmin"
04:   description = "Allow IAM User to Assume the IAM Roles"
05:   policy = jsonencode({
06:     Version = "2012-10-17",
07:     Statement = [
08:       {
09:         Effect   = "Allow",
10:         Action   = "sts:AssumeRole",
11:         Resource = ["arn:aws:iam::2222222222:role/AssumeRoleAdminprod"]
12:     }]
13:   })
14: }
15:
16: resource "aws_iam_user_policy_attachment" "default" {
17:   user       = "admin"
18:   policy_arn = aws_iam_policy.default.arn
19: }
**代码块 8-15**
AWS IAM 跨账户角色（续）
```

**L02-14:** 我们正在定义 AWS IAM 策略，该策略将允许附加了此策略的用户/组扮演 **L11** 中指定的特定账户内的特定角色。

**L16-19:** 将之前创建的策略附加到特定用户。

**提示**

许多 Terraform 开发者和 AWS IAM 架构师会建议将这些策略附加到用户组而非单个用户，以便进行更好/更广泛的访问管理。本书为简化操作，将策略附加到了用户。

以下代码片段展示了我们如何在 **prod** 账户中创建 AWS IAM 角色，并提供身份账户 ID 以添加为受信任实体。

```
File: pgitops/global/prod/main.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
12: # 创建一个带有托管 ReadOnlyAccess 策略的 AWS 只读角色
13: module "assume_readonly_role" {
14:   source = "./modules/assumerolepolicytrust"
15:
16:   role_name      = "AssumeRoleReadOnly${var.account}"
17:   trusted_entity = "arn:aws:iam::${var.identity_account_id}:root"
18:   policy_arn     = ["arn:aws:iam::aws:policy/ReadOnlyAccess"]
19:   account        = var.account
20:
21: }
22:
23: # 创建一个带有管理员访问策略的管理员角色
24: module "assume_admin_role" {
25:   source = "./modules/assumerolepolicytrust"
26:
27:   role_name      = "AssumeRoleAdmin${var.account}"
28:   trusted_entity = "arn:aws:iam::${var.identity_account_id}:root"
29:   policy_arn     = ["arn:aws:iam::aws:policy/AdministratorAccess"]
30:   account        = var.account
31:
32: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
**代码块 8-16**
在生产账户中创建 AWS IAM 角色
```

为了执行 IAM 角色映射，我们使用了名为 `user_role_mapping` 的局部变量，如下所示。

```
File: pgitops/global/identity.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
80: locals {
81:   user_role_mapping = {
82:     developer = [
83:       module.staging.assume_dev_role_arn,
84:       module.prod.assume_dev_role_arn,
85:       module.dev.assume_admin_role_arn
86:     ],
87:     admin = [
88:       module.staging.assume_admin_role_arn,
89:       module.prod.assume_admin_role_arn,
90:       module.dev.assume_admin_role_arn
91:     ],
92:     readonly = [
93:       module.staging.assume_readonly_role_arn,
94:       module.prod.assume_readonly_role_arn,
95:       module.dev.assume_readonly_role_arn
96:     ]
97:   }
98: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
**代码块 8-17**
user_role_mapping 变量
```

这里，我只是简单地声明了在 users 变量中定义的每个角色应分配哪些 IAM 角色。例如，developer 角色将获得对预发和生产环境中的 dev IAM 角色以及开发环境中的 admin 角色的访问权限。任何担任 developer 角色的用户将自动获得对预发和生产环境的开发人员访问权限，以及开发环境的管理员访问权限。

以下代码通过遍历我们之前看到的 `user_role_mapping` 局部变量，来执行用户与其各自角色之间的映射。

```
File: pgitops/global/identity.tf
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
103: module "user_role_mapping" {
104:   source = "./modules/useriamrolepolicyattachment"
105:
106:   for_each = var.users
107:
108:   roles     = local.user_role_mapping[each.value["role"]]
109:   user_name = each.key
110:
111:   providers = {
112:     aws = aws.identity
113:   }
114:
115:   depends_on = [module.users]
116: }
XXXXXXXXXXXXXXX------SNIPPED-------XXXXXXXXXXXXXXXXXXXXX
**代码块 8-18**
遍历 user_role_mapping 变量
```

表 8-1 有助于总结我如何为不同用户配置 IAM 角色访问权限。

**表 8-1**
权限表

| 用户 | 组织角色 | IAM 角色 |
| --- | --- | --- |
| Sita | admin | AssumeRoleAdminprod |
| | | AssumeRoleAdminstaging |
| | | AssumeRoleAdmindev |
| Padma | readonly | AssumeRoleReadOnlyprod |
| | | AssumeRoleReadOnlystaging |
| | | AssumeRoleReadOnlydev |
| Raadha | developer | AssumeRoleDeveloperprod |
| | | AssumeRoleDeveloperstaging |
| | | AssumeRoleAdmindev |



## 8.4 AWS Route53

在上一章中，我们通过 AWS CLI 在根账户中创建了一个 Route53 区域记录。然而，在本章中，我们将探讨如何使用 Terraform 创建相同的记录，并为每个部署账户创建一个记录，以实现更好的隔离，如下图所示。

![](img/524191_1_En_8_Fig5_HTML.jpg)

**图 8-5**
每个账户的 AWS Route53 托管区域

以下代码展示了如何为预上线账户创建 AWS Route53 区域。

```
File: pgitops/global/main.tf
02: module "staging" {
03:   source = "./staging"
04:
05:   account             = "staging"
06:   identity_account_id = module.identity_account.id
07:   domain              = "staging.${var.domain}"
08:
09:   providers = {
10:     aws = aws.staging
11:   }
12:
13: }
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-19
为预上线环境创建 Route53 托管区域
```

**L07：** 这就是我如何为每个环境传递所需域名值的方式。类似地，对于每个环境，我都传递相应的域名值。

在单个模块文件夹的内部，我是通过在第 **37 行**传递域名值来创建 Route53 区域的，如下所示。

```
File: pgitoos/global/staging/main.tf
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
36: resource "aws_route53_zone" "default" {
37:   name = var.domain
38:
39:   tags = {
40:     Account           = var.account
41:     terraform-managed = "true"
42:   }
43: }
代码块 8-20
继续为预上线环境创建 Route53 托管区域
```

## 8.5 执行全局配置

在全局文件夹下，我只添加了那些只需要创建一次、并且是预上线/生产及开发环境运行所必需的资源。像 IAM 用户及其角色、Route53 记录和 AWS 账户这样的资源只需要创建一次；因此，它们都被分组在一起。将这些资源与我们在上一章中设置的应用程序基础设施一起创建是不可能的，因为诸如用户的访问密钥、Route53 记录和 IAM 角色之类的东西是在不同环境中为应用程序创建整个基础设施所必需的。

因此，我们首先需要确保全局文件夹中的所有 Terraform 代码都先被执行，然后再执行每个环境的代码。此外，在创建环境时需要的一个关键信息是我们需要操作的环境的账户 ID。

例如，在启动开发环境时，我们需要在 infra 文件夹的 Terraform 代码中传递开发环境的账户 ID，其他账户也是如此。我将在执行 infra 文件夹时说明我们为何需要账户 ID。

### 8.5.1 生成 GNU PG 密钥

每个需要访问 AWS 控制台的用户都需要生成一对 GPG 密钥。私钥配置在她的系统中，公钥需要与在不同环境中所需的经批准的访问级别一起共享给管理员。一旦 Terraform 执行完毕，管理员将与每个用户共享加密后的密码字符串，该密码需要在首次登录时更改。用户登录后，她可以下载她的访问密钥来操作 AWS 环境。

让我们为"管理员"用户"sita"走一遍完整的流程，该用户对所有环境拥有管理访问权限。

在继续之前，请确保已按照"先决条件"部分所述安装了 GNU PG。当你执行如下所示的生成密钥命令后，系统会要求你输入真实姓名和电子邮件地址，然后按 O（确定）确认。

之后，系统会提示你输入两次密码短语。

注意

请确保不要丢失密码短语，因为没有它你将无法解密你的密钥。

```
cmd> gpg --generate-key
prompt> Real name: sita
prompt> Email address: test@test.com
prompt> Change (N)ame, (E)mail, or (O)kay/(Q)uit?: O
prompt> Enter passphrase
prompt> Re-enter passphrase
CLI 输出 8-21
生成 GPG 密钥
```

现在让我们保存公钥，以便 Terraform 可以用它来加密你的控制台密码。要保存密钥，首先我们需要列出密钥以了解密钥 ID（如下文中蓝色高亮部分）。获取密钥 ID 后，我们可以将其导出到 data 文件夹中，如下所示。

```
cmd> cd pgitops
cmd> gpg --list-keys
gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
gpg: next trustdb check due at 2024-06-21
/Users/rohitsalecha/.gnupg/pubring.kbx

pub   ed25519 2022-06-22 [SC] [expires: 2024-06-21]
27B6CF62B1352FC30F3F14C6D3B5FCD325AAEC25
uid           [ultimate] sita
sub   cv25519 2022-06-22 [E] [expires: 2024-06-21]
cmd> gpg --export 27B6CF62B1352FC30F3F14C6D3B5FCD325AAEC25 | base64 > global/data/sita.pub
cmd> ls global/data/sita.pub
global/data/sita.pub
CLI 输出 8-22
列出并导出 GPG 公钥
```

注意

类似地，我们需要为其他已定义的用户（即 padma 和 radha）执行相同的操作，并将其公钥保存在 `global/data` 目录中。生成并保存他们的公钥非常重要，因为我需要演示已配置的基于角色的访问控制。

### 8.5.2 配置变量

接下来，我们需要完成的一项重要任务是确保 `pgitops/global/terraform.auto.tfvars` 文件已使用所有值正确配置。

各个环境的电子邮件必须正确配置，并且必须唯一且有效，如下面的示例所示，我将在本书的其余演示中使用这些电子邮件。请务必在继续之前更改这些值；否则你会收到一条错误信息，指出此账户已存在。

警告

这些电子邮件地址必须唯一，并且从未用于创建 AWS 账户；如果使用了任何现有的电子邮件地址，你会收到一条错误信息，指出该电子邮件地址已存在。

```
File: pgitops/global/terraform.auto.tfvars
02: accounts = {
03:   dev = {
04:     name  = "dev"
05:     email = "i+dev@rohitsalecha.com"
06:   },
07:   identity = {
08:     name  = "identity"
09:     email = "i+identity@rohitsalecha.com"
10:   },
11:   prod = {
12:     name  = "prod"
13:     email = "i+prod@rohitsalecha.com"
14:   },
15:   staging = {
16:     name  = "staging"
17:     email = "i+staging@rohitsalecha.com"
18:   }
19: }
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-23
为 AWS 账户配置电子邮件
```

使用与 data 文件夹下存储的公钥完全匹配的用户名和名称来配置用户，如下所示。

```
File: global/terraform.auto.tfvars
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
21: users = {
22:   raadha = {
23:     username = "raadha"
24:     pgp_key  = "raadha.pub"
25:     role     = "developer"
26:   },
27:   sita = {
28:     username = "sita"
29:     pgp_key  = "sita.pub"
30:     role     = "admin"
31:   },
32:   padma = {
33:     username = "padma"
34:     pgp_key  = "padma.pub"
35:     role     = "readonly"
36:   }
37: }
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-24
配置用户及其 GPG 密钥
```

最后，是组织名称和主域名，这应该是你在上一章中选择的子域名或顶级域名。

```
File: pgitops/global/terraform.auto.tfvars
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
39: org_name = "gitops"
40: domain   = "gitops.rohitsalecha.com"
XXXXXXXXXXXXXXX------省略-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-25
添加域名和组织值
```



### 8.5.3 Terraform Cloud 工作空间

接下来，非常重要的步骤是为`global`文件夹配置`Terraform Cloud 工作空间`。关于`global`文件夹中基础设施状态的所有信息现在将在`terraform cloud`中可用。

![](img/524191_1_En_8_Fig6_HTML.jpg)

**图 8-6** Terraform Cloud 全局工作空间

确保你为`全局工作空间`选择的名称也记录在此处。

```
File: pgitops/global/global.hcl
1: workspaces { name = "global" }
2: hostname     = "app.terraform.io"
3: organization = "practicalgitops"
代码块 8-26
全局工作空间配置
```

**第 1 行：** 需要更新`global`文件夹的名称。

接下来，确保你的`AWS 密钥`已配置为环境变量。对于`全局工作空间`，我们只需要在`variables`部分配置`AWS 密钥`，不需要其他内容。这些密钥属于我们最初创建的管理员用户`gitops`。

![](img/524191_1_En_8_Fig7_HTML.jpg)

**图 8-7** 在工作空间中配置 AWS 密钥

**注意：** 此处使用的账户不应与现有的`AWS 组织根账户`关联，它应该是一个全新的账户。

### 8.5.4 Terraform 应用

现在，我们已经准备好执行`terraform apply`，让我们遵循以下流程：首先将更改推送到一个分支，创建一个`PR`，审查`PR`，然后将分支合并到`master`。

```
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
(use "git add <file>..." to update what will be committed)
(use "git restore <file>..." to discard changes in working directory)
modified:   global/data/padma.pub
modified:   global/data/raadha.pub
modified:   global/data/sita.pub
modified:   global/terraform.auto.tfvars
no changes added to commit (use "git add" and/or "git commit -a")
cmd> git checkout -b global1
Switched to a new branch 'global1'
cmd(global1)> git add .
cmd(global1)> git commit -m “first commit”
cmd(global1)> git push --set-upstream origin global1
CLI 输出 8-27
推送全局代码
```

更改推送后，你应该能在`github.com`上看到消息。

![](img/524191_1_En_8_Figb_HTML.png)

让我们点击`比较并创建拉取请求`开始流程。

一旦`PR`创建完成，你应该会看到以下屏幕。

![](img/524191_1_En_8_Fig8_HTML.png)

**图 8-8** 请求合并的 PR 界面

片刻之后，它将开始执行`Terraform 计划`并在我们的`Github 评论`中显示以下内容，我们可以审查完整的计划。

![](img/524191_1_En_8_Fig9_HTML.jpg)

**图 8-9** 在 PR 中审查 Terraform 计划

一旦`PR`被合并，`terraform apply`将开始执行。`应用`完成后，`Terraform 输出`将类似于以下内容。

![](img/524191_1_En_8_Fig10_HTML.png)

**图 8-10** Terraform 输出

### 8.5.5 Terraform 输出

让我们理解每个`terraform`输出项。

#### 账户 ID

需要记下这些`账户 ID`，因为我们稍后在执行`infra`文件夹时，需要将每个环境的账户 ID 配置为`Terraform`变量。

此外，一旦你看到此输出，你将收到来自 Amazon 的欢迎邮件，发送到为账户创建指定的每个电子邮件地址。

#### 链接

这里提供的链接只是为了标记`身份账户 ID URL`以进行登录，以及需要假设进入不同账户的各个`角色`。

#### 域名服务器

此处提供的`域名服务器`需要更新到你的`DNS 记录`中，如下所示，针对每个账户。

```
{
"dev": {
"domain": "dev.gitops.rohitsalecha.com",
"name_servers": "ns-1337.awsdns-39.org.\nns-1988.awsdns-56.co.uk.\nns-42.awsdns-05.com.\nns-654.awsdns-17.net."
},
"prod": {
"domain": "gitops.rohitsalecha.com",
"name_servers": "ns-1046.awsdns-02.org.\nns-1921.awsdns-48.co.uk.\nns-214.awsdns-26.com.\nns-706.awsdns-24.net."
},
"staging": {
"domain": "staging.gitops.rohitsalecha.com",
"name_servers": "ns-1040.awsdns-02.org.\nns-1595.awsdns-07.co.uk.\nns-303.awsdns-37.com.\nns-807.awsdns-36.net."
}
}
代码块 8-28
DNS 域名服务器
```

因此，作为一个示例，要更新`生产账户 DNS 服务器`，我需要针对`gitops.rohitsalecha.com`添加以下`NS 记录`：

- `ns-1046.awsdns-02.org.`
- `ns-1921.awsdns-48.co.uk.`
- `ns-214.awsdns-26.com.`
- `ns-706.awsdns-24.net.`

![](img/524191_1_En_8_Fig11_HTML.png)

**图 8-11** 配置域名服务器

#### 用户

接下来，`users`块的输出包含用户的加密临时密码及其可假设的角色。作为一个例子，让我们查看管理员`Sita`的详细信息。

```
"sita":{
"role_arns_assigned": [
"arn:aws:iam::1xxxxxxxx9:role/AssumeRoleAdminstaging",
"arn:aws:iam::2xxxxxxxx2:role/AssumeRoleAdminprod",
"arn:aws:iam::9xxxxxxxx97:role/AssumeRoleAdmindev"
],
"temp_password": "wV4Dg8bNTGnmb5USAQdA8+383VwQHuVL3HJ4YXF4tlnRAYgOVSmJU9fHHV7R1UUwzKJgvFoJi7y+4784x4muIYeO+kialt/6QfgB8iHPCxedgXovISPJzhYgw8ArlOoJ1FABBwEMkLPQrwCqZE+d3ZKuwtOBsP7j4xAPYepnY6IBOxj55DiW04VdRLGzaaosLwthHkT5CSPXcrpfhHxpyfFeb2a70i8pXOn5SnJEw8pCA=="
}
代码块 8-29
示例用户输出
```

让我们使用之前生成的`GPG 密钥`来解密密码。

```
cmd> export GPG_TTY=$(tty)
cmd> echo "<base64_encoded_password>" | base64 -d | gpg --decrypt
CLI 输出 8-30
解密密码
```

使用控制台上输出的密码以及`链接`部分提供的`身份 URL`，你现在可以使用临时密码登录`AWS 控制台`。首次登录时，系统会提示你更改密码，必须立即执行。身份验证成功后，下载密钥并使用以下命令在`CLI`上配置`AWS 配置文件`。

```
cmd> aws configure --profile sita
prompt> AWS Access Key ID : AKIAXXXXXXXXXXXXXXXXXXX
prompt> AWS Secret Access Key : o9PxxxxxxxxxxxxxxxxxxxxxxxxxUc
prompt> Default region name : us-east-2
prompt> Default output format : json
CLI 输出 8-31
配置 Sita 的 AWS 配置文件
```

**注意：** 为了观察访问控制的效果，你需要对所有其他用户重复上述所有步骤。

### 8.5.6 可能的问题

这是一个相当复杂的设置，因为涉及许多变量，并且在大多数情况下，可能需要多次执行`terraform`，因此这里仅强调一些你可能遇到的可能问题。

#### 电子邮件已存在

```
│ Error: error waiting for AWS Organizations Account (identity) create: unexpected state 'FAILED', wanted target 'SUCCEEDED'. last error: EMAIL_ALREADY_EXISTS
│
│   with module.identity_account.aws_organizations_account.default,
│   on modules/awsaccounts/main.tf line 3, in resource "aws_organizations_account" "default":
│    3: resource "aws_organizations_account" "default" {
CLI 输出 8-32
电子邮件已存在错误
```

这是一个典型错误，如果你使用的电子邮件地址已经与一个`AWS 账户`绑定，就会出现此错误。每个`AWS`账户需要一个电子邮件地址，因此全局范围内的任何重复都可能导致此错误。

因此，解决方案是更改`pgitops/global/terraform.auto.tfvars`文件中的电子邮件地址并推送更改。



#### 未找到 AWS 订阅

```
│ 错误：创建 Route53 托管区域时出错：OptInRequired：该 AWS 访问密钥 ID 需要该服务的订阅
│   status code: 403, request id: 671818a6-464f-4815-b56a-da2c74b3555c
│
│   位于 module.staging.aws_route53_zone.default，
│   位于 staging/main.tf 第 36 行，在 resource "aws_route53_zone" "default" 中：
│   36: resource "aws_route53_zone" "default" {
CLI 输出 8-33
未找到 AWS 订阅错误
```

如果你遇到此错误，请遵循以下解决方案。

此问题的解决方案简单得令人难以置信：只需使用管理账户的根电子邮件地址和密码登录你的 AWS 账户，然后重新运行 Terraform 代码。

你可以像这里所示，非常简单地选择 Terraform 工作空间中的 **操作➤启动新运行**。

![](img/524191_1_En_8_Fig12_HTML.jpg)

图 8-12
从 Terraform Cloud 运行 apply

如果你遇到的错误并非上述场景，最佳解决方案就是在谷歌上搜索，因为要涵盖所有不同的场景是不可能的。

## 8.6 EKS 授权

像使用 MySQL/PostgreSQL 的 RDS 或使用 Kubernetes 规范的 EKS 这类服务，在独立于 AWS 部署时，它们有自己的一套身份验证机制。然而，一旦 AWS 提供了这些服务，对这些服务的身份验证和授权有时就会由 AWS IAM 出于统一性的目的进行管理，甚至覆盖。

采用统一/标准的身份验证方法非常重要，AWS 对此也极力强调。

同样在 AWS EKS 中，对 Kubernetes 集群的身份验证是通过 AWS IAM 进行的，而不是利用现有的 Kubernetes 身份验证方法。我们将探讨 EKS 采用的以下不同身份验证机制：

1.  **客户端身份验证** – 对`kubectl`到 AWS EKS 的身份验证。
2.  **节点身份验证** – 节点如何认证并加入 EKS 集群。
3.  **Pod 身份验证** – 在 EKS 上运行的各个 Pod 如何向 AWS 进行身份验证。我们将在下一章中探讨这一点。

### 8.6.1 EKS 客户端身份验证

![](img/524191_1_En_8_Fig13_HTML.jpg)

图 8-13
EKS 客户端身份验证

上图高度概括了如何使用 AWS IAM 身份验证来认证用户，以及如何使用 Kubernetes RBAC（基于角色的访问控制）来实现授权。以下是身份验证和授权过程的要点：

*   AWS IAM 将 IAM 用户或 IAM 角色识别为 AWS 身份标识符。因此，在使用`kubectl`进行身份验证时，标识符信息会与由"`aws eks get-token`"生成的身份验证令牌一起首先传递给 API 服务器。如果你还记得，这也是在`kubernetes.tf`文件中配置的同一个命令，我们在其中声明了 Kubernetes 提供程序。
*   EKS API 服务器将此信息中继给 AWS IAM 并执行验证。此验证过程即为身份验证。
*   一旦身份验证成功，EKS API 服务器就会检查`aws-auth` ConfigMap，该映射存储了 IAM 角色映射到 Kubernetes 组的信息。基于此信息，它授权 AWS 身份访问集群。

这就是任何客户端（无论是`kubectl`还是 terraform）访问 Kubernetes 集群时需要执行的流程。在我们的案例中，我们将 AWS 身份实现为 IAM 角色，而不是 IAM 用户。

以下是相同的 AWS-Auth ConfigMap，其中显示了我们在 global 文件夹中为 dev 账户创建的 IAM 角色与 Kubernetes 组之间的映射关系。

```
apiVersion: v1
data:
mapRoles: |
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
- rolearn: arn:aws:iam::XXXXXXXXXXX:role/AssumeRoleEKSAdmindev
username: admin
groups:
- admin
- rolearn: arn:aws:iam::XXXXXXXXXXX:role/AssumeRoleEKSDeveloperdev
username: developer
groups:
- developer
- rolearn: arn:aws:iam::XXXXXXXXXXX:role/AssumeRoleEKSReadOnlydev
username: readonly
groups:
- readonly
kind: ConfigMap
metadata:
name: aws-auth
namespace: kube-system
代码块 8-34
AWS ConfigMap（示例）
```

以下代码是用于生成上述 ConfigMap 的模板。

```
文件: pgitops/infra/rolebindings.tf
2: data "aws_caller_identity" "current" {}
3:
4: locals {
5:
6:   # 创建 AWS-AUTH
07:   aws_auth_configmap_yaml = <<-EOT
08:   ${chomp(module.eks.aws_auth_configmap_yaml)}
09:       - rolearn: arn:aws:iam::${data.aws_caller_identity.current.id}:role/AssumeRoleAdmin${var.environment}
10:         username: admin
11:         groups:
12:           - system:masters
13:       - rolearn: arn:aws:iam::${data.aws_caller_identity.current.id}:role/AssumeRoleDeveloper${var.environment}
14:         username: developer
15:         groups:
16:           - developer
17:       - rolearn: arn:aws:iam::${data.aws_caller_identity.current.id}:role/AssumeRoleReadOnly${var.environment}
18:         username: readonly
19:         groups:
20:           - readonly
21:   EOT
22:
23: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-35
在 Terraform 中创建 AWS ConfigMap
```

**L09-12：** 我们首先获取 Terraform 正在执行的当前账户的 ID，这也是配置的同一个环境。我们对 IAM 角色的名称进行了模板化以匹配环境。在此，我们将 Admin IAM 角色映射到`system-masters`，这是 Kubernetes 中的默认管理员组。因此，任何承担此角色的用户都将以管理员权限访问 Kubernetes 集群。

**L13-16：** 此处我们将 Developer IAM 角色与 Kubernetes 中创建的 developer 组关联起来。因此，任何承担此角色的用户都将以开发人员权限访问 Kubernetes 集群。只读组也实现了相同的机制。

以下代码展示了我们如何使用 Terraform 创建 developer 角色和 RoleBinding，并将其分配给"developer"组。

```
文件: infra/rolebindings.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
27: resource "kubernetes_role_v1" "developer" {
28:   metadata {
29:     name      = "developer"
30:     namespace = kubernetes_namespace_v1.app.metadata.0.name
31:   }
32:
33:   rule {
34:     api_groups = ["*"]
35:     resources  = ["pods", "deployments", "services", "ingresses", "namespaces", "jobs", "daemonset"]
36:     verbs      = ["*"]
37:   }
38: }
39:
40: resource "kubernetes_role_binding_v1" "developer" {
41:   metadata {
42:     name      = "developer"
43:     namespace = kubernetes_namespace_v1.app.metadata.0.name
44:   }
45:   role_ref {
46:     api_group = "rbac.authorization.k8s.io"
47:     kind      = "Role"
48:     name      = "developer"
49:   }
50:   subject {
51:     kind      = "Group"
52:     name      = "developer"
53:     api_group = "rbac.authorization.k8s.io"
54:   }
55: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-36
Kubernetes 角色绑定
```

**L27-31：** 此处我正在创建 developer 角色，并为其分配开发人员在访问 Kubernetes 集群时可能需要的特定权限。

**L40-55：** 此处我们将 developer 角色绑定到一个名为"developers"的组，该组也映射到了`aws-auth` ConfigMap 中。

类似地，我也在同一文件中创建了 readonly 组。



### 8.6.2 EKS 节点认证

节点认证是通过安装在节点服务器上的 `kubelet` 工具进行的。然而，它仍然需要一个特定的 AWS 身份，因为所有认证仅通过 AWS IAM 进行，而不是传统上用于节点认证的任何 X509 证书。

让我们再次查看示例 `aws-auth` ConfigMap，以更好地理解节点认证的工作原理，如下所示。

```
apiVersion: v1
data:
mapRoles: |
- rolearn: arn:aws:iam::XXXXXXXXXXX:role/app-eks-node-group-20220208122024106100000003
username: system:node:{{EC2PrivateDNSName}}
groups:
- system:bootstrappers
- system:nodes
- rolearn: arn:aws:iam::XXXXXXXXXXX:role/system-eks-node-group-20220208122024106000000002
username: system:node:{{EC2PrivateDNSName}}
groups:
- system:bootstrappers
- system:nodes
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
kind: ConfigMap
metadata:
name: aws-auth
namespace: kube-system
代码块 8-37
应用后的 AWS ConfigMap
```

这里我们可以看到，映射关系是在一个特定的 IAM 角色和 Kubernetes 默认组 `system:bootstrappers` 与 `system:nodes` 之间建立的，这些组具有加入和管理工作节点的权限。

这个 IAM 角色是由 EKS 模块创建的，并且拥有非常特定的权限，允许加入主节点。

因此，当 `kubelet` 需要向 AWS IAM 进行认证时，它将使用这个特定的 IAM 角色作为 AWS IAM 的 AWS 身份进行认证。

在此前可以理解，`aws_auth` ConfigMap 是一个极其关键的资源，因此我将其单独创建，如下所示。

```
文件: pgitops/infra/rolebindings.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
091: resource "kubectl_manifest" "aws_auth" {
092:   yaml_body = <<YAML
093: apiVersion: v1
094: kind: ConfigMap
095: metadata:
096:   labels:
097:     app.kubernetes.io/managed-by: Terraform
098:   name: aws-auth
099:   namespace: kube-system
100: ${local.aws_auth_configmap_yaml}
101: YAML
102:
103:   depends_on = [module.eks]
104:
105: }
代码块 8-38
实现 AWS-Auth ConfigMap
```

研究 apply 和 destroy 期间生成的 terraform plan 非常重要，因为它表明了资源被创建/销毁的大致顺序。在这两种情况下，顺序都极其重要，而 `depends_on` 元属性起到了关键作用。

例如，如果我们没有像 `L10` 所示的那样，将 `resource.kubectl_manifest.aws_auth` 添加为命名空间创建/销毁的依赖资源，那么 terraform 会在销毁命名空间之前愉快地销毁 `aws_auth` ConfigMap，这将导致错误，并且需要手动销毁命名空间。

```
文件: pgitops/infra/app.tf
03: resource "kubernetes_namespace_v1" "app" {
04:   metadata {
05:     annotations = {
06:       name = var.org_name
07:     }
08:     name = var.org_name
09:   }
10:   depends_on = [module.eks, resource.kubectl_manifest.aws_auth]
11: }
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
代码块 8-39
AWS-AUTH ConfigMap 与命名空间的依赖关系
```

`L10:` 在创建命名空间之前显式定义了对 `aws_auth` ConfigMap 的依赖。

> **注意**  
> 同样值得注意的是，我创建 `aws-auth` ConfigMap 的方式并非标准的 Terraform 格式。我使用的是名为 `kubectl_manifest` 的第三方提供程序，其详细文档可在此处找到：[`https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/resources/kubectl_manifest`](https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/resources/kubectl_manifest)。
>
> 当需要像使用 `kubectl` 工具（例如 `kubectl apply -f k8s.yaml`）那样直接执行 yaml 文件时，就会使用此提供程序。

### 8.6.3 提供程序配置

在上一章中，我们通过使用访问密钥 ID 和秘密访问密钥简单配置 AWS 提供程序，将身份作为 AWS 用户传递。由于我在同一账户内创建资源，这种方法效果很好。

但是，这里我们的所有用户都是在身份账户中创建的，而所有资源都需要在各自环境的账户中创建。因此，如果我们需要使用身份账户访问其他账户，则必须执行跨账户 IAM 角色访问，因此，如下所示，在 `L51-52` 的 `assume_role` 部分指定了 IAM 角色 ARN。

```
文件: pgitops/infra/providers.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
47: locals {
48:   assume_role_arn = "arn:aws:iam::${var.assume_role_account_id}:role/AssumeRoleAdmin${var.environment}"
49: }
50: provider "aws" {
51:   assume_role {
52:     role_arn = local.assume_role_arn
53:   }
54:   region = var.region
55: }
代码块 8-40
跨账户提供程序配置
```

被访问的角色是为每个环境创建的管理员 IAM 角色。因此，只有有权访问此 IAM 角色的用户才能执行这些 Terraform 文件。在我们的示例中，用户 Sita 需要将其访问密钥配置到 Terraform Cloud 的 staging 和 prod 工作空间中。然而，在大多数情况下，也可以创建一个 Terraform 用户并为其分配 IAM 管理员角色或任何特定的高权限角色。

变量 `var.assume_role_account_id` 是一个新增的变量，它持有需要访问的角色的账户 ID 值。因此，当我们在 prod 环境中运行时，需要用 prod 账户 ID 来填充此值，依此类推。

但是，此变量的默认值将是开发环境的值，并且需要添加到 `terraform.auto.tfvars` 文件中，如下所示。

```
文件: pgitops/infra/terraform.auto.tfvars
42: assume_role_account_id = "5XXXXXXXXXXXX5"
代码块 8-41
添加开发环境账户 ID

对于 prod 和 staging 环境，此值需要添加到相应 Terraform Cloud 工作空间的变量部分，我们将在准备执行基础设施变更时看到这一点。

在 `pgitops/infra/kubernetes.tf` 文件中，我们还需要更新 `aws eks get-token` 命令，以传入角色 arn 从而能够假定该角色，如 `L12-13` 所示。

```
文件: infra/kubernetes.tf
03: provider "kubernetes" {
04:   host                   = module.eks.cluster_endpoint
05:   cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)
06:   exec {
07:     api_version = "client.authentication.k8s.io/v1alpha1"
08:     command     = "aws"
09:     args = [
10:       "eks",
11:       "get-token",
12:       "--role-arn",
13:       local.assume_role_arn,
14:       "--cluster-name",
15:       module.eks.cluster_id
16:     ]
17:   }
代码块 8-42
在 Kubernetes 提供程序中添加 Assume Role 配置
```

## 8.7 执行基础设施

现在让我们开始在不同环境中的部署应用程序及其相关基础设施。我们将首先在本地系统上部署到开发环境，然后将变更迁移到 staging 和 prod 环境，这些变更将从 Terraform Cloud 工作空间执行。



### 8.7.1 AWS 配置文件

在继续之前，我们需要确保所有已创建用户（即 Sita、Padma 和 Raadha）的 AWS 配置文件已配置完成。以下是我为 Sita 配置的示例 AWS 凭证文件，其中包含承担不同账户角色的能力。Padma 和 Raadha 也需要进行同样的配置。

```
[sita]
aws_access_key_id = AKIAxxxxxxxxxxWMX
aws_secret_access_key = o9PRxxxxxxxxxxxxxxxxxxxxxxxxxWfUc
[sita-dev]
role_arn = arn:aws:iam::9xxxxxxxxx97:role/AssumeRoleAdmindev
source_profile = sita
[sita-prod]
role_arn = arn:aws:iam::2xxxxxxxxx42:role/AssumeRoleAdminprod
source_profile = sita
[sita-staging]
role_arn = arn:aws:iam::1xxxxxxxxx9:role/AssumeRoleAdminstaging
source_profile = sita
```

代码块 8-43：Sita 的 AWS 凭证文件

你需要根据 Terraform Cloud 全局工作区中显示的输出来更新你的账户号码。让我们使用以下命令测试这些配置文件是否已正确配置。

> **注意：** 在进行基础设施配置时，我们将全部使用 Sita 的访问密钥，因为她拥有管理员权限。我们随时可以创建一个 terraform 用户并赋予其这些权限。

```
cmd> export AWS_PROIFLE=sita
cmd> aws sts get-caller-identity
{
"UserId": "AIDAWG4C7562DXE4Y3C3Q",
"Account": "4xxxxxxxxxx0",
"Arn": "arn:aws:iam::4xxxxxxxxxx0:user/sita"
}
cmd> export AWS_PROFILE=sita-prod
cmd> aws sts get-caller-identity
{
"UserId": "AROATOK7P4B7EGWNWTDXN:botocore-session-1656261720",
"Account": "2xxxxxxxxxxx2",
"Arn": "arn:aws:sts::2xxxxxxxxxxx2:assumed-role/AssumeRoleAdminprod/botocore-session-1656261720"
}
```

代码块 8-44：访问所有已配置的 AWS 配置文件

### 8.7.2 开发环境

让我们首先启动我们的开发环境，但在执行此操作之前，请确保 `pgitops/infra/terraform.auto.tfvars` 文件中的 `assume_role_account_id` 变量值已填入开发账户 ID。

```
cmd> cd pgitops/infra
cmd> export AWS_PROFILE=sita-dev
cmd> terraform init
cmd> terraform validate
cmd> terraform apply --auto-approve
```

代码块 8-45：设置开发环境

Terraform apply 执行大约需要 15 分钟，而在 terraform apply 完成后，DNS 传播还需要另外 5 分钟。以下是我们可以看到应用程序启动并运行的帖子。

![](img/524191_1_En_8_Fig14_HTML.jpg)

图 8-14：开发环境启动并运行

### 8.7.3 预发布环境

打开你的 terraform cloud 预发布工作区，并确保以下变量已正确配置。

`AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY` 应该是 sita 用户的，因为她有权承担所有账户的管理员角色。

`assume_role_account_id` 变量必须填入预发布账户 ID。

![](img/524191_1_En_8_Fig15_HTML.png)

图 8-15：在预发布工作区中添加承担角色账户 ID 变量

接下来，让我们创建一个名为 staging 的新分支，然后提交代码。由于这是我们首次创建 staging 分支，并且我们已在开发环境中测试了所有功能，terraform apply 将根据 `.github/workflows/infra-staging.yaml` 中设置的工作流规则直接运行：

```
cmd> git status
On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
(use "git add ..." to update what will be committed)
(use "git restore ..." to discard changes in working directory)
modified:   infra/terraform.auto.tfvars
no changes added to commit (use "git add" and/or "git commit -a")
cmd> git checkout -b staging
cmd(staging)> git add .
cmd(staging)> git commit -m "deploying to staging"
cmd(staging)> git push --set-upstream origin staging
```

预发布环境已上线！

![](img/524191_1_En_8_Fig16_HTML.jpg)

图 8-16：预发布环境已启动

### 8.7.4 生产环境

现在让我们创建并合并 PR，然后将变更部署到生产环境！

![](img/524191_1_En_8_Fig17_HTML.jpg)

图 8-17：用于生产环境部署的 PR

生产环境已上线！

![](img/524191_1_En_8_Fig18_HTML.jpg)

图 8-18：生产环境已启动

## 8.8 EKS 访问控制

现在所有三个环境都已上线，让我们看看在生产 EKS 环境中是如何实现访问控制的。

在继续之前，为了更好地理解，让我们总结一下用户及其角色。

**表 8-2 AWS 用户 Kubernetes 权限**

| 用户 | 角色 | K8s 权限 |
| --- | --- | --- |
| Sita | 管理员 | 对所有资源执行任何操作 |
| Raadha | 开发者 | 对 pods、deployments、services、ingresses、namespaces、jobs、daemonsets 执行任何操作 |
| Padma | 只读 | 仅对 pods、deployments、services、ingresses、namespaces、jobs、daemonsets 执行读取操作 |

让我们通过执行以下命令来了解 Sita 的访问控制。由于她是管理员，她拥有完全访问权限。

```
cmd> export AWS_PROFILE=sita-prod
cmd> aws eks --region us-west-1 update-kubeconfig --name gitops-us-west-1-prod
cmd> kubectl auth can-i get nodes
yes
cmd> kubectl auth can-i create pod
yes
cmd> kubectl auth can-i get secrets -n gitops
yes
```

CLI 输出 8-46：在 prod 环境中测试 Sita 的 Kubernetes 认证

让我们切换配置文件到 Raadha，并观察到她作为开发者，仅对 `gitops` 命名空间中的有限资源拥有读/写访问权限。

```
cmd> export AWS_PROFILE=radha-prod
cmd> aws eks --region us-west-1 update-kubeconfig --name gitops-us-west-1-prod
cmd> kubectl auth can-i get nodes
no
cmd> kubectl auth can-i create pod
no
cmd> kubectl auth can-i create pod -n gitops
yes
cmd> kubectl auth can-i get secrets -n gitops
no
```

CLI 输出 8-47：在 prod 环境中测试 Radha 的 Kubernetes 认证

现在让我们切换配置文件，查看 Padma 拥有的访问权限，该权限是只读的，并且也仅限于 `gitops` 命名空间。

```
cmd> export AWS_PROFILE=padma-prod
cmd> aws eks --region us-west-1 update-kubeconfig --name gitops-us-west-1-prod
cmd> kubectl auth can-i get nodes
no
cmd> kubectl auth can-i create pod -n gitops
no
cmd> kubectl auth can-i get pod -n gitops
yes
cmd> kubectl auth can-i get pod
no
```

CLI 输出 8-48：在 prod 环境中测试 Padma 的 Kubernetes 认证

## 8.9 清理

由于本章我们使用了 3 倍的资源，因此最好进行适当的清理。在接下来的章节中，我们将不再需要预发布和生产环境，因为我们将会专注于安全和可观测性等不同方面。因此，最好销毁所有环境，我们将在后续章节中重新启动它们。

### 8.9.1 开发环境

开发环境是从本地机器创建的；因此，我们只需要执行以下命令来销毁它。

```
cmd> export AWS_PROFILE=sita-dev
cmd> cd pgitops/infra
cmd> terraform destroy --auto-approve
```

CLI 输出 8-49：销毁开发环境

> **注意：** 如果在任何时候 Terraform 无法销毁，请查阅附录 A，其中提供了手动删除资源的步骤。

### 8.9.2 预发布/生产环境

预发布和生产环境需要从 Terraform Cloud 工作区中销毁，如下所示，通过导航到 *设置 ➤ 销毁与删除*。生产环境也需要执行类似的步骤。

![](img/524191_1_En_8_Fig19_HTML.png)

图 8-19：销毁预发布环境

> **注意：** 如果在任何时候 Terraform Cloud 销毁时出错，请查阅附录 B，其中提供了手动删除资源的步骤。如果这不起作用，请遵循附录 A。

*全局环境也可以以相同的方式销毁；但是，请暂时保留，因为我们将在接下来的两章中用到它。因此，请保持全局工作区不变。*



## 8.10 本章小结

在这一长篇章节中，我们看到了如何使用 AWS IAM 在 AWS 环境中实现访问控制，以及如何在 AWS EKS 环境中通过 Terraform 完全实现访问控制，并且这一切都是在完全自动化的 Git 控制方式下完成的。

在下一章中，我们将探讨云环境中其他一些必要的安全措施，例如密钥加密、HTTPS 重定向、网络隔离、服务控制策略、为基础设施即代码实施安全扫描，以及运行在 EKS 上的 Pod 如何安全地访问 AWS 服务！

