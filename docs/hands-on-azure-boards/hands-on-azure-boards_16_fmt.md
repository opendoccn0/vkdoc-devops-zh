# 9. 使用 REST API 和 CLI

- 课程 9-1. 理解 REST API 组件
  - 请求 URI
  - HTTP 请求消息头字段
  - HTTP 请求消息体
  - HTTP 响应消息头字段
  - HTTP 响应消息体字段
- 课程 9-2. 在浏览器中使用 REST API
- 课程 9-3. 结合 PowerShell 使用 REST API
  - 授权
  - 调用 REST API
  - 执行脚本
  - WIQL
- 课程 9-4. 使用 REST API 创建工作项
- 课程 9-5. Azure DevOps CLI 入门
  - 显示工作项
  - 更新工作项
- 总结

Azure DevOps 附带了一些表述性状态转移 (REST) API，这些 API 是支持 HTTP 操作的服务端点。Azure DevOps 中的这些 HTTP 方法允许你创建、检索、更新和删除 Azure DevOps 中的资源。REST API 可用于为 Azure DevOps 开发扩展，或将各种第三方应用程序与 Azure DevOps 集成。你可能正在使用诸如 ServiceNow 之类的应用程序来管理工单，如果你希望将 ServiceNow 和 Azure DevOps 集成起来，可以利用 REST API 的功能。用于 ServiceNow 的 Azure Pipelines 应用程序 ( [`https://store.servicenow.com/sn_appstore_store.do#!/store/application/fa788cb5dbb5630040669c27db961940`](https://store.servicenow.com/sn_appstore_store.do%2523%2521/store/application/fa788cb5dbb5630040669c27db961940) ) 就是使用 REST API 进行集成的一个很好的例子。Visual Studio Marketplace 中许多可用于 Azure DevOps 的扩展也使用 REST API 功能来扩展和增强 Azure DevOps 的特性。

例如，有一个可用的 Azure 命令行界面 (CLI) 扩展，它提供了对 Azure DevOps 的命令行访问。你可以在 Windows、macOS 和 Linux 上使用 Azure DevOps 命令行形式。Azure DevOps CLI 允许你通过命令在 Azure DevOps 上执行各种任务，而无需担心 GUI 流程。CLI 是一种与 Azure DevOps 交互的更快、更灵活的方式。

在本章中，让我们进一步了解 Azure DevOps REST API 和 CLI，并通过实践课程探索如何使用它们。

## 课程 9-1. 理解 REST API 组件

REST API 的请求/响应对中有几个组成部分。在本课中，我们来看看这些组成部分。

### 请求 URI

Azure DevOps REST API 的请求 URI 可以标识如下：

```
VERB https://{instance}[/{team-project}]/_apis[/{area}]/{resource}?api-version={version}
```

**动词 (Verb)**：这是一个 HTTP `GET`、`POST`、`HEAD`、`PUT` 或 `PATCH` 方法，并且是必需的 HTTP 方法。

**实例 (Instance)**：这是 Azure DevOps Services 组织或 TFS/Azure DevOps Server 集合。

- 对于 Azure DevOps Services，这将是 `dev.azure.com/{OrganizationName}`。

- 对于 Azure DevOps Server/TFS，这将是 `{server:port}/tfs/{CollectionName}`。

**资源路径 (Resource path)**：这是指向 Azure DevOps 资源的路径，格式为 `_apis/{area}/{resource}`，例如 `_apis/wit/workitems`。

**API 版本 (API version)**：这是要使用的 REST API 版本。根据你使用的 Azure DevOps Services 或 Azure DevOps Server 版本，应在调用 REST API 时指定 REST API 版本。示例如下：

- `api-version=5.0`

- `api-version=5.1-preview.3`

### HTTP 请求消息头字段

消息头字段将包括 HTTP 动词（必需）和 HTTP 方法的授权头详细信息。

### HTTP 请求消息体

这个可选组件是 HTTP `POST` 和 `PUT` 方法支持 HTTP 操作所必需的。例如，要创建工作项，你必须在请求体中将工作项的详细信息传递给该工作项。此外，某些服务要求你定义多用途互联网邮件扩展 (MIME) 类型，例如 `application/json`。

### HTTP 响应消息头字段

在 REST API 调用之后，将返回 HTTP 响应状态码。响应码 `2xx` 表示成功状态，而 `4xx` 和 `5xx` 表示错误响应。除了通用响应码之外，还可以根据 API 文档中的指定返回特定于服务的响应码。可以包含额外的响应头字段来支持响应，例如 `content-type`。

### HTTP 响应消息体字段

在诸如 `GET` 请求返回数据的情况下，响应对象可以在 HTTP 响应体中返回。通常，返回的对象将是 JSON 或 XML 数据，其类型将在响应头字段的 `content-type` 字段中指明。

在本课中，你了解了 REST API 调用中的组成部分，从而加深了对 REST API 调用的理解。这些信息将对本章后续课程有用。

## 第 9-2 课：从浏览器使用 REST API

调用 REST API GET 请求最简单的方式是通过浏览器实例。在本课中，我们将探讨如何使用 Chrome 浏览器从 Azure DevOps REST API 检索信息。

**先决条件**：你需要拥有一个包含项目和工作项的 Azure DevOps 组织。

使用以下 URI 调用 Azure DevOps REST API 以获取可用工作项列表。将 `{organization}` 替换为你的 Azure DevOps 组织名称。将 `{project}` 替换为你的团队项目名称。将 `{ids}` 替换为你想要检索的团队项目工作项 ID（以逗号分隔）。

```
https://dev.azure.com/{organization}/{project}/_apis/wit/workitems?ids={ids}&api-version=5.0
```

以下是一个示例：

```
https://dev.azure.com/sldevop/TheDarkKnight/_apis/wit/workitems?ids=52,56,57&api-version=5.0
```

启动 Chrome 浏览器，将 REST API URI 复制到地址栏，然后按 Enter 键调用 REST API GET 请求。出现提示后，使用你的凭据登录 Azure DevOps 组织。你应该能够看到指定工作项的数据以 JSON 格式检索到浏览器中。见图 9-1。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig1_HTML.jpg](img/482372_1_En_9_Fig1_HTML.jpg)

图 9-1 – 在浏览器中使用 REST API 列出工作项

为了增强 Chrome 浏览器中返回 JSON 内容的视图，你可以添加一个扩展，例如 JSON 格式化工具或 JSON 查看器。将扩展添加到浏览器后，你将看到 Azure DevOps REST API 返回的 JSON 的格式化视图。见图 9-2。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig2_HTML.jpg](img/482372_1_En_9_Fig2_HTML.jpg)

