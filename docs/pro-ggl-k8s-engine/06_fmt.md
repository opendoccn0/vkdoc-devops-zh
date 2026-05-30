# 六、GKE 安全

在本章中，您将学习保护 GKE 集群的最佳实践。将讨论以下主题:

*   谷歌云共享责任模型(GCSRM)
*   基础设施安全
*   应用开发和发布安全性

## 介绍

IT 安全是防止对各种资产(如应用和网络、数据以及硬件资源)进行未经授权的访问的总体策略。它还保护敏感数据，维护数据完整性，并保护组织的整个生态系统免受恶意黑客的攻击。Google Cloud 的安全性是云提供商和客户的共同责任。Google 提供了一个模型，Google Cloud Shared responsibility Model(GCSRM)，为如何处理安全需求提供指导。

## 谷歌云共享责任模型(GCSRM)

GCSRM 定义了 Google 及其客户在管理各种 GCP 组件和服务的安全性方面的责任。GCSRM 取决于工作负载，从底层(即硬件)开始，覆盖从底层到应用层的所有领域。对于基础设施即服务(IaaS)层，谷歌负责提供硬件、存储和网络级别的安全性，对于软件即服务(SaaS)层，它负责除访问策略和内容之外的一切。对于 GKE 这样的平台即服务(PaaS)层，谷歌的责任介于 IaaS 和 SaaS 之间。图 6-1 显示了谷歌云的共享责任模型，并详细说明了谷歌和客户在 IaaS、PaaS 和 SaaS 方面的责任。

![img/495003_1_En_6_Fig1_HTML.jpg](img/495003_1_En_6_Fig1_HTML.jpg)

图 6-1

谷歌云的共享责任模式

GKE 组件属于 PaaS 类别。

以下是 GKE 的组成部分，由谷歌根据其共享责任模式进行管理(表 6-1 )。

表 6-1

Google 管理的 Kubernetes 组件

| 成分 | 描述 |
| --- | --- |
| **底层硬件\软件基础设施** | 谷歌负责硬件、固件、内核、存储、操作系统、网络等。这些组件的安全性通过数据加密、高度安全的数据中心和使用安全软件开发模式来维护。 |
| **立方分布** | Google 负责 Kubernetes 版本的补丁更新，并在共享责任模式下提供 Kubernetes 的最新上游版本。 |
| **集群节点操作系统** | 集群节点操作系统映像由 Google 管理，例如容器优化操作系统(COS)和 Ubuntu。如果用户选择自动升级选项，GKE 将代表用户执行升级。 |
| **控制面板** | 控制面板的升级和管理是谷歌的责任。这包括 Kubernetes 主虚拟机、调度程序、API 服务器、集群 CA、身份和访问管理(IAM)验证器和授权器、审计日志配置等，以及其他控制器，如复制控制器。 |

GKE 使用经过认证的 Kubernetes 版本，该版本可确保应用在本地环境和 GKE 环境之间顺利迁移，并支持客户将单个工作负载分散到多个 GKE 环境中。GKE 还负责提供 Kubernetes 版本的一致升级。

根据共享责任模型，客户的责任是管理运行工作负载的工作节点。客户还必须定义 Pod、服务和配置的部署规则，包括设置网络策略以限制 Pod 到 Pod 的流量，并定义 Pod 安全策略。客户还负责管理工作节点上部署的应用。

Google 负责开发和发布容器运行时和 Kubernetes 组件(如 `kubelet` 和 `kube-proxy`)的补丁。客户的责任是通过选择手动模式或选择自动升级选项，使用 GKE 的集群管理功能来应用这些修补程序。

`worker node` 自动升级选项定期向 `worker node` 应用更新，包括对 `worker node` 操作系统和 Kubernetes 组件的更新，按照最新的稳定版本。这也包括安全补丁。对于容器映像的漏洞管理，客户负责修补和加固。GKE 使用谷歌容器注册表提供了检测映像漏洞的原生功能。此外，客户还可以使用流行的第三方产品，如 Twistlock (Palo Alto)、AquaSec 和 Sysdig，来保护他们的容器映像。

基于容器的应用可能会受到错误配置和软件错误的影响。违规可能会导致对工作负载和计算资源的未经授权的访问。以下是 GCP 容器安全的分类。

*   基础设施安全
*   应用开发安全性
*   应用发布安全性

在本章中，我们将涵盖这些类别。此外，读者还将了解保护运行在 GCP 上的容器化应用、工作负载和集群的最佳实践和方法。

## 基础设施安全

谷歌提供了各种安全功能来保护平台。GKE 使用谷歌云的原生功能，如身份和访问管理、审计日志、应用层机密加密和工作负载身份。GCP 还利用 Kubernetes 的本地安全特性，如基于角色的访问控制(RBAC)，根据单个用户的角色来管理对网络资源的访问。

以下是 GCP 基础设施安全的类别:

*   **身份和访问管理:** GKE 利用 GCP 提供的 `IAM` 来管理对项目级资源的访问，并使用 Kubernetes native `RBAC` 来管理对 Kubernetes 集群和名称空间的访问。
*   **审计日志记录:** GKE 捕获 Kubernetes 日志，安全管理员可以使用这些日志进行进一步分析，并针对特定的安全事件生成警报。GKE 通过云审计日志自动记录 Kubernetes 审计日志。
*   **联网:** 为了确保点对点通信的安全，GKE 利用了网络策略。通过网络策略，用户可以控制 GKE 集群的 pod 和服务之间的通信。通过 Kubernetes 的网络策略 API，我们可以创建 Pod 级防火墙规则来控制 GKE 集群中的 Pod 和服务之间的通信。
*   此外，网络策略还有助于定义单个 GKE 集群为多个应用层提供服务的场景规则。例如，您可以创建一个网络策略来确保 web 应用中的前端服务不能与支付服务(应用层)直接通信。您还可以限制特定命名空间中的 pod 和服务访问不同命名空间中的其他 pod 或服务。
*   **合规性和最低主机操作系统:** GKE 支持合规性认证，包括 ISO 27001、ISO 27017、ISO 27108、HIPAA 和 PCI-DSS。客户有责任确保在 GCP 服务级别(使用控制台、`gcloud shell` 或 API)和应用级别实施合规性控制。
*   **自动升级组件:** Google 负责用最新的 Kubernetes 版本给 Kubernetes 主程序打补丁。修补/升级工作节点是用户的责任。用户可以手动应用补丁程序，也可以选择自动升级选项。在自动升级场景下，GKE 负责在操作系统层进行补丁管理。
*   **加密密钥和秘密加密:** GKE 支持将 GCP `KMS` 与 GCP 管理的密钥或客户管理的加密密钥一起用于数据加密。GCP 秘密管理器提供了存储和管理秘密的功能，如二进制 blobs 或文本字符串。GCP `IAM` 服务用于控制对 Secret Manager 的访问。此服务可用于保护信息，如应用所需的数据库密码、密钥或 TLS 证书。GCP 秘密管理器可用于在 GKE 集群中存储敏感数据，如密码、OAuth 令牌和 SSH 密钥。
*   **集群强化:** 在集群安全性方面，GKE 推荐基于 CIS GKE 库本内特基准的集群强化，这是 CIS 库本内特基准的一个子集。
*   **工作负载身份:** 容器化的应用可能使用其他 GCP 服务，例如，GCP 存储或云 SQL。为了连接这些服务，应用应该使用 GCP `IAM` 服务对服务进行身份验证和访问。`Workload Identity` 使用 Google 管理的服务帐户共享身份验证凭据，遵循应用身份验证的最小特权原则。
*   **托管 SSL 证书:** 容器化的应用可能需要通过互联网访问，使用 HTTPS 来确保对系统的安全访问。用户可以直接从第三方供应商那里获得并管理这些证书，或者使用 Google 提供的证书，其中证书管理和更新由 Google 自己处理。

