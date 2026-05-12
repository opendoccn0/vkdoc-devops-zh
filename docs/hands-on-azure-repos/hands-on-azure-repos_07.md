# 第 1-5 课：在 VS Code 中连接到 TFVC

Visual Studio Code 是 Visual Studio 系列中的轻量级跨平台编辑器。在本课中，我们将探讨如何让 VS Code 连接到 TFVC。

**先决条件**：您已经安装了 VS Code 并熟悉其操作。您必须已经使用 Visual Studio 或 Eclipse 在计算机上为 TFVC 创建了本地工作区。如果您已按照第 1-2 课的步骤操作，那么应该已经拥有工作区。

打开 VS Code，按下`Ctrl+Shift+X`，或点击左下角的齿轮图标。然后在上下文菜单中单击“扩展”以打开 VS Code 中的“扩展”选项卡。请参见图 1-25。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig25_HTML.jpg](img/483399_1_En_1_Fig25_HTML.jpg)

图 1-25

扩展

搜索*Azure Repos*以安装 Azure Repos 扩展。接下来，找到您计算机上`tf.exe`的位置。您可以通过安装 Visual Studio 或从[`https://github.com/microsoft/team-explorer-everywhere/releases`](https://github.com/microsoft/team-explorer-everywhere/releases)安装 Team Explorer Everywhere 来获得`tf.exe`。Team Explorer Everywhere 也支持 macOS 和 Linux，您可以安装命令行客户端来获取`tf.exe`。[`https://github.com/microsoft/team-explorer-everywhere`](https://github.com/microsoft/team-explorer-everywhere)包含 Team Explorer Everywhere 的文档。如果您已安装 VS 2019，通常可以在以下路径找到`tf.exe`：

`C:\Program Files (x86)\Microsoft Visual Studio\2019\Enterprise\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer`

您需要进入 VS Code 的“文件”➤“首选项”➤“设置”，并添加如下所示的用户设置，其中包含您的`tf.exe`路径：

```
{ "tfvc.location": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2019\\Enterprise\\Common7\\IDE\\CommonExtensions\\Microsoft\\TeamFoundation\\Team Explorer\\tf.exe", "tfvc.restrictWorkspace": true }
```

打开 Azure Repos 扩展的设置编辑器，如图 1-26 所示。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig26_HTML.jpg](img/483399_1_En_1_Fig26_HTML.jpg)

图 1-26

Azure Repos 扩展设置

然后，使用前面提到的用户设置和`tf.exe`路径更新设置文件，并保存设置文件。接下来，在 VS Code 中打开包含 TFVC 存储库的本地工作区文件夹。单击“查看”➤“命令面板”，然后在命令面板中输入**team signin**。请参见图 1-27。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig27_HTML.jpg](img/483399_1_En_1_Fig27_HTML.jpg)

图 1-27

团队登录

在接下来提供的两个选项中，如果您有个人访问令牌，可以输入它。如何创建 PAT 已在《Hands-On Azure Boards》一书中解释。让我们选择“进行身份验证并获取访问令牌”的方法，如图 1-28 所示。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig28_HTML.jpg](img/483399_1_En_1_Fig28_HTML.jpg)

图 1-28

在 VS Code 中验证 TFVC

接下来，复制提供的代码并按 Enter 键进行身份验证。请参见图 1-29。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig29_HTML.jpg](img/483399_1_En_1_Fig29_HTML.jpg)

图 1-29

开始身份验证

在打开的浏览器提示中提供代码并单击“下一步”。请参见图 1-30。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig30_HTML.jpg](img/483399_1_En_1_Fig30_HTML.jpg)

图 1-30

输入代码

然后，在提示时提供您的凭据并登录到 Azure DevOps 组织，登录后关闭浏览器。您将能够在 VS Code 中看到连接的存储库，并可以使用 VS Code 执行签入和签出操作。请参见图 1-31。

![../images/483399_1_En_1_Chapter/483399_1_En_1_Fig31_HTML.jpg](img/483399_1_En_1_Fig31_HTML.jpg)

图 1-31

VS Code 连接到 TFVC

在本课中，我们探讨了将 VS Code 连接到 TFVC 存储库所需的步骤。

## 总结

本章带您初步了解了 Team Foundation 版本控制。我们讨论了如何设置 Visual Studio 和 VS Code 以与 TFVC 配合使用，并探讨了一些有用的设置。此外，我们还介绍了如何通过 Visual Studio 中的解决方案资源管理器窗口将解决方案添加到 TFVC。

在下一章中，我们将详细讨论如何使用 Visual Studio 源代码管理资源管理器与 TFVC 配合使用。

