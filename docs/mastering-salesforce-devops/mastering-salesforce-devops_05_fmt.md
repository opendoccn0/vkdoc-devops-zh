# 第一部分 基础

在详细介绍如何在 Salesforce 平台上实施 DevOps 之前，建立一些基础非常重要。什么是 Salesforce？它与其他类型的应用程序或平台有何不同？当我们谈到 DevOps 时，我们指的是什么？

## 2. Salesforce

明确本书中`Salesforce`的含义很重要，因为该公司通过收购不断发展壮大，而本书中分享的技术并不适用于所有现在属于 Salesforce 品牌旗下的产品。

是什么让 Salesforce 与众不同？DevOps 在 Salesforce 世界中是如何完成的？什么是 Salesforce DX？它如何促进 Salesforce 上的 DevOps？

### `Salesforce` 与 Salesforce

Salesforce 是一家庞大且不断发展的公司，拥有庞大且不断增长的产品套件。甚至要跟上 Salesforce 发布或通过收购获得的各种产品的名称都是一个挑战。

本书的重点是 Salesforce 内部称之为`Salesforce Core`的产品。`Salesforce Core` 由 Sales Cloud（核心 CRM 应用程序）、Service Cloud（用于客户支持）、Community Cloud（用于创建面向客户的 Web 应用程序）以及 Lightning Platform（以前称为`Force.com`）组成。前三个构成了 Salesforce 的 SaaS 部分，而 Lightning Platform 构成了 PaaS 组件。`Salesforce Core` 的所有这些组件都无缝地协同工作。

在 Salesforce 的架构中，`Salesforce Core` 是一个庞大的、数 GB 大小的 JAR 文件，部署在全球各地的数据中心和`Pods`中，以允许客户通过互联网进行安全的多租户访问。

Salesforce 的`市场架构`（即其营销部门对外展示 Salesforce 的方式）描绘了一个庞大而统一的其他产品系列，例如 Tableau、Heroku、Marketing Cloud 和 Commerce Cloud，但这些实际上都是独立的产品，通常是收购的结果。在这些产品与`Salesforce Core` 之间共享数据或功能需要某种形式的集成。

尽管 Salesforce 正在努力以对客户透明的方式集成这些产品，但这些其他产品的开发和部署方式存在根本性不同。例如，为 Marketing Cloud 或 Commerce Cloud 开发部署定制化的方法，与为`Salesforce Core` 开发部署定制化的方法完全不同。

因此，在整本书中，每当我们提到`Salesforce`时，我们指的都是该公司本身或这个核心平台，而不是任何其他这些产品。

### Salesforce 有何不同？

如前所述，Salesforce 同时提供 SaaS（软件即服务）和 PaaS（平台即服务）。相比之下，DevOps 领域的其他大部分工作重点在于从本地基础设施迁移到使用 IaaS（基础设施即服务）。图 2-1 展示了这四种模式之间的差异，以及它们如何逐步简化企业自身需要管理的内容。

![../images/482403_1_En_2_Chapter/482403_1_En_2_Fig1_HTML.jpg](img/482403_1_En_2_Fig1_HTML.jpg)

图 2-1

本地部署系统要求您自行管理所有资源。IaaS、PaaS 和 SaaS 则逐步下放管理职责。

管理 Salesforce 开发生命周期需要一套与其他大多数平台截然不同的独特技能和方法论。可以说，DevOps 运动是由开发人员（使用 Java 等传统语言工作）和系统管理员或运维人员（在服务器和数据库等传统基础设施上工作）共同实现的。因此，DevOps 世界中存在大量成熟的工具和技术，用于开发和部署代码，以及管理和更新基础设施。但遗憾的是，它们中几乎没有哪一套可以直接用于 Salesforce。

为了说明这一点，让我们看看团队如何使用 AWS 管理基础设施，或如何将应用部署到 Heroku（也归 Salesforce 所有的 PaaS 产品）。AWS 基础设施的每个方面都可以使用 JSON 配置来表示。`JSON` 可用于定义使用了哪些 AWS 服务、它们在哪些数据中心运行，以及它们如何配置。`AWS CLI`（命令行界面）可以在 GitLab CI 等持续集成工具中使用，以便在 JSON 配置发生变化时自动将更新部署到 AWS 基础设施。

类似地，Heroku 提供了一个平台，用于部署自定义应用程序代码（Java、PHP、Ruby 等），并指定支持该应用程序所需的服务（例如 Postgres 数据库）。`Heroku CLI` 可用于在代码库发生变化时自动更新应用程序。Heroku 还提供了一个名为 `Pipelines` 的工具，使你无需第三方 CI 工具即可可视化并管理整个开发生命周期。

