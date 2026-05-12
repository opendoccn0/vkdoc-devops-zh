# 自动化预配和性能微调

对于大规模的基础设施部署，无论是在 Azure 中还是在本地，尽可能自动化许多任务以减少人力投入和错误非常重要。持续的监控和性能微调也是 Azure IaaS 部署中重要的运维方面。经过仔细规划和管理，这些因素可确保资源的优化利用并最大化投资回报率。本章重点介绍 Azure 中用于自动化预配、监控和性能微调的工具。

## Azure ARM 模板部署

Azure 资源管理器 (ARM) 模板是在 Azure 资源管理器模型中引入的，旨在促进重复部署的自动化并确保环境间的一致性。

ARM 模板本质上是一个 JSON 文件，用于定义 Azure 环境及其组件和依赖项。除 Azure IaaS 资源外，连接的 PaaS 资源（例如 SQL 数据库、应用服务等）也可以在 ARM 模板中定义。一旦定义并部署，同一模板可用于随时重建环境。虚拟机名称、数据库名称等可以在不同部署中更改，并且可以在 ARM 模板中定义为参数。

您还可以为不同的应用程序层创建单独的模板，并将它们链接到主模板。这提供了模板管理方面的粒度，并支持回收和重用以满足不同的用例。

让我们探索 ARM 模板的基本结构。

```
{
"$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
"contentVersion": "",
"parameters": {  },
"variables": {  },
"resources": [  ],
"outputs": {  }
}
```

`$schema`、`contentVersion` 和 `resources` 是 ARM 模板中的必需元素，而 `parameters`、`variables` 和 `outputs` 是可选组件。

*   `$schema` 定义 JSON 架构的位置，其值应与代码中所示相同。
*   `contentVersion` 定义组件的版本。此项可留空或更新为特定部署的相关版本。
*   `parameters` 指可能随模板部署而更改的值；例如，环境前缀、资源组、虚拟机名称等。
*   `variables` 是可在 ARM 模板内任何地方使用以创建资源 ID 或资源名称等值的 JSON 片段。
*   `resources` 定义将由 ARM 模板创建或更新的 Azure 组件。
*   `outputs` 是部署的结果。

可以通过多种方式从 Azure 门户部署模板。

1.  从 `所有服务` 中搜索模板（见图 7-1）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig1_HTML.jpg](img/464953_1_En_7_Fig1_HTML.jpg)

图 7-1
在所有服务中搜索模板

2.  单击 `添加`，然后提供名称和描述（见图 7-2）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig2_HTML.jpg](img/464953_1_En_7_Fig2_HTML.jpg)

图 7-2
模板的名称和描述

3.  单击 `添加模板`。编辑模板的内容并单击 `确定`。此处我们以默认模板内容开始，稍后再进行编辑（见图 7-3）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig3_HTML.jpg](img/464953_1_En_7_Fig3_HTML.jpg)

图 7-3
模板内容

4.  选择模板并单击 `编辑` ➤ `ARM 模板` 以更改模板。

以下示例模板创建一个虚拟机并将其添加到一个现有子网。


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
                "description": "VM 的 Windows 版本。这将选择此指定 Windows 版本的一个完全修补的映像。"
            }
        }
    },
    "variables": {
        "storageAccountName": "[concat(uniquestring(resourceGroup().id), 'sawinvm')]",
        "nicName": "myVMNic",
        "addressPrefix": "172.16.0.0/16",
        "subnetName": "db",
        "subnetPrefix": "172.16.0.0/24",
        "publicIPAddressName": "myPublicIP",
        "vmName": "WinVMdb01",
        "virtualNetworkName": "vnet01",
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

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对给定的英文文本进行翻译。

译文如下：


我们来探索一下此模板的不同组成部分。

-   此处定义的参数是 VM 用户名/密码、公共 IP 的 DNS 名称以及 VM 操作系统。
-   VM 网络和存储详细信息列在变量下。VM 名称也作为一个变量列出。根据用例，您可能希望将其转换为参数，以便在部署期间更改该值。
-   部署模板时，将创建资源部分下列出的组件。
-   VM 所需的所有组件（例如存储帐户、公共 IP 地址和网络接口）都会在创建 VM 之前创建好，因为这些组件在 VM 部署期间会被引用。

5.  单击**部署**以启动模板部署（见图 7-4）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig4_HTML.jpg](img/464953_1_En_7_Fig4_HTML.jpg)

