# aws_instance.apache2_server will be destroyed
- resource "aws_instance" "apache2_server" {
- ami                                  = "ami-00399ec92321828f5" -> null
- arn                                  = "arn:aws:ec2:us-east-2:871811778330:instance/i-0a2a8acd8cd1385c5" -> null
- associate_public_ip_address          = true -> null
- availability_zone                    = "us-east-2b" -> null
- cpu_core_count                       = 1 -> null
- cpu_threads_per_core                 = 1 -> null
- disable_api_termination              = false -> null
- ebs_optimized                        = false -> null
- get_password_data                    = false -> null
- hibernation                          = false -> null
- id                                   = "i-0a2a8acd8cd1385c5" -> null
- instance_initiated_shutdown_behavior = "stop" -> null
- instance_state                       = "running" -> null
- instance_type                        = "t2.micro" -> null
- ipv6_address_count                   = 0 -> null
- ipv6_addresses                       = [] -> null
- monitoring                           = false -> null
- primary_network_interface_id         = "eni-038a548d78778b9c6" -> null
- private_dns                          = "ip-172-31-16-189.us-east-2.compute.internal" -> null
- private_ip                           = "172.31.16.189" -> null
- public_dns                           = "ec2-34-209-221-82.us-east-2.compute.amazonaws.com" -> null
- public_ip                            = "34.209.221.82" -> null
- secondary_private_ips                = [] -> null
- security_groups                      = [
- "default",
] -> null
- source_dest_check                    = true -> null
- subnet_id                            = "subnet-3abb6842" -> null
- tags                                 = {
- "env" = "dev"
} -> null
- tags_all                             = {
- "env" = "dev"
} -> null
- tenancy                              = "default" -> null
- user_data                            = "7bdaf2f31b2272f40c05104fc1ce987cdcdbafd5" -> null
- vpc_security_group_ids               = [
- "sg-f32c11d8",
] -> null
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
Plan: 0 to add, 0 to change, 1 to destroy.
Do you really want to destroy all resources?
Terraform will destroy all your managed infrastructure, as shown above.
There is no undo. Only 'yes' will be accepted to confirm.
Enter a value: yes
aws_instance.apache2_server: Destroying... [id=i-0a2a8acd8cd1385c5]
aws_instance.apache2_server: Still destroying... [id=i-0a2a8acd8cd1385c5, 10s elapsed]
aws_instance.apache2_server: Still destroying... [id=i-0a2a8acd8cd1385c5, 20s elapsed]
aws_instance.apache2_server: Still destroying... [id=i-0a2a8acd8cd1385c5, 30s elapsed]
aws_instance.apache2_server: Destruction complete after 37s
Destroy complete! Resources: 1 destroyed.
CLI Output 3-13
Terraform 销毁命令输出
```

**注意**  
从现在开始，为了节省篇幅并避免让你翻过多页面来跳过 Terraform 命令的输出，除了少数必要的地方，我将完全省略它们（Terraform 命令的输出）。

**提示**  
我们可以使用 `--auto-approve` 标志来避免在每次运行 `terraform apply` 和 `terraform destroy` 时手动输入 `yes`。以下是完整的命令：

`terraform apply --auto-approve`

`terraform destroy --auto-approve`



## 3.5 第二次迭代

既然我们已经看到了第一次迭代的完整执行过程，包括 `terraform init`、`plan`、`apply` 和 `destroy`，那么让我们试着理解这次迭代存在的问题。第一次迭代的问题如下：

1.  我们必须使用额外的命令来识别机器的 IP 地址。
2.  我们的机器仍然无法通过公共互联网访问，因为我们没有应用安全组。
3.  所有值（如区域、实例类型和环境）都是硬编码的，如果我们想要更改它们，就必须修改主代码，这是不推荐的。
4.  我们还希望为所有资源采用通用的命名约定，以便更容易识别它们属于哪个区域和环境。
5.  目前，我们使用的 AMI ID 也是硬编码的，我们希望获取最新版本的 Ubuntu，为此我们需要查阅 AWS 文档，这是一个相当手动化的过程。

我们如何解决上述问题？以下是对应问题按相同顺序的答案：

1.  我们将使用 Terraform 的输出变量。
2.  我们将创建新的安全组。
3.  我们将使用一个名为 `terraform.auto.tfvars` 的单独文件来存储我们的变量。
4.  我们将利用*局部*变量，在其中组合多个变量，并使用表达式语言语法来实现统一的命名约定。
5.  我们将使用 Terraform 中的 *data* 元素来获取最新的 Ubuntu AMI。

让我们查看代码！由于代码块越来越大，我将它们进行分解。

### 3.5.1 Terraform 变量

就像每种编程语言一样，Terraform 也支持可以保存值的变量。有多种方式可以通过 `.tfvars` 文件将变量传递给 Terraform，以及如下所示的变量声明语法。

```
文件：chapter3\infra\iteration2\main.tf
01：# 变量声明
02：variable "environment" {
03：  description = "环境，例如 uat、prod 或 dev"
04：  type        = string
05：}
06：
07：variable "region" {
08：  description = "我们希望部署的区域"
09：  type        = string
10：}
11：
12：variable "instance_type" {
13：  description = "EC2 实例类型"
14：  type        = string
15：}
16：
17：locals {
18：  name-suffix = "${var.region}-${var.environment}"
19：}
代码块 3-15
包含变量声明的 main.tf 文件
```

```
文件：chapter3\infra\iteration2\terraform.auto.tfvars
1: environment   = "dev"
2: region        = "us-east-2"
3: instance_type = "t2.micro"
代码块 3-14
包含变量和值的 terraform.auto.tfvars 文件
```

**L01–15：** 我们现在在 `main.tf` 中声明不同类型的变量，并将它们的值声明在一个名为 `terraform.auto.tfvars` 的文件中。如果我们想要修改诸如 EC2 实例类型、环境或区域等属性，我们只需要修改 `terraform.auto.tfvars` 文件即可。当执行 `terraform apply` 命令时，该文件会被自动导入，因此我们无需在命令行上指定任何内容。

Terraform 支持多种变量格式，例如数字、列表、映射和布尔值。

**L17–19：** 如果我们想向变量添加表达式，比如添加后缀/前缀，那么我们可以使用 `locals` 声明，在其中声明支持表达式语法的变量。这里，我们声明了一个名为 `name-suffix` 的变量，它是区域和环境的拼接，中间用连字符连接。

### 3.5.2 Terraform 数据源

在使用 Terraform 时，可能会出现多种需要从已有资源或存储库读取数据的情况。`data` 就是我们需要声明的，以便执行任何此类读取操作。

```
文件：chapter3\infra\iteration2\main.tf
38：# 获取 Ubuntu 20.04 AMI ID 的数据元素
39：data "aws_ami" "ubuntu" {
40：  most_recent = true
41：  filter {
42：   name   = "name"
43：   values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
44：  }
45：  filter {
46：    name   = "virtualization-type"
47：    values = ["hvm"]
48：  }
49：  # Canonical 组织的 AWS ID
50：  owners = ["099720109477"]
51：}
代码块 3-16
用于读取操作的 data 声明使用
```

**L38-51：** 使用 `resources` 元素，我们可以在 Terraform 中执行创建/更新/删除操作，但读取操作呢？如前所述，在 Terraform 执行过程中，可能会出现需要*读取*云提供商中现有资源数据的情况。这可以通过对名为 `aws_ami` 的资源应用 `data` 元素来实现。由于 AWS 有数百个 AMI（Amazon Machine Images）ID，我们使用 `filter` 和 `owner` 元素应用一个过滤器，将范围缩小到我们需要的。

### 3.5.3 Terraform 资源

资源是需要声明的实际基础设施对象，是整个工具的核心。这里，我们声明了两个资源：安全组和一个 EC2 实例。

```
文件：chapter3\infra\iteration2\main.tf
53：# 创建包含入站/出站规则的安全组
54：resource "aws_security_group" "public_http_sg" {
55：  name = "public_http_sg-${local.name-suffix}"
56：
57：# 允许所有入站流量到端口 80
58：  ingress {
59：    from_port   = 80
60：    to_port     = 80
61：    protocol    = "tcp"
62：    cidr_blocks = ["0.0.0.0/0"]
63：  }
64：
65：# 允许从互联网连接到 EC2
66：  egress {
67：    from_port   = 0
68：    to_port     = 65535
69：    protocol    = "tcp"
70：    cidr_blocks = ["0.0.0.0/0"]
71：  }
72：
73：  tags = {
74：    "Environment" = var.environment
75：    "visibility"  = "public"
76：  }
77：}
代码块 3-17
安全组资源创建定义
```

**L53-77：** 我们声明了用于创建安全组的资源，该资源声明了两条规则：一条入站规则，允许来自世界任何地方对端口 80 的入站通信；一条出站规则，允许 EC2 机器连接到外部世界。正是通过这条规则，我们才能够从互联网访问我们的 EC2 机器。你可能觉得难以理解为什么我要添加 `egress` 规则。EC2 机器为什么要与外部世界通信呢？简单的答案是：为了联系 Ubuntu 软件包仓库，下载 Apache2 服务器软件包！

```
文件：chapter3\infra\iteration2\main.tf
79：# AWS EC2 资源创建
80：resource "aws_instance" "apache2_server" {
81：  ami                    = data.aws_ami.ubuntu.id
82：  instance_type          = var.instance_type
83：  vpc_security_group_ids = [aws_security_group.public_http_sg.id]
84：  user_data = "${file("user_data.sh")}"
85：  tags = {
86：    env  = var.environment
87：    Name = "ec2-${local.name-suffix}"
88：  }
89：}
代码块 3-18
AWS EC2 实例创建
```

**L80-89：** 之前已经讨论过 EC2 的资源定义；不过，这里有一个细微的变化，我们在 L81 上修改了向 `ami` 参数传递值的方式。我们现在用之前声明的数据源中的 AMI ID 来填充该值。我们还在 L83 上添加了对之前添加的安全组 ID 的引用。



### 3.5.4 Terraform 输出

`output` 变量允许我们检索通过 `terraform` 脚本创建的任何资源的任何属性。

```
File: chapter3\infra\iteration2\main.tf
91: # 输出公网 IP 地址
92: output "ip_address" {
93:   value = aws_instance.apache2_server.public_ip
94: }
代码块 3-19
包含公网 IP 的 Terraform 输出声明
```

**第 91-94 行：** 此处，我们正在检索之前看到的 `terraform` 状态中 `public_ip` 变量的值。

让我们使用以下命令执行此 `terraform` 脚本，并测试一切是否按预期工作。为简洁起见，此处仅显示与该部分相关的输出。

```
cmd> export AWS_PROFILE=gitops
cmd> terraform init
cmd> terraform plan
cmd> terraform apply --auto-approve
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
应用完成! 资源: 2 个已添加, 0 个已变更, 0 个已销毁。
输出:
ip_address = "52.13.99.15"
cmd> curl -I http://34.217.31.143
HTTP/1.1 200 OK
日期: 星期三, 2021 年 11 月 3 日 14:29:54 GMT
服务器: Apache/2.4.41 (Ubuntu)
最后修改: 星期三, 2021 年 11 月 3 日 14:27:59 GMT
ETag: "2aa6-5cfe33780883b"
接受范围: bytes
内容长度: 10918
内容编码: vary
内容类型: text/html
cmd> terraform destroy --auto-approve
命令行输出 3-20
执行迭代 #2 脚本
```

因此，我们现在能够访问我们的 EC2 机器，并使用 `terraform` 变量、数据源和 `terraform` 输出对代码进行一些改进！

## 3.6 迭代 #3

在第二次迭代中，我们从编码角度进行了一些改进；然而，仍缺少一些东西，并且需要引入一些最佳实践。以下是我们需要解决的问题和建议：

1.  我们仍在安全组中缺少 SSH 规则，因此无法通过 SSH 连接到您的 EC2 实例。
2.  安全组资源代码变得重复，大量信息保持相同或使用不多。因此，最好有一种方法可以抽象这些信息，只关注所需内容。这种抽象还应该是可复用的。
3.  到目前为止，我们一直使用单个 `.tf` 文件来添加所有功能；然而，随着我们不断增加新功能，代码会变得庞大，将所有内容放在一个文件中会带来问题。
4.  我们需要确保在 EC2 实例启动之前总是先创建安全组，因为如果安全组未定义，我们的启动脚本 `user_data.sh` 将无法工作。

我们将如何解决上述问题？以下是对应问题的答案，顺序与列出的问题相同：

1.  我们需要创建一个新的 SSH 安全组，并将端口映射到 SSH 端口 22。
2.  由于我们现在重复创建安全组，可以将其**模块化**。`Terraform` 允许将通用功能作为模块加载，这大致相当于一个函数。函数接受输入并产生输出。我们将看到 `terraform` 模块也做了几乎相同的事情。
3.  如果我们需要继续添加更多功能，作为最佳实践，我们需要将代码分离到不同的文件中。
4.  通过使用输入变量和模块输出，我们可以隐式定义依赖关系。在 `Terraform` 中，我们可以通过两种方式定义依赖关系：隐式和显式。
    *   使用输入/输出变量，可以使依赖关系隐式化。
    *   使用 `depends_on` 关键字，我们可以使依赖关系更明确，以影响执行顺序。我们将在接下来的章节中通过实际案例更详细地探讨这个关键字的作用。

这组新变更不仅是代码层面的变更，更是我们编写代码的完全不同的结构。让我们看看此处展示的结构。

*   `variables.tf` 和 `terraform.auto.tfvars` 文件包含输入变量及其值。
*   `output.tf` 包含所有需要在 CLI 输出中看到的输出变量。
*   `provider.tf` 包含提供者定义和依赖关系信息。
*   `main.tf` 文件包含使用不同资源和数据元素对我们需求的实际实现。
*   `modules` 文件夹包含我们定义的不同模块。每个模块由以下文件组成：
    *   `main.tf` – 包含需要创建的资源的实现和声明
    *   `variables.tf` – 包含 `main.tf` 中定义变量的输入变量声明
    *   `output.tf` – 可能需要的输出信息，例如资源的 `id` 编号
*   scripts 文件夹包含需要执行的启动/用户数据脚本。

```
cmd> cd chapter3/infra/iteration3
cmd> tree -a
.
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
3 个目录, 9 个文件
命令行输出 3-21
迭代 #3 的新结构
```



### 3.6.1 Terraform 模块

Terraform 中的模块可以看作是命令式语言中函数的原始等价物。我们将一组通用的资源创建功能组合成一个独立的单元，以实现可重用性。这是让 Terraform 具备可重用性的唯一方式。

在 Terraform 中进行模块声明时，必须使用 `module` 关键字替代 `resource` 关键字，并且必须指定 `source`（来源），`source` 可以接受多种不同的值，例如文件夹/目录路径、GIT URL、HTTP/HTTPS URL 或任何 FQDN（完全限定域名）语法。这里，我们将值传递给输入变量。

让我们仔细看看 `main.tf` 文件和 `module` 目录下的文件，以了解所做的更改。

```
文件: chapter3\infra\iteration3\main.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
19:
20: # HTTP 入站安全组模块
21: module "http_sg_ingress" {
22:   source         = "./modules/securitygroup"
23:
24:   sg_name        = "http_sg_ingress"
25:   sg_description = "允许来自任何地方的 80 端口"
26:   environment    = var.environment
27:   type           = "ingress"
28:   from_port      = 80
29:   to_port        = 80
30:   protocol       = "tcp"
31:   cidr_blocks    = ["0.0.0.0/0"]
32: }
33:
34: # 通用出站安全组模块
35: module "generic_sg_egress" {
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
46: }
47:
48: # SSH 入站安全组模块
49: module "ssh_sg_ingress" {
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
60: }
61:
62: # AWS EC2 资源创建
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
79: }
代码块 3-22
模块声明与调用
```

**L21–32：** 由于安全组资源将被多次调用，我们创建了一个模块，并在 **L22** 上使用 `source` 关键字指定了模块的位置。

**L66–68：** 安全组模块的输出，即安全组 ID，被传递给 EC2 资源。

**L69：** 添加我们上一章通过 GUI 创建的 SSH 密钥的名称。变量 `ssh_key_name` 保存密钥的名称，其值在 `terraform.auto.tfvars` 文件中定义。

**L76–78：** 声明了 `depends_on` 元变量，在此我们明确设置了 `module.generic_sg_egress` 模块的依赖关系，因为我们需要在服务器启动之前创建出站规则。

接下来，让我们看看安全组模块的 `main.tf` 文件，其中包含安全组创建功能的完整实现。

```
文件: chapter3\infra\iteration3\modules\securitygroup\main.tf
01: # AWS 安全组定义
02: resource "aws_security_group" "security_group" {
03:   name        = var.sg_name
04:   description = var.sg_description
05:   tags = {
06:     "Environment" = var.environment
07:   }
08: }
09:
10: # AWS 安全组规则定义
11: resource "aws_security_group_rule" "security_group_rule" {
12:   type              = var.type
13:   from_port         = var.from_port
14:   to_port           = var.to_port
15:   protocol          = var.protocol
16:   cidr_blocks       = var.cidr_blocks
17:   security_group_id = aws_security_group.security_group.id
18: }
代码块 3-23
模块实现代码
```

**L02–08：** 与我们之前看到的创建安全组的原始代码相比，我们声明了两个资源而不是一个资源。这是 Terraform 的最佳实践，因为它有助于轻松解耦：我们将安全组及其规则分别声明。所以这里，我们首先单独声明安全组。

**L11–18：** 我们为上述安全组声明规则，并在 **L17** 上将对已创建安全组的引用分配给它。

`variables.tf` 和 `outputs.tf` 文件分别包含此模块的输入变量和输出变量。

让我们开始行动，使用以下命令执行此 Terraform 脚本。

**注意**

在运行以下命令之前，请确保您拥有上一章创建的密钥，因为我们将需要它通过 SSH 连接到我们的 EC2 实例。

```
cmd> export AWS_PROFILE=gitops
cmd> cd chapter3/infra/iteration3
cmd> terraform init
cmd> terraform plan
cmd> terraform apply --auto-approve
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
应用完成! 资源: 7 个已添加, 0 个已更改, 0 个已销毁。
输出:
ip_address = "18.222.72.137"
cmd> curl -I http://18.222.72.137
HTTP/1.1 200 OK
Date: Mon, 08 Nov 2021 09:40:48 GMT
Server: Apache/2.4.41 (Ubuntu)
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
cmd> chmod 600 gitops.pem
cmd> ssh -i gitops.pem ubuntu@18.222.72.137
主机 '18.222.72.137 (18.222.72.137)' 的真实性无法确认。
ECDSA 密钥指纹为 SHA256:xucxKFUDt0z+dCxJ3R+SM0NcEANaosTtGLLUV8Tlcgc。
您确定要继续连接吗 (yes/no/[fingerprint])? yes
欢迎使用 Ubuntu 20.04.3 LTS (GNU/Linux 5.11.0-1020-aws x86_64)
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
CLI 输出 3-24
执行第 3 次迭代的代码
```



## 3.7 选择性销毁

有时我们可能不希望销毁整个基础设施，而仅仅销毁其中一小部分。例如，在前面的例子中，我们希望销毁已创建的 EC2 实例，但保留已声明的安全组。

实现这一目标的最佳方法是注释掉我们希望销毁的部分，然后执行 `terraform apply`。

注意：`//` 和 `#` 是 Terraform 编译器可接受的注释符号。

