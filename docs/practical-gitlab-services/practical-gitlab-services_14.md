# 11. 总有 API 可用

到目前为止，我们所做的一切几乎都是直接通过 GitLab UI 或远程使用 Git 命令完成的。但是，有时候，作为开发者或管理员，您可能希望创建自动化脚本来执行 GitLab 通过其 UI 未提供的日常维护任务。针对这些情况，GitLab 提供了一个应用程序编程接口 (API)。实际上，GitLab 提供两种 API：REST API 和 GraphQL API。

在本章中，我们将介绍 GitLab 提供的这两种 API 以及如何在脚本中使用它们。我们还将介绍交互式 GraphiQL 工具，您可以使用它来构建 GraphQL 查询。最后，我们将介绍 GraphQL 参考文档的结构，因为一开始翻阅它可能有点棘手。

## 介绍 GitLab REST API

GitLab REST API 是 GitLab 提供的两种 API 之一，另一种是 GitLab GraphQL API。REST API 是这两种技术中较老的一个，也是我们将首先重点介绍的。



### GitLab UI 与 REST API URL 的区别

当我们为“MyShellPipeline”项目配置包管理器时，你可能已经注意到 Maven 用于访问我们仓库中包的 URL 看起来很奇特。对于“MyShellPipeline”仓库，其 URL 如下所示：

