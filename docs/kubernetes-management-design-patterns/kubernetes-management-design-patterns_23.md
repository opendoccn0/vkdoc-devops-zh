# 16. 开发高可用性网站

在第 4 章中，我们使用了多个 AWS 可用区来提供区域故障的容错能力。但没有使用高可用性主节点，单个主节点是单点故障。在第 15 章中，我们确实使用了 OpenShift 和 Ansible 的高可用性主节点，但单个弹性负载均衡器仍然是单点故障。

### 问题

对于高可用性网站，需要配置多个公共 DNS。另一个问题是，Amazon Elastic Load Balancers 不支持跨 AWS 区域的高可用性架构，而在高可用性主节点中，多个主控制器可以位于不同的 AWS 区域。Amazon Elastic Load Balancers 仅支持同一区域内的跨 AWS 可用区高可用性架构。虽然 AWS 区域位于不同的物理位置并且相互隔离（一个区域的故障不会导致其他区域故障），但高可用性并未扩展到更广泛的地理区域。

### 解决方案

Amazon Route 53 提供了 DNS 故障转移功能，可利用此功能开发高可用性网站。Route 53 提供了跨 AWS 区域的 DNS 故障转移，如图 16-1 所示。Route 53 DNS 故障转移可用于跨 AWS 可用区或区域运行应用程序，并配置备用弹性负载均衡器以提供跨可用区或区域的故障转移。Route 53 DNS 故障转移并非 Kubernetes 设计模式，而是利用了 Amazon Route 53 的主-备架构模式。

![A436976_1_En_16_Fig1_HTML.gif](img/A436976_1_En_16_Fig1_HTML.gif)

图 16-1. Amazon Route 53 DNS 故障转移



### 概述

Amazon Route 53 是一种高可用且可扩展的云域名服务（DNS），可将用户请求连接到运行在 AWS 上的基础设施，例如 Amazon EC2 实例、负载均衡器和 Amazon S3 存储桶。如第 4 章所述，可以使用 AWS CloudFormation 部署 Kubernetes 集群。但那里使用 `kube-aws` CLI 工具开发的集群是一个没有故障转移配置的单主节点集群。高可用集群能够容忍集群中某个节点的故障，并内置了到集群中另一个节点的故障转移机制。在本章中，我们将使用 AWS CloudFormation 在 CoreOS 上开发一个高可用的 Kubernetes 集群。我们将配置多个（三个）AWS CloudFormation，随后在每个 CloudFormation 上托管一个示例应用程序（hello-world）Kubernetes 服务。我们将使用一个示例域名的公共托管区域来将流量路由到该域名。本章涵盖以下主题。

*   设置环境
*   创建 CloudFormation
*   配置外部 DNS
*   创建 Kubernetes 服务
*   创建 AWS Route 53
*   创建托管区域
*   配置名称服务器
*   创建记录集
*   测试高可用性

### 设置环境

以下步骤用于创建一个高可用的 Web 应用程序。

1.  在 CoreOS 上创建三个 AWS CloudFormation，每个中都有一个 Kubernetes 控制器。CloudFormation 可以位于同一区域或多个区域；我们在示例中使用了同一区域，因为某些 AWS 资源可能并非在所有区域和可用区中都可用。为每个控制器的 IP 添加一条 A 记录到域名 `oramagsearch.com`（本章中使用的 URL，但不同用户的域名会不同）。
2.  登录到每个 CoreOS 控制器实例。为示例应用程序（hello-world）创建一个 Kubernetes 服务，该服务通过弹性负载均衡器暴露。每个 CloudFormation 上暴露一个弹性负载均衡器，这样就有三个公共 DNS 可用。
3.  创建一个 AWS Route 53，并配置两个 DNS 用于故障转移。
4.  为示例域名（例如 `oramagsearch.com`）创建一个 AWS 公共托管区域（不同用户的域名会不同）。
5.  将分配给公共托管区域的名称服务器添加到 `oramagsearch.com` 域名注册商处。
6.  创建两个别名资源记录集，分别指向两个不同的弹性负载均衡器。这些记录集配置为故障转移模式，其中一个在故障转移配置中作为主记录集，另一个作为辅助记录集。

