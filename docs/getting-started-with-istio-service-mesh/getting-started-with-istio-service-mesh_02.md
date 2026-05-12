# 服务网格简介

在上一章中，我们快速了解了容器编排引擎 Kubernetes。有效利用这种基础设施需要采用基于微服务的应用架构。但这种架构类型带来了一系列新的开发和运维挑战。在本章中，我们将讨论服务网格如何帮助缓解这些挑战。



## 微服务架构

单体架构是传统上使用的开发模型。在单体架构中，整个软件是一个统一的、自包含的应用程序。该应用程序包含多个与应用程序其余部分紧密耦合的离散子系统/功能。对应用程序某一部分的更改需要完整发布整个软件。见图 2-1。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig1_HTML.jpg](img/483921_1_En_2_Fig1_HTML.jpg)

图 2-1 单体架构

此类系统的一个示例是处理以下功能的交易应用程序：

-   一个使用桌面客户端的交易录入系统。这些客户端也被称为*应用程序视图*。可能有一个 Web 视图，使交易员能够使用基于浏览器的用户界面。该系统负责执行一些验证，然后在系统中记录一笔交易。这些验证使用规则引擎来表达和执行。
-   一个移动应用和基于浏览器的交易记录表。记录表显示当前已记录的交易集合。此外，该应用程序可能有一个移动视图，可用于查看可用的报告。
-   在浏览器中显示的交易风险分析报告。风险子系统显示交易记录后近乎实时的风险敞口。
-   一个账簿转账系统，用于将资金从系统中的一个账户转移到另一个账户。
-   一个资产配置系统，用于在当前可用的不同投资工具之间分配资金。
-   一个工具和市场黄金数据源（称为*参考数据*），用于定义应用程序使用哪些金融工具。这有助于直接用别名选择工具/市场，而不是每次都提供完整的详细信息。

除了这组主要功能外，还有其他特性，如风险警报、账簿验证等。所有这些功能都被编译并部署为一个单一的软件应用程序。

单体应用程序开始时很小。在早期阶段，一切开发都很快，因为整个应用程序具有高度的内聚性。整个应用程序更容易部署和测试，因为它是一个单一单元。

但随着应用程序自然增长，它变得越来越难以维护和操作。随着时间的推移，这样的应用程序通常由多个开发团队维护。这些团队负责应用程序的每个子系统。这些子系统会变得高度耦合，并且随着时间的推移，开发团队之间为了推出新功能会产生相互依赖。但由于是一个单一单元，每个团队都面临以下一系列问题：

-   **快速功能推出**：团队相互依赖，因此他们很少能独立发布功能。通常，此类应用程序的发布是一次大型的协同努力，一个季度内可能只能进行几次。
-   **过时的技术栈**：由于技术被广泛使用，团队很少能独立更改/更新子系统。这通常需要重写多个子系统，对业务来说风险很高。
-   **陡峭的学习曲线**：由于整个系统紧密耦合，任何开发人员在不了解其他子系统的情况下都无法工作。这导致新开发人员的学习曲线非常陡峭。通常，此类应用程序拥有庞大的代码库，而开发人员只对特定的子集感兴趣。这导致了整体缓慢的开发周期。
-   **扩展问题**：单体应用程序只能垂直扩展。如果某个特定子系统因大量请求而负载过高，则无法部署该子系统的更多单元或仅扩展该特定子系统。单体应用程序是全有或全无的场景，这通常成本非常高。

这些挑战通常要求组织寻求其他范式。微服务架构是单体架构的一种替代方案。它通常需要将应用程序拆分为各种独立的、松散耦合的单元。目标是拥有具有明确定义的接口和操作的独立业务服务。这些服务中的每一个都有自己的独立上下文。这些服务可以与其他服务交互以执行所需的任务。回顾我们的交易处理应用程序，可以为风险计算、交易转账和黄金数据源构建独立的服务。此外，还可以有报告服务，这些服务消费来自每个基础服务的数据以提供正确的报告。可以使用另一组服务将报告呈现到 Web 和移动设备上。因此，完整的单体应用可以被分解为不同的组件，如图 2-2 所示。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig2_HTML.jpg](img/483921_1_En_2_Fig2_HTML.jpg)

图 2-2 微服务架构

采用这种架构不仅需要软件设计的变更，还需要组织交互方式的变革。团队将从这种应用程序设计中获得以下益处。

### 敏捷性

敏捷性是组织采用微服务架构的最大驱动因素之一。该架构提供的松散耦合可以加速开发。该模型规定了在各自定义边界内工作的小型独立开发团队。每个团队都可以在其上下文中完全自由地工作。这加快了开发速度。

该架构还促进了弹性和故障隔离。在发生故障的情况下，故障可以定位到特定的服务。因此，系统的其余部分可以保持运行，从而提高了正常运行时间。该特定服务可以独立修复和部署，从而带来更好的服务质量。

### 创新

微服务架构促进了在其服务边界内拥有完全自主权的小型独立开发团队。这些团队负责始终保持其系统正常运行。这导致了组织内的服务所有权文化。

开发团队通常非常了解其服务的缺点。服务所有权导致在解决服务问题方面可以自主决策。他们可以根据自己的服务里程碑修复问题并部署改进后的服务。他们被完全授权为此选择合适的工具和框架。这最终会带来组织内技术栈的改进和创新。

### 可扩展性

在单体系统中，随着负载的增加，并非所有子系统都会获得成比例增加的流量。通常是系统的某些部分获得更多流量，从而影响服务性能。通常是服务的一个子集决定了整个系统的性能。因此，整个系统负载的增长在其所有子系统中并不是线性的。但是，当单体系统负载过大时，可以通过添加更多硬件来扩展系统。这通常会导致额外硬件的利用率不足，因为我们需要为整个软件添加更多硬件，而不是仅为负载过重的子系统添加。

微服务提供的解耦使得组织能够了解每个微服务所服务的流量。开发人员可以针对有需求的服务做出独立的决策，使其更高效。他们可以采用合适的编程语言和框架，使用最佳的配置进行微调，并部署到生产环境。此外，在负载高峰期，只需按需扩展服务的底层硬件，而不是扩展整个生态系统。



#### 可维护性

如前所述，处理单体软件时存在陡峭的学习曲线。通常会有一些当前团队中无人能理解的部分，团队在处理这些部分时会感到不安。这通常被称为*技术债务*。在单体架构中解决技术债务很困难，因为人们可能担心破坏某个正在运行的功能。曾有过这样的案例：在处理特定单体架构中的技术债务时，导致本应废弃的无用代码被重新激活。

