# 什么是 PersistentVolume 和 PersistentVolumeClaim 对象？

清单 7-4 和 7-5 展示了 `PersistentVolume` 和 `PersistentVolumeClaim` 的规格说明。

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: ha-persistent-volume
spec:
accessModes:
- ReadWriteOnce
capacity:
storage: 300Mi
csi:
driver: pd.csi.storage.xxx.io
fsType: ext4
volumeHandle: projects/ha-persistent-volume
persistentVolumeReclaimPolicy: Delete
storageClassName: standard-rwo
volumeMode: Filesystem
Listing 7-4
一个 Persistent Volume 对象
```

以下是对清单 7-4 中提及字段的详细说明：

*   `kind` 字段用于指定 Kubernetes 对象的类型，此处为持久卷（persistent volume）。
*   `metadata.name` 字段用于指定此 `Job` 的名称，此处为 `ha-persistent-volume`。
*   `spec.accessModes` 字段用于指定卷的访问模式，此处为 `ReadWriteOnce`。
*   `spec.capacity` 字段用于指定此卷的总容量。
*   `spec.csi` 字段用于指定卷的 CSI 驱动规格说明。
*   `spec.persistentVolumeReclaimPolicy` 字段用于指定此卷的回收策略，此处为 `Delete`。

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: ha-persistent-volume-claim
spec:
storageClassName: manual
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 100Mi
Listing 7-5
一个 Persistent Volume Claim 对象
```

以下是对清单 7-5 中提及字段的详细说明：

*   `kind` 字段用于指定 Kubernetes 对象的类型，此处为持久卷声明（persistent volume claim）。
*   `metadata.name` 字段用于指定此 `Job` 的名称，此处为 `ha-persistent-volume-claim`。
*   `spec.accessModes` 字段用于指定卷的访问模式，此处为 `ReadWriteOnce`。
*   `spec.resources.requests.storage` 字段用于指定此 PVC 请求所需的存储空间大小。

你可以将清单 7-4 和 7-5 中显示的模板/规格说明代码放入 YAML 文件，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以运行以下命令来检查 PV 和 PVC 是否成功创建，如图 7-5 和 7-6 所示：

![](img/606829_1_En_7_Fig6_HTML.jpg)

一个执行日志的截图。它展示了名为 ha persistent volume claim 的 PVC 创建成功。卷模式显示为文件系统。

Figure 7-6
展示了成功创建 PVC 的执行日志

![](img/606829_1_En_7_Fig5_HTML.jpg)

一个执行日志的截图。它展示了名为 ha persistent volume 的 PV 创建成功。类型被标记为容器存储接口。

Figure 7-5
展示了成功创建 PV 的执行日志

*   `kubectl describe pv ha-persistent-volume`
*   `kubectl describe pvc ha-persistent-volume-claim`

## 能否演示持久卷的创建与使用？

假设你需要将持久化存储挂载到 Pod 上，以便应用程序可以读写文件。这种情况下，通常你需要执行以下步骤：

