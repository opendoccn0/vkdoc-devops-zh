# 4. 使用 Azure DevOps 进行版本控制

代码版本控制在 DevOps 实施中非常重要。版本控制系统使您能够通过跟踪和控制代码中的更改来与团队成员协作。大多数版本控制系统都提供了在相同代码库或文件上与团队成员并行工作所需的基本功能。这些功能包括代码版本控制、回退到先前版本、比较版本以识别更改等。

本章重点介绍版本控制系统、分支与合并策略以及相关功能。

## 仓库

仓库定义了 Azure DevOps 的源代码管理组件。你可以在团队项目中配置多个仓库，以管理与项目相关的不同源代码。例如，团队可以规划一个用于 UI 应用程序的仓库，并为 API 开发设置另一个仓库。

创建完成后，这个新仓库将是空的。初始化一个 `README` 文件是可选步骤，但却是行业最佳实践，如图 4-1 所示。`README` 文件有助于读者理解项目的用途、语言以及项目设置所需的步骤。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig1_HTML.jpg](img/501036_1_En_4_Fig1_HTML.jpg)

图 4-1

初始仓库设置

团队可以通过直接从另一个仓库导入现有仓库，或使用命令行从系统中推送现有项目来设置仓库。

以下是用于从本地系统推送现有代码库的步骤：

1.  打开命令提示符（开始 ➤ `cmd`）。

2.  导航到包含项目源代码的文件夹。

    在克隆或推送 Git 仓库之前，应安装 Git。从 `https://git-scm.com/download/win` 下载 Git 并进行安装后再继续。

3.  使用以下命令初始化 Git 仓库：

    ```
    git init
    ```

4.  仓库初始化后，通过将 `origin` 添加到 `git remote` 命令来将本地 Git 设置链接到 Azure “远程”仓库，以便它们可以通信。

    ```
    git remote add origin https://authorambily@dev.azure.com/authorambily/SampleProject/_git/SampleProject
    ```

5.  仓库与 Azure DevOps 链接后，使用 `git push` 命令将现有代码从本地版本推送到远程版本。你将在名为 `SampleProject` 的 Azure 仓库中看到代码。

    ```
    git push -u origin –all
    ```

    系统可能会提示你提供 Azure DevOps 凭据以继续。

6.  如果你收到以下错误消息，请设置与仓库对应的分支。

    *No refs in common and none specified; doing nothing.*

    *Perhaps you should specify a branch such as 'master'.*

    *Everything up-to-date*

    要修复之前的错误，请使用 `git clone` 命令再次克隆 Azure DevOps 仓库。

    ```
    git clone https://authorambily@dev.azure.com/authorambily/SampleProject/_git/SampleProject
    ```

7.  使用 `cd SampleProject` 导航到我们的项目文件夹。

8.  如果用户名和密码未自动检测到，请使用 Git 的 `global` 设置命令进行设置。

    ```
    git config --global user.email sss.ambily@outlook.com
    git config --global user,name "Ambily"
    ```

9.  使用以下命令将现有内容添加到本地 Git 仓库：

    ```
    git add .
    ```

10. 内容添加完成后，使用此命令将更改提交到本地仓库：

    ```
    git commit -m "first file update"
    ```

11. 本地代码库准备好与集中式仓库合并后，使用 `git push` 命令推送代码。

    ```
    git push
    ```

在 Azure DevOps 中观察合并后的代码库以及变更命令，如图 4-2 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig2_HTML.jpg](img/501036_1_En_4_Fig2_HTML.jpg)

图 4-2

仓库文件

用户可以在浏览器本身进行少量更改。基于浏览器的代码编辑器支持最低限度的 IntelliSense，如图 4-3 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig3_HTML.jpg](img/501036_1_En_4_Fig3_HTML.jpg)

图 4-3

使用浏览器编辑器进行更改

### 分支与合并

在继续之前，让我们先探讨与仓库和分支相关的概念。默认情况下，每个仓库都会有一个关联的分支：主分支（`master`）。按照行业惯例，主分支代码应与发布到生产环境的代码保持一致。开发人员将在从主分支创建的一个单独分支中工作，通常称为*开发分支（`dev branch`）*。根据组织的分支和合并策略，分支的数量和名称会有所不同。例如，一些组织使用一个名为*发布分支（`release branch`）*的单独分支用于部署到生产环境。

