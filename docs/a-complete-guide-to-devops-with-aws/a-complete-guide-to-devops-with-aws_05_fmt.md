# 4. 用于持续部署的 AWS 服务

在上一章中，我介绍了 CI/CD，重点讨论了持续集成、其优势，以及将 `AWS` 作为持续集成的云服务提供商，并给出了一些示例。

在本章中，我将讨论持续部署。你应该已经了解了 CI 和 CD 之间的区别，以及何时该使用哪一个。

在持续集成过程中集成并确认的独立修改，可以在持续交付周期中与其余产品代码结合。然后，这个结合体要经过一系列更彻底的测试。持续交付的目标是证明最终产品是可部署的，而不一定非要部署它。持续交付管道（`CDP`）是实现持续交付的方法。

不过，首先我将解释什么是持续部署，什么是持续交付，以及两者之间的区别。

在本章中，我将介绍 Amazon Web Services 的持续部署与交付。我还会带你完成一些项目，让你全面了解各种相关服务及其使用方法。

## 持续部署简介

持续部署是自动化软件开发流程中的最后一步。通过持续部署，每次在源代码管理中对构建成果的成功签入都会被交付到一个类生产环境中；你迟早会将程序部署到生产环境。你做得越早，就越有可能快速解决错误。回忆起昨天做了什么可能导致问题，比搞清楚两个月前做了什么要容易得多。想象一下，你将一些代码签入源代码管理，五分钟后却从生产环境收到了错误信号。

你将能够立即发现并纠正问题，生产程序可以在五分钟内无错误地启动并运行。然而，自动部署的概念（更不用说每次签入时的自动部署了）会让大多数管理者和软件所有者感到不安。

何时该转向持续部署？

- **人工检查**：如果部署不是自动化的，那么这里能做的事情就会受到限制。即使部署是自动化的，组织也可能决定不部署每个版本，在这种情况下，可以引入人工检查。用户验收测试（`UAT`）通常用于在管道的早期阶段执行此类检查。

- **分阶段部署**：即使你想自动从管道部署最新版本，你也可以分阶段进行。例如，你可以将其发布到仅供想尝鲜的部分用户使用的站点，或者你可以透明地将选定的用户重定向到最新版本。如果在评估期间出现任何问题，只会影响到一小部分用户，并且可以让他们回退到之前的版本。如果一切正常，其余用户就可以被引导至新版本。这被称为**金丝雀部署**。

- **部署策略**：我们将在下一章有机会讨论部署策略；每种策略都需要不同的配置和设置。

## 持续交付

连续交付和连续部署有时会被混淆。通过管道进行的修改会自动发送到生产环境，从而导致每天有大量的生产部署。通过持续交付，你可以经常进行部署，或者如果希望放慢部署节奏，也可以选择不这样做。持续部署需要以持续交付为前提。

在持续集成过程中集成并确认的独立修改，可以在持续交付周期中与其余产品代码结合。然后，这个结合体要经过一系列更彻底的测试。持续交付的目标是证明最终产品是可部署的，而不一定非要部署它。持续交付管道（`CDP`）是实现持续交付的方法。

通过持续交付，例如 DevOps，你能够更改所使用的部署类型，并且可以将新功能、错误、修复等部署到生产环境或任何其他环境。

实施持续交付后，会发生以下情况：

- 软件通过一个周期进行部署。

- 你的团队将软件部署置于新功能开发之上。

- 任何人只要做出更改，就能即时、自动地获得关于其系统生产就绪状态的反馈。

- 可以将程序的任何版本按需部署到任何环境中。

以下是持续交付的主要优势：

- **降低部署风险**：因为你做的是更小的改动，出问题的可能性更小，并且修正错误也更快。

- **看得见的进展**：许多人通过记录工作时长来衡量成功。如果“完成”仅意味着“开发者宣布完成”，那远不如将其部署到生产环境中并实际运行来得可信。

- **反馈**：每个软件项目的最大风险就是你可能最终做出了无用的东西。你越早、越频繁地将能正常运行的软件放到真实用户面前，就越能快速了解它的价值。

开发者可以通过持续交付实现单元测试以外的自动化测试，从而能够在发布给用户之前，从多个维度评估应用程序的改进。UI 测试、负载测试、集成测试、API 可靠性测试以及其他测试，使开发者能够事先全面测试升级并发现潜在问题。在本地环境中难以实现的、为测试创建和复制多个环境的自动化，在云端变得简单且经济高效。

Amazon `AWS` 提供了两项持续交付服务：`AWS CodeDeploy` 和 `AWS CodePipeline`。

### AWS CodeDeploy

`AWS CodeDeploy` 是一项完全托管的服务工具，可自动将程序部署到 `Amazon Elastic Compute Cloud (Amazon EC2)`、`AWS Fargate/ECS`、`AWS Lambda` 以及您的本地服务器。

`CodeDeploy` 可以部署存储在 `Amazon S3` 存储桶、`GitHub` 仓库或 `Bitbucket` 仓库中的、可在服务器上运行的应用程序内容。也可以使用 `CodeDeploy` 部署无服务器的 `Lambda` 函数。`CodeDeploy` 的使用无需对您当前的代码进行任何修改。

您可以使用 `CodeDeploy` 来更简单地完成以下操作：

