# Kubernetes 中的亲和性和反亲和性是什么？

亲和性允许你定义节点选择的条件。反亲和性允许你定义节点排斥的条件。亲和性可以是节点亲和性或 Pod 亲和性。

## 节点亲和性

节点亲和性允许你根据节点关联的标签来定义选择节点的约束/条件。

节点亲和性分为两种类型。

*   `requiredDuringSchedulingIgnoredDuringExecution`：这类似于硬约束。如果找不到匹配的节点，则不会调度 Pod。

*   `preferredDuringSchedulingIgnoredDuringExecution`：这类似于软约束。Kubernetes 会尝试寻找匹配的节点，但即使找不到，Pod 仍然会被调度。

在上述两种类型中，`IgnoredDuringExecution` 意味着如果在 Pod 被调度后节点标签被移除，节点不会删除该 Pod，Pod 将继续运行。

在指定约束时，你可以使用以下运算符来扩大或缩小选择范围：

*   `NotIn` 和 `In`

*   `DoesNotExist` 和 `Exists`

*   `Lt` 和 `Gt`

请注意，通过使用 `NotIn` 和 `DoesNotExist`，你指定的是节点反亲和性。

节点亲和性可以使用 Pod 配置文件中的 `.spec.affinity.nodeAffinity` 字段来指定，节点反亲和性可以使用 `.spec.affinity.nodeAntiAffinity` 字段来指定。清单 3-5 展示了一个包含节点亲和性配置的 Pod 对象。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ha-node-affinity-pod
  labels:
    topology.kubernetes.io/region: us-central1
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/region
                operator: In
                values:
                  - us-central1
                  - us-central1-b
  containers:
    - name: ha-node-affinity-c-1
      image: registry.k8s.io/pause:1.0
```

你可以将清单 3-5 中显示的模板/配置代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。创建对象后，Pod 将被创建在一个具有 `topology.kubernetes.io/region= us-central1` 或 `topology.kubernetes.io/region= us-central1-b` 键值对的节点上。请注意，你需要确保存在一个具有此类键值对的节点。

你可以执行以下命令来检查所需标签是否与某个节点关联，并且你的 Pod（具有节点亲和性配置）是否被创建在该节点上，如图 3-11 所示。

![](img/606829_1_En_3_Fig11_HTML.jpg)

一个执行日志高亮显示了 Pod 名称和节点名称。第一行和最后一行中高亮的文本显示为波浪线、正斜杠和第 3 章。

*   `kubectl get node <<<<<NODE_NAME>>>>> --show-labels | grep topology.kubernetes.io/region=us-central1`

*   `kubectl get pod -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName'`

### Pod 间亲和性与反亲和性

Pod 间亲和性和反亲和性提供了一种基于 Pod 标签来指定节点选择约束的方法。

需要重点注意 Pod 间亲和性与节点亲和性之间的区别：节点亲和性提供了一种基于“节点标签”来指定约束的方法，而 Pod 间亲和性则是使用“Pod 标签”来实现相同的功能。

与节点亲和性类似，Pod 间亲和性也可以分为两种类型。

*   `requiredDuringSchedulingIgnoredDuringExecution`：这类似于硬约束。如果找不到具有匹配 Pod 标签的节点，则 Pod 不会被调度。

*   `preferredDuringSchedulingIgnoredDuringExecution`：这类似于软约束。Kubernetes 会尝试寻找具有匹配 Pod 标签的节点，但如果找不到，Pod 仍然会被调度。

在指定约束时，你可以使用以下运算符来扩大或缩小选择范围：

*   `NotIn` 和 `In`

*   `DoesNotExist` 和 `Exists`

*   `Lt` 和 `Gt`

请注意，通过使用 `NotIn` 和 `DoesNotExist`，你指定的是节点反亲和性。

请注意，Pod 间亲和性和反亲和性是内存和 CPU 密集型操作。因此，应避免过度使用它们，因为它们会对你的 Kubernetes 集群性能产生负面影响。

> **注意**：为简单起见，Pod 间亲和性也称为 Pod 亲和性。

Pod 亲和性可以使用 Pod 规范中的 `.spec.affinity.podAffinity` 字段指定，而 Pod 反亲和性可以使用 `.spec.affinity.podAntiAffinity` 字段指定。清单 3-6 是一个带有 Pod 亲和性规范的 Pod 对象。

```yaml
apiVersion: v1
kind: Pod
metadata:
name: ha-pod-affinity-pod
spec:
affinity:
podAffinity:
requiredDuringSchedulingIgnoredDuringExecution:
- labelSelector:
matchExpressions:
- key: topology.kubernetes.io/region
operator: In
values:
- us-central1
- us-central1-b
topologyKey: topology.kubernetes.io/zone
containers:
- name: ha-pod-affinity-c-1
image: registry.k8s.io/pause:2.0
```

清单 3-6：带有 Pod 亲和性规范的 Pod

