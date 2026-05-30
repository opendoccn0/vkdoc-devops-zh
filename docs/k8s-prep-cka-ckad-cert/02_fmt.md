# 二、控制面板组件

Kubernetes 控制面板由以下部分组成

*   API 服务器`kube-apiserver`，Kubernetes 控制面板的前端

*   键值存储`etcd`，所有集群数据的后备存储

*   调度器`kube-scheduler`，它为新的 pod 选择运行的节点

*   控制器管理器`kube-controller-manager`，它嵌入了所有控制器，包括节点控制器、复制控制器、端点控制器以及服务帐户和令牌控制器。

在每个节点上，运行的组件有

*   `kubelet`，确保受节点影响的 pod 正常运行

*   `kube-proxy`，维护节点上的网络规则，以满足`Service`需求

## 探索控制面板服务

`kubelet`服务作为 Unix 服务运行，它的状态和日志可以通过使用传统的`systemd`命令行工具来访问:

```
$ systemctl status kubelet
[...]
$ journalctl -u kubelet
[...]
```

其他服务运行在 Kubernetes 集群中，并且在`kube-system`名称空间中可见。您可以使用`kubectl describe`命令获得状态，使用`kubectl logs`命令获得日志:

```
$ kubectl get pods -n kube-system
etcd-controller
kube-apiserver-controller
kube-controller-manager-controller
kube-proxy-123456
kube-proxy-789012
kube-proxy-abcdef
kube-scheduler-controller

$ kubectl describe pods -n kube-system etcd-controller
[...]
$ kubectl logs -n kube-system etcd-controller
[...]
```

你可能想知道是什么魔力使 Kubernetes 控制飞机在 Kubernetes 本身中运行。这要归功于静态 Pod 特性，使用它可以直接给`kubelet`服务提供 Pod 定义。您可以在控制器的以下目录中找到 pod 的清单:

```
$ gcloud compute ssh controller
Welcome to controller
$ ls /etc/kubernetes/manifests/
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```