微服务架构可以通过遵循分而治之的原则来帮助缓解这一问题。其好处可与面向对象的应用程序设计相关联，在后者中，系统被分解为多个对象。每个对象都有明确的契约，从而改善整个系统的可维护性。开发人员可以对每个正在重构的对象进行单元测试，以验证其正确性。类似地，围绕业务上下文创建的微服务也具有明确的契约。开发人员可以在验证服务契约的同时，处理该服务的技术债务。

#### 挑战

微服务解决了单体架构的许多现有问题，但也带来了新的挑战。意识到这些挑战非常重要。微服务将单个系统分解为分布式系统。分布式架构需要被仔细建模。必须小心处理各种故障点，微服务也不例外。在 20 世纪 90 年代末，James Gosling 整理了一份错误假设清单，这些假设可能导致分布式系统效率低下、不安全且更难维护。让我们结合微服务架构的背景来探讨它们。

##### 网络是可靠的

根据墨菲定律：“凡是可能出错的事，就一定会出错。”

在分布式架构中，有许多活动的部件，任何一个服务随时都有可能发生故障。故障可能由软件问题、硬件故障（如网络交换机）或 DNS 问题引起。这将导致消费者服务的交付失败，并可能导致系统状态过时。作为软件设计者，我们需要通过在系统中增加足够的冗余来准备处理此类场景。

具体来说，对于云原生微服务，Kubernetes 为此挑战提供了一个开箱即用的解决方案。我们通常将服务部署到 Kubernetes 集群中并指定副本因子。Kubernetes 确保服务以指定的冗余度部署，并且在发生故障时，所有服务调用都会路由到集群中部署的辅助服务。同时，Kubernetes 会尝试启动一个新实例，并为该服务保持副本因子。让我们看一个 Kubernetes 配置示例。

```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
name: spring-gs
spec:
replicas: 1
template:
metadata:
labels:
app: spring-gs
version: v0.1.0
spec:
containers:
- name: spring-gs
image: k8s-sample /spring-gs:0.1.0
imagePullPolicy: IfNotPresent
ports:
- containerPort: 8080
```

在上述配置中，我们指定了 `replicas : 1`。这将确保 Kubernetes 至少部署两个服务实例。这种机制是用于从应用程序崩溃中恢复的服务器端解决方案。在客户端，我们需要添加重试机制来处理网络故障。在客户端完全放弃请求之前，必须尝试发送几次请求。这样，应用程序将能够处理瞬时故障。这只是一个例子；作为微服务架构的采用者，我们需要在构建服务时添加所需的弹性模式。

##### 延迟为零

如今，每种编程语言都会为 Web 服务/远程调用生成存根。生成的客户端屏蔽了调用函数所需的样板逻辑。但同时，开发人员有时会认为客户端调用与本地服务调用相当。事实并非如此；通过网络进行的调用比本地调用慢得多。如果处理不当，它可能会长时间阻塞应用程序。服务中断是极少发生的极端情况。更常见的情况是，由于负载原因，服务响应缓慢。测试服务响应延迟非常困难。在单元测试用例中，大多数外部依赖都被模拟；因此，为此构建测试需要一定水平的开发人员成熟度。在没有足够负载复制的验收环境中，这相当困难。

由 Michael Nygard 提出的断路器模式旨在处理这些场景。该模式的核心是将远程函数调用封装在一个跟踪失败的对象中。如果失败次数过多，该服务将不再调用外部调用；相反，它会立即返回一个错误代码。断路器通过以下三种状态来跟踪连接（见图 2-3）：

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig3_HTML.jpg](img/483921_1_En_2_Fig3_HTML.jpg)

图 2-3

断路器状态

*   **关闭**：这是外部服务调用正常、无任何报告失败时的状态。断路器会跟踪失败次数。这使得断路器对服务性能的短暂波动更有弹性。但当失败次数超过阈值时，断路器跳闸，进入开启状态。
*   **开启**：在此状态下，断路器在不调用外部调用的情况下返回错误。
*   **半开**：在配置的时间间隔后，断路器进入半开状态，并验证外部调用是否仍然失败。如果在半开状态下调用失败，断路器将再次跳闸。如果成功，断路器将重置为正常的关闭状态。

高效的断路器策略对于发布现有服务的新版本也至关重要。一次性升级整个系统是徒劳的。这通常会导致大量开销。相反，对现有服务进行周期性的滚动更新要有效得多，但这只有在其依赖的服务能够有效处理失败的情况下才可能实现。采用微服务架构的团队需要接受服务中断，并且不能将其视为极端情况。如果不加以处理，这些故障可能会在整个生态系统中产生级联效应。这将导致服务雪崩式的不必要激增。

缓存应用程序数据是另一种处理故障的方式。这适用于我们可以使用过时数据进行操作的情况。应用程序可以缓存它们收到的最后一个响应。后续调用要么获取新数据，要么提供较旧的缓存数据。

##### 带宽是无限的

在微服务架构中，部署到生产环境中的服务数量呈指数级增长。通常，在处理一个新的用例时，我们会思考是否需要一个新的服务，或者该功能是否可以构建在现有服务中。在绿地项目中，我们通常会更倾向于将其构建为一个新服务。但这会对现有已部署的服务带来成本。假设有一个 SSO 服务；如果每个新服务都调用 SSO 验证，那么一旦出现一个异常服务，SSO 团队就会开始遇到问题。为了克服这一点，应用程序需要具备配额分配和消费跟踪的机制。

服务的爆炸式增长也会给服务器端负载均衡器带来问题。负载均衡器中大量的调用往往会使其流量饱和，从而降低其性能。面对这种情况时，客户端负载均衡通常是一种很好的方法。


  
### 网络是安全的  

在微服务这类分布式架构中，安全责任落在每个团队身上。首先，技术选型众多，团队需要跟踪每种技术的漏洞修复与问题。每种技术都必须正确配置，以避免安全隐患。其次，服务间通信需要加以控制。服务级授权是过滤恶意或未知服务连接的必备手段。此外，以明文形式交换数据的应用会暴露敏感信息，因此通信必须使用安全协议。  

### 拓扑结构不会变化  

敏捷性是采用微服务架构的原因之一。敏捷意味着能够快速构建、发布和部署，这要求依赖服务之间低耦合。但说来容易做来难。例如，因负载需求，生产环境中部署了某个现有服务的新实例，其他服务必须连接这个动态新增的实例。这反过来意味着服务不能再硬编码或固定其依赖服务的地址位置。需要一种有效的服务解析机制，帮助确定服务的当前位置。  