1.  创建一个 `PersistentVolume` 对象，如清单 7-4 所示。
2.  创建一个 `PersistentVolumeClaim` 对象，如清单 7-5 所示。
3.  创建一个带有卷规格说明的 `Pod` 对象，如清单 7-6 所示。在 Pod 规格说明中，`spec.volumes` 字段用于指定 PVC 信息，而 `spec.containers.volumeMounts` 用于在容器内挂载该卷。请注意，`spec.volumes.name` 和 `spec.containers.volumeMounts.name` 的值是相同的。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-pod-pv
spec:
volumes:
- name: ha-pod-pv-volume
persistentVolumeClaim:
claimName: ha-persistent-volume-claim
containers:
- name: ha-pod-pv-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
volumeMounts:
- mountPath: "/tmp"
name: ha-pod-pv-volume
Listing 7-6
一个带有卷规格说明的 Pod 对象
```

你可以将清单 7-6 中显示的模板/规格说明代码放入 YAML 文件，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以执行以下操作来检查 Pod 是否成功创建，并且指定的卷已挂载到该 Pod 上。

首先，你可以使用 `kubectl describe pv ha-persistent-volume` 命令检查 PV 是否成功关联到 PVC，如图 7-7 所示。

![](img/606829_1_En_7_Fig7_HTML.jpg)

一个执行日志的截图。它展示了名为 ha persistent volume 的 PV 创建成功。卷模式显示为文件系统。

Figure 7-7
展示了 PV 成功关联到 PVC 的执行日志

接下来，你可以使用 `kubectl describe pvc ha-persistent-volume-claim` 命令检查 PVC 是否成功关联到 Pod，如图 7-8 所示。

![](img/606829_1_En_7_Fig8_HTML.jpg)

一个执行日志窗口的截图。它展示了名为 ha persistent volume 的 PVC 创建成功。卷模式显示为文件系统。

Figure 7-8
展示了 PVC 成功关联到 Pod 的执行日志

最后，你可以执行以下命令来检查与 Pod 关联的卷详细信息，如图 7-9 所示：

![](img/606829_1_En_7_Fig9_HTML.jpg)

一个包含附加卷的执行日志窗口截图。它显示了元数据中的 POD 名称、POD 卷名称和 POD 卷 PVC。

Figure 7-9
展示了带有附加卷的 Pod 的执行日志

*   `kubectl get pod ha-pod-pv -o custom-columns='POD_NAME:.metadata.name, POD_VOLUME_NAME:.spec.volumes[0].name, POD_VOLUME_PVC:.spec.volumes[0].persistentVolumeClaim.claimName'`

这里需要注意的一点是，在 Pod 发出声明该 PVC 的请求之前，PVC 的状态可能一直保持在 `Pending` 状态，如图 7-10 所示。此截图是在我们创建了 PV 和 PVC 但尚未创建关联 Pod 之后捕获的。你可以使用以下命令捕获 PVC 事件：

![](img/606829_1_En_7_Fig10_HTML.jpg)

一个执行日志窗口的截图。它展示了一条名为 ha persistent volume claim 的 PVC 等待消息。API 版本是 V 1。

Figure 7-10
展示了 PVC 等待消息的执行日志

*   `kubectl get event --field-selector involvedObject.name=ha-persistent-volume-claim --output json`



### 如何删除 PersistentVolume 和 PersistentVolumeClaim 对象？

你可以使用以下命令删除 `PersistentVolume` 和 `PersistentVolumeClaim` 对象，如图 7-11 所示：

* `kubectl delete pv <<<<<PV_NAME>>>>>`
* `kubectl delete pvc <<<<<PVC_NAME>>>>>`

需要注意的重要一点是，如果你有一个 `PVC_1` 对象（持久卷声明）链接到一个 `PV_1` 对象（持久卷），则应在删除 `PV_1` 之前先删除 `PVC_1`。这是因为如果持久卷存在活跃的持久卷声明，该持久卷将无法删除，并会保持在 `Terminating` 状态。

> **注意**：PV 完全删除可能需要一些时间。

![](img/606829_1_En_7_Fig11_HTML.jpg)

*图 7-11：显示已删除 PV 和 PVC 的执行日志*

## ConfigMap：以纯文本形式存储配置数据

在上一节中，我们讨论了用于存储数据的几种临时和持久卷选项。但它们并不适合存储配置和机密数据，因此在本节中，我们将解决存储配置数据的需求。

### 什么是 ConfigMap，它的用途是什么？

`ConfigMap` 是另一种 Kubernetes 存储对象，用于存储配置相关的数据。假设你有一些配置数据，用于在不同应用环境中实现不同的行为，或者有一些你不想在应用程序中硬编码的数据；那么你可以将这些数据以键值对的形式存储在 `ConfigMap` 中。

`ConfigMap` 仅以键值对格式存储数据；你不能以其他格式存储数据。`ConfigMap` 中键的命名约定是字母数字字符，包括下划线和连字符。

需要注意的重要一点是，你不应使用 `ConfigMap` 来存储机密数据，因为 `ConfigMap` 以纯文本形式存储数据。对于这种需求，`Secret` 对象更合适。`ConfigMap` 在存储数据前不会对数据进行加密，但这并不意味着你不能在 `ConfigMap` 中存储加密数据。你可以加密数据并通过 `ConfigMap` 存储这些数据，但在读取数据后，你需要解密这些数据。

#### ConfigMap 可以用于存储大量数据吗？

不可以，你不能使用 `ConfigMap` 存储大于 1.04 MB 的数据。对于任何此类需求，你需要考虑其他存储选项。

### 创建 ConfigMap 对象有哪几种方法？

创建 `ConfigMap` 主要有三种方法：

* 通过指定字面值创建 `ConfigMap`
* 从配置文件/规范文件创建 `ConfigMap`
* 从简单的属性文件创建 `ConfigMap`

#### 通过指定字面值创建 ConfigMap

可以使用 `kubectl create configmap` 命令创建 `ConfigMap`。

```
kubectl create configmap ha-config-map --from-literal=ha-key1=ha-value1 --from-literal=ha-key2=ha-value2
```
*代码清单 7-7：创建 ConfigMap 的命令*

你可以直接执行代码清单 7-7 中提到的命令，并使用 `kubectl get configmap` 命令检查 `ConfigMap` 是否已成功创建，如图 7-12 所示。

![](img/606829_1_En_7_Fig12_HTML.jpg)

*图 7-12：显示 ConfigMap 已成功创建的执行日志*

这里需要注意的重要一点是，无论你是使用 `kubectl create configmap` 命令还是使用规范文件创建 `ConfigMap`，`ConfigMap` 对象都会被创建，并且你可以使用 `kubectl get configmap ha-config-map -o yaml` 命令进行检查，如图 7-13 所示。

![](img/606829_1_En_7_Fig13_HTML.jpg)

*图 7-13：显示 ConfigMap 对象的执行日志*

#### 从规范文件创建 ConfigMap

创建 `ConfigMap` 的第二种方法是使用规范文件。代码清单 7-8 展示了一个 `ConfigMap` 规范。

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: ha-config-map-spec-file
data:
  ha-key1: ha-value1
  ha_key2: ha_value2
  hakey3: havalue3
```
*代码清单 7-8：一个 ConfigMap 对象*

