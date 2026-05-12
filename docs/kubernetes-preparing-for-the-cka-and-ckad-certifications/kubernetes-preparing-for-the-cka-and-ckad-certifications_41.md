# exit
```

### 服务（Service）调试

Kubernetes 的一项重要职责是使用 Service 和 Ingress 资源暴露 Pod。

在本例中，您将运行两个 nginx 副本，并通过一个 Service 使其可用：

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl scale deployment/nginx --replicas=2
deployment.apps/nginx scaled
$ kubectl expose deployment nginx --port=80
service/nginx exposed
```

如果一切顺利，Service 应能暴露这两个 Pod（在这种情况下，对 Service 的请求会在两个 Pod 之间进行负载均衡）。



## 验证 Service 暴露的后端

要确认 Service 暴露了两个后端，您可以检查 Endpoints 资源：

```bash
kubectl get endpoints nginx
```

输出：

```
nginx 10.244.43.43:80,10.244.43.45:80 6s
```

该信息也可以通过 `kubectl describe service` 命令获取：

```bash
kubectl describe service nginx
```

输出：

```
Name:              nginx
Namespace:         default
Labels:            app=nginx
Annotations:       <none>
Selector:          app=nginx
Type:              ClusterIP
IP:                10.103.237.61
Port:              <unset>  80/TCP
TargetPort:        80/TCP
Endpoints:         10.244.43.43:80,10.244.43.45:80
Session Affinity:  None
Events:            <none>
```

上述命令显示 Service 暴露了两个 IP 地址。您可以使用以下命令验证这些地址是否与两个 nginx Pod 的地址匹配（注意 `-o wide` 选项会显示更多信息，包括 Pod 的 IP 地址）：

```bash
kubectl get pods -l app=nginx -o wide
```

输出：

```
NAME                     READY   STATUS    RESTARTS   AGE   IP               [...]
nginx-f89759699-b7lsq   1/1     Running   0          1m16s 10.244.43.45     [...]
nginx-f89759699-l4f7c   1/1     Running   0          1m38s 10.244.43.43     [...]
```

### 日志记录

容器必须将日志输出到标准输出（`stdout`）或标准错误（`stderr`）流，才能在 Kubernetes 基础设施内获取日志。

您可以使用 `kubectl logs` 命令显示特定 Pod 的日志：

```bash
kubectl logs nginx
```

输出：

```
127.0.0.1 - - [01/Feb/2020:17:05:58 +0000] "GET / HTTP/1.1" 200
612 "-" "curl/7.58.0" "-"
```

或显示一组通过标签选择的 Pod 的日志（使用 `--prefix` 区分不同 Pod）：

```bash
kubectl logs -l app=nginx --prefix
```

输出：

```
[pod/nginx-86c57db685-cqm6c/nginx] 127.0.0.1 - - [01/
Feb/2020:17:45:14 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/7.58.0" "-"
[pod/nginx-86c57db685-5f73p/nginx] 127.0.0.1 - - [01/
Feb/2020:17:45:17 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/7.58.0" "-"
```

`logs` 命令的其他可用标志如下：

- `--follow`（简写 `-f`）允许跟踪日志流；使用 `Ctrl-C` 停止。
- `--previous`（简写 `-p`）允许查看前一个容器的日志，这在容器崩溃且您想查看导致崩溃的错误时非常有用。
- `--container=name`（简写 `-c name`）显示特定容器的日志，而 `--all-containers` 显示所有容器的日志。
- `--timestamps` 在每行开头显示日志的时间戳。

#### 节点级日志记录

默认情况下，Pod 的日志存储在运行该 Pod 的节点上。当使用 `kubeadm` 部署集群时，日志可以在 `/var/log/pods` 目录中找到。集群管理员有责任为这些日志安装日志轮转机制。

#### 使用节点日志代理进行集群级日志记录

在节点级别收集的日志可以导出到外部日志后端（如 syslog、StackDriver、Elastic 等）。`fluentd` 是一个日志代理，您可以将其部署在每个节点上，用于收集日志并将其发送到日志后端。您可以使用 DaemonSet 或节点系统上的专用服务来部署 `fluentd`。

