# 8. 实用的 Azure 安全实践

在云中托管应用程序时，安全是共同责任。虽然平台安全由 Microsoft 管理，但客户有责任采用 Azure 中提供的众多工具和服务来保护托管的应用程序。这里的重点是确保客户数据的机密性、完整性和可用性。本章重点介绍一些应整合到 Azure IaaS 架构中以确保环境安全的工具和服务。

## Azure 资源访问控制

任何架构最重要的设计方面都是定义资源安全边界。在 Microsoft Azure 中，这些边界在不同级别定义，最顶层是订阅，其次是资源组，然后是单个资源。在顶层分配的任何权限都会自动被子资源继承。

### 资源组隔离

资源组是在 ARM 模型中引入的，用于帮助对资源进行逻辑分组。例如，特定环境（例如开发测试环境或生产环境）中的所有资源都可以添加到单独的资源组中。尽管为不同环境使用不同的订阅提供了最高级别的隔离，但在实际中可能无法管理和运营大量订阅。因此，可以利用资源组将资源分组，并将其作为单个实体进行管理。您还可以将部署详细信息导出到 ARM 模板，以便将来重新部署环境。在 ARM 模型中部署的任何资源都应是资源组的一部分。您可以选择使用现有资源组或创建新的资源组。

1.  在“**所有服务**”中搜索“资源组”。选择特定的资源组以查看该组中的所有资源（参见图 8-1）。

    ![资源组](img/464953_1_En_8_Fig1_HTML.jpg)

    **图 8-1** 资源组

    值得注意的是，当您在资源组内创建虚拟机时，所有关联的组件（如 NIC 卡、公共 IP 地址等）都会在同一个资源组中创建。当您删除资源组时，该资源组中的所有资源都会被删除。这对于特定用例的管理非常有用。例如，您可以将测试环境的所有资源包含在一个资源组中，并在测试完成后删除该资源组。

2.  如果要将新资源添加到该组，请单击 **+添加**。然后选择要创建的资源类型或进行搜索。所有可用的资源类型都会列出，您可以从中选择（参见图 8-2）。

    ![可用资源类型](img/464953_1_En_8_Fig2_HTML.jpg)

    **图 8-2** 可用资源类型

3.  要将资源组的设置导出到 ARM 模板，请选择“**设置**” ➤ “**自动化脚本**”（参见图 8-3）。

    ![导出 ARM 模板](img/464953_1_En_8_Fig3_HTML.jpg)

    **图 8-3** 导出 ARM 模板

您可以选择下载模板、将其保存到模板库或进行部署。请注意，某些虚拟机扩展（例如 OMS 和 Azure Site Recovery 代理）无法导出到模板。您可能会收到警告消息。模板导出功能有助于使用相同规范重新部署环境。

### 基于角色的访问控制

将特定于环境的资源隔离到资源组的重要好处之一是能够在资源组级别管理访问控制。

1.  在“资源组”中，单击“**访问控制 (IAM)**”以查看有权访问该组的所有资源的信息（参见图 8-4）。

    ![访问控制](img/464953_1_En_8_Fig4_HTML.jpg)

    **图 8-4** 访问控制

2.  单击“**添加**”以授予新用户对该资源组的访问权限。添加权限有两个方面。首先，从下拉菜单中选择角色（参见图 8-5）。

    ![可用角色](img/464953_1_En_8_Fig5_HTML.jpg)

    **图 8-5** 可用角色

您可以看到列表中已经有许多内置角色。每个角色都有与之关联的特定权限。将鼠标悬停在角色旁边的信息图标上可以查看有关该角色的更多详细信息。例如，如果您想授予用户创建和管理 Runbook 的权限，请选择“自动化作业操作员”。类似地，“备份读取者”角色允许用户仅查看备份服务的状态。除了内置角色之外，管理员还可以创建自定义角色，这些角色只允许对定义的资源类型执行特定操作（参见图 8-6）。

![角色描述](img/464953_1_En_8_Fig6_HTML.jpg)

**图 8-6** 角色描述

使用用户名或电子邮件 ID 搜索用户。您可以在 Azure AD 中搜索用户或组，或者搜索 Microsoft ID。对于后者，会向用户发送一封电子邮件，其中包含如何获取资源访问权限的步骤（参见图 8-7）。

![选择用户](img/464953_1_En_8_Fig7_HTML.jpg)

**图 8-7** 选择用户

如果您深入查看该资源组中的任何资源，您会看到权限是从资源继承的（参见图 8-8）。

![继承的权限](img/464953_1_En_8_Fig8_HTML.jpg)

**图 8-8** 继承的权限

您还可以在单个资源级别为用户和组提供访问权限。

### 资源锁

资源锁可以保护资源免遭意外修改和删除。锁在订阅、资源组或资源级别实现。有两种类型的锁可用。

* **只读锁**。实施后，此锁仅允许对所应用的范围进行只读访问。当锁应用于资源组时，用户无法删除或更新任何资源。

* **删除锁**。此锁可保护资源免遭意外删除。

要配置资源锁，请选择资源，“**设置**” ➤ “**锁定**”。单击“**添加**”。选择锁类型，输入锁名称和备注（如果有），然后单击“**确定**”（参见图 8-9）。

![添加锁](img/464953_1_En_8_Fig9_HTML.jpg)

**图 8-9** 添加锁

当应用于资源组时，这些锁适用于该组中的所有资源。

在图 8-10 中，对名为 `rdstest` 的资源组应用了删除锁。

![删除锁](img/464953_1_En_8_Fig10_HTML.jpg)

**图 8-10** 删除锁

当您尝试删除属于该资源组的虚拟机时，它会失败并显示图 8-11 中的错误消息；因此，您可以通过在资源组级别应用锁来保护资源组中的所有资源。

![删除锁通知](img/464953_1_En_8_Fig11_HTML.jpg)

**图 8-11** 删除锁通知

### 访问审计

Azure 活动日志提供了有关订阅中管理活动的深入信息，属于平台级别的审计信息。要获取虚拟机操作系统层面或网络流的信息，则需要额外的日志分析和监控工具，我们将在本章后续部分进行讨论。

要查看 Azure 平台日志，请在**所有服务**中搜索“活动日志”（见图 8-12）。

![活动日志](img/464953_1_En_8_Fig12_HTML.jpg)

**图 8-12** 活动日志

Azure 活动日志与日志分析集成，可对数据进行详细分析。

点击日志上方的**日志分析**。在下一个窗格中点击 **+添加**。选择 OMS 工作区以及要与此工作区集成的日志所在的 Azure 订阅（见图 8-13）。

![OMS 集成](img/464953_1_En_8_Fig13_HTML.jpg)

**图 8-13** OMS 集成

集成后，日志即可在 OMS 仪表板中查看（见图 8-14）。

![Azure 仪表板中的活动日志](img/464953_1_En_8_Fig14_HTML.jpg)

**图 8-14** Azure 仪表板中的活动日志

您可以利用 OMS 提供的日志搜索与分析功能来深入了解 Azure 平台的管理活动。

## Azure 虚拟机安全

连接至网络的虚拟机的安全，可通过网络层和存储层的工具及配置来保障。管理平面的安全由 RBAC 管理，如前一节所述，它决定了谁有权从 Azure 门户访问虚拟机并进行更改。所有安全配置的基本原则是遵循最小权限原则：仅向那些需要访问虚拟机的管理员或用户提供访问权限，并且只分配执行其任务所需的最低权限。虚拟机的数据平面安全与在网络层和存储层实施的控制相关。

### Azure 网络安全边界

Azure 提供的各种安全层总结于图 8-15 中。

![Azure 安全层](img/464953_1_En_8_Fig15_HTML.jpg)

**图 8-15** Azure 安全层

Azure 虚拟网络本身就是一个安全边界，默认情况下，一个 VNet 中的虚拟机与另一个 VNet 中的虚拟机相互隔离，除非通过 VPN 连接或对等连接明确启用了通信。此外，还可以利用其他安全措施（如 NSG、网络虚拟设备、UDR 等）来加强安全性。

#### DDoS 防护

Azure 实施分布式拒绝服务（DDoS）防护，以保护平台免受针对性的 DDoS 攻击。需要注意的是，这是一种平台层的保护，用户无法配置。一旦在某个端点上检测到 DDoS 攻击，系统会采取必要措施将攻击限制在该特定端点内，以免影响其他系统。这种默认保护机制称为*基础 DDoS*。Azure 还引入了一种新的 DDoS 保护机制，称为*标准 DDoS*，用于在虚拟网络层实施保护。

虚拟网络的 DDoS 服务可以从`虚拟网络` ➤ `设置` ➤ `DDoS 防护`中启用。选择“标准 DDoS 防护”类型。然后选择 DDoS 防护计划（见图 8-16）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig16_HTML.jpg](img/464953_1_En_8_Fig16_HTML.jpg)

图 8-16

已启用 DDoS 防护

标准 DDoS 保护可抵御容量型攻击、协议攻击以及应用层攻击。任何关联了公共 IP 的资源都受标准 DDoS 的保护。您可以从 Azure Monitor 中选择 DDoS 指标，并为其配置警报。

在`所有服务`中，搜索“monitor”以打开 Azure Monitor 仪表板。选择`指标`，然后选择与资源关联的公共 IP 地址。将会列出 DDoS 指标。您可以选择要监控的指标并配置警报（见图 8-17）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig17_HTML.jpg](img/464953_1_En_8_Fig17_HTML.jpg)

图 8-17

选择 DDoS 指标

### NSGs

网络安全性组（NSGs）在 Azure 网络中提供基本的防火墙功能，用于筛选进出虚拟机的流量。NSGs 与虚拟机的`NIC`卡（ARM 模型）或虚拟网络中的子网关联。当子网和虚拟机的`NIC`卡都关联了 NSGs 时，根据流量流向（即入站或出站），将优先采用限制最严格的规则。

根据所实现的架构，使用 NSGs 仅允许合法流量到达虚拟机非常重要。例如，在三层架构中，你可以限制数据库层仅接受来自应用层的流量。

1.  在 Azure 门户中，于“`所有服务`”中搜索“NSG”（见图 8-18）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig18_HTML.jpg](img/464953_1_En_8_Fig18_HTML.jpg)

图 8-18 NSG

2.  点击“`+添加`”以创建新的 NSG。提供基本信息，例如 NSG 名称、资源组和区域来创建 NSG（见图 8-19）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig19_HTML.jpg](img/464953_1_En_8_Fig19_HTML.jpg)

图 8-19 创建 NSG

3.  NSG 的两个主要设置是入站和出站规则。要配置入站规则，请选择“`设置`” ➤ “`入站安全规则`”（见图 8-20）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig20_HTML.jpg](img/464953_1_En_8_Fig20_HTML.jpg)

图 8-20 入站规则

4.  一些默认规则允许来自 Azure VNet 和负载均衡器的流量。除非显式添加，否则所有其他流量都将被拒绝。点击“`+添加`”以创建新的入站安全规则（见图 8-21）。

    *   源可以从以下选项中选择：`Any`、`IP addresses`和`Service tag`。`Any` 允许来自所有源的流量。`IP addresses` 限制来自特定 IP 地址集（当使用 `/32` CIDR 时，甚至可以限制单个 IP）的入站流量。`Service tag` 选项允许来自 Internet、虚拟网络、负载均衡器等的流量。它们通过关联的地址空间来区分，具体取决于所选的标签。

    *   如果已知源端口，可以指定。

    *   目标可以从`Any`、`IP addresses` 或`Virtual network` 中选择。应添加目标端口以仅允许特定端口的流量。为实现最小权限原则，限制所有值非常重要。

    *   定义协议，即`TCP`、`UDP`或`Any`。

    *   从“操作”菜单项中选择`Allow` 或`Deny`。

    *   优先级决定了规则的处理顺序：数字越小，优先级越高。

    *   提供一个名称来标识规则，然后点击`添加`。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig21_HTML.jpg](img/464953_1_En_8_Fig21_HTML.jpg)

图 8-21 添加规则

创建完成后，新规则会与默认规则一起列出（见图 8-22）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig22_HTML.jpg](img/464953_1_En_8_Fig22_HTML.jpg)

图 8-22 NSG 中的新规则

出站安全规则的创建方式类似；唯一的区别在于规则应用的逻辑，它针对的是其所关联的子网/`NIC`卡的出站流量。

5.  将 NSG 与`NIC`卡或子网关联。在 NSG 设置中，选择“`网络接口`”并点击“`关联`”。所选订阅和区域中的网络接口将会列出。你可以选择目标`NIC`卡并将其与 NSG 关联起来（见图 8-23）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig23_HTML.jpg](img/464953_1_En_8_Fig23_HTML.jpg)

图 8-23 附加 NIC 卡

6.  要将子网与 NSG 关联，请转到“`NSG 设置`” ➤ “`子网`”并点击“`+关联`”。从区域中选择 VNet 和子网，然后点击“`确定`”（见图 8-24）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig24_HTML.jpg](img/464953_1_En_8_Fig24_HTML.jpg)

图 8-24 附加子网

### 虚拟设备

与 NSGs 和 UDRs（用户定义路由）提供的原生安全功能相比，网络虚拟设备（NVAs）提供了更高级的功能。虚拟设备可以实现以下安全能力：

*   入侵检测/防御

*   高级防火墙和路由

*   漏洞管理和分析

*   应用程序保护和防病毒管理

*   网络流量监控

*   网络优化

许多第三方供应商在 Azure 市场中提供 NVAs。这些设备可以按即用即付模式或采用 BYOL（自带许可）模式购买。后者在迁移场景中非常有用，当组织使用第三方供应商的网络设备并希望在 Azure 中引入相同能力时，可以采用 BYOL 模式。他们可以部署虚拟设备，并利用相同的许可证，从而重用在这些设备上的现有投资。

假设某个组织在 Cisco 设备（如防火墙和 WAN 优化设备）上有现有投资，并希望在 Azure 中实现相同的架构。该组织可以首先在 Azure 市场中搜索 Cisco 设备。所有可用的设备都会列出，并附带许可模式类型。选择设备并继续使用配置进行部署（见图 8-25）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig25_HTML.jpg](img/464953_1_En_8_Fig25_HTML.jpg)

图 8-25 选择网络虚拟设备

图 8-26 是一个使用网络虚拟设备的示例架构。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig26_HTML.jpg](img/464953_1_En_8_Fig26_HTML.jpg)

图 8-26 使用 NSG 的架构

此处，一个具有高级防火墙功能的网络设备放置在前端子网中，所有入站流量都经过此防火墙。

### 虚拟网络服务终结点

VNet 服务终结点限制对 Azure 存储、SQL 数据库、Cosmos DB 和 SQL 数据仓库的访问，仅允许来自特定 VNet 的流量到达资源。这有助于在使用这些资源的架构中加强安全态势。Azure VNet 服务终结点具有以下优势：

*   限制来自公共 IP 地址的访问，并通过 VNet 保护流量安全。

*   通过 VNet 的流量遍历 Azure 网络骨干网，并在使用强制隧道通过本地设备发送 Internet 绑定流量时帮助优化流量。

*   在 Azure 管理门户中进行简单的一键式配置。无需预留公共 IP 地址和防火墙来保护对 Azure 资源的访问。

要启用服务终结点，请选择 VNet，然后转到“`设置`” ➤ “`服务终结点`” ➤ “`+添加`”。选择要为其启用服务终结点的服务和子网。在图 8-27 中，为 Azure SQL 启用了服务终结点。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig27_HTML.jpg](img/464953_1_En_8_Fig27_HTML.jpg)

