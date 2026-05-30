# 您应探索的其他 TFS 功能

不幸的是，当您在紧迫的期限内编写一本基础书籍时，您没有足够的篇幅来包含 TFS 提供的所有功能，即使是在高层面。我想简要地向您介绍几个我认为您应该自行研究的功能领域，看看它们是否能为您的部署增加价值。当然还有更多功能，但我发现以下功能最有趣，我想您也可能会有同感。

## 实验室管理

实验室管理是 TFS 的虚拟机生成管理系统。它可以与生成管理和测试结合使用，根据需要提供资源调配或生成和测试配置。它绝不是必不可少的元素；我大约只有一半的时间为客户部署它。当我不部署它时，是因为客户确实不需要它提供的内容（运营规模太小），或者他们已经有了一个运行良好的竞争解决方案。您可以使用实验室管理来管理标准环境（任何类型的物理机和单机虚拟机）和 SCVMM（System Center Virtual Machine Manager）环境，后者可以是多层 Hyper-V 机器（实际上只是 Hyper-V）。它可以在 Team Foundation 管理控制台中进行配置。您可以在 `https://msdn.microsoft.com/en-us/library/dd936084.aspx` 上了解更多信息。

## 发布管理

发布管理是 TFS 家族中一个有趣的新产品。它允许您直接从持续集成构建中跨所有环境自动化部署过程。它让您可以暂存环境并创建基于审批的工作流，以便规划从开发到测试再到生产的过渡，而不是偶然发生或由偶尔出现的惯性驱动。它的设置并不极其困难；只需要一些规划。一旦启动并运行，您可以密切关注所有发布的状态，并知道问题出在哪里。它为可能需要更高级别审查的环境提供了额外的可追溯性。它还使原本复杂的部署序列易于遵循和可重复。

在图 10-5 和 10-6 中，您可以看到三层环境的简单工作流布局和一个发布任务库。您可以在 `https://msdn.microsoft.com/Library/vs/alm/Release/overview-rm2015` 上了解更多信息。

![A978-1-4842-0571-6_10_Fig5_HTML.jpg](img/A978-1-4842-0571-6_10_Fig5_HTML.jpg)

图 10-5. 发布管理：发布路径

![A978-1-4842-0571-6_10_Fig6_HTML.jpg](img/A978-1-4842-0571-6_10_Fig6_HTML.jpg)

图 10-6. 发布管理：您可以一致重用的操作

### ALM 虚拟机

