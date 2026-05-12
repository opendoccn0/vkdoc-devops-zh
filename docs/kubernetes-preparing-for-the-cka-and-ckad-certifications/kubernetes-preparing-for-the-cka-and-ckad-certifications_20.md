# 第 8 章 应用程序自愈

当您在集群上启动一个`Pod`时，它会被调度到集群的特定节点上。如果该节点在某个时刻无法继续托管此`Pod`，该`Pod`不会在新节点上重新启动——应用程序不具备自愈能力。

让我们在具有多个工作节点的集群上尝试一下（例如，在第 1 章安装的集群上）。

首先，运行一个`Pod`，然后检查它被调度到了哪个节点：

**`$`** `kubectl run nginx --image=nginx`

```
pod/nginx created
```

**`$`** `kubectl get pods -o wide`

```
NAME    READY   STATUS    RESTARTS   AGE   IP            NODE
nginx   1/1     Running   0          12s   10.244.1.8    worker-0
```

这里，`Pod`被调度到了`worker-0`节点上。

让我们将此节点置于维护模式，观察`Pod`会发生什么：

**`$`** `kubectl drain worker-0 --force`

```
node/worker-0 cordoned
WARNING: deleting Pods not managed by ReplicationController, ReplicaSet, Job, DaemonSet or StatefulSet: default/nginx
```



