# 什么是 Kubernetes 中的计算资源基本单位？

CPU 资源以 CPU 单位指定，一个 Kubernetes CPU 单位等于 1 个物理或虚拟核心。CPU 单位是**绝对**理解的；因此 `500m` CPU 单位在单核或多核服务器中含义相同。指定 CPU 单位有两种方式，如表 8-2 所示。

内存资源以字节指定。你也可以使用常用的内存单位，例如兆字节或千字节。表 8-2 给出了几个内存单位示例。

**表 8-2** 指定计算资源的不同方式

| 命令 | 说明 |
| --- | --- |
| `cpu: "500m"` | 表示 500 毫 CPU/毫核心。等同于指定 `.5`。 |
| `cpu: ".5"` | 表示 500 毫 CPU。等同于指定 `500m`。 |
| `cpu: "1.0"` | 表示一个 CPU 核心。等同于指定 `1000m`。 |
| `memory: "512Mi"` | 表示 512 兆比字节（或 536.87 兆字节）。 |
| `memory: "512M"` | 表示 512 兆字节。 |
| `memory: "512m"` | 表示 0.512 字节。 |

**记住**

在 Kubernetes 中，指定计算资源单位时，“m”代表毫（milli）。因此，当你指定 `cpu:500m` 时，表示 0.5 个 CPU；而当你指定 `memory:500m` 时，表示 0.5 字节。不要将“m”与兆字节（megabytes）混淆，尤其是在指定内存时。

## 当节点计算资源不足时会发生什么？

假设一个容器被调度到一个节点上并正常运行，但某个时刻它的内存需求增加，而节点没有足够的内存来满足容器日益增长的需求，那么这个 Pod 可能会从该节点被驱逐。

## 什么是资源配额？

资源配额是一种为集群中每个命名空间的资源总用量设置阈值的方法。简单来说，资源配额用于确保单个命名空间中的对象不会耗尽所有集群资源。有了资源配额，每个命名空间只能使用一定数量的集群资源。

你可以使用 `ResourceQuota` 对象创建资源配额。清单 8-7 展示了一个示例 `ResourceQuota` 配置。

```
apiVersion: v1
kind: ResourceQuota
metadata:
name: ha-resource-quota
spec:
hard:
requests.cpu: "500m"
requests.memory: 500Mi
limits.cpu: "1000m"
limits.memory: 1Gi
```

**清单 8-7** 一个资源配额配置

以下是对清单 8-7 中提到的字段的详细说明：

*   `kind` 字段用于指定它是哪种 Kubernetes 对象，在此例中是资源配额。
*   `metadata.name` 字段用于指定此对象的名称，在此例中是 `ha-resource-quota`。
*   `spec.hard.requests.cpu` 字段用于对命名空间中所有 Pod 发出的 CPU 请求（`requests.cpu`）总和设置阈值。在此例中，值为 `500m`，意味着命名空间中所有 Pod 的 CPU 请求总和不应超过 500 毫 CPU。
*   `spec.hard.requests.memory` 字段用于对命名空间中所有 Pod 发出的内存请求（`requests.memory`）总和设置阈值。在此例中，值为 `500Mi`，意味着命名空间中所有 Pod 的内存请求总和不应超过 500 Mi。
*   `spec.hard.limits.cpu` 字段用于对命名空间中所有 Pod 的 CPU 限制（`limits.cpu`）总和设置阈值。在此例中，值为 `1000m`，意味着命名空间中所有 Pod 的 CPU 限制总和不应超过 1000 毫 CPU 或 1 个 CPU。
*   `spec.hard.limits.memory` 字段用于对命名空间中所有 Pod 的内存限制（`limits.memory`）总和设置阈值。在此例中，值为 `1Gi`，意味着命名空间中所有 Pod 的内存限制总和不应超过 1 Gi。

假设你有一个拥有 30 GB 可用内存的 Kubernetes 集群，并且集群中有三个应用程序；假设你想确保没有任何特定应用程序的对象耗尽集群内存。有两种方法可以实现这一点。

