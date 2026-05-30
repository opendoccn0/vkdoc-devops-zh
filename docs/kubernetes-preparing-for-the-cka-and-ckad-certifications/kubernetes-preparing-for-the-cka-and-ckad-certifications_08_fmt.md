# 排版后的文本

本书基于两项 Kubernetes 认证（应用程序开发人员和管理员）的课程体系，介绍了管理 Kubernetes 集群以及在生产环境中部署应用所需的所有概念和工具。

本书的目标读者是具备微服务开发和部署相关知识的应用程序开发人员或系统管理员。

我们假定您已经了解如何使用 Docker 或 Docker Compose 创建容器镜像并部署容器，并且具备在虚拟机（VM）上安装和管理 Linux 服务器的一些经验。

本书共包含 16 个章节。前三章涵盖全新集群的安装、对其组件的探索以及命令行界面（CLI）的安装。第 4 章至第 13 章介绍了构成部署在 Kubernetes 中的应用的主要基本模块，以及如何使您的应用具备可配置性、可扩展性、弹性以及安全性。

第 14 章至第 15 章涵盖了您应用的**可观测性**（observability）以及集群的维护。最后一章总结了 Kubernetes CLI 及其辅助工具所提供的命令：

-   第 1 章指导您在 Google Cloud Platform 的虚拟机上使用 `kubeadm` 安装一个 Kubernetes 集群。

-   第 2 章探索了上一章中安装的各个组件。

-   第 3 章指导您如何安装 CLI 并将其配置为访问第 1 章中安装的集群。

-   第 4 章解释了 Kubernetes 应用的基本构建单元是什么，如何使用命名空间对它们进行分区，以及如何使用标签和注解对它们进行修饰。

-   第 5 章描述了 Kubernetes 中无处不在的**控制器**（controllers）原理，并详细说明了工作负载控制器的工作原理。

-   第 6 章列举并深入探讨了配置应用程序的各种可能性。

-   第 7 章探讨了手动或自动扩展工作负载的方法。

-   第 8 章解释了如何借助控制器、探针和资源限制来设置您的应用，使其具备自我修复能力。

-   第 9 章探讨了控制集群节点上工作负载调度的不同方式。

-   第 10 章解释了如何通过服务和 `Ingresses` 使工作负载可被访问。

-   第 11 章涵盖了不同的身份认证方法、RBAC 授权模型、安全上下文、网络策略以及如何保护容器镜像的安全。

-   第 12 章介绍了如何使用持久卷使您的应用具备**状态**（stateful）。

-   第 13 章解释了多容器 Pod 的主要设计模式。

-   第 14 章向您展示了日志记录和监控的基本可能性。

-   第 15 章指导您如何升级集群。

-   第 16 章详细介绍了 `kubectl` CLI 可用的命令，并涵盖了用于简化应用部署的 `Helm` 和 `Kustomize` 工具。

-   附录详细介绍了 CKA 和 CKAD 认证的课程体系。

## 第 1 章

**使用 `kubeadm` 创建集群**

在本章中，您将在 Google Cloud 的虚拟机上部署一个 Kubernetes 集群。

### 配置计算资源

您将安装一个单控制平面集群。为此，您需要一台用于控制器的虚拟机以及数台（此处为两台）用于工作节点的虚拟机。

集群中所有机器之间需要完整的网络连接。为此，您将创建一个托管集群的虚拟私有云（VPC），并定义一个子网来获取主机的地址。

从 Google Cloud Console 创建一个新项目 `my-project`；然后，在本地终端登录并设置当前区域、可用区和项目（您也可以使用 Google Cloud Shell 并跳过登录步骤）：

```
$ gcloud auth login
```

```
$ gcloud config set compute/region us-west1
Updated property [compute/region].
```

```
$ gcloud config set compute/zone us-west1-c
Updated property [compute/zone].
```

```
$ gcloud config set project my-project
Updated property [core/project].
```

创建一个专用的虚拟私有云（VPC）：

```
$ gcloud compute networks create kubernetes-cluster --subnet-mode custom
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/networks/kubernetes-cluster].
```

在 `kubernetes-cluster` VPC 中创建一个子网：

```
$ gcloud compute networks subnets create kubernetes \
  --network kubernetes-cluster \
  --range 10.240.0.0/24
Created [https://www.googleapis.com/compute/v1/projects/my-project/regions/us-west1/subnetworks/kubernetes].
```

为内部通信创建防火墙规则：

```
$ gcloud compute firewall-rules create \
  kubernetes-cluster-allow-internal \
  --allow tcp,udp,icmp \
  --network kubernetes-cluster \
  --source-ranges 10.240.0.0/24,10.244.0.0/16
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/firewalls/kubernetes-cluster-allow-internal].
```

为外部通信创建防火墙规则：

```
$ gcloud compute firewall-rules create \
  kubernetes-cluster-allow-external \
  --allow tcp:22,tcp:6443,icmp \
  --network kubernetes-cluster \
  --source-ranges 0.0.0.0/0
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/firewalls/kubernetes-cluster-allow-external].
```

为控制器预留一个公共 IP 地址：

```
$ gcloud compute addresses create kubernetes-controller \
  --region $(gcloud config get-value compute/region)
Created [https://www.googleapis.com/compute/v1/projects/my-project/regions/us-west1/addresses/kubernetes-controller].
```

