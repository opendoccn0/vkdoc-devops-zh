# 4. 使用多个可用区

Kubernetes 集群的高可用性是通过多种参数来实现的。主控制器的高可用性将提供多个主控制器实例。etcd 的高可用性将提供多个 etcd 节点。公共 DNS 的高可用性将提供多个公共 DNS 服务器。在云原生应用中，集群的可用性取决于运行节点的区域或可用区的可用性。AWS 提供了多种高可用性设计模式，例如多区域架构、多云提供商、DNS 负载均衡层和多可用区。在本章中，我们将讨论 Kubernetes 实现的多可用区设计模式。Amazon AWS 的可用区是物理上隔离的位置，具有独立的电源、网络和安全机制，并与其他可用区的故障隔离。同一区域内的可用区之间具有低延迟的网络连接。

## 问题

如果 Kubernetes 集群中的所有节点都在同一个云提供商可用区（由 Amazon AWS 和 Google Cloud Platform 定义）中运行，那么单个可用区的故障将导致整个 Kubernetes 集群宕机，如图 4-1 所示。

![A436976_1_En_4_Fig1_HTML.gif](img/A436976_1_En_4_Fig1_HTML.gif)

图 4-1. 单可用区集群不提供容错能力

## 解决方案

自 Kubernetes 1.2 起，集群可以跨越多个云服务提供商可用区进行配置。由副本控制器或服务管理的 Pod 会分散在不同可用区，这样单个可用区的故障不会影响其他可用区中副本控制器或服务的可用性，如图 4-2 所示。

![A436976_1_En_4_Fig2_HTML.gif](img/A436976_1_En_4_Fig2_HTML.gif)

图 4-2. 三可用区集群中两个可用区故障不会导致整个集群失效

可用区目前仅受 GCE（谷歌计算引擎）和 AWS（亚马逊云服务）云服务提供商支持。AWS 将可用区称为“可用区”。指定了持久卷的 Pod 会与卷放置在同一可用区中。不过，对可用区的支持存在一些限制：

- 多个可用区必须位于同一区域。集群不得跨越多个云配置。

- 假设可用区间距离很近，以避免网络延迟，因为不提供分区感知的路由。

- Pod 与卷在同一可用区的共存仅适用于持久卷，不适用于其他类型的卷（如 EBS 卷）。

- 节点分布于多个可用区，但默认只构建一个主控制器，且该主控制器位于单个可用区内。

## 概述

在本章中，我们将基于 CoreOS 创建一个多可用区的 AWS CloudFormation。我们还将展示在带有 AWS 云服务提供商的多可用区集群上，持久卷的卷-可用区亲和性。具体步骤如下：

- 设置环境

- 初始化 CloudFormation

- 配置多可用区的 `cluster.yaml`

- 启动 CloudFormation

- 配置外部 DNS

- 运行 Kubernetes 应用

- 在 AWS 上使用多可用区

## 设置环境

你可以在第 2 章中找到在 CoreOS AWS CloudFormation 上创建 Kubernetes 集群的详细信息。我们只需要启动一个 EC2 实例来从中启动 CloudFormation。使用 Amazon Linux AMI 创建一个 EC2 实例，该 AMI 默认安装了 AWS CLI；AWS CLI 用于初始化和启动 CloudFormation。从 EC2 控制台获取 EC2 实例的公网 IP 地址。通过 SSH 登录 EC2 实例：

```
ssh -i "docker.pem" ec2-user@184.73.19.214
```

随后会显示 Amazon Linux AMI 的命令提示符。

由于我们将启动一个 Kubernetes 集群的 AWS CloudFormation，因此 CloudFormation 堆栈名称必须是尚未使用过的。如果 CloudFormation 堆栈名称已被使用，则会生成类似于以下（图 4-3）的错误信息。

![A436976_1_En_4_Fig3_HTML.jpg](img/A436976_1_En_4_Fig3_HTML.jpg)

图 4-3. “堆栈已存在”错误

要查明 CloudFormation 堆栈名称是否可用，请点击服务 ➤ CloudFormation，如图 4-4 所示。

![A436976_1_En_4_Fig4_HTML.jpg](img/A436976_1_En_4_Fig4_HTML.jpg)

图 4-4. 选择服务 ➤ CloudFormation

堆栈列表如图 4-5 所示。与列表中已存在的名称相同的堆栈名称不能用于创建新堆栈。