*   **使用 `ResourceQuota`**：你可以创建三个不同的命名空间，每个应用程序一个，然后为每个命名空间创建一个内存限制为 10 GB 的资源配额，以平均分配集群资源。
*   **使用 limits**：你可以使用 Pod 规范中的 `spec.containers[*].resources.limits` 字段来指定内存限制。

**注意**

资源配额始终适用于命名空间级别。如果在创建资源配额时没有明确指定命名空间，那么它将应用于**默认命名空间**。

**记住**

一旦你创建了资源配额来管理命名空间的 CPU 和/或内存请求及限制，那么在该命名空间中创建的所有 Pod **必须**显式指定其 CPU 和/或内存请求及限制；否则，Pod 可能不会被调度。

## 哪些计算资源可以使用资源配额来控制？

资源配额可用于控制服务器内存、CPU 时间和存储。图 8-12 展示了资源配额的高级分类。

![](img/606829_1_En_8_Fig12_HTML.jpg)

计算资源配额的图示。左侧的计算配额是请求 CPU、请求内存、限制 CPU 和限制内存。右侧的存储配额是请求存储、请求临时存储和限制临时存储。

**图 8-12** 资源配额分类



### 什么是限制范围？

在上一节中，您了解到通过使用资源配额，可以控制每个命名空间的聚合资源使用量，从而避免一个命名空间的对象独占集群资源，而其他命名空间的对象却因资源匮乏而无法运行。但即便如此，命名空间内仍可能出现某个对象占用该命名空间全部资源，而其他对象资源不足的情况。此时，限制范围就派上了用场。通过使用限制范围，您可以确保单个 Pod 不会独占命名空间的所有资源。

您可以通过 `LimitRange` 对象来创建限制范围。清单 8-8 展示了一个 `LimitRange` 配置示例。

```
apiVersion: v1
kind: LimitRange
metadata:
  name: ha-limit-range-all
spec:
  limits:
  - default:
      memory: 800Mi
      cpu: "800m"
    defaultRequest:
      memory: 600Mi
      cpu: "600m"
    max:
      cpu: "1500m"
      memory: 1500Mi
    min:
      cpu: "100m"
      memory: 100Mi
    type: Container
```

以下是清单 8-8 中提到的字段的详细说明：

*   `kind` 字段用于指定 Kubernetes 对象的类型，此处为限制范围。
*   `metadata.name` 字段用于指定此对象的名称，此处为 `ha-limit-range-all`。
*   `spec.limits.default` 字段用于指定 Pod 的默认 CPU 和内存限制（`spec.containers.resources.limits`）。
*   `spec.limits.defaultRequest` 字段用于指定 Pod 的默认 CPU 和内存请求（`spec.containers.resources.requests`）。
*   `spec.limits.max` 字段用于指定 Pod 可以请求的 CPU 和内存最大值。在此例中，我们指定每个 Pod 最多可以请求 1500 millicpu 和 1500 Mi 内存。
*   `spec.limits.min` 字段用于指定应请求的 CPU 和内存最小值。在此例中，我们指定每个 Pod 应至少请求 100 millicpu 和 100 Mi 内存。

> **注意**：限制范围始终在命名空间级别生效。如果在创建限制范围时没有显式指定命名空间，那么它将应用于当前的默认命名空间。

#### 资源配额和限制范围有什么区别？

资源配额用于对集群内命名空间中所有对象可以请求的计算资源总量设置阈值。而限制范围用于对命名空间内单个 Pod 可以请求的计算资源量设置阈值。

因此，如果您想确保集群内命名空间中的所有对象请求的计算资源总量不超过某个值，则应使用资源配额。如果您想确保命名空间中的单个 Pod 请求的计算资源量不超过某个值，则应使用限制范围。

### 可以创建具有显式 CPU 和内存请求与限制的 Pod 吗？

要指定 Pod 在创建时应获得的最小 CPU 和内存量，可以使用 Pod 规范的 `resources.requests` 字段。要指定 Pod 在其生命周期内可以获得的最大 CPU 和内存量，可以使用 Pod 规范的 `resources.limits` 字段。参见清单 8-9。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-requests-limits-pod
spec:
  containers:
  - name: ha-requests-limits-pod-c-1
    image: nginx:1.10.1
    command: [ "/bin/sh", "-c", "touch /tmp/readiness; sleep 180; rm -f /tmp/readiness; sleep 180; touch /tmp/readiness; sleep 180;" ]
    resources:
      limits:
        cpu: "500m"
        memory: "700Mi"
      requests:
        cpu: "500m"
        memory: "700Mi"