AWS 的“基础设施即代码”方法对系统管理员来说是一种福音，因为它允许他们跟踪变更并自动化更新。类似地，Heroku 消除了开发人员部署应用程序所需的大部分设置和依赖项。Heroku 提供了一个真正的平台即服务，随时可以接收以传统方式构建的自定义编码应用程序：从头开始构建。

虽然我们可以说 Salesforce 的 Lightning Platform 是一个 PaaS，但它实际上与 Heroku 这样的真正 PaaS 系统运作方式截然不同。Lightning Platform 允许您编写自定义的服务器端或客户端代码，但这些代码只能在 Salesforce 上运行。尽管 Salesforce 允许您定义自定义数据库表和字段，但该模式无法加载到除 Salesforce 之外的任何数据库中。这些自定义实际上只是对一个 Salesforce 实例配置的更改。因此，更准确的说法是，您可以对 Salesforce 进行的每一项自定义基本上都是 Salesforce 配置更改。

Salesforce 实际上只是一个允许进行无限定制的大型应用。但这意味着用于管理其他 IaaS 和 PaaS 产品的工具无法用于自定义 Salesforce。然而，幸运的是，Salesforce DX 的发布意味着用于其他技术的*技巧和原则*现在可以移植到 Salesforce 上。这正是本书关注的重点。

### Salesforce 世界的 DevOps

从本地 CRM 软件迁移到 Salesforce 消除了对服务器和手动软件升级的需求。将客户支持和在线社区管理整合到 CRM 平台上，消除了集成销售、支持和社区应用程序的需求。将遗留应用程序迁移到 Salesforce 平台上，可以使这些应用程序与业务的其他部分共享数据和流程。

由于迁移到云端极大地简化了交付 IT 功能中的许多挑战，许多 Salesforce 客户即使没有实施 DevOps 实践，也能够快速创新。但即使没有管理服务器和从头构建软件的麻烦，复杂性的必然增长最终仍会导致公司面临诸如组织不同步以及功能部署延迟等问题。

Salesforce 解决了如此多的 IT 难题，以至于人们几乎很容易忽略它也制造了一些新问题。

Salesforce 释放了企业专注于其核心竞争力的能力，而不是费力地提供基本 IT 服务。Salesforce 管理员和开发者被授权将时间直接用于创造业务价值。但随着多名 Salesforce 管理员和开发人员年复一年地在公司工作，越来越多的 Salesforce 客户发现自己正淹没在这些“业务价值”中。

如果你拥有成千上万个各自提供业务价值的组件，但却没有系统的方法来追踪、管理或部署它们，那么你现在就拥有了一种新的业务痛苦和混乱。好事过头即成坏事。

### 什么是 Salesforce DX？

Salesforce DX 是 Salesforce 于 2016 年启动的一项计划，并于 2017 年 Dreamforce 大会上公开发布。这里的“DX”代表开发者体验（Developer eXperience）。该计划的目标是重新构想 Salesforce 上的开发者体验，重点是赋权 Salesforce 开发者社区，为他们提供安全高效开发所需的工具和流程。

Salesforce DX 是一个非常广泛的计划，涵盖了 Salesforce 内部的多个团队，专注于环境管理、自定义编码、开发者工具、API 等领域。尽管 Salesforce DX 团队致力于满足非常多样化的需求，但他们的主要关注点（至少在初期）是改进开发者工具和开发生命周期。

Salesforce DX 中包含的工具和功能已免费提供给所有 Salesforce 客户。从这个意义上说，Salesforce DX 是 Trailhead 的重要补充，Trailhead 是 Salesforce 免费的、自定进度的、游戏化的交互式学习平台。Trailhead 也是该公司的一项重大投资。这些举措共同旨在支持熟练 Salesforce 专业人员的成长，并使这些工作者更容易在该平台上进行构建和创新。这些多年期的战略举措有助于确保人才短缺和员工效率低下不会成为公司实现其雄心勃勃的 30% 年增长率的制约因素。

### Salesforce DX 由哪些元素构成？

Salesforce DX 是一种在 Salesforce 上进行开发与协作的全新方式，其核心包含两个主要概念：

-   版本控制是每个项目的唯一真实来源。开发主要在临时性组织（即从版本控制创建的临时 Salesforce 环境）中进行，而非开发沙箱。临时性组织将在第 6 章：环境管理中进一步讨论。

-   代码和元数据应细分为代表离散功能的包。这降低了复杂性，并允许各个包独立开发和部署。解锁包将在第 9 章：部署中进一步讨论。此外，Salesforce DX 还包含了新的开发者工具：Salesforce CLI 和一组用于 Visual Studio Code IDE 的扩展。Salesforce CLI 取代了早期基于 Ant 的一组工具（即 Ant 迁移工具），而 VS Code 扩展则取代了最初基于 Eclipse 构建的 Force.com IDE。Salesforce 选择基于 Visual Studio Code 构建颇具先见之明，因为这款免费工具已在代码编辑器市场中占据主导地位。