- 准时发布新功能。

- 更新 `AWS Lambda` 函数的版本。

- 避免应用程序部署期间的任何停机时间。

- 承担升级应用程序的复杂性，同时避免手动部署的许多风险。

该服务会随您的基础设施一同扩展，允许您快速部署一个或数百个实例。您可以使用几乎任何应用程序材料，包括代码、无服务器 `AWS Lambda` 函数、Web 和配置文件、可执行文件、包、脚本以及多媒体文件。

`CodeDeploy` 提供了多种优势来支持持续部署的 DevOps 理念，首先是使用 `CodeDeploy` 实现部署自动化，使您能够可靠、快速地部署软件。`CodeDeploy` 为您提供了对应用程序部署的集中管理。

`CodeDeploy` 允许您通过使用 `AWS Management Console` 或 `AWS CLI` 轻松创建和检查部署进度；您可以通过 `CodeDeploy` 的完整报告查看每个应用程序修订版在何时何地被部署。您还可以设置推送警报以获取实时的部署变更。

另一方面，为了减少停机时间，`CodeDeploy` 帮助您在软件部署期间最大化应用程序的可用性。它会逐步引入更新，并使用可自定义的规则监控应用程序健康状况。如果出现任何问题，可以暂停并回滚软件部署。

如果出现问题，您可以自动或手动暂停并回滚部署。

此外，`CodeDeploy` 支持多种部署策略，这将在下一章讨论。

`CodeDeploy` 有不同的使用场景。不过，我将通过几个示例来展示如何使用它，以便您了解何时需要使用它。

#### AWS CodeDeploy 项目

想象一下，开发团队经常要求您在 `EC2` 实例上反复部署一个网页。这是一项重复、繁琐的手动任务。为了自动化此过程，我们将使用 `CodeDeploy`；其基础设施非常简单，具体如下：

- 应用程序基于 `WordPress`，需要 `PHP` 和 `MySQL`。

- 操作系统为 `Amazon Linux` 或 `Red Hat Enterprise Linux`。

- 存在一个单 `EC2` 实例。

该项目的高级步骤如下：

1. 配置一个 `EC2` 实例并安装 `CodeDeploy Agent`。

2. 配置需要部署到 `EC2` 实例的内容。

3. 将 `WordPress` 代码上传到 `S3`。

4. 根据需求更新 `WordPress` 应用程序。

##### 步骤 1：配置 EC2 实例

登录 `AWS Console`，选择 `EC2`，然后点击“Launch instances”（图 4-1）。

![图 4-1 – 创建 EC2 实例](img/527969_1_En_4_Fig1_HTML.png)

创建 `EC2` 实例的片段。新的 `EC2` 体验的右侧面板包括实例、镜像、弹性块存储、网络与安全以及负载均衡五个选项。左侧面板包括带有搜索框和过滤器的实例表以及选择实例。

接下来，您需要填写一些信息，例如名称、网络和密钥对（`SSH`）；您需要填写的内容取决于您的配置，如图 4-2 所示。

![图 4-2 – EC2 配置](img/527969_1_En_4_Fig2_HTML.png)

屏幕截图显示了启动实例的界面，包含名称、标签、应用程序 `OS` 镜像、快速启动、实例类型、密钥对、网络设置、配置存储和高级详细信息。

