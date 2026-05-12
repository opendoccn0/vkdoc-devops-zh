# 格式要求

### 运行时类

需要指定特定的运行时类（`runtimeClassName`）。

它们还将用于优先处理一个 Pod 相对于其他 Pod（`priorityClassName` 和 `priority`）。

- **生命周期**字段有助于定义 Pod 是否应在终止后重启（`restartPolicy`），并微调终止 Pod 容器中运行进程被终止的周期（`terminationGracePeriodSeconds`），或运行中的 Pod 在未终止时将被停止的周期（`activeDeadlineSeconds`）。它们还有助于定义 Pod 的就绪状态（`readinessGates`）。
- **主机名和名称解析**字段有助于定义 Pod 的主机名（`hostname`）和部分 FQDN（`subdomain`），在容器的 `/etc/hosts` 文件中添加主机（`hostAliases`），微调容器的 `/etc/resolv.conf` 文件（`dnsConfig`），并定义 DNS 配置的策略（`dnsPolicy`）。
- **主机命名空间**字段有助于指示 Pod 是否必须对网络（`hostNetwork`）、PID（`hostPID`）和 IPC（`hostIPC`）使用主机命名空间，以及容器是否共享相同的（非主机）进程命名空间（`shareProcessNamespace`）。

## 第五部分：工作负载

- **服务账户**字段通过为 Pod 分配特定的服务账户（`serviceAccountName`）或禁用默认服务账户的自动挂载（`automountServiceAccountToken`），用于向 Pod 授予特定权限。
- **安全上下文**字段（`securityContext`）有助于在 Pod 级别定义各种安全属性和常见容器设置。

### 容器规格

Pod 定义的一个重要部分是其所包含容器的定义。

我们可以将容器字段分为两部分。第一部分包含与容器运行时相关的字段（镜像、入口点、端口、环境变量和卷）；第二部分包含将由 Kubernetes 系统处理的字段。

与容器运行时相关的字段如下：

- **镜像**字段定义容器的镜像（`image`）以及拉取镜像的策略（`imagePullPolicy`）。
- **入口点**字段定义入口点的命令（`command`）和参数（`args`）及其工作目录（`workingDir`）。
- **端口**字段（`ports`）定义要从容器暴露的端口列表。
- **环境变量**字段有助于定义将在容器中导出的环境变量，可以直接定义（`env`），也可以通过引用 ConfigMap 或 Secret 值来定义（`envFrom`）。
- **卷**字段定义要挂载到容器中的卷，无论是文件系统卷（`volumeMounts`）还是原始块卷（`volumeDevices`）。

与 Kubernetes 相关的字段如下：

- **资源**字段（`resources`）有助于定义容器的资源需求和限制。
- **生命周期**字段有助于定义生命周期事件的处理程序（`lifecycle`），参数化终止消息（`terminationMessagePath` 和 `terminationMessagePolicy`），并定义用于检查容器存活状态（`livenessProbe`）和就绪状态（`readinessProbe`）的探针。
- **安全上下文**字段有助于在容器级别定义各种安全属性和常见容器设置。
- **调试**字段是非常专门的字段，主要用于调试目的（`stdin`、`stdinOnce` 和 `tty`）。

### Pod 控制器

尽管 Pod 是 Kubernetes 架构的核心，但它很少单独使用。通常，您会使用控制器结合特定策略来运行 Pod。

处理 Pod 的不同控制器如下：

- `ReplicaSet`：确保在任何给定时间运行指定数量的 Pod 副本。
- `Deployment`：支持对 Pod 和 ReplicaSet 进行声明式更新。
- `StatefulSet`：管理 Pod 和 ReplicaSet 的更新，同时处理有状态资源。
- `DaemonSet`：确保所有（或某些）节点运行一个 Pod 副本。
- `Job`：启动 Pod 并确保它们完成。
- `CronJob`：根据基于时间的计划创建一个 Job。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成高质量的中文。


在 Kubernetes 中，所有控制器都遵循**调谐循环（Reconcile Loop）**原则：控制器持续**监视**一些感兴趣的对象，以便能够检测集群的实际状态（集群中运行的对象）是否满足控制器负责的不同对象的规格，并相应地调整集群。

