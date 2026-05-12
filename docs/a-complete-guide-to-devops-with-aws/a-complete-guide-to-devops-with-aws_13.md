# 9. 微服务与单体架构

在本章中，我们将比较两种流行的应用程序架构：微服务和单体架构。

此外，我将带你了解微服务最常用工具中的容器。

我还将演示 Amazon AWS 方面的容器化解决方案，包括如何配置它以及如何使用它来部署应用程序。



## 单体架构

创建服务器和客户端应用程序的一种标准方法是使用单体架构，即用一个庞大的代码库来构建这些应用。要进行任何代码修改或更新，都必须重新构建并重新部署整个应用程序。一旦出现问题，这一过程可能导致整个程序崩溃。

在单体程序中，应用组件被整合成一个巨大的整体，属于单层结构。这会导致代码库庞大，随着时间的推移可能难以维护；图 9-1 展示了经典的应用架构以及单体应用的部署方式。

![](img/527969_1_En_9_Fig1_HTML.jpg)

单体架构中各部分的框图。该架构由 Web 服务器、应用程序和数据库的堆叠层组成。

图 9-1
单体架构

由于单体应用的所有组件都集中在一个位置，这有助于将开发过程控制在最小范围内，从而加快产品上市速度。创建单体应用使得单个开发者或一个小型开发团队能够在更短的时间内设计、测试和发布应用。由于测试和调试单体应用时只需跟踪一个代码库，而基于微服务的系统则需要多个代码库，因此单体应用通常更容易测试。当单体程序的组成元素较少时，程序也更易于维护和排障。

与微服务解决方案相比，单体应用的部署、管理和维护更简单，这得益于其精简的、没有过多移动部件的特性。

假设我们有一个采用这种方法的简单应用。在这种情况下，需要预留三台服务器：一台面向公众的 Web 应用服务器、一台用于部署应用的服务器，以及一台数据库服务器。每一台服务器都需要相应的专业知识。

你*可以*将所有单体组件安装在一台服务器上，但这并非生产环境的最佳实践。为应用添加新功能会带来额外的麻烦、复杂性和停机时间。此外，如果公司每年只部署一次或两次服务器，就需要更多的规划、运维工作和周末时间投入。

虽然单体架构在初期涉及的移动部件较少，但随着可部署组件数量的增加以及数据中心的扩展，安装、管理和保持整个系统平稳运行会变得更具挑战性。精确定位每个部件的位置以实现资源效率最大化并节省硬件成本，难度要大得多。定期部署新版本的软件至关重要，甚至可能决定许多企业的成败。

### 模块化单体

模块化单体是单进程单体的一个子集，由独立可运行的部分组成，这些部分必须组合后才能部署。模块是一种久经考验的软件组织方式；参见图 9-2。

![](img/527969_1_En_9_Fig2_HTML.jpg)

一张示意图展示了从“一个应用代码”处理到数据库的特性 A 到 F。

图 9-2
以模块化方式部署的单体

对于许多企业来说，模块化单体确实是一个不错的选择。如果模块边界定义明确，它可以促进高度的并行工作。它避免了更分布式的微服务设计带来的困难，而且部署方面的考虑因素要少得多；Shopify 就是采用模块化单体的公司之一。

#### 挑战

无论是单进程单体还是分布式单体，通常都更容易受到耦合风险的影响，尤其是实现耦合和部署耦合，我们将在后续章节中进一步深入探讨。

当更多人被局限在一个狭小空间时，出现混乱的可能性就更大。多个开发者可能同时想修改同一段代码，多个团队可能希望在不同时间间隔发布新功能。归属权和决策权的问题也悬而未决。由归属权界限不清导致的问题已有大量研究。

在我看来，这是交付争用的问题。一个相关的疑问是：你们的团队将热修复部署到生产环境需要多长时间？在发生中断时，用户会立即察觉到你的流水线是否更新缓慢。

采用微服务设计或坚持单体架构都不能保证你永远不会遇到与交付争用相关的困难。但是，当你采用微服务设计时，由于其提供了更清晰的边界，你在解决这个问题上会有更大的回旋余地。

#### 耦合与内聚

你在处理微服务和单体架构时还会听到其他概念，即耦合与内聚。*耦合*描述了一个元素的修改如何影响另一个元素，而*内聚*则描述了相关代码片段是如何分组的。反过来，代码内聚描述了我们将相似的软件部分堆叠在一起的方式。这些概念之间可以画出清晰的关联。

如果相同的功能分散在两个不相关的代码部分，那么内聚性就是低的。同时，这也存在紧密耦合，因为当这段代码被修改时，必须同时调整它和与之关联的对象。

在分布式系统中，跨服务边界进行修改的成本很高，这意味着处理变化的代码结构代价不菲。跨多个解耦的服务进行修改，同时还要处理可能因服务契约破裂而产生的连锁反应，是一件相当麻烦的事。

单体架构的缺陷在于它常常既无法做到高度内聚，也无法实现松散耦合。我们倾向于将各种不相关的代码堆积并绑定在一起，而不是倾向于内聚，将那些趋向于一同变化的代码放在一起。

同样，松散耦合也不存在：修改一行代码可能很简单，但部署由此产生的变更可能会对单体其余部分产生深远影响，从而需要进行另一轮部署。



### 单体架构的优势与劣势

与其他事物一样，单体架构既有优势也有劣势。以下是您可能选择单体架构的一些原因：

- **在应用初期阶段具有成本效益**：源代码可以放在单一位置，然后作为一个部署单元进行分发。还有比这更简单的吗？基础设施或产品创建没有额外开销。
- **易于部署**：如图 9-1 所示，单体架构不那么复杂；部署通常只包含一个单一部署项（例如一个 `JAR` 文件）。没有依赖关系。当用户界面（UI）与后端代码捆绑在一起时，你不会遇到破坏性的变更。所有数据既持久化又统一变更。
- **易于测试**：由于单体架构是作为一个单一应用构建的，你可以将测试和自动化作为一个整体进行；此外，你只需测试一个独立于任何其他服务的单一服务。在大多数情况下，一切都非常清晰。
- **易于管理**：这很容易，因为你是在处理一个应用和一个数据库，作为一个整体栈来管理。

我们也不要忘记单体架构方法的缺点：

- 扩展应用并不容易；你必须规划何时挂载应用或添加新功能。
- 想将新技术应用于基础设施？你会遇到各种障碍。
- 开发与运维工作分离，缺乏协作；两个团队之间的隔阂被认为是一个问题，运维团队不了解任何开发工作，反之亦然。
- 当你采用单体架构时，你被限制只能使用单体内部已有的技术。你不能使用任何其他工具，即使这些工具在解决当前问题时可能更有效。

软件行业已经发生变化，通过以更高的频率发布更少缺陷的现有程序新版本，来适应日益增长的用户数量。

由于部署数量的增加，有必要构思一种架构，既能处理频繁的部署和更紧凑的更新周期，又能降低应用普遍不可用的风险——因此，微服务应运而生。

## 微服务

微服务架构背后的理念是将你的程序构建成一组更小的应用。*微服务* 这个术语用于描述这些程序中的每一个。

每个微服务都有版本号、生命周期，在其自身环境中运行，并独立于其他组件。它还可以选择自己的部署生命周期；你的应用由一组微服务组成，每个微服务负责一小部分业务规则；图 9-3 展示了高层架构。

