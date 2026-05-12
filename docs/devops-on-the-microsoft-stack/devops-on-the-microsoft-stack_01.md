# 微软技术栈上的 DevOps

![A978-1-4842-1446-6_CoverFigure.jpg](img/A978-1-4842-1446-6_CoverFigure.jpg)  
Wouter de Kort  
微软技术栈上的 DevOps

![A346706_1_En_BookFrontmatter_Figa_HTML.png](img/A346706_1_En_BookFrontmatter_Figa_HTML.png)

本文作者提及的任何源代码或其他补充资料，读者均可从 [`www.apress.com`](http://www.apress.com) 获取。如需了解如何查找本书源代码的详细信息，请访问 [`www.apress.com/source-code/`](http://www.apress.com/source-code/)。

ISBN 978-1-4842-1447-3  
电子书 ISBN 978-1-4842-1446-6  
DOI 10.1007/978-1-4842-1446-6  
美国国会图书馆控制号：2016939388  

© Wouter de Kort 2016  
微软技术栈上的 DevOps

常务董事：Welmoed Spahr  
首席编辑：James DeWolf  
开发编辑：Douglas Pundick  
技术审校：Josh Garverick 和 Willy-Peter Schaub  
编辑委员会：Steve Anglin, Pramila Balen, Louise Corrigan, James DeWolf, Jonathan Gennick, Robert Hutchinson, Celestin Suresh John, Michelle Lowman, James Markham, Susan McDermott, Matthew Moodie, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Gwenan Spearing  
协调编辑：Melissa Maldonado  
文字编辑：Kezia Endsley  
排版：SPi Global  
索引编制：SPi Global  
插图制作：SPi Global  

如需了解翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 [`www.apress.com`](http://www.apress.com)。  

Apress 及 friends of ED 书籍可批量购买，用于学术、企业或促销用途。大多数图书也提供电子书版本和许可证。如需了解更多信息，请参阅我们的特别批量销售 – 电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。  

标准 Apress。本书中可能包含商标名称、标识和图像。我们未在每次出现商标名称、标识或图像时使用商标符号，而是仅在编辑性表述中使用这些名称、标识和图像，以维护商标所有者的权益，且无意侵犯商标权。本书中使用的商品名称、商标、服务标志及类似术语，即使未经特别标注，也不应被视为对其是否受专有权利保护的意见表达。  

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书内容不作任何明示或暗示的保证。  

本书采用无酸纸印刷  
由 Springer Science+Business Media New York 向全球图书市场发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springer.com`。  

Apress Media, LLC 是一家加利福尼亚州有限责任公司，其唯一成员（所有者）为 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

## 前言

微软的 Team Foundation Server (TFS) 和 Visual Studio Team Services (VSTS) 是支持 DevOps 的两款卓越产品。它们提供了从规划到持续交付所需的一切功能。

无论您使用何种编程语言或目标平台，这些产品的特性和功能均可用。从本地部署到云端，从 PC 到 Mac，从 Android 到 iOS，无所不包。

借助内置的 Web 访问功能，您可以通过任何支持网络的设备跟踪项目。

TFS 和 VSTS 起初可能令人望而生畏，因为它们涵盖了行业内最广泛的功能。然而，Wouter 将带您逐步了解这些特性和功能，使您能够在 DevOps 之旅中开始使用它们。

我曾有幸与 Wouter 在多个 ALM Ranger 项目中合作，他的知识和经验给我留下了深刻印象。当得知 Wouter 正在撰写一本关于 DevOps 的书籍时，我感到非常高兴，因为我完全信任他在该领域的卓越能力。

DevOps 是人员、流程与产品的结合，旨在为最终用户持续交付价值。*《微软技术栈上的 DevOps》*将教会您如何使用那些能够塑造流程、赋能团队构建出色应用程序的产品。

Donovan Brown

## 序言

在学习敏捷和 DevOps 的过程中，我阅读了一些优秀的书籍。我研究了微软应用程序生命周期管理 (ALM) 工具包的不同组成部分，例如 Visual Studio Team Services 和 Azure，并了解了它们的工作原理。我还阅读了一些关于在帮助组织实施 DevOps 和敏捷时可能遇到的问题的书籍。

然而，我一直缺少一本能够解答以下问题的书：

*   我应该何时引入微软工具集的哪个部分？
*   各个不同部分如何协同工作？
*   我如何帮助团队成员理解 ALM、敏捷和 DevOps 的优势？

这就是我写这本书的原因。本书不仅向您展示如何使用这些工具，还教您如何让一切协同工作，并确保您的团队愿意使用它们。本书不仅关注单个工具，还关注工具之间的协作，以及如何利用它们帮助您的整个团队。

所以，主要来说，我写这本书是因为这正是我希望在我开始接触 DevOps 时就能了解的内容。

### 本书读者对象

本书聚焦于微软开发技术栈上的敏捷、DevOps 和应用程序生命周期管理技术。它将向您展示如何使用 VS Team Services、Visual Studio 和 Azure。本书主要面向使用 Visual Studio 进行 .NET 应用程序开发的有经验的开发人员。无需具备 Team Foundation Server、Azure 和 VS Team Services 的预备知识。了解 Scrum 的基础知识将是一个加分项。

然而，开发人员并非本书的唯一读者。本书不仅解释了这些工具，还向您展示了 DevOps 能为组织带来什么，以及当前最先进的技术可以实现什么。这意味着，无论您是在微软技术栈还是其他开发平台上对 DevOps 着迷，本书都值得一读。您可以选择按任何顺序阅读本书中您感兴趣的任何部分。这完全取决于您。



## 先决条件

要跟随本书中的示例进行操作，你需要访问一个 VS Team Services 账户，或者已安装最新更新（或更新版本）的 Team Foundation Server 2015 的本地部署。你可以使用 VS Team Services 的免费账户，并在试用期内启用所有功能。如果试用期结束，你可以使用基本许可证来完成大部分示例。只有少数高级示例需要 MSDN 订阅。此外，你还需要安装已获取最新更新（或更新版本）的 Visual Studio 2015。要了解 Application Insights 及某些部署选项，你还需要一个 Azure 订阅，可以是试用版、MSDN 或即用即付订阅。

在有关持续集成和技术债务管理的章节中，最好具备 C# 和 .NET Framework 的知识。

## 致谢

我要感谢以下人士的支持和帮助：

*   我的妻子艾莉丝。感谢你允许我编写这本书！
*   Apress 团队帮助我完成了这本书的制作，特别是 James DeWolf、Melissa Maldonado 和 Douglas Pundick。
*   Willy-Peter Schaub。谢谢你让我成为 ALM Rangers 的一员，并感谢你在这本书上给我的所有建议。
*   Josh Garverick。感谢你的支持以及你做的所有审阅工作。
*   Donovan Brown。你对 DevOps 的热情令人难以置信且极具感染力。感谢你的反馈和鼓励。
*   Microsoft 产品组的所有成员，他们审阅了章节，并帮助我处理了只有他们才了解的所有细微细节。特别感谢 Jean-Marc Prieur、Rohit Bansal、Jeff Levinson、Ravi Shanker、Gopinath Chigakkagari、Shruti Poddar、Biju Venugopal 和 Vijay Machiraju。
*   我在 Ordina 的同事们，他们倾听了我的计划并审阅了材料：Eelco Koster、Daniel van der Starre、Jeroen Ploeg、Jasper Jak 和 Peter de Nijs。



## 目录