![A436976_1_En_4_Fig5_HTML.jpg](img/A436976_1_En_4_Fig5_HTML.jpg)

图 4-5. 列出 CloudFormation 堆栈

## 初始化 CloudFormation

第 2 章详细讨论了初始化 `CloudFormation` 堆栈的过程。创建 AWS `CloudFormation` 的步骤如下：

1. 安装 `kube-aws`（Amazon Linux 实例只需安装一次）。

2. 设置集群参数，例如创建 EC2 密钥对（`kubernetes-coreos`）、KMS 密钥和外部 DNS 名称（`oramagsearch.com`）。

3. 为集群 `CloudFormation` 创建资产目录。

4. 初始化集群 `CloudFormation`。

5. 渲染资产目录的内容。

创建 EC2 密钥对的典型命令如下：

```
aws ec2 create-key-pair --key-name kubernetes-coreos --query 'KeyMaterial' --output text > kubernetes-coreos.pem
chmod 400 kubernetes-coreos.pem
```

创建 KMS 密钥的命令如下：

```
aws kms --region=us-east-1 create-key --description="kube-aws assets"
```

复制 `KeyMetadata.Arn` 字符串并使用它来初始化 `CloudFormation` 堆栈；例如，一个名为 `kubernetes-coreos-cluster`、资产目录为 `kube-coreos-cluster` 的集群初始化命令如下：

```
mkdir kube-coreos-cluster
cd kube-coreos-cluster
kube-aws init --cluster-name=kubernetes-coreos-cluster --external-dns-name=ORAMAGSEARCH.COM --region=us-east-1 --availability-zone=us-east-1c --key-name=kubernetes-coreos --kms-key-arn="arn:aws:kms:us-east-1:xxxxxxxxxx:key/xxxxxxxxxxxxxxxxxxx"
```

渲染资产目录内容的命令如下：

```
kube-aws render
```

## 为多可用区配置 `cluster.yaml`

默认情况下，CloudFormation 启动时会使用单可用区。接下来，我们将定制 `CloudFormation` 以配置多可用区。使用 `vi` 编辑器打开 `cluster.yaml` 文件：

```
sudo vi cluster.yaml
```

预配置 CloudFormation 的区域设置为 `us-east-1`，这与 `kube-aws init` 命令中的指定一致。`availabilityZone` 也设置为 `us-east-1c`，同样与 `kube-aws init` 命令中的指定一致。对于多可用区，请注释掉 `availabilityZone`。默认情况下，指定工作节点数量的 `workerCount` 设置为 1。要演示多可用区集群，工作节点数量必须至少设置为要配置的可用区数量。将 `workerCount` 设置为 6，如图 4-6 所示。

![A436976_1_En_4_Fig6_HTML.jpg](img/A436976_1_En_4_Fig6_HTML.jpg)

图 4-6. 将 `workerCount` 设置为 6

`Cluster.yaml` 默认配置为单可用区，`instanceCIDR` 设置项用于指定 Kubernetes 子网的 CIDR。对于多可用区，必须注释掉 `instanceCIDR`，因为我们需要在 `cluster.yaml` 中配置多个子网。在设置子网时，需要指定 Kubernetes 子网及其 CIDR 和可用区。高可用性的目标是单个可用区的故障不会导致服务中断。为了实现可用区的高可用性，至少需指定两个子网。每个子网通过 `availabilityZone` 和 `instanceCIDR` 设置项来指定。所指定的可用区必须可用于创建子网。如果某个可用区不可用，则在启动 CloudFormation 时会产生如图 4-7 所示的错误。

![A436976_1_En_4_Fig7_HTML.jpg](img/A436976_1_En_4_Fig7_HTML.jpg)

图 4-7. 因可用区无效而无法创建子网时的错误消息

运行以下命令查找可用区：

```
ec2-availability-zones –aws-access-key  --aws-secret-key
```

可用区列表如图 4-8 所示。如图所示，`us-east-1`区域的可用区包括`us-east-1a`、`us-east-1b`、`us-east-1c`、`us-east-1d`和`us-east-1e`。

![A436976_1_En_4_Fig8_HTML.jpg](img/A436976_1_En_4_Fig8_HTML.jpg)

图 4-8. 列出可用区

`instanceCIDR`数据块指定了要使用的 IP 地址范围。数据块大小必须在/16 和 /28 网络掩码之间。为三个不同的可用区指定三个子网：

