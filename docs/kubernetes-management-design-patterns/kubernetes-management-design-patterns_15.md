# 9. 在节点上调度 Pod

调度涉及找到需要运行的 Pod，并在集群的节点上运行（调度）它们。

### 问题

容器之间通常存在依赖关系，需要将它们置于同一节点以降低它们之间的网络延迟。Pod 抽象可以封装多个容器，这解决了将具有依赖关系的容器置于一处的问题。该模式可以进一步扩展到具有依赖关系的 Pod（它们需要运行在同一或不同机器（节点）上）。

### 解决方案

在 Brendan Burns 和 David Oppenheimer 近期发表的论文《Design Patterns for Container-based Distributed Systems》（[`https://www.usenix.org/node/196347`](https://www.usenix.org/node/196347)）中，讨论了三种类型的容器设计模式：

1.  单一容器管理模式
2.  单节点、多节点应用模式
3.  多节点应用模式

所有这些设计模式都要求将 Pod 调度到集群中的特定节点上。Kubernetes 提供了多种选项，用于将 Pod 调度到集群内的特定节点上。用于在节点上调度 Pod 的序列如图 9-1 所示。

![A436976_1_En_9_Fig1_HTML.gif](img/A436976_1_En_9_Fig1_HTML.gif)

**图 9-1.** 调度 Pod 时使用的序列

### 概述

Kubernetes Scheduler 是一个 Kubernetes 组件或进程，与其他组件（如 API Server）一起运行。Scheduler 的目的是监控 API 中需要调度的 Pod，找到合适的节点来调度 Pod，并逐个调度 Pod。本章考察以下主题：

*   定义调度策略
*   设置环境
*   使用默认调度器
*   在没有节点选择器的情况下调度 Pod
*   设置节点标签
*   使用节点选择器调度 Pod
*   设置节点亲和性
    *   设置 `requiredDuringSchedulingIgnoredDuringExecution`
    *   设置 `preferredDuringSchedulingIgnoredDuringExecution`


好的，遵照您的要求，以下是翻译后的中文文档：


### 定义调度策略

调度是由一个调度策略决定的，该策略涉及谓词和优先级函数。调度过程如下，从所有节点都有资格调度一个 pod 开始：

1.  使用过滤策略的谓词来筛选节点。筛选节点的目的是排除那些不满足 pod 某些要求的节点。
2.  使用优先级函数对节点进行排序。
3.  将 Pod 调度到优先级最高的节点上。如果有多个节点优先级相同，则随机选择一个节点。

表 9-1 讨论了一些实现过滤策略的显著谓词。

**表 9-1.** 过滤策略的谓词

| 谓词 | 描述 |
| --- | --- |
| `NoDiskConflict` | 评估因 Pod 请求的卷是否会导致任何磁盘冲突。支持的卷类型包括 AWS EBS、GCE PD 和 Ceph RBD。 |
| `NoVolumeZoneConflict` | 考虑区域限制，评估 Pod 请求的卷在该区域是否可用。 |
| `PodFitsResources` | 验证节点上的可用资源（CPU 和内存）是否满足 Pod 的资源需求。 |
| `PodFitsHostPorts` | 验证 Pod 请求的 `HostPort` 是否已被占用。 |
| `HostName` | 如果 Pod 的 spec 指定了节点名称，则过滤掉所有其他节点。 |
| `MatchNodeSelector` | 过滤掉那些没有与 Pod 的 `nodeSelector` 字段以及（如果指定了）`scheduler.alpha.kubernetes.io/affinity` Pod 注解中设置的标签相匹配的节点。 |
| `MaxEBSVolumeCount` | 验证附加的 EBS 卷数量是否超过 39 个可用卷的限制（40 个可用卷中有 1 个预留给根卷）。 |
| `MaxGCEPDVolumeCount` | 验证附加的 GCE PD 卷数量是否超过 16 个可用卷的限制。 |
| `CheckNodeMemoryPressure` | 最低优先级（BestEffort）的 Pod 不能调度到存在内存压力条件的节点上。 |
| `CheckNodeDiskPressure` | Pod 不能调度到存在磁盘压力条件的节点上。 |

在过滤掉不合适的节点后，使用优先级函数对剩余节点进行排序。表 9-2 讨论了一些显著的优先级函数。

**表 9-2.** 优先级函数

| 优先级函数 | 描述 |
| --- | --- |
| `LeastRequestedPriority` | 此优先级函数的目的是在节点之间分散资源消耗。在计算空闲资源比例（如果 Pod 调度到该节点上，该节点将空闲的比例）时，CPU 和内存权重相同，公式为：(容量 – 节点上所有 Pod 的请求总和 – 正在调度的 Pod 的请求) / 容量)。选择空闲比例最大的节点进行调度。 |
| `BalancedResourceAllocation` | 此优先级函数的目的是平衡 CPU 和内存利用率。 |
| `SelectorSpreadPriority` | 目的是避免将同一个 replication controller、replica set 或 service 中的 Pod 调度到同一个节点或区域上。 |
| `CalculateAntiAffinityPriority` | 目的是避免将同一个 service 中的 Pod 调度到具有特定标签的相同标签值的节点上。 |
| `ImageLocalityPriority` | 目的是优先调度到那些已经安装了部分或全部镜像包的节点上。优先选择已安装包体积更大的节点。 |
| `NodeAffinityPriority` | 使用 `preferredDuringSchedulingIgnoredDuringExecution` 和 `requiredDuringSchedulingIgnoredDuringExecution` 评估节点亲和性。 |

