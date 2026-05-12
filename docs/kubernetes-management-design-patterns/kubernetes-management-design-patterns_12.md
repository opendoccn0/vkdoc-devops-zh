# 使用存储卷

Kubernetes Pod 始终与数据相关联，数据可以集成到 Docker 镜像中的 Docker 容器内，也可以与 Docker 容器解耦。

### 问题

如果数据（磁盘文件）集成到 Docker 容器内，可能会产生以下问题：

-   数据不具有持久性。当 Docker 容器重启（可能因容器崩溃导致）时，数据会被删除。
-   数据是容器特定的，因此无法与其他容器共享。

### 解决方案

模块化设计的原则之一是单一职责原则（SRP）。Kubernetes 存储卷通过将数据与容器解耦来实现 SRP。存储卷只是一个目录，在某些介质上可能包含数据，也可能不包含，不同存储卷类型的介质不同。存储卷在 Pod 的规范中指定，并在 Pod 内的不同容器之间共享。尽管存储卷可以挂载到不同容器的相同（或不同）文件/目录路径，但必须在 Pod 规范中的每个容器中独立挂载该存储卷。Pod 中的容器可以访问从其 Docker 镜像继承的文件系统，以及 Kubernetes 存储卷的文件系统。Docker 镜像的文件系统仍然位于文件系统层次结构的根目录下，而存储卷只能挂载到根文件系统内的某个目录路径上。由于存储卷提供了访问 Pod 外部数据的途径，挂载在不同 Pod 中的存储卷能够共享来自宿主机或其他外部存储（如 `AWS EBS` 或 GitHub 仓库）的相同数据。有两种类型的存储卷抽象或插件可用：`Volume` 和 `PersistentVolume`。`Volume` 与 Pod 耦合，而 `PersistentVolume` 则在网络集群上预配置，与 Pod 无关。图 6-1 展示了在 Pod 中使用 Amazon EBS 卷的示例。

![A436976_1_En_6_Fig1_HTML.gif](img/A436976_1_En_6_Fig1_HTML.gif)

图 6-1. 在 Pod 中使用存储卷

### 概述

Kubernetes 存储卷是与 Pod 关联的存储单元。一个存储卷可以被 Pod 副本共享，也可以专用于单个 Pod。针对不同类型的存储，支持多种类型的存储卷，例如 AWS 卷、GitHub 仓库或宿主机上的目录等。不同类型的存储卷在表 6-1 中进行了描述。

表 6-1. 存储卷类型

| 存储卷类型 | 描述 |
| --- | --- |
| `emptyDir` | 一种按 Pod 分配的卷，初始为空，由 Pod 内的容器共享。每个容器可以将该卷挂载到相同或不同的路径。默认情况下，该卷存储在支持机器的介质上，可能是 SSD 或网络存储。或者，也可以将介质设置为内存。当 Pod 被删除时，该卷也会被删除，这意味着该卷不具有持久性。 |
| `hostPath` | 将宿主机节点文件系统中的文件或目录挂载到 Pod 中。仅 root 用户可写，即使 Pod 被删除，卷数据也会持久存在。Pod 中的所有容器都可以访问该卷。仅设计用于单节点测试，在多节点集群中不受支持。 |
| `gcePersistentDisk` | 将 Google Compute Engine 持久性磁盘挂载到 Pod 中。如果 Pod 被删除，GCE PD 的内容不会被删除，卷会被卸载。仅支持在同一个 GCE 项目中的 GCE VM 类型节点上使用。 |
| `awsElasticBlockStore` | 将 AWS EBS 卷挂载到 Pod 中。该卷是持久性的，因为当 Pod 被删除时，其内容不会被删除；卷会被卸载。运行 Pod 的节点必须是与 EBS 卷位于同一区域和可用区的 Amazon EC2 实例。一个实例可以挂载一个 EBS 卷。 |
| `nfs` | 一种持久性卷；将网络文件系统挂载到 Pod 中。 |
| `flocker` | 将 Flocker 数据集挂载到 Pod 中。Flocker 是一个开源的集群化容器数据卷管理器。 |
| `gitRepo` | 将一个 Git 仓库克隆到一个空目录中。 |
| `persistentVolumeClaim` | 将 `PersistentVolume` 挂载到 Pod 中。 |
| `azureFileVolume` | 将 Microsoft Azure 文件卷挂载到 Pod 中。 |

