# 6. 基础设施即代码

基础设施即代码 (IaC) 是我最喜欢的话题之一；在本章中，我将对其进行解析，并重点关注与 AWS 配合使用的最重要细节。

在本章中，我将总体介绍 IaC、使用 IaC 的好处以及为何需要使用 IaC。我还将介绍 IaC 工具，例如 `Terraform`、`CloudFormation`、`Pulumi` 和 `Ansible`，以及它们之间的区别，以及何时应使用这些工具中的每一种。

---

### 什么是基础设施即代码？

作为一名 DevOps 工程师，您会经常听到 IaC，尤其是当您或您的团队正在部署多个资源（如数据库、虚拟机、负载均衡器等）时。

假设您有不同的环境，例如 QA、UAT、开发、预生产、生产，甚至更多。想象一下反复向这些环境重新部署相同的资源。图 6-1 展示了没有 IaC 时您需要付出的努力。

![](img/527969_1_En_6_Fig1_HTML.jpg)

一幅示意图描绘了一台笔记本电脑连接到一台路由器，路由器连接着不同的服务器，两侧还连接着存储设备和调制解调器。

**图 6-1** 逐一手动部署资源的旧方式

您应该能够利用云和基础设施自动化在更短的时间内创造更多价值。这使您能够更可靠地完成工作，为您的公司节省资金和时间。然而实际上，使用云会导致需要管理的项目数量、复杂程度和种类不断增加。

其中一项优势是自动化。其他优势在于，云可以解决资源和生命周期管理的复杂性、版本控制和配置问题。基本上，这种被称为*基础设施即代码*的基础设施自动化方法，是以软件开发领域为模型并借鉴其技术的。它强调一致且可重复的流程的重要性，用于修改计算、存储、网络、负载均衡和配置等资源的配置。当定义发生更改时，这些修改随后会通过无人值守并包含严格验证的流程“推送”到系统。图 6-2 向您展示了如何使用 IaC 部署到不同环境。

![](img/527969_1_En_6_Fig2_HTML.jpg)

一幅示意图描绘了 4 个不同的 IaC 代码分别连接到开发、测试、UAT 和生产环境。

**图 6-2** IaC 多环境部署

DevOps 工程师编写 IaC 文件；将其上传到公司版本控制系统（例如 GitHub 或 GitLab）；并与团队成员共享代码所做的更改，以便开始部署和代码增强。

之后，DevOps 工程师需要根据团队审查持续更新代码，并将更改推送到拉取请求/合并请求中；一旦团队评论处理完毕，拉取请求将被批准并合并到主分支。

简单来说，表 6-1 展示了云方法与经典方法的对比。

**表 6-1** 云环境下的方法

| 因素 | 经典方法 | 云方法 |
| :--- | :--- | :--- |
| **硬件** | 物理硬件；公司需要等待硬件设置完成。 | 虚拟化资源，快速设置。无需等待。 |
| **配置** | 需要至少两周时间，具体取决于环境。 | 快速；可能只需几分钟。 |
| **配置类型** | 手动配置。 | 可以是手动或自动配置。 |
| **变更** | 风险高，并且需要在变更失败时制定回滚计划。 | 可进行以改进基础设施为目的的变更；回滚速度非常快；大部分变更是自动化的。 |
| **架构** | 单体架构。 | 微服务架构和单体架构。 |
| **变更成本** | 高。 | 低。 |



## 为什么需要基础设施即代码？

以下是众多不同团队和组织希望通过使用基础设施即代码实现的目标：

- 借助`IaC`，所有团队可以实现同步，能够跟进并了解公司基础设施所做的变更，不再存在任何秘密。
- 开发人员将能够查看基础设施资源及其配置，还能够定义、提供和组织自己的需求，无需依赖 IT 员工代为执行这些任务。
- 回滚和故障事故易于修复；如果你部署了某些内容并因`IaC`导致了问题，那就回滚。
- 使用`IaC`，增强和改进永不停歇；IT 员工的时间不会浪费在单调的日常工作上，而是投入到能充分发挥他们技能的活动上。
- 与其在会议和文档中讨论潜在的解决方案，不如将其付诸实践，进行测试并衡量其有效性，这样做更有效。

在开始使用基础设施即代码之前，你需要了解几点内容。让我们来看看关于这一过程的一些误区。

**误区 1：我会先使用 IaC 进行部署，然后再进行自动化。**

我见过客户编写基础设施代码，并用它来部署应用程序。这是很好的实践，也是一种自动化的实践，但不要指望之后再从控制台进行更改，或者手动进行更改。

请让你的 DevOps 工程师更新代码；一旦你决定使用`IaC`，所有操作都必须通过`IaC`完成。

后续实施自动化存在三个主要问题：

- 自动化应该加快所有事项的交付速度；如果在大部分工作已完成之后才执行自动化，自动化的优势就丧失了。
- 使用自动化时，为软件创建自动化测试会轻松得多。而且，当发现问题时，可以更快地进行修复和重建。如果在构建过程中包含这一点，你将拥有更优越的基础设施。
- 向已建立的系统添加自动化具有挑战性。自动化发生在系统的规划和执行阶段。向最初未考虑自动化的系统添加自动化，需要对系统的架构和实现进行重大改动。

在云中，未实现自动化的基础设施很快会带来损失。手动维护和修复的成本可能会迅速增加。也就是说，前提是其执行的功能能够顺利进行。

`IaC`解决了发布流水线环境漂移的问题。没有`IaC`，团队必须管理部署环境参数。每个环境都会变成无法自动复制的“雪花”。

环境不一致可能会阻碍部署。手动维护基础设施容易出错，且难以监控。

`IaC`基础设施部署是可重复的，可避免因配置漂移或缺少依赖而导致的运行时问题。发布流水线配置目标环境。团队修改的是源环境，而非目标环境。

为什么人们在进行变更时试图避免使用`IaC`？如图 6-3 所示，原因很简单：恐惧。

![展示自动化恐惧的维恩图，包含三个循环重叠的圆圈，分别表示：服务器不一致且会影响到某些东西，可能我的自动化代码会破坏某些东西，以及我将在自动化工具之外进行更改。](img/527969_1_En_6_Fig3_HTML.jpg)

**图 6-3** 自动化恐惧

代码使事情变得复杂，并且要求支持工程师掌握大量知识。这对某些人来说是全新的领域，但对于备份、功能请求和资源来说，这是最关键的部分。支持与代码并不总是匹配。

没有人能记住基础设施中每个资源的每一项配置；因此，如果你想更改某个资源，可以在不使用`IaC`的情况下，通过门户网站手动操作，而不必考虑以后如何恢复。

**误区 2：只能二选一，要么速度，要么质量。**

编写`IaC`需要时间，但仅限于开始阶段，如果认为快速交付代码会导致代码质量低下，这是正常的想法，如图 6-4 所示，但这种想法是错误的。

![一张插图。在 IaC 中，高质量指向较慢速度，低质量指向较高速度。](img/527969_1_En_6_Fig4_HTML.jpg)

**图 6-4** 速度与质量

优先考虑速度而非质量的团队，其系统会因计划效率低下而产生缺陷。成熟的企业在采用这种策略后，往往会感觉失去了“魔力”。由于系统的复杂性，即使是过去只需几个小时就能实现的相对简单的修改，现在也可能需要几天或几周时间。

**误区 3：任务不具有重复性，所以没有必要自动化。**

理想情况下，在你构建一个系统之后，它就完美无缺了。根据这种理论，你不需要做太多调整，因此自动化这些调整不值得花费精力。

在现实生活中，当一家公司创建了一个系统，它会尽力增强它以达到稳定状态；这些更改需要以某种方式记录下来，以避免将来出现任何配置错误。

记录基础设施的最佳方式是`IaC`；有时，这些更改会在不同的公司之间进行验证。

- 你可以对网络层进行更改，无论是开放安全端口、入站规则还是出站规则。
- 你必须使用新的应用程序升级或操作系统来更新服务器或虚拟机。
- 你已经调整了数据库的配置，这极大地提升了其速度。
- 更新应用程序服务器以访问最新功能是必要的。

云中的一个黄金法则是，修改条件能够创造稳定性。

如果你不能定期修补你的应用程序和数据库，那么你的系统/应用程序根本就不稳定；如果小的更改会导致停机，那么你的系统就不稳定。

## IaC 类型

在使用`IaC`时，你会发现并非所有工具都一样。这正是`IaC`的强大之处。每个工具都有不同的用途。

### 脚本

`IaC`最著名的方法之一被认为是简单的，因为脚本通常只用于执行单一任务。

### 配置管理

一些最熟悉的`IaC`工具被设计用于执行复杂任务，例如升级数据库、安装服务器、应用补丁等。此类工具的例子包括 `Ansible`、`Chef` 和 `Puppet`。

### 基础设施部署

如果你想创建完整的基础设施，这就是你需要的类别；你可以部署任何基础设施组件，例如负载均衡器、`EC2` 等等。你甚至可以检索手动部署的值并在代码中使用它；此类工具的例子包括 `Terraform` 和 `CloudFormation`。

### 容器与模板化

所有这些类型的工具都不提供镜像模板。假设你有一个`EC2`镜像，想将其用作另一个基础设施的镜像，该怎么办？借助这些工具，你可以生成已经包含应用程序运行所需所有库和组件的模板和镜像；这类工具中最好的之一是 `Packer`。



### 工具示例

表 6-2 从宏观层面解释了这些工具之间的差异。这些工具在全球范围内最为常见。

表 6-2 DevOps 工具示例及工作原理

| 工具 | 工作原理 | 侧重点 |
| --- | --- | --- |
| `Terraform` | 无代理模式 | 面向管理员 |
| `Ansible` | 无代理模式 | 面向管理员的配置管理 |
| `Jenkins` | 无代理模式 | 面向开发人员，也适用于管理员，CI/CD |
| `Puppet` | 基于代理模式、无代理模式（并非所有功能都能运行） | 面向管理员和开发人员 |
| `Chef` | 基于代理模式，可实现无代理模式（并非所有功能都能运行） | 面向开发人员和管理员 |
| `Salt` | 代理模式、无代理模式 | 面向管理员 |

在解释了基础设施即代码（IaC）的概念、工作原理及其优势之后，现在是时候探讨技术细节了。我将这些工具分为两大类别。

- **云工具**：云工具仅支持云原生解决方案。这些工具允许你部署到不同的云提供商，有些甚至只能在特定云平台上工作。
- **本地工具**：这些工具仅适用于本地环境，允许 DevOps 配置基础设施组件。