你可以将清单 3-6 中显示的模板/规范代码放入 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。一旦对象创建完成，该 Pod 将被创建在一个节点上，该节点上运行着一个或多个具有 `topology.kubernetes.io/region= us-central1` 或 `topology.kubernetes.io/region= us-central1-b` 键值对的 Pod。请注意，你需要确保存在一个具有此类键值对的 Pod。

你可以执行以下命令来检查是否存在具有所需标签的 Pod，以及新的亲和性 Pod 是否已创建，如图 3-12 所示。

![](img/606829_1_En_3_Fig12_HTML.jpg)

一个执行日志显示了名称、就绪状态、状态、重启次数、存活时间和标签。第一行和最后一行中高亮显示的文本为波浪号、斜杠和第 3 章。

图 3-12：描述 Pod 亲和性和节点亲和性 Pod 的执行日志

*   `kubectl get pod ha-node-affinity-pod --show-labels`

*   `kubectl get pods`

### 当节点亲和性指定了多个节点选择项时会发生什么？

假设在 `nodeAffinity` 规范的 `nodeSelectorTerms` 字段中指定了多个选择项；那么调度将基于哪个节点匹配至少一个节点选择项。基本上，节点选择项是“或”的关系。

### 当节点亲和性指定了多个匹配表达式时会发生什么？

假设在 `nodeAffinity` 规范的 `nodeSelectorTerms` 字段的 `matchExpressions` 字段中指定了多个表达式；那么调度将基于哪个节点匹配所有表达式。基本上，匹配表达式是“与”的关系。

### 如何确保某个 Pod 被创建在特定节点上？

在某些场景下，你可能希望将特定的 Pod 调度到特定的节点上。例如，你有一个需求，要求 Pod 只能创建在附有某种存储设备的工作节点上。或者，你有一个需求，要确保相互通信频繁的 Pod 创建在同一个节点上。

对于此类场景，有三种主要的实现方法：

*   使用 `PodSpec` 的 `nodeName` 字段
*   使用 `PodSpec` 的 `nodeSelector` 字段
*   使用亲和性和反亲和性

### `PodSpec` 的 `nodeName` 字段

这是最简单的方法，可以使用 `PodSpec` 的 `nodeName` 字段直接定义你想要创建 Pod 的节点名称。清单 3-7 中所示的 Pod 将创建在名为 `foo-node` 的节点上。

这种方法最大的缺点是你将节点名称硬编码在了 Pod 规范中，而硬编码总是不好的。清单 3-7 是一个带有 `nodeName` 规范的 Pod 对象。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ha-nodename-pod
spec:
  nodeName: ha-cluster-1-pool-1-8e091408c-2drw
  containers:
  - name: ha-nodename-c-1
    image: nginx:1.10.1
```

清单 3-7：带有 `nodeName` 规范的 Pod

你可以将清单 3-7 中显示的模板/规范代码放入 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。一旦对象创建完成，该 Pod 将被创建在名为 `ha-cluster-1-pool-1-8e091408c-2drw` 的节点上。请注意，你放在模板/规范文件中的节点名称将会不同。

你可以执行以下命令来检查是否存在具有该名称的节点，以及 Pod 是否已创建在该节点上。

*   `kubectl get nodes`
*   `kubectl get pods`
*   `kubectl get pod ha-nodename-pod`

### `PodSpec` 的 `nodeSelector` 字段

使用 `PodSpec` 的 `nodeSelector` 字段是实现节点选择约束的第二种方法。使用它，你可以在 Pod 对象上指定所需的键值对，然后该 Pod 只会被创建在具有该键值对的节点上。清单 3-8 是一个带有 `nodeSelector` 规范的 Pod 对象。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ha-nodeselector-pod
spec:
  containers:
  - name: ha-nodeselector-c-1
    image: nginx:1.10.1
  nodeSelector:
    topology.kubernetes.io/region: us-central1
```

清单 3-8：带有 `nodeSelector` 规范的 Pod

你可以将清单 3-8 中显示的模板/规范代码放入 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。一旦对象创建完成，Pod 将被创建在具有键值对 `topology.kubernetes.io/region= us-central1` 的节点上。请注意，你需要确保存在一个具有此类键值对的节点。