增加服务发现能力还能提升整体系统弹性。生产环境中难免出现意外故障，系统宕机、拓扑结构发生变化。服务发现能让所有运行中的服务自动感知这些变化，而非痛苦地对每个服务进行配置修改。  

### 只有一个管理员  

运维是微服务这类分布式系统中的另一个关注领域。传统上，单一系统可由少数人监控和管理。但一旦微服务数量爆发式增长，这种模式便会失效。仅凭少数人几乎不可能掌握生态系统中所有微服务的完整运维知识。微服务旨在让团队自治，因此每个团队负责维护和管理自己的服务。这要求为每个团队成员提供生产系统访问权限。要成功实现这种模式，需要基于角色的高效访问控制，且能分散到各开发团队中。  

### 传输成本为零  

微服务中，我们会频繁调用依赖服务。需注意，数据交换会产生成本：数据一端需序列化，另一端需反序列化。因此成本体现在消耗的 CPU 资源和传输的数据量上。通信协议会影响服务性能，像 SOAP/XML 交换这类传统协议效率极低。JSON 被认为是比 SOAP 更好的选择，但 Protocol Buffers 这类二进制协议的性能已超越 JSON。考虑到信息交换发生在应用之间，为整个生态系统选择二进制协议更为合适。  

### 网络是同质的  

如果所有系统运行相同的硬件，且所有应用通过标准协议通信，则网络可视为同质网络。在所有系统上运行相同硬件几乎不可能，但通过 Kubernetes 我们可以限制资源，使每次部署应用容器时都获得相同数量的资源。  

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend
spec:
  containers:
  - name: gs
    image: istio-ks/spring-gs
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

在上述代码中，`spring-gs` 应用容器请求了指定数量的 CPU 和内存资源，并定义了 CPU 和内存消耗的上限。  

同样，为整个生态系统运行单一的通信协议也是不可能的。这一想法与微服务倡导的独立自治团队理念相悖。  

詹姆斯指出，构建分布式系统时若未明确处理这些问题，注定会失败。企业级系统在这些方面总会遇到问题。因此，要成功采用微服务架构，必须缓解这些挑战。除了上述通用的分布式系统挑战，微服务自身也存在一系列问题，这些问题源于敏捷性和自治团队的哲学。  

### 基础设施  

微服务架构比单体架构复杂得多。它包含许多运动部件，每个部件都依赖一个或多个微服务。由于每个团队可以自主选择其微服务的技术栈，满足所有这些基础设施需求颇具挑战。  

基础设施团队首先需要找到一种经济高效的方式，按需提供基础设施。在微服务采用过程中，随着部署的服务增多，硬件需求也随之增加。微服务所要求的细粒度使我们能在负载高峰时对单个服务进行扩展。为此，基础设施必须在需要时随时可用。基础设施不能再像单体架构那样成为瓶颈。  

基础设施配置不仅涉及硬件可用性，还涉及获取正确的库和框架。技术选择的多样性使得在满足新需求时不破坏现有服务变得困难。开发团队与基础设施团队需要更紧密的合作。  

### 监控与调试  

监控微服务与监控单体架构完全不同。用于监控单体架构的技术对微服务不适用。单一功能涉及多个运动部件，因此需要更自动化的监控。收集有效的指标也很重要，这会影响服务如何扩缩容。当服务扩缩容时，监控系统需能自动发现并采取相应行动。  

传统的日志处理机制不适用于微服务。首先，整个系统产生的日志量大幅增加。需要有效的日志归档，否则系统会迅速耗尽存储空间。其次，必须能快速查找并关联多个服务之间的日志。在生产故障发生时，我们可不想陷入难以关联两个相互依赖服务排查问题的困境。  

至此，我们讨论了主要的运维挑战。接下来将探讨解决问题的方法。其他挑战，如服务测试方法、知识分布等，不在本书讨论范围内。如果仔细审视，所有运维挑战都源于联邦式应用架构与传统应用管理方法之间的不匹配。实施像 Kubernetes 这样的容器编排工具有助于解决部分基础设施相关挑战。团队可以使用 Kubernetes 快速配置资源，帮助服务按需扩展，但它无法解决其余问题。需要更多工具来有效应对每项挑战。


### 语言库

在 2010 年代初期，Netflix 和 Twitter 等公司开始为其解决方案采用微服务架构。它们面临着之前讨论过的所有挑战。这些公司各自开始构建解决这些挑战的工具和基础架构库。这些库由每家公司使用的技术构成；例如，Netflix 的服务主要基于 Java，因此 Netflix 创建了以下 Java 库来应对这些问题：

- **Eureka**：此工具旨在实现服务发现。它由两个组件组成：服务注册表和服务客户端。服务在启动时通过服务客户端向 Eureka 服务器注册自身。应用程序也使用服务客户端来发现其依赖项的实例。
- **Hystrix**：此工具是一个 Java 库，提供服务交互之间的容错能力。
- **Ribbon**：此工具是一个 Java 库，支持客户端负载均衡。
- **Zuul**：此工具是一个应用网关，支持基于服务发现的动态路由。

这些解决方案大约在 2012 年开源，并被开发者采用。随着时间的推移，Spring Boot 发布，这些项目与 Spring Boot 整合为 Spring Cloud Netflix。

接下来，我们用这些库构建一个简单的微服务示例。

### 动手实践示例

本书采用动手实践的方式，您将通过完成一个示例来学习。我们选择了一个简单示例，以理解之前讨论问题的要点。深入探讨这些库的细节超出了本书的范围。

我们将构建一个简单的问候服务。该服务功能简单。我们可以使用`userName`调用该服务，它将为指定的用户返回问候语。因此，作为契约，用户可以调用以下 HTTP GET 请求：`http://localhost:8080/greeting/Rahul`。该服务将响应以下内容：

```
Hello ! Rahul
```

为了让解决方案运行起来，我们需要进行一些基本设置。请在您的机器上安装以下内容：

1. **Java**：我们需要 Java 8 或更高版本。请从 Oracle 官方网站 `http://www.oracle.com/technetwork/java/javase/downloads/index.html` 下载 Java 的最新更新。在撰写本文时，最新的 Java 版本是 12.01。您可以通过运行以下命令检查 Java 版本：

```
$ java --version
openjdk 11.0.3 2019-04-16
OpenJDK Runtime Environment (build 11.0.3+7-Ubuntu-1ubuntu218.04.1)
OpenJDK 64-Bit Server VM (build 11.0.3+7-Ubuntu-1ubuntu218.04.1, mixed mode, sharing)
```

2. **IDE**：本章中的代码是使用 IntelliJ 构建的。但您可以选择任何您喜欢的 Java IDE。