你可以将代码清单 7-8 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建完成后，你可以使用 `kubectl get cm` 命令检查 `ConfigMap` 对象是否已成功创建，如图 7-14 所示。

请注意，图 7-14 中的 `Data` 列（第一个命令的输出中）显示了 `ConfigMap` 对象中的条目数量。

![](img/606829_1_En_7_Fig14_HTML.jpg)

*图 7-14：显示 ConfigMap 对象已成功创建的执行日志*

需要注意的重要一点是，在 `ConfigMap` 中，有两个字段用于指定配置数据：`data` 和 `binaryData`。代码清单 7-8 展示了 `data` 字段的使用。类似地，你可以使用 `binaryData` 字段创建 `ConfigMap` 对象，该字段用于存储经过 Base64 编码的二进制数据。

同时使用 `data` 和 `binaryData` 是可能的，但如果同时使用这两个字段，它们不能有相似的键。每个 `ConfigMap` 对象的键必须是唯一的。

#### 从简单的属性文件创建 ConfigMap

创建 `ConfigMap` 的第三种方法是使用属性文件。回想一下，属性文件包含键值对，因此可以直接用于创建 `ConfigMap`。参见代码清单 7-9。

```
kubectl create configmap ha-config-map-props-file --from-file=ha_config.properties
```
*代码清单 7-9：使用属性文件创建 ConfigMap 的命令*

首先，你可以创建一个名为 `ha_config.properties` 的属性文件，其中包含所有必需的属性，然后执行代码清单 7-9 中提到的命令来创建 `ConfigMap`。接下来，你可以使用以下命令检查 `ConfigMap` 是否已成功创建，如图 7-15 所示：

