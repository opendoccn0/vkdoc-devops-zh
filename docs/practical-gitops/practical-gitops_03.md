# 2. AWS 简介

## 2.1 前提条件

本章将介绍 `AWS CLI`，因此，为了使用 `CLI` 登录，我们需要安装 `awscli` 工具。你可以按照 `AWS` 官方文档提供的说明，在你喜欢的操作系统上安装该工具：

-   [`https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.xhtml`](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.xhtml)
-   我目前使用的是 `AWS CLI 版本 2.7.9`。

**注意** 本书中的所有代码仅适用于 `AWS CLI 版本 2.X` 及以上版本。



## 2.2 AWS 简介

本章我们将介绍最流行的云服务提供商之一——AWS（Amazon Web Services）。本章也将为下一章打下基础；因此，即使你已经熟悉 AWS，也请至少浏览一遍本章内容。

我热爱历史，所以在解释某个主题之前，我总喜欢先回顾一下使用这项新技术之前的历史背景，因为我认为这有助于更好地理解事物。上一章，我们了解了 IT 基础设施从裸金属服务器到 Docker 容器以及运行在 AWS 云上的 EC2 实例的演变过程。我们还讨论了裸金属基础设施甚至基础设施资源虚拟化所面临的挑战。但在这里，我想特别谈谈基础设施资源面临的最重要挑战之一——**可伸缩性**。

想象一下，你是一家销售一些很棒产品的电商网站的基础设施主管。这家网站因其受欢迎程度，白天需求很高，而到了夜晚，需求则大幅减少。具体来说，白天大约需要七到八台服务器来承载负载，而到了晚上，只需两到三台服务器就足以维持网站运行。面对这样的需求，你该如何进行伸缩？购买十台服务器，却只让它们运行 12 小时？无论从运营角度还是资本支出角度来看，这都可能成本高昂。

现在，假设有一个“云上”的组织给了你一根魔法棒，让你能“嗖”的一下（或许是通过一条命令）创建和销毁服务器。你只需登录到他们的控制台，点击几下，或输入一些命令（本章中我们都会看到），瞧，你的服务器就已经准备好部署了！

这就是广为人知的“云计算”的力量。这种能力使得我们的需求更具**可伸缩性**，我们可以按需创建和销毁任意数量的服务器，并且只需按使用量付费。

AWS（Amazon Web Services）是最流行的“云计算”服务提供商之一，其提供的主要服务之一就是**弹性计算云**，通常被称为 **EC2**，这是一个构思非常巧妙的名字。EC2 机器可以根据我们的选择配置操作系统、一系列 CPU、内存以及许多其他配置。

让我们直接开始，使用 AWS GUI 和 CLI 接口在 AWS 上创建我们自己的 EC2 机器。为什么我们要同时使用这两种方式？如前所述，我需要收集特定的信息集，以便在下一章继续编写我们的 Terraform 脚本。我希望你能对这些信息有所了解，这样你编写 Terraform 脚本时会更容易。

### 2.2.1 创建 AWS 账户