创建一个带有 Amazon Linux AMI 的单个 EC2 实例。该实例用于启动三个 CloudFormation，并通过 SSH 登录到每个控制器以创建 Kubernetes 服务。

### 创建 CloudFormation

从本地机器的三个不同的 Linux Shell 中 SSH 登录到 Amazon Linux 实例。

```
ssh -i docker.pem ec2-user@ec2-54-242-131-243.compute-1.amazonaws.com
```

如第 3 章所述，创建 AWS CloudFormation 的过程如下：

1.  安装 `Kube-aws`（仅需为 Amazon Linux 实例安装一次）
2.  设置集群参数，例如创建 EC2 密钥对、KMS 密钥和外部 DNS 名称。每个 CloudFormation 都使用相同的 EC2 密钥对（`kubernetes-coreos`）和外部 DNS 名称（`oramagsearch.com`）。
3.  为集群 CloudFormation 创建一个资产目录（每个 CloudFormation 使用不同的目录）。
4.  初始化集群 CloudFormation。
5.  渲染资产目录的内容。
6.  自定义集群，使其创建三个工作节点而不是一个。
7.  验证 CloudFormation 堆栈。
8.  启动集群 CloudFormation。

创建 EC2 密钥对的典型命令如下：

```
aws ec2 create-key-pair --key-name kubernetes-coreos --query 'KeyMaterial' --output text > kubernetes-coreos.pem
chmod 400 kubernetes-coreos.pem
```

创建 KMS 密钥的命令如下：

```
aws kms --region=us-east-1 create-key --description="kube-aws assets"
```

复制 `KeyMetadata.Arn` 字符串，并使用它来初始化 CloudFormation 堆栈。例如，一个名为 `kubernetes-coreos-cluster-1`、资产目录为 `kube-coreos-cluster-1` 的集群初始化如下：

```
mkdir kube-coreos-cluster-1
cd kube-coreos-cluster-1
kube-aws init --cluster-name=kubernetes-coreos-cluster-1 --external-dns-name=ORAMAGSEARCH.COM --region=us-east-1  --availability-zone=us-east-1c  --key-name=kubernetes-coreos  --kms-key-arn="arn:aws:kms:us-east-1:xxxxxxxxxx:key/xxxxxxxxxxxxxxxxxxx"
```

渲染资产目录内容、验证 CloudFormation 堆栈以及启动 CloudFormation 堆栈的命令如下：

```
kube-aws render
kube-aws validate
kube-aws up
```

接下来，登录到每个 Kubernetes 集群的控制器实例。可以从 EC2 控制台获取控制器的公有 IP，如图 16-2 所示。

![A436976_1_En_16_Fig2_HTML.jpg](img/A436976_1_En_16_Fig2_HTML.jpg)

图 16-2.

Kubernetes 集群的 CloudFormation

使用 EC2 密钥对通过 SSH 登录：

```
ssh -i "kubernetes-coreos.pem"  core@52.70.185.156
```

应显示 CoreOS 命令提示符。

安装 `kubectl` 二进制文件并列出节点：

```
sudo wget https://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/linux/amd64/./kubectl
sudo chmod +x ./kubectl
./kubectl get nodes
```

应列出集群中的一个主节点和三个工作节点，如图 16-3 所示。

![A436976_1_En_16_Fig3_HTML.jpg](img/A436976_1_En_16_Fig3_HTML.jpg)

图 16-3.

列出 Kubernetes 集群中的节点

类似地，登录到第二个控制器实例，如图 16-4 所示。

![A436976_1_En_16_Fig4_HTML.jpg](img/A436976_1_En_16_Fig4_HTML.jpg)

图 16-4.

SSH 登录第二个控制器实例

列出集群节点，如图 16-5 所示。

![A436976_1_En_16_Fig5_HTML.jpg](img/A436976_1_En_16_Fig5_HTML.jpg)

