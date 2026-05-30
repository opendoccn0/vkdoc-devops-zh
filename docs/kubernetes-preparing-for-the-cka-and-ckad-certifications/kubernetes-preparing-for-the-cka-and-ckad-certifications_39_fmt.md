# auto-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: disk-rwo-10g
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

`kubectl apply -f auto-pvc.yaml`

```
persistentvolumeclaim/disk-rwo-10g created
```

`kubectl get pvc`

```
NAME            STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
disk-rwo-10g   Bound    pvc-[...] 10Gi       RWO            standard       3s
```

`kubectl get pv`

```
NAME        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                     STORAGECLASS   REASON   AGE
pvc-[...]   10Gi       RWO            Delete           Bound    default/disk-rwo-10g      standard                3s
```

你可以看到，一旦创建了声明，一个 PV 资源就会被创建。

现在你可以使用这个声明来部署一个 Pod：

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app: box
  name: box
spec:
  serviceName: box
  selector:
    matchLabels:
      app: box
  template:
    metadata:
      labels:
        app: box
    spec:
      containers:
      - image: busybox
        name: box
        volumeMounts:
        - name: data
          mountPath: /mnt
        command:
        - sh
        - -c
        - "sleep $((10**10))"
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: disk-rwo-10g
          readOnly: false
