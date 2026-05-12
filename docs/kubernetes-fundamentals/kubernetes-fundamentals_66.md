# 10. kubectl：命令行工具

在最后一章中，我们将讨论 Kubernetes 的命令行工具，即 `kubectl`。你将了解什么是 `kubectl` 以及它是如何工作的。你将看到 `kubectl` 的语法以及 `kubectl` 命令的广泛分类。你还将了解 `kubeconfig`，即 Kubernetes 集群的配置文件。

最后，我将总结重要的 `kubectl` 命令。这一节将作为 `kubectl` 命令的速查表。

带着这些期望，让我们开始吧。

## kubectl 基础

在本节中，我们将讨论与 `kubectl` 相关的概念。

### 什么是 kubectl？

`kubectl` 是 Kubernetes 集群的命令行接口。`kubectl` 用于管理集群资源并在集群中执行操作。

如前所述，主节点（或控制平面）是 Kubernetes 集群中负责管理工作节点及工作节点上运行的应用程序的组件；因此，为了管理集群资源，`kubectl` 通过 Kubernetes API 与主节点交互。

`kubectl` 可以轻松地与任何脚本语言集成，从而创建用于管理 Kubernetes 集群的强大自动化工具。当你使用 `kubectl` 执行命令时，该命令会被转换为 API 调用并发送到主节点进行处理。这也意味着，如果你拥有向主节点发出 API 调用所需的权限，那么你可以直接使用 API 调用来执行操作。

### kubectl 如何找到 Kubernetes 集群的详细信息？

为了向主节点发出 API 调用，`kubectl` 需要集群信息。`kubectl` 通过 `<<<HOME_DIRECTORY>>>/.kube/config` 文件来查找集群信息。这通常被称为 `kubeconfig` 文件。一个 `kubeconfig` 文件包含集群、用户和上下文信息。图 10-1 显示了 `.kube` 目录中的 `kubeconfig` 文件。

如果你想明确地将 `kubeconfig` 文件设置为其他文件，那么可以使用 `--kubeconfig` 标志或 `KUBECONFIG` 环境变量。

![](img/606829_1_En_10_Fig1_HTML.jpg)

一张截图显示了一段 6 行代码片段。它包含了 h agrawal 7777 在 cloudshell、dot kube dollar sign p w d、slash home slash h agrawal 7777 slash dot kube 以及 l s hyphen 1 上的函数，后者返回 total、cache 和 config 及其日期和时间。

**图 10-1** kubeconfig 文件

### 你能解释一个示例 kubeconfig 文件吗？

你可以使用 `kubectl config view` 命令查看 `kubeconfig` 文件中提到的集群详细信息。清单 10-1 显示了通过在本地开发环境上运行的 Minikube 集群中执行 `kubectl config view` 命令收集到的示例 `kubeconfig` 文件的内容。

```
apiVersion: v1
clusters:
- cluster:
    certificate-authority: /home/hagrawal7777/.minikube/ca.crt
    server: https://192.168.0.231:8443
  name: minikube
contexts:
- context:
    cluster: minikube
    namespace: default
    user: minikube
  name: minikube
current-context: minikube
kind: Config
preferences: {}
users:
- name: minikube
  user:
    client-certificate: /home/hagrawal7777/.minikube/profiles/client.crt
    client-key: /home/hagrawal7777/.minikube/profiles/client.key
```

**清单 10-1** 示例 kubeconfig 文件的内容

`clusters` 字段列出了该 `kubeconfig` 文件所连接的集群。每个新集群都使用 `clusters.cluster` 字段列出。

`users` 字段列出了所有被允许访问 `clusters` 字段中提到的集群的用户。每个新用户都使用 `users.name` 字段列出。

`contexts` 字段用于列出所有可用的上下文。上下文用于将集群和用户归为一组。

