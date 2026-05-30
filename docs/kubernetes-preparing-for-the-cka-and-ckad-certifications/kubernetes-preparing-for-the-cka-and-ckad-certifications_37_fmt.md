# box.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: box
  name: box
spec:
  selector:
    matchLabels:
      app: box
  template:
    metadata:
      labels:
        app: box
    spec:
      imagePullSecrets:
        - name: regcred
      containers:
        - image: yourlogin/test
          name: box
```

## 第 11 章 安全

需要了解的一个重要事项是：一旦镜像被某个节点下载，所有在该节点上执行的 Pod 都将被允许使用此镜像，即使它们没有指定 `imagePullSecrets`。

要测试这一点，首先在多工作节点的集群上部署以下 Pod，并查看它被部署在哪个节点上：

```bash
$ kubectl apply -f box.yaml
deployment.apps/box created

$ kubectl get pods -o wide
NAME READY STATUS [...] NODE
box-865486655c-c76sj 1/1 Running [...] worker-0
```

在这个例子中，镜像已被 `worker-0` 下载。现在更新 Deployment，移除 `imagePullSecrets` 并部署多个副本，以便它们也能被部署到其他节点上。同时将 `imagePullPolicy` 设置为 `IfNotPresent`，这样 `kubelet` 会在本地存在镜像时优先使用已有镜像：

```bash
$ kubectl delete -f box.yaml
deployment.apps "box" deleted

$ kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: box
  name: box
spec:
  replicas: 2
  selector:
    matchLabels:
      app: box
  template:
    metadata:
      labels:
        app: box
    spec:
      containers:
        - image: yourlogin/test
          name: box
          imagePullPolicy: IfNotPresent
EOF
deployment.apps/box created

$ kubectl get pods -o wide
NAME READY STATUS AGE [...] NODE
box-865486655c-n4pg6 0/1 ErrImagePull 5s [...] worker-1
box-865486655c-w55kp 1/1 Running 5s [...] worker-0
```

你可以看到 `worker-0` 上的 Pod 启动成功，但另一个工作节点上的 Pod 无法获取镜像。

#### 在节点上预拉取镜像

你已经看到，镜像只需被拉取到节点上，即可供 Pod 使用。因此，让我们连接到 `worker-1` 节点，连接到 Docker 仓库，然后手动拉取镜像：

```bash
$ gcloud compute ssh worker-1
Welcome to worker-1

$ sudo docker login
Username: yourlogin
Password:

$ docker pull yourlogin/test
docker.io/yourlogin/test:latest
```

回到你的电脑前，你可以看到 `worker-1` 上的 Pod 现在可以启动了：

```bash
$ kubectl get pods -o wide
NAME               READY   STATUS    [...]   NODE
box-865486655c-2t6fw   1/1     Running   [...]   worker-1
box-865486655c-nnpr2   1/1     Running   [...]   worker-0
```

#### 向 kubelet 提供凭据

在之前的步骤中，你登录了私有仓库并手动下载了镜像。登录时，Docker 创建了一个 `~/.docker/config.json` 文件，用于存储登录时使用的凭据。

你可以将这个文件复制到 `kubelet` 能识别的目录中，这样 `kubelet` 就会尝试使用这些凭据来下载镜像：

```bash
$ gcloud compute ssh worker-1
Welcome to worker-1

$ cp $HOME/.docker/config.json /var/lib/kubelet/
$ sudo systemctl kubelet restart
```

# 第 12 章 持久卷

持久卷（`PV`）是集群管理员配置的存储资源。配置可以手动完成，也可以自动完成。

一个 PV 声明由两部分组成：

- 其能力（访问模式、容量、存储类、卷模式——文件系统或裸设备）
- 其实现（本地、NFS、云存储资源等）

这些存储资源旨在通过 `PersistentVolumeClaims` 供 Pod 使用：一个 Pod 将声明一个具有特定能力的持久卷，而 Kubernetes 将尝试找到一个匹配这些能力的持久卷（与实现细节无关）。

如果可用，该持久卷将被挂载到部署 Pod 的节点的文件系统中，并最终暴露给 Pod。实现部分向 `kubelet` 指明了如何将存储挂载到文件系统中。

## 创建一个 NFS 持久卷

作为示例，我们将手动创建一个由 NFS 卷实现的 PV。

首先，在 Google Cloud 中创建一个 NFS 卷：

```bash
$ gcloud filestore instances create nfs-server \
    --project=$(gcloud config get-value project) \
    --zone=$(gcloud config get-value compute/zone) \
    --tier=STANDARD \
    --file-share=name="vol1",capacity=1TB \
    --network=name="kubernetes-cluster"