![](img/527969_1_En_9_Fig3_HTML.jpg)

一个包含网络服务器和三个容器的微服务架构。每个容器包含 `FE`、`API` 和 `BE` 网关，并配有三个数据库。

图 9-3: 微服务高层架构

微服务类似于一个独立的全功能软件，拥有自己的开发周期和版本控制机制。

解耦微服务是微服务架构的另一个重要组成部分；每个微服务必须能够独立于其他微服务进行配置、伸缩、启动、更新或停止。这样，如果任何一个微服务变得不可用或不稳定，它不会影响其他微服务或程序本身的可用性和稳定性。

微服务支持不同的协议，例如 `HTTP`（`REST API`）或 `AMQP`，通常每个服务相互补充，因此我们需要让它们互相访问。

图 9-4 展示了不同微服务通信的示例。

![](img/527969_1_En_9_Fig4_HTML.jpg)

一张图表阐明了微服务 1 到 4 之间的连接。连接这些微服务的路径被标记为 `HTTP` 或 `AMQP`。

图 9-4: 微服务及其相互通信方式

现在，如果我有很多内部微服务，什么时候使用 `REST API` 而不是 `AMQP` 进行服务间通信才有意义？简单的答案是：这取决于公司的业务。

请注意，使用 `REST API` 时，对 `HTTP` 请求的调试过程相对简单直接；然而，对 `AMQP` 消息的调试过程则更为复杂。

由于 `HTTP` 是开发人员已经熟悉的技术，因此无需为加入项目的新开发人员提供额外培训。将你的应用程序编程接口（API）作为 `HTTP API` 共享是一种推荐的最佳实践，因为 `HTTP` 是获得最广泛支持的互联网协议。

另一方面，使用 `AMQP` 发送消息可为你提供可靠性，并且 `AMQP` 是异步的，这使你不必担心消息何时发送。发送或接收通知时，无需知道 `AMQP` 代理集群的主机或 IP 地址；这与 `HTTP` 的情况形成对比，在 `HTTP` 中，每个区域可能有不同的主机和 IP 地址。

微服务不能共享诸如数据库之类的资源；因此，它们需要资源是独立的，尽管有些公司为了便于管理而共享微服务。

例如，如果微服务 A 的数据库宕机，微服务 B 将照常运行；图 9-5 解释了微服务架构应有的运作方式。

![](img/527969_1_En_9_Fig5_HTML.jpg)

一个包含两个数据库和两个微服务（微服务一和微服务二）的微服务架构。微服务通过 `HTTP` 链接连接。

图 9-5: 微服务架构

开发应用的标准方式被称为*单体架构*，这是一种应用开发方法。这种设计将应用从其构成元素构建，每个元素都被视为一个独立的实体。当我们这样说时，指的是将所有相关功能整合到一个可以管理和控制的单一位置。

另一方面，微服务方法论使得使用专门的、每个服务于特定功能、并且在数据库和业务逻辑上独立的服务来构建应用架构成为可能。微服务架构作为一个去中心化系统运作，其中各个组件使用前面解释过的预定义协议（称为 API）独立进行通信。



### 微服务架构的优缺点

在微服务架构中，每个服务都使用其独特的一套访问限制。你需要确保只有经过授权的用户才能从环境内部以及通过使用该环境 API 的第三方应用访问每个服务。为了更深入地理解这一点，我们需要讨论这种方法的优势。

-   与单体架构的扩展相比，微服务的扩展性更好，可以在不影响现有功能的情况下添加新功能；在采用微服务的架构中，每个服务都是独立构思、创建并投入运行的。如果软件的某个组件需要更新，我们可以更新管理该特定功能的微服务并继续使用它。
-   容错能力更强，每个应用组件都将作为微服务部署，这意味着无停机时间，开发过程将加快，开发人员可以专注于增强应用功能。即使某个服务出现故障，微服务内部包含的应用也可能继续正常运行。
-   *弹性*：当微服务遇到问题或漏洞时，无需停机修复；可以在不影响用户的情况下修复它。
-   *迁移*：使用微服务可以轻松迁移到新技术并使用最新功能。

与任何其他技术一样，也存在缺点：

-   对于某些公司来说，使用微服务会增加复杂性，因为你需要处理不同的工具和层级；当应用被拆分成多个更小的组件时，通信开销会增加。在跨不同模块传输请求时，开发人员必须格外谨慎。
-   你的团队需要掌握最新的技术并清楚自己在做什么；这类架构的理念是采用新技术，保持系统更新和技术的快速迭代，这意味着团队需要不断跟进。
-   故障排除将不像以前那样简单，因为开发人员需要检查不同的日志和服务来找到问题的根本原因。你最好结合另一种日志记录解决方案（在第 7 章中提到）。

表 9-1 从不同方面总结了微服务与单体架构之间的差异。

**表 9-1** 微服务与单体架构的区别

| 因素 | 单体架构 | 微服务 |
| --- | --- | --- |
| 扩展性 | 难以向上或向下扩展系统。 | 易于实现，每个微服务可以根据需要向上或向下扩展。 |
| 安全性 | 由于将单个应用程序作为一个整体来维护，安全性增强，通信作为一个单元进行。 | 我们需要更加关注安全性，并尝试通过提供需要实现的令牌来保护 API。 |
| 敏捷方法论 | 开发团队和运维团队作为两个独立的团队工作。 | 通过实施服务，可以增加自动化，这意味着开发与运维之间更多的协作。 |
| 敏捷性 | 难以采用新技术。 | 易于采用新技术。 |
| 部署 | 作为一次性的单一部署完成，这使得它很容易；但可能需要停机时间。 | 部署取决于需要部署哪个栈或功能；无需停机时间。 |
| 测试 | 通常作为单个栈应用进行测试。 | 可以在不同层面进行测试，每个微服务必须单独测试。 |
| 回滚 | 有时，如果部署失败，回滚会影响停机时间。 | 部署失败可以轻松回滚，且不影响用户。 |

### 哪种架构最适合你？

基于表 9-1 中的因素，你可以根据不同的因素在这两种架构中进行选择；下一节将解释这些因素。

单体架构最适合那些不需要复杂业务逻辑、高扩展性或者高度灵活性的小型解决方案。

此外，如果你想构建应用并立即投入使用，单体模型是可行的选择。如果你想保留原有系统但暂无现代化改造计划，或者想以较低的前期成本来测试公司的想法，它也非常有用。另外，如果你追求低延迟，单体架构解决方案中的所有交互都发生在运行程序的单个实例内。由于网络通信减少，数据包在网络上从一个位置传输到另一个位置所需的时间已降至最低。

如果你的代码在单体架构中组织良好且可观测，则无需迁移到微服务。但是，何时以及基于什么条件会采用微服务架构呢？

使用微服务设计，添加新功能和扩展应用将变得易如反掌。如果你想要构建一个包含许多不同部分和用户路径的复杂应用，微服务范式是理想之选。

选择微服务最常见的原因之一是计划频繁部署和发布新功能；使用微服务，可以大幅缩短产品上市时间。通过专注于单个服务，开发团队可以在不重新设计整个架构的情况下添加新功能。

如果你想将最新技术应用到你的应用或集成中，微服务是最佳解决方案，而这意味着要使用容器。

### 容器化

对自动化部署的频率要求日益增加，这通常需要采用一种能够实现自动化设置、监控、故障处理，并能将组件自动调度到服务器的解决方案，这个解决方案就是 `Kubernetes`。

