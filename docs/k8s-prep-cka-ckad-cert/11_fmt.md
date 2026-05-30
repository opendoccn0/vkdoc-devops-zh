# 十一、安全

Kubernetes 是一个安全的系统:你首先需要被认证，作为一个普通用户或服务帐户；然后，授权系统会验证您是否有权执行所请求的操作。

此外，可以通过定义安全上下文来限制主机系统上的容器的权限，并通过定义网络策略来限制网络中的容器的权限。

## 证明

Kubernetes 定义了两种用户:**普通用户**和**服务账户**。

### 普通用户认证

普通用户不受 Kubernetes API 的管理。您必须有一个管理用户及其凭据的外部系统。普通用户的身份验证可以通过不同的方法来处理:

*   客户证书

*   HTTP 基本身份验证

*   不记名令牌

*   认证代理

#### 客户端证书身份验证

当使用`kubeadm`安装集群时，API 服务器配置有选项

```
--client-ca-file=/etc/kubernetes/pki/ca.crt
```

此选项是群集启用客户端证书身份验证所必需的。`ca.crt`包含认证机构。

对于新用户，用户的第一步是创建证书签名请求(CSR):

```
# Create a private key
$ openssl genrsa -out user.key 4096
[...]
```

创建`csr.cnf`配置文件以生成 CSR:

```
[ req ]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn

[ dn ]
CN = user
O = company

[ v3_ext ]
authorityKeyIdentifier=keyid,issuer:always
basicConstraints=CA:FALSE
keyUsage=keyEncipherment,dataEncipherment
extendedKeyUsage=serverAuth,clientAuth
```

创建企业社会责任:

```
$ openssl req -config ./csr.cnf -new -key user.key -nodes -out user.csr
```

其次，集群管理员必须使用 Kubernetes API 提供的`CertificateSigningRequest`资源签署 CSR:

```
# Write user CSR as base64 data
$ export CSR=$(cat user.csr | base64 | tr -d '\n')

# Create a template for the CertificateSigningRequest
$ cat > user-csr.yaml <<EOF
apiVersion: certificates.k8s.io/v1beta1
kind: CertificateSigningRequest
metadata:
  name: user-csr
spec:
  groups:
  - system:authenticated
  request: ${CSR}
  usages:
  - digital signature
  - key encipherment
  - server auth
  - client auth
EOF

# Insert CSR data into the template and apply it
$ cat user-csr.yaml | envsubst | kubectl apply -f -
certificatesigningrequest.certificates.k8s.io/user-csr created

# Verify CSR resource is created
$ kubectl get certificatesigningrequests.certificates.k8s.io user-csr
NAME       AGE   REQUESTOR          CONDITION
user-csr   52s   kubernetes-admin   Pending

# Approve the certificate
$ kubectl certificate approve user-csr
certificatesigningrequest.certificates.k8s.io/user-csr approved

# Verify CSR is approved ans issued
$ kubectl get certificatesigningrequests.certificates.k8s.io user-csr
NAME       AGE     REQUESTOR          CONDITION
user-csr   2m17s   kubernetes-admin   Approved,Issued

# Extract the issued certificate
$ kubectl get csr user-csr -o jsonpath='{.status.certificate}'
  | base64 --decode > user.crt
```

第三，管理员必须为用户创建一个 kubeconfig `file`。

kubeconfig 文件有三个部分:服务器信息、用户信息和上下文信息。

命令`kubectl config set-cluster`用于写入服务器信息。

*   注意以下命令中出现的标志`--kubeconfig=userconfig`。当标志被设置时，`kubectl`工具将在这个文件上工作，而不是在默认的文件∽`/.kube/config`上工作:

```
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
$ CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
$ echo -n $CLUSTER_CA | base64 -d > cluster.crt
$ CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')
$ kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_NAME \
   --server=$CLUSTER_ENDPOINT \
   --certificate-authority=cluster.crt --embed-certs
Cluster "cka" set.
```

命令`kubectl config set-credentials`用于写入用户信息:

```
$ USER_NAME=user
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \
   --client-certificate=user.crt --embed-certs
User "user" set.
```

命令`kubectl config set-context`用于写入上下文信息，`kubectl config use-context`用于选择当前上下文:

```
$ kubectl --kubeconfig=userconfig config set-context default \
   --cluster=$CLUSTER_NAME \
   --user=$USER_NAME \
   --namespace=default
Context "default" created.
$ kubectl --kubeconfig=userconfig config use-context default
Switched to context "default".
```

