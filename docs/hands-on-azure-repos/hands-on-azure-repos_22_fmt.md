# 5. Team Foundation 版本控制：命令行

Team Foundation 版本控制 (TFVC) 的命令行允许你执行几乎任何可以在 Visual Studio 中执行的操作；实际上，仅使用命令行还可以在 TFVC 中执行额外的操作。在本章中，让我们探索 TFVC 的命令行功能，以便你能执行额外的管理和常规操作，包括超越 Visual Studio 所能执行的操作。本章的目的是让你入门 TFVC 命令，使你熟悉如何使用它们。一旦你知道如何使用本章中描述的命令，你就能以同样的方式使用许多其他 TFVC 命令。

## 第 5-1 课：Team Foundation 命令行入门

Team Foundation 版本控制命令行以 `tf.exe` 的形式提供。这个命令行工具允许你在 TFVC 中执行多种命令行操作。让我们看看如何在一台计算机上启用 `tf` 命令行的使用。

### Visual Studio 开发者命令提示符

如果你的计算机上安装了 Visual Studio，那么你就拥有了 Visual Studio 的开发者命令提示符。打开开发者命令提示符后，你可以输入 `tf vc help` 来列出可用的 TFVC 命令。见图 5-1。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig1_HTML.jpg](img/483399_1_En_5_Fig1_HTML.jpg)

图 5-1  

开发者命令提示符

若要获取命令的详细帮助，你可以输入 `tf msdn commandname`。例如，如果你输入 `tf msdn add`，浏览器窗口将打开关于 `add` 命令的 Microsoft 文档。见图 5-2。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig2_HTML.jpg](img/483399_1_En_5_Fig2_HTML.jpg)

图 5-2  

运行 `tf msdn add` 命令

### Team Explorer Everywhere 命令行客户端

`tf` 命令行客户端可以从 [`https://github.com/Microsoft/team-explorer-everywhere/releases`](https://github.com/Microsoft/team-explorer-everywhere/releases) 下载。你应该下载 `TEE-CLC` ZIP 文件并解压，以便使用 `tf` 命令行。作为先决条件，你需要安装 Java 运行时，并在 Windows 系统的环境路径变量中设置 `JAVA_HOME`。见图 5-3。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig3_HTML.jpg](img/483399_1_En_5_Fig3_HTML.jpg)

图 5-3  

设置 `JAVA_HOME`

然后，你可以打开命令提示符，导航到你解压 `tf` 命令行客户端的文件夹，并执行 `tf eula` 命令以接受最终用户许可协议 (EULA)。你需要按几次 Enter 键才能到达协议的末尾，届时系统会提示你接受许可协议。见图 5-4。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig4_HTML.jpg](img/483399_1_En_5_Fig4_HTML.jpg)

图 5-4  

TF CLC 的 EULA

请注意，使用 Visual Studio 开发者命令提示符与使用命令行客户端之间存在细微差别。例如，`tf vc help` 和 `tf msdn commandname` 在命令行客户端中不是有效的命令。但是，大多数 Team Foundation 版本控制命令在两个选项中均可使用。

在本课中，我们讨论了如何开始使用 Team Foundation 版本控制的命令行。

## 第 5-2 课：使用工作区命令

有两个与 TFVC 工作区相关的命令。在本课中，我们将了解它们的使用方法。

### workspaces 命令

`workspaces` 命令允许你查看系统上工作区的信息。例如，你可以使用以下语法执行 `workspaces` 命令，以获取你的用户名在任何计算机上的任何工作区（见图 5-5）：

```
tf workspaces /collection:https://dev.azure.com/chamindac /computer:*
```

集合：`https://dev.azure.com/chamindac`

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig5_HTML.jpg](img/483399_1_En_5_Fig5_HTML.jpg)

图 5-5  

获取当前用户的所有工作区

除了上述命令，你还可以传递 `/owner:*` 以获取所有用户的所有工作区，或者你可以指定一个用户名，以检索团队项目集合（Azure DevOps 组织）中给定用户在所用计算机上的工作区信息。`/remove: workspace names` 命令允许你删除一个或多个工作区。如果你要列出多个工作区，请用逗号分隔名称。你还可以向 `workspaces` 命令传递一些其他参数和选项来执行不同的操作。在开发者命令提示符下输入 `tf msdn workspaces`，可查看 Microsoft 文档中的完整参数和选项列表。

