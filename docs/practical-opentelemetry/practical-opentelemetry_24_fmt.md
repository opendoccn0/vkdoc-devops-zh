# 12. 采纳可观测性

本书的前几章重点介绍了为什么可观测性在现代分布式系统中至关重要，以及 OpenTelemetry 标准如何帮助提供构建模块，以实现理解分布式系统的整体方法，跨信号和服务关联遥测数据，打破传统上这些信号被局限的孤岛。我们探讨的每种信号（链路、指标和日志）都具有特定的特征，使其成为特定用例的更佳信号，但如果孤立使用且缺乏上下文，则会降低其效用。只有当工程团队充分利用所有信号时，可观测性的价值才能完全实现——不仅要据此对服务进行相应的埋点，还要在调试工作流程中利用遥测上下文，以更快地排查回归问题。

### 转变调试工作流程

改变工程团队调试生产服务的方式并非易事。遥测技术传统上为单个应用程序量身定制，主要由其所有者进行检测，他们运用自身对系统的知识，以有意义的方式对其进行描述。这些经验丰富的工程师通常是构建仪表盘、警报和操作手册的人，这些手册可供团队在事件发生时遵循。毫不奇怪，当面对一种新的故障排查工作流程时，典型的反应是质疑其有用性。毕竟，如果它至今有效，为什么要改变呢？正如第 1 章所述，这种假设存在诸多缺陷，尤其是在现代分布式系统中。无论专业水平如何，我们根本无法预测应用程序可能遇到的每一种故障模式。

一个人可能拥有最先进的遥测工具和检测手段，或者拥有大量由可观测性框架自动关联的数据。但如果工程师遵循预先建立的调试工作流程，依赖在一个孤立浏览器窗口中查询日志，并在另一个窗口中观察定制的仪表盘，那么检测和识别回归原因所需的时间（第 1 章中提到的 MTTD 和 MTTK 指标）就不会得到改善。为了改变这一点，我们需要可观测性领域的“倡导者”在整个组织中挑战这些惯例，并且要以证据为基础。

这并不意味着所有既有的知识都过时了。恰恰相反。可观测性可以通过转变调试起点并遵循优化路径来寻找根本原因，从而*增强*这些工作流程。假设一个团队拥有操作手册，指导工程师在检测到 5xx 响应数量升高时采取行动：首先检查 Kubernetes 仪表盘以查看内存利用率是否增加（这可以通过临时扩展部署来解决），然后针对日志后端运行特定查询，以查找调用依赖项时的错误（这可能导致让另一个团队加入事件处理电话来调试他们的服务）。有了正确的数据，可观测性平台可以根据`service.name`等资源属性，自动呈现与那些 5xx 响应相关的内存利用率指标和其他信号中的趋势，或者提供导致这些错误的追踪示例，这进而可能会引向相同的日志。这在图 12-1 中得到了描绘，其中两种调试工作流程得出了相似的结论，一种依赖于上下文、关联和自动分析，另一种依赖于从已知故障模式中获得的经验。只有经验丰富的工程师才能在缺乏上下文传播和自动信号关联的情况下可靠地排查系统问题，除非操作手册中编写的预先建立的步骤不知何故始终正确且保持更新，但这几乎不可能发生。

![](img/536843_1_En_12_Fig1_HTML.png)

传统服务调试的流程图。带有上下文和关联的调试流程图。两者都有关于 5 x x 响应和内存利用率的两张图。得出了相似的结论。

**图 12-1** 调试工作流程中的有效可观测性

> **提示**
>
> 验证任何可观测性解决方案有效性的一种方法是，在零系统知识的情况下调试一次回归。如果得出的结果与服务所有者在相似或更短的时间内得出的结果相同，那便是一个好迹象。

前面的章节详细介绍了可观测性工具包中每种信号的目的。尽管每个部署环境都不同，但在告警和调试方面，它们都有各自的独特优势。总结如下：

*   基于指标的告警和仪表盘（即使遥测平台支持其他信号）往往更可靠，因为它们提供了持续、完整的信号，并且可以构建遥测导出和传输管道来容忍短暂的服务中断。

*   语义约定的使用有助于可观测性系统关联由同一生产者或一组生产者生成的指标和其他信号。这有助于快速识别使用模式、饱和度和错误模式，这些模式可由可观测性平台自动暴露。