```

当你不再需要这个持久卷时，可以通过删除声明来释放它：

`kubectl delete pvc disk-rwo-10g`

```
persistentvolumeclaim "disk-rwo-10g" deleted
```

`kubectl get pv`

```
No resources found in default namespace.
```

### 清理

删除之前部署的 Kubernetes 集群：

```bash
gcloud beta container clusters delete "kluster" \
--project $(gcloud config get-value project) \
--zone $(gcloud config get-value compute/zone)
```

# 第 13 章 多容器 Pod 设计模式

Pod 是 Kubernetes 集群中可部署的最小单元。一个 Pod 可以包含一个或多个容器。

当一个 Pod 包含多个容器时，这些容器共享网络和存储资源。

包含多个容器的单个 Pod 必须谨慎使用。只有当这些容器紧密耦合，并且其中一个容器是主容器而其他容器辅助它时，才应该使用这种模式。

Kubernetes 社区已经描述了以下使用多容器 Pod 的设计模式。

### Init 容器

当你想在主容器运行之前初始化某些资源，或者等待特定的外部状态时，可以使用 Init 容器模式。

Pod 资源的 `spec` 中包含一个 `initContainers` 字段。该字段包含一个容器定义的数组。

通过此字段定义的 Init 容器会按出现的顺序依次运行，在主容器之前执行。如果某个 Init 容器失败，Pod 会立即失败。

© Philippe Martin 2021

P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_13`](https://doi.org/10.1007/978-1-4842-6494-2_13#DOI)

#### 初始化存储

在第一个示例中，Init 容器从 Google Cloud Bucket 加载文件，并将这些文件存储在一个临时卷中。主容器（一个 nginx 服务器）挂载同一个临时卷，并提供这些文件的服务：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: website
spec:
  selector:
    matchLabels:
      app: website
  template:
    metadata:
      labels:
        app: website
    spec:
      volumes:
      - name: static-files
        emptyDir:
          sizeLimit: 20Mi
      initContainers:
      - name: copy-static-files
        image: gcr.io/cloud-builders/gcloud
        command:
        - "bash"
        - "-c"
        - "gsutil cp -R $(SOURCE)/* /mnt/"
        env:
        - name: SOURCE
          value: gs://my-gcp-project/my-bucket
        volumeMounts:
        - mountPath: /mnt
          name: static-files
          readOnly: false
      containers:
      - name: website
        image: nginx
        ports:
        - containerPort: 80
        volumeMounts:
        - mountPath: /usr/share/nginx/html
          name: static-files
          readOnly: true
```

## 等待另一个服务可用

在第二个示例中，Init 容器会测试后端服务是否可用，并在服务可用时成功终止，这样主容器在启动时就可以认为后端已在运行：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      initContainers:
      - name: wait-backend
        image: busybox
        args:
        - sh
        - -c
        - "until wget http://backend/; do sleep 1; done"
      containers:
      - name: api
        image: api
        ports:
        - containerPort: 80
```

### Sidecar 容器

Sidecar 容器是与主容器运行在同一 Pod 中的附加容器，旨在主容器运行期间为其提供辅助。

其目的不由设计模式定义；例如，它可以拦截入站流量，在将流量发送到主容器之前对其进行适配；也可以拦截出站流量，根据接收方进行调整；或者聚合主容器生成的日志并将其暴露出来，仅举几例。

以下两种设计模式——`适配器`模式和`代理`模式——是 Sidecar 容器模式的特殊化。

#### 适配器容器

适配器容器是一种 Sidecar 容器，其目的是拦截发往 Pod 的入站流量，并将其适配为主容器期望的协议。

使用适配器容器，您可以在不同环境中重用主容器，而无需更改其接口。适配器容器将负责将调用方使用的协议转换为主容器使用的协议。

#### 代理容器

代理容器是一种 Sidecar 容器，其目的是代表主容器调用外部服务。

使用代理容器，您可以在不同环境中重用主容器，而无需让主容器了解与外部服务通信所需的所有协议——这些协议可能因环境而异。

例如，假设主容器需要从外部数据库访问数据。在开发环境中，您希望数据由类似于 SQLite 的内存数据库提供。但在生产环境中，数据必须由外部 PostgreSQL 数据库提供。借助代理容器模式，主容器会向其代理容器查询某些数据集，而代理容器则根据环境进行专门化：部署在开发环境中的代理容器会从 SQLite 数据库查询数据，而部署在生产环境中的代理容器则会从 PostgreSQL 数据库查询数据。

### 可观测性

在使用 Kubernetes 时，可观测性至关重要。Kubernetes 由大量动态组件构成，您需要工具来理解这些不同组件之间正在发生或曾经发生过什么。

#### 在 Kubernetes 层面进行调试

首先，您需要注意 Kubernetes 资源有两种类型：托管资源和非托管资源。托管资源的特点是其定义包含 `spec` 部分和 `status` 部分。

控制器负责管理此类资源；它们会读取 `spec` 部分，尽其所能将实际状态调整为这些规格，然后在 `status` 部分报告状态。

其他资源，如 `ConfigMap`、`Secret`、`Volume`、`ServiceAccount`、`Role`、`RoleBinding` 等，属于非托管资源，其目的是包含系统中其他元素使用的特定数据。

`kubectl describe` 命令是当您需要了解应用程序无法正常工作的原因时，首先使用的工具之一。使用此命令，您可以观察所管理的 Kubernetes 资源的状态。

此命令的输出通常以资源的元数据开头：名称（`name`）、命名空间（`namespace`）、标签（`labels`）和注解（`annotations`）。元数据之后，将以人类可读的方式（通常以表格形式）混合展示资源的规格说明（`specifications`）和状态（`status`）。输出末尾会显示与该资源相关的事件（`events`）。

© Philippe Martin 2021

P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_14`](https://doi.org/10.1007/978-1-4842-6494-2_14#DOI)

### 第 14 章 可观测性

事件（`Event`）是一种 Kubernetes 资源，被控制器和其他 Kubernetes 组件用于记录信息。事件的类型为 `Normal` 或 `Warning`，它指示事件发生的时间、采取的操作、采取该操作的原因、哪个控制器采取了该操作并发出事件、事件相关的资源，以及事件的描述信息。

阅读这些事件通常能让您找到集群中某些问题的根本原因，包括：
- Pod 无法调度，因为节点没有足够的可用资源。
- 镜像无法拉取。
- 卷（`Volume`）、`ConfigMap` 或 `Secret` 不可用。
- 容器的就绪（`readiness`）或存活（`liveness`）探针失败。

```bash
$ kubectl describe pods nginx-d9bc977d8-h66wf
```

```
Name: nginx-d9bc977d8-h66wf

Namespace: default

[...]

Events:

  Type     Reason     Age    From               Message

  ----     ------     ----   ----               -------

  Normal   Scheduled  <unknown>  default-scheduler  Successfully assigned default/nginx-d9bc977d8-h66wf to worker-0

  Normal   Pulling    10s    kubelet, worker-0  Pulling image "nginx"

  Normal   Pulled     9s     kubelet, worker-0  Successfully pulled image "nginx"

  Normal   Created    9s     kubelet, worker-0  Created container nginx

  Normal   Started    9s     kubelet, worker-0  Started container nginx
```

您也可以通过命令 `kubectl get events` 观察集群中发生的所有事件。可以添加 `-w` 选项，该选项将使命令等待新事件（您可以使用 `Ctrl-C` 终止命令）：

```bash
$ kubectl get events -w
```

```
LAST SEEN   TYPE     REASON              OBJECT                MESSAGE

<unknown>   Normal   Scheduled           pod/nginx-d           Successfully assigned default/nginx-d9bc977d8-h66wf to worker-0

4m20s       Normal   Pulling             pod/nginx-d           Pulling image "nginx"

4m19s       Normal   Pulled              pod/nginx-d           Successfully pulled image "nginx"

4m19s       Normal   Created             pod/nginx-d           Created container nginx

4m19s       Normal   Started             pod/nginx-d           Started container nginx

4m21s       Normal   Killing             pod/nginx-d           Stopping container nginx

4m21s       Normal   SuccessfulCreate    rs/nginx-d            Created pod: nginx-d9bc977d8-h66wf
```

##### 容器内调试

可以使用 `kubectl exec` 命令从容器内部执行命令。这要求容器中包含调试工具。

以下示例用于列出 nginx Pod 中单个容器内指定目录的文件：

```bash
$ kubectl exec nginx-d9bc977d8-h66wf -- ls /usr/share/nginx/html
index.html
```

如果您想在容器内运行交互式命令（一个 Shell 或另一个与 TTY 交互的命令），则需要指定 `--stdin` 和 `--tty` 标志（可以简写为 `-it`）：

```bash
$ kubectl exec -it nginx-d9bc977d8-h66wf -- bash
```