你可以执行以下命令来检查是否存在具有此类键值对的节点，以及 Pod 是否已创建在该节点上：

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-nodeselector-pod`
*   `kubectl get node <<<<<NODE_NAME>>>>> --show-labels | grep topology.kubernetes.io/region=us-central1`

> **注意**：如果在 Pod 被调度后标签从节点上移除，该 Pod 不会被移除，并将继续在该节点上运行。

### 如何确保你的 Pod 只会被调度到已经运行某个特定 Pod 的节点上？

Pod 间亲和性可用于满足此需求。回顾一下，Pod 间亲和性和反亲和性用于基于 Pod 标签来约束节点选择。

### 如何确保两个 Pod 被调度到同一节点？

考虑这样一个场景：有一个七节点集群，你希望运行一个前端应用及其后端服务。由于当前端和后端服务之间的延迟最低时，才能获得最佳性能，因此你会希望确保每组前端和后端服务 Pod 被调度到同一个节点上。要实现这一点，可以使用 Pod 亲和性（pod affinity）和 Pod 反亲和性（pod anti-affinity）。

我们通过一个示例来演示。首先，创建后端服务的 Deployment 规范。为此，我们需要确保没有两个后端 Pod 被调度到同一节点，因此我们将使用 Pod 反亲和性。在清单 3-9 所示的后端服务 Deployment 规范中，我们给 Pod 打上 `serv=backend` 标签，然后通过 Pod 反亲和性声明：Pod 不应被调度到已经运行了带有 `serv=backend` 标签的 Pod 的节点上。清单 3-9 是包含后端服务规范的 Pod 对象。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ha-backend-service-pod
spec:
  selector:
    matchLabels:
      serv: backend
  replicas: 2
  template:
    metadata:
      labels:
        serv: backend
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: serv
                operator: In
                values:
                - backend
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: ha-backend-c-1
        image: nginx:1.10.1
```

清单 3-9：一个带后端服务规范的 Pod

你可以将清单 3-9 中的模板/规范代码放入一个 YAML 文件中，然后使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建完成后，可以执行以下命令来检查两个 Pod 是否已创建，以及它们是否被创建在不同的节点上：

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-backend-service-pod`
*   `kubectl get nodes`

现在，我们来创建前端服务的 Deployment 规范，这需要满足两个条件。首先，与后端服务类似，我们需要确保没有两个前端服务 Pod 被创建在同一节点上。其次，前端服务 Pod 应该被创建在运行了后端服务 Pod 的节点上。为了实现这一点，我们在清单 3-10 所示的前端服务 Deployment 规范中执行了以下操作：

1.  我们给 Pod 打上 `serv=frontend` 标签，然后通过 Pod 反亲和性声明：Pod 不应被调度到已经运行了带有 `serv=frontend` 标签的 Pod 的节点上。
2.  通过 Pod 亲和性，我们声明前端服务 Pod 应该被调度到已经运行了带有 `serv=backend` 标签的 Pod 的节点上。


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ha-frontend-service-pod
spec:
  selector:
    matchLabels:
      serv: frontend
  replicas: 2
  template:
    metadata:
      labels:
        serv: frontend
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: serv
                operator: In
                values:
                - frontend
            topologyKey: "kubernetes.io/hostname"
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: serv
                operator: In
                values:
                - backend
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: ha-frontend-c-1
        image: nginx:1.10.1
```

清单 3-10 一个带前端服务规范的 Pod

你可以将清单 3-10 中的模板/规范代码放入一个 YAML 文件中，然后使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建完成后，可以执行以下命令来检查两个 Pod 是否已创建，它们是否被创建在不同的节点上，以及它们是否都被创建在了运行“后端”Pod 的节点上。

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-`

*   `kubectl get nodes`

### 如何控制 Pod 安全？

你可以通过创建 Pod 安全策略来控制 Pod 安全。Pod 安全可用于指定 Pod 被 Kubernetes 集群接受前必须满足的约束条件。Pod 安全设置在集群级别生效。

Pod 安全策略是必需的，因为容器镜像可能来自可信任或不可信任的不同来源。因此，使用 Pod 安全策略，你可以控制哪些容器镜像仓库是可信任的，哪些是不可信任的。

要在命名空间级别应用 Pod 安全策略，你可以创建一个 `ClusterRoleBinding` 或 `RoleBinding` 对象，然后在命名空间级别应用该 Pod 安全策略。

### 什么是 RuntimeClass？

`RuntimeClass` 是一个 Kubernetes 资源，允许你选择容器运行时配置。通过使用 `RuntimeClass`，你可以执行以下操作：

*   为不同的 Pod 使用不同的容器运行时。

*   为所有 Pod 使用相同的容器运行时，但采用不同的容器运行时设置。

例如，假设你默认在容器运行时 A 上运行，但你认为部分（而非全部）工作负载可以从另一个提供更高安全性和硬件优化的容器运行时中受益。在这种情况下，你可以创建并使用一个 `RuntimeClass`，让这些工作负载在另一个容器运行时上运行。

```
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: ha-runtimeclass
handler: ha-configuration
```

清单 3-11 一个示例 RuntimeClass 规范

在清单 3-11 中，`ha-configuration` 指的是对应的 CRI 配置，`ha-runtimeclass` 是这个 `RuntimeClass` 对象的名称。你需要在 Pod 规范的 `spec.runtimeClassName` 字段中引用相同的名称，如清单 3-12 所示。请注意，清单 3-12 不是一个完整的 Pod 对象，它仅用于展示 Pod 对象中 `spec.runtimeClassName` 字段的使用方法。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-runtimeclass-pod
spec:
  runtimeClassName: ha-runtimeclass
  # ...
```

清单 3-12 一个显式指定 RuntimeClass 的 Pod 对象