管理员可以使用以下命令授权用户读取有关节点的信息(在“授权”一节中有更多相关信息):

```
$ kubectl create clusterrole nodes-read \
   --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read  created
$ kubectl create clusterrolebinding user-nodes-read \
   --clusterrole=nodes-read --user=user
clusterrolebinding.rbac.authorization.k8s.io/user-nodes-read created
```

管理员现在可以将这个`userconfig`文件发送给用户。

用户需要使用`kubectl config set-credentials`命令在文件中添加关于他们私钥的信息:

```
$ USER_NAME=user
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME  \
   --client-key=user.key --embed-certs
```

作为`user`，让我们尝试用这个`userconfig`文件列出节点和 pod:

```
$ kubectl --kubeconfig=userconfig get nodes
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   8h    v1.18.6
worker-0     Ready    <none>   8h    v1.18.6
worker-1     Ready    <none>   8h    v1.18.6

$ kubectl --kubeconfig=userconfig get pods
Error from server (Forbidden): pods is forbidden: User "user" cannot list resource "pods" in API group "" in the
namespace "default"
```

用户可以看到预期的节点，并且希望没有获得 pod 的权利，因为只有显式的给定访问才被授权。

### HTTP 基本身份验证

为了使 Kubernetes API 服务器支持 HTTP 基本身份验证，您必须指定以下选项:

```
--basic-auth-file=somefile
```

让我们用以下内容创建`/etc/kubernetes/pki/basic-auth`文件:

```
$ echo mypassword,pmartin,pmartin | \
   sudo tee /etc/kubernetes/pki/basic-auth
$ sudo chmod 600 /etc/kubernetes/pki/basic-auth
```

并将该选项添加到`/etc/kubernetes/manifests/kube-apiserver.yaml`文件中:

```
[...]
spec:
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=10.240.0.10
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC
    - --basic-auth-file=/etc/kubernetes/pki/basic-auth
[...]
```

通过查看`AGE`信息，验证 API 服务器是否重新启动以使更改生效:

```
$ kubectl get pods -n kube-system kube-apiserver-controller
NAME                        READY   STATUS   RESTARTS   AGE
kube-apiserver-controller   1/1     Running  3          15s
```

现在用户`pmartin`已经在 API 服务器中注册了，让我们为这个用户创建一个 kubeconfig 文件。

kubeconfig 文件有三个部分:服务器信息、用户信息和上下文信息。

命令`kubectl config set-cluster`用于写入服务器信息。

注意以下命令中出现的标志`--kubeconfig=userconfig`。当标志被设置时，`kubectl`工具将在这个文件上工作，而不是在默认的文件`~/.kube/config`上工作:

```
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
$ CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
$ echo -n $CLUSTER_CA | base64 -d > cluster.crt
$ CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')
$ kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_NAME \
   --server=$CLUSTER_ENDPOINT \
   --certificate-authority=cluster.crt --embed-certs
Cluster "cka" set.
```

命令`kubectl config set-credentials`用于写入用户信息:

```
$ USER_NAME=pmartin
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \
   --username=pmartin --password=mypassword
User "pmartin" set.
```

命令`kubectl config set-context`用于写入上下文信息，`kubectl config use-context`用于选择当前上下文:

```
$ kubectl --kubeconfig=userconfig config set-context default \
   --cluster=$CLUSTER_NAME \
   --user=$USER_NAME \
   --namespace=default
Context "default" created.
$ kubectl --kubeconfig=userconfig config use-context default
Switched to context "default".
```

管理员可以使用以下命令授权用户读取有关节点的信息(在“授权”一节中有更多相关信息):

```
$ kubectl create clusterrole nodes-read \
   --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read created
$ kubectl create clusterrolebinding pmartin-nodes-read \
   --clusterrole=nodes-read --user=pmartin
clusterrolebinding.rbac.authorization.k8s.io/pmartin-nodes-read created
```

管理员现在可以将这个`userconfig`文件发送给用户。

作为`pmartin`，让我们尝试用这个`userconfig`文件列出节点和 pod:

```
$ kubectl --kubeconfig=userconfig get nodes
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   8h    v1.18.6
worker-0     Ready    <none>   8h    v1.18.6
worker-1     Ready    <none>   8h    v1.18.6

$ kubectl --kubeconfig=userconfig get pods
Error from server (Forbidden): pods is forbidden: User "pmartin" cannot list resource "pods" in API group "" in the namespace "default"
```