`current-context` 字段用于列出当前上下文。当你使用 `kubectl` 执行命令时，这些命令会在当前上下文中执行。你可以使用 `kubectl config current-context` 命令查看当前上下文，也可以使用 `kubectl config use-context <<<CONTEXT_NAME>>>` 命令设置当前上下文。



### 通用 `kubectl` 语法是什么？

清单 10-2 展示了 `kubectl` 命令的通用语法。

```
kubectl [COMMAND] [TYPE] [NAME] [FLAGS]
```

清单 10-2  
`kubectl` 命令的通用语法

`[COMMAND]` 选项用于指定需要执行的操作，例如 `apply`、`create`、`patch`、`delete`、`get` 等。如需完整操作列表，可参考官方 `kubectl` 参考指南。

`[TYPE]` 选项用于指定需要执行操作的 Kubernetes 资源/对象类型，例如 `pod`、`deployment`、`service` 等。如需完整资源类型列表，可参考官方 `kubectl` 参考指南。

`[NAME]` 选项用于指定对象的名称。如果未指定 `[NAME]` 选项，则视为列出指定类型所有对象的命令。

`[FLAGS]` 选项用于指定附加标志。例如，`-o yaml` 用于以 YAML 格式显示输出。

**注意**

使用 `[NAME]` 选项指定的对象名称区分大小写。

**警告**

使用 `[FLAGS]` 选项指定的值会覆盖默认值和环境变量值。因此，使用标志时需谨慎。

**实用技巧**

`kubectl` 命令可能很长，频繁输入可能会很麻烦。因此，可以考虑为常用命令创建别名。在图 10-2 中，为 Pod 和 Service 的常用命令创建了两个别名：`gpods` 和 `gsvc`。创建别名的命令在"通用命令"一节中演示。

![屏幕截图显示了几行代码片段。其中包括以下函数：alias gpods = kubectl get pods（引号内）、alias gsvc = kubectl get services（引号内）、gpods 和 gsvc 等，以及返回 no resources found 和 name、type、cluster IP 等。](img/606829_1_En_10_Fig2_HTML.jpg)

图 10-2  
为 `kubectl` 命令使用别名

#### 能否对同一类型的资源进行分组？

可以，在运行 `kubectl` 命令时，可以对同一类型的资源进行分组。图 10-3 展示了一次 `kubectl get` 命令中对三个命名空间的分组。

![屏幕截图显示了一个 7 行代码片段。其中包括以下函数：h agrawal 7777 at cloudshell 和 kubectl get ns default kube-public kube-system，该命令返回 3 个资源的 name、status 和 age。](img/606829_1_En_10_Fig3_HTML.jpg)

图 10-3  
对同一类型的资源进行分组

#### 能否对不同类型的资源进行分组？

可以，在运行 `kubectl` 命令时，可以对不同类型的资源进行分组。可以使用 `<OBJECT_TYPE>/<OBJECT_NAME>` 格式进行分组。图 10-4 展示了一次 `kubectl get` 命令中对两个不同 Kubernetes 资源（一个命名空间和一个服务）的分组。

![屏幕截图显示了一个 7 行代码片段。其中包括以下函数：h agrawal 7777 at cloudshell、alias kg = kubectl get（引号内）以及 kg service/kubernetes namespace/default，该命令返回 name、type、cluster IP、external IP、port、status 和 age 等。](img/606829_1_En_10_Fig4_HTML.jpg)

图 10-4  
对不同类型的资源进行分组

#### `kubectl` 命令的广泛分类是什么？

`kubectl` 命令可以广泛分类，如表 10-1 所示。

表 10-1

