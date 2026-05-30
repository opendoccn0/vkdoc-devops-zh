# DevOps 架构蓝图

DevOps 涉及整个软件开发生命周期，从需求收集到发布后的监控。主要的 DevOps 概念和方法已在第 1 章中介绍。在本章中，我们将探讨各种 DevOps 架构。

## Web 应用的 DevOps 方法

Web 应用开发的 DevOps 方法遵循传统模式：需求管理、版本控制、分支与合并策略，以及持续集成和部署。有时，它还会进一步扩展到持续的监控和反馈循环。除了基础组件外，大多数情况下，每个流程步骤所需的工具集成因应用而异。

在 DevOps 管道中集成的工具和技术基于技术栈和客户需求。XebiaLabs 发布了一份按不同用途分类的、在管道中使用的领先 DevOps 工具列表 ([`https://digital.ai/periodic-table-of-devops-tools`](https://digital.ai/periodic-table-of-devops-tools))。这对 DevOps 架构师来说是一个极好的参考。

假设一个 *n* 层 Web 应用，其展示层使用 Angular 开发，并以微服务作为中间层。以下是可与 Azure DevOps 一起用于 DevOps 实施的部分工具：

-   *需求管理*：Azure Boards

-   *版本控制*：Azure Repo 或 GitLab

-   *持续集成*：用于构建自动化的 Azure Pipeline

    -   用于单元测试的 Jasmine 和 Karma

    -   用于开源漏洞分析的 WhiteSource

    -   用于 API 单元测试的 Nunit/SOAP UI/Postman

    -   用于代码分析的 Sonar

-   *持续部署*：Azure Release Pipeline

    -   用于基础设施预配的 ARM/Terraform/Pulumi

    -   用于端到端测试的 Protractor 和 Karma

    -   用于功能测试的 Selenium

-   *持续监控*：Azure Monitor，或专门用于监控的 Application Insight

这仅仅是现代应用开发的基础设置，工具集成的列表会根据客户需求而变化。

### 微服务

采用微服务架构使公司能够快速将独立的小型工作单元发布到生产环境。具体来说，Azure DevOps 允许你创建多个发布管道，以并行且相互独立的方式自动化微服务的部署。图 8-1 展示了微服务部署方法的高级视图。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig1_HTML.jpg](img/501036_1_En_8_Fig1_HTML.jpg)

图 8-1

微服务架构

## 数据库的 DevOps 方法

有许多数据平台工具和技术，例如 `Oracle Database`、`Azure Data Lake Store`、`SSIS` 包、`Azure SQL` 和 `Cosmos DB`，用于处理各种数据需求。为了存储数据，有多种数据存储方式，包括基于 SQL 和 NoSQL 的。`Azure DevOps` 支持多种类型的数据库及相关平台，例如 `SSIS` 包、数据湖部署等。

### SQL Server 数据库

`SQL Server` 数据库的 DevOps 从使用 `Visual Studio` 创建数据库项目开始。`Visual Studio` 支持架构文件的开发和 SQL 架构的单元测试。此外，通过 `Azure Repos` 进行的正确版本控制将通过 `Visual Studio` 来处理。数据库项目支持配置部署时需要的前置条件和后置条件。这些条件将用于执行清理活动、用户创建以及其他常见的特定于环境的配置。

`DACPAC` 打包被 `Azure DevOps` 用于打包 SQL 构建和发布。`DACPAC` 是一种包含数据库对象的文件格式，扩展名为 `.dacpac`。基于任务的构建管道和基于 YAML 的构建都支持基于 `DACPAC` 的数据库项目处理。见图 8-2。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig2_HTML.jpg](img/501036_1_En_8_Fig2_HTML.jpg)

图 8-2

DevOps、SQL 数据库

此外，MySQL 部署支持在 `Azure DevOps` 管道中使用 MySQL 任务和 YAML 脚本。`Azure DevOps` 支持 `SSIS` 包，生成的包类似于扩展名为 `.ispac` 的 `DACPAC`。`Azure` 提供了另一个名为 `Data Factory Pipeline` 的管道，用于 `Azure Data Factory`，具备数据清洗、转换等所有必需的支持。

## 机器学习模型的 DevOps 方法

机器学习模型是现代应用程序开发中不可或缺的一部分。与普通应用程序生命周期相比，机器学习模型具有不同的流程步骤。通常，机器学习生命周期将使用图 8-3 中所示的步骤来定义。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig3_HTML.jpg](img/501036_1_En_8_Fig3_HTML.jpg)

图 8-3

机器学习管道

1.  *计划*：确定模型的需求，并决定算法、技术和实施计划。

2.  *开发模型*：使用特定的算法和语言（如 Python 或 R）开发模型。

3.  *训练模型*：输入训练数据并训练模型。模型训练根据各种因素而变化，例如使用的算法类型：监督、半监督或无监督、数据量、预期准确性等。