**图 7-4** 部署模板

6.  部署模板时，您必须选择一个现有的资源组或创建一个新的资源组。还必须在“设置”下提供必填参数的值。单击**购买**以启动 VM 部署（见图 7-5）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig5_HTML.jpg](img/464953_1_En_7_Fig5_HTML.jpg)

**图 7-5** 模板参数

您可以查看部署状态，以确保资源已成功创建。资源部分中的组件会列在模板部署的状态输出中（见图 7-6）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig6_HTML.jpg](img/464953_1_En_7_Fig6_HTML.jpg)

**图 7-6** 部署状态

**注意** 您也可以直接从托管在 GitHub 上的 Azure 快速启动模板库部署该模板，地址为 [`https://azure.microsoft.com/en-in/resources/templates/`](https://azure.microsoft.com/en-in/resources/templates/)。

7.  搜索与您的用例相关的模板；例如，SharePoint 部署（见图 7-7）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig7_HTML.jpg](img/464953_1_En_7_Fig7_HTML.jpg)

**图 7-7** 搜索模板

8.  除了由 Microsoft 创建的模板之外，这些模板还包括社区贡献的模板。选择要部署的模板以查看有关它的更多信息，包括所需参数以及使用 PowerShell/CLI 进行部署的命令。或者，您可以单击**部署到 Azure** 以将模板部署到您当前登录的 Azure 订阅（见图 7-8）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig8_HTML.png](img/464953_1_En_7_Fig8_HTML.png)

**图 7-8** 选择模板

9.  单击**部署到 Azure**后，系统将打开部署窗口并提供输入参数。其余步骤类似于从门户方法直接部署中看到的步骤。

您也可以在登录目标 Azure 订阅后，通过访问以下 URL 直接从 Azure 门户打开 GitHub 模板： [`https://portal.azure.com/#create/Microsoft.Template`](https://portal.azure.com/#create/Microsoft.Template)。

将列出 GitHub 模板。选择一个以继续进行部署（见图 7-9）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig9_HTML.jpg](img/464953_1_En_7_Fig9_HTML.jpg)

**图 7-9** 从 GitHub 部署

## ARM 模板：基础架构即代码部署

从高层来看，基础架构即代码 (IaC) 是一种配置和管理基础架构的方式，就像管理应用程序代码一样。它利用持续集成和部署的概念，根据对代码所做的更改来更新或配置您的环境。本节将探讨与源代码存储库集成的持续集成和持续部署 (CI/CD) 工具的设置和配置，用于 IaC 部署。所使用的 CI/CD 工具是 VSTS，源代码存储库是 Git。代码是 ARM 模板 JSON 文件及相关参数文件。

以下是先决条件：

-   创建用于存储 ARM 模板和参数文件的 Git 存储库，并将其克隆到本地计算机。
-   已创建 VSTS 项目。
-   将 Git 存储库添加到 VSTS 项目中。

### 配置

让我们采用一种构建和部署配置的方法，该方法可以提供对发布过程的更多控制。每当对 ARM 模板进行更改并提交时，构建过程将生成一个项目。发布管道将利用此项目并将其部署到目标环境，从而有效地创建/更新 Azure 环境。

### 构建配置

让我们从构建配置开始。

1.  创建一个新项目并关联一个构建。选择**空流程**选项以开始构建（见图 7-10）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig10_HTML.png](img/464953_1_En_7_Fig10_HTML.png)

    **图 7-10** 构建配置

2.  输入构建的名称，并选择**托管**作为代理（见图 7-11）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig11_HTML.png](img/464953_1_En_7_Fig11_HTML.png)

    **图 7-11** 构建名称

3.  从 Tasks ➤ utility 中添加图 7-12 所示的任务。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig12_HTML.png](img/464953_1_En_7_Fig12_HTML.png)

    **图 7-12** 添加任务