```

您可以将清单 8-9 中的模板/规范代码放入一个 YAML 文件中，然后使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令来执行它。对象创建完成后，您可以运行以下命令来检查 Pod 是否已使用指定的 CPU 和内存配置创建，如图 8-13 所示：

*   `kubectl get pods`
*   `kubectl describe pod ha-requests-limits-pod`

请注意，图 8-13 中显示的限制和请求值与清单 8-9 中指定的相同。这些是创建 Pod 时使用的请求和限制值。在清单 8-9 中，我们为请求和限制指定了相同的值；因此，在图 8-13 中，您会看到相同的值。但通常您不会这样做，在这种情况下，Pod 创建时实际使用的请求值和限制值将介于 `resources.requests` 和 `resources.limits` 值之间。

您还可以执行 `kubectl top pod ha-requests-limits-pod` 命令来验证 Pod 没有使用超过指定限制的资源，如图 8-14 所示。这些是 Pod 在特定时间点使用的 CPU 和内存值。

### 创建请求和限制过高的 Pod 时会发生什么？

如果您尝试创建的 Pod 的请求（`spec.containers.resources.requests`）和限制（`spec.containers.resources.limits`）过高，且节点上无法提供此类资源，那么该 Pod 的调度将失败并报错。

为了演示这一点，我们创建一个如清单 8-10 所示的 Pod 对象。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-too-high-resource-requests-pod-failure
spec:
  containers:
  - name: ha-too-high-resource-requests-pod-failure-c-1
    image: nginx:1.10.1
    resources:
      limits:
        memory: "500Gi"
        cpu: "100"
      requests:
        memory: "500Gi"
        cpu: "100"
```

在清单 8-10 中，我们请求了 500Gi 内存和 100 个 CPU，这在正常情况下任何节点都无法提供。

您可以将清单 8-10 中的模板/规范代码放入一个 YAML 文件中，然后使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令来执行它。您将看到 Pod 调度失败，并显示类似“Kubernetes 拒绝了请求，因为它违反了一个或多个约束条件”的错误消息。根据您使用的 Kubernetes 发行版，该错误消息可能不同，但详细的错误消息会明确指出调度失败是因为 Pod 请求的资源超过了允许的限制。



### 创建违反资源配额限制的 Pod 会发生什么？

如果你尝试创建一个违反了资源配额对象所指定限制的 Pod，该 Pod 的调度将失败并返回错误。

为了演示这一点，让我们创建如代码清单 8-7 所示的资源配额对象，以及如代码清单 8-11 所示的 Pod 对象。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-resource-quota-failure-pod
spec:
containers:
- name: ha-resource-quota-failure-pod-c-1
image: nginx:1.10.1
resources:
limits:
memory: "1.1Gi"
cpu: "1100m"
requests:
memory: "600Mi"
cpu: "600m"
代码清单 8-11
一个违反资源配额限制的 Pod 对象
```

在代码清单 8-11 的 `Pod` 对象中，我们指定的请求（`spec.containers.resources.requests`）和限制（`spec.containers.resources.limits`）都超过了代码清单 8-7 资源配额对象中定义的资源配额限制。因此，预期当我们尝试创建这个 Pod 对象时，它会因为超出资源配额限制而失败。

首先，创建代码清单 8-7 中的资源配额对象，然后尝试使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令创建代码清单 8-11 中的 Pod 对象。你会看到 Pod 创建失败并返回一个错误，如图 8-15 所示。请注意图 8-15 中的资源配额阈值与代码清单 8-7 中提到的阈值一致。

![](img/606829_1_En_8_Fig15_HTML.jpg)

执行日志显示，在创建 Pod 时，服务器返回了禁止错误，提示超出配额和限制请求。第一行和最后一行的突出显示文本包含波浪号、斜杠和第 8 章。

**图 8-15** 显示因超出资源配额限制导致 Pod 调度失败的执行日志

### 如何自动为 Pod 分配默认请求和限制？

如果你想为命名空间中创建的所有 Pod 自动分配默认的请求（`spec.containers.resources.requests`）和限制（`spec.containers.resources.limits`），可以使用 `LimitRange` 对象来实现。

为了演示这一点，让我们创建如代码清单 8-12 所示的限值范围对象，以及如代码清单 8-13 所示的 Pod 对象。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-no-requests-limits-pod
spec:
containers:
- name: ha-nginx-no-requests-limits-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
代码清单 8-13
一个没有指定任何请求和限制值的 Pod 对象
```

