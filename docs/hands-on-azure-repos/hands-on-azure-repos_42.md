# 第 11-3 课：从外部仓库导入

你可以轻松地将外部 Git 仓库或 TFVC 仓库作为 Git 仓库导入到 Azure DevOps 组织中。让我们看看在 Azure Git Repos 中导入仓库所需的步骤。

**先决条件**：在 GitHub 中创建一个仓库并添加一些代码。然后复制该 GitHub 仓库的克隆 URL。

点击 Azure Git 仓库名称旁的下拉菜单，查看导入仓库的选项。参见图 11-24。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig24_HTML.jpg](img/483399_1_En_11_Fig24_HTML.jpg)

图 11-24

导入仓库

在下拉菜单中，你可以选择 Git 或 TFVC。你可以将 TFVC 仓库作为 Git 仓库导入到当前的 Azure DevOps 组织中。参见图 11-25。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig25_HTML.jpg](img/483399_1_En_11_Fig25_HTML.jpg)

图 11-25

导入 TFVC 仓库的选项

按照先决条件所述，从已创建的 GitHub 仓库中复制克隆 URL。选择 Git 作为导入类型，并粘贴克隆 URL。提供 GitHub 账户的用户名和密码。参见图 11-26。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig26_HTML.jpg](img/483399_1_En_11_Fig26_HTML.jpg)

图 11-26

从 GitHub 导入仓库

导入操作完成后，刷新页面，你将能看到 GitHub 仓库已被导入到 Azure Git 仓库中，并保留了提交历史。参见图 11-27。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig27_HTML.jpg](img/483399_1_En_11_Fig27_HTML.jpg)

图 11-27

从 GitHub 导入的仓库

在本课中，我们讨论了如何将仓库导入到 Azure Git Repos。

