# 11. Kubernetes 深入探索

本书的目标并非成为一本完整的参考手册，而是让你快速掌握 Kubernetes 的工作原理，以便你能在自己的组织中轻松使用 Kubernetes。本书至此所奠定的基础，应该能让你利用标准的 Kubernetes 参考资料轻松理解和应用其他 Kubernetes 概念。在本章中，我们将介绍一些额外的 Kubernetes 概念和特性，你可能值得为了自己的集群而进一步探索它们，但我们不会像之前那样提供同等详细程度的阐述。



## 11.1 集群命名空间

随着集群规模的增长，将集群的各个部分至少在逻辑上相互隔离就变得非常重要。命名空间允许你将 Kubernetes 资源分组在一起。

Kubernetes 中的一切都在命名空间内发生。到目前为止，我们一直在使用默认的命名空间，它的名字就叫`default`。要创建一个新的命名空间，我们可以使用一个非常简单的 YAML 清单，如图 11-1 所示。

![](img/535797_1_En_11_Fig1_HTML.png)

一段用于创建命名空间的程序代码，包含`apiVersion`、`kind`、`metadata`和`name`。

**图 11-1** 创建命名空间：`namespace.yaml`

这将创建一个名为`my-namespace`的命名空间。现在，可以通过在对象的`metadata`中指定`namespace`键，在此命名空间内创建 Kubernetes 对象。

默认情况下，`kubectl`使用`default`命名空间。但是，我们可以通过在任意命令后添加`-n NAMESPACE`标志来让`kubectl`显示不同的命名空间，或者添加`-A`标志来显示所有命名空间中的对象。

所有服务名称在 CoreDNS 中存储为`SERVICE.NAMESPACE.svc.cluster.local`，而你的 Pod 会被设置为首先在其自身命名空间的`NAMESPACE.svc.cluster.local`内查找主机名，然后才在`svc.cluster.local`中查找。因此，在一个命名空间内，Pod 默认会在其自身命名空间中查找裸服务名称，而不会去查找定义在其他命名空间中的服务。但是，Pod 可以通过在要查找的 DNS 名称中添加命名空间名称来访问**任何**命名空间上的服务名称。所以，如果我们处于`my-namespace`命名空间中的某个 Pod 内，但想要找到在`default`命名空间中定义的`database-service`服务，我们只需在 DNS 中查找`database-service.default`即可。

我们还可以使用`ExternalName`服务将定义在其他命名空间中的服务映射到我们自己的命名空间中。如第 8 章所述，`ExternalName`服务本质上是为我们的集群定义了一个`CNAME`，这样 Pod 就可以像引用集群内部定义的服务一样来引用外部服务。因此，在这里，你只需为服务的完整集群 DNS 名称（例如上面提到的`SERVICE.NAMESPACE.svc.cluster.local`）创建一个`ExternalName`即可。

此外，Kubernetes 还提供了向命名空间添加资源限制和权限的机制。你可以指定某个集群用户仅被授予对特定命名空间的权限。因此，命名空间既可以用于逻辑上分离集群的各个部分，也可以用于控制不同的部分。

如何决定使用命名空间取决于你的集群组织方式。对于小型集群，仅使用默认命名空间就完全足够了。但是，如果你有一个大型应用程序，有时，如果较大的组件被单独考虑并放入它们自己的命名空间中，则更容易管理。通常，将应用程序中单个逻辑“单元”的各个部分放在同一个命名空间中是最合理的做法。此外，由 Helm（参见第 11.2 节）等系统外部管理的组件也经常被放置在它们自己的命名空间中，以尽量减少集群管理员需要考虑它们的工作量。

## 11.2 Helm

虽然 YAML 清单文件非常适合维护基本的 Kubernetes 配置，但有些人希望获得更强大的功能。YAML 文件的问题在于它们是配置文件，因此不如实际代码那么强大。虽然 ConfigMap 提供了很大的灵活性，但它们无法做到所有可能的需求。此外，向集群添加外部特性有时需要额外的工作。如果一个服务需要大量的配置和协调才能启动，那么它可能不像仅仅指定一个要运行的容器镜像那么简单。