图 9-2 – REST API 调用后的格式化 JSON

你可以向 Azure DevOps 中的 REST API 调用传递几个附加参数。让我们来看看一些有用的参数，你可以将它们与 REST API 调用一起使用，以获取工作项列表。

- **fields**：这允许你指定要检索的工作项字段，以逗号分隔列表的形式提供。

  以下是一个示例：`https://dev.azure.com/sldevop/TheDarkKnight/_apis/wit/workitems/6?fields=system.title,system.id&api-version=5.0`

- **asof**：你可以定义检索工作项的日期和时间。这对于检索截至给定日期的工作项详细信息很有用，而不是检索给定工作项的最新状态。

- `$expand`：这允许你定义所检索工作项详细信息的范围。

在本课中，你学习了如何从浏览器调用 Azure DevOps REST API 来执行 GET 请求。在浏览器中使用 REST API 有助于快速理解检索到的数据内容，并在你将其用于正在实现的应用、扩展或程序之前测试 REST API 调用。

## 第 9-3 课：使用 PowerShell 调用 REST API

你可以通过多种方式使用 PowerShell 轻松地与 Azure DevOps REST API 交互。例如，你可能希望在 CI/CD 流水线中执行某些活动，以从 Azure DevOps 检索和更新数据。（CI/CD 流水线将在本系列的另一本书中讨论。）你甚至可以在使用 REST API 的同时，使用 PowerShell 为 CI/CD 流水线创建扩展和额外任务。让我们来看看如何开始使用 PowerShell 调用 Azure DevOps REST API。

