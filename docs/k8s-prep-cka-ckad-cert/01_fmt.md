# 一、使用 Kubernetes 创建集群

在本章中，您将在 Google Cloud 中的虚拟机上部署一个 Kubernetes 集群。

## 调配计算资源

您将安装一个控制面板集群。为此，您将需要一个用于控制器的虚拟机和几个(这里是两个)用于工作者的虚拟机。

集群中所有机器之间的完全网络连接是必要的。为此，您将创建一个虚拟私有云(VPC)来托管集群，并定义一个子网来获取主机地址。

从 Google Cloud 控制台，创建一个新项目`my-project;`，然后从本地终端登录并设置当前区域、区域和项目(您也可以从 Google Cloud Shell 工作并跳过登录步骤):

```
$ gcloud auth login
[...]
$ gcloud config set compute/region us-west1
Updated property [compute/region].
$ gcloud config set compute/zone us-west1-c
Updated property [compute/zone].
$ gcloud config set project my-project
Updated property [core/project].
```

创建专用虚拟私有云(VPC):

```
$ gcloud compute networks create kubernetes-cluster --subnet-mode custom
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/networks/kubernetes-cluster].
```

在`kubernetes-cluster` VPC 中创建子网:

```
$ gcloud compute networks subnets create kubernetes \
  --network kubernetes-cluster \
  --range 10.240.0.0/24
Created [https://www.googleapis.com/compute/v1/projects/my-project/regions/us-west1/subnetworks/kubernetes].
```

为内部通信创建防火墙规则:

```
$ gcloud compute firewall-rules create \
  kubernetes-cluster-allow-internal \
  --allow tcp,udp,icmp \
  --network kubernetes-cluster \
  --source-ranges 10.240.0.0/24,10.244.0.0/16
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/firewalls/kubernetes-cluster-allow-internal].
```

为外部通信创建防火墙规则:

```
$ gcloud compute firewall-rules create \
  kubernetes-cluster-allow-external \
  --allow tcp:22,tcp:6443,icmp \
  --network kubernetes-cluster \
  --source-ranges 0.0.0.0/0
Created [https://www.googleapis.com/compute/v1/projects/my-project/global/firewalls/kubernetes-cluster-allow-external].
```

为控制器保留一个公共 IP 地址:

```
$ gcloud compute addresses create kubernetes-controller \
  --region $(gcloud config get-value compute/region)
Created [https://www.googleapis.com/compute/v1/projects/my-project/regions/us-west1/addresses/kubernetes-controller].
$ PUBLIC_IP=$(gcloud compute addresses describe kubernetes-controller \
    --region $(gcloud config get-value compute/region) \
    --format 'value(address)')
```

为控制器创建一个虚拟机:

```
$ gcloud compute instances create controller \
    --async \
    --boot-disk-size 200GB \
    --can-ip-forward \
    --image-family ubuntu-1804-lts \
    --image-project ubuntu-os-cloud \
    --machine-type n1-standard-1 \
    --private-network-ip 10.240.0.10 \
    --scopes compute-rw,storage-ro,service-management,service-control, logging-write, monitoring \
    --subnet kubernetes \
    --address $PUBLIC_IP
Instance creation in progress for [controller]: [...]
```

为员工创建虚拟机:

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
    --scopes compute-rw,storage-ro,service-management,service-control,logging-write, monitoring \
    --subnet kubernetes; \
done
Instance creation in progress for [worker-0]: [...]

Instance creation in progress for [worker-1]: [...]
```

## 在主机上安装 Docker

对控制器和每个工人重复这些步骤。

连接到主机(这里是控制器):

```
$ gcloud compute ssh controller
```

安装 Docker 服务:

# Install packages to allow apt to use a repository over HTTPS
```
$ sudo apt-get update && sudo apt-get install -y \
  apt-transport-https ca-certificates curl software-properties-common
```

# Add Docker's official GPG key
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

# Add Docker apt repository
```
$ sudo add-apt-repository \
  "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) \
  stable"
```

# List available versions of Docker
```
$ apt-cache madison docker-ce
```

# Install Docker CE, for example version 5:19.03.12~3-0
```
$ sudo apt-get update && sudo apt-get install -y \
  docker-ce=5:19.03.12~3-0~ubuntu-bionic \
  docker-ce-cli=5:19.03.12~3-0~ubuntu-bionic
```

```
$ sudo apt-mark hold containerd.io docker-ce docker-ce-cli
```

# Setup daemon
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

# Restart docker
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
$ sudo systemctl enable docker
```

## 在主机上安装 kubeadm、kubelet 和 kubectl

对控制器和每个工人重复这些步骤。

连接到主机(这里是控制器):

```
$ gcloud compute ssh controller
```

安装`kubelet`、`kubeadm`和`kubectl`:

# Add GPG key
```
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```

# Add Kubernetes apt repository
```
$ cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
```

# Get Kubernetes apt repository data
```
$ sudo apt-get update
```

# List available versions of kubeadm
```
$ apt-cache madison kubeadm
```

# Install selected version (here 1.18.6-00)
```
$ sudo apt-get install -y kubelet=1.18.6-00 kubeadm=1.18.6-00 kubectl=1.18.6-00
$ sudo apt-mark hold kubelet kubeadm kubectl
```

## 初始化控制面板节点

仅在控制器上运行这些步骤。

初始化集群(这需要几分钟时间):

```
$ gcloud config set compute/zone us-west1-c # or your selected zone
Updated property [compute/zone].
$ KUBERNETES_PUBLIC_ADDRESS=$(gcloud compute instances describe controller \
  --zone $(gcloud config get-value compute/zone) \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
$ sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --ignore-preflight-errors=NumCPU \
  --apiserver-cert-extra-sans=$KUBERNETES_PUBLIC_ADDRESS
```

初始化结束时，会有一条消息向您发出一条命令，让您将工作者加入集群(这条命令以`kubeadm join`开头)。请复制此命令以备后用。

将安装生成的`kubeconfig`文件保存在您的主目录中。它将授予您对集群的管理员权限:

```
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
$ kubectl get nodes
NAME         STATUS      ROLES    AGE     VERSION
Controller   NotReady    master   1m14s   v1.18.6
```

安装`calico` Pod 网络插件:

```
$ kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

等到安装结束。所有的吊舱都应该有一个运行状态:

```
$ kubectl get pods -A
```

当所有的吊舱都运行时，主节点应该就绪:

```
$ kubectl get nodes
NAME         STATUS  ROLES    AGE     VERSION
Controller   Ready   master   2m23s   v1.18.6
```

## 加入工人队伍

对每个工人重复这些步骤。

在控制器上运行`kubeadm init`后，运行您保存的命令:

```
$ sudo kubeadm join 10.240.0.10:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

如果您没有保存命令，您必须获得令牌和散列。在控制器上，运行:

```
$ kubeadm token list
TOKEN                     TTL   EXPIRES
abcdef.ghijklmnopqrstuv   23h   2020-01-19T08:25:27Z
```

令牌在 24 小时后过期。如果您的过期，您可以创建一个新的:

```
$ kubeadm token create
bcdefg.hijklmnopqrstuvw
```

要获得`hash`值，您可以在控制器上运行以下命令:

```
$ openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | \
   openssl rsa -pubin -outform der 2>/dev/null | \
   openssl dgst -sha256 -hex | sed 's/^.* //'
8cb2de97839780a412b93877f8507ad6c94f73add17d5d7058e91741c9d5ec78
```