借助 `Kubernetes`，开发团队可以独立且频繁地部署他们的应用，而无需运维/系统管理员团队的介入。`Kubernetes` 通过内置的故障自愈功能，帮助运维团队专注于改善基础设施。你可以在不担心底层基础设施的情况下部署和运维应用。`Kubernetes` 会为每个组件选择服务器、进行部署，并在交付多组件应用时，让你轻松识别并与程序的所有其他部分进行交互。

由于 `Kubernetes` 依赖诸如 `Docker` 之类的 Linux 容器技术来隔离运行的程序，因此在深入研究 `Kubernetes` 之前，你应该熟悉容器的基本知识。

在详细介绍 `Kubernetes` 之前，我们需要先了解如 `Docker` 等容器技术。



#### 为什么需要容器化？

当我有一个庞大的应用程序并需要迁移到微服务时，我可以将每个应用组件部署到特定的虚拟机（VM）上。然而，这样做毫无意义，而且会造成巨大的硬件浪费。

此外，为了增加系统管理员的负担，不断扩大的虚拟机数量还会消耗人力资源，因为需要配置和管理每台虚拟机。因此，我们必须寻找另一种实现方案。

虚拟机方法有其自身的优势。可以实施此解决方案来满足许多公司的需求；如今，访问和共享数据、备份和恢复数据变得更加简单。这为公司的运营提供了更大的灵活性和机动性。这不仅有助于合作和提高生产力，也有助于维护公司的连续性。

另一方面，当我们讨论微服务时，我们需要为它们找到一种解决方案；作为 DevOps 工程师，你会使用一种叫做`容器`的东西。它们的功能类似于虚拟机，但开销显著降低，允许你在同一台主机上运行多个服务，同时为每个服务提供不同的环境，并将它们彼此隔离。

与任何其他进程一样，在容器中执行的进程也是在宿主操作系统内部运行的。然而，容器化进程会保持与其他进程的隔离。该进程看起来只在使用硬件和操作系统。

与所有调用同一个 Linux 内核的容器不同，每台虚拟机都运行自己的内核，从而提供完全的隔离。

图 9-6 展示了虚拟机类型。

![](img/527969_1_En_9_Fig6_HTML.jpg)

裸机型和托管型虚拟机监控程序架构的 2 个框图。裸机型虚拟机监控程序允许多个虚拟机在同一物理服务器上独立运行。托管型虚拟机监控程序允许多个虚拟机在同一物理服务器上运行，但每台虚拟机之间相互隔离。

**图 9-6** 虚拟机架构类型

如你所见，虚拟机有两种类型。

- `裸机型虚拟机监控程序`：这种类型直接运行在现有的宿主系统（服务器）上并访问其硬件。裸机型运行在服务器上，比类型 2 虚拟机监控程序更高效、更快速，主要由公司使用，并且有不同的解决方案，例如`VMware ESXi`或`KVM`。
- `托管型虚拟机监控程序`：如果你有一台笔记本电脑，需要使用另一个操作系统，你很可能会安装一个解决方案，例如 VM Player 或 Virtual Box，它们允许你进行所需的测试或使用另一个操作系统。

另一方面，所有容器都对宿主操作系统中运行的同一个内核进行系统调用。只有这个内核在主机中央处理单元（CPU）上执行 x86 指令。与虚拟机的情况不同，中央处理单元无需执行任何虚拟化；参见图 9-7。

如果你的硬件资源有限，你可能只能使用虚拟机来隔离少数关键活动。当需要在单个主机上隔离许多进程时，对性能影响很小的容器是更优越的选择。

![](img/527969_1_En_9_Fig7_HTML.jpg)

容器架构图描绘了三个包含应用和 bin 或 libs 部分的容器的位置。堆叠的三个元素是容器引擎、Docker、操作系统和基础设施。

**图 9-7** 容器架构

在比较了单体架构和微服务架构之后，你现在应该意识到，微服务架构是最能结合敏捷性和 DevOps 的架构。

### Docker

`Kubernetes` 是一种软件解决方案，允许你快速、直接地在它之上部署和管理容器化应用程序。它利用容器的能力来运行各种应用程序，无需了解这些应用程序的任何技术特性，也无需在每个主机上手动安装它们；它还消除了手动部署这些应用程序的需要。

最著名的容器工具之一是`Docker`；`Docker`允许你管理容器，这些容器实际上是运行 Linux 的独立命名空间。`Docker`负责提供一个用户友好的应用程序编程接口（API）来管理容器。容器类似于运行在 Linux 内核之上（而非虚拟机监控程序级别）的微型虚拟机。

得益于容器提供的隔离，你可以自由运行无限数量的容器，每个容器都可以执行用不同语言编写的程序，而不会相互干扰。迁移微服务的过程被简化到只需停止一个已在运行的容器，并在另一台计算机上从相同的镜像启动一个新容器。

`Docker`与微服务的集成带来了以下三个主要好处：

- 它减轻了宿主机的负载。
- 宿主机系统实现同步，众多微服务之间无冲突。
- 将微服务与宿主机系统解耦。

`Docker`是一个围绕容器构建的生态系统。其网络管理和容器间通信能力尤其适合我们之前讨论的微服务架构的特点。

云计算和`Docker`为托管你的微服务提供了一个强大的平台。你可以通过云访问所需数量的计算机。安装`Docker`后，你可以使用每台机器运行多个容器化的微服务。

使用`Docker`，你可以控制容器，这些容器只是独立的 Linux 命名空间。`Docker`旨在提供一个易于使用的界面来管理容器，这些容器本质上是在 Linux 内核（而非虚拟机监控程序）之上运行的轻量级虚拟机。因此，你可以通过在你的 Linux 系统之上安装`Docker`，为你的宿主机增加另一层虚拟化。

为了避免给本用于执行`Docker`的宿主机带来不必要的负担，你的微服务将被部署在这一层之上。得益于容器提供的隔离，你可以自由运行无限数量的容器，每个容器都可以执行用不同语言编写的程序，而不会相互干扰。迁移微服务的过程被简化到只需停止一个已在运行的容器，并在另一台计算机上从相同的镜像启动一个新容器。

`Docker`与微服务的使用有三个显著优势。

- 它减轻了宿主机的负载。
- 宿主机系统实现同步，众多微服务之间无冲突。
- 它将微服务与宿主机系统解耦。

`Docker`也与 DevOps 方法兼容。在发布到生产环境之前，先在本地构建并部署一个`Docker`容器，你可以确信你在应用程序最终将运行的环境中工作。

`Docker`通常被用来指代驱动容器化的底层技术。同时，在讨论`Docker`这项技术时，至少有三个注意事项需要牢记。

- 运行时
- 守护进程
- 编排器

图 9-8 展示了 Docker 的三层架构。

![](img/527969_1_En_9_Fig8_HTML.jpg)



#### Docker 架构

Docker 架构图包含三个部分：编排器（orchestrator）、守护进程（daemon）和运行时（runtime）。编排器包含 `swarm`。守护进程部分包含远程 API、镜像、网络和卷。运行时部分包含 `containerd`（高级）和 `runc`（低级）。

**图 9-8** Docker 架构

运行时是操作的最低层级，负责启动和终止容器进程（包括构建所有操作系统结构，如命名空间和 cgroups）。Docker 采用多层运行时结构，高级运行时与低级运行时相互通信。