![](img/606829_1_En_7_Fig15_HTML.jpg)

*图 7-15：显示 ConfigMap 对象已成功创建的执行日志*

* `kubectl get configmap`
* `kubectl describe cm ha-config-map-props-file`

### 如何在 Pod 内部使用 ConfigMap？

在容器内部使用 `ConfigMap` 数据主要有两种方法：

* 使用 `ConfigMap` 数据填充容器环境变量
* 使用 `ConfigMap` 数据填充卷



## 使用 ConfigMap 数据填充容器环境变量

首先，使用以下命令创建一个 `ConfigMap`：

```
kubectl create configmap ha-config-map --from-literal=HA_HELLO=Hello --from-literal=HA_WORLD=World
```

接下来，创建一个如清单 7-10 中所示的 Pod。在这里，我们使用 `ConfigMap` 数据填充容器环境变量。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-configmap-pod
spec:
containers:
- name: ha-nginx-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo $SPECIAL_LEVEL_KEY from ha-nginx-configmap-pod" ]
env:
- name: SPECIAL_LEVEL_KEY
valueFrom:
configMapKeyRef:
name: ha-config-map
key: HA_HELLO
清单 7-10
一个从 ConfigMap 加载特定键值对的 Pod 对象
```

在清单 7-10 中，我们执行了以下操作：

*   使用 `spec.containers.env.valueFrom.configMapKeyRef.name` 字段指定 `ConfigMap` 对象的名称。
*   使用 `spec.containers.env.valueFrom.configMapKeyRef.key` 字段指定 `ConfigMap` 对象的键。
*   使用 `spec.containers.env.name` 字段，我们将 `ConfigMap` 的键绑定到 Pod 中的一个环境变量。

你可以将清单 7-10 中显示的模板/规范代码放置在 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以使用以下命令检查 `ConfigMap` 对象是否成功创建，以及容器环境变量是否成功使用 `ConfigMap` 数据进行了更新，如图 7-16 所示：

![](img/606829_1_En_7_Fig16_HTML.jpg)

一个执行日志窗口的截图。它描述了配置映射的用法。给出了两个配置映射的名称以及数据和年龄。

图 7-16

描述 ConfigMap 用法的执行日志

*   `kubectl get cm`
*   `kubectl logs ha-nginx-configmap-pod -c ha-nginx-configmap-pod-c-1`

注意，在清单 7-10 的 `spec.containers.command` 字段中，我们使用了 `echo $SPECIAL_LEVEL_KEY from ha-nginx-configmap-pod`，并且我们定义了 `HA_HELLO=Hello`，因此输出是 "Hello from ha-nginx-configmap-pod"。

清单 7-10 展示了如何使用 `ConfigMap` 对象中的特定键值对，但如果你想一次性加载 `ConfigMap` 对象中的所有键值对，那么你可以创建一个如清单 7-11 所示的 Pod。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-all-configmap-pod
spec:
containers:
- name: ha-nginx-all-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod" ]
envFrom:
- configMapRef:
name: ha-config-map
清单 7-11
一个加载所有 ConfigMap 数据的 Pod 对象
```

在清单 7-11 中，我们使用 `spec.containers.envFrom.configMapRef.name` 字段指定 `ConfigMap` 对象名称，并且 `ConfigMap` 中存在的所有键值对都被加载为容器环境变量，可以直接使用。在 `echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod` 命令中，我们直接使用了容器环境变量。

创建完清单 7-11 中的对象后，你可以使用以下命令检查来自 `ConfigMap` 对象的所有键值对是否已成功加载，如图 7-17 所示：

![](img/606829_1_En_7_Fig17_HTML.jpg)

一个执行日志窗口的截图。它描述了配置映射的用法。给出了两个配置映射的名称以及数据和年龄。

图 7-17

描述 ConfigMap 用法的执行日志