### 身份和访问管理

在本节中，您将了解 GCP 为保护 GKE 基础设施而提供的身份验证类型和授权选项。Google 提供了以下向 GCP 服务验证用户身份的方法:

*   **谷歌登录:** 谷歌登录提供 Gmail 和 G Suite 账户登录 GCP 控制台。
*   **OAuth 2.0:** GCP 支持 `OAuth 2.0` 协议，通过 OpenID Connect 对用户进行认证。
*   **Firebase 认证:** 它通过脸书、推特和谷歌账户提供用户认证。
*   **用户 API:** 使用 Google App Engine 内置的 `Users API` 服务对 Google 和 G Suite 账户进行认证。

以下是与 GKE 服务交互的渠道:

*   谷歌云平台控制台，即 web 界面
*   Cloud SDK 和 Cloud Shell，它们提供了命令行界面
*   自定义应用的 REST API 接口
*   Kubernetes 原生 Kubernetes 实用程序

#### GCP 控制台

GCP 控制台是一个基于 web 的用户界面，用于创建项目和管理 GCP 资源，例如计算资源、存储、GKE 集群等。

### GCP 控制台功能

*   GCP 控制台提供了一个直观的界面来管理 GCP 项目和强调服务。
*   该控制台提供了对所有 GCP 服务和 API 的轻松访问，具有特定于所有 GCP 服务和 API 的仪表板，以及对每个服务的管理资源的访问。

### 访问 GCP 控制台

![img/495003_1_En_6_Fig2_HTML.jpg](img/495003_1_En_6_Fig2_HTML.jpg)

图 6-2 谷歌云平台登录

