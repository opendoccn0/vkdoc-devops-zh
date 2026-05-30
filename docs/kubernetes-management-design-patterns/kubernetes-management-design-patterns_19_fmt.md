# 使用自动扩缩

在 Kubernetes 集群中，有时可能需要启动新的 Pod，例如，为了满足负载增加的需求。如果 Pod 中的容器发生故障，副本控制器能够重启容器，这实际上是启动一个替代容器。

## 问题

集群负载是一个变量，根据应用需求，集群负载可能会增加或减少。Kubernetes 集群管理器的优势之一就是能够按需扩展容器集群（`pods`）。如果预期负载更高，用户可以扩容（增加 `pods` 数量）；如果预期负载降低，用户可以缩容（减少 `pods` 数量）。但人工干预的扩缩容模式仅适用于开发环境和小规模集群。对于负载不可预测且需要高可用性的生产级集群，用户手动触发的扩缩容可能无法及时响应或与负载需求成比例。

## 解决方案

针对生产级集群，Kubernetes 提供了自动扩缩容管理设计模式。自动扩缩容基于易变配置模式。可以通过预设最小和最大 Pod 数量来创建水平 Pod 自动扩缩器（`HPA`），集群在此范围内进行伸缩。当运行中的集群负载增加时，`HPA` 会自动增加 Pod 数量，且增加量与负载需求成正比，直至达到配置的最大 Pod 数量，如图 13-1 所示；当负载降低时，`HPA` 会成比例地减少 Pod 数量，无需人工干预。

![A436976_1_En_13_Fig1_HTML.gif](img/A436976_1_En_13_Fig1_HTML.gif)

图 13-1. 负载增加，Pod 数量也随之增加

相比于人工干预扩缩容，`HPA` 有两个主要优势：扩缩容是自动进行的，并且不会让额外的 Pod 持续运行而消耗本可用于其他应用的资源。可以为复制控制器、副本集或部署创建自动扩缩器。自动扩缩器使用 `heapster` 收集资源的 CPU 利用率，并据此决定应运行更多还是更少的 Pod。自动扩缩基于目标 CPU 利用率，这意味着资源（例如部署）的 CPU 利用率应保持在 `x%`。

## 概述

在本章中，我们将演示自动扩缩容的使用。本章将讨论以下主题。

- 设置环境
- 运行 PHP Apache 服务器部署
- 创建服务
- 创建水平 Pod 自动扩缩器
- 增加负载

## 设置环境

创建一个运行在 CoreOS AWS CloudFormation 上的 Kubernetes 集群，该集群由一个控制节点和三个工作节点组成。列出节点：

```
./kubectl get nodes
```

应列出单个控制节点和工作节点，如图 13-2 所示。

![A436976_1_En_13_Fig2_HTML.jpg](img/A436976_1_En_13_Fig2_HTML.jpg)

图 13-2. 列出 Kubernetes 节点

列出所有命名空间下的服务，如图 13-3 所示。监控 CPU 利用率的 `heapster` 服务应列在 `kube-system` 命名空间中。

![A436976_1_En_13_Fig3_HTML.jpg](img/A436976_1_En_13_Fig3_HTML.jpg)

图 13-3. 列出所有命名空间下的服务

列出所有命名空间下的 Pod，`heapster` Pod 应列在其中，如图 13-4 所示。

![A436976_1_En_13_Fig4_HTML.jpg](img/A436976_1_En_13_Fig4_HTML.jpg)

图 13-4. 列出所有命名空间下的 Pod

## 运行 PHP Apache 服务器部署

首先，我们需要创建一个待伸缩的资源。使用 Docker 镜像 `gcr.io/google_containers/hpa-example` 创建一个部署资源。将 CPU 请求设置为 `200m`。

```
./kubectl run php-apache --image=gcr.io/google_containers/hpa-example --requests=cpu=200m
```

一个名为 `php-apache` 的部署被创建，如图 13-5 所示。

![A436976_1_En_13_Fig5_HTML.jpg](img/A436976_1_En_13_Fig5_HTML.jpg)

图 13-5. 为 PHP 和 Apache 创建部署

列出部署：