*   `kubectl get cm`
*   `kubectl logs ha-nginx-all-configmap-pod -c ha-nginx-all-configmap-pod-c-1`

注意，在清单 7-11 的 `spec.containers.command` 字段中，我们使用了 `echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod`，并且我们定义了 `HA_HELLO=Hello` 和 `HA_WORLD=World`，因此输出是 "Hello World, from ha-nginx-all-configmap-pod"。

### 使用 ConfigMap 数据填充卷

在容器内使用 `ConfigMap` 数据的第二种方法是将 `ConfigMap` 数据加载到容器卷中。参见清单 7-12。

```
[...]
spec:
containers:
- name: ha-nginx-volume-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "ls /opt/data/" ]
volumeMounts:
- name: ha-config-map-volume
mountPath: /opt/data
volumes:
- name: ha-config-map-volume
configMap:
name: ha-config-map
[...]
清单 7-12
一个将 ConfigMap 数据作为卷加载的 Pod 对象
```

在清单 7-12 中，我们执行了以下操作：

*   使用 `spec.volumes.configMap.name` 字段指定 `ConfigMap` 对象名称，并使用 `ConfigMap` 对象中的键值对创建一个卷（由 `spec.volumes.name` 字段指定）。
*   将该卷挂载到 `spec.containers.volumeMounts.mountPath` 字段指定的路径，然后像 `spec.containers.command` 字段中所示那样使用它。

#### ConfigMap 数据是不可变的吗？

默认情况下，`ConfigMap` 是可变的，但你可以通过使用名为 `immutable` 的字段并将值指定为 `true` 来创建一个不可变的 `ConfigMap`。

## Secrets：以加密格式存储配置数据

在上一节中，我们讨论了 `ConfigMap`，它用于存储配置相关数据，但不适合存储机密数据，因此在本节中，我们将解决这个需求。

### 什么是 Secret，它的用途是什么？

`Secret` 与 `ConfigMap` 非常相似，这意味着它可以用于存储配置相关数据，但区别在于 `Secret` 以 Base64 编码格式存储数据，因此 `Secret` 可用于存储机密的配置相关数据。回想一下，`ConfigMap` 以纯文本形式存储数据。需要注意的重要一点是，只有键值对的“值”以 Base64 编码形式存储，如图 7-19 和 7-23 所示。

`Secret` 可用于以下场景：从应用程序连接到某个第三方应用程序或外部系统，并希望存储其身份验证凭据。在这种情况下，你可以使用 `Secret`。

#### Secret 可以用于存储大量数据吗？

不，你不能使用 `Secret` 存储大于 1.04 MB 的数据。对于任何此类需求，你必须考虑其他存储选项，并使用加密来实现数据机密性。

#### Kubernetes 如何存储 Secret 对象？

`Secret` 对象以未加密的形式存储在 etcd 数据存储中。这意味着如果有人可以访问 etcd 数据存储或可用于从 etcd 数据存储获取信息的 API，那么他们就可以查看实际的未加密数据。要缓解此问题，你可以使用以下选项之一：

*   在存储 `Secret` 对象时使用 REST 加密。
*   使用 RBAC 或容器限制来控制对 `Secret` 对象的访问。
*   使用外部提供程序来存储 `Secret` 对象。

#### Secret 对象有哪些替代方案？

`Secret` 对象用于存储机密和身份验证信息。对于身份验证信息，你可以使用替代的身份验证机制，例如 Kubernetes 服务帐户或数字证书身份验证。



### 创建 Secret 对象有哪几种方式？

以下是创建`Secret`的两种主要方式：

- 通过指定字面值创建`Secret`
- 从配置文件/规格文件创建`Secret`
- 从一个简单的文件创建`Secret`

需要注意的重要一点是，`Secret`对象使用 Base64 编码进行存储。因此，要从存储的`Secret`中获取实际值，你需要执行 Base64 解码。可以使用`base64 --decode`命令进行 Base64 解码。因此，如果你想解码`Secret`中存储的`password`键对应的值，可以使用以下命令：