### workspace 命令

使用 `workspace` 命令，你可以查看、修改、创建或删除工作区。让我们尝试几个命令。

创建一个名为 `beta1` 的文件夹，然后打开 Visual Studio 的开发者命令提示符。将目录更改为 `beta1` 文件夹。然后执行 `tf workspace /new beta1 /collection:azuredevopsaccounturl`。这将打开一个对话框，要求确认将 `beta1` 文件夹映射到新工作区。单击“确定”创建该工作区。见图 5-6。系统可能会提示你获取最新版本的代码，但你可以通过单击“否”来跳过。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig6_HTML.jpg](img/483399_1_En_5_Fig6_HTML.jpg)

图 5-6  

创建新工作区

该工作区是为当前用户创建的。现在，如果你运行命令 `tf workspaces`，你将看到名为 `beta1` 的新工作区。见图 5-7。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig7_HTML.jpg](img/483399_1_En_5_Fig7_HTML.jpg)

图 5-7  

新工作区 `beta1`

创建另一个名为 `beta2` 的文件夹，并执行 `tf workspace /new beta2;usernameofanotheruser /collection:azuredevopsaccounturl` 来为指定用户创建一个工作区。然后在提示时单击“确定”。见图 5-8。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig8_HTML.jpg](img/483399_1_En_5_Fig8_HTML.jpg)

图 5-8  

为另一个用户创建新工作区

执行 `tf workspaces` 命令以查看机器上可用的、具有两个所有者的两个新工作区。见图 5-9。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig9_HTML.jpg](img/483399_1_En_5_Fig9_HTML.jpg)

图 5-9  

工作区

从映射的本地文件夹中，你可以直接执行 `tf workspace` 来打开工作区属性编辑器。在弹出的窗口中，你可以单击“高级”按钮来查看和编辑工作区属性。见图 5-10。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig10_HTML.jpg](img/483399_1_En_5_Fig10_HTML.jpg)

图 5-10  

编辑工作区

你可以使用 `tf workspace /delete workspacename;ownername` 删除工作区，如图 5-11 所示。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig11_HTML.jpg](img/483399_1_En_5_Fig11_HTML.jpg)

图 5-11  

删除工作区

你可以在 Visual Studio 的开发者命令提示符下执行 `tf msdn workspace` 以打开该命令的文档。

在本课中，我们介绍了一些可以使用 `workspace` 和 `workspaces` 命令执行的操作。你会发现这些命令对于在 TFVC 中执行管理任务非常有用。

## 第 5-3 课：运行各种命令

你已经学会了如何使用 Visual Studio 和 TFVC 添加文件、签入文件、签出文件、重命名文件等。你也可以使用命令行执行这些操作。在本课中，我们将使用上一课创建的工作区来尝试这些操作。

**先决条件**：你已完成上一课并创建了一个工作区。

打开上一课创建的 `beta1` 工作区文件夹，或者创建一个映射到 Azure DevOps 组织的新工作区。然后创建一个名为 `LearnTFVC` 的新团队项目，并使用 Team Foundation 版本控制。创建团队项目在本系列丛书的《*动手学 Azure Boards*》一书中已有说明。见图 5-12。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig12_HTML.jpg](img/483399_1_En_5_Fig12_HTML.jpg)

图 5-12  

创建团队项目

### get

打开 Visual Studio 的开发人员命令提示符，并将目录切换到 Azure DevOps 组织的工作区文件夹。我们可以使用`get`命令获取`$/LearnTFVC`的最新版本。在工作区文件夹中执行`tf get $/LearnTFVC`。见图 5-13。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig13_HTML.jpg](img/483399_1_En_5_Fig13_HTML.jpg)

图 5-13：获取最新版本

