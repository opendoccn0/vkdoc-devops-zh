# Kubernetes 安全与认证

## 配置集群和用户

`CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')`

`kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_NAME \ --server=$CLUSTER_ENDPOINT \ --certificate-authority=cluster.crt --embed-certs`

输出：`Cluster "cka" set.`

命令`kubectl config set-credentials`用于写入用户信息：

`USER_NAME=pmartin`

`kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \ --username=pmartin --password=mypassword`

输出：`User "pmartin" set.`

命令`kubectl config set-context`用于写入上下文信息，`kubectl config use-context`用于选择当前上下文：

`kubectl --kubeconfig=userconfig config set-context default \ --cluster=$CLUSTER_NAME \ --user=$USER_NAME \ --namespace=default`

输出：`Context "default" created.`

`kubectl --kubeconfig=userconfig config use-context default`

输出：`Switched to context "default".`

管理员可以通过以下命令授权用户读取节点信息（更多详情请参见“授权”章节）：

`kubectl create clusterrole nodes-read \ --verb=get,list,watch --resource=nodes`

输出：`clusterrole.rbac.authorization.k8s.io/nodes-read created`

`kubectl create clusterrolebinding pmartin-nodes-read \ --clusterrole=nodes-read --user=pmartin`

输出：`clusterrolebinding.rbac.authorization.k8s.io/pmartin-nodes-read created`

管理员现在可以将此`userconfig`文件发送给用户。

以`pmartin`身份，尝试使用`userconfig`列出节点和 Pod：

`kubectl --kubeconfig=userconfig get nodes`

```
NAME       STATUS   ROLES    AGE   VERSION
controller Ready    master   8h    v1.18.6
worker-0   Ready    <none>   8h    v1.18.6
worker-1   Ready    <none>   8h    v1.18.6
```

`kubectl --kubeconfig=userconfig get pods`

```
Error from server (Forbidden): pods is forbidden: User "pmartin" cannot list resource "pods" in API group "" in the namespace "default"
```

用户按预期可以查看节点，但希望没有权限获取 Pod 信息——因为仅授予了明确允许的访问权限。

### Bearer Token 认证

要使 Kubernetes API 服务器支持 Bearer Token 认证，必须指定以下选项：

`--token-auth-file=somefile`

创建`/etc/kubernetes/pki/tokens`文件，内容如下：

`echo 22C1192A24CE822DDB2CB578BBBD8,foobar,foobar | \ sudo tee /etc/kubernetes/pki/tokens`

`sudo chmod 600 /etc/kubernetes/pki/tokens`

并将该选项添加到`/etc/kubernetes/manifests/kube-apiserver.yaml`文件中：

```
[...]
spec:
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=10.240.0.10
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC
    - --token-auth-file=/etc/kubernetes/pki/tokens
[...]
```

通过查看 AGE 信息确认 API 服务器已重启以应用更改：

`kubectl get pods -n kube-system kube-apiserver-controller`

```
NAME                      READY   STATUS    RESTARTS   AGE
kube-apiserver-controller 1/1     Running   3          15s
```

现在用户`foobar`已在 API 服务器中注册，为该用户创建一个 kubeconfig 文件。

kubeconfig 文件包含三部分：服务器信息、用户信息和上下文信息。

命令`kubectl config set-cluster`用于写入服务器信息。

注意以下命令中使用了`--kubeconfig=userconfig`标志。当设置该标志时，`kubectl`工具将操作此文件，而非默认的`~/.kube/config`：

`CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')`

`CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')`

`echo -n $CLUSTER_CA | base64 -d > cluster.crt`

`CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')`

`kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_NAME \ --server=$CLUSTER_ENDPOINT \ --certificate-authority=cluster.crt --embed-certs`

输出：`Cluster "cka" set.`

`kubectl config set-credentials`命令用于写入用户信息：

```
$ USER_NAME=foobar
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \
  --token=22C1192A24CE822DDB2CB578BBBD8
```

输出：`User "foobar" set.`

`kubectl config set-context`命令用于写入上下文信息，`kubectl config use-context`用于选择当前上下文：

```
$ kubectl --kubeconfig=userconfig config set-context default \
  --cluster=$CLUSTER_NAME \
  --user=$USER_NAME \
  --namespace=default
```

输出：`Context "default" created.`

```
$ kubectl --kubeconfig=userconfig config use-context default
```

输出：`Switched to context "default".`