让我们仔细看看 `ReplicaSet` 和 `Deployment` 控制器的工作原理。

#### ReplicaSet 控制器

`ReplicaSet` 的字段如下：

- `replicas` 表示您想要的选择的 Pod 副本数量。
- `selector` 定义您希望 `ReplicaSet` 控制器管理的 Pod。
- `template` 是当控制器检测到副本不足时用于创建新 Pod 的模板。
- `minReadySeconds` 表示控制器在 Pod 启动且未失败后，等待将其视为就绪状态的秒数。

`ReplicaSet` 控制器持续**监视**具有 `selector` 指定标签的 Pod。在任何给定时间，如果具有这些标签的实际运行 Pod 数量：

- **大于**请求的 `replicas`，一些 Pod 将被终止以满足副本数量。请注意，被终止的 Pod 不一定是 `ReplicaSet` 控制器创建的 Pod。
- **小于**请求的 `replicas`，将使用指定的 Pod 模板创建新 Pod 以满足副本数量。请注意，为避免 `ReplicaSet` 控制器循环创建 Pod，指定的 `template` 必须创建一个能被指定 `selector` 选中的 Pod（这就是为什么您必须在 `selector.matchLabels` 和 `template.metadata.labels` 字段中设置相同标签的原因）。

请注意：

- `ReplicaSet` 的 `selector` 字段是不可变的。
- 更改 `ReplicaSet` 的 `template` 不会立即生效，它只会影响在此更改之后创建的 Pod。
- 更改 `replicas` 字段会立即触发 Pod 的创建或终止。

#### Deployment 控制器

`Deployment` 的字段如下：

- `replicas` 表示请求的副本数量。
- `selector` 定义您希望 `Deployment` 控制器管理的 Pod。
- `template` 是为 Pod 请求的模板。
- `minReadySeconds` 表示控制器在 Pod 启动且未失败后，等待将其视为就绪状态的秒数。
- `strategy` 是指在更改先前和当前活跃的 `ReplicaSet` 的副本数量时应用的策略。
- `revisionHistoryLimit` 是保留供将来使用的 `ReplicaSet` 数量。
- `paused` 表示 `Deployment` 是否处于活动状态。
- `progressDeadlineSeconds` 表示部署进度截止的秒数。

`Deployment` 控制器持续**监视**具有请求的 `selector` 的 `ReplicaSet`。在这些 `ReplicaSet` 中：

- 如果存在具有请求的 `template` 的 `ReplicaSet`，控制器将确保该 `ReplicaSet` 的 `replicas` 数量等于请求的 `replicas` 数量（通过使用请求的 `strategy`），并且 `minReadySeconds` 等于请求的值。
- 如果不存在具有请求的 `template` 的 `ReplicaSet`，控制器将创建一个具有请求的 `replicas`、`selector`、`template` 和 `minReadySeconds` 的新 `ReplicaSet`。
- 对于具有不匹配 `template` 的 `ReplicaSet`，控制器将确保其 `replicas` 数量设置为零（通过使用请求的 `strategy`）。

请注意：

- `Deployment` 的 `selector` 字段是不可变的。
- 更改 `Deployment` 的 `template` 字段会立即：
    - 触发创建新的 `ReplicaSet`（如果不存在具有请求的 `selector` 和 `template` 的 `ReplicaSet`）
    - 或者更新与请求的 `selector` 和 `template` 匹配的现有 `ReplicaSet`，设置其 `replicas` 为请求值（使用 `strategy`）
    - 或者其他 `ReplicaSet` 的 `replicas` 数量设置为零
- 更改 `Deployment` 的 `replicas` 或 `minReadySeconds` 字段会立即更新相应 `ReplicaSet`（具有请求 `template` 的那个）的对应值。



### 使用 Deployment 进行更新与回滚

使用此方法，`Deployment` 控制器管理一系列 `ReplicaSet`，每个 `ReplicaSet` 对应 Pod 模板的一个修订版本。当前活动的 `ReplicaSet` 是其副本数大于零的那个，而其他修订版本的副本数被设置为零。