本章将讨论以下主题：

-   设置环境
-   创建 AWS 卷
-   使用 `awsElasticBlockStore` 卷
-   创建 Git 仓库
-   使用 `gitRepo` 卷

### 设置环境

我们将在 CoreOS 上为 Kubernetes 集群创建一个 AWS CloudFormation。首先，从 Amazon Linux AMI 创建一个单 EC2 实例。

使用公有 IP 地址 SSH 登录到 EC2 实例：

```
ssh -i "docker.pem" ec2-user@54.173.38.246
```

启动一个包含单个控制器和三个工作节点的 CloudFormation，如图 6-2 所示。

![A436976_1_En_6_Fig2_HTML.jpg](img/A436976_1_En_6_Fig2_HTML.jpg)

图 6-2. CloudFormation EC2 实例

获取 Kubernetes 集群控制器的公有 IP，并为该 IP 添加一条 A 记录到创建 CloudFormation 所用的公有 DNS，如图 6-3 所示。

![A436976_1_En_6_Fig3_HTML.jpg](img/A436976_1_En_6_Fig3_HTML.jpg)

图 6-3. 为域名添加 A 记录

使用公有 IP SSH 登录到控制器实例：

```
ssh -i "kubernetes-coreos.pem" core@52.1.116.171
```

安装 `kubectl` 二进制文件并列出集群中的节点：

```
./kubectl get nodes
```

单个控制器节点和三个工作节点被列出，如图 6-4 所示。

![A436976_1_En_6_Fig4_HTML.jpg](img/A436976_1_En_6_Fig4_HTML.jpg)

图 6-4. 列出正在运行的节点

### 创建 AWS 卷

`awsElasticBlockStore` 卷将 AWS EBS 卷挂载到 Pod 中。在本节中，我们将创建一个 AWS EBS 卷。在 EC2 控制台中点击“创建卷”，如图 6-5 所示。

![A436976_1_En_6_Fig5_HTML.jpg](img/A436976_1_En_6_Fig5_HTML.jpg)

图 6-5. 首先点击“创建卷”

EBS 卷必须在 Pod 将要挂载 EBS 卷的 EC2 实例所在的相同可用区中创建。从 EC2 控制台获取可用区，这里是 `us-east-1c`，如图 6-6 所示。

![A436976_1_En_6_Fig6_HTML.jpg](img/A436976_1_En_6_Fig6_HTML.jpg)

图 6-6. 获取可用区

在“创建卷”对话框中，将卷类型设置为通用型 SSD（GP2），大小设置为 100 GiB。将可用区设置为 `us-east-1c`，然后点击“创建”，如图 6-7 所示。

![A436976_1_En_6_Fig7_HTML.jpg](img/A436976_1_En_6_Fig7_HTML.jpg)

图 6-7. 创建卷

将创建一个 AWS EBS 卷。创建 EBS 卷的另一种方法是使用 `aws ec2 create-volume` 命令，如下所示。使用 `--availability-zone` 命令参数将可用区指定为 `us-east-1c`，与运行 Pod 的 EC2 实例的可用区相同。

```
aws ec2 create-volume --availability-zone us-east-1c --size 10 --volume-type gp2
```

将创建一个 AWS EBS 卷，如图 6-8 所示。

![A436976_1_En_6_Fig8_HTML.jpg](img/A436976_1_En_6_Fig8_HTML.jpg)

图 6-8. 在命令行上创建卷



### 使用 `awsElasticBlockStore` 卷

接下来，我们将在 `ReplicationController` 规范文件中使用 EBS 卷。创建一个名为 `pod-aws.yaml` 的文件：

```
sudo vi pod-aws.yaml
```

使用 `volumes` 键指定 `awsElasticBlockStore` 卷，其中 `volumeID` 的格式设置为 `aws://zone/volumeid`。从 EC2 控制台获取 `volumeID`，如图 6-9 所示。

![A436976_1_En_6_Fig9_HTML.jpg](img/A436976_1_En_6_Fig9_HTML.jpg)

图 6-9. 获取 `volumeID`

将 `fsType` 指定为 `ext4`，卷名称指定为 `aws-volume`：