图 16-5.

第二个 Kubernetes 集群的节点

类似地，通过 SSH 登录到第三个控制器实例，如图 16-6 所示。

![A436976_1_En_16_Fig6_HTML.jpg](img/A436976_1_En_16_Fig6_HTML.jpg)

图 16-6.

SSH 登录第三个控制器实例

列出集群节点，如图 16-7 所示。

![A436976_1_En_16_Fig7_HTML.jpg](img/A436976_1_En_16_Fig7_HTML.jpg)

图 16-7.

第三个 Kubernetes 集群的节点

当三个 CloudFormation 都已启动时，EC2 控制台中应运行着所有三个控制器，每个控制器管理着三个工作节点，如图 16-8 所示。

![A436976_1_En_16_Fig8_HTML.jpg](img/A436976_1_En_16_Fig8_HTML.jpg)

图 16-8.

用于三个 Kubernetes 集群 CloudFormation 的 EC2 实例

### 配置外部 DNS

接下来，为每个控制器实例添加一条 A 记录到 `oramagsearch.com`（不同用户的域名会不同）域的区域文件中，如图 16-9 所示。

![A436976_1_En_16_Fig9_HTML.jpg](img/A436976_1_En_16_Fig9_HTML.jpg)

图 16-9.

为控制器实例添加 A 记录



### 创建 Kubernetes 服务

在本节中，我们将创建一个 `hello-world` 应用程序，并将其作为 `LoadBalancer` 类型的服务，分别部署在三个 Kubernetes 集群上。如此一来，将会有三个弹性负载均衡器各自暴露 `hello-world` 服务。

通过 SSH 登录到每个控制节点实例，确认集群节点已列出后，使用 `tutum/hello-world` Docker 镜像创建一个应用程序。

```
kubectl -s http://localhost:8080 run hello-world --image=tutum/hello-world --replicas=2 --port=8
```

列出集群范围内的 Pod：

```
kubectl get pods –o wide
```

列出部署：

```
kubectl get deployments
```

接着，将部署暴露为 `LoadBalancer` 类型的服务：

```
kubectl expose deployment hello-world--port=80 --type=LoadBalancer
```

列出服务：

```
kubectl get services
```

上述命令的输出如图 16‑10 所示。

![A436976_1_En_16_Fig10_HTML.jpg](img/A436976_1_En_16_Fig10_HTML.jpg)

图 16‑10. 创建 `hello-world` 部署和服务

描述服务：

```
kubectl describe svc hello-world
```

服务详情（包括 `LoadBalancer Ingress`）如图 16‑11 所示。

![A436976_1_En_16_Fig11_HTML.jpg](img/A436976_1_En_16_Fig11_HTML.jpg)

图 16‑11. 描述 `hello-world` 服务

弹性负载均衡器也应出现在 EC2 控制台 ➤ 负载均衡 ➤ 负载均衡器 的显示界面中。负载均衡器的公有 DNS 名称可从 EC2 控制台获取，如图 16‑12 所示。

![A436976_1_En_16_Fig12_HTML.jpg](img/A436976_1_En_16_Fig12_HTML.jpg)

图 16‑12. 服务的负载均衡器

“实例”选项卡列出了由该负载均衡器进行负载均衡的 EC2 实例。初始状态下，状态可能显示为 `OutOfService`，如图 16‑13 所示。

![A436976_1_En_16_Fig13_HTML.jpg](img/A436976_1_En_16_Fig13_HTML.jpg)

图 16‑13. 负载均衡器中的实例初始可能为 `OutOfService`

大约一分钟后，状态应变为 `InService`，如图 16‑14 所示。

![A436976_1_En_16_Fig14_HTML.jpg](img/A436976_1_En_16_Fig14_HTML.jpg)

图 16‑14. 负载均衡器实例状态变为 `InService`

“监听器”选项卡应列出负载均衡器的监听器，如图 16‑15 所示。