4.  在**复制文件**中配置任务（见图 7-13）。在此步骤中，构建目录中的文件将被复制到一个暂存目录。构建目录可能包含部署所需的所有相关文件（例如，ARM JSON 和依赖文件）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig13_HTML.jpg](img/464953_1_En_7_Fig13_HTML.jpg)

    **图 7-13** 复制文件

5.  配置**发布构建项目**任务（见图 7-14）。在这里，暂存目录的内容将作为构建的项目发布，供发布管道使用。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig14_HTML.jpg](img/464953_1_En_7_Fig14_HTML.jpg)

    **图 7-14** 发布项目

6.  启用持续集成的触发器。在项目中启用触发器后，只要向存储库提交代码，构建就会开始（见图 7-15）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig15_HTML.jpg](img/464953_1_En_7_Fig15_HTML.jpg)

    **图 7-15** 启用持续集成

构建配置已完成，部署所需的内容（即 JSON 文件和依赖文件）已作为构建配置的项目生成。如果您对源文件进行任何编辑并提交，则会触发构建。构建成功完成后，您可以在 VSTS 中查看项目。



### 发布配置

下一步是创建发布流程。

1.  在构建状态页面上，选择**工件**。点击窗格顶部的**发布**选项（参见图 7-16）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig16_HTML.jpg](img/464953_1_En_7_Fig16_HTML.jpg)

图 7-16

创建发布配置

2.  在发布定义中，选择一个空白模板作为起点（参见图 7-17）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig17_HTML.jpg](img/464953_1_En_7_Fig17_HTML.jpg)

图 7-17

选择空白模板

3.  提供流水线中第一个环境的名称（参见图 7-18）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig18_HTML.jpg](img/464953_1_En_7_Fig18_HTML.jpg)

图 7-18

环境名称

4.  第一个环境已就绪；现在该添加任务了。选择已创建的环境（参见图 7-19）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig19_HTML.jpg](img/464953_1_En_7_Fig19_HTML.jpg)

图 7-19

选择环境

5.  通过“任务” ➤ “部署” ➤ “Azure 资源组部署”添加任务（参见图 7-20）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig20_HTML.jpg](img/464953_1_En_7_Fig20_HTML.jpg)

图 7-20

添加任务

6.  编辑所添加任务的设置，并将你的 Azure 订阅作为服务终结点添加到 VSTS（参见图 7-21）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig21_HTML.jpg](img/464953_1_En_7_Fig21_HTML.jpg)

图 7-21

添加 Azure 订阅

7.  点击**管理**以在另一个标签页中打开服务终结点配置。添加你的 Azure 订阅。选择“新建服务终结点” ➤ “Azure 资源管理器”（参见图 7-22）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig22_HTML.jpg](img/464953_1_En_7_Fig22_HTML.jpg)

图 7-22

创建新终结点

8.  添加订阅名称。当你点击“确定”时，系统会要求你登录到 Azure 订阅进行身份验证（参见图 7-23）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig23_HTML.jpg](img/464953_1_En_7_Fig23_HTML.jpg)

图 7-23

Azure 订阅登录

9.  你的订阅现在会出现在发布任务的下拉列表中。选择它（参见图 7-24）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig24_HTML.jpg](img/464953_1_En_7_Fig24_HTML.jpg)

图 7-24

选择订阅

10. 选择**创建或更新资源组**。从下拉列表中选择目标资源组和位置（目标 Azure 区域）。模板位置应为**链接的工件**（参见图 7-25）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig25_HTML.jpg](img/464953_1_En_7_Fig25_HTML.jpg)

图 7-25

资源组选择

11. 浏览并从链接的工件中选择 ARM JSON 文件（参见图 7-26）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig26_HTML.jpg](img/464953_1_En_7_Fig26_HTML.jpg)

图 7-26

选择 ARM 模板

12. 选择参数 JSON 文件（取决于目标环境）。将部署模式设置为**增量**（参见图 7-27）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig27_HTML.jpg](img/464953_1_En_7_Fig27_HTML.jpg)

图 7-27

部署配置

13. 保存设置。将下一个环境添加到流水线中。点击现有环境下方的 +（参见图 7-28）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig28_HTML.jpg](img/464953_1_En_7_Fig28_HTML.jpg)