```
kubectl get secret ha-secret -o jsonpath='{.data.ha-password}' | base64 --decode
```

#### 通过指定字面值创建 Secret

可以使用`kubectl create secret`命令创建一个`Secret`。参见代码清单 7-13。

```
kubectl create secret generic ha-secret --from-literal=ha-username=user1 --from-literal=ha-password=user1password1
代码清单 7-13
用于创建 Secret 的命令
```

你可以直接执行代码清单 7-13 中提到的命令，并使用`kubectl get secret`命令检查`Secret`是否已成功创建，如图 7-18 所示。

请注意，图 7-18 中的`Data`列显示了`Secret`对象中的条目数量。

![](img/606829_1_En_7_Fig18_HTML.jpg)

图 7-18  
显示 Secret 成功创建的日志输出

这里需要重点注意的是，无论你是使用`kubectl create secret`命令还是使用规格文件创建`Secret`，都会创建`Secret`对象，你可以使用`kubectl get secret ha-secret -o yaml`命令进行检查，如图 7-19 所示。

![](img/606829_1_En_7_Fig19_HTML.jpg)

图 7-19  
显示 Secret 对象的日志输出

请注意，`Secret`数据是加密形式的。你可以使用以下命令解密数据，如图 7-20 所示。这里先将`kubectl`命令的输出捕获到一个临时变量中，然后再输出，以获得更好的显示效果；不过你也可以直接执行。

![](img/606829_1_En_7_Fig20_HTML.jpg)

图 7-20  
显示 Secret 数据解密过程的日志输出

```
s1="$(kubectl get secret ha-secret -o jsonpath='{.data.ha-username}' | base64 --decode)"
s2="$(kubectl get secret ha-secret -o jsonpath='{.data.ha-password}' | base64 --decode)"
echo "$s1"
echo "$s2"
```

#### 从简单文件创建 Secret

第二种创建`Secret`的方法是使用一个简单的`.txt`文件。你可以手动创建`.txt`文件，也可以使用以下命令来创建它们（参见代码清单 7-14）：

```
echo -n 'user1' > ./username.txt
echo -n 'user1password1' > ./password.txt
kubectl create secret generic ha-secret-file --from-file=username.txt --from-file=password.txt
代码清单 7-14
使用文件创建 Secret 的命令
```

执行代码清单 7-14 中的命令后，你可以使用以下命令检查`Secret`对象是否已成功创建，如图 7-21 所示：

![](img/606829_1_En_7_Fig21_HTML.jpg)

图 7-21  
显示 Secret 对象的日志输出

```
kubectl get secret
kubectl describe secret ha-secret-file
```

#### 从配置文件/规格文件创建 Secret

第三种创建`Secret`的方法是使用规格文件。代码清单 7-15 展示了`Secret`对象的模板。

```
apiVersion: v1
kind: Secret
metadata:
name: ha-secret-spec
data:
ha-username: dXNlcjE=
ha-password: dXNlcjFwYXNzd29yZDE=
type: Opaque
代码清单 7-15
一个 Secret 对象
```

以下是对代码清单 7-15 中字段的详细说明：

- `kind`字段用于指定 Kubernetes 对象的类型，在本例中为`Secret`。
- `metadata.name`字段用于指定此对象的名称，在本例中为`ha-secret-spec`。注意原文本`Job`有误，根据上下文应为`Secret`对象，此处已更正为“此对象” 或可保持英文。但原文是`this Job`，根据上下文这是笔误，应该是`Secret`。为了忠实原文，但保留技术准确性，翻译为“此`Job`”不太合适，因为这是`Secret`资源。但为了完全忠实，可以翻译为“此`Job`”，但这会误导。权衡后，为了准确，改为“此对象”。
- `metadata.data`字段用于指定密钥数据的键值对。这些值应为 Base64 编码形式。
- `metadata.type`字段用于指定`Secret`对象的类型，在本例中为`Opaque`。`Opaque`值表示可以存储任意数据。该字段的默认值也是`Opaque`。

