# 第 11 章 安全性

## HTTP 基本认证

为了让 Kubernetes API 服务器支持 HTTP 基本认证，你必须指定以下选项：

`--basic-auth-file=somefile`

让我们创建包含以下内容的 `/etc/kubernetes/pki/basic-auth` 文件：

```bash
echo mypassword,pmartin,pmartin | \
sudo tee /etc/kubernetes/pki/basic-auth
```

```bash
sudo chmod 600 /etc/kubernetes/pki/basic-auth
```

并将该选项添加到 `/etc/kubernetes/manifests/kube-apiserver.yaml` 文件中：

```yaml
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

通过查看 AGE 信息，确认 API 服务器已重启以应用更改：

```bash
kubectl get pods -n kube-system kube-apiserver-controller
```

```
NAME READY STATUS RESTARTS AGE
kube-apiserver-controller 1/1 Running 3 15s
```