由于这些问题，Helm 被开发出来，它既是 Kubernetes YAML 模板引擎，也是一个包管理器。Helm 允许定义复杂的服务，称为“Helm Chart”，可以以最小的麻烦轻松安装和配置。

例如，虽然我们在第 10 章中的数据库通过单个 Pod 运行整个数据库而得到了简化，但大多数数据库设置都包括主服务器、副本服务器和连接池，它们都紧密联系在一起。虽然使用普通的 Kubernetes YAML 进行设置需要相当多的功夫，但使用 Helm Chart，你可以简单地说“我想要一个 PostgreSQL 数据库”，就能让该服务轻松启动并运行。

安装 Helm 很简单，但在每个平台上有所不同。它是一个客户端工具，这意味着它本身不需要任何集群资源即可运行。要安装一个服务，你只需要两个步骤：(1) 添加包含你想要的 Chart 的仓库（如果你之前没有添加过），以及 (2) 告诉 Helm 安装该 Chart。对于前面提到的数据库服务，命令如下：

```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-postgres-release bitnami/postgresql-ha \
--set postgresql.replicaCount=3
```

这将在你的集群中创建一大堆 Kubernetes 对象。它会创建运行数据库集群所需的 Pod、Service、Secret、ConfigMap、PVC 以及其他类型的资源。你可以识别由此命令创建的对象，因为它们都将使用标签`app.kubernetes.io/instance`，且其值被设置为`my-postgres-release`。连接到数据库的实际接入点将通过名为`my-postgres-release-postgresql-ha-pgpool`的服务。这将使用 PGPool 根据事务是只读还是读写来自动在主数据库和副本数据库之间切换。如果你不喜欢这个服务名称太长，你可以创建一个`ExternalName`服务来为你提供一个更短的名称。

然而，`helm install`命令与我们试图通过将集群代码放在 YAML 清单文件中来避免的各个`kubectl`命令具有相同的缺点。本质上，我们失去了将集群状态保存在一个由版本控制的文件中的能力。

但是，Helm 提供了一种替代方案。与其使用`helm install`，不如使用`helm template`，它会输出一个 YAML 文件，其中包含 Helm 想要进行的 Kubernetes 更改，然后你可以将其保存在集群的代码仓库本地，并像处理所有其他 YAML 清单文件一样使用`kubectl apply`来应用它。因此，你可以将上面的`helm install`命令替换为以下命令：

```
helm template my-postgres-release bitnami/postgresql-ha \
--set postgresql.replicaCount=3 > database.yaml
kubectl apply -f database.yaml
```

这会在本地创建一个名为`database.yaml`的文件，该文件存储了`helm`生成的集群配置，然后像往常一样应用它。在我看来，这是一种更好的 Kubernetes 集群维护方法。它允许你完全了解集群上正在安装的内容，可以根据需要进行更改，并将所有内容保存在版本控制系统中。

无论如何，Helm 允许你快速地向集群添加标准化服务。这里，我们安装了一个数据库系统。你可能还想添加一个队列系统、一个自动化服务器、一个兼容 S3 的对象服务器、一个 WordPress 服务器或许多其他云服务中的任何一种。你甚至可以创建自己的 Helm Chart。

