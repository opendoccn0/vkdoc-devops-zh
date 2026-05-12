# 第 5 章 工作负载

#### 部署策略

在“部署控制器”一节中，你已经看到，当更改新旧 ReplicaSet 的副本数量时，部署控制器提供了不同的**策略**。

##### 重建策略

最简单的策略是**重建**策略：在这种情况下，旧的 ReplicaSet 将缩减到零个副本，当该 ReplicaSet 的所有 Pod 都停止后，新的 ReplicaSet 将扩容到所需的副本数。

该策略会带来以下后果：
- 会有短暂的服务中断，即旧 Pod 停止到新 Pod 启动之间的时间。
- 不需要额外资源来并行运行新旧 Pod。
- 旧版本和新版本不会同时运行。

##### 滚动更新策略

**滚动更新**策略是一种更高级的策略，也是创建部署时的默认策略。此策略的目标是在不停机的情况下，从旧版本更新到新版本。该策略将结合缩减和扩容 ReplicaSet 的能力，以及通过 Service 暴露 Pod 的能力。

你将在第 10 章中看到，Pod 通常通过 Service 进行访问。Service 资源声明了一个端点列表，即通过该 Service 暴露的 Pod 列表。当 Pod **未就绪**无法处理请求时，它们会从 Service 的端点中移除；当它们**就绪**可以处理请求时，则会被添加回来。

Pod 的就绪状态由其容器声明的**就绪探针**的状态决定。如果你没有为容器声明就绪探针，风险在于 Pod 可能在真正就绪之前就被检测为就绪，从而导致流量被发送到仍处于启动阶段的 Pod。

在滚动更新期间，部署控制器一方面会：
- 扩容新版本的副本数量。
- 当副本就绪时，端点控制器会将其添加到 Service 端点中。

另一方面：
- 将旧版本的副本标记为未就绪，以便端点控制器将其从 Service 端点中移除。
- 停止这些副本。

根据流量和可用资源的情况，你可能希望先增加新版本副本的数量，然后再停止旧副本；或者相反，先停止旧副本，再启动新版本副本。为此，部署策略字段中的 `maxSurge` 和 `maxUnavailable` 参数分别指示了可以超出期望副本数和低于期望副本数的副本数量。根据这些值，部署控制器将决定是先启动新版本，还是先停止旧版本。

### 运行任务

`Job` 和 `CronJob` 控制器帮助你运行 Pod，直到它们完成，并且可以基于时间计划来运行。

#### Job 控制器

`Job` 控制器并行运行一个或多个 Pod，并等待特定数量的 Pod 成功终止。

##### 运行单个 Pod 直至完成

最简单的情况是运行单个 Pod 直至其完成。在这种情况下，你需要使用 `spec.template` 声明要运行的 Pod 的模板，然后 `Job` 控制器将根据此模板启动一个 Pod。如果一段时间后，Pod 成功终止（这意味着所有容器以零状态码退出），则该任务被标记为已完成。但如果 Pod 因错误退出，则会重新启动一个新的 Pod，直到 Pod 成功或发生指定次数的错误。重试次数由 `spec.backoffLimit` 的值决定。

以下是一个会运行直至完成的任务示例：
```
apiVersion: batch/v1
kind: Job
metadata:
  name: a-job
spec:
  template:
    spec:
      containers:
      - name: a-job
        image: bash
        command: ["bash", "-c", "sleep 1; exit 0" ]
      restartPolicy: Never
```

几秒钟后，你会看到 Pod 状态为 Completed，任务状态为 succeeded：
```
kubectl get pods
NAME          READY   STATUS      RESTARTS   AGE
a-job-sgd8r   0/1     Completed   0          8s

kubectl get jobs
NAME    COMPLETIONS   DURATION   AGE
a-job   1/1           4s         60s

kubectl get jobs a-job -o yaml
[...]
status:
  completionTime: "2020-08-15T09:19:07Z"
  conditions:
  - lastProbeTime: "2020-08-15T09:19:07Z"
    lastTransitionTime: "2020-08-15T09:19:07Z"
    status: "True"
    type: Complete
  startTime: "2020-08-15T09:19:03Z"
  succeeded: 1
```

现在，这是一个会持续失败的任务示例：
```
apiVersion: batch/v1
kind: Job
metadata:
  name: a-job-failing
spec:
  template:
    spec:
      containers:
      - name: a-job-failing
        image: bash
        command: ["bash", "-c", "sleep 1; exit 1" ]
      restartPolicy: Never
  backoffLimit: 3
```