3. **Maven**：Maven 是 JVM 生态系统中流行的构建工具。它用于依赖管理和运行自动化任务。您无需在本地机器上安装 Maven。请从 `https://maven.apache.org/` 下载最新版本的 Apache Maven。要了解更多关于 Maven 的信息，您可以参考 Maven 文档。您可以通过以下命令检查 Maven 版本：

```
$ mvn -version
Apache Maven 3.6.0 (97c98ec64a1fdfee7767ce5ffb20918da4f719f3; 2018-10-25T00:11:47+05:30)
Maven home: /home/home/Tools/apache-maven-3.6.0
Java version: 1.8.0_201, vendor: Oracle Corporation, runtime: /usr/lib/jvm/java-8-oracle/jre
Default locale: en_IN, platform encoding: UTF-8
OS name: "linux", version: "4.15.0-50-generic", arch: "amd64", family: "unix"
```

现在，我们已经有了所有先决条件，让我们使用以下命令创建一个 Maven 项目：

```
$ mvn archetype:generate greeting-rest-service
```

现在更新`POM.xml`以添加 Spring Boot 依赖项。

```
4.0.0
com.example
eureka-client
0.0.1-SNAPSHOT
jar

org.springframework.boot
spring-boot-starter-parent
2.1.4.RELEASE

UTF-8
1.8

org.springframework.boot
spring-boot-starter-web

org.springframework.boot
spring-boot-maven-plugin

```

在 POM 文件中，我们完成了以下操作：

- 添加了`spring-boot-starter-parent:20104.RELEASE`作为我们的父级。这确保我们获得所需 Spring Boot 依赖项的正确版本。
- 添加了`spring-boot-starter-web`作为启动器，以确保我们拥有创建基于 REST 的服务所需的依赖项。
- 添加了`spring-boot-maven-plugin`，这使我们能够通过使用`mvn spring-boot:run`从命令行将项目作为可执行文件运行。

现在，让我们按以下方式为我们的功能添加一个 REST 控制器：

```
@RestController
class ApplicationRestController {
@RequestMapping("/greeting/{user}")
public String greeting(@PathVariable String user) {
return "Hello! " + user;
}
}
```

在上面的代码中，我们完成了以下操作：

- 创建了一个`ApplicationRestController`，并使用`RestController`进行注解，以提供 REST API 端点。
- 添加了一个 greeting 方法来处理`"/greeting/{user}"`位置，并向其发送`String`响应。

要运行此应用程序，我们需要添加以下主类：

```
@SpringBootApplication
public class ApplicationMain {
public static void main(String[] args) {
SpringApplication.run(ApplicationMain .class, args);
}
}
```

在上面的代码中，我们完成了以下操作：

- 使用`SpringBootApplication`注解标注了`ApplicationMain`。它将使用所需的配置引导 Spring。
- main 方法使用标注的主类调用`SpringApplication`。

现在，让我们在 IDE（Eclipse/IntelliJ）中运行它。通过访问`http://localhot:8080/greeting/Rahul`在浏览器中进行验证。见图 2-4。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig4_HTML.jpg](img/483921_1_En_2_Fig4_HTML.jpg)

图 2-4

问候服务输出

现在我们有了一个简单的 REST 服务，可以用来获取使用各种 Netflix 库的一些经验。



### 启用断路器

现在，我们来构建一个可以作为我们 Web 服务客户端的服务。

```java
@Service
class GreetingService {
    private final RestTemplate restTemplate;
    public GreetingService(RestTemplate rest) {
        this.restTemplate = rest;
    }
    public String greet(String username) {
        URI uri = URI.create("http://localhost:8080/greeting/"+username);
        return this.restTemplate.getForObject(uri, String.class);
    }
}
```

在上面的代码中，我们完成了以下操作：

- 添加了一个 `GreetingService`，它向 `greeting{User}` 端点发起 REST 调用。
- `greet()` 方法封装了 REST 调用，使其对其他组件而言看起来像本地调用。

该方法可在测试中按如下方式调用：

```java
@Test
public void testGreetingService() {
    String response = greetingService.greet("user");
    then(response).contains("Hi! User");
}
```

在上面的测试用例中，我们调用了 `greetingService` 并验证了响应。但如果 greeting 服务不可用或遇到性能问题，此测试将失败，并出现以下错误：

```
I/O error on GET request for "http://localhost:8080/greeting/user": Connection refused (Connection refused); nested exception is java.net.ConnectException: Connection refused (Connection refused)
    at org.springframework.web.client.RestTemplate.doExecute(RestTemplate.java:744)
    at org.springframework.web.client.RestTemplate.execute(RestTemplate.java:710)
    at org.springframework.web.client.RestTemplate.getForObject(RestTemplate.java:329)
    at hello.GreetingService.greet(RestTemplateClientTest.java:87)
```

现在，我们来配置 Hystrix 断路器以处理这些常见的生产问题。在继续之前，我们需要添加 `spring-cloud-starter-netflix-hystrix` 依赖项。为此，按如下方式更新 `POM.xml` 文件：

```xml
org.springframework.cloud
spring-cloud-dependencies
Finchley.SR2
pom
import

.....

org.springframework.cloud
spring-cloud-starter-netflix-hystrix

...
```

在上面的代码中，我们完成了以下操作：

- 添加了 `spring-cloud-dependencies` BOM，它配置了 `spring-cloud` 依赖项的正确版本。
- 添加了 `spring-cloud-starter-netflix-hystrix` 依赖项。

现在，为我们的 `GreetingService` 配置 Hystrix 断路器。

```java
@HystrixCommand(fallbackMethod = "fallbackGreeting", commandProperties = {
    @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds", value = "1000")
})
public String greet(String username) {
    URI uri = URI.create("http://localhost:8080/greeting/"+username);
    return this.restTemplate.getForObject(uri, String.class);
}
public String fallbackGreeting(String username) {
    return "Hi! there";
}
```

在上面的代码中，我们通过以下方式配置了 Hystrix 断路器：

- 我们使用 `HystrixCommand` 注解启用了断路器。
- `fallbackGreeting` 方法用于为失败情况提供备用方法。它通过 `HystrixCommand` 的 `fallbackMethod` 属性进行配置。
- 我们使用 `execution.isolation.thread.timeoutInMilliseconds` 属性配置了超时。

现在，当我们运行测试用例时，不再看到异常。我们会从 `fallbackGreeting` 方法而不是原始 `greet` 方法获得响应。

### 启用服务发现

现在，我们使用 Netflix Eureka 配置服务发现。第一步，我们需要运行 Eureka 服务器。这通过添加 `spring-cloud-starter-netflix-eureka-server` 依赖项来完成。