```
subnets:
-
availabilityZone: us-east-1b
instanceCIDR: "10.0.0.0/24"
-
availabilityZone: us-east-1c
instanceCIDR: "10.0.0.0/24"
-
availabilityZone: us-east-1d
instanceCIDR: "10.0.0.0/24"
```

另一个需要注释掉的设置项是`controllerIP`。`controllerIP`设置项用于指定 Kubernetes 子网中的控制器。当存在两个或更多子网时，控制器被放置于第一个子网中，并且`controllerIP`必须包含在该第一个子网的`instanceCIDR`内。如果配置的子网中没有`instanceCIDR`包含`controllerIP`，且`controllerIP`未被注释掉，则会生成如图 4-9 所示的错误。

![A436976_1_En_4_Fig9_HTML.jpg](img/A436976_1_En_4_Fig9_HTML.jpg)

图 4-9. 配置的子网中没有任何`instanceCIDR`包含`controllerIP`时的错误消息

`subnets`的格式必须如图 4-10 所示。

![A436976_1_En_4_Fig10_HTML.jpg](img/A436976_1_En_4_Fig10_HTML.jpg)

图 4-10. 列出格式化后的子网

### 启动 CloudFormation

修改`cluster.yaml`后，必须验证 CloudFormation 堆栈。使用以下命令验证`CloudFormation`堆栈：

```
kube-aws validate
```

启动 CloudFormation 堆栈：

```
kube-aws up
```

将创建 AWS 资源，例如 EC2 实例、扩展组和启动配置，并启动 CloudFormation，如图 4-11 所示。

![A436976_1_En_4_Fig11_HTML.jpg](img/A436976_1_En_4_Fig11_HTML.jpg)

图 4-11. 启动 CloudFormation

可以通过以下命令查看 CloudFormation 的状态：

```
kube-aws status
```

控制器的 IP 地址会被列出，如图 4-12 所示。

![A436976_1_En_4_Fig12_HTML.jpg](img/A436976_1_En_4_Fig12_HTML.jpg)

图 4-12. 查找`CloudFormation`的状态

由 CloudFormation 堆栈启动的 EC2 实例如图 4-13 所示。如“可用区”列所示，在`us-east-1b`、`us-east-1c`和`us-east-1d`各启动了两个实例。单个控制器在`us-east-1b`可用区中运行。

![A436976_1_En_4_Fig13_HTML.jpg](img/A436976_1_En_4_Fig13_HTML.jpg)

图 4-13. 列出格式化后的子网

### 配置外部 DNS

在域名注册商处，将`nosqlsearch.com`域名的公共 DNS 名称配置为控制器实例的公共 IP 地址。为控制器实例的公共 IP 添加一条 A 记录，如图 4-14 所示。

![A436976_1_En_4_Fig14_HTML.jpg](img/A436976_1_En_4_Fig14_HTML.jpg)

图 4-14. 列出格式化后的子网

### 运行 Kubernetes 应用

接下来，我们将测试 Kubernetes 集群，以确认应用中的 Pod 确实被分配到了不同可用区的节点上。连接到控制器实例：

```
ssh -i "kubernetes-coreos.pem" core@52.202.134.20
```

登录到控制器实例，如图 4-15 所示。

![A436976_1_En_4_Fig15_HTML.jpg](img/A436976_1_En_4_Fig15_HTML.jpg)

图 4-15. SSH 登录到 CoreOS 控制器实例

安装`kubectl`二进制文件并设置权限：

```
sudo wget https://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/linux/amd64/./kubectl
sudo chmod +x ./kubectl
```

Kubectl 二进制文件安装完成。将`kubectl`二进制文件移动到`/usr/local/bin/`目录中，该目录在系统路径中：

```
sudo mv ./kubectl /usr/local/bin/
```

列出集群中的节点：

```
./kubectl get nodes
```

单个主节点和六个工作节点被列出，如图 4-16 所示。

![A436976_1_En_4_Fig16_HTML.jpg](img/A436976_1_En_4_Fig16_HTML.jpg)

图 4-16. 列出 Kubernetes 集群中的节点

运行`nginx` Docker 镜像以创建六个 Pod 副本：

```
kubectl run nginx --image=nginx --replicas=6 --port=80
```

随后，列出 Pod：