尽管基础设施即代码有很多优势，但选择一款 IaC 解决方案可能会很复杂，因为许多 IaC 工具的功能相似。其中许多工具是免费且对外开放的。有些则提供商业支持。如果没有第一手的实践经验，很难确定如何在它们之间做出选择。

虽然从技术上讲，使用这些工具中的任何一个都可能达到同样的效率，但你看到的大多数比较都列出了它们的通用功能，这让你觉得使用任何一个都能同样高效。

我实际使用了多种 IaC 工具，但如果你只想同时只使用一种工具，那也是可行的。接下来，我将介绍如何为你的工作选择最佳工具（或多种工具）。

## 如何选择 IaC 工具

在本节中，我将比较不同的 IaC 工具，例如 `Terraform`、`Ansible`、`Pulumi` 和 `CloudFormation`。选择工具时，你需要考虑以下因素：

-   资源预置与配置管理
-   代理模式与无代理模式
-   与其他工具的集成
-   可变基础设施与不可变基础设施
-   通用 IaC 语言与专门设计的语言
-   付费版本与免费版本

### 资源预置 vs. 配置管理

当谈到资源预置与配置管理时，有很多例子。`Terraform`、`CloudFormation`、`Azure Resource Manager` 和 `Pulumi` 是预置工具，而 `Ansible`、`Puppet` 和 `Chef` 是配置管理工具。

IT 基础设施预置是引入必要硬件和软件的一种方式。同样，它也可能涉及促进人员和机器访问及使用信息的相关流程。配置则是在预置之后进行。

虚拟机（VM）、负载均衡、数据库等都可以借助这些技术进行预置。你可以让配置管理及其工具来处理设置工作。

另一方面，配置管理确保硬件、软件和网络基础设施始终按预期运行，它们所交付的服务以可重复且一致的方式使用代码。

简单来说，配置管理与资源预置并不相同。

配置管理仍然可以部署基础设施，但它更多地是控制诸如应用程序配置文件应位于何处以及安装在哪里之类的事情。

预置工具，例如 `Terraform`，会预置一个称为*数据库实例*的虚拟机，并为其指定特定的网络要求和实例规格。

```
1\. resource "aws_instance" "database-instance" {
2\.   ami           = "ami-12345f4433dd1f123"
3\.   instance_type = "t2.micro"
4.
5\.   network_interface {
6\.     network_interface_id = aws_network_interface. database-instance-nw.id
7\.     device_index         = 0
8\.   }
9.
10\.   credit_specification {
11\.     cpu_credits = "unlimited"
12\.   }
13\. }
14.
```

如果你将前面的代码转换为配置管理，最简单的方法是使用诸如 `Ansible` 之类的工具。

```
1\. ---
2\. - name: EC2_instance_creation
3\.   hosts: localhost
4\.   gather_facts: false
5\.   tasks:
7\.   - name: EC2_Specs
8\.     block:
9\.       - name: EC2_infomation
10.
11\.         ec2_instance_info:
12\.         register: ec2_info
13\.       - name: Print info
14\.        debug: var="ec2_info.instances"
15.
```

你需要完成 YAML 代码并创建负责操作系统的 `EC2_Block`。这只是用于预置 EC2 的完整 YAML 文件的一小部分，因此，在涉及基础设施部分时，预置工具通常比配置工具更易于使用。

```
1\.   - name: EC2_Specs
2\.     block:
3\.       - name: Launch ec2
4\.         tags: chapter_IaC
5\.         ec2:
6\.           region: us-east-1
7\.           key_name: Osama-PrivateKey
8\.           group: ec2_secuirty_group
9\.           instance_type: t2.micro
10\.           image: ami-12345f4433dd1f123
11.
```

### 代理模式 vs. 无代理模式

某些 IaC 工具要求你安装代理才能正常工作。例如，`Chef` 和 `Puppet` 需要代理。当然，它们是非常强大的工具，可以完成许多事情，但这些代理工具存在一个缺点。

尽管 `Chef` 和 `Puppet` 为无代理模式提供了不同程度的功能，但这些模式似乎只是事后才想到的。它们并未涵盖配置管理解决方案的全部功能。正因为如此，`Chef` 和 `Puppet` 的默认设置通常包含一个代理。

![](img/527969_1_En_6_Fig5_HTML.jpg)

一张示意图。Chef 工作站指向 Chef 主节点，该主节点又指向安装在每个服务器上的 4 个 Chef 代理。

图 6-5 代理工具示例：Chef

-   **管理**：拥有代理对系统管理员或站点可靠性工程师（SRE）来说是一项额外的工作。这个代理需要偶尔更新，并且代理应与主节点保持同步，尤其是在服务器数量庞大的情况下。
-   **安全方面**：你需要开放一个额外的端口才能使这个代理工作，这有时会引起安全团队的担忧。
-   **设置**：代理工具的工作架构可能看起来很复杂；参见图 6-5，该图展示了 Chef 架构的工作原理。

### 与其他工具的集成

IaC 是一个强大的工具，但它不能为你做所有事情。我们以 `Terraform` 为例；它可以做很多事情并提供完整的基础设施。

然而，`Terraform` 在配置虚拟机或应用程序方面存在局限性，例如当你需要配置模板时。

图 6-6 展示了根据需求不同的 IaC 用例；从底部开始，`Terraform` 可用于预置云基础设施。

![](img/527969_1_En_6_Fig6_HTML.jpg)

一张示意图展示了不同的 IaC 工具，例如用 Packer 将应用打包为虚拟机镜像，用 Ansible 配置 EC2 内的应用，以及我们用 Terraform 管理的基础设施，包括经典负载均衡器、应用负载均衡器和 Amazon EKS。

图 6-6 使用不同的 IaC 工具可以提供完整的解决方案

`Ansible` 可以预置云资源、预置本地基础设施，甚至可以向服务器注入命令；此外，开源软件 Packer 可以在不同平台上复制机器的精确设置。



### 可变基础设施 vs. 不可变基础设施

`Chef`和`Ansible`被认为是可变工具，但这意味着什么？假设你想使用`Chef`安装一个 Linux 软件包。`Chef`会更新所有正在使用的服务器上的软件。这些更改无需你做任何事就会生效。随着时间的推移，随着越来越多的升级被应用到每台服务器上，每台服务器最终都会形成自己独特的修改历史；这是*幂等*的。

正因如此，每台服务器会变得与其他服务器略有不同，这可能导致难以检测和复现的细微配置错误。（这与手动管理服务器时发生的配置漂移问题相同；如果你有不同的环境，这些环境将彼此不同步，并且难以排查。）

另一方面，*不可变基础设施*指的是一种管理 IT 资源上服务和软件部署的方法，其中组件被替换而非以任何方式修改。微软开发了这种方法。

不可变基础设施的一个完美例子是容器，因为对容器的任何更改只能通过创建该容器的新版本来进行。

例如，如果你想使用`Terraform`更新一个镜像，它不会更新该镜像。它只会创建一个包含最新更新的新镜像，并删除旧镜像。虽然理论上可以强制配置管理软件进行不可变部署，但这并非此类工具通常采用的方法。

### 通用 IaC 语言 vs. 专门设计的语言

`Chef`和`Pulumi`允许你用已经熟悉的编程语言编写 IaC。`Chef`支持`Ruby`，但`Pulumi`支持广泛的通用编程语言（GPL），包括`JavaScript`、`TypeScript`、`Python`、`Go`、`C#`、`Java`等。

此外，还有另一种类型称为*领域特定语言*（DSL）；例如，`Ansible`和`CloudFormation`使用`YAML`（也支持`JSON`），`Terraform`使用`HCL`。`Puppet`使用`Puppet`语言。

**GPL 优点**

*   如果你已经了解该语言，则无需学习额外内容。
*   由于社区支持和整体质量水平，它拥有成熟的专业工具。
*   它几乎可以应用于任何编程任务的完成。

**DSL 优点**

*   代码组织有序且结构化。
*   代码更易于理解，因为它更直接且更简洁。

### 付费版 vs. 免费版

有不同的 IaC 选项可供选择，具体使用哪种取决于公司想要达成的目标。大多数 IaC 供应商提供两种选项：付费或免费。例如，`Terraform`的开源版本可以免费单独使用，或者你也可以付费使用`HashiCorp`的`Terraform Cloud`。

我认为`Terraform`、`Chef`、`Puppet`和`Ansible`的免费版本可以很好地用于生产环境；商业服务可以让这些工具变得更好，但即使没有它们你也可以应对。相比之下，如果没有称为`Pulumi Service`的高级服务，在生产环境中使用`Pulumi`会更加困难。

### 工具对比

表 6-3 总结了到目前为止我们所讨论的 IaC 工具之间的主要区别。

表 6-3

基于不同方面的 IaC 对比

| 因素 | Terraform | Ansible | CloudFormation | Pulumi | Chef | Puppet |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 免费/付费 | 两者 | 两者 | 付费 | 两者 | 两者 | 两者 |
| 云平台 | 全部 | 全部 | AWS | 全部 | 全部 | 全部 |
| 类别 | 配置 | 配置管理 | 配置 | 配置 | 配置管理 | 配置管理 |
| 基础设施类型 | 不可变 | 可变 | 不可变 | 不可变 | 可变 | 可变 |
| 代理 | 否 | 否 | 否 | 否 | 是 | 是 |
| 社区规模 | 巨大 | 巨大 | 大 | 小 | 大 | 大 |
| 成熟度 | 一般 | 一般 | 最小 | 最小 | 高 | 高 |
| DSL/GPL | DSL | DSL | DSL | GPL | GPL | DSL |
| 过程式/声明式 | 声明式 | 过程式 | 声明式 | 声明式 | 过程式 | 声明式 |



### Terraform

当我们谈论基础设施即代码（IaC）时，你脑海中首先浮现的工具很可能是 `Terraform`，它是由一家名为 `HashiCorp` 的公司开发的开源 IaC 工具。该工具通常由 DevOps 工程师用于自动化与基础设施相关的活动。你可以使用 `Terraform` 创建云基础设施，它适用于任何云提供商，包括 AWS、Google Cloud、Azure 等。

借助 `Terraform`，你可以对整个网络架构进行程序化描述。`Terraform` 允许你跨多个提供商并行构建和管理资源，即使你的服务器来自 AWS 或 Azure 等不同提供商。`Terraform` 是连接 IT 基础设施的粘合剂，也是你可以与所有团队沟通的通用语言。

