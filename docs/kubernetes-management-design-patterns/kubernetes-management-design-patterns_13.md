# 7. 使用服务

Kubernetes 服务是一种抽象，用于表示一组 Pod。服务定义或代表的 Pod 是通过服务规约中指定的标签选择器来选定的。服务要代表某个 Pod，该 Pod 的标签必须包含服务标签选择器中的表达式。例如，如果服务选择器表达式是 `"app=hello-world"`，那么 Pod 的标签必须包含 `"app=hello-world"`，服务才能代表该 Pod。服务通过其提供的一个或多个端点进行访问。可用的端点数量等于部署/复制控制器中的 Pod 副本数量。为了能在集群外部访问某个服务，该服务必须通过一个外部 IP 地址暴露。`ServiceType` 字段定义了服务的暴露方式。默认的 `ServiceType` 是 `ClusterIP`，它仅在集群内部暴露服务，而不在外部 IP 上暴露。其他的 `ServiceType` 包括 `NodePort` 和 `LoadBalancer`，它们会在外部 IP 上暴露服务。

### 问题

服务是单一职责原则（SRP）的经典范例。考虑另一种情况，即服务与复制控制器（RC）紧密耦合，如图 7-1 所示。这将导致以下问题。

![A436976_1_En_7_Fig1_HTML.gif](img/A436976_1_En_7_Fig1_HTML.gif)

图 7-1. 列出 Kubernetes 集群中的节点

*   如果复制控制器或服务中的任何一个被修改，另一个也必须被修改，因为两者相互依赖。如果一个复制控制器被移除并替换为另一个，那么服务也需要被替换。
*   对于“高效能”的 DevOps 团队来说，应用程序拥有多个发布轨道是很常见的，可能是每日发布或每周发布。对于有多个发布版本的应用程序，通常会有多个版本的复制控制器共存。在控制器/服务耦合的情况下，多个 RC 无法共存。

与服务相关的另一个问题是，当创建一个新的 RC 时，Pod 不会立即启动，而是需要一定时间（可能几秒钟）。代表该 RC 的服务需要知道 Pod 中的容器何时就绪，以便服务可以将流量路由到该 Pod。

### 解决方案

服务是一个类似于 Pod 的 REST 对象，提供了面向对象的优点，例如模块化或封装、抽象和重用。将服务与控制器解耦实现了单一职责原则，服务或控制器中的任何一个都可以被修改或删除，而无需修改或删除另一个。如图 7-2 所示，可以无限期地保留多个复制控制器，以满足 DevOps 团队的需求。复制控制器仅管理 Pod，而服务仅暴露用于访问 Pod 的端点。解耦控制器和服务是一种管理设计模式。

![A436976_1_En_7_Fig2_HTML.gif](img/A436976_1_En_7_Fig2_HTML.gif)

图 7-2. 与多个复制控制器关联的服务

服务中采用的另一种管理模式是就绪探针。就绪探针用于判断 Pod 的容器是否已准备好接收流量。

### 概述

表 7-1 描述了不同的 `ServiceTypes`。

表 7-1. 服务类型

| ServiceType | 外部 IP | 描述 |
| --- | --- | --- |
| `ClusterIP` | 否 | 默认类型；仅在集群内部暴露服务。 |
| `NodePort` | 是 | 除了在集群内部暴露服务外，还在集群中每个节点的特定端口上暴露服务，地址格式为 `<NodeIP>:NodePort`。 |
| `LoadBalancer` | 是 | 除了在集群内部和集群中每个节点上暴露服务外，还在外部的 `LoadBalancer` IP 上暴露服务。 |

在本章中，我们将通过示例来讨论每一种 `ServiceType`。本章包含以下小节：

*   设置环境
*   创建 ClusterIP 服务
*   创建 NodePort 服务
*   创建 LoadBalancer 服务

### 设置环境

从 Amazon Linux AMI 创建一个 AWS EC2 实例。使用公有 IP 地址通过 SSH 登录到 EC2 实例：

```
ssh -i "docker.pem"  ec2-user@107.23.131.161
```

为 Kubernetes 集群创建一个 CoreOS AWS CloudFormation。为 CloudFormation 的集群控制器实例的公有 DNS 名称添加一条 A 记录，并通过 SSH 登录到控制器实例：

```
ssh -i "kubernetes-coreos.pem"  core@52.203.239.87
```

安装 `kubectl` 二进制文件并列出节点：

```
./kubectl get nodes
```

集群中的节点应被列出，如图 7-3 所示。

![A436976_1_En_7_Fig3_HTML.jpg](img/A436976_1_En_7_Fig3_HTML.jpg)

图 7-3. 列出 Kubernetes 集群中的节点



### 创建 ClusterIP 服务

在本节中，我们将创建一个类型为 `ClusterIP` 的服务，这是默认的服务类型。首先，使用 Docker 镜像 `tutum/hello-world` 创建包含三个副本的部署：

```
./kubectl run hello-world --image=tutum/hello-world --replicas=3 --port=80
```

接下来，列出部署：

```
./kubectl get deployments
```

如图 7-4 所示，名为 `hello-world` 的部署已被创建并列出。