4.  *打包模型*：打包模型以供部署。DevOps 活动从这里开始。

5.  *验证模型*：在环境中验证模型。

6.  *部署模型*：将模型部署到目标环境，并输入模型需要处理的真实数据。

7.  *监控模型*：监控已部署模型的准确性、响应、性能等。如果需要，使用额外数据重新训练模型。

DevOps 活动从打包步骤开始，有时甚至更早。通常，机器学习模型可以使用以下选项之一部署到 Azure：

- 手动部署

- 通过 Azure DevOps 部署为应用服务中的容器

- 通过 Azure DevOps 和 Azure 容器实例 (ACI) 部署

- 通过 Azure DevOps 和 Azure Kubernetes 服务 (AKS) 部署

- Azure 机器学习工作区管道

手动部署要求开发人员打包并将模型部署到 Azure 服务。这不是推荐的选项。`Azure DevOps` 和 `Azure ML 工作区管道` 是基于目标用户推荐的两个选项。

表 8-1 根据 [`docs.microsoft.com/en-us/azure/machine-learning/concept-ml-pipelines`](https://docs.microsoft.com/en-us/azure/machine-learning/concept-ml-pipelines) 展示了基于用户的不同方法。

表 8-1

机器学习方法

| 场景 | 用户 | Azure 产品 | 优势 |

| --- | --- | --- | --- |

| 模型编排 | 数据科学家 | Azure 机器学习管道 | 分布式、缓存、代码优先、重用 |

| 数据编排 | 数据工程师 | Azure 数据工厂管道 | 强类型移动、以数据为中心的活动 |

| 代码和应用编排 | 应用程序开发人员/运维 | Azure DevOps 管道 | 最开放和灵活的活动支持、审批队列、带门控的阶段 |

如果用户是数据科学家，则通过 `Azure 机器学习管道` 使用端到端的机器学习管道。这种方法称为*机器学习运营化* (MLOps)。

### 机器学习运营化

图 8-4 展示了使用 `Azure ML 管道` 的 MLOps。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig4_HTML.jpg](img/501036_1_En_8_Fig4_HTML.jpg)

图 8-4

MLOps

编排步骤很重要；它处理数据注入、数据清洗、转换、训练等核心活动。“创建 Docker 镜像”将创建一个用户可以部署到计算目标的 Docker 容器。在“计算目标”下，用户可以选择基于 CPU 的虚拟机或支持 GPU 的虚拟机。如果模型基于神经网络或需要 GPU 能力，则选择基于 GPU 的计算目标。此流程主要由处理机器学习生命周期的数据科学家使用。

### Azure DevOps

`Azure DevOps` 提供更多控制和简化的流程来处理机器学习模型的开发和部署。与任何其他编程语言类似，机器学习模型可以遵循相同的 DevOps 流程，从 `Azure Boards` 中的需求、使用 `Azure Repos` 的代码版本控制到使用 `Azure Pipelines` 的部署。图 8-5 描绘了使用 `Azure DevOps` 和 `AKS` 的高级 DevOps 架构。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig5_HTML.jpg](img/501036_1_En_8_Fig5_HTML.jpg)

图 8-5

Azure DevOps 和 AKS

`Azure DevOps` 管道将容器镜像存储在 `Azure 容器注册表` 中，并使用发布管道将其部署到 `AKS`。为了进一步增强安全性，我们可以配置入口控制器来处理模型的安全性和路由。通常，模型将使用内部 IP 进行保护，并通过 API 暴露给外部使用。在这种情况下，API 将在入口控制器中进行配置。将根据系统要求添加用于 API 管理和应用服务的额外层。不建议在 Azure 外部暴露入口控制器，而应在入口控制器前面配置 API 管理来处理传入请求并应用安全验证。