![A436976_1_En_16_Fig15_HTML.jpg](img/A436976_1_En_16_Fig15_HTML.jpg)

图 16‑15. 负载均衡器的监听器

在 Web 浏览器中调用该公有 DNS 名称。应显示 `hello-world` 应用程序的输出，如图 16‑16 所示。

![A436976_1_En_16_Fig16_HTML.jpg](img/A436976_1_En_16_Fig16_HTML.jpg)

图 16‑16. 在浏览器中调用公有 DNS

当在每个 Kubernetes 集群中创建好类型为 `LoadBalancer` 的 Kubernetes 服务 `hello-world` 后，将创建三个弹性负载均衡器，如图 16‑17 的 EC2 控制台所示。

![A436976_1_En_16_Fig17_HTML.jpg](img/A436976_1_En_16_Fig17_HTML.jpg)

图 16‑17. 三个负载均衡器，每个 CloudFormation 对应一个

每个 ELB 的公有 DNS 名称应显示 `hello-world` 应用程序的结果，如图 16‑18 所示。

![A436976_1_En_16_Fig18_HTML.jpg](img/A436976_1_En_16_Fig18_HTML.jpg)

图 16‑18. 调用另一个弹性负载均衡器的公有 DNS

### 创建 AWS Route 53 服务

在本节中，我们将创建一个 AWS Route 53 服务，用于将用户对 `oramagsearch.com` 域的请求路由到弹性负载均衡器，更准确地说是路由到 ELB 的公有 DNS 名称。我们将创建两个资源记录集，分别指向两个配置为故障转移的不同 ELB，其中一个为主资源记录集，另一个为辅助记录集。当在 Web 浏览器中调用 `oramagsearch.com` 域时，AWS Route 53 服务会将请求路由到主资源记录集。如果主记录集不可用，该服务会将用户请求路由到辅助记录集，从而实现对 `oramagsearch.com` 域上 Hello World Web 应用程序的高可用性。

要创建 AWS Route 53 服务，请在 AWS 服务中选择 Route 53，如图 16‑19 所示。

![A436976_1_En_16_Fig19_HTML.jpg](img/A436976_1_En_16_Fig19_HTML.jpg)

图 16‑19. 选择 Route 53 服务

### 创建托管区域

要创建托管区域，请在侧边栏中选择托管区域，然后单击创建托管区域，如图 16‑20 所示。

![A436976_1_En_16_Fig20_HTML.jpg](img/A436976_1_En_16_Fig20_HTML.jpg)

图 16‑20. 创建托管区域

在“创建托管区域”对话框中，指定域名（`oramagsearch.com`）。该域名必须已由用户注册。选择类型为公有托管区域，如图 16‑21 所示。

![A436976_1_En_16_Fig21_HTML.jpg](img/A436976_1_En_16_Fig21_HTML.jpg)

图 16‑21. 配置托管区域

一个新的公有托管区域已创建。同时，为该托管区域分配了名称服务器，如图 16‑22 所示。

![A436976_1_En_16_Fig22_HTML.jpg](img/A436976_1_En_16_Fig22_HTML.jpg)

图 16‑22. 新的公有托管区域

### 在域名上配置名称服务器

接下来，我们需要在域名注册商处更新 `oramagsearch.com` 域的名称服务器记录，以便域名系统能够将对域的请求路由到 Route 53 名称服务器。复制 Route 53 名称服务器，如图 16‑23 所示。

![A436976_1_En_16_Fig23_HTML.jpg](img/A436976_1_En_16_Fig23_HTML.jpg)

图 16‑23. Route 53 名称服务器

域的默认名称服务器记录通常由域名注册商提供，如图 16‑24 所示。

![A436976_1_En_16_Fig24_HTML.jpg](img/A436976_1_En_16_Fig24_HTML.jpg)

图 16‑24. 域名名称服务器

将 Route 53 服务的名称服务器添加到域 NS 记录中，如图 16‑25 所示。

![A436976_1_En_16_Fig25_HTML.jpg](img/A436976_1_En_16_Fig25_HTML.jpg)