*   上下文允许将指标与底层测量的示例联系起来，通过追踪提供对更精细洞察的访问，而追踪又可以链接到日志。这使得调试工作流程能够逐步增加粒度，同时保留事务性上下文的框架，从而减少寻找回归根本原因所需的认知负荷和领域知识。

*   上下文传播将属于同一系统事务的各部分服务的遥测数据连接起来。使用追踪数据作为起点有助于从系统的整体视角进行调试，而不是孤立地看待各个服务。可观测性平台可以利用这些信息来分析和识别依赖项之间以及服务内部的异常。这在事件响应期间会有所帮助，特别是在系统不同部分由不同团队负责的组织中。识别系统的哪一部分导致了回归，不再需要多个团队在事件处理电话中互相推诿。

*   与追踪链接的日志可以通过将使用标准日志记录框架的库中的遗留检测置于上下文中来增强调试能力，并且它们提供了分布式追踪之外进程的关键遥测数据，例如编排、启动、关闭、后台进程等。

当公司建立了事后复盘流程来分析和讨论过去的事件时，它们就处于优化可观测性工作流程并缩短解决时间的绝佳位置。为了使这些讨论有用，需要专注于*学习和改进*，排除责备，并提出优化流程所需的相关问题，而不是针对个人的行为。用阿尔伯特·爱因斯坦的话来说，“失败是成功之母”。

事后复盘分析的一个良好实践是衡量并记录事件生命周期指标。我们在第 1 章中讨论了这些指标，特别是可观测性有助于优化的指标。尽管收集所有提到的指标可能不可能或不高效，但为一些主要指标（如 MTTD 或 MTTRes）设定目标时间，可以促使工程师在此过程中提出一些有意义的问题，包括以下几点：

*   为什么值班工程师没有更早收到警报？

*   服务等级目标（SLO）是否准确代表了服务的可靠性要求？

*   对其他服务有何影响？它们是否得到了通知？

*   工程师如何确定回归是由依赖项引起的，还是仅局限于单个服务？

*   调试此事件使用了哪些信号？

*   是否有其他现有的信号可以提供更快的途径来得出相同的结论？

*   是否缺少本可以增强调试体验的自定义检测手段？

尽管团队中可能有人能够回答这些问题并引导其他成员采用更优的方法，但情况并非总是如此。通常需要外部输入，并且应始终鼓励这样做。一种正式化的方式是通过创建协会或跨组织的人员小组，来分享可观测性方面的知识和最佳实践。在协会会议或其他论坛中讨论事后分析报告，特别是聚焦于如何改进`MTTD`或`MTTR`，对所有团队都有益处，而不仅仅是受事件影响的团队。这些会议也可以用来讨论险兆事件、成功案例或可观测性领域的任何新闻，从而培养分享与学习的文化。

`遥测赋能`团队可以通过为协会讨论贡献力量、提供示例或制定一套全组织遵循的可观测性标准来提供帮助。制定一份工程团队易于使用的“注意事项”清单，作为有效检测和调试的指南，可以节省大量的集体工程时间。然而，为了使这种方法能够扩展到更大的组织，这些标准和最佳实践需要由一群对可观测性有特殊兴趣、理解其价值并能够将其传达给业务各部门的“倡导者”来推动。

### 扩展上下文

当团队准备在其检测和调试实践中采用可观测性时，合乎逻辑的方法是从系统中某个单一服务开始——要么是因为其重要性，要么是因为它容易出故障——并遵循本书迄今为止提出的建议。不幸的是，分布式系统中的单一服务通常无法独自实现有效的可观测性。当然，用于关联信号的自动检测库、标准 API 和语义约定仍然具有巨大价值，但当服务成为由不同团队管理的互联服务网格的一部分时，它们的故障模式也受其依赖关系制约。因此，将系统视为一个整体，而非独立服务的集合，这一点至关重要。