应定义并记录分支策略和合并，以控制与项目相关的发布活动。除了分支和合并之外，还可以使用标签来跟踪中间补丁发布和热修复。

分支可以实现以下功能：

*   开发团队并行处理不同的功能

*   多个团队（如生产支持团队和开发团队）独立工作

*   对发布管理进行适当控制

你可以从任何现有分支创建分支，除非该分支受策略保护。如图 4-4 所示，在一个正常的项目设置中，会有一个主分支和一个开发分支，以及根据需要设置的其他功能开发分支。开发人员将仓库连同分支一起克隆到本地系统以实现功能。克隆后，将拉取远程仓库的更新到本地仓库，并与本地更改合并。代码实现完成后，开发人员将代码推送回远程仓库。分支将通过*拉取请求（`PRs`）*合并到主分支或父分支。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig4_HTML.jpg](img/501036_1_En_4_Fig4_HTML.jpg)

图 4-4

分支、推送和拉取

建议开发人员每天将代码推送到远程仓库，以避免在合并更改时出现大量冲突。但是，在某些情况下，开发人员可能会在本地副本上工作较长时间，或者离线在本地 Git 分支中工作，以完成功能的实现。一旦功能实现完成，开发人员将把更改推送到远程仓库。开发人员在本地 Git 设置中使用不同的分支来管理代码库和功能实现。例如，负责某个功能的开发人员可能同时需要作为热修复一部分处理一个生产环境错误。在这种情况下，开发人员可以配置一个不同的分支来处理需求和错误修复。

微软关于分支策略的建议可在 `https://docs.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance?view=azure-devops` 获取。

#### 项目仓库

Azure DevOps 中的项目仓库提供了一套功能来高效管理仓库。图 4-5 展示了仓库级别的可用选项。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig5_HTML.jpg](img/501036_1_En_4_Fig5_HTML.jpg)

图 4-5

仓库级别的选项

-   `Clone`（克隆）：此选项允许你使用 `HTTPS` 或 `SSH` 将仓库克隆到本地系统。此外，它还提供了一个选项，可以直接在 `Visual Studio` 中打开仓库。

-   `Fork`（派生）：此选项允许你在当前项目或其他项目中创建现有仓库的一个副本。

-   `New`（新建）：此选项允许你通过浏览器直接向仓库中添加新文件和文件夹。

-   `Upload file(s)`（上传文件）：将一个或多个文件从本地系统上传到 Azure 仓库。

-   `Download as Zip`（下载为 Zip）：将仓库作为 zip 文件夹下载到本地系统。

-   `Hide files tree`（隐藏文件树）：隐藏文件树，为文件列表腾出更多屏幕空间。

文件树中列出的每个文件还有其他可用选项：`Edit`（编辑）、`Rename`（重命名）、`Delete`（删除）和 `Download`（下载）。

`History`（历史记录）选项卡列出了当前仓库在所选分支下的更改或提交，如图 4-6 所示。此外，此选项卡还提供了根据不同的视图、作者以及起止日期筛选数据的选项。每个提交都通过 `Graph`（图表）列捕获合并操作，并在 `Commit`（提交）列中列出其他详细信息。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig6_HTML.jpg](img/501036_1_En_4_Fig6_HTML.jpg)

图 4-6

文件历史记录

点击 `Commit`（提交）条目可以导航到作为该提交一部分而提交的文件，并查看每个文件级别的更改，如图 4-7 所示。作为提交的一部分添加的新行或代码将以绿色高亮显示，而被删除的行则以红色高亮显示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig7_HTML.jpg](img/501036_1_En_4_Fig7_HTML.jpg)

图 4-7

提交历史记录

在更改内容上方有多个筛选选项，用于深入查看更改内容。此外，右上角还有一个选项（![../images/501036_1_En_4_Chapter/501036_1_En_4_Figa_HTML.jpg](img/501036_1_En_4_Figa_HTML.jpg)），用于向该提交添加全局评论。此选项可用于提供评审意见或对该提交的修改建议。

#### 分支与标签