图 16‑25. 将 Route 53 名称服务器添加到 DNS 记录

接下来，选择域名注册商提供的默认名称服务器，如图 16‑26 所示。

![A436976_1_En_16_Fig26_HTML.jpg](img/A436976_1_En_16_Fig26_HTML.jpg)

图 16‑26. 选择域上的默认名称服务器

单击“删除”以删除默认名称服务器，如图 16‑27 所示。

![A436976_1_En_16_Fig27_HTML.jpg](img/A436976_1_En_16_Fig27_HTML.jpg)

图 16‑27. 删除默认名称服务器

保存自定义名称服务器设置，如图 16‑28 所示。

![A436976_1_En_16_Fig28_HTML.jpg](img/A436976_1_En_16_Fig28_HTML.jpg)

图 16‑28. 域名名称服务器

新设置可能需要一段时间才能生效，如图 16‑29 中的消息所示。

![A436976_1_En_16_Fig29_HTML.jpg](img/A436976_1_En_16_Fig29_HTML.jpg)

图 16‑29. 更新域名名称服务器可能需要一段时间

当新的名称服务器记录生效后，NS 记录应显示相同的内容，如图 16‑30 所示。

![A436976_1_En_16_Fig30_HTML.jpg](img/A436976_1_En_16_Fig30_HTML.jpg)

图 16‑30. 已配置的域名名称服务器



### 创建记录集

接下来，我们将创建资源记录集，使其指向 `hello-world` 服务的弹性负载均衡器。如图 16-31 所示，点击 **前往记录集**。

![A436976_1_En_16_Fig31_HTML.jpg](img/A436976_1_En_16_Fig31_HTML.jpg)  
图 16-31. 点击 **前往记录集** 开始创建记录集

然后，如图 16-32 所示，点击 **创建记录集**。

![A436976_1_En_16_Fig32_HTML.jpg](img/A436976_1_En_16_Fig32_HTML.jpg)  
图 16-32. 点击 **创建记录集**

在 **创建记录集** 对话框中，将 **类型** 设置为 **A - IPv4 地址**，如图 16-33 所示。选择 **别名** 单选按钮。

![A436976_1_En_16_Fig33_HTML.jpg](img/A436976_1_En_16_Fig33_HTML.jpg)  
图 16-33. 在 **创建记录集** 对话框中设置 **类型**

点击 **别名目标** 字段以显示目标下拉列表。选择一个 **ELB 负载均衡器**，假设所有 **ELB 负载均衡器** 都用于 `hello-world` 服务，如图 16-34 所示。

![A436976_1_En_16_Fig34_HTML.jpg](img/A436976_1_En_16_Fig34_HTML.jpg)  
图 16-34. 选择一个 **ELB 负载均衡器** 作为别名目标

对于 **路由策略**，选择 **故障转移**，如图 16-35 所示。

![A436976_1_En_16_Fig35_HTML.jpg](img/A436976_1_En_16_Fig35_HTML.jpg)  
图 16-35. 选择 **故障转移** 作为 **路由策略**

对于 **故障转移记录类型**，选择 **主要**，如图 16-36 所示。

![A436976_1_En_16_Fig36_HTML.jpg](img/A436976_1_En_16_Fig36_HTML.jpg)  
图 16-36. 将 **故障转移记录类型** 设置为 **主要**

对于 **评估目标健康状态**，选择 **是**。对于 **关联健康检查**，选择 **否**。然后点击 **创建**，如图 16-37 所示。

![A436976_1_En_16_Fig37_HTML.jpg](img/A436976_1_En_16_Fig37_HTML.jpg)  
图 16-37. 创建记录集

一个新的资源记录集被添加，如图 16-38 所示。

![A436976_1_En_16_Fig38_HTML.jpg](img/A436976_1_En_16_Fig38_HTML.jpg)  
图 16-38. 资源记录集

