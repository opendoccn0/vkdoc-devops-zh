
![](img/A978-1-4842-1275-2_CoverFigure_HTML.jpg)

![A978-1-4842-1275-2_CoverFigure_HTML.jpg](img/A978-1-4842-1275-2_CoverFigure_HTML.jpg)  
Bob Familiar  
《微服务、物联网与 Azure：利用 DevOps 和微服务架构交付 SaaS 解决方案》

![A978-1-4842-1275-2_BookFrontmatter_Figa_HTML.png](img/A978-1-4842-1275-2_BookFrontmatter_Figa_HTML.png)

作者在本文中提及的任何源代码或其他补充材料，读者均可通过 [`www.apress.com`](http://www.apress.com/) 获取。如需了解如何查找本书源代码的详细信息，请访问 [`www.apress.com/source-code/`](http://www.apress.com/source-code/)。

ISBN 978-1-4842-1276-9 e-ISBN 978-1-4842-1275-2 DOI 10.1007/978-1-4842-1275-2  
© Apress 2015  
《微服务、物联网与 Azure：利用 DevOps 和微服务架构交付 SaaS 解决方案》

常务董事：Welmoed Spahr  
首席编辑：James DeWolf  
开发编辑：Douglas Pundick  
技术审校：Jeff Barnes  
编辑委员会：Steve Anglin, Gary Cornell, Louise Corrigan, James T. DeWolf, Jonathan Gennick, Robert Hutchinson, Michelle Lowman, James Markham, Susan McDermott, Matthew Moodie, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Gwenan Spearing, Matt Wade, Steve Weiss  
协调编辑：Melissa Maldonado  
文字编辑：Mary Behr  
排版：SPi Global  
索引编制：SPi Global  
插图：SPi Global

如需了解翻译授权信息，请发送电子邮件至 `rights@apress.com`，或访问 [`www.apress.com`](http://www.apress.com/)。  
Apress 及 friends of ED 的图书可批量购买，用于学术、企业或推广用途。多数图书也提供电子书版本及授权。如需更多信息，请参阅我们的特殊批量销售 – 电子书授权网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。

本作品受版权保护。出版商保留所有权利，无论涉及全部或部分资料，特别是翻译、重印、重用插图、朗诵、广播、以缩微胶片或任何其他物理方式复制、传输或信息存储与检索、电子改编、计算机软件，或现在已知或以后开发的类似或不同方法。免除此法律限制的情况包括：与评论或学术分析相关的简短摘录，或专门为在计算机系统上输入和执行而提供的材料，仅供作品购买者专用。仅根据出版商所在地现行版权法的规定，允许复制本出版物或其部分内容，且必须始终获得 Springer 的许可。使用许可可通过版权清算中心的 RightsLink 获取。违反相关版权法将受到起诉。

本书中可能出现商标名称、徽标和图像。我们不在每次出现商标名称、徽标或图像时使用商标符号，而是以编辑方式使用这些名称、徽标和图像，以利于商标所有者，并无意侵犯商标。本出版物中使用的商品名、商标、服务标志及类似术语，即使未明确标识，也不应被视为关于其是否受专有权利保护的立场表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本文所含内容不作任何明示或暗示的保证。

本书在全球图书贸易中由 Springer Science+Business Media New York 发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springer.com`。Apress Media, LLC 是加利福尼亚州有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc.（SSBM Finance Inc.）。SSBM Finance Inc. 是一家特拉华州公司。

谨以此书献给我了不起的妻子曼迪，她是我源源不断的灵感源泉；以及我的孩子们，阿里安娜和鲍比，他们的才华、洞察力和智慧从未停止让我惊叹。

## 引言

《微服务、物联网与 Azure》论证了采用高速、持续交付流程来创建可靠、可扩展的“软件即服务”解决方案的理由。这些解决方案采用微服务架构设计和构建，部署到 Azure 云，并通过自动化进行管理。SaaS 应用程序是每周 7 天、每天 24 小时可用、可在任何设备上运行、可弹性伸缩且能适应变化的软件产品。本书通过代码、脚本、练习和一个可工作的参考实现，为软件开发人员、架构师和运维工程师提供关于这种软件开发方法的实用指导。

本书将给出微服务的工作定义，并将其与传统的单一整体式分层架构进行对比。将通过一个虚构的家庭生物医学初创公司的参考实现，来演示微服务架构和跨领域及业务服务的自动化能力，以及物联网（IoT）的连接设备场景。将详细介绍多个 Azure PaaS 服务，包括 `storage`、`SQL Database`、`DocumentDb`、`Redis Cache`、`Cloud Services`、`Web APIs`、`API management`、`IoT Hub`、`IoT Suite`、`Event Hub`、`Stream Analytics`。最后，我们将展望未来，考察 `Service Fabric`，以了解微服务如何成为在云中构建可靠软件的事实标准方法。

### 参考实现

该参考实现提供了多个微服务的自动化脚本和源代码，以及在该解决方案上下文中扮演不同角色的多个客户端应用程序。`PowerShell` 脚本自动化了在 Azure 中预配、构建和部署家庭生物医学解决方案的任务。为控制运行参考实现的成本，还提供了解除预配的脚本。

该参考实现包含多个独立的微服务，这些微服务使用 `C#`、`ASP.NET Web API`、`DocumentDb` 和 `Redis Cache` 构建，并作为 Azure 网站部署。此外，还有一个使用 `Event Hub`、`Stream Analytics`、`Cloud Services` 和 `SQL Database` 构建的 IoT 子系统。还有一个示例性的实时数据可视化客户端，演示了如何将微服务编排成一个完整的解决方案。

总体来看，该参考实现演示了如何使用多个 Azure PaaS 服务，结合自定义代码和自动化脚本，来创建一个完整的现代应用程序。



### 您将学习…

本书与参考实现的结合，为您提供了学习以下内容的资源：

- 什么是微服务，以及为何它们是适用于 SaaS 应用的引人注目的架构模式
- 如何使用 `Visual Studio`、`PowerShell` 和 `Azure` 设计、开发和部署微服务
- 针对横切关注点和业务能力的微服务模式
- 使用 `IoT Hub`、`Event Hub` 和 `Stream Analytics` 解决物联网和大数据分析问题的微服务模式
- 自动化微服务配置、构建和部署的技术
- 什么是 `Service Fabric`，以及为何它是 `Microsoft Azure` 上微服务的未来方向

第 1 章：从单体到微服务——人口结构的变化和竞争压力要求企业快速产生影响力，这迫使我们改进软件开发、部署和支持的方式。本章不仅为应用架构的演进，也为流程和组织的演进提供了路线图。

第 2 章：什么是微服务？——本章提供了微服务的实用定义，并详细阐述了演进到这种架构模式的好处与挑战。

第 3 章：微服务架构——传统上，我们使用关注点分离这一设计原则，将实现划分为不同的层次，从而在应用架构中定义水平接缝。微服务架构则应用关注点分离来识别垂直接缝，这些接缝定义了服务的隔离性和自治性。本章将对微服务架构与传统分层架构进行比较和对比。

第 4 章：Azure——微服务平台——`Azure` 平台充分体现了微服务的特性。本章将研究多项 `Azure` 服务，以识别那些使用微服务设计和实现的通用服务模式。将对 `Storage`、`SQL Database`、`DocumentDb`、`Redis Cache`、`Service Bus`、`API` 管理和应用容器进行回顾。

第 5 章：自动化——自动化是实现持续交付方法并发挥 SaaS 优势的关键。本章概述了定义和组织自动化流程的框架，并引导您完成 10 个练习，这些练习将使用 `PowerShell` 配置、构建和部署参考实现。

第 6 章：微服务参考实现——详细讲述了 LooksFamiliar, Inc. 的全资子公司 Home Biomedical 的史诗故事，并揭示了参考微服务的实现细节。回顾了用于 `ReST` 调用的公共库，以及用于数据访问的 `DocumentDb` 和 `Redis Cache`。讨论了公共 API 和管理 API 的设计，以及模型、接口、服务、API、SDK 和控制台组件的实现细节。

第 7 章：物联网与微服务——随着我们学习将流式数据整合到解决方案中，物联网正成为一种更常见的解决方案模式。本章概述了实现物联网解决方案所需的能力，并将它们映射到 `Azure` 物联网技术栈。详细介绍了 `IoT Hub`、`IoT Suite`、`Event Hub` 和 `Stream Analytics`，以及如何使用 `Event Hub`、`Cloud Services` 和 `Notification Hub` 支持移动端警报。还将回顾一个使用 `JavaScript` 客户端与 `SignalR`、`ReST` 和 `SQL Database` 实现数据可视化的工作示例。

第 8 章：Service Fabric——`Service Fabric` 是 `Microsoft` 用于构建、部署和管理其自身一流云服务（例如 `SQL Database`、`DocumentDb`、`Bing Cortana`、`Halo Online`、`Skype for Business`、`In Tune`、`Event Hubs` 等）的微服务管理、运行时和基础设施。本章提供了入门介绍，并通过将一个 `Web API` 微服务迁移到 `Service Fabric` 来演示其用法。

### 致谢

我要感谢 Liam Spaeth，他在过去的 20 年里，不仅用他的创造力激励着我，还让我有稳定的工作；还要感谢 BlueMetal 的领导团队 Scott Jamison 和 Matt Jackson，感谢他们的支持和鼓励。

非常感谢我亲爱的朋友 Jeff Barnes，感谢他在整个过程中提供的专业技术指导；以及来自 `Azure` `Service Fabric` 团队的 Vaclav Turecek 和 Mike Fussell，感谢他们的意见。

我要感谢 David McIntyre 对示例代码库 Home Biomedical Dashboard 的贡献。

最后，我要感谢我的 `PowerShell` 导师 Ron Bokleman，他在为参考实现创建自动化脚本方面发挥了关键作用。



