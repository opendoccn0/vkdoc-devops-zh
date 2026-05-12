# 性能与规划

在系统工程领域，没有比性能建议更易引发激烈争论的话题了。表 1-3 中的建议直接来自微软，属于最低配置要求。请特别注意新增的硬盘需求。同时，这些数字不包括在同一台服务器上安装 SharePoint 的建议；相关建议将在下一节中说明。我根据个人经验所做的注释见后续的说明。

表 1-3. 扩展与性能建议

| 用户数量 | 角色 | 配置 | CPU | 内存 | 硬盘 |
| --- | --- | --- | --- | --- | --- |
| 少于 250 个用户 | TFS 服务器 | 单服务器（Team Foundation Server 和数据库引擎安装在同一台服务器上）。 | 1 个单核处理器，2.13 GHz | 2 GB | 1 块 7.2k rpm 磁盘（125 GB） |
| 250 至 500 个用户 | TFS 服务器 | 单服务器（Team Foundation Server 和数据库引擎安装在同一台服务器上）。 | 1 个双核处理器，2.13 GHz | 4 GB | 1 块 10k rpm 磁盘（300 GB） |
| 500 至 2,200 个用户 | TFS 服务器 | 双服务器（Team Foundation Server 和数据库引擎安装在不同服务器上）。 | 1 个双核 Intel Xeon 处理器，2.13 GHz | 4 GB | 1 块 7.2k rpm 磁盘（500 GB） |
| | 数据库服务器 | 适用于前述配置中 500 至 2,200 个用户的数据库引擎部分。 | 1 个四核 Intel Xeon 处理器，2.33 GHz | 8 GB | 10k rpm SAS 磁盘阵列（2 TB） |
| 2,200 至 3,600 个用户 | TFS 服务器 | 双服务器（Team Foundation Server 和数据库引擎安装在不同服务器上）。 | 1 个四核 Intel Xeon 处理器，2.13 GHz | 8 GB | 1 块 7.2k rpm 磁盘（500 GB） |
| | 数据库服务器 | 适用于前述配置中 2,200 至 3,600 个用户的数据库引擎部分。性能相关。 | 2 个四核 Intel Xeon 处理器，2.33 GHz | 16 GB | 10k rpm SAS 磁盘阵列（3 TB） |

## 硬件

表 1-3 汇总了 Team Foundation Server 的通用硬件建议，按层级或角色划分。这些是良好的初始建议，但你需考虑可能提升配置的本地化因素。

## 扩展技巧：从单服务器到多服务器

如果你的 Team Foundation Server 2015 安装需要更高性能，第一步是确保满足本章所述的最低要求。由于场景众多，我们考虑以下情况：单服务器安装即将达到性能上限。在任何系统的性能建议图表中，你都会注意到一个公理：你永远无法在一台系统上获得足够的内存、足够快的处理器或足够快的磁盘子系统来支持所有组件。那么，通常应该扩展到何种程度？这实际上取决于 Team Foundation Server 中哪些组件使用最频繁。对许多人而言，最终往往是 SharePoint 服务器。之后，将数据库迁移到独立的 SQL Server 和 Reporting Services 服务器。

