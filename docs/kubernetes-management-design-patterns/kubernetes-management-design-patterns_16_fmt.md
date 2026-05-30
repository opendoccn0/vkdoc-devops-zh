# 10. 配置计算资源

Kubernetes 的资源模型简单、规范、可扩展且精确。Kubernetes 容器集群管理器提供两种类型的资源：计算资源和 API 资源。支持的计算资源（本章简称为“资源”）是 CPU 和 RAM（或内存）。对其他计算资源的支持，例如网络带宽、网络操作、存储空间、存储操作和存储时间，可能会在后续版本中添加。

## 问题

就可分配资源（CPU 和内存）而言，Kubernetes 节点的容量是固定的，必须在节点上运行的不同 Pod 之间进行分配。一个 Pod 对资源（CPU 和内存）也有一些固定的需求，并且在资源消耗方面具有一定的灵活性。资源使用中的问题是如何将资源分配给不同的 Pod，同时为 Pod 增加一些灵活性，使其能够在资源可用时使用超过最低请求的资源量。

## 解决方案

Kubernetes 提供了一种基于请求（requests）和限制（limits）的灵活资源使用设计模式，如图 10-1 所示。**请求**是一个 Pod 中的容器为了能够在节点上被调度和运行而请求的最小资源（CPU 和内存）。**限制**是可以分配给一个容器的最大资源（CPU 和内存）。

![A436976_1_En_10_Fig1_HTML.gif](img/A436976_1_En_10_Fig1_HTML.gif)

图 10-1. Kubernetes 资源请求与限制

## 概述

两种类型的资源，即计算资源和 API 资源，如图 10-2 所示。**计算资源**是可测量的数量，可以由 Pod 中的容器进行请求、分配给容器并由容器消耗。**API 资源**是 Kubernetes 对象（例如 Pod 和服务），它们会被写入 API 服务器并从 API 服务器中检索。

![A436976_1_En_10_Fig2_HTML.gif](img/A436976_1_En_10_Fig2_HTML.gif)

图 10-2. Kubernetes 资源类型

本章我们将仅讨论计算资源。默认情况下，容器或 Pod 可用的计算资源仅受节点容量限制。虽然资源由 Pod 中的容器消耗（一个 Pod 可以有一个或多个容器），但资源也被视为由 Pod 消耗。Pod 所请求、分配和消耗的资源，是该 Pod 中所有容器请求、分配和消耗的资源总和。节点容量由节点可用的资源组成，包括 CPU、内存以及可以在该节点上调度的最大 Pod 数量。对于每种资源（CPU、内存），分配给节点上运行的所有容器的资源总量不能超过该资源的节点容量。Kubernetes 调度器会确保在节点上调度 Pod 之前，该节点上有足够的资源可用。即使在调度 Pod 之后，调度器也会确保节点上分配的资源总量不超过节点容量（由于节点容量的限制，它本身也无法超过）。调度器仅监控由 `kubelet` 启动的容器，而不监控由 Docker 引擎启动的容器。本章将探讨以下主题：

*   计算资源的类型

*   资源请求与限制

*   服务质量

*   环境设置

*   查找节点容量

*   创建指定了资源的 Pod

*   超额分配资源限制

*   预留节点资源

## 计算资源的类型

Kubernetes 提供了两种类型的计算资源：CPU 和内存，如图 10-3 所示。

![A436976_1_En_10_Fig3_HTML.gif](img/A436976_1_En_10_Fig3_HTML.gif)

图 10-3. 计算资源的类型

计算资源也简称为“资源”，每种资源类型在容器级别都是一个可精确测量的数量。默认情况下，Pod 的计算资源是无限制的，仅受节点容量限制。Pod 的容器可以选择为每种类型的资源指定资源请求和限制级别，这将在下一节讨论。建议为资源请求和限制指定明确的值，原因如下：

*   这样做可以使调度器更容易将 Pod 分配到节点上。

*   使调度器更容易处理资源过剩和资源争用。

