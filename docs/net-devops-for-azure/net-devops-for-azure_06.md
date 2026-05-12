# 2. 60 分钟从零掌握 Azure

——由 Cam Soper 和 Scott Addie 贡献，© Microsoft

“我非常感谢本章对本书的贡献。亲爱的读者，如果你是微软平台、Azure 或 Visual Studio 的新手，本章将帮助你理解我们将在本书中使用的构建基块。如果你从未以任何方式使用过 Azure DevOps Services，本章将向你介绍该产品系列。我感谢微软文档团队成员 Cam Soper 和 Scott Addie 为本书贡献了本章。”——Jeffrey Palermo

为了让你初步了解 ASP.NET Core 开发者在 Azure 上可用的能力，让我们快速浏览一下 Azure App Service 和 Azure DevOps。

## 将应用部署到应用服务

[Azure 应用服务](https://docs.microsoft.com/azure/app-service/)是 Azure 的 Web 托管平台。将 Web 应用部署到 Azure 应用服务可以通过手动或自动化流程完成。本指南的这一部分讨论了可手动触发、通过命令行脚本触发或通过 Visual Studio 手动触发的部署方法。

在本节中，你将完成以下任务：

* 下载并构建示例应用。
* 使用 Azure Cloud Shell 创建 Azure 应用服务 Web 应用。
* 使用 Git 将示例应用部署到 Azure。
* 使用 Visual Studio 部署对应用的更改。
* 为 Web 应用添加一个过渡槽位。
* 将更新部署到过渡槽位。
* 交换过渡槽位和生产槽位。

### 下载并测试应用

本指南中使用的应用是一个预构建的 ASP.NET Core 应用，[简单订阅源阅读器](https://github.com/Azure-Samples/simple-feed-reader/)。这是一个 Razor Pages 应用，它使用 `Microsoft.SyndicationFeed.ReaderWriter` API 来检索 RSS/Atom 订阅源，并以列表形式显示新闻条目。

你可以随意查看代码，但重要的是要理解这个应用并没有什么特别之处。它只是一个用于说明目的的简单 ASP.NET Core 应用。

在命令 shell 中，下载代码、构建项目并运行它，如图 2-1 所示。

### 注意

Linux/macOS 用户应对路径进行适当更改，例如，使用正斜杠 (`/`) 而不是反斜杠 (`\`)。

1.  将代码克隆到本地机器上的一个文件夹中。

    ```
    git clone https://github.com/Azure-Samples/simple-feed-reader/
    ```

2.  将工作文件夹更改为所创建的 `simple-feed-reader` 文件夹。

    ```
    cd .\simple-feed-reader\SimpleFeedReader
    ```

3.  还原包并构建解决方案。

    ```
    dotnet build
    ```

4.  运行应用。

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig1_HTML.jpg](img/488730_1_En_2_Fig1_HTML.jpg)

    图 2-1

    命令提示符 - `dotnet run`

    ```
    dotnet run
    ```

5.  `dotnet run` 命令执行成功。

6.  打开浏览器并导航到 **http://localhost:5000**。该应用允许你输入或粘贴一个订阅源 URL 并查看新闻条目列表。参考图 2-2。

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig2_HTML.jpg](img/488730_1_En_2_Fig2_HTML.jpg)

    图 2-2

    简单订阅源阅读器

7.  应用显示了 RSS 订阅源的内容。

8.  确认应用运行正常后，在命令 shell 中按 `Ctrl+C` 将其关闭。

## 创建 Azure 应用服务 Web 应用

要部署应用，你需要创建一个应用服务 [Web 应用](https://docs.microsoft.com/azure/app-service/app-service-web-overview)。创建 Web 应用后，你将使用 Git 从本地机器部署到它。

1.  登录到 [Azure Cloud Shell](https://shell.azure.com/bash)。注意：首次登录时，Cloud Shell 会提示你为配置文件创建一个存储帐户。接受默认设置或提供一个唯一的名称。

2.  使用 Cloud Shell 执行以下步骤：
    *   声明一个变量来存储你的 Web 应用名称。该名称必须在默认 URL 中使用，且必须唯一。使用 `$RANDOM` Bash 函数来构造名称可保证唯一性，其格式为 `webappname99999`。
    *   创建一个资源组。资源组提供了一种聚合 Azure 资源以便作为组进行管理的方法。

        ```
        webappname=mywebapp$RANDOM
        ```

        ```
        az group create --location centralus --name AzureTutorial
        ```

    *   `az` 命令调用 [Azure CLI](https://docs.microsoft.com/cli/azure/)。CLI 可以在本地运行，但在 Cloud Shell 中使用它可以节省时间和配置。
    *   在 S1 层创建一个应用服务计划。应用服务计划是一组共享相同定价层的 Web 应用。S1 层并非免费，但过渡槽位功能需要它。

        ```
        az appservice plan create --name $webappname --resource-group AzureTutorial --sku S1
        ```

    *   使用同一资源组中的应用服务计划创建 Web 应用资源。

        ```
        az webapp create --name $webappname --resource-group AzureTutorial --plan $webappname
        ```

    *   设置部署凭据。这些部署凭据适用于你订阅中的所有 Web 应用。用户名中不要使用特殊字符。

        ```
        az webapp deployment user set --user-name REPLACE_WITH_USER_NAME --password REPLACE_WITH_PASSWORD
        ```

    *   配置 Web 应用以接受来自本地 Git 的部署，并显示 Git 部署 URL。记下此 URL 以供日后参考。

        ```
        echo Git deployment URL: $(az webapp deployment source config-local-git --name $webappname --resource-group AzureTutorial --query url --output tsv)
        ```

    *   显示 Web 应用 URL。浏览此 URL 以查看空白 Web 应用。记下此 URL 以供日后参考。

        ```
        echo Web app URL: http://$webappname.azurewebsites.net
        ```

3.  在本地机器的命令 shell 中，导航到 Web 应用的项目文件夹（例如 `.\simple-feed-reader\SimpleFeedReader`）。执行以下命令以设置 Git 推送到部署 URL：
    *   将远程 URL 添加到本地仓库。
    *   将本地 master 分支推送到 `azure-prod` 远程仓库的 master 分支。

        ```
        git remote add azure-prod GIT_DEPLOYMENT_URL
        ```

        ```
        git push azure-prod master
        ```

    *   系统会提示你输入之前创建的部署凭据。观察命令 shell 中的输出。Azure 会远程构建 ASP.NET Core 应用。

4.  在浏览器中，导航到 *Web 应用 URL*，注意应用已构建并部署。可以使用 `git commit` 将其他更改提交到本地 Git 仓库。这些更改通过前面的 `git push` 命令推送到 Azure。

## 使用 Visual Studio 进行部署



### 说明

本部分仅适用于 **Windows** 系统。Linux 和 macOS 用户应执行下方步骤 2 中描述的更改。保存文件，并使用 `git commit` 将更改提交到本地仓库。最后，按照第一部分所述，使用 `git push` 推送更改。

应用程序已通过命令外壳部署。现在，我们将使用 Visual Studio 的集成工具来部署应用更新。在后台，Visual Studio 实现的功能与命令行工具相同，但操作是在 Visual Studio 熟悉的用户界面中完成的。

1.  在 Visual Studio 中打开 `SimpleFeedReader.sln`。
2.  在解决方案资源管理器中，打开 `Pages.cshtml`。将 `<h2>Simple Feed Reader</h2>` 更改为 `<h2>Simple Feed Reader - V2</h2>`。
3.  按 `Ctrl` + `Shift` + `B` 生成应用程序。
4.  在解决方案资源管理器中，右键单击项目，然后单击**发布**，如图 2-3 所示。
    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig3_HTML.jpg](img/488730_1_En_2_Fig3_HTML.jpg)
    **图 2-3** 右键单击，选择发布
5.  Visual Studio 可以创建新的应用服务资源，但本次更新将发布到现有部署上。在**选择发布目标**对话框中，从左侧列表选择**应用服务**，然后选择**现有**。单击**发布**。
6.  在**应用服务**对话框中，确认右上角显示的是用于创建 Azure 订阅的 Microsoft 帐户或组织帐户。如果不是，请单击下拉菜单并添加该帐户。
7.  确认已选择正确的 Azure **订阅**。对于**视图**，请选择**资源组**。展开 **AzureTutorial** 资源组，然后选择现有的 Web 应用。单击**确定**。请参考图 2-4。
    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig4_HTML.jpg](img/488730_1_En_2_Fig4_HTML.jpg)
    **图 2-4** 发布应用服务对话框

Visual Studio 会生成并部署应用程序到 Azure。浏览到 Web 应用 URL，验证 `<h2>` 元素的修改是否生效。请参考图 2-5。

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig5_HTML.jpg](img/488730_1_En_2_Fig5_HTML.jpg)

**图 2-5** 标题已更改的应用

## 部署槽

部署槽支持在不影响生产环境运行的应用的情况下进行更改的过渡。一旦过渡版本的应用通过质量保证团队验证，就可以交换生产槽和过渡槽。通过这种方式，过渡中的应用被提升到生产环境。以下步骤创建一个过渡槽，向其部署一些更改，并在验证后将过渡槽与生产槽交换。

1.  登录到 [Azure Cloud Shell](https://shell.azure.com/bash)（如果尚未登录）。
2.  创建过渡槽。
    *   创建一个名为 `staging` 的部署槽。
        ```
        az webapp deployment slot create --name $webappname --resource-group AzureTutorial --slot staging
        ```
    *   配置过渡槽以使用本地 Git 进行部署，并获取**过渡**部署 URL。**请注意此 URL，以备后用**。
        ```
        echo Git deployment URL for staging: $(az webapp deployment source config-local-git --name $webappname --resource-group AzureTutorial --slot staging --query url --output tsv)
        ```
    *   显示过渡槽的 URL。浏览该 URL 以查看空的过渡槽。**请注意此 URL，以备后用**。
        ```
        echo Staging web app URL: http://$webappname-staging.azurewebsites.net
        ```
3.  在文本编辑器或 Visual Studio 中，再次修改 `Pages/Index.cshtml`，使 `<h2>` 元素变为 `<h2>Simple Feed Reader - V3</h2>`，然后保存文件。
4.  使用 Visual Studio 的 `Team Explorer` 选项卡中的**更改**页面，或通过在本地机器的命令外壳中输入以下命令，将文件提交到本地 Git 仓库：
    ```
    git commit -a -m "upgraded to V3"
    ```
5.  使用本地机器的命令外壳，将过渡部署 URL 添加为 Git 远程仓库，并推送已提交的更改：
    *   将过渡的远程 URL 添加到本地 Git 仓库。
    *   将本地 `master` 分支推送到 `azure-staging` 远程仓库的 `master` 分支。
    ```
    git remote add azure-staging
    ```
    ```
    git push azure-staging master
    ```
    等待 Azure 生成和部署应用。
6.  要验证 V3 是否已部署到过渡槽，请打开两个浏览器窗口。在一个窗口中，导航到原始 Web 应用 URL。在另一个窗口中，导航到过渡 Web 应用 URL。生产 URL 提供应用的 V2 版本。过渡 URL 提供应用的 V3 版本。请参考图 2-6。
    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig6_HTML.jpg](img/488730_1_En_2_Fig6_HTML.jpg)
    **图 2-6** 比较浏览器窗口
7.  在 Cloud Shell 中，将已验证/预热完成的过渡槽交换到生产环境。
    ```
    az webapp deployment slot swap --name $webappname --resource-group AzureTutorial --slot staging
    ```
8.  通过刷新两个浏览器窗口来验证交换是否发生。请参考图 2-7。
    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig7_HTML.jpg](img/488730_1_En_2_Fig7_HTML.jpg)
    **图 2-7** 交换后比较浏览器窗口

## 总结

在本部分中，完成了以下任务：

*   下载并生成了示例应用。
*   使用 Azure Cloud Shell 创建了 Azure 应用服务 Web 应用。
*   使用 Git 将示例应用部署到 Azure。
*   使用 Visual Studio 部署了对应用的更改。
*   为 Web 应用添加了过渡槽。
*   将更新部署到过渡槽。
*   交换了过渡槽和生产槽。

在下一部分中，您将学习如何使用 Azure Pipelines 构建 DevOps 管道。

### 补充阅读

*   [Web Apps 概述](https://docs.microsoft.com/azure/app-service/app-service-web-overview)
*   [在 Azure App Service 中构建 .NET Core 和 SQL 数据库 Web 应用](https://docs.microsoft.com/azure/app-service/app-service-web-tutorial-dotnetcore-sqldb)
*   [为 Azure App Service 配置部署凭据](https://docs.microsoft.com/azure/app-service/app-service-deployment-credentials)
*   [在 Azure App Service 中设置过渡环境](https://docs.microsoft.com/azure/app-service/web-sites-staged-publishing)

## 持续集成与部署

在上一章中，您为 Simple Feed Reader 应用创建了一个本地 Git 仓库。在本章中，您将把该代码发布到 GitHub 仓库，并使用 Azure Pipelines 构建一个 Azure DevOps Services 管道。该管道支持应用的持续构建和部署。对 GitHub 仓库的任何提交都会触发构建并部署到 Azure Web 应用的过渡槽。

在本部分中，您将完成以下任务：

*   将应用代码发布到 GitHub。
*   断开本地 Git 部署。
*   创建 Azure DevOps 组织。
*   在 Azure DevOps Services 中创建团队项目。
*   创建构建定义。
*   创建发布管道。
*   将更改提交到 GitHub，并自动部署到 Azure。
*   检查 Azure Pipelines 管道。



### 将应用程序代码发布到 GitHub

1. 打开浏览器窗口，导航至 [`github.com`](https://github.com)。
2. 点击页眉中的 `+` 下拉菜单，选择**新建仓库**（参考图 2-8）：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig8_HTML.jpg](img/488730_1_En_2_Fig8_HTML.jpg)

   图 2-8 – GitHub 新建仓库选项

3. 在**所有者**下拉菜单中选择您的账户，并在**仓库名称**文本框中输入 `simple-feed-reader`。
4. 点击**创建仓库**按钮。
5. 打开本地机器的命令行界面。导航至存储 `simple-feed-reader` Git 仓库的目录。
6. 将现有的 `origin` 远程仓库重命名为 `upstream`。执行以下命令：

   ```
   git remote rename origin upstream
   ```

7. 添加一个新的 `origin` 远程仓库，指向您在 GitHub 上的仓库副本。执行以下命令：

   ```
   git remote add origin https://github.com//simple-feed-reader/
   ```

8. 将本地 Git 仓库发布到新创建的 GitHub 仓库。执行以下命令：

   ```
   git push -u origin master
   ```

9. 打开浏览器窗口，导航至 [`github.com/<GitHub_ 用户名>/simple-feed-reader/`](https://github.com/%253cGitHub_username%253e/simple-feed-reader/)。验证您的代码是否出现在该 GitHub 仓库中。

### 断开本地 Git 部署

通过以下步骤移除本地 Git 部署。Azure Pipelines（一项 Azure DevOps 服务）将替代并增强该功能。

1. 打开 [Azure 门户](https://portal.azure.com/)，导航至 `staging (mywebapp<唯一编号>/staging)` Web 应用。通过在门户搜索框中输入 `staging`，可以快速定位该 Web 应用（参考图 2-9）：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig9_HTML.jpg](img/488730_1_En_2_Fig9_HTML.jpg)

   图 2-9 – 暂存 Web 应用搜索词

2. 点击**部署选项**。将出现一个新面板。点击**断开连接**以移除上一章添加的本地 Git 源代码管理配置。通过点击**是**按钮来确认移除操作。
3. 导航至 `mywebapp` 应用服务。提醒一下，可以使用门户的搜索框快速定位该应用服务。
4. 点击**部署选项**。将出现一个新面板。点击**断开连接**以移除上一章添加的本地 Git 源代码管理配置。通过点击**是**按钮来确认移除操作。

### 创建 Azure DevOps 组织

1. 打开浏览器，导航至 [Azure DevOps 组织创建页面](https://go.microsoft.com/fwlink/%253FLinkId%253D307137)。
2. 在**选择一个易记的名称**文本框中输入一个唯一的名称，以形成访问您的 Azure DevOps 组织的 URL。
3. 选择 **Git** 单选按钮，因为代码托管在 GitHub 仓库中。
4. 点击**继续**按钮。稍等片刻后，将创建一个账户和一个名为 `MyFirstProject` 的团队项目。参考图 2-10：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig10_HTML.jpg](img/488730_1_En_2_Fig10_HTML.jpg)

   图 2-10 – Azure DevOps 组织创建页面

5. 打开确认电子邮件，其中表明 Azure DevOps 组织和项目已准备就绪。点击**启动您的项目**按钮（参考图 2-11）：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig11_HTML.jpg](img/488730_1_En_2_Fig11_HTML.jpg)

   图 2-11 – 启动您的项目按钮

6. 浏览器会打开 `<账户名称>.[visualstudio.com](http://visualstudio.com)`。点击 `MyFirstProject` 链接，开始配置项目的 DevOps 管道。

### 配置 Azure Pipelines 管道

需要完成三个不同的步骤。依次完成以下三部分中的步骤，即可得到一个可运行的 DevOps 管道。

#### 授予 Azure DevOps 对 GitHub 仓库的访问权限

1. 展开**或从外部仓库构建代码**折叠面板。点击**设置生成**按钮（参考图 2-12）：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig12_HTML.jpg](img/488730_1_En_2_Fig12_HTML.jpg)

   图 2-12 – 设置生成按钮

2. 在**选择源代码**部分选择 **GitHub** 选项（参考图 2-13）：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig13_HTML.jpg](img/488730_1_En_2_Fig13_HTML.jpg)

   图 2-13 – 选择源代码 – GitHub

3. 在 Azure DevOps 能够访问您的 GitHub 仓库之前，需要先进行授权。在**连接名称**文本框中输入 `GitHub connection`，如图 2-14 所示。例如：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig14_HTML.jpg](img/488730_1_En_2_Fig14_HTML.jpg)

   图 2-14 – GitHub 连接名称

4. 如果您的 GitHub 账户启用了双重身份验证，则需要一个个人访问令牌。在这种情况下，请点击**使用 GitHub 个人访问令牌进行授权**链接。如需帮助，请参阅 [GitHub 官方个人访问令牌创建说明](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)。仅需 `repo` 范围的权限。否则，请点击**使用 OAuth 进行授权**按钮。
5. 根据提示登录您的 GitHub 账户。然后选择“授权”，以授予您的 Azure DevOps 组织访问权限。如果成功，将创建一个新的服务终结点。
6. 点击**仓库**按钮旁边的省略号按钮。从列表中选择 `/simple-feed-reader` 仓库。点击**选择**按钮。
7. 从**手动和计划生成的默认分支**下拉菜单中选择 `master` 分支。点击**继续**按钮。模板选择页面将出现。



#### 创建生成定义

1. 在模板选择页面的搜索框中，输入 `ASP.NET Core`，如图 2-15 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig15_HTML.jpg](img/488730_1_En_2_Fig15_HTML.jpg)

   图 2-15: 在模板页面上搜索 `ASP.NET Core`

