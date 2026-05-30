# 第一部分

平台

## 第 1 章 AWS 上的 Kubernetes

Kubernetes 是一个用于管理 Docker（及 rkt）容器的集群管理器。引言部分概述了它的基本架构及其与 CoreOS 和亚马逊云服务（AWS）的关系。在本章中，我们将无需配置即可启动一个基本集群。

> **注意**
>
> *《Kubernetes Microservices with Docker》*（Apress，2016）介绍了在单节点和多节点集群上安装 Kubernetes 的方法。

### 问题

通过单独安装 Kubernetes 的各个组件（Docker、Flannel、Kubelet 和 Service Proxy）来安装 Kubernetes，是一个复杂的过程，需要运行许多命令并配置大量文件。

### 解决方案

AWS 提供了一个名为 `kube-up.sh` 的遗留工具，用于无需任何配置即可启动 Kubernetes 集群。只需拥有 AWS 账户、AWS 命令行界面（CLI）以及对 AWS API 的访问权限。通过一条命令即可安装 Kubernetes 以及其他工具，例如 Elasticsearch（用于索引和存储日志）、Heapster（用于分析计算资源使用情况）、Kibana（用于查看日志的 GUI 仪表板）、KubeDNS（用于解析服务的 DNS 名称）、Kubernetes-dashboard、Grafana（用于指标可视化）和 InfluxDB。

### 概述

在本章中，我们将使用 AWS 命令行界面在 Amazon 弹性计算云（EC2）上创建一个多节点集群（由一个主节点和多个工作节点组成）。其阶段如下：

- 设置环境
- 启动集群
- 测试集群
- 配置集群
- 停止集群

### 设置环境

由于我们使用的是 Amazon EC2，因此需要一个 AWS 账户。此外，要配置 AWS，您需要获取安全凭证。选择用户账户的安全凭证。在“您的安全凭证”界面中，选择“访问密钥”节点，然后点击“创建新的访问密钥”，如图 1-1 所示，以创建一个新的访问密钥。

![A436976_1_En_1_Fig1_HTML.jpg](img/A436976_1_En_1_Fig1_HTML.jpg)

图 1-1. 创建新的访问密钥

将创建一个新的安全访问密钥，并列出访问密钥 ID 和秘密访问密钥。请复制访问密钥 ID 和秘密访问密钥，以便稍后用于配置 AWS。不同用户的访问密钥 ID 和秘密访问密钥将有所不同。

```
AWS_ACCESS_KEY_ID  AKIAISQVxxxxxxxxxxxxxxx
AWS_SECRET_ACCESS_KEY  VuJD5gDxxxxxxxxxxxxxxxxxxxx
```

由于需要使用 AWS 命令行界面，请创建一个预装了 AWS CLI 的 Amazon Linux 亚马逊机器映像（AMI）EC2 实例。点击“启动实例”，如图 1-2 所示，以创建一个新实例。

![A436976_1_En_1_Fig2_HTML.jpg](img/A436976_1_En_1_Fig2_HTML.jpg)

图 1-2. 启动 EC2 实例

在接下来的界面中，选择 Amazon Linux AMI（64 位），如图 1-3 所示。

![A436976_1_En_1_Fig3_HTML.jpg](img/A436976_1_En_1_Fig3_HTML.jpg)

图 1-3. 选择 Amazon Linux AMI

对于实例类型，选择相对较大的实例规格（`m4.xlarge`），如图 1-4 所示，因为默认的（免费套餐）微型实例可能无法提供足够的内存或磁盘空间来安装 Kubernetes。某些实例类型（例如 `m4.xlarge`）可能只能在虚拟私有云（VPC）中启动。准备好后，点击“下一步：配置实例详细信息”。

![A436976_1_En_1_Fig4_HTML.jpg](img/A436976_1_En_1_Fig4_HTML.jpg)

图 1-4. 选择实例类型

指定实例详细信息，例如网络 VPC 和子网，如图 1-5 所示。完成后，点击“下一步：添加存储”。

