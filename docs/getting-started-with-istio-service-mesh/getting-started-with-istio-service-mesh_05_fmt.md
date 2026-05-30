# Istio 网关

在上一章中，我们讨论了 Istio 请求路由。我们展示了如何配置虚拟服务和部署规则，以与应用的不同版本进行交互。到目前为止，我们所有的服务都部署在 Kubernetes 集群内。但在实际场景中，我们需要与 Kubernetes 集群外部的组件进行交互。有许多适用的用例。例如，集群内部运行的应用可能与部署在集群外的数据库交互。同样，集群中可能部署了用户应用程序。这些应用需要能从互联网访问。在本章中，我们将展示如何配置 Istio 网关和服务条目，这将使我们能够实现所讨论的行为。

## Ingress

术语 **ingress**（入站网关）被定义为一个入口立面。它是一个位置，为所有外部发起的请求提供服务访问。Ingress 通过 Istio 网关进行配置。这是一个边缘组件，用于将服务暴露到集群外部。它可以用于暴露 HTTP 和 TCP 服务。网关提供了诸如 TLS 终止和请求转发等功能。

在大多数生产集群中，网关会与 Kubernetes 负载均衡器服务配合配置。在这种场景下，Kubernetes 服务会创建一个基于云的 L4 层负载均衡器。该负载均衡器拥有一个公网 IP 地址，Kubernetes 集群外部的世界可以访问这个地址。当负载均衡器收到一个请求时，它会将该请求委派给匹配的 Istio 网关。然后，网关使用 Istio 流量路由，并将请求分派给相应的服务版本。Istio 还会将必要的遥测和安全策略应用于网关。见图 5-1。

可以将 Istio 网关与 Kubernetes ingress 资源进行比较，但与 ingress 资源不同，网关本身并未配置任何流量路由规则。网关将所有入站流量委派给一个虚拟服务，并应用相关的路由配置。总之，网关仅在第 4、5 和 6 层工作。

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig1_HTML.jpg](img/483921_1_En_5_Fig1_HTML.jpg)

图 5-1

Istio ingress

现在，让我们扩展第 4 章中的 Web 服务示例。之前，在第 1 章中，我们开发了一个多语言应用程序并将其部署到 Kubernetes 集群中。该应用程序有一个基于 Java 的前端和一个基于 Python 的后端。这两个应用程序都部署在同一个 Kubernetes 命名空间中。在第 4 章中，我们扩展了 Web 服务应用程序。我们向 Kubernetes 集群部署了两个版本的 Web 服务。最后，我们使用以下虚拟服务和相关的 `destinationRules` 将请求路由到这两个版本：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice-wtdist-vs
spec:
hosts:
- webservice
http:
- route:
- destination:
host: webservice
subset: v1
weight: 25
- destination:
host: webservice
subset: v0
weight: 75
```

之前的配置将每四个请求中的一个发送到 v1 版本，其余三个发送到 v0 版本。但这仅适用于 Istio 网格内部的服务。如果我们想从外部世界发送请求，则需要创建以下 `ingress` 网关：

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
name: webapp-gateway
spec:
selector:
istio: ingressgateway
servers:
- port:
number: 80
name: http
protocol: HTTP
hosts:
- "*.greetings.com"
```