```
apiVersion: v1
kind: LimitRange
metadata:
name: ha-limit-range-defaults
spec:
limits:
- default:
memory: 800Mi
cpu: "800m"
defaultRequest:
memory: 600Mi
cpu: "600m"
type: Container
代码清单 8-12
用于分配默认值的限值范围对象
```

在代码清单 8-12 中，`spec.limits.default` 字段用于指定默认的 CPU 和内存限制（`spec.containers.resources.limits`），而 `spec.limits.defaultRequest` 字段则用于指定默认的 CPU 和内存请求（`spec.containers.resources.requests`）。

你可以将代码清单 8-12 和 8-13 中的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。首先，你应该创建限值范围对象，然后创建 Pod 对象。一旦两个对象都创建完成，你可以运行以下命令来检查 Pod 是否已使用介于代码清单 8-12 中 `spec.limits.defaultRequest` 和 `spec.limits.default` 值之间的默认值成功创建：

- `kubectl describe pod ha-nginx-no-requests-limits-pod`

![](img/606829_1_En_8_Fig16_HTML.jpg)

执行日志包含容器 ID、镜像、镜像 ID、端口、主机端口、状态、启动时间、就绪状态、重启次数、CPU 和内存的限制及请求、临时存储和环境。花括号包裹了限制和请求信息。

**图 8-16** 显示默认 CPU 和内存值的执行日志



### 如何为 Pod 定义最小和最大 CPU 与内存约束？

如果你想为 Pod 在其生命周期内可以接收的最小和最大 CPU 与内存定义约束，可以使用 `LimitRange` 对象。

为了演示这一点，我们先创建一个 `LimitRange` 对象，如代码清单 8-14 所示。为了观察如果我们尝试创建一个违反这些值的 Pod 会发生什么，我们复用了在代码清单 8-11 中创建的 Pod 对象。

```
apiVersion: v1
kind: LimitRange
metadata:
  name: ha-limit-range-min-max
spec:
  limits:
  - max:
      cpu: "500m"
      memory: 500Mi
    min:
      cpu: "100m"
      memory: 100Mi
    type: Container
Listing 8-14
一个包含最小和最大资源值的 LimitRange 对象
```

请注意，在代码清单 8-14 的 `LimitRange` 对象中，我们将最大 CPU 定义为 `500m`，最大内存定义为 `500Mi`；而在代码清单 8-11 的 `Pod` 对象中，我们将 CPU 请求定义为 `600m`，内存请求定义为 `600Mi`。因此，预期该 Pod 的创建应该会失败。

创建了代码清单 8-14 中的 `LimitRange` 对象后，你可以执行 `kubectl describe limitrange/ha-limit-range-min-max` 命令来验证该 `LimitRange` 对象是否已使用指定的值创建成功，如图 8-17 所示。另外请注意，我们并没有在 `LimitRange` 对象中定义默认值，但 `spec.limits.max` 字段的值被自动分配为默认值。然而，从技术角度来看，可以分别为最小值、最大值和默认值定义不同的值，如代码清单 8-8 中的 `LimitRange` 对象所示。

![](img/606829_1_En_8_Fig17_HTML.jpg)

该执行日志显示了名称、命名空间、类型、资源、最小值、最大值、默认请求、默认限制和最大限制。

图 8-17
描述限制范围值的执行日志

现在，如果你尝试从代码清单 8-11 创建 Pod 对象，Pod 的创建将会失败，并显示一个错误，如图 8-18 所示。这符合我们的预期，因为我们试图创建一个请求的计算资源超过 `LimitRange` 所允许范围的 Pod。

