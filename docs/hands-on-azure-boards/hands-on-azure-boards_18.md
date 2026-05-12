# 第 10-2 课 使用工作项布局扩展

某些扩展可帮助你自定义流程模板。我们在第 5 章讨论了自定义流程，你可以向自定义流程中添加更多功能，特别是使用 Visual Studio Marketplace 中的工作项布局扩展来定制工作项表单和字段。

要搜索工作项布局扩展，首先打开继承流程模板的工作项布局（在第 5 章中已说明），然后点击“获取扩展”。见图 10-12。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig12_HTML.jpg](img/482372_1_En_10_Fig12_HTML.jpg)

图 10-12
获取工作项布局扩展

你将重定向到 Visual Studio Marketplace，其中带有特殊搜索条件 *control group tab page*，并应用了 Azure Boards 和 Cloud 筛选器。见图 10-13。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig13_HTML.jpg](img/482372_1_En_10_Fig13_HTML.jpg)

图 10-13
搜索工作项布局扩展

微软和社区成员提供了多个适用于工作项布局的扩展。让我们以添加“Color picklist control”扩展为例，看看它是如何工作的。要安装该扩展，请点击扩展卡片，然后在打开的扩展页面中点击“Get it free”。然后按照我们在第 10-1 课中讨论的方式进行安装。扩展安装完成后，你会在流程页面的 `Layout` 选项卡上看到新增的菜单项“Add custom control”。见图 10-14。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig14_HTML.jpg](img/482372_1_En_10_Fig14_HTML.jpg)

图 10-14
添加自定义控件

当你点击“Add custom control”时，会打开一个对话框，你可以选择已安装的“Color picklist control”扩展。见图 10-15。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig15_HTML.jpg](img/482372_1_En_10_Fig15_HTML.jpg)

图 10-15
添加“Color picklist control”扩展

在对话框的 `Options` 选项卡中，你可以选择要应用“Color picklist control”扩展的字段。让我们选择 `Priority` 字段，并指定标签和颜色。见图 10-16。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig16_HTML.jpg](img/482372_1_En_10_Fig16_HTML.jpg)

图 10-16
颜色选择列表字段的选项

在对话框的 `Layout` 选项卡中，我们将 `Priority` 字段设置为显示在详细信息页面的规划部分。见图 10-17。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig17_HTML.jpg](img/482372_1_En_10_Fig17_HTML.jpg)

图 10-17
颜色选择列表的布局

由于已为 `Priority` 字段添加了自定义扩展控件，因此可以在工作项布局中隐藏默认的 `Priority` 字段。见图 10-18。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig18_HTML.jpg](img/482372_1_En_10_Fig18_HTML.jpg)

图 10-18
隐藏默认字段

通过此更改，用户故事工作项的 `Priority` 字段将显示为彩色选择列表。该扩展使用并扩展了默认的 `Priority` 字段，以引入颜色。见图 10-19。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig19_HTML.jpg](img/482372_1_En_10_Fig19_HTML.jpg)

图 10-19
用户故事工作项中作为颜色选择列表的 Priority 字段

在本课中，我们讨论了如何将自定义布局控件作为扩展添加到 Azure Boards 以增强工作项布局，并实际操作了其中一种扩展来了解其工作原理。你可以添加更多扩展，进一步增强 Azure Boards 中流程的自定义体验。

## 第 10-3 课 使用其他几个有用的扩展

Visual Studio Marketplace 上为 Azure Boards 提供了许多有用的扩展。在本课中，你将简要了解几个流行的扩展，以理解它们为 Azure Boards 带来的价值。



### 交付计划