这里我只介绍了一个特定场景，你的情况可能不同。对于更高级的考量，我强烈建议你阅读 Visual Studio ALM Rangers 指南中关于 Team Foundation Server 性能建议的内容，地址为 [`http://vsarplanningguide.codeplex.com`](http://vsarplanningguide.codeplex.com/)。

## SharePoint 需求

Team Foundation Server 2015 与 SharePoint 2010 和 SharePoint 2013（包括 Foundation、Standard 或 Enterprise 版本）兼容。如果你计划在配置中使用 SharePoint 产品（实际上，为什么不想用呢？），你需要提升上述配置，或者使用另一台服务器来托管 SharePoint。需要提升多少？以 SharePoint Foundation 2013 为例（Team Foundation Server 会为你自动安装），它需要 64 位 4 核 CPU 以及至少 8 GB 内存。如果你在同时运行 SQL Server 的服务器上安装 SharePoint 2013（TFS 标准配置要求如此），SharePoint 建议系统内存为 24 GB；如果你只有 8 GB 内存，当只有 10 GB 时 Team Foundation 安装程序会发出警告，但你仍可完成安装。我的建议是，如果你打算将 SharePoint 安装在 Team Foundation Server 所在的同一台服务器上，请阅读 [`http://technet.microsoft.com/en-us/library/cc262485(v=office.15).aspx`](http://technet.microsoft.com/en-us/library/cc262485(v=office.15).aspx) 上的要求。至少，应在 Team Foundation Server 现有最低配置基础上，增加内存和磁盘需求。

## SQL Server 需求

你可以使用 SQL Server 2012 或 SQL Server 2014，并有以下多种选择：

- Team Foundation Server 的基本配置，附带 SQL Server 2014 Express
- SQL Server 2014 的受支持版本之一（Express、Standard 或 Enterprise）
- 现有 SQL Server 2012 或 SQL Server 2014 安装

无论哪种情况，你的服务器都必须符合表 1-4 中详述的受支持配置之一。

表 1-4. SQL Server 需求

| 需求 | 支持的配置 |
| --- | --- |
| 受支持版本 | SQL Server 2014 Express（SQL Server 高可用性支持有限或无，请参阅关于命名的说明）。SQL Server 2014 Standard 版本（SQL Server 高可用性支持有限或无）。SQL Server 2014 Enterprise 版本。SQL Server 2012 Express with SP1（SQL Server 高可用性支持有限或无，请参阅关于命名的说明）。SQL Server 2012 Standard Edition with SP1（SQL Server 高可用性支持有限或无）；强烈建议在 SQL Server 2012 SP1 之上安装 CU2 或更高版本。SQL Server 2012 Enterprise Edition with SP1；强烈建议在 SQL Server 2012 SP1 之上安装 CU2 或更高版本，或至少安装修补程序 `KB2793634`。 |
| Team Foundation Server 必需组件 | 数据库引擎服务（即你的 SQL 数据库）。全文和语义搜索提取。 |
| 报告必需组件 | Reporting Services——原生模式。Analysis Services。 |
| 排序规则设置 | 必须区分重音。不区分大小写。不能是二进制。不能是二进制码点。有关详细信息，请参见 [`http://msdn.microsoft.com/en-us/library/dd578603.aspx`](http://msdn.microsoft.com/en-us/library/dd578603.aspx)。 |
| 身份验证 | Windows 身份验证。 |
| 服务帐户 | 可使用域帐户或内置帐户。 |

### SQL Server 2014 性能

TFS 2013 Update 2 增加了对 SQL 2014 的支持，TFS2015 同样支持。唯一的问题是，运行 SQL Server 2014 的硬件要求远高于早期版本，因此，如果你之前使用的是最低配置的 SQL 安装，SQL Server 2014 可能会显得非常占用性能。这一点让不少人措手不及，并引发了大量技术支持电话。这对你意味着什么？如果你原本就打算将升级到 SQL Server 2014 作为安装的一部分，那么你可能需要事先进行更多规划和升级。对于支持 500 名以上用户的安装，一个良好的经验法则是：为每个集合数据库增加 0.4 GB 内存。关于此问题的更多详细信息，或者如果你已安装 SQL 2014 并遇到特定问题，微软知识库文章 [`http://support.microsoft.com/kb/2953452/en-us`](http://support.microsoft.com/kb/2953452/en-us) 将对你有所帮助。

### TFS Express SQL 命名要求

使用 TFS Express 时有一个奇怪之处：它仅支持使用默认实例名称 `"SQLExpress"` 的 SQL Server Express。我怀疑大多数选择这款免费版 TFS 的人不会在意，但指出这一点以避免日后麻烦，还是值得的。



### Team Foundation Server 支持的 SQL Server 高可用性功能

你可能已经听说过 SQL Server 2012 和 SQL Server 2014 中的新增高可用性（HA）功能。要使用这些功能，需要进行特定于 Team Foundation Server 的配置。开发团队尽力使 HA 功能独立于 Team Foundation Server，但正如表 1-5 所示，仍需要进行一些配置。

表 1-5. 高可用性功能支持

| SQL Server 高可用性功能 | TFS 支持 | 是否需要 TFS 配置？ |
| --- | --- | --- |
| AlwaysOn 故障转移群集实例（曾称为故障转移群集）/ 故障转移群集 | 是 | 否 |
| AlwaysOn 可用性组（在 TFS 2015 中现在可以使用多个可用性组） | 是 | 是（必须将你的 `TFS_Configuration` 数据库及所有 `TFS_Collection` 数据库包含在该组中。仅限在高级向导的安装或升级过程中选择此选项） |
| SQL 镜像（已弃用的功能。可用，但不推荐使用。请改用 AlwaysOn 可用性组） | 是 | 否 |
| SQL 复制 | 否 | 否 |
| SQL 日志传送 | 否 | 否 |

这些高级功能的配置与规划远远超出了本书所能涵盖的范围。如果你正在考虑/计划在 TFS 环境中使用这些功能，那么底线是确定你对停机时间的容忍度，然后规划支持该目标的 HA 配置。如需进一步阅读，我推荐查看以下 Microsoft 链接：[`http://msdn.microsoft.com/en-us/library/vstudio/jj662725.aspx`](http://msdn.microsoft.com/en-us/library/vstudio/jj662725.aspx) 。

### 不要触碰 TFS 数据库！

对于使用脚本、查询等对任何 TFS 数据库执行读取操作，并尝试在脚本运行时获取支持的用户，Microsoft 支持部门已变得有些恼火。因此，如果真的需要联系支持，或者你打算升级现有安装，我建议之前先关闭这些操作。多年来，人们编写脚本读取 TFS 数据库，主要是为了弥补管理功能的不足，或获取难以通过其他方式获取的统计数据。例如，我就开发了一些用于安全检查的相当巧妙的查询。虽然读取操作通常是非破坏性的，但它们确实会给系统带来负载，并可能干扰调试工具或升级过程。

### Active Directory

如果多台服务器都在同一个 Active Directory 域中，并且该域的功能级别受 Team Foundation Server 支持，那么你可以将 Team Foundation Server 安装在这些服务器上。也支持在工作组中单台服务器上安装。但是，你不能在运行 Windows NT Server 4.0（是的，现在仍有一些在运行）域控制器的服务器上安装 Team Foundation Server。表 1-6 显示了不支持的功能级别。对于 TFS 2015，当前认为所有其他功能级别都是受支持的。

表 1-6. 功能级别与 Active Directory

| Active Directory 域的功能级别 | 受支持情况 |
| --- | --- |
| 运行 Windows NT Server 4.0、Windows 2000、Windows Server 2003 和 Windows Server 2003 R2 的 Windows 2000 混合模式域控制器。 | 否 |
| 运行 Windows NT Server 4.0、Windows Server 2003 和 Windows Server 2003 R2 的 Windows Server 2003 临时模式域控制器。 | 否 |

### 端口

你可能需要在防火墙上打开一些端口，以便 Team Foundation Server 能够与其所需的各种接口进行通信。表 1-7 显示了你需要确保打开的默认端口。如果你修改了安装设置，则需要验证环境中这些端口的配置。如果你在较大的公司工作，可能需要与 IT 部门沟通。

表 1-7. 端口

| 服务 | 默认 TCP 端口 | 备用端口？ |
| --- | --- | --- |
| SQL 服务（数据库引擎）注意：这用于默认实例（第一个）；对于命名实例，它使用动态分配的端口。请使用 `SQL Server Configuration Manager` 进行查找。 | 1433 | 备用端口 |
| SQL 浏览器服务（数据库引擎） | 1434 | 备用端口 |
| SQL Server Analysis Services 重定向程序 | 2382 | 备用端口 |
| SQL Server Analysis Services | 2383 | 备用端口 |
| SQL Server Reporting Services | 80 | 备用端口 |
| 报表服务器（如果不在 Team Foundation Server 上） | Windows Management Instrumentation (WMI) | 共享服务主机，通过 DCOM 分配端口 |
| 默认网站（用于 SharePoint；如果不确定，可以使用 `Internet Information Services (IIS) Manager` 进行检查） | 80 | 备用端口 |
| SharePoint 管理中心（如果不确定，只需启动应用程序并检查；如果需要更改，则需在此处和 IIS 中该站点的绑定中进行更改） | 17012 | 备用端口 |
| Team Foundation Server | 8080 | 备用端口 |
| Team Foundation Server 代理 | 8081 | 备用端口 |
| Release Management Server（如果你正在使用此功能） | 1000 | 备用端口 |

此外，如果你使用 Windows 防火墙，安装过程将为你设置端口。如果你使用其他防火墙，则需要查看文档或咨询本地 IT 人员，以了解如何打开这些端口。

### 语言要求

Team Foundation Server 支持其所安装的操作系统的语言。但是，在某些情况下，它也可以安装在非英文系统上并以英文运行。你可能会问为什么？考虑一下这种情况：你可能与全球各地的开发团队合作，他们使用不同的服务器，你希望将这些服务器纳入横向扩展部署中。虽然操作系统很可能以本地语言部署，但你很可能希望 TFS 环境使用一种通用语言。SharePoint 会稍微复杂一些。SharePoint 必须始终与 TFS 服务器上的语言包匹配。表 1-8 显示了操作系统语言、TFS 和 SharePoint 的允许组合。

表 1-8. 语言要求

| 操作系统 | Team Foundation Server | SharePoint |
| --- | --- | --- |
| 英文 | 英文 | 英文 |
| 英文 | 非英文语言 | 语言（或语言包）必须与 Team Foundation Server 匹配 |
| 非英文语言 | 英文 | 英文（或添加英文语言包） |
| 非英文语言 | 语言必须与操作系统匹配 | 语言（或添加的语言包）必须与 Team Foundation Server 匹配 |