`Terraform` 是使用 Go 编程语言开发的。Go 源代码被编译成 `Terraform` 二进制文件（或针对每个受支持的操作系统编译成多个二进制文件）。

你无需运行任何额外的硬件，即可使用此程序从笔记本电脑、构建服务器或任何其他计算机部署基础设施。`Terraform` 二进制文件会自动代表你向各类云提供商（例如 Amazon Web Services、Microsoft Azure、Google Cloud Platform、DigitalOcean、OpenStack 等）执行 API 调用。`Terraform` 可以使用这些提供商已为其 API 服务器拥有的基础设施以及你当前使用的身份验证程序（例如，你已有的 AWS API 密钥）。

你接下来可能会问，`Terraform` 从哪里获取其 API 调用？`Terraform` 配置就是解决方案；它们详细描述了你想要构建的架构。“基础设施即代码”中的“代码”指的就是这些配置。让我们看看如何设置 `Terraform`；此处使用的 API 是针对 AWS 云提供商的。

在初始化工作目录时，`Terraform` CLI 会搜索并安装必要的提供商。它可以从 `Terraform` 注册中心自动下载提供商，或者从本地缓存或镜像中加载它们。

`Terraform` 的操作是通过构建一个图数据库来完成的，该数据库使操作员能够洞察资源之间的关系。此外，它会生成一个执行计划，向操作员展示 `Terraform` 在应用或修改某个设置时，其各项活动将按照什么顺序执行。

```
1. resource "aws_s3_bucket" "example_bucket" {
2.   bucket = "terraform-code-chapter"
3. }
```

由于其支持的云服务范围广泛，跨云提供商的透明可移植性是 `Terraform` 用户普遍关心的一个问题。换句话说，如果你使用 `Terraform` 指定一组 AWS 资源（例如服务器、数据库和负载均衡器），那么你是否可以使用完全相同的指令在另一个云提供商（如 Azure 或 Google Cloud）上部署相同的资源？

我发现这是一个没有答案的问题。然而，由于不同的云提供商提供不同类型的基础设施，因此不可能在多个云提供商中实现完全相同的基础设施。

AWS 的服务器、负载均衡器和数据库在功能、配置、管理、安全性、可扩展性、可用性、可观测性等方面与 Azure 和 Google Cloud 存在巨大差异。`Terraform` 的做法是在幕后标准化语言、工具集和 IaC 技术，同时允许你编写特定于提供商的代码，以利用该提供商的特性。

图 6-7 展示了在 `Terraform` 中编写代码以部署 AWS 资源（无论是什么资源）的示例。这段代码在其他云提供商上将无法运行，因为 `Terraform` API 会有所不同。

![](img/527969_1_En_6_Fig7_HTML.jpg)

一幅示意图。为部署到 Amazon AWS 而编写的 `terraform` 代码与 Amazon AWS 云连接，而其他云（如 Google 和 MS Azure）则被阻断。

**图 6-7** 每个云对应的不同 `Terraform` 代码

`Terraform` 提供商允许你与 AWS 资源进行交互，如下所示：

```
1. provider "aws" {
2.   region = "eu-west-1"
3. }
```

我将介绍结合 AWS 的 `Terraform` 基础知识。它之所以是一个极好的选择，原因如下：

*   在我撰写本书时，Amazon AWS 是最常用的提供商，市场份额为 32%。
*    AWS 服务成熟，并且包含许多专注于你需求的服务。
*    AWS 提供不同版本，包括免费层。



### Terraform 概念

接下来进入技术讨论环节；我们先从 Terraform 状态开始。

### Terraform 状态

每次执行 Terraform 时，它都会生成一个 Terraform 状态文件，用以记录所构建的基础设施。默认情况下，运行 Terraform 后，状态文件的名称为 `terraformed.tfstate`。该文件采用自定义 JSON 格式，用于跟踪系统设置中 Terraform 资产与实际世界中这些资源之间的映射关系。

以下示例截取自 `terraform.tfstate` 文件。每次更新代码时，你都可以使用这段 JSON。Terraform 会读取该文件并检查/审核这些资源，以确保没有重复。

```
1. {
2.   "version": 4,
3.   "terraform_version": "1.2.0",
4.   "serial": 222,
5.   "lineage": "b697390d-f0a4-14dc-7df4-95b5b2cff75f",
6.   "outputs": {},
7.   "resources": [
8.     {
9.       "module": "module.eks",
10.      "mode": "data",
11.      "type": "aws_availability_zones",
12.      "name": "available",
13.      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
14.      "instances": [
15.        {
16.          "schema_version": 0,
17.          "attributes": {
18.            "all_availability_zones": null,
19.            "exclude_names": null,
20.            "exclude_zone_ids": null,
21.            "filter": null,
22.            "group_names": [
23.              "eu-west-1"
24.            ],
25.            "id": "eu-west-1",
26.            "names": [
27.              "eu-west-1a",
28.              "eu-west-1b",
29.              "eu-west-1c"
30.            ],
31.            "state": null,
32.            "timeouts": null,
33.            "zone_ids": [
34.              "euw1-az2",
35.              "euw1-az3",
36.              "euw1-az1"
37.            ]
38.          },
39.          "sensitive_attributes": []
40.        }
41.      ]
42.    },
43.
```

谈到状态时，需要遵循最佳实践；如果你是在私人项目中使用状态文件，它会保存在本地计算机上与 Terraform 相同的目录下，这可以接受。但如果项目是为公司开发的，保存在本地就行不通了，因为会出现几个问题。

-   **状态文件的共享存储**：每个团队成员都需要访问相同的 Terraform 状态文件，因为每个人都需要更新基础设施，因此这些更改应保存在一个状态文件下；否则配置会变得混乱。
-   **状态文件锁定**：如果没有锁定，当多个团队成员同时使用 Terraform 时，可能会导致数据不一致、更新丢失以及状态文件损坏。
-   **独立的状态文件**：公司会有不同的环境，例如生产环境、QA 环境、UAT 环境等；当更新这些环境时，最好将状态文件分开保存，不要混在一起。

作为远程后端，Amazon S3（亚马逊的托管文件存储）通常是你在 AWS 上使用 Terraform 时的最佳选择。

-   由于它是托管服务，你无需设置和管理任何额外的硬件。
-   它的持久性高达 99.999999999%，可用性高达 99.99%，因此你无需过分担心数据丢失或服务中断。
-   你可以将状态保存在那里，并由 DynamoDB 提供支持，但为什么呢？

为了确保系统的安全性及其完整性，`terraform.tfstate` 文件保存在 Amazon S3 的存储桶中。当你或同事使用 `terraform plan` 命令时，Terraform 会从该位置检索文件，并将其与你的 Terraform 设置进行比较，以确定是否需要做出任何调整。

同时，DynamoDB 表会锁定其当前状态，以防止如果任何同事试图同时修改基础设施时出现数据损坏、信息丢失和冲突。

-   它能够非常快速地启用版本控制，保存你在每次更改时的状态。
-   AWS 根据使用情况为 S3 提供不同的层级。

要使用 Amazon S3 进行远程状态存储，你首先需要创建一个 S3 存储桶，可以通过两种方式实现：使用控制台、AWS CLI，或使用一些（应首先运行的）Terraform 代码。

例如，如果你选择使用 Terraform 代码创建存储桶，则应首先运行该代码以确保存储桶已创建；否则会生成错误，提示存储桶不存在。

让我们开始吧。以下是创建 Terraform 结构的最佳实践（见图 6-8）：

![](img/527969_1_En_6_Fig8_HTML.jpg)
*图 6-8 — Terraform 文件夹结构*

- `Backend.tf` 负责定义状态文件的远程后端。
- `Main.tf` 包含模块的主要设置集；如果文件未创建，状态文件将位于本地计算机上。
- `Terraform.tfvars` 用于定义变量，特别是在你有不同环境时，以便你可以调用文件，例如 `prod.tfvars`、`qa.tfvars` 等。这通常用于定义可以随时更改的主要变量，并且当使用此文件时，其优先级高于变量文件。
- `Variable.tf` 作为参数，允许我们通过在运行时提供值来更改部署的工作方式。在 `main.tf` 配置文件中，你可以为 Terraform 设置输入变量。
- `Version.tf`（可选）用于定义此代码将使用的 Terraform 版本。如果未指定，它将假定你使用的是最新版本。

让我们创建我们的第一个文件，即 `version.tf` 或 `provider.tf`。

```
1. terraform {
2.     required_version = ">= 0.13.1"
3.
4.     required_providers {
5.       aws = {
6.         source  = "hashicorp/aws"
7.         version = ">= 3.73"
8.       }
9.     }
10.  }
```

在 `main.tf` 内部，让我们创建存储桶。代码将执行以下操作：

-   在 S3 存储桶上设置代码更改，以便每次存储桶中的文件发生更改时，都会创建该文件的新版本。此配置允许你查看文件以前的版本，并随时恢复到之前的版本，这在出现问题时非常有用。
-   应为发布到此 S3 存储桶的所有信息启用服务器端加密。这可确保你的状态文件及其包含的任何机密信息在 S3 磁盘上始终处于加密状态。
-   阻止所有人访问 S3 存储桶。S3 存储桶默认是私有的。

```
1.    resource "aws_s3_bucket" "terraform_state_file" {
2.      bucket = "terraform-state-file-book-aws"
3.
4.       # 防止意外删除此 S3 存储桶
5.       lifecycle {
6.         prevent_destroy = true
7.       }
8.
9.     # 启用存储桶版本控制。
10.     resource "aws_s3_bucket_versioning" "bucket_version" {
11.       bucket = aws_s3_bucket.terraform_state_file
12.       versioning_configuration {
13.         status = "Enabled"
14.       }
15.   }
16.
17.  # 启用加密
18. resource "aws_s3_bucket_server_side_encryption_configuration" "bucket-encrypt" {
19.     bucket = aws_s3_bucket.terraform_state_file
20.
21.     rule {
22.       apply_server_side_encryption_by_default {
23.         sse_algorithm = "AES256"
24.       }
25.    }
26.
27. # 阻止公共访问
28. resource "aws_s3_bucket_public_access_block" "bucket_public_access" {
29.   bucket                  = aws_s3_bucket.terraform_state_file
30.   block_public_acls       = true
31.   block_public_policy     = true
32.   ignore_public_acls      = true
33.   restrict_public_buckets = true
34. }
35.
```



### Terraform 状态管理与远程后端

