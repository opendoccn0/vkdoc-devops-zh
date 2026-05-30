# aws_instance.apache2_server 将被销毁

- resource "aws_instance" "apache2_server" {

XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX

}

计划：0 个新增，0 个变更，1 个销毁。

输出变更：

- `ip_address` = "13.58.114.103" -> null

`aws_instance.apache2_server`: 正在销毁... [id=i-03ad2902551bfd91d]

`aws_instance.apache2_server`: 仍在销毁中... [id=i-03ad2902551bfd91d, 10s 已过去]

`aws_instance.apache2_server`: 仍在销毁中... [id=i-03ad2902551bfd91d, 20s 已过去]

`aws_instance.apache2_server`: 仍在销毁中... [id=i-03ad2902551bfd91d, 30s 已过去]

`aws_instance.apache2_server`: 销毁完成，耗时 35s

应用完成！资源：0 个新增，0 个变更，1 个销毁。

CLI 输出 3-27

注释掉 EC2 实例后执行代码

```
从上面的输出可以清晰地看到，Terraform 销毁了我们的 EC2 实例，但没有销毁与其关联的安全组。

最后，让我们销毁所有资源，以避免产生不必要的费用。
```

```
cmd> cd chapter3/infra/iteration3

cmd> terraform destroy --auto-approve
```

CLI 输出 3-28

Terraform 销毁所有资源

```
### 3.7.1 Terraform 销毁保护

销毁 Terraform 资源是一条单行道；一旦销毁，除了重新创建之外，别无他法。对于像 EC2 服务器或 Docker 容器这样的不可变资源来说，这通常不是问题；事实上，它们被设计为在所有场景下都具有灵活性，甚至包括意外删除。

然而，某些可变资源，比如数据库服务器，**必须防止意外删除**。通过 AWS CLI 和 GUI 控制台有多种方法可以实现这一点，但如何使用 Terraform 来实现呢？

答案是使用生命周期元参数，如下面代码中**第 80–82 行**所示。

注意：此代码不在代码库中，仅在此处用于演示目的。
```

```
63: resource "aws_instance" "apache2_server" {

64:   ami           = data.aws_ami.ubuntu.id

65:   instance_type = var.instance_type

66:   vpc_security_group_ids = [module.http_sg_ingress.sg_id,

67:     module.generic_sg_egress.sg_id,

68:   module.ssh_sg_ingress.sg_id]

69:   key_name  = var.ssh_key_name

70:   user_data = file("scripts/user_data.sh")

71:   tags = {

72:     env  = var.environment

73:     Name = "ec2-${local.name-suffix}"

74:   }

75:

76:   depends_on = [

77:     module.generic_sg_egress

78:   ]

79:

80:   lifecycle {

81:     prevent_destroy = true

82:   }

83:

84: }
```

代码块 3-29

Terraform 防止销毁的生命周期元参数

```
在这里，当我们执行 `terraform destroy` 时，由于生命周期元参数，Terraform 会拒绝销毁我们的 EC2 实例，如下面的输出所示。
```

```
cmd> terraform destroy --auto-approve

XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX

╷

│ 错误：实例无法被销毁

│

│   在 main.tf 第 63 行：

│   63: resource "aws_instance" "apache2_server" {

│

│ 资源 `aws_instance.apache2_server` 设置了 `lifecycle.prevent_destroy`，但计划要求销毁此资源。为避免此错误并继续执行计划，请禁用 `lifecycle.prevent_destroy` 或使用 `-target` 标志缩小计划范围。
```

CLI 输出 3-30

Terraform 应用删除保护

```
要删除该资源，我们需要将布尔值从 `true` 改为 `false`：`prevent_destroy = false`。

因此，通过这种方式，可以避免意外删除。

## 3.8 Terraform 配置漂移

**漂移**（Drift）意味着偏离正常状态，这与**Terraform 配置漂移**的概念非常契合。当我们执行 `apply` 时，实际上是将 `*.tf` 文件中定义的**期望状态**迁移到 `*.tfstate` 文件中存储的**当前状态**。`*.tf` 文件中定义和管理的所有资源都可以由 Terraform 管理，但如果是通过 Terraform 创建的资源，在 Terraform 之外对这些资源进行了更改，情况会怎样呢？例如，如果我们有一个使用 Terraform 创建了安全组的 EC2 实例，然后我们从 GUI 编辑其中一个安全组，添加一条新规则。Terraform 在这种场景下会如何应对？

Terraform 会尝试让 `.tfstate` 文件中当前存储的状态与云上实际创建的配置保持一致。

让我们通过一个实际例子来理解 Terraform 具体如何进行这种协调。

为此，我们需要访问 AWS GUI，并使用迭代 #3 的代码启动 EC2 实例。

首先，通过执行以下命令，使用 Terraform 启动我们的 EC2 实例。
```

```
cmd> export AWS_PROFILE=gitops

cmd> cd chapter3/infra/iteration3

cmd> terraform apply --auto-approve
```

CLI 输出 3-31

执行 Terraform 迭代 #3

```
现在，让我们进入 AWS GUI 控制台，搜索并导航到“安全组”部分，如下图所示。

![](img/524191_1_En_3_Fig2_HTML.jpg)

图 3-2

在 AWS GUI 中访问安全组

在此部分，我们可以看到 Terraform 创建的所有规则。现在，我们需要编辑 `http` 安全组。

1.  选择 `http_sg_ingress` 规则。

2.  点击“操作”选项卡，然后点击“编辑入站规则”。

![](img/524191_1_En_3_Fig3_HTML.jpg)

图 3-3

从 AWS GUI 编辑安全组

在编辑界面中：

1.  点击“添加规则”。

2.  选择“自定义 TCP”，输入端口号 8080，并将 CIDR 设置为 `0.0.0.0/0`。

3.  点击“保存规则”。

![](img/524191_1_En_3_Fig4_HTML.jpg)

图 3-4

添加端口 8080 作为额外的安全组规则

通过查看以下界面，确认规则已成功添加。

![](img/524191_1_En_3_Fig5_HTML.jpg)

图 3-5

规则编辑确认

这个添加操作是通过 GUI 手动完成的。让我们回到终端，现在执行 `terraform plan`，如下所示。
```

```
cmd> terraform plan

XXXXXXXXXXXXXXX------内容已省略-------XXXXXXXXXXXXXXXXXXXXX

注意：Terraform 之外的对象已发生更改

Terraform 检测到自上次 "terraform apply" 以来，在 Terraform 外部进行了以下更改：
```