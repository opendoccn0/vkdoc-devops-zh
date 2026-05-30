# 十五、使用亚马逊 EC2

亚马逊网络服务(AWS)提供各种服务，亚马逊弹性计算云(Amazon EC2)就是其中之一。Amazon EC2 可用于创建虚拟主机服务器。Amazon EC2 在创建虚拟服务器时提供了大量实例 `ami`(Amazon 机器映像)供选择。在本附录中，我们将讨论创建和配置 Amazon EC2 实例以安装 Docker 和 Docker 映像。Amazon EC2 实例不是运行 Docker 软件的必要条件，可以使用本地或远程的替代平台。

*   创建 Amazon EC2 实例
*   创建密钥对
*   启动 Amazon EC2 实例
*   连接到 Amazon EC2 实例
*   查找公共 IP 地址
*   查找公共 DNS
*   添加默认安全组
*   停止 Amazon EC2 实例
*   更改实例类型

## 创建 Amazon EC2 实例

我们已经使用基于 Linux 的 Amazon EC2 实例来部署 Docker 和 Docker 映像。Amazon EC2 不是必需的，可以使用本地 Linux 安装等替代方法。Linux 平台需要支持 64 位软件。我们使用了两种不同的 64 位(必需的)`ami`:

*   `Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-d05e75b8` 64 bit
*   `Red Hat Enterprise Linux version 7.1 (HVM), EBS General Purpose (SSD) Volume Type (ami-12663b7a)` 64 bit

要创建一个 Amazon EC2 实例，需要一个 Amazon Web Services 帐户，可以在 [`https://aws.amazon.com/getting-started/?nc2=h_l2_cc`](https://aws.amazon.com/getting-started/?nc2=h_l2_cc) 创建。要创建一个 Amazon EC2 实例，请导航到 [`https://aws.amazon.com/ec2/`](https://aws.amazon.com/ec2/) 并点击登录控制台。从列出的 Amazon Web Services 中选择 EC2。点击实例➤实例，列出账户中已经创建的 Amazon EC2 实例。单击 Launch Instance 创建一个新的 Amazon EC2 实例，如图 A-1 所示。

![A978-1-4842-1830-3_15_Fig1_HTML.jpg](img/A978-1-4842-1830-3_15_Fig1_HTML.jpg)

图 A-1。Launching an Amazon EC2 Instance

选择要从中创建虚拟服务器的 AMI。一些非盟驻苏特派团有资格获得免费等级。比如选择 Ubuntu AMI，如图 A-2 所示。

![A978-1-4842-1830-3_15_Fig2_HTML.jpg](img/A978-1-4842-1830-3_15_Fig2_HTML.jpg)

图 A-2。Selecting an AMI

在选择实例类型时，根据支持的容量和虚拟 CPU(`vcpu`)等功能的不同，可以使用不同的类型。选择一种实例类型，例如通用➤ `t2.micro`，然后单击查看并启动，如图 A-3 所示。

![A978-1-4842-1830-3_15_Fig3_HTML.jpg](img/A978-1-4842-1830-3_15_Fig3_HTML.jpg)

图 A-3。Review and Launch

在审核实例启动中点击启动，如图 A-4 所示。

![A978-1-4842-1830-3_15_Fig4_HTML.jpg](img/A978-1-4842-1830-3_15_Fig4_HTML.jpg)

图 A-4。Launch

将显示一个对话框，用于创建或选择现有的密钥对。授权需要密钥对。要创建新的密钥对，选择“创建新的密钥对”选项，如图 A-5 所示。

![A978-1-4842-1830-3_15_Fig5_HTML.jpg](img/A978-1-4842-1830-3_15_Fig5_HTML.jpg)

图 A-5。Selecting “Create a new key pair”

指定密钥对名称并点击下载密钥对，如图 A-6 所示。密钥对被创建和下载。连接到实例时需要在创建实例时为 Amazon EC2 实例选择的密钥对，这将在本附录的后面讨论。

![A978-1-4842-1830-3_15_Fig6_HTML.jpg](img/A978-1-4842-1830-3_15_Fig6_HTML.jpg)

图 A-6。Download Key Pair

或者，选择“选择一个现有的密钥对”选项，并点击如图 A-7 所示的启动实例。

![A978-1-4842-1830-3_15_Fig7_HTML.jpg](img/A978-1-4842-1830-3_15_Fig7_HTML.jpg)

图 A-7。Choose an existing Key Pair

将显示启动状态。点击实例 id，显示如图 A-8 所示的实例。

![A978-1-4842-1830-3_15_Fig8_HTML.jpg](img/A978-1-4842-1830-3_15_Fig8_HTML.jpg)

图 A-8。Launch Status

该实例被列出，并且最初处于“挂起”状态，如图 A-9 所示。

![A978-1-4842-1830-3_15_Fig9_HTML.jpg](img/A978-1-4842-1830-3_15_Fig9_HTML.jpg)

图 A-9。Amazon EC2 Instance in Pending State

当一个实例完全启动后，实例状态变为“正在运行”，如图 A-10 所示。

![A978-1-4842-1830-3_15_Fig10_HTML.jpg](img/A978-1-4842-1830-3_15_Fig10_HTML.jpg)

图 A-10。Running Instance

## 创建密钥对

如前所述，连接 Amazon EC2 实例需要一个密钥对。密钥对可以在创建实例时创建，也可以单独创建。要创建密钥对，请分别选择网络和安全➤密钥对，如图 A-11 所示。

![A978-1-4842-1830-3_15_Fig11_HTML.jpg](img/A978-1-4842-1830-3_15_Fig11_HTML.jpg)

图 A-11。Network & Security ➤ Key Pairs

列出已经创建的密钥对。可以通过选择密钥对并点击删除来删除密钥对。在如图 A-12 所示的对话框中点击是。

![A978-1-4842-1830-3_15_Fig12_HTML.jpg](img/A978-1-4842-1830-3_15_Fig12_HTML.jpg)

图 A-12。Delete Key Pair

要创建新的密钥对，点击创建密钥对，如图 A-13 所示。

![A978-1-4842-1830-3_15_Fig13_HTML.jpg](img/A978-1-4842-1830-3_15_Fig13_HTML.jpg)

图 A-13。Create Key Pair

指定一个密钥对名称并点击创建按钮，如图 A-14 所示。

![A978-1-4842-1830-3_15_Fig14_HTML.jpg](img/A978-1-4842-1830-3_15_Fig14_HTML.jpg)

图 A-14。Create Button

如图 A-15 所示，创建一个新的密钥对。

![A978-1-4842-1830-3_15_Fig15_HTML.jpg](img/A978-1-4842-1830-3_15_Fig15_HTML.jpg)

图 A-15。New Key Pair

## 启动 Amazon EC2 实例

当创建一个新的 Amazon EC2 实例并选择 Launch 时，该实例就会启动。可以通过选中实例旁边的复选框并选择操作➤实例状态➤启动来启动已停止的实例，如图 A-16 所示。

![A978-1-4842-1830-3_15_Fig16_HTML.jpg](img/A978-1-4842-1830-3_15_Fig16_HTML.jpg)

图 A-16。Actions ➤ Instance State ➤ Start

在启动实例对话框中点击是，启动如图 A-17 所示。

![A978-1-4842-1830-3_15_Fig17_HTML.jpg](img/A978-1-4842-1830-3_15_Fig17_HTML.jpg)

图 A-17。Starting an instance

## 连接到 Amazon EC2 实例

已经启动的实例可以从本地机器（例如本地 Linux 实例）连接到，而没有与所连接的实例一样多的 RAM 和不同的 Linux 发行版。如图 A-18 所示，可以通过点击 `connect` 来获得用于连接正在运行的实例的 `ssh` 命令。

![A978-1-4842-1830-3_15_Fig18_HTML.jpg](img/A978-1-4842-1830-3_15_Fig18_HTML.jpg)

图 A-18。Connect

在“连接到实例”对话框中，将显示 `ssh` 命令。`docker.pem` 是用于创建实例的密钥对，也下载到 Amazon EC2 实例要连接的本地实例。`ubuntu` 实例的用户名是 `Ubuntu`，如图 A-19 所示，而 `Red Hat` 实例的用户名是 `ec2-user`。

![A978-1-4842-1830-3_15_Fig19_HTML.jpg](img/A978-1-4842-1830-3_15_Fig19_HTML.jpg)

图 A-19。Connect To Your Instance dialog

`ssh` 命令中显示的 IP 地址是 Amazon EC2 实例的公共 IP 地址。

## 查找公共 IP 地址

公共 IP 地址也可以从 EC2 控制台获得，如图 A-20 所示。

![A978-1-4842-1830-3_15_Fig20_HTML.jpg](img/A978-1-4842-1830-3_15_Fig20_HTML.jpg)

图 A-20。Public IP Address

## 查找公共 DNS

要从远程浏览器连接到 Amazon EC2 实例流程，比如第一章中的 `HelloWorld` 应用，需要公共 DNS。公共 DNS 也可以从 EC2 管理控制台获得，如图 A-21 所示。

![A978-1-4842-1830-3_15_Fig21_HTML.jpg](img/A978-1-4842-1830-3_15_Fig21_HTML.jpg)

图 A-21。Public DNS

公共 DNS 最初可能不会显示。要显示公共 DNS，在 EC2 管理控制台中选择服务 ➤ `VPC`，如图 A-22 所示。`VPC` 是分配给用户的虚拟私有云。

![A978-1-4842-1830-3_15_Fig22_HTML.jpg](img/A978-1-4842-1830-3_15_Fig22_HTML.jpg)

图 A-22。Services ➤ VPC

在 `VPC` 仪表板中，选择您的 `VPC`，如图 A-23 所示。

![A978-1-4842-1830-3_15_Fig23_HTML.jpg](img/A978-1-4842-1830-3_15_Fig23_HTML.jpg)

图 A-23。Your VPCs

选择如图 A-24 所示的 `VPC` 列表。

![A978-1-4842-1830-3_15_Fig24_HTML.jpg](img/A978-1-4842-1830-3_15_Fig24_HTML.jpg)

图 A-24。Selecting the VPC

从操作中，选择编辑 DNS 主机名，如图 A-25 所示。

![A978-1-4842-1830-3_15_Fig25_HTML.jpg](img/A978-1-4842-1830-3_15_Fig25_HTML.jpg)

图 A-25。Edit DNS Hostnames

在编辑 DNS 主机名对话框中，为 DNS 主机名选择是，并点击保存，如图 A-26 所示。

![A978-1-4842-1830-3_15_Fig26_HTML.jpg](img/A978-1-4842-1830-3_15_Fig26_HTML.jpg)

图 A-26。Edit DNS Hostnames Dialog

## 添加默认安全组

为了能够从远程浏览器进行连接，需要设置入站和出站规则，以允许来自任何来源、在 0-65535 范围内的所有端口上使用任何协议的所有流量。“默认”安全组默认配置为允许所有流量。我们需要将“默认”安全组分配给运行 Docker 的 Amazon EC2 实例。选择实例，然后选择操作 ➤ 网络 ➤ 更改安全组，如图 A-27 所示。

![A978-1-4842-1830-3_15_Fig27_HTML.jpg](img/A978-1-4842-1830-3_15_Fig27_HTML.jpg)

图 A-27。Actions ➤ Networking ➤ Change Security Groups

在更改安全组面板中，可能没有选择“默认”组，如图 A-28 所示。

![A978-1-4842-1830-3_15_Fig28_HTML.jpg](img/A978-1-4842-1830-3_15_Fig28_HTML.jpg)

图 A-28。The “default” group not selected

选择“默认”安全组的复选框，并点击分配安全组，如图 A-29 所示。

![A978-1-4842-1830-3_15_Fig29_HTML.jpg](img/A978-1-4842-1830-3_15_Fig29_HTML.jpg)

图 A-29。Assign Security Groups

默认的安全组被分配给 Amazon EC2 实例。要查找可用的安全组及其入站/出站规则，请单击网络与安全 ➤ 安全组，如图 A-30 所示。

![A978-1-4842-1830-3_15_Fig30_HTML.jpg](img/A978-1-4842-1830-3_15_Fig30_HTML.jpg)

图 A-30。Network & Security ➤ Security Groups

应该列出“默认”安全组。选择“默认”组。选择入站选项卡。类型应该列为“所有流量”，协议应该列为“所有”，端口范围应该列为“所有”，源应该列为 `0.0.0.0`。要编辑入站规则，点击入站 ➤ 编辑，如图 A-31 所示。

![A978-1-4842-1830-3_15_Fig31_HTML.jpg](img/A978-1-4842-1830-3_15_Fig31_HTML.jpg)

图 A-31。Inbound ➤ Edit

入站规则将显示出来，并应保持默认设置，如图 A-32 所示。点击保存。

![A978-1-4842-1830-3_15_Fig32_HTML.jpg](img/A978-1-4842-1830-3_15_Fig32_HTML.jpg)

图 A-32。Edit inbound rules dialog

同样，选择出站选项卡。类型应列为“所有流量”，协议应列为“所有”，端口范围应列为“所有”，目的地应列为 `0.0.0.0`。点击编辑，如图 A-33 所示。

![A978-1-4842-1830-3_15_Fig33_HTML.jpg](img/A978-1-4842-1830-3_15_Fig33_HTML.jpg)

图 A-33。Outbound ➤ Edit

将显示出站规则的默认设置，并应保持默认设置，如图 A-34 所示。点击保存。

![A978-1-4842-1830-3_15_Fig34_HTML.jpg](img/A978-1-4842-1830-3_15_Fig34_HTML.jpg)

图 A-34。Edit outbound rules dialog

分配给实例的安全组列在安全组列中，如图 A-35 所示。

![A978-1-4842-1830-3_15_Fig35_HTML.jpg](img/A978-1-4842-1830-3_15_Fig35_HTML.jpg)

图 A-35。Security Groups column

## 停止 Amazon EC2 实例

要停止一个 Amazon EC2 实例，请选择该实例，然后选择 Actions ➤ 实例状态 ➤ 停止，如图 A-36 所示。

![A978-1-4842-1830-3_15_Fig36_HTML.jpg](img/A978-1-4842-1830-3_15_Fig36_HTML.jpg)

图 A-36。Actions ➤ Instance State ➤ Stop

可以选择多个实例并一起停止，如图 A-37 所示。

![A978-1-4842-1830-3_15_Fig37_HTML.jpg](img/A978-1-4842-1830-3_15_Fig37_HTML.jpg)

图 A-37。Stopping Multiple Instances

在停止实例对话框中，点击是，停止如图 A-38 所示。

![A978-1-4842-1830-3_15_Fig38_HTML.jpg](img/A978-1-4842-1830-3_15_Fig38_HTML.jpg)

图 38。Stop Instance dialog

实例被停止。

## 更改实例类型

要增加或减少实例的容量，可能需要更改实例类型，例如从微型实例更改为中型实例。在更改实例类型之前，必须首先停止实例，然后在修改类型之后重新启动实例。要更改实例类型，请选择实例并选择操作 ➤ 实例设置 ➤ 更改实例类型，如图 A-39 所示。

![A978-1-4842-1830-3_15_Fig39_HTML.jpg](img/A978-1-4842-1830-3_15_Fig39_HTML.jpg)

图 39。

`Actions` ➤ `Instance Settings` ➤ `Change Instance Type`

在 `Change Instance Type` 对话框中，选择要应用的实例类型，例如 `m3.medium`，如图 A-40 所示。

![A978-1-4842-1830-3_15_Fig40_HTML.jpg](img/A978-1-4842-1830-3_15_Fig40_HTML.jpg)

图 A-40。

`Change Instance Type` 对话框

点击应用，如图 A-41 所示。

![A978-1-4842-1830-3_15_Fig41_HTML.jpg](img/A978-1-4842-1830-3_15_Fig41_HTML.jpg)

图 A-41。

应用新的实例类型

实例类型升级到 `m3.medium`，如图 A-42 所示。请记住，升级实例类型可能会使该实例不符合空闲层的条件。

![A978-1-4842-1830-3_15_Fig42_HTML.jpg](img/A978-1-4842-1830-3_15_Fig42_HTML.jpg)

图 A-42。

升级后的实例类型

## 摘要

在附录 A 中，我们讨论了基于 AMI 创建 Amazon EC2 实例、启动实例、连接实例、查找公共 IP 地址、查找公共 DNS、更改实例类型和停止实例。