```
./kubectl get deployment
```

`php-apache` 部署应被列出，如图 13-6 所示。

![A436976_1_En_13_Fig6_HTML.jpg](img/A436976_1_En_13_Fig6_HTML.jpg)

图 13-6. 列出部署

## 创建服务

通过将部署暴露在端口 `80` 上，创建一个类型为 `LoadBalancer` 的服务。

```
./kubectl expose  deployment php-apache --port=80 --type=LoadBalancer
```

服务被创建并列出，如图 13-7 所示。

![A436976_1_En_13_Fig7_HTML.jpg](img/A436976_1_En_13_Fig7_HTML.jpg)

图 13-7. 创建服务

列出 Pod，一个单独的 Pod 被列出，如图 13-8 所示。

![A436976_1_En_13_Fig8_HTML.jpg](img/A436976_1_En_13_Fig8_HTML.jpg)

图 13-8. 列出 Pod

我们将调用该服务（该服务提供外部 IP），以便对部署施加负载，并测试不同的负载是否会使自动扩缩器成比例地改变 Pod 数量。获取服务的 `LoadBalancer Ingress`：

```
./kubectl describe services php-apache | grep "LoadBalancer Ingress "
```

调用服务时可用的公共 DNS 被列出，如图 13-9 所示。

![A436976_1_En_13_Fig9_HTML.jpg](img/A436976_1_En_13_Fig9_HTML.jpg)

图 13-9. 获取 `LoadBalancer Ingress`

使用 `LoadBalancer Ingress` 调用该服务。会生成类似 "OK!" 的输出，如图 13-10 所示；`php-apache` 部署仅用于测试目的，不会生成更详细的输出。

![A436976_1_En_13_Fig10_HTML.jpg](img/A436976_1_En_13_Fig10_HTML.jpg)

图 13-10. 调用 `LoadBalancer Ingress`

## 创建水平 Pod 自动缩放器

接下来，我们将为部署创建一个水平 Pod 自动缩放器。HPA 可以通过以下两种可用方法之一创建：

- `HorizontalPodAutoscaler` 对象
- `kubectl autoscale` 命令

`HorizontalPodAutoscaler` 规范提供了表 13-1 中所示的字段。

**表 13-1. `HorizontalPodAutoscaler` 规范字段**

| 字段 | 描述 |
| --- | --- |
| `scaleTargetRef` | 要缩放的目标资源。可以是 `Deployment`、`ReplicaSet` 或 `ReplicationController`。 |
| `minReplicas` | Pod 的最小数量。默认值为 1。 |
| `maxReplicas` | Pod 的最大数量。不能小于 `minReplicas`。 |
| `targetCPUUtilizationPercentage` | 目标平均 CPU 利用率。如果未指定，则使用默认的自动缩放策略。 |

`kubectl autoscale` 命令具有以下语法，它本质上提供了与规范相同的设置。

```
kubectl autoscale (-f FILENAME | TYPE NAME | TYPE/NAME) [--min=MINPODS] --max=MAXPODS [--cpu-percent=CPU] [flags]
```

`kubectl autoscale` 支持的一些选项如表 13-2 所述。

**表 13-2. `kubectl autoscale` 选项**

| 选项 | 描述 | 默认值 | 必需（显式或默认） |
| --- | --- | --- | --- |
| `--cpu-percent` | 资源中所有 Pod 的平均 CPU 利用率，表示为 CPU 请求的百分比。如果未设置或为负数，则使用默认的自动缩放策略。 | -1 | 是 |
| `-f, --filename` | 要自动缩放的资源的文件名、目录或 URL。 | [] | 是 |
| `--max` | Pod 数量的上限。 | -1 | 是 |
| `--min` | Pod 数量的下限。如果未指定或为负数，则使用默认值。 | -1 | 是 |
| `--name` | 新创建对象的名称。 | "" | 否 |

使用 `kubectl autoscale` 命令，创建一个水平 Pod 自动缩放器。将目标 CPU 利用率设置为 100%，并将 Pod 的最小数量设置为 3，最大数量设置为 10。

```
./kubectl autoscale rc php-apache --cpu-percent=100 --min=3 --max=10
```