![A436976_1_En_1_Fig5_HTML.jpg](img/A436976_1_En_1_Fig5_HTML.jpg)

图 1-5. 配置实例详细信息

将创建一个新的 EC2 实例。获取实例的公有 DNS，如图 1-6 所示。

![A436976_1_En_1_Fig6_HTML.jpg](img/A436976_1_En_1_Fig6_HTML.jpg)

图 1-6. 公有 DNS

使用创建实例时指定的私有密钥，通过 SSH 登录到实例：

```
ssh -i "docker.pem" ec2-user@ec2-52-3-250-193.compute-1.amazonaws.com
```

将显示 Amazon Linux 命令提示符，如图 1-7 所示。

![A436976_1_En_1_Fig7_HTML.jpg](img/A436976_1_En_1_Fig7_HTML.jpg)

图 1-7. Amazon Linux AMI 命令提示符

### 配置 AWS

当在 AWS EC2 上启动 Kubernetes 集群时，会为主节点和工作节点创建一个新的 VPC。一个 AWS 账户中可以创建的 VPC 数量是有限制的，该限制可能因用户而异。在启动集群之前，请删除未使用的 VPC，以避免创建新 VPC 时达到限制。首先，在 AWS 服务中选择 VPC，如图 1-8 所示。

![A436976_1_En_1_Fig8_HTML.jpg](img/A436976_1_En_1_Fig8_HTML.jpg)

图 1-8. 选择 VPC 控制台

点击“启动 VPC 向导”，如图 1-9 所示，以便在需要时列出和删除 VPC。

![A436976_1_En_1_Fig9_HTML.jpg](img/A436976_1_En_1_Fig9_HTML.jpg)

图 1-9. 启动 VPC 向导

已可用的 VPC 将被列出，如图 1-10 所示。

![A436976_1_En_1_Fig10_HTML.jpg](img/A436976_1_En_1_Fig10_HTML.jpg)

图 1-10. 可用的 VPC

要删除 VPC，请选中该 VPC，然后点击“操作” ➤ “删除 VPC”，如图 1-11 所示。

![A436976_1_En_1_Fig11_HTML.jpg](img/A436976_1_En_1_Fig11_HTML.jpg)

图 1-11. 选择“操作” ➤ “删除 VPC”

在出现的确认界面中，点击“是，删除”。如果该 VPC 未与任何实例关联，VPC 应开始被删除，如图 1-12 所示。

![A436976_1_En_1_Fig12_HTML.jpg](img/A436976_1_En_1_Fig12_HTML.jpg)

图 1-12. 删除 VPC

如果某个 VPC 与任何实例关联，则无法删除，“是，删除”按钮将不可用，如图 1-13 所示。

![A436976_1_En_1_Fig13_HTML.jpg](img/A436976_1_En_1_Fig13_HTML.jpg)

图 1-13. 无法删除 VPC 的提示信息

接下来，使用以下命令在 Amazon Linux 实例上配置 AWS：

```
aws configure
```

根据提示，指定 AWS 访问密钥 ID 和 AWS 访问密钥。同时指定默认区域名称（`us-east-1`）和默认输出格式（`json`），如图 1-14 所示。

![A436976_1_En_1_Fig14_HTML.jpg](img/A436976_1_En_1_Fig14_HTML.jpg)

图 1-14. 配置 AWS

### 启动 Kubernetes 集群

现在您已配置好 AWS，请运行以下命令来安装 Kubernetes：

```
export KUBERNETES_PROVIDER=aws; wget -q -O - https://get.k8s.io | bash
```

该命令将启动 Kubernetes 安装过程，如图 1-15 所示。

![A436976_1_En_1_Fig15_HTML.jpg](img/A436976_1_En_1_Fig15_HTML.jpg)

图 1-15. 正在安装 Kubernetes

上述命令会调用 `cluster/kube-up.sh` 脚本，该脚本进而使用 `cluster/aws/config-default.sh` 脚本中指定的配置来调用 `cluster/aws/util.sh` 脚本。在 Debian 8 (jessie) 上启动了一个主节点和四个工作节点，如图 1-16 所示。随后开始集群初始化。

