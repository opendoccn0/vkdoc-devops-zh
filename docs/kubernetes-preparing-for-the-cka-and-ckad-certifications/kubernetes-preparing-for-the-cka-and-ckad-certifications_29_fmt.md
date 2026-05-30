# 第 11 章 安全性

管理员可以通过以下命令授权用户读取节点信息（更多内容请参见“授权”一节）：

```bash
$ kubectl create clusterrole nodes-read \
  --verb=get,list,watch --resource=nodes
clusterrole.rbac.authorization.k8s.io/nodes-read created

$ kubectl create clusterrolebinding user-nodes-read \
  --clusterrole=nodes-read --user=user
clusterrolebinding.rbac.authorization.k8s.io/user-nodes-read created
```

管理员现在可以将此 `userconfig` 文件发送给用户。

用户需要使用 `kubectl config set-credentials` 命令，在文件中添加其私钥信息：

```bash
$ USER_NAME=user
$ kubectl --kubeconfig=userconfig config set-credentials $USER_NAME \
  --client-key=user.key --embed-certs
```

现在，让我们以用户身份，使用此 `userconfig` 文件尝试列出节点和 Pod：

```bash
$ kubectl --kubeconfig=userconfig get nodes
NAME         STATUS   ROLES    AGE   VERSION
controller   Ready    master   8h    v1.18.6
worker-0     Ready    <none>   8h    v1.18.6
worker-1     Ready    <none>   8h    v1.18.6

$ kubectl --kubeconfig=userconfig get pods
Error from server (Forbidden): pods is forbidden: User "user" cannot list resource "pods" in API group "" in the namespace "default"
```

用户如预期能够看到节点，并且希望用户没有获取 Pod 的权限，因为只授权了明确允许的访问。