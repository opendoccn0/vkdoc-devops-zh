# 十、发现和负载均衡

当您部署一个 Pod 时，它不容易接近。如果定义一个包含多个容器的 Pod，这些容器将可以通过 localhost 接口进行通信，但是如果不知道另一个 Pod 的 IP 地址，Pod 的容器将无法与另一个 Pod 的容器进行通信。

但是 Pods 是不稳定的。我们已经看到，Pod 本身是不可用的，因为它可以在任何时候被逐出节点，并且不会自动重新创建。像`ReplicaSet`这样的控制器对于保证给定数量的 Pod 副本运行是必要的。在这种情况下，即使获得了一个 Pod 的 IP 地址，也不能保证这个 Pod 存活下来，下一个也不会有第一个的 IP 地址。

## 服务

Kubernetes 资源用于以可复制的方式通过网络访问 Pod。

在命令形式中，您可以使用`kubectl expose`命令:

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl expose deployment nginx --port 80
service/webapp exposed
$ kubectl get services
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
webapp       ClusterIP   10.97.68.130   <none>        80/TCP    5s
```

在声明形式中，您可以使用以下模板创建服务:

```
apiVersion: v1
kind: Service
metadata:
  name: webapp
spec:
  ports:
  - port: 80
  selector:
    app: nginx
```

现在，我们可以尝试部署另一个 Pod，连接到它，并尝试与这个`nginx` Pod 通信:

```
$ kubectl run \
  --image=busybox box \
   sh -- -c 'sleep $((10**10))'
pod/box created
$ kubectl exec -it box sh
/ # wget http://webapp -q -O -
<!DOCTYPE html>
<html> [...]
</html>
/ # exit
```

### 选择器

在前面的例子中，您已经看到了服务使 Pod 可访问。更一般地说，服务是一系列**后端**pod 的前端。该后端 pod 列表由`Service`资源的`selector`字段决定；所有带有匹配该选择器的键和值作为标签的窗格都有资格成为后端列表的一部分。

### 就绪探测

一旦由`selector`字段确定了有资格成为服务后端的 pod 列表，pod 的就绪性也被考虑在内。当 Pod 处于**就绪**状态时，Pod 被有效地插入后端列表中。

当 Pod 的所有容器都准备好时，它被认为是准备好了，当它没有定义一个`readinessProbe`或当它的`readinessProbe`成功时，容器也准备好了。

请注意，在 Pod 启动时会考虑这种就绪性，但在 Pod 的整个生命周期中也会考虑这种就绪性。在任何时候，容器可以声明自己没有准备好(例如，因为它认为它不能处理更多的请求)，并且该 Pod 将立即从匹配服务的后端列表中删除。

### 端点

`Service`的有效后端由`Endpoints`资源来实现。端点控制器负责创建和删除端点，这取决于 pod 和服务选择器的准备情况。

您可以使用命令查看服务的端点列表(这里是`nginx`)

```
$ kubectl get endpoints nginx
NAME    ENDPOINTS                         AGE
nginx   172.17.0.10:80,172.17.0.9:80 7m   48s
```

在这种情况下，服务有两个端点，服务的流量将被路由到这两个端点。

你可以得到两个端点的细节。在这里，你可以看到两个端点是两个吊舱`nginx-86c57db685-g4fqr and nginx-86c57db685-9hp58:`

```
$ kubectl get endpoints nginx -o yaml
apiVersion: v1
kind: Endpoints
metadata:
  labels:
    app: nginx
  name: nginx
  [...]
subsets:
- addresses:
  - ip: 172.17.0.10
    nodeName: minikube
    targetRef:
      kind: Pod
      name: nginx-86c57db685-g4fqr
      namespace: default
      resourceVersion: "621228"
      uid: adb2d120-14ed-49ad-b9a5-4389412b73b1
  - ip: 172.17.0.9
    nodeName: minikube
    targetRef:
      kind: Pod
      name: nginx-86c57db685-9hp58
      namespace: default
      resourceVersion: "621169"
      uid: 5b051d79-9951-4ca9-a436-5dbe3f46169b
ports:
- port: 80
  protocol: TCP