点击 **创建记录集** 以创建另一个资源记录集，如图 16-39 所示。在 **故障转移** 路由策略中，需要配置两个资源记录集，一个作为主要记录集，另一个作为次要记录集。如果主要记录集不可用，**Route 53** 会将托管区域的任何请求路由到次要记录集。

![A436976_1_En_16_Fig39_HTML.jpg](img/A436976_1_En_16_Fig39_HTML.jpg)  
图 16-39. 点击 **创建记录集** 创建另一个记录集

在 **创建记录集** 中，将 **类型** 设置为 **A - IPv4 地址**，并将 **别名** 设置为 **是**。对于 **别名目标**，选择另一个 **ELB 负载均衡器**，如图 16-40 所示。

![A436976_1_En_16_Fig40_HTML.jpg](img/A436976_1_En_16_Fig40_HTML.jpg)  
图 16-40. 配置记录集

将 **路由策略** 设置为 **故障转移**。选择 **次要** 作为 **故障转移记录类型**。将 **评估目标健康状态** 设置为 **是**，**关联健康检查** 设置为 **否**。然后点击 **创建**，如图 16-41 所示。

![A436976_1_En_16_Fig41_HTML.jpg](img/A436976_1_En_16_Fig41_HTML.jpg)  
图 16-41. 创建第二个记录集

第二个资源记录集被添加，如图 16-42 所示。

![A436976_1_En_16_Fig42_HTML.jpg](img/A436976_1_En_16_Fig42_HTML.jpg)  
图 16-42. 第二个资源记录集

对于 `oramagsearch.com`（域名因用户而异）域名的 **公有托管区域**，其 **记录集计数** 应该显示为 4 而不是最初的 2，如图 16-43 所示。

![A436976_1_En_16_Fig43_HTML.jpg](img/A436976_1_En_16_Fig43_HTML.jpg)  
图 16-43. 包含四个记录集的公有托管区域



### 测试高可用性

接下来，我们将演示高可用性。在 Web 浏览器中打开域名 `oramagsearch.com`（域名可能因用户/用户组而异）。此时会调用公有托管区域的主资源记录集，该记录集指向 Kubernetes 服务 `hello-service` 的一个弹性负载均衡器，并显示 `tutum/hello-world` 应用程序的结果，如图 16-44 所示。

![A436976_1_En_16_Fig44_HTML.jpg](img/A436976_1_En_16_Fig44_HTML.jpg)

图 16-44. 在浏览器中调用域名

主资源记录集指向其中一个弹性负载均衡器，并且该负载均衡器应处于可用状态，其所有已注册实例均显示为 `InService`，如图 16-45 所示。

![A436976_1_En_16_Fig45_HTML.jpg](img/A436976_1_En_16_Fig45_HTML.jpg)

图 16-45. 所有实例均为 `InService` 状态的主资源记录集负载均衡器

为了演示高可用性，请停止主资源记录集所指向的、暴露弹性负载均衡器的 Kubernetes 集群控制器，如图 16-46 所示。

![A436976_1_En_16_Fig46_HTML.jpg](img/A436976_1_En_16_Fig46_HTML.jpg)

图 16-46. 停止主资源记录集所指向的、暴露 ELB 的集群控制器实例

控制器实例和工作节点实例应被停止，如图 16-47 所示，这实际上使得主资源记录集的弹性负载均衡器不可用。如果托管区域只有一个资源记录集且未配置故障转移路由，则 `oramagsearch.com` 域名将变得不可用。

![A436976_1_En_16_Fig47_HTML.jpg](img/A436976_1_En_16_Fig47_HTML.jpg)

图 16-47. 停止主资源记录集 CloudFormation 的控制器实例和工作实例

但是，`oramagsearch.com` 托管区域会故障转移到辅助资源记录集，并继续提供 `hello-world` 服务，如图 16-48 所示。如浏览器中的输出所示，主机名已更改（主机名也可能因服务在同一次部署的 Pod 之间分发流量而改变），但服务仍持续可用。

![A436976_1_En_16_Fig48_HTML.jpg](img/A436976_1_En_16_Fig48_HTML.jpg)