图 7-28

添加新环境

14. 输入新环境的名称并配置部署任务（如同你对第一个环境所做的那样）。你可以更改订阅、资源组、位置等，以使其与开发环境区分开。此外，应根据目标环境选择参数文件（参见图 7-29）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig29_HTML.jpg](img/464953_1_En_7_Fig29_HTML.jpg)

图 7-29

模板配置

15. 保存更改以完成发布配置（参见图 7-30）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig30_HTML.jpg](img/464953_1_En_7_Fig30_HTML.jpg)

图 7-30

完成发布配置

16. 如果你点击环境的“部署前条件”，会看到它被配置为自动触发；例如，一旦开发环境部署完成，就会触发测试环境部署。你也可以根据发布流程要求选择更改它（参见图 7-31）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig31_HTML.jpg](img/464953_1_En_7_Fig31_HTML.jpg)

图 7-31

配置触发器

每次在源代码仓库中提交代码时，构建配置中的持续集成触发器会启动一次构建。此构建的工件包括 JSON 文件以及目标环境参数文件。持续部署过程在发布过程中定义，构建完成后会自动触发（参见图 7-32）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig32_HTML.jpg](img/464953_1_En_7_Fig32_HTML.jpg)

图 7-32

部署状态

根据目标环境设置，ARM 模板将通过 CI/CD 流水线部署到多个 Azure 环境中（参见图 7-33）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig33_HTML.jpg](img/464953_1_En_7_Fig33_HTML.jpg)

图 7-33

Azure 中的环境



## Azure 自动化

Azure 自动化是 Azure 门户提供的一种自动化即服务，可用于自动化平台级任务以及本地环境任务。Azure 自动化在后端使用 PowerShell 和 Python，并支持以下类型的 Runbook：

- PowerShell
- PowerShell 工作流
- 图形 Runbook
- 图形 PowerShell 工作流
- Python

Azure 自动化功能：

- 它有助于实现流程自动化、配置管理和更新管理。
- 自动化账户充当沙箱，并共享仅供账户内 Runbook 使用的资源。
- 基于 Azure 角色的访问控制有助于保护自动化账户免受未经授权的访问和执行。
- 它可以与 OMS 和 Hybrid Runbook Worker 集成，以自动化本地环境中的任务。
- Azure Automation DSC（所需状态配置）用于配置管理，同时确保跨环境维护基线配置。

使用 Azure 自动化，您可以创建自己的 Runbook，或从库中的 Runbook 列表中选择一个。Runbook 库包含社区贡献的 Runbook，以及由 Microsoft 创建的 Runbook（见图 7-34）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig34_HTML.jpg](img/464953_1_En_7_Fig34_HTML.jpg)

图 7-34  
Runbook 库

这些 Runbook 满足大多数 Azure IaaS 使用案例的需求，包括虚拟机创建和管理、磁盘加密、密钥保管库配置等。建议在适用的情况下利用库中的 Azure 自动化 Runbook，以消除托管环境中的重复手动任务。

## 基础架构配置管理

Azure Automation DSC 使用 PowerShell DSC，有助于在 Azure 托管的环境中维护所需的状态配置。它使用 DSC 拉取架构，其中连接的虚拟机联系托管的 Azure 自动化拉取服务器以检索最新配置。

DSC 配置可以直接从 Azure 门户上传和编译。

1. 导航到 **自动化账户** ➤ **配置管理** ➤ **添加配置** 以上传 DSC 文件。文件上传后，可以对其进行编译以创建 MOF 文件，该文件由目标虚拟机的本地配置管理器 (LCM) 拉取并使用（见图 7-35）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig35_HTML.jpg](img/464953_1_En_7_Fig35_HTML.jpg)

    图 7-35  
    编译 DSC 配置

2. 所有已编译的 DSC 配置都可以在自动化账户的 **配置管理** ➤ **DSC 节点配置** 下查看（见图 7-36）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig36_HTML.jpg](img/464953_1_En_7_Fig36_HTML.jpg)

    图 7-36  
    DSC 已编译文件