管理员可以通过以下命令授权用户读取节点信息（更多内容请参见“授权”章节）：

```
$ kubectl create clusterrole nodes-read \
  --verb=get,list,watch --resource=nodes
```

输出：`clusterrole.rbac.authorization.k8s.io/nodes-read created`

```
$ kubectl create clusterrolebinding foobar-nodes-read \
  --clusterrole=nodes-read --user=foobar
```

输出：`clusterrolebinding.rbac.authorization.k8s.io/foobar-nodes-read created`

管理员现在可以将`userconfig`文件发送给用户。

## 第 11 章 安全性

现在以`foobar`身份，使用`userconfig`文件尝试列出节点和 Pod：

```
$ kubectl --kubeconfig=userconfig get nodes
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   8h    v1.18.6
worker-0     Ready    <none>   8h    v1.18.6
worker-1     Ready    <none>   8h    v1.18.6
```

```
$ kubectl --kubeconfig=userconfig get pods
Error from server (Forbidden): pods is forbidden: User "foobar"
cannot list resource "pods" in API group "" in the namespace "default"
```

用户按预期可以查看节点信息，并且（希望如此）没有获取 Pod 的权限——因为只有明确授予的访问权限才会被授权。

### 服务账户认证

与普通用户不同，服务账户由 Kubernetes API 管理。认证通过 JSON Web 令牌（JWT）处理。

当在命名空间中创建`ServiceAccount`时，`Token`控制器会在同一命名空间中创建一个 Secret，其名称以服务账户名称为前缀，并填充 API 服务器的公共 CA、签名令牌以及当前命名空间的名称。

当创建命名空间时，`Service Account`控制器会在该命名空间中创建一个默认服务账户。这一创建过程又会触发关联 Secret 的创建。

Pod 规约中的`serviceAccountName`字段指定了附加到 Pod 的服务账户。默认情况下，如果未指定任何服务账户名称，其值为`default`。可以将 Pod 规约的`automountServiceAccountToken`字段设置为`false`，以指示不应使用任何服务账户。

与 Pod 服务账户关联的 Secret 会自动挂载到 Pod 文件系统的已知目录中。Pod 内部的 Kubernetes 客户端知道此路径，并使用这些凭据连接到 API 服务器。

作为示例，让我们创建一个服务账户并将其用于包含`kubectl`命令的容器，以测试容器内部的访问权限：

```
##### 为 kubectl Pod 创建服务账户
$ kubectl create serviceaccount kubectl
serviceaccount/kubectl created

##### 获取关联 Secret 的名称
$ SECRET_NAME=$(kubectl get sa kubectl -o jsonpath='{.secrets[0].name}')

##### 显示 Secret 内容
$ kubectl get secret $SECRET_NAME -o yaml
[...]

##### 创建 nodes-read 集群角色
$ kubectl create clusterrole nodes-read \
  --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read created

# 将 nodes-read 角色绑定到 default 命名空间中的 kubectl 服务账户
$ kubectl create clusterrolebinding default-kubectl-nodes-read \
  --clusterrole=nodes-read --serviceaccount=default:kubectl
clusterrolebinding.rbac.authorization.k8s.io/default-kubectl-nodes-read created

##### 使用 kubectl 服务账户运行 kubectl 容器
$ kubectl run kubectl \
```

```yaml
--image=bitnami/kubectl:latest \
--serviceaccount=kubectl \
--command sh -- -c "sleep $((10**10))"
pod/kubectl created

##### 连接到 kubectl 容器
$ kubectl exec -it kubectl bash

##### 获取节点信息
$ kubectl get nodes
```

名称        状态    角色    存活时间    版本

controller  Ready   master  10h        v1.18.6

worker-0    Ready   <none>  10h        v1.18.6

worker-1    Ready   <none>  10h        v1.18.6

```
##### 尝试获取 Pod 信息
$ kubectl get pods
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:default:kubectl" cannot list resource "pods"
in API group "" in the namespace "default"
```

```
##### 显示从服务账户挂载的文件
$ ls /var/run/secrets/kubernetes.io/serviceaccount/
ca.crt namespace token
```

### 集群外的服务账户

请注意，与服务账户关联的令牌也可在集群外部使用。例如，您可以创建一个包含此令牌的 kubeconfig 文件，并在开发机器上使用它：

```bash
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
```

第 11 章 安全