*   如果 Pod 的容器需要的容量超过节点容量，则可用的节点容量可能会使某些 Pod 无法在该节点上调度。指定资源请求和限制可以使 Pod 调度设计更加合理。

*   可以为开发和生产工作负载创建独立的命名空间，并设置不同的资源请求和限制，因为不同类型的工作负载的资源消耗不同。

*   通过为资源指定明确的请求和限制，可以更有效地利用集群资源。虽然超出节点容量是一个问题，但如果一个仅消耗节点容量一小部分的 Pod 被调度到节点上，而剩余的节点容量既不适合调度另一个 Pod，也不被已调度的 Pod 使用，那么该节点可能会被利用不足。

CPU 是处理器周期，以 CPU 核心（或简称为“CPU”）为单位进行测量；一个 CPU 核心可以是一个 AWS vCPU、一个 GCP 核心、一个 Azure vCore，或者是在具有超线程技术的裸机 Intel 处理器上的一个超线程。`cpu` 字段中的值 1 表示 1000 毫核。该值可以是 1 的倍数，例如 2、3 或 4。也可以指定小数形式的 CPU 值，该值会转换为乘以 1000 的毫核数。例如，值 .001 表示 1 毫核，这是可以指定的最小值；无法指定更精细的精度。

`memory` 字段的单位是字节，可以设置为一个普通整数（例如 134217728 或 135e6）、一个带有 SI 后缀的定点整数（例如 135M），或者对应的二进制倍数字节单位（例如 128Mi）。

## 资源请求与限制

除了节点容量施加的限制之外，容器可以请求特定数量的资源，并对其可使用的最大资源量设定限制。这被称为容器请求与限制。容器请求是保证提供给容器的资源数量；如果节点无法提供容器对每种资源类型的请求总量，调度器就不会将 Pod 分配到该节点上。容器限制是系统允许容器使用的最大资源数量。虽然已分配的资源请求总量不能超过该资源的节点容量限制，但资源限制的总和可以超过节点容量限制——前提是假设节点上的每个容器不会同时使用其最大资源限制。当运行在某个节点上的所有 Pod 的资源限制总和超过节点容量时，该节点就被认为是超配的。只要节点上的总资源消耗不超过节点容量，每个容器可以超出通过资源请求分配到的保证资源量，直至达到资源限制。但如果由于资源争用，节点上容器的总资源消耗超过节点容量，或趋向于超过节点容量，某些 Pod 可能必须被终止；并且如果 `restartPolicy` 设置为 Always，Pod 可能会被重启。

资源保证可分为可压缩资源和不可压缩资源。CPU 资源保证是可压缩的，而内存资源保证是不可压缩的。可压缩的 CPU 资源保证意味着，如果 Pod（或更具体地说，容器）超过其 CPU 限制，它们将被限制。如果分配给容器的超额内存被另一个进程（例如新启动的 Pod、系统任务或守护进程）请求，该容器可能会被限制回其保证的 CPU 级别。如果在分配给节点上所有 Pod 之后还有额外的 CPU 资源可用，并且最小请求（保证）CPU 以及系统任务和守护进程已获得所需 CPU，则额外的 CPU 将按照 Pod 的最小 CPU 请求（保证 CPU）的比例分配给各个 Pod。例如，如果一个节点有三个 Pod，其保证 CPU 分别被分配为 150m、300m 和 450m，那么额外的 CPU 将按照 1:2:3 的相同比例分配，直至每个容器的限制。CPU 资源是一种弹性资源，其分配范围在最小请求保证与资源限制之间。内存资源保证仅在一个方向上是弹性的；容器或 Pod 可以使用超过最小请求（保证）量的内存，直至达到限制，但如果一个容器消耗的内存超过其请求级别，并且另一个消耗少于最小保证级别的 Pod 开始消耗更多内存，或者系统任务或守护进程请求更多内存，则该 Pod 可能被终止。消耗内存少于或等于请求级别保证内存的容器永远不会被终止，除非某些系统任务或守护进程请求了更多内存。无论是否有可用空闲内存，消耗内存超过限制的容器都将被终止。