### 授权

当从 PowerShell 调用 REST API 时，你需要提供标头信息来授权请求。为此，你可以按照第 8-8 课所述创建一个个人访问令牌。PAT 的作用域可以设置为工作项读/写，因为在本课和下一课中，你将使用 REST API 调用来读取和更新工作项。见图 9-3。将 PAT 保存在安全位置的文件中，以供本课使用。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig3_HTML.jpg](img/482372_1_En_9_Fig3_HTML.jpg)

图 9-3 – 工作项读/写 PAT

打开 PowerShell ISE 窗口并添加一个新脚本文件。在脚本文件中，添加以下代码段，以准备用于 Azure DevOps REST API 授权的标头：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[Parameter(Mandatory=$true)]
[string] $workitemIDs,
[string] $restAPIversion = '5.0'
)
$User=""
# Base64-encodes the Personal Access Token (PAT) appropriately
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
```

我们将在本章后面讨论除 `$token` 之外的其他参数。令牌与用户名（可以是空字符串）一起使用，以生成 Base64 编码的授权令牌。然后将其添加到一个名为 `$header` 的变量中，以便将其作为 REST API 调用的标头传递。

### 调用 REST API

添加以下两行代码来准备 URI 并调用 REST API。请注意，标头被传递给 `Invoke` REST 方法。

```powershell
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/wit/workitems?ids='+ $workitemIDs + '&api-version=' + $restAPIversion
$workItems = Invoke-RestMethod -Method Get -ContentType application/json -Uri $Uri -Headers $header
```

要获取的内容类型被定义为 `application/json`。让我们再添加几行代码来循环遍历检索到的工作项，如下所示：

```powershell
foreach($workitem in $workItems.value)
{
Write-Host ("Work item - Id:{0} Title: {1}" -f $workitem.id, $workitem.fields.'System.Title')
}
```

该代码将遍历每个工作项并打印每个工作项的 ID 和标题。

先前示例的完整代码如下：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[Parameter(Mandatory=$true)]
[string] $workitemIDs,
[string] $restAPIversion = '5.0'
)
$User=""
# Base64-encodes the Personal Access Token (PAT) appropriately
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/wit/workitems?ids='+ $workitemIDs + '&api-version=' + $restAPIversion
$workItems = Invoke-RestMethod -Method Get -ContentType application/json -Uri $Uri -Headers $header
foreach($workitem in $workItems.value)
{
Write-Host ("Work item - Id:{0} Title: {1}" -f $workitem.id, $workitem.fields.'System.Title')
}
```

### 执行脚本

保存脚本文件；你可以将 PowerShell ISE 的目录更改为脚本保存的文件夹。然后，要执行脚本，请使用以下语法：

```
.\GetWorkItems.ps1 -token 'pat 值' -collectionUri '集合 URI' -teamProjectName '团队项目名称' -workitemIDs '工作项 ID'
```

以下是一个示例：

```
.\GetWorkItems.ps1 -token 'h6gayknpatvalueml7qi74luna' -collectionUri 'https://dev.azure.com/sldevop' -teamProjectName 'TheDarkKnight' -workitemIDs '52,56,57'
```

当你执行脚本时，你将看到工作项被检索，并且 ID 和标题被打印出来。见图 9-4。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig4_HTML.jpg](img/482372_1_En_9_Fig4_HTML.jpg)

图 9-4 – 在 PowerShell 中使用 REST API 检索工作项

### WIQL

