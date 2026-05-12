# abcdef.ghijklmnopqrstuv 23h 2020-01-19T08:25:27Z

令牌在 24 小时后过期。如果您的令牌已过期，可以创建一个新的：

## 第一章 使用 kubeadm 创建集群

`kubeadm token create`

`bcdefg.hijklmnopqrstuvw`

要获取哈希值，可以在控制器上运行以下命令：
`openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'`

`8cb2de97839780a412b93877f8507ad6c94f73add17d5d7058e91741c9d5ec78`

## 第二章 控制平面组件

Kubernetes 控制平面由以下组件组成：

- API 服务器 `kube-apiserver`，Kubernetes 控制平面的前端
- 键值存储 `etcd`，所有集群数据的后端存储
- 调度器 `kube-scheduler`，负责为新 Pod 选择运行节点
- 控制器管理器 `kube-controller-manager`，它嵌入了所有控制器，包括*节点控制器、副本控制器、端点控制器以及服务账户和令牌控制器。*

在每个节点上，运行的组件包括：

- `kubelet`，确保分配给该节点的 Pod 正常运行
- `kube-proxy`，维护节点上的网络规则以满足服务需求

© Philippe Martin 2021  
P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_2`](https://doi.org/10.1007/978-1-4842-6494-2_2#DOI)

## 第二章 控制平面组件

### 探索控制平面服务

`kubelet` 服务作为 Unix 服务运行，可以使用传统的 systemd 命令行工具查看其状态和日志：
`systemctl status kubelet`

[...]

`journalctl -u kubelet`

[...]

其他服务在 Kubernetes 集群中运行，并在 `kube-system` 命名空间中可见。您可以使用 `kubectl describe` 命令获取状态，使用 `kubectl logs` 命令获取日志：
`kubectl get pods -n kube-system`

```
etcd-controller
kube-apiserver-controller
kube-controller-manager-controller
kube-proxy-123456
kube-proxy-789012
kube-proxy-abcdef
kube-scheduler-controller
```

`kubectl describe pods -n kube-system etcd-controller`

[...]

`kubectl logs -n kube-system etcd-controller`

[...]

您可能想知道是什么魔法让 Kubernetes 控制平面在 Kubernetes 自身中运行。这要归功于静态 Pod 功能，通过该功能可以直接将 Pod 定义提供给 kubelet 服务。

您可以在控制器的以下目录中找到这些 Pod 的清单：

## 第二章 控制平面组件

`gcloud compute ssh controller`

```
Welcome to controller
```

`ls /etc/kubernetes/manifests/`

```
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

## 第三章 访问集群

在前面的章节中，您已在 Kubernetes 主机上安装了 `kubectl` 并从这些主机上使用了它。通常使用 `kubectl` 命令的方式是在您的开发机器上安装它。

在本章中，您将学习如何在您的机器上安装 `kubectl`，以及如何配置它以访问您在第一章中安装的集群。

### 在开发机器上安装 kubectl

根据您开发机器上运行的操作系统，请遵循以下说明之一：

##### Linux

`curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/linux/amd64/kubectl`

`chmod +x ./kubectl`

`sudo mv ./kubectl /usr/local/bin/kubectl`

**#** 测试其是否正常工作
`kubectl version --client --short`

```
Client Version: v1.18.6
```

© Philippe Martin 2021  
P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_3`](https://doi.org/10.1007/978-1-4842-6494-2_3#DOI)

## 第三章 访问集群

##### macOS

`curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/darwin/amd64/kubectl`

`chmod +x ./kubectl`

`sudo mv ./kubectl /usr/local/bin/kubectl`

**#** 测试其是否正常工作
`kubectl version --client --short`

```
Client Version: v1.18.6
```

##### Windows



```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/windows/amd64/kubectl.exe
```

将二进制文件移动到您的`PATH`中：

```bash
kubectl version --client --short
Client Version: v1.18.6
```

### 从开发机器访问集群

获取新集群的`kubeconfig`文件：

```bash
gcloud compute scp controller:~/.kube/config kubeconfig
```

更新文件中用于访问集群的 IP 地址：

```bash
KUBERNETES_PUBLIC_ADDRESS=$(gcloud compute instances describe controller \
--zone $(gcloud config get-value compute/zone) \
--format='get(networkInterfaces[0].accessConfigs[0].natIP)')
sed -i "s/10.240.0.10/$KUBERNETES_PUBLIC_ADDRESS/" kubeconfig
```

如果您还没有`kubeconfig`文件，可以将其复制到`$HOME/.kube/config`：

```bash
mv -i kubeconfig $HOME/.kube/config
```

如果您已有`kubeconfig`文件，可以将这个新文件与现有文件合并。首先，检查`kubeconfig`文件：

```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: <...>
    server: https://<ip>:6443
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
  name: kubernetes-admin@kubernetes
current-context: kubernetes-admin@kubernetes
kind: Config
preferences: {}
users:
- name: kubernetes-admin
  user:
    client-certificate-data: <...>
    client-key-data: <...>
```

您可以看到此文件定义了一个名为`kubernetes`的集群，一个名为`kubernetes-admin`的用户，以及一个名为`kubernetes-admin@kubernetes`的上下文。这些名称非常通用（如果您使用`kubeadm`创建多个集群，所有`kubeconfig`文件都会使用相同的名称定义这些元素）。我们将首先将它们替换为更具体的名称：

```bash
sed -i 's/kubernetes/cka/' kubeconfig
```

然后，我们可以将此文件与现有的`$HOME/.kube/config`合并：

```bash
KUBECONFIG=$HOME/.kube/config:kubeconfig \
kubectl config view --merge --flatten > config \
&& mv config $HOME/.kube/config
```

最后，您可以将当前上下文切换到`cka-admin@kubernetes`：

```bash
kubectl config use-context cka-admin@kubernetes
Switched to context "cka-admin@kubernetes".
```