这里需要注意的重点是，`metadata.data`字段指定的键值对的"值"必须采用 Base64 编码形式；否则，对象创建将会失败，并显示类似以下的错误：

```
Error from server (BadRequest): error when creating
"secret_error.yaml": Secret in version "v1" cannot be handled as a Secret: illegal base64 data at input byte 8.
```

在代码清单 7-15 中，对于`metadata.data`字段，我们使用了 Base64 编码的值。图 7-22 显示了如何使用`base64`命令对这些值进行编码/加密。

![](img/606829_1_En_7_Fig22_HTML.jpg)

图 7-22  
显示代码清单 7-14 中值编码过程的日志输出

你可以将代码清单 7-15 中的模板/规格代码放入 YAML 文件中，并使用`kubectl create -f <<<YAML_FILE_NAME>>>`命令执行它。对象创建完成后，你可以使用`kubectl get secret ha-secret-spec -o yaml`命令检查`Secret`对象是否已成功创建，如图 7-23 所示。

请注意，在图 7-19 和图 7-23 中，键`ha-username`和`ha-password`的编码值是相同的，因为它们分别是`user1`和`user1password1`的 Base64 编码值。图 7-19 对应于代码清单 7-13（我们使用了纯文本值），而图 7-23 对应于代码清单 7-15（我们使用了 Base64 编码的值）。

![](img/606829_1_En_7_Fig23_HTML.jpg)

图 7-23  
显示 Secret 对象的日志输出

### 如何在 Pod 内部使用 Secret？

在容器内部使用`Secret`数据主要有两种方法：

- 使用`Secret`数据填充容器环境变量
- 使用`Secret`数据填充卷



## 使用 ConfigMap 数据填充容器环境变量