2. 模板搜索结果随即出现。将鼠标悬停在 `ASP.NET Core` 模板上，并点击 `Apply` 按钮。

3. 生成定义的 `Tasks` 选项卡会显示出来。点击 `Triggers` 选项卡。

4. 勾选 `Enable continuous integration` 复选框。在 `Branch filters` 部分，确认 `Type` 下拉菜单已设置为 `Include`。将 `Branch specification` 下拉菜单设置为 `master`，如图 2-16 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig16_HTML.jpg](img/488730_1_En_2_Fig16_HTML.jpg)

   图 2-16: 启用持续集成设置

   这些设置将使得任何更改被推送到 GitHub 仓库的 `master` 分支时，都会触发一次生成。持续集成将在“向 GitHub 提交更改并自动部署到 Azure”部分进行测试。

5. 点击 `Save & queue` 按钮，并选择 `Save` 选项，如图 2-17 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig17_HTML.jpg](img/488730_1_En_2_Fig17_HTML.jpg)

   图 2-17: 保存按钮

6. 出现如下所示的模态对话框，如图 2-18 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig18_HTML.jpg](img/488730_1_En_2_Fig18_HTML.jpg)

   图 2-18: 保存生成定义 – 模态对话框

   使用默认文件夹 `\*`，并点击 `Save` 按钮。