```
volumes:
-
awsElasticBlockStore:
fsType: ext4
volumeID: "aws://us-east-1c/vol-62a59dc8"
name: aws-volume
```

上述卷定义通过 `volumeMounts` 键进行挂载。`pod-aws.yaml` 文件内容如下：

```
apiVersion: v1
kind: ReplicationController
metadata:
labels:
app: nginx
name: nginx-rc
spec:
replicas: 1
template:
metadata:
labels:
app: nginx
spec:
containers:
-
image: nginx
name: nginx
volumeMounts:
-
mountPath: /aws-ebs
name: aws-volume
volumes:
-
awsElasticBlockStore:
fsType: ext4
volumeID: "aws://us-east-1c/vol-62a59dc8"
name: aws-volume
```

使用 `:wq` 保存 `pod-aws.yaml` 文件，如图 6-10 所示。

![A436976_1_En_6_Fig10_HTML.jpg](img/A436976_1_En_6_Fig10_HTML.jpg)

图 6-10. `pod-aws.yaml` 文件

使用 `kubectl create` 命令创建一个复制控制器：

```
./kubectl create -f pod-aws.yaml
```

列出部署、复制控制器和 Pod：

```
./kubectl get deployments
./kubectl get rc
./kubectl get pods
```

一个复制控制器被创建。Pod 最初可能会被列为未就绪状态，如图 6-11 所示。

![A436976_1_En_6_Fig11_HTML.jpg](img/A436976_1_En_6_Fig11_HTML.jpg)

图 6-11. Pod 已创建但尚未运行和就绪

使用 Pod 的名称，通过以下命令描述该 Pod：

```
kubectl describe pod nginx-rc-a3mih
```

将列出 Pod 的描述信息。`AWSElasticBlockStore` 卷也应被列出，如图 6-12 所示。

![A436976_1_En_6_Fig12_HTML.jpg](img/A436976_1_En_6_Fig12_HTML.jpg)

图 6-12. 卷描述

稍等片刻（最多一分钟）后再次列出 Pod，Pod 应该处于运行并就绪状态，如图 6-13 所示。

![A436976_1_En_6_Fig13_HTML.jpg](img/A436976_1_En_6_Fig13_HTML.jpg)

图 6-13. Pod 运行并就绪

使用 `kubectl exec` 命令，启动一个交互式 bash shell。使用 `ls -l` 列出文件和目录，应该可以看到 `aws-ebs` 目录；它是该卷的挂载路径，如图 6-14 所示。

![A436976_1_En_6_Fig14_HTML.jpg](img/A436976_1_En_6_Fig14_HTML.jpg)

图 6-14. 启动交互式 shell 并列出文件

切换目录（`cd`）到 `/aws-ebs` 目录并列出其内容。会列出一个默认创建的文件，如图 6-15 所示。

![A436976_1_En_6_Fig15_HTML.jpg](img/A436976_1_En_6_Fig15_HTML.jpg)

图 6-15. 列出 `/aws-ebs` 目录中的默认文件

### 创建 Git 仓库

对于 `gitRepo` 类型的卷，如果仓库不存在，我们需要创建一个 Git 仓库。创建一个 GitHub 账户并点击“新建仓库”（New Repository），如图 6-16 所示。

![A436976_1_En_6_Fig16_HTML.jpg](img/A436976_1_En_6_Fig16_HTML.jpg)

图 6-16. 选择“新建仓库”选项

在“创建一个新仓库”（Create a New Repository）窗口中，指定一个仓库名称，选择“公共仓库”（Public repository）选项，选择“使用 README 初始化此仓库”（Initialize This Repository with a README），然后点击“创建仓库”（Create Repository），如图 6-17 所示。

![A436976_1_En_6_Fig17_HTML.jpg](img/A436976_1_En_6_Fig17_HTML.jpg)

图 6-17. 创建仓库

一个新仓库被创建，如图 6-18 所示。

![A436976_1_En_6_Fig18_HTML.jpg](img/A436976_1_En_6_Fig18_HTML.jpg)

图 6-18. 仓库 `kubernetes-volume`

可选地，向仓库中添加一些文件（例如 `pod.yaml`），如图 6-19 所示。

