# Azure PowerShell

Azure PowerShell 通过 Microsoft Web 平台安装程序进行安装。该 Web 安装程序会安装 Azure PowerShell cmdlet 及其依赖项。Azure cmdlet 是用于自动执行 Azure 任务的 PowerShell 模块。安装完成后，你可以通过在开始屏幕上键入 `--power--` 来打开 PowerShell 控制台。

- Microsoft Web 平台安装程序：`http://go.microsoft.com/fwlink/p/?linkid=320376&clcid=0x409`

接下来，你需要连接到你的订阅。如果你没有订阅，可以访问 [`azure.net`](http://azure.net/) 并按照说明设置试用订阅。

-   Azure 入门：`http://go.microsoft.com/fwlink/p/?linkid=320795&clcid=0x409`

在开始之前，请确保你拥有在环境中执行脚本的权限。使用 `Set-ExecutionPolicy` 命令配置执行策略。以管理员权限运行 PowerShell 控制台，并执行以下命令：

```
> Set-ExecutionPolicy
    -ExecutionPolicy Unrestricted
    -Scope CurrentUser
    -Force
```

在控制台中，键入以下命令以添加你的订阅。系统将提示你输入 Azure 帐户凭据。

```
> Add-AzureAccount
```

你可以配置多个 Azure 帐户和订阅。要查看可用帐户和订阅的列表，可以使用以下命令：

```
> Get-AzureAccount
> Get-AzureSubscription
```

要选择特定的 Azure 订阅，请使用以下命令：

```
> Select-AzureSubscription  <订阅名称>
```

要获取帮助，你可以键入以下命令以获得不同级别的帮助：

```
> Get-Help
> Get-Help Azure
> Get-Help <azure-cmdlet-名称>
> Get-Help <azure-cmdlet-名称> -examples
> Get-Help <azure-cmdlet-名称> -full
```

## PowerShell 控制台

你会发现有两个应用程序最为常用：Windows PowerShell ISE（参见图 5-2）和 Windows PowerShell 控制台。PowerShell ISE 提供了一个带有多个选项卡和行号的编辑器，以及一个可以直接键入命令的控制台。在开发脚本时，你可以运行整个脚本，或突出显示部分内容并仅执行该部分。

![A978-1-4842-1275-2_5_Fig2_HTML.jpg](img/A978-1-4842-1275-2_5_Fig2_HTML.jpg)

图 5-2. PowerShell ISE

PowerShell 控制台是一个命令行实用程序，你可以用它直接键入 PowerShell 命令和运行脚本。建议你以管理员权限运行这两个应用程序。

## 预配

自动化预配过程的第一步是使用 Azure 管理控制台和预览门户手动构建环境（参见图 5-3）。

![A978-1-4842-1275-2_5_Fig3_HTML.jpg](img/A978-1-4842-1275-2_5_Fig3_HTML.jpg)

图 5-3. Azure 预览门户说明

在撰写本文时，你需要同时使用经典控制台和预览门户，因为某些资源在经典门户中管理，而其他资源在预览门户中管理。

手动创建资源通常在项目开始时进行，因为架构是从最初的最小可行产品开发工作中涌现出来的。当环境达到最低功能水平时，你需要检查已手动实例化的内容并记录配置设置。然后，使用 Azure PowerShell cmdlet 编写脚本来创建每个云资源。为了跨所有自主、独立部署的服务提供组织性，Azure 提供了一种称为 Azure 资源组的结构。

### Azure 资源组

Azure 资源组是很有用的逻辑结构，你可以在其中预配资源并部署软件。资源组提供了生命周期边界。你可以使用资源组来收集和管理一组应用程序资源，例如微服务的所有各种组件。Azure 预览门户允许你查看、监控和跟踪资源组内所有资源的使用情况和计费（参见图 5-4）。

![A978-1-4842-1275-2_5_Fig4_HTML.jpg](img/A978-1-4842-1275-2_5_Fig4_HTML.jpg)

图 5-4. Azure 资源组

你可以通过先在预览门户中选择资源组，然后单击“添加”按钮，在 Azure 资源组内手动创建 Azure 资源。此时会显示资源列表（参见图 5-5）。

![A978-1-4842-1275-2_5_Fig5_HTML.jpg](img/A978-1-4842-1275-2_5_Fig5_HTML.jpg)

图 5-5. 手动向资源组添加资源

作为为 Home Biomedical 参考实现准备环境的一部分，你将自动创建多个资源组，为构成解决方案的每个微服务创建一个。通过将资源定义在特定的资源组内，你将能够将这些资源作为一个整体来控制其生命周期。这种方法满足了微服务方法的“隔离”和“自主”要求。

### Home Biomedical Git 仓库

Home Biomedical 参考实现的代码仓库可在线获取。在我们浏览各种脚本和解决方案时，我将引用此仓库中的代码和脚本。

> 注意：该仓库位于 [`microservices.codeplex.com/`](https://microservices.codeplex.com/)。

可以使用以下命令克隆该 Git 仓库：

```
git clone https://git01.codeplex.com/microservices
```

该参考实现使用 Visual Studio 2015、.NET 4.5.2、.NET 版 Azure SDK 2.7.1 和 Azure PowerShell 0.9.8 开发。有关开发环境要求的更多详细信息，请参阅 ReadMe。

仓库的根目录包含通用自动化脚本、示例客户端应用程序、实用程序以及一个包含构成微服务的每个程序集的 NuGet 包的文件夹。微服务的源代码、项目和解决方案组织在 `Microservices` 文件夹下的一组分层文件夹中。仓库的结构如图 5-6 所示。

![A978-1-4842-1275-2_5_Fig6_HTML.jpg](img/A978-1-4842-1275-2_5_Fig6_HTML.jpg)

图 5-6. Git 仓库文件夹结构

参考实现的命名空间也遵循此文件夹格式。例如，Config 微服务的命名空间定义如下：

```
LooksFamiliar.Microservices.Config.Models
LooksFamiliar.Microservices.Config.Admin.Interface
LooksFamiliar.Microservices.Config.Admin.Service
LooksFamiliar.Microservices.Config.Admin.SDK
LooksFamiliar.Microservices.Config.Public.Interface
LooksFamiliar.Microservices.Config.Public.Service
LooksFamiliar.Microservices.Config.Public.SDK
```

每个组件程序集的源代码都位于其自己的 Visual Studio 解决方案中。没有一个包含所有项目的单一大型解决方案；这可能与你通常的工作方式有所不同。相反，我对代码组织进行了解构，以进一步强调架构。我利用 NuGet 作为管理程序集引用的方式。我使用 PowerShell 自动化脚本将一切整合在一起，用于构建、测试和部署。

你组织和管理源代码、解决方案和项目的方法很可能有所不同。本书的目的不是推广单一方法，而是概述一种模式。如何实现该模式则留给你发挥创造力。


好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


## 预配 Azure 资源

若要预配 Azure 资源，您需要创建利用 Azure cmdlet 的 PowerShell 脚本。预配过程的每一步都应有其自己的脚本来执行特定任务，例如创建 Azure 存储帐户或 Azure 资源组。每个脚本都应将其所需的一组参数作为输入，以尽可能提高脚本的可重用性。例如， `Create-ResourceGroup.ps1` 脚本接受三个参数：

*   `Subscription`：您的 Azure 订阅名称
*   `ResourceGroupName`：要创建的资源组名称
*   `AzureLocation`：您要在其中创建资源组的区域，例如美国东部、美国西部、美国东部 2 等。

该脚本使用 `CmdletBinding` 来定义输入参数：

```
[CmdletBinding()]
Param
(
    [Parameter(Mandatory=$True,
               Position=0,
               HelpMessage="The subscription name.")]
    [string]$Subscription,
    [Parameter(Mandatory=$True,
               Position=1,
               HelpMessage="The resource group name.")]
    [string]$ResourceGroupName,
    [Parameter(Mandatory=$True,
               Position=2,
               HelpMessage="The name of the Azure Region")]
    [string]$AzureLocation
)
```

该脚本执行两条 Azure PowerShell 命令来选择一个订阅并创建一个资源组：

```
> Select-Subscription $Subscription
> New-AzureResourceGroup
    -Name $ResourceGroupName
    -Location $AzureLocation
```

当您使用 PowerShell 控制台运行此脚本时，系统会提示您输入每个参数。该脚本会在每一步输出状态，以便您可以跟踪其进度（参见图 5-7）。

![A978-1-4842-1275-2_5_Fig7_HTML.jpg](img/A978-1-4842-1275-2_5_Fig7_HTML.jpg)

**图 5-7.** `Create-ResourceGroup` 脚本执行

**注意：** 您可以通过启动 PowerShell 控制台并导航到存储库中的 `automation\common` 文件夹来尝试此操作。输入以下命令并按照脚本提示操作：

```
> add-azureaccount
> switch-azuremode AzureResourceManager
> .\create-resourcegroup
```

### 控制台应用程序集成

您可能会发现自动化过程中的某些步骤最好使用代码来实现。在使用代码实现自动化任务时，有几种方法。您可以在 C# 中创建 PowerShell cmdlet，然后使用 `Import-Module` 命令将这些程序集集成到您的环境中。另一种方法是创建一个控制台应用程序，然后将对该控制台应用程序的调用封装在调用可执行文件的 PowerShell 脚本中。对于 Home Biomedical Reference Implementation，我选择使用后一种方法。可以在预配 Service Bus 事件中心的代码中找到此示例。

`SBUpdate` 控制台应用程序接受 Service Bus 连接字符串和要创建的事件中心名称作为输入。它使用 `NamespaceManager` 客户端来创建事件中心。

```
var client = NamespaceManager.CreateFromConnectionString(
    ConnectionString);
client.CreateEventHub(EventHubName);
```

**注意：** 若要查看实现此控制台应用程序的代码，请参阅 `tools\SBUpdate\SBUpdate.sln`。

您可以使用 `&` 符号后跟可执行文件的路径，从 PowerShell 调用控制台应用程序。您可以通过创建一个 PowerShell 模块来封装该调用并为命令行参数提供支持。PowerShell 模块定义并导出一个 PowerShell 函数。可以在 `Create-EventHub.psm1` 模块中找到此示例。

```
function Create-EventHub
{
  param ($Repo, $ConnStr, $EventHubName)
  $sbupdate = $Repo + "\Automation\Tools\sbupdate\SBUpdate.exe"
  $sbparams = "-connstr", $ConnStr, "-eventhub", $EventHubName
  & $sbupdate $sbparams
}
Export-ModuleMember -Function Create-EventHub
```

若要在另一个脚本中调用此模块，请使用 `Import-Module` 命令引用模块文件。您可以在 `Create-ServiceBus.ps1` 脚本中看到此示例。

```
$CreateEH = $Repo + "\Automation\Common\Create-EventHub.psm1"
Import-Module -Name $CreateEH
```

导入后，即可在脚本中直接调用该函数，如下所示：

```
Create-EventHub $Repo $ConnStr $EHBiometrics
```

**注意：** Reference Implementation 的自动化脚本使用了多个 PowerShell 模块。您可以在 `automation\common` 中找到它们。

控制台应用程序可执行文件位于 `automation\tools` 中，这些工具的源代码可以在存储库顶层 `Tools` 文件夹中找到。

如果您修改了其中一个控制台实用程序，请将新的可执行文件放入 `automation\tools` 中的相应文件夹。

### 预配共享服务

预配过程的第一步是构建微服务将使用的共享服务。这些服务包括 Storage、DocumentDb 和 Redis Cache。用于设置这些通用服务的预配脚本位于 `\automation\provision` 中，名为 `Provision.ps1`。该脚本接受五个参数：

*   `Repo`：您机器上 Git 存储库的路径
*   `Subscription`：您的 Azure 订阅名称
*   `AzureLocation`：您要部署到的区域名称，例如美国东部、美国东部 2、美国西部等。
*   `Prefix`：将附加到 Azure 资源核心名称前面的值，以使其唯一
*   `Suffix`：指定部署是开发、测试还是生产环境的值。

`Prefix` 是必需的，因为许多 Azure 资源需要在 Azure 全局命名空间中具有唯一的名称。`Prefix` 将附加到 Provision 脚本中定义的基名称之前，而 `Suffix` 将添加到末尾。这种组合应使资源在 Azure 内部以及您的环境中都是唯一的。

#### 练习 1

第一个练习是为 Home Biomedical Reference Implementation 预配共享资源。

导航到 `\automation\provision` 文件夹。如果您尚未添加 Azure 帐户信息，请键入 `> add-azureaccount`。输入您的凭据以初始化您的环境。要运行共享服务预配脚本，请键入 `> .\provision`。

系统将提示您输入参数。完成后，您应该会看到一个 Azure 资源列表，类似于图 5-8 中描述的内容。

![A978-1-4842-1275-2_5_Fig8_HTML.jpg](img/A978-1-4842-1275-2_5_Fig8_HTML.jpg)

**图 5-8.** 预配共享资源后的 Azure 环境



##### 收集连接字符串

为了将数据部署到 `DocumentDb`，并让微服务连接到 `DocumentDb` 和 `Redis Cache`，需要从门户收集两者的连接字符串。一个名为 `Include-ConnectionStrings.ps1` 的文件位于 Git 仓库根目录下的 automation 文件夹中。打开此文件进行编辑，并按照以下说明收集连接字符串并将其放入此文件中。你需要查找的设置是 `DocumentDb` URL、`DocumentDb` 密钥、`DocumentDb` 连接字符串以及 `Redis` URL。

**练习 2**

在本练习中，你将收集 `DocumentDb` 和 `Redis Cache` 的连接字符串，并将它们放入一个通用的脚本文件中。

使用预览版门户，导航到你的 `DocumentDb` 实例，然后选择 **设置** ➤ **密钥**。将出现“密钥”边栏选项卡（见图 5-9）。

![A978-1-4842-1275-2_5_Fig9_HTML.jpg](img/A978-1-4842-1275-2_5_Fig9_HTML.jpg)

图 5-9. DocumentDb 密钥边栏选项卡

复制 URI、主密钥和主连接字符串的值，并将它们粘贴到 `Include-ConnectionStrings.ps1` 文件中。

```
$docdbconnstr = "<docdb-connection-string>"
$docdburi = "<docdb-uri>"
$docdbkey = "<docdb-key>"
```

导航到 `Redis Cache` 设置边栏选项卡。`Redis` URI 是使用来自 `Redis` 设置页面的两个值（主机名和主密钥）构建的（见图 5-10）。

![A978-1-4842-1275-2_5_Fig10_HTML.jpg](img/A978-1-4842-1275-2_5_Fig10_HTML.jpg)

图 5-10. Redis 密钥

从 `Redis Cache` 边栏选项卡复制主机名和主密钥值，并使用以下格式在 `Include-ConnectionStrings.ps1` 文件中将它们组合成 `Redis` URL：

```
$redisuri = "<hostname>,ssl=true,password=<primary-key>"
```

##### 预配微服务

既然共享服务已经预配好，接下来可以处理微服务本身了。有四个微服务可为你的解决方案提供横向关注点和业务能力。

- `ConfigM` 提供发现和配置服务。
- `RefM` 提供参考数据服务。
- `ProfileM` 提供用户画像服务。
- `DeviceM` 提供设备注册和预配服务。

每个微服务都有自己的 `automation` 文件夹，其中包含四个脚本。例如，如果你导航到 `microservices\ref\automation` 文件夹，你将看到如图 5-11 所示的文件。

![A978-1-4842-1275-2_5_Fig11_HTML.jpg](img/A978-1-4842-1275-2_5_Fig11_HTML.jpg)

图 5-11. RefM 微服务自动化脚本

微服务 `automation` 文件夹中的脚本已编号，以强调其运行顺序。以下是每个脚本的描述：

- `01-Provision-[Microservice Name].ps1`：此脚本预配此微服务所需的资源。
- `02-Build-[Microservice Name].ps1`：此脚本自动构建所有微服务程序集、NuGet 包和可部署解决方案。
- `03-Deploy-[Microservice Name].ps1`：此脚本部署数据、包并发布微服务解决方案。
- `Package-[Microservice Name].ps1`：此脚本由部署脚本用于打包微服务，以准备部署到 Azure。你不直接运行此脚本。

就像共享服务预配脚本一样，各个微服务预配脚本也采用相同的五个参数：`Repo`、`Subscription`、`AzureLocation`、`Prefix` 和 `Suffix`（见图 5-12）。

![A978-1-4842-1275-2_5_Fig12_HTML.jpg](img/A978-1-4842-1275-2_5_Fig12_HTML.jpg)

图 5-12. 调用 ConfigM 预配脚本

**练习 3**

在本练习中，你将在家用生物医学参考实现中预配每个微服务。

导航到 `\microservices\config\automation` 文件夹。在命令提示符下键入以下内容：

```
> .\provision-configm
```

在提示时输入参数。完成后，将创建 `ConfigM` 资源组，其中包含一个应用服务计划和两个 Azure 网站容器，如图 5-13 所示。

![A978-1-4842-1275-2_5_Fig13_HTML.jpg](img/A978-1-4842-1275-2_5_Fig13_HTML.jpg)

图 5-13. ConfigM 预配后的 Azure 状态

如果你检查 `ConfigM` 预配脚本，你将看到它利用 `Automation\Common` 文件夹中的脚本来创建资源组，然后在该资源组中创建应用程序服务和两个 Azure 网站容器。

```
##### Create Resource Group
.\..\..\..\Automation\Common\Create-ResourceGroup.ps1 $Subscription $ConfigM_RG $AzureLocation

##### create app service plans
.\..\..\..\Automation\Common\Create-AppServicePlan $Subscription $ConfigM_RG $ConfigM_SP $AzureLocation

##### create web site containers
.\..\..\..\Automation\Common\Create-WebSite.ps1 $Subscription $ConfigAdminAPI $ConfigM_RG $ConfigM_SP $AzureLocation
.\..\..\..\Automation\Common\Create-WebSite.ps1 $Subscription $ConfigPublicAPI $ConfigM_RG $ConfigM_SP $AzureLocation
```

由于这些资源都存在于同一个资源组中，因此使用单个命令取消预配它们非常直接，如下所示：

```
> remove-azureresourcegroup -Name $ConfigM_RG -force –Verbose
```

对其余三个微服务（`RefM`、`ProfileM` 和 `DeviceM`）重复上述预配步骤。

导航到 `microservices\device\automation` 文件夹并执行 `01-provision-devicem.ps1`。

导航到 `microservices\profile\automation` 文件夹并执行 `01-provision-profilem.ps1`。

导航到 `microservices\ref\automation` 文件夹并执行 `01-provision-refm.ps1`。

##### 预配生物识别微服务

生物识别是一个微服务，它包含服务总线事件中心、通知中心、流分析作业以及一个 SQL 数据库，外加一个用于处理警报条件的自定义云服务、一个基于 SQL 数据库的 API，以及一个利用 SignalR 调用 API 的数据可视化网站。它们共同提供了家用生物医学解决方案的物联网功能。因此，生物识别预配脚本会执行一些额外的步骤。

除了 API 和网站的资源配置组、服务计划和网站容器之外，预配脚本还将创建以下内容：

- 一个用于托管警报通知服务的云服务容器
- 一个服务总线命名空间、两个名为 `biometrics` 和 `alarms` 的事件中心，以及一个名为 `alarms` 的通知中心
- 五个流分析作业，用于流式传输和转换来自 `biometrics Event Hub` 的传入遥测数据，并将其重定向到 SQL 数据库，或者在警报情况下，重定向到警报事件中心
- 一个 SQL 数据库实例，其中包含一个名为 `BiometricsDb` 的数据库，用于捕获实时的生物识别遥测数据

**练习 4**

在本练习中，你将预配生物识别微服务资源。

导航到 `microservices\biometrics\automation` 并运行预配脚本，提供与之前相同的五个输入参数：

```
> .\01-provision-biometrics
```

预配完成后，你的 Azure 环境应类似于图 5-14 所示。

![A978-1-4842-1275-2_5_Fig14_HTML.jpg](img/A978-1-4842-1275-2_5_Fig14_HTML.jpg)

图 5-14. 预配 Azure 环境

预配脚本已为微服务和生物识别子系统的最终部署准备好了你的 Azure 订阅环境，但在部署之前，你必须先进行构建。



## 构建

Home Biomedical Reference Implementation 提供了一组构建脚本，演示如何使用 PowerShell 自动化构建流程，以准备用于部署的软件资产。每个解决方案都会按照特定顺序构建，以便动态更新依赖项。所提供的软件大量使用了带有版本控制的 NuGet 包。构建自动化机制能确保所有软件资产都引用每个 NuGet 包的最新版本。

### NuGet 打包

当处理大量引用通用程序集的解决方案时，管理所有程序集引用会变得非常繁琐。NuGet 提供了一种机制，可以为你的程序集创建带版本控制的包，你可以在开发团队内部使用这些包，或者，如果你愿意，也可以在线与开发者社区共享。

构成微服务的所有支持程序集都作为 NuGet 包构建，并放入 Git 仓库根目录下的 `Packages` 文件夹中。每个微服务都由一组遵循一致命名模式的程序集构建而成。每个程序集都遵循一致的引用模式，如图 5-15 所示。每个微服务都遵循此模式，因此，如果你理解了一个，就能理解所有微服务。

- 客户端应用程序引用 SDK NuGet 包，该包提供了一个用于调用微服务 API 的代理类。
- 微服务 API 提供协议实现，并引用 Service NuGet 包。
- SDK 和 Service 引用公共的 Interface 和 Model NuGet 包，从而确保客户端和服务器之间的一致性。
- SDK 引用 Wire NuGet 包来进行 ReST 调用。
- Service 引用 Store NuGet 包来实现持久化。
- Store 程序集引用用于 DocumentDb、Redis Cache 和 Service Bus 的 Azure SDK。

![A978-1-4842-1275-2_5_Fig15_HTML.jpg](img/A978-1-4842-1275-2_5_Fig15_HTML.jpg)

图 5-15.

NuGet 包引用模型

要成功构建 Reference Implementation，你需要修改 Visual Studio 中的 NuGet 包管理器设置，以引用 Git 仓库中的本地 NuGet 包文件夹。请按照 Visual Studio 中的菜单路径操作：**工具** 菜单 ➤ **NuGet 包管理器** ➤ **管理解决方案的 NuGet 程序包**。此时将显示 NuGet 包管理器（见图 5-16）。

![A978-1-4842-1275-2_5_Fig16_HTML.jpg](img/A978-1-4842-1275-2_5_Fig16_HTML.jpg)

图 5-16.

NuGet 包管理器

点击管理器窗口右上角的“选项”按钮 ![A978-1-4842-1275-2_5_Figa_HTML.jpg](img/A978-1-4842-1275-2_5_Figa_HTML.jpg)，以打开选项对话框（见图 5-17）。

![A978-1-4842-1275-2_5_Fig17_HTML.jpg](img/A978-1-4842-1275-2_5_Fig17_HTML.jpg)

图 5-17.

NuGet 包管理器选项

要为此仓库添加 NuGet 包位置，请点击 + 图标以添加额外的包位置。将名称更改为有意义的名称（例如 `本地包`）。使用 … 按钮导航到仓库顶层目录的 `Packages` 文件夹。选择该文件夹，点击“更新”，然后点击“确定”。现在，在进行 NuGet 包引用时，可以在在线 NuGet 目录和此本地 NuGet 目录之间切换。引用共享的 NuGet 包现已完全集成到你的开发环境中。

**注意**

有关创建和发布 NuGet 包的更多信息，请访问

[`http://docs.nuget.org/create/creating-and-publishing-a-package`](http://docs.nuget.org/create/creating-and-publishing-a-package).

### 构建脚本

所有构建脚本都使用两个通用模块：

- `Invoke-MsBuild.psm1`：一个 PowerShell 模块，用于使用 MsBuild 构建项目。它提供了许多功能，例如“触发后即忘”或“构建并等待”以检查构建是否成功。此模块由 Daniel Schroeder 创建，可在 CodePlex 上找到，地址为 [`https://invokemsbuild.codeplex.com/`](https://invokemsbuild.codeplex.com/)。
- `Invoke-UpdateNuGet.psm1`：一个 PowerShell 模块，封装了对 `NuGetUpdate` 控制台应用程序的调用，该应用程序负责更新本地 NuGet 包引用。

`NuGetUpdate` 控制台应用程序通过更新 `packages.config` XML 文件、从 packages 文件夹中删除相关的程序集文件夹，以及更新 `.csproj` XML 文件的 `ItemGroup` 部分（该部分通过版本号引用程序集），来确保解决方案引用最新的 NuGet 包版本。

**注意**

要查看实现此实用工具的代码，请参阅 `tools\NuGetUpdate\NuGetUpdate.sln`。

### 练习 5

在本练习中，你将构建共享库和每个微服务。所有微服务都使用了两个名为 Wire 和 Store 的通用程序集。

要构建共享程序集，请导航到 `microservices\common\automation` 并运行 Wire 和 Store 的构建脚本。系统将提示你输入两个参数：Git 仓库顶层文件夹的路径以及构建配置（调试或发布）。

```
> .\01-build-wire
> .\02-build-store
```

要构建 ConfigM 微服务，请导航到 `microservices\config\automation` 文件夹并输入以下命令：

```
> .\02-build-configm
```

每个程序集都会被构建，并且其 NuGet 包的新版本会被放入仓库根目录下的 `Packages` 文件夹中（见图 5-18）。此自动化构建过程可确保所有程序集之间的依赖关系保持同步。

![A978-1-4842-1275-2_5_Fig18_HTML.jpg](img/A978-1-4842-1275-2_5_Fig18_HTML.jpg)

图 5-18.

运行构建脚本

对其余的微服务（`DeviceM`、`ProfileM`、`RefM` 和 `Biometrics`）重复此构建过程。

- 导航到 `microservices\device\automation` 文件夹并执行 `02-build-devicem` 脚本。
- 导航到 `microservices\profile\automation` 文件夹并执行 `02-build-profilem` 脚本。
- 导航到 `microservices\ref\automation` 文件夹并执行 `02-build-refm` 脚本。
- 导航到 `microservices\biometrics\automation` 文件夹并执行 `02-build-biometrics` 脚本。

### 部署

配置好 Azure 资源并成功构建软件后，即可进行部署。`ConfigM`、`DeviceM`、`ProfileM` 和 `RefM` 微服务的部署脚本会执行以下操作：

- 如果被要求，则将数据部署到 DocumentDb。
- 打包要部署的软件。
- 部署软件。

微服务部署脚本使用与配置脚本相同的五个参数。关键是要使用你为配置输入的相同值，以保持部署与配置同步。除了这五个参数之外，微服务部署脚本还接受一个额外的可选参数 `-DeployData`。



### 部署数据

数据的部署是可选的，因为您可能并不希望每次都执行此操作。部署脚本利用了一个名为 `Switch` 参数的 PowerShell 功能。

`[switch]$DeployData`

如果该参数存在（即命令行中指定了 `-DeployData`），则其值为真。如果未指定，则其值为假。也可以通过如下方式在命令行中传递该值：

`-DeployData:$true`

或

`-DeployData:$false`

要运行此命令并使用示例数据加载 DocumentDb，请在命令行中添加 `-DeployData` 参数，如下所示：

`> .\03-deploy-configm -DeployData:$true`

脚本会评估此参数，如果为真，则调用 `Load-DocDb.ps1` 脚本。此脚本导入一个模块，该模块会调用 DocumentDB 数据迁移工具实用程序。DocumentDB 数据迁移工具是一个开源解决方案，用于将来自各种源（包括 JSON 文件、MongoDB、SQL Server、CSV 文件、Azure 表存储和 DocumentDB 集合）的数据导入到 DocumentDB 中。

`Load-DocDb.ps1`  
`-Repo $Repo`  
`-Subscription $Subscription`  
`-DocDbConnStr $connStr`  
`-CollectionName ManifestCollection`

注意

您可以从 [`www.microsoft.com/en-us/download/details.aspx?id=46436`](http://www.microsoft.com/en-us/download/details.aspx?id=46436) 下载最新版本的 DocumentDb 数据迁移工具。

用于初始化 DocumentDb 的数据已暂存于 `automation\deploy\data` 目录中。这些数据采用 JSON 文档格式。每个 JSON 文档代表其关联微服务的反序列化模型。它们用于初始化 ConfigM、ProfileM、RefM 和 DeviceM 的 DocumentDb 数据库。

注意

在必要时，有一些控制台应用程序可用于重新生成相同的 JSON 数据。这些数据生成实用程序位于 `tools\DbInit` 文件夹中。

### 生成包

一旦数据部署完成，脚本的下一步就是打包解决方案，为部署做准备。就 Azure 网站而言，MSBuild 会生成一个 ZIP 文件和相关文件，这些文件定义了应用程序清单（见图 5-19）。

![A978-1-4842-1275-2_5_Fig19_HTML.jpg](img/A978-1-4842-1275-2_5_Fig19_HTML.jpg)

图 5-19. Azure 网站包文件

对于云服务，MSBuild 打包过程会创建两个文件：一个 CSCFG（配置）文件和一个 .CSPKG（包）文件（见图 5-20）。

![A978-1-4842-1275-2_5_Fig20_HTML.jpg](img/A978-1-4842-1275-2_5_Fig20_HTML.jpg)

图 5-20. Azure 云服务包文件

用于为 Azure 网站生成包文件的 MSBuild 命令行参数如下：

`MSbuild /t:Package /P:PackageLocation=<drop-path>`

用于为 Azure 云服务生成包文件的 MSBuild 命令行参数如下：

`MSbuild /t:Publish /p:PublishDir=<drop-path>`

部署脚本会将包放入 `automation\deploy\packages` 文件夹，流程中的下一步（即部署到 Azure）会从中提取这些包。

### 部署包

脚本的下一步是获取这些包并将其部署到 Azure 中相应的容器中。调用 `automation\common\Publish-WebSite.ps1` 脚本来执行此操作。首先，该脚本会将包文件上传到 Blob 存储。

```
$containerName = —msdeploypackages—
$blobName = (Get-Date -Format —ssmmhhddMMyyyy—) + —-—
+ $ResourceGroupName + —-— + $DeploymentName
+ —-WebDeployPackage.zip—
if (!(Get-AzureStorageContainer
$containerName -ErrorAction SilentlyContinue))
{
New-AzureStorageContainer
-Name $containerName
-Permission Off
}
Set-AzureStorageBlobContent
-Blob $blobName
-Container $containerName
-File $WebDeployPackage
### 创建一个 SAS 令牌，将其添加到 Blob 的 URI 中
$webDeployPackageUri = New-AzureStorageBlobSASToken
-Container $containerName
-Blob $blobName
-Permission r
-FullUri
```

注意

共享访问签名 (SAS 令牌) 允许对表、队列、Blob 容器和 Blob 进行安全、精细的访问。可以将 SAS 令牌配置为提供特定的访问权限（如对特定表、表内键范围、队列、Blob 或 Blob 容器的读取、写入、更新、删除权限），并且可以在指定时间段内或无限期地使用。

接下来，脚本会生成一个包含必要输入参数的 JSON 文件，并调用 `New-AzureResourceGroup`。如果资源组不存在，此命令将创建一个新的资源组；如果存在，则使用现有资源组。然后，它会部署生成的 JSON 参数文件中引用的包。

```
### 为 New-AzureResourceGroup 生成参数文件
$ParametersFile = $Repo +
"\Automation\Deploy\Scripts\Templates\" +
$SiteName +
".json"
$JSON = @"
{
"parameterValues": {
"siteName": "$SiteName",
"hostingPlanName": "$ServicePlan",
"siteLocation": "$Location",
"msdeployPackageUri":"$WebDeployPackageUri"
}
}
"@
$JSON | Set-Content -Path $ParametersFile

### 从参数文件读取值，创建哈希表
$parameters = New-Object -TypeName hashtable
$jsonContent = Get-Content $ParametersFile
-Raw | ConvertFrom-Json
$jsonContent.parameterValues | Get-Member
-Type NoteProperty | ForEach-Object {
$parameters.Add($_.Name,
$jsonContent.parameterValues.($_.Name))
}

### 部署
New-AzureResourceGroup
-Name $ResourceGroupName
-DeploymentName $DeploymentName
-Location $Location
-TemplateFile $TemplateFile
-TemplateParameterObject $parameters
-Force
```

最后一步是更新网站部署，为其添加用于访问 DocumentDb 和 Redis Cache 的应用设置。脚本会生成一个包含这些设置的 JSON 文件，然后调用 `Set-WebsiteConfiguration` 函数。

```
### 生成应用设置配置文件
$JSON = @"
{
"environmentSettings": {
"webSite": {
"name": "$SiteName",
"location": "$AzureLocation",
"appSettings": [
{
"docdburi": "$DocDbURI",
"docdbkey": "$DocDbKEY",
"redisuri": "$RedisURI"
}
]
}
}
}
"@
$AppSettingsFile = $Repo
+ "\Automation\Deploy\Scripts\Templates\" + $SiteName
+ "-appsettings.json"
$JSON | Set-Content
-Path $AppSettingsFile

### 使用 JSON 文件中的值更新应用程序设置
Set-WebsiteConfiguration $AppSettingsFile
```

注意

脚本的这一功能使用了汤姆·霍兰德 (Tom Hollander) 的示例代码。请参阅汤姆在 [`http://bit.ly/1NisNsy`](http://bit.ly/1NisNsy) 上的文章。

#### 练习 6

在本练习中，您将部署 ConfigM、DeviceM、ProfileM 和 RefM 微服务。

导航到 `microservices\config\automation` 文件夹，并在命令行中传递 `-DeployData:$true` 参数来执行 `03-deploy-configm` 脚本。`> .\03-deploy-configm -DeployData:$true`

导航到 `microservices\device\automation` 文件夹，并在命令行中传递 `-DeployData:$true` 参数来执行 `03-deploy-devicem` 脚本。`> .\03-deploy-devicem -DeployData:$true`

导航到 `microservices\profile\automation` 文件夹，并在命令行中传递 `-DeployData:$true` 参数来执行 `03-deploy-profilem` 脚本。`> .\03-deploy-profilem -DeployData:$true`

导航到 `microservices\ref\automation` 文件夹，并在命令行中传递 `-DeployData:$true` 参数来执行 `03-deploy-refm` 脚本。`> .\03-deploy-refm -DeployData:$true`



### 部署生物识别微服务

部署生物识别微服务的过程稍微复杂一些。打包后，你需要使用存储帐户、服务总线和通知中心的连接字符串信息来更新警报通知云服务生成的配置文件(`.CSCFG`)，并注入 ConfigM 微服务的 URL 作为配置设置。

第一步是动态获取存储帐户的连接字符串信息。

```
$storagename = $Prefix + "storage" + $uffix
$storagekey = (Get-AzureStorageKey –StorageAccoutName $storagename).Primary
$storageconnstr = "DefaultEndpointsProtocol=https;AccountName=$storagename;AccountKey=$storagekey"
```

接下来，收集服务总线和通知中心的连接字符串信息。

```
$SBNamespace = $Prefix + "sb" + $Suffix
$NHNamespace = $Prefix + "nh" + $Suffix
$servicebus = Get-AzureSBNamespace -Name $SBNamespace -ErrorAction Stop -Verbose
$notificationhub = Get-AzureSBNamespace -Name $NHNamespace -ErrorAction Stop -Verbose
$servicebusconnstr = $servicebus.ConnectionString
$notificationhubconnstr = $notificationhub.ConnectionString
```

警报通知云服务同时使用了 DeviceM 和 ProfileM 微服务以及生物识别遥测 API。该服务使用 ConfigM 微服务在运行时查找这些端点的位置。因此，该服务所需的一条信息是先前在此流程中预配和部署的 ConfigM 公共 API 的 URL。这段代码准备了 URL 格式，以便将其作为设置添加到配置文件中。

```
$ConfigPublicAPI = $Prefix + "ConfigPublicAPI" + $Suffix
$configurl = "https://" + $ConfigPublicAPI + ".azurewebsites.net/config"
```

提供了一个名为 `UpdateCSCFG` 的控制台应用程序，用于更新云服务配置文件中的设置。

```
### 配置文件的路径
$AlarmConfig = $Repo + "\Automation\Deploy\Packages\BiometricAlarmsWorker\ServiceConfiguration.Cloud.cscfg"

### 更新存储连接字符串设置
Update-CSCFG $repo $AlarmConfig "Azure.Storage.ConnectionString" $storageconnstr
```

为简洁起见，其余配置文件更新已省略。配置文件更新后，即可部署云服务。该脚本会检查是否存在现有部署。如果未找到部署，则调用 `New-AzureDeployment` cmdlet；否则，调用 `Set-AzureDeployment` cmdlet。请注意 `–Slot` 参数的使用。你可以指定 `Production` 或 `Staging`，然后在适当的时候（即，从暂存到生产，以及从生产到暂存）手动或通过脚本交换部署。默认情况下，脚本将部署到生产环境，但你可以修改这些脚本以提供暂存和生产支持（如果需要）。

```
$BiometricsAlarmPackage = $Repo + "\Automation\Deploy\Packages\BiometricAlarmsWorker\AlarmsWorker.cspkg"

### 部署警报工作者云服务
$deployment = Get-AzureDeployment -ServiceName $AlarmServiceName -Slot Production -ErrorAction silentlycontinue

if ($deployment.Name -eq $null)
{
    New-AzureDeployment -ServiceName $AlarmServiceName -Slot Production -Package $BiometricsAlarmPackage -Configuration $BiometricsAlarmConfig -Label $AlarmServiceName
}
else
{
    Set-AzureDeployment -Upgrade $AlarmServiceName -Slot Production -Package $BiometricsAlarmPackage -Configuration $BiometricsAlarmConfig -Label $AlarmServiceName
}
```

#### 练习 7

在本练习中，你将部署生物识别微服务。

导航到 `microservices\biometrics\automation` 文件夹并键入以下命令：`> .\03-deploy-biometrics`

### 验证数据部署

你可以通过使用 Azure 预览门户查看 DocumentDb 数据库的内容来验证数据上传是否成功。

#### 练习 8

在本练习中，你将验证 DocumentDb 数据库集合的部署。

导航到你的 DocumentDb 实例，选择 `ConfigM` 数据库，然后选择清单集合。点击文档资源管理器（见图 5-21）。

![A978-1-4842-1275-2_5_Fig21_HTML.jpg](img/A978-1-4842-1275-2_5_Fig21_HTML.jpg)

**图 5-21.** DocumentDb 文档资源管理器

点击列表中的一个文档。你将看到所选文档的 JSON 显示内容（见图 5-22）。

![A978-1-4842-1275-2_5_Fig22_HTML.jpg](img/A978-1-4842-1275-2_5_Fig22_HTML.jpg)

**图 5-22.** 使用 Azure 门户测试数据部署

对其他数据库（`DeviceM`、`ProfileM` 和 `RefM`）重复这些步骤。

### 验证微服务部署

验证过程的下一步是测试微服务 API 的功能。

#### 练习 9

在本练习中，你将验证每个微服务是否正常运行并从 DocumentDb 返回数据。

要验证微服务的部署，请导航到一个 API 站点，例如 `RefM 公共 API`。你将看到的第一个页面将是该服务的默认主页。它提供了一个简单的概览（见图 5-23）。

![A978-1-4842-1275-2_5_Fig23_HTML.jpg](img/A978-1-4842-1275-2_5_Fig23_HTML.jpg)

**图 5-23.** 已部署站点的默认页面

点击 API 菜单选项。你将看到 ASP.NET Web API 解决方案生成的 API 文档（见图 5-24）。

![A978-1-4842-1275-2_5_Fig24_HTML.jpg](img/A978-1-4842-1275-2_5_Fig24_HTML.jpg)

**图 5-24.** ASP.NET Web API 自动文档

你可以通过使用浏览器输入带有适当参数的路由来测试对 `RefM` 微服务的调用。另一种方法是使用像 Postman 这样的工具。Postman 在 API 开发和调试中是一个非常实用的工具。你提供要调用的 REST API 的 URL，如有必要输入任何必要的标头值，然后点击发送。该工具将显示来自 API 的响应，成功则显示 JSON，否则显示遇到的错误。图 5-25 展示了对 `RefM 公共 API` 的调用，该调用返回了美国的 50 个州列表。

![A978-1-4842-1275-2_5_Fig25_HTML.jpg](img/A978-1-4842-1275-2_5_Fig25_HTML.jpg)

**图 5-25.** 使用 Postman 的 RefM 公共 API 测试结果（`http://[prefix]refpublicapi[suffix]/ref/entities/domain/States`）

> **注意：** 你可以通过访问 [www.getpostman.com/](http://www.getpostman.com/) 来安装 Postman。

以下是一些可用于验证微服务部署的额外端点列表：

* `http://[prefix]configadminapi[suffix].azurewebsites.net/config/manifests` - 返回所有清单的列表
* `http://[prefix]configpublicapi[suffix].azurewebsites.net/config/manifests/name/DeviceM` - 返回 DeviceM 清单
* `http://[prefix]deviceadminapi[suffix].azurewebsites.net/device/registrations` - 返回所有设备注册信息
* `http://[prefix]devicepublicapi[suffix].azurewebsites.net/device/registrations/model/BIOMAX-HOME` - 返回 BioMax Home 单元的所有设备注册信息
* `http://[prefix]profileadminapi[suffix].azurewebsites.net/profile/users` - 返回所有用户配置文件的列表
* `http://[prefix]profilepublicapi[suffix].azurewebsites.net/profile/users/state/MA` - 返回马萨诸塞州的用户配置文件列表

> **注意：** 前缀和后缀是你提供给预配和部署脚本的参数。



### 验证生物识别微服务

为了验证生物识别微服务（由事件中心、流分析、SQL 数据库、警报通知和数据可视化服务组成），在最终确定参考实现的配置之前，需要完成一些初步步骤。

-   使用 `ConfigM Console` 更新微服务 API 的位置以提供运行时发现。
-   启动流分析作业。
-   使用 `BioMax Simulator` 模拟 BioMax 设备向事件中心触发事件。
-   使用 SQL Management Studio 或等效的数据库查询工具连接到 SQL 数据库，以验证数据是否正在流入生物识别数据库。

#### 练习 10

`ConfigM` 微服务提供了一个管理控制台，用于创建和修改记录环境中运行服务的清单。

导航到 `microservices\config\consoles` 目录，并在 Visual Studio 中打开 `ConfigMConsole` 解决方案。启动应用程序。ConfigM 管理控制台是一个 WPF 应用程序，它会列出当前在 `ConfigM` 数据库中定义的清单（见图 5-26）。

![A978-1-4842-1275-2_5_Fig26_HTML.jpg](img/A978-1-4842-1275-2_5_Fig26_HTML.jpg)

图 5-26. ConfigM 管理控制台

微服务 `ConfigM`、`DeviceM`、`ProfileM` 和 `RefM` 有两个需要更新的属性：`PublicAPI` 和 `AdminAPI`。使用配置过程生成的新 URL，更新 `ConfigM`、`DeviceM`、`ProfileM` 和 `RefM` 清单中的 `PublicAPI` 和 `AdminAPI` 属性。注意：你可以通过 Azure 门户找到这些 URL。浏览 Web 应用并选择一个 Web 应用以查看其详细信息边栏（见图 5-27）。该 API 列在“概要”部分下。

![A978-1-4842-1275-2_5_Fig27_HTML.jpg](img/A978-1-4842-1275-2_5_Fig27_HTML.jpg)

图 5-27. Web 应用边栏

使用 `ConfigM` 控制台更新 `Biometrics` 清单中的 `PublicAPI` 属性。

导航到 Azure 经典门户并启动 `biometrics-store` 流分析作业（见图 5-28）。

![A978-1-4842-1275-2_5_Fig28_HTML.jpg](img/A978-1-4842-1275-2_5_Fig28_HTML.jpg)

图 5-28. 启动流分析作业

为了测试 Home Biomedical 应用程序的端到端物联网功能，你需要生成示例设备事件。

导航到 `6\biometrics\simulator` 目录，并在 Visual Studio 中打开 `BioMaxSimultor` 解决方案。启动控制台应用程序，然后按 Enter 键开始生成设备事件的过程（见图 5-29）。

![A978-1-4842-1275-2_5_Fig29_HTML.jpg](img/A978-1-4842-1275-2_5_Fig29_HTML.jpg)

图 5-29. BioMax 事件模拟器控制台

使用 SQL Management Studio 或等效工具连接到 SQL 数据库，并在 `BiometricsDb` 数据库中执行 `select * from biometrics` 查询。注意：你可以从 Azure 门户获取 SQL 数据库的连接字符串信息（见图 5-30）。

![A978-1-4842-1275-2_5_Fig30_HTML.jpg](img/A978-1-4842-1275-2_5_Fig30_HTML.jpg)

图 5-30. SQL 数据库连接字符串

注意：`BiometricsDb` 数据库的用户名和密码为：  
用户名：`BioMaxUser001`  
密码：`BioMaxPass001`

使用 SQL Management Studio，你可以连接到 SQL 数据库实例，并在 `Biometrics` 表上设置 `select * from biometrics` 查询（见图 5-31）。

![A978-1-4842-1275-2_5_Fig31_HTML.jpg](img/A978-1-4842-1275-2_5_Fig31_HTML.jpg)

图 5-31. 事件流入 SQL 数据库

你应该会看到数据流入 `biometrics` 表。每次运行查询时，都应该显示表中的行数在增加。部署现已验证。你可以停止 `BioMax Simulator` 控制台应用程序。

注意：有关事件中心、流分析、数据可视化和警报通知的更多详细信息，请参阅第 7 章。

## 总结

在本章中，你了解了自动化配置 Azure 资源、构建软件资产以及将这些软件资产部署到 Azure 的过程。你研究了如何使用 PowerShell 和 C# 的组合来实现这种自动化。你通过验证部署完成了整个过程。你用来了解自动化过程的步骤本身也可以实现自动化。这留给读者作为练习。

自动化是持续交付的核心原则。通过自动化，你可以消除手动流程、减少错误和风险，并增强对发布质量的信心。你还能够提供一个一致、可重复且能够高速执行的过程。构建在 Azure 上并利用微服务架构的 SaaS 解决方案可以利用 Azure 的自动化功能来实现持续交付。

## 微服务参考实现

现在，Home Biomedical 参考实现已经过配置、构建和部署，你可以更深入地了解各个自定义微服务的实现方式。为了提供该解决方案的一些背景信息，让我们回顾一下该产品的背景故事。

## 产品

Home Biomedical 是 LooksFamiliar, Inc. 的全资子公司，在商业级化学和血液生物特征测量设备领域处于领先地位。Home Biomedical 正在为家庭医疗保健市场创造一款新产品，该产品将血糖、心率、体温和血氧传感器集成在一个美观且用户友好的封装中。这款新产品将成为其 BioMax 产品线的一部分，并被称为 BioMax-Home 版。

### 史诗故事

BioMax-Home 设备将由正在接受医生护理并参与新药试验的个人使用。这些设备将进行配置并分配给每个个人。初步试验将使用 300 台 BioMax 设备。参与者将分布在波士顿、纽约和芝加哥。配置过程将通过每个参与者的 ID 将设备分配给他们，并记录他们的地理位置。

该设备将连接云端，允许医生和护理人员在患者/参与者在家时对其进行实时监控。这些设备将使用生物识别传感器每秒多次读取血糖、血氧、体温和心率数据，并通过参与者的家庭无线网络将数据发送到 BioMax-Home 云应用程序。生物识别数据将被暂存以用于实时数据可视化、存档存储，并进行告警分析，告警将被记录并触发实时警报发送到医生的移动设备。实时数据可视化将能够映射设备位置，并提供个人和汇总读数。


### 业务能力

通过这个史诗故事，产品团队能够识别出构建最小可行产品（MVP）所需的业务能力，并在一组参与药品试验的患者中进行测试（见图 6-1）：

![A978-1-4842-1275-2_6_Fig1_HTML.jpg](img/A978-1-4842-1275-2_6_Fig1_HTML.jpg)

图 6-1. 家庭生物医学微服务架构

- **设备管理**：定义设备、其序列号、SKU 和固件版本，并捕获其分配到的患者或参与者的 `id` 的能力。
- **档案管理**：捕获患者/参与者档案的能力，包括姓名、地址、电子邮件、电话和社交网络关联信息。
- **遥测数据摄取、转换和路由**：摄取包含传感器地理定位读数的设备消息，在需要时执行数据转换，并路由到各种存储介质以供下游处理的能力。
- **实时数据可视化**：以可视化形式投影设备实时传输数据的能力。

### 技术能力

为了支持为每项业务能力所确定的特性，产品团队使用领域驱动设计来识别领域的限界上下文，从而确定支持 MVP 所需的技术能力。

- 设备管理服务
- 用户档案管理服务
- 遥测数据摄取和存储服务
- 数据可视化服务

除了这些业务领域服务之外，还识别出了一组横切关注点：

- 可发现性和配置
- 参考数据
- 身份验证和授权

### Azure 资源

最后，团队将这些服务映射到 Azure 平台资源。在某些情况下，整个技术能力由 Azure 提供；在其他情况下，所需的部分能力由平台提供。其余能力将进行自定义构建。

- Event Hub：遥测数据摄取
- Stream Analytics：遥测数据转换和路由
- Notification Hub：实时告警
- Blob Storage：遥测数据归档
- SQL Database：遥测数据暂存
- DocumentDb：微服务模型存储
- Redis Cache：内存缓存
- Web Sites：自定义 REST API 和数据可视化门户的容器
- Cloud Services：用于检测和通知的自定义辅助角色的容器

### 自定义微服务

还识别出了一组微服务能力：

- 设备管理
- 档案管理
- 可发现性和配置
- 参考数据

**注意**  
解决方案的物联网（IoT）组件将在第 7 章中详细讲解，特别是 Event Hub、Notification Hub 和 Stream Analytics。

## 微服务参考实现

每个微服务都使用在第 3 章中介绍的相同逻辑架构。你将通过 ConfigM 微服务的代码审查来回顾该架构模式的应用（见图 6-2）。

![A978-1-4842-1275-2_6_Fig2_HTML.jpg](img/A978-1-4842-1275-2_6_Fig2_HTML.jpg)

图 6-2. 微服务逻辑架构

对 ConfigM 微服务实现的审查提供了一个模式，参考实现中的所有微服务都基于该模式。一旦理解了 ConfigM 是如何实现的，你就能理解所有微服务。

### 一个微服务，两个 API

设计微服务的第一步之一是定义端点或 API。在为微服务定义 API 时，你会发现一些希望对外公开供公众使用的端点。你还会发现一些需要但不希望公开的端点；这些通常是管理操作。你可以选择将它们保持私有，或者仅提供给某类特定应用程序。

参考数据是一个很好的例子。参考数据，例如州列表、国家代码或语言代码，是只读数据。你不会希望任何应用程序都能修改这些数据并破坏查找列表。用于参考数据的公共 API 可以为这些查找列表提供只读访问。私有 API 则提供维护操作，例如创建、更新和删除。因此，为参考数据定义 API 的最终结果产生了两个不同的 API：一个用于公共消费且是只读的，另一个用于管理消费并提供完整的 CRUD 操作集。这两个 API 共同定义了微服务的完整可编程接口，并共享相同的数据模型和存储库。不过，它们是独立部署的，以允许不同的扩展配置文件和安全关注点。

你可能还决定要为公共和管理 API 提供客户端 SDK，以及监控仪表板和管理控制台。换句话说，一个微服务不仅仅是一个 REST API；它是一个软件产品，因此可能会提供多个 API、控制台、实用工具等，以交付构成其领域的完整能力集。

**注意**  
在参考实现中，术语`public API`和`admin API`用于区分这两种 API 类型。两个 API 的源代码在 Git 仓库的文件夹结构中并列放置，并且在构建和自动化脚本中使用一致的命名标准以提供连续性。

### 通用组件

与任何开发工作一样，总会有一些所有组件共享的通用代码。你的参考实现也不例外，它提供了两个通用库：

- **Wire**：REST 调用，以及利用 `Newtonsoft.JSON` 的 XML 和 JSON 序列化辅助类
- **Store**：DocumentDb、Redis Cache 和 Service Bus 辅助类

#### Wire

Wire 程序集是一个实用工具类库，提供用于进行 REST 调用以及管理 JSON 和 XML 序列化与反序列化的类。

##### ModelManager

`ModelManager` 类是一个静态类，为 JSON 和 XML 都提供了泛型类型化的序列化和反序列化方法。它使用 Newtonsoft 的 JSON.Net 进行 JSON 序列化，并使用 .Net 框架进行 XML 序列化。`ModelManager` 类的方法如下：

```
// 将 JSON 转换为类型 T
public static T JsonToModel<T>(string objString)

// 将类型 T 转换为 JSON
public static string ModelToJson<T>(T obj)

// 将 XML 转换为类型 T
public static T XmlToModel<T>(string objString)

// 将类型 T 转换为 XML
public static string ModelToXml<T>(T obj)
```

##### Rest

`Rest` 类是一个静态类，提供 `Get`、`Put`、`Post` 和 `Delete` 方法，这些方法接收一个 URL，并在适当情况下接收一个负载。

`ModelManager` 和 `Rest` 类的一个典型用途是准备并执行一个 REST 调用，然后处理返回的 JSON 负载。

```
// 设置调用以按 id 检索客户
var uri = new Uri("https://api.myapi.com/customers/id/12345");

// 执行 GET 调用
var json = Rest.Get(uri);

// 将 JSON 负载转换为客户类型
var customer = ModelManager.JsonToModel<Customer>(json);
```

**注意**  
要查看 `ModelManager` 和 `Rest` 类的实现，请参考 Wire 解决方案，位于

`microservices\common\wire\wire.sln`。

#### Store

Store 程序集提供一组接口和类，用于使用 DocumentDb、Redis Cache 和 Service Bus 队列持久化 JSON 模型。对于每种存储类型，都有一个接口和实现类，还有一个 `Persist` 接口和实现，它将 DocumentDb 和 Redis Cache 结合起来以提供优化的持久化。



### 优化的持久化

优化持久化并非总是必要的，但当有必要时，添加缓存可以显著提升性能。`Persist` 实现中提供了一个简单的例子，通过结合 `Dbase` 类利用缓存来优化以下操作：

-   **插入操作**：通过将结果同时存储到数据库和缓存中进行优化。
-   **查询操作**：通过优先从缓存中查找，若未找到则从数据库查询，随后再插入到缓存中进行优化。
-   **更新操作**：通过先删除缓存，再更新数据库，最后插入到缓存中进行优化。
-   **删除操作**：从缓存和数据库中同时删除。

### 接口

以下是相关接口：

-   `IQueue`：通过存储转发队列发送和接收消息的接口

```
public interface IQueue
{
    // 连接到队列
    void Connect(string queueName);
    // 从队列读取消息
    string Read();
    // 向队列写入消息
    void Write(string message);
}
```

-   `ICache`：定义内存缓存操作的接口

```
public interface ICache
{
    // 连接到缓存
    void Connect();
    // 插入到缓存
    void Insert(string key, string value, int ttl);
    // 检查项目是否存在于缓存中
    bool Exists(string key);
    // 更新缓存中的项目
    void Update(string key, string value, int ttl);
    // 从缓存中获取项目
    string Select(string key);
    // 从缓存中删除项目
    void Delete(string key);
    // 清空缓存
    void Clear();
}
```

-   `IDbase`：定义 NoSQL 存储操作的接口

```
public interface IDbase
{
    // 连接到数据库
    void Connect(string databaseId, string collectionId);
    // 从数据库中选择所有类型 T 的数据
    List<T> SelectAll<T>();
    // 使用查询语句选择类型 T 的数据
    List<T> SelectByQuery<T>(string query);
    // 使用模型 ID 选择类型 T 的数据
    List<T> SelectByModelId<T>(string modelid);
    // 使用数据库 ID 选择类型 T 的数据
    T SelectById<T>(string id);
    // 按名称选择类型 T 的数据
    T SelectByName<T>(string name);
    // 插入类型 T 的数据
    void Insert<T>(T model);
    // 更新类型 T 的数据
    void Update<T>(T model);
    // 从数据库中删除指定键的项目
    void Delete(string key);
}
```

-   `IPersist`：用于优化持久化存储操作的接口

```
public interface IPersist : IDbase
{
    // 用于缓存列表
    void InsertCache<T>(T model);
}
```

### 实现

以下部分提供了使用 `Queue`、`Cache`、`Dbase` 和 `Persist` 类的示例。

#### Queue

`Queue` 类封装了对服务总线队列的读写调用。要使用 `Queue` 类，你的服务总线连接字符串必须存在于客户端应用程序的 `app.config` 或 `web.config` 文件中。

```
<appSettings>
    <add key="Microsoft.ServiceBus.ConnectionString" value="Endpoint=sb://[your-namespace].servicebus.windows.net;SharedAccessKeyName=[shared-policy-name];SharedAccessKey=[your-secret]" />
</appSettings>
```

`Queue` 类可用于在解决方案组件之间提供松耦合的消息传递。以下是使用 `Queue` 类的示例：

```
using LooksFamiliar.Microservices.Common.Wire;
using LooksFamiliar.Microservices.Common.Store;

// 创建一个队列
IQueue queue = new Queue();

// 连接到一个名为 "log" 的队列
queue.Connect("log");

// 创建一条要发送的消息 —— 注意消息类的定义已隐含
message = new Message
{
    subject = "日志消息",
    body = "客户注册完成"
};

// 将消息转换为 JSON
var json = ModelManager.ModelToJson<Message>(message);

// 将消息写入队列
queue.Write(json);
```

#### Cache

`Cache` 类实现了对 Redis 缓存中序列化对象模型的插入、更新和删除操作。以下示例展示了如何使用 `Cache` 类在 Redis 缓存中存储一个对象。请注意，`Customer` 类同时具有唯一的 id 和缓存生存时间（`cachettl`）属性。缓存生存时间告知 Redis 该对象在内存中保持可用的时间。

```
using LooksFamiliar.Microservices.Common.Wire;
using LooksFamiliar.Microservices.Common.Store;

public class Customer
{
    public Customer()
    {
        id = Guid.NewGuid().ToString();
        cachettl = 5;
    }

    public string id { get; set; }
    public int cachettl { get; set; }
    public string firstname { get; set; }
    public string lastname { get; set; }
}

void InsertCustomerIntoCache(string redisuri, Customer customer)
{
    // 创建缓存并连接
    ICache cache = new Cache(redisuri);
    cache.Connect();

    // 将对象转换为 json
    var json = ModelManager.ModelToJson<Customer>(customer);

    // 客户对象将在内存中缓存 5 分钟
    cache.Insert(customer.id, json, customer.cachettl);
}
```

与此相反的操作是通过唯一 id 在缓存中查找 `Customer`。如果找到，Redis 返回该对象的 JSON；如果未找到，Redis 返回 null。以下是从缓存中检索 `Customer` 对象的示例：

```
Customer SelectCustomerFromCache(string redisuri, string id)
{
    // 创建并连接到缓存
    ICache cache = new Cache(redisuri);
    cache.Connect();

    // 在缓存中查找对象
    var json = cache.Select(id);

    // 如果找到则返回对象，否则返回 null
    return json == null ? null : ModelManager.JsonToModel<Customer>(json);
}
```

#### Dbase

`Dbase` 类实现了 `IDbase` 接口，使用 DocumentDb 对 JSON 序列化的对象模型提供插入、更新、删除和查询操作。为了在数据库中唯一标识你的文档，建议你向对象模型添加一个唯一标识符。结合缓存生存时间，你便拥有了必要的元数据来管理 DocumentDb 和 Redis Cache 中唯一对象的存储和检索。

以下是使用 `Dbase` 类在 DocumentDb 中存储 `Customer` 对象的示例：

```
void InsertCustomer(string docdburi, string docdbkey, Customer customer)
{
    IDbase dbase = new Dbase(docdburi, docdbkey);
    dbase.Connect("MyDatabase", "MyCollection");
    dbase.Insert<Customer>(customer);
}
```

以下是通过 id 查找 `Customer` 的示例：

```
Customer SelectCustomer(string docdburi, string docdbkey, string id)
{
    IDbase dbase = new Dbase(docdburi, docdbkey);
    dbase.Connect("MyDatabase", "MyCollection");
    return dbase.SelectById<Customer>(id);
}
```