```

## 服务类型

### ClusterIP(群集 IP)

默认情况下，服务是用`ClusterIP`类型创建的。使用这种类型，只能从集群内部访问服务。

将为该服务保留一个本地 IP 地址，并且将创建一个指向该地址的 DNS 条目，在我们的示例中是以`<name>.<namespace>.svc.cluster.local`的形式。

如果您检查容器中的`resolv.conf`文件，您会看到`search`条目表明:

```
$ kubectl exec -it box cat /etc/resolv.conf
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
```

得益于此，从一个 Pod 内部，您可以访问在名称空间中定义的服务，只使用它的名称(这里是`webapp`)或它的 name.namespace(这里是`webapp.default`)或它的 name.namespace.svc(这里是`webapp.default.svc`)或它的完整名称(`webapp.default.svc.cluster.local`)。

要访问在另一个名称空间中定义的服务，您必须至少指定名称和名称空间(例如，`another-app.other-namespace`)。

### 节点端口

如果想从集群外部访问服务，可以使用`NodePort`类型。除了创建 ClusterIP 之外，这将在集群的每个节点上分配一个端口(默认情况下在 30000–32767 范围内),该端口将路由到 ClusterIP。

### LoadBalancer(负载均衡器)

如果想从云环境外部访问服务，可以使用`LoadBalancer`类型。除了创建一个`NodePort`之外，它还会创建一个外部负载均衡器(如果你使用一个托管的 Kubernetes 集群，比如谷歌 GKE、Azure AKS、亚马逊 EKS 等。)，它通过`NodePort`路由到集群 IP。

### 外部名

这是一种特定类型的服务，其中不使用`selector`字段，而是使用 DNS `CNAME`记录重定向到外部 DNS 名称。

## 进入

使用负载均衡器服务，您可以访问应用的微服务。如果您有几个应用，每个应用都有几个访问点(至少前端和 API)，您将需要保留大量负载均衡器，这可能非常昂贵。

一个`Ingress`相当于一个 Apache 或者 nginx **虚拟主机**；它允许将多个微服务的访问点复用到单个负载均衡器中。对请求的主机名和路径进行选择。

为了使用`Ingress`资源，你必须在集群中安装一个**入口控制器**。

### 安装 nginx 入口控制器

您可以遵循安装说明。 <sup>1</sup> 总之，你必须执行

```
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.34.1/deploy/static/provider/baremetal/deploy.yaml
[...]
```

获取入口控制器监听外部连接的端口，在本例中是端口 *32351* (映射到端口 80)和 *31296* (映射到 443)，并将它们存储在环境变量中以备后用:

```
$ kubectl get services -n ingress-nginx
NAME           TYPE      CLUSTER-IP      EXTERNAL-IP    PORT(S)  \
   AGE
ingress-nginx  NodePort  10.100.169.243  <none>     80:32351/TCP,443:31296/TCP\
   9h
$ HTTP_PORT=32351
$ HTTPS_PORT=31296
```

请注意，`ingress-nginx`服务的类型是`NodePort`；该服务可以在集群的每个工作节点上通过端口 32351(用于 HTTP 连接)和 31296(用于 HTTPS 连接)进行访问。

我们必须添加防火墙规则，以便在工作虚拟机的这些端口上启用流量:

```
$ gcloud compute firewall-rules create \
  kubernetes-cluster-allow-external-ingress \
  --allow tcp:$HTTP_PORT,tcp:$HTTPS_PORT \
  --network kubernetes-cluster \
  --source-ranges 0.0.0.0/0