当提及节点容量时，实际上指的是节点可分配资源量，因为部分资源必须预留给系统组件和 Kubernetes 组件。资源请求和限制定义了一个范围 `0 <= request <= Node Allocatable` 以及 `request <= limit`。

Pod 规范中提供了表 10-1 中所示的资源请求和限制字段。

**表 10-1.** 计算资源的 Pod 规范字段

| Pod 规范字段 | 描述 |
| --- | --- |
| `spec.container[].resources.requests.cpu` | 容器请求的 CPU 资源。容器将获得指定请求量的 CPU 保证。调度器根据请求的 CPU 和节点上可用的 CPU 来调度 Pod。如果未指定，则默认为 `spec.container[].resources.limits.cpu`。 |
| `spec.container[].resources.requests.memory` | 容器请求的内存资源。容器将获得指定请求量的内存保证。调度器根据请求的内存量与节点上可用的内存量来调度 Pod。如果未指定，则默认为 `spec.container[].resources.limits.memory`。 |


| `spec.container[].resources.limits.cpu` | 容器可以使用的 CPU 上限。调度器不考虑 CPU 限制。`spec.container[].resources.limits.cpu` 的值必须大于或等于 `spec.container[].resources.requests.cpu`。默认为节点可分配容量。 |
| `spec.container[].resources.limits.memory` | 容器可以使用的内存上限。调度器不考虑内存限制。`spec.container[].resources.limits.memory` 的值必须大于或等于 `spec.container[].resources.requests.memory`。默认为节点可分配容量。 |

指定资源字段是可选的；如果未设置，值可能设置为 0 或默认值，具体实现因集群配置而异。以下是 `cpu` 和 `memory` 字段设置的一些示例：

```
containers:
- name: db
  image: mysql
  resources:
    requests:
      memory: "64Mi"
      cpu: ".1"
    limits:
      memory: "128Mi"
      cpu: ".5"
containers:
- name: db
  image: mysql
  resources:
    requests:
      memory: "64Mi"
      cpu: "100m"
    limits:
      memory: "64Mi"
      cpu: "500m"
containers:
- name: db
  image: mysql
  resources:
    requests:
      memory: "1Gi"
      cpu: "250m"
    limits:
      memory: "2Gi"
      cpu: "250m"
```

请求和限制会在启动容器时应用于 Docker `run` 命令，如表 10-2 所示。

**表 10-2.** Pod 规范字段对应的 Docker `run` 命令选项

| 规范字段 | Docker `run` 命令选项 | 描述 |
| --- | --- | --- |
| `spec.container[].resources.requests.cpu` | `--cpu-shares` | CPU 份额 |
| `spec.container[].resources.limits.cpu` | `--cpu-quota` | 设置 CPU CFS（完全公平调度器）配额 |
| `spec.container[].resources.limits.memory` | `--memory` 标志 | 内存限制 |

### 服务质量（QoS）

Kubernetes 的服务质量（QoS）是一个针对资源可用性的等级。需要最低资源水平的 Pod 或 Pod 内的容器，可以通过 `spec.container[].resources.requests.cpu` 和 `spec.container[].resources.requests.memory` 字段来请求有保障的资源。不需要保障资源的 Pod 则可以省略指定请求级别。每一种资源类型，Kubernetes 都为容器提供了三种 QoS 类。这些 QoS 类基于请求值和限制值，按优先级降序排列，如下方表 10-3 所示。

**表 10-3. QoS 类**