#### 使用 Sidecar 将日志重定向到 stdout

如果您的应用程序无法将日志输出到 `stdout` 或 `stderr`，而只能输出到文件，您可以运行一个 sidecar 容器来读取这些日志文件并将其流式传输到自己的 `stdout`。这样，日志在节点级别变得可用，并且可以通过 `kubectl logs` 查看，并通过日志代理导出。

### 监控

您可以使用 `kubectl top` 命令来监控集群节点和 Pod。

要使用此命令，您首先需要在集群上安装 Metrics Server。您可以按照第 7 章的说明进行安装。

然后，您可以运行以下命令获取每个节点和 Pod 的 CPU 及内存使用情况：

```bash
kubectl top nodes
```

输出：

```
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
controller   180m         18%    1391Mi          38%
worker-0     83m          8%     1294Mi          36%
```

```bash
kubectl top pods
```

输出：

```
NAME                     CPU(cores)   MEMORY(bytes)
nginx-d9bc977d8-2bf2g   0m           2Mi
```



#### Metrics Server 与 `kubectl top` 命令

`Metrics Server` 和 `kubectl top` 命令仅能提供一组有限的短期指标。建议安装完整的监控解决方案。

## 第 14 章：可观测性

#### 使用 Prometheus 进行监控

**Prometheus**（prometheus.io）是一个由 CNCF 毕业的完整监控与告警解决方案。Prometheus 系统主要由以下部分组成：

- 一个用于抓取并存储时间序列数据的服务器
- 用于对应用程序代码进行埋点的客户端库
- 用于导出主机指标的节点导出器
- 用于处理告警的告警管理器

服务器（一个有状态应用）会定期拉取节点和应用程序组件，抓取包含监控指标的时间序列数据，并将这些数据保存到其数据库中。

应用程序开发人员负责借助 Prometheus 提供的客户端库暴露待监控的指标。这些指标通常通过 `/metrics` 端点暴露。

集群管理员负责在集群节点上部署节点导出器，它将自动暴露主机的指标。

告警管理器用于基于一个或多个收集到的指标创建和配置告警。

**Grafana** 仪表板（grafana.com）是 Prometheus 的伴侣工具，它将帮助你以图形方式展示和探索你的指标。

## 第 15 章：升级集群

升级 Kubernetes 集群分两个阶段进行。首先升级控制平面节点，然后升级工作节点。可以升级到下一个次要版本，也可以升级到同一次要版本中的任意其他补丁版本。例如，当你的集群使用 `1.18.6` 版本时，你可以升级到 `1.18.p`（其中 `p >= 7`）以及 `1.19.x`（无论 `x` 为何值），但不能升级到 `1.20.x`。

由于控制平面和工作节点都运行在主机系统上，你还需要升级这些系统。你将了解如何准备集群，以便在不中断应用程序的情况下执行这些操作。

最后，你将了解如何备份和恢复集群证书及数据。

### 升级控制器

首先，安装所需版本的 `kubeadm`：

```bash
$ gcloud compute ssh controller
Welcome to controller
$ sudo apt update && apt-cache policy kubeadm
$ sudo apt update && \
  sudo apt-get install \
  -y --allow-change-held-packages \
  kubeadm=1.19.0-00
```

© Philippe Martin 2021
P. Martin, *Kubernetes*, https://doi.org/10.1007/978-1-4842-6494-2_15

排空控制器节点：

```bash
$ kubectl drain controller --ignore-daemonsets \
  --delete-local-data
node/controller evicted
```

检查可能的升级方案：

