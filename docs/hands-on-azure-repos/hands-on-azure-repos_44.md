# 12\. Azure Git 和 TFVC 仓库的 REST API

Azure DevOps 中的表述性状态转移（REST）API 是支持 HTTP 操作的服务端点。这些 API 允许你检索、创建和更新 Azure DevOps 中的资源，包括 Azure Git 和 TFVC 仓库。REST API 有助于开发 Azure DevOps 的扩展，并帮助将 Azure DevOps 与第三方工具集成。在 Visual Studio 市场（`https://marketplace.visualstudio.com/`）中有许多基于 REST API 开发的 Azure DevOps 扩展，它们可用于为 Azure DevOps 添加功能和增强特性。

在本章中，让我们看看如何使用 REST API 与 Azure Git 仓库和 TFVC 交互，这将使你能够基于版本控制数据构建有用的报告，并对版本控制执行操作以自动化任何所需操作。

## 第 12-1 课：在浏览器中使用仓库 REST API 检索数据

使用浏览器是访问 REST API 以在 Azure DevOps 中检索数据的最简单方法。让我们看几个在浏览器中对 Azure Git 仓库和 TFVC 仓库进行的简单 REST API 调用。

**先决条件**：你拥有 Azure DevOps 中的团队项目，并且具有包含代码的 Git 和 TFVC 仓库。

对于 Git 仓库，REST API GET URL 通常具有以下格式。此 GET 请求检索团队项目中的所有仓库。（我们在本系列的《Hands-on Azure Boards》一书中详细讨论了 REST API URL 组件。）

`https://dev.azure.com/{organization}/{project}/_apis/git/repositories?api-version=5.1`

首先使用浏览器登录你的 Azure DevOps 组织。然后使用正确的组织和团队项目名称执行上述 URL。见图 12-1。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig1_HTML.jpg](img/483399_1_En_12_Fig1_HTML.jpg)

**图 12-1** – 使用 REST API 获取所有仓库

你可以传递额外的 URL 参数，例如 `includeLinks`。你可以在 `https://docs.microsoft.com/en-us/rest/api/azure/devops/git/?view=azure-devops-rest-5.1` 找到关于 Git 仓库的文档。

与检索团队项目中的 Git 仓库类似，你可以使用 REST API 获取团队项目 TFVC 仓库中的所有变更集。

`https://dev.azure.com/{organization}/{project}/_apis/tfvc/changesets?api-version=5.1`

你应该使用 Azure DevOps 组织名称和团队项目名称来检索变更集信息。见图 12-2。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig2_HTML.jpg](img/483399_1_En_12_Fig2_HTML.jpg)

**图 12-2** – 使用 REST API 获取 TFVC 变更集

你可以参考 TFVC REST API 参考文档 `https://docs.microsoft.com/en-us/rest/api/azure/devops/tfvc/?view=azure-devops-rest-5.1` 来了解更多可用于 TFVC 的 REST API 方法。

在本课中，我们探讨了调用 Azure DevOps REST API 来检索 Azure Git 仓库和 TFVC 信息的最简单方法。

## 第 12-2 课：创建用于仓库 REST API 的 PAT

Azure DevOps 中的个人访问令牌（PAT）允许你对第三方应用程序、脚本或工具进行身份验证和授权，以访问 Azure DevOps REST API。我们在本系列的《Hands-on Azure Boards》一书中详细讨论了如何创建 PAT。在本课中，让我们创建一个 PAT，以允许访问 Azure Git 仓库和 TFVC。

在 Azure DevOps 中单击你的用户个人资料，然后在上下文菜单中单击“安全”。见图 12-3。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig3_HTML.jpg](img/483399_1_En_12_Fig3_HTML.jpg)

**图 12-3** – 用户安全设置

在“个人访问令牌”页面上，单击“新建令牌”。将打开一个侧边窗格；为范围选择“完整”和“状态”以创建新的 PAT。见图 12-4。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig4_HTML.jpg](img/483399_1_En_12_Fig4_HTML.jpg)

**图 12-4** – 为代码仓库创建 PAT

单击“创建”按钮后，将生成一个 PAT。请务必复制并保存到安全位置，因为一旦关闭侧边窗格，你将无法再次看到令牌值。见图 12-5。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig5_HTML.png](img/483399_1_En_12_Fig5_HTML.png)

**图 12-5** – 生成的 PAT

在本课中，我们创建并保存了一个 PAT，用于与 Azure Git 仓库和 TFVC 的 REST API 配合使用。

## 第 12-3 课：在 Postman 中使用仓库 REST API

Postman 是开发人员用于测试 REST API 等的流行工具。你可以从 `https://www.getpostman.com/downloads/` 下载免费版本。让我们看看如何使用 Postman 处理 Azure Git 仓库和 TFVC REST API。

**先决条件**：下载并安装 Postman。

打开 Postman。你可能需要登录或注册。打开 Postman 后，转到“授权”选项卡。选择“基本认证”。然后在密码字段中输入我们在第 12-2 课中生成的令牌。在用户名字段中输入任意文本。提供 TFVC 变更集和获取 REST API URL：`https://dev.azure.com/{organization}/{project}/_apis/tfvc/changesets?api-version=5.1`。然后单击“发送”。见图 12-6。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig6_HTML.jpg](img/483399_1_En_12_Fig6_HTML.jpg)

**图 12-6** – 使用 Postman 执行 REST API GET 请求

REST API 返回的值会显示在 Postman 应用中。见图 12-7。

![../images/483399_1_En_12_Chapter/483399_1_En_12_Fig7_HTML.jpg](img/483399_1_En_12_Fig7_HTML.jpg)

**图 12-7** – REST API 返回变更集

在本课中，我们探讨了如何设置 Postman 以使用 Azure TFVC 仓库的 REST API。同样，你也可以在 Postman 中调用 Azure Git 仓库的 REST API。