```
$ PUBLIC_IP=$(gcloud compute addresses describe kubernetes-controller \
  --region $(gcloud config get-value compute/region) \
  --format 'value(address)')
```

为控制器创建一个虚拟机：

```
$ gcloud compute instances create controller \
  --async \
  --boot-disk-size 200GB \
  --can-ip-forward \
  --image-family ubuntu-1804-lts \
  --image-project ubuntu-os-cloud \
  --machine-type n1-standard-1 \
  --private-network-ip 10.240.0.10 \
  --scopes compute-rw,storage-ro,service-management,service-control,logging-write,monitoring \
  --subnet kubernetes \
  --address $PUBLIC_IP
Instance creation in progress for [controller]: [...]
```

为工作节点创建虚拟机：

```
$ for i in 0 1; do \
  gcloud compute instances create worker-${i} \
  --async \
  --boot-disk-size 200GB \
  --can-ip-forward \
  --image-family ubuntu-1804-lts \
  --image-project ubuntu-os-cloud \
  --machine-type n1-standard-1 \
  --private-network-ip 10.240.0.2${i} \
  --scopes compute-rw,storage-ro,service-management,service-control,logging-write,monitoring \
  --subnet kubernetes; \
  done
Instance creation in progress for [worker-0]: [...]
Instance creation in progress for [worker-1]: [...]
```

### 在每个主机上安装 Docker

在控制器和每个工作节点上重复这些步骤。

连接到主机（此处为控制器）：

```
$ gcloud compute ssh controller
```

安装 Docker 服务：

#### 安装允许 apt 使用 HTTPS 仓库的软件包

```
$ sudo apt-get update && sudo apt-get install -y \
  apt-transport-https ca-certificates curl software-properties-common
```

#### 添加 Docker 官方 GPG 密钥

```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

#### 添加 Docker apt 仓库

```
$ sudo add-apt-repository \
  "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) \
  stable"
```

#### 列出 Docker 可用版本

```
$ apt-cache madison docker-ce
```

#### 安装 Docker CE，例如版本 5:19.03.12~3-0

```
$ sudo apt-get update && sudo apt-get install -y \
  docker-ce=5:19.03.12~3-0~ubuntu-bionic \
  docker-ce-cli=5:19.03.12~3-0~ubuntu-bionic
```

```
$ sudo apt-mark hold containerd.io docker-ce docker-ce-cli
```

#### 设置守护进程

```
$ cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF
```

```
$ sudo mkdir -p /etc/systemd/system/docker.service.d
```

#### 重启 Docker

```
$ sudo systemctl daemon-reload
```

```
$ sudo systemctl restart docker
```

```
$ sudo systemctl enable docker
```

### 在主机上安装 kubeadm、kubelet 和 kubectl

为控制节点和每个工作节点重复这些步骤。

连接到主机（此处为控制节点）：

```
$ gcloud compute ssh controller
```

安装 kubelet、kubeadm 和 kubectl：

#### 添加 GPG 密钥

```
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```

#### 添加 Kubernetes apt 仓库

```
$ cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
```

#### 获取 Kubernetes apt 仓库数据

```
$ sudo apt-get update
```

#### 列出 kubeadm 可用版本

```
$ apt-cache madison kubeadm
```

#### 安装所选版本（此处为 1.18.6-00）

```
$ sudo apt-get install -y kubelet=1.18.6-00 kubeadm=1.18.6-00 kubectl=1.18.6-00
```

```
$ sudo apt-mark hold kubelet kubeadm kubectl
```

### 初始化控制平面节点

仅在控制节点上运行以下步骤。

初始化集群（这可能需要几分钟）：

```
$ gcloud config set compute/zone us-west1-c # 或您选择的区域
Updated property [compute/zone].
```

```
$ KUBERNETES_PUBLIC_ADDRESS=$(gcloud compute instances describe controller \
  --zone $(gcloud config get-value compute/zone) \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
```

```
$ sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --ignore-preflight-errors=NumCPU \
  --apiserver-cert-extra-sans=$KUBERNETES_PUBLIC_ADDRESS
```

初始化完成后，会显示一条信息，其中包含将工作节点加入集群的命令（以 `kubeadm join` 开头的命令）。请复制此命令以供后续使用。

将安装生成的 `kubeconfig` 文件保存到您的主目录。它将赋予您对集群的管理员访问权限：

```
$ mkdir -p $HOME/.kube
```

```
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

```
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

```
$ kubectl get nodes
```

```
NAME           STATUS   ROLES   AGE     VERSION
Controller     NotReady master   1m14s   v1.18.6
```

安装 Calico Pod 网络附加组件：

```
$ kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

等待安装完成。所有 Pod 应处于 Running 状态：

```
$ kubectl get pods -A
```

当所有 Pod 都处于 Running 状态时，主节点应变为 Ready：

```
$ kubectl get nodes
```

```
NAME           STATUS   ROLES   AGE     VERSION
Controller     Ready    master  2m23s   v1.18.6
```

### 加入工作节点

为每个工作节点重复这些步骤。

运行您在控制节点上执行 `kubeadm init` 后保存的命令：

```
$ sudo kubeadm join 10.240.0.10:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

如果您未保存该命令，则需要获取令牌和哈希值。

在控制节点上运行：

```
$ kubeadm token list
```

```
TOKEN    TTL       EXPIRES
```