- 选择一个 `Amazon Machine Image (AMI)`，并选择一个受 `CodeDeploy` 支持的操作系统 `OS`；您可以在此处查看支持的版本：[`https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent.html#codedeploy-agent-supported-operating-systems`](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent.html#codedeploy-agent-supported-operating-systems)。

- 选择实例类型。

您可以根据所需权限创建一个`IAM`角色。要在`AWS`内部创建`IAM`角色，请按照以下步骤操作；在处理`CodeDeploy`和`CodePipeline`时，您必须提供权限以允许这些服务访问所需资源。

**注意**

您可能会注意到`CodePipeline`和`CodeDeploy`的某些步骤是重复的。不过，这样做是为了展示两者的配置是多么简单。

**创建 AWS 角色**

如果您熟悉这些步骤，请跳过此部分。

![图 4-3 – 创建 IAM 角色](img/527969_1_En_4_Fig3_HTML.jpg)

屏幕显示身份和访问管理仪表板。左侧面板突出显示了“角色”选项，而右侧面板则显示了安全建议仪表板，其下方有“添加权限”和“更新权限”两个选项。

1.  从控制台中选择`IAM`，或者您可以通过[`https://console.aws.amazon.com/iam`](https://console.aws.amazon.com/iam)访问它。

2.  将打开`IAM`屏幕；选择“角色”。参见图 4-3。

![图 4-4 – 选择 CodeDeploy](img/527969_1_En_4_Fig4_HTML.png)

片段显示了选择受信任实体，其中突出显示`AWS`服务选项，并且选择了用于其他`AWS`服务的用例，其中`CodeDeploy`被选中。

1.  从左侧菜单选择“角色”，然后选择“创建角色”。在“创建角色”页面上，选择您将为此角色使用的服务，此处为`CodeDeploy`，如图 4-4 所示。

![图 4-5 – 向角色添加权限](img/527969_1_En_4_Fig5_HTML.jpg)

片段显示了添加权限界面，其权限策略列表包括策略名称、类型、附加实体和设置权限边界。

1.  下一个屏幕将是添加权限；保持所有内容不变，如图 4-5 所示。

![图 4-6 – 创建角色后](img/527969_1_En_4_Fig6_HTML.jpg)

角色列表片段包括搜索栏、删除和创建角色选项。搜索栏显示`code deploy service role`。搜索栏下方的表格包含角色名称和受信任实体。

1.  在“审核”屏幕上的“角色名称”字段中输入服务角色的名称（例如`CodeDeployServiceRole`），然后点击“创建角色”，如图 4-6 所示。

![图 4-7 — 编辑角色信任关系](img/527969_1_En_4_Fig7_HTML.jpg)

代码部署服务角色的摘要片段显示了创建日期、最近活动、`ARN`以及最大会话持续时间。信任关系选项用矩形轮廓高亮显示。底部的权限策略包含一个搜索框和一个表格，表格列出了策略名称、类型和描述。

1.  现在，点击角色，将打开一个新屏幕，允许你编辑角色并坚持使用信任关系；参见图 4-7。

你将看到当前附加到角色的策略；你可以像这里所示添加一个不同的策略，允许代码部署访问额外的 AWS 资源。

例如，如果需要授予`CodeDeploy`访问`EC2`的权限，可以使用以下代码：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid":" ",
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

之后，你需要授予对`S3`的访问权限，以便`CodeDeploy`能够访问存储桶并将代码部署到`EC2`。

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
```

请注意，对于`EC2`存储的下一个配置，我建议保持原样，以确保不会产生额外费用。

![图 4-8 — 安全组](img/527969_1_En_4_Fig8_HTML.jpg)

包含搜索栏的入站规则表摘要。该表有 7 列 3 行，列标题分别是名称、安全组规则、IP 版本、类型、协议、端口范围和源。

-   使用标签会让你日后的工作更轻松。

-   按照图 4-8 所示配置安全组。

    -   目前，打开`SSH`、`HTTP`和`HTTPS`端口。

继续进入“启动实例”页面，然后点击`Launch`。

不要忘记将私钥保存在安全的位置。

使用私钥或`SSM`启动实例后，我们需要安装`CodeDeploy`代理；如果你选择安装它并按照这里的步骤操作，代理的安装方式会因操作系统而异。

以下片段中命令 5 里的链接是一个通用链接，请确保根据资源将要部署的位置和存储桶名称进行更改。

```bash
sudo yum update
sudo yum install ruby
sudo yum install wget
cd /home/ec2-user
wget https://bucket-name.s3.region-identifier.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto
sudo service codedeploy-agent status
sudo service codedeploy-agent start
sudo service codedeploy-agent status
```

包含你所在区域的 CodeDeploy 资源工具包文件的 Amazon S3 存储桶名称是`bucket-name`。`region-identifier`是你所在区域的标识符，例如西欧区域。

例如，`aws-codedeploy-eu-west-2`是存储桶名称，区域是`eu-west-2`。要查找存储桶名称和可用于下载代理的区域，请参考此处显示的 AWS 文档：

[`docs.aws.amazon.com/codedeploy/latest/userguide/resource-kit.html#resource-kit-bucket-names`](https://docs.aws.amazon.com/codedeploy/latest/userguide/resource-kit.html#resource-kit-bucket-names)

### 步骤 #2：配置要在 EC2 上部署的源内容

要克隆你的 WordPress 代码，你需要使用`git`命令。

要安装`git`命令，请按照以下步骤操作。每个 Linux 命令都有自己的包管理器，但概念相同（我使用的是 Ubuntu）。

Git 包可以通过`apt`命令获得，该命令常用于 Ubuntu。

```bash
sudo apt-get update
sudo apt-get install git-all
```

现在，使用`git`命令，你可以克隆仓库；你可以选择克隆到任何文件夹。

```bash
git clone https://github.com/WordPress/WordPress.git /home/ec2-user
```

克隆代码并进入下一步后，你需要为应用程序编写启动和停止脚本，这些脚本将在后面的`appspec` YAML 中使用，类似于前面章节中讨论的`buildspec`。

1.  你需要的第一个脚本是依赖脚本。该脚本负责安装 Apache、MySQL 和 PHP；你可以将此脚本命名为`WordPress-dependencies.sh`来安装依赖项。将所有脚本保存在一个文件夹中。

```bash
#!/bin/bash
sudo amazon-linux-extras install php7.4
sudo yum install -y httpd mariadb-server php
```

2.  下面的脚本非常简单，用于启动应用程序：`start-script.sh`。

```bash
#!/bin/bash
systemctl start mariadb.service
systemctl start httpd.service
systemctl start php-fpm.service
```

3.  使用`stop-script.sh`关闭应用程序。

```bash
#!/bin/bash
systemctl stop httpd.service
systemctl stop mariadb.service
systemctl stop php-fpm.service
```

4. 创建一个名为 `create-database.sh` 的 WordPress 数据库脚本。该脚本用于创建一个名为 `Wordpress_DB` 的数据库供应用程序使用；请注意，你还需要创建一个名为 `scripts` 的文件夹，并在其下创建此文件。

Amazon Linux 2 上的 MariaDB 默认没有 root 密码。如果你为 MariaDB 创建了 root 密码并导致自己无法访问数据库，则必须重置 root 密码。

你可以通过运行以下命令来实现；如果你不想设置 MariaDB 密码，可以跳过并将密码留空。

```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
#!/bin/bash
mysql -u root -p your-password
CREATE DATABASE IF NOT EXISTS test;
CREATE_WordPress_DB
```

1. 如果你使用 `CodeDeploy`、`CodePipeline` 等，你需要编写 `buildspec` 或 `AppSpec`，具体取决于你将使用哪些服务；这次我将使用 `CodeDeploy`。

```
chmod +x /home/ec2-user/scripts/*
```

由于我们是将应用部署到 EC2，因此选择使用 `appspec` 文件；在继续示例之前，让我们看看它们之间的区别。

**buildspec.yml**

管道在源代码处生成一个构件，该文件用于构建它。请记住，只有需要构建的应用程序（如 Angular、React 等）才需要此文件。使用 Node.js 应用程序时，不需要下载此文件。

**appspec.yml**

如果你想将软件部署到 EC2 实例，你将需要此文件。当文件被替换到 EC2 实例中时，部署组将在你的根目录中查找此文件，其中包含指令。例如，对于 Node.js 应用程序，你需要再次发出 `run application` 命令。

```
version: 0.0
os: Linux
files:
  - source: /
    destination: /var/www/html/WordPress
hooks:
  Before Install:
    - location: scripts/WordPress-dependencies.sh
      timeout: 300
      runas: root
  ApplicationStart:
    - location: scripts/start_script.sh
    - location: scripts/create_database.sh
      timeout: 300
      runas: root
  ApplicationStop:
    - location: scripts/stop_script.sh
      timeout: 300
      runas: root
```

好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

##### 第三步：将 WordPress 代码上传到 S3

现在，您需要准备源代码并将其提交到 `CodeDeploy` 可以部署的位置；以下步骤将演示如何创建 Amazon S3 存储桶、为该存储桶准备应用程序修订文件、打包修订文件，最后将修改内容推送到存储桶。

1. 创建 S3 存储桶是一个直接的步骤，可以使用命令行 (`AWS CLI`) 或通过控制台完成。

```
1. aws s3 mb s3://test-wordpress-code
```

![](img/527969_1_En_4_Fig9_HTML.png)

一张显示 AWS 服务的屏幕截图，包括 S3、S3 Glacier、Athena 和 AWS Snow Family。右侧面板上提供了了解更多 AWS 信息的链接。

**图 4-9** 通过控制台创建 S3 存储桶

![](img/527969_1_En_4_Fig10_HTML.png)

S3 仪表板的一个片段，左侧面板显示 6 个选项，右侧面板显示存储桶。存储桶列表包含用于创建存储桶的账户快照按钮。

**图 4-10** S3 仪表板

2. 选择 S3，如图 4-9 所示，将显示新屏幕。点击“创建存储桶”，如图 4-10 所示。

![](img/527969_1_En_4_Fig11_HTML.png)

创建存储桶的片段显示了常规配置、对象所有权、此存储桶的公有阻止访问设置、阻止所有公有访问、存储桶版本控制、标签、默认加密和高级设置。

**图 4-11** S3 配置屏幕

3. 将打开配置屏幕；选择与您的 `CodeDeploy` 区域相同存储桶名称和区域，其他设置保持默认。参见图 4-11。

4. 使用 `WordPress` 应用程序文件和 `AppSpec` 文件创建一个归档文件，我们将注册一个名为 `WordPress` 的应用程序。最后一个命令将调用 `push` 命令为所有文件创建一个包。

```
cd /home/ec2-user
```

如果您尚未创建本示例步骤 1 中提到的角色，则在运行此命令时会遇到“权限被拒绝”错误。

```
1. aws deploy create-application --application-name WordPress_App
1. aws deploy push --application-name WordPress_App  --s3-location s3://test-wordpress-code/WordPressApp.zip --ignore-hidden-files
```

上一条命令将当前目录中的文件编译成一个文件。`WordPressApp.zip` 是一个包含您所需所有内容的单个归档文件。

##### 第四步：部署代码

下一步是部署应用程序。您可以使用 `AWS CLI` 或 `CodeDeploy` 界面来部署版本并跟踪其进度。

如果您想使用 `AWS CLI` 部署应用程序，请按照本节中的说明进行操作。

首先，确保您拥有部署应用程序的适当权限；否则，您将无法执行此操作；您应该创建一个为下一步所需的服务角色。

以下是服务角色的一个示例（保存在名为 `accessrole.json` 的文件中），它将授予对所有支持区域的 `CodeDeploy` 的访问权限：

```
1. {
2.     "Version": "2012-10-17",
3.     "Statement": [
4.         {
5.             "Sid": "",
6.             "Effect": "Allow",
7.             "Principal": {
8.                 "Service": [
9.                     "codedeploy.amazonaws.com"
10.                 ]
11.             },
12.             "Action": "sts:AssumeRole"
13.         }
14.     ]
15. }
```

然后，运行以下命令，该命令将创建一个服务角色：

```
1. aws iam create-role --role-name CodeDeployServiceRole --assume-role-policy-document file://accessrole.json
```

我们需要创建一个连接到之前服务角色的部署组。通过为服务分配一个特殊的身份和访问管理 (`IAM`) 角色，可以将权限委派给该服务。`CodeDeploy` 可以连接到您的 Amazon EC2 实例，这要归功于该服务角色。

```
1. aws deploy create-deployment-group
2.   --application-name WordPress_App
3.   --deployment-group-name WordPress_DepGroup
4.   --deployment-config-name CodeDeployDefault.OneAtATime
5.   --ec2-tag-filters Key=Name,Value=CodeDeployDemo,Type=KEY_AND_VALUE
6.   --service-role-arn serviceRoleARN
```

完成前面的步骤后，请参考图 4-12，其中说明了应用程序部署步骤。

![](img/527969_1_En_4_Fig12_HTML.jpg)

创建部署组的片段显示了应用程序、WordPress 应用、EC2 或本地、部署组名称和服务角色。

**图 4-12** 通过控制台创建部署组

在创建部署之前，请确保已安装并运行 `CodeDeploy Agent`；否则，将出现问题。

```
1. aws ssm create-association
2.   --name AWS-ConfigureAWSPackage
3.   --targets Key=tag:Name,Values=CodeDeployDemo
4.   --parameters action=Install, name=AWSCodeDeployAgent
5.   --schedule-expression "cron(0 2? * SUN *)"
```

在 `CodeDeploy` 的同一个屏幕上，您将看到系统管理器部分，该部分负责通过系统管理器部署 `CodeDeploy Agent`；参见图 4-13。

![](img/527969_1_En_4_Fig13_HTML.jpg)

使用 AWS Systems Manager 的代理配置片段显示“立即安装 AWS CodeDeploy Agent”和“计划更新”，其中选择了基本计划和 14 天。

**图 4-13** 通过控制台安装代理

现在，让我们通过运行以下命令进行部署：

```
1. aws deploy create-deployment
2.   --application-name WordPress_App
3.   --deployment-config-name CodeDeployDefault.OneAtATime
4.   --deployment-group-name WordPress_DepGroup
5.   --s3-location bucket=codedeploydemobucket, bundleType=zip, key=WordPressApp.zip
```

以下部分涉及部署设置以及应用程序的部署速度；参见图 4-14。

![](img/527969_1_En_4_Fig14_HTML.jpg)

部署设置的片段包括一个部署配置选项，可以选择 `CodeDeployDefault.OneAtATime` 或创建部署配置。

**图 4-14** 部署设置

##### 第 5 步（可选）：重新部署代码

问题是，如果你修改了代码中的某些内容会发生什么？如何重新部署？答案很简单，Amazon AWS CodeDeploy 允许你通过 AWS CLI 或控制台再次重新部署。

使用与之前相同的命令，你可以毫无问题地重新部署代码。

```
1. aws deploy create-deployment
2.  --application-name WordPress_App \
3.  --deployment-config-name CodeDeployDefault.OneAtATime
4. --deployment-group-name WordPress_DepGroup
5.   --s3-location bucket=codedeploydemobucket, bundleType=zip, key=WordPressApp.zip
```

或者，在控制台中，选择你的应用程序并点击“部署应用程序”，如图 4-15 所示。

![](img/527969_1_En_4_Fig15_HTML.jpg)

一个包含搜索栏、通知、查看详情、部署应用程序和创建应用程序选项的应用程序片段。搜索栏下方有一个表格，列出了应用程序名称、计算平台和创建时间。

**图 4-15** 部署 WordPress 应用程序

总的来说，一旦应用程序部署完毕，并且你尝试使用 EC2 实例的公共 DNS 进行访问，首页将会如下所示；此页面将允许你配置与数据库的连接，并输入用户名和密码。

由于下一页是 HTTP，你需要在安全组下开放端口才能使其工作；否则，它将无法访问。

在图 4-16 中，你可以看到应用程序主页（配置页面）。

![](img/527969_1_En_4_Fig16_HTML.jpg)

一个显示 WordPress 数据库连接信息的片段，包括数据库名称、用户名、密码、数据库主机和表前缀。

**图 4-16** WordPress 配置页面

你也可以将 `CodeDeploy` 用于本地服务器；当然，在这种情况下你需要一个 VPN，并且它可用于自动化 Lambda 函数；在本章末尾，我将包含一个 `CodeDeploy` 的项目。

在开始下一个主题之前，我将解释 `CodeDeploy` 和 `CodePipeline` 之间的区别，正如你从表 4-1 中所看到的，该表展示了 `CodeDeploy` 和 `CodePipeline` 的区别，并将帮助你理解它们各自的功能。

**表 4-1** `CodeDeploy` 与 `CodePipeline` 的主要区别

| 因素 | `CodeDeploy` | `CodePipeline` |
| --- | --- | --- |
| 用途 | 用于自动将代码部署到 EC2 实例、Lambda 或本地服务器。 | 这是一种持续部署服务，允许你在代码变更时进行构建、测试和部署。 |
| 别称 | 部署即服务。 | 持续部署。 |
| 特性 | 帮助最小化部署期间的停机时间。可处理任意复杂度的代码更新。跟踪应用程序健康状态。可在 EC2 实例间进行回滚更新。 | 提供不同的预构建插件，允许你与其他工具集成。与第三方解决方案集成。可通过工作流模型跟踪部署。 |

### AWS `CodePipeline`

上表让你对 `CodePipeline` 的功能有了大致了解。该服务允许你自动执行发布软件的**手动步骤**，从而让你能够快速配置自动化软件发布流程的阶段。但使用 `CodePipeline` 还能做什么，或者该服务的用例是什么？

首先，你可以自动化软件发布。作为一家公司，你想要最大限度地减少人为错误的可能性；自动化软件发布就能做到这一点。

将你的代码源上传到版本控制系统，允许你对该代码进行测试、构建或部署。工作流程因公司而异。一些公司会进行手动审批以确保代码符合标准；其他公司则将工作流程与其他质量保证自动化工具集成，等等。

其中一个最关键的用例是加快交付时间，并使开发团队更专注于代码质量而非部署时间。

在开发周期之后，`CodePipeline` 允许你使用控制台检查部署状态，并查看到目前为止哪个阶段已被执行（见图 4-17）。

![](img/527969_1_En_4_Fig17_HTML.jpg)

屏幕显示源、Terraform 以及计划与部署。AWS `CodeBuild` 于 15 小时前成功。

**图 4-17** 检查部署状态

与第三方软件的集成是另一个考虑因素。例如，公司可以使用 GitHub、GitLab 或 Bitbucket 将代码上传到 `CodeCommit`，并在 Jenkins 上触发操作。同样，配置可能因公司而异；这完全取决于用例。

`CodePipeline` 另一个关键特性是，它允许你检查部署历史记录，查看部署是失败还是成功，并审查已部署到服务器的内容以及开发团队所做的更改。如图 4-18 所示，历史记录包含三种状态。

![](img/527969_1_En_4_Fig18_HTML.jpg)

一个执行历史记录片段，列出了执行 ID 以及失败、暂停和成功状态。

**图 4-18** `CodePipeline` 历史记录

- **成功** 表示管道已成功部署到目标，未出现任何问题。
- **失败** 表示一个或多个阶段由于某些原因而失败。
- **已取代** 表示用户应停止此管道或消除其中一个阶段。

#### `CodeDeploy` 组件

在讨论 `CodeDeploy` 时，有不同的组件。首先是**应用程序**，它被认为是 `CodeDeploy` 组件的第一个部分，是部署组（例如 EC2 实例或本地服务器）的集合；此外，**部署配置**定义了你的部署将如何工作。

之前提到的另一个组件 `buildspec` 是最重要的部分；它负责应用程序将如何部署到实例或目标。最后但同样重要的是，**部署组**充当环境角色，例如生产、质量保证、用户验收测试或开发环境。

在处理部署时，你必须理解部署类型或策略，以及将使用哪种 DevOps 来满足公司的需求。部署策略定义了前往环境（如生产环境）的网络流量，这可以控制停机时间并尽可能将其最小化。当你用新部署替换旧部署时，将如何进行？

要了解更多关于部署策略的信息，请参考第 5 章。

## 项目：使用 AWS `CodePipeline` 创建基本管道

在 `CodePipeline` 中创建管道的最简单方法之一是使用 AWS 的设置向导。在本节中，我将向你展示如何使用 `CodePipeline` 将 S3 存储桶中的 Web 应用程序部署到 EC2 实例。

步骤如下：

1.  创建一个 S3 存储桶。
2.  在 EC2 实例上安装 `CodeDeploy` 代理。
3.  在 `CodeDeploy` 内创建应用程序。
4.  创建一个管道，将应用程序部署到 EC2。

### 步骤 1：创建 S3 存储桶

这一步很简单；从控制台中选择 `S3`，如图 4-19 所示。

![](img/527969_1_En_4_Fig19_HTML.jpg)

创建存储桶的一个片段包括通用配置，其中包含存储桶名称、AWS 区域，以及可选的从现有存储桶复制设置。

图 4-19

创建 S3 存储桶代码管道

下载已上传到 GitHub ([`https://github.com/OsamaOracle`](https://github.com/OsamaOracle)) 的应用程序。我将使用一个部署在 Linux 操作系统上的应用程序。然后，将文件上传到我们之前创建的 S3 存储桶，如图 4-20 所示。

![](img/527969_1_En_4_Fig20_HTML.jpg)

Amazon S3 中的上传片段包括文件和文件夹选项。它由添加文件、添加文件夹按钮和一个表格组成。该表格列出了名称、文件夹、类型和大小。

图 4-20

将应用程序上传到 S3

### 授予对 EC2 的访问权限

下一步是创建一个 IAM 角色来授予对 EC2 的访问权限，如图 4-21 所示。(如果你已经熟悉此过程，可以跳过此步骤。)

**注意**

你可能会注意到，本节中的某些步骤与 CodePipeline 和 CodeDeploy 相同。这样做的目的是向你展示并让你理解两者的配置是多么简单。

![](img/527969_1_En_4_Fig21_HTML.png)

显示角色信息的角色截图，其中包含一个搜索栏，并且“创建角色”按钮被高亮显示。

图 4-21

创建一个 IAM 角色

一旦你点击“Create role（创建角色）”，就会出现一个新屏幕，如图 4-22 所示。点击 Next（下一步）；创建此角色允许 EC2 实例代表你调用 AWS 服务。

![](img/527969_1_En_4_Fig22_HTML.jpg)

一个片段显示了选择受信任实体信息，其中选择了受信任服务以及其他三个选项：AWS 账户、SAML 2.0 联合身份验证和自定义信任策略。用例中包含了常见用例：EC2 和 Lambda。

图 4-22

为 EC2 创建一个角色

在下一个屏幕中，你需要为此角色添加权限，并搜索名为 `AmazonEC2RoleforAWSCodeDeploy` 的策略，以及另一个名为 `AmazonSSMManagedInstanceCore` 的策略；见图 4-23 和图 4-24。

![](img/527969_1_En_4_Fig24_HTML.jpg)

一个片段显示了选定的权限策略列表，列出了策略名称、类型、描述，并且 `AmazonSSMManagedInstanceCore` 已被选中。

图 4-24

添加 `AmazonSSMManagedInstanceCore` 策略

![](img/527969_1_En_4_Fig23_HTML.jpg)

一个片段显示了添加权限、权限策略，包含名称、类型、描述，并且策略 `AmazonEC2RoleforAWSCodeDeploy` 已被选中。

图 4-23

添加 `AmazonEC2RoleforAWSCodeDeploy` 策略

添加完这些策略后，给角色起一个你以后能记住的名字；对我来说，我将其命名为 `Ec2Codepipeline`，如图 4-25 所示。

![](img/527969_1_En_4_Fig25_HTML.jpg)

屏幕显示角色详细信息，包括角色名称和描述，并选择受信任实体，附带一段代码片段。

图 4-25

为角色命名

### 步骤 2：启动 EC2 实例

接下来，我们需要启动 EC2 实例；我不会重复这些步骤，因为本章前面已经讨论过，但有两个不同之处：将角色分配给 EC2 实例，并且实例数量需要为 2。见图 4-26。

![](img/527969_1_En_4_Fig26_HTML.jpg)

屏幕显示摘要和高级详细信息，包括购买选项、域加入目录和 IAM 实例配置文件信息。

图 4-26

为 CodeDeploy 项目创建 EC2 实例

### 步骤 3：在 EC2 上安装 CodeDeploy 代理

在此步骤中，我们需要在 CodeDeploy 中创建应用程序。

我们将允许 CodeDeploy 在 EC2 内部安装代理，并选择 CodeDeploy 支持的部署策略。

为此，请选择创建应用程序；名称由你决定。在我们的例子中，它将命名为第一个项目，但计算平台应为 `EC2/on-premises`，如图 4-27 所示。

![](img/527969_1_En_4_Fig27_HTML.jpg)

屏幕显示开发工具 Code Deploy 应用程序，其中包含应用程序名称和计算平台，右侧面板中未显示任何结果。

图 4-27

选择应用程序，CodeDeploy

![](img/527969_1_En_4_Fig28_HTML.jpg)

屏幕显示部署组、应用程序、部署组名称，包含输入部署和首次部署。最后是创建部署组。

图 4-28

创建应用程序后的屏幕，你将能够创建一个部署组

-   创建应用程序后，我们需要为该应用程序创建一个部署组，以选择适当的名称。

-   服务角色应该事先创建好。

-   在部署类型下，选择 `In-place（就地部署）`。

-   将部署设置设置为 `CodeDeployDefault.OneAtOnce`。

-   禁用负载均衡器设置。

图 4-28 说明了这一切。

你需要配置部署类型，如图 4-29 所示。

![](img/527969_1_En_4_Fig29_HTML.jpg)

屏幕显示部署类型选项。已选中并高亮显示了“就地”选项。

图 4-29

部署类型

下一部分是“环境配置”，如图 4-30 所示。

![](img/527969_1_En_4_Fig30_HTML.jpg)

屏幕显示环境配置，其中选中了“Amazon EC2 实例”复选框。

图 4-30

环境配置设置

部署配置将负责通过 AWS Systems Manager 安装 CodeDeploy 代理；你可以选择安装方式。见图 4-31。

![](img/527969_1_En_4_Fig31_HTML.jpg)

屏幕显示代理配置，其中包含 AWS Systems Manager，并且“立即”和“计划更新”选项被高亮显示。

图 4-31

安装 CodeDeploy 代理

部署组中的最后一步是设置部署设置，例如应用程序的部署速度以及部署的成功或失败条件；见图 4-32。

![](img/527969_1_En_4_Fig32_HTML.jpg)

屏幕显示部署设置、负载均衡器、高级选项和创建部署组。

图 4-32

部署组、部署设置

### 第 4 步：创建管道

现在，我们将从控制台创建管道，并选择 `CodePipeline`，如图 4-33 所示。

![](img/527969_1_En_4_Fig33_HTML.png)

屏幕显示 `CodePipeline` 选项已选中并高亮，而右侧面板显示 AWS `CodePipeline` 的描述，其中 `创建管道` 按钮被高亮显示。

**图 4-33** `CodePipeline` 主页面

一旦你点击创建管道，会出现一个新屏幕，要求你为管道选择一个名称。

对于服务角色，你有两个选择：创建一个新的，或者选择一个之前已创建的；参见图 4-34。

对于高级设置，保留所有默认值。

![](img/527969_1_En_4_Fig34_HTML.jpg)

屏幕显示管道的设置，包括命名管道、选择新的服务角色以及提供角色名称的选项。

**图 4-34** `CodePipeline` 设置

接下来，我们必须选择需要为其创建管道的应用程序，该应用程序我们已经上传到 `S3` 存储桶；参见图 4-35。

![](img/527969_1_En_4_Fig35_HTML.jpg)

屏幕显示添加源阶段的信息，包括选择源提供商、指定存储桶和 `S3` 对象键，以及使用推荐的 `Amazon CloudWatch Events` 选择变更检测选项。

**图 4-35** `CodePipeline` 的添加源阶段

对于构建阶段，跳过该阶段，因为我们不会构建任何内容；然后点击 `下一步` 并确认。

在最后一步，“添加部署阶段”页面中，选择 `CodeDeploy`、我们之前创建的应用程序名称以及关联的部署组，如图 4-36 所示。

![](img/527969_1_En_4_Fig36_HTML.jpg)

屏幕显示添加部署阶段、部署提供商、区域、应用程序名称和部署组。

**图 4-36** `CodePipeline` 的部署阶段

恭喜，您刚刚使用 `CodePipeline` 创建了第一个项目。您可以向管道添加阶段，从而更深入地了解 `CodePipeline`。

前面的示例非常直接，能让您了解 `CodePipeline` 的工作原理。我将演示另一个示例，不过这次我们将使用 CI/CD 并将 `CodePipeline` 与 `GitHub` 集成。

## 将 `CodePipeline` CI/CD 与 `GitHub` 集成

此项目的思路是将一个用 HTML 编写的简单静态网站从 `GitHub` 部署到 `Amazon S3`；当开发者进行代码变更时，他们将创建一个 `GitHub` 拉取请求以将代码合并到 `master/main` 分支。合并操作将触发一个事件（`CodePipeline` 内的 `GitHub` 集成），并根据我们编写的配置将这些更改推送到 `S3`。

## 第一步：创建存储桶

第一步是创建用于托管网站的存储桶；在我的例子中，我将其命名为 `website-static`，没有进行特殊配置；`S3` 存储桶的属性如下，如图 4-37 所示。

![](img/527969_1_En_4_Fig37_HTML.jpg)

屏幕显示创建存储桶的信息，包括常规配置选项，例如指定存储桶名称和 AWS 区域，以及从现有存储桶复制设置的功能。

**图 4-37** 创建 `website-static` 存储桶

-   无公共访问权限。
-   无版本控制。
-   未启用任何策略或安全功能。

## 第二步：创建代码管道

下一步将从控制台创建代码管道。选择 `CodePipeline` 并点击“创建管道”，如图 4-38 所示。

![](img/527969_1_En_4_Fig38_HTML.jpg)

屏幕显示管道列表，包含名称、最近执行、最新源修订和最后执行信息。创建管道按钮被高亮显示。

**图 4-38** 为项目创建管道

点击按钮后，控制台会将您重定向到另一个页面，即配置页面；参见图 4-39。

为您的管道选择一个清晰的名称，以便能理解其用途。

![](img/527969_1_En_4_Fig39_HTML.jpg)

屏幕显示选择管道设置、管道名称、服务角色、角色名称和高级设置。

**图 4-39** 管道配置，选择管道名称

在同一页面上，AWS 会要求您创建一个服务角色，这是一组权限，允许 `CodePipeline` 与其他 AWS 服务交互；您可以保留服务角色的默认名称，也可以自行选择名称。

在高级设置中，您将选择存储桶，如图 4-40 所示，或者您可以允许管道为您创建一个，但 `CodePipeline` 会设置名称。

![](img/527969_1_En_4_Fig40_HTML.jpg)

屏幕显示高级设置，包括制品存储、存储桶以及用于选择默认 AWS 托管密钥的加密密钥。

**图 4-40** 选择 `S3` 存储桶名称

## 第三步：配置源提供商

点击 `下一步`，下一个屏幕将允许您选择代码上传到的源提供商；在我们的例子中，将是 `GitHub` 版本 2。

屏幕将会展开，允许您将 `GitHub` 与管道连接并创建连接，如图 4-41 所示。

如果这是您第一次使用 `CodePipeline` 连接到 `GitHub`，请点击右侧的 `连接到 GitHub` 按钮。这样做将打开一个新的 `AWS Developer Tools` 窗口，允许您建立新连接。如果尚未登录，系统将要求您登录 `GitHub`。

> **注意**
>
> `GitHub` 版本 1 和 `GitHub` 版本 2 的区别在于，`GitHub` 版本 1 只能下载源代码；`GitHub` 版本 2 允许您克隆它，以便访问元数据。

![](img/527969_1_En_4_Fig41_HTML.png)

屏幕显示新的 `GitHub` 版本 2 基于应用程序的操作、连接、存储库和分支名称，深色屏幕显示 Amazon Web Services 的 `GitHub` AWS 连接器，用于选择授权 AWS 连接器拥有 `GitHub`。

**图 4-41** 管道配置，`GitHub` 集成

## 第四步：安装连接器

当您创建连接时，允许 AWS 安装连接器，如图 4-42 所示。

![](img/527969_1_En_4_Fig42_HTML.jpg)