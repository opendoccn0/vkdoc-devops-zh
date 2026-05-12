# Kubernetes Pod 健康检查与资源管理

### 存活探针示例

#### 命令存活探针

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - image: postgres
    name: postgres
    livenessProbe:
      initialDelaySeconds: 10
      exec:
        command:
        - "psql"
        - "-h"
        - "localhost"
        - "-U"
        - "unknownUser"
        - "-c"
        - "select 1"
```

此处，存活探针尝试使用`psql`命令连接到服务器，并以用户`unknownUser`身份执行一个非常简单的 SQL 查询（`SELECT 1`）。由于该用户不存在，查询将会失败。

从 Pod 事件中可以看到，经过三次失败的探针后，容器被重启：

```bash
kubectl describe pod postgres
```

输出：

```
[...]
Events:
  Type     Reason     Age              From               Message
  ----     ------     ----             ----               -------
  Normal   Scheduled  <unknown>        default-scheduler  Successfully assigned default/postgres to minikube
  Warning  Unhealthy  0s (x3 over 20s) kubelet, minikube  Liveness probe failed: psql: error: could not connect to server: FATAL: role "unknownUser" does not exist
  Normal   Killing    0s               kubelet, minikube  Container postgres failed liveness probe, will be restarted
```

#### TCP 连接存活探针

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - image: postgres
    name: postgres
    livenessProbe:
      initialDelaySeconds: 10
      tcpSocket:
        port: 5433
```

此处，存活探针尝试连接到容器的 5433 端口。由于`postgres`监听 5432 端口，连接将会失败。

从 Pod 事件中可以看到，经过三次失败的探针后，容器被重启：

```bash
kubectl describe pod postgres
```

输出：

```
[...]
Events:
  Type     Reason     Age              From               Message
  ----     ------     ----             ----               -------
  Normal   Started    25s              kubelet, minikube  Started container postgres
  Warning  Unhealthy  0s (x3 over 15s) kubelet, minikube  Liveness probe failed: dial tcp 172.17.0.3:5433: connect: connection refused
  Normal   Killing    0s               kubelet, minikube  Container postgres failed liveness probe, will be restarted
```

## 资源限制与服务质量管理类

您可以为 Pod 中每个容器定义资源（CPU 和内存）的请求和限制。

资源请求值用于将 Pod 调度到至少拥有所请求资源的节点上（参见第 9 章“资源请求”部分）。

如果未声明限制，每个容器仍然可以访问节点的所有资源；在这种情况下，如果某些 Pod 在给定时间未使用其所有请求资源，其他容器将能够使用这些资源，反之亦然。

相反，如果为容器声明了限制，该容器将被限制在特定资源范围内。如果它尝试分配超过其限制的内存，将会出现内存分配错误，并可能导致崩溃或降级运行；同时它只能在其 CPU 限制范围内使用 CPU。

根据是否声明了请求和限制值，Pod 将获得不同的服务质量保证：

- 如果 Pod 的所有容器都为所有资源（CPU 和内存）声明了请求和限制，并且限制等于请求，则 Pod 将以`Guaranteed` QoS 类运行。
- 如果 Pod 中至少有一个容器声明了资源请求或限制，则 Pod 将以`Burstable` QoS 类运行。
- 否则，如果未为其任何容器声明请求或限制，则 Pod 将以`Best Effort` QoS 类运行。

如果节点耗尽不可压缩资源（内存），相应的`kubelet`可能会决定驱逐一个或多个 Pod，以防止资源完全耗尽。

被驱逐的 Pod 取决于其服务质量类：首先驱逐`Best Effort`类，然后是`Burstable`类，最后是`Guaranteed`类。

## 第 9 章：调度 Pod