```xml
....
org.springframework.cloud
spring-cloud-starter-netflix-eureka-server
....
```

现在，可以通过以下方式从 Spring Boot 应用程序启动 Eureka 服务器：

- `EnableEurekaServer` 注解启动 Eureka 服务。
- 服务器可以通过以下附加应用程序属性进行配置：

```java
@EnableEurekaServer
@SpringBootApplication
public class EurekaServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServiceApplication.class, args);
    }
}
```

```properties
server.port=8761
eureka.client.register-with-eureka=false
```

让我们运行应用程序并查看 `http://localhost:8671/`。参见图 2-5。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig5_HTML.jpg](img/483921_1_En_2_Fig5_HTML.jpg)

图 2-5 用于服务发现的 Eureka 服务器

现在，我们需要配置之前创建的 REST 服务，使其使用此 Eureka 服务器进行服务注册，然后为我们的 `greetingService` 使用服务发现。要启用服务注册，添加 `spring-cloud-starter-netflix-eureka-client` 依赖项。

```xml
....
org.springframework.cloud
spring-cloud-starter-netflix-eureka-client
...
```

此依赖项将使用配置的 `spring.application.name` 属性名称配置一个服务注册表。启动服务并查看 Eureka 服务器。它会列出一个已注册的服务。参见图 2-6。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig6_HTML.jpg](img/483921_1_En_2_Fig6_HTML.jpg)

图 2-6 已在 Eureka 服务器注册的服务

现在，让我们在 `greeting-rest-service` 中使用 `service-discovery`。配置它的方法有很多种。Spring Boot 提供了一个原生的 `EurekaClient` 来与 Eureka 服务器交互。或者，如果我们使用 `restTemplate`，可以通过启用 Netflix Ribbon 进行客户端负载均衡来实现同样的效果。

```java
@Bean
@LoadBalanced
public RestTemplate restTemplate() {
    return new RestTemplate();
}
// Rest removed for Brevity
public String greet(String username) {
    URI uri = URI.create("http://A-BOOTIFUL-CLIENT/greeting/"+username);
    return this.restTemplate.getForObject(uri, String.class);
}
```

在上面的代码中，我们完成了以下操作：

- 使用 `@LoadBalanced` 注解标记了 `RestTemplate` 配置。如果类路径中存在 `spring-cloud-starter-netflix-ribbon`，这将启用 Ribbon。
- 使用服务名称连接到服务，而不是主机和端口地址。首先在 Eureka 服务器中查找服务名称，以确定已注册服务的地址。

在上一节中，我们了解了 Netflix OSS 如何解决微服务架构中的各种问题。类似地，谷歌和推特等其他公司也围绕其框架（如 Stubby 和 Finagle）构建了技术栈。

但使用基础设施库时会遇到问题。首先，应用程序代码与其基础设施耦合。这使得服务依赖于基础设施组件。此外，由于每次调用都在应用程序中进行了微调，团队必须与运维团队协作调整和微调超时。

基础设施库可能使应用团队难以更新其框架。而且，这些框架通常是面向特定语言的。Netflix 技术栈基于 Java，而推特基于 Scala。每个技术栈都提供一组不同的功能。如果我们在所选择的技术栈中找不到所需的功能，就无法更改它。因此，简而言之，如果我们真正希望灵活选择技术，就不能绑定到任何这些框架。最后，围绕每个框架构建服务需要开发者具备一定的学习曲线。参见图 2-7。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig7_HTML.jpg](img/483921_1_En_2_Fig7_HTML.jpg)

图 2-7 特定于语言的库



## 服务网格

前面我们讨论了采用微服务架构时所面临的挑战。如果深入探究每一个挑战，就会发现它们并非与微服务业务逻辑相关，而是与服务之间的交互方式有关。在像 `Kubernetes` 这样的云原生生态系统中，这些问题可以通过部署服务网格来解决。

服务网格被定义为一个分布式系统，旨在以集成的方式解决微服务网络层面的挑战。整个系统提供的功能是对 `Kubernetes` 的补充。它建立在一个专用层的基础之上，该层控制着 `Kubernetes` 集群中所有的服务交互。这个专用层通常由与服务一同部署的轻量级网络代理组成，而服务本身对此毫不知情。参见图 2-8。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig8_HTML.jpg](img/483921_1_En_2_Fig8_HTML.jpg)

**图 2-8** - 服务网格

部署服务网格的目标是拥有一个能够主动监控所有服务流量的集成平台。通过这种方式，服务网格可以解决与容错、服务安全以及应用监控相关的担忧。正如前一节所讨论的，有独立的库可以解决这些问题。但服务网格提供了一种新的、非侵入式的方式，能够在云原生环境中高效地完成这些工作。与特定于语言的框架相比，服务网格在服务外部解决这些挑战。这些服务本身并不知道它们是在与服务网格协作。

服务网格是协议无关的，并且工作在第五层。这样，它们就可以部署在异构语言环境中。这种抽象使得开发人员能够专注于他们的应用业务逻辑，同时允许系统工程师高效地运维基础设施。这对两者来说都是双赢的局面。总的来说，服务网格解决了这些挑战带来的担忧，并增加了以下优势。

### 流量控制

在单体应用中，流量流向是南北向的。但在微服务应用中，服务之间相互通信以提供完整的功能。因此，东西向流量更多。服务需要发现新部署的服务，并将调用路由到这些服务。

在 `Kubernetes` 集群中，已部署的服务可以通过 `DNS` 进行解析。`Kubernetes` 还充当负载均衡器，将所有流量平均分配到所有可用的服务节点。当我们想要更新服务时，这一点非常有用。我们可以通过一次更新一个实例的方式来更新所有实例。但是，`Kubernetes` 不提供细粒度的流量控制机制，无法通过其他多种方式路由流量。参见图 2-9。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig9_HTML.jpg](img/483921_1_En_2_Fig9_HTML.jpg)

**图 2-9** - 服务网格流量路由

另一方面，服务网格允许我们对流向某个服务每个已部署实例的流量进行微调。服务网格能够查找第 7 层请求头，然后将请求路由到特定的服务实例。这种暗启动/金丝雀部署过程可用于向部分用户发布服务。该过程让我们在向所有用户发布新版本之前对其充满信心。这创建了一个从一个版本到另一个版本的平滑发布流程，如果新版本产生新的错误或问题，则可以自动回滚。

### 安全性