有关 Helm 的更多信息，请访问网站[`https://helm.sh`](https://helm.sh)。



## 11.3 容量管理与自动伸缩

`Autoscaling`（自动伸缩）是指能够根据负载增加向 `Deployment` 添加 `Pod`，或根据负载减少移除 `Pod`。无论哪种情况，目标都是使集群资源与实际处理负载所需的资源相匹配。就个人而言，虽然我觉得 `autoscaling` 很有用，但它实际上有些被高估了。不过，无论你是否进行 `autoscaling`，本节还将讨论其他通常重要的容量管理技术。

一般来说，无论你是否启用了 `autoscaling`，你都应该了解集群的容量需求。然后，无论你是手动设置资源还是通过 `autoscaling` 设置资源，差别都不大。手动伸缩 `Deployment` 只需更改其 YAML 清单中的 `replicas` 值，然后运行 `kubectl apply`。

要进行 `autoscaling`，你需要伸缩两样东西——`Pod` 的数量和 `Node` 的数量。伸缩 `Pod` 是必要的，因为如果没有更多的 `Pod`，无论集群多大，你实际上并没有使用更多的集群资源。然而，归根结底，这些 `Pod` 必须在 `Node` 上运行。如果 `Node` 容量耗尽，你就只是没有容量了。

`Pod` 的自动伸缩在 Kubernetes 内部通过 `HorizontalPodAutoscaler` 对象处理，而 `Node` 的自动伸缩则非常特定于集群。在 Linode 上，你可以通过 Linode Kubernetes 管理面板，只需点击 `Node` 池旁的“Autoscale Pool”按钮，启用该功能，并设置在 `Node` 池中运行的最小和最大 `Node` 数量，即可自动伸缩 `Node`。

`Pod` 自动伸缩需要四个条件：

1.  一个运行中的 metrics server（指标服务器）
2.  集群上安装了 `metrics.k8s.io` API
3.  在 `Pod` 上设置了资源限制
4.  有一个用于管理实际伸缩操作的 `HorizontalPodAutoscaler`

首先，我们将研究如何运行指标服务器。值得庆幸的是，指标服务器*同时也*为我们的集群提供了 `metrics.k8s.io` API，因为 Linode 集群默认并未安装它。可以使用 Helm 通过以下命令安装指标服务器：

```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-metrics-server bitnami/metrics-server \
--set apiService.create=true \
--set "extraArgs[0]=--kubelet-preferred-address-types=InternalIP" \
--set "extraArgs[1]=--kubelet-insecure-tls"
```

不同的集群需要不同的参数，但这些参数适用于 Linode。设置 `apiService.create=true` 就是用于创建 API 的。`extraArgs` 设置告诉指标服务器如何连接到集群以获取信息。

接下来，你需要在 `Pod` 上设置使用限制，以便它们衡量自身距离这些限制有多近。这是在 `Pod` 容器模板的 `resources`/`limits` 部分完成的。你可以添加一个 `cpu` 子键，它表示视为 100% 使用率的“虚拟 CPU”数量（一个虚拟 CPU 大致相当于 `Pod` 运行的 `Node` 上的单个 CPU 核心）。

以下是一个示例代码片段，展示了如何修改图 10-9（我们的留言板 API `Deployment`），使得 `Pod` 模板中的主容器可以设置 CPU 资源限制为 CPU 的 10%：

```
containers:
- name: api-container
  image: johnnyb61820/k8s-example-api-private
  resources:
    limits:
      cpu: 0.1
```

请注意，根据我们的设置，你*绝不应该接近* CPU 限制为 1 的情况。这样思考——`Pod` 必须在 `Node` 上被调度，而 `Node` 除了运行 `Pod` 之外还需要做其他事情。因此，如果你有一个单 CPU 的 `Node`（就像我们的那样），它不可能运行一个可能使用完整 CPU 资源的 `Pod`。因此，Kubernetes 甚至不会尝试调度它。^(³³)

最后，你需要创建一个 `HorizontalPodAutoscaler` 对象。这些自动伸缩器将监控单个 `Pod` 上的利用率（由我们前面定义），并判断一个工作负载（例如，一个 `Deployment` 或 `StatefulSet`）是否需要部署更多的 `Pod`。图 11-2 展示了一个 `HorizontalPodAutoscaler` 的示例，它被设置为基于其 `Pod` 的 CPU 利用率来自动伸缩 `Deployment`，这会在利用率达到 50% 目标时触发 `Pod` 伸缩。

![](img/535797_1_En_11_Fig2_HTML.png)

水平 Pod 自动伸缩器的程序代码。它包含 `apiVersion`、`kind`、`metadata`、`name`、`spec`、`scale target ref`（伸缩目标引用）、`min replicas`（最小副本数）、`max replicas`（最大副本数）、`type`（类型）、`resource`（资源）、`target`（目标）和 `average utilization`（平均利用率）。

**图 11-2** 一个自动伸缩器示例：`autoscale.yaml`

`HorizontalPodAutoscaler` 使用的算法如下：

![ $$ \textrm{期望副本数}=\textrm{向上取整}\left(\frac{\textrm{当前副本数}\times \textrm{当前度量值}}{\textrm{期望度量值}}\right). $$ ](img/535797_1_En_11_Chapter_TeX_Equ1.png)

(11.1)

这里，“c”代表“当前值”，“d”代表“期望值”，同时应用于副本数和度量值。所以，让我们想象以下场景：你将 CPU 利用率设置为 `0.1`，目标是 50% 利用率（即 `0.05` 利用率），当前运行着三个副本，它们的平均利用率为 `0.075`。副本数量计算公式将是 ![ $$ \textrm{向上取整}\left(\frac{3\times 0.075}{0.05}\right)\to 5 $$ ](img/535797_1_En_11_Chapter_TeX_IEq1.png)。因此，`HorizontalPodAutoscaler` 会启动另外两个额外副本，除非这超过了其最大计数。该算法本身每五分钟运行一次，以防止“抖动”（不断地启动和销毁 `Pod`）。

如果你的集群开启了 `Node` 自动伸缩功能，集群甚至会添加或移除 `Node` 以适应你的 `Pod`。



## 11.4 DaemonSets（守护进程集）

通常情况下，Pod 由 Kubernetes 自身调度以最佳利用集群资源。但有时，你可能特别希望某些程序运行在*每个*节点上。例如专用的节点监控工具、日志收集工具、网络工具或存储工具。

DaemonSet 的另一个有趣应用场景是缓存服务。在图 10-5 中，我们为整个集群配置了单个 Memcache 实例。但还有其他的实现方式。我们可以将 Memcache 配置为消息看板 API 主 Pod 内的一个 sidecar 容器，这样每个此类 Pod 就同时包含了消息看板 API 和缓存服务器。然而，一个更有趣的配置是让每个*物理节点*都有一个缓存服务器。将 Memcache 部署转换为 DaemonSet 即可实现这一点。

要实现这一点，你只需对图 10-5 中的配置做三处小修改：

1.  在 `memcache-deployment` 中，将 `kind` 从 `Deployment` 改为 `DaemonSet`。
2.  删除 `replicas` 字段。
3.  在 `memcache-service` 的 `spec` 中，添加字段 `internalTrafficPolicy` 并将其设置为 `Local`。

由于我们没有更改 Service 的名称，如果你对新配置执行 `kubectl apply`，它将自动生效。由于 Memcache Service 是一个 ClusterIP 服务，这并不会改变消息看板 API Pod 与 Memcache Service 通信的方式。`internalTrafficPolicy` 字段告诉 Kubernetes 将对该服务的请求仅路由到与发出请求的节点*相同*节点上运行的 Pod。这实现了该想法的“魔法”效果，但存在一定风险：如果在本地节点上找不到该服务的实现，它将丢弃流量。由于工作负载是 DaemonSet，此机制可以正常工作；但如果你将来将工作负载改回 Deployment，请务必删除该行或将其改回 `Cluster`。

请注意，由于新的 `kind` 已更改，如果你之前已在集群中安装了旧的 Deployment，则需要将其删除，因为它已不再适用。另外请注意，之前只有一个缓存服务器意味着缓存数据永远不会不一致。而这里拥有多个缓存服务器可能意味着，在缓存过期（大约 15 秒）之前，结果可能不会立即可见。

## 11.5 Jobs（任务）

几乎每个云环境中都有在正常请求/响应周期之外运行的进程。例如转码视频、运行月度计费周期以及执行大规模数据迁移，这些都是在集群上发生的事情，但不符合传统的 Deployment 概念。这些通常通过 Jobs 或 CronJobs 来处理。

Job 与我们考虑过的其他工作负载类型不同，因为它们是*应该*完成的。然而，Kubernetes 需要知道 Pod 是否成功执行，以便判断是否需要重新运行该 Job。为此，Kubernetes 使用 Pod 的退出状态码。如果返回状态码零，则视为成功完成。任何其他状态码均被视为失败。失败时，根据你的 `restartPolicy` 设置，Kubernetes 要么重新运行 Pod（如果设置为 `OnFailure`），要么仅报告 Pod 已终止（如果设置为 `Never`）。如果你希望防止失败的代码无限重启，还可以指定一个 `backoffLimit`。

一个简单的 Job 仅包含一个名称和一个 Pod 模板。图 11-3 展示了一个运行掷骰子镜像的 Job。如果你 `kubectl apply` 此 YAML 清单文件，它将创建一个 Job，运行 Pod，然后在 Job 被删除前保留已停止的 Pod，以便你可以检查日志。请注意，如果你想再次运行该 Job，需要先删除并重新创建它。

![图 11-3 的图片描述文字：一个简单 Job 的程序代码，包含 api version、kind、metadata、name、spec、restart policy、containers 和 image。](img/535797_1_En_11_Fig3_HTML.png)

图 11-3：简单 Job 示例：`simple-job.yaml`

如果一个 Job 需要启动同一个 Pod 的多个副本（例如，为了并行处理任务队列），你可以在顶层 `spec` 下设置一个 `parallelism` 键，其值为你想要的副本数量。当所有 Pod 都已退出，并且其中至少有一个 Pod 以成功状态码退出时，该 Job 将被视为“完成”。除了并行运行，你还可以使用 `completions` 代替 `parallelism` 来指定一个 Job 按顺序连续运行多次。这只是指定了 Job 需要成功完成的次数。

要定期按计划运行一个 Job，你应该使用 CronJob。如果你不熟悉它，“Cron” 是 Unix 系统的任务调度服务，这种工作负载的名称即来源于此。本质上，CronJob 会持续创建 Jobs。就像 Deployment 会根据模板创建多个 Pod 一样，CronJob 会根据时间表，按照模板创建新的 Jobs。

图 11-4 展示了一个简单 CronJob 的代码。它包含几个新的键（仅前两个是必需的）：

![图 11-4 的图片描述文字：一个程序代码描述了一个简单的 CronJob。它包含 apiVersion、kind、metadata、name、spec、schedule、job template、concurrency policy、restart policy、containers 和 image。](img/535797_1_En_11_Fig4_HTML.png)

图 11-4：简单 CronJob 示例：`simple-cron-job.yaml`

*   `schedule`：指定运行时间。
*   `jobTemplate`：用于创建新 Job 对象的模板。
*   `concurrencyPolicy`（设置为 `Allow` 或 `Forbid`）：指定如果之前启动的 Job 仍在运行，是否允许新的 Job 运行。
*   `successfulJobsHistoryLimit` 和 `failedJobsHistoryLimit`：告知 Kubernetes 在自动清理（删除）旧的（已完成或失败的）Job 之前，应保留多少个 Job。

`jobTemplate` 的内容与 Job 的预期格式一致，你可以通过将其与图 11-3 对比看出。`schedule` 字段的格式如果你不熟悉 Unix Cron 系统，可能会觉得有些奇怪。它本质上有五个字段：分钟（0–59）、小时（0–23）、月份中的日期（1–31）、月份（1–12）和星期几（0–6，周日到周六）。你需要指定 Job 是否*允许*在这些时间点上运行。由于我们为每个值都指定了 `*`，这意味着它每分钟运行一次（即允许它在所有月份、所有日期、所有小时的所有分钟运行）。所以，如果我想让某个任务每小时整点运行一次，我会将其指定为 `"0 * * * *"`。本质上，我只允许它在第零分钟运行，但其他所有条件都可以是任意值。如果我想让某个任务在每周三的下午 2:45 运行，我会将其指定为 `"45 2 * * 3"`。

请注意，在某些情况下，调度器可能会多次调度同一个 Job。你应该编写代码以允许这种可能性。



## 11.6 集群安全

关于 Kubernetes 安全的专著已有不少，我们不会试图在此用短短一节重复这些内容。不过，了解 Kubernetes 安全的基本工作原理依然至关重要。Kubernetes 安全的核心是 **角色**（Role），它定义了 Kubernetes 网络中的一组权限。这种以角色为核心的机制通常被称为 **RBAC**，即“基于角色的访问控制”。

一个 `ClusterRole` 包含角色的名称以及一系列规则，用于告知 Kubernetes 该 `ClusterRole` 授予了访问集群中哪些部分的权限。每条规则包含：(a) 该规则涉及的 API 组数组（`apiGroups`），(b) 要授予权限的 Kubernetes 资源列表（`resources`），(c) 用户可对这些资源执行的操作列表（`verbs`），有时还包括 (d) 用户有权访问的资源内具体命名对象的列表（`resourceNames`）。

回想一下我们的 YAML 对象，它们都有一个格式为 `GROUP/VERSION` 的 `apiVersion`。这个语法中的 `GROUP` 就是 API 组。如果是核心 API 组（即仅有 `v1` 的那个），则应将组指定为 `""`。资源应简单命名为全小写的复数形式字符串，代表该资源，例如 `services`、`configmaps`、`deployments`，或者用 `ResourceAll` 代表所有资源。最后，操作（即 *verbs*）是可以在资源上执行的动作。常见操作有 `get`、`list`、`create`、`update`、`patch`、`watch`、`delete` 和 `deletecollection`。动词 `VerbAll` 代表所有操作。另一种独立的对象类型 `Role`，与 `ClusterRole` 完全相同，但存在于特定的命名空间内。^((35))

一个 `ClusterRoleBinding`（如果位于命名空间内则为 `RoleBinding`）将 `ClusterRole`/`Role` 分配到一个“主体”列表。`subject` 可以理解为一种类似用户的对象。`subject` 有一个 `kind` 字段，可以设置为 `ServiceAccount`、`User` 或 `Group`。它还有一个 `name` 字段，用于指明引用的是哪个账户（区分大小写）。对于 `ServiceAccounts`，它还有一个 `namespace` 字段，用于指明该 `ServiceAccount` 定义在哪个命名空间中。

Kubernetes 用户可分为两种基本类型：`ServiceAccounts`（在 Kubernetes 内管理）和 `Users`（由第三方管理）。通常，集群管理员通过第三方插件进行身份认证，这些插件会授予用户一个 TLS 证书，证书中包含了用户在系统中的用户名以及所属的用户组。这使得 Kubernetes 管理员在登录集群时可以使用他们自己的公司登录凭据。Kubernetes 有一个标准认证插件，支持使用 OpenID Connect 进行认证，也可以构建自定义插件以连接其他第三方认证服务。认证通过后，用户将收到一个证书，其中声明了他们的用户名和组成员身份。Kubernetes 会直接信任经过正确签名的证书上的用户和组名。因此，`User` 和 `Group` 对象并不在 Kubernetes 内部管理。`ClusterRoleBindings` 和 `RoleBindings` 仅通过名称引用它们，名称需要与证书上显示的内容完全一致。

`ServiceAccount` 被 Kubernetes 用来使应用能够访问 Kubernetes API。本质上，它允许运行在 Pod 上的应用向 Kubernetes 系统验证自身身份。`ServiceAccounts` 与其他所有 Kubernetes 对象一样，通过 YAML 清单文件进行维护。`ServiceAccounts` 本身基本上只是一个名称。

图 11-5 展示了一个 `ServiceAccount`，它拥有一个允许其列出 Pod 和服务的角色。

![](img/535797_1_En_11_Fig5_HTML.png)

展示服务账户配置的程序代码。它包含元数据、规则、主体以及带有一些指令的 `roleRef`。

图 11-5

示例服务账户配置：`my-service-account.yaml`

只需在 Pod 或 Pod 模板规约中添加字段 `serviceAccountName`，并引用已创建的 `ServiceAccount`，即可将 `ServiceAccounts` 分配给 Pod。当 Pod 在 `ServiceAccount` 下运行时，Kubernetes 会在 Pod 上创建一个目录 `/run/secrets/kubernetes.io/serviceaccount`，其中包含三个用于访问 Kubernetes API 的文件：`token`（Pod 用于向 Kubernetes 认证自身的令牌）、`namespace`（服务账户应使用的默认命名空间）以及 `ca.crt`（Pod 用于验证 Kubernetes 的证书）。

我不打算提供关于使用 Kubernetes API 的完整教程，但如果你将此服务账户应用于 `mboard-api-deployment` 的 Pod 模板规约，就可以登录到该 Pod（参见附录 C.2），并执行以下命令来列出 Kubernetes API 的相关信息。^((36))

```
SVC_ACCT_PATH=/run/secrets/kubernetes.io/serviceaccount
TOKEN=$(cat ${SVC_ACCT_PATH}/token)
CERT_PATH=${SVC_ACCT_PATH}/ca.crt
curl --cacert $CERT_PATH -H "Authorization: Bearer ${TOKEN}" \
https://kubernetes.default/api
```

`curl` 命令的第一部分应出现在每个请求中，因为它执行 Pod 与 Kubernetes API 之间的双向认证。要访问的 URL 有两种基本结构——一种用于核心 API 资源（其 `apiVersion` 中没有组名的资源），另一种用于其余资源。可通过以下 URL（全部写在一行）访问核心 API 资源：

```
https://kubernetes.default/api/APIVERSION/namespaces/NAMESPACE/
RESOURCE/NAME
```

因此，要获取关于 `mboard-api-service` Service 的信息，由于 Services 属于核心 API，我们将访问以下 URL（全部写在一行）：

```
https://kubernetes.default/api/v1/namespaces/default/
services/mboard-api-service
```

如果没有指定资源中特定的命名对象，可以省略 `NAME`。使用单词 `default` 来使用默认命名空间。对于在组内定义的 API 资源，可以通过以下 URL 结构（全部写在一行）访问：

```
https://kubernetes.default/apis/APIGROUP/APIVERSION/namespaces/
NAMESPACE/RESOURCE/NAME
```

最后，有两种情况可以省略 URL 中的 `namespaces/NAMESPACE` 部分：一是列出所有命名空间中的所有对象时（此时 `NAME` 也省略），二是访问 *不能* 有命名空间的资源时，例如 Nodes。



## 11.7 定制化 Kubernetes

这个话题远远超出了本书的讨论范围，但我还是想指出，Kubernetes 具备可扩展的能力。扩展 Kubernetes 主要有两种方式，它们可以单独使用，也可以结合使用：

- 添加控制器
- 添加新的资源类型

控制器本质上是一个在服务账户中运行的 `Pod`，它会根据访问 Kubernetes API 时发现的信息执行自定义操作。控制器通常以循环方式运行，检查 Kubernetes API 以获取集群配置，并根据其编程逻辑，确保集群的期望状态与控制器所要求的状态一致。

我们之前看到的许多 Kubernetes 对象都由控制器管理。当你发布一个 `Deployment` 时，会有一个控制器在监视该 `Deployment` 的资源。当 `Deployment` 发生变更时，控制器会检查需要对 `ReplicaSet` 进行哪些更改，以使集群达到预期状态。

想象一下控制器的样子：假设我们想要一个确保 `Pod` 最大存活时间的功能。这个功能可以通过在 Pod 上添加一个标签（例如 `podMaximumLifespan`）来启用，并将其设置为我们希望 Pod 存活的秒数。然后，控制器只需在一个无限循环中运行，每次查询 Pod 列表。每次循环时，它会检查每个 Pod 是否带有 `podMaximumLifespan` 标签。如果有，它会将 Pod 的年龄与指定的寿命进行比较，如果 Pod 太旧，则将其终止。这种类型的行为可以通过一个指定了 `ServiceAccount` 的普通 `Deployment` 作为 Pod 进行部署。

而通过添加新资源，这一过程可以变得更有趣。添加资源本质上就是添加一种新的 YAML 清单文件类型，此类文件可以保存到集群中。这是通过向集群添加 `CustomResourceDefinition` 来实现的。添加 `CustomResourceDefinition` 会在 Kubernetes API 中自动创建用于访问这些资源的新的端点。

仅添加资源本身除了创建一个存放 YAML 数据的存储桶外，不会做任何其他事情。真正有趣的是，当控制器读取新创建的 API 端点并根据这些新资源类型执行操作时。例如，你可以创建一种名为 `MessageQueue` 的资源类型，它可以在集群中创建并配置一个消息队列服务。具体细节由控制器处理，集群管理员只需定义他们想要什么。控制器会持续监视 API 的变化，然后将集群调整到与新请求一致的状态。它还会检查集群本身是否偏离了期望配置（例如，Pod 是否意外终止），并尝试将集群恢复到其配置所指定的状态。为了提高这些操作的效率，Kubernetes API 提供了一个 `watch` 操作，你可以使用它来仅接收集群配置变更的数据。当一个控制器与 `CustomResourceDefinition` 结合时，通常被称为“operator”。

此外，Kubernetes 还引入了“变更准入控制器”的概念，它允许你修改添加到 Kubernetes 中的规范部分。例如，这允许你自动向 Pod 定义中添加容器边车。例如，如果你想自动向所有 Pod 添加一个日志记录容器，你可以使用这样的控制器来接收所有传入的 Pod 定义，并修改它们以自动添加日志记录容器。

## 11.8 附加信息

本书的附录包含了许多关于 Kubernetes 的附加信息，这些内容不太适合放在本书的主线中。建议你阅读附录，以了解更多关于 Kubernetes 更专业领域的知识。

## 11.9 总结

在本章中，我们学习了以下内容：

- 集群资源可以分组到命名空间中，这既可用于组织管理，也可用于一定程度的安全隔离。
- Helm 提供了一种从模板创建 YAML 规范并将其安装到集群中的方法。
- Pod 资源使用量可以通过设置资源限制来约束。
- 如果 Pod 的资源使用受到限制，则可以使用 `HorizontalPodAutoscaler` 修改由 `ReplicaSet` 启动的 Pod 数量，但这需要在 Kubernetes 集群上进行一些额外的配置。
- 如果你的集群提供商支持，集群中的节点数量也可以自动扩缩容。
- `DaemonSets` 可用于强制在每个节点上运行一个 Pod，这可以用于提供节点本地的缓存机制。
- Job 可用于运行一次性执行的容器实例，直到完成。
- `CronJobs` 是根据模板按计划时间表创建的 Job。
- 可以通过角色和角色绑定为集群提供安全性。
- 可以通过 `ServiceAccounts` 授予 Pod 访问 Kubernetes API 的权限，这会创建一个可用于 API 访问的证书和令牌。
- Kubernetes API 在集群中可通过 `kubernetes.default` 服务访问。
- 可以通过提供控制器（根据 Kubernetes API 修改集群状态的 Pod）和/或 `CustomResourceDefinitions`（本质上是自定义的 Kubernetes 资源）来定制 Kubernetes。
- 附录包含了关于 Kubernetes 各个方面的额外信息，可能对你有所帮助。

脚注
1 2 3 4

