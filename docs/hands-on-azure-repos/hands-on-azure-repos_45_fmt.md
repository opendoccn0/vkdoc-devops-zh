# 第 12-4 课：从 PowerShell 使用 Repo REST API

除了 Windows 平台外，PowerShell 现在已支持所有平台。PowerShell 可用于调用 Azure Git Repos 和 TFVC 的 REST API。我们来讨论调用 Azure Git Repos REST API 的步骤，以便您可以从 Azure Git Repos 检索数据，并使用相同的步骤通过 REST API 从 TFVC 存储库中获取数据。

**先决条件**：您拥有包含 Azure Git Repos 和 TFVC 存储库的团队项目。

作为调用 Azure DevOps 中 REST API 的第一步，您需要创建一个授权标头。以下代码可在 PowerShell 中用于创建授权标头：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[string] $restAPIversion = '5.1'
)
$User=""
# Base64-encodes the Personal Access Token (PAT) appropriately
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
```

代码中除了`$token`之外的其他参数将在本章后面讨论。令牌与用户名（可以是空字符串）一起使用来生成 Base64 编码的授权令牌。然后将其添加到一个名为`$header`的变量中，以便将其作为 REST API 调用的标头传递。

下一步，我们可以添加代码来调用 REST API，以检索团队项目中的所有 Azure Git Repos 存储库：

```powershell
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/git/repositories?api-version=' + $restAPIversion
$repositories = Invoke-RestMethod -Method Get -ContentType application/json -Uri $Uri -Headers $header
```

然后，我们可以遍历这些存储库，打印每个仓库的名称：

```powershell
foreach($repo in $repositories.value)
{
Write-Host ("Repository name: {0}" -f $repo.name)
}
```

完整的 PowerShell 代码如下：

```powershell
param(
[Parameter(Mandatory=$true)]
[string] $token,
[Parameter(Mandatory=$true)]
[string] $collectionUri,
[Parameter(Mandatory=$true)]
[string] $teamProjectName,
[string] $restAPIversion = '5.1'
)
$User=""
# Base64-encodes the Personal Access Token (PAT) appropriately
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $User,$token)));
$header = @{Authorization=("Basic {0}" -f $base64AuthInfo)};
$Uri = $collectionUri + '/' + $teamProjectName + '/_apis/git/repositories?api-version=' + $restAPIversion
$repositories = Invoke-RestMethod -Method Get -ContentType application/json -Uri $Uri -Headers $header
foreach($repo in $repositories.value)
{
Write-Host ("Repository name: {0}" -f $repo.name)
}
```

您可以使用以下语法调用此脚本并打印仓库名称。见图 12-8。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig8_HTML.jpg](img/483399_1_En_12_Fig8_HTML.jpg)

图 12-8

使用 PowerShell 从 REST API 检索存储库数据

```
.\GetAzureGitRepos.ps1 -token patvalue' -collectionUri 'https://dev.azure.com/orgname' -teamProjectName 'teamprojectname'
```

在本课中，我们讨论了如何使用 PowerShell 连接到 Azure Git Repos REST API 来检索数据。以同样的方式，您可以调用 TFVC REST API 来检索数据。

## 本章小结

在本章中，我们讨论了如何使用 Azure DevOps REST API 从 Azure Git Repos 和 TFVC 存储库中检索数据。你可以利用这些知识创建有用的报表，或使用 REST API 对存储库执行操作。

在本书中，我们讨论了如何使用存储库来支持 Azure DevOps 中的版本控制需求。我们了解了如何在团队项目中设置 TFVC 和 Azure Git Repos，以及创建分支、执行拉取请求和审查代码的选项。此外，我们还深入探讨了安全性、REST API、命令行选项以及 Azure DevOps 存储库中提供的许多其他功能，为您提供了全面的概述。

在本系列的下一本书《Azure Pipelines 动手实践》中，我们将详细讨论 Azure DevOps 的 CI/CD 功能。