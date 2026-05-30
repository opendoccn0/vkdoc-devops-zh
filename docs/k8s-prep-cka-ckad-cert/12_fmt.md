# 十二、持久卷

持久卷（`PV`）是由集群管理员提供的存储资源。供应可以是手动或自动的。

PV 申报由两部分组成：

*   其功能（访问模式、容量、存储类别、卷模式—文件系统或原始）
*   其实现（本地、NFS、云存储资源等。）

这些存储资源旨在通过使用`PersistentVolumeClaims`供 Pod 使用：Pod 将声明一个具有特定功能的持久卷，Kubernetes 将尝试找到一个与这些功能匹配的持久卷（独立于实现细节）。

如果可用，持久卷将被安装到部署 Pod 的节点的文件系统中，并最终暴露给 Pod。实现部分向 kubelet 说明如何将存储挂载到文件系统中。

## 创建 NFS 持久性卷

例如，我们将手动创建一个由 NFS 卷实施的 PV。

首先，在谷歌云中创建一个 NFS 卷：

```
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
  - 172.25.52.106 # Note this IP address
  network: kubernetes-cluster
  reservedIpRange: 172.25.52.104/29
state: READY
tier: STANDARD
```

在 workers 上，安装 NFS 驱动程序，以便能够挂载 NFS 文件系统：

对每个工人重复这些步骤：

```
$ gcloud compute ssh worker-0
Welcome to worker-0
$ sudo apt-get -y update
$ sudo apt-get -y install nfs-common
```

您可以测试工作人员是否可以挂载文件系统：

```
$ gcloud compute ssh worker-0
Welcome to worker-0
$ sudo mkdir /mnt/nfs
$ sudo mount 172.25.52.106:/vol1 /mnt/nfs
$ ls /mnt/nfs
lost+found
$ sudo umount /mnt/nfs
```

现在，您可以定义 NFS 持久卷：

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs
spec:
  # capabilities
  accessModes:
  - ReadWriteOnce
  - ReadOnlyMany
  - ReadWriteMany
  capacity:
    storage: 1Ti
  volumeMode: Filesystem
  # implementation
    nfs:
      path: /vol1
      server: 172.25.52.106
```

## 访问模式

一般来说，存储系统可以被访问以进行读写操作，并且可以或不可以被多个客户端同时访问以进行这些操作，具体取决于存储系统使用的技术。

`PersistentVolume accessModes`字段指示底层存储系统在只读或读/写模式下的同时访问能力。定义了三个值：

*   `ReadWriteOnce (RWO)`
    *   存储可由单个客户端进行读写操作。
*   `ReadOnlyMany (ROX)`
    *   多个客户端可以对存储进行只读操作。
*   `ReadWriteMany (RWX)`
    *   多个客户端可以对存储进行读写操作。

如果 PV 具有多能力，几个吊舱将能够同时使用这个 PV。请注意，对于要由几个 pod 使用的 PV，所有 pod 要求的访问模式必须相同；不可能一个 Pod 使用`ReadOnlyMany`模式，而另一个 Pod 在同一 PV 上使用`ReadWriteMany`。

## 声明一个持久卷

当一个 Pod 需要一个持久卷时，它必须申请一个。它不要求特定的持久卷，而是要求一系列功能。永久卷控制器将根据匹配的功能影响最佳的永久卷。

使用了`PersistentVolumeClaim`资源，其规范结构定义了这些字段：

*   `accessModes`
    *   请求的访问模式（参见“访问模式”）。
*   `selector`
    *   基于标签匹配特定持久性卷的标签选择器。
*   `resources`
    *   永久卷必须至少提供`resources.requests.storage`，如果定义，最多提供`resources.limits.storage`。
*   `storageClassName`
    *   存储提供商可以定义不同的存储类名；您可以指定永久卷应属于哪个类。
*   `volumeMode`
    *   存储方式：文件系统或块。

继续前面的示例，您可以创建一个与调配的 NFS 持久性卷匹配的声明，确切地说，是一个可由多个客户端以读写模式访问的卷，具有至少 500 Gi 和最多 1.5 Ti 的存储：

```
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

现在，您可以部署两个单元，使用相同的存储、一个数据库系统和一个机箱。


```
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

如果您使用命令`kubectl logs db-0`检查数据库窗格的日志，您可以看到系统创建了一个新的数据库并将其文件存储在目录中:

```
/var/lib/postgresql/data/db-files
```

从`box`窗格中，您可以访问相同的文件系统:

```
$ kubectl exec -it box-0 sh
# ls /mnt/db-files/
PG_VERSION            pg_multixact      pg_tblspc
base                  pg_notify         pg_twophase
global                pg_replslot       pg_wal
pg_commit_ts          pg_serial         pg_xact
pg_dynshmem           pg_snapshots      postgresql.auto.conf
pg_hba.conf           pg_stat           postgresql.conf
pg_ident.conf         pg_stat_tmp       postmaster.opts
pg_logical            pg_subtrans       postmaster.pid
```

## 清除

持久卷非常昂贵。当您不再需要 NFS 宗卷时，请记住将其删除:

```
$ gcloud filestore instances delete nfs-server \
   --project=$(gcloud config get-value project) \
   --zone=$(gcloud config get-value compute/zone)
```

## 使用自动配置的永久卷

通常，云中的 Kubernetes 引擎提供自动配置的持久卷。例如，在谷歌云 GKE 中，GCE 持久磁盘用于自动供应的持久卷。

首先，部署一个 Kubernetes 集群:

```
$ gcloud beta container clusters create "kluster" \
   --project $(gcloud config get-value project) \
   --zone $(gcloud config get-value compute/zone) \
   --cluster-version "1.15.12-gke.2" \
   --machine-type "g1-small" \
   --image-type "COS" \
   --disk-type "pd-standard" \
   --disk-size "30" \
   --num-nodes "1"
[...]
$ gcloud container clusters get-credentials kluster \
   --zone $(gcloud config get-value compute/zone) \
   --project $(gcloud config get-value project)
```

现在创建一个 PVC:

```
# auto-pvc.yaml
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

$ kubectl apply -f auto-pvc.yaml
persistentvolumeclaim/disk-rwo-10g created
$ kubectl get pvc
NAME   STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
disk-rwo-10g   Bound   pvc-[...]   10Gi   RWO    standard    3s
$ kubectl get pv
NAME   CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM   \
   STORAGECLASS   REASON   AGE
pvc-[...]   10Gi    RWO    Delete   Bound    default/disk-rwo-10g\
   standard                3s
```

您可以看到，一旦创建了一个索赔，就创建了一个 PV 资源。

现在，您可以使用以下声明来部署 Pod:

```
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

当您不再需要永久卷时，可以通过删除声明来释放它:

```
$ kubectl delete pvc disk-rwo-10g
persistentvolumeclaim "disk-rwo-10g" deleted
$ kubectl get pv
No resources found in default namespace.
```

## 清除


删除以前部署的 Kubernetes 集群:

```
$ gcloud beta container clusters delete "kluster" \
   --project $(gcloud config get-value project) \
   --zone $(gcloud config get-value compute/zone)
```