为了实现有效的关联和上下文传播，需要建立一套标准。同一系统中的服务必须在上下文传播格式或特定领域的语义约定等问题上达成一致。遥测赋能团队可以促进此项工作，甚至可能使其对服务所有者来说几乎透明——通过在其核心库或 OpenTelemetry 发行版中提供默认设置或公共常量。然而，在整个组织内默认启用自动检测和上下文传播可能是一把双刃剑。一方面，开箱即用的遥测技术可以即时增强所有服务的可观测性，几乎无需任何努力。大多数服务可以无缝传播追踪上下文，有助于整个系统的遥测分析与关联。另一方面，如果错误的检测导致一个服务中异步任务之间的上下文丢失，就会产生不连贯的追踪，影响可观测性。例如，如果一个服务收到请求并使用异步 HTTP 客户端调用依赖项，但没有在内部传播上下文以将同一追踪下的`SERVER`和`CLIENT`跨度连接起来，这就会“打破链条”。`SERVER`跨度之前和`CLIENT`跨度之后发生的一切都将属于不同的追踪。更糟糕的是，如果服务内部上下文处理不当（例如，未关闭的作用域），可能导致操作被错误地分配给某个追踪。这会对可观测性产生破坏性影响，增加干扰调试的噪音。

管理这种情况的一种方法是逐步构建遥测上下文，聚焦关键事务，确保其从特定系统的入口点开始跨服务正确传播。这使得可以形成一个用例，向多个业务领域清晰展示上下文传播的价值。例如，对于 Web 应用，这个入口点可能是页面文档的初始加载，或是从用户浏览器发起的单个请求。`opentelemetry-js`检测包提供了针对`XMLHttpRequest` (XHR) 的实验性检测功能，能够创建`CLIENT`跨度并将追踪上下文从浏览器传播到后端服务（这对于初始页面加载是不可能的，因为尚未加载 JavaScript 来初始化追踪提供程序）。用户设备（如浏览器或移动应用）上的检测仍处于实验阶段，但随着对这些客户端支持的发展，得益于标准化的上下文传播，我们将看到传统的真实用户监控与后端服务之间更好的集成。无论如何，即使第一个被检测的组件是系统后端内的一个组件，上下文越早开始传播，追踪就越能准确地反映终端用户所体验到的系统状态。

一旦确定了具有最早可传播上下文的可行组件，服务所有者就可以开始添加 OpenTelemetry 检测并评估生成的遥测数据。在此过程中，至关重要的是使用本地或集成环境来评估默认检测库生成的遥测数据的量和基数是否在遥测后端的预期范围内。对于大规模部署，这可以防止在将这些变更部署到生产环境时出现意外。

启用遥测的团队可以显著减少遥测采用阶段所需的工作量。除了常见的配置和辅助库之外，他们还可以为整个组织提供一套标准的监控、告警和调试体验。这目前超出了 OpenTelemetry 和本书的范围，但可以包括一组预定义的仪表板、模板化的告警和其他资源，以帮助团队快速入门。统一的可观测性用户体验有助于事件响应，尤其是在涉及多个团队的紧急响应电话中。当每个人都对特定图表、系统视图或特定告警的含义有共同的理解时，跨团队协作会变得相当容易。当这些通用资源由可观测性专家构建和维护时，它们可以最大限度地减少告警在预期条件下未能触发，或图表导致工程师对系统健康状况形成错误判断的可能性。

一旦服务在生产中采用了新的遥测标准，决定下一个关注领域的典型方法是检查包含特定`SERVER`或`CONSUMER`跨度的追踪。如果服务是系统的入口点，这些跨度通常是根跨度，除非来自浏览器或移动应用的`CLIENT`跨度启动了追踪。当真实流量开始被处理时，验证服务器跨度名称是否代表有意义的操作非常重要——即既不太宽泛也不太细粒度，正如关于语义约定的章节中所讨论的。

检查先前确定的关键操作中最慢的追踪，或包含错误的追踪，有助于根据真实证据验证对服务的假设，从而指导后续的检测工作。例如，如果追踪中的某个特定操作或外部调用通常是追踪持续时间的主要贡献者，那么这就是一个值得重点关注的领域。在检查外部调用时，如果相应的`CLIENT`跨度缺少关联的`SERVER`跨度，这通常表明上下文未正确传播（除非接收服务的跨度因其他原因未被导出）。此时，服务所有者可以通过检测`CLIENT`跨度另一端的服务，或联系该服务的所有者来执行此操作，从而开始扩展上下文传播。然后，可以对剩余的依赖项重复此过程，将更多服务添加到追踪中，并确保上下文在适当的完整调用链中传播。