首先，我们来创建 AWS 账户。如果你已有一个账户，可以随意跳过本节。导航至网址 [`https://aws.amazon.com/free`](https://aws.amazon.com/free)，使用电子邮件地址和强密码创建一个新账户。使用免费账户将提供为期 12 个月的 300 美元免费额度，但某些我们可能使用的服务（如 AWS EKS 和 AWS Route53）除外。注册时，你还需要输入信用卡信息。

**注意**

现阶段提供成本估算会有点困难，因为我不确定你会让资源保持运行多长时间。所有资源都按小时计费，因此，这完全取决于你让 EKS/RDS 运行多少小时。假设你边看书边操作，并在探索完毕后迅速删除资源。在这种情况下，费用大约在 15 美元或更多。

**提示**

你可以使用不同的电子邮件地址来管理多个 AWS 账户。如果你担心要监控的邮箱太多，许多电子邮件提供商允许你为同一个邮箱创建别名。例如，如果你使用 Gmail，可以使用电子邮件子地址技巧创建一个账户，如 `someone+gitops@gmail.com`，这对 AWS 来说是一个新账户，但所有通信都会发送到 `someone@gmail.com`，帮助你用一个收件箱管理多个账户。

创建账户后，你将以 **root** 用户身份登录 AWS。强烈建议在你的 root 账户上启用双因素认证，并创建一个具有所需权限的单独用户。图 2-1 是浏览网址 `https://console.aws.amazon.com/iamv2/home#/home` 时，遵循最佳实践后应看到的屏幕。

![](img/524191_1_En_2_Fig1_HTML.png)

**图 2-1** 预期的 IAM 控制面板

要启用的另一个非常重要的功能是 **Cost Explorer**，可通过浏览 `https://console.aws.amazon.com/billing/home?#/tags` 并点击**启用 Cost Explorer** 来启用，如下所示。尽管我们使用的是免费套餐账户，但这将帮助我们更详细地分析支出。

![](img/524191_1_En_2_Fig2_HTML.png)

**图 2-2** 启用 Cost Explorer

通过导航至 `https://console.aws.amazon.com/iamv2/home#/users` 并点击**添加用户**来创建一个新用户。确保启用编程访问和密码访问，如下所示。

![](img/524191_1_En_2_Fig3_HTML.png)

**图 2-3** 添加用户界面

接下来，点击**权限**，选择**直接附加现有策略**，并附加**Administrator Access**，如下所示。

![](img/524191_1_En_2_Fig4_HTML.png)

**图 2-4** 附加策略和权限界面

接下来，点击**标签**并添加一个标签，例如 `Name=Gitops`。然后，点击**审核**，你将看到最终界面，如下所示。

**提示**

有没有想过为什么建议不要使用 root 用户？原因之一是你无法在 **root** 账户上定义**权限**。因此，创建一个新用户并为其分配权限至关重要。

![](img/524191_1_En_2_Fig5_HTML.png)

**图 2-5** 创建用户最终界面

最后，点击**创建用户**完成设置。你应该能看到如下所示的界面。

![](img/524191_1_En_2_Fig6_HTML.png)

**图 2-6** 访问密钥下载界面

通过下载 CSV 文件保存**访问密钥**，我们后续会用到。确保将此文件存储在安全位置，因为它包含极其敏感的信息。



### 2.2.2 登录 AWS 账户

接下来，我们将分别通过用户界面（UI）和命令行界面（CLI）使用新用户进行登录。

打开 CSV 文件，并在浏览器窗口中复制“控制台登录链接”。请将此链接加入书签，因为我们后续将一直使用它来登录账户，不再需要以“root”用户身份登录。

![](img/524191_1_En_2_Fig7_HTML.png)

图 2-7 访问密钥 CSV 文件

使用创建的凭证登录 AWS 账户。

![](img/524191_1_En_2_Fig8_HTML.jpg)

图 2-8 AWS 登录界面

现在，让我们通过执行以下命令并输入相关信息（根据我们之前下载的 CSV 文件）来配置 AWS CLI 配置文件。

```
cmd> aws configure --profile gitops
AWS Access Key ID [None]: AKIATLYRVHDFIBCUOUEA
AWS Secret Access Key [None]: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Default region name [None]: us-east-2
Default output format [None]: json
CLI 输出 2-1
AWS CLI 配置文件配置
```

执行以下命令，确认我们配置的信息是否正确。

```
cmd> aws sts get-caller-identity --profile gitops
{
"UserId": "AIDATLYRVHDFFW7RHDCIP",
"Account": "231428405450",
"Arn": "arn:aws:iam::231428405450:user/gitops"
}
CLI 输出 2-2
AWS CLI 登录确认
```

现在，我们的账户已创建完毕，接下来我们创建一个 EC2 机器，这是 AWS 提供的虚拟机服务。

## 2.3 创建 EC2 机器 – 图形界面

一切就绪后，让我们通过图形界面（GUI）或 AWS 控制台创建第一台 EC2 机器，以便更好地理解云计算的能力。

### 2.3.1 默认区域选择

在 AWS 中，对于大多数服务来说，选择区域非常重要。本书中的所有操作说明均以**俄亥俄州（us-east-2）**作为默认区域。因此，在进行任何步骤之前，请确保从右上角的下拉框中将区域选择为俄亥俄州，如下图所示。

注意

AWS 区域的选择完全是任意的，因为本书中将探讨的所有服务在每个区域都可用。选择哪个区域完全取决于用户自己的偏好；但是，一旦做出选择，请继续使用该区域，因为 AWS EKS、RDS、OpenSearch 等服务是区域特定的。

![](img/524191_1_En_2_Fig9_HTML.jpg)

图 2-9 AWS 默认区域选择界面

登录后，在顶部的搜索栏中输入术语 `ec2`，如下图所示。

![](img/524191_1_En_2_Fig10_HTML.jpg)

图 2-10 AWS 搜索栏 EC2 界面

您将看到 EC2 启动控制台，您可以点击“启动实例”按钮，如下图所示。

![](img/524191_1_En_2_Fig11_HTML.jpg)

图 2-11 AWS 启动实例界面

页面将导航到一个区域，您可以在其中选择启动虚拟机所需的基础操作系统，如下图所示。

![](img/524191_1_En_2_Fig12_HTML.jpg)

图 2-12 选择基础操作系统界面

### 2.3.2 实例类型选择

向下滚动，直到看到 **Ubuntu** 镜像，然后点击 **选择**，如下图所示。

需要注意的一点是，用黄色高亮显示的 AMI ID 是 `ami-00399ec92321828f5`。

![](img/524191_1_En_2_Fig13_HTML.jpg)

图 2-13 选择 Ubuntu 操作系统界面

在下一个界面中，我们需要选择虚拟机的配置。为了节省成本，我们暂时选择 `t2.micro` 实例，如下图所示，然后点击 **下一步：配置实例详情**。

![](img/524191_1_En_2_Fig14_HTML.jpg)

图 2-14 实例选择界面

提示

在 AWS 中，CPU 选择是最重要的方面，因为 RAM 和带宽都取决于它。CPU 越高，RAM 和带宽也就越高。但是，您可能会发现某些内存优化的实例不遵循此规则。

### 2.3.3 实例配置

在此界面中，我们可以配置实例级别的详细信息，例如它属于哪个网络，以及启动时需要安装什么。如下面的截图所示，实例的部署配置了默认的 VPC（虚拟私有云）。

这里无需任何操作；我们只需要向下滚动到一个非常重要的部分。

![](img/524191_1_En_2_Fig15_HTML.jpg)

图 2-15 VPC 选择界面

现在，我们需要配置实例，使其在启动时在端口 `80` 上运行 Apache2 Web 服务器。这可以通过在“用户数据”部分使用脚本添加设置 Apache2 服务器的命令来实现，如图 2-16 所示。

提示

“用户数据”部分是一个地方，您可以使用相应操作系统的脚本，通过必要的依赖项来“引导”您的服务器。*nix 系统使用 `Bash`，Windows 系统使用 `PowerShell`。

```
文件：chapter2\user_data.sh
1: #!/bin/bash
2:
3: sudo apt update -y
4: sudo apt install apache2 -y
代码块 2-3
用户数据脚本
```

步骤 1：将上述脚本添加到“用户数据”部分。

步骤 2：点击“下一步：添加存储”。

![](img/524191_1_En_2_Fig16_HTML.jpg)

图 2-16 用户数据脚本配置

### 2.3.4 实例存储

下一部分是添加**存储**，即添加一个单独的磁盘来存储任何数据。这里我们保持默认设置，然后点击 **下一步：添加标签**。

![](img/524191_1_En_2_Fig17_HTML.jpg)

图 2-17 存储配置界面

### 2.3.5 标签

添加标签非常重要，尤其是在云环境中工作时。如果您还记得，在创建新账户时，我曾要求您启用一个名为**启用：成本管理器**的设置。此功能在很大程度上依赖标签来为我们提供正确的账单信息。

除了账单，标签还能帮助我们进行精细选择，然后应用于身份验证、授权、配置和终止。因此，让我们点击**添加标签**并添加一个简单的标签。

![](img/524191_1_En_2_Fig18_HTML.jpg)

图 2-18 添加标签界面

我们添加如下所示的标签。

- `名称: gitops-ec2`
- `环境: 测试`

添加标签后，点击**下一步：配置安全组**。

![](img/524191_1_En_2_Fig19_HTML.jpg)

图 2-19 添加名称和环境标签界面

### 2.3.6 安全组

接下来是从安全角度来看非常重要的部分，我们在此配置要在 EC2 机器上开放的端口/服务。下面的截图显示 AWS 建议开放 SSH 端口以进行远程登录。

提示

如果您熟悉 Windows 中的**Windows 防火墙**或 Linux 中的 `iptables`（即我们只允许特定端口在机器上监听），那么安全组在功能上几乎类似。这是 AWS 确保**默认情况下**没有不安全服务运行的方式。

![](img/524191_1_En_2_Fig20_HTML.jpg)

图 2-20 添加安全组界面

但是，我们要安装 Apache2 Web 服务器，默认情况下它在端口 `80` 上运行。因此，我们也需要允许端口 `80` 进行监听，为此需要添加一条规则来允许端口 `80`。

步骤 1：为安全组起一个好名字，我们将其命名为 `gitops-ec2-external`。

步骤 2：添加一条规则，允许来自所有 IP `0.0.0.0/0` 的端口 `80` 访问；只需从下拉框中选择 **HTTP** 即可。

步骤 3：点击**审核和启动**。

![](img/524191_1_En_2_Fig21_HTML.jpg)

图 2-21 配置安全组端口 80 和 22



### 2.3.7 SSH 密钥对生成

这是最终的检查界面，我们可以在此审阅到目前为止配置的所有信息。待所有信息审阅完毕后，您可以点击`Launch`（启动），如下所示。

![](img/524191_1_En_2_Fig22_HTML.jpg)

图 2-22 – 最终检查界面

点击`Launch`后，系统将提示您创建一个 SSH 密钥对，如下所示。登录我们已启动的 EC2 机器时需要使用此密钥。因此，这一步也非常重要，必须执行。

![](img/524191_1_En_2_Fig23_HTML.jpg)

图 2-23 – SSH 密钥对创建界面

从显示为`Choose an existing key pair`（选择现有密钥对）的下拉菜单中，选择`Create a new key pair`（创建新密钥对），并将名称设置为`gitops`。

步骤 1：创建新的密钥对。
步骤 2：输入名称`gitops`，保持密钥对类型为默认值，即 RSA。
步骤 3：点击`Download Key Pair`（下载密钥对）。

> **注意**  
> 请妥善保管下载的密钥对，确保其安全。同时，请务必记下此密钥对的名称，因为在后续操作中可能需要引用该名称。

![](img/524191_1_En_2_Fig24_HTML.jpg)

图 2-24 – 配置密钥对名称和下载界面

密钥对下载完成后，点击`Launch Instances`（启动实例）来最终启动实例。

![](img/524191_1_En_2_Fig25_HTML.jpg)

图 2-25 – 下载密钥对后启动实例

### 2.3.8 启动 EC2 实例

实例启动并完成配置大约需要一到两分钟。让我们点击`View Instance`（查看实例）来查看诸如实例的`IP Address`（IP 地址）等详细信息。

![](img/524191_1_En_2_Fig26_HTML.jpg)

图 2-26 – 启动状态界面

点击`View Instance`后，您将被重定向到一个页面，该页面显示了实例的所有信息。我们需要的一个详细信息是`IP Address`，您可以通过向右滚动一点来查看。

![](img/524191_1_En_2_Fig27_HTML.jpg)

图 2-27 – 复制 IP 地址

让我们复制这个 IP 地址并将其粘贴到我们的浏览器中，看看奇迹是如何发生的！我们成功地点了几下鼠标就启动了一个运行着 Apache2 服务器的 Ubuntu 系统，而这个过程如果手动操作可能需要 10 到 15 分钟！这就是云计算的力量！

![](img/524191_1_En_2_Fig28_HTML.jpg)

图 2-28 – 从浏览器访问 EC2

### 2.3.9 终止 EC2 实例

让我们按照以下步骤终止这个实例：

步骤 1：点击`Instance State`（实例状态）。
步骤 2：点击`Terminate Instance`（终止实例）。

![](img/524191_1_En_2_Fig29_HTML.jpg)

图 2-29 – 终止 EC2 实例

> **注意**  
> 终止实例大约需要五分钟。

## 2.4 创建 EC2 机器 – CLI 方式

我们看到了如何通过几次点击，在 AWS 云上快速启动一台搭载 Ubuntu 操作系统和 Apache2 Web 服务器的虚拟机。这不仅操作简单，而且整个过程高度参数化，您可以简单地指定参数并启动一个您想要的系统。然而，通过 GUI 操作有其局限性，其中最重要的就是缺乏自动化。为了实现创建 EC2 实例流程的自动化，我们需要此前用于配置访问密钥的 AWS CLI 工具。

### 2.4.1 配置 CLI 环境

在 AWS 上创建并运行 EC2 机器的基础命令如下。

```
cmd> export AWS_PROFILE=gitops
cmd> aws ec2 run-instances
CLI 输出 2-4 – 配置 CLI 环境
```

当使用多个配置文件时，一个好的做法是通过导出`AWS_PROFILE`环境变量来初始化 CLI 环境，或者在使用命令时添加`--profile`参数，例如，`aws ec2 run-instances --profile`。

现在，执行我们在前一节中通过 GUI 在 AWS 上启动的那个 Apache2 虚拟机，我们需要五个参数。它们分别是：

*   AMI ID – `ami-00399ec92321828f5`
*   实例类型 – `t2.micro`
*   密钥名称 – `gitops`
*   用户数据 – `chapter2\user_data.sh`
*   安全组 ID – 需要获取
*   网络/子网 ID – 需要获取

### 2.4.2 获取安全组 ID

那么首先，让我们获取我们在上一节中创建的安全组 ID。

```
cmd> aws ec2 describe-security-groups --query 'SecurityGroups[*].[GroupName,GroupId]'
[
    [
        "gitops-ec2-external",
        "sg-085db3a64b72894be"
    ],
    [
        "default",
        "sg-f687edba"
    ]
]
CLI 输出 2-5 – 获取安全组 ID
```

通过使用`aws ec2 describe-security-groups`命令，我们获取了在默认区域（即`us-east-2`）中为该账户配置的所有安全组的详细信息。但是，我们只对安全组 ID 感兴趣，因此，我们使用 AWS CLI 的`--query`参数格式化输出，以便只获取`GroupName`和`GroupID`。

### 2.4.3 获取子网 ID

接下来，以类似的方式，让我们检索我们要部署 EC2 实例的子网的`SubnetID`。子网是单个 VPC 内网络的逻辑分组。AWS 为每个可用区创建一个子网，如下所示。`US-East`区域有三个可用区，因此我们有三个不同的子网。不过，我们可以选择其中任何一个子网来部署我们的 EC2 机器。

```
cmd> aws ec2 describe-subnets --query 'Subnets[*].[SubnetId,AvailabilityZone]'
[
    [
        "subnet-79b62812",
        "us-east-2a"
    ],
    [
        "subnet-060bdf7b",
        "us-east-2b"
    ],
    [
        "subnet-49764905",
        "us-east-2c"
    ]
]
CLI 输出 2-6 – 获取子网 ID
```

到目前为止，我们已经获得了以下信息：

*   AMI ID – `ami-00399ec92321828f5`
*   实例类型 – `t2.micro`
*   密钥名称 – `gitops`
*   安全组 ID – `sg-085db3a64b72894be`
*   网络/子网 ID – `subnet-79b62812`
*   用户数据 – `chapter2\user_data.sh`

### 2.4.4 启动 EC2 实例

现在，我们已经准备好运行命令来从 CLI 创建我们的 EC2 实例了！

```
cmd> aws ec2 run-instances --image-id ami-00399ec92321828f5 --count 1 \
--instance-type t2.micro --key-name gitops \
--security-group-ids sg-085db3a64b72894be \
--subnet-id subnet-79b62812 --user-data file://chapter2/user_data.sh
{
    "Groups": [],
    "Instances": [
        {
            "AmiLaunchIndex": 0,
            "ImageId": "ami-00399ec92321828f5",
            "InstanceId": "i-06adc4012f2b88810",
            "InstanceType": "t2.micro",
            "KeyName": "gitops",
            "LaunchTime": "2021-10-23T13:28:22.000Z",
            "Monitoring": {
                "State": "disabled"
            },
            "Placement": {
                "AvailabilityZone": "us-east-2a",
                "GroupName": "",
                "Tenancy": "default"
            },
            "PrivateDnsName": "ip-172-31-5-130.us-east-2.compute.internal",
            "PrivateIpAddress": "172.31.5.130",
            "ProductCodes": [],
            "PublicDnsName": "",
            "State": {
                "Code": 0,
                "Name": "pending"
            }
            --------省略---------
        }
    ]
}
CLI 输出 2-7 – 从 CLI 启动 EC2
```

请注意`instance-id`，它是`i-06adc4012f2b88810`，之后我们需要用它来查询我们服务器的 IP 地址。

### 2.4.5 访问 EC2 实例

现在，我们需要使用我们收到的实例 ID 来查询特定实例的 IP 地址。以下命令针对两个属性（即`instance-state`和`instance-id`）应用`-filter`标志并设置其各自的值，然后查询`PublicIpAddress`字段。

```
cmd> aws ec2 describe-instances \
--filters \
"Name=instance-state-name,Values=running" \
"Name=instance-id,Values=i-06adc4012f2b88810" \
--query 'Reservations[*].Instances[*].[PublicIpAddress]' \
--output text
18.217.95.186
CLI 输出 2-8 – 通过 describe instances 获取 IP 地址

让我们运行一个`curl`命令来验证实例是否确实在运行。如下图所示，验证成功。

```
cmd> curl -I http://18.217.95.186
HTTP/1.1 200 OK
Date: Sat, 23 Oct 2021 17:01:56 GMT
Server: Apache/2.4.41 (Ubuntu)
Last-Modified: Sat, 23 Oct 2021 13:29:27 GMT
ETag: "2aa6-5cf051de7a237"
Accept-Ranges: bytes
Content-Length: 10918
Vary: Accept-Encoding
Content-Type: text/html
CLI 输出 2-9 – 对 IP 地址执行 curl 命令
```



### 2.4.6 终止 EC2 实例

让我们通过以下命令销毁之前启动的实例：首先查询实例 ID，然后运行 `terminate-instances` 命令。

```
cmd> aws ec2 describe-instances \
--filters \
"Name=instance-state-name,Values=running" \
--query 'Reservations[*].Instances[*].[InstanceId]' \
--output text
i-06adc4012f2b88810
cmd> aws ec2 terminate-instances --instance-id i-06adc4012f2b88810
{
"TerminatingInstances": [
{
"CurrentState": {
"Code": 32,
"Name": "shutting-down"
},
"InstanceId": "i-06adc4012f2b88810",
"PreviousState": {
"Code": 16,
"Name": "running"
}
}
]
}
```

`CLI Output 2-10` 通过 CLI 终止 EC2 实例

## 2.5 清理

为了确保我们不会产生不必要的费用，请访问 AWS GUI 上的 EC2 控制台，并仔细检查所有内容是否已删除。**实例（运行中）字段应显示为 0，并确保你已选择了正确的区域。** 如果仍显示有运行中的实例，请执行 `CLI Output 2-10` 中指定的命令。

![](img/524191_1_En_2_Fig30_HTML.png)

图 2-30 EC2 运行中的实例为零

> **注意：** 务必再次确认区域；我们在本章中一直使用 `us-east-2` 区域。

## 2.6 结论

通过这种方式，我们了解了 AWS 如何轻松地在几分钟内（使用 GUI）或几秒钟内（使用 CLI）搭建基础设施。然而，虽然执行上述操作可能很容易，但在搭建生产级环境时，就不能（或者说不应该）使用 GUI 或 CLI 来完成，因为很难跟踪正在运行的内容以及不同系统之间的互联等。

有时，如果你不清楚实际运行的内容与所需内容之间的差异，在云中运行基础设施可能会变得非常昂贵。因此，在下一章中，我们将介绍一个名为 Terraform 的工具，它能让我们的生活更加轻松，因为它不仅帮助我们创建基础设施，还能帮助我们管理状态以及促进不同系统和 AWS 服务之间的互联。

# 3. Terraform 简介

在前面的章节中，我们了解了如何使用 GUI 和 CLI 界面创建 EC2 机器。在本章中，我们将了解什么是 Terraform，以及如何使用 Terraform 创建与之前完全相同配置的 EC2 机器，而无需使用 CLI/GUI 控制台。

## 3.1 前提条件

从现在开始，我将展示大量代码片段，这些代码可以从之前分享的 GitHub 链接下载。如果你希望跟随本书的步骤进行操作，建议在继续之前准备好以下所有内容，因为后续所有章节都会用到它们：

*   一个代码编辑器。我使用的是 Visual Studio Code (VS Code)，可以从以下链接下载并安装：
    *   [`https://code.visualstudio.com/Download`](https://code.visualstudio.com/Download)

*   由 HashiCorp 为 VS Code 提供的 Terraform 插件，可以从此处或直接在 VS Code 中安装：
    *   [`https://marketplace.visualstudio.com/items?itemName=hashicorp.terraform`](https://marketplace.visualstudio.com/items%253FitemName%253Dhashicorp.terraform)

*   安装好 Terraform 二进制文件并添加到系统路径中。可以使用以下链接下载并安装 `terraform`，并将 `terraform` 二进制文件添加到路径中。本书中讨论的代码目前支持 Terraform >= 1.2.0：
    *   [`www.terraform.io/downloads.xhtml`](http://www.terraform.io/downloads.xhtml)

## 3.2 Terraform 简介

当我们想要搭建某样东西时，主要涉及两个方面：**配置**（provisioning）和**设置**（configuring）。我们用砖块和砂浆配置一个家，然后用不同的家具（如床、沙发等）来设置它。

在基础设施领域，当我们说需要创建一个 Apache2 Web 服务器时，我们首先需要配置一个底层操作系统及其二进制文件，然后设置服务器，使其能够按预期运行。

像 Terraform、Ansible、Chef、Puppet、SaltStack、AWS CloudFormation 等工具，帮助我们通过简单的声明式代码行，在云上（以及在本地环境中，例如 OpenShift）配置和设置基础设施资源。声明式编程是一种编写指令的方法，它定义了程序的目标，而不涉及**如何**实现。例如，在 Terraform 中，下面几行代码简单地说，我们希望一个 EC2 实例启动并运行。我们不知道，或者说我们并不真正关心它**如何**被完成。

```
File: chapter3\infra\iteration1\main.tf
19: resource "aws_instance" "apache2_server" {
20:   ami           = "ami-00399ec92321828f5"
21:   instance_type = "t2.micro"
22:   user_data = << EOF
23:         #!/bin/bash
24:         sudo apt update -y
25:         sudo apt install apache2 -y
26:     EOF
27:   tags = {
28:     env = "dev"
29:   }
30: }
```

`Code Block 3-1` 启动 EC2 机器的迭代 1 代码

Terraform 这个工具是用 Go 语言开发的，有三个主要组件，如下所示。

![](img/524191_1_En_3_Fig1_HTML.png)

图 3-1 Terraform 核心组件

*   **Terraform 配置文件** – 包含 HCL 格式的声明式代码的文件，这些代码提供了需要完成哪些操作的指令。这些文件的扩展名为 `.tf`。

*   **提供商** – 它们是 Terraform 依赖的插件，用于与不同的 IaaS（基础设施即服务）提供商（如 AWS、GCP 和 Azure），甚至是 SaaS（软件即服务）提供商（如 Datadog）或 PaaS（平台即服务）提供商（如 Kubernetes，我们将在本书中详细探讨）的 API 进行交互。有关如何启动/停止/销毁不同资源/服务的信息都内置在这些提供商中。

*   **Terraform 状态** – 在接收来自配置文件和提供商的输入后，Terraform 会创建一个**状态**文件。这是一个纯粹的 JSON 文档，其中映射了已创建的全部基础设施资源及其所有不同的元数据，例如时间戳、配置信息（如 IP 地址）、资源标识符等。Terraform 状态文件的扩展名为 `.tfstate`。

## 3.3 Terraform 入门

理解 Terraform 或任何编程语言/工具的最佳方式是找到一个用例并执行它。因此，我们将介绍使用 Terraform 配置 AWS EC2 机器的第三种方式！

我们将通过三次迭代来理解 Terraform 代码的不同方面，例如资源、模块、变量、数据元素、输出等。所有迭代都会产生相同的结果，区别在于我们编写代码的方式，这一点非常重要，尤其是在以声明式格式编写时。每次迭代都将是对前一次迭代的改进，而第三次迭代将是最好的、最独立的、可扩展的，并且符合最佳实践。

在我们开始之前，让我们确认几件事。

1.  你已经下载了代码仓库。你的文件夹结构应如下所示，你需要打开我们正在学习的特定章节。

1.  你已经安装了 Terraform 1.0.0 或更高版本，并已按如下所示与 AWS 进行了身份验证。

```
cmd> tree -d -L 1
├── chapter1
├── chapter2
├── chapter3
├── chapter4
├── chapter5
├── chapter6
├── chapter7
├── chapter8
├── chapter9
├── chapter10
10 directories
```

`CLI Output 3-2` 代码文件夹

```
cmd> terraform --version
Terraform v1.0.7
on linux_amd64
cmd> export AWS_PROFILE=gitops
cmd> aws sts get-caller-identity
{
"UserId": "AIDATLYRVHDFFW7RHDCIP",
"Account": "231428405450",
"Arn": "arn:aws:iam::231428405450:user/gitops"
}
```

`CLI Output 3-3` Terraform 入门



## 3.4 第一次迭代

以下 26 行代码将使用所有默认设置在 AWS 上为我们启动一台 EC2 服务器。可以看到，我们没有提供 VPC ID；因此，Terraform 将查询 AWS 中的默认 VPC，并在其中设置服务器。

```
File: chapter3\infra\iteration1\main.tf
01: # Setting and locking the Dependencies
02: terraform {
03:   required_providers {
04:     aws = {
05:       source  = "hashicorp/aws"
06:       version = "4.10"
07:     }
08:   }
09:
10:   required_version = ">= 1.1.0"
11: }
12:
13: # AWS Provider configuration
14: provider "aws" {
15:   region = "us-east-2"
16: }
17:
18: # AWS EC2 Resource creation
19: resource "aws_instance" "apache2_server" {
20:   ami           = "ami-00399ec92321828f5"
21:   instance_type = "t2.micro"
22:   user_data = "${file("user_data.sh")}"
23:   tags = {
24:     env = "dev"
25:   }
26: }
CLI Output 3-4
iteration1 的 main.tf
```

**L02-11:** 这类似于执行的起始点，就像 `main()` 函数，用于检查和下载 provider 依赖项。如前所述，provider 不过是适配到 Terraform 架构中的插件。在这里，我们声明此代码仅能在 Terraform 版本 `>= 1.1.0` 下运行，并且我们将使用特定版本的 AWS provider。如果我们要使用 GCP，则需要添加 GCP 相关信息。随着后续的推进，我们将添加更多 provider。

**L14-16:** 每个 provider 都需要一些配置信息。AWS provider 需要区域、访问密钥、令牌等信息。AWS provider 的完整文档可在此处查阅：[`https://registry.terraform.io/providers/hashicorp/aws/latest/docs`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)。

就我们的需求而言，我们只需要设置区域，因为我们已配置了 AWS CLI 并通过它进行了身份验证；并且只需在运行 terraform 之前导出环境变量 `AWS_PROFILE`。

**L19-30:** 在 Terraform 中，每个资源都需要单独配置。这里，我们使用之前看到的所有信息来配置 AWS EC2 机器，例如 AMI ID、实例类型以及通过 Terraform 的 `file` 函数加载的用户数据启动脚本。当我们开始在 Terraform 上构建时，主要将处理这些资源，你可以将每个资源想象成一块乐高积木。整个乐高作品将由这些积木拼接而成。

### 3.4.1 Terraform 工作目录

现在让我们运行这段代码并探索不同的 Terraform 命令。在运行任何 Terraform 命令之前，理解 Terraform 将什么视为项目的根目录或 Terraform 工作目录非常重要。如下所示，我们必须首先切换到包含 Terraform 代码的目录，对我们来说就是 `iteration1` 目录。

该目录下的所有 `.tf` 文件将由 Terraform 合并在一起并执行，因此，这个目录就成为根目录或 Terraform 工作目录。

```
cmd> cd chapter3/infra/iteration1
cmd> ls -l
total 4
-rw-r--r-- 1 ubuntu ubuntu  476 Oct 30 11:57 main.tf
-rw-r--r-- 1 ubuntu ubuntu   59 Oct 30 11:57 user_data.sh
CLI Output 3-5
Terraform 的当前工作目录
```

Terraform 不会递归应用；例如，如果我们在 `iteration1` 文件夹下有一个名为 `child` 的文件夹，并且我们对 `iteration1` 文件夹应用 terraform，那么 `child` 目录中的任何 `.tf` 文件都不会被应用！

```
cmd> cd chapter3/infra/iteration1
cmd> tree -a iteration1
iteration1             <------ 根目录
├── child              <------ 子目录
│   └── child.tf       <------ Terraform 将不会包含
└── main.tf            <------ Terraform 将会包含
└── user_data.sh
1 directory, 3 files
CLI Output 3-6
Terraform 仅应用于单个文件夹中的 *.tf 文件
```

提示

不过，你可以使用 `-chdir` 标志将根目录更改为其他目录；例如，`terraform -chdir=child apply` 命令会将 `child` 目录视为根目录。但它仍然不会读取父目录中的 `.tf` 文件！

### 3.4.2 Terraform init

现在让我们执行第一个命令，即 `terraform init`，如下所示。

提示

始终通过环境变量 `AWS_PROFILE` 导出配置文件，这样可以方便地跟踪我们正在处理哪个 AWS 环境。环境变量中的值在 Terraform 执行中具有最高优先级。

```
cmd> export AWS_PROFILE=gitops
cmd> cd chapter3/infra/iteration1
cmd> terraform init
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 3.27"...
- Installing hashicorp/aws v3.63.0...
- Installed hashicorp/aws v3.63.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider selections it made previously. Include this file in your version control repository so that Terraform can guarantee to make the same selections by default when you run "terraform init" in the future.
Terraform has been successfully initialized!
You may now begin working with Terraform. Try running "terraform plan" to see any changes that are required for your infrastructure. All Terraform commands should now work.
If you ever set or change modules or backend configuration for Terraform, rerun this command to reinitialize your working directory. If you forget, other commands will detect it and remind you to do so if necessary.
CLI Output 3-7
terraform init 的输出
```

`terraform init` 通过下载并安装依赖项来初始化整个 Terraform 生态系统。从上述命令输出可以看出，它基本上会下载特定版本的 AWS provider，并创建一个 `.terraform.lock.hcl` 文件，该文件包含所有依赖项及其哈希值的信息。`Terraform init` 命令还会创建一个 `.terraform` 文件夹，实际依赖项安装在该文件夹中，如下面的 `tree` 命令输出所示。

```
cmd> tree -a
.
├── .terraform
│   └── providers
│       └── registry.terraform.io
│           └── hashicorp
│               └── aws
│                   └── 4.10.0
│                       └── linux_amd64
│                           └── terraform-provider-aws_v4.10.0_x5
├── .terraform.lock.hcl
└── main.tf
└── user_data.sh
7 directories, 4 files
CLI Output 3-8
terraform init 后的文件夹结构
```

### 3.4.3 Terraform Plan

现在我们的项目已经初始化，让我们执行下一个命令，即 `terraform plan`。

`terraform plan` 命令会提供关于即将添加、删除或更新的所有资源的详细输出，并使用相应的符号：

*   `+` – 加号表示资源将被添加。
*   `-` – 连字符表示资源将被销毁。
*   `~` – 波浪号表示资源将被更新。

在上述计划执行中，我们只能看到 `+` 符号，因为这是我们首次应用该计划。


```terraform plan
Terraform 使用所选提供商生成以下执行计划。资源操作通过以下符号指示：
+ 创建
Terraform 将执行以下操作：
  # aws_instance.apache2_server 将被创建
  + resource "aws_instance" "apache2_server" {
      + ami                          = "ami-00399ec92321828f5"
      + arn                          = (apply 后已知)
      + associate_public_ip_address  = (apply 后已知)
      + availability_zone            = (apply 后已知)
      + cpu_core_count               = (apply 后已知)
      + cpu_threads_per_core         = (apply 后已知)
      + disable_api_termination      = (apply 后已知)
      + ebs_optimized                = (apply 后已知)
      + get_password_data            = false
      + host_id                      = (apply 后已知)
      + id                           = (apply 后已知)
      + instance_initiated_shutdown_behavior = (apply 后已知)
      + instance_state               = (apply 后已知)
      + instance_type                = "t2.micro"
      + ipv6_address_count           = (apply 后已知)
      + ipv6_addresses               = (apply 后已知)
      + key_name                     = (apply 后已知)
      + monitoring                   = (apply 后已知)
      + outpost_arn                  = (apply 后已知)
      + password_data                = (apply 后已知)
      + placement_group              = (apply 后已知)
      + placement_partition_number   = (apply 后已知)
      + primary_network_interface_id = (apply 后已知)
      + private_dns                  = (apply 后已知)
      + private_ip                   = (apply 后已知)
      + public_dns                   = (apply 后已知)
      + public_ip                    = (apply 后已知)
      + secondary_private_ips        = (apply 后已知)
      + security_groups              = (apply 后已知)
      + source_dest_check            = true
      + subnet_id                    = (apply 后已知)
      + tags                         = {
          + "env" = "dev"
        }
      + tags_all                     = {
          + "env" = "dev"
        }
      + tenancy                      = (apply 后已知)
      + user_data                    = "7bdaf2f31b2272f40c05104fc1ce987cdcdbafd5"
      + user_data_base64             = (apply 后已知)
      + vpc_security_group_ids       = (apply 后已知)

      + capacity_reservation_specification {
          + capacity_reservation_preference = (apply 后已知)
          + capacity_reservation_target {
              + capacity_reservation_id = (apply 后已知)
            }
        }

      + ebs_block_device {
          + delete_on_termination = (apply 后已知)
          + device_name           = (apply 后已知)
          + encrypted             = (apply 后已知)
          + iops                  = (apply 后已知)
          + kms_key_id            = (apply 后已知)
          + snapshot_id           = (apply 后已知)
          + tags                  = (apply 后已知)
          + throughput            = (apply 后已知)
          + volume_id             = (apply 后已知)
          + volume_size           = (apply 后已知)
          + volume_type           = (apply 后已知)
        }

      + enclave_options {
          + enabled = (apply 后已知)
        }

      + ephemeral_block_device {
          + device_name  = (apply 后已知)
          + no_device    = (apply 后已知)
          + virtual_name = (apply 后已知)
        }

      + metadata_options {
          + http_endpoint               = (apply 后已知)
          + http_put_response_hop_limit = (apply 后已知)
          + http_tokens                 = (apply 后已知)
        }

      + network_interface {
          + delete_on_termination = (apply 后已知)
          + device_index          = (apply 后已知)
          + network_interface_id  = (apply 后已知)
        }

      + root_block_device {
          + delete_on_termination = (apply 后已知)
          + device_name           = (apply 后已知)
          + encrypted             = (apply 后已知)
          + iops                  = (apply 后已知)
          + kms_key_id            = (apply 后已知)
          + tags                  = (apply 后已知)
          + throughput            = (apply 后已知)
          + volume_id             = (apply 后已知)
          + volume_size           = (apply 后已知)
          + volume_type           = (apply 后已知)
        }
    }

计划：1 个新增，0 个变更，0 个销毁。

注意：你未使用 `-out` 选项保存此计划，因此如果现在运行 `"terraform apply"`，Terraform 无法保证执行完全相同的这些操作。
```

**提示**

`Terraform plan` 的输出可能长达数百甚至数千行；因此，如果你希望保存输出，可以使用命令 `terraform plan -out plan.tfplan` 来保存计划，该计划虽然无法通过传统编辑器读取，但包含所有配置信息。

从计划中可以明显看出，Terraform 不仅创建 AWS EC2 实例，还会创建与之关联的所有资源，例如 EBS 卷、根卷和网络接口等。

### 3.4.4 Terraform Apply

现在让我们来看最后一个命令：`terraform apply`。执行 `terraform apply` 命令后，会首先输出整个计划，然后等待我们的输入，如下所示。

我们输入 `yes` 来执行计划。

```
cmd> terraform apply
XXXXXXXXXXXX---省略----XXXXXXXXXXXX
是否要执行这些操作？
Terraform 将执行上述操作。
只有输入 'yes' 才能批准。
输入值：yes
aws_instance.apache2_server: 正在创建...
aws_instance.apache2_server: 仍在创建中... [已过 10 秒]
aws_instance.apache2_server: 仍在创建中... [已过 20 秒]
aws_instance.apache2_server: 仍在创建中... [已过 30 秒]
aws_instance.apache2_server: 创建完成，用时 35 秒 [id=i-0a2a8acd8cd1385c5]
Apply 完成！资源：1 个已添加，0 个已变更，0 个已销毁。
```

就是这样，只用了几行代码，我们的 EC2 实例就创建完成了！这就是基础设施即代码的强大之处。


### 3.4.5 Terraform 状态文件

现在我们可以看到系统创建了一个名为 `terraform.state` 的新文件，其内容如下。这个 `tfstate` 文件存储了我们所需资源的所有信息，并且 Terraform 需要保存这些信息才能执行更新或删除等其他操作。你可以随意翻阅接下来的两页，我在这里只是分享 Terraform 状态文件的大致样子。

```
cmd> cat terraform.tfstate
{
"version": 4,
"terraform_version": "1.1.0",
"serial": 1,
"lineage": "1c277ed5-56d2-74b8-5037-026d4dac8a76",
"outputs": {},
"resources": [
{
"mode": "managed",
"type": "aws_instance",
"name": "apache2_server",
"provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
"instances": [
{
"schema_version": 1,
"attributes": {
"ami": "ami-00399ec92321828f5",
"arn": "arn:aws:ec2:us-east-2:XXXXXXXXXXXX:instance/i-0a2a8acd8cd1385c5",
"associate_public_ip_address": true,
"availability_zone": "us-east-2b",
"capacity_reservation_specification": [
{
"capacity_reservation_preference": "open",
"capacity_reservation_target": []
}
],
"cpu_core_count": 1,
"cpu_threads_per_core": 1,
"credit_specification": [
{
"cpu_credits": "standard"
}
],
"disable_api_termination": false,
"ebs_block_device": [],
"ebs_optimized": false,
"enclave_options": [
{
"enabled": false
}
],
"ephemeral_block_device": [],
"get_password_data": false,
"hibernation": false,
"host_id": null,
"iam_instance_profile": "",
"id": "i-0a2a8acd8cd1385c5",
"instance_initiated_shutdown_behavior": "stop",
"instance_state": "running",
"instance_type": "t2.micro",
"ipv6_address_count": 0,
"ipv6_addresses": [],
"key_name": "",
"launch_template": [],
"metadata_options": [
{
"http_endpoint": "enabled",
"http_put_response_hop_limit": 1,
"http_tokens": "optional"
}
],
"monitoring": false,
"network_interface": [],
"outpost_arn": "",
"password_data": "",
"placement_group": "",
"placement_partition_number": null,
"primary_network_interface_id": "eni-038a548d78778b9c6",
"private_dns": "ip-172-31-16-189.us-east-2.compute.internal",
"private_ip": "172.31.16.189",
"public_dns": "ec2-34-209-221-82.us-east-2.compute.amazonaws.com",
"public_ip": "34.209.221.82",
"root_block_device": [
{
"delete_on_termination": true,
"device_name": "/dev/sda1",
"encrypted": false,
"iops": 100,
"kms_key_id": "",
"tags": {},
"throughput": 0,
"volume_id": "vol-01e32fc3ab4908837",
"volume_size": 8,
"volume_type": "gp2"
}
],
"secondary_private_ips": [],
"security_groups": [
"default"
],
"source_dest_check": true,
"subnet_id": "subnet-3abb6842",
"tags": {
"env": "dev"
},
"tags_all": {
"env": "dev"
},
"tenancy": "default",
"timeouts": null,
"user_data": "7bdaf2f31b2272f40c05104fc1ce987cdcdbafd5",
"user_data_base64": null,
"volume_tags": null,
"vpc_security_group_ids": [
"sg-f32c11d8"
]
},
"sensitive_attributes": [],
"private": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
]
}
]
}
CLI Output 3-11
Terraform 状态文件
```

我们还可以通过以下命令查询 EC2 机器的 IP 地址。

```
cmd> cat terraform.tfstate | grep "public_ip"
"associate_public_ip_address": true,
"public_ip": "34.209.221.82",
CLI Output 3-12
从 tfstate 查询公网 IP 地址
```

### 3.4.6 Terraform 销毁

现在，让我们用一个简单的命令 `terraform destroy` 销毁 EC2 机器及其创建的所有其他资源。

```
cmd> terraform destroy
aws_instance.apache2_server: Refreshing state... [id=i-0a2a8acd8cd1385c5]
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
- destroy
Terraform will perform the following actions:
