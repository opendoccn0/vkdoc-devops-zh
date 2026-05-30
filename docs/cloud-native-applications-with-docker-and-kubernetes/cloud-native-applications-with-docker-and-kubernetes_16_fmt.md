# Memcache 服务

我们计划在集群中部署的第一个系统是 Memcache 系统，原因很简单：它的配置与部署最为直接。Docker Hub 为许多常用应用提供了公共容器，你可以直接在集群中使用这些容器。有好几个可用的 Memcache 公共容器镜像，但我们将使用“官方”镜像，它就叫做 `memcached`。

大多数标准容器镜像都提供配置选项，允许你自定义其行为。这些选项通常可以通过环境变量、挂载到容器中的卷内的额外文件来指定，或者通过命令行选项来指定（在容器命令部分指定这些选项即可）。对于 `memcached` 镜像，我们可以指定一个运行命令，并在需要时使用不同的参数来运行 `memcached` 守护进程。不过，就我们的目的而言，只需要使用默认配置即可。

图 10-5 展示了该服务的配置。它由一个清单文件组成，包含两个 YAML 文档——`Deployment` 和 `Service`。对于 `Deployment`，我们只想运行一个 Pod，这样当我们刷新缓存时，就不会有过时数据残留在另一台服务器上。^((24)) 即使只管理一个 Pod，我们也要使用 `Deployment`，因为 `Deployment`（及其生成的 `ReplicaSet`）负责保持 Pod 运行和活跃，在 Pod 故障时重启它，并在配置更改时优雅地迁移到新配置。此外，即使只有一个 Pod（因此不需要负载均衡），我们也需要一个 `Service`，因为其他 Pod 需要以此来定位缓存服务。

![](img/535797_1_En_10_Fig5_HTML.png)

一个用于 Memcache 服务的程序代码，包含 `apiVersion` 为 `apps/v1`、`kind` 为 `deployment`、`metadata` 的 `name` 为 `memcache-deployment`，以及 `apiVersion` 为 `v1`、`kind` 为 `service`、`metadata` 的 `name` 为 `memcache-service`。

**图 10-5** Memcache 服务：`memcache.yaml`

`Deployment` 的配置相当简单。它包含一个名称、副本数量、用于识别受管理 Pod 的选择器，以及描述各个 Pod 样貌的模板。在整个集群中，我们只使用一个标签进行所有管理：`component`。请记住，在大多数情况下，标签可以随意定义，在 Kubernetes 中并无特殊含义。我们可以随意命名标签并设置其值。这里，我们将 `component` 标签设置为 `memcache`。

容器的名称设置为 `memcache`，但对于单容器 Pod 来说，名称实际上并不重要。`image` 是最重要的部分，它设置了容器镜像。我们使用的是 `memcached` 镜像，这是一个“官方”镜像，因此无需在此指定用户。`ports` 列出了容器暴露的端口。这实际上只是文档说明，在容器内并不执行任何操作。可以省略它，但了解我们关心容器上的哪些端口非常有用。

`Service` 的定义也很直接。`Service` 的 Pod 由 `selector` 定义，`ports` 列表则告诉 `Service` 应该转发哪些端口。除了 `port` 键，端口定义还可以包含 `protocol` 键，以便启用 UDP 或 STCP 等其他协议（TCP 是默认协议）；如果 Pod 上的端口与监听的端口不同，还可以包含 `targetPort` 键。就个人而言，如果能够避免，我不喜欢使用 `targetPort`。

没有指定 `type`，因此默认使用 `ClusterIP` 服务。这意味着，部署后，它会在集群中注册一个固定的内部 IP 地址，请求将在参与 Pod 之间进行负载均衡。Pod 可以通过在集群中查询 `memcache-service` 名称（即我们为 `Service` 指定的名称）来获取此 IP 地址。

![](img/535797_1_En_10_Figa_HTML.jpg)

> **无头服务**
>
> `ClusterIP` 服务的一个有趣功能是，可以将 `clusterIP` 键设置为 `None`。这可以防止服务在集群内部生成负载均衡的 IP 地址，而是使用 DNS 在主机之间进行轮询。这被称为运行“无头”服务。这通常不会特别快（Kubernetes 采用了相当先进的网络技术来使 `ClusterIP` 连接闪电般快速和直接），但它允许你通过 DNS 查询属于某个服务的 Pod 列表——一次 DNS 查找将返回该服务使用的所有 Pod。例如，某些缓存服务器可以利用此功能自动发现彼此，以维护所有实例之间的缓存一致性。