# 什么是临时卷类型？

临时卷可用于存储那些能够承受 Pod 和容器重启的数据和文件。临时卷随着 Pod 的创建而创建，随着 Pod 的删除或重启而销毁。如图 7-1 所示，临时卷有五种不同的类型。

## emptyDir

`emptyDir` 卷是一个空目录卷，容器可以用它来存储文件。如前所述，卷与 Pod 关联，因此 Pod 的所有容器可以同时读写 `emptyDir` 卷。

以下是关于 `emptyDir` 卷的临时性需要牢记的两个要点：

* 如果 Pod 被删除或重新创建，`emptyDir` 卷上创建的所有文件都将被删除。
* 如果容器被删除或重新创建，这对 `emptyDir` 卷上创建的文件没有影响。

小测验

*同一个 `emptyDir` 卷是否可以挂载到不同容器的不同路径？* 答案是肯定的。

小测验

*是否可以为 `emptyDir` 卷指定大小限制？* 答案是肯定的。你可以使用 `spec.volumes.emptyDir.sizeLimit` 字段来指定大小限制。

## downwardAPI

`downwardAPI` 卷可用于使正在运行的应用程序或正在运行的容器内部能够访问 Pod 和容器的信息。如果你想暴露 Pod 信息，可以使用 `fieldRef` 字段。如果你想暴露容器信息，可以使用 `resourceFieldRef` 字段。清单 7-2 展示了一个 `downwardAPI` 卷的卷配置示例。

```
[...]
volumes:
- name: ha-volume-v1
downwardAPI:
items:
- path: "labels"
fieldRef:
fieldPath: metadata.labels
- path: "annotations"
fieldRef:
fieldPath: metadata.annotations
[...]
清单 7-2
downwardAPI 卷配置
```

注意

并非所有的 Pod 和容器字段都可以通过 `downwardAPI` 卷暴露。

图 7-2 展示了可以通过 `downwardAPI` 卷暴露的字段列表。你可以将此列表与清单 7-2 中的规范进行对照，我们使用 `fieldRef` 来暴露 `metadata.annotations` 和 `metadata.labels` 字段。

![](img/606829_1_En_7_Fig2_HTML.jpg)

一张由 `fieldRef` 和 `resourceFieldRef` 暴露的字段图表。`fieldRef` 包含元数据的名称、命名空间、UID、注解和标签。

图 7-2
`fieldRef` 和 `resourceFieldRef` 可以暴露的字段

## CSI 临时卷

CSI 临时卷基于 CSI 标准，并且只能通过第三方 CSI 驱动程序访问。容器存储接口 (CSI) 是一个开放标准，它促进了第三方存储系统对运行在容器编排器（如 Kubernetes）中的应用程序的访问。在 CSI 标准出现之前，将其他第三方存储与 Kubernetes 结合使用是很困难的。清单 7-3 展示了一个 CSI 临时卷的卷配置示例。

```
[...]
spec:
containers:
[...]
volumes:
- name: ha-csi-volume-1
csi:
driver: inline.storage.kubernetes.io
[...]
清单 7-3
CSI 临时卷配置
```

## 通用临时卷

通用临时卷与 `emptyDir` 卷基本相似，但存在一些差异。例如，通用临时卷可以包含一些初始内容，并且你可以限制通用临时卷的大小，以防止 Pod 超出该限制。



### 什么是持久卷类型？

持久卷类型为与 Kubernetes 工作负载资源配合使用提供了一种持久的存储选项。存储在持久卷中的所有数据和文件在 Pod 和容器删除及重启后仍然存在。因此，如果你想确保应用程序创建的数据或文件在多次重启后仍可访问，那么你可以为存储配置一个持久卷。根据 Kubernetes 实现方式的不同，持久卷可以由持久磁盘、NFS 或网络存储进行备份。

与持久卷概念相关的 Kubernetes 对象有两个：`PersistentVolume` 和 `PersistentVolumeClaim`，我们将在后续章节中探讨它们。通常，插件用于实现持久卷，图 7-1 展示了支持的插件列表。

#### Kubernetes 会管理持久卷的生命周期吗？

是的，Kubernetes 管理持久卷的生命周期。

#### 持久卷可以动态创建吗？

是的，持久卷可以动态创建。为了满足 Pod 的存储需求，Kubernetes 可以动态创建持久卷。集群管理员也可以预先创建持久卷。

