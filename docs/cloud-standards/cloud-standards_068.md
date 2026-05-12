# CIMI 资源模型

CIMI 通过`Credentials`资源解决了这一问题，该资源可在创建`Machine`时使用。由于安全方案可能因提供商而异且随时间变化，`Credential`资源依赖于消费者发现提供商的安全扩展。一种简单的机制是让提供商和消费者协商一种`Credential`，该凭证允许消费者在新创建的机器上建立根访问权限。消费者管理员使用此`Credential`通过`Telnet`之类的协议访问机器。⁹

创建`Machine`的请求如果成功，将返回一个`Machine`资源 URI。消费者可以收藏此 URI，或者通过返回到云入口点并查询已实例化的`Machine`列表来获取它。对`Machine` URI 执行`GET`操作会返回`Machine`资源的表示形式。提供商会填充一些属性，包括`Machine`的启停状态。

`Machine`的启停状态是消费者管理属性的一个示例。如果`Machine`已停止，消费者可以通过向`Machine`的`operations`数组中的 URI 发送`POST`请求来启动它。`operations`数组中存在`start`动作 URI 表示该操作可用；换句话说，用户可以启动`Machine`。

对`Machine` URI 执行`GET`操作将显示`Machine`的新状态，如果操作成功，该状态将为“`started`”或某种其他启动状态。

___________

⁹ 此处不描述处理供应商扩展的过程，但 CIMI 入门指南通过一个获取创建凭证元数据的示例对此进行了说明。

这是 CIMI 中操作的一般模式。大多数资源都有一个`operations`数组，用于查询可用的动作。如果动作出现在数组中，则可以执行该动作。根据资源的状态，动作会在数组中出现和消失。

此模式的主要变体是当提供商返回`Job`资源的 URI 而不是对动作的`POST`请求的简单成功或失败时。`Job`实体对于消费者可能希望异步处理的长时间运行操作很有用。消费者可以跟踪`Job`以确定哪些操作处于待处理状态并关注其状态。您可以在“Jobs”部分找到更多关于`Job`的信息。

## Volumes

CIMI `Volumes`代表存储。它们在创建和使用方式上与`Machines`类似。与`Machines`一样，消费者从云入口点开始，选择一个`Volume`镜像和配置，然后使用它们来请求实例化一个`Volume`。就像创建`Machine`一样，可以使用模板来创建`Volume`。

当`Volume`首次被实例化时，无法使用它，因为无法向其读取或写入数据。要使其可用，必须将其与`Machine`或`Network`关联。将`Volume`与`Machine`关联的过程类似于启动或停止机器的操作，尽管中间步骤有所不同。要将`Volume`与`Machine`关联，消费者查看`Machine`的`Volume`集合资源的表示形式，该资源包含`add`操作的 URI。然后，消费者将`Volume URI` `POST` 到`Volume`集合的“`add` URI”资源。如果`POST`成功，则建立`Machine`和`Volume`之间的关联。消费者可以通过对`Machine`的`Volume`集合执行`GET`操作来验证`add`操作是否成功，该操作将在列表中返回新的`Volume`。

## Network

CIMI `Network`资源比其他 CIMI 资源更复杂。从根本上说，它们是传输网络的抽象，涉及网络接口、地址和连接路由，但不涉及物理实现。

指定 CIMI `Network`的资源有：`Network`、`Network Port`、`Address`和`Forwarding Group`（图 11-2）。

CIMI `Network`是传输层广播域的抽象。换句话说，在 CIMI 网络上的机器可以通过单个广播到达。CIMI `Virtual Switch Port`是交换机端口的抽象。一个`Network`可以有许多`Virtual Switch Ports`。CIMI `Address`表示由消费者请求或由提供商分配的 IP 地址。`Addresses`与其他资源（通常是`Machines`）相关联。`Routing Group`是相互路由的`Networks`组。一个`Network`最多参与一个`Routing Group`，但其他实体（如`Machines`）可能在多个`Routing Group`中。该标准警告说，如果管理不当，多个`Routing Group`可能导致安全异常。

云入口点是访问 CIMI 网络资源的起点。它具有`Networks`、`Ports`、`Addresses`和`Forwarding Groups`的 URI 集合。

![images](img/9781430241102_Fig11-02.jpg)

**图 11-2.** 一个 CIMI 网络

## Monitoring

CIMI 监控资源包括`Job`、`Meter`和`Event`。

### Jobs

如前所述，`Jobs`与 CIMI 操作相关。消费者可以查询`Job`资源以确定操作的状态。它们对于提供商是可选的，但如果提供商支持`Jobs`，CIMI 要求提供商统一支持它们。这意味着提供商必须为每个改变状态的操作公开一个`Job`。

`Job`的存在并不要求资源在`Job`完成时处于任何特定状态。例如，一个`Machine`创建动作可能会终止，导致`Machine`被实例化但未能完全符合提供的配置。为了帮助解决失败`Job`后可能出现的系统状态问题，`Job`资源包含一个受影响实体列表。无论`Job`如何终止，提供商都有义务完整且正确地填写此列表。从受影响实体列表中，消费者可以评估系统状态。

`Jobs`可能具有包含父`Job`和子`Job`的复杂结构。云入口点有一个`Job`集合，消费者可以使用它来查找`Job`并检查其状态。

### Meters

CIMI `Meters`监控系统的健康和性能。`Meters`具有目标和`Aspects`。`Aspects`表示要测量资源的哪个方面，例如 CPU 使用率。`Aspects`由表示为 URI 的限定名称表示。¹⁰ CIMI 提供了一小组`Aspects`，例如用于 CPU 使用率的`www.dmtf.org/cimi/aspect/cpu`，但预计提供商会扩展此列表。`Meters`还具有详细说明计量器特性的属性，例如采样频率、采样持续时间等。采样的结果存储在`Meter`资源中。`Meters`从云入口点进行管理和创建。

### Events

与大多数其他 CIMI 资源不同，`Event`资源是由提供商（而非消费者）创建的。`Events`可以表示提供商跟踪并可能希望向消费者公开的任何信息。一个`Event`包含时间戳、严重性指示、类型、内容和结果。建议的结果值范围包括`Pending`、`Success`到`Failure`。云入口点有一个`Event Logs`集合，用于访问和跟踪`Events`。

## System