| 类别 | 命令 | 描述 |
| --- | --- | --- |
| 基础 | `create` | 创建资源 |
| | `expose` | 将工作负载暴露为 Kubernetes 服务 |
| | `run` | 在集群上运行镜像 |
| | `set` | 在对象上设置特性 |
| | `explain` | 获取资源的文档 |
| | `get` | 获取资源 |
| | `edit` | 编辑资源 |
| | `delete` | 删除资源 |
| 高级 | `diff` | 比较当前版本与将要应用的版本差异 |
| | `apply` | 将配置应用到资源 |
| | `patch` | 更新资源的字段 |
| | `replace` | 替换资源 |
| | `label` | 更新资源的标签 |
| | `annotate` | 更新资源的注解 |
| 部署相关 | `rollout` | 管理资源的推出 |
| | `scale` | 扩缩部署或副本集 |
| | `autoscale` | 自动扩缩部署或副本集 |
| 集群管理相关 | `certificate` | 修改证书资源 |
| | `cluster-info` | 打印集群信息 |
| | `top` | 显示 CPU、内存使用情况 |
| | `cordon` | 将节点标记为不可调度 |
| | `uncordon` | 将节点标记为可调度 |
| | `drain` | 排空节点以准备维护 |
| | `taint` | 为节点添加污点 |
| 故障排查相关 | `describe` | 描述资源；详细信息 |
| | `logs` | 打印 Pod 中容器的日志 |
| | `attach` | 附加到正在运行的容器 |
| | `exec` | 在容器中执行命令 |
| | `port-forward` | 将一个或多个本地端口转发到 Pod |
| | `proxy` | 运行到 Kubernetes API 服务器的代理 |
| | `auth` | 检查授权 |
| | `debug` | 为工作负载和节点创建故障排查会话 |
| | `events` | 列出事件 |

### 重要的 `kubectl` 命令：速查表

在本节中，我们将介绍所有重要的 `kubectl` 命令。本节可作为 `kubectl` 命令的速查表。



### 通用命令

以下是用于创建存在于名为 `Listing1.yaml` 文件中的资源规范/模板的命令。规范/模板文件的扩展名可以是 `.yaml`、`.yml` 或 `.json`。

```
kubectl apply -f Listing1.yaml
kubectl create -f Listing1.yaml
```

以下命令用于创建规范位于 Web 资源上的资源：

```
kubectl apply -f https://hagrawal7777.com/Listing1.yaml
kubectl create -f https://hagrawal7777.com/Listing1.yaml
```

以下命令用于将某个资源替换为同一资源的另一个定义，该定义位于名为 `Listing2.yaml` 的文件中：

```
kubectl replace -f Listing2.yaml
```

以下命令用于获取 Kubernetes 支持的资源完整列表：

```
kubectl api-resources
```

以下命令用于获取属于（和不属于）某个命名空间的资源完整列表。一些常见的不属于命名空间的资源包括节点（nodes）、命名空间（namespaces）和持久卷（persistent volumes）。

```
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=true
```

以下命令用于获取有关特定 `kubectl` 命令的帮助信息（阅读文档）：

```
kubectl get -h
kubectl create -h
kubectl delete -h
```

以下命令用于读取资源的文档。请注意，此命令并不支持所有资源；只有选定的资源才能在此命令中指定。所有工作负载资源，如 pods、deployments、jobs、cronjobs 等，都受支持。

```
kubectl explain >>
```

以下命令用于打印每个资源支持的 API 版本：

```
kubectl api-versions
```

以下是打印 Kubernetes 版本的命令：

```
kubectl version --output=yaml
```

以下命令用于从 `kubeconfig` 文件中查看 Kubernetes 集群配置：

```
kubectl config view
```

以下命令用于列出所有事件：

```
kubectl get events
```

以下命令用于显示特定资源的事件详情：

```
kubectl get event --field-selector involvedObject.name=ha-nginx-pod  --output json
```

以下命令用于禁用警告消息。当我们执行命令时，有时会打印警告消息；如果你不希望打印警告消息，可以禁用它。

```
kubectl create -f listing1.yaml 2>&1 | grep -i -v "Warn"
```