```bash
$ sudo kubeadm upgrade plan
[...]
Components that must be upgraded manually after you have
upgraded the control plane \
with 'kubeadm upgrade apply':

COMPONENT          CURRENT   AVAILABLE
Kubelet            3 x v1.18.6   v1.19.0

Upgrade to the latest stable version:

COMPONENT            CURRENT   AVAILABLE
API Server           v1.18.6   v1.19.0
Controller Manager   v1.18.6   v1.19.0
Scheduler            v1.18.6   v1.19.0
Kube Proxy           v1.18.6   v1.19.0
CoreDNS              1.6.7     1.6.7
Etcd                 3.4.3     3.4.3-0

You can now apply the upgrade by executing the following command: kubeadm upgrade apply v1.19.0
```

会显示多种可能性：一种升级到系列的最新版本，另一种升级到所使用的 `kubeadm` 版本可用的最新稳定版本。

在上述屏幕中，仅显示了升级到最新稳定版本的方案。

让我们开始升级：

```bash
$ sudo kubeadm upgrade apply v1.19.0
[...]
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.19.0".
Enjoy!
```

使节点再次可调度：

```bash
$ kubectl uncordon controller
node/controller uncordoned
```

在控制器上升级 `kubelet` 和 `kubectl`：

```bash
$ sudo apt-get update && \
  sudo apt-get install \
  -y --allow-change-held-packages \
  kubelet=1.19.0-00 kubectl=1.19.0-00

$ sudo apt-mark hold kubelet kubectl
```



此时，控制节点应显示最新版本：`$ kubectl get nodes`

```
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   13d   v1.19.0
worker-0     Ready    <none>   13d   v1.18.6
worker-1     Ready    <none>   13d   v1.18.6
```

## 第 15 章 升级集群

### 升级工作节点

对每个工作节点重复以下步骤。

首先，从你的机器上腾空该节点：

`$ kubectl drain worker-0 --ignore-daemonsets`

```
node/worker-0 cordoned
node/worker-0 drained
```

然后，连接到该节点并安装所需版本的 `kubeadm`：

`$ gcloud compute ssh worker-0`

```
Welcome to worker-0
```

`$ sudo apt update && \`  
`sudo apt-get install \`  
`-y --allow-change-held-packages \`  
`kubeadm=1.19.0-00`

`$ sudo apt-mark hold kubeadm`

`$ kubeadm version -o short`

```
v1.19.0
```

升级该节点：

`$ sudo kubeadm upgrade node`

```
[...]
[upgrade] The configuration for this node was successfully updated!
```

在节点上升级 `kubelet` 和 `kubectl`：

`$ sudo apt-get update && \`  
`sudo apt-get install \`  
`-y --allow-change-held-packages \`  
`kubelet=1.19.0-00 kubectl=1.19.0-00`

`$ sudo apt-mark hold kubelet kubectl`

从你的机器上，让该节点重新可以调度：

`$ kubectl uncordon worker-0`

```
node/worker-0 uncordoned
```

升级完所有工作节点后，你应该能在集群的每个节点上看到最新的版本：

`$ kubectl get nodes`

```
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   13d   v1.19.0
worker-0     Ready    <none>   13d   v1.19.0
worker-1     Ready    <none>   13d   v1.19.0
```

### 升级操作系统

如果为了维护（例如，内核或硬件升级）需要重启集群节点的主机，你首先需要**腾空**该节点：`$ kubectl drain $NODENAME --ignore-daemonsets`

```
node/nodename drained
```

腾空节点将产生两个效果：
- 从此节点驱逐所有 Pod，所有由 ReplicaSet 控制的 Pod 会在另一节点上重新调度。
- 使此节点不可调度，因此在维护期间，不会有新的 Pod 被调度到此节点上。

现在你可以安全地对操作系统或硬件进行维护操作。

维护结束后，你可以**取消隔离**该节点，使其重新变为可调度：

`$ kubectl uncordon $NODENAME`

```
node/nodename uncordoned
```

### 备份集群

在集群安装后，备份 `/etc/kubernetes/pki/ca.crt` 和 `/etc/kubernetes/pki/ca.key` 文件。

定期使用以下命令创建 `etcd` 数据库的快照：

```
$ kubectl exec -it -n kube-system etcd-controller \
  sh -- -c "ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --cacert /etc/kubernetes/pki/etcd/server.crt \
  --cert /etc/kubernetes/pki/etcd/ca.crt \
  --key /etc/kubernetes/pki/etcd/ca.key"