用户可以看到预期的节点，并且希望没有获得 pod 的权利，因为只有显式的给定访问才被授权。

### 不记名令牌认证

为了使 Kubernetes API 服务器支持不记名令牌认证，您必须指定以下选项:

```
--token-auth-file=somefile
```

让我们用以下内容创建`/etc/kubernetes/pki/tokens`文件:

```
$ echo 22C1192A24CE822DDB2CB578BBBD8,foobar,foobar | \
   sudo tee /etc/kubernetes/pki/tokens
$ sudo chmod 600 /etc/kubernetes/pki/tokens
```

并将该选项添加到`/etc/kubernetes/manifests/kube-apiserver.yaml`文件中:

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

通过查看`AGE`信息，验证 API 服务器是否重新启动以使更改生效:

```
$ kubectl get pods -n kube-system kube-apiserver-controller
NAME                        READY   STATUS   RESTARTS   AGE
kube-apiserver-controller   1/1     Running  3          15s
```

现在用户`foobar`已经在 API 服务器中注册了，让我们为这个用户创建一个 kubeconfig 文件。

kubeconfig 文件有三个部分:服务器信息、用户信息和上下文信息。

命令`kubectl config set-cluster`用于写入服务器信息。

*   注意以下命令中出现的标志`--kubeconfig=userconfig`。当标志被设置时，`kubectl`工具将在这个文件上工作，而不是在默认的文件∽`/.kube/config`上工作:

```
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
$ CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
$ echo -n $CLUSTER_CA | base64 -d > cluster.crt
$ CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')
$ kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_NAME \
   --server=$CLUSTER_ENDPOINT \
   --certificate-authority=cluster.crt --embed-certs
Cluster "cka" set.
```

命令`kubectl config set-credentials`用于写入用户信息:

```
$ USER_NAME=foobar
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \
   --token=22C1192A24CE822DDB2CB578BBBD8
User "foobar" set.
```

命令`kubectl config set-context`用于写入上下文信息，`kubectl config use-context`用于选择当前上下文:

```
$ kubectl --kubeconfig=userconfig config set-context default \
   --cluster=$CLUSTER_NAME \
   --user=$USER_NAME \
   --namespace=default
Context "default" created.
$ kubectl --kubeconfig=userconfig config use-context default
Switched to context "default".
```

管理员可以使用以下命令授权用户读取有关节点的信息(在“授权”一节中有更多相关信息):

```
$ kubectl create clusterrole nodes-read \
   --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read created
$ kubectl create clusterrolebinding foobar-nodes-read \
   --clusterrole=nodes-read --user=foobar
clusterrolebinding.rbac.authorization.k8s.io/foobar-nodes-read created
```

管理员现在可以将这个`userconfig`文件发送给用户。

作为`foobar`，让我们尝试用这个`userconfig`文件列出节点和 pod:

```
$ kubectl --kubeconfig=userconfig get nodes
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   8h    v1.18.6
worker-0     Ready    <none>   8h    v1.18.6
worker-1     Ready    <none>   8h    v1.18.6

$ kubectl --kubeconfig=userconfig get pods
Error from server (Forbidden): pods is forbidden: User "foobar" cannot list resource\
"pods" in API group "" in the namespace "default"
```

用户可以看到预期的节点，并且希望没有获得 pod 的权利，因为只有显式的给定访问才被授权。

### 服务帐户身份验证

与普通用户不同，服务帐户由 Kubernetes API 管理。身份验证由 JSON Web 令牌(`jwt`)处理。

当在一个名称空间中创建一个`ServiceAccount`时，*令牌控制器*在同一个名称空间中创建一个`Secret`，其名称以服务帐户名为前缀，并用 API 服务器的公共 CA、一个签名令牌和当前名称空间的名称填充它。

当一个名称空间被创建时，*服务帐户控制器*在这个名称空间中创建一个`default`服务帐户。这种创建又导致了相关联的`Secret`的创建。

Pod 规范的`serviceAccountName`字段指示哪个服务帐户被附加到 Pod。默认情况下，如果不指定任何服务帐户名，其值为`default`。您可以将 Pod 规范的`automountServiceAccountToken`字段设置为`false`，以指示不应该使用任何服务帐户。

与 Pod 的服务帐户相关联的`Secret`被自动装载到 Pod 文件系统中一个众所周知的目录中。Pod 中的 Kubernetes 客户机知道这个路径，并使用这些凭证连接到 API 服务器。