让我们通过一个实际示例来理解其工作原理。打开 `iteration3` 文件夹中的 `main.tf` 文件，并按照下图所示，注释掉 `main.tf` 文件中的 `apache2_server` 资源以及 `output.tf` 文件中的输出变量。

```
File: chapter3\infra\iteration3\output.tf
1: // # 输出公有 IP 地址
2: // output "ip_address" {
3: //   value = aws_instance.apache2_server.public_ip
4: // }
代码块 3-26
注释掉 Terraform 输出声明
```

```
File: chapter3\infra\iteration3\main.tf
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
61:
62: # AWS EC2 资源创建
63: // resource "aws_instance" "apache2_server" {
64: //   ami           = data.aws_ami.ubuntu.id
65: //   instance_type = var.instance_type
66: //   vpc_security_group_ids = [module.http_sg_ingress.sg_id,
67: //     module.generic_sg_egress.sg_id,
68: //   module.ssh_sg_ingress.sg_id]
69: //   key_name  = var.ssh_key_name
70: //   user_data = file("scripts/user_data.sh")
71: //   tags = {
72: //     env  = var.environment
73: //     Name = "ec2-${local.name-suffix}"
74: //   }
75:
76: //   depends_on = [
77: //     module.generic_sg_egress
78: //   ]
79: // }
代码块 3-25
注释掉 EC2 声明
```

接下来，按照以下命令操作，并观察在执行 `terraform apply` 后 EC2 实例被销毁。

```
cmd> export AWS_PROFILE=gitops
cmd> cd chapter3/infra/iteration3
cmd> terraform apply --auto-approve
XXXXXXXXXXXXXXX------已截断-------XXXXXXXXXXXXXXXXXXXXX
Terraform 使用所选提供商生成了以下执行计划。资源操作通过以下符号指示：
- 销毁
Terraform 将执行以下操作：