Waiting for [operation-...] to finish...done.

$ gcloud filestore instances describe nfs-server \
    --project=$(gcloud config get-value project) \
    --zone=$(gcloud config get-value compute/zone)
createTime: '2020-01-24T07:43:58.279881289Z'
fileShares:
- capacityGb: '1024'
  name: vol1
name: projects/yourproject/locations/us-west1-c/instances/nfs-server
networks:
- ipAddresses:
  - 172.25.52.106  # 注意此 IP 地址
  network: kubernetes-cluster
  reservedIpRange: 172.25.52.104/29
state: READY
tier: STANDARD
```

在 worker 节点上，安装 NFS 驱动以便能够挂载 NFS 文件系统：

为每个 worker 节点重复以下步骤：

```bash
$ gcloud compute ssh worker-0
Welcome to worker-0

$ sudo apt-get -y update
$ sudo apt-get -y install nfs-common
```

你可以测试 worker 节点是否能挂载该文件系统：

```bash
$ gcloud compute ssh worker-0
Welcome to worker-0

$ sudo mkdir /mnt/nfs
$ sudo mount 172.25.52.106:/vol1 /mnt/nfs
$ ls /mnt/nfs
lost+found
$ sudo umount /mnt/nfs
```

现在，你可以定义这个 NFS 持久卷了：

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs
spec:
  # 能力
  accessModes:
    - ReadWriteOnce
    - ReadOnlyMany
```

# 实现

```yaml
- ReadWriteMany

capacity:
  storage: 1Ti
volumeMode: Filesystem

nfs:
  path: /vol1
  server: 172.25.52.106
```

## 访问模式

通常，存储系统可以被读取和写入，并且根据存储系统所使用的技术，它可能允许也可能不允许多个客户端同时进行这些操作。

`PersistentVolume` 的 `accessModes` 字段指明了底层存储系统在以只读或读写模式进行同时访问时的能力。定义了三个值：`ReadWriteOnce (RWO)`。

`ReadWriteOnce` (`RWO`)
存储可以被单个客户端进行读写操作。

`ReadOnlyMany` (`ROX`)
存储可以被多个客户端进行只读操作。

`ReadWriteMany` (`RWX`)
存储可以被多个客户端进行读写操作。

如果`PV`具有`Many`能力，则多个`Pod`可以同时使用该`PV`。请注意，要使一个`PV`被多个`Pod`使用，所有`Pod`声明的访问模式必须相同；不可能一个`Pod`使用`ReadOnlyMany`模式，而另一个`Pod`在同一`PV`上使用`ReadWriteMany`模式。

## 声明一个持久卷

当`Pod`需要持久卷时，它必须**声明**一个。它不声明特定的持久卷，而是声明一系列能力。持久卷控制器将根据能力匹配，影响最合适的持久卷。

## 第 12 章 持久卷

`PersistentVolumeClaim`资源用于此目的，其`Spec`结构定义了以下字段：

- `accessModes`：请求的访问模式（参见“访问模式”）。
- `selector`：一个标签选择器，用于基于标签匹配特定的持久卷。
- `resources`：持久卷必须至少提供`resources.requests.storage`，如果定义了，则最多提供`resources.limits.storage`。
- `storageClassName`：存储提供商可以定义不同的存储类名称；您可以指定持久卷应属于哪个类。
- `volumeMode`：存储模式：`filesystem`或`block`。

为了继续前面的示例，您可以创建一个声明，该声明将匹配已配置的 NFS 持久卷——具体来说，是一个可由多个客户端以读写模式访问的卷，至少 500 Gi，最多 1.5 Ti 的存储空间：

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pv-rwx-500g
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 500Gi
    limits:
      storage: 1500Gi
```

现在，您可以部署两个`Pod`，使用相同的存储，一个数据库系统和一个`box`：

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app: pg
  name: pg
spec:
  serviceName: pg
  selector:
    matchLabels:
      app: pg
  template:
    metadata:
      labels:
        app: pg
    spec:
      containers:
        - image: postgres
          name: pg
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/db-files
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: pv-rwx-500g
            readOnly: false
---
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
            claimName: pv-rwx-500g
            readOnly: false
```

如果您使用命令`kubectl logs db-0`检查数据库 Pod 的日志，您可以看到系统创建了一个新数据库，并将其文件存储在目录`/var/lib/postgresql/data/db-files`中。

从`box`Pod，您可以访问相同的文件系统：

```bash
$ kubectl exec -it box-0 sh
```