图 8-27 选择并启用服务终结点

需要注意的是，仅启用服务终结点是不够的。为 SQL 启用服务终结点后，还应允许网络从 SQL 数据库防火墙进行访问。

### 强制隧道

默认情况下，所有 Azure 虚拟网络都允许 Internet 访问。您还可以使用网络安全组 (NSG) 限制虚拟机的出站流量。在某些混合场景中，作为一种额外的安全措施，可能需要将所有 Internet 流量转发到本地进行监控和分析。此配置称为*强制隧道*，通过实施用户定义路由，将所有 Internet 流量经由虚拟网络网关发送。

## 存储安全

数据层面的安全设计与网络层面的安全同等重要。Azure 提供了多种机制和工具来确保静态数据和传输中数据的安全性。Azure IaaS 虚拟机使用 Azure 存储来存储虚拟机硬盘 (VHD)。可用于确保存储层面安全的选项包括磁盘加密、存储服务加密和传输层加密。

### 保护传输中的数据

对于从 Azure 存储通过 Internet 传输数据的 REST API 调用，应使用 `HTTPS` 协议。Azure 文件共享仅允许 `SMB 3.0` 协议，该协议支持与本地客户端建立加密连接。建议在创建存储账户时，通过选择**需要安全传输**选项，在存储层面禁用未加密的数据传输。也可以在创建存储后，通过**设置** ➤ **配置**进行配置（见图 8-28）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig28_HTML.jpg](img/464953_1_En_8_Fig28_HTML.jpg)

图 8-28 强制安全传输

### 使用 Key Vault 进行磁盘加密

Azure 磁盘加密在 Windows 和 Linux 虚拟机上分别通过 BitLocker 和 DM-crypt 功能得到支持。用于加密的密钥存储在 Azure Key Vault 中。此功能可保护 Azure 中预配的现有虚拟机和新虚拟机。如果您使用预加密的 VHD 创建虚拟机，则应将加密密钥上传到 Key Vault。以下是 Azure 磁盘加密的先决条件：

- `Key Vault` 应与 Azure 虚拟机位于同一区域和订阅中，并已预配且可用。

- 应为 `Key Vault` 启用 `EnabledForDiskEncryption` 设置，以便 Azure 平台能够使用存储的密钥进行卷加密和解密。

最简单的方法是使用以下 Azure PowerShell 命令：

1. 在 Azure AD 中创建一个应用程序，并生成一个密钥用于 `Key Vault` 集成。

2. 为 AD 应用程序提供包装密钥，并在 `Key Vault` 中设置权限。也可以使用以下 PowerShell 代码完成此操作：

```
$keyVaultName = ''
$aadClientID = ''
$rgname = ''
Set-AzureRmKeyVaultAccessPolicy -VaultName $keyVaultName -ServicePrincipalName $aadClientID -PermissionsToKeys 'WrapKey' -PermissionsToSecrets 'Set' -ResourceGroupName $rgname
```

```
Set-AzureRmKeyVaultAccessPolicy -VaultName  -ResourceGroupName  -EnabledForDiskEncryption
```

Azure 虚拟机应能够连接到 Azure AD 和 `Key Vault` 端点以进行加密。请确保没有网络层限制阻止此访问。

