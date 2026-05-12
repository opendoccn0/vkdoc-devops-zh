# 排版处理结果

![A978-1-4842-3643-7_CoverFigure.jpg](img/A978-1-4842-3643-7_CoverFigure.jpg)
Suren Machiraju 与 Suraj Gaurav  
Azure 应用程序的 DevOps  
在 Azure 上部署 Web 应用程序

![A465287_1_En_BookFrontmatter_Figa_HTML.png](img/A465287_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过本书的产品页面在 GitHub 上获取，该页面位于 [www.​apress.​com/​978-1-4842-3642-0](http://www.apress.com/978-1-4842-3642-0)。如需更详细信息，请访问 [`​www.​apress.​com/​source-code`](http://www.apress.com/source-code)。

ISBN 978-1-4842-3642-0  
电子版 ISBN 978-1-4842-3643-7  
[`doi.org/10.1007/978-1-4842-3643-7`](https://doi.org/10.1007/978-1-4842-3643-7)

美国国会图书馆控制编号：2018944115

© Suren Machiraju, Suraj Gaurav 2018  
本作品受版权保护。出版商保留所有权利，涵盖材料的整体或部分，特别包括翻译权、重印权、插图再使用权、朗诵权、广播权、缩微胶片复制权或任何其他物理形式的复制权，以及信息存储与检索、电子改编、计算机软件或目前已知或未来开发的相关或不同方法的传输权。

本书中可能出现商标名称、标识和图像。对于商标名称、标识或图像，我们并未在每次出现时使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商号、商标、服务标志及类似术语，即使未被明确标识，也不应被视为对其是否受专有权利保护的看法表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑及出版商对可能出现的任何错误或遗漏不承担任何法律责任。出版商对本书所含内容不作任何明示或暗示的担保。

本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。

Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）为 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

怀着深深的感激之情，我将本书献给我的兄弟 Raghu Machiraju 和我的姐妹 Rajasri Kota。  
——Surendra Machiraju

我将本书献给我的母亲 Shanti Sinha。  
——Suraj Gaurav

## 前言

倾听客户的声音并持续演进软件是成功的关键。DevOps 方法论实现了这种持续开发；然而，挑战在于如何驾驭庞大的工具和流程体系以实现这一目标。本书《Azure 部署的 DevOps》是驾驭 DevOps 的完美指南。Suraj 和 Suren 提供了易于阅读的菜谱式指导，教您如何使用工具并确保 Azure 应用程序成功部署。

我感谢 Suren 和 Suraj 与更广泛的社区分享他们的专业知识——我们的业务已从中受益。

谢谢。

![A465287_1_En_BookFrontmatter_Figd_HTML.jpg](img/A465287_1_En_BookFrontmatter_Figd_HTML.jpg)

Kevin Bone  
首席执行官  
`MyCustomerData.com`

## 引言

在软件开发世界中，当务之急是缩短所有产品开发生命周期的周期，这也就是所谓的敏捷方法论。敏捷方法论基于客户反馈，并支持快速创新。这种创新需要新的流程和工具。欢迎来到 DevOps 的世界。本书是您进行 DevOps 产品开发的搭便车指南！

### 谁应阅读本书？

这是一本技术书籍，为开发人员和发布工程师提供了巨大价值。项目经理会发现它有助于理解与 DevOps 相关的工作流程。

### 您将学到什么

您将学到设置 DevOps 环境以支持 Azure 部署所需的一切。这包括以下主题：

*   Azure 部署的 DevOps 概述，包括现有工具的调查。
*   关于使用独立工具 `Octopus Deploy` 和 `TeamCity` 管理 DevOps 环境的菜谱式指导。
*   关于使用集成开发平台——Microsoft Visual Studio Team Services (`VSTS`) 的菜谱式指导。
*   入门代码示例，供您使用本书详述的技术快速启动您的环境和流程。

我们感谢您为本书投入的时间。我们期待收到您的反馈，以改进本书及未来的版本。