以下命令用于仅打印资源的选定列。当你使用 `kubectl get` 命令时，它会打印几列。如果你不希望看到所有这些列，或者想打印更多列，则可以指定 `custom-columns` 子句来指定列列表。

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'
```

以下命令用于创建 `kubectl` 命令的别名。有很多你会频繁使用的 `kubectl` 命令；为了节省时间，你可以为 `kubectl` 命令创建别名。例如，你可以为获取 pod 列表创建一个名为 `gpods` 的别名，然后直接运行 `gpods` 来代替 `kubectl get pods`。

```
alias gpods="kubectl get pods"
```

#### kubectl apply 与 kubectl create 对比

`kubectl apply` 命令用于根据规范/模板文件中提到的配置将配置应用到资源。`kubectl create` 命令用于根据规范/模板文件中提到的配置创建资源。

假设 `Listing1.yaml` 包含一个名为 `simple-pod` 的 pod 定义。如果 `simple-pod` 尚未创建，那么 `kubectl apply -f Listing1.yaml` 和 `kubectl apply -f Listing1.yaml` 命令将执行相同的工作，即创建一个名为 `simple-pod` 的 pod。但是，如果 `simple-pod` 已经创建，那么 `kubectl create -f Listing1.yaml` 命令将失败并显示错误消息，而 `kubectl apply -f Listing1.yaml` 命令将简单地对 pod 重新应用相同的配置并成功执行。

### 命名空间命令

以下命令用于创建一个名为 `ha-namespace-n1` 的命名空间：

```
kubectl create namespace ha-namespace-n1
```

以下命令用于列出所有命名空间：

```
kubectl get namespaces
kubectl get ns
```

以下命令用于获取名为 `ha-namespace-n1` 的命名空间：

```
kubectl get ns ha-namespace-n1
```

以下命令用于删除名为 `ha-namespace-n1` 的命名空间：

```
kubectl delete namespace ha-namespace-n1
kubectl delete namespace/ha-namespace-n1
```

以下命令用于将名为 `ha-namespace-n1` 的命名空间设置为默认命名空间：

```
kubectl config set-context --current --namespace=ha-namespace-n1
```

以下命令用于查看默认命名空间：

```
kubectl config view --minify | grep namespace
```

### Pod 命令

以下命令用于列出运行在默认命名空间中的所有 pod：

```
kubectl get pods
kubectl get pod
```

以下命令用于列出运行在任何命名空间中的所有 pod：

```
kubectl get pods --all-namespaces
```

以下命令用于列出运行在 `kube-system` 命名空间中的所有 pod：

```
kubectl get pods --namespace=kube-system
```

以下命令用于显示名为 `ha-nginx-pod` 的 pod 的详细描述。这些命令输出的末尾会显示事件，这些事件对于调试目的非常有用。

```
kubectl describe pod ha-nginx-pod
```

以下命令用于删除名为 `ha-nginx-pod` 的 pod：

```
kubectl delete pod ha-nginx-pod
kubectl delete pod/ha-nginx-pod
```

以下命令用于打印 pod `ha-nginx-pod` 中名为 `ha-nginx-c-1` 的容器的日志。请注意，如果 pod 中有多个容器，则应指定容器详情；否则，可以省略容器参数。

```
kubectl logs ha-nginx-pod -c ha-nginx-c-1
```

以下命令用于与 pod `ha-nginx-pod` 中名为 `ha-nginx-c-1` 的容器创建一个 shell 会话。请注意，如果 pod 中有多个容器，则应指定容器详情；否则，可以省略容器参数。

```
kubectl exec -it ha-nginx-pod -c ha-nginx-c-1 -- /bin/bash
```

### 自定义 kubectl 输出的命令

在本节中，我们将介绍可用于自定义 `kubectl` 输出的命令。我们将从 pod 的角度来看待它们，但它们也可以用于其他 Kubernetes 资源，如 deployments、jobs、cronjobs 等。

#### 标签、标签选择器和注解

以下命令用于显示所有 pod 的标签：

```
kubectl get pods --show-labels
```

以下命令用于列出所有具有标签键值对 `app=ha-nginx-p` 的 pod：

```
kubectl get pods -l app=ha-nginx-p
```

以下命令用于选择所有标签键为 `version` 且标签值为 `v1` 或 `v2` 的 pod：

```
kubectl get pods -l 'version in (v1,v2)'
```

以下命令用于根据 pod 阶段状态选择 pod：

```
kubectl get pods --field-selector status.phase=Running
kubectl get pods --field-selector status.phase=Completed
kubectl get pods --field-selector status.phase=Pending
```

以下命令用于根据特定注解选择 pod：

```
kubectl get pods --output=json | jq -r '["NAME","STATUS"],(.items[]|[select(.metadata.annotations["chapter-number"]="five")|.metadata.name,.status.phase])|@tsv' | column --table --separator $'\t'
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的格式和注意事项，将以下英文文本翻译成中文。