#### 创建发布管道

1. 点击团队项目的 `Releases` 选项卡。点击 `New pipeline` 按钮。请参考图 2-19：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig19_HTML.jpg](img/488730_1_En_2_Fig19_HTML.jpg)

   图 2-19: 发布选项卡 – 新建定义按钮

   模板选择窗格随即出现。

2. 在模板选择页面的搜索框中，输入 `App Service`，如图 2-20 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig20_HTML.jpg](img/488730_1_En_2_Fig20_HTML.jpg)

   图 2-20: 发布管道模板搜索框

3. 模板搜索结果随即出现。将鼠标悬停在 `Azure App Service Deployment with Slot` 模板上，并点击 `Apply` 按钮。发布管道的 `Pipeline` 选项卡会显示出来，如图 2-21 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig21_HTML.jpg](img/488730_1_En_2_Fig21_HTML.jpg)

   图 2-21: 发布管道选项卡

4. 点击 `Artifacts` 框中的 `Add` 按钮。`Add artifact` 面板随即出现，如图 2-22 所示：

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig22_HTML.jpg](img/488730_1_En_2_Fig22_HTML.jpg)

   图 2-22: 发布管道 – 添加项目面板

5. 从 `Source type` 部分选择 `Build` 磁贴。此类型允许将发布管道链接到生成定义。