3. 将 Azure VM 加入 Azure Automation DSC 很容易。从自动化账户中，选择 **配置管理** ➤ **DSC 节点** ➤ **添加 Azure VM**（见图 7-37）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig37_HTML.jpg](img/464953_1_En_7_Fig37_HTML.jpg)

    图 7-37  
    添加 Azure VM

4. 选择虚拟机并点击 **连接**（见图 7-38）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig38_HTML.jpg](img/464953_1_En_7_Fig38_HTML.jpg)

    图 7-38  
    连接虚拟机

5. 提供连接虚拟机的信息。选择已编译的 DSC 配置文件。定义刷新频率，LCM 在此期间联系 Azure Automation DSC 拉取服务器。定义配置模式频率，即强制执行配置的频率。定义配置模式，在此示例中为 **ApplyAndMonitor**。如果配置需要重新启动，则应选择 **重启后的操作**（见图 7-39）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig39_HTML.jpg](img/464953_1_En_7_Fig39_HTML.jpg)

    图 7-39  
    DSC 配置

6. 所有虚拟机的合规性状态从 Azure 门户进行监控。选择 **自动化账户** ➤ **配置管理** ➤ **DSC 节点**（见图 7-40）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig40_HTML.jpg](img/464953_1_En_7_Fig40_HTML.jpg)

    图 7-40  
    DSC 节点

Azure Automation DSC 为您的 Azure IaaS 环境提供了针对已定义 DSC 配置的合规性状态的单一视图窗格。

## 与 OMS 集成

Operations Management Suite (OMS) 为 Azure IaaS 环境提供集中式管理和监控解决方案。它由四个主要支柱组成：日志分析、自动化、备份和站点恢复。日志分析帮助您更好地了解底层基础设施，这有助于云管理员对环境问题采取预防措施并优化资源性能。

利用日志分析的第一步是从 Azure 门户创建工作区。加入 Azure 虚拟机很简单，因为可以直接从门户中选择它们并链接到工作区。

1. 从 **工作区数据源** ➤ **虚拟机** 选择工作区。这会列出订阅中的所有虚拟机（见图 7-41）。

    ![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig41_HTML.jpg](img/464953_1_En_7_Fig41_HTML.jpg)

    图 7-41  
    可连接到 OMS 的虚拟机列表

2. 选择您希望加入的虚拟机，然后点击 **连接** 将虚拟机链接到 OMS 工作区。

### 性能指标监控

可以在 **OMS 工作区** ➤ **设置** ➤ **数据** 配置 Windows 和 Linux 性能计数器。选择 **Windows 性能计数器** 并添加所需的性能计数器（见图 7-42）。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig42_HTML.jpg](img/464953_1_En_7_Fig42_HTML.jpg)

图 7-42  
Windows 性能计数器

对 Linux 性能计数器执行相同的过程。点击 **保存** 以更新 OMS 工作区设置。性能数据由 OMS 收集，并可进行分析以标记任何性能瓶颈。

### 警报与自动修复

性能指标可以从 **OMS 工作区** ➤ **日志搜索** 进行查询。

在图 7-43 所示的示例中，日志被深入查询到特定服务器的 `"% Host Processor Usage"`。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig43_HTML.jpg](img/464953_1_En_7_Fig43_HTML.jpg)

图 7-43  
日志搜索

点击 **新建警报规则** 根据搜索结果创建规则。

在图 7-44 所示的示例中，当给定条件的搜索结果超过五个时，会生成警报。可以配置 OMS 通过启动自动化 Runbook 来自动修复警报。Runbook 通过调用自动化 Runbook webhook URL 来启动。或者，您可以从链接到 OMS 工作区的自动化账户中选择 Runbook。

![../images/464953_1_En_7_Chapter/464953_1_En_7_Fig44_HTML.jpg](img/464953_1_En_7_Fig44_HTML.jpg)

图 7-44  
使用 Runbook 进行自动修复

## 总结

Azure 门户中有许多工具可用于自动化 IaaS 环境的配置和管理。这些工具主要在运营阶段使用。Azure ARM 有助于实现自动化。与 Azure 自动化集成的 OMS 有助于根据性能指标的定义分析和优化环境。



