# 第 5 章 工作负载

Pod 是 Kubernetes 集群架构的核心组件。

Kubernetes 的基本目标是帮助你管理容器。Pod 是 Kubernetes 集群中可部署的最小单元，包含一个或多个容器。

通过 `kubectl` 命令行，你可以像运行以下命令一样简单地运行一个包含容器的 Pod：

```
$ kubectl run nginx --image=nginx
pod/nginx created
```

通过向命令添加 `--dry-run=client -o yaml`，你可以查看创建相同 Pod 所需编写的 YAML 模板：

```
$ kubectl run nginx --image=nginx --dry-run=client -o yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
  resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
  status: {}
```

或者你可以通过仅保留必要字段来大幅简化模板：

```yaml
# simple.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
```

你现在可以使用此模板启动 Pod：

```
$ kubectl apply -f simple.yaml
pod/nginx created
```

创建的 Pod 已经就绪……如果你不是非常苛求的话。否则，Pod 提供了一长串字段使其更适合生产环境。以下是所有这些字段。

### Pod 规格

以下是 Pod 规格字段的分类：

- **容器** 字段将更精确地定义和参数化 Pod 的每个容器，无论是普通容器（`containers`）还是初始化容器（`initContainers`）。`imagePullSecrets` 字段有助于从私有仓库下载容器镜像。

- **卷** 字段（`volumes`）将定义容器可以挂载和共享的卷列表。

- **调度** 字段将帮助你定义部署 Pod 的最合适节点，方式包括按标签选择节点（`nodeSelector`）、直接指定节点名称（`nodeName`）、使用亲和性与容忍度、选择特定调度器（`schedulerName`）以及