*   [`https://gitlab.com/api/v4/projects/43262679/packages/maven`](https://gitlab.com/api/v4/projects/43262679/packages/maven)

这个 URL 与你通常通过 GitLab UI 访问页面时看到的 URL 不同。例如，以下 URL 显示了“MyShellPipeline”项目的项目概览页面：

*   [`https://gitlab.com/paintertraining/myshellpipeline`](https://gitlab.com/paintertraining/myshellpipeline)

这两个 URL 的主要区别在于仓库 URL 中包含 `/api/v4`，而项目概览 URL 中没有。仓库 URL 是 GitLab REST API 的一个示例。除了 URL 中使用 `/api` 之外，`/v4` 表示这是 GitLab REST API 的第四个版本。之前的 API 版本随着时间的推移已经演变，并且在最新版本的 GitLab 中不再可用。保留 `/v4` 是为了应对未来可能出现的新版 API。

### GitLab UI 与 REST API 响应的区别

另一个区别是返回给 Web 浏览器的内容不同。图 11-1 显示了“MyShellPipeline”项目页面发送给浏览器的页面源代码。在这里，我们看到该项目页面返回的内容是一个 HTML 文档，你的浏览器会解析它以提供你所看到的可视化元素。

![](img/621646_1_En_11_Fig1_HTML.jpg)

My Shell Pipeline 项目页面截图。它显示了发送给浏览器的 HTML 文档。使用的标题是 “Painter Training slash my shell pipeline dot git”。一个 API URL 返回的是发送给浏览器的原始数据结果。使用了诸如 `link`、`meta` 和 `script` 等属性。

**图 11-1** — MyShellPipeline 项目的浏览器页面源代码

然而，API URL 返回的内容则完全不同。图 11-2 显示了使用不包含 `/maven` 部分的 API URL 所得到的结果。你在浏览器中看到的是 API URL 返回的 JSON 文档。请注意，不同的浏览器显示方式可能会有所不同。这个 JSON 文档告诉我们，仓库中存在一个包，其 ID 为 `14296434`，名称为 `com/mycompany/app/my-app`，包类型为 “maven” 等等。

![](img/621646_1_En_11_Fig2_HTML.jpg)

JSON 文档页面截图。它显示了使用不含 maven 片段的 API URL 所返回的结果。仓库中包含包 `14296434`、`com/mycompany/app/my-app`，归类为 maven 包类型，并在屏幕上突出显示了原始数据和美观打印格式。

**图 11-2** — API URL 返回的 JSON 文档

### REST API 基础

你可以在 [`https://docs.gitlab.com/ee/api/rest/`](https://docs.gitlab.com/ee/api/rest/) 找到 GitLab REST API 的完整文档。那里有大量内容需要消化，因此我们将在此介绍一些基础知识，让你熟悉如何使用它。首先介绍一些历史背景。REST API 的开发目的是使用 HTTP 协议，通过标准的 HTTP 方法（`GET`、`PUT`、`POST` 和 `DELETE`）来检索和推送信息。这与其他 API（例如使用 XML 请求和检索数据的 SOAP API）形成对比。GitLab 采用 REST 是因为它比 SOAP 更容易使用。

使用 GitLab 的 REST API 的一个优点是，你可以使用 Web 浏览器通过 HTTP `GET` 方法探索资源检索，这是在浏览器中输入 URL 时的默认模式。使用浏览器也很方便，因为身份验证是内置的（当然，前提是你已登录 GitLab）。我们将利用 Web 浏览器的这个功能来测试一些基本查询；我们将在后续章节中探讨如何在浏览器之外使用 REST API。

需要注意的是，就像某些功能取决于你使用的 GitLab 许可证层级一样，某些 API 请求也取决于许可证层级。此外，有些请求需要管理员访问权限，或者根据你的角色受到限制。你的角色还将决定 JSON 文档中返回的内容，因此并非每个人都会看到相同的结果。这些限制在 GitLab API 文档中都有明确说明。

### GitLab REST API 资源

对于 REST API，GitLab 定义了三种类型的资源：项目、群组和独立资源。你可以根据 URL 中 `/api/v4` 部分之后出现的内容来判断正在使用哪种资源类型。项目资源以 `/projects` 开头，群组资源以 `/groups` 开头。独立资源是所有不以 `/projects` 或 `/groups` 开头的其他资源；例如，用户资源以 `/users` 开头。如果你仅以资源类型作为 URL 的结尾，通常你会获得你可访问的所有资源的列表。图 11-3 显示了我可以从 `gitlab.com` 访问的群组列表，在我的例子中是 “PainterTraining” 和 “Special Projects”。

![](img/621646_1_En_11_Fig3_HTML.jpg)

原始数据文档页面截图。它显示了 GitLab.com 上可用的群组，具体是 Painter Training 和 Special Projects。分配的 ID 为 `62582142`，可见性状态为私有，要求双因素身份验证，禁用了电子邮件通知，父 ID 为 null。

**图 11-3** — 群组列表 API 响应

### 通过 URL 端点限制资源

你可以在资源类型后添加资源 ID 来限制资源。例如，图 11-4 显示了特指 ID 为 `62582142` 的群组的结果。请注意，此处提供的信息比之前的“所有群组”请求更多。这样做是为了减少“所有群组”查询返回的信息量。想象一下，如果所有群组查询为每个群组都返回所有项目，JSON 文档会变得多么庞大。所有群组查询只返回足够的信息，以便你可以根据这些信息过滤群组，然后逐个“深入”到特定群组以访问它们的项目。

![](img/621646_1_En_11_Fig4_HTML.jpg)

原始数据文档页面截图。它显示了特指 ID 为 `62582142` 的群组的结果。可见性状态为私有，要求双因素身份验证，禁用了电子邮件通知。父 ID 为 null，子群组创建级别为维护者，无 LDAP。

**图 11-4** — 群组详情 API 响应

### 通过 URL 参数限制结果

你还可以使用特定于资源的 URL 参数来限制 API 结果。例如，在之前显示的群组列表中，你会获得所有你有权访问的群组，包括子群组。如果你有很多群组，你可能只想查看顶级群组。为此，你可以添加 `top_level_only` 参数，如图 11-5 所示。参数遵循标准的 URL 参数约定，问号（`?`）标记参数的开始，当有多个参数时，用 & 符号（`&`）分隔每个参数。

![](img/621646_1_En_11_Fig5_HTML.jpg)

原始数据文档页面截图。API 响应显示了群组的顶级。ID 号为 `62582142`，可见性为私有，双因素身份验证已禁用，电子邮件通知已禁用，父 ID 为 null，子群组创建级别为维护者，无 LDAP 访问权限。

**图 11-5** — 仅限顶级群组的 API 响应



### 通过 URL 端点请求额外信息

参数用于筛选结果，而某些资源则使用额外的端点来提供补充信息。例如，图 11-6 展示了如何通过添加 `"subgroups"` 端点来列出指定组的所有子组。图 11-7 则展示了如何使用 `"deploy_tokens"` 端点来列出指定组的所有部署令牌。

![](img/621646_1_En_11_Fig7_HTML.jpg)

原始数据文档页面的截图，展示了使用 `deploy_tokens` 端点列出特定组的已部署令牌列表。ID 为 1994221，名称为 `group_deploy_token`，用户名为 `GitLab-deploy-token-199422`。到期日期设置为 `null`。

**图 11-7** 从组 API 响应中获取的部署令牌列表

![](img/621646_1_En_11_Fig6_HTML.jpg)

原始数据文档页面的截图，展示了使用 `subgroups` 端点列出特定组的子组。它具有私有可见性、禁用了双因素认证和邮件通知、父级 ID 为 `null`，允许维护者级别创建子组，且无 LDAP 访问权限。

**图 11-6** 从组 API 响应中获取的子组列表

### URL 端点模式

请注意，这种先返回项目列表，再通过 `id` 显示项目详情的端点模式可以延续使用。例如，图 11-8 展示了如何使用 `members` 端点列出特定组的所有成员。在此示例中，`"PainterTraining"` 组有两名成员：我和 Heidi。将我的 `id` 附加到 `members` 端点末尾，即可获取关于我个人的详细信息，如图 11-9 所示。

![](img/621646_1_En_11_Fig9_HTML.jpg)

原始数据文档页面的截图，展示了将作者 ID 添加到成员端点 URL 末尾的情况。ID 为 13483402，用户名为 `je_painter`，姓名为 `Jeff Painter`。到期日期为 `null`，访问级别为 50，成员资格状态为 `active`。

**图 11-9** 组成员详情 API 响应

![](img/621646_1_En_11_Fig8_HTML.jpg)

原始数据文档页面的截图，展示了通过 `members` 端点列出特定组所有成员的情况。`PainterTraining` 组有两名成员：作者和 Heidi，其 ID 分别为 13483402 和 13990449。两个 ID 的成员资格状态均为 `active`。

**图 11-8** 组成员列表 API 响应

### 对响应进行分页

在之前的示例中，返回的资源数量很少：两个组、两名组成员、一个部署令牌等。在这些情况下，返回的 JSON 文档大小是合理的。但如果某个资源包含大量项目，比如 100 个或更多呢？你可以想象，在给定的 HTTPS 请求中，JSON 文档会变得相当庞大，创建和下载速度也会变慢。针对这些情况，GitLab API 采用了分页概念，即每个请求只返回整体结果中的一小部分。图 11-10 展示了 `"projects"` 资源返回的内容。

![](img/621646_1_En_11_Fig10_HTML.jpg)

原始数据文档页面的截图，显示了与项目类别相关的输出。ID 为 45862721，描述为 `my awesome project`，名称为 `pipeline-independent-relationship-b5d5b52d74d04d74`，默认分支名称为 `main`。

**图 11-10** 项目列表 API 响应

首先，请注意这个请求返回的内容比我预期的要多得多；它返回了所有我有访问权限但不是其成员的项目。而且数量非常多。你从这张截图中看不到，但实际上只返回了 20 个项目，而且没有一个是我创建的。这就是分页功能在起作用。我们如何判断是否是这种情况？又如何知道我们当前在哪一页？事实证明，这些信息是通过 HTTP 响应头返回的，如图 11-11 所示。在这里，我们看到了各种属性，告诉我们每页有多少项（`x-per-page`）、当前在第几页（`x-page`）以及下一页和上一页是什么（`x-next-page` 和 `x-prev-page`）。

![](img/621646_1_En_11_Fig11_HTML.jpg)

原始头部数据文档页面的截图，显示了多种提供每页项目数量信息的属性，例如 `x-per-page` 设为 20，当前页 `x-page` 为 1，以及由 `x-next-page`（值为 2）和 `x-prev-page`（值为 `null`）指示的后续页和前一页。

**图 11-11** 项目列表 API 响应头

### 检索其他页面

既然我们已经知道结果被分页了，那如何查看其他页面呢？为此，我们使用 `page` 参数，如图 11-12 所示。此查询返回的 JSON 文档包含接下来的 20 个项目。图 11-13 显示了第二页请求的各种页面属性值。当 `x-next-page` 没有值时，你就知道已经到达最后一页了，就像我们在第一页看到 `x-prev-page` 没有值一样。显然，通过 Web 浏览器这样翻页是很痛苦的。我们将在讨论如何利用 `curl` 等工具在 Web 浏览器之外使用 GitLab REST API 时，讲解如何自动化分页过程。

![](img/621646_1_En_11_Fig13_HTML.jpg)

原始头部数据文档页面的截图，显示了第二页的属性，提供了该页项目数量的信息，例如 `x-per-page` 设为 20，当前页 `x-page` 为 2，以及由 `x-next-page`（值为 3）和 `x-prev-page`（值为 1）指示的后续页和前一页。

**图 11-13** 项目列表 API 响应头（第二页）

![](img/621646_1_En_11_Fig12_HTML.jpg)

原始数据文档页面的截图，显示了查询返回的 JSON 文档，其中包含接下来的 20 个项目。ID 为 45862840，描述涉及一个包含带有安全发现的 MR 管线的项目，默认分支名称为 `main`。

**图 11-12** 项目列表 API 响应（第二页）

如果你想知道，有一种方法可以过滤出我作为成员的项目。图 11-14 展示了如何使用 `membership` 参数创建这个列表。虽然此截图中未显示，但返回的 JSON 文档只列出了我到目前为止创建的五个项目，无需分页。

![](img/621646_1_En_11_Fig14_HTML.jpg)

原始数据文档页面的截图，显示了通过 `membership` 参数生成列表的过程。ID 为 45279318，描述为 `null`，名称为 `my registry project`，默认分支名称为 `main`。JSON 文档显示了所有已创建的 5 个项目。

**图 11-14** 指定成员的项目列表 API 响应



### 独立资源示例

我们已经探讨了一些组和项目资源，现在简要看一下独立资源类别。这个类别包括所有不直接与组或项目关联的资源。“用户”（`users`）资源就是其中之一。当仅使用 `/users` 端点时，你会列出 `gitlab.com` 或自管理站点上的所有用户。与项目类似，它会使用分页机制返回结果。这里我不展示分页，而是通过搜索我的名字来过滤结果¹。结果如图 11-15 所示。由于 URL 中不能直接使用空格，我必须使用特殊的 `%20` 编码来表示空格。可能会让你感到惊讶（也让我很惊讶）的是，在 `gitlab.com` 站点上竟有两位以我名字注册的用户。原来，这两位确实都是我本人。用户名 `jepainte` 是我的工作用户名；而 `jepainter` 则是我当前的个人用户账户。

![](img/621646_1_En_11_Fig15_HTML.jpg)

*原始数据文档页面的截图。搜索功能按作者姓名过滤结果。ID 为 2417685 和 13483602，用户名为 `j e painter`，姓名为 Jeff Painter。状态为激活，网页 URL 为 `https://gitlab.com/j e painter`。*

**图 11-15** – 用户搜索 API 响应

我通过网页浏览器使用 API 的最后一个示例如图 11-16 所示。由于我不是 `gitlab.com` 站点的管理员，该查询只返回了我的个人访问令牌。你可能会认为访问这些令牌需要通过用户资源，例如 `/users/6384121/personal_access_tokens`。奇怪的是，并非如此。然而，创建个人访问令牌确实会经过那个端点，但你必须具有管理员身份才能创建令牌。所有其他与个人访问令牌相关的操作（例如检索或撤销令牌）都使用 `/personal_access_tokens` 资源。

![](img/621646_1_En_11_Fig16_HTML.jpg)

*原始数据文档页面的截图。它展示了作者通过网页浏览器使用 API 的最后一个示例。ID 为 6184121 和 6184136，名称为 `jp hyphen registry hyphen token`，作用域包括读取仓库、写入仓库和写入仓库。*

**图 11-16** – 个人访问令牌 API 响应

我们已经了解了如何通过浏览器发出 REST API 请求。下一节将描述如何使用名为 `curl` 的 Linux 工具发出 REST API 请求。

## 使用 Curl 进行 REST 操作

虽然通过网页浏览器运行 GitLab REST API 查询很有用，但这并非 API 的实际使用方式。毕竟，API 中的 P 代表的是“编程”（Programming），所以从 GitLab Web 界面之外的编程环境中发起查询是合理的。有许多方法可以发起查询，尤其是使用 Java 或 Python 等编程语言。使用这些语言需要深入理解它们提供的库或模块，以便发出 HTTP 请求并处理 JSON 文档。因此，我们不通过上述接口查询 GitLab API，而是使用标准的 Unix/Linux `curl` 命令。这也是 GitLab API 文档中描述的方法。

### 设置身份验证以发起 API 请求

为了通过 `curl` 发起 API 请求，我们需要设置身份验证以允许请求。我们之前通过网页浏览器时不需要这么做，因为登录 `gitlab.com` 时，身份验证是通过 cookies 在后台处理的。查看文档，API 有若干种可用的身份验证机制。GitLab 免费版为我们提供的一种机制是个人访问令牌。对于 GitLab 付费版本，我们还可以使用组和项目访问令牌；它们的使用方式与个人访问令牌并无不同。请注意，我们曾用于访问包和容器镜像仓库的组和项目部署令牌不能在此上下文使用，因为它们的授权仅限于那些镜像仓库和 Git 仓库。

在前一章中，我创建了一个个人访问令牌来访问包和容器镜像仓库。然而，那个令牌不能用于查询 API，因为我们将其权限限制在了 Git 仓库和各种镜像仓库。图 11-17 展示了如何创建一个专门用于 API 访问的个人访问令牌。这里，我仅选择了“api”选项，以启用通过 REST API 的读写访问。虽然创建一个拥有所有完全访问权限的令牌很诱人，但通常良好的做法是创建具有不同授权范围的单独令牌，以防令牌泄露。

![](img/621646_1_En_11_Fig17_HTML.jpg)

*个人访问令牌页面的截图。它展示了专门为 API 访问创建个人访问令牌的过程。左侧的“用户设置”和“访问令牌”选项被高亮显示，并选择了“API”选项以启用通过 REST API 的读写访问。*

**图 11-17** – 用于 API 创建的个人访问令牌

### 使用 Curl 进行一个简单的 REST API 查询

创建好新的访问令牌后，让我们用 `curl` 发起一个简单的查询，列出我有权限访问的组，就像我们在第一个网页浏览器查询中所做的那样。图 11-18 展示了 `curl` 查询及其结果。我选择使用 `PRIVATE-TOKEN` 标头方法来传递我的个人访问令牌，而不是将其作为查询参数传递，因为我更喜欢这种方法。身份验证只需传递个人访问令牌（在本例中部分模糊处理）；无需指定用户名，因为 GitLab 可以从令牌中确定用户名。

![](img/621646_1_En_11_Fig18_HTML.jpg)

*Linux 页面上的 API 请求截图。它展示了一个使用 `PRIVATE-TOKEN` 标头进行身份验证的 `curl` 查询，个人访问令牌部分模糊。用户名从令牌中提取。描述为 null，可见性为私有，访问已启用为 true。*

**图 11-18** – 使用 `curl` 的 API 请求（在 Linux 中）

`curl` API 请求的结果是包含 JSON 文档的单个文本行。它以这种扁平化形式返回，而不是以美化打印形式，因为预期是由程序而非用户使用。不幸的是，这种扁平化形式对于我们检查结果来说用处不大。那么，有没有办法美化打印结果，以便我们更好地查看 JSON 文档结构呢？虽然 `curl` 有很多命令行选项，但美化打印 JSON 文档并非其功能之一²。

### 使用 `jq` 处理 JSON 响应

在处理 JSON 文档方面，原来还有另一个极其有用的 Unix/Linux 命令行工具：`jq`³。`jq` 工具是一个通用工具，用于查询 JSON 文档，同时也提供了美化打印 JSON 文档的方法。你可以使用 Linux 发行版自带的包管理器安装 `jq`。图 11-19 展示了在 Ubuntu 服务器上安装 `jq` 的步骤。这包括先执行 `sudo apt update`，然后执行 `sudo apt -y install jq`。其他包管理器也有类似的过程来安装 `jq`。

![](img/621646_1_En_11_Fig19_HTML.jpg)

*在 Linux 页面上安装 `jq` 的截图。它展示了在 Ubuntu 服务器上安装 `jq` 的步骤，先执行 `sudo apt update` 命令，然后执行 `sudo apt -y install jq` 命令。其他已安装的包包括 `libjq1`、`libonig5` 和 `jq`。*

**图 11-19** – 在 Linux 中安装 `jq`

**脚注：**
¹ [链接到脚注 90]
² [链接到脚注 91]
³ [链接到脚注 92]



### 使用 `jq` 美化打印 REST API 响应

`jq` 最简单的用途之一是将作为标准输入提供给命令的 JSON 文档进行美化打印。图 11-20 展示了如何使用我们的“groups”API 请求实现这一点。在此示例中，我将`MY_API_TOKEN`设置为我个人访问令牌的值，并将其插入到我的`.bashrc`文件中；这简化了后续的示例，因为我不必每次都模糊令牌。`curl` 的 `-s` 选项用于保持其他输出静默。^((93)) 在无查询语句的情况下，`jq` 简单地接收标准输入并对其进行美化打印。默认情况下，它会为输出着色，但这在某些配色方案下效果不佳，因此在本示例中，我使用 `-M` 将输出设置为“单色”。如果将使用 `curl` 的结果与通过 Web 浏览器获得的结果进行比较，你会发现它们返回的信息相同。

![](img/621646_1_En_11_Fig20_HTML.jpg)

一张使用 `jq` 美化打印 JSON 的截图，其中 `MY_API_TOKEN` 已在 `.bashrc` 中设置。在无查询语句的情况下，`jq` 接收输入并美化打印。`curl` 的 `-s` 选项保持输出静默，`-M` 选项用于将输出设置为单色。ID 为 62582142。

**图 11-20** 使用 `jq` 美化打印 `curl` 命令返回的 JSON 结果

既然这是 Linux，你也可以将美化打印后的输出重定向到一个文件中，这在处理大型 JSON 文档时非常有用。图 11-21 展示了将相同的查询重定向到 `result.json` 文件。由于输出被重定向到文件，我们不需要使用 `-M` 选项。将结果捕获到文件中后，你可以使用你喜欢的编辑器来查看它并进行简单的搜索。

![](img/621646_1_En_11_Fig21_HTML.jpg)

一张关于 Linux 页面上 JSON 重定向的截图。它显示了相同的查询被重定向到文件 `result.json`。ID 为 62582142，描述为 null，可见性为 private，Web URL 为 `https://gitlab.com/groups/paint-training`。

**图 11-21** 将 `curl` 请求的 JSON 输出重定向到文件

通过以这种方式使用 `curl` 和 `jq`，你现在可以遍历我们在上一节中使用 Web 浏览器执行的所有不同查询。由于结果相同，我将不再重复这些查询；如果你愿意，可以将其作为练习。但请注意，我们能做到的不仅仅是重复之前的查询。记住，`jq` 是一个查询工具，因此我们可以利用 `jq` 做更多事情，而不仅仅是美化打印 JSON 文档。我们可以使用 `jq` 从 JSON 文档中提取信息，用于自动化任务。由于 GitLab REST API 并未提供仅提取所需信息的方法，我们必须依赖像 `jq` 这样的工具来帮我们实现。^((94))

### 使用 `jq` 从 REST API 响应中提取信息

学习 `jq` 超出了本书的范围。我将给出几个关于如何使用 `jq` 从 JSON 文档中提取信息的示例。图 11-22 提供了几个使用前一个示例中创建的 `result.json` 文件的例子。关键操作符是点（`.`）操作符，它分隔每个要提取的项。由于 `result.json` 文件包含一个顶级列表项，我们使用 `" .[] "` 从列表中提取（即向下钻取）每个项。然后 `.name` 从每个列表项中提取名称。如果我们只对第一个项的名称感兴趣，可以执行 `" .[0].name "`。第二个示例从每个列表项中检索 `" full_path "` 的值。

![](img/621646_1_En_11_Fig22_HTML.jpg)

一张 Linux 页面的截图。它展示了使用点操作符从列表中提取单个项的 `result.json` 文件。符号 `.[]` 向下钻取以提取名称，检索第一个项。`full_path` 值也被检索。

**图 11-22** 使用 `jq` 进行简单查询的示例

除了点操作符，还有管道操作符（`|`），它接收前面的结构并对其应用额外的操作，类似于 Unix/Linux 中的管道操作符。在第三个示例中，我们将管道操作符与字典构造器一起使用，从每个列表项中提取 `id` 和 `full_path` 项，并创建一组键值对（即字典）。请注意，输出不是一个 JSON 文档。第四个示例做了相同的事情，但使用了列表构造器来创建一组 `id` 和 `full_path` 值的列表。

`jq` 查询语言内容非常丰富，我将留给你自己去探索。如果你想了解更多关于如何使用 `jq` 的知识，可以查看 [`https://stedolan.github.io/jq/manual`](https://stedolan.github.io/jq/manual)/ 上的 `jq` 手册。与 Linux 的 `awk` 工具一样，需要一些学习和实验才能有效地使用它。

### 使用编程语言操作 REST API 响应

使用 `jq` 非常适合一次性查询，但如果你想对 `curl` 返回的 JSON 文档进行更复杂的转换，我建议使用像 Python 这样的编程语言。它有一个名为 `json` 的优秀模块，可以读取 JSON 文档并将其转换为由列表和字典组成的 Python 数据结构。转换后，你可以使用标准的 Python 操作符和函数，按你想要的格式过滤和提取信息。你还可以将 `json` 模块与 `httplib2` 或 `httpx` 模块结合使用，替代 `curl` 来发起 HTTP 请求。这对于生成报告和处理多个分页请求特别有用。

### 使用 `curl` 操作资源

让我们换个角度，看看如何使用 `curl` 来创建和删除对象。这是通过 HTTP POST 和 DELETE 方法完成的。默认情况下，使用 `curl` 时，你创建的 HTTP 请求隐式地使用 GET 方法。要使用不同的方法，你需要使用 `curl` 的 `request` 参数，并将方法名大写，例如 `curl --request DELETE`。为了试验这些方法，让我们看看如何创建和删除一个项目部署令牌。



### 使用 REST API 创建资源

要创建一个对象，你需要使用 `POST` 方法（顺便提一下，当你填写并提交网页表单时，后台采用的就是这个方法）。使用 `POST` 方法需要为所创建对象特有的字段传递 Web 参数。有些参数是必填的，有些则是可选的。对于项目部署令牌，你可以从 [`https://docs.gitlab.com/ee/api/deploy_tokens.html#create-a-project-deploy-token`](https://docs.gitlab.com/ee/api/deploy_tokens.html#create-a-project-deploy-token) 的文档中了解所需参数。从文档中可以发现，我们需要一个 `id`（作为请求路径的一部分发送）、一个 `name` 以及一个 `scopes` 数组。另外，我们还可以选择设置 `expires_at` 和 `username` 字段。

在这个示例中，我将为项目 ID 为 `45279318` 的 “MyRegistryProject” 创建一个只读部署令牌。图 11-23 显示了我为生成部署令牌而创建的脚本 `create_deploy_token.sh` 的内容及其运行结果。我设置了到期日期，但未设置用户名，让 GitLab 自动为我生成一个。JSON 结果列出了新部署令牌的详细信息，包括密钥令牌，这是该密钥唯一一次出现，因此必须复制下来才能使用该部署令牌。

![](img/621646_1_En_11_Fig23_HTML.jpg)

Linux 页面上 API 请求的截图。它显示了 `create_deploy_token.sh` 脚本的请求。该脚本生成一个带有到期日期的部署令牌，并分配一个用户名。JSON 输出显示了新部署令牌的详细信息，包括一个密钥令牌。

**图 11-23** – 使用 REST POST 方法创建部署令牌的脚本

通过 Web 浏览器查看 “MyRegistryProject” 的部署令牌设置，我们发现该部署令牌确实如图 11-24 所示那样出现了。除了 `id` 和令牌值本身，设置页面显示的值与 `curl` 创建命令返回的值相同。

![](img/621646_1_En_11_Fig24_HTML.jpg)

部署令牌页面的截图。左侧的设置和存储库选项被高亮显示。令牌详细信息与 `curl` 创建命令返回的值匹配。活动的部署令牌显示名称、用户名、创建时间、过期时间和作用域。`my-read-token` 名称被高亮显示。

**图 11-24** – 在 GitLab 中验证 API 令牌创建

通过 `curl` 列出项目的部署令牌，结果如图 11-25 所示。由于 GitLab Web 界面不提供每个部署令牌的 ID，因此使用 `curl` 命令可以方便地查看 `id`，尤其是当我们想要删除它时，这一点在下一个示例中会看到。

![](img/621646_1_En_11_Fig25_HTML.jpg)

通过 `curl` 命令列出项目部署令牌的截图，显示了结果。GitLab Web 界面使用 `curl` 命令来识别 ID。id 是 `2050155`，名称是 `my-read-token`，用户名是 `gitlab+deploy-token-2050155`。

**图 11-25** – 通过 API 列出部署令牌以验证新令牌是否已创建

### 使用 REST API 删除资源

删除新创建的部署令牌相当简单。这里，我们使用部署令牌端点配合 `DELETE` 方法，如图 11-26 所示。对于删除操作，无需发送任何 Web 参数，也不会提供 JSON 响应。如果成功，我们会得到一个返回码零。删除后再次列出部署令牌，可以看到我们又回到了只有一个令牌的状态；之前创建的令牌已不复存在。

![](img/621646_1_En_11_Fig26_HTML.jpg)

API 页面的截图，展示了使用部署令牌端点配合 `DELETE` 方法来移除新部署令牌。没有 Web 参数，也没有 JSON 响应。ID 是 `1994203`，名称是 `my-registry-deploy`，用户名是 `gitlab-deploy-token-1994203`。

**图 11-26** – 使用 REST DELETE 方法删除部署令牌

### 使用 REST API 修改资源

前面的示例展示了使用 `GET`、`POST` 和 `DELETE` HTTP 方法通过 GitLab REST API 检索、创建和删除资源是多么容易。前面提到有时会使用 `PUT` 方法，但它是用来做什么的呢？事实证明，某些资源允许你使用 `PUT` 方法来修改已经存在的资源。^((95)) 在这些场景中，你可以使用 Web 参数来指定要更新的资源属性。议题就是允许你这样操作的资源之一。请参阅 [`https://docs.gitlab.com/ee/api/issues.html#edit-issue`](https://docs.gitlab.com/ee/api/issues.html#edit-issue) 查看如何编辑议题资源的示例。

关于 REST API 的讨论到此为止。在下一节中，我们将把注意力转向 GitLab 提供的更强大的 API：GraphQL。

## 探索 GraphQL

尽管 GitLab REST API 使用起来很简单，但它确实有一些缺点。首先，过滤查询的能力仅限于给定资源可用的各种参数选项。此外，无法将查询的输出限制为你感兴趣访问的信息。由于这些限制，GitLab 引入了 GraphQL API。根据他们的文档，这是他们现在推广的主要 API，尽管他们仍计划支持 REST API。

与 REST API 类似，GitLab GraphQL API 也使用 HTTP 进行查询。然而，与 REST API 不同的是，GraphQL 仅使用 HTTP 的 `POST` 方法，而不是完整的 `GET`、`PUT`、`POST` 和 `DELETE` 方法。GraphQL 请求的内容决定了请求执行什么操作。由于使用 `POST` 方法，无法像使用 REST API 那样直接在 GitLab Web 浏览器中通过 URL 进行访问。GitLab 确实提供了一种通过 Web 界面进行 GraphQL 查询的替代方法，即使用一个名为 GraphiQL（发音为 graphical）的隐藏工具，我将在下一节中对此进行解释。现在，我们先来看看如何使用 `curl` 发起 GraphQL 请求。



### 使用 Curl 发起 GraphQL 请求

首先，GraphQL 支持两种类型的请求：查询（query）和变更（mutation）。如你所料，查询用于检索数据。变更则用于执行所有其他操作，如创建、编辑和删除对象。让我们从一个简单的 GraphQL 请求开始，该请求查询当前用户的名称。^(⁹⁶) 我将查询文本以多行形式呈现，以便于阅读。我使用在 REST API 示例中设置的 `MY_API_TOKEN`。

```bash
curl -s "https://gitlab.com/api/graphql" \
--header "Authorization: Bearer $MY_API_TOKEN" \
--header "Content-Type: application/json" \
--request POST \
--data "{\"query\": \"query {currentUser {name}}\"}" | jq -M
```

你首先应该注意到，我使用了符合 OAuth 规范的标头进行身份验证，而不是 `PRIVATE-TOKEN` 标头；对于 GraphQL，这两种形式都是可接受的。另一个标头用于告知 HTTP 数据内容为 JSON 格式。数据部分包含实际请求，它使用 `query:` 作为顶层字典项，其值是一个用于检索当前用户名称的查询。由于结果是 JSON 格式，我使用了 `jq` 来美化输出。图 11-27 展示了在 Linux 命令行中运行该查询的结果。

![](img/621646_1_En_11_Fig27_HTML.jpg)

图 11-27: 通过 curl 运行的 GraphQL 查询结果

让我们看一个更复杂、涉及项目的示例。查询内容如下所示。在此示例中，我像 REST API 示例一样，在标头中使用 `PRIVATE-TOKEN` 提供身份验证。这里的查询分为两部分。第一部分包含过滤器 `fullPath` 和参数 `paintertraining/myshellpipeline`，^(⁹⁷) 这个过滤器位于被查询对象（本例中是 `project`）后面的括号内。第二部分用花括号括起，指定了应从该 `project` 返回哪些字段。在这个例子中，我们请求返回与该项目关联的每个作业的 `id` 和 `duration`：

```bash
curl -s "https://gitlab.com/api/graphql" \
--header "PRIVATE-TOKEN: $MY_API_TOKEN" \
--header "Content-Type: application/json" \
--request POST \
--data '{"query": "query {project(fullPath: \"paintertraining/myshellpipeline\") {jobs {nodes {id duration}}}}"}' | jq -M
```

图 11-28 展示了该查询的结果。请注意 `jobs` 下的 `nodes` 部分是如何用于返回作业对象列表的。在查询中使用 `nodes` 是 GraphQL 获悉如何“遍历”给定项目的 `jobs` 对象的方式。只要存在与某个给定资源相关联的对象列表，就会使用这种模式。

![](img/621646_1_En_11_Fig28_HTML.jpg)

图 11-28: 查询给定项目部分作业属性的 GraphQL 查询

### 从文件读取 GraphQL 查询

使用 `curl` 发起 GraphQL 查询的一个问题在于，`data` 参数最终会将查询压平，使其难以阅读。当查询变得更复杂时，尤其如此。那么，我们如何能让 GraphQL 请求更易于阅读呢？将其放入一个文件中，然后让 `curl` 读取该文件的内容即可。为了说明这一点，我们创建一个新的 GraphQL 请求，该请求查询一个群组并返回其信息，包括一个项目列表。我创建了一个名为 `group-query.json` 的文件，内容如下：

```json
{
"query": "
query {
group(fullPath: \"paintertraining\") {
id
name
projects {
nodes {
name
}
}
}
}
"
}
```

请注意，这读起来容易多了。由于必须在查询本身内部对引用的值进行转义，这显得有点怪异，但至少所请求内容的结构更容易理解了。在这个例子中，我们正在查询 `paintertraining` 群组，并返回该群组的 `id`、`name` 以及项目名称列表。图 11-29 展示了此请求的结果。请注意 `data` 参数是如何使用 `@` 符号引用 `group-query.json` 文件的；这就是 `curl` 知晓从该文件而非命令行获取数据的方式。

![](img/621646_1_En_11_Fig29_HTML.jpg)

图 11-29: GraphQL 查询返回给定群组的 `id`、`name` 和项目名称列表

### 检索与项目关联的问题的查询

我们再做另一个查询与项目关联的问题的示例。我们将首先创建一个请求，列出与 `MyFirstProject` 关联的所有问题，然后发起一个请求显示特定问题的详细信息，最后展示如何对问题列表进行排序。第一个请求用于列出与 `MyFirstProject` 关联的所有问题，我将其放入文件 `issues-query.json` 中，内容如下：

```json
{
"query": "
query {
project(fullPath: \"paintertraining/myfirstproject\") {
name
issues {
nodes {
iid
id
title
state
}
}
}
}
"
}
```

运行此查询的结果如图 11-30 所示。这里有一些需要注意的地方。首先，有两个 id：`iid` 和 `id`。`id` 值是问题的“全局 ID”，独立于项目。`iid` 值是“内部 ID”，是相对于项目的标识符。我们可以在项目的问题页面上看到这些内部 ID，如图 11-31 所示。另一件需要注意的事情是，查询结果中的问题按其 `iid` 的倒序排列。稍后我们将看到如何更改这个排序顺序。

![](img/621646_1_En_11_Fig31_HTML.jpg)

图 11-31: GitLab 问题列表，用于与 GraphQL 查询结果进行比较

![](img/621646_1_En_11_Fig30_HTML.jpg)

图 11-30: GraphQL 查询返回给定项目名称及其问题的选定属性


好的，作为高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


### 用于检索项目中单个问题的查询

那么，如果我们只对项目的某个特定问题感兴趣，而不是列出所有问题，该怎么办呢？用于查询并只选择“MyFirstProject”中第二个问题的 `issue-query.json` 文件内容如下所示。与之前请求中使用的 `issues`-`nodes` 组合不同，我们使用了 `issue`（`issues` 的单数形式）以及过滤器 `iid: “2”`。⁹⁸ 图 11-32 展示了此查询的结果。使用 `iid` 的一个原因是它使得项目问题的查询更容易构建；使用 `iid` 和 `"1"` 来请求任何项目的第一个问题，比基于问题的全局 ID 进行查询要简单得多。

![](img/621646_1_En_11_Fig32_HTML.jpg)

Linux 页面上的 API 截图。它显示了 `issue-query.json` 的内容。此查询旨在仅从“My First Project”中选择第二个问题。名称为“My first project”，ID 为 `gid://gitlab/Issue/126302264`，并且处于打开状态。

**图 11-32**  
针对一个问题的项目 GraphQL 查询，返回项目名称和选择属性

```
{
"query": "
query {
project(fullPath: \"paintertraining/myfirstproject\") {
name
issue(iid: \"2\") {
id
title
state
}
}
}
"
}
```

### 用于返回项目中已排序问题列表的查询

那么，让我们回到排序问题：如何按 `iid` 升序排列问题列表？查看位于 [`https://docs.gitlab.com/ee/api/graphql/getting_started.html#sorting`](https://docs.gitlab.com/ee/api/graphql/getting_started.html#sorting) 的关于如何使用 GraphQL 进行排序的文档，你可能会觉得只需在要排序的字段名后加上 `"_asc"` 或 `"_desc"`（例如，`issues(sort: iid_asc)`）即可，但这是一个错误的假设。⁹⁹ 让我们先展示请求及其结果，然后再讨论如何确定可以对哪些字段进行排序。我用于请求按 `iid` 升序排列问题的 `sorted-issues-query.json` 文件内容如下所示。图 11-33 显示了运行此查询的结果。

![](img/621646_1_En_11_Fig33_HTML.jpg)

Linux 页面上的 API 截图。它显示了 `sorted-issues-query.json` 的结果，该结果按 `iid` 升序排列问题。它包括两个标识符 `iid` 和 `id`，其值分别为 1、2、3 和 4，每个标识符都链接到四个不同的标题。项目名称为“My First Project”。

**图 11-33**  
返回按创建顺序排序的问题列表的 GraphQL 查询

```
{
"query": "
query {
project(fullPath: \"paintertraining/myfirstproject\") {
name
issues(sort: CREATED_ASC) {
nodes {
iid
id
title
state
}
}
}
}
"
}
```

我如何知道要使用 `(sort: CREATED_ASC)` 作为 `issues` 的限定符，以及还有哪些字段可以排序？通过反复试验，我发现 `sort` 限定符使用了 `IssueSort` 枚举对象，该对象在 GraphQL 参考文档中定义：[`https://docs.gitlab.com/ee/api/graphql/reference/#issuesort`](https://docs.gitlab.com/ee/api/graphql/reference/#issuesort)。这提供了诸如 `CREATED_ASC`¹⁰⁰ 和 `TITLE_DESC` 之类的值，可用于对这些字段进行排序。与 GitLab REST API 参考文档不同，GitLab GraphQL API 参考文档难以操作，以至于我专门用了一整节来讨论这个问题。

### 使用 GraphQL 创建对象

好的，那么让我们来看看变更（mutation）。我将继续使用 GitLab 文档中的“入门”示例，为前面列出的“我的炫酷新功能”问题创建、更新和删除一条备注。请注意，文档没有展示如何将变更与 `curl` 一起使用，因此我不得不在网上搜索答案。你可能会认为顶级键是 `mutation`，但结果发现是 `query`；如果你使用了 `mutation`，你将收到一条毫无帮助的错误信息，提示文档意外结束。无论如何，`create-issue-note.json` 的内容如下所示：

```
{
"query": "
mutation {
createNote(input: { noteableId: \"gid://gitlab/Issue/126302264\",
body: \"*sips tea*\"
}) {
note {
id
body
discussion {
id
}
}
errors
}
}
"
}
```

使用 `curl` 运行这个“查询”会得到图 11-34 所示的结果。此变更使用 `createNote` 根据问题的全局 ID 生成一条附加到该问题的备注。备注的主体内容为强调文本“sips tea”。与查询类似，我们告诉 GraphQL 需要返回什么，在本例中，包括一些与新备注相关的字段和一个错误列表（如果有的话）。图 11-35 显示了从“我的炫酷新功能”页面看到的备注外观。

![](img/621646_1_En_11_Fig35_HTML.jpg)

GitLab 活动页面的截图。它显示了“My Spiffy new feature”页面中备注的外观。详细显示了用户 Jeff Painter 的活动，包括评论和修改时间。屏幕显示 0 个受理人和无里程碑，带有培训标签和一个史诗。

**图 11-35**  
在 GitLab 中查看问题以显示已创建的备注

![](img/621646_1_En_11_Fig34_HTML.jpg)

Linux 页面上的 API 截图。它显示了 `issue-query.json` 的内容。使用变更 `createNote`，创建一条备注并使用其全局 ID 链接到该问题，正文包含文本 `sips tea`。GraphQL 检索与新备注和错误相关的字段。

**图 11-34**  
用于向问题附加新备注的 GraphQL 请求

### 使用 GraphQL 更新对象

从之前创建查询的结果中提取出 `note` 的 ID，我们可以对备注进行更新。`update-issue-note.json` 的内容如下所示。在这里，我们告诉 GraphQL 将备注的内容替换为“SIPS TEA”。同样，我们告诉 GraphQL 返回更新后备注的 `id` 和 `body`，以及一个错误列表（如果有的话）。

```
{
"query": "
mutation {
updateNote(input: { id: \"gid://gitlab/Note/1400202203\",
body: \"*SIPS TEA*\"
}) {
note {
id
body
}
errors
}
}
"
}
```

图 11-36 显示了运行此更新变更的结果，图 11-37 显示了“我的炫酷新功能”页面上更新后的备注。请注意，备注的创建时间显示为 17 分钟前，而编辑时间显示为 2 分钟前。

![](img/621646_1_En_11_Fig37_HTML.jpg)

GitLab 活动页面的截图。它显示了“My Spiffy new feature”页面中更新后备注的外观。详细显示了用户 Jeff Painter 的活动，包括评论和修改时间。屏幕显示 0 个受理人和无里程碑，带有培训标签。

**图 11-37**  
在 GitLab 中查看备注以显示该备注已被更新

![](img/621646_1_En_11_Fig36_HTML.jpg)

Linux 页面上的 API 截图。它显示了更新变更的内容。使用 updateNote 变更，根据问题的全局 ID 更新并链接一条备注，正文包含文本 `sips tea`。GraphQL 检索与更新后备注和错误相关的字段。

**图 11-36**  
用于更新给定问题的现有备注的 GraphQL 请求



### 使用 GraphQL 删除对象

作为示例的收尾，`delete-issue-note.json` 的内容如下所示。图 11-38 展示了使用 `curl` 执行该变更（mutation）的结果。这里值得注意的一点是，对 `note` 的查询显示其结果为 null，这是我们在执行任何删除操作后所预期的结果。正因如此，我们本可以从变更输入中移除 note 部分，仅显示错误信息。顺便提一下，在此不再展示删除后的问题页面，因为它将如预期一样仅显示操作，而不会显示备注。

![](img/621646_1_En_11_Fig38_HTML.jpg)

一张 Linux 页面上的 API 截图。它展示了使用 `curl` 执行的变更结果。note 查询中的 null 数据表示一次删除操作。note 部分已从变更输入中移除，并显示了错误信息。GraphQL 会检索与新备注及任何错误相关的字段。

**图 11-38** 用于销毁先前创建备注的 GraphQL 请求

```
{
"query": "
mutation {
destroyNote(input: { id: \"gid://gitlab/Note/1400202203\" }) {
note {
id
body
}
errors
}
}
"
}
```

现在我们已经了解了如何使用 `curl` 发起 GraphQL 请求，接下来看看如何利用 GitLab 的图形化编辑器 GraphiQL 来构造 GraphQL 请求，这将在下一节中介绍。

## 与 GraphiQL 交互

在探索了使用 `curl` 进行 GraphQL 交互之后，我们来了解一下如何以交互方式尝试 GraphQL 请求。由于我们无法像使用 GitLab REST API 那样通过浏览器 URL 来探索 GitLab GraphQL API，因此 GitLab 提供了一个名为 GraphiQL 的交互式界面，让我们可以尝试 GraphQL 请求。要访问它，需要知道这个“神奇”的 URL，因为无法通过 GitLab 菜单找到它。在 `gitlab.com` 网站上，你可以通过 [`https://gitlab.com/-/graphql-explorer`](https://gitlab.com/-/graphql-explorer) 访问 GraphiQL。对于自托管站点，请将 `gitlab.com` 替换为你站点的名称。^(¹⁰¹)

### GraphQL 浏览器

第一次访问 GraphQL 浏览器时，您会看到一个类似于图 11-39 的页面。左侧是一些描述如何使用该界面的注释；这是您输入要执行的 GraphQL 请求的地方。右侧是显示 JSON 结果的区域。该界面还提供了各种按钮来帮助您管理请求，以及一个“文档”部分，指导您接下来该做什么。

![](img/621646_1_En_11_Fig39_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。左侧显示说明性注释，详细说明了输入 GraphQL 请求的流程。JSON 结果显示在右侧，界面提供了诸如美化、合并、复制和历史记录等按钮。已传递字段值。

**图 11-39** 初始的 GraphQL 浏览器（亦称 GraphiQL）页面

那么，让我们深入研究一下如何使用 GraphQL 浏览器进行查询。以下代码展示了如何查询指定项目的问题，这是我们之前使用 `curl` 做过的一个查询。请注意，GraphiQL 的输入更简单，我们不需要将其包装成一个顶层元素为 `query:` 的 JSON 文档。正因如此，我们也不需要在请求中的引号前面添加反斜杠。

```
query {
project(fullPath: "paintertraining/myfirstproject") {
name
issues {
nodes {
iid
id
title
state
}
}
}
}
```

图 11-40 展示了在 GraphQL 浏览器中运行此请求的结果。在这个例子中，我在右侧输入了查询，然后选择了高亮显示的播放按钮来运行查询。JSON 文档结果显示在右侧窗格中。如果你将此文档与之前 `curl` 示例返回的文档进行比较，你会发现输出结果是一致的，包括问题的排序顺序。

![](img/621646_1_En_11_Fig40_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。它展示了运行查询后的结果。查询输入在右侧，点击播放按钮执行。JSON 文档结果显示在右侧。输出保持一致，包括问题排序。

**图 11-40** 通过 GraphiQL 进行问题查询及其结果

### 获取创建 GraphQL 请求的帮助

对于初次使用的用户来说，弄清楚如何从零开始创建一个 GraphQL 请求可能会有些令人生畏。第一个帮助来源是“文档”部分，可以通过点击浏览器右上角的“文档”按钮来展开。图 11-41 展示了当尚未输入任何内容时的初始文档页面。它显示了三种根类型：`query`、`mutation` 和 `subscription`。^(¹⁰²) 第二个帮助来源出现在我们开始在左侧面板中输入时。在这种情况下，当我们开始输入 `qu` 时，会弹出一个上下文菜单，提供在当前上下文中有效的选项。在此例中，`query` 显示为一个可供我们选择的选项。^(¹⁰³)

![](img/621646_1_En_11_Fig41_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。它展示了未输入任何内容时的文档页面，显示三种根类型：`query`、`mutation` 和 `subscription`。在左侧输入 `qu` 会触发一个包含诸如 `query` 等可选选项的上下文菜单。页面具有美化、合并、复制和历史记录等按钮。

**图 11-41** 初始的 GraphiQL 文档部分

#### 开始项目查询

完成查询并添加花括号后，在“文档浏览器”中选择“Query”链接，会得到一个可供查询的对象列表，如图 11-42 所示。在此示例中，我在文档中向下滚动，找到了 `project` 和 `projects` 这两个可用选项。选择 `project`，你会发现需要输入参数 `fullPath`，其值为要查询项目的完整路径。选择 `projects`，你会发现许多可用于选择要列出的项目的参数。

![](img/621646_1_En_11_Fig42_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。它展示了添加花括号并在“文档浏览器”中点击“Query”链接后的查询选择。列出了可用于查询的对象列表。可以看到 `project` 和 `projects` 作为选项，并显示了 `fullPath` 和参数信息。

**图 11-42** 用于查询模式的 GraphiQL 文档

#### 设置 fullPath 选项

在查询花括号内输入 `project(` 会提供上下文帮助，如图 11-43 所示。在这里，我们只看到一个 `fullPath` 选项，以及关于该选项应使用什么值的描述。选择 `fullPath` 选项并为其输入一个值后，我们可以通过选择“Project”链接来探索项目可以使用哪些字段，如图 11-44 所示。

![](img/621646_1_En_11_Fig44_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。左侧选择了 `fullPath` 选项并输入了值。右侧，用户通过点击“Project”链接来浏览项目可用的字段。界面具有美化、合并、复制和历史记录等按钮。

**图 11-44** 项目查询的 GraphiQL 字段选项

![](img/621646_1_En_11_Fig43_HTML.jpg)

一张 GitLab 中 GraphQL 浏览器页面的截图。它展示了在查询花括号内输入 `project()` 时提供的上下文帮助。页面展示了 `fullPath` 选项，并提供了关于该选项应使用何值的描述。

**图 11-43** 项目查询的 GraphiQL 上下文帮助



### 请求项目的成功和失败作业

在“Project”文档中，我向下滚动以显示作业的选项。这里，我们看到了两个选项：`job` 和 `jobs`。这符合标准模式：使用对象的单数形式来选择单个项（此例中为一项作业），而使用对象的复数形式则根据选择过滤器（如果有）来选择多个项（此例中为多项作业）。在此示例中，我只想显示与“MyShellPipeline”项目关联的已成功和已失败的作业。`jobs` 的文档帮助显示，我可以根据状态进行筛选。如果我不知道可以输入哪些状态，`CiJobStatus` 链接会提供状态列表，如图 11-45 所示。

![](img/621646_1_En_11_Fig45_HTML.jpg)
*图 11-45*  
作业状态过滤器的 GraphiQL 文档

### 限制返回的作业数量

`CiJobStatus` 是一种枚举类型，这意味着你直接使用这些值，而无需像使用字符串类型那样用引号将它们括起来。图 11-46 显示了限定为仅 `SUCCESS` 和 `FAILED` 的状态条件。由于知道与“MyShellPipeline”项目关联的作业很多，最好限制查询返回的作业数量。查看作业参数菜单选项，我们发现有一个 `first` 参数可能符合我们的需求。在菜单中高亮 `first` 选项会告诉我们，它“返回列表中的前 `n` 个元素”。查看文档窗格中“Project”下的 `jobs` 字段描述，我们发现它接受一个整数值。

![](img/621646_1_En_11_Fig46_HTML.jpg)
*图 11-46*  
作业状态限制的 GraphiQL 帮助

### 选择查询要返回的作业字段

选择 `first` 并将其值设置为 3，接着我们继续选择希望为每个作业显示的字段。从文档页面显示的项目作业描述中，我们看到作业字段是使用 `CiJobConnection` 对象定义的。图 11-47 显示了与 `CiJobConnection` 对象关联的字段。正是在这里，我们看到了老朋友“nodes”。事实证明，`nodes` 并不是作业的唯一字段选项；还有 `edges` 和 `pageInfo`，稍后我们将进行探索。

![](img/621646_1_En_11_Fig47_HTML.jpg)
*图 11-47*  
作业连接字段的 GraphiQL 文档

继续我们的示例，我们输入 `nodes` 以及花括号，如图 11-48 所示。在文档页面中点击 `nodes` 旁边的 `CiJob` 链接，会为我们提供一个作业的字段集。在示例中，我选择了 `id`、`status` 和 `startedAt` 作为每个作业要返回的字段，这算是一个合理的初始字段集。

![](img/621646_1_En_11_Fig48_HTML.jpg)
*图 11-48*  
作业字段的 GraphiQL 文档

### 请求分页信息

那么，在我们完成这个查询之前，让我们回到 `CiJobConnection` 对象中的 `pageInfo` 字段。根据之前显示的文档，`pageInfo` 提供“有助于分页的信息”。由于我们最初只显示与“MyShellPipeline”项目关联的前三个作业，因此了解返回了哪些信息以便我们为作业实现分页功能会很有帮助。图 11-49 显示了我们的查询已更新，加入了 `pageInfo` 以及关于 `PageInfo` 对象的文档。从该文档中，有两个字段对我们这个示例很有意义：`hasNextPage` 和 `endCursor`。这些信息可用于让我们向前翻页，查看满足条件的下一组作业。

![](img/621646_1_En_11_Fig49_HTML.jpg)
*图 11-49*  
页面信息字段的 GraphiQL 文档

### 运行完成的查询

更改完成后，让我们继续运行查询。图 11-50 显示了我们的查询结果。在 `nodes` 部分，我们看到按要求只显示了三个作业，在本例中它们都是成功的。在 `pageInfo` 部分，我们看到 `hasNextPage` 为 `true`，这告诉我们还有更多作业可以翻页查看。此外，`endCursor` 值提供了一个键（也称为游标），指向 `nodes` 列表中的最后一个作业。我们使用这个值来告诉 GraphQL 从何处开始获取下一页的作业。

![](img/621646_1_En_11_Fig50_HTML.jpg)
*图 11-50*  
作业查询的 GraphiQL 结果



### 使用 GraphQL 进行分页

由于我们在讨论分页，接下来看看如何利用 `endCursor` 的值来显示接下来的三组任务。在此过程中，我们也将花点时间描述 `CiJobConnection` 的 `edges` 字段，了解它与 `nodes` 字段的区别。图 11-51 展示了之前查询更改的开始部分。首先，注意我们为“jobs”添加了“after”参数作为条件，并使用了上次查询返回的 `endCursor` 值。我们可以就此打住，重新运行查询以获取下一组任务。不过，我还为任务包含了一个 `edges` 部分，并展示了 `CiJobEdge` 对象的文档。这里，我们看到两个可能的字段：`cursor` 和 `node`。`cursor` 字段为每个任务返回一个游标，而 `node` 则决定要检索 `CiJob` 对象的哪些字段。

![](img/621646_1_En_11_Fig51_HTML.jpg)

一张 GraphQL 探索器页面的截图。在左侧窗格中，以下三行被高亮显示。1. Edges，左花括号。2. 竖线。3. 右花括号。以下针对 CiJobConnection 的字段被高亮显示：Cursor，字符串；Node，CiJob。

**图 11-51** 任务边字段的 GraphiQL 文档

在 `edges` 下添加 `cursor` 字段，并将 `nodes` 部分移到 `edges` 下（将 `nodes` 重命名为 `node`），我们就得到了图 11-52 中的查询。运行该查询会显示接下来的三个任务以及每个任务的游标。如果仔细看，你会发现最后一个任务的游标值与 `pageInfo` 下的 `endCursor` 值相匹配。使用 `edges` 显示每个任务的游标是分页的另一种方式，它依赖于 `pageInfo` 的 `startCursor` 和 `endCursor` 字段。大多数情况下，你可能会使用 `nodes` 字段配合 `pageInfo` 字段来支持分页，而不是使用 `edges` 字段来访问游标。

![](img/621646_1_En_11_Fig52_HTML.jpg)

一张 GraphQL 探索器页面的截图。在左侧窗格中，以下行被高亮显示：Edges，左花括号，cursor，node，左花括号，i d，status，started A t，2 右花括号。在右侧窗格中，cursor 值和 endCursor 字段值被高亮显示。

**图 11-52** 任务查询的 GraphiQL 结果，高亮显示了 `cursor` 和 `endCursor` 字段值

如果你有疑问，可以告诉你在同一个查询中，针对不同的字段（如 `jobs` 和 `issues`）可以拥有多个信息页面，并分别管理每个字段的分页。GraphQL 使用的分页机制支持这一点（这与 GitLab HTTP API 中使用的分页机制不同）。然而，在实践中，你很可能只对一组对象（例如 `jobs` 或 `issues`）进行分页，除非你试图创建一个对象（如 `projects`）的快照摘要报告，而不涉及对相关对象（如 `jobs` 或 `issues`）进行分页。

### 使用 GraphQL 内省

到目前为止，我们已经看到了两种发现 GraphQL 的方法：GraphiQL 编辑器中的上下文帮助和 GraphQL 探索器的文档窗格。还有第三种发现 GraphQL 对象和类型的方法：内省。内省查询用于查询对象和类型本身。图 11-53 显示了一个查询，用于返回通过 GitLab GraphQL API 可用的所有类型。这里，我们使用特殊对象 `__schema` 来返回所有已知类型的名称。

![](img/621646_1_En_11_Fig53_HTML.jpg)

一张 GraphQL 探索器页面的截图。右侧窗格中的代码为架构类型的字段名称赋值。

**图 11-53** 内省类型的 GraphiQL 文档

你还可以查询对象类型，例如“Project”，如图 11-54 所示。在这个例子中，我们查询了 `Project` 的类型种类（在此例中为 `OBJECT`）以及所有字段名称、描述和类型。你可以使用上下文帮助来确定内省查询可用的字段和参数；遗憾的是，你不会在 GraphQL 探索器的“文档”窗格中找到定义好的内省查询。

![](img/621646_1_En_11_Fig54_HTML.jpg)

一张 GraphQL 探索器页面的截图。右侧窗格中的代码列出了 Project 类型的以下字段：Kind、Name、Description 和 Type。

**图 11-54** `Project` 类型的 GraphiQL 查询

GraphiQL 界面和 GraphQL 规范还有其他功能，你可以通过 GitLab 关于 GitLab GraphQL API 的文档自行探索，该文档位于 [`https://docs.gitlab.com/ee/api/graphql/`](https://docs.gitlab.com/ee/api/graphql/)。我在本节中介绍了基本功能，如果你决定对 GitLab GraphQL API 感兴趣，这些功能在日常工作中会很有用。在下一节中，我们将研究 GraphQL 参考文档的组织结构。

## 解读 GraphQL 参考文档

GitLab 文档包含一个 GraphQL 参考文档，位于 [`https://docs.gitlab.com/ee/api/graphql/reference/`](https://docs.gitlab.com/ee/api/graphql/reference/)。REST API 资源手册（解释了可使用 HTTPS 查询的资源）相对易于导航，而 GraphQL 参考文档的搜索可能令人困惑。部分问题在于它是使用上一节描述的内省查询生成的。这无疑使得保持参考文档的更新变得容易，但导航起来可能有点枯燥且令人困惑。^(¹⁰⁴) 本节将帮助你理解 GraphQL 参考文档的结构，以便你更容易理解如何导航。

### GraphQL 参考文档的主要部分

我们首先从参考文档的主要部分开始，这部分并不容易呈现。为了理解我的意思，图 11-55 展示了 GraphQL 参考文档页面的开头部分。最右侧名为“On this page”的窗格是所有 GraphQL 类型和对象的索引。高亮显示的“Query type”是一个顶级部分，下面列出了所有查询类型。要找到下一个顶级部分“Mutation type”，你必须在“On this page”索引中继续向下滚动。对于所有顶级部分都是如此。这种滚动使得找出所有顶级部分变得很繁琐。^(¹⁰⁵)

![](img/621646_1_En_11_Fig55_HTML.jpg)

一张 GraphQL 参考文档页面的截图。在左侧窗格中，GraphQL references 选项被高亮显示。中间窗格的标题是 GraphQL API resources。在右侧窗格中，query type 选项被高亮显示。

**图 11-55** GraphQL API 参考文档的开头部分，包含查询类型的参考部分

为了帮助你导航此参考文档，我在此列出顶级部分，以便你更好地了解文档的组织方式。我还会举例说明如何在手册中从一种类型导航到另一种类型。首先，有以下八个顶级部分：

*   查询类型（Query type）
*   变更类型（Mutation type）
*   连接（Connections）
*   对象类型（Object types）
*   枚举类型（Enumeration types）
*   标量类型（Scalar types）
*   抽象类型（Abstract types）
*   输入类型（Input types）



### 查询类型部分

我们先从“查询类型”部分开始，它位于：[`https://docs.gitlab.com/ee/api/graphql/reference/#query-type`](https://docs.gitlab.com/ee/api/graphql/reference/#query-type)。之所以称为类型，而不是像“对象类型”部分那样使用复数形式，是因为在 GraphQL 术语中，“查询”确实是一个单一类型；与该查询类型相关的各种查询被称为入口点。回顾一下图 11-43。请注意，在“文档”窗格中，窗格顶部的标题是“Query”；这就是该类型。而“文档”窗格中显示的 `project` 和 `projects` 则是定义查询内容入口点。

图 11-56 展示了从 GraphQL 参考手册角度来看 `project` 入口点的样子。最右侧窗格中的索引显示我们位于 `Query.project` 入口点。一个入口点通常定义一组可用于过滤查询的参数。^(¹⁰⁶) 在本例中，`project` 只定义了一个参数：`fullPath`。每个参数都指定了其类型和描述。在这个示例中，`fullPath` 的类型是 `ID!`，这是一个标量类型；^(¹⁰⁷) 点击 `ID!` 链接将跳转到参考手册中描述该类型的位置。高亮显示的“返回 Project”告诉你，此查询返回一个 `Project` 类型的对象。点击 `Project` 链接将跳转到参考手册中定义该对象的位置。

![](img/621646_1_En_11_Fig56_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格中，标题为 query dot project。代码“returns project”被高亮显示。参数以名称、类型和描述三列的形式列出并被高亮显示。右侧窗格中，选项 query project 和 arguments 被高亮显示。

图 11-56

`project` 查询类型的描述

### 标量类型部分

以 `Query.project` 的描述为例，我们跳转到位于 [`https://docs.gitlab.com/ee/api/graphql/reference/#scalar-types`](https://docs.gitlab.com/ee/api/graphql/reference/#scalar-types) 的“标量类型”部分。这是定义 `ID!` 的地方。图 11-57 展示了标量类型的介绍。如所述，标量类型定义了一个不能再进一步分解的对象（即一个原子值）。你可能最熟悉的是作为标量值的 `Int` 和 `String`；本节则包含了为 GitLab 的 GraphQL API 专门定义的标量值。其中大多数是对象标识符（即 ID）。

![](img/621646_1_En_11_Fig57_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格标题为 scalar types。下方的标题 achievements achievement I D 被高亮显示。右侧窗格列出了标量类型。

图 11-57

GraphQL 参考手册中标量类型部分

在我们之前的 `Query.project` 示例中，如果你点击 `ID!`，将会跳转到 `ID` 标量类型的描述页面，如图 11-58 所示。这里简单描述了项目 ID 值的形式。请注意，当你点击 `ID!` 链接时，索引仍保持在 `Query.project` 可见状态。这样，如果需要，你可以返回到 `Query.project` 的定义。当然，你也可以使用浏览器的后退按钮导航回去。

![](img/621646_1_En_11_Fig58_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格标题为 I D。标题和下方的描述被高亮显示。右侧窗格中，scalar types、query project 和 arguments 被高亮显示。

图 11-58

`ID` 标量类型的描述

### 对象类型部分

现在我们来看一下对象类型部分。图 11-59 展示了对象类型的定义。如描述中所述，对象类型是查询返回的内容，因此它是 GraphQL 中最常用的类型之一。对象类型定义了可以在查询中返回的字段。与属性类似，每个字段都指定了其类型和描述。正如介绍所述，某些字段也可能接受参数，以过滤该类型返回哪些字段。

![](img/621646_1_En_11_Fig59_HTML.jpg)

一张 GraphQL 参考页面的截图。中央窗格标题为 object types。底部有一个链接，可阅读有关对象类型的更多信息。右侧窗格列出了对象类型及其字段。

图 11-59

GraphQL 参考手册中对象类型部分

让我们回到 `Query.project` 示例。图 11-60 展示了当我们点击 `Project` 链接时看到的内容。`Project` 对象有两个子部分：“字段”和“带参数的字段”。“字段”部分定义了那些不需要任何限定的字段，例如 `fullPath`、`id` 或 `namespace`；这些字段可以是标量、枚举、对象或连接类型。此外，某些字段（如 `languages`）可能会返回一个值列表。

![](img/621646_1_En_11_Fig60_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格标题为 project。字段以名称、类型和描述三列的形式显示。右侧窗格列出了项目的字段。

图 11-60

`Project` 对象类型的描述

“带参数的字段”部分定义了那些可能通过限定条件来限制查询返回内容的字段。这些字段通常是对象类型字段（如 `job`）或连接类型字段（如 `issues`）。图 11-61 展示了 `job` 字段的文档。在此例中，只有一个参数 `id`，它限制要检索哪个与该项目相关的作业。返回的字段由 `CiJob` 对象描述。

![](img/621646_1_En_11_Fig61_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格标题为 project dot job。代码行“returns C i job”被高亮显示。参数以名称、类型和描述三列的形式列出并被高亮显示。右侧窗格高亮显示了字段 project job。

图 11-61

`Project` 对象类型中 `job` 字段参数的描述

图 11-62 展示了 `jobs` 字段可用的参数。在本例中，有两个可能的参数：`statuses` 和 `withArtifacts`。`statuses` 参数接受来自 `CiJobStatus` 枚举类型的一个值列表（如方括号所示）。`withArtifacts` 参数接受一个真/假值（与字符串不同，它不带引号），该值来自 `Boolean` 标量类型。

![](img/621646_1_En_11_Fig62_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格标题为 project dot job。代码行“returns C i job connection”被高亮显示。参数以名称、类型和描述三列的形式列出并被高亮显示。右侧窗格高亮显示了字段 project dot jobs。

图 11-62

`Project` 对象类型中 `jobs` 字段参数的描述



### 枚举类型章节

在查看 `CiJobStatus` 的定义之前，我们先看看 `https://docs.gitlab.com/ee/api/graphql/reference/#enumeration-types` 上关于枚举类型的描述，如图 11-63 所示。枚举类型与标量类型类似，都是原子性的；也就是说，它们无法被拆解成更小的部分。与标量类型不同，枚举类型由一组字段可取的值组成；这些值通常遵循全大写的惯例^(¹⁰⁸)，并且不像字符串那样需要加引号。

![](img/621646_1_En_11_Fig63_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“枚举类型”。右侧窗格列出了枚举类型。

图 11-63  
枚举类型的 GraphQL 参考章节

点击之前作业字段描述中的 `CiJobStatus` 链接，会跳转到如图 11-64 所示的枚举类型 `CiJobStatus`。由于这是一个原子类型，因此没有为其定义参数或字段。

![](img/621646_1_En_11_Fig64_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“CiJobStatus”。它以“值”和“描述”两列的形式展示。右侧窗格列出了枚举类型。

图 11-64  
`CiJobStatus` 枚举类型的取值

### 连接章节

继续查看作业的描述，我们会发现 `jobs` 字段返回的是 `CiJobConnection` 类型。这与返回对象类型 `CiJob` 的 `job` 字段不同。那么，让我们看看 `https://docs.gitlab.com/ee/api/graphql/reference/#connections` 上关于“连接”的描述，如图 11-65 所示。你可能已经猜到，连接类型描述了两个对象之间的关联，例如项目对象与其关联的作业对象。连接章节又分为三个子章节：分页参数、连接字段和连接类型。我将逐一介绍。

![](img/621646_1_En_11_Fig65_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“连接”。它显示了分页参数的描述。右侧窗格列出了分页参数、连接字段和连接类型。

图 11-65  
连接的 GraphQL 参考章节

#### 分页参数

首先，我们来看看如图 11-66 所示的分页参数章节。将这些参数单独放在一个章节的原因是所有连接类型都使用这些参数，这样就避免了为每个连接类型重复定义它们。在之前的 GraphiQL 章节中，我们已经通过分页示例实际见过这些参数。

![](img/621646_1_En_11_Fig66_HTML.jpg)

GraphQL 参考页面的截图。分页参数显示了名称、类型和描述。下方高亮显示的文本为：“由于这些参数对所有连接字段通用，因此不为每个连接重复列出”。右侧窗格中的“分页参数”被高亮显示。

图 11-66  
所有连接通用的分页参数描述

#### 连接字段

接下来，图 11-67 展示了所有连接类型返回的通用字段。我们在此前的 GraphQL 示例中已经见过它们的使用。请注意，本节描述了连接类型所使用的字段的通用名称，但除了 `pageInfo` 字段外，这些字段的类型都是泛型的。因此，每个连接类型都会重复列出这些字段，以便公开它们的具体类型。

![](img/621646_1_En_11_Fig67_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“连接字段”。右侧窗格中标记为“连接字段”和“连接类型”的选项被高亮显示。

图 11-67  
所有连接通用字段的描述

#### 连接类型

回到我们的 `jobs` 字段示例，点击 `CiJobConnection` 会跳转到如图 11-68 所示的描述页面。这里我们看到了与连接字段章节中相同的字段，但 `edges` 和 `nodes` 字段具有明确的类型。`edges` 字段返回一个 `CiJobEdge` 对象的列表，而 `nodes` 字段返回一个 `CiJob` 对象的列表。

![](img/621646_1_En_11_Fig68_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“CiJobConnection”。字段以“名称”、“类型”和“描述”三列的形式列出。右侧窗格中“CiJobConnection 的字段”和“带参数的字段”被高亮显示。

图 11-68  
`CiJobConnection` 的描述

`CiJobConnection` 类型的一个有趣之处在于，它定义了一个带参数的字段，如图 11-69 所示。你可能会猜到，为 `CiJobConnection` 类型（而非其他连接类型）设置一个特殊的 `limit` 字段的原因是，一个项目可能关联大量作业。该字段似乎用于限制后台进程中返回的作业数量（类似于数据库查询中的 `COUNT` 字段），从而提升整体查询性能。

![](img/621646_1_En_11_Fig69_HTML.jpg)

GraphQL 参考页面的截图。中间窗格标题为“带参数的字段”。参数以“名称”、“类型”和“描述”三列的形式列出。右侧窗格中“带参数的字段”选项被高亮显示。

图 11-69  
`CiJobConnection` 特殊限制字段的描述



### 变更类型（Mutation Type）章节

在了解了查询（Query）相关的类型之后，让我们将目光转向`Mutation`类型，其描述可在此处找到：[`https://docs.gitlab.com/ee/api/graphql/reference/#mutation-type`](https://docs.gitlab.com/ee/api/graphql/reference/#mutation-type)。与`Query`类型一样，`Mutation`类型也是一个单一类型，其入口点定义了可在各种对象上执行的可操作行为。图 11-70 展示了描述`Mutation`类型的章节。与`Query`类型类似，每个行为都有一组由该行为返回的字段，但与`Query`类型不同的是，每个行为都有一组参数，这些参数定义在一个单一的输入键（input key）之下。

![](img/621646_1_En_11_Fig70_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“变更类型”。变更类型的定义下方有一段示例代码。右侧窗格中的“变更类型”选项被高亮显示。

**图 11-70** — `Mutation`类型的 GraphQL 参考章节

为了说明这一点，让我们看一下图 11-71 所示的`createIssue`行为。正如创建 Issue 所预期的那样，`createIssue`变更需要大量的输入参数。这些参数集合构成了一个输入类型，在此例中为`CreateIssueInput`。请注意，输入类型不像查询入口点的返回类型那样，是一个指向文档其他部分的链接。其原因是，输入类型是特定于某个变更的，而例如`Project`对象则可以在多种场景中使用，例如作为返回类型、参数或字段值。

![](img/621646_1_En_11_Fig71_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“字段”。字段以三列形式列出，标签分别为：名称、类型和描述。右侧窗格中的“字段”选项被高亮显示。

**图 11-71** — `createIssue`变更的输入参数描述

继续关于`createIssue`的描述，图 11-72 展示了变更完成后返回的字段。所有变更行为都会返回一个`errors`字段，该字段仅仅是一个`字符串`消息列表（如果有的话）。^(¹⁰⁹) 通常情况下，变更会返回反映所做更改的对象，在此示例中，就是由`createIssue`行为创建的`Issue`对象。

![](img/621646_1_En_11_Fig72_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“字段”。字段以三列形式列出，标签分别为：名称、类型和描述。右侧窗格中的“字段”选项被高亮显示。

**图 11-72** — `createIssue`变更返回的字段描述

### 输入类型（Input Types）章节

关于变更输入类型，大多数参数都属于我们已经描述过的标量、枚举和对象类型。例如，图 11-71 中的`confidential`参数就是`布尔`标量类型。然而，也有一些输入参数不属于这些类别。对于这些参数，文档提供了“输入类型（Input types）”章节进行描述，该章节位于[`https://docs.gitlab.com/ee/api/graphql/reference/#input-types`](https://docs.gitlab.com/ee/api/graphql/reference/#input-types)。图 11-73 展示了输入类型的初始描述。

![](img/621646_1_En_11_Fig73_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“输入类型”。其下方是输入类型的定义，第一行写道：“可作为参数使用的类型，所有标量类型也可用作参数。” 右侧窗格中的“输入类型”选项被高亮显示。

**图 11-73** — 输入类型的 GraphQL 参考章节

作为一个通用输入类型的例子，图 11-74 展示了`CiVariableInput`类型的定义。它包含两个参数：`key`和`value`。这个输入类型被两个变更行为（`jobPlay`和`jobRetry`）的参数所引用。图 11-75 展示了`jobPlay`的描述，其中`variables`参数引用了`CiVariableInput`类型。

![](img/621646_1_En_11_Fig75_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“mutation.jobPlay”。以下参数被高亮显示：名称：variables，类型：CiVariableInput，描述：在执行手动作业时使用的变量。右侧窗格中的“mutation.jobPlay”字段被高亮显示。

**图 11-75** — `jobPlay`变更的描述，高亮显示了类型为`CiVariableInput`的`variables`参数

![](img/621646_1_En_11_Fig74_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“CiVariableInput”。参数以三列形式列出，标签分别为：名称、类型和描述。右侧窗格中的“CiVariableInput”字段被高亮显示。

**图 11-74** — 输入类型`CiVariableInput`的描述

### 抽象类型（Abstract Types）章节

我们以最后一组类型的描述来结束本章节：抽象类型。这些类型更多是出于开发目的，用于简化 GraphQL 中其他类型的定义。此章节可在 GraphQL 参考文档的以下位置找到：[`https://docs.gitlab.com/ee/api/graphql/reference/#abstract-types`](https://docs.gitlab.com/ee/api/graphql/reference/#abstract-types)。图 11-76 展示了抽象类型的描述。我们将依次讨论两种抽象类型：联合类型（union）和接口类型（interface）。

![](img/621646_1_En_11_Fig76_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“抽象类型”。两个描述具体类型的要点被高亮显示。右侧窗格中的“抽象类型”字段被高亮显示。

**图 11-76** — 抽象类型的 GraphQL 参考章节

#### 联合抽象类型（Union Abstract Types）

联合抽象类型是一种用于字段的类型，这些字段可以是多种其他对象类型中的一种。图 11-77 提供了一个很好的例子。该定义说明，一个`NotableType`类型的对象可以是`Design`、`Issue`或`MergeRequest`对象。为了在上下文中理解这一点，图 11-78 展示了`Discussion`类型的描述，其中定义了类型为`NotableType`的`notable`字段。这看起来有点复杂，为了更好地理解这些对象之间的联系，请回想一下，Issue 和合并请求（merge requests）可以拥有讨论区。讨论本身是一个独立的对象，因此讨论的`notable`字段只是定义了与设计（design）、Issue 或合并请求的“归属于”关系。

![](img/621646_1_En_11_Fig78_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“Discussion”。以下字段被高亮显示：名称：notable，类型：NotableType，描述：该讨论所属的对象。

**图 11-78** — `Discussion`类型的描述，高亮显示了类型为`NotableType`的`notable`字段

![](img/621646_1_En_11_Fig77_HTML.jpg)

一张 GraphQL 参考页面的截图。中间窗格的标题为“NotableType”。下方的文本内容如下：“代表一个支持笔记的对象。取值为以下之一：设计、Issue 和合并请求。” 右侧窗格中标注为“NotableType”的选项被高亮显示。

**图 11-77** — 联合抽象类型`NotableType`的描述



### 接口抽象类型

接口抽象类型用于为多个对象定义通用字段；这些对象可以拥有其他独特的字段，但始终会包含这些已定义的通用字段。以 CI/CD 变量为例，图 11-79 展示了 `CiVariable` 接口的描述。该接口定义了所有变量类型都必须包含的四个字段：`id`、`key`、`raw` 和 `value`。“实现”部分清晰地列出了包含这四个字段的五种变量类型。

![](img/621646_1_En_11_Fig79_HTML.jpg)

此截图展示了 GraphQL 参考页面。中间面板标题为 `CiVariable`，列出了其具体实现。字段以三列形式列出，分别标记为名称、类型和描述。`CiVariable` 的字段在右侧面板中高亮显示。

**图 11-79** 接口抽象类型 `CiVariable` 的描述

图 11-80 展示了 `CiGroupVariable` 对象的定义。高亮区域显示了由 `CiVariable` 接口定义的字段。其余字段（如 `environmentScope`）则特定于组变量。

![](img/621646_1_En_11_Fig80_HTML.jpg)

此截图展示了 GraphQL 参考页面。中间面板标题为 `CiGroupVariable`，字段以三列形式列出，分别标记为名称、类型和描述。名称为 `id`、`key`、`raw` 和 `value` 的字段被高亮显示。`CiGroupVariable` 的字段在右侧面板中高亮显示。

**图 11-80** `CiGroupVariable` 对象的描述，高亮显示了由 `CiVariable` 接口类型定义的字段

至此，我们已经涵盖了 GitLab GraphQL API 参考文档的整体结构。内容虽多，但一旦你掌握了导航方法，查找创建 GraphQL 查询或变更所需的信息就会变得得心应手。万一你真的迷失了方向，请记住，Web 浏览器的搜索功能可以帮助你找到路径。

## 本章小结

在本章中，我们涵盖了以下主题：

-   描述了如何使用 Web 浏览器进行 REST API 查询
-   展示了如何使用 `curl` 通过 REST API 创建、读取、更新和删除对象
-   介绍了 GitLab 更强大的 GraphQL API
-   演示了如何使用 GraphQL 探索工具 GraphiQL 来构建查询和变更
-   讨论了如何浏览 GraphQL 参考文档。

下一章，我们将探讨 GitLab 的两个特殊功能：创建供公众使用的 Web 文档以及在 Git 中存储二进制对象。

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20

