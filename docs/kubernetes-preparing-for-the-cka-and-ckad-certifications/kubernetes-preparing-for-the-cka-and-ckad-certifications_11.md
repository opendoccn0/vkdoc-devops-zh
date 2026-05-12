# Kubernetes 资源标签与工作负载

任意数量的键值对（称为标签）可以附加到任何资源上。这些标签主要由 Kubernetes 组件和工具使用，用于通过属性（由标签实现）而非名称来选择资源：

- 许多 `kubectl` 命令接受 `--selector`（简写为 `-l`）标志，允许按标签选择资源：
  ```
  $ kubectl get pods -l app=nginx -A
  ```

- 将流量路由到 Pod 的 Service 使用标签选择器选择 Pod：
  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    name: nginx
  spec:
    selector:
      # 将流量分发到所有带有此标签的 Pod
      app: nginx
    ports:
      - port: 80
  ```

- 负责维持指定数量 Pod 存活的 Deployment 使用标签选择器找到其负责的 Pod（参见第 5 章，“Pod 控制器”一节）：
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: nginx
  spec:
    selector:
      # Deployment 管理的 Pod 是带有此标签的那些
      matchLabels:
        app: nginx
    template:
      metadata:
        # Deployment 创建的 Pod 将带有此标签
        labels:
          app: nginx
      spec:
        containers:
          - image: nginx
            name: nginx
  ```

- 你可以使用标签选择器选择要部署 Pod 的节点属性（参见第 9 章，“使用标签选择器在特定节点上调度 Pod”一节）。

### 注解

注解是附加到资源上的元数据，通常供工具和 Kubernetes 扩展使用，但尚未整合到 `spec` 部分。

你可以以命令式方式向资源添加注解：
```
$ kubectl annotate deployments.apps nginx mytool/mem-size=1G
deployment.apps/nginx annotated
```

或以声明式方式添加：
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    mytool/mem-size: 1G
  name: nginx
[...]
```