![](img/606829_1_En_8_Fig18_HTML.jpg)

该执行日志显示了创建 Pod 时来自服务器的错误、失败的 Pod 以及每个容器的最大 CPU 和内存使用量。第一行和最后一行中突出显示的文本内容为：波浪号、斜杠和第八章。

图 8-18
描述 Pod 创建失败的执行日志

**注意**

`LimitRange` 可用于指定 Pod 的默认 CPU 和内存值，以及 Pod 的最小和最大 CPU 与内存值。使用 `spec.limits.default` 和 `spec.limits.defaultRequest` 字段，你可以分配默认值。使用 `spec.limits.min` 和 `spec.limits.max` 字段，你可以分配最小值和最大值。

代码清单 8-14 中创建的 `LimitRange` 对象指定了该命名空间中任何 Pod 可以请求的最小和最大 CPU 及内存量，而代码清单 8-12 中创建的 `LimitRange` 对象则为未明确指定 CPU 和内存值的 Pod 设置了默认值。

### 当你创建一个没有显式 CPU 和内存请求与限制的 Pod 时会发生什么？

这可能有两种情况。

-   命名空间没有设置资源配额。
-   命名空间设置了资源配额。

#### 命名空间没有资源配额

这是一个直接的情况：如果命名空间没有设置资源配额，并且你尝试创建一个没有显式指定 CPU 和内存请求（`spec.containers.resources.requests`）或限制（`spec.containers.resources.limits`）的 Pod，那么 Pod 的创建将会成功，因为没有 Pod 可以违反的资源配额。

并且，由准入控制器或 `LimitRange` 对象指定的默认值将决定该 Pod 最终接收到的请求和限制值。

#### 命名空间有资源配额

如果命名空间有资源配额，并且你尝试创建一个没有显式指定 CPU 和内存请求（`spec.containers.resources.requests`）和限制（`spec.containers.resources.limits`）的 Pod，那么该 Pod 是否会被成功创建将取决于分配给它的默认值。如果默认值没有违反 `ResourceQuota` 指定的总量限制，则 Pod 将被成功创建；否则，Pod 的创建将会失败。

**回顾**

有两种方法可以为 Pod 分配默认的请求和限制值：第一种是使用 `LimitRange`，第二种是使用准入控制器。

### 什么是 Pod 优先级，它有什么用处？

Pod 优先级定义了 Pod 的优先级。Kubernetes 控制器将尝试按照为 Pod 定义的优先级顺序进行调度；优先级越高的 Pod 越先被调度。可以使用 `PriorityClass` 对象来创建优先级，并使用 Pod 规范中的 `spec.priorityClassName` 字段将 Pod 链接到此优先级对象。

假设你的集群中有许多 Pod，并且你知道并非所有的 Pod 都同等重要；有些 Pod 比其他 Pod 更重要。在这种情况下，你可以为每个 Pod 分配一个优先级，这样当 Kubernetes 控制器调度 Pod 时，如果节点资源不足，优先级较高的 Pod 将首先被调度。



#### 能否演示如何使用优先级对象？

要演示如何为 Pod 分配优先级，您可以创建一个如代码清单 8-15 所示的 `PriorityClass` 对象，以及一个如代码清单 8-16 所示的 Pod 对象。

```
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: ha-high-priority
value: 100
globalDefault: false
description: "此优先级类用于重要的 Pod。"
代码清单 8-15
一个 Pod 优先级对象
```

以下是对代码清单 8-15 中字段的详细说明：

-   `kind` 字段用于指定此 Kubernetes 对象的类型，此处为优先级类。
-   `metadata.name` 字段用于指定此对象的名称，此处为 `ha-high-priority`。此优先级对象名称将在 Pod 对象中被引用。
-   `value` 字段用于指定一个 32 位整数。该字段决定优先级。数值越高，优先级越高。
-   `globalDefault` 字段用于指定此优先级类是否为默认值。如果此字段的值为 `true`，则表示此优先级类应关联到未显式指定优先级的 Pod。这是一个可选字段。
-   `description` 字段用于添加一些描述对象用途的文字。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-high-priority-pod
spec:
  containers:
  - name: ha-high-priority-pod-c-1
    image: nginx:1.10.1
  priorityClassName: ha-high-priority