| QoS 类 | 描述 |
| --- | --- |
| Guaranteed（可保证） | 为所有容器中的所有资源都设置了限制值，并且可选地设置了请求值（不能为 0），并且这些值都相等。如果未设置请求值，则默认与限制值相同。这些是最高优先级的 Pod，除非系统任务或守护进程请求资源且没有更低优先级的 Pod 可用，否则它们不会被终止（由于内存不足）或被限流（由于 CPU 不足）。 |
| Burstable（可爆发） | 为一个或多个容器中的一种或多种资源设置了请求值，并且可选地设置了限制值（不能为 0），且这些值不相等。这些 Pod 具有中等优先级，并具有一定程度的资源保障。如果更高优先级的 Pod 或系统需要 CPU，并且没有 Best-Effort Pod 在运行，则该 Pod 的 CPU 可能会被限制。同样，如果更高优先级的 Pod 或系统需要内存，并且没有 Best-Effort Pod 在运行，则该 Pod 可能会被终止。 |
| Best-Effort（尽力而为） | 未为任何容器的任何资源设置请求值和限制值。这些是最低优先级的 Pod，如果另一个更高优先级的 Pod、系统任务或守护进程需要内存资源，它们可能会被终止。如果其他 Pod 或系统需要 CPU，其 CPU 可能会被限制。 |

QoS 策略假设交换分区（swap）已被禁用。

### 设置环境

使用 CoreOS Linux 创建一个 Kubernetes 集群作为 AWS CloudFormation。首先，从 Amazon Linux AMI 创建一个 AWS EC2 实例。通过 SSH 登录到该 EC2 实例。

```
ssh -i "docker.pem"  ec2-user@174.129.50.31
```

启动一个 CloudFormation，创建一个包含一个控制节点和三个工作节点的 Kubernetes 集群。安装 `kubectl` 二进制文件并列出节点：

```
./kubectl get nodes
```

Kubernetes 集群中的节点会被列出，如图 10-4 所示。

![A436976_1_En_10_Fig4_HTML.jpg](img/A436976_1_En_10_Fig4_HTML.jpg)

**图 10-4. Kubernetes 节点集群**

### 查找节点容量

可以通过描述节点来查找节点的容量。例如：

```
kubectl describe node ip-10-0-0-50.ec2.internal
```

`Capacity` 字段列出了节点的容量，包括 CPU、内存和 Pod 数量。`Allocatable` 字段列出了可分配的 CPU、内存和 Pod 数量，如图 10-5 所示。

![A436976_1_En_10_Fig5_HTML.jpg](img/A436976_1_En_10_Fig5_HTML.jpg)

**图 10-5. 节点容量，总量与可分配量**

CPU 和内存的请求与限制（包括已分配的资源）也会被列出，但如果节点上没有运行任何 Pod，初始时所有数值都应该为 0，如图 10-6 所示。

![A436976_1_En_10_Fig6_HTML.jpg](img/A436976_1_En_10_Fig6_HTML.jpg)

**图 10-6. CPU 和内存的请求与限制**

对于控制节点，节点描述中应始终将已分配资源列为 0，因为该节点不可调度，如图 10-7 中 Type 列显示的 `NodeNotSchedulable` 所示。

![A436976_1_En_10_Fig7_HTML.jpg](img/A436976_1_En_10_Fig7_HTML.jpg)

**图 10-7. 控制节点不可调度**

### 创建指定了资源的 Pod

在本节中，我们将创建一个示例 Pod，并为其容器指定资源请求和限制。使用 Docker 镜像 `mysql` 创建一个用于副本控制器的定义文件 `mysql.yaml`。指定容器的资源请求和限制。在同一列表中，每种资源类型只能被指定一次。

```
apiVersion: v1
kind: ReplicationController
metadata:
name: mysql-v1
labels:
app: mysql-app
spec:
replicas: 3
selector:
app: mysql-app
deployment: v1
template:
metadata:
labels:
app: mysql-app
deployment: v1
spec:
containers:
-
env:
-
name: MYSQL_ROOT_PASSWORD
value: mysql
image: mysql
name: mysql
ports:
-
containerPort: 3306
resources:
requests:
memory: "64Mi"
cpu: "250m"
limits:
memory: "128Mi"
cpu: "500m"
```

定义文件 `mysql.yaml` 在 `vi` 编辑器中的显示如图 10-8 所示。

![A436976_1_En_10_Fig8_HTML.jpg](img/A436976_1_En_10_Fig8_HTML.jpg)

**图 10-8. 副本控制器定义文件 `mysql.yaml`**

使用定义文件创建副本控制器：

```
./kubectl create -f mysql.yaml
```

