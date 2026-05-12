# clean
$ kubectl delete -k .
```

当使用`kubectl apply`命令并带上`-k`标志时，`kubectl`会在命令行指定的目录（此处为当前目录）中查找`kustomization.yaml`文件并应用它。  

一个`kustomization.yaml`文件包含不同类型的指令：
* `resources`指令：指向清单文件
* `patches`指令：将指定的补丁应用到这些清单
* `modifiers`指令：以特定方式修改这些清单

因此，当`kubectl`应用一个包含`kustomization.yaml`文件的目录时，它会首先加载资源，然后打补丁并修改它们，最后像`kubectl apply -f`命令那样应用最终的清单。  

回到我们的示例，`kustomization.yaml`文件只包含`resources`指令；因此它等效于直接应用`deployment.yaml`和`service.yaml`两个文件。  

现在我们将为开发环境创建一个覆盖层。以下是该覆盖层的`kustomization`及相关文件：

```yaml
// dev/kustomization.yaml
bases:
- ../base/
resources:
- namespace.yaml
namespace: dev
commonLabels:
  env: dev
patchesStrategicMerge:
- resources-patch.yaml
```

```yaml
// dev/namespace.yaml
kind: Namespace
metadata:
  name: dev
```

```yaml
// dev/resources-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  template:
    spec:
      containers:
      - name: nginx
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
```

在`kustomization.yaml`文件中，`bases`指令指明此覆盖层基于`../base/`目录中的`kustomization`文件。  

然后，包含了一些新的资源：此处是用于创建`dev`命名空间的清单文件。

下面，某些修饰符会被应用：`namespace` 会修改每个资源清单，将 `metadata.namespace` 的值设置为 `dev`，而 `commonLabels` 会向每个资源清单添加 `env: dev` 标签。

最后，将应用在 `resources-patch.yaml` 中找到的补丁，以向 `Deployment` 添加资源请求。

还可以使用其他一些修饰符，包括：

- `namePrefix` 和 `nameSuffix` 会使用给定的前缀或后缀修改每个资源清单的 `metadata.name`。
- `commonAnnotations` 会向每个资源清单添加注解。
- `images` 是一个新旧镜像名称的映射，用于更改清单中容器镜像名称的值。
- `replicas` 会更改每个相关资源清单的副本数。

作为练习，你可以为生产环境创建覆盖层（overlay），并包含针对生产环境的特定补丁和修饰符。

#### 滚动配置更新

`configMapGenerator` 和 `secretGenerator` 这两个指令用于从 `kustomization.yaml` 文件生成 ConfigMap 和 Secret。
当这些生成器创建 ConfigMap 或 Secret 时，它们会向其名称添加一个随机后缀，并且容器对此资源的引用也会被修改以包含这个后缀。这样一来，当你更新一个生成的 ConfigMap 或 Secret 时，会创建一个新的资源，更有趣的是，引用此资源的 Deployment 也会被更新，以更改 ConfigMap/Secret 的名称；新的 Pod 将通过滚动更新启动，以应用这个新配置。

以下是一个示例，展示了为从 ConfigMap 提供静态文件的 nginx 容器准备的清单：

```yaml
// deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      volumes:
        - name: static-files
          configMap:
            name: static-files
      containers:
        - image: nginx
          name: nginx
          volumeMounts:
            - mountPath: /usr/share/nginx/html
              name: static-files
```

*<!-- index.html -->*  
`version 1`

```yaml
// kustomization.yaml
resources:
  - deployment.yaml
configMapGenerator:
  - name: static-files
    files:
      - index.html