### 自定义列

以下命令展示了如何选择特定的列进行显示。要显示特定的字段/列，您必须先确定其路径/映射。例如，如果要显示所有容器名称，则需要使用诸如 `.spec.containers[*].name` 的路径/映射。要准备映射，您可以使用 `kubectl get pod <<POD_NAME>> -o yaml` 命令打印整个 Pod 对象。

以下是显示所有 Pod 的容器详细信息的命令：

```
kubectl get pods -o custom-columns="List of containers":.spec.containers[*].name
```

以下是显示名为 `ha-nginx-pod` 的 Pod 的容器详细信息的命令：

```
kubectl get pod ha-nginx-pod -o custom-columns="List of containers":.spec.containers[*].name
```

以下是显示 Pod 运行所在节点名称的命令。请注意，这里有三种实现方式。在第二种方法中，我们使用了一个外部的 JSON 解析器：`jq`。如果您没有安装 `jq`，第二个命令将无法工作。第三种方法会显示许多其他列，因此，如果您希望保持显示简洁，请使用前两种方法。

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_NODE_NAME:.spec.nodeName'
kubectl get pods -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName'
kubectl get pod ha-nginx-pod -o wide
```

以下是显示所有 Pod 的 IP 地址的命令：

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_IP:.status.podIPs'
```

