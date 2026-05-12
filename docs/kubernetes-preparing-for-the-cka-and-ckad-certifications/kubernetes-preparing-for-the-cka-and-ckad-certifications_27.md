# Kubernetes 中的服务类型

如果希望从云环境外部访问服务，可以使用 `LoadBalancer` 类型。除了创建 `NodePort` 之外，它还会创建一个外部负载均衡器（如果你使用的是托管 Kubernetes 集群，例如 Google GKE、Azure AKS、Amazon EKS 等），该负载均衡器通过 NodePort 将流量路由到 `ClusterIP`。

## `ExternalName`

这是一种特定的服务类型，它不使用 `selector` 字段，而是通过 DNS CNAME 记录将服务重定向到外部 DNS 名称。

## `Ingress`

使用 `LoadBalancer` 服务，你可以访问应用程序的一个微服务。如果你有多个应用程序，每个程序又有多个访问点（至少包括前端和 API），则需要预留大量负载均衡器，这可能会非常昂贵。

`Ingress` 相当于 Apache 或 nginx 的虚拟主机；它允许将多个微服务的访问点复用到一个负载均衡器中。其选择机制基于请求的主机名和路径。

要使用 `Ingress` 资源，你必须在集群中安装一个 **Ingress 控制器**。

#### 安装 nginx Ingress 控制器

你可以参考[安装说明](https://kubernetes.github.io/ingress-nginx/deploy/)。简而言之，你需要执行以下命令：

```
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.34.1/deploy/static/provider/baremetal/deploy.yaml
```

[...]

获取 Ingress 控制器监听外部连接的端口，本例中为端口 `32351`（映射到端口 80）和 `31296`（映射到端口 443），并将它们存储到环境变量中供后续使用：

```
$ kubectl get services -n ingress-nginx
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
ingress-nginx   NodePort   10.100.169.243   <none>        80:32351/TCP, 443:31296/TCP   9h

$ HTTP_PORT=32351
$ HTTPS_PORT=31296
```

请注意，`ingress-nginx` 服务的类型为 `NodePort`；该服务将在集群的每个工作节点上可访问，端口分别为 `32351`（用于 HTTP 连接）和 `31296`（用于 HTTPS 连接）。

我们需要添加一条防火墙规则，以允许在这些端口上访问工作节点虚拟机：

```
$ gcloud compute firewall-rules create \
    kubernetes-cluster-allow-external-ingress \
    --allow tcp:$HTTP_PORT,tcp:$HTTPS_PORT \
    --network kubernetes-cluster \
    --source-ranges 0.0.0.0/0
```

获取第一个工作节点的公网 IP 地址：

```
$ WORKER_IP=$(gcloud compute instances describe worker-0 \
    --zone $(gcloud config get-value compute/zone) \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
```

在你的本地计算机上，可以尝试连接这些端口：

```
$ curl http://$WORKER_IP:$HTTP_PORT
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.17.7</center>
</body>
</html>

$ curl -k https://$WORKER_IP:$HTTPS_PORT
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.17.7</center>
</body>
</html>
```

如果你能收到这些响应，说明 Ingress 控制器运行正常，并且你已被重定向到返回 404 错误的默认后端。

#### 访问应用程序

现在，让我们创建一个简单的应用程序（Apache 服务器）并通过 `Ingress` 资源将其暴露出来：

```
$ kubectl create deployment webapp --image=httpd
deployment.apps/webapp created

$ kubectl expose deployment webapp --port 80
service/webapp exposed

$ kubectl apply -f - <<EOF
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: webapp-ingress
spec:
  backend:
    serviceName: webapp
    servicePort: 80
EOF
```

通过此 Ingress 配置，所有发送到 Ingress 控制器的请求都将被路由到 `webapp` 服务：

```
$ curl http://$WORKER_IP:$HTTP_PORT/
```