6. 从 `Project` 下拉菜单中选择 `MyFirstProject`。

7. 从 `Source (Build definition)` 下拉菜单中选择生成定义名称 `MyFirstProject-ASP.NET Core-CI`。

8. 从 `Default version` 下拉菜单中选择 `Latest`。此选项将使用生成定义最近一次运行产生的项目。

9. 将 `Source alias` 文本框中的文本替换为 `Drop`。

10. 点击 `Add` 按钮。`Artifacts` 部分会更新以显示更改。

11. 点击闪电图标以启用持续部署，如图 2-23 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig23_HTML.jpg](img/488730_1_En_2_Fig23_HTML.jpg)

    图 2-23: 发布管道项目 – 闪电图标

    启用此选项后，每次有新的生成可用时，都会执行一次部署。

12. 右侧会出现一个 `Continuous deployment trigger` 面板。点击切换按钮以启用该功能。无需启用 `Pull request trigger`。

13. 在 `Build branch filters` 部分，点击 `Add` 下拉菜单。选择 `Build Definition’s default branch` 选项。此过滤器将使得发布仅针对来自 GitHub 仓库 `master` 分支的生成触发。

14. 点击 `Save` 按钮。在随后出现的保存模态对话框中点击 `OK` 按钮。

15. 点击 `Environment 1` 框。右侧会出现一个 `Environment` 面板。将 `Environment name` 文本框中的 `Environment 1` 文本更改为 `Production`，如图 2-24 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig24_HTML.jpg](img/488730_1_En_2_Fig24_HTML.jpg)

    图 2-24: 发布管道 – 环境名称文本