*   **第一步:** 要访问 GCP 控制台，请点击以下链接: [`https://console.cloud.google.com`](https://console.cloud.google.com)
*   链接会打开签到页面，如图 6-2 所示。

![img/495003_1_En_6_Fig3_HTML.jpg](img/495003_1_En_6_Fig3_HTML.jpg)

图 6-3 谷歌云平台密码

*   **第二步:** 输入邮件地址，然后点击下一步按钮。
*   现在输入您的密码，点击下一步按钮，如图 6-3 所示。

![img/495003_1_En_6_Fig4_HTML.jpg](img/495003_1_En_6_Fig4_HTML.jpg)

图 6-4 谷歌云平台仪表板

*   成功登录后，您将看到 GCP 仪表板，从中您可以访问各种 GCP 服务，包括存储、IAM & Admin、计算引擎和 Kubernetes 引擎(图 6-4 )。

## 云 SDK

Cloud SDK 是 Google 为 Java、Python、GO 等流行编程语言开发的一套命令行工具。用户可以使用这些工具与存储、计算引擎、BigQuery、GKE 集群和其他 GCP 服务进行交互。拥有谷歌云账户的用户可以免费使用 Cloud SDK。

### gcloud

Cloud SDK 提供了一个命令行界面，称为 `gcloud` shell。对于 GKE 管理，`gcloud` shell 可用于创建 GKE 集群，并管理 GKE 认证和 GKE 集群管理。

### kubectl

`kubectl` 提供了控制 Kubernetes 集群的命令。它允许部署应用、检查和管理集群资源以及查看日志。

### 安装云 SDK

在本节中，您将了解如何在 Red Hat 和 CentOS 中安装 Cloud SDK。Google 云计算实例已经捆绑了 Cloud SDK。如果您正在使用 Google Compute Instance，可以跳过以下步骤。

**先决条件**:

![img/495003_1_En_6_Fig5_HTML.jpg](img/495003_1_En_6_Fig5_HTML.jpg)

图 6-5 谷歌云平台创建项目

*   登录您的 Google 帐户。
*   应该为您的谷歌云项目启用计费。
*   导航到项目选择器页面，选择现有项目，或者创建一个新项目，如图 6-5 所示。

采取以下步骤在您的 Red Hat Enterprise Linux (RHEL)机器上安装 Cloud SDK(适用于不基于 GCP 的虚拟机)。

*   **步骤 1:** 通过执行以下代码，使用云 SDK 存储库更新 `yum` 配置。

```
sudo tee -a /etc/yum.repos.d/google-cloud-sdk.repo << EOM
[google-cloud-sdk]
name=Google Cloud SDK
baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
       https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOM
```

![img/495003_1_En_6_Fig6_HTML.jpg](img/495003_1_En_6_Fig6_HTML.jpg)

图 6-6 `gcloud init` 命令的结果

*   **第二步:** 执行以下命令安装 Cloud SDK。
*   **命令:** `yum install google-cloud-sdk`
*   **步骤 3:** 执行以下命令触发认证过程。
*   **命令:** `gcloud init`
*   执行前面的命令后，将显示图 6-6 所示的结果。

![img/495003_1_En_6_Fig7_HTML.jpg](img/495003_1_En_6_Fig7_HTML.jpg)

图 6-7 `gcloud init` 认证 URL

*   复制身份验证 URL 并将其粘贴到您的浏览器中。浏览器页面将显示验证码。将验证码粘贴回终端，如图 6-7 所示。
*   **第四步:** 在浏览器窗口，审核应用权限，点击接受，输入验证码后在命令行复制粘贴返回的代码。否则，代码会自动发送到命令行工具。
*   **步骤 5:** 选择此配置的凭证。
*   设置好凭证后，`gcloud` 会提示输入此配置的默认项目。从列表中选择一个项目 ID。

Kubernetes 支持两种类型的帐户。第一种类型是用户帐户，即普通用户的帐户，它不由 Kubernetes 管理，不能通过 `kubectl` 命令创建或删除。第二种类型是服务帐户，由 Kubernetes 创建和管理。服务帐户只能由 Kubernetes 对象使用，例如 Pods。

在 GKE，谷歌管理的 Kubernetes 用户账户可以是谷歌云服务账户，也可以是谷歌账户。Kubernetes 服务账户和 Google 云服务账户本质上是不同的。Kubernetes 服务帐户属于定义它们的集群，而 Google 云服务帐户是 Google Cloud 项目本身的一部分。使用云身份和访问管理，Google 云服务帐户可以轻松获得对 GKE 集群以及 Google 云资源的访问权限。与 CIS GKE 基准测试建议 6.2.1 保持一致:“不要使用计算引擎默认服务帐户运行 GKE 集群。”

身份验证之后，我们必须为这些身份提供授权，以便在 Kubernetes 集群上创建、更新、读取或删除操作。

**认证和授权的最佳实践:**

*   **禁用传统授权:** 应该使用 RBAC 和云 IAM 来定义允许用户和服务帐户在 Kubernetes 集群上执行操作的策略。为了确保 RBAC 根据最小特权模型限制权限，我们必须禁用遗留授权。以下命令可用于在创建 Kubernetes 集群时禁用遗留授权。
*   **命令:** `gcloud container clusters create CLUSTER_NAME -no-enable-legacy-authorization`
*   **禁用基本认证:** 基本认证通过用户名和密码对用户进行认证，这些信息以未加密的纯文本形式存储时，可能会导致暴力攻击。为了防止这种情况，必须禁用基本身份验证。从 GKE 版本 1.2 及更高版本开始，默认情况下，群集的基本身份验证处于禁用状态。
*   **禁用客户端证书:** 对于使用 GKE 版本 1.12 及更高版本创建的集群，默认情况下禁用客户端证书颁发。

### 云 IAM 策略

本节将描述如何创建云访问和管理策略，以允许授权用户和服务帐户与 GKE 交互。通过云 IAM 策略，我们可以限制谁可以访问我们的项目以及他们可以执行什么操作。Cloud IAM 与 Kubernetes RBAC 合作，在项目级别为用户和服务帐户提供授权，RBAC 控制对 Kubernetes 对象或名称空间级别的访问。

#### 云 IAM 角色的类型

GCP 提供以下类型的 IAM 角色:

*   预先限定的
*   原始的
*   习俗

##### 预定义的 GKE 角色

GKE 提供了预定义的角色，这些角色提供了对特定谷歌云资源的访问。

以下是 GKE 的预定义角色:

*   `roles/container.admin`
*   `roles/container.viewer`
*   `roles/container.hostServiceAgentUser`
*   `roles/container.clusterAdmin`
*   `roles/container.clusterViewer`
*   `roles/container.developer`

要查看预定义的权限，请执行以下步骤:

![img/495003_1_En_6_Fig8_HTML.jpg](img/495003_1_En_6_Fig8_HTML.jpg)

图 6-8 IAM & Admin

*   **第一步:** 点击 IAM & Admin，如图 6-8 。

![img/495003_1_En_6_Fig9_HTML.jpg](img/495003_1_En_6_Fig9_HTML.jpg)

图 6-9

角色

*   **第二步:**点击角色选项，如图 6-9 所示。

![img/495003_1_En_6_Fig10_HTML.jpg](img/495003_1_En_6_Fig10_HTML.jpg)

图 6-10

过滤表

*   **第三步:**在角色页面中，点击【过滤表】，如图 6-10 所示。

![img/495003_1_En_6_Fig11_HTML.jpg](img/495003_1_En_6_Fig11_HTML.jpg)

图 6-11

按类型筛选表并用于

*   **第四步:**现在过滤角色，如下图 6-11 :

    *   类型:预定义

    *   用于:Kubernetes 发动机

![img/495003_1_En_6_Fig12_HTML.jpg](img/495003_1_En_6_Fig12_HTML.jpg)

图 6-12

库引擎管理

*   **第五步:**选择任意选项，如 Kubernetes 引擎管理，如图 6-12 所示。

![img/495003_1_En_6_Fig14_HTML.png](img/495003_1_En_6_Fig14_HTML.png)

图 6-14

原始角色

![img/495003_1_En_6_Fig13_HTML.jpg](img/495003_1_En_6_Fig13_HTML.jpg)

图 6-13

库引擎管理说明

*   **第六步:**一旦选择了 Kubernetes 引擎管理选项，你就可以在屏幕右侧的面板中看到它的描述，如图 6-13 所示。

##### 原始角色

原始云 IAM 角色是历史角色，为用户提供对所有 Google 云资源的全局和项目级访问。作为最佳实践，使用预定义的角色来保护项目和集群。基本角色有以下几种类型(参见图 6 14):

*   **查看者**:该角色授予只读权限。

*   **编辑**:除了修改对象状态的权限外，该角色还授予读取权限。

*   **所有者**:该角色允许编辑权限，具有设置计费和管理角色的额外权限，以及对项目及其资源的权限。

###### 服务帐户用户角色

服务帐户用户角色(`roles/iam.serviceAccountUser`)可以分配给项目中的所有服务帐户，也可以分配给特定的服务帐户级别。在服务帐户上被授予服务帐户用户角色的用户可以使用它来间接访问该服务帐户可以访问的所有资源。例如，如果一个服务帐户被授予 Kubernetes 引擎集群管理员(`roles/Kubernetes Engine Cluster Admin`)角色，则在该服务帐户上被授予服务帐户用户角色(`roles/iam.serviceAccountUser`)的用户可以作为服务帐户来启动 GKE 集群。在这个流程中，用户模拟服务帐户，使用授予的角色和权限执行任务。

现在让我们回顾一下 GKE 在 GCP 的角色。

![img/495003_1_En_6_Fig15_HTML.jpg](img/495003_1_En_6_Fig15_HTML.jpg)

图 6-15

IAM & Admin

*   **第一步:**点击 IAM &管理区，如图 6-15 。

![img/495003_1_En_6_Fig16_HTML.jpg](img/495003_1_En_6_Fig16_HTML.jpg)

图 6-16

角色

*   **第二步:**点击角色选项，如图 6-16 所示。

![img/495003_1_En_6_Fig17_HTML.jpg](img/495003_1_En_6_Fig17_HTML.jpg)

图 6-17

过滤表

*   **第三步:**在角色页面，点击过滤表，如图 6-17 。

![img/495003_1_En_6_Fig18_HTML.jpg](img/495003_1_En_6_Fig18_HTML.jpg)

图 6-18

过滤表服务帐户管理选项

*   **第四步:**现在过滤角色，选择服务账户管理，然后选择服务账户管理选项，如图 6-18 所示。

![img/495003_1_En_6_Fig19_HTML.jpg](img/495003_1_En_6_Fig19_HTML.jpg)

图 6-19

服务帐户管理描述

*   **第五步:**选择服务账户管理选项后，您会在页面右侧的面板下看到描述和权限(图 6-19 )。

服务帐户管理权限如下:

*   `iam.serviceAccounts.create`

*   `iam.serviceAccounts.delete`

*   `iam.serviceAccounts.get`

*   `iam.serviceAccounts.getIamPolicy`

*   `iam.serviceAccounts.list`

*   `iam.serviceAccounts.setIamPolicy`

*   `iam.serviceAccounts.update`

*   `resourcemanager.projects.get`

*   `resourcemanager.projects.list`

##### 自定义角色

如果预定义的角色不够，我们可以定义自己的自定义角色。

###### 基于角色的访问控制

Kubernetes 的本地 RBAC 是一种基于单个用户角色来管理集群资源访问的方法。

通过 RBAC，我们可以定义允许 Kubernetes 主体(软件、Kubernetes、用户)对 Kubernetes 实体(pod、节点)执行的操作(即获取、更新、删除)。

RBAC 用于在集群级别或在 Kubernetes 名称空间内提供对 Kubernetes 资源的访问。通过 RBAC，我们还可以控制对谷歌账户、谷歌云服务账户和 Kubernetes 服务账户的访问。

GKE 遵循 CIS GKE 基准建议 5.6.1:“使用名称空间在资源之间创建管理边界。”根据最小特权原则，建议通过创建单独的名称空间或集群，给予团队有限的访问 Kubernetes 的权限。GCP 云 IAM 和 Kubernetes RBAC 合作，以促进这一点。

Kubernetes 提供以下类型的 RBAC 权限:

*   **角色和集群角色:**用户或用户组的一组权限。角色始终局限于单个命名空间，而 ClusterRole 是群集范围的。

*   **RoleBinding 和 ClusterRoleBinding:** 它们分别将角色/集群角色中定义的权限授予一个用户或一组用户。RoleBindings 绑定到某个命名空间，ClusterRoleBindings 是集群全局的。

例如，在图 6-20 中，为名称空间`monitoring`定义了角色，并为`monitoring`名称空间中的所有窗格提供了只读权限(`get`、`watch`和`list`)。

![img/495003_1_En_6_Fig20_HTML.jpg](img/495003_1_En_6_Fig20_HTML.jpg)

图 6-20

不可磨灭的作用

用户和用户组分别称为主题或主题组。现在，在创建 Role/ClusterRole 之后，我们必须在 RoleBinding/ClusterRoleBinding 中将它们分配给一个主题或一组主题。

在 GKE，受试者分为以下类型(表 6-2 ):

表 6-2

GKE 主题类型

| 学科 | 值类型 | 描述 |
| --- | --- | --- |
| 久世服务帐户 | 服务帐户 | Kubernetes 服务帐户的名称 |
| 谷歌云用户帐户 | 用户 | 谷歌云的注册电子邮件地址 |
| 云 IAM 服务帐户 | 用户 | 自动生成的云 IAM 服务帐户电子邮件地址 |
| g 套件谷歌组地址(测试版)在一个验证的领域 | 组 | 本身是 gke-security-groups@customerdomain.com 谷歌集团成员的谷歌集团的电子邮件地址 |

我们已经定义了角色绑定，如图 6-21 所示，将`podreader`角色授予 GKE 主体。

![img/495003_1_En_6_Fig21_HTML.jpg](img/495003_1_En_6_Fig21_HTML.jpg)

图 6-21

古巴人的劳力士

### 审核日志记录

Kubernetes 集群生成 Kubernetes 审计日志，记录所有对 GKE 集群的 API 调用。安全管理员可以进一步分析这些日志，以便进行安全审计和监控。GKE 通过云审计日志和 Stackdriver（现在叫做 Google Operations）日志自动记录 Kubernetes 审计日志。作为最佳实践，Google 在创建 GKE 集群时默认启用云操作或 Stackdriver 日志记录。

操作系统日志不同于云审计日志和 Kubernetes 审计日志。为了访问 Kubernetes worker node (VM) 操作系统级日志，用户可以使用 GCP 控制台启用 Linux 审计日志记录。

以下是审计日志的类型：

*   **管理员活动日志：** 该日志包含与 API 调用和其他管理员活动相关的日志，例如修改 GKE 配置、GKE 资源元数据等。每当用户创建任何对象或更改访问管理权限时，都会在管理活动日志下记录日志。要查看管理活动日志，用户必须具有以下 Cloud IAM 角色：`日志记录/日志查看器`或`项目/查看器`。默认情况下，管理活动日志记录是启用的，不需要额外的费用。

*   **数据访问日志：** 该日志记录了读取 GKE 资源的配置或元数据的 API 调用的日志。数据访问日志不会将在公共共享资源上执行的数据访问操作记录为日志。要查看数据访问日志，用户必须具有以下 Cloud IAM 角色：`日志记录/私有日志查看器`或`项目/查看器`。应该明确启用数据访问日志，这是由 GCP 收费的。

### 通过 Google Cloud 控制台查看管理活动日志

通过执行以下步骤，您可以查看管理活动日志。

![img/495003_1_En_6_Fig22_HTML.jpg](img/495003_1_En_6_Fig22_HTML.jpg)

图 6-22 日志查看器选项

*   **步骤 1：** 按照“访问 GCP 控制台”一节所述，使用您的凭据登录 GCP 控制台页面。

*   **步骤 2：** 导航到日志菜单中的日志查看器页面（图 6-22）。

![img/495003_1_En_6_Fig23_HTML.jpg](img/495003_1_En_6_Fig23_HTML.jpg)

图 6-23 不可分的群集日志

*   **步骤 3：** 在页面顶部附近，找到用于选择资源类型的下拉菜单。从下拉菜单中，选择 `Kubernetes 集群`，然后指定位置或选择所有位置。如果选择一个位置，则选择一个特定的群。在我们的例子中，我们选择位置 `us-central1-c`，并选择 `clustertutorial` 作为特定的集群，如图 6-23 所示。

![img/495003_1_En_6_Fig24_HTML.jpg](img/495003_1_En_6_Fig24_HTML.jpg)

图 6-24 Kubernetes 集群，所有日志

*   **第四步：** 选择集群后，会看到所有日志，如图 6-24 所示。

![img/495003_1_En_6_Fig25_HTML.jpg](img/495003_1_En_6_Fig25_HTML.jpg)

图 6-25.1 选择活动日志

*   **步骤 5：** 右边的下一个菜单用于选择日志。在下拉菜单中选择 `活动`，然后点击确定，如图 6-25.1 所示。

选择“活动”后，您将看到相关的详细信息，如图 6-25.2 所示。默认情况下，显示屏会显示所有日志级别。

![img/495003_1_En_6_Fig26_HTML.jpg](img/495003_1_En_6_Fig26_HTML.jpg)

图 6-25.2 Kubernetes 集群，活动日志

## 网络安全性

以下是网络安全的最佳实践和建议。

### 为 Kubernetes 主机启用授权网络

GKE 遵循 CIS GKE 基准建议 6.6.2：“优先选择 VPC 本地集群”，为 Kubernetes 主设备启用授权网络。启用 GKE Kubernetes 主机的授权网络功能有助于限制允许访问 GKE 集群的 IP 地址范围。Kubernetes 引擎通过 GCP IAM 服务使用传输层安全性（TLS）和身份验证来提供从公共互联网对 Kubernetes 主端点的安全访问。

授权网络通过将外部非 GCP 网络访问限制为一组特定的网络地址（例如，您的数据中心 IP 范围），提供了额外的安全层。

### 节点防火墙

节点防火墙机制有助于在基于计算引擎实例的 GKE 节点之间实施状态防火墙规则。防火墙规则限制或允许网络流量。通过使用网络中的标记将防火墙规则应用于实例。标记网络是应用防火墙规则和路由到特定虚拟机实例的一种有用方法。在多个 VPC 网络中，标签不必是唯一的。用户可以在创建计算实例时创建网络标记，并在以后进行编辑。

以下步骤将在现有计算实例中添加一个标记：

![img/495003_1_En_6_Fig27_HTML.jpg](img/495003_1_En_6_Fig27_HTML.jpg)

图 6-26 虚拟机实例页面

*   **步骤 1：** 如本章前面所述，登录谷歌控制台。

*   **第二步：** 导航到虚拟机实例页面，如图 6-26 所示。

![img/495003_1_En_6_Fig28_HTML.jpg](img/495003_1_En_6_Fig28_HTML.jpg)

图 6-27 选择虚拟机实例

*   **第三步：** 选择一个实例，如图 6-27 所示。

![img/495003_1_En_6_Fig29_HTML.jpg](img/495003_1_En_6_Fig29_HTML.jpg)

图 6-28 编辑虚拟机实例

*   **第四步：** 在虚拟机实例详细信息页面，点击编辑选项，如图 6-28 所示。

![img/495003_1_En_6_Fig30_HTML.jpg](img/495003_1_En_6_Fig30_HTML.jpg)

图 6-29 虚拟机实例网络标记

*   **步骤 5：** 在网络标签部分，指定一个或多个标签，例如 `allow-traffic-9000`（图 6-29）。

![img/495003_1_En_6_Fig31_HTML.jpg](img/495003_1_En_6_Fig31_HTML.jpg)

图 6-30 虚拟机实例网络标记—保存

*   **第六步：** 最后点击保存（图 6-30）。

在 GKE，每个节点池都有自己的标签集，可用于管理防火墙规则。默认情况下，节点池的每个计算实例都有一个标记，用于标识特定的 Kubernetes 引擎集群（它属于哪个节点池）。该标签用于 Kubernetes 引擎自动创建的防火墙规则中。用户可以在创建集群或节点池时使用 `gcloud` 命令行中的 `--tags` 标志创建自定义标记，如下所示。

在命令 1 中，我们创建了一个名为 `allow-9000-fwr` 的防火墙规则，通过在所有带有 `allow-9000` 标签的节点上指定一个 `--allow` 标志，允许内部负载均衡器访问端口 9000。

命令 2 应用这个防火墙规则，同时创建一个 Kubernetes 集群 `clustertutorial`，它在 `--tag` 标志中有一个定制的 `allow-9000` 标记，如下所示。

*   **命令 1：**

    ```
    gcloud compute firewall-rules create allow-9000-fwr --target-tags allow-9000 --allow tcp:9000 \
    --network gke --source-range 130.211.0.0/22
    ```

*   **命令 2：**

    ```
    gcloud container clusters create clusterturorial --tags allow-9000
    ```

### 启用 Pods 安全通信的网络策略

GKE 遵循 CIS GKE 基准建议 6.6.7：“确保启用网络策略并进行适当设置。”默认情况下，Kubernetes 集群中的所有 pod 都可以相互通信。用户可以通过网络策略控制点对点通信。

网络策略是一种规范，规定了允许多组 pod 如何相互通信以及如何与其他网络端点通信。群集中的 Pod 使用分配给它们的 IP 地址（也称为 Pod IP 地址）通过网络进行连接。群集管理员可以通过使用网络策略来限制点对点通信。

网络策略资源使用标签来识别和选择特定的 pod，并定义规则来定义允许哪些流量进入所选的 pod。

一旦网络策略附加到 GKE 集群中用于选择特定 pod 的命名空间，它将根据网络策略接受或拒绝任何连接。

我们可以通过使用 Kubernetes `NetworkPolicy` API 创建 Pod 级防火墙规则来定义网络策略。这些防火墙规则决定哪些 pod 和服务可以在 GKE 集群内相互访问。

在 GKE，我们可以在创建 Kubernetes 集群时或之后启用网络策略实施。

GKE 提供了以下方式来启用网络策略实施：

*   通过 `gcloud` 工具

*   通过控制台

*   按 API

在本章中，我们将介绍两种启用网络策略实施的方法（`gcloud` 和控制台）。

## 通过 gcloud 命令启用网络策略实施

通过使用 `–enable-network-policy` 标志，执行以下命令，在创建新集群时启用网络策略实施。从 Cloud SDK 运行以下命令。

*   **命令:**

    `gcloud container clusters create cluster-name --enable-network-policy`

要为现有群集启用网络策略强制，请执行以下命令。

*   **命令:** 运行下面的 `gcloud` 命令，使用标志 `--update-addons=NetworkPolicy=ENABLED` 启用插件。

    `gcloud container clusters update cluster-name --update-addons=NetworkPolicy=ENABLED`

执行以下 `gcloud` 命令，在现有集群上启用网络策略强制，这反过来会重新创建集群的节点池，并启用网络策略强制。

*   **命令:**

    `gcloud container clusters update cluster-name --enable-network-policy`

## 通过 Google 控制台启用网络策略

![img/495003_1_En_6_Fig32_HTML.jpg](img/495003_1_En_6_Fig32_HTML.jpg)

图 6-31 GKE 集群

*   **第一步:** 导航到云控制台中的 Google Kubernetes 引擎菜单，如图 6-31 所示。

![img/495003_1_En_6_Fig33_HTML.jpg](img/495003_1_En_6_Fig33_HTML.jpg)

图 6-32 GKE 创建分类按钮

*   **第二步:** 点击创建集群按钮（图 6-32）。

![img/495003_1_En_6_Fig34_HTML.jpg](img/495003_1_En_6_Fig34_HTML.jpg)

图 6-33 GKE 集群网络选项

*   **步骤 3:** 按照前面章节的说明配置集群。

*   **步骤 4:** 在导航窗格的集群下，点击联网（图 6-33）。

![img/495003_1_En_6_Fig35_HTML.jpg](img/495003_1_En_6_Fig35_HTML.jpg)

图 6-34 GKE 群集启用网络策略选项

*   **第五步:** 选中启用网络策略复选框（图 6-34）。

![img/495003_1_En_6_Fig36_HTML.jpg](img/495003_1_En_6_Fig36_HTML.jpg)

图 6-35 GKE 集群创建选项

*   **第六步:** 点击创建按钮，如图 6-35 所示。

## 通过 Google 控制台启用现有集群的网络策略实施

![img/495003_1_En_6_Fig37_HTML.jpg](img/495003_1_En_6_Fig37_HTML.jpg)

图 6-36 GKE 聚类编辑

*   **步骤 1:** 导航到云控制台中的 Google Kubernetes 引擎菜单，如前面的“通过 Google 控制台启用网络策略”一节所示。

*   **步骤 2:** 点击要实施网络策略的集群，点击铅笔图标旁边的编辑（图 6-36）。

![img/495003_1_En_6_Fig38_HTML.jpg](img/495003_1_En_6_Fig38_HTML.jpg)

图 6-37 GKE 集群编辑下拉菜单启用选项

*   **步骤 3:** 从主设备的网络策略下拉菜单中选择启用（图 6-37）。

![img/495003_1_En_6_Fig39_HTML.jpg](img/495003_1_En_6_Fig39_HTML.jpg)

图 6-38 GKE 集群编辑-保存

*   **第四步:** 点击保存，集群更新后再次点击编辑（图 6-38）。

![img/495003_1_En_6_Fig40_HTML.jpg](img/495003_1_En_6_Fig40_HTML.jpg)

图 6-39 启用节点的 GKE 群集网络策略下拉选项

*   **步骤 5:** 从节点的网络策略下拉菜单中选择启用（图 6-39）。

*   **第六步:** 点击保存，如图 6-38，第四步。

### 创建网络策略

为集群启用网络策略实施后，我们必须使用 Kubernetes `NetworkPolicy` API 定义实际的网络策略。

图 6-40 是一个在 Kubernetes 中通过 YAML 定义网络策略的例子。

![img/495003_1_En_6_Fig41_HTML.jpg](img/495003_1_En_6_Fig41_HTML.jpg)

图 6-40 YAML 网络策略

以下是定义网络策略的必填字段:

*   `apiVersion`
*   `kind`
*   `metadata`
*   `spec`

本书前面的章节已经解释了 `apiVersion`、`kind` 和 `metadata` 字段。

`spec` 字段包含所有那些定义给定名称空间内的网络限制的设置。

`podSelector` 选择策略适用的一组 pod。

在这个示例策略中，选择标签为 `role= database` 的 pod。如果您没有在 `podSelector` 中指定一个值，它会考虑在 `metadata` 部分下定义的指定名称空间中的所有窗格。

`policyTypes` 定义要限制的流量类型（入站为 `ingress`，出站为 `egress`，或两者都有）。如果我们不指定任何策略类型，入口将始终由 `default` 设置，如果网络策略有任何出口规则，将设置 `egress`。

`ingress` 包括入站流量白名单规则。

此示例策略包含一个规则，该规则匹配来自以下三个来源之一的单个端口上的流量:

*   `ipBlock`
*   `namespaceSelector`
*   `podSelector`

`ingress` 允许连接到 TCP 端口 6379 上标签为 `role=database` 的 `default` 名称空间中的所有 Pod，从标签为 `role=frontend` 的 `default` 名称空间中的任何 Pod，以及从标签为 `project= demoproject` 的名称空间中的任何 Pod。

允许访问的 IP 地址在 172 . 17 . 0 . 0–172 . 17 . 0 . 255 和 172 . 17 . 2 . 0–172 . 17 . 255 . 255 范围内（即所有 172.17.0.0/16，除了 172.17.1.0/24），如图 6-40.1 所示。

![img/495003_1_En_6_Fig42_HTML.jpg](img/495003_1_En_6_Fig42_HTML.jpg)

图 6-40.1 与 `ingress` YAML 的网络策略

`egress` 包括出站流量白名单规则。

在本例中，`egress` 允许从标签为 `role=database` 的 `default` 名称空间中的任何 Pod 连接到 TCP 端口 5978 上的 CIDR 10.0.0.0/24，如图 6-40.2 所示。

![img/495003_1_En_6_Fig44_HTML.jpg](img/495003_1_En_6_Fig44_HTML.jpg)

图 6-41 `loadBalancerSourceRanges`

![img/495003_1_En_6_Fig43_HTML.jpg](img/495003_1_En_6_Fig43_HTML.jpg)

图 6-40.2 与 `egress` YAML 的网络策略

### 通过负载均衡器过滤流量

GCP 提供各种类型的负载均衡器来过滤传入的流量。例如，基于 HTTP/HTTPS 的负载均衡器将终止未授权的请求，并执行上下文感知的负载均衡决策。当我们将 Kubernetes 服务类型定义为负载均衡器时，GCP 将创建一个外部网络负载均衡器，并将其与该 Kubernetes 服务连接。Kubernetes 服务与各种 pod 连接，使用它们的标签来传递请求。通过 `kube-proxy`，我们可以在节点级别过滤请求。您需要通过在服务中定义 `loadBalancerSourceRanges` 配置来提供 CIDR 范围，以便将 IP 地址范围列入白名单，从而获得对服务的访问。

在以下示例中，将创建一个负载均衡器，该负载均衡器只能由 IP 地址来自 130.210.207.1 和 130.210.207.2 的客户端访问，如图 6-41 所示。

### 在 GKE 创建一个私人 Kubernetes 集群

私有集群的 Kubernetes 节点不能从公共互联网访问。在此环境中运行的工作负载（pod 和控制器）也与公共互联网隔离。Kubernetes master 和它的节点使用 VPC 对等技术私下相互通信。私有的 Kubernetes 集群网络提供了最大的安全性，因为服务不暴露于公共互联网。

### 合规性和最低主机操作系统

法规遵从性由根据相关行业或机构（如医疗保健、金融、政府等）定义的一组规则、策略、规范或法律组成。GCP 产品定期接受安全性、隐私和合规性控制的独立验证、认证、合规性验证或针对标准的审计报告。

GCP 按地区提供法规遵从性，如 EMEA、美国、亚太地区，按行业或机构提供法规遵从性。

GCP 合规产品甚至超越了报告和认证。他们还向用户提供文档、指南和法律保证，以符合法律、法规和框架。Google Kubernetes 引擎[合规认证](https://cloud.google.com/security/compliance)包括 ISO 27001、ISO 27017、ISO 27108、HIPAA 和 PCI-DSS。

默认情况下，GKE 使用 COS 映像来配置 GKE 节点，并且它已经预装了 Docker 运行时和 `cloud-init`，从而确保安全快速地部署 GKE 节点。它是一个开源项目，由谷歌在 Chromium OS 下维护。Google 实现了几个安全设计原则来构建 COS。

启用 COS 提供了以下安全优势:

*   更小的攻击面: COS 占用空间更小，减少了实例的潜在攻击面。
*   **锁定:** COS 实例默认包含锁定的防火墙和其他安全设置。
*   **内核加固:** COS 为内核启用了许多安全加固特性，比如审计、内核页表隔离、IMA 等。，以实施安全策略。
*   **自动更新:** COS 实例配置为自动下载每周更新作为后台。要使用最新的更新，需要重新启动。
*   **访问限制:** 默认情况下，COS 不包含任何可访问的用户帐户。它通过实例或项目元数据管理用户帐户和 SSH 密钥。从 milestone 66 及更高版本开始，它还支持通过 IAM 进行访问。禁用基于密码的登录，并且不允许 root 登录。

### 自动升级组件

CIS GKE 基准 6.5.3 建议用户“确保为 GKE 节点启用节点自动升级”。节点自动升级使 Kubernetes 集群的节点和节点池保持最新和最稳定的 Kubernetes 版本。它还确保了新的操作系统的二进制文件，节点是固定的，并且安全问题是在没有人工干预的情况下解决的。

#### 通过云控制台实现自动升级

要启用节点池的自动升级，请执行以下步骤:

![img/495003_1_En_6_Fig45_HTML.jpg](img/495003_1_En_6_Fig45_HTML.jpg)
图 6-42 启用自动升级—Kubernetes 引擎菜单

*   **第一步:** 导航到云控制台中的 Google Kubernetes 引擎菜单，如图 6-42 所示。

![img/495003_1_En_6_Fig46_HTML.jpg](img/495003_1_En_6_Fig46_HTML.jpg)
图 6-43 启用自动升级

*   **第二步:** 选择集群选项，如图 6-43 所示。

![img/495003_1_En_6_Fig47_HTML.jpg](img/495003_1_En_6_Fig47_HTML.jpg)
图 6-44 启用自动升级—编辑按钮

*   **第三步:** 选择你的集群，点击集群编辑按钮（铅笔图标），如图 6-44 所示。

![img/495003_1_En_6_Fig48_HTML.jpg](img/495003_1_En_6_Fig48_HTML.jpg)
图 6-45 启用自动升级—节点池

*   **第四步:** 在节点池部分，点击相关节点池，如图 6-45 所示。

![img/495003_1_En_6_Fig49_HTML.jpg](img/495003_1_En_6_Fig49_HTML.jpg)
图 6-46 启用自动升级—编辑选项

*   **第五步:** 点击编辑选项，如图 6-46 所示。

![img/495003_1_En_6_Fig50_HTML.jpg](img/495003_1_En_6_Fig50_HTML.jpg)
图 6-47 启用自动升级—管理

*   **第六步:** 导航到管理区，如图 6-47。

![img/495003_1_En_6_Fig51_HTML.jpg](img/495003_1_En_6_Fig51_HTML.jpg)
图 6-48 启用自动升级选项

*   **第七步:** 选择启用自动升级选项，如图 6-48 所示。

![img/495003_1_En_6_Fig52_HTML.jpg](img/495003_1_En_6_Fig52_HTML.jpg)
图 6-49 启用自动升级—保存按钮

*   **第八步:** 点击保存按钮（图 6-49）。

![img/495003_1_En_6_Fig53_HTML.jpg](img/495003_1_En_6_Fig53_HTML.jpg)
图 6-50 启用自动升级选项

*   **第九步:** 保存更改后，在节点池详细信息表单的管理部分，您会看到自动升级选项已经启用，如图 6-50 所示。

当我们使用 `gcloud` 命令创建集群时，默认情况下，节点自动升级当前处于启用状态，并且在默认情况下，节点池自动升级也处于启用状态。

##### 启用自动节点修复

节点自动修复特性使 Kubernetes 集群中的节点保持健康和正常运行。启用自动节点修复功能有助于 GKE 定期执行群集节点的运行状况检查，并在连续运行状况检查失败时启动修复过程。

您可以通过执行 `gcloud` 命令或通过云控制台来启用自动节点修复选项。

##### 通过 gcloud 启用自动节点修复

执行以下命令创建一个启用了 `autorepair` 的集群。

*   **命令:**

```
gcloud container clusters create cluster-name --zone compute-zone --enable-autorepair
```

前面的命令在 `cluster-name` 变量中传递集群名称，在 `compute-zone` 变量中传递要创建集群的区域名称。

##### 通过云控制台启用自动节点修复

要通过云控制台启用自动节点修复，请执行“通过云控制台启用自动升级”一节中的相同步骤，直到步骤 5，然后，对于其他更改，请执行以下步骤:

![img/495003_1_En_6_Fig54_HTML.jpg](img/495003_1_En_6_Fig54_HTML.jpg)
图 6-51 启用自动修复—管理

*   **第一步:** 进入管理版块，如图 6-51。

![img/495003_1_En_6_Fig55_HTML.jpg](img/495003_1_En_6_Fig55_HTML.jpg)
图 6-52 启用自动修复—保存按钮

*   **第二步:** 点击保存按钮（图 6-52）。

![img/495003_1_En_6_Fig56_HTML.jpg](img/495003_1_En_6_Fig56_HTML.jpg)
图 6-53 启用自动修复—节点池详细信息

*   **第三步:** 保存更改后，在节点池详细信息表单的管理部分，您将会看到自动修复选项已经启用，如图 6-53 所示。

### 加密密钥和秘密加密

默认情况下，GKE 数据是加密的。这包括连接到 GKE 节点的磁盘和存储在控制面板数据库中的 Kubernetes secrets 对象。

GCP 还提供了两个功能，客户管理的加密密钥（CMEK）和 GKE 应用，让用户能够保护和控制 GKE 环境的加密。

### 工作负载身份

工作负载是定义规则的对象，根据这些规则在 Kubernetes 集群中部署 pod。在本节中，您将看到保护工作负载的最佳实践。

#### 定义 pod 的权限和访问控制

为了集群的整体安全性，我们必须通过限制它们的特权来保护容器和容器，使得特定的容器/容器不能影响在同一集群中运行的其他容器/容器。在 GKE，通过安全性，我们可以在 Kubernetes 中定义 pod、容器和文件系统的特权和权限。

GCP 提供了三种方式来授权 Pods 访问其他谷歌云资源。

*   工作负载身份
*   节点服务帐户
*   服务帐户 JSON 密钥

CIS GKE 基准建议 6.2.2 建议使用专用的 Google 云服务帐户和工作负载身份。有关该基准的更多信息，请通过以下链接访问相关站点: [`https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster`](https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster)。

为了以安全的方式从 GKE 集群内部访问谷歌云服务，GCP 建议使用工作负载身份特性。工作负载身份支持将 Google 服务帐户映射到 Kubernetes Pod，这有助于消除在 Pod 或集群中管理服务帐户凭证 JSON 文件的潜在过载。现在，让我们按照步骤创建一个工作负载身份，它将 Google 服务帐户与 GKE 服务帐户连接起来。

![img/495003_1_En_6_Fig58_HTML.jpg](img/495003_1_En_6_Fig58_HTML.jpg)

图 6-55

`gcloud config set ProjectID`命令

![img/495003_1_En_6_Fig57_HTML.jpg](img/495003_1_En_6_Fig57_HTML.jpg)

图 6-54

激活云壳图标

*   **步骤 1:** 通过以下链接访问网站，启用 Google Kubernetes 引擎 API:[`https://console.cloud.google.com/apis/library/container.googleapis.com`](https://console.cloud.google.com/apis/library/container.googleapis.com)。

*   **第二步:**点击谷歌云控制台最右上角的激活云壳图标，如图 6-54 所示。

*   **第三步:**云壳打开后，执行`gcloud config`命令，设置项目 ID。

*   **命令:**

*   `gcloud config set project tutorial-project-268109`

在我们的例子中，`tutorial-project-268109`是我们的项目 ID(图 6-55)。

*   **步骤 4:** 执行以下命令，设置区域(参见图 6-56)。

*   **命令:**

*   `gcloud config set compute/zone us-central1-c`

*   **第五步:**执行以下命令，对区域进行设置(图 6-57)。

*   **命令:**

*   `gcloud config set compute/region us-central1`

*   **第六步:**点击以下链接，启用云 IAM 服务账户凭证 API:[`https://console.cloud.google.com/apis/api/iamcredentials.googleapis.com/`](https://console.cloud.google.com/apis/api/iamcredentials.googleapis.com/)。

*   **步骤 7:** 通过执行以下命令，创建一个启用了工作负载标识的集群。

*   **命令:**

*   `gcloud beta container clusters create cluster-name --release-channel regular \ --workload-pool=project-id.svc.id.goog`

*   分别用集群名和项目 ID 替换`cluster-name`和`project-id`。

*   我们的集群名是`clustertutorial`，而`tutorial-project-268109`是我们的项目 ID。

*   `gcloud` beta 容器集群创建`clustertutorial --release-channel regular \`

*   `--workload-pool=tutorial-project-268109.svc.id.goog`

前述内容如图 6-58 所示。

![img/495003_1_En_6_Fig59_HTML.jpg](img/495003_1_En_6_Fig59_HTML.jpg)

图 6-56

`gcloud config set compute/zone`命令

![img/495003_1_En_6_Fig71_HTML.jpg](img/495003_1_En_6_Fig71_HTML.jpg)

图 6-68

CI/CD 中的应用开发和发布安全控制

![img/495003_1_En_6_Fig70_HTML.jpg](img/495003_1_En_6_Fig70_HTML.jpg)

图 6-67

验证活动服务帐户

![img/495003_1_En_6_Fig69_HTML.jpg](img/495003_1_En_6_Fig69_HTML.jpg)

图 6-66

验证服务帐户

![img/495003_1_En_6_Fig68_HTML.jpg](img/495003_1_En_6_Fig68_HTML.jpg)

图 6-65

向 Kubernetes 服务帐户添加`iam.gke.io/gcp-service-account`注释

![img/495003_1_En_6_Fig67_HTML.jpg](img/495003_1_En_6_Fig67_HTML.jpg)

图 6-64

链接 Google 和 Kubernetes 服务帐户的命令输出

![img/495003_1_En_6_Fig66_HTML.jpg](img/495003_1_En_6_Fig66_HTML.jpg)

图 6-63

Kubernetes 服务帐户创建的输出

![img/495003_1_En_6_Fig65_HTML.jpg](img/495003_1_En_6_Fig65_HTML.jpg)

图 6-62

创建名称空间以使用 Kubernetes 服务帐户

![img/495003_1_En_6_Fig64_HTML.jpg](img/495003_1_En_6_Fig64_HTML.jpg)

图 6-61

创建 Google 服务帐户

![img/495003_1_En_6_Fig63_HTML.jpg](img/495003_1_En_6_Fig63_HTML.jpg)

图 6-60

配置 kubectl

![img/495003_1_En_6_Fig62_HTML.jpg](img/495003_1_En_6_Fig62_HTML.jpg)

图 6-59

创建的集群

![img/495003_1_En_6_Fig61_HTML.jpg](img/495003_1_En_6_Fig61_HTML.jpg)

图 6-58

创建具有工作负荷标识的集群

![img/495003_1_En_6_Fig60_HTML.jpg](img/495003_1_En_6_Fig60_HTML.jpg)

图 6-57

`gcloud config set compute/region`命令

*   创建群集需要几分钟时间。等到您收到图 6-59 中突出显示的详细信息。

*   **步骤 8:** 执行以下命令，配置 kubectl 与集群通信(图 6-60 )。

*   **命令:**

*   `gcloud container clusters get-credentials clustertutorial`

*   **步骤 9:** 通过执行以下命令创建 Google 服务账户(图 6-61 )。

*   **命令:**

*   `gcloud iam service-accounts create workload-service-account-name`

*   **步骤 10:** 通过执行下面的命令，创建用于 Kubernetes 服务帐户的名称空间`k8s-service-account-namespace`(图 6-62 )。

*   **命令:**

*   `kubectl create namespace k8s-service-account-namespace`

*   **步骤 11:** 通过执行以下命令创建 Kubernetes 服务帐户(`k8s-service-account-name`)(图 6-63 )。

*   **命令:**

*   `kubectl create serviceaccount --namespace k8s-service-account-namespace k8s-service-account-name`

*   `k8s-service-account-namespace`是在步骤 10 中创建的 Kubernetes 名称空间。

*   `k8s-service-account-name`是 Kubernetes 服务帐户名称。

*   **步骤 12:** 执行以下命令，通过在两个帐户之间创建云 IAM 策略绑定，允许 Kubernetes 服务帐户映射到 Google 服务帐户。

*   **命令:**


### 托管 SSL 证书

Kubernetes 提供入口对象，将基于 HTTPS 的流量路由到运行在 GKE 集群中的应用。GKE 入口控制器创建 Google Cloud HTTP(S)负载均衡器，它可以是外部的，也可以是内部的，这取决于 Kubernetes 服务的配置。为了在负载均衡器和 Kubernetes 服务之间建立安全连接，GKE 推荐使用带有 SSL 证书的 HTTPS 负载均衡器。

GCP 支持以下类型的 SSL 证书。

*   **自管理证书**:自管理证书是指客户可以从任何证书颁发机构获得的证书。管理和更新自我管理的证书是客户的责任。

*   **Google 托管证书** : Google 托管 SSL 证书由 Google Cloud 为客户获取和管理，并自动更新。Google 管理的 SSL 证书基于客户特定的域。在写这本书的时候，所有 GKE 版本都有测试版。

## 应用开发和发布安全性

应用开发和发布安全大致分为三个主要阶段:

*   发展阶段

*   构建阶段

*   部署阶段

图 6-68 显示了在 GKE 的容器化应用开发和发布生命周期中执行的安全活动。

### 发展阶段

在开发阶段，开发人员根据业务需求开发应用代码。容器化应用的典型代码包括应用代码、单元测试代码、Docker 文件、构建基础设施的基础设施代码、测试脚本和 DevSecOps 的流水线。开发人员依靠集成开发环境(IDE)来开发源代码。IDE 提供了一个沙盒环境来开发和测试代码。一旦代码被开发出来，它就会被签入源代码管理系统。

源代码管理系统维护签入代码的版本，并用于合并和跟踪开发人员所做的代码更改。表 6-3 列出了开发阶段可用的安全控制。

表 6-3

开发阶段安全控制

| 开发阶段安全控制 | 工具/活动 | 利益 |
| --- | --- | --- |
| 集成开发环境(IDE)安全性插件 | `Synk`，`CodeDX`，`Whitesource`，`Fortify`，`Sonarlint`，`binskim` | 使用这些工具，当开发人员编写代码时，应用代码被并行扫描和分析。除了补救方法之外，开发人员还可以在 IDE 中获得关于代码缺陷的通知或建议，这有助于他们提高编码技能和代码质量。这种做法被称为左移测试。 |
| 源代码存储库安全性插件 | `Gitrob`，`gitleaks`，`Google 云资源仓库` | 使用令牌或私钥与外部服务通信的应用。作为最佳实践，令牌和秘密不应该保存在源代码管理系统中。秘密和令牌应该保存在秘密保险库中，例如哈希公司的保险库或 GCP 提供的云 KMS 服务。GCP 为云资源仓库提供了内置的安全特性，以检测安全密钥，并在违反策略的情况下禁止 git 推送操作。 |

### 构建阶段

一旦代码被检入 SCM，通过 web hook REST API 调用 CI/CD 流水线，手工或自动触发构建阶段。在构建阶段，第一步是执行开源合规性和许可证扫描，以确定开发人员使用的开源库中的任何安全漏洞。一旦完成，按照构建工具，例如 Maven，编译代码，并执行单元测试用例。如果在构建阶段没有出现错误，静态代码分析将被启动，以发现安全漏洞，例如，使用损坏的或有风险的加密算法，应用代码中的 SQL 注入使应用容易受到攻击。检测此类漏洞的流行工具包括 `SonarQube`、`Veracode` 和 `Appscan`。

构建阶段的最后一步是创建称为工件的可部署单元，并存储在像 `Artifactory` 这样的存储库中。如果构建由于任何原因(例如，代码编译问题或单元测试失败)而失败，构建过程将停止，并向团队发送通知以纠正问题。表 6-4 列出了构建阶段可用的安全控制。

表 6-4

构建阶段安全控制

| 构建阶段安全控制 | 工具/活动 | 利益 |
| --- | --- | --- |
| 开源合规和许可 | `黑鸭白源` | 这些工具有助于识别开发人员使用的开源库中的任何安全漏洞，并确保开发人员不违反任何开源许可。 |
| 静态代码分析(SAST) | `SonarQube`，`Veracode`，`Checkmarx` | 静态代码分析工具根据 OWSAP 或 CVS 定义的安全规则扫描源代码和二进制文件，以检测安全漏洞，例如，使用损坏的或有风险的加密算法、SQL 注入等。，并提供解决这些问题的建议。 |
| 工件安全扫描 | 工件库工具，如 `JFrog Artifactory`、`Nexus` | 工件存储库用于存储受版本控制的二进制文件，授权用户可以基于角色进行访问。通过减少对外部存储库的依赖，这提供了改进的构建稳定性。还对存储的工件进行审计。JFrog 提供 x 射线。它扫描所有存储的工件和依赖项。这提供了前所未有的可见性，使 Xray 能够确定工件中发现的任何漏洞或问题的影响。 |

### 开发和发布阶段

开发和发布是最后的阶段，其中工件被部署在各种环境中，例如，开发、测试和生产。构建工件的提升取决于通过测试(功能、性能、负载和压力)和安全扫描(例如 Docker 映像和容器扫描、动态应用安全)等因素。此外，启用了安全监控，以促进安全事件检测和管理。报告和仪表板用于显示来自多个工具的集合指标，为软件开发团队创建一个监控界面。

表 6-5 列出了部署和发布中使用的安全控制。

表 6-5

部署和发布阶段安全控制

| 部署和发布阶段 | 工具/活动 | 利益 |
| --- | --- | --- |


| 容器映像安全工具 | AquaSec，TwistLock，Sysdig 安全。GCP 提供容器分析来扫描容器中的漏洞。 | 这些解决方案简化了容器强化过程，并提供了漏洞报告和建议。 |

| 容器强制策略 | 黑鸭，白源 | 这些有助于识别开发人员使用的开源库中的任何安全漏洞，并确保开发人员不违反任何开源许可。 |

| 动态应用安全测试(DAST) | Appscan，OWSAP ZAP，Fortify | DAST 分析工具试图通过 SQL 注入、跨站脚本等方式破解应用。DAST 在软件开发生命周期的早期识别漏洞。 |

| 监控、仪表板和报告 | Stackdriver(现谷歌运营)、GCP 安全指挥中心、Sysdig、Prometheus、Splunk、Kibana、Grafana、GCP 数据工作室 | 这些解决方案通过提供监控和仪表板简化了容器化应用的操作，并帮助操作团队定期维护 GKE 基础设施和部署的应用。 |

| 持续合规性和运行时安全性 | AppArmor、Seccomp、twistlock、AquaSec、Sysdig Secure | 这些解决方案对正在运行的 Docker 容器执行安全扫描，以确定安全漏洞并保护 Linux 内核免受内核级服务攻击。 |

## 摘要

在本章中，您了解了 GCP 为管理 GKE 的安全性而提供的各种安全性和合规性控制。您还了解了在为 GKE 平台开发应用时，如何将安全性集成到软件开发生命周期中。在下一章中，我们将了解 Grafana 仪表板和 Stackdriver(现在的 Google Operations)工具，它们可以帮助我们监控和管理我们的 GKE 基础设施。