前面示例是一个简单的查询，用于通过 ID 检索工作项。也可以实现 REST API 调用，使用工作项查询语言（WIQL）来检索工作项。例如，以下代码传入一些 WIQL，检索并打印出符合查询条件的工作项 ID 以及每个工作项的 REST API URI：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[Parameter(Mandatory=$true)]
[string] $wiql,
[string] $restAPIversion = '5.0'
)
$User=""
### 对个人访问令牌（PAT）进行适当的 Base64 编码
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/wit/wiql?api-version=' + $restAPIversion
$requestBody = '{"query":"' + $wiql + '"}'
$workItems = Invoke-RestMethod -Method Post -ContentType application/json -Uri $Uri -Body $requestBody -Headers $header
foreach($workitem in $workItems.WorkItems)
{
Write-Host ("工作项 - ID:{0} 网址: {1}" -f $workitem.id, $workitem.url)
}
```

你可以将 WIQL 传递给脚本，并按如下方式执行：

```powershell
.\GetWorkItemswithWIQL.ps1 -token 'h6gayknpatvaluexbml7qi74luna' -collectionUri 'https://dev.azure.com/sldevop' -teamProjectName 'TheDarkKnight' -wiql 'Select [System.Id], [System.Title], [System.State] From WorkItems Where ([System.WorkItemType] = "Task" AND [State]  "Closed")'
```

执行后，脚本会打印每个工作项的 ID 和 URI。参见图 9-5。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig5_HTML.jpg](img/482372_1_En_9_Fig5_HTML.jpg)

**图 9-5** 使用 REST API 执行 WIQL

在本课中，我们完成了使用 PowerShell 授权并调用 Azure DevOps REST API GET 请求所需的步骤。你可以运用这些知识创建自定义脚本，通过 Azure DevOps 的 REST API 查询工作项来生成报告。你可以通过 REST API 文档了解其他 REST API 选项，文档地址为 [`https://docs.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-5.0`](https://docs.microsoft.com/en-us/rest/api/azure/devops/%253Fview%253Dazure-devops-rest-5.0)。

## 第 9-4 课：使用 REST API 创建工作项

我们在本章的前几课中讨论了如何使用 REST API 检索工作项，现在我们来看看如何使用 REST API 创建一个新的工作项。

**前提条件**：你需要完成本章的前几课，并且充分理解如何使用 PowerShell 调用 REST API。

打开 PowerShell ISE 并创建一个新脚本。使用以下代码作为使用 REST API 创建工作项的示例代码：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[Parameter(Mandatory=$true)]
[string] $workitemType,
[Parameter(Mandatory=$true)]
[string] $workitemTitle,
[string] $restAPIversion = '5.0'
)
$User=""
### 对个人访问令牌（PAT）进行适当的 Base64 编码
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/wit/workitems/$' + $workitemType + '?api-version=' + $restAPIversion
$requestBody = '[{
"op": "add",
"path": "/fields/System.Title",
"from": null,
"value": "' + $workitemTitle + '"
}]'
$workItemCreated = Invoke-RestMethod -Method Post -ContentType application/json-patch+json -Uri $Uri -Body $requestBody -Headers $header
Write-Host $workItemCreated
```

请注意，REST API URI 被设置为使用给定工作项类型名称的参数值。参数 `$workitemType` 应提供准确的工作项类型名称。例如，用户故事、Bug、产品待办项和任务是几种有效的工作项类型。前面代码中的请求体使用了提供的工作项标题作为参数。REST 方法调用的另一个变化是内容类型被设置为 `application/json-patch+json`。

你可以使用以下语法调用前面的脚本来创建一个新的工作项：

```powershell
.\CreateWorkItem.ps1 -token 'h6gayknpatvalueluna' -collectionUri 'https://dev.azure.com/sldevop' -teamProjectName 'TheDarkKnight' -workitemType 'User Story' -workitemTitle 'created with api 01'
```

脚本执行后，团队项目中会创建一个新的工作项（在本例中是一个用户故事）。参见图 9-6。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig6_HTML.jpg](img/482372_1_En_9_Fig6_HTML.jpg)

**图 9-6** 使用 REST API 创建工作项

在本课中，你使用了 REST API 在 Azure DevOps 中创建新的工作项。你可以进一步实现使用 REST API 更新或删除工作项的功能，请按照以下文档中的说明操作：[`https://docs.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-5.0`](https://docs.microsoft.com/en-us/rest/api/azure/devops/%253Fview%253Dazure-devops-rest-5.0)。

## 第 9-5 课：Azure DevOps CLI 入门