严格来说，这并非一个功能特性，但我还是想提一下。Visual Studio ALM 虚拟机——最初由微软的布莱恩·凯勒（Brian Keller）构建——是深入了解 `TFS` 和 Visual Studio 的极其宝贵的资源。您可以利用它们来查看一个配置了示例数据的完整系统是什么样子。此外，还有一系列动手实验室，您可以在安全环境中熟悉各项功能。我以前用过这些资源，它们对我非常有价值。我甚至在这本书中引用了其中的一些截图。您可以在 [`http://vsalmvm.azurewebsites.net/alm-vm-2015-available-now/`](http://vsalmvm.azurewebsites.net/alm-vm-2015-available-now/) 上了解更多信息。

在该网站上，您不会了解到的一点是：除了 `Hyper-V` 环境外，您实际上还可以使用 Oracle VM VirtualBox 免费软件应用程序将其托管在几乎任何地方。只需按照 `Hyper-V` 的说明配置虚拟机，但在 VirtualBox 中进行操作即可。在旧版本中，您必须将 `VHD` 文件移动到 IDE 虚拟控制器，但从版本 `5.0.8 r103449` 开始，默认的 SATA 控制器似乎也能正常工作。您可以在图 10-7 中看到我运行的虚拟机。

![A978-1-4842-0571-6_10_Fig7_HTML.jpg](img/A978-1-4842-0571-6_10_Fig7_HTML.jpg)

图 10-7. 运行在 VirtualBox 虚拟机上的 Visual Studio ALM 虚拟机

### 总结

本章涵盖了报告以及我认为您应该探索的其他几个领域。我希望您觉得本书对您探索 Team Foundation Server 2015 有所帮助。本书远非详尽之作，但至少应该能让您入门，并让您知道应该在哪些方面进行更深入的研究。Team Foundation Server 是开发世界中的一种力量倍增器，它是一种罕见的工具，可以帮助一个五人小开发团队理清快速移动项目的混乱局面，也可以帮助大型企业维护一致的实践。

## 索引

**A**
- ALM 虚拟机
  - 防病毒软件 IIS 进程排除
  - SQL 和 SharePoint

**B**
- 生成管理
  - 管理界面 代理池 生成定义 生成资源管理器 队列 保存步骤界面
  - 模板 触发器选择 命令窗口
  - 生成代理
  - PowerShell
  - PowerShell 命令窗口
  - Team Foundation 生成保留策略 安全性
  - 启动/重启生成代理
  - 调优代理 生成服务配置
  - 管理控制台与生成配置 代理配置中心
  - 配置完成
  - CPU 与 RAM 磁盘子系统
  - 新生成服务器安装 就绪性检查
  - 审查设置
  - 服务帐户选择 摘要界面
  - Team Foundation 生成服务对话框
  - 团队项目集合

**C**
- 集合管理
  - 架构 容器
  - 数据库 命名约定
  - 资源 团队项目
  - 持续集成 (CI) 测试

**D**
- 分离进度

**E, F, G**
- Excel 报表

**H**
- HTTPS。参见 HTTP 安全协议 (HTTPS)
  - HTTP 安全协议 (HTTPS)

**I, J, K**
- 安装，TFS
  - 高级升级
  - 应用程序层
  - 基本服务 类别
  - 位置，选择
  - 媒体选择
  - 协商身份验证
  - 新安装 进度界面
  - 标准单服务器
  - 项目配置向导选择
  - 升级工作流
  - 安装验证
  - 日志目录
  - 服务器 URL
  - 服务与 Web
  - Web 访问管理员界面
  - Web 访问主页
  - Web 访问 URL 服务

**L**
- 实验室管理

**M, N, O, P, Q**
- Microsoft 基线安全分析器 (MBSA)
  - Microsoft 开发者网络 (MSDN)

**R**
- 发布管理服务器
  - 报告功能，TFS
  - Excel 报表
  - SharePoint 仪表板
  - SQL 报告服务报表

**S**
- 安全套接层 (SSL)
  - 安全性，TFS
  - Active Directory 组
  - 默认组
  - HTTPS 暂停项目 SSL
  - 用户与组
  - VPN
  - Web 访问
  - SharePoint 仪表板
  - SharePoint 要求
  - SharePoint SharePoint
  - 源代码管理
  - 本地工作区
  - 服务器工作区
  - 源代码管理资源管理器
  - 分支
  - 签入与签出
  - 合并
  - 团队项目
  - 将解决方案添加到源代码管理 文件夹名称，位置确认
  - 源代码复选框
  - 源代码管理资源管理器
  - 工作区设置配置
  - 本地路径定义
  - 映射通知
  - SQL 维护
  - 备份
  - `DBCC CHECKDB`
  - `ERRORLOG` 监视器
  - `PAGE_VERIFY=CHECKSUM`
  - SQL 报告服务报表
  - SQL Server 要求
  - 高可用性 (HA)
  - 服务器
  - Express
  - SQL Server
  - SQL Server
  - SSL。参见安全套接层 (SSL)

**T**
- Team Foundation Server 2013 (TFS 2013)
  - 架构
  - 高可用性 (HA)
  - 扩展服务器
  - 安装
  - 64 位服务器操作系统 (OS)
  - 帐户和权限清单
  - Server Core 安装
  - 服务器操作系统 语言要求
  - MSDN 端口更改
  - 默认缩放和性能
  - SharePoint 要求
  - 单服务器安装
  - SQL Server 要求
  - TFS 数据库
  - Visual Studio
  - Team Foundation Server 维护
  - 防病毒软件 备份
  - 配置备份
  - 电子邮件警报
  - 位置就绪性检查
  - 报告加密密钥
  - 报告服务数据库
  - 审查计划
  - 计划备份
  - SharePoint 数据库
  - 磁盘空间
  - MBSA
  - SQL 维护
  - WSUS
  - Team Foundation Server，测试功能
  - Team Web 访问
  - Sprint 项目选择
  - 套件类型选择
  - 测试用例创建
  - 测试用例视图
  - 测试中心
  - 测试计划创建
  - 测试结果图表
  - 测试运行器
  - 测试运行图表
  - Team Foundation 版本控制 (TFVC)
  - 团队项目集合
  - 管理员组
  - 附加集合功能
  - 集合数据库
  - 完全分离
  - 配置审查
  - 配置成功
  - 确认数据库创建
  - 数据库向导
  - 数据层
  - 默认集合


# 默认 SQL Server

## 部署

## 分离集合

## 环境

## 熟悉界面

## 场管理员组

## 重要项目

## 实验室管理

## 列出可用数据库

## 维护操作

## 已移动集合

## 命名约定

## 就绪性检查

## 报告集合

## 报告位置

## 服务器文档

## 服务器管理工作室

## 服务消息

## SharePoint 集合

## SharePoint 产品

## SharePoint 站点

## 网站集

## 拆分

## SQL 备份

## 实用程序

## 更严格的环境

## 目标服务器验证测试

## 警告日志

## Web 应用程序

## 团队项目管理

### 管理员组

### 帐户管理界面

### 组成员资格

### Web 访问控制面板

### Windows 用户\组对话框

## Git

### 命名约定

### 项目集合关系

### 报告主页

### 角色分配条目界面

## 安全性

### 安全性

### SharePoint 权限

### SQL 服务器数据库

### 数据库引擎连接

### 数据库角色属性

### 用户添加

### 用户选择

### 团队项目边界

## TFS 流程支持

### TFVC

### Visual Studio 2015 流程模板

### 选择项目

### 项目创建确认

### 项目名称与描述

### SharePoint 站点

### 源代码控制选择

### 团队资源管理器

### TFS 服务器对话框

### TFS 数据库

### Active Directory 功能级别

### Windows NT Server 4.0

### TFVC。参见 Team Foundation 版本控制 (TFVC)

## U 升级，TFS

### 备份

### 就地升级

### 安装程序，选择

### 旧版本

### 选项，选择

### 路径

### 性能，高级升级

### 先决条件

### SharePoint/SQL 报告服务

### SQL 服务器步骤

### 备份最新服务包

### 要求，分析

### 卸载，TFS 2010

### 选项选择

## V 虚拟专用网络 (VPN)

### Visual Studio 2013。参见 Team Foundation Server 2013 (TFS 2013)

### VPN。参见虚拟专用网络 (VPN)

## W, X, Y, Z Windows Server Update Services (WSUS)

### 工作管理

### 项目管理界面

### 链接界面选择

### Team Foundation Server 管理，选择

### 待办事项界面

### 待办事项选择

### 迭代/Sprint 和选项 选择设置

### Scrum 面板

### 团队对话框创建

### 用户添加

### WSUS。参见 Windows Server Update Services (WSUS)