服务级别的安全性是在 `Kubernetes` 集群中使用服务网格的另一个关键优势。部署在 `Kubernetes` 集群中的应用在进行通信之前，会执行基于 `SSL` 的握手。`SSL` 协议验证服务身份并相应地授权。安全问题远远超出了旨在最大化服务运行时间的 `Kubernetes` 的范围。参见图 2-10。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig10_HTML.jpg](img/483921_1_En_2_Fig10_HTML.jpg)

**图 2-10** - TLS 安全性

我们还可以应用能够查找应用用户属性的细粒度策略。由于服务网格构建在 L4 通信之上，它可以在不了解服务协议的情况下应用所有安全策略。服务网格还允许我们配置速率限制，以限制恶意服务用户。

### 分析

服务网格允许我们系统地跟踪和关联各种服务之间的交互。它以请求时间线的形式呈现这些信息。这种能力被称为*链路追踪*。链路追踪使我们能够调试请求是如何从一个服务流转到另一个服务的。在单体应用中，我们过去有一个请求日志，可以指出请求所属的服务。但是在服务网格中，每个服务都在调用下一个服务，因此很难调试请求的生命周期。链路追踪使我们能够重建请求流，并确定应用中的性能问题。参见图 2-11。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig11_HTML.jpg](img/483921_1_En_2_Fig11_HTML.jpg)

**图 2-11** - 分布式链路追踪

服务网格中的微服务通过转发追踪上下文头来实现这一点。这样，分布式追踪有助于可视化服务间的依赖关系。服务网格还会捕获关于请求量和失败率的指标。

另一个重要方面是服务日志处理。在传统应用中，通常有一个日志文件记录所有内容。在微服务架构中，我们有大量服务在进行日志记录，我们需要查找所有日志才能了解应用的行为。服务网格提供了集中式日志记录和基于日志构建的图形化仪表盘。其目标是在微服务内部提供运营可见性。

总之，服务网格使我们能够将基础设施与应用代码解耦。它还简化了底层网络拓扑，因为网络仅提供物理连接。所有的防火墙、负载均衡器和子网都可以移除，因为它们不再需要控制任何服务交互。相反，所有这些都可以通过服务网格进行配置。



## 边车模式

服务网格通常遵循边车模式实现。如前所述，一个独立的进程（即边车）会与应用代码一同部署。这种模式之所以命名为边车，是因为它类似于摩托车旁挂的边斗。边车负责提供网络、监控、追踪、日志记录等功能。边车依赖于父级应用程序，并与其具有相同的生命周期。通过这种方式，我们可以跨不同技术栈扩展应用程序，包括那些不具备扩展能力的遗留应用。

在 Kubernetes 集群中，每个运行的服务旁边都会有一个边车。该边车代理进出该服务的所有流量。边车与其他边车通信，并由 Kubernetes 框架管理。参见图 2-12。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig12_HTML.jpg](img/483921_1_En_2_Fig12_HTML.jpg)

图 2-12 — 边车模式

需要注意的是，这种模式适用于应用的横切关注点，且无需考虑性能开销。如果性能是一个考量因素，那么该模式带来的网络开销将使其不再适用。由于边车与父级应用具有相同的生命周期，它会随着父级应用一同扩缩容。该模式不允许单独扩缩边车。在服务网格中，边车代理执行以下任务：

- **服务发现**：代理确定可用的上游和下游服务实例列表。
- **健康检查**：代理检查服务发现返回的上游服务实例是否健康，并准备好接受网络流量。这些检查可以包括查询 `/health` 端点。也可能基于服务故障率（例如，使用连续三个 `5xx` 值作为不健康状态的指示）。
- **路由**：对于来自服务网格中某个服务的对 `/foo` 的 REST 请求，代理决定应将请求路由到哪个集群。
- **负载均衡**：在路由期间选定上游服务集群后，请求应发送到哪个上游服务实例？代理还负责实施熔断器（可能带有超时）和重试。
- **认证与授权**：它通过使用 mTLS 或任何其他机制来验证服务交互。
- **可观测性**：对于每个请求，会生成详细的统计信息、日志和分布式追踪数据，以便运维人员能够理解分布式流量流动并在问题出现时进行调试。

以上所有项都是服务网格边车的职责。换句话说，边车负责有条件地转换、转发和观察进出服务实例的每一个网络数据包。边车也被称为服务网格数据平面。

## Envoy：边车提供者

> *网络应对应用程序透明。当网络和应用问题确实发生时，应该能轻松确定问题的根源。*
>
> —Envoy 设计目标

现在我们已经理解了边车的作用，接下来使用 Envoy 创建一个边车。Envoy 是一个用 C++ 编写的高性能 L7 代理和通信总线。它已经在大型现代面向服务架构中经受了实战考验。Envoy 架构提供了以下优势：

- 用本地语言编写的高度优化的进程外服务代理
- 在 L3/L4 层可插拔，以对接收的 TCP 消息执行各种任务
- 在 HTTP L7 层可插拔，以执行请求路由、速率限制等任务
- 多功能的应用可观测性，使其能够捕获并报告所有组件的统计数据
- 支持多种应用，如 MongoDB、DynamoDB、MySQL、Thrift 等

自发布以来，Envoy 在社区中广受欢迎，并已成为应用边车的事实标准。Envoy 架构的核心由以下组件组成：

- **端口监听器**：监听器允许 Envoy 在指定地址监听网络流量。Envoy 仅支持基于 TCP 的监听器。实践中，建议运行一个配置了多个监听器的 Envoy 实例。
- **过滤器**：过滤器使 Envoy 能够对接收到的消息执行路由、协议转换、生成统计信息等各种操作。每个端口监听器都配置了自己的一套过滤器。所有这些过滤器组合成一个过滤器链，该链会在每个 TCP 消息时被调用。Envoy 拥有大量开箱即用的过滤器。这些过滤器大致可分为以下几类：
  - **监听器过滤器**：监听器过滤器在连接请求的握手阶段被调用。它们负责诸如 TLS 检查或服务远程目的地等事务。这些过滤器在初始阶段访问原始数据并操纵 L4 连接的元数据。
  - **网络过滤器**：网络过滤器在连接建立后的每个 TCP 消息时被调用。它们执行广泛的任务，例如应用授权、速率限制、TLS 认证等。它们不限于通用事务。还有针对特定应用协议（如 MySQL 和 MongoDB）的过滤器，这些过滤器被调用来收集统计信息、执行基于角色的访问等。
  - **HTTP 过滤器**：Envoy 内置了大量 HTTP 过滤器。这些过滤器可以执行各种操作，如 gzip 压缩、gRPC 到 JSON 的转换等。这些过滤器可以操纵 Envoy 代理接收到的 HTTP 请求。这些过滤器由 HTTP 网络连接管理器网络过滤器创建。