```bash
$ CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
$ echo -n $CLUSTER_CA | base64 -d > cluster.crt
$ CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')
$ kubectl --kubeconfig=saconfig config set-cluster $CLUSTER_NAME \
  --server=$CLUSTER_ENDPOINT \
  --certificate-authority=cluster.crt --embed-certs
Cluster "cka" set.
$ USER_NAME=kubectl
$ SECRET_NAME=$(kubectl get sa kubectl -o jsonpath='{.secrets[0].name}')
$ TOKEN=$(kubectl get secrets $SECRET_NAME -o jsonpath='{.data.token}' | base64 -d)
$ kubectl --kubeconfig=saconfig config set-credentials $USER_NAME \
  --token=$TOKEN
User "kubectl" set.
$ kubectl --kubeconfig=saconfig config set-context default \
  --cluster=$CLUSTER_NAME \
  --user=$USER_NAME \
  --namespace=default
Context "default" created.
$ kubectl --kubeconfig=saconfig config use-context default
Switched to context "default".
```

第 11 章 安全

```bash
##### 列出节点
$ kubectl --kubeconfig=saconfig get nodes
```

名称        状态    角色    存活时间    版本

controller  Ready   master  10h        v1.18.6

worker-0    Ready   <none>  10h        v1.18.6

worker-1    Ready   <none>  10h        v1.18.6

```bash
##### 尝试列出 Pod
$ kubectl --kubeconfig=saconfig get pods
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:default:kubectl" cannot list resource "pods" in API group "" in the namespace "default"
```

### 授权

Kubernetes API 是一个 REST API。操作的授权在请求级别进行评估。用户必须被授予针对所有策略的请求所有部分的访问权限，才能对该请求进行授权。可以使用准入控制器来微调为用户授权的请求部分。

授权由模块管理，并且可以同时安装多个模块。每个模块按顺序进行检查，第一个允许或拒绝请求的模块会停止授权过程。如果没有模块对该请求有意见，则该请求会被拒绝。

可用的模块如下：

- ABAC：基于属性的访问控制

- RBAC：基于角色的访问控制

- Webhook：HTTP 回调模式

- Node：专用于 kubelet 的模块

- AlwaysDeny：阻止所有请求，用于测试目的

- AlwaysAllow：完全禁用授权

要选择要使用的模块，您必须在 apiserver 服务的 `--authorization-mode` 标志中指定它们的名称。对于使用 kubeadm 安装的集群，该标志的默认值为 `--authorization-mode=Node,RBAC`。

#### API 服务器请求剖析

##### 资源请求

资源请求用于操作 Kubernetes 资源。资源请求的端点形式如下：

- `/api/v1/...` 用于核心组的资源

- `/apis/<group>/<version>/...` 用于其他 API 的资源

# Kubernetes API 端点与访问控制

## 命名空间资源的端点

命名空间资源（`namespaced resources`）的端点格式如下：

- `/api/v1/namespaces/<namespace>/<resource>`
- `/apis/<group>/<version>/namespaces/<namespace>/<resource>`

## 非命名空间资源的端点

非命名空间资源（`non-namespaced resources`）的端点格式如下：

- `/api/v1/<resource>`
- `/apis/<group>/<version>/<resource>`

## API 请求动词

对于资源请求，使用**API 请求动词**（`API request verb`）。常见的动词包括：

- `create` — 创建新的资源对象
- `update` — 用新资源对象替换现有资源对象
- `patch` — 修改资源对象的特定字段
- `get` — 检索资源对象
- `list` — 检索一个命名空间内或所有命名空间中的所有资源对象
- `watch` — 流式监听对象上的事件（`create`、`update`、`delete`）
- `delete` — 删除资源对象
- `deletecollection` — 删除一个命名空间内的所有资源对象

你可以通过命令`kubectl api-resources -o wide`获取所有资源的列表，包括它们的 API 组、支持的动词以及是否为命名空间资源。

## 非资源请求

**非资源请求**（`Non-resource requests`）是所有其他类型的请求，用于访问集群的相关信息。对于非资源请求，使用**HTTP 请求动词**（`HTTP request verb`），对应小写的 HTTP 方法，例如`get`、`post`、`put`和`delete`。

## 授权请求属性

授权时考虑的属性包括：

### 来自认证的属性

- `user`：已认证的用户
- `group`：用户所属的组名列表
- `extra`：认证层提供的键值对

### 来自请求的属性