一旦安装位于 [`https://marketplace.visualstudio.com/items?itemName=ms.vss-plans`](https://marketplace.visualstudio.com/items%253FitemName%253Dms.vss-plans) 的 `Delivery Plans` 插件（扩展），你就会看到在 `Boards` 部分新增了一个 `Plans` 选项卡。见图 10-20。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig20_HTML.jpg](img/482372_1_En_10_Fig20_HTML.jpg)

图 10-20  
Plans 选项卡

那么，究竟在哪些场景下可以使用这个工具，它又能提供什么级别的信息呢？有时，两个或多个团队会共同参与同一个项目，这可能是由于项目的复杂性，也可能是为了加快交付速度。你的项目群经理/产品负责人希望能够看到项目的全貌。

你可以轻松地创建一个交付计划。无需进行查询，你可以直接使用积压工作（backlog）中的现有信息。要使此工具正常工作，你必须首先设置好团队和发布节奏。同时，你还需要将工作项分配给各个团队。一旦这些准备工作就绪，创建交付计划就非常容易了。只需点击 `"New plan"` 按钮即可创建一个新计划。见图 10-21。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig21_HTML.jpg](img/482372_1_En_10_Fig21_HTML.jpg)

图 10-21  
New plan

这个插件的优点在于你可以创建多个计划，这使其成为产品管理的理想工具。通常，对于产品管理，你需要一个当前计划和一个未来计划，未来计划提供信息以回答最终用户的查询。那么，让我们回到多个团队共同参与同一个项目的场景。当你尝试创建计划时，可以指定要在计划中包含的团队项目、团队和积压工作级别。此外，你还可以指定筛选条件。见图 10-22。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig22_HTML.jpg](img/482372_1_En_10_Fig22_HTML.jpg)

图 10-22  
创建交付计划

创建计划后，你会看到计划包含了来自每个团队的积压工作项（如果你选择了包含多个团队项目，甚至还会包含来自多个团队项目的项）。计划页面上还提供了一些其他功能。见图 10-23。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig23_HTML.jpg](img/482372_1_En_10_Fig23_HTML.jpg)

图 10-23  
交付计划

1.  你可以选择一个交付计划。
2.  你可以将一个计划添加到收藏夹列表。
3.  你可以缩放计划视图。
4.  你可以打开计划的设置。
5.  你可以在计划中启用附加筛选器，以使用不同的工作项集来可视化计划。
6.  你可以将计划设置为全屏。
7.  你可以筛选条件窗格。
8.  这里列出团队项目中的各个团队。
9.  你可以从计划中添加新的工作项。

当你设置好计划后，它看起来会与图 10-24 类似。

在交付计划设置中，除了可以修改计划的团队项目、团队、积压工作和筛选条件外，你还可以添加标记来指定里程碑，例如发布截止日期。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig24_HTML.jpg](img/482372_1_En_10_Fig24_HTML.jpg)

图 10-24  
标记

此外，你还可以使用设置来定制卡片在交付计划中的显示方式。见图 10-25。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig25_HTML.jpg](img/482372_1_En_10_Fig25_HTML.jpg)

图 10-25  
交付计划中的卡片字段

保存后，标记和卡片定制将应用于交付计划。见图 10-26。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig26_HTML.jpg](img/482372_1_En_10_Fig26_HTML.jpg)

图 10-26  
交付计划标记

你可以使用交付计划，通过直接从计划中拖放工作项，将其移动到所需的迭代中。当创建包含多个团队的计划以获取项目的整体视图时，交付计划为项目经理提供了有用且有价值的信息，这使得 `Delivery Plans` 插件成为 `Azure Boards` 中一个无价的扩展。

### 评估

评估工作是项目交付的重要组成部分。在敏捷开发中，赋能团队并确定他们的速率（即他们在一次迭代中可以交付多少工作量）尤为关键。对于常规敏捷/Scrum 实践中的积压工作项，你已经熟悉使用相对大小进行估算。工作项字段 `Story Points/Effort/Size` 用于记录积压工作项的相对大小。由 `Microsoft DevLabs` 开发的 `Estimate` 扩展非常有效，并且能与积压工作项良好集成，方便在积压工作上玩规划扑克（ [`https://marketplace.visualstudio.com/items?itemName=ms-devlabs.estimate`](https://marketplace.visualstudio.com/items%253FitemName%253Dms-devlabs.estimate) ）。让我们来看看如何使用这个扩展来评估工作项。

你可以通过在积压工作中选择工作项，然后在右键菜单中点击 `"Estimate work item(s)"` 来启动一个评估会话。见图 10-27。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig27_HTML.jpg](img/482372_1_En_10_Fig27_HTML.jpg)

图 10-27  
启动评估工作项会话

