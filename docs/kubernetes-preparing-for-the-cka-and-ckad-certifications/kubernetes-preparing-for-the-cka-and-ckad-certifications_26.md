# 发现与负载均衡

当你部署一个 Pod 时，它并不容易被访问。如果你定义了一个包含多个容器的 Pod，这些容器可以通过 localhost 接口进行通信，但一个 Pod 中的容器无法与另一个 Pod 中的容器通信，除非知道对方 Pod 的 IP 地址。

但 Pod 是易变的。我们已经看到，Pod 本身并不可靠，因为它可能随时被从节点中驱逐，并且不会自动重新创建。像 `ReplicaSet` 这样的控制器对于保证 Pod 的指定副本数量正在运行是必要的。在这种情况下，即使你获取了一个 Pod 的 IP 地址，也无法保证该 Pod 会持续存在，而且下一个 Pod 不会拥有与第一个 Pod 相同的 IP 地址。

## 服务（Services）

Service 这一 Kubernetes 资源用于以可重复的方式通过网络访问 Pod。

使用命令式形式，你可以使用 `kubectl expose` 命令：

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created

$ kubectl expose deployment nginx --port 80
service/webapp exposed
```

```
$ kubectl get services
NAME     TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
webapp   ClusterIP   10.97.68.130 <none>        80/TCP    5s
```

使用声明式形式，你可以使用以下模板创建 Service：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
spec:
  ports:
  - port: 80
  selector:
    app: nginx
```

现在，我们可以尝试部署另一个 Pod，连接到它，并尝试与该 nginx Pod 通信：

```
$ kubectl run \
  --image=busybox box \
  sh -- -c 'sleep $((10**10))'
pod/box created

$ kubectl exec -it box sh
/ # wget http://webapp -q -O -
<!DOCTYPE html>
<html> [...] </html>
/ # exit
```

### 选择器（Selectors）

通过前面的示例，你已经了解到 Service 使得 Pod 可以被访问。更一般地来说，Service 是一个**后端** Pod 列表的前端。这个后端 Pod 列表由 Service 资源的 `selector` 字段决定；所有标签的键和值与此选择器匹配的 Pod 都有资格成为后端列表的一部分。

### 就绪探针（Readiness Probes）

一旦通过 `selector` 字段确定了有资格成为 Service 后端的 Pod 列表，Pod 的就绪状态也会被考虑。

只有当 Pod 处于 **Ready** 状态时，它才会被有效地插入到后端列表中。

当一个 Pod 的所有容器都就绪时，该 Pod 被视为就绪。而一个容器在以下情况下被视为就绪：它没有定义 `readinessProbe`，或者它的 `readinessProbe` 探测成功。

请注意，就绪状态不仅在 Pod 启动时被考虑，在 Pod 的整个生命周期中也会被持续考虑。在任何时候，容器都可以声明自己未就绪（例如，因为它认为自己无法处理更多请求），此时该 Pod 会立即从匹配的 Service 后端列表中移除。

### 端点（Endpoints）

Service 的实际后端由 Endpoints 资源体现。Endpoints 控制器负责根据 Pod 的就绪状态和 Service 的选择器来创建和删除端点。

你可以使用以下命令查看 Service（此处为 `nginx`）的端点列表：

```
$ kubectl get endpoints nginx
NAME    ENDPOINTS                     AGE
nginx   172.17.0.10:80,172.17.0.9:80  7m48s
```

在这种情况下，该 Service 有两个端点，发往 Service 的流量将被路由到这两个端点。

你可以获取这两个端点的详细信息。在这里，你可以看到这两个端点分别是 Pod `nginx-86c57db685-g4fqr` 和 `nginx-86c57db685-9hp58`：

```
$ kubectl get endpoints nginx -o yaml
apiVersion: v1
kind: Endpoints
metadata:
  labels:
    app: nginx
  name: nginx
[...]
subsets:
- addresses:
  - ip: 172.17.0.10
    nodeName: minikube
    targetRef:
      kind: Pod
      name: nginx-86c57db685-g4fqr
      namespace: default
      resourceVersion: "621228"
      uid: adb2d120-14ed-49ad-b9a5-4389412b73b1
  - ip: 172.17.0.9
    nodeName: minikube
    targetRef:
      kind: Pod
      name: nginx-86c57db685-9hp58
      namespace: default
      resourceVersion: "621169"
      uid: 5b051d79-9951-4ca9-a436-5dbe3f46169b
  ports:
  - port: 80
    protocol: TCP
```

### Service 类型

#### ClusterIP

默认情况下，Service 创建时的类型为 `ClusterIP`。使用此类型，Service 只能在集群内部访问。

系统会为此 Service 保留一个集群内部的 IP 地址，并创建一个指向该地址的 DNS 条目，其格式为 `<名称>.<命名空间>.svc.cluster.local`，在我们的示例中为 `webapp.default.svc.cluster.local`。

如果你检查容器内的 `resolv.conf` 文件，你会看到搜索条目显示为：

```
$ kubectl exec -it box cat /etc/resolv.conf
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
```

得益于此，从 Pod 内部，你可以仅使用 Service 的名称（此处为 `webapp`）、或 `名称.命名空间`（此处为 `webapp.default`）、或 `名称.命名空间.svc`（此处为 `webapp.default.svc`）、或完整名称（`webapp.default.svc.cluster.local`）来访问当前命名空间中定义的 Service。

要访问在其他命名空间中定义的 Service，你至少需要指定名称和命名空间（例如 `another-app.other-namespace`）。

#### NodePort

如果你想从集群外部访问一个 Service，可以使用 `NodePort` 类型。除了创建一个 `ClusterIP` 之外，这还会在集群的每个节点上分配一个端口（默认范围为 30000–32767），该端口将路由到 `ClusterIP`。

#### LoadBalancer



