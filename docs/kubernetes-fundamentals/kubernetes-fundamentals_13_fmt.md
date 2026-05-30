# 是否建议在 Pod 中运行多个容器？

对此并没有明确的指导规范。不过，从技术角度来看这是可行的，因此你可以选择在一个 Pod 内运行多个容器。当你希望将两个独立的服务整合在一起以提升性能时，可以考虑在 Pod 中运行多个容器。例如，你可以在同一个 Pod 中设置两个容器：一个负责更新文件中的数据，另一个负责从该文件中读取数据。

如果每个 Pod 只放一个容器，这种模式被称为*单容器每 Pod* 模型。通常，一个 Pod 只运行一个容器是更为常见的做法。

如果你想在同一个 Pod 中使用两个容器，可以为 `spec.containers` 字段指定多个值，如代码清单 3-4 所示。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ha-nginx-two-container-pod
  labels:
    app: ha-nginx-p
spec:
  containers:
    - name: ha-nginx-c-1
      image: nginx:1.10.1
      ports:
        - containerPort: 8080
    - name: ha-nginx-c-2
      image: quay.io/fluentd_elasticsearch/fluentd:v4.0.0
```

*代码清单 3-4 — 一个包含两个容器的 Pod*

你可以将代码清单 3-4 中的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行。对象创建成功后，可以执行以下命令来验证是否已创建两个容器，如图 3-6 所示：

![](img/606829_1_En_3_Fig6_HTML.jpg)

*一个执行日志，显示容器列表及其名称、就绪状态、状态、重启次数和存活时间。高亮的三行文字显示为波浪号、斜杠和第三章。*

*图 3-6 — 显示同一个 Pod 中两个容器的执行日志*

- `kubectl get pods`

- `kubectl get pods -o custom-columns="List of containers":.spec.containers[*].name`

## Pod 创建后可以添加新容器吗？

不可以，向正在运行的 Pod 添加新容器是不可能的。Pod 设计为可被替换和销毁的。不能向正在运行的 Pod 添加新容器；相反，需要创建一个具有所需数量和类型容器的新 Pod。

唯一的例外是临时容器，它可以被添加到正在运行的 Pod 中，用于管理操作或调试。

## Pod 能够自愈吗？

不能，Pod 本身不具备自愈能力。需要理解的关键点在于，虽然 Pod 本身不能自愈，但存在一些机制可以在 Pod 故障时自动创建新的 Pod。

> **注意：** `ReplicaSet` 允许自动删除和创建 Pod。

## Pod 内的容器共享 IP 地址等资源吗？

是的。Pod 内的所有容器共享 Pod 的网络和存储等资源，因此 Pod 内的所有容器将拥有相同的 IP 地址。

## 在同一个 Pod 内，容器可以有相同的名称吗？

不可以。在同一个 Pod 内，容器不能有相同的名称。如果你尝试创建两个同名容器，将会收到错误提示。

## 一个节点上可以创建的 Pod 数量阈值是多少？

这取决于 Kubernetes 的版本。对于 Kubernetes v1.27，每个节点上不应超过 110 个 Pod。

## Pod 的生命周期阶段有哪些？

Pod 阶段概述了 Pod 生命周期中当前发生的事情。请注意，Pod 阶段仅作指示性参考，并非精确状态。

在理想情况下，Pod 首先会进入 `Pending` (待定) 状态，然后是 `Running` (运行中) 状态，最后进入 `Succeeded` (成功) 状态。在异常情况下，它可能进入 `Failed` (失败) 或 `Unknown` (未知) 状态。图 3-7 显示了几个 Pod 生命周期阶段。

![](img/606829_1_En_3_Fig7_HTML.jpg)

*一个水平流程图，展示了待定、运行中、成功、失败和未知。待定表示 Pod 已被接受，但并非所有容器都在运行。运行中表示 Pod 已绑定到节点，所有容器都在运行。成功表示所有容器均已成功终止。失败表示至少有一个容器失败。*

*图 3-7 — Pod 生命周期阶段*

你可以通过执行 `kubectl get pods` 命令来检查 Pod 状态，如图 3-8 所示。

![](img/606829_1_En_3_Fig8_HTML.jpg)

*一个执行日志，显示四个 Pod 的状态，包括名称、就绪状态、状态、重启次数和存活时间。*

*图 3-8 — 显示 Pod 状态的执行日志*

另一种检查 Pod 状态的方法是执行 `kubectl describe pod <<<<<NAME_OF_THE_POD>>>>>` 命令，如图 3-9 所示。

![](img/606829_1_En_3_Fig9_HTML.jpg)

*一个执行日志，显示了名称、命名空间、优先级、服务账户、节点、启动时间、标签、注解、状态、安全合规配置文件和 IP。*

*图 3-9 — 显示 Pod 状态的执行日志*

### 待定 (Pending)

此阶段表示 Pod 满足模板指定的所有规范和约束，已被接受，但并非所有容器都已创建并运行。

> **注意：** Pod 安全策略可能会阻止 Pod 被接受。

### 运行中 (Running)

此阶段表示 Pod 及其容器已在某个节点上调度，并且一个或多个容器正在运行或正在重启。

### 成功 (Succeeded)

此阶段表示 Pod 的所有容器都已成功完成，并且不会重启。

### 失败 (Failed)

此阶段表示 Pod 中的所有容器中，有一个或多个容器失败了。

### 未知 (Unknown)

此阶段表示当前无法确定 Pod 的状态，因为运行该 Pod 的节点可能无法访问。

## Pod 状态 vs. Pod 阶段状态

当你执行 `kubectl get pod <<<<<POD_NAME>>>>>` 命令时，你得到的是 Pod 状态。当你执行 `kubectl describe pod <<<<<POD_NAME>>>>>` 命令时，你得到的是 Pod 阶段状态。

由于 Pod 状态和 Pod 阶段状态是不同的，因此可能出现这种情况：当你执行 `kubectl get pod <<<<<POD_NAME>>>>>` 命令时，看到的状态是 `ERROR`，但当你执行 `kubectl describe pod <<<<<POD_NAME>>>>>` 命令时，看到的状态是 `RUNNING`。Pod 阶段状态 `RUNNING` 表示一个或多个 Pod 容器仍在运行或重启中，而 Pod 状态 `ERROR` 表示 Pod 处于不健康状态。

## Pod 的条件有哪些？

Pod 对象的 `PodConditions` 字段指定了 Pod 条件，有四种可能的值。

- `PodScheduled`: 此值表示 Pod 已成功创建在某个节点上。

- `ContainersReady`: 此值表示所有 Pod 容器都已启动。

- `Initialized`: 此值表示所有 Init 容器均已成功终止。

- `Ready`: 此值表示 Pod 现在可以处理传入的请求。

你可以通过执行 `kubectl describe pod <<<<<NAME_OF_THE_POD>>>>>` 命令来检查 Pod 条件。如果 Pod 运行成功并且正在处理传入请求，那么它应该通过了所有这些条件，如图 3-10 所示。

![](img/606829_1_En_3_Fig10_HTML.jpg)

*一个执行日志显示了条件、卷、QoS 类和节点选择器。条件包括类型、已初始化、就绪、容器就绪和 Pod 已调度。卷包括类型、令牌过期秒数、配置映射名称、配置映射可选和 Downward API。*

*图 3-10 — 显示 Pod 条件状态的执行日志*