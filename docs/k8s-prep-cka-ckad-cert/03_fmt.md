# 三、访问集群

在前面的章节中，您已经在 Kubernetes 主机上安装了`kubectl`，并从这些主机上使用它。使用`kubectl`命令的通常方式是将其安装在您的开发机器上。

在本章中，你将看到如何在你的机器上安装`kubectl`以及如何配置它来访问你在第一章中安装的集群。

## 在您的开发机器上安装 kubectl

根据您在开发计算机上运行的操作系统，请遵循以下指令之一:

### Linux 操作系统

```
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/linux/amd64/kubectl
$ chmod +x ./kubectl
$ sudo mv ./kubectl /usr/local/bin/kubectl
# Test it is working correctly
$ kubectl version --client --short
Client Version: v1.18.6
```

### 苹果

```
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/darwin/amd64/kubectl
$ chmod +x ./kubectl
$ sudo mv ./kubectl /usr/local/bin/kubectl
# Test it is working correctly
$ kubectl version --client --short
Client Version: v1.18.6
```

### Windows 操作系统

```
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.6/bin/windows/amd64/kubectl.exe
# Move the binary into your PATH,
$ kubectl version --client --short
Client Version: v1.18.6
```

## 从开发机器访问集群

获取新集群的 kubeconfig 文件:

```
$ gcloud compute scp controller:~/.kube/config kubeconfig
```

在文件中更新 IP 地址以访问群集:

```
$ KUBERNETES_PUBLIC_ADDRESS=$(gcloud compute instances describe controller \
  --zone $(gcloud config get-value compute/zone) \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
$ sed -i "s/10.240.0.10/$KUBERNETES_PUBLIC_ADDRESS/" kubeconfig
```

如果您还没有 kubeconfig 文件，您可以将其复制到`$HOME/.kube/config`:

```
$ mv -i kubeconfig $HOME/.kube/config
```

如果您已经有一个 kubeconfig 文件，您可以将这个新文件与现有文件合并。首先，检查`kubeconfig`文件:

```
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

您可以看到这个文件定义了一个名为`kubernetes`的集群、一个名为`kubernetes-admin`的用户和一个上下文`kubernetes-admin@kubernetes`。

这些名称非常通用(如果您用 kubeadm 创建了几个集群，所有的 kubeconfig 文件都会用相同的名称定义这些元素)。我们将首先用更具体的内容替换它们:

```
$ sed -i 's/kubernetes/cka/' kubeconfig
```

然后，我们可以将这个文件与现有的`$HOME/.kube/config`文件合并:

```
$ KUBECONFIG=$HOME/.kube/config:kubeconfig \
  kubectl config view --merge --flatten > config \
  && mv config $HOME/.kube/config
```

最后，您可以将当前上下文切换到`cka-admin@kubernetes`:

```
$ kubectl config use-context cka-admin@kubernetes
Switched to context "cka-admin@kubernetes".
```