#### 持久卷的作用范围是什么？

持久卷具有集群范围的作用范围。与节点对象非常相似，持久卷对象也是集群资源。但不同于 `Node`，持久卷也是一种命名空间资源。

#### 持久卷有哪些不同的访问模式？

持久卷可以通过以下模式进行访问：

*   `ReadWriteOnce`：此访问模式允许存储/卷同时用于读写操作，但仅限单个节点。
*   `ReadOnlyMany`：此访问模式允许存储/卷仅用于读取操作，但可供多个节点访问。
*   `ReadWriteMany`：此访问模式允许存储/卷同时用于读写操作，并且可供多个节点访问。
*   `ReadWriteOncePod`：此访问模式允许存储/卷同时用于读写操作，但仅限单个 Pod。

**注意**：`ReadWriteOncePod` 是限制最严格的访问模式，而 `ReadWriteOnce` 访问模式应足以满足大多数用例。

### 什么是 PersistentVolume 和 PersistentVolumeClaim？

`PersistentVolume` 和 `PersistentVolumeClaim` 都是用于将卷/存储附加到 Kubernetes 工作负载资源的 Kubernetes 对象。`PersistentVolume` 是代表实际存储的对象，而 `PersistentVolumeClaim` 是代表对存储的声明或请求的对象。

#### 如何创建持久卷？

持久卷可以通过两种方式创建：静态或动态。

静态创建的持久卷是由集群管理员预先创建好的存储，随时可以使用。

动态创建的持久卷是按需创建的存储。假设收到一个 `PersistentVolumeClaim` 请求，并且有一个（静态）持久卷可以满足该请求；在这种情况下，`PersistentVolumeClaim` 请求将立即附加到该 `PersistentVolume` 上。但如果没有可用的持久卷能满足该请求，那么就会创建一个（动态）持久卷，然后 PVC 请求将附加到该动态创建的持久卷上。

#### 什么是卷绑定？

当创建一个 `PersistentVolumeClaim` 请求时，控制器会尝试找到合适的持久卷，并将该声明请求与该 PV 关联起来。这被称为卷的*绑定*。

持久卷和持久卷声明之间总是一对一的映射关系。一个持久卷声明只能绑定到一个持久卷，通过使用 `kubectl describe pvc <<<<<PVC_NAME>>>>>` 命令，你可以检查 PVC 所绑定的持久卷的名称。图 7-3 显示 PVC 绑定到了一个名为 `ha-persistent-volume` 的 PV 上。

![](img/606829_1_En_7_Fig3_HTML.jpg)

*图 7-3：PVC 绑定到一个 PV*

#### 回收持久卷是什么意思？

当持久卷声明（PVC）被删除时，相关联的卷（PV）也会变得可以被删除。现在，这种删除可以是手动的，也可以是自动的。自动方式由 PV 规范的 `spec.persistentVolumeReclaimPolicy` 字段驱动。该字段有三个可能的值：`Retain`、`Delete` 和 `Recycle`。

如果回收策略定义为 `Retain`，那么即使持久卷声明（PVC）被删除，该卷（PV）也不会被删除。但除非卷上的现有数据被擦除，否则该 PV 将无法用于其他 PVC 请求。

对于为满足 PVC 请求而动态创建的持久卷，其 `persistentVolumeReclaimPolicy` 字段默认设置为 `Delete`，这意味着一旦 PVC 被删除，该 PV 也会自动被删除。

**注意**：卷插件应支持 `Delete` 回收策略。如果卷插件不支持 `Delete` 回收策略，则此操作将无法生效。

#### 可以为持久卷指定节点亲和性吗？

是的，通过使用卷（PV）规范的 `spec.nodeAffinity` 字段，你可以为持久卷指定节点亲和性。

#### 可以为持久卷指定容量吗？

是的，使用卷（PV）规范的 `spec.capacity` 字段，你可以指定卷的容量。

这是卷的容量，然后在你的持久卷声明（PVC）请求中，你可以使用 `spec.resources.requests.storage` 字段来指定 PVC 请求需要多少存储空间，当然，这个值不能大于 PV 规范的 `spec.capacity` 字段。

#### 卷有哪些阶段？

图 7-4 描述了卷可能处于的四个阶段。

![](img/606829_1_En_7_Fig4_HTML.jpg)

*图 7-4：卷的阶段*