```
kubectl get pods –o wide
```

`nginx`部署被创建，Pod 被列出。最初，Pod 可能显示为未就绪状态，如图 4-17 中 READY 列的值为 0/1 以及 STATUS 列的值为 ContainerCreating 所示。

![A436976_1_En_4_Fig17_HTML.jpg](img/A436976_1_En_4_Fig17_HTML.jpg)

图 4-17. 运行 Kubernetes `nginx` 应用

再等待几秒（最多一分钟）后，重新运行`kubectl get pods –o wide`命令，所有 Pod 应处于运行并就绪状态，如图 4-18 所示。如 NODE 列所示，六个 Pod 中的每一个都运行在不同的节点上，这意味着 Pod 分散在集群的不同可用区中。单个可用区的故障不会影响部署的可用性。

![A436976_1_En_4_Fig18_HTML.jpg](img/A436976_1_En_4_Fig18_HTML.jpg)

图 4-18. 所有 Pod 运行并就绪

### 在 AWS 上使用多个可用区

如果要以多可用区能力启动 Kubernetes 集群，则必须将 `MULTIZONE` 参数设置为 `true`。将 `MULTIZONE` 设置为 `true` 并不会自动启动运行于多个可用区的节点；它仅增加了管理多可用区集群的能力。如果要在多个可用区运行集群节点，则必须使用与第一个可用区节点集相同的主控制器，在多个独立可用区启动多个节点集。当在一个感知可用区的集群中启动节点集时，节点会被打上标签，标明其运行的可用区。

首先，通过设置 `MULTIZONE=true`，使用 AWS Kubernetes 提供商启动一个感知多可用区的集群。将 `KUBE_AWS_ZONE` 设置为 `true` 会在指定可用区创建主控制器节点和所有 minion 节点。`NUM_NODES` 值设置要创建的节点数量。运行以下命令在 `us-east-1c` 可用区启动一个包含三个节点的集群：

```
curl -sS https://get.k8s.io | MULTIZONE=true KUBERNETES_PROVIDER=aws KUBE_AWS_ZONE=us-east-1c NUM_NODES=3 bash
```

Kubernetes 二进制文件会通过 `MULTIZONE` 命令下载，如图 4-19 所示。

![A436976_1_En_4_Fig19_HTML.jpg](img/A436976_1_En_4_Fig19_HTML.jpg)

图 4-19. 启动一个感知多可用区的集群

# 多可用区 Kubernetes 集群

一个多可用区 Kubernetes 集群已启动，如图 4-20 所示。该集群的不同之处在于它能够感知多个可用区。

![A436976_1_En_4_Fig20_HTML.jpg](img/A436976_1_En_4_Fig20_HTML.jpg)

图 4-20. 启动一个感知多可用区的集群

使用 `kubectl get nodes` 列出节点，如图 4-21 所示。

![A436976_1_En_4_Fig21_HTML.jpg](img/A436976_1_En_4_Fig21_HTML.jpg)

图 4-21. 列出节点

接下来，列出节点并包含要显示的标签，如图 4-22 所示。

![A436976_1_En_4_Fig22_HTML.jpg](img/A436976_1_En_4_Fig22_HTML.jpg)

图 4-22. 列出包含标签的节点

```
kubectl get nodes --show-labels
```

标签包括用于区域的 `failure-domain.beta.kubernetes.io/region` 和用于可用区的 `failure-domain.beta.kubernetes.io/zone`。

如图 4-23 的 EC2 控制台所示，所有节点都在同一个可用区 `us-east-1c` 中运行。即使 `MULTIZONE` 设置为 `true`，为什么仍然在同一个可用区？因为该设置使集群感知多可用区，而不是一开始就处于多可用区状态。我们将在后续讨论如何使用相同的主控制器在其他可用区添加节点集。

![A436976_1_En_4_Fig23_HTML.jpg](img/A436976_1_En_4_Fig23_HTML.jpg)

图 4-23. 所有节点都在同一个可用区 `us-east-1c` 中

## 在另一个可用区启动节点集

接下来，在与第一个节点集不同的可用区启动另一个节点集，但要使用与第一个节点集相同的主控制器。从 EC2 控制台获取主实例的内网 IP。运行以下命令，其中 `MASTER_INTERNAL_IP` 指定主控制器的内网 IP，`KUBE_SUBNET_CIDR` 指定子网 CIDR。`KUBE_USE_EXISTING_MASTER` 设置为 `true`，表示使用现有的主控制器。`KUBE_AWS_ZONE` 设置为另一个不同的可用区 `us-east-1b`。