列出集群范围内的 Pod：


```
./kubectl get pods
```

初始时，Pod 可能未处于运行状态或未就绪。一分钟后再次列出 Pod，所有 Pod 应该都处于运行状态。每个 Pod 被调度到不同的节点上，如图 10-9 所示。

![A436976_1_En_10_Fig9_HTML.jpg](img/A436976_1_En_10_Fig9_HTML.jpg)

**图 10-9. 每个 Pod 被调度到不同的节点上**

描述一个节点以查找该节点上的资源消耗，如图 10-10 所示。该节点上只运行了一个 Pod。列出了默认命名空间中每个 Pod 的 CPU 和内存请求与限制。其中显示了 MySQL Pod 的 CPU 请求为 `250m`、CPU 限制为 `500m`，以及内存请求为 `64Mi`、内存限制为 `128Mi`。同时列出了已分配的 CPU 和内存请求与限制。已分配的 CPU 和内存请求小于限制，这是期望的水平。

![A436976_1_En_10_Fig10_HTML.jpg](img/A436976_1_En_10_Fig10_HTML.jpg)

**图 10-10. 可调度节点上的 CPU 和内存请求与限制**

描述一个使用前述设置启动的 Pod，应能列出资源类型的限制和请求，如图 10-11 所示（Pod 名称可能来自使用相同设置的其他次运行）。

![A436976_1_En_10_Fig11_HTML.jpg](img/A436976_1_En_10_Fig11_HTML.jpg)

**图 10-11. Pod 的 CPU 和内存请求与限制**

资源限制值必须设置得高于请求值。例如，将限制值设置为低于请求值，如图 10-12 所示。

![A436976_1_En_10_Fig12_HTML.jpg](img/A436976_1_En_10_Fig12_HTML.jpg)

**图 10-12. Pod 的 CPU 和内存请求设置得高于限制值**

当创建 Pod 时，会生成一个错误，提示 CPU 和内存的限制必须高于请求值，如图 10-13 所示。

![A436976_1_En_10_Fig13_HTML.jpg](img/A436976_1_En_10_Fig13_HTML.jpg)

**图 10-13. 指示资源限制值无效的错误**

`cpu` 可以指定为小数（例如 `0.3`）而不是绝对值，如图 10-14 所示。`cpu` 值为 `0.3` 等同于 `300m`。在该例中，请求值与限制值相等。

![A436976_1_En_10_Fig14_HTML.jpg](img/A436976_1_En_10_Fig14_HTML.jpg)

**图 10-14. 以小数形式指定的 CPU**

创建副本控制器并列出 Pod。三个副本被调度到三个不同的节点上。将 RC 扩展到六个 Pod。这六个 Pod 被调度到这三个节点上，每个节点上有两个 Pod，如图 10-15 所示。

![A436976_1_En_10_Fig15_HTML.jpg](img/A436976_1_En_10_Fig15_HTML.jpg)

**图 10-15. 每个节点上调度了两个 Pod**

### Pod 副本数与资源限制

Pod 副本的数量是有限制的，因为随着副本增多，可能会逐渐接近每个节点的资源容量。根据之前的设置，已调度了七个副本，如图 10-16 所示。其中一个节点上有三个 Pod。

![A436976_1_En_10_Fig16_HTML.jpg](img/A436976_1_En_10_Fig16_HTML.jpg)

**图 10-16. Kubernetes 集群容量有限，此示例中允许在三个节点上调度七个 Pod**

描述包含三个 Pod 的节点，您会发现 CPU 和内存的资源消耗均达到 90%，如图 10-17 所示。该节点上无法再调度更多的 Pod。

![A436976_1_En_10_Fig17_HTML.jpg](img/A436976_1_En_10_Fig17_HTML.jpg)

**图 10-17. 资源消耗达到 90%**

最低允许的内存限制为 4 MB。

### Pod 数量限制

节点上可调度的 Pod 数量受到该节点可分配容量的限制，其中包括 Pod 数量上限为 110。为了演示，我们将 RC 扩展到 400 个 Pod。RC 被扩展到 400 个副本，且未产生错误，如图 10-18 所示。

