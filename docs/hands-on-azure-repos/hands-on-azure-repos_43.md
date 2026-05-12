# 第 11-4 课：将 Azure Git Repos Markdown 文件设置为 Wiki

Azure DevOps 允许你使用 Azure Git Repos 的 Markdown 文件来设置 Wiki。Wiki 对于向团队传递有价值的指导和信息非常有用。在本课中，让我们看看使用 Azure Git 仓库中的 Markdown 文件创建 Wiki 的步骤。

**先决条件**：你熟悉 Markdown 文件。

第一步，在一个团队项目中创建一个名为 `WikisRepo` 的新 Azure Git 仓库。确保勾选添加 readme 文件以初始化仓库的选项。参见图 11-28。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig28_HTML.jpg](img/483399_1_En_11_Fig28_HTML.jpg)

图 11-28

创建 `WikisRepo`

在仓库中，点击菜单图标并创建一个新文件夹。参见图 11-29。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig29_HTML.jpg](img/483399_1_En_11_Fig29_HTML.jpg)

图 11-29

创建新文件夹

然后在仓库中创建一个名为 `DevWikis` 的文件夹，并添加一个 Markdown 文件。参见图 11-30。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig30_HTML.jpg](img/483399_1_En_11_Fig30_HTML.jpg)

图 11-30

添加文件夹和 Markdown 文件

添加一些简单的 Markdown 内容，并将更改提交到仓库。参见图 11-31。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig31_HTML.jpg](img/483399_1_En_11_Fig31_HTML.jpg)

图 11-31

添加 Markdown 内容

然后进入“概览” ➤ “Wiki”，点击“将代码发布为 Wiki”。参见图 11-32。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig32_HTML.jpg](img/483399_1_En_11_Fig32_HTML.jpg)

图 11-32

将代码发布为 Wiki

在打开的侧边窗格中，选择包含 Markdown 文件的 `WikisRepo` 分支和文件夹。然后为 Wiki 提供一个名称，并点击“发布”。参见图 11-33。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig33_HTML.jpg](img/483399_1_En_11_Fig33_HTML.jpg)

图 11-33

发布 Wiki

Wiki 将被发布，你可以继续向仓库中添加 Markdown 文件来增加更多 Wiki 页面。参见图 11-34。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig34_HTML.jpg](img/483399_1_En_11_Fig34_HTML.jpg)

图 11-34

Wiki 已发布

在本课中，我们探讨了使用 Azure Git 仓库中可用的 Markdown 文件在 Azure DevOps 中创建 Wiki 的选项。

## 总结

在本章中，我们讨论了我们可以使用 Azure Git Repos 执行的几个操作，例如创建标签、复刻仓库、将外部仓库导入到 Azure Git Repos，以及使用 Azure Git 仓库中的 Markdown 文件设置 Wiki。这些课程为你提供了入门指南和步骤，以便你可以利用这些功能，与你的团队一起使用 Azure Git Repos 构建出色的解决方案。

在下一课中，我们将讨论与 TFVC 和 Azure Git Repos 相关的 Azure DevOps REST API，这将使你能够使用 PowerShell 等脚本语言构建额外的报告功能以及操作自动化功能。