```

```
Snapshot saved at snapshot.db
```

`$ kubectl cp -n kube-system etcd-controller:snapshot.db snapshot.db`

### 恢复集群

按照第 1 章 的步骤重新安装控制器，并在运行 `kubeadm init` 之前停止。

将 `ca.crt` 和 `ca.key` 复制到 `/etc/kubernetes/pki`，并恢复正确的权限：

`# ls -l /etc/kubernetes/pki/`

```
total 8
-rw-r--r-- 1 root root 1025 Feb 1 10:43 ca.crt
-rw------- 1 root root 1675 Feb 1 10:43 ca.key
```

将 `snapshot.db` 放置在 `/mnt` 中，然后运行：

```
$ docker run --rm \
  -v '/mnt:/backup' \
  -v '/var/lib/etcd:/var/lib/etcd' \
  --env ETCDCTL_API=3 \
  'k8s.gcr.io/etcd-amd64:3.1.12' \
  /bin/sh -c \
  "etcdctl snapshot restore /backup/snapshot.db ; mv /default.etcd/member/ /var/lib/etcd/"
```

再次安装控制平面：

`$ gcloud config set compute/zone us-west1-c  # 或你选择的区域`

```
Updated property [compute/zone].
```

`$ KUBERNETES_PUBLIC_ADDRESS=$(gcloud compute instances describe controller \`  
`  --zone $(gcloud config get-value compute/zone) \`  
`  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')`

