# 应用自愈

驱逐 Pod `nginx`：

```
pod/nginx evicted
node/worker-0 evicted
```

**$** `kubectl get pods`

```
No resources found in default namespace.
```

你可以看到，你创建的 Pod 已经消失，并且没有在其他节点上重新创建。我们在这里结束实验。你可以让你的节点重新变得可调度：

**$** `kubectl uncordon worker-0`

```
node/worker-0 uncordoned
```

### 控制器来救援

我们在第 5 章“Pod 控制器”一节中已经看到，使用 Pod 控制器可以确保如果某个节点停止工作，你的 Pod 会被调度到另一个节点上。

让我们用 Deployment 再次进行实验：

**$** `kubectl create deployment nginx --image=nginx`

```
deployment.apps/nginx created
```

**$** `kubectl get pods -o wide`

```
NAME                    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx-554b9c67f9-ndtsz  1/1     Running   0          11s   10.244.1.9   worker-0
```

**$** `kubectl drain worker-0`

```
node/worker-0 cordoned
evicting pod "nginx-554b9c67f9-ndtsz"
pod/nginx-554b9c67f9-ndtsz evicted
node/worker-0 evicted
```

**$** `kubectl get pods -o wide`

```
NAME                    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx-554b9c67f9-5kz5v  1/1     Running   0          4s    10.244.2.9   worker-1
```

这次，我们可以看到 Pod 已在集群的另一个节点上被重新创建——我们的应用现在能够在节点驱逐后存活下来。

### 存活探针

可以为 Pod 中的每个容器定义一个存活探针。如果 `kubelet` 在指定次数内无法成功执行探针，则该容器被认为不健康，并在同一个 Pod 中被重启。

此探针应用于检测容器是否无响应。

存活探针有三种类型：

- **发起 HTTP 请求。**  
  如果你的容器是 HTTP 服务器，你可以添加一个始终返回成功响应的端点，并用此端点定义探针。如果后端不再健康，此端点很可能也不会响应。

- **执行命令。**  
  大多数服务器应用都有对应的 CLI 工具。你可以使用这个 CLI 在服务器上执行一个非常简单的操作。如果服务器不健康，它很可能也无法响应这个简单的请求。

- **建立 TCP 连接。**  
  当容器中运行的服务器通过非 HTTP 协议（基于 TCP）通信时，你可以尝试向应用程序打开一个套接字。如果服务器不健康，它很可能不会响应该连接请求。

你需要使用声明式形式来声明存活探针。

### 关于就绪探针的说明

注意，也可以为容器定义一个**就绪探针**。

就绪探针的主要作用是指示 Pod 是否已准备好处理网络请求。当就绪探针成功时，该 Pod 会被添加到匹配服务（Service）的后端列表中。

随后，在容器运行期间，如果就绪探针失败，Pod 将从服务的后端列表中移除。这对于检测某个容器是否无法处理更多连接（例如，如果它已经在处理大量连接）并停止向其发送新连接非常有用。

### HTTP 请求存活探针

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    livenessProbe:
      httpGet:
        scheme: HTTP
        port: 80
        path: /healthz
```

这里，我们定义了一个探针，它查询 `/healthz` 端点。由于 `nginx` 默认没有配置对这个路径进行响应，它会返回 404 响应码，并且探针将会失败。这不是一个真实的案例，但它模拟了一个对简单请求返回错误响应的 nginx 服务器。

你可以在 Pod 事件中看到，在三次探针失败后，容器被重启：

**$** `kubectl describe pod nginx`

```
[...]
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Started    31s   kubelet, minikube  Started container nginx
```

---

**© Philippe Martin 2021**  
P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_8`](https://doi.org/10.1007/978-1-4842-6494-2_8#DOI)