![A436976_1_En_1_Fig16_HTML.jpg](img/A436976_1_En_1_Fig16_HTML.jpg)

图 1-16. 正在启动主节点和工作节点

集群启动并验证通过后，会列出已安装的组件。Kubernetes 主节点、Elasticsearch、Heapster 以及其他服务运行的 URL 会被列出，如图 1-17 所示。同时也会列出 Kubernetes 二进制文件的安装目录路径。

![A436976_1_En_1_Fig17_HTML.jpg](img/A436976_1_En_1_Fig17_HTML.jpg)

图 1-17. Kubernetes 及其组件已启动

已启动的一个 `kubernetes-master` 和四个 `kubernetes-minion` 节点会列在 EC2 控制台中，如图 1-18 所示。

![A436976_1_En_1_Fig18_HTML.jpg](img/A436976_1_En_1_Fig18_HTML.jpg)

图 1-18. `kubernetes-master` 和 `kubernetes-minion` 的 EC2 实例

可以通过 `kubectl cluster-info` 命令获取集群信息，如图 1-19 所示。

![A436976_1_En_1_Fig19_HTML.jpg](img/A436976_1_En_1_Fig19_HTML.jpg)

图 1-19. 运行 `kubectl cluster-info` 命令

不同的实例需要互相访问。系统会为主节点和工作节点每种实例类型创建一个安全组，如图 1-20 所示。

![A436976_1_En_1_Fig20_HTML.jpg](img/A436976_1_En_1_Fig20_HTML.jpg)

图 1-20. 安全组

要添加实例间的所有流量，请将默认安全组添加到主节点和工作节点的安全组中；默认安全组允许来自所有来源的所有协议的所有流量。要将安全组添加到实例（例如 `kubernetes-master`），请先选择该实例。然后依次选择“操作 ➤ 网络 ➤ 更改安全组”，如图 1-21 所示。

![A436976_1_En_1_Fig21_HTML.jpg](img/A436976_1_En_1_Fig21_HTML.jpg)

图 1-21. 选择“操作 ➤ 网络 ➤ 更改安全组”

在“更改安全组”界面中，除了分配给主节点的安全组外，再选择默认安全组，然后单击“分配安全组”，如图 1-22 所示。

![A436976_1_En_1_Fig22_HTML.jpg](img/A436976_1_En_1_Fig22_HTML.jpg)

图 1-22. 为 `kubernetes-master` 分配安全组

类似地，对于每个 `kubernetes-minion` 节点，添加默认安全组并单击“分配安全组”，如图 1-23 所示。

![A436976_1_En_1_Fig23_HTML.jpg](img/A436976_1_En_1_Fig23_HTML.jpg)

图 1-23. 为 `kubernetes-minion` 分配安全组

或者，如果默认安全组已被修改为不允许所有流量，则分配给 `kubernetes-master` 和每个 `kubernetes-minion` 的安全组应包含一条允许所有流量的入站规则，如图 1-24 所示。

![A436976_1_En_1_Fig24_HTML.jpg](img/A436976_1_En_1_Fig24_HTML.jpg)

图 1-24. 具有允许所有流量入站规则的安全组

### 测试集群

接下来，我们将测试 Kubernetes 集群。首先，需要将 Kubernetes 二进制文件安装的目录路径添加到环境变量 `PATH` 中。

```
export PATH=/home/ec2-user/kubernetes/platforms/linux/amd64:$PATH
```

随后回显 `PATH` 环境变量，如图 1-25 所示。

![A436976_1_En_1_Fig25_HTML.jpg](img/A436976_1_En_1_Fig25_HTML.jpg)

图 1-25. 设置 `PATH` 环境变量

为了测试集群，运行一个 Docker 镜像，例如 `nginx` 镜像，来创建三个 Pod 副本：

```
kubectl run nginx --image=nginx --replicas=3 --port=80
```