你可以为评估会话命名，并选择是按大小还是按默认卡片数量来使用尺寸卡片。然后以在线或离线模式创建会话。见图 10-28。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig28_HTML.jpg](img/482372_1_En_10_Fig28_HTML.jpg)

图 10-28  
新建评估会话

或者，你也可以转到 `Estimate` 选项卡并创建一个新会话。在新会话中，你可以选择一个查询来获取待评估的工作项，或者使用一个迭代来选择工作项。见图 10-29。如果你想使用工作项选项，你必须从积压工作中选择工作项，然后使用前面介绍的右键菜单。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig29_HTML.jpg](img/482372_1_En_10_Fig29_HTML.jpg)

图 10-29  
从 Estimate 页面开始新的评估会话

无论采用哪种方式，一旦会话开始，其他团队成员就可以通过 `Estimate` 页面加入现有的评估会话。团队加入后，你们可以开始讨论用户故事，每个成员都可以投票。在其他所有人投票完成或会话发起人揭示投票结果之前，其他成员的投票值将保持隐藏。见图 10-30。在离线模式下，个人可以在分析工作项后按自己的意愿投票。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig30_HTML.jpg](img/482372_1_En_10_Fig30_HTML.jpg)

图 10-30  
为用户故事投票

一旦投票结果被揭示，你可以从已投票的值中选择一张卡片作为评估结果应用于该工作项，或者提供自定义值并将其作为评估结果保存到工作项。见图 10-31。如果需要，你可以点击一个用户故事为其开启新一轮投票。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig31_HTML.jpg](img/482372_1_En_10_Fig31_HTML.jpg)

图 10-31  
将评估结果保存到用户故事

`Estimate` 扩展非常实用，因为它可以帮助敏捷/Scrum 团队轻松地确定积压工作的大小，尤其是其支持的离线模式。



### 功能时间线与史诗路线图

借助位于 `https://marketplace.visualstudio.com/items?itemName=ms-devlabs.workitem-feature-timeline-extension` 的扩展，可以在冲刺日历中直观地展示组合待办事项列表层级的功能与史诗。该扩展有助于追踪功能的进度，为你提供规划功能的工具，并展示史诗的路线图。请将该扩展安装到你的 `Azure DevOps` 组织中，然后我们来看看它是如何工作的。

安装扩展后，可以点击 `Boards` 部分中 `Backlogs` 页面的 `Feature Timeline` 选项卡。见图 10-32。

```
![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig32_HTML.jpg](img/482372_1_En_10_Fig32_HTML.jpg)
```

**图 10-32**  
功能时间线

```
![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig33_HTML.jpg](img/482372_1_En_10_Fig33_HTML.jpg)
```

**图 10-33**  
时间线中的功能规划

1.  这是一张史诗卡片。点击标题将打开史诗工作项。
2.  你可以通过从侧边面板（选中 `Plan Features` 框时会打开）拖拽功能，将其添加到时间线中。
3.  你可以在功能卡片中显示故事详情，如 #8 所示。
4.  你可以将故事进度显示为已完成的故事数量，或已完成估算值与总估算值的对比。你可以从此下拉菜单中选择选项。
5.  你可以选择时间范围，在时间线中显示已关闭的功能。
6.  这是迭代日历。
7.  这是一张功能卡片。你可以拖拽卡片的右边缘，将功能扩展到下一个迭代。点击标题将打开功能工作项。
8.  这是功能内故事的进度。点击进度将打开功能规划卡片对话框。在此对话框中，你可以将故事从待办事项列表拖放到迭代中，将故事拖拽到不同迭代或拖回待办事项列表，以及设置功能的起始和结束迭代。见图 10-33。点击故事或 Bug 的标题将打开相应的工作项表单。

该扩展还会在 `Azure Boards` 中添加一个名为 `Epic Roadmap` 的选项卡，用于追踪一个史诗在跨多个团队处理的多个功能中的进度。见图 10-34。

```
![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig34_HTML.jpg](img/482372_1_En_10_Fig34_HTML.jpg)
```

**图 10-34**  
史诗路线图选项卡