16. 点击 `Production` 框中的 `1 phase, 2 tasks` 链接，如图 2-25 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig25_HTML.jpg](img/488730_1_En_2_Fig25_HTML.jpg)

    图 2-25: 发布管道 – 生产环境链接

    环境的 `Tasks` 选项卡会显示出来。

17. 点击 `Deploy Azure App Service to Slot` 任务。其设置会出现在右侧的面板中。

18. 从 `Azure subscription` 下拉菜单中选择与 App Service 关联的 Azure 订阅。选择后，点击 `Authorize` 按钮。

19. 从 `App type` 下拉菜单中选择 `web app`。

20. 从 `App service name` 下拉菜单中选择 `mywebapp/`。

21. 从 `Resource group` 下拉菜单中选择 `AzureTutorial`。

22. 从 `Slot` 下拉菜单中选择 `staging`。

23. 点击 `Save` 按钮。

24. 将鼠标悬停在默认的发布管道名称上。点击铅笔图标进行编辑。使用 `MyFirstProject-ASP.NET Core-CD` 作为名称，如图 2-26 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig26_HTML.jpg](img/488730_1_En_2_Fig26_HTML.jpg)

    图 2-26: 发布管道名称

25. 点击 `Save` 按钮。


好的，作为一名高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


### 将更改提交到 GitHub 并自动部署到 Azure

1.  在 Visual Studio 中打开 `SimpleFeedReader.sln`。

2.  在解决方案资源管理器中，打开 `Pages.cshtml`。将 `<h2>Simple Feed Reader - V3</h2>` 更改为 `<h2>Simple Feed Reader - V4</h2>`。

3.  按 `Ctrl`+`Shift`+`B` 生成应用。

4.  将文件提交到 GitHub 仓库。可以使用 Visual Studio 的 `Team Explorer` 选项卡中的**更改**页面，或使用本地机器的命令 shell 执行以下命令：

    ```
    git commit -a -m "upgraded to V4"
    ```