代码清单 8-16
一个关联了优先级类的 Pod 对象
```

在代码清单 8-16 中，请注意 `spec.priorityClassName` 字段的值与代码清单 8-15 中的优先级类对象名称相同。

您可以将代码清单 8-15 和 8-16 中的模板/规范代码放在一个 YAML 文件中，并使用 `kubectl create -f <<YAML_FILE_NAME>>` 命令执行它。创建对象后，您可以运行以下命令来检查优先级类对象是否已成功创建，以及 Pod 是否与指定的优先级类对象关联，如图 8-19 和 8-20 所示：

-   `kubectl get priorityclass`
-   `kubectl get pod ha-high-priority-pod -o custom-columns='POD_NAME:.metadata.name, PRIORITY_CLASS_NAME:.spec.priorityClassName, PRIORITY_VALUE:.spec.priority'`

![图 8-20：展示 Pod 优先级的执行日志](img/606829_1_En_8_Fig20_HTML.jpg)

执行日志显示了优先级类名称、优先级值和 Pod 名称。第一行和最后一行的高亮文本显示为波浪号、斜杠和第 8 章。

图 8-20  
展示 Pod 优先级的执行日志

![图 8-19：展示优先级类对象的执行日志](img/606829_1_En_8_Fig19_HTML.jpg)

执行日志显示了优先级类的名称、值、全局默认值和存续时间。第一行和最后一行的高亮文本显示为波浪号、斜杠和第 8 章。

图 8-19  
展示优先级类对象的执行日志

#### 如何确保某个 Pod 在其他 Pod 之前被删除？

Pod 优先级可用于确保这一点。

假设您有五个正在运行的 Pod，并且希望确保如果 Kubernetes 需要删除一个 Pod，特定 Pod 会先于其他任何 Pod 被删除。在这种情况下，您可以创建两个优先级类：`POD_HIGH` 和 `POD_LOW`。将 `POD_LOW` 优先级类附加到应该在其他任何 Pod 之前被删除的 Pod 上。

#### 能否有两个全局默认的优先级类？

不可以，只能有一个 `globalDefault` 值为 `true` 的 `PriorityClass` 对象。如果您尝试将另一个 `PriorityClass` 设置为全局默认值，则对象创建将会失败，如图 8-21 所示。

![图 8-21：展示 PriorityClass 对象创建失败的执行日志](img/606829_1_En_8_Fig21_HTML.jpg)

执行日志显示了创建 Pod 时来自服务器的优先级类错误。第一行和最后一行的高亮文本显示为波浪号、斜杠和第 8 章。

图 8-21  
展示 `PriorityClass` 对象创建失败的执行日志

#### 如果删除一个现有的 PriorityClass 对象会发生什么？

删除一个正在被某些运行中的 Pod 引用的现有 `PriorityClass` 对象不会对这些运行中的 Pod 产生任何影响。只是新的 Pod 无法使用被删除的 `PriorityClass` 对象的名称。

#### 低优先级 Pod 是否会被删除以为高优先级 Pod 让路？

是的，如果 Kubernetes 控制器无法调度高优先级 Pod，调度器将搜索可以移除的低优先级 Pod，以便高优先级 Pod 能够被调度。

#### 低优先级 Pod 会立即从节点上被驱逐吗？

不会，低优先级 Pod 不会立即从节点上被驱逐。如果 Pod 指定了 `spec.terminationGracePeriodSeconds` 值，那么 Pod 只有在该宽限期结束后才会被驱逐。

提示

将低优先级 Pod 的 `spec.terminationGracePeriodSeconds` 设置为较小的值，以便低优先级 Pod 的驱逐和高优先级 Pod 的调度能够快速进行。

## 污点与容忍度

在本节中，我们将讨论与污点和容忍度相关的概念：这是一种确保只有特定 Pod 被调度到特定节点上的方法。

### 什么是污点和容忍度？

简单来说，污点（Taints）和容忍度（Tolerations）用于避免将某些 Pod 调度到某些节点上。您可以为节点添加污点，那么只有能够容忍该污点的 Pod 才能被调度到该节点上。污点添加到节点上，而容忍度由 Pod 规范指定。

您可以使用 `kubectl taint` 命令为节点添加污点。您可以使用 Pod 规范的 `spec.tolerations` 字段为 Pod 添加容忍度。例如，如果您有一个名为 `ha-node` 的节点，您可以使用代码清单 8-17 中所示的命令添加一个虚拟污点。

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
代码清单 8-17
为节点添加污点的命令
```

