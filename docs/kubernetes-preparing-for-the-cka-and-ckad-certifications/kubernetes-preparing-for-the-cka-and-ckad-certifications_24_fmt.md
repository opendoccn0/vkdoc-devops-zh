# 调度 Pod

默认情况下，`DaemonSet` 会在集群中的每个节点上部署 `Pod`。如果你只想选择部分节点，可以像处理 `Deployment` 一样，使用 `Pod` 规约中的 `nodeSelector` 字段按标签选择节点（参见第 9 章，“使用标签选择器在特定节点上调度 Pod”一节）。

例如，以下是一个 `DaemonSet`，它会在标记有 `compute=gpu` 的节点上部署一个假设的 GPU 守护进程：

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: gpu-daemon
  labels:
    app: gpu-daemon
spec:
  selector:
    matchLabels:
      app: gpu-daemon
  template:
    metadata:
      labels:
        app: gpu-daemon
    spec:
      nodeSelector:
        compute: gpu
      containers:
      - image: gpu-daemon
        name: gpu-daemon
```

### 静态 Pod

`静态 Pod` 直接附加到 `kubelet` 守护进程上。它们通过位于运行 `kubelet` 守护进程的节点主机上某个特定目录中的文件进行声明。

你可以在 `kubelet` 配置文件的 `staticPodPath` 字段下找到该目录。

`kubelet` 的配置可以通过 Kubernetes API 在以下路径访问：`/api/v1/nodes/<node-name>/proxy/configz`。

为了更方便地访问 API，你可以运行 `kubectl proxy` 命令：

```bash
$ kubectl proxy
Starting to serve on 127.0.0.1:8001
```

现在你可以通过 `http://127.0.0.1:8001` 访问 API，并且拥有与 `kubectl` 相同的权限。

接着，在另一个终端中，你可以执行 `curl` 命令来获取 `worker-0` 节点上 `kubelet` 守护进程的配置：

```bash
$ curl "http://localhost:8001/api/v1/nodes/worker-0/proxy/configz" \
  | python -m json.tool
{
  "kubeletconfig": {
    "staticPodPath": "/etc/kubernetes/manifests",
    [...]
  }
}
```

现在，你可以在 `worker-0` 主机上的这个目录中创建一个清单来声明一个 `Pod`：

```bash
$ gcloud compute ssh worker-0
Welcome to Ubuntu 18.04.3 LTS
$ cat <<EOF | sudo tee /etc/kubernetes/manifests/nginx.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
EOF
```

回到你的开发机器，你可以看到该 `Pod` 出现在正在运行的 `Pod` 列表中，并且 `kubelet` 在 `Pod` 名称后面追加了节点名称：

```bash
$ kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
nginx-worker-0  1/1     Running   0          11s
```

如果你删除该 `Pod`，它会被 `kubelet` 立即重新创建：

```bash
$ kubectl delete pod nginx-worker-0
pod "nginx-worker-0" deleted
$ kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
nginx-worker-0  0/1     Pending   0          1s
```

当你从 `worker-0` 主机上移除该清单时，`Pod` 会被 `kubelet` 立即删除：

```bash
$ gcloud compute ssh worker-0
Welcome to Ubuntu 18.04.3 LTS
$ sudo rm /etc/kubernetes/manifests/nginx.yaml
```

##### 资源请求

每个节点都有 CPU 和内存的最大容量。每当一个 `Pod` 被调度到某个节点上时，该 `Pod` 请求的 CPU 和内存量会从该节点可用的 CPU 和内存中减去。

如果节点上的可用资源少于 `Pod` 的请求量，则该 `Pod` 无法被调度到该节点上。

因此，为**所有**你部署的 `Pod` 声明资源请求至关重要。否则，可用资源的计算将不准确。

#### 命令式形式

`kubectl set resources` 命令用于在对象上设置资源请求（此处是一个 `Deployment`）：

```bash
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl set resources deployment nginx \
  --requests=cpu=0.1,memory=1Gi
deployment.extensions/nginx resource requirements updated
```

#### 声明式形式

你可以使用 `Container` 规约中的 `resources` 字段为 `Pod` 的每个容器声明资源请求：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
        resources:
          requests:
            cpu: 100m
            memory: 1Gi
```

### 运行多个调度器