列出 Pod：

```
kubectl get pods
```

列出部署：

```
kubectl get deployments
```

为部署创建一个类型为 `LoadBalancer` 的服务：

```
kubectl expose deployment nginx --port=80 --type=LoadBalancer
```

列出服务：

```
kubectl get services
```

跨集群列出 Pod：

```
kubectl get pods –o wide
```

如果 Kubernetes 安装正确，上述所有命令都应正确运行并生成输出，表明已创建一个 Pod 集群，如图 1-26 所示。

![A436976_1_En_1_Fig26_HTML.jpg](img/A436976_1_En_1_Fig26_HTML.jpg)

图 1-26. 为 `nginx` 创建一个 Pod 集群

### 配置集群

用于启动新集群的默认配置设置定义在 `cluster/aws/config-default.sh` 文件中。默认配置包括 AWS 区域、节点数、主节点规格、工作节点规格、AWS S3 区域、AWS S3 存储桶以及实例前缀的设置。

```
export KUBE_AWS_ZONE=eu-west-1c
export NUM_NODES=3
export MASTER_SIZE=m3.medium
export NODE_SIZE=m3.medium
export AWS_S3_REGION=eu-west-1
export AWS_S3_BUCKET=mycompany-kubernetes-artifacts
export INSTANCE_PREFIX=k8s
```

可以使用 `vi` 编辑器打开 `config-default.sh` 文件：

```
sudo vi /home/ec2-user/kubernetes/cluster/aws/config-default.sh
```

配置设置会列出来，如图 1-27 所示。

![A436976_1_En_1_Fig27_HTML.jpg](img/A436976_1_En_1_Fig27_HTML.jpg)

图 1-27. 列出默认配置设置

例如，将 AWS 区域从 `us-east-1e` 更改为 `us-west-2a`，如图 1-28 所示。

![A436976_1_En_1_Fig28_HTML.jpg](img/A436976_1_En_1_Fig28_HTML.jpg)

图 1-28. 修改 AWS 区域

进行任何修改后，关闭集群：

```
/home/ec2-user/kubernetes/cluster/kube-down.sh
```

重新启动集群：

```
/home/ec2-user/kubernetes/cluster/kube-up.sh
```

集群应在 `us-west-2a` 区域启动，如图 1-29 所示。

![A436976_1_En_1_Fig29_HTML.jpg](img/A436976_1_En_1_Fig29_HTML.jpg)

图 1-29. 在新 AWS 区域中重启包含节点的 Kubernetes 集群

### 停止集群

要停止集群，请运行 `kube-down.sh` 命令：

```
/home/ec2-user/kubernetes/cluster/kube-down.sh
```

如图 1-30 中的输出所示，VPC 中的 ELB 被删除，VPC 中的实例被删除，自动缩放组和自动启动配置也被删除。

![A436976_1_En_1_Fig30_HTML.jpg](img/A436976_1_En_1_Fig30_HTML.jpg)

图 1-30. 停止 Kubernetes 集群

在所有实例被删除后，弹性 IP 会被释放，最终安全组和 VPC 也会被删除，如图 1-31 所示。

![A436976_1_En_1_Fig31_HTML.jpg](img/A436976_1_En_1_Fig31_HTML.jpg)

图 1-31. 删除实例、卷、安全组和 VPC

随后，如果需要，可以重新启动集群。

```
/home/ec2-user/kubernetes/cluster/kube-up.sh
```

### 总结

本章我们讨论了在 AWS 上安装 Kubernetes 的过程。必须使用 Amazon Linux AMI，因为它预装了 AWS CLI。在创建 Kubernetes 集群之前，不能创建过多的 VPC，因为在创建集群时会创建新的 VPC，而过多的既有 VPC 可能会导致用户账户的 VPC 配额被超出。我们启动了一个包含一个主节点和三个从节点的 Kubernetes 集群。在下一章中，我们将在专为容器设计的 Linux 操作系统 CoreOS 上安装 Kubernetes。