就是这样。Terraform 状态文件会作为远程后端保存到存储桶中。但是，如果你想确保锁问题得到解决，该怎么办？那么你需要使用另一个 AWS 服务，叫做 DynamoDB。

亚马逊的键值存储服务 DynamoDB 拥有数据的多个副本。它提供了高度一致的读取和条件写入能力，这正是分布式锁系统所需的两个操作。它价格低廉且完全托管，因此你无需担心底层基础设施。

要利用 DynamoDB 配合 Terraform 的锁定功能，你必须创建一个主键名为 `LockID` 的 DynamoDB 表。

- `Billing_mode` (可选)：你如何为读写吞吐量付费以及如何管理容量，由你控制，有两个值：`PROVISION`（默认值）或 `PAY_PER_REQUEST`。
- `Type` (必需)：属性类型。有效值为 `S`（字符串）、`N`（数字）和 `B`（二进制）。

```
1. resource "aws_dynamodb_table" "terraform_locks_file" {
2.   name         = "terraform-locks_table"
3.   billing_mode = "PROVISIONED"
4.   hash_key     = "LockID"
5.
6.   attribute {
7.     name = "LockID"
8.     type = "S"
9.   }
10. }
```

现在，我们创建了存储桶和 DynamoDB 所需的大部分资源；如果你希望这样，下一步就是使用 Terraform 命令。这并不复杂，这里你将使用三个命令，但如果你想做更多，还有更多命令可用。

### Terraform 命令

#### `terraform init`

在创建全新的 Terraform 模板或从版本控制中克隆旧模板后，第一步是执行此命令。建议你立即执行。

此命令将执行多个初始化阶段，以使当前工作目录准备好供 Terraform 使用。这些步骤可以在 Terraform 文档中找到。在大多数情况下，无需担心这些具体阶段，更多信息可在以下章节中找到。

多次使用此命令以使工作目录与配置的修改保持同步，绝不会有危险。此命令绝不会擦除你当前的设置或状态，即使未来的执行可能会产生错误。

#### `terraform plan`

此命令生成一个执行策略，预览 Terraform 将应用于你基础设施的修改。

此命令也是可选的，但它很重要，以便 DevOps 工程师可以审查将要部署或销毁的内容。

#### `terraform apply`

该命令将应用并部署新基础设施的更改；运行该命令后，你需要再次输入 `yes` 进行确认。

#### `terraform destroy`

此命令会销毁由特定 Terraform 配置或状态管理的所有远程对象。

### 配置与部署

要运行之前的代码，请使用 `terraform apply` 命令进行部署，然后执行 `terraform init` 获取提供者代码。在所有内容部署完成后，你将拥有一个 S3 存储桶和一个 DynamoDB 表，但 Terraform 配置的状态将继续保存在本地。你必须在 Terraform 代码中添加一个后端设置，以配置 Terraform 将状态保存到你的 S3 存储桶中（同时还要加密和锁定信息）。因为这是 Terraform 自身的配置，所以必须包含在 `terraform` 块内，并且必须遵循以下语法：

- `Bucket`：这是将要使用的 S3 存储桶的标签。请确保你将之前流程中创建的 S3 存储桶的 ID 修改为此处对应的值。
- `Key`：这是 S3 存储桶内文件的位置，Terraform 状态文件创建时应保存于此。
- `Region`：这是存储 S3 存储桶的 AWS 区域。
- `dynamodb_table`：这是将用于锁定操作的 DynamoDB 表。
- `Encrypt`：将此设置为 `true`，可以确保你保存在 S3 中的 Terraform 状态在磁盘上受到保护。由于我们之前已将加密设置为 S3 存储桶的默认选项，这提供了一个二级保护层，以确保信息始终受到保护。

```
1. terraform {
2.   backend "s3" {
3.     bucket = "terraform-state-file-book-aws"
4.     key    = "chapter6/terraform-iac/terraform.tfstate"
5.     region = "eu-west-1"
6.
7. # 请将此替换为你的 DynamoDB 表名！
8.     dynamodb_table = "terraform-locks_table"
9.     encrypt        = true
10.
11.   }
12. }
```

`terraform init` 命令负责下载提供者并设置后端，如图 6-9 所示。

![图 6-9](img/527969_1_En_6_Fig9_HTML.jpg)

*以 `terraform init` 命令开头的六行代码。部分行内容为：成功配置后端，初始化提供者插件。*

**图 6-9** 运行 `terraform init` 命令以安装提供者

此命令会花费一些时间，具体取决于你的代码中使用了多少提供者，但你应该能看到类似图 6-10 中的消息。

![图 6-10](img/527969_1_En_6_Fig10_HTML.jpg)

*`terraform init` 输出的七行代码。部分行内容为：Terraform 已成功初始化，如果你曾经更改后端配置，请重新运行此命令以重新初始化此工作目录。*

**图 6-10** `terraform init` 输出

如果你从控制台检查，你会看到如图 6-11 所示的 Terraform 屏幕。

![图 6-11](img/527969_1_En_6_Fig11_HTML.png)

*一个标题为“对象”的对话框截图，包含名称、类型、上次修改时间、大小和存储类等功能。右上角的“上传”选项按钮被高亮显示。*

**图 6-11** 远程后端 Terraform 状态

### 输出和额外资源

有时，你需要显示某些资源的输出，例如数据库名称、公有 IP 地址或私有 IP 地址。Terraform 允许你通过输出来实现这一点，但更好的做法是配置一个名为 `output.tf` 的文件。

例如，要显示之前创建的 S3 存储桶和 DynamoDB 的名称，我需要一个名为 `output.tf` 的文件。

```
1. output "s3_bucket_arn" {
2.   value       = aws_s3_bucket.terraform_locks_file.arn
3.   description = "S3 存储桶的 ARN"
4. }
5.
6. output "dynamodb_table_name" {
7.   value       = aws_dynamodb_table.terraform_locks_file.name
8.   description = "DynamoDB 表的名称"
9. }
10.
```