例如，让我们创建一个服务帐户，并将其用于包含`kubectl`命令的容器，以测试来自容器内部的访问:

# Create a service account for a kubectl pod
$ kubectl create serviceaccount kubectl
serviceaccount/kubectl created

# Get the name of the associated secret
$ SECRET_NAME=$(kubectl get sa kubectl -o jsonpath='{.secrets[0].name}')

# Show the secret contents
$ kubectl get secret $SECRET_NAME -o yaml
[...]

# Create the nodes-read cluster role
$ kubectl create clusterrole nodes-read \
   --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read created

# Bind the nodes-read role to the service account kubectl in default namespace
$ kubectl create clusterrolebinding default-kubectl-nodes-read
   --clusterrole=nodes-read --serviceaccount=default:kubectl
clusterrolebinding.rbac.authorization.k8s.io/default-kubectl-nodes-read created

# Execute kubectl container with kubectl service account
$ kubectl run kubectl \
   --image=bitnami/kubectl:latest \
   --serviceaccount=kubectl \
   --command sh -- -c "sleep $((10**10))"
pod/kubectl created

# Connect into the kubectl container
$ kubectl exec -it kubectl bash

# Get nodes
$ kubectl get nodes
NAME         STATUS   ROLES   AGE   VERSION
controller   Ready    master  10h   v1.18.6
worker-0     Ready    <none>  10h   v1.18.6
worker-1     Ready    <none>  10h   v1.18.6

# Try to get pods
$ kubectl get pods
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:default:kubectl" cannot list resource "pods"
in API group

"" in the namespace "default"

# Show the mounted files from service account secret
$ ls /var/run/secrets/kubernetes.io/serviceaccount/
ca.crt namespace token

### 群集外的服务帐户

请注意，与服务帐户相关联的令牌也可以从群集外部使用。例如，您可以创建一个包含这个令牌的 kubeconfig 文件，并在您的开发机器上使用它:

```
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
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

# List the nodes
$ kubectl --kubeconfig=saconfig get nodes
NAME         STATUS   ROLES   AGE   VERSION
controller   Ready    master  10h   v1.18.6
worker-0     Ready    <none>  10h   v1.18.6
worker-1     Ready    <none>  10h   v1.18.6

# Try to list the pods
$ kubectl --kubeconfig=saconfig get pods
Error from server (Forbidden): pods is forbidden

: User "system:serviceaccount:default:kubectl" cannot list resource
"pods" in API group "" in the namespace "default"
```

## 批准

Kubernetes API 是一个 REST API。在请求级别评估对操作的授权。用户必须被授权访问该请求的所有部分，而不是该请求的所有授权策略。准入控制器可用于微调授权给用户的请求部分。

授权由模块管理，可以同时安装几个模块。每个模块都按顺序检查，第一次允许或拒绝请求会停止授权过程。如果没有模块对该请求有意见，则该请求被拒绝。

以下模块可用:

*   ABAC:基于属性的访问控制

*   RBAC:基于角色的访问控制

*   web book:http 回调模式

*   节点:kubelets 的专用模块

*   AlwaysDeny:出于测试目的，阻止所有请求

*   AlwaysAllow:完全禁用授权

要选择要使用的模块，您必须在`apiserver`服务的`--authorization-mode`标志中指定它们的名称。对于安装了 kubeadm 的集群，标志的默认值是`--authorization-mode=Node,RBAC`。

## API 服务器请求的剖析

### 资源请求

**资源请求**用于对 Kubernetes 资源进行操作。

资源请求的端点具有以下形式

*   `/api/v1/...`获取核心组的资源

*   其他 API 的资源

**命名空间资源**的端点形式如下

*   `/api/v1/namespaces/<namespace>/<resource>`

*   `/apis/<group>/<version>/namespaces/<namespace>/<resource>`

n 个**非命名空间资源**的端点的形式如下

*   `/api/v1/<resource>`


# 资源请求

对于资源请求，使用了一个 **API 请求动词**。常见的动词有

*   `create`创建新的资源对象
*   `update`用新的资源对象替换资源对象
*   `patch`更改资源对象的特定字段
*   `get`检索资源对象
*   `list`检索一个名称空间内或跨所有名称空间的所有资源对象
*   `watch`流式处理对象上的事件(创建、更新、删除)
*   `delete`删除资源对象
*   `deletecollection`删除一个名称空间内的所有资源对象