![A436976_1_En_6_Fig19_HTML.jpg](img/A436976_1_En_6_Fig19_HTML.jpg)

图 6-19. 向仓库添加文件

`kubernetes-volume` 仓库应列在用户账户中，如图 6-20 所示。

![A436976_1_En_6_Fig20_HTML.jpg](img/A436976_1_En_6_Fig20_HTML.jpg)

图 6-20. 列出 `kubernetes-volume` 仓库

获取 Git 仓库的 HTTPS 网址，如图 6-21 所示。我们将使用此网址在 Pod 规范文件中定义卷。

![A436976_1_En_6_Fig21_HTML.jpg](img/A436976_1_En_6_Fig21_HTML.jpg)

图 6-21. 获取仓库的网址

我们还需要提交的修订版本号，可以从 GitHub 仓库获取，如图 6-22 所示。

![A436976_1_En_6_Fig22_HTML.jpg](img/A436976_1_En_6_Fig22_HTML.jpg)

图 6-22. 获取提交修订版本号

### 使用 `gitRepo` 卷

创建一个 Pod 规范文件 `pod.yaml`，用于使用 `gitRepo` 卷：

```
sudo vi pod.yaml
```

将以下内容复制到 `pod.yaml` 中。以下列表中的仓库和修订版本字符串留空，应替换为用户仓库中获取的值。

```
apiVersion: v1
kind: Pod
metadata:
name: server
spec:
containers:
-
image: nginx
name: nginx
volumeMounts:
-
mountPath: /git-repo
name: git-volume
volumes:
-
gitRepo:
repository: ""
revision: ""
name: git-volume
```

生成的 `pod.yaml` 在 `vi` 编辑器中显示，并已添加仓库和修订版本，如图 6-23 所示；不同用户的仓库和修订版本会不同。

![A436976_1_En_6_Fig23_HTML.jpg](img/A436976_1_En_6_Fig23_HTML.jpg)

图 6-23. `pod.yaml` 文件

使用 `kubectl create` 命令创建 Pod：

```
./kubectl create -f pod.yaml
```

列出复制控制器和 Pod：

```
./kubectl get rc
./kubectl get pods
```

如图 6-24 中上述命令的输出所示，Pod `server` 被创建并启动。最初 Pod 可能被列为未运行状态，但几秒钟后 Pod 应处于运行状态，如图 6-24 中所示。

![A436976_1_En_6_Fig24_HTML.jpg](img/A436976_1_En_6_Fig24_HTML.jpg)

图 6-24. 创建 Pod

描述 Pod：

```
kubectl describe pod server
```

`gitRepo` 卷也应在描述中列出，如图 6-25 所示。

![A436976_1_En_6_Fig25_HTML.jpg](img/A436976_1_En_6_Fig25_HTML.jpg)

图 6-25. 列出卷描述

在 `server` Pod 上启动一个交互式 shell。列出目录和文件，你会看到 `git-repo` 目录路径，`gitRepo` 卷挂载在此路径上，如图 6-26 所示。

![A436976_1_En_6_Fig26_HTML.jpg](img/A436976_1_En_6_Fig26_HTML.jpg)

图 6-26. 启动交互式 shell

切换目录（`cd`）到 `git-repo` 目录。列出目录，会看到 `kubernetes-volume` 目录，如图 6-27 所示。

![A436976_1_En_6_Fig27_HTML.jpg](img/A436976_1_En_6_Fig27_HTML.jpg)

图 6-27. 列出 `kubernetes-volume` 目录

切换目录（`cd`）到 `kubernetes-volume` 目录。列出目录，应该可以看到 Git 仓库中的 `pod.yaml` 文件，如图 6-28 所示。

![A436976_1_En_6_Fig28_HTML.jpg](img/A436976_1_En_6_Fig28_HTML.jpg)

图 6-28. 列出 `kubernetes-volume` 目录中的文件



### 摘要

本章介绍了不同类型的 Kubernetes 卷，然后使用了其中两种卷：`awsElasticBlockStore` 卷和 `gitRepo` 卷。对于 `awsElasticBlockStore`，需要先创建一个 AWS 卷；而对于 `gitRepo` 卷，则需要先创建一个 Git 仓库。在下一章中，我们将讨论如何使用不同类型的服务。