```

获取第一个工作线程的公共 IP 地址:

```
$ WORKER_IP=$(gcloud compute instances describe worker-0 \
  --zone $(gcloud config get-value compute/zone) \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
```

从您的本地计算机，您可以尝试连接到这些端口:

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

如果您可以看到这些响应，说明入口控制器运行正常，您将被重定向到返回 404 错误的默认后端。

### 访问应用

现在，让我们创建一个简单的应用(Apache 服务器)并通过入口资源公开它:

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

使用这种入口配置，所有对入口控制器的请求都将被路由到`webapp`服务:

```
$ curl http://$WORKER_IP:$HTTP_PORT/
<html><body><h1>It works!</h1></body></html>
```

现在，让我们通过部署第二个 web 应用，在同一个入口上复用几个应用，这次是`kennship/http-echo`映像:

```
$ kubectl create deployment echo --image=kennship/http-echo
deployment.apps/echo created
$ kubectl expose deployment echo --port 3000
service/echo exposed
$ kubectl delete ingress webapp-ingress
ingress.extensions "webapp-ingress" deleted
$ kubectl apply -f - <<EOF
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: plex-ingress
spec:
  rules:
  - host: webapp.com
    http:
      paths:
      - path: /
        backend:
          serviceName: webapp
          servicePort: 80
  - host: echo.com
    http:
      paths:
      - path: /
        backend:
          serviceName: echo
          servicePort: 3000
EOF
```

我们现在可以通过主机名来访问不同的应用:

```
$ curl -H 'Host: echo.com' http://$WORKER_IP:$HTTP_PORT/
{"path":"/","headers":{"host":"echo.com","x-request-id":"3502371d3a479598bc393aa61a8\
b6896","x-real-ip":"10.240.0.20","x-forwarded-for":"10.240.0.20","x-forwarded-host":\
"echo.com","x-forwarded-port":"80","x-forwarded-proto":"http","x-scheme":"http","use\
r-agent":"curl/7.58.0","accept":"*/*"},"method":"GET","body":{},"fresh":false,"hostn\
ame":"echo.com","ip":"::ffff:10.244.1.49","ips":[],"protocol":"http","query":{},"sub\
domains":[],"xhr":false}

$ curl -H 'Host: webapp.com' http://$WORKER_IP:$HTTP_PORT/

<html><body><h1>It works!</h1></body></html>
```

### HTTPS 和入口

如果您尝试在入口控制器的 HTTPS 端口(此处为 31296)上使用 HTTPS 协议进行连接，您会发现入口控制器使用的是假证书:

```
$ curl -k -v -H 'Host: webapp.com' https://$WORKER_IP:$HTTPS_PORT/
[...]
* Server certificate:
*  subject: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
*  start date: Jan 17 16:59:01 2020 GMT
*  expire date: Jan 16 16:59:01 2021 GMT
*  issuer: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
[...]
```

让我们使用我们自己的证书，在这个例子中是一个自动生成的证书，但是这个过程和一个签名的证书是一样的。首先，生成证书，然后创建包含证书的`tls`秘密:

```
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -out echo-ingress-tls.crt \
    -keyout echo-ingress-tls.key \
    -subj "/CN=echo.com/O=echo-ingress-tls"
[...]
$ kubectl create secret tls echo-ingress-tls \
    --key echo-ingress-tls.key \
    --cert echo-ingress-tls.crt
secret/echo-ingress-tls created
```

然后向`Ingress`资源添加一个部分:

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: plex-ingress
spec:
  tls:
  - hosts:
    - echo.com
    secretName: echo-ingress-tls
  rules:
  - host: webapp.com
    http:
      paths:
      - path: /
        backend:
          serviceName: webapp
          servicePort: 80
  - host: echo.com
    http:
      paths:
      - path: /
        backend:
          serviceName: echo
          servicePort: 3000
```

通过这些更改，`echo.com`请求现在将使用这个新证书:

```
$ curl -k -v --resolve echo.com:$HTTPS_PORT:$WORKER_IP https://echo.com:$HTTPS_PORT/
[...]
* Server certificate:
*  subject: CN=echo.com; O=echo-ingress-tls
*  start date: Jan 17 18:10:33 2020 GMT
*  expire date: Jan 16 18:10:33 2021 GMT
*  issuer: CN=echo.com; O=echo-ingress-tls
*  SSL certificate verify result: self signed certificate (18), continuing anyway.
[...]
```

而`webapp.com`还是会用默认的:

```
$ curl -k -v --resolve webapp.com:$HTTPS_PORT:$WORKER_IP https://webapp.com:$HTTPS_PORT
[...]
* Server certificate:
*  subject: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
*  start date: Jan 17 16:59:01 2020 GMT
*  expire date: Jan 16 16:59:01 2021 GMT
*  issuer: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
[...]
```

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

[`https://kubernetes.github.io/ingress-nginx/deploy/`](https://kubernetes.github.io/ingress-nginx/deploy/)

</aside>