部署被自动缩放，并创建了一个 HPA，如图 13-11 所示。

![A436976_1_En_13_Fig11_HTML.jpg](img/A436976_1_En_13_Fig11_HTML.jpg)

**图 13-11. 创建水平 Pod 自动缩放器**

列出 HPA：

```
./kubectl get hpa
```

应列出一个 HPA，如图 13-12 所示。`TARGET` 列列出目标 CPU 利用率，`CURRENT` 列列出当前 CPU 利用率，`MINPODS` 列列出 Pod 的最小数量，`MAXPODS` 列出 Pod 的最大数量。由于 CPU 利用率需要一段时间才能被 `heapster` 监控到，因此 `CURRENT` 列显示值为 `<waiting>`。

![A436976_1_En_13_Fig12_HTML.jpg](img/A436976_1_En_13_Fig12_HTML.jpg)

**图 13-12. 列出水平 Pod 自动缩放器**

列出 Pod。Pod 数量从初始部署的 1 个增加到 3 个（HPA 中 Pod 的最小数量），如图 13-13 所示。

![A436976_1_En_13_Fig13_HTML.jpg](img/A436976_1_En_13_Fig13_HTML.jpg)

**图 13-13. Pod 数量缩放至水平 Pod 自动缩放器中的最小 Pod 数量**

再次列出 HPA，当前 CPU 利用率为 0%，因为部署上没有加载任何负载，如图 13-14 所示。

![A436976_1_En_13_Fig14_HTML.jpg](img/A436976_1_En_13_Fig14_HTML.jpg)

**图 13-14. CPU 利用率为 0%**

### 增加负载

接下来，我们将演示增加部署负载对 Pod 数量和 CPU 利用率的影响。通过替换 `LoadBalancer Ingress` 运行以下命令，为部署增加一些负载：

```
curl <LoadBalancer-Ingress-Address>
```

在另一个终端中，获取 HPA。Pod 数量列为 3，因为 22% 的 CPU 利用率低于 100% 的目标 CPU 利用率，如图 13-15 所示。

![A436976_1_En_13_Fig15_HTML.jpg](img/A436976_1_En_13_Fig15_HTML.jpg)

**图 13-15. CPU 利用率增加到 22%**

通过替换 `LoadBalancer Ingress` 运行以下命令循环，为部署增加更多负载：

```
while true; do curl <LoadBalancer-Ingress-Address>; done
```

在循环中调用服务会重复输出相同的消息，如图 13-16 所示。

![A436976_1_En_13_Fig16_HTML.jpg](img/A436976_1_En_13_Fig16_HTML.jpg)

**图 13-16. 在循环中调用服务**

列出水平 Pod 自动缩放器：

```
./kubectl get hpa
```

`CURRENT` 列的值变为 224%，这表明部署上的负载增加了，如图 13-17 所示。CPU 利用率高于目标 CPU 利用率。

![A436976_1_En_13_Fig17_HTML.jpg](img/A436976_1_En_13_Fig17_HTML.jpg)

**图 13-17. 当前 CPU 利用率高于目标值**

Pod 数量仍为 3，因为 Pod 数量增加并且集群稳定需要一段时间，如图 13-18 所示。

![A436976_1_En_13_Fig18_HTML.jpg](img/A436976_1_En_13_Fig18_HTML.jpg)

**图 13-18. Pod 数量仍为 3，因为在增加负载时集群需要一段时间才能稳定**

几秒钟后再次列出部署，Pod 数量已增加到 5，如图 13-19 所示。自动缩放器通过增加 Pod 数量来扩展集群。

![A436976_1_En_13_Fig19_HTML.jpg](img/A436976_1_En_13_Fig19_HTML.jpg)

**图 13-19. 增加负载时，Pod 数量增加到 5**

### 总结

本章介绍了自动缩放。为了演示自动缩放，我们创建了一个 PHP Apache Server 部署，并为该部署创建了一个服务。随后，我们创建了一个水平 Pod 自动缩放器，并通过增加 Apache 服务器负载测试了自动缩放。在下一章中，我们将讨论配置日志记录。