`runc` 是开放容器倡议（OCI）运行时规范的参考实现。Docker 节点为每个容器运行 `runc` 实例。

`containerd` 是上层运行时的名称。与 `runc` 相比，`containerd` 功能更丰富。它处理从获取镜像到设置网络连接以及运行底层 `runc` 实例的整个容器生命周期。

Docker 守护进程（`dockerd`）是位于 `containerd` 之上的更高级进程，负责处理更复杂的任务，如提供 Docker 远程 API、管理镜像、管理卷、管理网络等。

#### Docker 安装

Docker 可以在多种环境中安装。支持多种操作系统，包括 Windows、macOS 和 Linux。可以在云、本地或笔记本电脑上安装。还有程序化安装、基于向导的安装和手动安装。您可以在多种环境中设置 Docker。

Docker 安装很简单。假设您使用 Ubuntu，步骤如下。

要使用仅能通过 HTTPS 访问的仓库，需要更新 `apt` 包索引并安装所需软件包。

```
sudo apt-get update
sudo apt-get install \
ca-certificates \
curl \
gnupg \
lsb-release
```

接下来，您需要添加 GPG 密钥（它使数据能够在各方之间安全传输，并可用于确认消息来自可信来源）。

```
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

要添加仓库，请使用以下命令：

```
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

接下来，安装 Docker 引擎、`containerd` 和 Docker Compose。

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

通过执行 `hello-world` 镜像，可以确保 Docker 引擎安装正确。

```
sudo docker run hello-world
```