5.  将 `master` 分支中的更改推送到 GitHub 仓库的 `origin` 远程库：

    ```
    git push origin master
    ```

    该提交会出现在 GitHub 仓库的 `master` 分支中，如图 2-27 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig27_HTML.jpg](img/488730_1_En_2_Fig27_HTML.jpg)

    图 2-27

    master 分支中的 GitHub 提交

    由于在生成定义的**触发器**选项卡中启用了持续集成，因此会触发生成，如图 2-28 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig28_HTML.jpg](img/488730_1_En_2_Fig28_HTML.jpg)

    图 2-28

    启用持续集成

6.  导航到 Azure DevOps Services 中 **Azure Pipelines** ➤ **Builds** 页面的 **Queued** 选项卡。排队等待的生成会显示触发该生成的分支和提交，如图 2-29 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig29_HTML.jpg](img/488730_1_En_2_Fig29_HTML.jpg)

    图 2-29

    排队等待的生成

7.  生成成功后，会部署到 Azure。在浏览器中导航到应用。注意标题中显示“V4”文本，如图 2-30 所示：

    ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig30_HTML.jpg](img/488730_1_En_2_Fig30_HTML.jpg)

    图 2-30

    更新后的应用

### 检查 Azure Pipelines 管道

#### 生成定义

创建了一个名为 `MyFirstProject-ASP.NET Core-CI` 的生成定义。生成完成后，会生成一个包含要发布资产的 `.zip` 文件。发布管道会将这些资产部署到 Azure。

生成定义的**任务**选项卡列出了正在使用的各个步骤。共有五个生成任务，如图 2-31 所示。

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig31_HTML.jpg](img/488730_1_En_2_Fig31_HTML.jpg)

图 2-31

生成定义任务

1.  **恢复 (Restore)**：执行 `dotnet restore` 命令以恢复应用的 NuGet 包。使用的默认包源是 [nuget.​org](http://nuget.org)。

2.  **生成 (Build)**：执行 `dotnet build --configuration release` 命令来编译应用的代码。使用此 `--configuration` 选项来生成代码的优化版本，该版本适合部署到生产环境。例如，如果需要调试配置，可以在生成定义的**变量**选项卡上修改 `BuildConfiguration` 变量。

3.  **测试 (Test)**：执行 `dotnet test --configuration release --logger trx --results-directory <local_path_on_build_agent>` 命令来运行应用的单元测试。单元测试在与 `*/*Tests/*.csproj` 通配符模式匹配的任何 C# 项目中执行。测试结果保存在由 `--results-directory` 选项指定位置的 `.trx` 文件中。如果有任何测试失败，则生成失败且不会部署。

    **注意** 若要验证单元测试是否有效，请修改 `SimpleFeedReader.Tests.cs` 以故意破坏其中一个测试。例如，在 `Returns_News_Stories_Given_Valid_Uri` 方法中，将 `Assert.True(result.Count > 0);` 更改为 `Assert.False(result.Count > 0);`。提交并将更改推送到 GitHub。生成被触发并失败。生成管道状态更改为 **failed**。还原更改，再次提交并推送。生成成功。

4.  **发布 (Publish)**：执行 `dotnet publish --configuration release --output <local_path_on_build_agent>` 命令来生成一个包含要部署工件的 `.zip` 文件。`--output` 选项指定了 `.zip` 文件的发布位置。该位置通过传递一个名为 `$(build.artifactstagingdirectory)` 的[预定义变量](https://docs.microsoft.com/vsts/pipelines/build/variables)来指定。该变量会在生成代理上展开为本地路径，例如 `c:\work`。

5.  **发布工件 (Publish Artifact)**：发布由**发布**任务生成的 `.zip` 文件。该任务接受 `.zip` 文件位置作为参数，即预定义变量 `$(build.artifactstagingdirectory)`。`.zip` 文件作为名为 `drop` 的文件夹发布。

单击生成定义的**摘要**链接以查看使用该定义的生成历史记录，如图 2-32 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig32_HTML.jpg](img/488730_1_En_2_Fig32_HTML.jpg)

图 2-32

生成定义历史记录

在结果页面上，单击对应于唯一生成编号的链接，如图 2-33 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig33_HTML.jpg](img/488730_1_En_2_Fig33_HTML.jpg)

图 2-33

生成定义摘要页面

将显示此特定生成的摘要。单击**工件**选项卡，注意列出了生成产生的 `drop` 文件夹，如图 2-34 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig34_HTML.jpg](img/488730_1_En_2_Fig34_HTML.jpg)

图 2-34

生成定义工件 – drop 文件夹

使用 **下载** 和 **浏览** 链接来检查已发布的工件。



#### 发布管道

创建一个名为 `MyFirstProject-ASP.NET Core-CD` 的发布管道，如图 2-35 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig35_HTML.jpg](img/488730_1_En_2_Fig35_HTML.jpg)

图 2-35

发布管道概览

发布管道的两个主要组件是 `Artifacts` 和 `Environments`。 点击 `Artifacts` 部分中的框会显示以下面板，如图 2-36 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig36_HTML.jpg](img/488730_1_En_2_Fig36_HTML.jpg)

图 2-36

发布管道项目