以下是显示所有容器的端口号的命令：

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_CONTAINER:.spec.containers[*].name, CONTAINER_PORT:.spec.containers[*].ports[*].containerPort'
```

### 格式化输出

以下是以 YAML 格式显示当前 Pod 配置的命令。当您想挑选 Pod 规约字段并准备 Pod 字段映射（如 `.metadata.name` 或 `.spec.containers[*].name`）时，此命令非常有用。

```
kubectl get pod ha-nginx-pod -o yaml
```

以下是以 JSON 格式显示当前 Pod 配置的命令：

```
kubectl get pod ha-nginx-pod -o json
```

以下命令仅显示 Pod 名称：

```
kubectl get pod ha-nginx-pod -o name
```

以下是显示 Pod 详细信息（包含一些额外字段，如节点名称）的命令：

```
kubectl get pod ha-nginx-pod -o wide
```

### 排序对象

以下是按 Pod 名称列出所有 Pod 的命令：

```
kubectl get pods --sort-by=.metadata.name
```

以下是按阶段状态列出所有 Pod 的命令：

```
kubectl get pods --sort-by=.status.phase
```

## 工作负载资源命令

以下是获取 `DaemonSet` 的命令：

```
kubectl get daemonsets
kubectl get daemonset
```

以下是删除名为 `ha-daemonset` 的 `DaemonSet` 的命令：

```
kubectl delete daemonset ha-daemonset
```

以下是获取 `StatefulSet` 的命令：

```
kubectl get statefulsets
kubectl get statefulset
```

以下是删除名为 `ha-statefulset` 的 `StatefulSet` 的命令：

```
kubectl delete statefulset ha-statefulset
```

以下是获取 `ReplicaSet` 的命令：

```
kubectl get replicasets
kubectl get replicaset
kubectl get rs
```

以下是删除名为 `ha-replicaset` 的 `ReplicaSet` 的命令：

```
kubectl delete replicaset ha-replicaset
kubectl delete rs/ha-replicaset
```

## 部署命令

以下是列出默认命名空间中运行的所有部署的命令：

```
kubectl get deployments
kubectl get deployment
```

以下是列出任何命名空间中运行的所有部署的命令：

```
kubectl get deployments --all-namespaces
```

以下是列出 `kube-system` 命名空间中运行的所有部署的命令：

```
kubectl get deployments --namespace=kube-system
```

以下是获取名为 `ha-nginx-deployment` 的部署的命令：

```
kubectl get deployment ha-nginx-deployment
```

以下是重启名为 `ha-nginx-deployment` 的部署的命令：

```
kubectl rollout restart deployment ha-nginx-deployment
```

以下是将名为 `ha-nginx-deployment` 的部署的 Pod 数量从两个扩展到四个的命令：

```
kubectl scale --replicas=4 deployment ha-nginx-deployment
```

以下是更新 `ha-nginx-deployment` 部署以设置新镜像版本的命令。此处，`ha-nginx-c-1` 是容器的名称。

```
kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:1.10.2
```

以下是查看名为 `ha-nginx-deployment` 的部署的滚动更新状态的命令：

```
kubectl rollout status deployment ha-nginx-deployment
```

以下是查看名为 `ha-nginx-deployment` 的部署的滚动更新历史的命令：

```
kubectl rollout history deployment ha-nginx-deployment
```

以下是回滚到上一个滚动更新版本的命令。此处，我们将回滚到部署的第二个修订版本。

```
kubectl rollout undo deployment/ha-nginx-deployment --to-revision=2
```

## 任务和定时任务命令

以下是列出默认命名空间中运行的所有任务的命令：

```
kubectl get jobs
kubectl get job
```

以下是列出任何命名空间中运行的所有任务的命令：

```
kubectl get jobs --all-namespaces
```

以下是列出 `kube-system` 命名空间中运行的所有任务的命令：

```
kubectl get jobs --namespace=kube-system
```

以下是获取名为 `ha-nginx-job-hello` 的任务的命令：

```
kubectl get job ha-nginx-job-hello
```

以下是打印名为 `ha-nginx-job-hello` 的任务的日志的命令：

```
kubectl logs job/ha-nginx-job-hello
kubectl logs pod/>>
```

以下是打印任务详细状态信息的命令：

```
kubectl get job ha-nginx-job-hello -o jsonpath={.status}
```

以下是显示名为 `ha-nginx-job-hello` 的任务的详细描述的命令。这些命令输出的末尾会显示事件，这些事件可能对调试有用。

```
kubectl describe job ha-nginx-job-hello
```

以下是删除名为 `ha-nginx-job-hello` 的任务的命令：

```
kubectl delete job ha-nginx-job-hello
kubectl delete job/ha-nginx-job-hello
```

以下是列出默认命名空间中运行的所有定时任务的命令：

```
kubectl get cronjobs
kubectl get cronjob
```

以下是列出任何命名空间中运行的所有定时任务的命令：

```
kubectl get cronjobs --all-namespaces
```

以下是列出 `kube-system` 命名空间中运行的所有定时任务的命令：

```
kubectl get cronjobs --namespace=kube-system
```

以下是获取名为 `ha-nginx-cronjob` 的定时任务的命令：

```
kubectl get cronjob ha-nginx-cronjob
```

以下是显示名为 `ha-nginx-cronjob` 的定时任务的详细描述的命令。这些命令输出的末尾会显示事件，这些事件可能对调试有用。

```
kubectl describe cronjob ha-nginx-cronjob
```

以下是删除名为 `ha-nginx-cronjob` 的定时任务的命令：

```
kubectl delete cronjob ha-nginx-cronjob
kubectl delete cronjob/ha-nginx-cronjob
```