根据分支与合并策略，新的分支将从远程现有分支创建。此外，用户可以使用标签（tag）为当前代码库添加一个标签标记，以便日后引用，获取该特定时间点的代码库快照。标签对于将代码库版本化到提交历史中的特定点非常有用。一旦打上标签，将来就可以使用该标签检索相同的代码库。例如，作为 QA 版本一部分创建的标签，可用于调试和重现最新代码库中未出现的错误。见图 4-8。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig8_HTML.jpg](img/501036_1_En_4_Fig8_HTML.jpg)

图 4-8

分支与标签选项

使用分支菜单中提供的“New branch”（新建分支）选项来创建新分支，如图 4-8 所示。为新分支提供一个名称以及基础分支；基础分支即为你的父分支。见图 4-9。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig9_HTML.jpg](img/501036_1_En_4_Fig9_HTML.jpg)

图 4-9

创建新分支

此外，系统允许你将一个或多个工作项链接到新分支，如图 4-9 所示。如果你的分支策略是为每个功能创建一个新分支，则将新功能链接到新分支。

类似地，你可以使用现有仓库旁边的“New repository”（新建仓库）选项来添加仓库，如图 4-10 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig10_HTML.jpg](img/501036_1_En_4_Fig10_HTML.jpg)

图 4-10

创建新仓库

“Manage repositories”（管理仓库）选项会将用户带到 `Project settings`（项目设置）➤ `repositories`（仓库），我们在第 2 章讨论过这个页面。“Import repository”（导入仓库）选项允许你克隆或导入来自其他系统（如 `GitHub`）或来自其他组织或项目的仓库。

### 提交

`Commits`（提交）部分显示提交历史记录，并带有用于进一步深入查看的筛选条件和选项，如图 4-11 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig11_HTML.jpg](img/501036_1_En_4_Fig11_HTML.jpg)

图 4-11

提交部分

通过顶部的 `Graph`（图表）选项，用户可以切换提交图。如果知道提交 ID，用户可以使用它进行搜索。点击提交以查看文件和相关的更改。

除了导航和了解更改之外，在提交详情页面上还有两个重要的操作：`Cherry-pick`（拣选）和 `Revert`（还原），如图 4-12 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig12_HTML.jpg](img/501036_1_En_4_Fig12_HTML.jpg)

图 4-12

提交详情

-   `Cherry-pick`（拣选）：Git 的拣选操作用于将更改应用到不同于当前分支父分支的其他分支。例如，如果你在发布分支中针对生产问题的修复做了一些更改，并希望将其应用到某个功能分支，你可以从发布分支拣选该提交并将其直接应用到功能分支。系统不会直接将更改应用到功能分支，而是从功能分支创建一个新分支，应用新提交，并要求发起一个拉取请求以将其合并到功能分支。通过这种方式，Azure DevOps 保护功能分支代码库免受任何不必要的拣选合并。拉取请求可以通过多位代码审查者或审批来进一步增强。

-   `Revert`（还原）：此选项还原此提交操作所做的更改。`Revert`（还原）操作也会从当前分支创建一个不包含所选提交的新分支，并要求用户创建一个拉取请求以将其合并回来。

### 推送

`Pushes`（推送）部分显示了推送到远程仓库的提交列表（见图 4-13）。每次推送可能包含在本地仓库进行的一个或多个提交。提交是在本地仓库中进行的，用于本地跟踪更改。与任务或功能实现相关的一组提交将会被推送，并合并到远程仓库。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig13_HTML.jpg](img/501036_1_En_4_Fig13_HTML.jpg)

图 4-13

推送

在图 4-13 中，有两次推送；一次包含一个提交，另一次包含两个。用户可以点击推送项并查看更改的文件和相应的更改。正如在 `Commits`（提交）部分所讨论的，你可以还原更改、拣选提交或从更改中创建新分支。

此外，`Pushes`（推送）视图提供了一个选项，用于发起拉取请求以将提交合并到另一个分支。我们将在下一节中查看拉取请求。

## 分支

本节列出了与所选仓库关联的所有分支及相关选项。分支按`我的分支`、`所有分支`和`陈旧分支`进行分组。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig14_HTML.jpg](img/501036_1_En_4_Fig14_HTML.jpg)

图 4-14

分支与选项

- `我的分支`：列出由当前用户创建的所有分支。

- `所有分支`：列出与该仓库相关的所有分支。

- `陈旧分支`：列出在过去三个月或更长时间内没有任何提交或活动的分支。这有助于跟踪未使用的仓库并将其删除。请参见图 4-14。