`AKS` 设置用于训练机器学习模型；请参考 Microsoft 的参考架构，网址为 [`azure.microsoft.com/en-in/solutions/architecture/machine-learning-with-aks/`](https://azure.microsoft.com/en-in/solutions/architecture/machine-learning-with-aks/)。

## 针对 COTS 应用的 DevOps 方法

商业现货 (COTS) 应用是专为特定用途而准备就绪的软件产品。例如，`SAP`、`Salesforce` 和 `CRM` 都属于 COTS 应用。COTS 应用中的 DevOps 实施与传统应用不同，传统应用通常是为满足单个客户需求而定制的。

图 8-6 展示了如何使用 Azure DevOps 结合 `SAP` 的 Project Piper，为 `SAP` 平台应用实现端到端的 DevOps。Project Piper 是 `SAP` 用于持续集成和交付的开源解决方案。更多详情，请参考 [`https://sap.github.io/jenkins-library/`](https://sap.github.io/jenkins-library/)。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig6_HTML.jpg](img/501036_1_En_8_Fig6_HTML.jpg)

图 8-6

`SAP`

COTS 的 DevOps 取决于应用本身对实施 DevOps 的支持程度。通常，为 COTS 实现完整的端到端 DevOps 是不可能的。目前，大多数 COTS 的开发和部署仍涉及少量手动任务，这些任务无法由 DevOps 工具处理。一些主要的 COTS 厂商，如 `SAP` 和 `Salesforce`，正在改变其自定义实施和部署的流程以适配 DevOps。我们可以实现 DevOps 的某些方面，但仍需引入一些手动环节来完成整个发布周期。

## 针对支持团队的 DevOps 方法

DevOps 常常忽略了支持团队，而支持团队在整个应用开发周期中扮演着重要角色。

-   我们如何将支持团队纳入 DevOps 生态系统？

-   这种方法的优势或局限性是什么？

-   将支持团队纳入其中是否可行？

-   `L1`、`L2` 和 `L3/L4` 团队将如何与 DevOps 原则保持一致？

DevOps 被定义为通过采用合适的流程和技术，使人员协同合作，从而更快地交付价值。DevOps 的核心概念是人员，特别是团队文化。DevOps 通过实践（例如更小、更频繁的发布和无指责的事后剖析），结合促进跨团队透明沟通与协作的技术和工具，消除了开发与运维之间的孤岛。

DevOps 的实施在团队组建、工具使用、敏捷方法论等方面存在多种变体。其中一种变体是 BizDevOps，它将业务纳入 DevOps 的语境，并扩展了其边界。见图 8-7。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig7_HTML.jpg](img/501036_1_En_8_Fig7_HTML.jpg)

图 8-7

BizDevOps

一个没有支持生态系统的 DevOps 团队也许能更快地向客户交付价值。但客户满意度主要取决于问题或挑战得到解决的速度。如果你向客户交付了数百个出色的功能，但修复漏洞和发布耗时更长，未能及时响应生产环境宕机，或未能努力减少应用对业务的中断时间，这反而会对客户满意度产生负面影响。

大多数时候，传统的支持模型无法有效提升客户满意度。见图 8-8。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig8_HTML.jpg](img/501036_1_En_8_Fig8_HTML.jpg)

图 8-8

传统支持模型

传统支持模型采用分层或层级模型，其中 `L1` 团队接收工单，然后根据分析升级或传递给 `L2` 团队。`L3/L4` 团队负责主要的代码变更。当前这种分层方法存在的一些问题如下：

-   工单处理延迟

-   层级式方法

-   协作不足

-   工单流转不畅

-   非专家进行分类

-   团队各自为政

-   参与核心开发活动少

-   技能未得到充分利用

-   运营方式一成不变

-   缺乏轮岗

-   团队传统

### 智能蜂群支持模型

智能蜂群支持模型作为一种服务创新应运而生，旨在解决传统支持模型的弊端。服务创新联盟 ([`https://www.serviceinnovation.org/intelligent-swarming/`](https://www.serviceinnovation.org/intelligent-swarming/)) 将智能蜂群支持模型定义为一种新的支持模型，它取消了层级式支持模型。该模型能够“提升运营效率、员工参与度、客户满意度和忠诚度，同时也带来了关于实践与衡量标准的诸多问题。” 见图 8-9。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig9_HTML.jpg](img/501036_1_En_8_Fig9_HTML.jpg)

图 8-9

蜂群模型

在蜂群支持模型中，专家团队被组建为蜂群团队。可能存在一个或多个蜂群团队来处理支持工单。如果 `L1` 支持尚未完全自动化，那么可能会有一个蜂群团队负责处理 `L1` 工单并帮助实现自动化。`L2/L3/L4` 领域将由一个由了解应用功能和技术的专家组成的单一团队处理。

图 8-10 展示了一个常见的蜂群支持设置，由单个蜂群团队与开发团队轮换组成。重复性操作和工单处理的自动化将使团队成员能够掌握多种技能，并成为蜂群团队的一员，与开发和支持团队进行轮换工作。

![../images/501036_1_En_8_Chapter/501036_1_En_8_Fig10_HTML.jpg](img/501036_1_En_8_Fig10_HTML.jpg)

图 8-10

智能蜂群支持模型

以下是蜂群支持模型的一些优点：

-   快速解决工单

-   扁平化团队

-   快速协作

-   单一负责人

-   专家处理工单

-   单一团队；与核心团队互换

-   更高的团队满意度

-   技能得到合理利用

-   文化与流程变革

-   支持团队与核心团队之间轮岗

-   成功的实施需要合适的团队组合

## 总结

DevOps 的方法和架构因应用而异，但其基本组件是相同的。越来越多的 COTS 应用开始支持外部 DevOps 工具，以便与核心部署模型集成。一个合适的 DevOps 架构有助于以敏捷方式快速管理价值的发布。