执行此命令后，节点 `ha-node` 被添加了污点，那么只有能够容忍此污点的 Pod 才能被调度到此节点上。现在，要为 Pod 添加容忍度，您可以使用 `spec.tolerations` 字段，如代码清单 8-18 所示。

```
[...]
tolerations:
- key: "tk1"
  operator: "Equal"
  value: "tv1"
  effect: "NoSchedule"
[...]
代码清单 8-18
Pod 的示例容忍度
```

代码清单 8-18 指定此 Pod 容忍一个键为 `tk1`、值为 `tv1`、效果为 `NoSchedule` 的污点。

注意

Pod 上存在匹配的容忍度并不能保证该 Pod 一定会被调度到具有匹配污点的节点上，因为 Kubernetes 调度器仍会执行额外的检查来决定该 Pod 是否可以被调度到该节点上。

#### 污点和容忍度有什么用例？

污点和容忍度的一个良好用例是，当您希望确保节点得到最优利用，并且不希望任意 Pod 都被调度到该节点上时。

例如，如果您有一个配备了优化 GPU 处理器的节点，并且希望确保只有那些需要 GPU 处理的 Pod 才能被调度到这个节点上。在这种情况下，您可以在节点上定义一个污点 `hardware=GPU:NoSchedule`，然后只在那些需要 GPU 处理的 Pod 上添加相匹配的容忍度。



### 污点容忍度如何匹配污点？

如果污点的键值对及`effect`（效果）与容忍度的键值对及`effect`相匹配，则视为匹配。`effect`必须精确匹配。然而，键值对的匹配规则稍显宽松，具体说明见表 8-3。

**注意**

如果使用 `Exists` 运算符，只要污点与容忍度的键匹配，就始终视为匹配。实际上，如果你使用 `Exists` 运算符，则不应在配置中使用 `value` 字段。

**表 8-3** 污点-容忍度键值对匹配规则

| 污点键值 | 容忍度键值 | 说明 |
| --- | --- | --- |
| `tk1=tv1` | `key: "tk1"`<br>`operator: "Equal"`<br>`value: "tv1"` | 匹配，因为运算符为 `Equal` 且键值对匹配。 |
| `tk1=tv1` | `key: "tk2"`<br>`operator: "Equal"`<br>`value: "tv2"` | 不匹配，因为运算符为 `Equal` 且键值对不匹配。 |
| `tk1=tv1` | `key: "tk1"`<br>`operator: "Exists"` | 匹配，因为当运算符为 `Exists` 时，不需要 `value` 字段。 |
| `tk1=tv1`<br>`tk2=tv2`<br>`tk3=tv3` | `key: ""`<br>`operator: "Exists"` | 此 Pod 容忍度配置将匹配所有类型的污点，因为当运算符为 `Exists` 且 `key` 字段无值时，它变成了一种全局容忍度，可匹配所有类型的污点。 |

### 如何从节点上移除污点？