- **对于资源请求**：
  - API 组（`core`组为空）
  - 命名空间（仅限命名空间资源请求）
  - 资源（`Resource`）
  - 资源名称（`get`、`update`、`patch`、`delete`动词必填）
  - 子资源名称（可选）
  - API 请求动词

- **对于非资源请求**：
  - 请求路径（`Request path`）
  - HTTP 请求动词

## RBAC 模式

RBAC 模式引入了两个概念：**角色**（`Role`，定义一组权限）和**角色绑定**（`role binding`，将角色绑定到用户或用户组，如普通用户、组或服务账户）。

### Role 和 ClusterRole

根据角色是在命名空间内定义（使用`Role`）还是集群范围内定义（使用`ClusterRole`），定义了两种资源。

`Role`和`ClusterRole`的规范（`spec`）包含一个`rules`字段，它是一个`PolicyRule`结构体数组，包含以下子字段：

- `verbs`：允许的动词列表，或使用`VerbAll`（YAML 中为`"*"`）跳过此字段的验证
- `apiGroups`：允许的 API 组列表，或使用`APIGroupAll`（YAML 中为`"*"`）跳过此字段的验证
- `resources`：允许的资源列表，或使用`ResourceAll`（YAML 中为`"*"`）跳过此字段的验证
- `resourceNames`：允许的对象列表，或为空以跳过此字段的验证
- `nonResourceURLs`：允许的非资源 URL 列表（仅限`ClusterRole`），或为空以跳过此字段的验证

每个`PolicyRule`代表为此角色授予的一组权限。对于一个请求是否被角色允许，当某字段的验证处于激活状态时，请求的动词、API 组、资源、资源名称和非资源 URL 属性（如适用）必须出现在角色任意策略规则的对应字段中。

- `Role`用于授予对其定义所在命名空间中命名空间资源的访问权限。
- `ClusterRole`用于授予对以下内容的访问权限：
  - 任意命名空间中的命名空间资源（如`pods`）
  - 所有命名空间中的命名空间资源（使用`--all-namespaces`标志）
  - 非命名空间资源（如`nodes`）
  - 非资源端点（如`/healthz`）

### RoleBinding 和 ClusterRoleBinding

`RoleBinding`和`ClusterRoleBinding`的规范（`spec`）都包含一个`roleRef`字段（`RoleRef`结构体）和一个`subjects`字段（`Subject`结构体数组）。这些角色绑定将引用的角色授予指定的主体（`subjects`）。

`roleRef`字段引用：

- 对于`ClusterRoleBinding`，引用一个`ClusterRole`
- 对于`RoleBinding`，引用一个`ClusterRole`或同一命名空间内的`Role`

`RoleRef`结构由以下字段组成：

- `apiGroup`：必须为`rbac.authorization.k8s.io`
- `kind`：必须为`Role`或`ClusterRole`
- `name`：`Role`或`ClusterRole`的名称

`Subject`结构由以下字段组成：

- `apiGroup`：对于`ServiceAccount`为空字符串，对于`User`和`Group`为`rbac.authorization.k8s.io`
- `kind`：必须为`User`、`Group`或`ServiceAccount`
- `name`：`User`/`Group`/`ServiceAccount`主体的名称
- `namespace`：主体的命名空间（仅适用于`ServiceAccount`）

不同的绑定方式如下：

- `RoleBinding`引用一个`Role`：允许访问该角色和角色绑定所在命名空间中的命名空间资源。
- `RoleBinding`引用一个`ClusterRole`：允许访问角色绑定所在命名空间中的命名空间资源（用于在不同命名空间中复用`ClusterRole`并绑定不同主体）。
- `ClusterRoleBinding`引用一个`ClusterRole`：允许访问所有命名空间中的命名空间资源、跨所有命名空间访问非命名空间资源以及非资源端点。

## 示例

以下是角色定义及其含义的一些示例。

`role-read`角色允许用户在`default`命名空间中`get`和`list`所有命名空间资源：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: role-read
  namespace: default
rules:
- apiGroups:
  - "*"
  resources:
  - "*"
  verbs:
  - "get"
  - "list"
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: role-read
  namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: role-read
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: user
```

你也可以通过命令式模式创建这些资源：

```bash
$ kubectl create role role-read --verb=get,list --resource="*.*"
role.rbac.authorization.k8s.io/role-read created