```

让我们使用 Kustomize 应用这些清单：

```bash
$ kubectl apply -k .
configmap/static-files-ck2b6hc6th created
deployment.apps/nginx created
```

我们可以看到，创建的 ConfigMap 名为 `static-files-ck2b6hc6th`，尽管我们在 `configMapGenerator` 指令中将其命名为 `static-files`。同样，我们可以看到 Deployment 的 PodTemplate 中引用的 ConfigMap 也是 `static-files-ck2b6hc6th`，而不是指定的 `static-files`：

```bash
$ kubectl get deployments.apps nginx -o jsonpath='{.spec.template.spec.volumes[0].configMap.name}'
static-files-ck2b6hc6th
```

现在，编辑 `index.html` 文件，然后再次应用 `kustomization.yaml` 文件：

```bash
$ echo 'version 2' > index.html
$ kubectl apply -k .
configmap/static-files-bg9hg69mh9 created
deployment.apps/nginx configured
```

```bash
$ kubectl get deployments.apps nginx -o jsonpath='{.spec.template.spec.volumes[0].configMap.name}'
static-files-bg9hg69mh9
```

```bash
$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

你可以看到，一个新的名为 `static-files-bg9hg69mh9` 的 ConfigMap 已被创建，Deployment 也已更新以引用这个新的 ConfigMap，并且 Deployment 发生了一次滚动更新。

请注意，你可以通过使用 `disableNameSuffixHash` 选项来禁用此行为：

```yaml
configMapGenerator:
  - name: static-files
    files:
      - index.html
    options:
      disableNameSuffixHash: true
```

## 附录 A CKA 1.19 课程大纲：2020 年 9 月

**集群架构、安装与配置 (25%)**

- **管理基于角色的访问控制 (RBAC)**。第 11 章
- **使用 kubeadm 安装基本集群**。第 1 章
- **管理高可用 Kubernetes 集群**。第 1 章
- **为部署 Kubernetes 集群配置底层基础设施**。第 1 章


# 使用 `kubeadm` 对 Kubernetes 集群执行版本升级

第 15 章

# 实现 `etcd` 的备份与恢复

"备份集群"、"恢复集群"，第 15 章

© Philippe Martin 2021