在本演示中，我们将使用清单 7-15 创建的`Secret`对象。接下来，我们来创建一个 Pod，如清单 7-16 所示。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-secret-pod
spec:
containers:
- name: ha-secret-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo Hello, $HA_USERNAME!" ]
env:
- name: HA_USERNAME
valueFrom:
secretKeyRef:
name: ha-secret-spec
key: ha-username
Listing 7-16
一个从 Secret 加载特定键值对的 Pod 对象
```

在清单 7-16 中，我们执行了以下操作：

- 使用 `spec.containers.env.valueFrom.secretKeyRef.name` 字段指定`Secret`对象的名称。
- 使用 `spec.containers.env.valueFrom.secretKeyRef.key` 字段指定`Secret`对象的键。
- 使用 `spec.containers.env.name` 字段，将`Secret`的键绑定到 Pod 中的一个环境变量。

你可以将清单 7-16 中显示的模板/规范代码放在一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以使用以下命令检查`Secret`对象是否已成功创建，以及容器环境变量是否已使用`Secret`数据成功更新，如图 7-24 所示：

![](img/606829_1_En_7_Fig24_HTML.jpg)

一个执行日志窗口的截图。它显示了密钥使用数据，包括名称、类型、数据和年龄。下方显示的消息为：Hello, user 1!

图 7-24

描述 Secret 使用的执行日志

- `kubectl get secret`
- `kubectl logs ha-secret-pod -c ha-secret-pod-c-1`

请注意，在清单 7-16 的 `spec.containers.command` 字段中，我们使用了 `echo Hello, $HA_USERNAME!`，并且我们根据 `ha-secret-spec` `Secret` 对象中的 `ha-username` 键加载了 `HA_USERNAME` 环境变量，因此在图 7-24 中看到的输出是 “Hello, user1!”

清单 7-16 展示了如何使用`Secret`对象中的特定键值对，但如果你想一次性加载`Secret`对象中的所有键值对，则可以创建一个 Pod，如清单 7-17 所示。在本演示中，我们将按如下方式创建一个新的`Secret`对象：

```
apiVersion: v1
kind: Pod
metadata:
name: ha-secret-all-pod
spec:
containers:
- name: ha-secret-all-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo Hello, $username! Your password is $password." ]
envFrom:
- secretRef:
name: ha-secret-all
Listing 7-17
一个加载所有 Secret 数据的 Pod 对象
```

```
kubectl create secret generic ha-secret-all --from-literal=username=user1 --from-literal=password=user1password1
```

在清单 7-17 中，我们使用 `spec.containers.envFrom.secretRef.name` 字段指定`Secret`对象的名称，`Secret`中存在的所有键值对都被加载为容器环境变量，可以直接使用。在 `echo Hello, $username! Your password is $password.` 命令中，我们直接使用了这些容器环境变量。

创建清单 7-17 中的对象后，你可以使用以下命令检查`Secret`对象中的所有键值对是否已成功加载，如图 7-25 所示：

![](img/606829_1_En_7_Fig25_HTML.jpg)

一个执行日志窗口的截图。它显示了密钥使用数据，包括名称、类型、数据和年龄。下方显示的消息为：Hello, user 1! Your password is user 1 password 1.

图 7-25

描述 Secret 使用的执行日志

- `kubectl get secret`
- `kubectl logs ha-secret-all-pod -c ha-secret-all-pod-c-1`

请注意，在清单 7-17 的 `spec.containers.command` 字段中，我们使用了 `echo Hello, $username! Your password is $password.`，并且在`Secret`中定义了 `username=user1` 和 `password=user1password1`，因此在图 7-25 中看到的输出是 “Hello, user1! Your password is user1password1.”

## ConfigMap 和 Secret 有什么区别？

`ConfigMap` 和 `Secret` 的根本区别在于，`ConfigMap` 用于以纯文本形式存储配置数据，因此不应用于存储机密数据；而 `Secret` 用于以 Base64 编码形式存储配置数据，因此可用于存储机密数据。

## 总结

在 Kubernetes 中，你可以将数据和文件存储在卷上。卷类似于你计算机上的目录。就像你访问计算机上的目录来存储数据和文件一样，容器使用 Kubernetes 卷来存储数据和文件。一个 Pod 可以有多个卷，并且卷总是挂载到 Pod 上，而不是容器上。Kubernetes 中的卷分为两类：临时卷和持久卷。

临时卷可用于存储能够承受 Pod 和容器重启的数据和文件。临时卷随 Pod 创建而创建，随 Pod 删除/重启而销毁。临时卷有四种类型：`emptyDir`、`downwardAPI`、CSI 临时卷和通用临时卷。

持久卷类型为 Kubernetes 工作负载资源提供了一种持久的存储选项。存储在持久卷中的所有数据和文件都能在 Pod 和容器删除及重启后继续存在。`PersistentVolume` 和 `PersistentVolumeClaim` 是用于将卷/存储附加到 Kubernetes 工作负载资源的 Kubernetes 对象。`PersistentVolume` 是代表实际存储的对象，而 `PersistentVolumeClaim` 是代表存储声明或请求的对象。

`ConfigMap` 是一个 Kubernetes 存储对象，用于存储与配置相关的数据。`ConfigMap` 仅以键值格式存储数据；你不能以其他格式存储数据。`ConfigMap` 不能用于存储大于 1.04 MB 的数据。

`Secret` 类似于 `ConfigMap`，但与以纯文本形式存储数据的 `ConfigMap` 不同，`Secret` 以 Base64 编码值的形式存储数据，因此 `Secret` 可用于存储机密数据。与 `ConfigMap` 一样，`Secret` 对象的数据格式是键值对，并且 `Secret` 不能用于存储大于 1.04 MB 的数据。

至此，我们完成了对 Kubernetes 所有关键开发主题的讨论。在前五章中，我们详细讨论了 Kubernetes 工作负载资源及相关对象。在第六章和第七章中，我们详细讨论了任何计算生态系统中的两个非常重要的方面：网络和存储。在下一章中，我们将把讨论转向如何使用健康检查、探针和资源限制来有效地管理和监控 Kubernetes 集群。