您可以使用命令`kubectl api-resources -o wide`获得所有资源的列表，包括它们的 API 组和它们支持的动词，以及它们是否有命名空间。

## 非资源请求

**非资源请求**是所有其他请求，用于访问有关集群的信息。

对于非资源请求，使用一个 **HTTP 请求动词**，对应于小写的 HTTP 方法，如`get`、`post`、`put`和`delete`。

# 请求授权属性

授权需要考虑的属性有

*   来自身份验证的属性:
    *   `user:`认证用户
    *   `group:`用户所属的组名列表
    *   `extra:`认证层提供的键值对
*   请求的属性:
    *   对于资源请求:
        *   API 组(*核心*组为空)
        *   名称空间(仅用于命名空间资源请求)
        *   资源
        *   资源名称(对于`get`、`update`、`patch`和`delete`动词是必需的)
        *   子资源名称(可选)
        *   API 请求动词
    *   对于非资源请求:
        *   请求路径
        *   HTTP 请求动词

# RBAC 模式

RBAC 模式引入了两个概念:定义权限列表的**角色**，以及将角色绑定到一个用户或一组用户(普通用户、组或服务帐户)的**角色绑定**。

## 角色和集群角色

定义了两个资源，这取决于角色是用`Role`在名称空间内定义的还是用`ClusterRole`在集群范围内定义的。

`Role`和`ClusterRole`规范包含一个`rules`字段，一组包含这些子字段的`PolicyRule`结构:

*   `verbs:`允许的动词列表，或`VerbAll`(或 YAML 的`*`)绕过该字段的验证
*   `apiGroups:`允许的 API 组列表，或`APIGroupAll`(或 YAML 的`*`)绕过该字段的验证
*   `resources:`允许资源列表，或`ResourceAll`(或 YAML 的`*`)绕过该字段的验证
*   `resourceNames:`允许对象的列表，或空以绕过该字段的验证
*   `nonResourceURLs:`允许的非资源 URL 列表(仅适用于 ClusterRole)，或者为空以绕过对此字段的验证

每个`PolicyRule`代表要授予该角色的一组权限。

对于角色允许的请求，请求的动词、API 组、资源、资源名称和非资源 URL 属性(如果适用)必须出现在角色的任何策略规则的相应字段中(当验证对该字段有效时)。

角色用于授予对定义角色的命名空间中的命名空间资源的访问权。

群集角色用于授予对的访问权限

*   任何命名空间中的命名空间资源(如 pod)
*   跨所有名称空间的命名空间资源(如 pod )(使用–all-namespaces 标志)
*   没有命名空间的资源(如节点)
*   非资源端点(如/ `healthz`)

## RoleBinding 和 ClusterRoleBinding

`RoleBinding`和`ClusterRoleBinding`规范都包含一个`roleRef`字段(一个`RoleRef`结构)和一个`subjects`字段(一个`Subject`结构的数组)。

这些角色绑定将被引用的角色授予指定的主体。

`roleRef`字段引用

*   对于 ClusterRoleBinding，为 ClusterRole
*   对于 RoleBinding、ClusterRole 或同一命名空间中的角色

`RoleRef`结构由字段组成

*   apiGroup:必须是`rbac.authorization.k8s.io`
*   种类:必须是`Role`或`ClusterRole`
*   名称:角色或集群角色的名称

`Subject`结构由字段组成

*   apiGroup:" "表示服务帐户，`rbac.authorization.k8s.io`表示`User`和`Group`
*   种类:必须是`User`、`Group`或`ServiceAccount`
*   名称:`User/Group/ServiceAccount`主题的名称
*   名称空间:主题的名称空间，用于`ServiceAccount`

不同的可能绑定有

*   引用一个`Role`的一个`RoleBinding`:在角色和角色绑定的命名空间中提供对命名空间资源的访问
*   引用一个`ClusterRole`的一个`RoleBinding`:允许访问角色绑定的名称空间中的命名空间资源(用于在不同主题的不同名称空间中重用一个集群角色)
*   引用一个`ClusterRole`的一个`ClusterRoleBinding`:允许访问所有命名空间中的命名空间资源和跨所有命名空间的资源、非命名空间资源和非资源端点

## 例子

以下是一些角色定义及其含义的示例。

`role-read`角色允许用户获取并列出`default`名称空间中的所有命名空间资源:

```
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

---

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

您也可以在命令模式下创建这些资源:

```
$ kubectl create role role-read --verb=get,list --resource="*.*"
role.rbac.authorization.k8s.io/role-read created
$ kubectl create rolebinding role-read --role=role-read --user=user
rolebinding.rbac.authorization.k8s.io/role-read created
```

这些请求将被批准:

```
$ export KUBECONFIG=userconfig
$ kubectl get pods kubectl # get core/pods
$ kubectl get pods # list core/pods
$ kubectl get deployments # list extensions/deployments
```

这些请求将不会被授权:

```
$ export KUBECONFIG=userconfig
$ kubectl get namespaces # namespaces are cluster-scope
$ kubectl delete pods kubectl # delete not in verbs
$ kubectl get pods -n kube-system # not in default namespace
```

现在，您可以删除角色和角色绑定:

```
$ unset KUBECONFIG
$ kubectl delete rolebinding role-read
rolebinding.rbac.authorization.k8s.io "role-read" deleted
$ kubectl delete role role-read
role.rbac.authorization.k8s.io "role-read" deleted
```

`role-create-pod`角色允许用户在`default`名称空间中创建窗格:


# Kubernetes RBAC 与安全上下文

## 角色与角色绑定

以下 YAML 定义了一个名为 `role-create-pod` 的 `Role` 和 `RoleBinding`，允许用户 `user` 在默认命名空间中创建 Pod。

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

---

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

您也可以在命令模式下创建这些资源：

```bash
$ kubectl create role role-create-pod --resource=pods --verb=create
role.rbac.authorization.k8s.io/role-create-pod created
$ kubectl create rolebinding role-create-pod --role=role-create-pod --user=user
rolebinding.rbac.authorization.k8s.io/role-create-pod created
```

该请求将被批准：

```bash
$ export KUBECONFIG=userconfig
$ kubectl run nginx --image=nginx # create core/pods
```

这些请求将不会被授权：

```bash
$ export KUBECONFIG=userconfig
$ kubectl get pods # list verb
$ kubectl get pods nginx # get verb
$ kubectl create deployment nginx --image=nginx # extensions/deployments
$ kubectl run nginx --image=nginx -n other # other namespace
```

现在，您可以删除角色和角色绑定：

```bash
$ unset KUBECONFIG
$ kubectl delete rolebinding role-create-pod
rolebinding.rbac.authorization.k8s.io "role-create-pod" deleted
$ kubectl delete role role-create-pod
role.rbac.authorization.k8s.io "role-create-pod" deleted
```

## 集群角色与集群角色绑定

`cluster-role-read` 角色允许用户获取并列出所有命名空间中的所有命名空间资源，以及所有非命名空间资源：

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

您也可以在命令模式下创建这些资源：

```bash
$ kubectl create clusterrole cluster-role-read --resource="*.*" --verb=get,list
clusterrole.rbac.authorization.k8s.io/cluster-role-read created
$ kubectl create clusterrolebinding cluster-role-read --clusterrole=cluster-role-read --user=user
clusterrolebinding.rbac.authorization.k8s.io/cluster-role-read created
```

这些请求将被批准：

```bash
$ export KUBECONFIG=userconfig
$ kubectl get pods kubectl # get core/pods
$ kubectl get pods # list core/pods
$ kubectl get pods -n kube-system # list core/pods in other namespace
$ kubectl get pods -A # list core/pods across all namespaces
$ kubectl get deployments # list extensions/deployments
$ kubectl get nodes # list (non-namespaced) nodes
```

这些请求将不会被授权：

```bash
$ export KUBECONFIG=userconfig
$ kubectl delete pods kubectl # delete not in verbs
```

现在，您可以删除角色和角色绑定：

```bash
$ unset KUBECONFIG
$ kubectl delete rolebinding cluster-role-read
rolebinding.rbac.authorization.k8s.io "cluster-role-read" deleted
$ kubectl delete role cluster-role-read
role.rbac.authorization.k8s.io "cluster-role-read" deleted
```

## 安全上下文

您可以在 Pod 和容器级别配置安全上下文。

### 在 Pod 级别

Pod 规范在其 `PodSecurityContext` 结构中定义了几个字段，可在 `securityContext` 字段中访问。

### 用户和组

默认情况下，Pod 容器内的进程以 `root` 权限运行。由于容器隔离，容器内的 `root` 权限受到限制。

但是在某些情况下，例如，当在容器中挂载外部文件系统时，您希望进程以特定的用户和组权限运行。

`runAsNonRoot` 字段有助于确保 Pod 容器中的进程作为非根用户运行。如果在容器映像定义中没有定义用户，并且在这里或者在容器级别的 `SecurityContext` 中没有定义 `runAsUser`，kubelet 将拒绝启动 Pod。

通过 `runAsUser`、`runAsGroup` 和 `supplementalGroups` 字段，您可以将 Pod 容器的第一个流程影响到特定用户和特定组，并将这些流程添加到补充组中。

例如，当运行具有以下规格的 Pod 时：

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
        - "touch  /tmp/ready  &&   sleep  $((10**10))"
```