![A436976_1_En_7_Fig4_HTML.jpg](img/A436976_1_En_7_Fig4_HTML.jpg)

图 7-4. 创建并列出部署

列出 Pod：

```
./kubectl get pods
```

列出了三个 Pod 副本。将部署暴露为类型为 `ClusterIP` 的服务，这是默认类型，但也可以显式指定。

```
./kubectl expose deployment hello-world --port=80 --type=ClusterIP
```

列出服务：

```
./kubectl get services
```

除了 `kubernetes` 服务和其他任何服务外，还应列出 `hello-world` 服务，如图 7-5 所示。

![A436976_1_En_7_Fig5_HTML.jpg](img/A436976_1_En_7_Fig5_HTML.jpg)

图 7-5. 创建并列出服务

描述服务：

```
./kubectl describe svc hello-world
```

如图 7-6 所示，服务描述包含类型 `ClusterIP` 和三个服务端点。

![A436976_1_En_7_Fig6_HTML.jpg](img/A436976_1_En_7_Fig6_HTML.jpg)

图 7-6. 描述 `hello-world` 服务

可以通过 `clusterIP` 和每个服务端点访问该服务。首先，使用命令 `curl cluster-ip` 访问集群 IP。`cluster-ip` 为 `10.3.0.234`，因此请通过 `curl 10.3.0.234` 访问该服务。如图 7-7 所示，将输出该服务的 HTML 标记。

![A436976_1_En_7_Fig7_HTML.jpg](img/A436976_1_En_7_Fig7_HTML.jpg)

图 7-7. 使用 `curl` 调用服务端点

类似地，如图 7-8 所示，在服务端点 `10.2.12.7` 处调用该服务。将输出该服务的 HTML 标记。

![A436976_1_En_7_Fig8_HTML.jpg](img/A436976_1_En_7_Fig8_HTML.jpg)

图 7-8. 调用不同的服务端点

要在 Web 浏览器中调用该服务，请从本地机器设置端口转发。首先，将用于访问集群控制器实例的密钥对复制到本地机器：

```
scp -i docker.pem ec2-user@ec2-107-23-131-161.compute-1.amazonaws.com:~/kubernetes-coreos.pem ~/kubernetes-coreos.pem
```

然后，将端口转发从本地机器 `localhost:80` 设置为控制器实例上服务的集群 IP：

```
ssh -i kubernetes-coreos.pem -f -nNT -L 80:10.3.0.234:80 core@ec2-52-203-239-87.compute-1.amazonaws.com
```

从本地机器 `localhost:80` 到 `cluster-ip:80` 的端口转发已设置。在 Web 浏览器中通过 `http://localhost` 调用该服务，如图 7-9 所示。

![A436976_1_En_7_Fig9_HTML.jpg](img/A436976_1_En_7_Fig9_HTML.jpg)

图 7-9. 在浏览器中调用服务

### 创建 NodePort 服务

在本节中，我们将把同一个部署 `hello-world` 暴露为类型为 `NodePort` 的服务。首先，删除服务 `hello-world`：

```
./kubectl delete svc hello-world
```

然后，将部署 `hello-world` 暴露为类型为 `NodePort` 的服务：

```
./kubectl expose rc hello-world --port=80 --type=NodePort
```

如图 7-10 所示，一个类型为 `NodePort` 的服务被暴露。

![A436976_1_En_7_Fig10_HTML.jpg](img/A436976_1_En_7_Fig10_HTML.jpg)

图 7-10. 创建类型为 `NodePort` 的服务

列出服务，将显示 `hello-world` 服务。如图 7-11 所示，除了 `cluster-ip` 之外，还列出了 `external-ip <nodes>`。与 `cluster-ip` 不同，`<nodes> ip` 不是一个字面 IP，它表示该服务在集群中的每个节点上暴露。

![A436976_1_En_7_Fig11_HTML.jpg](img/A436976_1_En_7_Fig11_HTML.jpg)

图 7-11. 列出 `NodePort` 类型的服务

像访问 `ClusterIP` 类型的服务一样，通过 `cluster-ip` 访问该服务，将显示 HTML 标记，如图 7-12 所示。

![A436976_1_En_7_Fig12_HTML.jpg](img/A436976_1_En_7_Fig12_HTML.jpg)

图 7-12. 通过 `Cluster-IP` 调用服务

列出节点，如图 7-13 所示。

![A436976_1_En_7_Fig13_HTML.jpg](img/A436976_1_En_7_Fig13_HTML.jpg)

图 7-13. 列出 Kubernetes 集群中的节点

描述服务以列出 `NodePort`（`32624`），这是每个节点上服务暴露的端口，如图 7-14 所示。

![A436976_1_En_7_Fig14_HTML.jpg](img/A436976_1_En_7_Fig14_HTML.jpg)

图 7-14. 描述 `NodePort` 服务

通过 URL `Node-IP:NodePort` 在工作节点上调用该服务，应列出相同的 HTML 标记，如图 7-15 所示。

![A436976_1_En_7_Fig15_HTML.jpg](img/A436976_1_En_7_Fig15_HTML.jpg)

图 7-15. 在工作节点上调用服务