可以在 `kubectl taint` 命令的末尾附加一个减号（`-`）来移除污点。例如，如果要移除清单 8-17 中添加的污点，可以执行如清单 8-19 所示的命令。

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule-
```

*清单 8-19 从节点移除污点的命令*

### 污点和容忍度的不同效果有哪些？

污点和容忍度的 `effect` 字段可以使用以下三个值：`NoSchedule`、`PreferNoSchedule` 和 `NoExecute`。

#### NoSchedule

值为 `NoSchedule` 表示：如果 Pod 的容忍度与节点的污点不匹配，则不应将该 Pod 调度到该节点上。

#### PreferNoSchedule

值为 `PreferNoSchedule` 表示：如果 Pod 的容忍度与节点的污点不匹配，则“优先”不将该 Pod 调度到该节点上。对于 `PreferNoSchedule`，并没有硬性约束要求 Pod 一定不能被调度；如果调度器认为有必要，Pod 仍有可能被调度。

#### NoExecute

值为 `NoExecute` 的效果与 `NoSchedule` 相同。但除此之外，如果向节点添加了带有 `NoExecute` 效果的污点，并且 Pod 没有匹配的容忍度，则正在运行的 Pod 可能会被从该节点驱逐。

### 一个节点可以有多个污点吗？

可以，你可以向一个节点添加多个污点。

#### 如果节点上有多个污点会发生什么？

如果节点上有多个污点，则只有能够容忍所有污点的 Pod 才能被调度到该节点上。

为了演示多个污点和容忍度如何工作，我们向一个节点添加两个污点，如清单 8-20 所示，并创建一个带有容忍度的 Pod，如清单 8-21 所示。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-taint-toleration-pod-1
spec:
containers:
- name: ha-taint-toleration-pod-c-1
image: nginx:1.10.1
tolerations:
- key: "tk1"
operator: "Equal"
value: "tv1"
effect: "NoSchedule"
- key: "tk2"
operator: "Equal"
value: "tv2"
effect: "NoSchedule"
```

*清单 8-21 带有容忍度配置的 Pod 对象*

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
kubectl taint nodes ha-node tk2=tv2:NoSchedule
```

*清单 8-20 节点污点*

以下是对清单 8-20 和 8-21 所做操作的说明。

**此配置告诉我们：**

- 向名为 `ha-node` 的节点添加了两个污点：第一个是 `tk1=tv1:NoSchedule`，第二个是 `tk2=tv2:NoSchedule`。
- 在 Pod 中指定了两个容忍度：第一个的键值为 `tk1=tv1`，效果为 `NoSchedule`；第二个的键值为 `tk2=tv2`，效果为 `NoSchedule`。

**此配置的结果：**

- Pod 的第一个容忍度匹配节点的第一个污点，Pod 的第二个容忍度匹配节点的第二个污点。
- 因此，清单 8-21 中所示的 Pod 可以被调度到节点 `ha-node` 上。

清单 8-20 和 8-21 是针对多个污点和容忍度的正面场景，即 Pod 被调度到节点上。现在，让我们使用清单 8-22 和 8-23 来演示反面场景，即 Pod 不能被调度到节点上。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-taint-toleration-pod-2
spec:
containers:
- name: ha-taint-toleration-pod-c-1
image: nginx:1.10.1
tolerations:
- key: "tk1"
operator: "Equal"
value: "tv1"
effect: "NoSchedule"
- key: "tk2"
operator: "Equal"
value: "tv2"
effect: "NoSchedule"
```

*清单 8-23 带有容忍度配置的 Pod 对象*

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
kubectl taint nodes ha-node tk2=tv2:NoSchedule
kubectl taint nodes ha-node tk3=tv3:NoExecute
```

*清单 8-22 节点污点*

以下是对清单 8-22 和 8-23 所做操作的说明。

**此配置告诉我们：**

- 向名为 `ha-node` 的节点添加了三个污点：第一个是 `tk1=tv1:NoSchedule`，第二个是 `tk2=tv2:NoSchedule`，第三个是 `tk3=tv2:NoExecute`。
- 在 Pod 中指定了两个容忍度：第一个的键值为 `tk1=tv1`，效果为 `NoSchedule`；第二个的键值为 `tk2=tv2`，效果为 `NoSchedule`。

**此配置的结果：**

- Pod 的第一个容忍度匹配节点的第一个污点，Pod 的第二个容忍度匹配节点的第二个污点。然而，没有匹配节点第三个污点的容忍度。
- 因此，清单 8-23 中所示的 Pod 对象无法被调度到节点 `ha-node` 上。
- 值得注意的是，如果添加清单 8-22 中的三个污点时，Pod 已经在节点 `ha-node` 上运行，那么该 Pod 将被驱逐，因为第三个污点的效果是 `NoExecute`。但是，如果第三个污点的效果是 `NoSchedule`，则 Pod 不会被驱逐。



