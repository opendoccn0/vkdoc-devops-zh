# Kubernetes 对象有哪些重要元素？

在 Kubernetes 中，大多数对象都包含两个用于定义和管理对象配置的字段：`spec` 和 `status`。`spec` 字段定义了对象的期望状态，这是一个必填字段。`status` 字段描述了对象当前的状态，该状态会由 Kubernetes 定期更新。

当创建 Kubernetes 对象时，除了 `spec` 字段，你还需要提供一些更基本信息，比如对象的名称。我们来看一下清单 2-1 中的 Kubernetes `Deployment` 对象。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
name: ha-nginx-deployment
spec:
selector:
matchLabels:
app: ha-nginx-d
replicas: 2
template:
metadata:
labels:
app: ha-nginx-d
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
清单 2-1
一个 Deployment 对象示例
```

以下是几乎所有 Kubernetes 对象都关联的基本字段。请注意，这些是每个对象的顶级字段。

- `apiVersion`：指定该对象的 Kubernetes API 版本。

- `kind`：指定这个对象是哪种 Kubernetes 对象。本例中是一个 Deployment 对象，因此值为 `Deployment`；如果这是一个 `Pod` 对象，那么值应为 `Pod`。

- `metadata`：指定可用于唯一标识该对象的元数据。在 `metadata` 字段中，你可以指定对象的名称、对象的 ID 或对象的命名空间。

- `spec`：指定该对象的规格说明。换句话说，这就是 Kubernetes 对象的期望状态。

你可以将清单 2-1 中的模板/规格代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令来执行。创建对象后，你可以运行以下命令来检查 Kubernetes Deployment 是否创建成功，如图 2-6 所示。

`kubectl get deployment ha-nginx-deployment`

`kubectl get pods`

![](img/606829_1_En_2_Fig6_HTML.jpg)

输出页面会显示 Kubernetes Deployment 的执行情况。其中包含部署名称、就绪状态、最新状态、可用数量和存在时长。此处，命令运行在两个可访问的 Kubernetes 节点上。

**图 2-6** 展示 Deployment 成功创建的执行日志

请注意，`spec` 字段的格式和嵌套结构对于每个 Kubernetes 对象都是不同的。例如，表 2-1 展示了 `Pod` 和 `Deployment` 对象的 `spec` 字段对比。在 `Deployment` 对象中，请注意 `spec.template` 内部包含一个 `spec` 字段，这实际上是 `Pod` 对象的 `spec`，这是因为一个 Kubernetes Deployment 由一个或多个 Pod 组成。

**表 2-1** Pod 和 Deployment 对象的规格说明

| Pod 对象 | Deployment 对象 |
| --- | --- |
| `spec:`  `containers:`  `- image: nginx:1.10.1`    `name: ha-nginx-c-1`    `ports:`    `- containerPort: 80` | `spec:`  `replicas: 2`  `selector:`    `matchLabels:`        `app: ha-nginx-d`  `template:`    `metadata:`      `labels:`          `app: ha-nginx-d`    `spec:`      `containers:`      `- image: nginx:1.10.1`          `name: ha-nginx-c-1`          `ports:`          `- containerPort: 80` |

**注意**

创建 Kubernetes 对象时，通常会将对象定义/模板/规格说明放在一个 YAML 文件中，并使用 `kubectl create` 或 `kubectl apply` 命令来执行。

`kubectl create` 和 `kubectl apply` 命令之间的区别将在第 10 章中讨论。

**术语说明**

对于 YAML 文件中的 Kubernetes 代码，并没有严格的称呼方式；我们将之称为模板/规格代码，这也是常见的说法。

回顾一下，在 Kubernetes 中创建对象有两种方式：使用 `kubectl` 命令，或者使用 Kubernetes REST API。但无论你使用哪种方式创建对象，`kube-apiserver` 都需要 JSON 格式的对象定义。这意味着，当你通过指定 YAML 文件使用 `kubectl` 命令创建对象时，`kubectl` 命令会在调用 `kube-apiserver` 之前将 YAML 对象转换为 JSON 对象。

### 如何在 Kubernetes 中管理对象？

在 Kubernetes 中，管理对象主要有三种技术：

- 命令式命令

- 使用命令式方法指定对象配置

- 使用声明式方法指定对象配置

**建议：** Kubernetes 对象管理应仅使用一种方法；不应尝试混合使用各种技术。请尽量遵循一种标准方法进行对象管理。

#### 命令式命令

在命令式命令技术中，你使用 `kubectl` 命令直接操作集群中的实时对象。如果你只想在集群中执行一次性任务，可以使用此技术：

```
kubectl create deployment ha-nginx --image nginx:1.10.1
```

此命令是命令式命令的一个示例，你基于 `nginx` 镜像创建了一个部署。

使用命令式命令技术的优点是，你可以以单个动作词的形式编写命令。

使用命令式命令技术的缺点如下：

- 它不提供先前配置的历史记录，因为命令式命令直接作用于集群中的实时对象。

- 它不适用于变更审查流程，也不会创建源代码修订，因为你是直接创建并执行命令。

- 它不提供创建新对象的标准模板。

#### 命令式对象配置

在命令式对象配置技术中，你使用 `kubectl` 命令指定 CRUD 操作（创建、删除、更新等）以及包含对象定义的文件名。指定的文件可以是 JSON 文件或 YAML 文件。

```
kubectl create -f ha_ngnix_deployment.yaml
```

此命令是命令式对象配置的一个示例，你正在创建一个新的部署，其规范在 `ha_ngnix_deployment.yaml` 文件中定义。

与命令式命令技术相比，使用命令式对象配置技术的优点如下：

- 它很好地适用于变更审查流程，并创建源代码修订。

- 它为创建新对象提供了模板。

与命令式命令技术相比，使用命令式对象配置技术的缺点是，如果不具备对 Kubernetes 对象架构和结构的基本了解，你就无法使用它。

#### 声明式对象配置

在声明式对象配置技术中，你使用 `kubectl` 命令提及需要执行的文件名，但你不定义需要执行的操作。`kubectl` 命令会根据每个对象自动检测 CRUD 操作，例如创建、更新和删除。

### 什么是 Kubernetes 中的垃圾回收？

Kubernetes 中的垃圾回收与其他编程语言中的目的相同：收集未使用或冗余的对象或资源。Kubernetes 也会运行垃圾回收进程来清理 Kubernetes 对象和资源，例如以下内容：

- 已终止的 Pod

- 已完成的作业

- 未使用的容器和容器镜像

- 过期的证书签名请求

#### 删除所有者对象后，依赖对象会发生什么？

在 Kubernetes 中，有一个称为 *所有者引用* 的概念，指的是所有者对象持有对其依赖对象的引用。该引用是通过依赖对象上的 `metadata.ownerReferences` 字段完成的。所有者引用用于在所有者对象被删除之前或之后清理资源。例如，当创建一个 `Deployment` 对象时，它的 `ReplicaSet` 将成为所有 Pod 的所有者。现在，如果你删除这个 `ReplicaSet`，Kubernetes 将使用所有者引用来删除依赖的 Pod。

#### 什么是级联删除？

级联删除支持自动删除依赖对象。执行级联删除有两种方式：后台级联删除和前台级联删除。

在前台级联删除的情况下，一旦发出删除所有者对象的请求，它将进入 *删除进行中状态*。之后，控制器将删除所有依赖对象，一旦所有依赖对象被递归删除，控制器将删除所有者对象。

在后台级联删除的情况下，所有者对象在请求发出后立即被删除，然后控制器将作为后台进程的一部分删除所有依赖对象。默认情况下，在级联删除模式下，对象总是在后台清理。

#### 什么是 Finalizers？

Kubernetes 中的 Finalizers 与 Java 等面向对象编程语言中的 finalizers 角色相同：它们为运行时提供了机会，在实际标记为删除的对象被删除之前进行一些资源清理。

假设你想确保在删除资源之前满足某些特定条件。在对象模板/规范中，你可以添加 `metadata.finalizers` 字段。现在，当收到对此类资源的删除请求时，`kube-apiserver` 将确保在资源被删除之前满足终结器指定的条件。Kubernetes 内部机制中的一个示例是与 Pod 关联的持久卷。假设你已将 PV 与 Pod 关联。Kubernetes 必须确保在 Pod 运行时，PV 不会被删除。因此，Kubernetes 会向 PV 添加一个 finalizer，以确保只有当关联的 Pod 被删除后，PV 才会被删除。

每当你向任何对象的模板/规范添加 `metadata.finalizers` 字段时，会发生以下情况：

1. `metadata.deletionTimestamp` 字段会被添加到该对象中，用于指定开始删除该对象进程的时间。

2. Kubernetes 确保在 `metadata.finalizers` 字段为空之前，该资源不会被删除。

3. 返回 HTTP 202（已接受）状态。

## 安装 Kubernetes

在本节中，你将获得关于 Kubernetes 安装的高级概述。请记住，这并非旨在成为一份详尽的 Kubernetes 安装指南，而是为了让你熟悉该过程。

### Kubernetes 有哪几种安装配置？

Kubernetes 可以按多种不同的配置进行安装，例如：

- 一体化单节点安装

- 单个主节点和多个工作节点

- 多个主节点和多个工作节点

第一种配置选项常用于开发环境。第二种配置选项是一种通用选项，可用于 UAT 环境。第三种配置选项是生产环境的推荐选项。

### 在本地机器上运行 Kubernetes 集群有哪几种选择？

有几种选项可以在任何本地机器上运行 Kubernetes 集群，例如 Minikube、kind、Minishift 等。在所有可用选项中，Minikube 是最流行且易于使用的选项。

### 什么是 Kubeadm？

`Kubeadm` 是一个命令行工具，用于以最少的配置创建一个最小可行的 Kubernetes 集群。

### 什么是 Minikube？

`Minikube` 是一个实用程序，允许你在本地运行 Kubernetes 集群，并且可以作为虚拟机进行部署。`Minikube` 运行一个一体化或多节点的本地 Kubernetes 集群，这样你就可以在你的开发机器上尝试 Kubernetes。