As shown in Figure 12-2, the process described in the previous paragraph can also be executed separately within different subsystems of an overall system. This can be due to pre-existing differences in technical frameworks or instrumentation capabilities. Now, thanks to the power of open standards, these subsystems can begin to become part of the same telemetry context. For example, before OpenTelemetry, Node applications had to explicitly handle context, manually passing context objects from one function call to another, or using other custom context propagation mechanisms. This led to black holes in context propagation. Thanks to async hooks, context can now be implicitly handled by instrumentation libraries and automatically propagated. In the example in Figure 12-2, the value provided by propagating context between Service C and Service D extends beyond simple inter-service communication; it connects multiple subsystems under a unified context.

A browser framework connects with Subsystems 1, 2, and 3 within the same trace. Subsystem 1 includes Services A through C. Subsystem 2 includes Services D and E. Subsystem 3 includes Service E.

**Figure 12-2**

Connecting subsystems within the same trace through trace context

Achieving effective trace context propagation in large distributed systems is not trivial. During development, care must be taken to ensure context is propagated correctly where it should be, and split into new traces where it should not (e.g., fire-and-forget asynchronous tasks). In most cases, changes to application code do not require modifying instrumentation, especially when context is handled implicitly and propagators are configured correctly. However, altering how specific operations are processed in multi-threaded frameworks, or implementing new asynchronous tasks, can potentially break context propagation, thereby affecting the observability of all services in the trace.

OpenTelemetry provides in-memory exporters designed specifically for unit testing, allowing telemetry data generated during test execution to be retrieved. These exporters can be used to programmatically assert that internal context propagation behaves as expected and that it remains so after implementing changes in the codebase. In this way, instrumentation can become an integral part of the software development lifecycle, rather than an afterthought.

Beyond unit tests, engineers who are familiar with their observability platform and the telemetry data generated by their services will be more adept at debugging failures. While one of the goals of observability is to reduce the cognitive load required for debugging production services, like any tool, it requires a certain degree of training and familiarity to be used effectively. Fire departments don't wait until a house is on fire to learn how to use a fire engine. Furthermore, metrics and distributed traces can help teams understand their service's role within a complex system, including usage patterns among dependencies.

In large distributed systems where different components are owned by different teams, engineers are often unaware of what happens before (or after) their service is invoked within a single transaction. Having a holistic view of the system based on real data can foster healthy discussions about the overall system design. Organizing cross-team meetings to examine critical operation traces and share domain knowledge provides a useful framework for expanding the general understanding of the overall system. Additionally, this helps identify black holes where telemetry context is not being propagated, or places where new instrumentation needs to be added to accurately reflect the system.

### 保持遥测数据的价值

随着分布式系统在服务数量和流量规模上的增长，产生的遥测数据在传输量和基数方面也会呈现类似的增长趋势。这是不可避免的。然而，尽管团队在工程健康流程中通常会关注维护安全标准和解决技术债务，但他们很少考虑将遥测数据的状态纳入其中。那些需要在应用程序内进行手动埋点的概念，即使在周围条件已经发生变化后，也几乎不会再被重新审视，以确认它们是否仍然有用或被使用。这些可能带来高昂的成本，同时却对监控、告警或调试几乎毫无价值。

管理遥测数据质量的一种方法是通过集中化、控制和限制来实现。除非获得特定遥测平台维护者的批准，否则任何团队都不能生成新的信号。基数和数据量限制被刻意设定得很低，只有获得批准后才能提高。读者可能已经猜到，这并不是一种推荐的方法。它会降低工程团队的开发速度，给遥测平台维护者带来繁重的工作，并且从长远来看通常无法实现其目标。在添加新数据后，这些条件也永远不会被重新评估。因此，遥测数据应该易于生成和消费，但必须明智地进行。

另一种方法是专注于赋能而非控制。如前所述，可以为团队提供默认推荐的数据采集包、采样和聚合（例如指标视图），这些旨在有意义的可观测性数据与低数据传输、存储和基数之间取得平衡。然后，工程师应该能够尽可能方便地通过自定义信号来增强这些遥测数据，或更换采集包和聚合方式。虽然仍然建议设置限制以保护遥测平台的稳定性（即，一个服务埋点不当不应负面影响所有其他服务），但这些限制不应被用来强制执行良好的实践。

> **提示**
>
> 将"最小努力原则"融入遥测数据采集中，确保最佳实践路径同时也是最容易遵循的路径。