所有这些功能和工具都构建在 Salesforce 现有 API（如 Metadata API）之上，因此持续改进这些 API 也是 DX 团队的责任。对于希望实现开发生命周期自动化的团队来说，一个持续存在的挑战是某些配置设置无法自动部署。与此同时，平台的功能也在不断扩展。许多 Einstein 和 Community 功能最初并不被 API 所支持。DX 团队取得的一项重大胜利是在幕后强制执行自动化流程，以确保平台上的所有新功能在发布时都可被 API 访问。

此外，DX 团队还做了大量的开发者推广和布道工作，以帮助客户理解如何利用这些功能。我希望本书也能在这方面有所助益。

### Dev Hub

Salesforce DX 的某些方面安装在开发者的本地机器或 CI 运行器上，而其他方面则是构建在 Salesforce 本身之上的功能。内置在 Salesforce 中的功能包括创建新的临时性 Salesforce 组织（称为临时性组织），以及创建和发布解锁包的版本。要使用这些功能，开发团队需要指定一个生产型 Salesforce 组织作为 Dev Hub，并在该组织中启用 "Dev Hub" 设置。

启用 Dev Hub 对该组织既没有风险也没有副作用。由于从该组织创建的临时性组织不携带任何数据或元数据，因此授予开发者对 Dev Hub 的访问权限并不构成安全风险。甚至还有一种名为 "免费有限访问许可证" 的免费许可类型，可以在生产型组织中启用，即使开发者在该组织中没有用户许可证，也能允许他们使用 Dev Hub。这种许可类型不会暴露生产型组织中的任何数据或元数据；它仅提供访问权限以使用 Dev Hub 功能。

每位开发者还需要在该 Dev Hub 上拥有适当的权限（参见第 6 章：环境管理中的“使用 Dev Hub 所需的权限”）。出于培训目的，开发者版组织（包括在 Trailhead 中创建的组织）可以用作 Dev Hub，但它们的限制对于生产环境使用来说过于严格。

### 临时性组织

如前所述，临时性组织是临时的、一次性的环境，类似于虚拟机。它们会填充版本控制中存储的代码和元数据，可用于支持开发、测试和持续集成。这些组织默认仅存在 7 天，但可以配置为最长存在 30 天。临时性组织用于源驱动型开发，而沙箱则作为长期运行的测试环境仍然有用。包和元数据在临时性组织中开发，并可以使用 CI/CD 部署到沙箱和生产环境。

#### 第二代打包

我们身体最重要的特征之一就是拥有许多内部器官，它们各自执行专门功能，同时又作为一个整体协同工作。组织良好的软件也遵循类似的模式，即模块化架构。将软件划分为独立的模块是一项长期以来的最佳实践，它使软件更易于理解、维护和更新。

软件中的模块化架构存在于多个层级，例如方法、类、文件和包。每个层级都代表一个抽象层，带来类似的好处。其核心理念是，模块 *内部* 的细节不应影响模块 *外部* 的系统其他部分。重要的是该模块与系统其余部分之间的 *接口*，例如，方法的输入参数和返回值。这赋予了每个模块一定程度的独立性，只要它们不改变与系统其余部分的接口，就可以在内部进行更改和重构。同样，从模块外部看，唯一重要的是其接口。通过隐藏底层细节，整个系统变得更易于理解和使用。

由多个文件组成的模块，这些文件执行相关功能，被称为包。大多数（如果不是全部）高级软件语言都支持不同类型的包，例如 JavaScript 模块、Ruby Gems 或 .NET NuGet 包。这种类型的打包对开发者来说非常有用，因为它允许他们基于预先打包的解决方案进行构建，例如 NPM 上的 800,000 个 JavaScript 模块中^(¹⁰)的任何一个，而不是试图自己重新创建这些解决方案。

Salesforce 长期以来一直支持在其平台上创建和安装托管包与非托管包。托管包通常由 ISV 用于创建商业应用程序，因为它们会隐藏其内部知识产权并阻止大多数功能被修改。非托管包通常用作共享或安装相关功能组的机制。AppExchange 自成立以来一直是一个市场领先的商业“应用商店”，^(¹¹)并且其中大部分的“应用”实际上是可以在 Salesforce 组织中安装的托管包或非托管包。

挑战在于，虽然非托管包可用于安装相关功能，但该包内的元数据并不会保持为该包的一部分。包就像纸板运输容器一样，一旦交付并拆包后就不再执行任何有用的功能。

托管包面临的挑战是，创建和更新它们的方法非常困难，涉及使用独立的开发者版组织、打包组织、命名空间等。出于这些原因，很少有企业构建或使用托管包在其环境之间迁移功能。

