# 概述

Kubernetes 作业（Job）允许你执行一次性任务或作业。默认情况下，作业总是非并行作业。你可以在普通/非并行作业对象中通过指定 `spec.parallelism` 和 `spec.completions` 字段来创建并行作业。Kubernetes 的定时任务（CronJob）类似于 Java 的 Quartz 任务或 Linux 的 cron 任务。它们的目的相同：在特定时间调度执行某个任务。定时任务内部使用了普通作业的模板，只是额外增加了与调度相关的参数。作业与定时任务的主要区别在于，作业会立即执行，而定时任务则在预定时间执行。

命名空间（Namespace）本质上就是 Kubernetes 集群内的虚拟集群。命名空间是设置资源配额和限制的好方法。当你删除一个命名空间时，该命名空间内的所有对象都会被 Kubernetes 自动删除，并且 `NamespaceLifecycle` 准入控制器会确保在已删除的命名空间中不会创建新对象。所有 Kubernetes 集群默认都有四个命名空间：`default`、`kube-public`、`kube-node-lease` 和 `kube-system`。

标签（Label）用于为对象附加键值对，以便后续用于过滤、分组和选择。标签并非用于提供对象的唯一性，它们仅用于过滤、分组和选择。标签选择器（Label Selector）是 Kubernetes 进行过滤、分组和选择的主要机制。标签选择器有两种类型：基于等式的标签选择器和基于集合的标签选择器。

在 Kubernetes 中，访问控制分为三个层级：认证（Authentication）、授权（Authorization）和准入控制（Admission Control）。与许多计算系统类似，Kubernetes 的访问控制始于认证和授权过程。但在 Kubernetes 中，还有一个额外的称为准入控制的层级，用于修改和/或验证传入的请求。准入控制器用于实现准入控制，并且准入控制器接收到的始终是已经过认证和授权的请求。

认证主要有三种机制：数字证书、持有者令牌（Bearer Token）和认证代理（Authenticating Proxy）。授权主要有四种机制：节点授权（Node）、基于属性的访问控制（ABAC）、基于角色的访问控制（RBAC）和 Webhook。根据你运行的 Kubernetes 版本不同，准入控制器的数量也会有所不同，但截至 Kubernetes v1.27，大约有 35 个准入控制器。

通过本章，我们完成了对 Kubernetes 工作负载资源和其他重要对象的详细讨论。在下一章中，我们将转向其他重要的 Kubernetes 概念：网络、存储、健康检查、最佳实践等。