类似地，可以使用相同的节点端口在主节点上调用该服务，如图 7-16 所示。

![A436976_1_En_7_Fig16_HTML.jpg](img/A436976_1_En_7_Fig16_HTML.jpg)

图 7-16. 在主节点上调用服务

要在 Web 浏览器中调用该服务，我们无需设置端口转发。如图 7-17 所示，获取要调用服务的节点的公共 DNS 名称。

![A436976_1_En_7_Fig17_HTML.jpg](img/A436976_1_En_7_Fig17_HTML.jpg)

图 7-17. 获取公共 DNS

在 Web 浏览器中通过 URL `http://public-dns:32624` 调用该服务，如图 7-18 所示。

![A436976_1_En_7_Fig18_HTML.jpg](img/A436976_1_En_7_Fig18_HTML.jpg)

图 7-18. 在浏览器中调用服务

类似地，获取另一个工作节点的 `public-dns`。如图 7-19 所示，通过 `http://public-dns:node-port` 在节点上调用该服务。

![A436976_1_En_7_Fig19_HTML.jpg](img/A436976_1_En_7_Fig19_HTML.jpg)

图 7-19. 在另一个工作节点上调用服务

除了 `cluster-ip:80` 和 `node-ip:node-port` 之外，还可以在每个服务端点处调用该服务，如图 7-20 中所示的一个端点。

![A436976_1_En_7_Fig20_HTML.jpg](img/A436976_1_En_7_Fig20_HTML.jpg)

图 7-20. 在端点处调用服务



### 创建 LoadBalancer 类型的服务

在本节中，我们将把同一个部署暴露为 `LoadBalancer` 类型的服务。删除 `hello-world` 服务，并将 `hello-world` 部署暴露为 `LoadBalancer` 类型的服务：

```
./kubectl expose deployment hello-world --port=80 --type=LoadBalancer
```

随后，列出的 `hello-world` 服务除了显示 `cluster-ip` 外，还应显示一个外部 IP，如图 7-21 所示。

![A436976_1_En_7_Fig21_HTML.jpg](img/A436976_1_En_7_Fig21_HTML.jpg)

图 7-21. 创建 `LoadBalancer` 服务

对于所有类型的 Kubernetes 服务，都可以通过集群内部的 `cluster-ip` 调用该服务，如图 7-22 所示。

![A436976_1_En_7_Fig22_HTML.jpg](img/A436976_1_En_7_Fig22_HTML.jpg)

图 7-22. 通过 `cluster-ip` 调用服务

使用以下命令获取服务暴露的外部 IP，即 `LoadBalancer` Ingress：

```
./kubectl describe services hello-world | grep "LoadBalancer Ingress"
```

`LoadBalancer` Ingress 会列出来，如图 7-23 所示。

![A436976_1_En_7_Fig23_HTML.jpg](img/A436976_1_En_7_Fig23_HTML.jpg)

图 7-23. 获取 `LoadBalancer` Ingress

`LoadBalancer` Ingress 也可以从服务描述中获取，如图 7-24 所示。

![A436976_1_En_7_Fig24_HTML.jpg](img/A436976_1_En_7_Fig24_HTML.jpg)

图 7-24. `LoadBalancer` Ingress 同样在服务描述中列出

通过 `LoadBalancer` Ingress IP 调用服务，如图 7-25 所示。

![A436976_1_En_7_Fig25_HTML.jpg](img/A436976_1_En_7_Fig25_HTML.jpg)

图 7-25. 通过 `LoadBalancer` Ingress 调用服务

对于 `LoadBalancer` 类型的服务，会创建一个 AWS 负载均衡器。`LoadBalancer` Ingress 是负载均衡器的公共 DNS，如图 7-26 的 EC2 控制台所示。

![A436976_1_En_7_Fig26_HTML.jpg](img/A436976_1_En_7_Fig26_HTML.jpg)

图 7-26. `LoadBalancer` 的公共 DNS

要调用 `LoadBalancer` 类型的服务，在浏览器中访问该公共 DNS，如图 7-27 所示。

![A436976_1_En_7_Fig27_HTML.jpg](img/A436976_1_En_7_Fig27_HTML.jpg)

图 7-27. 在浏览器中调用公共 DNS

除了 `cluster-ip` 和负载均衡器的公共 DNS 之外，还可以通过任意服务端点调用该服务，如图 7-28 所示的一个端点。

![A436976_1_En_7_Fig28_HTML.jpg](img/A436976_1_En_7_Fig28_HTML.jpg)

图 7-28. 调用服务端点

### 本章小结

在本章中，我们介绍了不同类型的 Kubernetes 服务。`ClusterIP` 是默认的服务类型，通过集群 IP 调用。`NodePort` 服务类型除了集群 IP 外，还会在集群的每个节点上暴露。`LoadBalancer` 服务类型除了在集群 IP 和集群的每个节点上暴露外，还会在 AWS `LoadBalancer` 的 DNS 上暴露。随后，我们为每种服务类型创建了示例部署和 Pod，并通过它们可调用的 IP 或 DNS 进行了调用。在下一章中，我们将讨论滚动更新。