如果您完全不想安装，仍然可以使用 [`https://labs.play-with-docker.com/`](https://labs.play-with-docker.com/)，这是一个允许您试用 Docker 的网站。

#### 镜像

Docker 镜像可以是包含完整操作系统文件系统、程序及其所有必要依赖的对象，类似于运维人员使用的虚拟机模板。虚拟机模板等同于已关闭的虚拟机。用 Docker 的术语来说，镜像就是一个休眠的容器。作为程序员，您可以将镜像比作一个类型。

或者，您可以这样说：Docker 镜像是一个预打包的包，包含启动应用程序所需的软件和数据。它包含操作系统、应用程序代码和所有依赖项。您需要一台安装了 Docker 的计算机以及您要执行的应用程序的镜像。

Docker 镜像可以通过从镜像仓库下载来获取。Docker Hub 是最流行的注册中心，但也存在其他注册中心。镜像被拉取到本地 Docker 主机，可用于启动容器。

信息层相互叠加形成单个镜像。镜像包含一个最小的操作系统（OS）、所有应用程序文件及其依赖项。容器设计为快速且轻量，因此其中的镜像通常很小（Microsoft 镜像往往很大）。

在 Docker 主机的终端中输入 `docker image ls` 可以查看可用的 Docker 镜像。

```
$ docker image ls
REPOSITORY    TAG        IMAGE ID     CREATED     SIZE
```

如果您从新安装的 Docker 主机或使用 Play With Docker（两者都没有任何镜像）开始工作，您将看到上述输出。

*拉取* 指的是将镜像传输到您的 Docker 主机。如果要保持 Linux 最新，请使用 `ubuntu:latest` 镜像。

```
$ docker image pull ubuntu:latest
latest: Pulling from library/ubuntu
50aff78429b1: Pull complete
f6d82e297bce: Pull complete
275abb2c8a6f: Pull complete
9f15a39356d6: Pull complete
fc0342a94c89: Pull complete
```

要查看新下载的镜像，再次执行 `docker image ls` 命令。

```
$ docker images
REPOSITORY      TAG      IMAGE ID       CREATED       SIZE
ubuntu          latest   2d33efk222    3 hours ago      76.9MB
```

提供仓库的名称和镜像的标签，用冒号（`:`）分隔，就足以引用官方仓库中的镜像。`docker image pull` 在从官方仓库使用镜像时遵循此模式。

```
$ docker image pull <repository>:<tag>
```

##### 镜像命令

以下是一些 Docker 命令：

*   `docker image pull` 命令用于获取文件。要获取镜像，我们搜索外部注册中心的镜像存档。
*   `docker image ls` 返回本地 Docker 主机上当前所有可用镜像的列表。
*   `docker manifest inspect` 显示托管在 Docker Hub 上任何镜像的完整清单。
*   `docker image rm` 用于删除镜像。
*   `docker buildx` 是 Docker 命令行界面的附加组件，使 CLI 能够同时处理多种架构。



#### 容器

在运行时，镜像包含在容器中。类似于虚拟机可以从虚拟机模板启动，容器可以从单个镜像创建。

容器比虚拟机（VM）更高效、更轻量，因为与虚拟机不同，容器不需要运行自己的操作系统（OS），而是共享宿主机的操作系统和内核。常用的容器镜像为特定用例提供了必要的软件和依赖项。

图 9-9 展示了镜像以及它如何负责运行一个或两个容器。

![](img/527969_1_En_9_Fig9_HTML.jpg)

该图描绘了将镜像拆分为两个容器的过程。

**图 9-9** 镜像与容器

`docker container run` 命令是最直接的容器启动方式。该命令有多个选项，但最简单的形式如下：

```docker container run --name [container_name] [docker_image]
```

Docker 支持交互式容器运行。这也意味着你可以在执行时，在容器内部提供命令。如果以交互方式使用，你可以在运行的容器中获取命令提示符。以下命令可以实现这一点：

```docker container run -it [docker_image] /bin/bash
```

以下是不同的容器命令及其功能列表：

- `docker container run` 是创建新容器的命令。它可以简单到仅输入一个镜像和一条命令。镜像用于创建容器，而命令则指定在容器内启动的软件。

- `Ctrl+PQ` 命令会断开你的 shell 与容器终端的连接，同时保持容器运行。

- `docker container ls` 列举所有当前正在运行的容器。使用 `-a` 选项还会显示已停止（Exited）状态的容器。

- `docker container exec` 将新进程部署到已激活的容器中。它有助于将你的 Docker 主机 shell 扩展到容器的内部终端。

- `docker container inspect` 将显示容器和 Docker 的配置信息。

- `docker container stop` 将停止当前正在运行的容器。

- `docker container start` 将重新启动之前已停止（退出）的容器。使用 `docker container start` 时，你可以通过名称或 ID 指定容器。

#### Dockerfile

要使任何应用程序能够在 Docker 或容器中运行，你需要一个 Dockerfile。你可以将其定义为一个文本文件，其中包含指示 Docker 引擎如何构建此镜像的指令。

Docker 在读取 Dockerfile 中的指令后，可以自动构建镜像包。Dockerfile 是一个包含命令行构建镜像指令的文本文件。Dockerfile 的指令如表 9-2 所述。

**表 9-2** Dockerfile 指令

| Dockerfile 指令 | 用途 |
| --- | --- |
| `ADD` | 将 `src`（可以是本地文件、目录或 URL）的内容以及任何附加文件或外部文件 URL 添加到镜像的文件系统的 `dest` 位置。 |
| `COPY` | 将 `src` 的内容添加到镜像文件系统的指定目标位置。 |
| `ENV` | 设置环境变量。 |
| `EXPOSE` | 向 Docker 指示容器在运行时监听指定的网络端口。 |
| `FROM` | `required`（必需）必须是 Dockerfile 中第一个非注释指令。可以在单个 Dockerfile 中多次重复使用以生成多个不同的镜像。发出新的 `FROM` 命令时，记住上次提交输出的最后一个镜像 ID。 |
| `LABEL` | 向镜像添加元数据。 |
| `STOPSIGNAL` | 配置用于终止容器的系统调用信号。该信号可以是无符号整数（例如 9，对应内核系统调用表中的条目），也可以是信号名称（例如 `SIGKILL`），格式为 `SIGNAME`。 |
| `USER` | 设置运行镜像及 Dockerfile 中其后跟随的 `RUN`、`CMD` 或 `ENTRYPOINT` 命令时要使用的用户 ID。 |
| `VOLUME` | 使您提供的挂载点在文件系统上可见，并指示它可以存储从宿主机或其他容器挂载的卷。 |
| `WORKDIR` | 将其后指定的目录设置为后续 `RUN`、`CMD`、`ENTRYPOINT`、`COPY` 和 `ADD` 命令的当前工作目录，其作用类似于 Linux 中的 `cd` 命令。 |
| `ONBUILD` | 向镜像中添加一个触发指令，当该镜像被用作另一个构建的起始点时将运行该指令。该触发将作为下游构建的一部分运行，就像它被放置在该构建的 Dockerfile 的 `FROM` 指令之后一样。 |
| `RUN` | 命令的 shell 形式在 shell 中执行，通常在 Linux 上是 `/bin/sh -c`，在 Windows 上是 `cmd /S /C`。 |
| `CMD` | `CMD` 的主要功能是为运行的容器指定默认值。如果默认情况下未包含可执行文件，则还必须指定 `ENTRYPOINT` 指令。一个 Dockerfile 只能有一个 `CMD` 指令。如果列出多个 `CMD`，则只有最后一个会生效。 |
| `ENTRYPOINT` | 允许将容器设置为可执行文件。它不能使用 `CMD` 或通过 shell 形式运行命令行参数。但是，`ENTRYPOINT` 将在 shell 中启动。此操作会阻止可执行文件成为 PID 1 并接收 UNIX 信号。要解决此缺点，请在命令前加上 `exec`。 |
| `HEALTHCHECK` | 提供 Docker 运行以检查容器是否正常工作的指令。 |
| `SHELL` | 允许您使用其他 shell，例如 `csh`、`zsh` 或 PowerShell。 |
| `MAINTAINER` | 作为 `LABEL` 使用的 Dockerfile 的创建者。 |

没有什么比查看示例更能理解技术内容了；在下一节中，一个简单的应用程序将使用 Nginx 打印“hello world”。

我们首先需要一个像下面这样的 Dockerfile，以便它能告诉 Docker 引擎该做什么。但在处理 Dockerfile 之前，我们需要确保所有文件都位于一个目录下。图 9-10 显示了文件夹结构。

![](img/527969_1_En_9_Fig10_HTML.jpg)



##### 文件夹结构的四行代码

这四行代码分别是：`Dockerfile`、`index.html`、`nginx.conf`和`simple-bash.sh`。

**图 9-10** 文件夹结构

如前所述，`Dockerfile`将是一组指令，用于告知 Docker 引擎要执行的操作。

**Dockerfile**

```dockerfile
FROM ubuntu
##### Install Nginx
##### Update the repository
RUN apt-get update
##### Install necessary tools
RUN apt-get install -y vim wget dialog net-tools
RUN apt-get install -y nginx
##### Remove the default Nginx configuration file
RUN rm -v /etc/nginx/nginx.conf
##### Copy a configuration file from the current directory
ADD nginx.conf /etc/nginx/
# Add a the HELLO WORLD index file
ADD index.html /www/data/
RUN echo "daemon off;" >> /etc/nginx/nginx.conf
COPY simple-bash.sh /simple-bash.sh
RUN chmod +x /simple-bash.sh
EXPOSE 80
ENTRYPOINT ["/simple-bash.sh"]
CMD ["nginx"]
```

`index.html`文件包含一个 HTML 标签，该标签只会打印我们需要的内容。

```html
DOCKER
HELLO DOCKER WORLD.
```

对于下一个文件，由于我们将设置自定义页面并且需要将其暴露，因此我们需要将 Nginx 用作 Web 服务器，但默认配置将无法正常工作，因为我们需要打印前一条消息。

```nginx
worker_processes 1;
events { worker_connections 1024; }
http {
access_log /dev/stdout;
sendfile on;
access_log /dev/stdout;
error_log /etc/nginx/logs/nginx-error.log;
server {
root /www/data;
listen 80;
location / {
}
}
}
```

这是一个简单的 bash 脚本，它将替换 Docker 主机名并在 Docker 内部执行该文件。

```bash
#!/bin/sh
##### Replace the hostname in the container
sed -i.bak ‘s/HOSTNAME/'"$HOSTNAME"‘/g' /www/data/index.html
##### Startup the cmd
exec "$@"
```

我们已经准备好通过在文件夹中运行以下命令来构建镜像：

```bash
docker build -t helloworld:1.0 .
```

图 9-11 显示了输出结果。

![](img/527969_1_En_9_Fig11_HTML.jpg)

一段 Docker 构建输出的代码行片段，包含有关镜像的详细信息，例如镜像 ID、大小以及构建过程中遇到的任何警告或错误。

**图 9-11** Docker 构建输出

现在等待大约两分钟后，镜像将构建完成，如果你运行它，你的屏幕将如图 9-12 所示。

![](img/527969_1_En_9_Fig12_HTML.jpg)

一段代码行片段，包含仓库、标签、镜像 ID、创建时间和镜像大小的信息。

**图 9-12** Docker 镜像命令输出

```bash
docker images
```

现在，让我们通过运行以下命令从此镜像运行容器：

```bash
docker run -d -p 9090:80 --name aws-book helloworld:1.0
```

上一条命令的输出应该是一个生成的哈希值，如下所示：

```
03063e592fac9a8eefeb413ea6e9a5557473aef69e6de623f3d876895e5ae668
```

参见图 9-13。

![](img/527969_1_En_9_Fig13_HTML.png)

一张网页首页的屏幕截图，中央显示一些文字。文字内容为：Hello。

**图 9-13** 我们的网站在 Docker 中运行

我们介绍了 Docker 的基础知识，现在了解了它的工作原理，但 Amazon AWS 呢？如果我想在 AWS 内运行 Docker，需要做什么？下一节将介绍这些内容。

当你删除一个容器时，其关联的卷也将被删除。

```bash
docker rm -vf $(docker ps -aq)
```

删除所有镜像：

```bash
docker rmi -f $(docker images -aq)
```

或者你也可以使用`docker cleanup`命令来消除孤立的镜像并关闭已关闭的容器。

```bash
docker system prune -a --volumes
```

如果你正在寻找一种简单的方法来部署、管理和扩展容器化应用程序，Amazon Elastic Container Service 就是你的不二之选。

## Amazon Elastic Container Service

Amazon Elastic Container Service（Amazon ECS）是一个完全托管的容器编排服务，默认包含 AWS 配置和运维最佳实践。因此，你无需担心控制平面、节点或扩展问题。它与 AWS 和第三方工具（如 Docker 和 Amazon Elastic Container Registry）协同工作。在讨论这些服务之前，你需要知道，作为 DevOps 工程师，你可以创建自己的 EC2 实例并在其上运行 Docker。

在 EC2 上运行 Docker 与创建 EC2（在第 3 章和第 4 章中讨论）并在 EC2 实例中安装 Docker 并无不同。只需按照 Docker 安装步骤操作即可，这引出了下一个问题：为什么需要使用 ECS？ECS 具有许多可用的功能，例如其最突出的功能之一：通过 AWS Fargate 实现可选的服务器管理。使用 AWS Fargate，无需进行服务器管理、容量规划或安全的容器工作负载隔离。你的工作负载的基础设施管理需求由 Fargate 负责处理。

通过规划，你可以根据资源、隔离策略和可用性保证方面的需求，将容器分布到集群中。ECS Anywhere 现在支持在其基础设施之外运行实例。如果你使用 ECS Anywhere，你可以从与云端使用的相同 Amazon ECS 控制台和 AWS CLI 本地管理容器化工作负载，或者也可以使用 Amazon 的 EC2 云服务。你可以通过 AWS CLI 或 Amazon Elastic Compute Cloud 控制台来管理 EC2 实例。

ECS 的另一个功能是与 AWS Identity and Access Management Integration（IAM）的集成。可以在更精细的级别设置容器的权限。因此，你的应用程序开发可以在完全保密的情况下进行。

也就是说，你可以使用与 Amazon Web Services 预期相同的高安全性和法规合规性标准来部署容器。

如果你正在寻找使用 ECS 管理容器的方法，以下有两个示例：

*   Fargate 启动类型是一种无服务器、按需付费的服务。容器消除了管理服务器硬件和软件的需求，适用于必须优化最小开销以及少量工作人员间歇性处理大量工作的大型任务。

*   使用 EC2 启动类型在你的集群中设置和部署 EC2 实例，这些实例将在其中运行容器。这适用于需要优化成本的大量工作，或者如果你的应用程序需要访问长期存储。

你需要了解 ECS 的组件，我们将在下一节中介绍。



### ECS 组件

作为 DevOps 工程师，你需要了解 ECS 的不同组件，才能知晓该服务的工作原理；第一个主要组件称为*集群*。

Amazon Elastic Compute Cloud (`ECS`) 集群是相关任务或服务的集合。应用程序可以使用集群进行分区。它将这些应用程序分隔开，使它们不共享相同的底层系统。当你使用 `Fargate` 运行任务时，它也会管理你集群中的资源。

在将应用程序组件部署到 Amazon ECS 之前，需要将其设置为在容器中运行。

容器存储了应用程序运行所需的所有组件，包括所有必要的代码、运行时、系统工具和库。镜像被用作构建容器的空白、可读模板。

因此，你可以将镜像和容器视为 `ECS` 的组件类型；大多数情况下，使用 `Dockerfile` 来构建镜像。容器的内容在一个名为 `Dockerfile` 的纯文本文件中描述；镜像创建后，会被添加到一个注册表中，随时可以从中检索。

下一个组件是任务定义，它是一个详细描述组成应用程序的容器的文本文件。该文件是一个 JSON 文档。使用此术语最多可以描述 10 个存储单元。任务描述就像你提交的计划。它列出了应用程序的所有细节。它可以定义给定任务的各个方面，例如操作系统参数和要使用的容器；你的任务定义选项将根据你的应用程序需求而变化。

没有必要将应用程序的所有组件标准化到单个任务定义上。事实上，我们建议将你的应用程序分布在几个不同的任务定义上。为此，你可以将相关的容器合并到新的任务定义中，每个定义代表整体的一部分。

集群中的另一个 ECS 组件是任务。任务是任务定义的具体实现。在 Amazon Elastic Compute Cloud 中，你可以通过定义单个任务来控制应用程序在集群上运行的实例数量。可以执行独立的任务，也可以执行集成到服务中的任务。

Amazon Elastic Compute Cloud (`ECS`) 允许你根据需要启动和管理任意数量的 Amazon ECS 集群来处理工作负载。如果正在运行的任务失败或终止，`Amazon ECS service` 调度程序将根据你的任务定义启动一个新实例。它作为替代品执行此操作，将服务的工作负载保持在你设定的水平。

最后，我们需要一个容器代理，它使用 Amazon Elastic Container Service (`ECS`)，该代理在集群中的每个容器实例上运行。借助代理的帮助，Amazon ECS 会接收有关你的容器正在使用的任务和资源的更新。

图 9-14 显示了前面讨论过的 ECS 组件架构。

![](img/527969_1_En_9_Fig14_HTML.jpg)

ECS 组件架构图。三行服务 A、B 和 C 有两个 ECS 代理。每个代理有两个容器。

图 9-14

ECS 组件架构

### 通过控制台创建 ECS 集群

在本节中，我们将使用控制台创建一个 ECS 集群，并使用 `Terraform` 创建一个 ECS 集群。通过控制台集群创建向导，可以通过生成 AWS `CloudFormation` 堆栈来快速轻松地创建 Amazon Elastic Container Service (`ECS`) 集群资源。

Amazon AWS 提供了一个快速的 `CloudFormation` 模板，允许你使用此 GitHub 仓库 `https://github.com/aws-samples/ecs-refarch-cloudformation` 将 ECS 启动到你的账户。

你可以根据需要对 `CloudFormation` 模板进行更改，并根据区域，像此仓库中 README 文件提到的那样，单击“启动堆栈”。在控制台中，搜索 `ECS`，你将重定向到 ECS 欢迎屏幕，如图 9-15 所示；转到 `https://console.aws.amazon.com/ecs/` 以访问 Amazon ECS 管理界面。

![](img/527969_1_En_9_Fig15_HTML.png)

ECS 欢迎屏幕截图，包含徽标、系统名称和系统信息，提供了一些访问系统的选项。

图 9-15

ECS 欢迎屏幕

在侧边栏菜单中选择 `Clusters`，然后创建一个集群，如图 9-16 所示。

![](img/527969_1_En_9_Fig16_HTML.jpg)

ECS 集群窗口截图。窗口有一个搜索框和一个“创建集群”按钮。

图 9-16

创建 ECS 集群

你可以在“配置集群”页面上为你的集群命名，赋予其唯一标识。可以接受大写和小写字母、数字、连字符和下划线（总共最多 255 个字符）；你的集群的虚拟私有云设置可以在“`Networking`”下找到。参见图 9-17。

![](img/527969_1_En_9_Fig17_HTML.jpg)

ECS 集群配置窗口截图。集群名称设置为 `ecs-test`。在“`Networking`”选项卡下提供了有关 VPC 和子网的信息。

图 9-17

ECS 创建集群

如前所述，下一节将允许你选择启动 ECS 的方法；参见图 9-18。

![](img/527969_1_En_9_Fig18_HTML.jpg)

ECS 集群配置窗口截图。基础设施下拉菜单打开时有三个复选框。`AWS Fargate` 框被选中，`Amazon EC2` 和 `external instances using ECS Anywhere` 框未被选中。

图 9-18

ECS 启动方法

单击“`On`”以启用 ECS 实例的 `CloudWatch`，参见图 9-19。

`CloudWatch` 会自动收集许多资源指标，包括 CPU、内存、磁盘和网络使用情况。

你可以使用 `Container Insights` 提供的诊断数据快速定位任何问题的根源并实施解决方案。`Container Insights` 收集的指标也可用作 `CloudWatch` 警报的基础。

![](img/527969_1_En_9_Fig19_HTML.jpg)

监控窗口截图。“`Use container insights`”选项卡被选中。

图 9-19

启用 `CloudWatch` 选项

集群配置完成后，你会在集群下看到它；参见图 9-20。

![](img/527969_1_En_9_Fig20_HTML.jpg)

ECS 集群窗口截图。窗口有一个搜索框和一个“创建集群”按钮。一个表格列出了“集群”、“服务”、“任务”、“已注册的容器实例”、“`CloudWatch` 监控”和“容量提供策略”标题下的值。

图 9-20

创建完成，ECS 测试


好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


使用 Amazon Elastic Container Service 时，需要为 Docker 容器定义任务定义。一个任务定义中可以定义多个容器。您使用的启动类型决定了需要设置哪些参数。

为此，请在左侧面板中，点击“任务定义”；您有两个选择：通过控制台创建，或提供 JSON。

![](img/527969_1_En_9_Figa_HTML.jpg)

任务定义窗口的截图。该窗口包含一个搜索框和两个可选项。这两个选项分别是“创建新任务定义”和“使用 JSON 创建新任务定义”。

如果您通过 JSON 提供，它应该类似以下文件：

```
{
"executionRoleArn": "$TASK_EXECUTION_ROLE_ARN",
"taskRoleArn": "$TASK_EXECUTION_ROLE_ARN",
"containerDefinitions": [
{
"logConfiguration": {
"logDriver": "awslogs",
"secretOptions": [],
"options": {
"awslogs-group": "$LOG_GROUP",
"awslogs-region": "$AWS_DEFAULT_REGION",
"awslogs-stream-prefix": "awslogs-tripmgmtdemo-ecstask"
}
},
"entryPoint": [],
"portMappings": [
{
"hostPort": 8080,
"protocol": "tcp",
"containerPort": 8080
}
],
"environment": [
{
"name": "JAVA_OPTS",
"value": "-Djava.net.preferIPv4Stack=true -Djava.net.preferIPv4Addresses"
},
{
"name": "JHIPSTER_SLEEP",
"value": "0"
},
{
"name": "SPRING_DATASOURCE_URL",
"value": "jdbc:mysql://$AURORA_MYSQL_RDS_URL:3306/tripmgmt?useUnicode=true&characterEncoding=utf8&useSSL=false&useLegacyDatetimeCode=false&serverTimezone=UTC"
},
{
"name": "SPRING_DATASOURCE_USERNAME",
"value": "$DB_USERNAME"
},
{
"name": "SPRING_DATASOURCE_PASSWORD",
"value": "$DB_PASSWORD"
},
{
"name": "SPRING_PROFILES_ACTIVE",
"value": "prod,swagger"
}
],
"image": "$ECR_LATEST_IMAGE_URL",
"essential": true,
"name": "cntr-img-tripmgmt"
}
],
"requiresCompatibilities": [
"EC2"
],
"networkMode": "awsvpc",
"family": "task-tripmgmt-demo",
"cpu": "2048",
"memory": "4096"
}
```

我们必须确保我们的镜像已上传到 Elastic Container Registry (ECR) 或您喜欢的任何其他选项中。

如果您不想创建，请转到 [`https://gallery.ecr.aws/`](https://gallery.ecr.aws/)。

之后，您会获得一个链接；请参见图 9-21。

![](img/527969_1_En_9_Fig21_HTML.png)

一个显示 bitnami 斜杠 WordPress 信息的 WordPress 网站截图。一个覆盖屏幕上的超链接显示为“public dot e c r dot a w s slash bitnami slash wordpress colon 6”。

**图 9-21** AWS ECR 仓库，WordPress 镜像

您可能有一个不同的镜像和作为容器部署的应用程序，因此请随意选择您想要在 ECS 中运行的内容；请参见图 9-22。

![](img/527969_1_En_9_Fig22_HTML.png)

ECR 公共仓库主页面截图。该页面列出了仓库中存储的所有镜像以及每个镜像的基本信息，包括其名称、描述、大小和最后修改日期。

**图 9-22** ECR 公共仓库主页面

如果您在没有 JSON 的情况下创建任务定义，您将会看到如图 9-23 所示的界面；镜像 URL 将是图 9-21 中复制的 URL。

您必须插入容器的名称、端口和协议。

![](img/527969_1_En_9_Fig23_HTML.jpg)

任务定义配置窗口的截图。任务定义系列设置为“ecs-id-task”。下部区域包含“container-1”的详细信息。

**图 9-23** 不使用 JSON 的任务定义选项设置

点击“下一步”，您需要根据本章前面提到的用例，配置是使用 Fargate 还是 EC2 来管理 ECS。图 9-24 显示了分配给此任务定义的资源。

![](img/527969_1_En_9_Fig24_HTML.jpg)

环境窗口的截图。已选择 AWS Fargate 选项。提供了关于操作系统架构、任务大小、任务角色和任务执行角色的信息框。

**图 9-24** 配置环境、存储、监控和标签

点击“下一步”，并在点击“创建”之前检查设置；请参见图 9-25。

![](img/527969_1_En_9_Fig25_HTML.jpg)

任务定义配置窗口的截图。任务定义系列设置为“ecs-id-task”。下部区域包含“container-1”的详细信息。

**图 9-25** 检查并创建界面

一旦任务定义创建完成，您应该在左侧面板的任务定义下看到它；请参见图 9-26。

![](img/527969_1_En_9_Fig26_HTML.jpg)

任务定义配置窗口的截图。一个覆盖窗口显示“ecs-id-test”上的活动状态。

**图 9-26** 任务定义创建成功

Amazon ECS 允许您在 Amazon ECS 集群中同时运行和维护指定数量的任务定义实例。您可以通过点击任务定义本身来创建一个，如图 9-27 所示。

![](img/527969_1_En_9_Fig27_HTML.jpg)

任务定义配置窗口的截图。该窗口提供了“ecs-id-test:1”的概览。显示了 ARN、状态、任务角色、任务执行角色、创建时间等详细信息。

**图 9-27** 创建 ECS 服务

一旦您点击“创建服务”，您将被重定向到下一个界面，您必须使用第一部分所需的选项来配置服务，该部分是需要分配的集群，如图 9-28 所示。

![](img/527969_1_En_9_Fig28_HTML.jpg)

环境窗口的截图。现有集群设置为“ecs-test”。在“容量提供策略”选项下，选择了“使用自定义”选项卡。

**图 9-28** 服务配置，集群

在同一个界面上，您可以选择需要的副本数量以及用于向外部或内部暴露 ECS 的负载均衡器，如图 9-29 所示。

![](img/527969_1_En_9_Fig29_HTML.jpg)

部署配置窗口的截图。在“应用程序类型”选项下，选择了“服务”选项卡。服务名称设置为“ecs-service-cluster”，服务类型设置为“副本”。

**图 9-29** 服务配置，副本数量

此外，您还需要配置负载均衡器、您需要的类型、负载均衡器的健康检查、端口和目标组；请参见图 9-30。

![](img/527969_1_En_9_Fig30_HTML.jpg)

服务配置窗口的截图。已选择“创建新的负载均衡器”。窗口中提供了关于负载均衡器名称、要负载均衡的容器、监听器、端口、协议、目标组的信息。

**图 9-30** 服务配置，负载均衡器

一旦您点击“创建”，服务将开始部署，负载均衡器也将被部署；请参见图 9-31。

![](img/527969_1_En_9_Fig31_HTML.jpg)

服务配置窗口的截图。一个表格列出了服务名称、状态、ARN、服务、部署和任务、上次部署以及任务部署的数据。

**图 9-31** 正在部署中的服务

如果您转到 EC2 下的“负载均衡器”部分，您将会在那里看到负载均衡器，如图 9-32 所示。

![](img/527969_1_En_9_Fig32_HTML.jpg)



服务配置窗口的屏幕截图。表格列出了名称、DNS 名称、状态、VPC ID、可用区、类型和创建日期的数据。

**图 9-32**

负载均衡器已创建

复制负载均衡器 DNS 名称，并在浏览器中打开一个新标签页，粘贴该 DNS 名称，WordPress 将打开。

以上是通过控制台创建 ECS 的步骤。下一节将展示如何使用 IaC（基础设施即代码）以及 Terraform 来完成 ECS 的创建。

### 通过 Terraform 创建 ECS 集群

Terraform 是最强大的 IaC 工具之一，作为 DevOps 工程师，您可能每天都需要审查或编写 Terraform 代码。本节将解释如何使用 Terraform 创建 ECS 实例；文件夹结构应如图 9-33 所示。

![](img/527969_1_En_9_Fig33_HTML.jpg)

一段描述 ECS Terraform 文件夹结构的代码行。这些行包括：`main.tf`、`outputs.tf`、`providers.tf`、`terraform.tfvars`、`variables.tf`和`vpc.tf`。

**图 9-33**

ECS Terraform 文件夹结构

Terraform 代码将能够创建新的 VPC、ECS 集群、任务定义以及将配置负载均衡器和目标组的服务。

让我们开始。

在项目的根文件夹中，对以下文件进行修改。

#### `main.tf`

此文件中的数据可用于构建 AWS Elastic Container Service 集群。

```hcl
##### Create ECS cluster
resource "aws_ecs_cluster" "cluster" {
name = "ecs-cluster"
}
resource "aws_ecs_cluster_capacity_providers" "cluster" {
cluster_name          = aws_ecs_cluster.cluster.name
capacity_providers    = ["FARGATE"]
default_capacity_provider_strategy {
base                = 1
weight              = 100
capacity_provider   = "FARGATE"
}
}
##### ECS Service
resource "aws_ecs_service" "ecs_service" {
name              = "ecs-service"
cluster           = aws_ecs_cluster.cluster.id
task_definition   = aws_ecs_task_definition.ecs_task.arn
launch_type       = "FARGATE"
desired_count     = 1
network_configuration {
subnets = [aws_subnet.private_east_a.id, aws_subnet.private_east_b.id]
}
}
##### Tasks definitions
resource "aws_ecs_task_definition" "ecs_task" {
family                     = "service"
network_mode               = "awsvpc"
requires_compatibilities   = ["FARGATE", "EC2"]
cpu                        = 512
memory                     = 2048
container_definitions      = <<DEFINITION
[
{
"name"                 : "centos",
"image"                : "centos:7",
"cpu"                  : 512,
"memory"               : 2048,
"essential"            : true,
"portMappings" : [
{
"containerPort"    : 80,
"hostPort"         : 80
}
]
}
]
DEFINITION
}
```

#### `variables.tf`

该文件将包含一个将在代码中使用的变量。

```hcl
variable "region" {
description   = "region to use for AWS resources"
type          = string
default       = "us-east-1"
}
variable "region_a" {
description   = "The region the environment is going to be installed into"
type          = string
default       = "us-east-1a"
}
variable "region_b" {
description   = "The region the environment is going to be installed into"
type          = string
default       = "us-east-1b"
}
variable "cidr" {
description   = "CIDR range for created VPC"
type          = string
default       = "10.0.0.0/16"
}
variable "private_cidr_a" {
description   = "CIDR range for created VPC"
type          = string
default       = "10.0.1.0/24"
}
variable "private_cidr_b" {
description   = "CIDR range for created VPC"
type          = string
default       = "10.0.2.0/24"
}
variable "access_key" {
type          = string
sensitive     = true
}
variable "secret_access_key" {
type          = string
sensitive     = true
}
```

#### `vpc.tf`

将创建一个虚拟私有网络（如子网、互联网网关和 NAT 网关）来组建网络。

```hcl
##### Create VPC for ECS
resource "aws_vpc" "vpc_ecs" {
cidr_block   = var.cidr
tags = {
Name  = "Project ECS"
}
}
##### Create Private subnets for ECS
resource "aws_subnet" "private_east_a" {
vpc_id              = aws_vpc.vpc_ecs.id
cidr_block          = var.private_cidr_a
availability_zone   = var.region_a
tags = {
Name  = "You can set tags here"
}
}
resource "aws_subnet" "private_east_b" {
vpc_id              = aws_vpc.vpc_ecs.id
cidr_block          = var.private_cidr_b
availability_zone   = var.region_a
tags = {
Name  = "You can set tags here"
}
}
```

#### `Provider.tf`

这里我们将定义 Terraform 版本、Terraform 将使用哪个云提供商以及其版本。

```hcl
terraform {
required_providers {
docker = {
source    = "kreuzwerker/docker"
version   = "~> 2.20.0"
}
aws = {
source    = "hashicorp/aws"
version   = "~> 4.16"
}
}
}
provider "docker" {}
```

使用以下命令运行 Terraform 代码。

```bash
terraform init
```

输出将如图 9-34 所示。

![](img/527969_1_En_9_Fig34_HTML.jpg)

一段`terraform init`输出的代码行，用于初始化包含 Terraform 配置文件的工作目录。此命令为 Terraform 配置文件创建必要的本地数据和配置。

**图 9-34**

`Terraform init`输出

您可以通过运行以下命令来验证配置：

```bash
terraform validate
```

这应该会输出如下内容：

```
Success! The configuration is valid.
```

`output.tf`和`terraform.tfvars`是可选的，但它们能在用户部署代码时提供更高的可见性。例如，`output.tf`将根据我们的配置呈现主要的部署输出；而`terraform.tfvars`则用于在一个文件中设置主要变量。

#### `Output.tf`

以下内容将在部署完成后显示 ECS 集群名称，如前所述，这是一个可选文件。

```hcl
output "aws_ecs_cluster" {
value         = aws_ecs_cluster.cluster.name
description   = "ECS Cluster name"
}
```

#### `Terraform.tfvars`

在此文件中，您可以设置可能因环境而异的主要变量；您可以添加 VPC CIDR 或集群名称。

```
access_key          = 
secret_access_key   = 
```

通常，即使没有这两个文件，代码也能正常运行，不会出现任何问题。

## 总结

在本章中，我们讨论了 DevOps 需要理解的两个最关键概念：微服务和单体应用架构。我们解释了这两种架构的优缺点及其指导原则；之后，我们单独讨论了其中一种（Docker）。

在回顾了 Docker 的核心概念后，我们使用 Docker 部署了一个应用程序，并学习了如何编写 Dockerfile 和 Docker 命令。

然后，我们介绍了亚马逊 AWS 内部的容器服务——ECS，以及该服务的概念；我们学习了部署它的不同方法，可以使用控制台或 IaC/Terraform。

在下一章中，您将继续学习之旅，了解最强大的 DevOps 工具之一——Kubernetes，并学习 EKS 相关知识。