一段时间后，你可以看到已经启动了四个 Pod（一个初始 Pod 加三次重试），所有这些 Pod 都失败了，并且该任务被标记为失败：
```
kubectl get pods
NAME                   READY   STATUS   RESTARTS   AGE
a-job-failing-92qsj   0/1     Error    0          2m19s
a-job-failing-c5w9x   0/1     Error    0          2m5s
a-job-failing-g4bp9   0/1     Error    0          105s
a-job-failing-nwm4q   0/1     Error    0          2m15s

kubectl get jobs a-job-failing -o yaml
[...]
status:
  conditions:
  - lastProbeTime: "2020-08-15T09:26:14Z"
    lastTransitionTime: "2020-08-15T09:26:14Z"
    message: Job has reached the specified backoff limit
    reason: BackoffLimitExceeded
    status: "True"
    type: Failed
  failed: 4
  startTime: "2020-08-15T09:25:00Z"
```

##### 运行多个 Pod 直到一个完成

如果你使用 `spec.parallelism` 指定了要并行运行的 Pod 数量，但未在 `spec.completions` 中定义完成次数，那么 `Job` 控制器将并行运行此数量的 Pod，直到其中一个成功。在第一个 Pod 成功之前，失败的 Pod 将被其他 Pod 替换。一旦某个 Pod 成功，控制器将等待其他 Pod 终止（无论失败还是成功），并将该 Job 标记为成功。

通过以下示例，该示例并行运行四个 Pod，并随机以错误或成功状态退出，你可以观察控制器的行为：
```
apiVersion: batch/v1
kind: Job
metadata:
  name: a-job
spec:
  template:
    spec:
      containers:
      - name: a-job
        image: bash
        command: ["bash", "-c", "sleep $((RANDOM/1024+1)); exit $((RANDOM/16384))" ]
      restartPolicy: Never
  parallelism: 4

kubectl apply -f job-parallel.yaml && kubectl get pods -w
job.batch/a-job created
NAME          READY   STATUS              RESTARTS   AGE
a-job-aaaaa   0/1     ContainerCreating   0          2s
a-job-bbbbb   0/1     ContainerCreating   0          2s
a-job-ccccc   0/1     ContainerCreating   0          2s
a-job-ddddd   0/1     ContainerCreating   0          3s
a-job-aaaaa   1/1     Running             0          5s
a-job-bbbbb   1/1     Running             0          6s
a-job-ccccc   1/1     Running             0          7s
a-job-ddddd   1/1     Running             0          8s
a-job-bbbbb   0/1     Error               0          12s   # b 失败
a-job-BBBBB   0/1     Pending             0          0s    # B 替换 b
a-job-BBBBB   0/1     ContainerCreating   0          0s
a-job-BBBBB   1/1     Running             0          3s
a-job-aaaaa   0/1     Error               0          19s   # a 失败
a-job-AAAAA   0/1     Pending             0          0s    # A 替换 a
a-job-AAAAA   0/1     ContainerCreating   0          0s
a-job-ddddd   0/1     Completed           0          22s   # d 成功
a-job-AAAAA   1/1     Running             0          3s
a-job-AAAAA   0/1     Error               0          6s    # A 失败，未被替换
a-job-ccccc   0/1     Error               0          29s   # c 失败，未被替换
a-job-BBBBB   0/1     Completed           0          36s   # B 成功
```

##### 运行多个 Pod 直到多个 Pod 完成

你可以使用 `spec.completions` 指定需要成功的 Pod 数量，并使用 `spec.parallelism` 指定最大并行运行的 Pod 数量。


好的，作为高级文档工程师和翻译员，我将严格遵循您的格式要求，将给定的英文文本翻译成中文。


## 第 5 章：工作负载

在所有情况下，并行运行的 Pod 数量绝不会超过尚未完成的完成次数。例如，如果你指定了`completions`为 4 和`parallelism`为 6，控制器将首先启动 4 个 Pod（因为还有 4 个完成次数待完成）。当第一个 Pod 成功时，剩下 3 个完成次数，并且如果已有 3 个 Pod 在运行，控制器将不会启动新的 Pod。

在这个例子中，让我们检查控制器如何针对`parallelism`为 4 和`completions`为 4 的情况进行运作：

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: a-job
spec:
  template:
    spec:
      containers:
      - name: a-job
        image: bash
        command: ["bash", "-c", "sleep $((RANDOM/1024+1)); exit $((RANDOM/16384))" ]
      restartPolicy: Never
  parallelism: 4
  completions: 4