除了分支名称外，还会显示以下其他详细信息：最近一次提交、提交者、提交日期以及拉取请求详情。此外，用户可以查看相对于主分支的分支状态；`领先`数据显示尚未合并到主分支或父分支的提交数量，`落后`显示需要合并到此分支中的提交数量。每个分支都提供“添加到收藏夹”选项，以便用户选择收藏的分支。

如图 4-14 所示，其他选项如下：

- `新建分支`：基于现有分支创建新分支。

- `新建拉取请求`：创建新的拉取请求，以将更改合并到另一个分支。

- `删除分支`：删除该分支。

- `查看文件`：允许您查看与该分支关联的文件。

- `查看历史记录`：允许您查看提交历史。

- `比较分支`：比较两个分支。

- `设置为比较分支`：将一个基础分支标记为比较对象。

- `设置为默认分支`：设置默认分支。

- `锁定`：锁定该分支，阻止对提交历史进行任何更新或阻止其他人提交新更新。只有锁定分支的用户才能在该分支上执行操作。此功能可用于冻结功能分支以完成功能开发。

- `分支策略`：使用 `项目设置 ➤ 存储库 ➤ 分支` 定义分支策略，如第 2 章所述。

- `分支安全`：定义对应于每个群组和用户的分支安全性。此选项还允许您接收包含分支安全详细报告的电子邮件。

## 标签

`标签`部分显示一组标签及相关选项，如图 4-15 所示。标签有助于将代码库版本化到特定的提交，并可根据需要出于多种目的提取标记的代码库。我们可以使用 `git checkout` 命令并将标签名称作为参数。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig15_HTML.jpg](img/501036_1_En_4_Fig15_HTML.jpg)

图 4-15

标签

可用的选项如下：

- `新建分支`：从标签创建新分支。

- `下载为 Zip`：将标记的代码库下载为 zip 文件。

- `查看文件`：允许您查看带有此标签的文件。

- `查看历史记录`：显示使用指定标签标记的代码库历史记录。

- `删除标签`：删除现有标签。

- `设置为比较标签`：将此标签用作比较的基础标签。

## 拉取请求

“拉取请求”部分列出了所有拉取请求以及创建新拉取请求的选项，如图 4-16 所示。拉取请求按`我的请求`、`活跃`、`已完成`和`已放弃`进行分组。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig16_HTML.jpg](img/501036_1_En_4_Fig16_HTML.jpg)

图 4-16

拉取请求

选择“新建拉取请求”以创建拉取请求，将更改从任何分支合并到主分支或其他分支，如图 4-17 所示。

在图 4-17 中，源分支设置为 `dev`，目标分支为主分支，表示将把 `dev` 分支的提交合并到主分支中。提供一个标题和描述，以便日后引用此拉取请求。如果拉取请求需要审阅者，请添加他们，以便在合并到其他分支之前审查代码库。如果必须由特定人员审查代码库，请使用“添加必需审阅者”链接将该人员添加为必需审阅者。用户可以选择关联一个或多个工作项，以建立实现的可追溯性。此外，用户还可以添加一些标签来标记该拉取请求。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig17_HTML.jpg](img/501036_1_En_4_Fig17_HTML.jpg)

图 4-17

新建拉取请求

创建拉取请求后，审阅者可以查看它并选择`批准`。用户可以根据审阅情况，为拉取请求选择`设置自动完成`、`完成`或`放弃`。

在图 4-18 中，没有必需审阅者，因此任何有权限的团队成员都可以完成拉取请求并将更改合并到目标分支。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig18_HTML.jpg](img/501036_1_En_4_Fig18_HTML.jpg)

图 4-18

拉取请求：批准

图 4-19 显示了作为拉取请求处理过程一部分的另一组可用选项。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig19_HTML.jpg](img/501036_1_En_4_Fig19_HTML.jpg)

图 4-19

拉取请求选项

- `共享拉取请求`：允许您通过电子邮件共享拉取请求。此选项有助于在需要时与审阅者共享更多信息。

- `保存所有评论`：审阅评论会添加到拉取请求中以供跟踪。默认情况下，评论显示为`活跃`状态，并带有编辑、删除和点赞选项，如图 4-20 所示。用户可以回复评论或将其标记为`待处理`、`已解决`、`不修复`和`已关闭`等状态。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig20_HTML.jpg](img/501036_1_En_4_Fig20_HTML.jpg)