图 16-48. `oramagsearch.com` 托管区域故障转移到辅助资源记录集，并继续提供服务

当主资源记录集不可用且用户请求被路由到辅助记录集时，实际上服务仅由一个记录集提供，因此不再具有高可用性。要使服务具有高可用性，我们需要让主记录集指向另一个不同的弹性负载均衡器，或者删除并创建一个新的记录集。采用第二种方法，选择主资源记录集并点击 `Delete Record Set`，如图 16-49 所示。

![A436976_1_En_16_Fig49_HTML.jpg](img/A436976_1_En_16_Fig49_HTML.jpg)

图 16-49. 删除主资源记录集

在确认对话框中点击 `Confirm`，如图 16-50 所示。

![A436976_1_En_16_Fig50_HTML.jpg](img/A436976_1_En_16_Fig50_HTML.jpg)

图 16-50. 确认对话框

此时只有辅助记录集可用于路由用户请求，如图 16-51 所示。

![A436976_1_En_16_Fig51_HTML.jpg](img/A436976_1_En_16_Fig51_HTML.jpg)

图 16-51. 仅辅助记录集可用

服务继续在 `oramagsearch.com` 提供，如图 16-52 所示。主机名可能已更改，因为负载均衡器还会在部署中的两个副本之间进行负载均衡。

![A436976_1_En_16_Fig52_HTML.jpg](img/A436976_1_En_16_Fig52_HTML.jpg)

图 16-52. 由辅助记录集提供服务的托管区域

要添加主资源记录集，请点击 `Create Record Set`，如图 16-53 所示。在 `Create Record Set` 对话框中，将 `Type` 设置为 `A - IPv4 address`。将 `Alias` 设置为 `Yes`，然后在 `Alias Target` 中选择第三个弹性负载均衡器。

![A436976_1_En_16_Fig53_HTML.jpg](img/A436976_1_En_16_Fig53_HTML.jpg)

图 16-53. 重新添加主资源记录集

将 `Routing Policy` 设置为 `Failover`，将 `Failover Record Type` 设置为 `Primary`。其他设置与创建主/辅助记录集时相同，然后点击 `Create`，如图 16-54 所示。

![A436976_1_En_16_Fig54_HTML.jpg](img/A436976_1_En_16_Fig54_HTML.jpg)

图 16-54. 创建主资源记录集

一个主记录集被添加，如图 16-55 所示。

![A436976_1_En_16_Fig55_HTML.jpg](img/A436976_1_En_16_Fig55_HTML.jpg)

图 16-55. 新的主资源记录集

Web 浏览器请求被路由到主资源记录集，如图 16-56 所示。

![A436976_1_En_16_Fig56_HTML.jpg](img/A436976_1_En_16_Fig56_HTML.jpg)

图 16-56. 托管区域由新的主资源记录集提供服务

Kubernetes 集群的 AWS CloudFormation 具有与之关联的启动配置和扩展组。如果直接关闭控制器实例，控制器和工作实例首先会关闭；但由于启动配置与 CloudFormation 关联，因此会启动该 CloudFormation 的其他控制器和工作实例。如果移除了 CloudFormation，则集群会被移除且不会重新启动。如果主资源和辅助资源记录集都不可用，则托管在 `oramagsearch.com` 上的 Kubernetes 服务将变得不可用，如图 16-57 所示。

![A436976_1_En_16_Fig57_HTML.jpg](img/A436976_1_En_16_Fig57_HTML.jpg)

图 16-57. 如果删除所有资源记录集，托管区域将变得不可达

### 摘要

在本章中，我们创建了一个高可用的网站。通过创建多个云形成层，并随后创建一个配置了 DNS 故障转移的 AWS Route 53 服务，确保了高可用性的实现。

本章为《Kubernetes 管理设计模式》一书画上了句号。随着后续 Kubernetes 版本的开发，将添加其他功能。在撰写本书时，Kubernetes 1.3 已增加了跨集群联合功能，可用于开发跨多个集群的联合服务，从而提供另一种形式的高可用性。