在一个章节中很难涵盖 Terraform 的所有内容，但我为你提供了其工作原理的基础知识。我还使用另一个免费云提供商为 Terraform 创建了不同的项目，并将其上传到了 GitHub ([`https://Github.com/Osamaoracle`](https://github.com/Osamaoracle))。此外，第 11 章包含了一些完整的项目。

### 简单的 Terraform 示例

让我们看一个简单的 Terraform 代码示例。我在图 6-12 中分享了目录结构，这将帮助你理解其最终样式。该图展示了 Terraform 将如何设置。

![图 6-12](img/527969_1_En_6_Fig12_HTML.jpg)

*目录结构示意图。VPC 云存储在 AWS 云内。VPC 云包含公有子网、安全组和私有子网组件。*

**图 6-12** 设置 AWS 资源的简单 Terraform 示例

- VPC 指的是 AWS 中的虚拟私有网络。
- VPC 子网，在我们的案例中，是暴露于互联网的公有子网。
- 我们正在创建一个与 VPC 关联的互联网网关。
- VPC 内部有一个路由表，其中包含一条将互联网流量导向 IGW 的路由。



-   路由表与子网的关联，用于确定来自子网或网关的网络流量去向。
-   安全组，用于在端口和协议访问级别提供保护。
-   用于访问 EC2 实例的密钥对。
-   部署在公有子网内部的 EC2 实例。

我们来看一个真实的 Terraform 示例，以展示文件夹结构是如何工作的；图 6-13 展示了 Terraform 文件夹结构。

![图 6-13](img/527969_1_En_6_Fig13_HTML.jpg)

Terraform 文件结构的六行内容。包括 `README.md`、`main.tf`、`output.tf`、`provider.tf`、`variables.tf`，以及结果：0 个目录，5 个文件。

**图 6-13** Terraform 文件结构

#### `provider.tf`

此文件将允许 Terraform 确定将使用哪个云提供商。

```hcl
1. provider "aws" {
2.  access_key = var.access_key
3.  secret_key = var.secret_key
4.  region = var.region
5. }
6.
```

#### `variable.tf`

在此文件中，我们定义 Terraform 代码中使用的变量，以使代码更具动态性。

```hcl
1. variable "access_key" {
2.   default = "ACCESS_KEY_HERE"
3. }
4. variable "secret_key" {
5.   default = "SECRET_KEY_HERE"
6. }
7. variable "region" {
8.   default = "us-east-2"
9. }
10. variable "cidr_vpc" {
11.   description = "VPC 的 CIDR 块"
12.   default     = "10.1.0.0/16"
13. }
14. variable "cidr_subnet" {
15.   description = "子网的 CIDR 块"
16.   default     = "10.1.0.0/24"
17. }
18. variable "availability_zone" {
19.   description = "用于创建子网的可用区"
20.   default     = "us-east-2a"
21. }
22. variable "public_key_location" {
23.   description = "公钥路径"
24.   default     = "~/.ssh/id_rsa.pub"
25. }
26. variable "instance_ami" {
27.   description = "EC2 AMI 取决于区域"
28.   default     = "ami-0cf31d971a3ca20d6"
29. }
30. variable "instance_type" {
31.   description = "EC2 实例类型"
32.   default     = "t2.micro"
33. }
34. variable "environment_tag" {
35.   description = "资源标签"
36.   default     = "Production"
37. }
```

#### `main.tf`

在创建好所需使用的变量和提供商之后，此文件将调用所有必要的资源，以便在 AWS 控制台内进行配置。

```hcl
1. resource "aws_vpc" "vpc" {
2.   cidr_block = var.cidr_vpc
3.   enable_dns_support   = true
4.   enable_dns_hostnames = true
5.   tags = {
6.     "Environment" = var.environment_tag
7.   }
8. }
9.
10. resource "aws_internet_gateway" "igw" {
11.   vpc_id = aws_vpc.vpc.id
12.   tags = {
13.     "Environment" = var.environment_tag
14.   }
15. }
16.
17. resource "aws_subnet" "subnet_public" {
18.   vpc_id = aws_vpc.vpc.id
19.   cidr_block = var.cidr_subnet
20.   map_public_ip_on_launch = "true"
21.   availability_zone = var.availability_zone
22.   tags = {
23.     "Environment" = var.environment_tag
24.   }
25. }
26.
27. resource "aws_route_table" "rt_public" {
28.   vpc_id = aws_vpc.vpc.id
29.
30.   route {
31.       cidr_block = "0.0.0.0/0"
32.       gateway_id = aws_internet_gateway.igw.id
33.   }
34.
35.   tags = {
36.     "Environment" = var.environment_tag
37.   }
38. }
39.
40. resource "aws_route_table_association" "rt_subnet_public" {
41.   subnet_id      = aws_subnet.subnet_public.id
42.   route_table_id = aws_route_table.rt_public.id
43. }
44.
45. resource "aws_security_group" "sg_ssh" {
46.   name = "sg_ssh"
47.   vpc_id = aws_vpc.vpc.id
48.
49.   # 允许从 VPC 进行 SSH 访问
50.   ingress {
51.       from_port   = 22
52.       to_port     = 22
53.       protocol    = "tcp"
54.       cidr_blocks = ["0.0.0.0/0"]
55.   }
56.
57.   egress {
58.     from_port   = 0
59.     to_port     = 0
60.     protocol    = "-1"
61.     cidr_blocks = ["0.0.0.0/0"]
62.   }
63.
64.   tags = {
65.     "Environment" = var.environment_tag
66.   }
67. }
68.
69. resource "aws_key_pair" "ec2ssh" {
70.   key_name = "publicKey"
71.   public_key = file(var.public_key_location)
72. }
73.
74. resource "aws_instance" "test_Instance" {
75.   ami           = var.instance_ami
76.   instance_type = var.instance_type
77.   subnet_id = aws_subnet.subnet_public.id
78.   vpc_security_group_ids = [aws_security_group.sg_ssh.id]
79.   key_name = aws_key_pair.ec2ssh.key_name
80.
81.   tags = {
82.          "Environment" = var.environment_tag
83.   }
84. }
```

#### `output.tf`

我们文件夹结构中的最后一个文件是 `output.tf`；此文件负责向用户显示所需的输出，例如公有 IP 地址、DNS 等。

```hcl
1. output "vpc_id" {
2.   value = "${aws_vpc.vpc.id}"
3. }
4. output "public_subnet" {
5.   value = ["${aws_subnet.subnet_public.id}"]
6. }
7. output "public_rt_ids" {
8.   value = ["${aws_route_table.rt_public.id}"]
9. }
10. output "public_instance_ip" {
11.   value = ["${aws_instance.test_Instance.public_ip}"]
12. }
```

图 6-14 显示了 `terraform init` 命令的输出。

![图 6-14](img/527969_1_En_6_Fig14_HTML.jpg)

一张显示 `terraform init` 命令输出的截图。一些行显示为：正在初始化后端，Terraform 已成功初始化。

**图 6-14** `terraform init` 的输出

之后，检查 Terraform 在 AWS 云上配置了什么。每次部署或更改配置时，`terraform plan` 都被认为是一个关键命令；请参见图 6-15。

![图 6-15](img/527969_1_En_6_Fig15_HTML.jpg)

一张 Terraform 输出代码行的截图。注释包括：a w s, subnet, public subnets will be created, 以及 a w s, v p c, main will be created。

**图 6-15** `terraform plan` 的输出

### Terraform 模块

一个 Terraform 模块可以是任何存储在子目录中的 Terraform 配置文件的集合；换句话说，模块是一个非常直观的概念。到目前为止您创建的所有配置，从技术上讲，都是模块；但是，由于您是直接部署它们的，因此它们并不特别有趣。如果您将这些配置应用到一个模块上，该模块被称为*根模块*。为了正确理解模块的能力，最好构建一个可复用的模块，即设计用于在其他模块内部使用的模块。

图 6-16 显示了将使用 Terraform 创建以下资源的架构：

![图 6-16](img/527969_1_En_6_Fig16_HTML.jpg)

一幅插图描绘了用户使用 V P C 云，该云由公有子网和私有子网组成。公有子网中的 E C 2 实例指向私有子网中的 R D S。

**图 6-16** Terraform 示例架构

- VPC
    - 子网
    - 互联网网关
    - NAT 网关
- EC2 实例
- RDS 数据库
- 安全组

图 6-17 显示了最终文件夹结构的外观。

![图 6-17](img/527969_1_En_6_Fig17_HTML.jpg)

一张 Terraform 文件夹结构的截图。包括模块 e c 2、r d s 和 v p c，每个模块都包含 `main.tf` 和 `variable.tf`，Terraform 包含扩展名为 t f 的 backend、main、provider 和 variable 文件，以及 q a dot t f vars 文件。共有 5 个目录和 11 个文件。

**图 6-17** Terraform 示例文件夹结构

VPC 只有一个路由表，将互联网网关连接到托管 EC2 实例的公有子网。

私有子网被组织成一个单一的子网组，每个子网组托管一个 RDS 服务器。



#### VPC 代码

在模块目录内创建一个名为`vpc.tf`的文件。

```
##### VPC
resource "aws_vpc" "iac-chapter" {
  cidr_block = var.vpc_cidr

  enable_dns_support   = var.enable_dns_support
  enable_dns_hostnames = var.enable_dns_hostnames
}
##### 互联网网关
resource "aws_internet_gateway" "iac-chapter" {
  vpc_id = aws_vpc.iac-chapter.id
}

##### 路由表
resource "aws_route_table" "iac-chapter" {
  vpc_id = aws_vpc.iac-chapter.id

  dynamic "route" {
    for_each = var.route

    content {
      cidr_block     = route.value.cidr_block
      gateway_id     = route.value.gateway_id
      instance_id    = route.value.instance_id
      nat_gateway_id = route.value.nat_gateway_id
    }
  }
}

##### 将路由表与子网关联
resource "aws_route_table_association" "iac-chapter" {
  count          = length(var.subnet_ids)

  subnet_id      = element(var.subnet_ids, count.index)
  route_table_id = aws_route_table.iac-chapter.id
}
```

#### EC2

要开始创建 EC2 实例，只需配置所需的机器并将其放置到包含路由表的子网内。

-   一个 AWS EC2 实例
-   并附加一个弹性 IP 地址到该实例
-   一个公私钥对（也称为 PEM 密钥），用于通过 SSH 连接到模型

```
locals {
  resource_name_prefix = "${var.namespace}-${var.resource_tag_name}"
}

resource "aws_instance" "iac-chapter" {
  ami                         = var.ami
  instance_type               = var.instance_type
  user_data                   = var.user_data
  subnet_id                   = var.subnet_id
  associate_public_ip_address = var.associate_public_ip_address
  key_name                    = aws_key_pair.iac-chapter.key_name
  vpc_security_group_ids      = var.vpc_security_group_ids

  iam_instance_profile = var.iam_instance_profile
}

resource "aws_eip" "iac-chapter" {
  vpc      = true
  instance = aws_instance.iac-chapter.id
}

resource "tls_private_key" "iac-chapter" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "iac-chapter" {
  key_name   = var.key_name
  public_key = tls_private_key.iac-chapter.public_key_openssh
}
```

#### EC2 安全组

安全组类似于防火墙，控制进出网络的流量（入站和出站）。

*入站*可以描述进入的行为或入口。术语*出站*则表示离开的行为或允许离开的物理门或窗。

我们允许流量通过端口 22（SSH）、80（HTTP）和 443（HTTPS）进入网络，并允许所有流量通过所有端口离开网络。为了进一步提高安全性，您应对应用程序的出站端口进行配置。

```
resource "aws_security_group" "ec2" {
  name = "${local.resource_name_prefix}-ec2-sg"

  description = "EC2 security group (terraform-managed)"
  vpc_id      = module.vpc.id

  ingress {
    from_port   = var.rds_port
    to_port     = var.rds_port
    protocol    = "tcp"
    description = "MySQL"
    cidr_blocks = local.rds_cidr_blocks
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    description = "Telnet"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    description = "HTTP"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    description = "HTTPS"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # 允许所有出站流量
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

##### RDS

现在，是时候设置数据库了；在本例中，我们选择 MySQL。

```
locals {
  resource_name_prefix = "${var.namespace}-${var.resource_tag_name}"
}

resource "aws_db_subnet_group" "iac-chapter" {
  name       = "${local.resource_name_prefix}-${var.identifier}-subnet-group"
  subnet_ids = var.subnet_ids
}

resource "aws_db_instance" "iac-chapter" {
  identifier = "${local.resource_name_prefix}-${var.identifier}"

  allocated_storage       = var.allocated_storage
  backup_retention_period = var.backup_retention_period
  backup_window           = var.backup_window
  maintenance_window      = var.maintenance_window
  db_subnet_group_name    = aws_db_subnet_group.iac-chapter.id
  engine                  = var.engine
  engine_version          = var.engine_version
  instance_class          = var.instance_class
  multi_az                = var.multi_az
  name                    = var.name
  username                = var.username
  password                = var.password
  port                    = var.port
  publicly_accessible     = var.publicly_accessible
  storage_encrypted       = var.storage_encrypted
  storage_type            = var.storage_type

  vpc_security_group_ids = ["${aws_security_group.iac-chapter.id}"]

  allow_major_version_upgrade = var.allow_major_version_upgrade
  auto_minor_version_upgrade  = var.auto_minor_version_upgrade

  final_snapshot_identifier = var.final_snapshot_identifier
  snapshot_identifier       = var.snapshot_identifier
  skip_final_snapshot       = var.skip_final_snapshot

  performance_insights_enabled = var.performance_insights_enabled
}
```

从之前的代码可以看出，运维人员需要填写不同的变量，例如用户名、密码、实例类型、实例名称和存储等。

为了将来工作更轻松，我们将创建`qa.tfvars`文件。该文件根据环境名称，包含 RDS 使用的主要变量，使得运维人员可以轻松更改数据库设置。

```
##### RDS
rds_identifier        = "mysql"
rds_engine            = "mysql"
rds_engine_version    = "8.0.15"
rds_instance_class    = "db.t2.micro"
rds_allocated_storage = 10
rds_storage_encrypted = false
rds_name              = ""
rds_username          = "admin"
rds_port                    = 3306
rds_maintenance_window      = "Sun:05:00-Fri:06:00"
rds_backup_window           = "12:46-13:16"
rds_backup_retention_period = 1
rds_publicly_accessible     = false
rds_final_snapshot_identifier = "db-snapshot"
rds_snapshot_identifier       = null
rds_performance_insights_enabled  = true
```



##### RDS 安全组

安全组开放了用于接收传入连接的 MySQL 端口。

```
resource "aws_security_group" "db-sg" {
  name = "${local.resource_name_prefix}-rds-sg"

  description = "RDS (terraform-managed)"
  vpc_id      = var.rds_vpc_id

  ingress {
    from_port   = var.port
    to_port     = var.port
    protocol    = "tcp"
    cidr_blocks = var.sg_ingress_cidr_block
  }

  # 允许所有出站流量。
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = var.sg_egress_cidr_block
  }
}
```

现在，我们创建模块文件夹，其中包含我们所有的核心代码，但我们需要调用这些代码。我们将像图 6-13 中提到的那样，在另一个目录内调用该模块。

`main.tf` 的内容如下所示：

```
module "vpc" {
  source = "../../modules/vpc"

  resource_tag_name = var.resource_tag_name
  namespace         = var.namespace
  region            = var.region

  vpc_cidr = "10.0.0.0/16"

  route = [
    {
      cidr_block     = "0.0.0.0/0"
      gateway_id     = module.vpc.gateway_id
      instance_id    = null
      nat_gateway_id = null
    }
  ]

  subnet_ids = module.subnet_ec2.ids
}

module "ec2" {
  source = "../../modules/ec2"

  resource_tag_name = var.resource_tag_name
  namespace         = var.namespace
  region            = var.region

  ami           = "ami-1212sdasdas" # 根据区域选择合适的 AMI
  key_name      = "${local.resource_name_prefix}-ec2-key"
  instance_type = var.instance_type
  subnet_id     = module.subnet_ec2.ids[0]

  vpc_security_group_ids = [aws_security_group.ec2.id]

  vpc_id = module.vpc.id
}
```

### Terraform 技巧与提示

与其他任何语言一样，Terraform 提供了一些基本的构建模块，帮助 DevOps 工程师为 IaC 编写出最佳的代码；在本节中，我们将讨论以下内容：

*   循环
*   条件语句
*   零停机部署

#### 循环

Terraform 提供了几种不同的循环结构，每种都设计用于特定的场景。

*   `count`：此参数用于对资源进行循环；例如，如果你想创建 10 个 EC2 实例，将代码重复写 10 次是没有意义的，因此我们使用 `count` 参数来避免这种情况。
*   `for_each`：用法与前面展示的相同。
*   `for`：通常用于对列表和映射变量进行循环。

我将给出一个简短的例子来展示 Terraform 循环的强大功能。

```
resource "aws_instance" "web-ec2" {
  count = 2 # 生成两个相似的 EC2 实例
  ami           = "ami-134324321"
  instance_type = "t2.medium"
  tags = {
    Name = "web-ec2-${count.index}"
    Owner = "Osama"
  }
}
```

这将创建两个相似的 EC2 实例，对于某些资源来说，这可能会引发问题，例如：

```
resource "aws_iam_user" "count_example" {
  count = 2
  name  = "Osama" 
}
```

所有三个 IAM 用户都将具有相同的名称，这将导致错误，因为用户名应该是唯一的。

为了解决这个问题，我们需要使用索引，这会创建唯一的 IAM 用户，如下所示：

```
resource "aws_iam_user" "count_example" {
  count = 2
  name  = "Osama.${count.index}"
}
```

`for_each` 的工作方式不同，它通常用于映射和列表变量。如果你不这样做，就会出现类似如下的明确错误信息：

```
The given "for_each" argument value is unsuitable: the "for_each" argument must be a map, or set of strings, and you have provided a value of type tuple.
```

要使用 `for_each` 处理前面的例子，我需要定义一个像这样的数组：

```
locals {
  IAM_USER_NAME = {
    "Osama"           = "Chapter_6"
    "Amazon"          = "AWS"
    "Test"            = "working"
  }
}
```

之后，我可以像这样创建资源：

```
resource "aws_iam_user" "examples" {
  for_each = local.IAM_USER_NAME
  triggers = {
    name  = each.key
    Middle = each.value
  }
}
```

Terraform 中循环条件的用途非常广泛。然而，要完全解释清楚，可能还需要另一个章节。因此，我试图展示 Terraform 中循环的强大功能，以及如何利用它使你的代码遵循最佳实践并易于理解。

#### 条件语句

Terraform 有几种不同的选项来实现循环。它也提供了许多特定的机会来执行条件语句；每个选项都设计用于略有不同的场景。

*   `count` 参数：可用于条件语句
*   `for_each`：可用于条件语句和内联块中
*   `if` 语句：条件语句

假设我想启用 EC2 自动扩展，但这取决于情况和设置的变量，可以通过使用如下示例中的条件语句来实现。

第一步，你需要定义布尔变量。

```
variable "autoscaling_example" {
  description = "如果设置为 true，则启用自动扩展"
  type        = bool
}
```

在 Terraform 代码中，我的代码将如下所示：

```
resource "aws_autoscaling_schedule" "scaling-ec2-out" {
  count = var.autoscaling_example ? 1 : 0

  scheduled_action_name  = "${var.cluster_name}-scaling-ec2"
  min_size               = 2
  max_size               = 5
  desired_capacity       = 5
  recurrence             = "0 5 * * *"
  autoscaling_group_name = aws_autoscaling_group.example.name
}

resource "aws_autoscaling_schedule" "scaling-ec2-in" {
  count = var.enable_autoscaling ? 1 : 0

  scheduled_action_name  = "${var.cluster_name}-scaling-ec2-in"
  min_size               = 2
  max_size               = 5
  desired_capacity       = 2
  recurrence             = "0 23 * * *"
  autoscaling_group_name = aws_autoscaling_group.example.name
}
```

这个例子中发生了什么？解释一下：对于每个 AWS 自动扩展计划资源，如果 `var.autoscaling_example` 被设置为 true，其 `count` 参数将被赋值为 1。

这将导致每个资源创建一个实例。如果 `var.autoscaling_example` 为 false，那么每个 AWS 自动扩展计划资源的 `count` 参数将被设置为 0，这意味着不会创建任何实例。


## AWS CloudFormation

每个云提供商都有自己内置的 IaC 解决方案，允许客户在部署到该云平台时使用，并力求尽可能简化操作。

`CloudFormation` 是亚马逊云服务（AWS）提供的一项服务，旨在通过模板文件帮助简化 AWS 基础设施的构建。AWS 提供了 `CloudFormation`；您可以使用 `CloudFormation` 自动配置在大多数常见 AWS 服务上运行的工作负载。

用 YAML 编写的 `CloudFormation` 模板缺乏清晰的代码结构，这还算是轻描淡写的说法。它们通常包含复杂的程序代码块以及 JSON 规范。使用模板的意义存疑，因为这些模板常常是通过字符串处理指令编码而成的。

为了更深入地了解 `CloudFormation`，让我们先看看它的优点和缺点，从优点开始。

*   可以直接使用 AWS 已提供的不同模板。
*   与 Amazon AWS 配合使用时易于上手。
*   如果您手动构建了 AWS 基础设施，可以使用工具将其转换为 CF 模板。
*   可以与 CI/CD 集成。
*   YAML 被广泛使用，因此学习它总是有好处的。

### 缺点

以下是它的缺点：

*   缺乏关于如何维护清晰整洁的 `CloudFormation` 代码库的指导说明。
*   它并不是避免安全威胁的最佳工具。
*   `CloudFormation` 的社区不够强大。
*   排查损坏的代码很困难，尤其是当代码量很大时。
*   有时堆栈会卡住而不显示错误，并会持续卡住直到最终失败。
*   生成和更新内容可能是一个漫长的过程。有时删除操作会失败，您必须手动操作。

就我个人而言，我偏好 YAML 另有原因：作为 DevOps 工程师，YAML 被广泛使用，我们往往通过隐式学习其他工具（例如 `Ansible` 或 `Kubernetes` 清单文件）来掌握它。

为了更好理解，让我们看一个创建 VPC 的示例：

*   路由表
*   两个私有子网

```
1. Parameters:
2.   Tag:
3.     Type: String
4.
5. Resources:
6.   VPC:
7.     Type: "AWS::EC2::VPC"
8.     Properties:
9.       CidrBlock: "10.0.0.0/16"
10.       Tags:
11.       - Key: "Name"
12.         Value: !Ref "Tag"
13.
14.   privatesubnet1:
15.     Type: "AWS::EC2::Subnet"
16.     Properties:
17.       AvailabilityZone: !Select
18.         - 0
19.         - !GetAZs
20.           Ref: 'AWS::Region'
21.       VpcId: !Ref "VPC"
22.       CidrBlock: "10.0.0.0/24"
23.
24.   privatesubnet2:
25.     Type: "AWS::EC2::Subnet"
26.     Properties:
27.       AvailabilityZone: !Select
28.         - 1
29.         - !GetAZs
30.           Ref: 'AWS::Region'
31.       VpcId: !Ref "VPC"
32.       CidrBlock: "10.0.1.0/24"
33.
34.   RouteTable:
35.     Type: "AWS::EC2::RouteTable"
36.     Properties:
37.       VpcId: !Ref "VPC"
38.
39. Outputs:
40.   VpcId:
41.     Description: The VPC ID
42.     Value: !Ref VPC
```

上述代码是一个 `CloudFormation` 示例；VPC 名称取决于标签参数。正如您可以从以下部分看到的：

```
1. Parameters:
2.   Tag:
3.     Type: String
```

我们有两个不同的 CIDR 段，它们将创建两个私有子网。第一个是 `10.0.0.0/24`，第二个是 `10.0.1.0/24`。

最后，为了连接这些子网，我们需要定义路由表，它允许子网之间的连通性。

```
1.   RouteTable:
2.     Type: "AWS::EC2::RouteTable"
3.     Properties:
4.       VpcId: !Ref "VPC"
```

最后一部分将在创建后显示 VPC ID；另一个 `CloudFormation` 示例将向您展示如何创建 `EC2` 实例。请注意，如果代码变得冗长，遇到问题时会很难排查。


```yaml
---
AWSTemplateFormatVersion: '2022-12-16'
Description: A simple example for EC2.
Parameters:
  VpcId:
    Type: String
  SubnetId:
    Type: String
  InstanceName:
    Type: String
  allowsshcidr:
    Type: String
    Description: 额外的安全层，允许特定 IP 进行 SSH 连接。
    MinLength: '7'
    MaxLength: '20'
    AllowedPattern: "(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})\\.(\\d{1,3})/(\\d{1,2})"
  InstanceType:
    Description: EC2 实例类型
    Type: String
    Default: t2.micro
    AllowedValues:
    - t2.nano
    - t2.micro
    - t2.small
    - t2.medium
    - t2.large
    - m4.large
    - m4.xlarge
    - m4.2xlarge
    - m4.4xlarge
    - m4.10xlarge
    - m3.medium
    - m3.large
    - m3.xlarge
    - m3.2xlarge
    - c4.large
    - c4.xlarge
    - c4.2xlarge
    - c4.4xlarge
    - c4.8xlarge
    - c3.large
    - c3.xlarge
    - c3.2xlarge
    - c3.4xlarge
    - c3.8xlarge
    ConstraintDescription: 请从上方列表中选择
  KeyName:
    Description: SSH 密钥对
    Type: AWS::EC2::KeyPair::KeyName
    ConstraintDescription: 密钥对的名称
Mappings:
  AMI2RegionMap:
    eu-west-1:
      '64': ami-1234453
    eu-central-1:
      '64': ami-1312312
Resources:
  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Path: "/"
      Roles:
      - Ref: InstanceIAMRole
  InstanceIAMRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2022-12-16'
        Statement:
        - Effect: Allow
          Principal:
            Service:
            - ec2.amazonaws.com
          Action:
          - sts:AssumeRole
      Path: "/"
      Policies:
      - PolicyName: s3
        PolicyDocument:
          Version: '2022-12-16'
          Statement:
          - Effect: Allow
            Action:
            - s3:*
            Resource:
            - Fn::Join:
              - ""
              - - 'arn:aws:s3:::'
                - "*"
  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      Tags:
      - Key: Name
        Value:
          !Ref InstanceName
        PropagateAtLaunch: 'true'
      LaunchConfigurationName:
        Ref: LaunchConfiguration
      MinSize: 1
      MaxSize: 2
      VPCZoneIdentifier:
        - !Ref SubnetId
  LaunchConfiguration:
    Type: AWS::AutoScaling::LaunchConfiguration
    Properties:
      IamInstanceProfile: !Ref InstanceProfile
      KeyName:
        Ref: KeyName
      ImageId:
        Fn::FindInMap:
        - AMI2RegionMap
        - Ref: AWS::Region
        - '64'
      SecurityGroups:
      - Ref: InstanceSecurityGroup
      - Ref: SSHSecurityGroup
      InstanceType:
        Ref: InstanceType
      UserData:
        Fn::Base64:
          !Sub |
            #!/bin/bash -x
            apt-get update
            apt-get install --yes awscli
  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId:
        !Ref VpcId
      GroupDescription: 启用 HTTP 和 HTTPS
      SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: '80'
        ToPort: '80'
        CidrIp: 0.0.0.0/0
      - IpProtocol: tcp
        FromPort: '443'
        ToPort: '443'
        CidrIp: 0.0.0.0/0
  SSHSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId:
        !Ref VpcId
      GroupDescription: 启用 SSH 和 HTTP
      SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: '22'
        ToPort: '22'
        CidrIp:
          Ref: allowsshcidr
Outputs:
  InstanceSecurityGroup:
    Description: ec2-安全组
    Value:
      Fn::GetAtt:
      - InstanceSecurityGroup
      - GroupId
```

上述代码将创建一个安全组，允许 SSH、HTTP 和 HTTPS 以及 EC2 访问。我们定义了 EC2 实例类型，以便用户从列表中选择，而非猜测。该 EC2 实例将附加到一个 IAM 角色上，该角色允许用户访问 S3 服务。

## Pulumi

`Pulumi` 是一个用于管理基础设施即代码的先进平台。通过 `Pulumi` 软件开发工具包 (SDK) 连接云资源，可使用已有的编程语言及其各自的本地生态系统，例如 TypeScript、JavaScript、Python、Go、.NET、Java 以及像 YAML 这样的标记语言。一个可下载的命令行界面 (CLI)、运行时环境、模块以及一项托管服务，它们协同工作，为创建、更新和维护云基础设施提供了一种强大的方法。

图 6-18 展示了 `Pulumi` 的用途。与其他 IaC 工具一样，每个项目都会有不同的资源，并且相同的代码将用于部署到不同的环境，例如生产环境、QA 环境和 UAT 环境。

![](img/527969_1_En_6_Fig18_HTML.jpg)

一幅插图描绘了资源 1、2 和 3（它们被框起来并标注为“当你编写程序或代码时”），以及生产环境、QA 环境和 UAT 环境（它们被框起来并放置在右侧）。资源与环境组件结合形成项目。

**图 6-18** Pulumi

使用编程语言部署的 `Pulumi` 程序会创建并指定目标云基础设施的架构。你正在分配资源对象，其特征与你基础设施的目标状态相匹配，这使你能够在应用程序中定义新的基础设施。这些属性对外暴露给堆栈，并在内部用于管理资源之间的依赖关系。

项目是一个包含程序源代码以及应用启动方式信息的目录。要编译代码，请使用 `Pulumi` CLI 中的 `pulumi up` 命令。堆栈是应用程序的一个独立实例，可以借助此命令进行定制。在测试和发布软件更新时，可将堆栈类比于各种部署环境。例如，你可以为开发、预发布和生产环境构建独立的堆栈并进行测试。



### Pulumi 概念

以下是一些 Pulumi 概念：

- **项目**  
  项目是包含 `Pulumi.yaml` 文件的任何目录。当在子目录中工作时，Pulumi 会通过查找父文件夹中的 `Pulumi.yaml` 文件来检测活动项目。使用 `pulumi fresh` 可以启动一个新项目。在部署期间，项目指定了要使用的运行时环境以及可执行应用程序的位置。支持以下运行时环境：Node.js、Python、.NET、Go、Java 和 YAML。

  ```
  1. name: Nginx-server
  2. runtime: Nginx
  3. description: Basic example pulumi.yaml project.
  4.
  ```

- **堆栈**  
  使用 Pulumi 部署任何内容时，都会将其部署到堆栈中。堆栈是 Pulumi 中程序的单独实例，可以分别进行自定义。

  例如，要创建一个生产堆栈，只需运行以下命令：

  ```
  1. pulumi stack init staging
  ```

  要列出 Pulumi 中的堆栈，请使用以下命令：

  ```
  1. pulumi stack ls
  ```

  列表的输出如下所示：

  ```
  1. NAME                                LAST UPDATE           RESOURCE COUNT
  2. Development                         1 hour ago            70
  3. production                          6 hours ago           150
  4. UAT                                 3 weeks ago           90
  ```

### 资源

任何云资源（如计算实例、存储桶和 Kubernetes 集群）都是资源的例子，资源有两种不同类型。

- **自定义资源**：由云提供商（如 AWS、Azure 和 GCP）管理的资源。
- **组件资源**：例如，AWS 中的 VPC，Pulumi 提供了一个内置模块来遵循最佳实践。

### 状态和后端

与其他基础设施即代码（IaC）工具一样，状态是允许工具通过它进行部署的元数据。Pulumi 通过状态来了解何时以及如何生成、读取、删除或更新云资源，每个堆栈都有自己的状态。

要使用自己控制的后端，只需运行以下命令：

```
1. pulumi login
```

这将断开您与当前后端的连接。

```
1. pulumi logout
```

因此，所有其他堆栈或状态操作都需要重新登录，因为所有凭证数据都将从 `/.pulumi/credentials.json` 中删除。

提供所需后端的 URL 以访问它。

```
1. pulumi login s3:// # 将后端存储在 s3 中的通用语法
2. pulumi login 's3://chapter6-bucket-Osama?region=eu-west-1&awssdk=v2&profile=AWS-book'
```

### 输入和输出

从名称可以看出文件的用途。`Input` 允许输入指定类型的原始值（如字符串、整数、布尔值、列表、映射等），而 `Output` 从其他来源读取数据。

**Pulumi 示例**

我更喜欢 Python，因为它易于学习且包含所有需要的模块，因此我将在此示例中创建一个 S3 存储桶。

`Pulumi.yaml`

```
1. name: aws-s3-bucket
2. runtime:
3.   name: Python
4.   options:
5.     virtualenv: venv
6. description: this is the pulumi s3 IaC
```

将代码保存到 `__main__.py` 中，这是 Python 中的顶层代码环境。以下示例将创建一个名为 `s3-chapter-bucket` 的存储桶，并为该存储桶定义一个只读策略。

```
1. import json
2. import mimetypes
3. import os
4.
5. from pulumi import export, FileAsset
6. from pulumi_aws import s3
7.
8. web_bucket = s3.Bucket('s3-chapter-6-bucket',
9.     website=s3.BucketWebsiteArgs(
10.         index_document= "index.html",
11.     ))
12.
13. content_dir = "www"
14. for file in os.listdir(content_dir):
15.     filepath = os.path.join(content_dir, file)
16.     mime_type, _ = mimetypes.guess_type(filepath)
17.     obj = s3.BucketObject(file,
18.         bucket=web_bucket.id,
19.         source=FileAsset(filepath),
20.         content_type=mime_type)
21.
22. def public_read_policy_for_bucket(bucket_name):
23.     return json.dumps({
24. "Version": "2012-10-17",
25. "Statement": [{
26. "Effect": "Allow",
27. "Principal": "*",
28. "Action": [
29.                 "s3:GetObject"
30.             ],
31. "Resource": [
32.                 f"arn:aws:s3:::{bucket_name}/*",
33.             ]
34.         }]
35.     })
36.
37. bucket_name = web_bucket.id
38. bucket_policy = s3.BucketPolicy("bucket-policy",
39.     bucket=bucket_name,
40.     policy=bucket_name.apply(public_read_policy_for_bucket))
41.
42. # Export the name of the bucket
43. export('bucket_name', web_bucket.id)
44. export('website_url', web_bucket.website_endpoint)
45.
```

如您所见，每个 IaC 工具都有其优点和缺点，但归根结底，它们都能实现自动化和基础设施即代码。

这些工具甚至可以混合使用。一些公司不喜欢只使用一种 IaC 工具，因此他们尝试组合使用 Terraform、CloudFormation、Pulumi 或 Ansible，但具体学习和使用哪种工具由您决定。

表 6-4 对 Terraform、CloudFormation 和 Pulumi 进行了比较。

表 6-4 比较

| 因素 | Terraform | CloudFormation | Pulumi |
| --- | --- | --- | --- |
| **版本** | 开源和企业版 | 仅在使用 AWS 时可用 | 开源和企业版 |
| **语言** | HCL | YAML 或 JSON | Python、Java、Node.js 和 .NET |
| **基于角色的访问控制** | 否 | 是 | 否 |
| **用户界面** | 是，第三方解决方案 | 是 | 否 |
| **社区** | 庞大 | 一般 | 一般 |
| **多云提供商** | 是 | 否 | 是 |
| **与其他云工具集成** | 是 | 否 | 是 |



## Ansible

`Ansible` 与 `Puppet` 或 `Chef` 类似，但比任何其他配置管理工具都更易于使用。

`Ansible` 是一款可用于多种用途的工具；设想这样一个场景：你有 10 个数据库，需要升级或打补丁。或者，你想在不同的操作系统或服务器上安装应用程序、创建用户、安装软件包等。`Ansible` 通过编写自定义剧本来自动完成这些操作。`Ansible` 也是一款易于学习的工具；它已经预定义了模块，能让你的工作更加轻松。

图 6-19 展示了 `Ansible` 工作原理的高层设计及其优势；DevOps 工程师需要在三台服务器上安装 `Nginx`，他们已经创建了一个名为 `webserver-Nginx.yaml` 的剧本，该剧本将负责执行以下操作：

![](img/527969_1_En_6_Fig19_HTML.jpg)

插图描绘了 DevOps 如何编写一个自定义剧本以安装 NGINX，从而将三台服务器组成 Web 服务器组。

图 6-19
Ansible 工作原理

1. 安装 `NGINX`。
2. 生成 `NGINX` 配置文件。
3. 使用 `NGINX` 启动服务。

`Ansible` 将同时与各服务器建立 `SSH` 连接。之后，它将在所有三台主机上同时执行列表中的第一个任务。

请注意以下事项：

- 使用 `Ansible` 时，每个任务会在所有主机上同时执行。
- 在继续执行下一个任务之前，`Ansible` 会等待所有主机完成上一个任务。
- `Ansible` 将按照您指定的顺序执行功能。

`Ansible` 只是众多开源配置管理技术之一；为什么要选择它而不是其他工具？我会给出不同的理由。

- *易于学习和使用*：`Ansible` 的开发人员旨在使其易于安装，没有学习曲线。
- *远程服务器几乎无需安装任何东西*：`Ansible` 服务器管理需要在 Linux 服务器上使用 `SSH` 和 `Python`，在 Windows 系统上使用 `WinRM`。由于用于 Windows 的 `Ansible` 使用 `PowerShell` 而非 `Python`，因此无需在主机上预先安装软件。
- *预定义模块*：`Ansible` 拥有预定义模块，能极大简化您的工作。
- *兼容性*：`Ansible` 兼容各种打包、数据库、云、通知、监控工具等。

图 6-20 展示了如何连接到您的节点。然后 `Ansible` 会将小程序（称为 *Ansible 模块*）分发到这些节点。之后，`Ansible` 会运行这些模块（默认通过 `SSH`），并在完成后将其删除。您可以将模块存储在本地计算机上；无需服务器、守护进程或数据库。

![](img/527969_1_En_6_Fig20_HTML.jpg)

Ansible 工作流程布局图解。Ansible 主节点连接到剧本和 Ansible 清单，并通过 SSH 连接到主机 1、2 和 3。Ansible 清单由组 A、B 和 C 组成。

图 6-20
Ansible 工作原理

`Ansible` 使用 `Python` 开发，可在 Linux、macOS 和 BSD 上运行。只要 Linux、macOS 和 BSD 系统上安装了 `Python`，Windows PC 上安装了 `PowerShell`，您就可以使用它来定位任何您选择的方法。因此，建议您在机器上设置 `Ansible`。您应该使用 `Python 3.8` 作为安装 `Ansible` 的机器。

安装过程非常简单，无需额外的配置。您可以通过多种方式进行安装。

### RHEL/CentOS Linux

```
sudo yum install ansible
```

### Debian/Ubuntu Linux

```
sudo apt-get install software-properties-common
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible
```

使用 `pip` 安装 `Ansible`，方法如下：

```
sudo pip install ansible
```

最后一个选择是从源代码（GitHub）安装：

```
git clone git://github.com/ansible/ansible.git
cd ./ansible
source ./hacking/env-setup
```

要使用 `Ansible`，您需要理解以下概念：

- *Ansible 清单*：这是一个位于 `/etc/ansible/hosts` 的文件，您可以在其中定义希望主节点与之通信的服务器。它能让您的工作轻松很多，并允许剧本文件指定将用于执行剧本命令、模块和任务的主机和主机组。根据您的 `Ansible` 设置和已安装的插件，该文件可能有多种形式。
- *剧本*：这是一个由 `YAML` 编写的文件，它允许您配置和自定义您需要使用该工具执行的操作，即工具的指令集，说明工具将要做什么以及需要实现什么。
- *事实*：这是指 `Ansible` 在执行过程中从其管理的主机获取的数据。随后脚本可以使用这些变量。数据包括您需要的关于主机的所有信息，例如其 IP 地址、网卡、设备等。
- *角色*：这些是可重用的组织单元，有助于在用户之间分发自动化代码。
- *模块*：您可以将模块存储在本地计算机上；无需服务器、守护进程或数据库。通常，您需要一个文本编辑器、一个终端应用程序和一个版本控制系统来跟踪您工作的多次迭代。
- *安全性*：`Ansible` 可以使用密码，但 `SSH` 密钥和 `ssh-agent` 是最安全的选择之一。不过，也可以成功使用 `Kerberos`。有多种选择！您可以使用任何其他用户加入，并使用 `su` 或 `sudo` 切换身份，而不是使用 root 帐户。
- *CLI*：可以使用所谓的临时命令行工具。该工具允许您通过单条命令行管理跨多台服务器的操作系统用户。

让我们谈谈临时命令及其用途。对于不常执行的任务，临时命令非常有用。例如，要在假期前关闭所有实验室设备，在 `Ansible` 中只需一个简单的单行命令即可；无需编写剧本。

以下是重启服务器的方法：

- 此处，`group-web-server` 是一个组。我们在 `Ansible` 清单中定义它，指向 Web 服务器，它可能有 10 台或更多服务器。
- `/sbin/reboot` 是 Linux 命令。

```
ansible group-web-server -a "/sbin/reboot"
```

以下是获取一组服务器运行时间的方法：

```
ansible all -m shell -a uptime
```

以下是获取磁盘大小的方法：

```
ansible all -m shell -a df -h
```

您需要明白，在单章中涵盖这些工具是一项艰巨的任务；每个工具本身都需要一本书的篇幅。在此，我仅为您提供这些工具如何工作的大致概念。

接下来，我将为您提供一个关于剧本及其工作原理的简单示例。



### 简易 Playbook 示例

本教程的前提条件是在本地工作站上安装 Ansible，并且能够访问远程的 Ubuntu 服务器。

安装 Apache 服务器是能够给出的最直接的示例之一，但请务必小心。YAML 是一种依赖缩进的语言；空格在这里至关重要，因此请使用一个优秀的集成开发环境（IDE）。

```
apache-installation.yaml
```

```
---
  - name: Playbook
    hosts: webservers # 应在清单文件中定义 (/etc/ansible/hosts)
    become: yes
    become_user: root
    tasks:
      - name: 下载最新版本
        yum:
          name: httpd
          state: latest
      - name: 确保 apache 服务已启动并运行
        service:
          name: httpd
          state: started
```

此处，请注意以下几点：

- `name` 是你的 playbook 名称。
- `hosts` 应在清单文件 (`/etc/ansible/hosts`) 中定义。
- `become` 告诉 Ansible 我们将切换到一个权限更高的用户。
- `become_user` 是我们的高权限用户。
- `tasks` 指明了 playbook 将要执行的任务。

在我们的 playbook 中，有两个任务：第一个将安装 Apache，第二个将确保 Apache 服务正在运行，然后执行这个自定义 playbook。

```
ansible-playbook apache-installation.yaml
```

我们可以通过使用一个变量来使之前的 playbook 更具可用性，该变量允许你读取不同的值，并且可以在需要时更改它。

```
---
  - name: Playbook
    hosts: webservers # 应在清单文件中定义 (/etc/ansible/hosts)
    become: yes
    become_user: root
    vars:
       key_file:  /etc/apache/ssl/DevOpsBook.key
       cert_file: /etc/apache/ssl/DevOpsBook.cert
       server_name: www.DevOpsBook.com
    tasks:
      - name: 下载最新版本
        yum:
          name: httpd
          state: latest
      - name: 确保 apache 服务已启动并运行
        service:
          name: httpd
          state: started
      - name: 例如，将证书复制到其他位置
        copy:
          src: {{key_file}}
          dest: {{cert_file}}
```

再举一个例子，假设你在清单文件中定义了一个包含 15 台服务器的组。你需要复制文件、创建一个用户，并在所有服务器上升级软件包。你会怎么做？没有时间逐一处理。

```
---
- name: 另一个自定义 Playbook
  hosts: all

  tasks:
  - name: 复制文件并注意权限
    ansible.builtin.copy:
      src: ./hosts
      dest: /tmp/hosts_backup
      mode: '0655'
  - name: 添加用户 'Osama'
    ansible.builtin.user:
      name: Osama
    become: yes
    become_method: sudo
  - name: 升级软件包
    apt:
      force_apt_get: yes
      upgrade: dist
    become: yes
```

与前面的示例类似，你需要定义 playbook 的名称以及需要在其上运行此 playbook 的服务器。

- `ansible.builtin.copy` 是一个用于允许复制的预定义模块。
- `ansible.builtin.user` 是一个用于创建用户的预定义模块。

Ansible 是最常用的工具之一，它还有许多其他功能。以下是一些示例：

- 循环：循环允许你对列表中的每个项目重复执行操作。在循环中，你重复执行过程，同时每次更改项目值。
- 处理器：Ansible 提供的条件形式之一是处理器。处理器的作用类似于任务，但仅当另一个作业触发它时才执行。如果 Ansible 确定某个任务已更改系统状态，则该任务将发出通知。

## 总结

在本章中，你了解了 IaC。即使在这几页中投入了如此多的时间和精力，我也不敢期望你能编写出一个完整的 IaC 程序，但至少你会对从何处着手有一个概念。

没有绝对正确或完美的工具；一切取决于你的用例以及你觉得哪种工具更顺手。

使用 Terraform 作为基础设施的基础可能会让你事半功倍，并简化管理。如果你不想投入时间去学习一门编程语言或过于复杂的东西，那么 Terraform 适合你；如果你已经掌握了一门编程语言，那么你可以使用 Pulumi。

如果你当前正在使用 AWS 云，并且在可预见的未来不打算切换到其他云提供商或将工作负载分布在多个云上，那么 CloudFormation 是一个有价值的工具。

在下一章中，我将介绍 DevOps 和 SRE 中最关键的两个方面：监控和可观测性；本章将涵盖与这两个概念相关的术语，以及如何进行故障排除。此外，我们还将讨论允许你监控应用程序、基础设施和安全的 Amazon AWS 服务。