P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2`](https://doi.org/10.1007/978-1-4842-6494-2#DOI)

## 附录 A CKA 1.19 考试大纲：2020 年 9 月

### 工作负载与调度 (15%)

**理解部署以及如何执行滚动更新和回滚。**

"ReplicaSet 控制器"、"部署控制器"、"更新与回滚"及"部署策略"，第 5 章

**使用 ConfigMap 和 Secret 配置应用程序。**

第 6 章

**掌握如何扩展应用程序。**

第 7 章

**理解用于创建健壮、自愈型应用程序部署的原语。**

第 8 章

**理解资源限制如何影响 Pod 调度。**

"资源请求"，第 9 章

**了解清单管理与常用模板工具。**

"Helm"、"Kustomize"，第 16 章

### 服务与网络 (20%)

**理解集群节点上的主机网络配置。**

第 1 章

**理解 Pod 之间的连通性。**

第 1 章

**理解 ClusterIP、NodePort 和 LoadBalancer 服务类型以及端点。**

第 10 章

**掌握如何使用 Ingress 控制器和 Ingress 资源。**

第 10 章

**掌握如何配置和使用 CoreDNS。**

第 1 章

**选择合适的容器网络接口插件。**

第 1 章

### 存储 (10%)

**理解存储类和持久卷。**

第 12 章

**理解卷模式、访问模式和卷的回收策略。**

"访问模式"、"声明持久卷"，第 12 章

**理解持久卷声明原语。**

"声明持久卷"，第 12 章

**掌握如何为应用程序配置持久化存储。**

"持久卷"，第 12 章

### 故障排查 (30%)

**评估集群和节点日志。**

第 2 章

**理解如何监控应用程序。**

"自动扩缩"，第 7 章；"`kubectl`"，第 16 章

**管理容器的标准输出和标准错误日志。**

第 14 章中的日志记录

**排查应用程序故障。**

基本日志记录，"`kubectl`"，第 16 章

**排查集群组件故障。**

第 2 章

**排查网络问题。**

第 2 章，第 10 章，"`kubectl`"，第 16 章

## 附录 B CKAD 1.18 考试大纲：2020 年 4 月

### 核心概念 (13%)

**理解 Kubernetes API 原语。**

第 4 章和第 5 章

**创建和配置基本的 Pod。**

第 5 章

### 配置 (18%)

**理解 ConfigMap。**

第 6 章

**理解 SecurityContext。**

"安全上下文"，第 11 章

**定义应用程序的资源需求。**

"资源请求"，第 9 章；"资源限制与服务质量 (QoS) 类别"，第 8 章

**创建和使用 Secret。**

第 6 章

**理解 ServiceAccount**

"服务账户认证"，第 11 章

© Philippe Martin 2021



# P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2`](https://doi.org/10.1007/978-1-4842-6494-2#DOI)

## 附录 B CKAD 1.18 课程大纲：2020 年 4 月

### 多容器 Pod（10%）

**理解多容器 Pod 设计模式（例如，ambassador、adapter、sidecar）**。

第 13 章

### 可观测性（18%）

**理解 LivenessProbes 和 ReadinessProbes**。

"Liveness Probes"、"关于 Readiness Probes 的说明"，第 8 章；"Readiness Probes"，第 10 章

**理解容器日志记录**。

基本日志记录

**理解如何在 Kubernetes 中监控应用程序**。

"自动缩放"，第 7 章

**理解如何在 Kubernetes 中进行调试**

"与应用程序交互"，第 16 章

### Pod 设计（20%）

**理解 Deployment 以及如何执行滚动更新**。

"更新与回滚"、"部署策略"，第 5 章

**理解 Deployment 以及如何执行回滚**。

"更新与回滚"，第 5 章

**理解 Job 和 CronJob**。

"运行 Job"，第 5 章

**理解如何使用标签、选择器和注解**。

"标签与选择器"、"注解"，第 4 章；第 10 章中的 Service 选择器，"使用标签选择器将 Pod 调度到特定节点"，第 9 章

## 附录 B CKAD 1.18 课程大纲：2020 年 4 月

### 服务与网络（13%）

**理解** **Service**。

第 10 章

**展示对 NetworkPolicy 的基本理解**。

"网络策略"，第 11 章

### 状态持久化（8%）

**理解用于存储的 PersistentVolumeClaim**。

"持久卷"，第 12 章

## 索引

### A, B

- `CronJob` 控制器
  - `concurrencyPolicy`，45
  - `Adapter` 容器，173
  - 调度格式，45
  - `Ambassador` 容器，173
  - 基于时间的调度，44

- API 服务器请求
  - 无响应，133
  - 响应，132, 133

- CKA 1.19 课程大纲
  - 集群架构，219
  - 配置，219
  - 安装，219
  - 网络，220
  - 调度，220
  - 服务，220
  - 存储，221
  - 故障排除，221
  - 工作负载，220

- CKAD 1.18 课程大纲
  - 概念，223
  - 配置，223
  - 多容器 Pod，224
  - 网络，225
  - 可观测性，224
  - Pod 设计，224
  - 服务，225
  - 状态持久化，225

### C

- `ClusterIP`，105, 106
- 配置文件
  - `ConfigMap`，60–62
  - Pod 字段，64–66
  - 资源字段，66, 68
  - Secret，62, 63
  - 数据源，68, 69, 71
- 配置应用程序
  - `Args` 字段，47, 48
  - 环境变量，48
- 容器规范
  - 能力，147
  - `SELinux`，146



## 索引

## D，E，F

### 调试

控制平面组件，第 11–13 页
容器内部，第 178 页
控制平面服务，第 12 页
服务，第 178、179 页

### 声明式值

环境变量，第 49 页
命令式形式，第 50 页
部署控制器，第 29–31 页
重建策略，第 36 页
滚动更新策略，第 36、37 页

### Docker 注册表

计算资源，第 1–4 页
imagePullSecrets，第 152–155 页
控制平面节点，第 7、8 页
Docker 服务，第 4、5 页
安装，第 6 页
工作节点，第 8 页

### G

授予凭据，kubelet，第 156 页

### H

Helm
图表
配置
创建，第 208、209 页
安装，第 206–208 页
指令，第 214 页
安装，第 205 页
Linux，第 205 页
macOS，第 205 页
Windows，第 206 页
Kustomize，第 216 页

HorizontalPodAutoscaler (HPA)
资源，第 74、76 页
配置工作负载，第 198、199 页
开发机器，第 16–18 页
Ingress
访问应用程序，第 109–111 页
访问点，第 106 页
HTTPS 协议，第 111–113 页
nginx 安装，第 107–109 页
Init 容器，第 169 页

### J

JSON Web 令牌 (JWTs)，第 127 页

### K

kubeadm

kubectl
annotate，第 201 页
应用程序
资源，第 196–198 页
授权，第 201 页
命令，第 23 页
ConfigMap，第 214 页
disableNameSuffixHash
选项，第 217 页
index.html 文件，第 216 页
nginx 容器，第 215 页
PodTemplate，第 216 页
命令，第 212 页
创建文件，第 210、211 页
-f 命令，第 212 页
kustomization/关联
文件，第 212、213 页
kustomization.yaml 文件，第 212 页
修饰符，第 214 页
Pod 集合，第 180 页
resources-patch.yaml，第 214 页
stdout/stderr，第 182 页
文档，第 204 页
暴露 Pod，第 200 页
通用命令，第 195、196 页
安装，第 6 页
交互，应用程序，第 202、203 页
kubeconfig 文件，第 194、195 页
标签，第 201 页

### M

手动扩缩，第 73、74 页
Metrics Server，第 74、182 页
监控，第 182、183 页

用户/组，第 146 页

容器规格，第 26、27 页

© Philippe Martin 2021
P. Martin，*Kubernetes*，<https://doi.org/10.1007/978-1-4842-6494-2>



### 多容器 Pods

- Linux, 15
- 后端服务, 171, 172
- macOS, 16
- 初始化存储, 170, 171
- 管理集群, 203, 204
- Windows, 16

## **N, O**

- `kubectl describe`
    - 命令, 12, 175
- `NetworkPolicy`
- `kubectl describe service`
    - 资源, 147–151
- 命令, 179
- `NodePort`, 106, 107
- `kubectl exec` 命令, 178
- `kubectl get events` 命令, 177
- `kubectl logs` 命令, 12, 180
- `kubectl rollout`, 32
- `kubectl top` 命令, 182
- `kubelet` 服务, 12
- `kube-proxy`, 11
- `kube-system` 命名空间, 12

## **P, Q**

- `Kustomize`, 209
- `持久卷 (PV)`
    - 访问模式, 160

## **L**

- `日志`
    - 集群级别, 181
    - 命令, 181
    - 节点级别, 181
- `PersistentVolumeClaim`
    - 资源, 161, 163, 164
- `Pods`
    - 控制器, 27, 28
    - `Job` 控制器, 38
    - `ReplicaSet` 控制器, 28, 29
    - 运行单个 Pod, 38–40
    - 运行多个 Pods 至其中一个完成, 41, 42
    - 运行多个 Pods 至全部完成, 42–44
    - `spec.backoffLimit`, 38
    - 更新/回滚, 31–35
- `Kubernetes 资源`
    - 注解, 22
    - 事件, 176, 177
    - `kubectl get events`, 177
    - 规范字段, 24–26
    - 标签/选择器, 20–22
    - 命名空间, 19, 20
    - 组成部分, 19
    - 类型, 175
- `滚动更新` 策略, 36, 37

## **S, T**

- `调度 Pods`
    - 为节点添加标签, 90
    - `DaemonSet`
        - Kubernetes, 92, 93
    - 声明资源请求, 97
        - `kubectl set resources` 命令, 96
    - 标签选择器, 89
    - 手动调度, 92
    - `nodeName` 字段, 89
    - 将节点选择器应用于 Pods, 90, 91
    - 资源请求, 96
    - 运行多个调度器, 98, 99
    - 轮询调度器, 99, 100
    - 静态 Pods, 94, 95
- `安全上下文`
    - Pod 规范, 143
    - `SELinux` 上下文, 145
    - `Sysctls`, 145, 146
    - 用户/组, 143, 144
- `自愈`
    - 命令存活探针, 84
    - 部署, 80, 81
    - HTTP 请求存活探针, 83
    - 存活探针, 81, 82
    - 维护模式, 79, 80
    - OoS, 86, 87
    - 就绪探针, 82
    - 定期调度, 79
    - TCP 连接存活探针, 85
- `服务账户`
    - 认证, 127–131
- `Service Kubernetes 资源`
    - `ClusterIP`, 105, 106
    - 端点, 103, 105
    - `externalname`, 106
    - `kubectl expose` 命令, 101
    - 负载均衡器, 106
    - `NodePort`, 106
    - 就绪探针, 103
    - 选择器, 103
- `Sidecar` 容器, 172, 173, 182
- `静态 Pods`, 94
- `systemd` 命令行工具, 12

## **U**

- `升级集群`
    - 备份, 190
    - 控制平面节点, 185–187
    - 操作系统, 189
    - 恢复, 190, 191
    - 工作节点, 188, 189

## **V, W, X, Y, Z**

- `虚拟私有云 (VPC)`, 1, 2

---

## 索引

## **R**

- `RBAC` 模式
    - `RoleBinding`/`ClusterRoleBinding`, 136, 137
    - role/`ClusterRole`, 134, 135
    - role-read 角色, 137, 138, 140, 142
- `引用所有值`
    - 声明式形式, 54, 55
    - 命令式形式, 55
    - Pod 字段, 56, 58
    - 资源字段, 58–60
- `引用特定值`
    - 声明式形式, 50, 52
    - 命令式形式, 53
- `预拉取镜像`, 155, 156
- `Prometheus 系统`
    - 告警管理器, 183
    - 应用开发者, 183
    - 集群管理员, 183
    - 定义, 183
    - Grafana 仪表盘, 183
    - 服务器, 183
- `普通用户认证`
    - Bearer 令牌认证, 124–127
    - 客户端证书, 116–118, 120
    - 不同方法, 115
    - HTTP 基本认证, 121–123
- `持久卷 (PV)`
    - 自动配置, 165, 166, 168
    - 清理, 165
    - 声明, 157
    - NFS 卷, 157, 159
    - `PersistentVolumeClaim` 资源, 161, 163, 164

---



# 目录

* 关于作者
* 关于技术审阅者
* 引言
* 第 1 章：使用 kubeadm 创建集群
  * 配置计算资源
  * 在主机上安装 Docker
  * 在主机上安装 kubeadm、kubelet 和 kubectl
  * 初始化控制平面节点
  * 加入工作节点
* 第 2 章：控制平面组件
  * 探索控制平面服务
* 第 3 章：访问集群
  * 在开发机器上安装 kubectl
    * Linux
    * macOS
    * Windows
  * 从开发机器访问集群
* 第 4 章：Kubernetes 资源
  * 命名空间
  * 标签与选择器
  * 注解
* 第 5 章：工作负载
  * Pod 规范
  * 容器规范
  * Pod 控制器
  * ReplicaSet 控制器
  * Deployment 控制器
  * 更新与回滚
  * 部署策略
    * Recreate 策略
    * RollingUpdate 策略
  * 运行任务
    * Job 控制器
    * 运行单个 Pod 直至完成
    * 运行多个 Pod 直至有一个完成
    * 运行多个 Pod 直至指定数量完成
  * CronJob 控制器
    * 调度格式
* 第 6 章：配置应用程序
  * 命令参数
  * 环境变量
  * 直接声明值
    * 声明式形式
    * 命令式形式
  * 引用 ConfigMap 和 Secret 中的特定值
    * 声明式形式
    * 命令式形式
  * 引用 ConfigMap 和 Secret 中的所有值
    * 声明式形式
    * 命令式形式
  * 引用 Pod 字段中的值
  * 引用容器资源字段中的值
  * 来自 ConfigMap 的配置文件
  * 来自 Secret 的配置文件
  * 来自 Pod 字段的配置文件
  * 来自容器资源字段的配置文件
  * 来自不同来源的配置文件
* 第 7 章：扩展应用程序
  * 手动扩展
  * 自动扩展
* 第 8 章：应用程序自愈
* 控制器的救援
  * 存活探针
  * 关于就绪探针的说明
  * HTTP 请求存活探针
  * 命令存活探针
  * TCP 连接存活探针
  * 资源限制与服务质量（QoS）类别
* 第 9 章：调度 Pod
  * 使用标签选择器将 Pod 调度到特定节点
  * 为节点添加标签
  * 为 Pod 添加节点选择器
  * 手动调度
  * DaemonSet
  * 静态 Pod
  * 资源请求
  * 命令式形式
  * 声明式形式
  * 运行多个调度器
  * 检查调度器事件
* 第 10 章：服务发现与负载均衡
  * Service
    * 选择器
    * 就绪探针
    * 端点
  * Service 类型
    * ClusterIP
    * NodePort
    * LoadBalancer
    * ExternalName
  * Ingress
    * 安装 nginx Ingress 控制器
    * 访问应用程序
    * HTTPS 与 Ingress
* 第 11 章：安全
  * 身份认证
    * 普通用户身份认证
      * 客户端证书认证
      * HTTP 基本认证
      * Bearer Token 认证
    * 服务账户身份认证
    * 集群外的服务账户
  * 授权
  * API Server 请求剖析
    * 资源请求
    * 非资源请求
  * 用于授权的请求属性
  * RBAC 模式
    * Role 和 ClusterRole
    * RoleBinding 和 ClusterRoleBinding
    * 示例
  * 安全上下文
    * Pod 层级
    * 用户与组
      * SELinux 选项
      * Sysctls
  * 容器层级
    * 用户与组
    * SELinux 选项
    * 能力
    * 其他
  * 网络策略
  * 使用私有 Docker 仓库
    * 使用 imagePullSecrets
  * 在节点上预拉取镜像
  * 向 kubelet 提供凭据



-   第 12 章：持久卷
    -   创建 NFS 持久卷
    -   访问模式
    -   申领持久卷
    -   清理
    -   使用自动配置的持久卷
    -   清理
-   第 13 章：多容器 Pod 设计模式
    -   Init 容器
    -   初始化存储
    -   等待另一个服务就绪
    -   Sidecar 容器
    -   Adapter 容器
    -   Ambassador 容器
-   第 14 章：可观测性
    -   在 Kubernetes 层面调试
    -   在容器内部调试
    -   调试服务
    -   日志记录
    -   节点层面日志记录
    -   使用节点日志代理进行集群级别日志记录
    -   使用 Sidecar 将日志重定向到标准输出
    -   监控
    -   使用 Prometheus 进行监控
-   第 15 章：升级集群
    -   升级控制器
    -   升级工作节点
    -   升级操作系统
    -   备份集群
    -   恢复集群
-   第 16 章：命令行工具
    -   kubectl
    -   管理 kubeconfig 文件
    -   通用命令
    -   创建应用资源
        -   创建和参数化工作负载
    -   配置工作负载
    -   暴露 Pod
    -   授权
    -   注解与标签
    -   与应用交互
    -   管理集群
    -   获取文档
    -   Helm
    -   在开发机上安装 Helm
        -   Linux
        -   macOS
        -   Windows
    -   安装 Charts
    -   创建你自己的 Charts
    -   Kustomize
    -   开发与生产环境示例
    -   滚动配置更新
-   附录 A：CKA 1.19 课程大纲：2020 年 9 月
    -   集群架构、安装与配置（25%）
    -   工作负载与调度（15%）
    -   服务与网络（20%）
    -   存储（10%）
    -   故障排查（30%）
-   附录 B：CKAD 1.18 课程大纲：2020 年 4 月
    -   核心概念（13%）
    -   配置（18%）
    -   多容器 Pod（10%）
    -   可观测性（18%）
    -   Pod 设计（20%）
    -   服务与网络（13%）
    -   状态持久化（8%）
-   索引