```

`$ kubectl apply -f job-parallel.yaml && kubectl get pods -w`

```
job.batch/a-job created
NAME           READY   STATUS              RESTARTS   AGE
a-job-aaa01   0/1     ContainerCreating   0          1s
a-job-bbb01   0/1     ContainerCreating   0          1s
a-job-ccc01   0/1     ContainerCreating   0          1s
a-job-ddd01   0/1     ContainerCreating   0          1s
a-job-ccc01   1/1     Running             0          5s
a-job-bbb01   1/1     Running             0          5s
a-job-aaa01   1/1     Running             0          7s
a-job-ddd01   1/1     Running             0          9s
a-job-ccc01   0/1     Completed           0          11s  c1 成功
a-job-ddd01   0/1     Completed           0          13s  d1 成功
a-job-aaa01   0/1     Completed           0          17s  a1 成功
a-job-bbb01   0/1     Error               0          28s  b1 失败，由 b2 替换
a-job-bbb02   0/1     Pending             0          0s
a-job-bbb02   0/1     ContainerCreating   0          0s
a-job-bbb02   1/1     Running             0          4s
a-job-bbb02   0/1     Error               0          30s  b2 失败，由 b3 替换
a-job-bbb03   0/1     Pending             0          0s
a-job-bbb03   0/1     ContainerCreating   0          0s
a-job-bbb03   1/1     Running             0          3s
a-job-bbb03   0/1     Completed           0          12s  b3 成功
```

### CronJob 控制器

CronJob 控制器允许你基于时间计划运行 Job。

在创建 CronJob 模板时，两个必需的 `spec` 字段如下：

- `jobTemplate` 是你要按时间计划运行的 Job 的模板。
- `schedule` 是运行 Job 的时间规范，采用 Cron 格式。

`concurrencyPolicy` 指示当上一个 Job 仍在运行时，如何处理新的 Job。可用的值是 `Allow`（允许同时运行多个 Job）、`Forbid`（如果上一个 Job 仍在运行，则跳过新的 Job）和 `Replace`（先取消上一个 Job，再运行新的 Job）。

如果需要临时暂停某个特定的 CronJob 而不删除它，`suspend` 布尔值非常有用。

#### 时间表格式

计划信息由五部分组成，表示执行 Job 的时间：

- 分钟 (0–59)
- 小时 (0–23)
- 月份中的日期 (1–31)
- 月份 (1–12)
- 星期几 (0 – 星期日至 6 – 星期六)

如果你不想限制特定字段，可以使用星号 `*`。符号 `*/n`（其中 `n` 是一个数字）可用于每 `n` 个时间间隔运行一次 Job。你可以用逗号分隔值来指定多个时间间隔。

示例：

- `10 2 * * *` 将每天凌晨 2:10 运行 Job。
- `30 3 * * 0` 将每周日凌晨 3:30 运行 Job。
- `*/15 7,8,9 * * *` 将在上午 7 点到上午 10 点（不含）之间每 15 分钟运行 Job。

## 第 6 章：配置应用程序

应用程序可以通过不同的方式进行配置：

- 向命令传递参数
- 定义环境变量
- 使用配置文件

## 命令参数

我们在第 5 章“容器规格”一节中已经看到，可以使用容器规范的 `Args` 字段来定义命令的参数。

无法通过 `kubectl` 的 `run` 或 `create` 命令以命令式的方式定义命令的参数。

根据镜像的定义，你可能还需要指定 `Command` 值（特别是当 Dockerfile 没有定义 `ENTRYPOINT` 而只定义了 `CMD` 时）。

---

© 2021 Philippe Martin  
P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_6`](https://doi.org/10.1007/978-1-4842-6494-2_6)



你必须在定义容器的模板中指定参数：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 1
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
        command: ["nginx"]
        args: ["-g", "daemon off; worker_priority 10;"]
```

### 环境变量

可以为容器定义环境变量，既可以直接声明其值，也可以从 ConfigMap、Secrets 或已创建的对象（Deployment 等）的字段中引用其值。

### 直接声明值

#### 声明式方式

以声明式方式，你可以在容器的定义中添加环境变量：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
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
        env:
        - name: VAR1
          value: "value1"
        - name: VAR2
          value: "value2"
```

#### 命令式方式

以命令式方式，使用 `kubectl run` 命令，你可以在命令行中定义环境变量：

```
$ kubectl run nginx --image=nginx \
  --env VAR1=value1 \
  --env VAR2=value2
pod/nginx created
```

注意，用于创建 Deployment 的 `kubectl run` 命令变体已被弃用，建议使用 `kubectl create deployment` 命令。遗憾的是，该命令不接受 `--env` 标志。

你可以在创建 Deployment 后，改用 `kubectl set env` 命令来添加环境变量：

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created

$ kubectl set env deployment nginx \
  --env VAR1=value1 \
  --env VAR2=value2
deployment.apps/nginx env updated
```

### 从 ConfigMap 和 Secrets 引用特定值

#### 声明式方式

以声明式方式，在声明环境变量时，你可以逐个指示应从 ConfigMap 或 Secret 中提取值：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: vars
data:
  var1: value1
  var2: value2
---
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  pass1: foo
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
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
        env:
        - name: VAR1
          valueFrom:
            configMapKeyRef:
              key: var1
              name: vars
        - name: VAR2
          valueFrom:
            configMapKeyRef:
              key: var2
              name: vars
        - name: PASS1
          valueFrom:
            secretKeyRef:
              key: pass1
              name: passwords
```

请注意，如果在引用的 ConfigMap 或 Secrets 中找不到引用的键，Deployment 的创建将会失败。如果希望在值不存在时仍能创建 Deployment（在这种情况下，相应的环境变量将不会被定义），你可以使用 `optional` 字段：

```yaml
        - name: PASS2
          valueFrom:
            secretKeyRef:
              key: pass2
              name: passwords
              optional: true
```

#### 命令式方式

以命令式方式，你也可以使用带有 `--from` 和 `--keys` 标志的 `kubectl set env` 命令。在此示例中，你只引用了 ConfigMap 和 Secret 中定义的某些键：

```
$ kubectl create configmap vars \
  --from-literal=var1=value1 \
  --from-literal=var2=value2 \
  --from-literal=var3=value3
configmap/vars created

$ kubectl create secret generic passwords \
  --from-literal=pass1=foo \
  --from-literal=pass2=bar
secret/passwords created

$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created

$ kubectl set env deployment nginx \
  --from=configmap/vars \
  --keys="var1,var2"
deployment.apps/nginx env updated

$ kubectl set env deployment nginx \
  --from=secret/passwords \
  --keys="pass1"
deployment.apps/nginx env updated
```

### 从 ConfigMap 和 Secrets 引用所有值

#### 声明式方式



您还可以将 `ConfigMap` 或 `Secret` 中的所有条目注入为环境变量（在这种情况下，您也可以使用可选字段来指示即使引用的 `ConfigMap` 或 `Secret` 不存在，操作也应成功）：

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: vars
data:
  var1: value1
  var2: value2
---
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  pass1: foo
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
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
        envFrom:
        - configMapRef:
            name: vars
        - secretRef:
            name: passwords
        - secretRef:
            name: notfound
          optional: true
```

#### 命令式形式

以命令式操作，你也可以使用带有 `--from` 标志的 `kubectl set env` 命令：

```
$ kubectl create configmap vars \
  --from-literal=var1=value1 \
  --from-literal=var2=value2
configmap/vars created

$ kubectl create secret generic passwords \
  --from-literal=pass1=foo
secret/passwords created

$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created

$ kubectl set env deployment nginx \
  --from=configmap/vars
deployment.apps/nginx env updated

$ kubectl set env deployment nginx \
  --from=secret/passwords
deployment.apps/nginx env updated
```

### 引用 Pod 字段的值

以声明式形式，可以引用 Pod 某些字段的值：

* `metadata.name`
* `metadata.namespace`
* `metadata.uid`
* `spec.nodeName`
* `spec.serviceAccountName`
* `status.hostIP`
* `status.podIP`

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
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
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: POD_UID
          valueFrom:
            fieldRef:
              fieldPath: metadata.uid
        - name: POD_NODENAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: POD_SERVICEACCOUNTNAME
          valueFrom:
            fieldRef:
              fieldPath: spec.serviceAccountName
        - name: POD_HOSTIP
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: POD_PODIP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
```

应用此模板后，你可以检查容器中环境变量的值：

```
$ kubectl exec -it nginx-xxxxxxxxxx-yyyyy bash -- -c "env | grep POD_"
```

### 引用容器资源字段的值

以声明式形式，可以引用容器的资源请求和限制值。你可以使用 divisor 字段将值除以指定的除数：

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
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
            cpu: "500m"
            memory: "500Mi"
          limits:
            cpu: "1"
            memory: "1Gi"
        env:
        - name: M_CPU_REQUEST
          valueFrom:
            resourceFieldRef:
              resource: requests.cpu
              divisor: "0.001"
        - name: MEMORY_REQUEST
          valueFrom:
            resourceFieldRef:
              resource: requests.memory
        - name: M_CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              resource: limits.cpu
              divisor: "0.001"
        - name: MEMORY_LIMIT
          valueFrom:
            resourceFieldRef:
              resource: limits.memory
```

变量将获得以下值：

```
M_CPU_REQUEST=500
MEMORY_REQUEST=524288000
M_CPU_LIMIT=1000
MEMORY_LIMIT=1073741824
```

### 来自 ConfigMap 的配置文件

可以将 `ConfigMap` 的内容挂载到容器文件系统中。

挂载的 `ConfigMap` 的每个键/值对将成为挂载目录中的一个文件名及其内容。

例如，你可以用声明式形式创建这个 `ConfigMap`：

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: config
data:
  nginx.conf: |
    server {
        location / {
            root /data/www;
        }
        location /images/ {
            root /data;
        }
    }
```

或者用命令式形式：

```
$ cat > nginx.conf <<EOF
server {
```