图 4-20

拉取请求评论

- `禁用实时更新`：禁用实时更新。

- `关注`：关注该拉取请求，以便在收到新评论和活动时收到通知。

- `查看合并更改`：查看合并后的更改。

- `重新启动合并`：根据开发人员为采纳审阅意见而进行的修复，重新启动合并操作。

- `更改目标分支`：更改目标分支。

- `拣选`：将更改拣选到另一个分支。

在“完成拉取请求”屏幕上，选择 Azure DevOps 支持的不同合并选项，如图 4-21 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig21_HTML.jpg](img/501036_1_En_4_Fig21_HTML.jpg)

图 4-21

拉取请求：合并选项

- `合并（默认）`：将代码库连同所有提交一起合并。

- `压缩提交`：将代码库作为单个提交合并到目标分支。在这种情况下，目标分支不知道源分支的历史提交，也不会跟踪提交注释。

- `变基并快进`：将目标分支的更改合并到源分支，然后将目标分支基于源分支进行变基并快进。

- `半线性合并`：将源分支的提交变基到目标分支上，然后合并这两个父分支。

## 使用 Visual Studio

大多数使用微软技术栈进行开发的开发者都使用 Visual Studio 进行开发活动。要将 Visual Studio 连接到 Azure DevOps，请通过菜单 `视图` ➤ `团队资源管理器` 打开团队资源管理器。打开团队资源管理器后，选择 `项目` ➤ `管理连接`，如图 4-22 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig22_HTML.jpg](img/501036_1_En_4_Fig22_HTML.jpg)

图 4-22 – 团队资源管理器

此时将显示管理连接菜单，其中包含两个选项：托管服务提供商和本地 Git 存储库，如图 4-23 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig23_HTML.jpg](img/501036_1_En_4_Fig23_HTML.jpg)

图 4-23 – 团队资源管理器，管理连接菜单

点击 Azure DevOps 下的“连接”链接，连接到已配置的 DevOps 存储库。系统将提示您输入 DevOps 凭据以连接到相应的组织。凭据验证通过后，系统将列出用户有权连接的所有组织。

选择要进行的存储库，如图 4-24 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig24_HTML.jpg](img/501036_1_En_4_Fig24_HTML.jpg)

图 4-24 – 连接到项目

Visual Studio 将与被选中的存储库建立连接，并向开发者提供与该存储库关联的所有服务，以便在 Visual Studio 内部执行操作。参见图 4-25。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig25_HTML.jpg](img/501036_1_En_4_Fig25_HTML.jpg)

图 4-25 – Azure DevOps 操作

所有与源代码相关的操作都可以直接在 Visual Studio 中执行，如图 4-25 所示。例如，选择“分支”来查看与分支相关的选项以及现有分支的列表。参见图 4-26。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig26_HTML.jpg](img/501036_1_En_4_Fig26_HTML.jpg)

图 4-26 – 团队资源管理器，分支

“新建分支”选项有助于创建新分支，而“合并”允许您将两个分支的代码合并。“变基”将用所选分支的代码覆盖现有分支的代码。图 4-26 显示了这些与分支相关的选项。

导航到“更改”部分，配置用于将更改提交到存储库的用户名和电子邮件。执行提交并将代码库从本地存储库推送到 Azure DevOps 存储库。在远程执行模式下，有四种方法：拉取、推送、获取和同步。图 4-27 显示了与更改跟踪相关的所有选项。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig27_HTML.jpg](img/501036_1_En_4_Fig27_HTML.jpg)

图 4-27 – 团队资源管理器，同步菜单

- `获取`：获取远程更改，但不将其应用到任何本地分支。选择“获取”后，调用“合并”将远程更改与本地存储库合并。

- `拉取`：这是“获取”和“合并”的组合，系统从远程存储库获取更改，并将其与本地副本合并。

- `推送`：将本地更改推送到远程服务器。

- `同步`：这又是“拉取”和“推送”的组合，系统拉取远程更改，并将本地更改推送回去。