其结果是，虽然大多数 Salesforce 组织都使用商业托管包来扩展其组织的功能，但组织内部自制的定制几乎从未被组织成包。大型企业拥有数万个未打包的元数据片段（类、对象、字段、流程等）作为无差别的集合共存是很常见的。

一些组织已经自律地使用伪命名空间前缀来区分相关的功能片段，但在大多数情况下，如果不花时间检查这些元数据的内容，很难看出哪些元数据之间是密切相关的。

为了应对这些问题，Salesforce DX 引入了两种第二代软件包：解锁包和第二代托管包。前者主要用于企业，因为它不会隐藏其内容，也不会阻止在安装后对其进行修改。后者是托管包的更灵活的后继版本，专为 ISV 设计，使其能够部署和更新功能，同时仍保留对这些包大部分内容的控制。

本书主要旨在帮助企业管理其自定义项，因此我们详细讨论了解锁包。幸运的是，创建和部署解锁包和第二代托管包的方法几乎相同，因此本书中的大部分内容也适用于第二代托管包。

### Metadata API 与 SFDX 源格式

Salesforce DX 中的另一个重要创新是认识到 Metadata API 提供的文件格式不利于版本控制中的团队开发。像 `Account` 对象这样的标准 Salesforce 对象经常被多个应用程序使用并进行大量自定义。这些对象由 Metadata API 表示为可能增长到数万或数十万行的 XML 文件。自然，协作处理这些对象的开发人员经常会遇到合并冲突、标签排序问题和无效的 XML。

Salesforce DX 引入了一种新的项目结构和源文件格式。与 Salesforce 开发人员习惯的 Metadata API 格式相比，Salesforce DX 源格式使用了不同的文件扩展名和文件夹结构。Salesforce DX 还提供了一种新的源形态，可以分解大文件，使其更易于使用版本控制系统管理。清单 2-1 显示了传统的 Metadata API 文件结构，而清单 2-2 显示了转换为“源”格式后的等效文件。请注意，`-meta.xml` 用作 XML 文件的文件后缀，并且复杂的 `.object` 文件已被分解为其子组件。


### Salesforce 文件结构

```
force-org
└── main
    └── default
        ├── applications
        │   └── DreamHouse.app-meta.xml
        ├── layouts
        │   ├── Broker__c-Broker Layout.layout-meta.xml
        │   └── Property__c-Property Layout.layout-meta.xml
        └── objects
            └── Broker__c
                ├── Broker__c.object-meta.xml
                ├── compactLayouts
                │   └── Broker_Compact.compactLayout-meta.xml
                ├── fields
                │   ├── Email__c.field-meta.xml
                │   ├── Mobile_Phone__c.field-meta.xml
                │   └── Title__c.field-meta.xml
                └── listViews
                    └── All.listView-meta.xml
```
清单 2-2 Salesforce 文件的新“源”结构

```
src
├── applications
│   └── DreamHouse.app
├── layouts
│   ├── Broker__c-Broker Layout.layout
│   └── Property__c-Property Layout.layout
├── objects
│   ├── Bot_Command__c.object
│   ├── Broker__c.object
│   ├── Property_Favorite__c.object
│   └── Property__c.object
└── package.xml
```
清单 2-1 Salesforce 文件的传统“Metadata API”结构

你可以在此格式的详细信息中阅读相关内容，请参阅 《Salesforce DX Developer’s Guide》。^(¹²)

### Salesforce 命令行界面 (CLI)

Salesforce CLI 是一个强大的命令行界面，可简化与 Salesforce 组织协作时的开发和构建自动化。基于 Heroku CLI，Salesforce 团队构建了一个灵活的开源 CLI 引擎，称为 OCLIF（Open CLI Framework）。Salesforce CLI 是第一个基于 OCLIF 构建的工具，尽管其他工具也紧随其后。

Salesforce CLI 允许从命令行调用常见的 Salesforce API 命令，并将诸如将源与临时组织同步等复杂过程封装在简洁的命令中。重要的是，它还允许将这些命令的输出导出为 JSON 格式，以便可以轻松解析，并可能作为输入传递给其他命令。

Salesforce CLI 可以直接在命令行中使用，包含在诸如 CI 作业之类的脚本中，并且也是支持 Visual Studio Code 扩展的底层引擎。

## 总结

Salesforce 是一个非常强大和多功能的平台。但它在许多方面是独一无二的，专业开发人员并不容易适应在此平台上使用他们的工具和技术。

Salesforce DX 是 Salesforce 的一项重要战略举措，旨在确保 DevOps 和模块化架构等行业最佳实践能够在该平台上实现。Salesforce DX 包含许多组件，例如临时组织、解锁包和 Salesforce CLI。它还涵盖许多团队，例如在幕后努力赋能这些功能的 Apex 和 API 团队。

下一章将详细解释这种向 DevOps 转变的重要性。

脚注 1   2   3