最终的节点排序是使用加权优先级函数分数计算得出的。对于每个应用的优先级函数，每个节点都会获得一个 1-10 范围内的分数，最终分数通过为每个优先级函数分配一个权重来计算。例如，给定三个优先级函数 `priorityFunc1Score`、`priorityFunc2Score` 和 `priorityFunc3Score`，最终分数计算如下：

```
RankingScoreNodeA = (weight1 * priorityFunc1Score) + (weight2 * priorityFunc2Score) + (weight3 * priorityFunc3Score)
```

选择得分最高的节点来调度 Pod。

由默认谓词和优先级函数确定的默认调度策略，可以使用以下过程之一进行自定义或覆盖：

1.  向调度器使用 `--policy-config-file` 参数。策略配置文件是一个 JSON 文件，例如 [`https://github.com/kubernetes/kubernetes/blob/master/examples/scheduler-policy-config.json`](https://github.com/kubernetes/kubernetes/blob/master/examples/scheduler-policy-config.json)。
2.  分别修改 `plugin/pkg/scheduler/algorithm/predicates/predicates.go` 和/或 `plugin/pkg/scheduler/algorithm/priorities/priorities.go` 中的默认谓词和/或优先级函数，并在 `plugin/pkg/scheduler/algorithmprovider/defaults/defaults.go` 中的 `defaultPredicates()` 和/或 `defaultPriorities()` 中注册该策略。

### 设置环境

我们将使用基于 CoreOS 的 AWS EC2 Cloud Formation 来运行一个包含一个控制节点和三个工作节点的 Kubernetes 集群。使用 Amazon Linux AMI 启动一个 EC2 实例。通过 SSH 登录到该 EC2 实例：

```
ssh -i docker.pem ec2-user@54.197.206.44
```

为 Kubernetes 集群启动云配置，并将控制器的公网 IP 地址注册到公网 DNS 名称中。在配置集群时，在 `cluster.yaml` 的 `kubernetesVersion` 字段中将 Kubernetes 版本设置为 `v1.3.0_coreos.1`。

安装 `kubectl` 二进制文件。客户端和服务器版本都应该是 1.3，如图 9-2 所示。

![A436976_1_En_9_Fig2_HTML.jpg](img/A436976_1_En_9_Fig2_HTML.jpg)

**图 9-2.** 列出 Kubernetes 版本

通过 SSH 登录到控制节点实例：

```
ssh -i "kubernetes-coreos.pem" core@50.19.44.241
```

列出节点：

```
kubectl get nodes
```

控制节点和三个工作节点被列为运行状态，但控制节点不可调度，如图 9-3 中的 `SchedulingDisabled` 所示。

![A436976_1_En_9_Fig3_HTML.jpg](img/A436976_1_En_9_Fig3_HTML.jpg)

**图 9-3.** 列出节点；主节点不可调度



### 使用默认调度器

默认调度器 `kube-scheduler` 在 Kubernetes 进程（组件）启动时会自动启动。组件状态列表中应包含 `scheduler` 组件，如图 9-4 所示。

![A436976_1_En_9_Fig4_HTML.jpg](img/A436976_1_En_9_Fig4_HTML.jpg)

图 9-4. 列出 `scheduler` 的组件状态

`kube-scheduler` 的 Pod 会在 `kube-system` 命名空间中启动，如图 9-5 所示。

![A436976_1_En_9_Fig5_HTML.jpg](img/A436976_1_En_9_Fig5_HTML.jpg)

图 9-5. 列出 `kube-system` 命名空间中的 Pod，包括 `kube-scheduler` Pod

`kube-scheduler` 命令可用于使用自定义设置启动 `kube-scheduler`。可使用 `kube-scheduler –help` 列出可用的命令参数，如图 9-6 所示。

![A436976_1_En_9_Fig6_HTML.jpg](img/A436976_1_En_9_Fig6_HTML.jpg)

图 9-6. `kube-scheduler` 命令用法

用于启动 Kubernetes 组件（包括 API Server、Controller Manager、Proxy 和 Scheduler）Pod 的配置文件位于 `/etc/kubernetes/manifests` 目录中，如图 9-7 所示；其中 `kube-scheduler.yaml` 文件就是调度器所需的文件。

![A436976_1_En_9_Fig7_HTML.jpg](img/A436976_1_En_9_Fig7_HTML.jpg)

图 9-7. 列出 `/etc/kubernetes/manifests` 目录中的文件

可以在 `vi` 编辑器中自定义 `kube-scheduler` Pod 的规范，如图 9-8 所示。

![A436976_1_En_9_Fig8_HTML.jpg](img/A436976_1_En_9_Fig8_HTML.jpg)

图 9-8. `vi` 编辑器中的 `kube-scheduler` `.yaml` 文件

如果希望 `kube-scheduler` Pod 规范的修改生效，则必须重启 kubelet，如图 9-9 所示。

![A436976_1_En_9_Fig9_HTML.jpg](img/A436976_1_En_9_Fig9_HTML.jpg)

图 9-9. 重启 kubelet

每个 Kubernetes 组件（包括调度器）都会启动一个容器。可以使用 `docker ps` 命令列出这些容器。应该能够看到 `k8s_kube-schduler` 容器，如图 9-10 所示。

![A436976_1_En_9_Fig10_HTML.jpg](img/A436976_1_En_9_Fig10_HTML.jpg)

图 9-10. 列出 Docker 容器，包括 `k8s_kube-scheduler`

在 Kubernetes 集群运行时，`scheduler` 容器无法被终止。如果显式停止 `scheduler` 容器，该容器会重新启动，如图 9-11 中列出的第一个容器 `k8s_kube-schduler` 所示，其启动时间为 6 秒前。

![A436976_1_En_9_Fig11_HTML.jpg](img/A436976_1_En_9_Fig11_HTML.jpg)

图 9-11. 停止 `k8s_kube-schduler` 容器后会自动重启

可以使用 `kubectl describe pod` 命令获取 `kube-scheduler` Pod 的描述信息，包括用于启动调度器的命令，如图 9-12 所示。

![A436976_1_En_9_Fig12_HTML.jpg](img/A436976_1_En_9_Fig12_HTML.jpg)

图 9-12. 列出 `kube-scheduler` 的 Pod 描述信息

`scheduler` 组件无法被删除，如图 9-13 所示。

![A436976_1_En_9_Fig13_HTML.jpg](img/A436976_1_En_9_Fig13_HTML.jpg)

图 9-13. `scheduler` 组件无法被删除

Pod 上可选的 `scheduler.alpha.kubernetes.io/name` 注解可用于指定要使用的调度器。接下来，我们将演示此注解的使用方法。创建一个名为 `pod1.yaml` 的 Pod 定义文件：

```
sudo pod1.yaml
```

在第一个示例中，我们不指定 `scheduler.alpha.kubernetes.io/name` 注解。将以下内容复制到 `pod1.yaml` 文件中：

```
apiVersion: v1
kind: Pod
metadata:
name: pod-without-annotation
labels:
name: multischeduler
spec:
containers:
-
image: "gcr.io/google_containers/pause:2.0"
name: pod-without-annotation
```

`pod1.yaml` 文件在 `vi` 编辑器中显示如图 9-14 所示。

![A436976_1_En_9_Fig14_HTML.jpg](img/A436976_1_En_9_Fig14_HTML.jpg)

图 9-14. 没有调度器注解的 Pod 定义

使用定义文件创建一个 Pod：

```
./kubectl create -f pod1.yaml
```

随后，列出 Pod：

```
./kubectl get pods -o wide
```

`pod-without-annotation` 被创建并列出，如图 9-15 所示。使用 `default` 调度器并采用默认调度策略来调度此 Pod。

![A436976_1_En_9_Fig15_HTML.jpg](img/A436976_1_En_9_Fig15_HTML.jpg)

图 9-15. 没有调度器注解的 Pod 定义

接下来，我们将在 Pod 定义文件中使用 `scheduler.alpha.kubernetes.io/name` 注解。创建另一个名为 `pod2.yaml` 的 Pod 定义文件，并将以下代码复制到其中。`scheduler.alpha.kubernetes.io/name` 注解被显式设置为 `default-scheduler`：

```
apiVersion: v1
kind: Pod
metadata:
annotations:
scheduler.alpha.kubernetes.io/name: default-scheduler
labels:
name: multischeduler
name: default-scheduler
spec:
containers:
-
image: "gcr.io/google_containers/pause:2.0"
name: pod-with-default-scheduler-annotation-container
```

`pod2.yaml` 文件在 `vi` 编辑器中显示如图 9-16 所示。

![A436976_1_En_9_Fig16_HTML.jpg](img/A436976_1_En_9_Fig16_HTML.jpg)

图 9-16. 带有调度器注解的 Pod 定义

使用 `pod2.yaml` 定义文件创建一个 Pod：

```
./kubectl create -f pod2.yaml
```

创建并列出 Pod `pod-with-default-scheduler-annotation-container`，如图 9-17 所示。

![A436976_1_En_9_Fig17_HTML.jpg](img/A436976_1_En_9_Fig17_HTML.jpg)

图 9-17. 创建并列出带有调度器注解的 Pod

无论是否显式指定，都会使用 `default` 调度器。为验证确实使用了 `default-scheduler`，可以列出 Events。名为 `pod-with-default-scheduler-annotation-container` 的 Pod 被列出，并显示已使用 `default-scheduler` 调度，`pod-without-annotation` 也是如此，如图 9-18 所示。

![A436976_1_En_9_Fig18_HTML.jpg](img/A436976_1_En_9_Fig18_HTML.jpg)

图 9-18. 使用 `default-scheduler` 调度 Pod

### 无需节点选择器调度 Pod

Pod 规范中的 `nodeSelector` 字段可用于选择 Pod 将要调度到的节点。`nodeSelector` 字段指定一个标签，该标签应与目标节点的标签一致，以便 Pod 被调度到该节点上。如果未指定 `nodeSelector`，则 `nginx` Pod 的 Pod 定义文件 (`pod.yaml`) 将类似于以下内容：

```
apiVersion: v1
kind: Pod
metadata:
name: nginx
labels:
env: test
spec:
containers:
- name: nginx
image: nginx
imagePullPolicy: IfNotPresent
```

使用定义文件运行 Pod：

```
kubectl create -f pod.yaml
```

Pod 将使用默认调度策略被调度到合适的节点上。



### 设置节点标签

接下来，我们将使用标签来匹配 Pod 与节点。首先，我们需要在节点上设置标签。可以使用 `kubectl get nodes` 命令查找要设置标签的节点名称，如前文图 9-3 所示。为节点添加标签的语法如下：

```
kubectl label nodes <节点名称> <标签键>=<标签值>
```

Kubernetes 还提供了一些内置标签，这些标签同样可以在 `nodeSelector` 字段中使用，但每次只能指定一个标签：`kubernetes.io/hostname`、`failure-domain.beta.kubernetes.io/zone`、`failure-domain.beta.kubernetes.io/region`、`beta.kubernetes.io/instance-type`。

例如，为节点 `ip-10-0-0-151.ec2.internal` 添加标签 `kubernetes.io/image-name=nginx`：

```
kubectl label nodes ip-10-0-0-151.ec2.internal kubernetes.io/image-name=nginx
```

类似地，为节点 `ip-10-0-0-152.ec2.internal` 添加标签：

```
kubectl label nodes ip-10-0-0-152.ec2.internal kubernetes.io/image-name=hello-world
```

节点已成功添加标签，如图 9-19 所示。

![A436976_1_En_9_Fig19_HTML.jpg](img/A436976_1_En_9_Fig19_HTML.jpg)  
**图 9-19.** 为节点添加标签

使用 `kubectl get nodes` 命令的 `--show-labels` 参数列出节点及其标签。除了默认标签外，新增的标签也会被列出，如图 9-20 所示。

![A436976_1_En_9_Fig20_HTML.jpg](img/A436976_1_En_9_Fig20_HTML.jpg)  
**图 9-20.** 列出包含标签的节点

使用标签将 Pod 与节点匹配时，可能产生以下结果之一：
1.  Pod 被调度到具有匹配标签的节点上。
2.  如果指定了节点亲和性，Pod 可能被调度到没有标签的节点上。
3.  Pod 无法被调度。

在接下来的章节中，我们将基于本节中已标注标签和未标注标签的节点，逐一讨论上述情况。

### 使用节点选择器调度 Pod

Pod 规范中的 `nodeSelector` 字段可用于显式为 Pod 选择节点。要将 Pod 分配至特定标签，需要创建 Pod 定义文件 `pod-nginx.yaml`。将以下代码复制到该定义文件中：

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  nodeSelector:
    kubernetes.io/image-name: nginx
```

生成的 `pod-nginx.yaml` 文件在 `vi` 编辑器中的显示效果如图 9-21 所示。

![A436976_1_En_9_Fig21_HTML.jpg](img/A436976_1_En_9_Fig21_HTML.jpg)  
**图 9-21.** Pod 定义文件 `pod-nginx.yaml`

使用该定义文件创建 Pod：

```
kubectl create -f pod-nginx.yaml
```

类似地，创建另一个 Pod 定义文件 `pod-helloworld.yaml`。将以下内容复制到 `pod-helloworld.yaml` 中：

```
apiVersion: v1
kind: Pod
metadata:
  name: hello-world
  labels:
    env: test
spec:
  containers:
  - name: hello-world
    image: hello-world
    imagePullPolicy: IfNotPresent
  nodeSelector:
    kubernetes.io/image-name: hello-world
```

使用该 Pod 定义文件创建 Pod：

```
kubectl create -f pod-helloworld.yaml
```

列出集群范围内的所有 Pod：

```
kubectl get pods -o wide
```

图 9-22 中上述命令的输出显示，两个 Pod 已被创建并启动。最初，Pod 可能处于未运行状态。

![A436976_1_En_9_Fig22_HTML.jpg](img/A436976_1_En_9_Fig22_HTML.jpg)  
**图 9-22.** 创建使用了 `nodeSelector` 的 Pod

再次列出 Pod 及其所在节点，此时 Pod 应处于运行中或已完成状态。Node 列显示了 Pod 运行所在的节点，如图 9-23 所示。

![A436976_1_En_9_Fig23_HTML.jpg](img/A436976_1_En_9_Fig23_HTML.jpg)  
**图 9-23.** 列出包含节点信息的 Pod

使用节点名称获取两个节点的标签，如图 9-24 所示。每个节点的标签中都包含了该节点上已调度 Pod 的 `nodeSelector` 中指定的标签。

![A436976_1_En_9_Fig24_HTML.jpg](img/A436976_1_En_9_Fig24_HTML.jpg)  
**图 9-24.** 列出节点标签

接下来，我们将演示如果多个 Pod 具有匹配的标签，则 Pod 将被调度至其中一个节点。为第三个节点添加与另一个节点相同的标签：

```
kubectl label nodes ip-10-0-0-153.ec2.internal kubernetes.io/image-name=hello-world
```

第三个节点也被添加了标签，如图 9-25 所示。

![A436976_1_En_9_Fig25_HTML.jpg](img/A436976_1_En_9_Fig25_HTML.jpg)  
**图 9-25.** 为第三个节点添加标签

列出节点标签，应显示两个节点都具有共同的标签 `kubernetes.io/image-name=hello-world`，如图 9-26 所示。

![A436976_1_En_9_Fig26_HTML.jpg](img/A436976_1_En_9_Fig26_HTML.jpg)  
**图 9-26.** 两个具有相同标签的节点

使用 `kubectl` 删除 Pod `hello-world`，接下来我们将重新创建该 Pod，以观察在有两个节点具有与 `nodeSelector` 字段中相同标签的情况下，Pod 会被调度到哪个节点上。使用同一个定义文件再次创建 `hello-world` Pod。列出该 Pod，它应该被调度到两个具有标签 `kubernetes.io/image-name=hello-world` 的节点之一，即 `ip-10-0-0-152.ec2.internal` 或 `ip-10-0-0-153.ec2.internal`。Pod 会被调度到它找到的第一个具有匹配标签的节点上，即 `ip-10-0-0-152.ec2.internal`，如图 9-27 所示。

![A436976_1_En_9_Fig27_HTML.jpg](img/A436976_1_En_9_Fig27_HTML.jpg)  
**图 9-27.** Pod 被调度到它找到的第一个具有匹配标签的节点上



接下来，我们将演示如果找不到具有匹配标签的节点，Pod 将根本无法被调度。我们需要删除所有标签，因为我们将在 Pod 定义文件中使用相同的 `nodeSelector` 字段设置。删除之前添加到每个节点的标签：

```
kubectl label nodes ip-10-0-0-151.ec2.internal kubernetes.io/image-name-
kubectl label nodes ip-10-0-0-152.ec2.internal kubernetes.io/image-name-
kubectl label nodes ip-10-0-0-153.ec2.internal kubernetes.io/image-name-
```

节点标签已被移除，尽管命令输出显示节点已被标记，如图 9-28 所示。移除节点标签也被视为对节点进行标记。

![A436976_1_En_9_Fig28_HTML.jpg](img/A436976_1_En_9_Fig28_HTML.jpg)

图 9-28.

移除节点标签

列出节点（包括标签），节点标签中应不包含之前添加的标签，如图 9-29 所示。

![A436976_1_En_9_Fig29_HTML.jpg](img/A436976_1_En_9_Fig29_HTML.jpg)

图 9-29.

移除标签后的节点列表

使用相同的 Pod 定义文件再次创建这两个 Pod，如图 9-30 所示。

![A436976_1_En_9_Fig30_HTML.jpg](img/A436976_1_En_9_Fig30_HTML.jpg)

图 9-30.

使用之前使用的定义文件创建 Pod

列出集群范围内的 Pod。Pod 的 STATUS 列显示为 Pending，如图 9-31 所示，因为没有任何节点具有与 `nodeSelector` 字段中指定标签相匹配的标签。

![A436976_1_En_9_Fig31_HTML.jpg](img/A436976_1_En_9_Fig31_HTML.jpg)

图 9-31.

状态为“Pending”的 Pod

为节点添加标签，使其与 Pod 定义中的 `nodeSelector` 字段设置匹配，如图 9-32 所示。

![A436976_1_En_9_Fig32_HTML.jpg](img/A436976_1_En_9_Fig32_HTML.jpg)

图 9-32.

为节点添加标签以匹配 `nodeSelector` 标签

然后列出 Pod；Pod 不应处于 Pending 状态，而应为 Completed 或 Running，如图 9-33 所示。当找到合适的节点时，Pod 就会被调度。

![A436976_1_En_9_Fig33_HTML.jpg](img/A436976_1_En_9_Fig33_HTML.jpg)

图 9-33.

找到具有匹配标签的节点时，之前处于 Pending 状态的 Pod 会被调度

如果节点标签在运行时被修改，例如从某个节点移除标签，一个正在运行的 Pod 的状态不会变为 Pending，并且如果它正在运行，它会继续运行，即使该 Pod 运行的节点不再具有匹配的标签。例如，从运行 `nginx` Pod 的节点上移除标签，该 Pod 会继续运行，如图 9-34 所示。

![A436976_1_En_9_Fig34_HTML.jpg](img/A436976_1_En_9_Fig34_HTML.jpg)

图 9-34.

即使从节点上移除了匹配的标签，正在运行的 Pod 仍会继续在该节点上运行

### 设置节点亲和性

从 1.2 版本开始，Kubernetes 提供了一种用于选择节点的新机制的 alpha 版本，称为节点亲和性。节点亲和性的 alpha 版本基于标签，但计划支持其他类型的节点亲和性，例如根据节点上运行的其他 Pod 来调度 Pod 到该节点上。目前，支持两种类型的节点亲和性，如表 9-3 所述。

表 9-3.

节点亲和性的类型

| 节点亲和性 | 描述 |
| --- | --- |
| `requiredDuringSchedulingIgnoredDuringExecution` | 指定必须满足的节点亲和性条件。类似于 `nodeSelector`，但更声明式。`IgnoredDuringExecution` 意味着一旦 Pod 正在运行，节点亲和性要求将不再考虑。例如，如果更改了节点上的标签，导致正在运行的 Pod 在该节点上不再可调度，Pod 仍会继续在该节点上运行。如果同时设置了 `nodeSelector` 和 `nodeAffinity`，并且 `nodeAffinity` 为 `requiredDuringSchedulingIgnoredDuringExecution`，则 Pod 要调度到一个节点上，两者都必须满足。 |
| `preferredDuringSchedulingIgnoredDuringExecution` | 调度器尝试实现但不保证实现的节点亲和性。Pod 可以根据匹配的标签被调度到指定标签的节点上，也可以不被调度到。Pod 甚至可以被调度到没有标签的节点上。如果 `nodeAffinity` 设置为 `preferredDuringSchedulingIgnoredDuringExecution`，并且没有节点满足设置，则会调度到另一个节点上。如果同时设置了 `nodeSelector` 和 `nodeAffinity`，并且 `nodeAffinity` 为 `preferredDuringSchedulingIgnoredDuringExecution`，则只有 `nodeSelector` 必须满足，因为另一个只是偏好的提示。 |

Alpha 版本的节点亲和性使用注解指定，但这些将被字段取代。以下是一个使用注解设置 `nodeAffinity requiredDuringSchedulingIgnoredDuringExecution` 的示例：

```
annotations:
scheduler.alpha.kubernetes.io/affinity: >
{
"nodeAffinity": {
"requiredDuringSchedulingIgnoredDuringExecution": {
"nodeSelectorTerms": [
{
"matchExpressions": [
{
"key": "kubernetes.io/image-name",
"operator": "In",
"values": ["image1", "image2"]
}
]
}
]
}
}
}
another-annotation-key: another-annotation-value
```

`another-annotation-key` : `another-annotation-value` 的设置意味着：在满足 `nodeAffinity` 条件的合适节点中，应优先选择带有 `another-annotation-key: another-annotation-value` 标签的节点，这同样是一个可能实现也可能不实现的偏好提示。我们发现 `another-annotation-key: another-annotation-value` 在 `requiredDuringSchedulingIgnoredDuringExecution` 中得以实现，而在 `preferredDuringSchedulingIgnoredDuringExecution` 中则未实现。除了 `In` 运算符之外，其他支持的运算符还包括 `NotIn`、`Exists`、`DoesNotExist`、`Gt` 和 `Lt`。

接下来，我们将通过示例逐一讨论每种节点亲和性。



#### 设置 `requiredDuringSchedulingIgnoredDuringExecution`

创建一个名为 `with-labels` 的 Pod 定义文件 `pod-node-affinity.yaml`，并将 `nodeAffinity` 设置为 `requiredDuringSchedulingIgnoredDuringExecution`，其中 `nodeSelectorTerms` 的匹配表达式为：标签 `kubernetes.io/image-name` 的值是 `nginx2` 或 `hello-world2` 之一。`another-annotation-key: another-annotation-value` 即 `kubernetes.io/image-name: nginx`。容器镜像为 `nginx`。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-labels
  annotations:
    scheduler.alpha.kubernetes.io/affinity: >
      {
        "nodeAffinity": {
          "requiredDuringSchedulingIgnoredDuringExecution": {
            "nodeSelectorTerms": [
              {
                "matchExpressions": [
                  {
                    "key": "kubernetes.io/image-name",
                    "operator": "In",
                    "values": ["nginx2", "hello-world2"]
                  }
                ]
              }
            ]
          }
        }
      }
    kubernetes.io/image-name: nginx
spec:
  containers:
  - name: with-labels
    image: nginx
```

列出节点，包括其标签。节点上的结果标签不应包含所需的标签 `nginx2` 或 `hello-world2`，如图 9-35 所示。

![A436976_1_En_9_Fig35_HTML.jpg](img/A436976_1_En_9_Fig35_HTML.jpg)

**图 9-35.** 没有节点具有匹配的标签

`pod-node-affinity.yaml` 文件在 `vi` 编辑器中如图 9-36 所示。

![A436976_1_En_9_Fig36_HTML.jpg](img/A436976_1_En_9_Fig36_HTML.jpg)

**图 9-36.** `pod-node-affinity.yaml` 定义文件

根据定义文件创建 Pod：

```bash
kubectl create -f pod-node-affinity.yaml
```

Pod `with-labels` 已创建，如图 9-37 所示。

![A436976_1_En_9_Fig37_HTML.jpg](img/A436976_1_En_9_Fig37_HTML.jpg)

**图 9-37.** 创建 Pod `with-labels`

在集群中列出所有 Pod。Pod 的 STATUS 为 Pending，因为没有任何节点具有标签 `nginx2` 或 `hello-world2`，如图 9-38 所示。

![A436976_1_En_9_Fig38_HTML.jpg](img/A436976_1_En_9_Fig38_HTML.jpg)

**图 9-38.** 列出状态为 Pending 的 Pod

随后，向其中一个节点添加一个所需的标签，例如，向 `ip-10-0-0-153.ec2.internal` 节点添加 `hello-world2` 标签。`with-labels` Pod 的状态从 Pending 变为 Running，如图 9-39 所示。

![A436976_1_En_9_Fig39_HTML.jpg](img/A436976_1_En_9_Fig39_HTML.jpg)

**图 9-39.** Pod 状态从 Pending 变为 Running

接下来，我们将演示如果同时指定了 `nodeAffinity` 和 `nodeSelector`，并且 `nodeAffinity` 设置为 `requiredDuringSchedulingIgnoredDuringExecution`，则必须满足这两个条件。向 `pod-node-affinity.yaml` 添加一个 `nodeSelector` 标签：

```yaml
nodeSelector:
  kubernetes.io/image-name: nginx
```

修改后的 `pod-node-affinity.yaml` 在 `vi` 编辑器中如图 9-40 所示。

![A436976_1_En_9_Fig40_HTML.jpg](img/A436976_1_En_9_Fig40_HTML.jpg)

**图 9-40.** 在 `nodeAffinity` 设置为 `requiredDuringSchedulingIgnoredDuringExecution` 的基础上添加 `nodeSelector`

我们之前添加了一个值为 `hello-world2` 的节点标签 `kubernetes.io/image-name`，但没有任何节点具有标签 `kubernetes.io/image-name: nginx`。当创建 Pod 时，Pod 会被创建但不会被调度，如图 9-41 中的 Pending 状态所示。

![A436976_1_En_9_Fig41_HTML.jpg](img/A436976_1_En_9_Fig41_HTML.jpg)

**图 9-41.** Pod 已创建但未被调度

修改 `nodeSelector` 字段，指定一个除了节点亲和性所需标签之外已存在的标签。添加标签 `kubernetes.io/host-name: ip-10-0-0-151.ec2.internal`，如图 9-42 中的 `vi` 编辑器所示。

![A436976_1_En_9_Fig42_HTML.jpg](img/A436976_1_En_9_Fig42_HTML.jpg)

**图 9-42.** 指定一个已存在的 `nodeSelector` 标签

删除 `with-labels` Pod。使用更新后的 Pod 定义文件创建 Pod。你会看到 Pod 已被调度并在调度的主机上运行，如图 9-43 所示，此时 `nodeSelector` 和节点亲和性条件都已满足。

![A436976_1_En_9_Fig43_HTML.jpg](img/A436976_1_En_9_Fig43_HTML.jpg)

**图 9-43.** `nodeSelector` 和节点亲和性条件均已满足

接下来，我们将演示如果 `matchExpressions` 字段中指定的多个标签值都匹配，则会使用第一个具有匹配表达式的节点。添加或覆盖标签，为其中一个节点添加 `kubernetes.io/image-name: nginx`，并为三个节点中的两个添加 `kubernetes.io/image-name: hello-world`，如图 9-44 所示。

![A436976_1_En_9_Fig44_HTML.jpg](img/A436976_1_En_9_Fig44_HTML.jpg)

**图 9-44.** 向节点添加标签

修改 `pod-node-affinity.yaml`，添加 `nginx` 和 `hello-world` 作为要匹配的表达式值，如图 9-45 所示。

![A436976_1_En_9_Fig45_HTML.jpg](img/A436976_1_En_9_Fig45_HTML.jpg)

**图 9-45.** 设置 `matchExpressions` 标签值

删除 Pod `with-labels`，并重新创建 Pod，如图 9-46 所示。该 Pod 被调度到具有标签 `kubernetes.io/image-name: nginx` 的节点上。

![A436976_1_En_9_Fig46_HTML.jpg](img/A436976_1_En_9_Fig46_HTML.jpg)

**图 9-46.** 在第一个匹配的节点上调度 Pod

接下来，我们将演示如果节点亲和性是 `requiredDuringSchedulingIgnoredDuringExecution`，则标签为 `another-annotation-key`（值为 `another-annotation-value`）的节点是首选节点。添加或覆盖节点标签，使得存在一个节点，其键 `kubernetes.io/image-name` 具有标签值 `nginx2` 和 `hello-world2`，如图 9-47 所示。

![A436976_1_En_9_Fig47_HTML.jpg](img/A436976_1_En_9_Fig47_HTML.jpg)

**图 9-47.** 为键 `kubernetes.io/image-name` 添加标签值 `nginx2` 和 `hello-world2`

在 `pod-node-affinity.yaml` 文件中，将 `another-annotation-key kubernetes.io/image-name` 设置为 `nginx2`，并注释掉 `nodeSelector` 字段，如图 9-48 所示。

![A436976_1_En_9_Fig48_HTML.jpg](img/A436976_1_En_9_Fig48_HTML.jpg)

**图 9-48.** 设置 `another-annotation-key` 并移除 `nodeSelector`

删除 Pod `with-labels` 并重新创建 Pod。该 Pod 被调度到具有标签 `kubernetes.io/image-name: nginx2` 的节点上，如图 9-49 中 Pod 列表的 NODE 列所示。

![A436976_1_En_9_Fig49_HTML.jpg](img/A436976_1_En_9_Fig49_HTML.jpg)

**图 9-49.** Pod 被调度到另一个注解键值对的节点上



#### 设置 `preferredDuringSchedulingIgnoredDuringExecution`

在本节中，我们将使用节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution`，它仅向调度器提供提示，而非保证。示例中使用了一组略有不同的节点值，如图 9-50 所示。

![A436976_1_En_9_Fig50_HTML.jpg](img/A436976_1_En_9_Fig50_HTML.jpg)

图 9-50.

列出用于节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 示例的节点

在一个节点上设置标签键 `kubernetes.io/image-name` 为 `nginx`，在另一个节点上设置为 `hello-world`，如图 9-51 所示。第三个节点保持无标签状态。

![A436976_1_En_9_Fig51_HTML.jpg](img/A436976_1_En_9_Fig51_HTML.jpg)

图 9-51.

设置节点标签

列出每个节点的标签，如图 9-52 所示。

![A436976_1_En_9_Fig52_HTML.jpg](img/A436976_1_En_9_Fig52_HTML.jpg)

图 9-52.

列出节点标签

如前所述，`NodeAffinity` 是一个优先级函数；优先级函数在对节点进行排序时具有分配的权重。创建一个 Pod 定义文件 `podNodeAffinity.yaml`，并使用节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 为 Pod 分配权重 75。设置表达式以匹配标签键 `kubernetes.io/image-name`，其值为 `nginx` 或 `hello-world`。

```
apiVersion: v1
kind: Pod
metadata:
name: with-labels
annotations:
scheduler.alpha.kubernetes.io/affinity: >
{
"nodeAffinity": {
"preferredDuringSchedulingIgnoredDuringExecution": [
{
"weight": 75,
"preference":
{
"matchExpressions": [
{
"key": "kubernetes.io/image-name",
"operator": "In",
"values": ["nginx", "hello-world"]
}
]
}
}
]
}
}
kubernetes.io/image-name: hello-world
spec:
containers:
- name: with-labels
image: nginx
```

Pod 定义文件 `podNodeAffinity.yaml` 在 `vi` 编辑器中显示，如图 9-53 所示。

![A436976_1_En_9_Fig53_HTML.jpg](img/A436976_1_En_9_Fig53_HTML.jpg)

图 9-53.

Pod 定义文件 `podNodeAffinity.yaml`

使用 Pod 定义文件创建 `with-labels` Pod。列出集群范围内的 Pod。`with-labels` Pod 被调度到具有标签 `kubernetes.io/image-name: nginx` 的节点上，如图 9-54 所示。`调度策略` 不仅仅包含优先级函数，节点亲和性也不是唯一的优先级函数；由于节点亲和性是软性的，Pod 可能被分配到随机节点，或者分配可能基于优先级函数评分计算的结果。

![A436976_1_En_9_Fig54_HTML.jpg](img/A436976_1_En_9_Fig54_HTML.jpg)

图 9-54.

使用节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 调度 Pod

将 `another-annotation-key: another-annotation-value` 添加为 `kubernetes.io/image-name: hello-world`，如图 9-55 所示。

![A436976_1_En_9_Fig55_HTML.jpg](img/A436976_1_En_9_Fig55_HTML.jpg)

图 9-55.

添加 `another-annotation-key: another-annotation-value`

删除 `with-label` Pod 并重新创建 Pod，如图 9-56 所示。该 Pod 再次被调度到具有标签 `kubernetes.io/image-name: nginx` 的节点上。

![A436976_1_En_9_Fig56_HTML.jpg](img/A436976_1_En_9_Fig56_HTML.jpg)

图 9-56.

使用节点亲和性调度 Pod

节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 只是一个提示。为了演示这一点，将 `kubernetes.io/image-name` 标签键的所有选项（包括 `In` 表达式和 `another` 注解中）都设置为 `hello-world`，如图 9-57 所示。

![A436976_1_En_9_Fig57_HTML.jpg](img/A436976_1_En_9_Fig57_HTML.jpg)

图 9-57.

将所有标签值设置为 `nginx`

删除并重新创建 Pod。该 Pod 被调度到 `kubernetes.io/image-name` 标签键设置为 `hello-world` 的节点上，如图 9-58 所示。同样，当节点亲和性为 `preferredDuringSchedulingIgnoredDuringExecution` 时，调度器并不保证 Pod 会被分配到具有指定标签的节点。在相同设置下，Pod 也可能被分配到不同的节点。

![A436976_1_En_9_Fig58_HTML.jpg](img/A436976_1_En_9_Fig58_HTML.jpg)

图 9-58.

使用节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 调度 Pod 并不能保证 Pod 被调度到特定节点

作为另一个示例，将所有 `kubernetes.io/image-name` 键值设置为节点标签中未使用的值，如图 9-59 所示。

![A436976_1_En_9_Fig59_HTML.jpg](img/A436976_1_En_9_Fig59_HTML.jpg)

图 9-59.

将所有 `kubernetes.io/image-name` 键值设置为不存在的值

删除 `with-labels` Pod 并重新创建 Pod。即使没有节点具有匹配的标签，Pod 仍然被成功调度，如图 9-60 所示。相比之下，当我们使用节点亲和性 `requiredDuringSchedulingIgnoredDuringExecution` 且没有节点具有匹配标签时，Pod 会处于 Pending 状态，直到添加了匹配的标签。现在 Pod 被调度，是因为 `preferredDuringSchedulingIgnoredDuringExecution` 设置不具有约束力，仅是一个提示。

![A436976_1_En_9_Fig60_HTML.jpg](img/A436976_1_En_9_Fig60_HTML.jpg)

图 9-60.

即使找不到具有匹配标签的节点，Pod 也会被调度

如果与节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 一起指定，`nodeSelector` 字段仍然是保证的。添加 `nodeSelector` 字段，其标签为 `kubernetes.io/image-name: nginx`，如图 9-61 所示。所有其他匹配表达式都设置为 `kubernetes.io/image-name: hello-world`。

![A436976_1_En_9_Fig61_HTML.jpg](img/A436976_1_En_9_Fig61_HTML.jpg)

图 9-61.

在节点亲和性 `preferredDuringSchedulingIgnoredDuringExecution` 之外设置 `nodeSelector`

再次删除并创建 `with-labels` Pod。该 Pod 被调度到具有 `kubernetes.io/image-name: nginx` 标签的节点上，因为 `nodeSelector` 表达式为 `kubernetes.io/image-name: nginx`，如图 9-62 所示。

![A436976_1_En_9_Fig62_HTML.jpg](img/A436976_1_En_9_Fig62_HTML.jpg)

图 9-62.

Pod 被调度到标签与 `nodeSelector` 表达式匹配的节点上

### 总结

在本章中，我们首先讨论了 Kubernetes 使用的默认调度策略。然后，我们使用了默认调度器以及节点选择器来在节点上调度 Pod。我们还讨论了如何使用节点亲和性来调度 Pod。在下一章中，我们将讨论如何配置计算资源。