1.  你可以选择史诗，以查看跨多个团队的路线图。
2.  你可以设置路线图要显示的冲刺数量。
3.  功能卡片详情将显示进度，如 #8 所示。
4.  你可以通过故事数量或估算规模值来追踪进度。
5.  你可以设置不同团队的区域路径。
6.  这是迭代日历。
7.  这是一张功能卡片。可以从右侧拖拽该卡片以扩展到下一个迭代。点击标题将打开该功能。
8.  这是功能的进度，显示故事数量或估算值的进度。点击进度将打开一个功能时间线规划对话框，允许你将故事拖放到功能的不同迭代中，并设置功能的起始和结束迭代，如图 10-33 所示。

功能时间线和史诗路线图对于可视化并规划团队进度非常有用，尤其是史诗路线图，它能让你有机会追踪跨多个团队处理的史诗的进度。

在本课中，我们讨论了一些非常有用且能增强 `Azure Boards` 功能的扩展。`Visual Studio Marketplace` 中还有许多适用于 `Azure Boards` 的其他扩展，你可以根据团队需求尝试它们，并为 `Azure Boards` 增加更多功能。

### 注意

除了使用现有的扩展，你还可以为 `Azure DevOps` 构建自己的扩展。有关构建自定义扩展的更多信息，请访问 `https://docs.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops`。



## 第 10-4 课：将 GitHub 链接到 Azure Boards

GitHub 是微软旗下子公司，提供云托管服务，可免费处理源代码管理，并支持无限的公共和私有仓库。若免费使用私有仓库，则限制最多三位贡献者，但付费后可添加更多贡献者。你可以将 Azure Boards 集成到 GitHub 中，以便在 GitHub 中处理仓库时，使用 Azure Boards 跟踪项目工作。让我们来看看这种集成是如何运作的。

**先决条件**：你需要熟悉 GitHub 的操作，并拥有一个包含代码的 GitHub 仓库，且该代码需要与 Azure Boards 集成。

前往 GitHub Marketplace 并搜索 `Azure`。你应在搜索结果中看到 `Azure Boards`。点击 `Azure Boards`。见图 10-35。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig35_HTML.jpg](img/482372_1_En_10_Fig35_HTML.jpg)

图 10-35

GitHub Marketplace 中的 Azure Boards

在打开的页面上，点击“Set up a plan”按钮。然后点击“Install it for free”按钮。见图 10-36。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig36_HTML.jpg](img/482372_1_En_10_Fig36_HTML.jpg)

图 10-36

免费安装

然后点击下一页上出现的“Complete order and begin installation”按钮。见图 10-37。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig37_HTML.jpg](img/482372_1_En_10_Fig37_HTML.jpg)

图 10-37

开始安装

在下一页，选择你想要与 Azure Boards 集成的仓库，然后点击 `Install & Authorize` 按钮。见图 10-38。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig38_HTML.jpg](img/482372_1_En_10_Fig38_HTML.jpg)

图 10-38

安装并授权

下一页将要求你确认 GitHub 密码以继续。提供密码并点击“Confirm password”按钮。系统会提示你使用凭据登录 Azure DevOps。登录并继续。然后在加载的下一页中，你可以创建或选择一个新的 Azure DevOps 组织和一个团队项目。选择现有项目或提供名称创建新项目后，点击 `Continue`。见图 10-39。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig39_HTML.jpg](img/482372_1_En_10_Fig39_HTML.jpg)

图 10-39

设置 Azure Boards

然后，你将被导航到 Azure Boards，并能够创建新的用户故事、创建新的拉取请求，以及在 GitHub 中添加 Azure Boards 徽章。让我们继续这些步骤。见图 10-40。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig40_HTML.jpg](img/482372_1_En_10_Fig40_HTML.jpg)

图 10-40

创建工作项和拉取请求以添加 Boards 徽章

完成这两个步骤后，你可以通过点击“View work item”查看工作项。见图 10-41。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig41_HTML.jpg](img/482372_1_En_10_Fig41_HTML.jpg)

图 10-41

查看工作项

如图 10-41 所述，在 GitHub 中，你可以使用工作项 ID 前的 `AB#` 前缀来引用 Azure Boards 中的任何工作项。这将把提交和拉取请求与 Azure Boards 中的工作项关联起来。一旦你打开上一步创建的工作项，就可以看到有一个提交和一个拉取请求已链接到该工作项。见图 10-42。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig42_HTML.jpg](img/482372_1_En_10_Fig42_HTML.jpg)