- **集群**：集群被定义为一组逻辑上相似的主机，Envoy 会连接到它们。Envoy 集群可以定义为静态配置，也可以使用内置的服务发现动态生成。

图 2-13 总结了每个服务的 Envoy 组件。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig13_HTML.jpg](img/483921_1_En_2_Fig13_HTML.jpg)

图 2-13 — Envoy 过滤器链

需要注意的是，这些组件是在配置文件中静态定义的。或者，Envoy 也可以配置为动态服务配置。配置由以下组件生成：

- **端点发现服务 (EDS)**：Envoy 可以通过此服务向集群添加/移除服务。该服务提供了 DNS 的替代方案，可用于解决 DNS 瓶颈。
- **集群发现服务 (CDS)**：该服务使 Envoy 能够动态发现路由中使用的应用集群。发现集群后，Envoy 会优雅地将其添加、更新和移除出配置。
- **路由发现服务 (RDS)**：该服务使 Envoy 能够动态构建一个连接到 HTTP 连接管理器过滤器的过滤器链。
- **监听器发现服务 (LDS)**：该服务使 Envoy 能够动态构建一个完整的监听器链，连接到 HTTP 连接管理器过滤器。
- **密钥发现服务 (SDS)**：该服务使 Envoy 能够发现应用密钥，如 TLS 证书、私钥等。该服务还负责提供客户端的公钥。

现在我们已经简要了解了 Envoy 的工作原理，接下来尝试为我们的 Spring Boot 问候服务配置它。



## 配置 Envoy

在使用 Envoy 之前，我们需要先在我们的机器上安装它。在撰写本文时，`1.10.0` 是最新版本。Envoy 是一个开源应用程序；它需要针对特定系统进行编译和构建。您可以按照 [`https://www.envoyproxy.io/docs/envoy/latest/install/building`](https://www.envoyproxy.io/docs/envoy/latest/install/building) 上的说明进行构建。

或者，我们也可以使用 Envoy 项目发布的 Docker 镜像。为此，我们需要确保已安装 Docker，如下所示：

```
$ docker --version
Docker version 18.09.6, build 481bc77
```

在 [`https://docs.docker.com/install`](https://docs.docker.com/install) 下载最新版本的 Docker。

Envoy 的官方发行版本也以 Docker 镜像的形式发布。这些镜像可在以下仓库中找到：

- `envoyproxy/envoy`：包含基于 Ubuntu Xenial 基础镜像的 Envoy 二进制文件
- `envoyproxy/envoy-alpine`：包含基于 glibc alpine 基础镜像的 Envoy 二进制文件
- `envoyproxy/envoy-alpine-debug`：包含基于 glibc alpine 基础镜像并带有调试符号的 Envoy 二进制文件

安装 Docker 后，我们来下载 Envoy proxy alpine 镜像。

```
$ docker run -it envoyproxy/envoy-alpine envoy –version
envoy version: e95ef6bc43daeda16451ad4ef20979d8e07a5299/1.10.0/Clean/RELEASE/BoringSSL
```

Envoy 有一个可用于配置它的命令行界面。我们来看一些常用的选项。

- `--version`：描述 Envoy 的发布版本。
- `-c`：提供 Envoy 使用的配置文件。配置可以以 YAML 或 YSON 格式提供。
- `--mode`：Envoy 可用于启动代理服务器或验证代理配置。这通过调用 validate 模式来实现。Envoy 默认以服务器模式运行。
- `-l`、`--log-level`：用于设置 Envoy 的日志级别。还有其他选项可用于配置日志路径和日志格式。
- `--service-node`：定义运行 Envoy 的本地服务节点。
- `--service-cluster`：定义运行 Envoy 的本地集群节点。

Envoy CLI 有大量的选项。其中大部分是可选值。我们只讨论了那些经常使用的选项。您应该阅读官方文档以详细了解每一个选项。

现在让我们配置 Envoy 来代理我们的问候服务。为此，我们首先运行问候服务，并通过查看 `http://localhost:8080/greeting/Rahul` 来验证它。参见图 2-14。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig14_HTML.jpg](img/483921_1_En_2_Fig14_HTML.jpg)

图 2-14 Spring Boot 问候服务

现在，让我们使用以下配置来配置 Envoy：

```
static_resources:
listeners:
- address:
socket_address:
address: 0.0.0.0
port_value: 80
filter_chains:
- filters:
- name: envoy.http_connection_manager
typed_config:
"@type": type.googleapis.com/envoy.config.filter.network.http_connection_manager.v2.HttpConnectionManager
codec_type: auto
stat_prefix: ingress_http
route_config:
name: local_route
virtual_hosts:
- name: service
domains:
- "*"
routes:
- match:
prefix: "/greeting"
route:
cluster: greeting_service
http_filters:
- name: envoy.router
typed_config: {}
clusters:
- name: local_service
connect_timeout: 0.25s
type: strict_dns
lb_policy: round_robin
load_assignment:
cluster_name: greeting_service
endpoints:
- lb_endpoints:
- endpoint:
address:
socket_address:
address: 172.17.0.1
port_value: 8080
admin:
access_log_path: "/dev/null"
address:
socket_address:
address: 0.0.0.0
port_value: 8081
```

此配置包含多个部分，如下所述：

- `listeners` 部分指定 Envoy 正在监听我们容器的 `80` 端口。
- 监听器与一个 `filter_chain`（过滤器链）关联。该过滤器链包含一个第 7 层 HTTP 过滤器。
- 该过滤器有一个路由配置，匹配所有前往 `/greeting` 路径的域名。配置将所有此类请求路由到一个 `greeting_service`。
- `greeting_service` 位置由 `clusters`（集群）定义。它可用于定义服务的多个实例以及它们之间可能的负载均衡机制。在上面的配置中，我们在 `8080` 端口上运行服务。机器的 IP 地址指定了 Docker 网关的地址。我们可以使用以下命令确定 Docker 网关地址：

```
    $ docker network inspect bridge
    [
    {
    "Name": "bridge",
    "Id": "93196df71406f690bf83ba65d7556a4ba9fae676b828e578c53832f8b59608ef",
    "Created": "2019-05-30T07:42:54.43279813+05:30",
    "Scope": "local",
    "Driver": "bridge",
    "EnableIPv6": false,
    "IPAM": {
    "Driver": "default",
    "Options": null,
    "Config": [
    {
    "Subnet": "172.17.0.0/16",
    "Gateway": "172.17.0.1"
    }
    ]
    },
    // 为简洁起见已删除
    }
    ]
    ```

- 最后，Envoy 有一个 `admin` 服务，可用于获取统计信息、配置代理等。在上述配置中，admin 服务运行在容器的 `8081` 端口上。

现在，使用以下 Docker 命令运行带有上述配置的 Envoy：

```
$ docker run -v /home/rahul/Projects/envoy-conf:/envoy-conf -p 80:80 -p 8081:8081 -it envoyproxy/envoy-alpine envoy -c /envoy-conf/service-envoy.yaml
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:205] initializing epoch 0 (hot restart version=10.200.16384.127.options=capacity=16384, num_slots=8209 hash=228984379728933363 size=2654312)
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:207] statically linked extensions:
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:209]   access_loggers: envoy.file_access_log,envoy.http_grpc_access_log
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:212]   filters.http: envoy.buffer,envoy.cors,envoy.ext_authz,envoy.fault,envoy.filters.http.grpc_http1_reverse_bridge,envoy.filters.http.header_to_metadata,envoy.filters.http.jwt_authn,envoy.filters.http.rbac,envoy.filters.http.tap,envoy.grpc_http1_bridge,envoy.grpc_json_transcoder,envoy.grpc_web,envoy.gzip,envoy.health_check,envoy.http_dynamo_filter,envoy.ip_tagging,envoy.lua,envoy.rate_limit,envoy.router,envoy.squash
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:215]   filters.listener: envoy.listener.original_dst,envoy.listener.original_src,envoy.listener.proxy_protocol,envoy.listener.tls_inspector
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:218]   filters.network: envoy.client_ssl_auth,envoy.echo,envoy.ext_authz,envoy.filters.network.dubbo_proxy,envoy.filters.network.mysql_proxy,envoy.filters.network.rbac,envoy.filters.network.sni_cluster,envoy.filters.network.thrift_proxy,envoy.filters.network.zookeeper_proxy,envoy.http_connection_manager,envoy.mongo_proxy,envoy.ratelimit,envoy.redis_proxy,envoy.tcp_proxy
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:220]   stat_sinks: envoy.dog_statsd,envoy.metrics_service,envoy.stat_sinks.hystrix,envoy.statsd
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:222]   tracers: envoy.dynamic.ot,envoy.lightstep,envoy.tracers.datadog,envoy.zipkin
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:225]   transport_sockets.downstream: envoy.transport_sockets.alts,envoy.transport_sockets.tap,raw_buffer,tls
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:228]   transport_sockets.upstream: envoy.transport_sockets.alts,envoy.transport_sockets.tap,raw_buffer,tls
[2019-05-30 06:03:17.152][1][info][main] [source/server/server.cc:234] buffer implementation: old (libevent)
[2019-05-30 06:03:17.160][1][info][main] [source/server/server.cc:281] admin address: 0.0.0.0:8081
```

在上述 Docker 命令中，我们正在执行以下操作：



- `-v /home/rahul/Projects/envoy-conf:/envoy-conf`：`-v`选项将主机上的`/home/rahul/Projects/envoy-conf`目录挂载到容器内的`/envoy-conf`目录。
- `-p 80:80 -p 8081:8081`：`-p`选项将容器内的 80 和 8081 端口绑定到主机。
- `envoy -c /envoy-conf/service-envoy.yaml`：此 Envoy 命令运行配置文件中指定的配置。

该命令在 80 端口上运行 Envoy 代理，并将其绑定到本地主机的 80 端口。

### 验证服务

让我们通过访问`http://localhost/greeting/rahul`来验证服务。见图 2-15。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig15_HTML.jpg](img/483921_1_En_2_Fig15_HTML.jpg)