```
KUBE_USE_EXISTING_MASTER=true MULTIZONE=true KUBERNETES_PROVIDER=aws KUBE_AWS_ZONE=us-east-1b NUM_NODES=3 KUBE_SUBNET_CIDR=172.20.1.0/24 MASTER_INTERNAL_IP=172.20.0.9 kubernetes/cluster/kube-up.sh
```

另一个位于不同可用区 `us-east-1b` 的节点集已启动，如图 4-24 的命令输出所示。

![A436976_1_En_4_Fig24_HTML.jpg](img/A436976_1_En_4_Fig24_HTML.jpg)

图 4-24. 在另一个可用区 `us-east-1b` 启动 Kubernetes 节点集群

如图 4-25 的输出所示，主 IP 相同，但子网 CIDR 不同。

![A436976_1_En_4_Fig25_HTML.jpg](img/A436976_1_En_4_Fig25_HTML.jpg)

图 4-25. 相同的主 IP，但子网 CIDR 不同

EC2 控制台列出了位于另一个可用区 `us-east-1b` 的另一组节点，如图 4-26 所示。该集群在 `us-east-1c` 可用区只有一个主节点，但在不同的可用区 `us-east-1b` 和 `us-east-1c` 都拥有工作节点。

![A436976_1_En_4_Fig26_HTML.jpg](img/A436976_1_En_4_Fig26_HTML.jpg)

图 4-26. 相同的主节点 IP，但不同的子网 CIDR

列出节点会显示六个节点，如图 4-27 所示。

![A436976_1_En_4_Fig27_HTML.jpg](img/A436976_1_En_4_Fig27_HTML.jpg)

图 4-27. 列出两个不同可用区中的节点

列出包含标签的节点会显示六个节点，其中三个在 `us-east-1c` 可用区，三个在 `us-east-1b` 可用区，如图 4-28 所示。

![A436976_1_En_4_Fig28_HTML.jpg](img/A436976_1_En_4_Fig28_HTML.jpg)

图 4-28. 列出两个可用区中包含标签的节点

## 在第三个可用区启动节点集

使用相同的主节点在 `us-east-1d` 可用区启动另一组节点。为 `us-east-1d` 可用区指定一个不同的子网 CIDR。

```
KUBE_USE_EXISTING_MASTER=true MULTIZONE=true KUBERNETES_PROVIDER=aws KUBE_AWS_ZONE=us-east-1d NUM_NODES=3 KUBE_SUBNET_CIDR=172.20.2.0/24 MASTER_INTERNAL_IP=172.20.0.9 kubernetes/cluster/kube-up.sh
```

在 `us-east-1d` 可用区启动了一个节点组，如图 4-29 所示。

![A436976_1_En_4_Fig29_HTML.jpg](img/A436976_1_En_4_Fig29_HTML.jpg)

图 4-29. 在 `us-east-1d` 可用区启动一个集群

如图 4-30 中的集群输出所示，主节点 IP 相同，但子网 CIDR 不同。

![A436976_1_En_4_Fig30_HTML.jpg](img/A436976_1_En_4_Fig30_HTML.jpg)

图 4-30. 相同的主节点 IP，但不同的子网 CIDR

EC2 控制台列出了三个工作节点组，分别位于 `us-east-1b`、`us-east-1c` 和 `us-east-1d` 可用区，如图 4-31 所示。单个主节点位于 `us-east-1c` 可用区。

![A436976_1_En_4_Fig31_HTML.jpg](img/A436976_1_En_4_Fig31_HTML.jpg)

图 4-31. 列出三个可用区中的节点

列出节点会显示 9 个节点。在节点组启动期间，某些节点最初可能处于 `NotReady` 状态，如图 4-32 所示。

![A436976_1_En_4_Fig32_HTML.jpg](img/A436976_1_En_4_Fig32_HTML.jpg)

图 4-32. 列出 Kubernetes 节点

包含标签会列出位于三个不同可用区中的节点，如图 4-33 所示。

![A436976_1_En_4_Fig33_HTML.jpg](img/A436976_1_En_4_Fig33_HTML.jpg)

图 4-33. 列出包含标签的节点