这种赋予工程师根据自身判断来为其服务进行数据采集的自主权，必须伴随着*问责制*。遥测平台产生的成本是那些通常隐藏在多层抽象之下，并且要么无人认领，要么被划归给组织内运营该平台的团队的基础设施或计算平台成本的一部分。这些平台的用户可能不了解他们的使用方式（此处指遥测）是如何影响成本或性能的。例如，运行一个 Kubernetes 集群或任何其他多租户计算平台（应用程序共享 CPU、内存、网络等资源）产生的计算成本，可以根据各服务消耗的计算资源份额在它们之间进行分配。最典型的方法是基于预留的计算资源量进行分配。例如，如果一个拥有 2 个 CPU/8 GB 内存的工作节点运行了两个容器，一个请求 0.5 个 CPU/2 GB 内存，另一个请求 1.5 个 CPU/6 GB 内存，那么我们可以分配该节点的全部成本，使得一个容器承担 25% 的成本，另一个承担 75%。

当涉及到分配遥测平台的基础设施成本时，要估算处理和分析特定服务遥测数据所需的 CPU 或内存量，要么不可能，要么至少不容易。公平分配成本的一种方法是使用代理指标，例如数据采集量、跨度/记录/数据点的数量或指标基数。使用哪个指标取决于特定遥测平台的限制因素。例如，对于时序数据库，我们可以根据单个指标的基数与所有指标总基数之间的比率来分配成本。对于日志后端或链路追踪后端，这可以根据存储大小来分配。

OpenTelemetry 资源语义约定的一个积极副作用是明确了遥测数据的*所有权*。如前几章所述，`service.name` 是所有资源的必需属性，而 `service.namespace` 被推荐用于将一组通常由同一团队拥有的服务进行分组。这些属性可用于在服务和命名空间之间分配成本，然后将成本归因于各个团队。当团队能够清晰地看到其服务对遥测平台整体成本或负载的影响时，他们就可以做出明智的决策。例如，同一个带有相同属性集合的指标，对于一个运行 100 个副本的小型服务来说可能完全无关紧要，但对于一个运行 10,000 个副本的服务来说，可能会导致性能下降或成本激增。这并不是说大规模部署应该被"减少"数据采集，或者它们在获取可观测性数据方面应该受到惩罚。大规模部署的运营成本总是更高，遥测成本应始终纳入此类服务的预算中，但对其遥测数据生产情况的可视性，能让所有者理解其变更（例如，向一个具有无限数量值的指标添加一个属性）的后果。

成本分配还可以帮助团队，根据成本来评估不同信号的优先有用性。例如，当团队开始使用分布式追踪时，特别是如果采用了采样技术，他们可能会发现，如果要捕捉同样粒度的数据，与其相关的成本低于传统日志记录的成本，这使他们能够降低日志记录的成本。他们也可能识别出某些具有高基数但未在任何仪表盘或告警中使用，并且以前用于某些调试场景但现在也可通过追踪来满足的指标。这些指标可以被关闭，或者聚合到基数更低的维度上。

与基础设施或计算成本等其他优化相比，遥测成本和负载优化可以带来令人难以置信的效果。人们不容易为一个服务节省 80% 的计算成本（至少不关闭它是不可能的），但对于一个从传统冗长访问日志迁移到分布式追踪，从而大幅提升其遥测数据价值的服务来说，节省 80% 的遥测成本并非不可想象。

### 总结

最后一章的重点是在整个组织中确保以负责任的方式采纳可观测性。这当然不是一项容易的任务，特别是在存在传统数据采集方式，且团队习惯于传统调试工作流程（未能充分利用可观测性平台）的情况下。这需要协调，以及一种能够跨团队和业务领域扩展的渐进式改进和知识共享模型。

采纳最佳实践的道路必须是一条赋能而非过度控制之路。它必须赋予团队以最有意义的方式为其系统进行数据采集的自主权，以便轻松识别和排查生产事故，同时让他们为自己产生的遥测数据负责。幸运的是，`OpenTelemetry` 的设计提供了实现这一目标所需的所有要素。当信号和上下文按其预期用途被使用时，它们可以在不损害遥测平台成本或负载的情况下提高可观测性，形成一个相互关联的遥测信号网络，帮助我们整体地检查分布式系统，而不是将其视为一组孤立的服务。