你可以使用`-version`参数来指定要获取的版本。要访问文档以了解更多关于`tf get`命令的信息，请在 Visual Studio 命令提示符中执行`tf msdn get`。由于我们已经获取了路径`$/LearnTFVC`中的最新版本，你会发现工作区文件夹中创建了一个`LearnTFVC`文件夹。见图 5-14。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig14_HTML.jpg](img/483399_1_En_5_Fig14_HTML.jpg)

图 5-14：工作区中的`LearnTFVC`文件夹

### add

在`LearnTFVC`文件夹内创建一个名为`main`的文件夹。然后，使用 Visual Studio 或 Visual Studio Code 在`main`文件夹中创建一个简单的控制台应用程序项目。现在，从`LearnTFVC`文件夹中，你可以执行`tf add *.* /recursive`将项目中的所有文件添加到源代码管理中，使这些文件成为挂起的更改。`bin`和`obj`文件夹默认会被忽略。见图 5-15。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig15_HTML.jpg](img/483399_1_En_5_Fig15_HTML.jpg)

图 5-15：运行`tf add`命令

你可以使用`tf msdn add`在 Visual Studio 开发人员命令提示符中打开文档以了解更多信息。

### checkin

从`LearnTFVC`文件夹中，执行`tf checkin /comment:"Add New Console App" /recursive`来签入所有添加的文件。你会看到一个弹出窗口，允许你关联工作项、选择文件、取消选择要签入的文件等。点击“签入”按钮。见图 5-16。

![../images/483399_1_En_5_Chapter/483399_1_En_5_Fig16_HTML.jpg](img/483399_1_En_5_Fig16_HTML.jpg)

图 5-16：运行`tf checkin`命令

点击“签入”按钮后，文件将被签入。要了解更多关于`checkin`命令的信息，请在 Visual Studio 开发人员命令提示符中执行`tf msdn checkin`。

### checkout (或 edit)

要签出文件，你可以执行`tf checkout filename`或`tf edit filename`。然后你可以对文件进行更改并签入文件。可以使用`/recursive`递归地签出给定路径文件夹中的文件，或从工作区递归地签出所有文件。有关`checkout`命令的更多信息，请在 Visual Studio 开发人员命令提示符中执行`tf msdn checkout`或`tf msdn edit`。

### rename

要重命名文件，可以使用`tf rename olditem newitem`。例如，`tf rename classx.cs classy.cs`会将`classx.cs`重命名为`classy.cs`。你可以使用`/lock`独占锁定文件，以防止其他用户签入或签出它。要打开文档以获取关于`rename`命令的更多信息，请在 Visual Studio 开发人员命令提示符中执行`tf msdn rename`。

### undo

`undo`命令是一个非常实用的命令，允许用户放弃挂起的更改。你可以使用`tf undo filename`来撤消给定文件中的挂起更改。`/workspace:workspacename`命令可以与`tf undo`一起使用，以撤销远程工作区中的更改。如果未指定工作区，则命令将作用于当前文件夹的工作区。`/workspace:workspacename;workspaceowner`可以与`tf undo`一起使用，以撤销其他用户工作区中的更改。但是，当你在远程工作区撤消更改时，在开始处理该远程工作区之前，应先在远程工作区中执行`get all`命令。`tf undo`将放弃对该工作区中的文件应用的所有锁定。

在本课中，我们探讨了用于将文件添加到 TFVC、签入和签出文件以及重命名文件的命令行选项。`tf undo` 是我们从本课中学到的一个非常实用的工具；它可以撤消在缺失工作区（由于远程计算机不可用）或由不再可用的用户拥有的工作区中的更改，从而放弃挂起的更改并移除对远程工作区中文件以及由其他用户拥有的工作区中文件的锁定。

## 总结

在本章中，我们探讨了 TFVC 中可用的几个命令。现在，你已经很好地了解了如何使用 TFVC 命令。TFVC 中还有许多其他可用命令，例如`tf lock`、`tf branch`、`tf merge`等。你可以执行`tf vc help`来获取可用的`tfvc`命令列表。然后，你可以在 Visual Studio 开发人员命令提示符中执行`tf msdn`命令，以打开有关特定命令的文档。

在下一章中，我们将探讨 Team Foundation 版本控制的安全和权限管理功能。