提交是另一个可能让开发者感到困惑的活动。提交将使用新更改标记本地存储库，并对更改进行版本控制。提交不会影响远程存储库。提交用于在版本控制系统中保护本地更改。一旦代码库准备好与远程存储库或其他开发者的代码更改合并，就可以使用前面讨论的任何方法将更改与中央存储库合并。图 4-28 显示了不同的 Git 操作。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig28_HTML.jpg](img/501036_1_En_4_Fig28_HTML.jpg)

图 4-28 – Git 操作

## 使用 Visual Studio Code

要将 Visual Studio Code 连接到 Azure DevOps，请从扩展中安装 Azure Repo 扩展，如图 4-29 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig29_HTML.jpg](img/501036_1_En_4_Fig29_HTML.jpg)

图 4-29 – Azure Repo 扩展

安装完成后，确保系统已设置好 TFVC 命令行客户端（`TF.exe`）。如果用户拥有 Visual Studio Community 版本，`TF.exe` 将位于 `C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\tf.exe`。将此位置设置为 VS Code 设置中的 `tfvc.location` 选项，如图 4-30 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig30_HTML.jpg](img/501036_1_En_4_Fig30_HTML.jpg)

**图 4-30** – TFVC 位置

现在，选择 VS Code 状态栏中的“团队”选项，如图 4-31 所示，以连接到 Azure DevOps。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig31_HTML.jpg](img/501036_1_En_4_Fig31_HTML.jpg)

**图 4-31** – VS Code 状态栏

您有两个连接到 Azure DevOps 的选项；要么提供访问令牌，要么按照说明进行连接并生成令牌，如图 4-32 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig32_HTML.jpg](img/501036_1_En_4_Fig32_HTML.jpg)

**图 4-32** – Azure DevOps 连接选项

按照步骤连接到 Azure DevOps。请注意，此扩展或 TFVC 支持仅限于本地工作区。此选项支持本地分支管理，并且还与 Azure DevOps 服务器直接集成。

## 使用 Git Bash

Git Bash 类似于标准命令提示符，可以在其中执行 Git 命令。除了支持 Git 命令外，Git Bash 还在标准命令行上提供了一个包装器，并支持 Linux 命令。如果您有 Linux 背景并想使用类似的命令，那么请使用 Git Bash 来管理 Git 存储库。

本章开头讨论了一些用于管理存储库的 Git 命令。以下是一些最有用的与分支相关的 Git 命令：

-   使用此命令列出可用的分支：

    ```
    git branch
    ```

    或

    ```
    git branch -a
    ```

    第一个命令将列出所有远程分支，而第二个命令将列出可用的远程和本地分支，如图 4-33 所示。

    ![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig33_HTML.jpg](img/501036_1_En_4_Fig33_HTML.jpg)

    **图 4-33** – Git 分支

-   使用此命令切换到另一个分支：

    ```
    git switch <分支名称>
    ```

-   使用此命令检出分支：

    ```
    git checkout <分支名称>
    ```

-   使用此命令显示工作分支的状态：

    ```
    git status
    ```

## 示例应用程序

我们已经探讨了 Azure DevOps 服务提供的各种版本控制功能。接下来，让我们通过一个使用 Angular 和 .NET Web API 开发的 Web 应用程序来探索这些功能，如图 4-34 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig34_HTML.jpg](img/501036_1_En_4_Fig34_HTML.jpg)

图 4-34 示例应用程序

Angular 开发将使用 Visual Studio Code IDE 完成，而 .NET API 将使用 Visual Studio 作为集成开发环境（IDE）。此外，SQL Server 数据库也可以通过 Visual Studio 中提供的数据库项目模板添加到源代码仓库中。

### Angular 应用的版本控制

如前所述，Angular 开发将使用 Visual Studio Code IDE 进行。目前，该 IDE 尚不支持与 Azure DevOps 服务的直接集成。请按照以下步骤将 Angular 应用添加到 Azure DevOps 服务中：

1. 在 Azure DevOps 服务中创建一个使用 Git 作为版本控制系统的团队项目。

2. 配置一个用于添加 Angular 应用的仓库。