`Source (Build definition)` 值表示此发布管道链接到的生成定义。 生成定义成功运行后生成的 `.zip` 文件被提供给 `Production` 环境，用于部署到 Azure。 点击 `Production` 环境框中的 `1 phase, 2 tasks` 链接以查看发布管道任务，如图 2-37 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig37_HTML.jpg](img/488730_1_En_2_Fig37_HTML.jpg)

图 2-37

发布管道任务

发布管道包含两个任务：`Deploy Azure App Service to Slot` 和 `Manage Azure App Service – Slot Swap`。 点击第一个任务会显示以下任务配置，如图 2-38 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig38_HTML.jpg](img/488730_1_En_2_Fig38_HTML.jpg)

图 2-38

发布管道部署任务

部署任务中定义了 Azure 订阅、服务类型、Web 应用名称、资源组和部署槽位。 `Package or folder` 文本框包含要提取并部署到 `mywebapp<unique_number>` Web 应用的 `staging` 槽位的 `.zip` 文件路径。

点击槽位交换任务会显示以下任务配置，如图 2-39 所示：

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig39_HTML.jpg](img/488730_1_En_2_Fig39_HTML.jpg)

图 2-39

发布管道槽位交换任务

已提供订阅、资源组、服务类型、Web 应用名称和部署槽位详细信息。 `Swap with Production` 复选框被选中。 因此，部署到 `staging` 槽位的二进制文件将被交换到生产环境中。

### 补充阅读

- 使用 Azure Pipelines 创建你的第一个管道
- 构建 .NET Core 项目
- 使用 Azure Pipelines 部署 Web 应用

## 监控与调试

部署应用并构建 DevOps 管道后，了解如何监控和排查应用问题至关重要。

在本节中，你将完成以下任务：

- 在 Azure 门户中查找基本的监控和故障排除数据。
- 了解 Azure Monitor 如何深入查看所有 Azure 服务的指标。
- 将 Web 应用与 Application Insights 连接以进行应用分析。
- 开启日志记录并了解在哪里下载日志。
- 实时流式传输日志。
- 了解在哪里设置警报。
- 了解远程调试 Azure App Service Web 应用。

### 基本监控与故障排除

App Service Web 应用可以轻松地实时监控。 Azure 门户以易于理解的图表形式呈现指标。

- `Http 5xx`：服务器端错误计数，通常是 ASP.NET Core 代码中的异常。
- `Data In`：进入 Web 应用的数据流入量。
- `Data Out`：从 Web 应用流向客户端的数据流出量。
- `Requests`：HTTP 请求计数。
- `Average Response Time`：Web 应用响应 HTTP 请求的平均时间。

1. 打开 [Azure 门户](https://portal.azure.com)，然后导航到 `mywebapp<unique_number>` App Service。
2. `Overview` 选项卡显示有用的“概览”信息，包括显示近期指标的图表，如图 2-40 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig40_HTML.jpg](img/488730_1_En_2_Fig40_HTML.jpg)

   图 2-40

   概述面板

此页面还提供多个用于故障排除和优化的自助工具，如图 2-41 所示。

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig41_HTML.jpg](img/488730_1_En_2_Fig41_HTML.jpg)

图 2-41

自助工具

- `Diagnose and solve problems` 是一个自助故障排除程序。
- `Application Insights` 用于分析性能和应用行为，本节稍后将进行讨论。
- `App Service Advisor` 提供优化应用体验的建议。

### 高级监控

[Azure Monitor](https://docs.microsoft.com/azure/monitoring-and-diagnostics/) 是用于监控所有指标并在 Azure 服务间设置警报的集中服务。 在 Azure Monitor 中，管理员可以精细地跟踪性能并识别趋势。 每个 Azure 服务都向 Azure Monitor 提供自己的一组指标。



### 使用 Application Insights 分析应用

[Application Insights](https://docs.microsoft.com/azure/application-insights/app-insights-overview) 是一项 Azure 服务，用于分析 Web 应用的性能和稳定性，以及用户的使用方式。Application Insights 提供的数据比 Azure Monitor 更广泛、更深入。这些数据可为开发人员和管理员提供改进应用的关键信息。无需更改代码即可将 Application Insights 添加到 Azure 应用服务资源中。

1. 打开 [Azure 门户](https://portal.azure.com)，然后导航到 `mywebapp<unique_number>` 应用服务。

2. 在“**概述**”选项卡中，单击“**Application Insights**”磁贴，如图 2-42 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig42_HTML.jpg](img/488730_1_En_2_Fig42_HTML.jpg)

   图 2-42

   Application Insights 磁贴

3. 选择“**创建新资源**”单选按钮。使用默认的资源名称，并为 Application Insights 资源选择位置。该位置不需要与你的 Web 应用的位置匹配，如图 2-43 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig43_HTML.jpg](img/488730_1_En_2_Fig43_HTML.jpg)

   图 2-43

   Application Insights 设置

4. 对于“**运行时/框架**”，选择“**ASP.NET Core**”。接受默认设置。

5. 选择“**确定**”。如果提示确认，请选择“**继续**”。

6. 创建资源后，单击 Application Insights 资源的名称以直接导航到 Application Insights 页面，如图 2-44 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig44_HTML.jpg](img/488730_1_En_2_Fig44_HTML.jpg)

   图 2-44

   新的 Application Insights 资源已就绪

