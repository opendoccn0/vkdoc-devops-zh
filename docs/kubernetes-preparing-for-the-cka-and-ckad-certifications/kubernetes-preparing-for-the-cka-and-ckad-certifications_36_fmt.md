# wget -q http://httpd-service -O -

<无响应>

```bash
wget -q http://httpd-service -O -
```

# wget -q http://nginx-service -O -

<无回复>

现在，你可以允许来自 `box` Pod 的流量访问 `nginx` 的 80 端口：

```yaml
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

## 第 11 章 安全

### 使用私有 Docker 仓库

到目前为止，你引用的都是公共镜像来部署容器。但是，当你想要部署自己的应用时，你可能不希望将容器镜像公开，而是将其存储在私有仓库中。

在这种情况下，`kubelet` 需要获取必要的凭证，才能下载存储在私有仓库中的镜像。

#### 使用 `imagePullSecrets`

当你无法访问节点或节点是自动创建时，这是向仓库授予访问权限的推荐方法。

第一步是创建一个包含仓库凭证的 Secret。

如果你已从电脑上使用 `docker login` 命令登录或可以登录到仓库，那么你应该有一个 `~/.docker/config.json` 文件。然后，你可以使用以下命令从此文件创建一个 Secret：

```bash
kubectl create secret generic regcred \
  --from-file=.dockerconfigjson=<path/to/.docker/config.json> \
  --type=kubernetes.io/dockerconfigjson
```

或者，你也可以从登录信息创建一个 Secret：

```bash
kubectl create secret docker-registry regcred \
  --docker-server=$DOCKER_REGISTRY_SERVER \
  --docker-username=$DOCKER_USER \
  --docker-password=$DOCKER_PASSWORD \
  --docker-email=$DOCKER_EMAIL
```

一旦在命名空间中创建了 Secret，你就可以在 Pod 规范中通过 `imagePullSecrets` 字段引用它（请注意，如果你的 Pod 包含多个容器，并且从不同的仓库获取镜像，你可以引用多个 Secret）：

```yaml
# 示例 Pod 规范片段
spec:
  containers:
    - name: my-app
      image: my-private-image:latest
  imagePullSecrets:
    - name: regcred
```