$ kubectl create rolebinding role-read --role=role-read --user=user
rolebinding.rbac.authorization.k8s.io/role-read created
```

以下请求将被授权：

```bash
$ export KUBECONFIG=userconfig
$ kubectl get pods kubectl # get core/pods
$ kubectl get pods        # list core/pods
$ kubectl get deployments # list extensions/deployments
```

以下请求将不被授权：

```bash
# (此处原文未提供具体命令，保留代码块结构)
```

# 第 11 章 安全

## RBAC 角色与角色绑定

### 角色与角色绑定的创建与删除

首先，设置环境变量并验证权限：

```bash
$ export KUBECONFIG=userconfig

$ kubectl get namespaces   # namespaces are cluster-scope

$ kubectl delete pods kubectl # delete not in verbs

$ kubectl get pods -n kube-system # not in default namespace
```

你现在可以删除该角色和角色绑定：

```bash
$ unset KUBECONFIG

$ kubectl delete rolebinding role-read

rolebinding.rbac.authorization.k8s.io "role-read" deleted

$ kubectl delete role role-read

role.rbac.authorization.k8s.io "role-read" deleted
```

### 角色定义示例

`role-create-pod`角色允许用户在`default`命名空间中创建`Pod`：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: role-create-pod
rules:
- apiGroups:
  - ""
  resources:
  - "pods"
  verbs:
  - "create"
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: role-create-pod
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: role-create-pod
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: user
```

你也可以通过命令式模式创建这些资源：

```bash
$ kubectl create role role-create-pod --resource=pods --verb=create

role.rbac.authorization.k8s.io/role-create-pod created

$ kubectl create rolebinding role-create-pod --role=role-create-pod --user=user

rolebinding.rbac.authorization.k8s.io/role-create-pod created
```

### 权限验证

以下请求将被授权：

```bash
$ export KUBECONFIG=userconfig

$ kubectl run nginx --image=nginx # create core/pods
```

以下请求将不被授权：

```bash
$ export KUBECONFIG=userconfig

$ kubectl get pods           # list verb

$ kubectl get pods nginx     # get verb

$ kubectl create deployment nginx --image=nginx # extensions/deployments

$ kubectl run nginx --image=nginx -n other # other namespace
```

你现在可以删除该角色和角色绑定：

```bash
$ unset KUBECONFIG

$ kubectl delete rolebinding role-create-pod

rolebinding.rbac.authorization.k8s.io "role-create-pod" deleted

$ kubectl delete role role-create-pod

role.rbac.authorization.k8s.io "role-create-pod" deleted
```

### 集群角色与集群角色绑定

`cluster-role-read`角色允许用户获取和列出所有命名空间内及跨命名空间的资源，以及所有非命名空间资源：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-role-read
rules:
- apiGroups:
  - "*"
  resources:
  - "*"
  verbs:
  - "get"
  - "list"
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-role-read
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-role-read
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: user
```

你也可以使用命令式模式创建这些资源：

```bash
$ kubectl create clusterrole cluster-role-read --resource="*.*" --verb=get,list

clusterrole.rbac.authorization.k8s.io/cluster-role-read created

$ kubectl create clusterrolebinding cluster-role-read --clusterrole=cluster-role-read --user=user

clusterrolebinding.rbac.authorization.k8s.io/cluster-role-read created
```

#### 集群角色权限验证

以下请求将被授权：

```bash
$ export KUBECONFIG=userconfig

$ kubectl get pods # (获取 core/pods)

$ kubectl get pods # (列出 core/pods)

$ kubectl get pods -n kube-system # (列出其他命名空间中的 core/pods)

$ kubectl get pods -A # (列出所有命名空间中的 core/pods)

$ kubectl get deployments # (列出 extensions/deployments)

$ kubectl get nodes # (列出非命名空间节点 nodes)
```

以下请求将不会被授权：

```bash
$ export KUBECONFIG=userconfig

$ kubectl delete pods # (delete 未在动词列表中)
```

你现在可以删除角色和角色绑定：

```bash
$ unset KUBECONFIG

$ kubectl delete rolebinding cluster-role-read

rolebinding.rbac.authorization.k8s.io "cluster-role-read" deleted

$ kubectl delete role cluster-role-read