随着应用的使用，数据会不断累积。选择“**刷新**”以使用新数据重新加载边栏选项卡，如图 2-45 所示。

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig45_HTML.jpg](img/488730_1_En_2_Fig45_HTML.jpg)

图 2-45

Application Insights 概述选项卡

Application Insights 无需额外配置即可提供有用的服务器端信息。若要充分利用 Application Insights，请[使用 Application Insights SDK 检测你的应用](https://docs.microsoft.com/azure/application-insights/app-insights-asp-net-core)。配置得当后，该服务可在 Web 服务器和浏览器之间提供端到端监视，包括客户端性能。有关详细信息，请参阅 [Application Insights 文档](https://docs.microsoft.com/azure/application-insights/app-insights-overview)。

### 日志记录

在 Azure 应用服务中，Web 服务器和应用日志默认是禁用的。请按照以下步骤启用日志：

1. 打开 [Azure 门户](https://portal.azure.com)，并导航到 `mywebapp<unique_number>` 应用服务。

2. 在左侧菜单中，向下滚动到“**监视**”部分。选择“**诊断日志**”，如图 2-46 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig46_HTML.jpg](img/488730_1_En_2_Fig46_HTML.jpg)

   图 2-46

   诊断日志链接

3. 开启“**应用程序日志记录(文件系统)**”。如果提示，请单击该框以安装扩展，从而在 Web 应用中启用应用日志记录。

4. 将“**Web 服务器日志记录**”设置为“**文件系统**”。

5. 输入“**保留期**”(以天为单位)。例如，`30`。

6. 单击“**保存**”。

将为 Web 应用生成 ASP.NET Core 和 Web 服务器(应用服务)日志。可以使用显示的 FTP/FTPS 信息下载这些日志。密码与本指南前面创建的部署凭据相同。可以使用 PowerShell 或 Azure CLI 将日志直接流式传输到本地计算机。也可以在 Application Insights 中查看日志。

### 日志流

可以通过门户实时流式传输应用和 Web 服务器日志。

1. 打开 [Azure 门户](https://portal.azure.com)，并导航到 `mywebapp<unique_number>` 应用服务。

2. 在左侧菜单中，向下滚动到“**监视**”部分，然后选择“**日志流**”，如图 2-47 所示。

   ![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig47_HTML.jpg](img/488730_1_En_2_Fig47_HTML.jpg)

   图 2-47

   日志流链接

日志也可以通过 Azure CLI 或 Azure PowerShell 进行流式传输，包括通过 Cloud Shell。

### 警报

Azure Monitor 还提供基于指标、管理事件和其他条件的[实时警报](https://docs.microsoft.com/azure/monitoring-and-diagnostics/insights-alerts-portal)。

> **注意**  
> 目前，仅“警报(经典)”服务中提供对 Web 应用指标的警报功能。

可以在 Azure Monitor 中或应用服务设置的“**监视**”部分下找到[警报(经典)服务](https://docs.microsoft.com/azure/monitoring-and-diagnostics/monitor-quick-resource-metric-alert-portal)，如图 2-48 所示。

![../images/488730_1_En_2_Chapter/488730_1_En_2_Fig48_HTML.jpg](img/488730_1_En_2_Fig48_HTML.jpg)

图 2-48

警报(经典)链接

### 实时调试

当日志无法提供足够信息时，可以使用 Visual Studio 远程调试 Azure 应用服务。但是，远程调试要求应用使用调试符号进行编译。除非万不得已，否则不应在生产环境中进行调试。

## 总结

在本部分中，你完成了以下任务：

* 在 Azure 门户中查找基本的监视和故障排除数据。
* 了解 Azure Monitor 如何提供对所有 Azure 服务指标的更深入了解。
* 将 Web 应用与 Application Insights 连接以进行应用分析。
* 启用日志记录并了解在哪里下载日志。
* 实时流式传输日志。
* 了解在哪里设置警报。
* 了解远程调试 Azure 应用服务 Web 应用。

### 延伸阅读

* [在 Azure 应用服务上排查 ASP.​NET Core 问题](https://docs.microsoft.com/aspnet/core/host-and-deploy/azure-apps/troubleshoot)
* [Azure 应用服务和 IIS 与 ASP.​NET Core 的常见错误参考](https://docs.microsoft.com/aspnet/core/host-and-deploy/azure-iis-errors-reference)
* [使用 Application Insights 监视 Azure Web 应用性能](https://docs.microsoft.com/azure/application-insights/app-insights-azure-web-apps)
* [在 Azure 应用服务中为 Web 应用启用诊断日志记录](https://docs.microsoft.com/azure/app-service/web-sites-enable-diagnostic-log)
* [使用 Visual Studio 排查 Azure 应用服务中 Web 应用的问题](https://docs.microsoft.com/azure/app-service/web-sites-dotnet-troubleshoot-visual-studio)
* [在 Azure Monitor 中为 Azure 服务创建经典指标警报 – Azure 门户](https://docs.microsoft.com/azure/monitoring-and-diagnostics/insights-alerts-portal)

## 总结

借助 Azure 应用服务和 Azure DevOps，ASP.NET Core 开发人员拥有功能强大且专业的工具来构建关键业务应用程序。



