# 将扩展与 Azure Boards 结合使用并与 GitHub 链接

## 第 10-1 课：在 Azure DevOps 中使用扩展

## 第 10-2 课：使用工作项布局扩展

## 第 10-3 课：使用其他几个有用的扩展

### 交付计划

### 估算

### 功能时间线和史诗路线图

## 第 10-4 课：将 GitHub 链接到 Azure Boards

## 总结

你可以向 Azure DevOps 添加简单的插件，以自定义和扩展 Azure DevOps 的功能。这些扩展是用 HTML、JavaScript、CSS 和 PowerShell 编写的，并使用 REST API 与 Azure DevOps 服务以及其他应用程序和服务进行交互。Azure DevOps 扩展发布在 Visual Studio Marketplace 中（[`marketplace.visualstudio.com/azuredevops`](https://marketplace.visualstudio.com/azuredevops)）。具体来说，Azure DevOps 扩展可用于：作为小组件提供仪表盘中的自定义视图；为 CI/CD 管道添加任务；扩展工作项表单的功能；开发可在概览、面板、仓库、管道或测试体验中的中枢上运行的新操作；以及创建新的中枢来执行新操作。

在本章中，我们将展示如何从市场向你的 Azure DevOps 组织添加扩展，以及如何使用一些特定扩展来增强 Azure Boards 的功能。

GitHub 是微软的子公司，是发现、分享和构建软件的热门平台。它是一个基于 Git 的、托管于 Web 的源代码控制平台，并已被开源开发者社区广泛接受。Azure DevOps 与 GitHub 有着紧密的集成，现在你可以在 GitHub 中使用 Azure Boards。

在本章中，我们将讨论如何将 Azure Boards 与 GitHub 结合使用，并利用这些集成为 GitHub 提供出色的项目管理体验。

## 第 10-1 课：在 Azure DevOps 中使用扩展

Azure DevOps 的扩展在 Visual Studio Marketplace (`https://marketplace.visualstudio.com/azuredevops`) 发布并提供。这些扩展由 Microsoft、其他供应商和社区开发。其中许多扩展是免费使用的；其他则是作为商业扩展创建的，需要购买才能在您的 Azure DevOps 组织中使用。在本课中，让我们来看看如何为您的 Azure DevOps 组织安装和管理扩展。

在 Azure DevOps 中，靠近您的个人资料图片，点击购物袋图标可以访问 `浏览市场` 和 `管理扩展` 菜单项。见图 10-1。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig1_HTML.jpg](img/482372_1_En_10_Fig1_HTML.jpg)

**图 10-1** 浏览和管理扩展的选项

如果您点击 `浏览市场`，您将被重定向到 `https://marketplace.visualstudio.com/azuredevops`，您可以在那里搜索和安装扩展。点击 `管理扩展` 将打开组织设置页面的 `扩展` 选项卡。

现在，点击 `浏览市场`，以便找到要安装到 Azure Boards 的第一个扩展。在市场里，搜索 `estimate`；您会在结果中看到一些相关的扩展。见图 10-2。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig2_HTML.jpg](img/482372_1_En_10_Fig2_HTML.jpg)

**图 10-2** 搜索扩展

在本课中，让我们安装由 Microsoft DevLabs 提供的 `Estimate` 扩展；我们将在第 10-4 课中解释如何使用此扩展。

在搜索结果中点击扩展的卡片，将带您进入该扩展在市场上的页面。如果是免费扩展，您可以点击 `免费获取` 按钮。见图 10-3。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig3_HTML.jpg](img/482372_1_En_10_Fig3_HTML.jpg)

**图 10-3** 免费获取扩展

将打开一个新窗口，您可以在其中选择要为其安装扩展的 Azure DevOps 组织。如果您在 Azure DevOps 组织中拥有 `集合管理员` 权限，则允许您自行安装扩展。见图 10-4。对于 Azure DevOps Server（本地服务器），您可以下载扩展的 `.vsix` 文件，并将其上传到 `管理扩展` 页面。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig4_HTML.jpg](img/482372_1_En_10_Fig4_HTML.jpg)

**图 10-4** 安装扩展

如果您没有足够的权限在 Azure DevOps 组织中安装扩展，您可以向您的组织管理员请求安装扩展，并提供您需要该扩展的原因。见图 10-5。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig5_HTML.jpg](img/482372_1_En_10_Fig5_HTML.jpg)

**图 10-5** 请求安装扩展

请求发出后，集合管理员将通过电子邮件收到通知。集合管理员可以在组织设置的扩展页面的 `已请求` 选项卡上查看安装扩展的请求。管理员可以在 `已请求` 选项卡上按 `待处理`、`已批准` 和 `已拒绝` 的扩展进行筛选。见图 10-6。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig6_HTML.jpg](img/482372_1_En_10_Fig6_HTML.jpg)

**图 10-6** 已请求的扩展列表

点击待处理的扩展请求，如果您拥有 `集合管理员` 权限，则可以批准或拒绝它。见图 10-7。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig7_HTML.jpg](img/482372_1_En_10_Fig7_HTML.jpg)

**图 10-7** 批准或拒绝扩展

点击 `批准` 按钮将带您回到该扩展的 Visual Studio Marketplace 页面。您可以点击 `免费获取` 按钮（或付费扩展的 `获取` 按钮），然后为 Azure DevOps 组织安装该扩展。安装后，它将列在组织设置中扩展页面的 `已安装` 选项卡上。您可以点击已安装的扩展，并在需要时卸载或禁用它。见图 10-8。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig8_HTML.jpg](img/482372_1_En_10_Fig8_HTML.jpg)

**图 10-8** 卸载或禁用扩展

此外，扩展发布者可以在 Visual Studio Marketplace 中私下发布一个扩展，并与您的 Azure DevOps 组织共享。这些共享扩展会出现在扩展页面的 `共享` 选项卡上。见图 10-9。您可以点击一个共享扩展来打开它，然后点击 `安装`，这将带您进入该扩展在 Visual Studio Marketplace 的页面，您可以在那里为 Azure DevOps 组织安装该扩展。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig9_HTML.jpg](img/482372_1_En_10_Fig9_HTML.jpg)

**图 10-9** 共享扩展

在已安装的扩展中，当有新版本可用时，会出现 `需要执行操作` 通知。见图 10-10。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig10_HTML.jpg](img/482372_1_En_10_Fig10_HTML.jpg)

**图 10-10** 扩展需要执行操作

点击该扩展将显示有新版本可用，您可以点击 `授权` 按钮将扩展更新到最新版本。见图 10-11。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig11_HTML.jpg](img/482372_1_En_10_Fig11_HTML.jpg)

**图 10-11** 授权更新扩展

在本课中，您探索了如何为 Azure DevOps 组织安装扩展，以及如何对现有扩展进行禁用、更新和卸载操作。此外，我们还讨论了如果您不是 Azure DevOps 组织的集合管理员，如何请求安装扩展，以及管理员如何批准或拒绝扩展安装请求。