**图 2-15** 通过 Envoy 代理的问候服务

Envoy 现在是我们服务的代理。它正在监控对问候服务发出的所有请求。如果我们关闭问候服务并访问`http://localhost/greeting/rahul`，我们将收到 503 错误，而不是 404 错误。见图 2-16。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig16_HTML.jpg](img/483921_1_En_2_Fig16_HTML.jpg)

**图 2-16** Envoy 服务返回 503 错误

现在，让我们在 8081 端口上查找 Envoy 管理 UI，例如访问`http://localhost:8081/`。该界面使我们不仅能够查看代理的状态，还能对其进行修改。见图 2-17。

![../images/483921_1_En_2_Chapter/483921_1_En_2_Fig17_HTML.jpg](img/483921_1_En_2_Fig17_HTML.jpg)

**图 2-17** Envoy 管理 UI

我们可以在`/stats`路径下找到服务统计信息。还可以找到正在报告的熔断器统计信息。这些统计信息采用 Prometheus 格式，可以注入到 Prometheus 服务器中进行详细监控。

```
cluster.local_service.bind_errors: 0
cluster.local_service.circuit_breakers.default.cx_open: 0
cluster.local_service.circuit_breakers.default.cx_pool_open: 0
cluster.local_service.circuit_breakers.default.rq_open: 0
cluster.local_service.circuit_breakers.default.rq_pending_open: 0
cluster.local_service.circuit_breakers.default.rq_retry_open: 0
cluster.local_service.circuit_breakers.high.cx_open: 0
cluster.local_service.circuit_breakers.high.cx_pool_open: 0
cluster.local_service.circuit_breakers.high.rq_open: 0
cluster.local_service.circuit_breakers.high.rq_pending_open: 0
cluster.local_service.circuit_breakers.high.rq_retry_open: 0
```

在上一个配置中，我们基于 Envoy 构建了一个简单的前端代理。我们可以向配置中添加服务，以实现扩展和金丝雀部署。Envoy 是一个功能多变的框架，被用于 Ambassador、Istio 等各种工具中。此处旨在让您对 Envoy 有一个简要的了解。全面的 Envoy 知识超出了本书的讨论范围。

### 总结

在本章中，我们阐述了服务网格的必要性。本章首先介绍了微服务架构及其挑战。由于微服务架构是一个分布式系统，它容易陷入“分布式计算的谬误”。像 Netflix 和 Twitter 这样率先采用微服务架构的企业，已经构建了特定语言的框架来应对微服务的挑战。这些框架因面向语言，未能提供解决问题的简洁方案。接着，我们探讨了 Kubernetes 如何与服务网格协同，以语言中立的方式帮助应对这些挑战。我们还了解了服务网格提供的各种优势。在后续的探索中，我们使用 Sidecar 模式审视了服务网格的架构。本章以对 Envoy（事实上的 Sidecar 代理框架）的简要介绍作为结束。在下一章中，我们将深入了解 Istio 服务网格，并针对各种用例对其进行配置。