![A436976_1_En_10_Fig18_HTML.jpg](img/A436976_1_En_10_Fig18_HTML.jpg)

**图 10-18. 扩展到 400 个节点**

但是，400 个 Pod 无法在三个节点上运行；这不仅受到每个节点 Pod 数量上限的限制，还受到可分配 CPU 和内存的限制。无法运行的 Pod 将处于 `Pending` 状态，并且没有为其分配节点，如图 10-19 所示。

![A436976_1_En_10_Fig19_HTML.jpg](img/A436976_1_En_10_Fig19_HTML.jpg)

**图 10-19. Pod 处于 `Pending` 状态**

将 RC 缩减回五个副本。`Pending` 状态的 Pod 不会立即被移除。但会列出五个正在运行的 Pod，如图 10-20 所示。

![A436976_1_En_10_Fig20_HTML.jpg](img/A436976_1_En_10_Fig20_HTML.jpg)

**图 10-20. Pod 处于 Pending 状态**

将 RC 扩展到 10 个副本。只有七个 Pod 处于 `Running` 状态，其他 Pod 处于 `Pending` 状态，如图 10-21 所示。

![A436976_1_En_10_Fig21_HTML.jpg](img/A436976_1_En_10_Fig21_HTML.jpg)

**图 10-21. 扩展到 10 个副本，10 个 Pod 中只有 7 个 `Running`**

### 过度承诺资源限制

如前面的示例所示，在分配请求消耗了可分配 CPU 的 90% 的情况下，一个节点上最多可以调度三个 Pod。内存限制达到了 300%，这意味着限制被过度承诺。如果所有 Pod 同时请求其最大可分配内存，资源消耗将超过 100%，一些 Pod 将会终止。即使节点上只有一个 Pod，内存限制也被过度承诺到 109%，尽管幅度不大，如图 10-22 所示。

![A436976_1_En_10_Fig22_HTML.jpg](img/A436976_1_En_10_Fig22_HTML.jpg)

**图 10-22. 过度承诺的内存限制**

### 预留节点资源

Pod 并不是节点上消耗资源的唯一对象或进程。为诸如系统进程之类的非 Pod 进程预留一些资源可能是合适的。可以通过运行一个占位 Pod 来预留资源。创建一个 Pod 定义文件 `pod-reserve-resource.yaml`。运行 Docker 镜像 `gcr.io/google_containers/pause` 并指定要预留资源的资源限制，例如 `cpu` 为 200m，`memory` 为 200Mi。

```yaml
apiVersion: v1
kind: Pod
metadata:
name: reserve-resource
spec:
containers:
- name: reserve-resource
image: gcr.io/google_containers/pause:0.8.0
resources:
limits:
cpu: “0.1”
memory: 200Mi
```

Pod 定义文件显示在图 10-23 的 `vi` 编辑器中。

![A436976_1_En_10_Fig23_HTML.jpg](img/A436976_1_En_10_Fig23_HTML.jpg)

**图 10-23. 用于预留资源的 Pod 定义**

首先，创建占位 Pod，如图 10-24 所示。然后创建 MySQL RC。

![A436976_1_En_10_Fig24_HTML.jpg](img/A436976_1_En_10_Fig24_HTML.jpg)

**图 10-24. 创建用于预留资源的 Pod 和用于 MySQL 的 RC**

描述 `reserve-resource` Pod，您会发现它正在预留指定的资源，如图 10-25 所示。

![A436976_1_En_10_Fig25_HTML.jpg](img/A436976_1_En_10_Fig25_HTML.jpg)

**图 10-25. 资源预留 Pod 的描述**

### 总结

在本章中，我们讨论了计算资源的配置和使用。可配置的两种计算资源是 CPU 和内存。可以为每种资源指定两个配置值：请求值和限制值。然后，我们创建了一个配置了计算资源请求和限制的 Pod。我们还讨论了过度承诺资源以及在节点上预留资源。在下一章中，我们将讨论使用 ConfigMap。