`$ sudo kubeadm init \`  
`  --pod-network-cidr=10.244.0.0/16 \`  
`  --ignore-preflight-errors=NumCPU \`  
`  --apiserver-cert-extra-sans=$KUBERNETES_PUBLIC_ADDRESS`



`--ignore-preflight-errors=DirAvailable--var-lib-etcd`

## 第 16 章：命令行工具

### `kubectl`

`kubectl` 是用于操作 Kubernetes 集群的命令行工具。你可以用它来创建应用资源和集群资源、与运行中的容器交互，以及管理集群。

#### `kubectl completion`

该命令输出用于启用 `kubectl` 命令自动补全的 shell 代码。最简单的用法是“加载”其输出，从而使当前 shell 会话获得自动补全功能：

```
$ source <(kubectl completion bash)
```

或者，如果使用 `zsh` shell：

```
$ source <(kubectl completion zsh)
```

运行 `kubectl completion --help` 可获取如何永久安装自动补全功能的说明。

© Philippe Martin 2021  
P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_16`](https://doi.org/10.1007/978-1-4842-6494-2_16)

### 管理 `kubeconfig` 文件

`kubectl` 和其他 Kubernetes 程序通过 *kubeconfig* 文件获取连接到 Kubernetes 集群所需的凭证。该文件默认在 `$HOME/.kube/config` 路径下查找。可以通过 `--kubeconfig` 标志或定义 `KUBECONFIG` 环境变量来使用其他文件。

`KUBECONFIG` 的值是一个以冒号分隔的配置文件路径列表，例如：

`/etc/kubernetes/config:$HOME/.kube/config`

当定义多个路径时，`kubectl` 会**合并**这些不同的文件（在内存中），并将结果作为一个配置文件使用。

一个 `kubeconfig` 文件由以下部分组成：

- **集群信息列表**（证书、API URL）
- **用户凭证列表**
- **上下文列表**，每个上下文引用现有的集群、用户和默认命名空间
- **当前上下文**，指向上下文列表中的某个特定上下文

#### `kubectl config`

该命令提供子命令来编辑集群列表、用户和上下文集，以及切换当前上下文：

- `get-clusters`、`set-cluster`、`delete-cluster` 用于编辑集群信息。
- `set-credentials` 用于编辑用户凭证。
- `get-contexts`、`set-context`、`delete-context`、`rename-context` 用于编辑上下文。
- `set` 和 `unset` 是通用子命令，用于编辑 `kubeconfig` 文件的任何字段。
- `current-context` 用于获取当前上下文的名称。
- `use-context` 用于设置当前上下文的名称。
- `view` 用于查看该命令可见的 `kubeconfig` 信息（取决于 `--kubeconfig` 标志和 `KUBECONFIG` 环境变量），尤其适用于查看合并多个配置文件后的结果，或结合 `--minify` 获取当前上下文所需的信息。

### 通用命令

#### `kubectl apply`

大多数 `kubectl` 命令以*命令式*模式使用。而 `apply` 命令则相反，以*声明式*模式使用，用于*应用* YAML/JSON 模板，即根据 YAML 或 JSON 文件中的定义向集群 API 声明资源。

#### `kubectl get`

获取资源的表格形式列表，或使用 `-o yaml` 标志获取其完整定义。

#### `kubectl delete`

删除一个或一组资源。

#### `kubectl edit`

在首选编辑器中以交互方式编辑资源定义（你可以修改 `EDITOR` 环境变量来更改编辑器）。

#### `kubectl create namespace`

创建一个新的命名空间。

### 创建应用资源

#### 创建和参数化工作负载

##### `kubectl run`

部署一个新的工作负载。该命令的大多数形式已被弃用。唯一未被弃用的形式是部署一个包含单个容器的 Pod：

`kubectl run podname --image=imagename`

可用标志用于设置容器的特定字段：镜像拉取策略、环境变量、端口、资源请求和限制。`dry-run=client -o yaml` 选项非常有用，可以输出 Pod 的声明式形式，以便后续编辑并用 `kubectl apply` 应用。

##### `kubectl create deployment`

以最简单的形式创建 Deployment：`kubectl create deployment nginx --image=nginx`。没有可用的标志来参数化 Deployment。



# 第 16 章 命令行工具

`dry-run=client -o yaml` 可用于输出 Deployment 的声明式形式，方便后续编辑并通过 `kubectl apply` 应用。

`set` 和 `scale` 命令可用于对 Deployment 进行参数化设置。

##### `kubectl create cronjob`

基于镜像和时间表创建 CronJob。你还可以指定传递给容器的命令和参数，这在使用类似 `busybox` 的通用镜像时非常有用：

```
kubectl create cronjob pinghost --image=busybox \
  --schedule="10 * * * *" \
  -- sh -c 'ping -c 1 myhost'
```

使用 `man 5 crontab` 可以获取 `--schedule` 标志的规范说明。

`dry-run=client -o yaml` 可用于输出 CronJob 的声明式形式，方便后续编辑并通过 `kubectl apply` 应用。

##### `kubectl create job`

执行一个任务。有两种可用形式：

- 基于镜像及可选命令创建任务（与 `create cronjob` 命令非常相似，但仅用于单个任务）：

```
kubectl create job pinghost --image=busybox \
  -- sh -c 'ping -c 1 myhost'
```

- 基于现有 CronJob 创建任务，绕过 CronJob 的时间表：

```
kubectl create job pinghost --from=cronjob/pinghost
```

#### `kubectl scale`

将适用的资源（Deployment、ReplicaSet、StatefulSet）扩展到指定的副本数。通过类型/名称、标签选择器或文件来选择要扩缩容的资源。可以指定一些前提条件：当前副本数和资源版本。

#### `kubectl autoscale`

为适用的资源（Deployment、ReplicaSet、StatefulSet）创建自动扩缩器。通过类型/名称或文件来选择要自动扩缩容的资源。重要的标志包括 `--min`、`--max` 和 `--cpu-percent`，用于指定副本数的限制以及触发资源扩缩容的**平均** CPU 百分比。

#### `kubectl rollout`

用于对适用资源（Deployment、DaemonSet、StatefulSet）进行滚动更新和回滚的一系列命令。详见第 5 章“更新与回滚”一节。

### 配置工作负载

#### `kubectl create configmap`

创建 ConfigMap 资源，获取键值对：

- 从环境变量风格的文件（`--from-env-file`）：键和值将从文件中提取

```