之前的网关配置了一个负载均衡器，以允许针对 `*.greetings.com` 的外部 HTTP 流量进入网格。接下来，我们必须配置相关的虚拟服务，以处理来自已配置网关的请求。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice-wtdist-vs
spec:
hosts:
- webservice
- webservice.greetings.com
gateways :
- webapp-gateway
http:
##为简洁起见，其余内容已删除
```

在之前的配置中，我们修改了 `webservice-wtdist-vs` 虚拟服务以处理 `webapp-gateway`。这是通过将网关名称添加到 `gateways` 字段来实现的。此外，虚拟服务必须与其配置所针对的主机网关匹配。这可以是精确匹配，也可以是网关支持的通配符的子集。因此，我们将 `webservice.greetings.com` 添加到了 `hosts` 列表中。

现在我们需要测试此配置。为此，我们需要负载均衡器的地址。执行以下命令来确定地址（见图 5-2）：

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig2_HTML.jpg](img/483921_1_En_5_Fig2_HTML.jpg)

**图 5-2** 入站网关地址

```bash
$ kubectl get svc istio-ingressgateway -n istio-system
```

`EXTERNAL-IP` 的值显示负载均衡器的 IP 地址。这在 AWS、Azure 等云环境中有效。在我们的案例中，由于已将应用部署到 Minikube，`EXTERNAL-IP` 列显示为 `<PENDING>`。在这种情况下，我们可以跳过负载均衡器，直接使用 `istio-ingressgateway` 的 `nodePort` 地址。在我们的案例中，节点 IP 地址是 Minikube 服务器的地址，端口是 `31380`。我们可以通过以下命令确定 IP 地址：

```bash
$ minikube ip
192.168.1.27
```

由于我们已将服务暴露给外部，可以通过在集群外的主机上执行 `curl` 命令来验证。由于我们不拥有 `greetings.com` 域名，因此无法处理其任何子域名。但这并非必需。网关会检查 `Host` 标头字段。我们可以通过使用相应的 `curl` 选项来设置该标头字段。

```bash
$ curl -v -HHost:webservice.greetings.com http://192.168.1.27:31380/
* Trying 192.168.1.27...
* TCP_NODELAY set
* Connected to 192.168.1.27 port 31380 (#0)
> GET / HTTP/1.1
> Host:webservice.greetings.com
> User-Agent: curl/7.58.0
> Accept: */*
>
< HTTP/1.1 200 OK
< content-type: text/html; charset=utf-8
< content-length: 62
< server: istio-envoy
< date: Sun, 04 Aug 2019 08:04:22 GMT
< x-envoy-upstream-service-time: 8
<
* Connection #0 to host 192.168.1.27 left intact
[6.0]Welcome user! current time is 2019-08-04 08:04:22.383137
```

在上一个输出中，我们可以看到网关匹配了标头字段并正确路由了请求。我们可以尝试多次执行 `curl` 命令。可以看到，每第四个请求由新版本的 Web 服务处理。

```
[6.0]Welcome user! current time is 2019-08-04 14:18:13.330905
[6.0]Welcome user! current time is 2019-08-04 14:18:13.359514
[6.0]Welcome user! current time is 2019-08-04 14:18:13.381638
[6.2]Welcome user! current time is 2019-08-04 14:18:13.402238
```

在上一章中，我们为网格中的 Sidecar 代理配置了虚拟服务。但是，一旦使用网关配置了虚拟服务，该虚拟服务就会从每个 Istio 服务代理中移除。我们可以通过使用第 4 章的测试来验证这一点，如下所示：

```
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
Defaulting container name to frontend.
Use 'kubectl describe pod/frontend-deployment-c9c975b4-p8z2t -n default' to see all of the containers in this pod.
frontend-deployment-c9c975b4-p8z2t:/# wget -qO - http://webservice/
[6.2]Welcome user! current time is 2019-08-04 16:55:03.230895
frontend-deployment-c9c975b4-p8z2t:/# wget -qO - http://webservice/
[6.0]Welcome user! current time is 2019-08-04 16:55:07.876481
frontend-deployment-c9c975b4-p8z2t:/# wget -qO - http://webservice/
[6.0]Welcome user! current time is 2019-08-04 16:55:12.130989
frontend-deployment-c9c975b4-p8z2t:/# wget -qO - http://webservice/
[6.2]Welcome user! current time is 2019-08-04 16:55:14.911224
```

在上一个输出中，我们从前端 Pod 中执行了 `wget` 命令。可以看到，请求以轮询方式在 Web 服务的两个版本之间进行处理。如果我们希望对网格内的所有服务代理应用相同的路由，则需要将 `mesh` 关键字添加到 `gateways` 字段中。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: webservice-wtdist-vs
spec:
  hosts:
  - webservice
  - webservice.example.com
  gateways:
  - webapp-gateway
  - mesh
  http:
    # REMOVED for BREVITY
```

我们可以使用之前执行的命令来验证先前的配置。我们的请求将根据配置的权重进行处理。

当省略 `gateways` 属性时，`mesh` 是默认行为。

## 安全套接字层

Istio 网关为 SSL 交换提供完整支持。我们可以在网关中设置 SSL 证书交换。或者，网关可以作为透传介质。这样，SSL 终止可以由在 Kubernetes 集群中运行的 HAProxy 或 Nginx 处理。

在启用 SSL 之前，我们需要一个证书和一个私钥。在本节中，我们将使用自签名证书。自签名证书可以使用 `openssl` 生成。我们将介绍一些基本步骤，但证书生成超出了本书的范围。如果您已经拥有证书，可以直接跳到下一节。

我们将使用以下 `openssl` 命令生成自签名证书。随后会有提示要求提供更多详细信息。

```
$ openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365
Generating a RSA private key
.................................................++++
...........................................................++++
writing new private key to 'key.pem'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:

You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]: US
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:packt
Organizational Unit Name (eg, section) []:istio-book
Common Name (e.g. server FQDN or YOUR name) []:*.greetings.com
Email Address []:email@greetings .com
```

请确保通用名称为 `*.greetings.com` 通配符，这将允许我们为不同的服务使用该证书。另一点需要注意的是，Kubernetes 无法读取生成的密钥，因为它受密码保护。我们可以使用以下命令移除密码：

```
$ openssl rsa -in key.pem -out key2.pem
Enter pass phrase for key.pem:
writing RSA key
```

现在我们有了所需的 `cert.pem` 和 `key2.pem` 文件。我们可以使用它们以不同方式配置 SSL。

### 配置 `istio-ingressgateway-certs`

Kubernetes 对机密管理提供了良好的支持。我们可以在集群中创建一个命名机密（named secret）。然后，可以通过 `.spec.volumes[].secret.secretName` 属性来配置 Pod。Kubernetes 会将命名机密挂载到 Pod 的指定文件路径上。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mypod
    image: redis
    volumeMounts:
    - name: foo
      mountPath: "/etc/foo"
      readOnly: true
  volumes:
  - name: foo
    secret:
      secretName: mysecret
```

在我们的场景中，我们不打算配置 `istio-ingressgateway`。相反，Istio 网关已经通过名为 `istio-ingressgateway-certs` 的 `secret` 进行了配置。因此，我们只需要创建一个具有该名称的 Kubernetes 机密即可。

```
$ kubectl create -n istio-system secret tls istio-ingressgateway-certs --key key2.pem --cert cert.pem
secret "istio-ingressgateway-certs" created
```

我们可以使用以下命令验证机密（见图 5-3）：

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig3_HTML.jpg](img/483921_1_En_5_Fig3_HTML.jpg)

图 5-3

Istio 机密

```
$kubectl describe secret istio-ingressgateway-certs -n istio-system
```

`istio-ingressgateway-certs` 机密已为 `/etc/istio/ingressgateway-certs` 文件路径配置。这意味着 Kubernetes 会将密钥和证书文件挂载到之前指定的路径。现在，我们可以按以下方式配置证书：
```

```
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: webapp-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      serverCertificate: /etc/istio/ingressgateway-certs/tls.crt
      privateKey: /etc/istio/ingressgateway-certs/tls.key
    hosts:
    - "*.greetings.com"
```

在上面的配置中，我们在 443 端口上配置了 HTTPS 协议。我们还提供了带有密钥的证书。密钥和证书分别命名为 `tls.key` 和 `tls.crt`。我们将 `tls.mode` 设置为 `SIMPLE`。这是标准的 SSL 配置，其中网关不验证客户端身份。这样就完成了所有必需的配置；我们现在可以使用 `curl` 来验证网关。

```
$for i in 1 2 3 4; do curl -HHost:webservice.greetings.com --resolve webservice.greetings.com:31390:127.0.0.1 -k https://webservice.greetings.com:31390/; echo "; done
[6.0]Welcome user! current time is 2019-08-10 18:16:05.814646
[6.0]Welcome user! current time is 2019-08-10 18:16:05.843160
[6.0]Welcome user! current time is 2019-08-10 18:16:05.872700
[6.2]Welcome user! current time is 2019-08-10 18:16:05.901381
```

在上面的 `curl` 命令中，除了 `-HHost` 标头之外，我们还使用了几个选项。

*   `--resolve webservice.greetings.com:31390:127.0.0.1`：由于我们使用的是 `NodePort`，此设置会将 `webservice.greetings.com:31390:` 解析为 `localhost`。

*   `-k`：由于我们添加了自签名证书，除非启用不安全访问，否则 `curl` 将失败。

### 配置 `istio-ingressgateway-ca-certs`

到目前为止，我们已经配置了服务端 TLS。这对于最终用户应用来说已经足够。但通常需要双向 TLS 认证。Istio 网关可以通过使用客户端 SSL 证书来配置双向 TLS。同样，证书链可以加载到名为 `istio-ingressgateway-ca-certs` 的 Kubernetes `secret` 中。

```
$ kubectl create -n istio-system secret tls istio-ingressgateway-ca-certs --cert cert.pem
secret "istio-ingressgateway-ca-certs" created
```

`istio-ingressgateway-ca-certs` 机密已为 `/etc/istio/ingressgateway-ca-certs` 文件路径配置。现在，我们可以按以下方式配置客户端的证书链：

```
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: webapp-gateway
## 为简洁起见已删除部分内容
  tls:
    mode: MUTUAL
    serverCertificate: /etc/istio/ingressgateway-certs/tls.crt
    privateKey: /etc/istio/ingressgateway-certs/tls.key
    caCertificates: /etc/istio/ingressgateway-ca-certs/ca-chain.cert.pem
    hosts:
    - "*.greetings.com"
```

在上面的配置中，我们启用了 `MUTUAL` 双向 TLS 认证。客户端证书链命名为 `ca-chain.cert.pem`。我们现在可以使用 `curl` 来验证网关。我们将分别使用 `cacerts` 和 `key` 选项传递客户端证书和密钥。

```
$for i in 1 2 3 4; do curl -HHost:webservice.greetings.com --resolve webservice.greetings.com:31390:127.0.0.1 --cacerts client.certs.pem --key client.key.pem https://webservice.greetings.com:31390/; echo "; done
[6.0]Welcome user! current time is 2019-08-10 19:16:05.814646
[6.0]Welcome user! current time is 2019-08-10 19:16:05.843160
[6.0]Welcome user! current time is 2019-08-10 19:16:05.872700
[6.2]Welcome user! current time is 2019-08-10 19:16:05.901381
```

到目前为止，我们已在网关中配置了 TLS 终止。但网关还有一个 `PASSTHROUGH` 模式，在该模式下它不执行任何终止操作。终止的责任委托给了虚拟服务。我们将把尝试使用 Nginx 或 HAProxy 配置 TLS 终止的任务留给你去完成。

## 外部服务访问

到目前为止，我们已经将我们的服务暴露给了外部世界。但是，如何使用集群外部运行的服务呢？在 Istio 服务网格内运行的服务可以访问集群外部的服务。默认的 Istio 配置不会对外部服务访问施加任何限制。这看起来是一个简单的默认设置，但可能并非我们想要的结果。企业通常有监控和控制流向组织外部流量的需求。之前我们看到所有流量都流经 sidecar 代理。因此，根据服务网格的配置方式，可以实现以下功能：

*   允许/拒绝所有外部访问

*   允许访问有限的服务

*   控制权限以允许访问

默认情况下，Istio 配置为 `ALLOW_ANY` 模式。这种配置会绕过服务网格内所有未知服务的代理。在这种模式下，请求不会被路由到 sidecar。相反，它们由应用 Pod 网络直接处理。见图 5-4。

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig4_HTML.png](img/483921_1_En_5_Fig4_HTML.png)

图 5-4

Sidecar 旁路

我们可以通过以下命令验证 Istio 的模式：

```
$kubectl get configmap istio -n istio-system -o yaml |grep -o "mode: .*"
mode: ALLOW_ANY\n\nlocalityLbSetting:\n  {}\n \n\n# The namespace to treat
```

现在，我们可以尝试从服务网格中的一个节点访问维基百科。我们可以执行 `wget` 命令来确定其行为。

```
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/ >/dev/null
HTTP/1.1 301 Moved Permanently
Date: Sun, 11 Aug 2019 14:36:07 GMT
Content-Type: text/html; charset=utf-8
```

我们可以看到能够访问 `en.wikipedia.org`，并收到 301 响应码。现在，让我们将模式更改为 `REGISTRY_ONLY`。Istio 的配置存储在名为 `istio` 的 `configmap` 中。让我们更新它并检查行为。

```
$ kubectl get configmap istio -n istio-system -o yaml | sed 's/mode: ALLOW_ANY/mode: REGISTRY_ONLY/g' | kubectl replace -n istio-system -f -
configmap/istio replaced
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
Defaulting container name to frontend.
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/
HTTP/1.1 502 Bad Gateway
wget: server returned error: HTTP/1.1 502 Bad Gateway
```

我们可以看到该位置不再可访问。它返回 502 响应，表明需要检查代理配置。我们需要对有限的一组位置进行受控访问。我们可以使用以下组件进行配置。

### 服务条目

一个`ServiceEntry`是一种将网格外部的服务配置到 Istio 服务注册表中的方式。通常，配置外部运行的业务组件非常有用。一旦配置了服务条目，所有发往该服务的流量都将由 Istio 监控。参见图 5-5。

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig5_HTML.jpg](img/483921_1_En_5_Fig5_HTML.jpg)

图 5-5：服务条目

让我们继续之前的示例，并启用到`en.wikipedia.org`的访问。我们可以使用以下配置来配置其服务条目端点：

```
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: wikipedia
spec:
  hosts:
  - en.wikipedia.org
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
```

上述配置具有以下属性：

*   `spec.hosts`：此属性定义了使用此服务条目配置的主机列表。

*   `spec.ports`：此属性定义了已配置的端口。

*   `spec.resolution`：此属性定义了地址查找的执行方式。它可以是基于`DNS`的，如果配置中定义了主机 IP 地址，则可以是静态的。

*   `spec.location`：此属性定义了服务所在的位置。服务位置可以定义为`INTERNAL`或`EXTERNAL`。对于`EXTERNAL`服务，Istio 会禁用双向 TLS 行为。

现在将配置应用到 Kubernetes 集群。我们应该能够访问维基百科。

```
$ kubectl create -f config/service-entry.yaml
serviceentry.networking.istio.io/wikipedia configured
virtualservice.networking.istio.io/wikipedia configured
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
Defaulting container name to frontend.
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - https://en.wikipedia.org/
HTTP/1.1 302 Found
Date: Sun, 11 Aug 2019 16:44:19 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 0
Connection: close
........
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/
HTTP/1.1 502 Bad Gateway
wget: server returned error: HTTP/1.1 502 Bad Gateway
```

我们可以看到只允许访问 HTTPS 服务。对 HTTP 服务的访问失败并返回错误。我们可以使用以下配置，该配置将允许访问两种协议：

```
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: wikipedia
spec:
  hosts:
  - en.wikipedia.org
  ports:
  - number: 80
    name: http
    protocol: HTTP
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
```

### 出口网关

在上一节中，我们将访问限制为一组有限的外部服务。但网格中运行的所有服务仍然可以连接到可用的外部服务。有时，业务要求必须评估所有外部流量，以确保其遵循授权规则。必须检查每个请求，以限制仅对授权请求的访问。此外，所有流向网格外部的流量必须经过一个被监控的单一位置。为此，Istio 定义了出口网关。这是一个可以拦截离开服务网格的流量的组件。参见图 5-6。

![../images/483921_1_En_5_Chapter/483921_1_En_5_Fig6_HTML.jpg](img/483921_1_En_5_Fig6_HTML.jpg)

图 5-6：出口网关

在我们之前的示例中，我们配置了到`en.wikipedia.org`的直接访问。现在，在以下配置中，我们定义了出口主机并拦截了其中的所有请求：

```
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: wikipedia-egressgateway
spec:
  selector:
    istio: egressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - en.wikipedia.org
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: wiki-egress-gateway
spec:
  hosts:
  - en.wikipedia.org
  gateways:
  - wikipedia-egressgateway
  - mesh
  http:
  - match:
    - gateways:
      - mesh
      port: 80
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local
        port:
          number: 80
      weight: 100
  - match:
    - gateways:
      - wikipedia-egressgateway
      port: 80
    route:
    - destination:
        host: en.wikipedia.org
        port:
          number: 80
      weight: 100
---
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: wikipedia
spec:
  hosts:
  - en.wikipedia.org
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS
  location: MESH_EXTERNAL
```

上述配置充分利用了 Istio 的路由能力。我们在其中定义了以下行为：

*   配置了`en.wikipedia.org`的服务条目，以便网格内的服务可以访问它。

*   我们定义了`wikipedia-egressgateway`，它可以处理匹配指定主机和端口的请求。

*   我们定义了一个`wiki-egress-gateway`虚拟服务。该服务是连接这两个组件的桥梁。它被配置用于以下事项：

虚拟服务处理所有对`en.wikipedia.org`的请求。它适用于网关和所有 Sidecar 代理。

来自 Sidecar 的请求被路由到`istio-egressgateway`。该网关部署在`istio-system`命名空间中。

网关匹配这些对`wikipedia-egressgateway`的传入请求。然后，虚拟服务将网关发起的请求路由到服务条目主机。

这样，所有发往`en.wikipedia.org`的流量都会被`istio-egress`网关捕获。让我们应用配置并使用`wget`命令进行测试，如下所示：

```
$ kubectl create -f config/egress-gateway.yaml
gateway.networking.istio.io/wikipedia-egressgateway created
virtualservice.networking.istio.io/wiki-egress-gateway created
serviceentry.networking.istio.io/wikipedia created
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/
HTTP/1.1 301 Moved Permanently
date: Sun, 11 Aug 2019 17:53:52 GMT
server: envoy
......
```

我们可以检查`egressgateway`中的日志。它应该已经捕获了该请求。

```
$ microk8s.kubectl logs -l istio=egressgateway -c istio-proxy -n istio-system
......
[2019-08-11T17:53:52.214Z] "GET / HTTP/2" 301 - "-" "-" 0 0 395 355 "10.1.1.8" "Wget" "e2766b89-6b38-9744-9b02-fe9a32c6deea" "en.wikipedia.org" "103.102.166.224:80" outbound|80||en.wikipedia.org - 10.1.1.7:80 10.1.1.8:49880 -
```

### 总结

在本章中，我们将 Kubernetes 集群暴露给了外部世界。首先，我们定义了入口网关，以允许外部客户端连接到集群中运行的服务。我们还在边缘网关上配置了 SSL 终止。接下来，我们尝试控制对集群外部运行的服务的访问。我们将默认的`ALLOW_ANY`策略修改为`RESTRICTED_ONLY`。然后，我们使用服务条目配置了对 Istio 服务的访问。服务条目有助于监控外部连接。Istio 提供了出口网关，以便对服务条目定义的服务进行日志记录和访问控制。最后，我们使用出口网关来控制服务条目的访问。