图 10-42

链接到 GitHub 的工作项

你可以点击任意链接导航到提交或拉取请求。点击“Pull request”链接。你可以看到其中提到了 `Fixes AB#*workitemID*`。通过合并完成拉取请求。见图 10-43。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig43_HTML.jpg](img/482372_1_En_10_Fig43_HTML.jpg)

图 10-43

合并拉取请求

可以在拉取请求或提交中使用 `fix`、`fixes` 和 `fixed` 这些词，以便在合并拉取请求时自动关闭 Azure Boards 中的工作项。点击“Merge pull request”并确认合并以完成拉取请求。当 Azure Boards 工作项刷新后，你可以看到它已自动关闭。见图 10-44。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig44_HTML.jpg](img/482372_1_En_10_Fig44_HTML.jpg)

图 10-44

通过合并拉取请求关闭的工作项

在 GitHub 中，你可以看到自述文件已添加了 Azure Boards 状态徽章。见图 10-45。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig45_HTML.jpg](img/482372_1_En_10_Fig45_HTML.jpg)

图 10-45

GitHub 中的 Boards 状态徽章

你也可以从 Azure Boards 的项目设置中创建从 Azure Boards 到 GitHub 的连接。因为你已将 Azure Boards 与 GitHub 仓库链接，所以会在当前项目中看到一个现有链接。见图 10-46。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig46_HTML.jpg](img/482372_1_En_10_Fig46_HTML.jpg)

图 10-46

将 GitHub 与 Azure Boards 链接

1. 这允许你添加一个新的 GitHub 连接。系统会提示你输入 GitHub 凭据，然后你可以创建连接并添加仓库。

2. 你可以添加更多仓库。见图 10-47。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig47_HTML.jpg](img/482372_1_En_10_Fig47_HTML.jpg)

图 10-47

添加仓库

3. 你可以移除任何已连接的仓库。

4. 你可以从 Azure Boards 中移除 GitHub 连接。

从 Azure Boards 建立与 GitHub 的连接后，你可以打开任何工作项，并从工作项表单的“开发”组中链接一个 GitHub 提交或拉取请求。见图 10-48。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig48_HTML.jpg](img/482372_1_En_10_Fig48_HTML.jpg)

图 10-48

向工作项添加 GitHub 链接

你可以从下拉菜单中添加或选择一个 GitHub 提交或 GitHub 拉取请求，并使用 URL 将其链接到工作项。见图 10-49。

![../images/482372_1_En_10_Chapter/482372_1_En_10_Fig49_HTML.jpg](img/482372_1_En_10_Fig49_HTML.jpg)

图 10-49

链接 GitHub 提交

在 GitHub 中，你可以通过使用 `AB#*workitemID*` 提及工作项来将提交或拉取请求链接到工作项。在提交中使用 `fix`、`fixes` 或 `fixed` 后跟 `AB#*workitemID*`，将使该工作项在通过拉取请求合并到主分支时自动完成。

在本课中，我们讨论了如何将 GitHub 与 Azure Boards 集成。使用 Azure Boards 跟踪你在 GitHub 中项目的工作，将极大地改善你使用 GitHub 的工作方式。



## 总结

在本章中，我们讨论了如何使用扩展来增强 Azure Boards 的功能和特性。此外，我们还详细探讨了几个有用的扩展。另外，我们还讨论了如何将 Azure Boards 与 GitHub 集成，以便在 GitHub 和 Azure Boards 中提供丰富的体验。

在本书中，我们从入门开始，详细讨论了 Azure Boards，包括如何为小型和大型团队进行配置以及如何进行自定义。我们讨论了 Azure Boards 的报告和可视化功能，使您的团队能够跟踪项目进度。此外，我们还介绍了安全性和管理，以及如何使用 REST API 和命令行。本书全面介绍了 Azure Boards 的功能，以及如何使用它们来有效地规划并跟踪团队的工作。

在本系列的下一本书中，我们将探讨 Azure DevOps 的源代码控制功能。*《深入浅出 Azure Repos》* 将结合实际示例，详细讲解 Team Foundation 版本控制（TFVC）和 Azure Git Repos。