您可以检查用户和组的进程和创建的文件。

```
$ ps -o pid,user,group,comm
PID   USER     GROUP    COMMAND
    1 1000     1001     sleep
    7 1000     1001     sh
   14 1000     1001     ps
$  ls -l /tmp/ready
-rw-r--r--  1 1000  1001  0 Jan 23 09:52 /tmp/ready
$ id
uid=1000 gid=1001 groups=1002,1003
```

#### SELinux 选项

`seLinuxOptions`将 SELinux 上下文应用于 Pod 的所有容器。

#### sysctls

如果您想从容器内部设置内核参数，您将得到以下错误:

```
$ sysctl -w kernel.shm_rmid_forced=1
sysctl: error setting key 'kernel.shm_rmid_forced': Read-only file system
```

您可以从 Pod 规格中传递这些值:

```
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
        sysctls:
        - name: kernel.shm_rmid_forced
          value: "1"
      containers:
      - image: busybox
        name: box
```

注意，默认情况下只允许更改*安全*系统。如果您想更改其他系统，您需要通过 *kubelet* 配置(使用`kubelet --allowed-unsafe-sysctls 'comma-separated list of sysctls'`)来允许它们。

## 在容器层面

容器规范在其`SecurityContext`结构中定义了几个字段，可在`securityContext`字段中访问。

### 用户和组

在 Pod 规范中，您可以使用`runAsNonRoot`字段断言映像作为非根用户运行，并且您可以使用`runAsGroup`和`runAsUser`为容器的第一个进程指定特定的用户和组。

如果在 Pod 和容器级别都指定了，则使用容器规范中的信息。

### SELinux 选项

将 SELinux 上下文应用于该容器。如果在 Pod 和容器级别都指定了，则使用容器规范中的信息。

### 能力

*   `capabilities`

    修改容器初始流程的初始功能

*   `allowPrivilegeEscalation`

    指示流程是否可以在运行时获得更多功能

### 其他人

*   `privileged`

    这相当于在主机中以 root 用户身份运行。除非你确切知道自己在做什么，否则不要这样做。

*   `readOnlyRootFilesystem`

    这些进程将无法在容器文件系统中更改或创建文件。例如，这可以防止攻击者在容器中安装新程序。

## 网络策略

默认情况下，集群单元之间的流量不受限制。您可以使用`NetworkPolicy`资源，通过声明网络策略来微调 pod 之间的流量授权。

`NetworkPolicy`资源的规范包含这些字段

*   `podSelector:`选择此策略适用的窗格。空值匹配命名空间中的所有窗格。

*   `policyTypes:`表示您是否要应用`Ingress`规则、`Egress`规则或两者都应用。

*   `ingress:`所选 pod 的允许进入规则。

*   `egress:`所选 pod 的允许出口规则。

首先，创建三个 Pod(一个 Apache 服务器、一个 nginx 服务器和一个 busybox Pod)和两个服务来公开这两个 web 服务器:

```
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

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-deployment
spec:
  selector:
    matchLabels:
      app: httpd
  template:
    metadata:
      labels:
        app: httpd

    spec:
      containers:
      - name: httpd
        image: httpd

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx

---

apiVersion: v1
kind:  Service
metadata:
  name: httpd-service
spec:
  type: ClusterIP
  selector:
    app: httpd
  ports:
  - port: 80

---

apiVersion: v1
kind:  Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
```

您可以看到，从`box`容器中，您可以访问`apache`和`nginx`:

```
$ kubectl exec -it box-deployment-xxxxxxxxxx-yyyyy sh
# wget -q http://httpd-service -O -
[... apache response ...]
# wget -q http://nginx-service -O -
[... nginx response ...]
```

通过第一个`NetworkPolicy`，您可以禁止所有进入 pod 的流量:

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

您可以看到您无法再从`box`吊舱连接到`apache`和`nginx`吊舱:

```
$ kubectl exec -it box-deployment-xxxxxxxxxx-yyyyy sh
# wget -q http://httpd-service -O -
<no reply>
# wget -q http://nginx-service -O -
<no reply>
```

您现在可以允许流量从`box`箱流向`nginx`的端口 80:

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol2
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
    - Ingress
  ingress:
  - ports:
    - port: 80
    from:
    - podSelector:
        matchLabels:
          app: box
```

## 使用私有 Docker 注册表

到目前为止，您已经引用了公共映像来部署容器。但是，当您想要部署自己的应用时，您可能不想公开您的容器映像，而是将它们存储在私有注册表中。

在这种情况下，`kubelet` 将需要获得必要的凭证，以便能够下载存储在私有注册表中的映像。

### 使用 `imagePullSecrets`

当您无权访问节点或自动创建节点时，建议使用这种方式来访问注册表。

第一步是创建一个包含注册表凭证的 `Secret`。

如果您已经登录或者可以使用命令 `docker login` 从您的计算机登录到注册表，那么您应该有一个文件 `~/.docker/config.json`。然后，您可以使用命令从这个文件创建一个 `Secret`

```
$ kubectl create secret generic regcred \
    --from-file=.dockerconfigjson=<path/to/.docker/config.json> \
    --type=kubernetes.io/dockerconfigjson
```

或者您可以从登录信息中创建一个 `Secret`:

```
$ kubectl create secret docker-registry regcred \
   --docker-server=$DOCKER_REGISTRY_SERVER \
   --docker-username=$DOCKER_USER \
   --docker-password=$DOCKER_PASSWORD \
   --docker-email=$DOCKER_EMAIL
```

一旦在名称空间中创建了秘密，您就可以从带有 `imagePullSecrets` 字段的 Pod 规范中引用它(注意，如果您的 Pod 包含几个容器，那么您可以引用几个秘密，从不同的注册中心获取映像):

```
# box.yaml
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

需要知道的一件重要的事情是，一旦映像被一个节点下载，在这个相同节点上执行的所有 Pods 将被允许使用这个映像，即使它们没有指定一个 `imagePullSecrets`。

要对其进行测试，首先在多工作集群上部署以下 Pod，并查看它部署在哪个节点上:

```
$ kubectl apply -f box.yaml
deployment.apps/box created
$ kubectl get pods -o wide
NAME                   READY   STATUS   [...]   NODE
box-865486655c-c76sj   1/1     Running  [...]   worker-0
```

在这种情况下，映像已经由 `worker-0` 下载。现在更新部署，删除 `imagePullSecrets` 并部署几个副本，这样它们也会被部署到其他节点上。还将 `imagePullPolicy` 设置为 `IfNotPresent`，这样 `kubelet` 将使用已经存在的映像(如果可用的话):

```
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
NAME                   READY   STATUS         AGE   [...]   NODE
box-865486655c-n4pg6   0/1     ErrImagePull   5s    [...]   worker-1
box-865486655c-w55kp   1/1     Running        5s    [...]   worker-0
```

您可以看到 `worker-0` 中的 Pod 成功启动，但是另一个 worker 中的 Pod 未能获得映像。

### 在节点上预拉映像

您已经看到，只需要将一个映像拖到节点上，就可以用于窗格。所以让我们连接到 `worker-1` 节点，连接到 Docker 注册表，然后手动拉取映像:

```
$ gcloud compute ssh worker-1
Welcome to worker-1
$ sudo docker login
Username: yourlogin
Password:
$ docker pull yourlogin/test
docker.io/yourlogin/test:latest
```

如果你回到你的计算机，你可以看到 `worker-1` 中的 Pod 现在可以启动了:

```
$ kubectl get pods -o wide
NAME                   READY   STATUS   [...]   NODE
box-865486655c-2t6fw   1/1     Running  [...]   worker-1
box-865486655c-nnpr2   1/1     Running  [...]   worker-0
```

### 给库伯莱颁发证书

在上一步中，您登录了私有注册表来手动下载映像。在登录过程中，Docker 创建了一个 `~/.docker/config.json` 来存储登录过程中使用的凭证。

您可以将该文件复制到 `kubelet` 识别的目录中，因此 `kubelet` 将尝试使用这些凭证下载映像:

```
$ gcloud compute ssh worker-1
Welcome to worker-1
$ cp $HOME/.docker/config.json /var/lib/kubelet/
$ sudo systemctl kubelet restart
```