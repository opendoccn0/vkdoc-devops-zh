# 调度 Pod

Kubernetes 自带一个默认调度器，同时也允许你并行运行自己的调度器。在这种情况下，当你创建 Pod 时，可以选择要用于该 Pod 的调度器。

你可以在 `feloy/scheduler-round-robin` GitHub 仓库中找到一个调度器示例。

该调度器的代码较为简单，**不应用于生产环境**，但它演示了调度器的生命周期：

-   监听没有 `nodeName` 值的 Pod

-   选择一个节点

-   将所选节点绑定到 Pod

-   发送事件

一旦这个新调度器部署到你的集群中（请按照仓库中的说明操作），你可以验证调度器已找到集群的工作节点：

```
$ kubectl logs scheduler-round-robin-xxxxxxxxxx-yyyyy -f found 2 nodes: [worker-0 worker-1]
```

现在，你可以创建一个 Deployment 并指定这个特定调度器：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 4
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      schedulerName: scheduler-round-robin
      containers:
      - image: nginx
        name: nginx
```

使用命令 `kubectl get pods -o wide`，你可以看到两个 Pod 部署在 `worker-0` 上，另外两个部署在 `worker-1` 上。

### 检查调度器事件

如果查看已部署 Pod 的事件，你会看到该 Pod 是由 `scheduler-round-robin` 调度器调度的：

```
$ kubectl describe pod nginx-xxxxxxxxxx-yyyyy
[...]
Events:
  Type    Reason     Age   From                     Message
  ----    ------     ----  ----                     -------
  Normal  Scheduled  30s   scheduler-round-robin    pod nginx-6dcb7cd47-9c9w5 scheduled to node worker-0
```

你可以浏览所有事件，查找由调度器创建的事件：

```
$ kubectl get events | grep Scheduled
0s   Normal    Scheduled    pod/nginx-554b9c67f9-snpkb   Successfully assigned default/nginx-554b9c67f9-snpkb to worker-0
```