您可以使用以下示例 ARM 模板来创建新虚拟机并对其磁盘进行加密。

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "adminUsername": {
      "type": "String",
      "metadata": {
        "description": "虚拟机的用户名。"
      }
    },
    "adminPassword": {
      "type": "SecureString",
      "metadata": {
        "description": "虚拟机的密码。"
      }
    },
    "dnsLabelPrefix": {
      "type": "String",
      "metadata": {
        "description": "用于访问虚拟机的公共 IP 的唯一 DNS 名称。"
      }
    },
    "windowsOSVersion": {
      "defaultValue": "2016-Datacenter",
      "allowedValues": [
        "2008-R2-SP1",
        "2012-Datacenter",
        "2012-R2-Datacenter",
        "2016-Nano-Server",
        "2016-Datacenter-with-Containers",
        "2016-Datacenter"
      ],
      "type": "String",
      "metadata": {
        "description": "VM 的 Windows 版本。此设置将选择此 Windows 版本的完整修补映像。"
      }
    },
    "aadClientID": {
      "type": "string",
      "metadata": {
        "description": "具有 KeyVault 权限的 AAD 应用的客户端 ID"
      }
    },
    "aadClientSecret": {
      "type": "securestring",
      "metadata": {
        "description": "具有 KeyVault 权限的 AAD 应用的客户端密码"
      }
    },
    "keyVaultName": {
      "type": "string",
      "metadata": {
        "description": "用于存储卷加密密钥的 KeyVault 名称"
      }
    },
    "keyVaultResourceGroup": {
      "type": "string",
      "metadata": {
        "description": "KeyVault 的资源组"
      }
    },
    "useExistingKek": {
      "type": "string",
      "defaultValue": "nokek",
      "allowedValues": [
        "nokek",
        "kek"
      ],
      "metadata": {
        "description": "如果应使用密钥加密密钥对密钥进行加密，并传递显式的 keyEncryptionKeyURL，则选择 kek。对于 nokek，可以将 keyEncryptionKeyURL 留空。"
      }
    },
    "keyEncryptionKeyURL": {
      "type": "string",
      "defaultValue": "",
      "metadata": {
        "description": "用于加密卷加密密钥的 KeyEncryptionKey 的 URL"
      }
    }
  },
  "variables": {
    "storageAccountName": "[concat(uniquestring(resourceGroup().id), 'sawinvm1')]",
    "nicName": "VMNic2",
    "addressPrefix": "10.3.0.0/16",
    "subnetName": "web",
    "subnetPrefix": "10.3.1.0/24",
    "publicIPAddressName": "PublicIPnew1",
    "vmName": "ARMWinVM",
    "virtualNetworkName": "holvnet1",
    "vmExtensionName": "dscExtension",
    "subnetRef": "[resourceId('Microsoft.Network/virtualNetworks/subnets', variables('virtualNetworkName'), variables('subnetName'))]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "Storage",
      "name": "[variables('storageAccountName')]",
      "apiVersion": "2016-01-01",
      "location": "[resourceGroup().location]",
      "properties": {}
    },
    {
      "type": "Microsoft.Network/publicIPAddresses",
      "name": "[variables('publicIPAddressName')]",
      "apiVersion": "2016-03-30",
      "location": "[resourceGroup().location]",
      "properties": {
        "publicIPAllocationMethod": "Dynamic",
        "dnsSettings": {
          "domainNameLabel": "[parameters('dnsLabelPrefix')]"
        }
      }
    },
    {
      "type": "Microsoft.Network/networkInterfaces",
      "name": "[variables('nicName')]",
      "apiVersion": "2016-03-30",
      "location": "[resourceGroup().location]",
      "properties": {
        "ipConfigurations": [
          {
            "name": "ipconfig1",
            "properties": {
              "privateIPAllocationMethod": "Dynamic",
              "publicIPAddress": {
                "id": "[resourceId('Microsoft.Network/publicIPAddresses',variables('publicIPAddressName'))]"
              },
              "subnet": {
                "id": "[variables('subnetRef')]"
              }
            }
          }
        ]
      },
      "dependsOn": [
        "[resourceId('Microsoft.Network/publicIPAddresses/', variables('publicIPAddressName'))]"
      ]
    },
    {
      "type": "Microsoft.Compute/virtualMachines",
      "name": "[variables('vmName')]",
      "apiVersion": "2017-03-30",
      "location": "[resourceGroup().location]",
      "properties": {
        "hardwareProfile": {
          "vmSize": "Standard_A2"
        },
        "osProfile": {
          "computerName": "[variables('vmName')]",
          "adminUsername": "[parameters('adminUsername')]",
          "adminPassword": "[parameters('adminPassword')]"
        },
        "storageProfile": {
          "imageReference": {
            "publisher": "MicrosoftWindowsServer",
            "offer": "WindowsServer",
            "sku": "[parameters('windowsOSVersion')]",
            "version": "latest"
          },
          "osDisk": {
            "createOption": "FromImage"
          },
          "dataDisks": [
            {
              "diskSizeGB": 1023,
              "lun": 0,
              "createOption": "Empty"
            }
          ]
        },
        "networkProfile": {
          "networkInterfaces": [
            {
              "id": "[resourceId('Microsoft.Network/networkInterfaces',variables('nicName'))]"
            }
          ]
        },
        "diagnosticsProfile": {
          "bootDiagnostics": {
            "enabled": true,
            "storageUri": "[reference(resourceId('Microsoft.Storage/storageAccounts/', variables('storageAccountName'))).primaryEndpoints.blob]"
          }
        }
      },
      "dependsOn": [
        "[resourceId('Microsoft.Storage/storageAccounts/', variables('storageAccountName'))]",
        "[resourceId('Microsoft.Network/networkInterfaces/', variables('nicName'))]"
      ]
    },
    {
      "name": "UpdateEncryptionSettings",
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2015-01-01",
      "dependsOn": [
        "[concat('Microsoft.Compute/virtualMachines/', variables('vmName'))]"
      ],
      "properties": {
        "mode": "Incremental",
        "templateLink": {
          "uri": "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/201-encrypt-running-windows-vm/azuredeploy.json",
          "contentVersion": "1.0.0.0"
        },
        "parameters": {
          "vmName": {
            "value": "[variables('vmName')]"
          },
          "aadClientID": {
            "value": "[parameters('aadClientID')]"
          },
          "aadClientSecret": {
            "value": "[parameters('aadClientSecret')]"
          },
          "keyVaultName": {
            "value": "[parameters('keyVaultName')]"
          },
          "keyVaultResourceGroup": {
            "value": "[parameters('keyVaultResourceGroup')]"
          },
          "useExistingKek": {
            "value": "[parameters('useExistingKek')]"
          },
          "keyEncryptionKeyURL": {
            "value": "[parameters('keyEncryptionKeyURL')]"
          }
        }
      }
    }
  ],
  "outputs": {
    "hostname": {
      "type": "String",
      "value": "[reference(variables('publicIPAddressName')).dnsSettings.fqdn]"
    }
  }
}
```

### 存储服务加密

现在，所有 Azure 存储默认启用存储加密。加密使用微软托管密钥完成，该密钥采用 256 位 AES 加密来确保静态数据的安全性。用户无需进行额外的配置即可启用此功能。也支持使用客户管理的密钥进行加密，用于加密的密钥存储在 Azure 密钥保管库中。要配置使用客户管理的密钥进行加密，请选择`设置` ➤ `加密`。启用`使用你自己的密钥`复选框。选择`输入密钥 URI`或`从密钥库中选择`（见图 8-29）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig29_HTML.jpg](img/464953_1_En_8_Fig29_HTML.jpg)

图 8-29 使用客户管理的密钥进行存储服务加密

## OMS 安全解决方案

Operations Management Suite (OMS) 内置了多项安全解决方案，可提供对 Azure IaaS 安全状况的洞察。您可以按照第 7 章的说明，将 Azure 虚拟机载入 OMS。载入后，启用 OMS 中可用的安全解决方案，以分析环境中是否存在任何安全漏洞或威胁。

在 OMS 门户的解决方案库中，选择`安全与合规`，然后点击`添加`（见图 8-30）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig30_HTML.jpg](img/464953_1_En_8_Fig30_HTML.jpg)

图 8-30 添加解决方案

几分钟后，您应该能够在 OMS 主页上看到`反恶意软件评估`和`安全与审计`解决方案。

安全与审计解决方案提供了一个环境安全状态的仪表盘视图（见图 8-31）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig31_HTML.jpg](img/464953_1_En_8_Fig31_HTML.jpg)

图 8-31 安全与审计仪表盘

仪表盘中会突出显示诸如缺少更新和网络威胁等问题（如有）。您可以深入分析每个发现项，以获取更多信息。例如，您可以点击缺少安全更新的发现项，以了解受影响的系统（见图 8-32）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig32_HTML.jpg](img/464953_1_En_8_Fig32_HTML.jpg)

图 8-32 缺少更新示例

反恶意软件评估解决方案可以从同一个仪表盘进行导航。您可以查看反恶意软件保护的状态以及保护不足的计算机，并深入挖掘以获取有关受影响服务器的更多信息（见图 8-33）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig33_HTML.jpg](img/464953_1_En_8_Fig33_HTML.jpg)

图 8-33 反恶意软件评估

建议您将所有 Azure IaaS 虚拟机集成到一个 OMS 工作区，启用安全与合规解决方案以获取环境安全状态的信息，并修复威胁。

## Azure 安全中心

Azure 安全中心会根据最佳实践和可能的安全威胁来分析您的 Azure 环境。该安全中心已经发展演进，可以为连接到订阅中 OMS 工作区的本地工作负载提供相同的服务。系统会根据为 Azure 部署最佳实践定义的策略，对连接的进行分析。它们也会根据安全基线进行分析。差距会被突出显示，并会提供可操作的建议。Azure 安全中心的免费层默认对所有 Azure 订阅及相关资源启用。如果您想使用高级功能，如实时 (JIT) 虚拟机访问、自适应应用程序控制和高级威胁检测，则必须升级到付费版本（即标准层）。

安全中心的安全策略可以在`安全中心` ➤ `安全策略` ➤ `选择订阅` ➤ `安全策略`处查看和修改。您可以启用或禁用建议，以微调安全中心中显示的数据（见图 8-34）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig34_HTML.jpg](img/464953_1_En_8_Fig34_HTML.jpg)

图 8-34 安全中心策略配置

“概述”选项卡提供有关计算、网络、存储以及数据和应用程序状态的逐项信息（见图 8-35）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig35_HTML.jpg](img/464953_1_En_8_Fig35_HTML.jpg)

图 8-35 安全中心仪表盘

深入分析每种资源类型，以了解更多关于仪表盘中标记的关键项的信息。例如，计算状态会突出显示端点保护、缺少扫描数据、缺少系统更新、待重启等潜在问题（见图 8-36）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig36_HTML.jpg](img/464953_1_En_8_Fig36_HTML.jpg)

图 8-36 计算建议

您可以深入分析以获取每个项的更多信息。虚拟机相对于安全基线的状态如图 8-37 所示。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig37_HTML.jpg](img/464953_1_En_8_Fig37_HTML.jpg)

图 8-37 安全基线分析

点击每个建议以查看关于 CCEID 和建议修复步骤的更多详细信息。一个示例如图 8-38 所示。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig38_HTML.jpg](img/464953_1_En_8_Fig38_HTML.jpg)

图 8-38 建议示例

对于某些建议，可以直接从安全中心进行修复。考虑图 8-39 中显示的突出显示虚拟机缺少 NSG 的建议。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig39_HTML.jpg](img/464953_1_En_8_Fig39_HTML.jpg)

图 8-39 网络基线建议

缺少 NSG 的虚拟机被突出显示，您可以选择创建并附加一个 NSG 来修复此问题（见图 8-40）。

![../images/464953_1_En_8_Chapter/464953_1_En_8_Fig40_HTML.jpg](img/464953_1_En_8_Fig40_HTML.jpg)

图 8-40 网络基线修复

## 总结

安全性应从基础开始融入 Azure 架构，并涵盖计算、存储和网络组件。除了内置的工具和功能（如`NSG`、`VNet`服务终结点、磁盘加密、`OMS`和安全中心）之外，还可以使用第三方虚拟设备来确保托管环境的安全性。