3. 使用 `git clone` 命令将空仓库克隆到本地系统。

    ```
    git clone https://authorambily@dev.azure.com/authorambily/SampleApp/_git/angularapp
    ```

    **注意**

    或者，你也可以按照以下步骤从本地系统推送现有仓库：

    1. 导航到新建的仓库，如下所示：

        ```
        cd angularapp
        ```

    2. 使用 `ng` 创建一个新的 Angular 应用，如下所示：

        ```
        ng new >
        ```

    3. 使用以下命令将所有新创建的文件添加到 Git：

        ```
        git add .
        ```

    4. 提交新添加的文件或更改，如下所示：

        ```
        git commit -m "first version"
        ```

    5. 将更改推送到远程仓库，如下所示：

        ```
        git push
        ```

        ```
        git remote add origin https://authorambily@dev.azure.com/authorambily/SampleApp/_git/angularapp
        git push -u origin –all
        ```

    **注意**

    如果仓库初始化时包含了 `ReadMe.md` 文件，那么在推送之前需要先拉取数据，如下所示：

    ```
    git pull
    ```

Angular 应用的第一个版本会更新到远程仓库中。第一次提交将在 master 分支上完成，该分支在创建仓库时一同生成。任何后续的更改或修改将在单独的分支（例如 dev 或 feature 分支）中进行。请按照以下步骤更新 Angular 应用：

* 使用 Azure DevOps 门户，从 master 分支创建 dev 分支。

* 检出 dev 分支。

    ```
    git checkout dev
    ```

    **注意**

    这可能会导致以下错误：

    *error: pathspec 'dev' did not match any file(s) known to git*

    这是因为新分支被添加到了远程仓库。在检出之前，需要先通过 `git pull` 命令拉取新添加的分支信息。

* 验证分支。

    ```
    git branch
    ```

* 修改应用程序以实现某个功能或进行错误修复。

* 将更改正确地提交到本地仓库。暂存更改。

    ```
    git add .
    git commit -m "commit comment"
    ```

* 实现完成后，推送到远程仓库。

    ```
    git push origin dev
    ```

    ```
    git pull
    git checkout dev
    ```

基于远程仓库的修改和本地更新，可能会出现合并冲突的情况，系统会尝试使用默认的合并策略来解决。如果无法解决冲突，在 `git push` 时会显示如下错误：

* To [`https://dev.azure.com/authorambily/SampleApp/_git/angularapp`](https://dev.azure.com/authorambily/SampleApp/_git/angularapp)

* ! [rejected] dev -> dev (fetch first)

* error: failed to push some refs to '[`https://dev.azure.com/authorambily/SampleApp/_git/angularapp`](https://dev.azure.com/authorambily/SampleApp/_git/angularapp)'

* hint: Updates were rejected because the remote contains work that you do

* hint: not have locally. This is usually caused by another repository pushing

* hint: to the same ref. You may want to first integrate the remote changes

* hint: (e.g., ‘git pull ...’) before pushing again.

* hint: See the ‘Note about fast-forwards’ in ‘git push --help’ for details.

要解决此问题，请使用 `git pull` 命令拉取更改。这会将远程更改合并到本地版本，并在 Visual Studio Code 中同时显示两边的更改以及解决选项，如图 4-35 所示。

![../images/501036_1_En_4_Chapter/501036_1_En_4_Fig35_HTML.jpg](img/501036_1_En_4_Fig35_HTML.jpg)

图 4-35 合并冲突

* *接受当前更改*：此选项接受本地更改。

* *接受传入更改*：此选项接受远程更改。

* *接受两者更改*：此选项同时接受远程和本地更改。

* *比较更改*：此选项用于比较更改并手动做出决定。

另一种合并冲突更改的方法是使用 `git merge` 命令。

```
git merge -s >
git merge -s ours
```

请参考 [`https://git-scm.com/docs/merge-strategies`](https://git-scm.com/docs/merge-strategies) 上的合并策略，了解不同的策略及其用法。

### .NET API 的版本控制

应用程序的 API 或中间层将使用 Eclipse 或 Visual Studio 等 IDE 进行开发。.NET API 通常使用 Visual Studio 开发，它支持与 Azure DevOps 的直接集成。请参阅“使用 Visual Studio”一节，了解如何使用 Azure DevOps 和 VS 对 .NET API 进行版本控制。

## 总结

版本控制和分支策略定义了一个项目的开发与发布管理。基于分支策略，团队在不同分支上并行工作，以完成开发、生产支持和功能发布。构建和发布流程的设置也取决于版本控制系统与分支策略的配置方式。