## 持久卷与可用区

持久卷 (PV) 是集群中已配置的网络存储，而持久卷声明 (PVC) 是用户对存储的请求。PVC 消耗 PV 资源，就像 Pod 消耗节点资源一样。接下来，我们将创建一个持久卷声明，然后在 Pod 规范中声明该卷。此应用的目标是演示持久卷无法跨可用区挂载。持久卷会标记其创建的可用区，而使用该持久卷的 Pod 会被分配到与持久卷相同的可用区。首先，为持久卷声明创建一个 JSON 规范文件 `claim.yaml`：

```
sudo vi claim1.json
```

将以下源代码复制到 `claim.json` 中：

```
{
"kind": "PersistentVolumeClaim",
"apiVersion": "v1",
"metadata": {
"name": "claim1",
"annotations": {
"volume.alpha.kubernetes.io/storage-class": "foo"
}
},
"spec": {
"accessModes": [
"ReadWriteOnce"
],
"resources": {
"requests": {
"storage": "3Gi"
}
}
}
}
```

生成的 `claim1.json` 如图 4-34 中的 `vi` 编辑器所示。

![A436976_1_En_4_Fig34_HTML.jpg](img/A436976_1_En_4_Fig34_HTML.jpg)

图 4-34. 持久卷声明 `claim1.json`

使用 `kubectl create` 命令创建一个 PVC：

```
kubectl create -f claim1.json
```

列出包含标签的持久卷：

```
kubectl get pv --show-labels
```

持久卷被列为已被持久卷声明所消耗：

```
kubectl get pvc
```

如命令输出所示，已创建一个`persistentvolumeclaim`。持久卷被列为位于`us-east-1b`可用区，如图 4-35 所示。

![A436976_1_En_4_Fig35_HTML.jpg](img/A436976_1_En_4_Fig35_HTML.jpg)

图 4-35.

持久卷声明`claim1.json`

接下来，定义一个使用该 PVC 的 Pod 规范。

```
sudo vi pod.yaml
```

将以下代码复制到`pod.yaml`中：

```
apiVersion: v1
kind: Pod
metadata:
name: nginx
spec:
containers:
-
image: nginx
name: nginx
volumeMounts:
-
mountPath: /var/www/html
name: pv
volumes:
-
name: pv
persistentVolumeClaim:
claimName: claim1
```

生成的`pod.yaml`如图 4-36 中的`vi`编辑器所示。

![A436976_1_En_4_Fig36_HTML.jpg](img/A436976_1_En_4_Fig36_HTML.jpg)

图 4-36.

在 Pod 中使用持久卷声明`claim1.json`

从`pod.yaml`创建一个 Pod：

```
./kubectl create -f pod.yaml
```

一个 Pod 已创建。接下来，列出集群中的所有 Pod：

```
kubectl get pods -o wide
```

Pod 运行的节点会被列出，如图 4-37 所示。

![A436976_1_En_4_Fig37_HTML.jpg](img/A436976_1_En_4_Fig37_HTML.jpg)

图 4-37.

创建一个 Pod 并列出其节点

或者，按如下方式获取节点 IP：

```
kubectl describe deployment nginx | grep Node
```

节点 IP 会输出，如图 4-38 所示。

![A436976_1_En_4_Fig38_HTML.jpg](img/A436976_1_En_4_Fig38_HTML.jpg)

图 4-38.

持久卷声明`claim1.json`

接下来，列出节点标签：

```
kubectl get node --show-labels
```

该节点正在`us-east-1b`可用区运行，这与持久卷所在的可用区相同，如图 4-39 所示。

![A436976_1_En_4_Fig39_HTML.jpg](img/A436976_1_En_4_Fig39_HTML.jpg)

图 4-39.

节点被调度在与持久卷相同的可用区

### 总结

在本章中，我们通过 CoreOS 上的多可用区创建了一个 Kubernetes 集群。多可用区集群是一个高可用集群。通过在`cluster.yaml`的`subnets`部分为其 CIDR 和可用区指定多个 Kubernetes 子网，即可配置多可用区集群。我们还讨论了如何通过在`curl -sS` [`https://get.k8s.io`](https://get.k8s.io) 命令中将`MULTIZONE`参数设置为`true`，从而在 AWS 云提供商上创建多可用区集群。在下一章中，我们将讨论如何使用 Tectonic 控制台。