role.rbac.authorization.k8s.io "cluster-role-read" deleted
```

## 安全上下文

你可以在 Pod 和容器级别配置安全上下文。

### Pod 级别

Pod 规范在其`PodSecurityContext`结构中定义了多个字段，可在`securityContext`字段中访问。

#### 用户和组

默认情况下，Pod 容器内的进程以 root 权限运行。得益于容器隔离，容器内的 root 权限是受限的。

但在某些情况下，例如在容器内挂载外部文件系统时，你可能希望进程以特定的用户和组权限运行。

`runAsNonRoot`字段有助于确保 Pod 容器中的进程以非 root 用户身份运行。如果容器镜像定义中未定义用户，并且此处或容器级别的`SecurityContext`中未定义`runAsUser`，kubelet 将拒绝启动该 Pod。

通过`runAsUser`、`runAsGroup`和`supplementalGroups`字段，你可以将 Pod 容器的第一个进程指派给特定用户和特定组，并将这些进程添加到补充组中。

例如，当运行一个具有以下规范的 Pod 时：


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
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1001
        supplementalGroups:
          - 1002
          - 1003
      containers:
      - image: busybox
        name: box
        command:
        - sh
        - c
        - "touch /tmp/ready && sleep $((10**10))"

你可以检查进程和已创建文件的用户和组：

```
$ ps -o pid,user,group,comm
PID USER GROUP COMMAND
1 1000 1001 sleep
7 1000 1001 sh
14 1000 1001 ps
```

```
$ ls -l /tmp/ready
-rw-r--r-- 1 1000 1001 0 Jan 23 09:52 /tmp/ready
```

```
$ id
uid=1000 gid=1001 groups=1002,1003
```

##### SELinux 选项

`seLinuxOptions` 为 Pod 的所有容器应用一个 SELinux 上下文。

##### Sysctls

如果你试图从容器内部设置内核参数，将会看到以下错误：

```
$ sysctl -w kernel.shm_rmid_forced=1
sysctl: error setting key 'kernel.shm_rmid_forced': Read-only file system
```

你可以通过 Pod 规范传递这些值：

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
```

# 第 11 章 安全

```yaml
spec:
  securityContext:
    sysctls:
    - name: kernel.shm_rmid_forced
      value: "1"
  containers:
  - image: busybox
    name: box
```

请注意，默认情况下，只允许更改*安全*的系统参数。如果你想更改其他系统参数，则需要通过 *kubelet* 配置（使用 `kubelet --allowed-unsafe-sysctls '用逗号分隔的系统参数列表'`）来允许它们。

#### 容器级别

容器规范在其 `SecurityContext` 结构中定义了多个字段，可通过 `securityContext` 字段访问。

##### 用户与组

与 Pod 规范类似，你可以使用 `runAsNonRoot` 字段来断言镜像以非 root 用户身份运行，并且你可以使用 `runAsGroup` 和 `runAsUser` 为容器的第一个进程指定特定用户和组。

如果在 Pod 和容器级别都指定了，则使用容器规范中的信息。

##### SELinux 选项

`seLinuxOptions` 为该容器应用一个 SELinux 上下文。如果在 Pod 和容器级别都指定了，则使用容器规范中的信息。

# 第 11 章 安全

##### 能力

- `capabilities`
  修改容器初始进程的初始能力
- `allowPrivilegeEscalation`
  指示进程是否可以在运行时获取更多能力

##### 其他

- `privileged`
  这相当于在主机上以 root 身份运行。**除非你确切知道自己在做什么，否则不要这样做**。
- `readOnlyRootFilesystem`
  进程将无法更改或在容器文件系统中创建文件。例如，这可以防止攻击者在容器中安装新程序。

### 网络策略

默认情况下，集群中 Pod 之间的流量不受限制。你可以通过声明使用 `NetworkPolicy` 资源的网络策略，来微调 Pod 之间的流量授权。

`NetworkPolicy` 资源的规范包含以下字段：

- `podSelector`：选择此策略适用的 Pod。空值匹配命名空间中的所有 Pod。
- `policyTypes`：指示是要应用入站规则、出站规则，还是两者都应用。

# 第 11 章 安全

- `ingress`：所选 Pod 的允许入站规则。
- `egress`：所选 Pod 的允许出站规则。

首先，创建三个 Pod（一个 Apache 服务器、一个 nginx 服务器和一个 busybox Pod）以及两个服务来暴露这两个 Web 服务器：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: box-deployment
spec:
  selector:
    matchLabels:
      app: box
  template:
    metadata:
      labels:
        app: box
    spec:
      containers:
      - name: box
        image: busybox
        command:
        - sh
        - c
        - "sleep $((10**10))"
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-deployment