这样，您可以通过将 Pod 模板从一个修订版本切换到另一个修订版本来实现版本间的切换（例如回滚）。

## 更新与回滚

首先，借助 `Deployment` 部署一个 nginx 服务器的镜像：

```bash
$ kubectl create deployment nginx --image=nginx:1.10
deployment.apps/nginx created
```

`kubectl rollout` 命令提供了多个子命令来操作 `Deployment`。

子命令 `status` 用于查看 `Deployment` 的状态：

```bash
$ kubectl rollout status deployment nginx
deployment "nginx" successfully rolled out
```

子命令 `history` 用于查看 `Deployment` 的修订历史。当前 `Deployment` 处于第一个修订版本：

```bash
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
```

我们现在将 nginx 的镜像更新为 1.11 版本。一种方法是使用 `kubectl set image` 命令：

```bash
$ kubectl set image deployment nginx nginx=nginx:1.11
deployment.extensions/nginx image updated
```

通过 `history` 子命令可以看到 `Deployment` 现在处于第二个修订版本：

```bash
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

默认情况下，`CHANGE-CAUSE` 字段为空。可以通过 `--record` 标志记录用于创建 rollout 的命令：

```bash
$ kubectl set image deployment nginx nginx=nginx:1.12 --record
deployment.apps/nginx image updated
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         kubectl set image deployment nginx nginx=nginx:1.12 --record=true
```

或者在 rollout 之后通过设置 `kubernetes.io/change-cause` 注解来实现：

```bash
$ kubectl set image deployment nginx nginx=nginx:1.13
deployment.apps/nginx image updated
$ kubectl annotate deployment nginx \
  kubernetes.io/change-cause="update to revision 1.13" \
  --record=false --overwrite=true
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         kubectl set image deployment nginx nginx=nginx:1.12 --record=true
4         update to revision 1.13
```

也可以直接编辑 `Deployment` 的规格：

```bash
$ kubectl edit deployment nginx
```

在您喜欢的编辑器打开后，可以添加一个名为 `FOO=bar` 的环境变量到容器的规格中：

```yaml
[...]
spec:
  containers:
  - image: nginx:1.13
    env:
    - name: FOO
      value: bar
[...]
```

保存模板并退出编辑器后，新的修订版本就会部署。验证新的 Pod 是否包含此环境变量：

```bash
$ kubectl describe pod -l app=nginx
[...]
Environment:
  FOO:  bar
[...]
```

为这次发布设置一个变更原因并查看历史：

```bash
$ kubectl annotate deployment nginx \
  kubernetes.io/change-cause="add FOO environment variable" \
  --record=false --overwrite=true
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         kubectl set image deployment nginx nginx=nginx:1.12 --record=true
4         update to revision 1.13
5         add FOO environment variable
```

现在使用 `undo` 子命令回滚上一次 rollout：

```bash
$ kubectl rollout undo deployment nginx
deployment.apps/nginx rolled back
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         kubectl set image deployment nginx nginx=nginx:1.12 --record=true
5         add FOO envvar
6         update to revision 1.13
```

可以看到我们切换回了第四次发布（该版本从列表中消失，并被重命名为第六个修订版本）。

也可以回滚到特定的修订版本，例如再次使用 `nginx:1.12` 镜像：

```bash
$ kubectl rollout undo deployment nginx --to-revision=3
```



`deployment.apps/nginx rolled back`

`kubectl rollout history deployment nginx`

```
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
5         add FOO envvar
6         update to revision 1.13
7         kubectl set image deployment nginx nginx=nginx:1.12 --record=true
```

最后，你可以通过以下命令验证每个版本对应一个 ReplicaSet：`kubectl get replicaset`

```
NAME               DESIRED   CURRENT   READY   AGE
nginx-65c8969d67   0         0         0       58m
nginx-68b47b4d58   0         0         0       62m
nginx-7856959c59   1         1         1       62m
nginx-84c7fd7848   0         0         0       62m
nginx-857df58577   0         0         0       62m
```