Azure DevOps 的命令行界面允许你在 Azure DevOps 中执行各种任务，而无需处理 GUI 流程。使用 Azure DevOps CLI，你可以灵活快速地针对 Azure DevOps 执行命令。Azure DevOps CLI 是 Azure CLI 的一个扩展。在本课中，我们来看看让计算机准备好使用 Azure DevOps CLI 所需的步骤。

第一步，你必须确保系统安装了 Azure CLI 2.0.49 或更高版本。你可以打开一个 PowerShell 窗口并执行 `az --version` 来检查 Azure CLI 版本。参见图 9-7。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig7_HTML.jpg](img/482372_1_En_9_Fig7_HTML.jpg)

**图 9-7** 检查 Azure CLI 版本

如果计算机上没有安装 Azure CLI，请按照 [`https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest`](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli%253Fview%253Dazure-cli-latest) 中的说明进行安装。

要添加 Azure DevOps CLI 扩展，请在 PowerShell 中执行以下命令：

```powershell
az extension add --name azure-devops
```

现在执行 `az --version` 将显示该扩展已添加到你的计算机中。参见图 9-8。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig8_HTML.jpg](img/482372_1_En_9_Fig8_HTML.jpg)

**图 9-8** 已添加 Azure DevOps CLI 扩展

### 显示工作项

现在你已设置好 Azure DevOps CLI，让我们执行一个简单的命令来看看它是如何工作的。你需要登录到你的 Microsoft/组织帐户，该帐户连接到 Azure DevOps 组织，才能使用 CLI。你可以使用 `az login` 命令执行此操作。在提示时提供你的凭据并完成登录。然后在 PowerShell 窗口中，你可以执行以下命令来显示给定的工作项数据：

```powershell
az boards work-item show --id 工作项 ID --org azuredevops 组织
```

示例如下：

```powershell
az boards work-item show --id 60 --org https://dev.azure.com/sldevop
```

此命令会显示工作项的详细信息，如图 9-9 所示。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig9_HTML.jpg](img/482372_1_En_9_Fig9_HTML.jpg)

**图 9-9** 使用 Azure CLI 显示工作项

### 更新工作项

在 Azure CLI 中，你可以轻松更新工作项。我们来尝试使用以下命令语法编辑工作项的标题：

```
az boards work-item update --id workitemid --title "updated title" --org azuredevopsorganization
```

例如，你可以像这里所示更新用户故事的标题。请参见图 9-10。

![../images/482372_1_En_9_Chapter/482372_1_En_9_Fig10_HTML.jpg](img/482372_1_En_9_Fig10_HTML.jpg)

**图 9-10** 使用 Azure DevOps CLI 更新工作项标题

```
az boards work-item update --id 60 --title "title updated with CLI" --org https://dev.azure.com/sldevop
```

在本课中，我们讨论了如何开始使用 Azure DevOps CLI。你可以使用位于 [`docs.microsoft.com/en-us/cli/azure/ext/azure-devops/boards?view=azure-cli-latest`](https://docs.microsoft.com/en-us/cli/azure/ext/azure-devops/boards%3Fview%3Dazure-cli-latest) 的 Azure Boards 文档来识别各种可用的命令，并使用它们来查看和更新工作项、面板、区域、迭代等。

## 总结

在本章中，我们讨论了如何使用浏览器和 PowerShell 中的 REST API。此外，你还学习了如何使用 REST API 来检索和创建工作项。同时，我们介绍了 Azure DevOps CLI，并展示了如何开始使用它。我们演示了如何使用 CLI 来显示和更新工作项，并且你知道了在哪里可以找到 REST API 和 Azure DevOps CLI 的文档，以便进行更深入的探索。在与其他工具集成、开发扩展或对工作项或面板执行快速任务时，Azure DevOps 中的 REST API 和 CLI 都非常有用。

在下一章中，你将学习如何使用 Visual Studio Marketplace 中适用于 Azure DevOps 的扩展。你将探索几个有用的扩展，并了解如何实现 GitHub 和 Azure Boards 的集成。