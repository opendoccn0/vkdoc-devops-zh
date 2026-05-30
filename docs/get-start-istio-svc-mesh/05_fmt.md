# 五、Istio 网关

在前一章中，我们讨论了 Istio 请求路由。我们展示了如何配置虚拟服务和部署规则，以便与应用的不同版本进行交互。到目前为止，我们所有的服务都部署在 Kubernetes 集群中。但是在现实场景中，我们需要与 Kubernetes 集群之外的组件进行交互。有许多适用的用例。例如，在集群内部运行的应用可能会与部署在集群外部的数据库进行交互。类似地，可以在集群中部署用户应用。这些应用需要通过互联网访问。在本章中，我们将展示如何配置 Istio 网关和服务入口，这将使我们能够实现所讨论的行为。

## 进入

术语*入口*被定义为入口外观。它是为所有外部发起的请求提供服务访问的位置。使用 Istio 网关配置入口。它是一个边缘组件，用于在集群外部公开服务。它可以用来公开 HTTP 以及 TCP 服务。网关提供 TLS 终止和请求转发等功能。

在大多数生产集群中，网关与 Kubernetes 负载均衡器服务一起配置。在这种情况下，Kubernetes 服务会创建一个基于云的 L4 负载均衡器。负载均衡器有一个公共 IP 地址，Kubernetes 集群外部的世界可以访问该地址。当负载均衡器收到请求时，它会将请求委派给匹配的 Istio 网关。然后，网关使用 Istio 流量路由，并将请求分派给适当的服务版本。Istio 还将必要的遥测技术和安全性应用于网关。见图 5-1 。

Istio 网关可以与 Kubernetes 入口资源相比较，但与入口资源不同，该网关没有配置任何流量路由规则。网关将所有入站流量委托给虚拟服务，并应用相关的路由配置。总之，网关仅在 L4、L5 和 L6 工作。

![img/483921_1_En_5_Fig1_HTML.jpg](img/483921_1_En_5_Fig1_HTML.jpg)

图 5-1

Istio 入口

现在让我们扩展第四章中的 web 服务例子。之前，在第一章中，我们开发了一个多语言应用，并将其部署到 Kubernetes 集群中。该应用有一个基于 Java 的前端和一个基于 Python 的后端。这两个应用都部署在同一个 Kubernetes 名称空间中。在第四章中，我们扩展了 web 服务应用。我们在 Kubernetes 集群上部署了两个版本的 web 服务。最后，我们使用以下虚拟服务和相关的`distinationRules`将请求路由到两个版本:

```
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

前面的配置将四个请求中的一个发送到 v1 版本，其余三个发送到 v0 版本。但这仅适用于 Istio 网格内部的服务。如果我们想从外部世界发送请求，我们需要创建下面的`ingress`网关:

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
 number: 80
 name: http
 protocol: HTTP
 hosts:
              - "*.greetings.com"
```

之前的网关配置了一个负载均衡器，以允许外部 HTTP 流量`*.greetings.com`进入网状网络。接下来，我们必须配置相关的虚拟服务来处理来自已配置网关的请求。

```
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

##REST REMOVED FOR BREVITY
```

在前面的配置中，我们修改了虚拟服务`webservice-wtdist-vs`来处理`webapp-gateway`。这是通过将网关名称添加到`gateways`字段来完成的。此外，虚拟服务必须与其配置的主机网关相匹配。它可以是网关支持的通配符的精确匹配或子集。因此，我们将`webservice.greetings.com`添加到了主机列表中。

现在我们需要测试配置。为此，我们需要负载均衡器的地址。执行以下命令确定地址(参见图 5-2 ):

![img/483921_1_En_5_Fig2_HTML.jpg](img/483921_1_En_5_Fig2_HTML.jpg)

图 5-2

入口网关地址

```
$kubectl get svc istio-ingressgateway -n istio-system
```

`EXTERNAL-IP`值显示负载均衡器的 IP 地址。这适用于基于云的环境，比如 AWS、Azure 等等。在我们的例子中，因为我们已经将应用部署到 Minikube，所以`EXTERNAL-IP`列显示为`<PENDING>`。在这种情况下，我们可以跳过负载均衡器，使用`istio-ingressgateway`的`nodePort`地址。在我们的例子中，节点 IP 地址是 Minikube 服务器的地址，端口是 31380。我们可以使用以下方法确定 IP 地址:

```
$ minikube ip
192.168.1.27
```

因为我们已经向外界公开了服务，所以我们可以通过在集群外部的主机上执行`curl`命令来验证它。由于我们不拥有`greetings.com`，我们将无法处理它的任何子域。但是这不是必需的。网关检查`Host`报头字段。我们可以使用适当的`curl`选项来设置标题字段。

```
$curl -v -HHost:webservice.greetings.com http://192.168.1.27:31380/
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

在前面的输出中，我们可以看到网关匹配头字段并适当地路由请求。我们可以尝试执行几次`curl`。我们可以看到，每四个请求中就有一个是由新版本的 web 服务提供的。

```
[6.0]Welcome user! current time is 2019-08-04 14:18:13.330905
[6.0]Welcome user! current time is 2019-08-04 14:18:13.359514
[6.0]Welcome user! current time is 2019-08-04 14:18:13.381638
[6.2]Welcome user! current time is 2019-08-04 14:18:13.402238
```

在前一章中，我们为网格中的边车代理配置了一个虚拟服务。但是一旦使用网关配置了虚拟服务，虚拟服务就会从每个 Istio 服务代理中删除。我们可以通过使用第四章中的测试来验证这一点，如下所示:

```
$kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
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

在前面的输出中，我们从前端 pod 执行了`wget`命令。我们可以看到，在 web 服务的两个版本中，请求是以循环方式处理的。如果我们想要将相同的路由应用到网格中的所有服务代理，我们需要将关键字`mesh`添加到`gateways`字段中。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
 name: webservice-wtdist-vs
spec:
 hosts:
 - webservice
 - webservice.example.com
 gateways :
 - webapp-gateway
 - mesh
 http:
# REMOVED for BREVITY
```

我们可以使用之前执行的命令来验证之前的配置。我们的请求应该按照配置的权重来处理。

`mesh`是省略`gateways`属性时的默认行为。

## 安全套接字层

Istio 网关为 SSL 交换提供了完整的支持。我们可以在网关中设置 SSL 证书交换。或者，网关可以充当传递介质。这样，SSL 终止可以由运行在 Kubernetes 集群中的 HAProxy 或 Nginx 来处理。

在启用 SSL 之前，我们需要一个证书和一个私钥。在本节中，我们将使用自签名证书。可以使用`openssl`生成自签名证书。我们将介绍几个基本步骤，但是认证生成超出了本书的范围。如果您已经有证书，可以继续下一部分。

我们将使用下面的`openssl`命令生成一个自签名证书。接下来会出现提示，询问更多的细节。

```
$openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365
Generating a RSA private key
.................................................++++
...........................................................++++
writing new private key to 'key.pem'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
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

让我们确保通用名称有一个`*.greetings.com`通配符，这将允许我们为不同的服务使用证书。还有一点需要注意的是，Kubernetes 将无法读取生成的密钥，因为它受密码保护。我们可以使用以下命令删除密码:

```
$ openssl rsa -in key.pem -out key2.pem
Enter pass phrase for key.pem:
writing RSA key
```

现在我们有了所需的`cert.pem`和`key2.pem`文件。我们可以使用它们以不同的方式配置 SSL。

### 配置 istio-Ingres 网关-证书

Kubernetes 为秘密管理提供了很好的支持。我们可以在集群中创建一个命名的秘密。然后可以用`.spec.volumes[].secret.secretName`属性配置一个 pod。Kubernetes 将在 pod 的指定文件位置挂载命名的机密。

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

在我们的例子中，我们不打算配置`istio-ingressgateway`。或者，Istio 网关已经配置了名为`secret`的`istio-ingressgateway-certs`。因此，我们所需要的就是用这个名字创建一个 Kubernetes 秘密。

```
$ kubectl create -n istio-system secret tls istio-ingressgateway-certs --key key2.pem --cert cert.pem
secret "istio-ingressgateway-certs" created
```

我们可以使用下面的方法来验证这个秘密(见图 5-3 ):

![img/483921_1_En_5_Fig3_HTML.jpg](img/483921_1_En_5_Fig3_HTML.jpg)

图 5-3

秘密研究所

```
$kubectl describe secret istio-ingressgateway-certs -n istio-system
```

已经为`/etc/istio/ingressgateway-certs`文件路径配置了`istio-ingressgateway-certs`机密。这意味着 Kubernetes 在前面指定的路径中挂载密钥和证书文件。现在，我们可以按以下方式配置证书:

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

在前面的配置中，我们在端口 443 上配置了 HTTPS 协议。我们还提供了带有密钥的证书。密钥和证书分别被命名为`tls.key`和`tls.crt`。我们已经将`tls.mode`启用为`SIMPLE`。这是标准的 SSL 配置，其中网关不验证客户端的身份。这是所有需要的；我们现在可以使用`curl`来验证网关。

```
$for i in 1 2 3 4; do curl -HHost:webservice.greetings.com --resolve webservice.greetings.com:31390:127.0.0.1 -k https://webservice.greetings.com:31390/; echo "; done
[6.0]Welcome user! current time is 2019-08-10 18:16:05.814646
[6.0]Welcome user! current time is 2019-08-10 18:16:05.843160
[6.0]Welcome user! current time is 2019-08-10 18:16:05.872700
[6.2]Welcome user! current time is 2019-08-10 18:16:05.901381
```

在前面的`curl`命令中，除了`-HHost`头，我们还使用了几个选项。

*   `--resolve webservice.greetings.com:31390:127.0.0.1`:这将把`webservice.greetings.com:31390:`设置为`localhost`，因为我们正在使用`NodePort`。

*   `-k`:由于我们已经添加了自签名证书，除非我们启用不安全访问，否则`curl`将会失败。

### 配置 istio-Ingres 网关-ca-证书

到目前为止，我们已经配置了服务器端 TLS。这对最终用户应用来说很好。但是通常需要相互 TLS 认证。可以使用客户端 SSL 证书为相互 TLS 配置 Istio 网关。在这里，证书链也可以加载到名为 Kubernetes `secret`的`istio-ingressgateway-ca-certs`中。

```
$ kubectl create -n istio-system secret tls istio-ingressgateway-ca-certs --cert cert.pem
secret "istio-ingressgateway-ca-certs" created
```

已经为`/etc/istio/ingressgateway-ca-certs`文件路径配置了`istio-ingressgateway-ca-certs`机密。现在，我们可以按以下方式配置客户端的证书链:

```
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
 name: webapp-gateway

 # REMOVED FOR BREVITY

 tls:
 mode: MUTUAL
 serverCertificate: /etc/istio/ingressgateway-certs/tls.crt
 privateKey: /etc/istio/ingressgateway-certs/tls.key
 caCertificates: /etc/istio/ingressgateway-ca-certs/ca-chain.cert.pem
 hosts:
          - "*.greetings.com"
```

在之前的配置中，我们启用了`MUTUAL` TLS 认证。客户端证书链被命名为`ca-chain.cert.pem`。我们现在可以使用`curl`来验证网关。我们将分别通过使用`cacerts`和`key`选项来传递客户端证书和密钥。

```
$for i in 1 2 3 4; do curl -HHost:webservice.greetings.com --resolve webservice.greetings.com:31390:127.0.0.1 --cacerts client.certs.pem --key client.key.pem https://webservice.greetings.com:31390/; echo "; done
[6.0]Welcome user! current time is 2019-08-10 19:16:05.814646
[6.0]Welcome user! current time is 2019-08-10 19:16:05.843160
[6.0]Welcome user! current time is 2019-08-10 19:16:05.872700
[6.2]Welcome user! current time is 2019-08-10 19:16:05.901381
```

到目前为止，我们已经在网关中配置了 TLS 终端。但是网关也有一个`PASSTHROUGH`模式，在该模式下它不执行任何终止。终止的责任被委托给虚拟服务。我们将让您尝试用 Nginx 或 HAProxy 配置 TLS 终端。

## 外部服务访问

到目前为止，我们已经向外部世界公开了我们的服务。但是，如何使用运行在集群之外的服务呢？在 Istio 网格内部运行的服务可以访问集群外部的服务。默认的 Istio 配置不对外部服务访问施加任何限制。这看起来像是一个简单的默认设置，但它可能不是我们想要的。企业通常需要监控和控制组织外部的流量。以前，我们看到所有流量都流经 sidecar 代理。因此，根据网格的配置方式，可以完成以下任务:

*   允许/拒绝所有外部访问

*   允许访问有限的服务

*   控制权限以允许访问

默认情况下，Istio 配置为`ALLOW_ANY`模式。对于网格未知的所有服务，该配置将绕过代理。在这种模式下，请求不会被发送到边车。相反，它们由应用 pod 网络直接处理。见图 5-4 。

![img/483921_1_En_5_Fig4_HTML.png](img/483921_1_En_5_Fig4_HTML.png)

图 5-4

边车旁路

我们可以使用以下命令来验证 Istio 模式:

```
$kubectl get configmap istio -n istio-system -o yaml |grep -o "mode: .*"
mode: ALLOW_ANY\n\nlocalityLbSetting:\n {}\n \n\n# The namespace to treat
```

我们现在可以尝试从我们的一个网状节点访问维基百科。我们可以执行`wget`命令来确定行为。

```
$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/ >/dev/null
 HTTP/1.1 301 Moved Permanently
 Date: Sun, 11 Aug 2019 14:36:07 GMT
 Content-Type: text/html; charset=utf-8
```

我们可以看到，我们能够使用 301 响应代码到达`en.wikipedia.org`。现在我们把模式改成`REGISTRY_ONLY`。Istio 配置存储在名为`configmap`的`istio`中。让我们更新它并检查其行为。

```
$ kubectl get configmap istio -n istio-system -o yaml | sed 's/mode: ALLOW_ANY/mode: REGISTRY_ONLY/g' | kubectl replace -n istio-system -f -
configmap/istio replaced

$ kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
Defaulting container name to frontend.
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/
 HTTP/1.1 502 Bad Gateway
wget: server returned error: HTTP/1.1 502 Bad Gateway
```

我们可以看到该位置已无法访问。它返回 502 响应，表示需要查看代理配置。我们需要控制对有限地点的访问。我们可以使用以下组件对此进行配置。

### 辅助平巷

`ServiceEntry`是一种可以在 Istio 服务注册中心配置网格外部服务的方式。配置外部运行的业务组件通常很有帮助。配置服务条目后，Istio 将监控服务的所有流量。见图 5-5 。

![img/483921_1_En_5_Fig5_HTML.jpg](img/483921_1_En_5_Fig5_HTML.jpg)

图 5-5

辅助平巷

让我们继续之前的示例，并启用对`en.wikipedia.org`的访问。我们可以使用以下配置来配置其服务入口端点:

```
---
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

先前的配置具有以下属性:

*   `spec.hosts`:该属性定义了使用该服务条目配置的主机列表。

*   `spec.ports`:该属性定义配置的端口。

*   `spec.resolution`:该属性定义了需要如何进行地址查找。如果在配置中定义了主机 IP 地址，它可以是基于 DNS 的，也可以是静态的。

*   `spec.location`:该属性定义了服务所在的位置。服务地点可以定义为`INTERNAL`或`EXTERNAL`。在`EXTERNAL`服务的情况下，Istio 禁用相互 TLS 行为。

现在将配置应用到 Kubernetes 集群。我们应该被允许访问维基百科。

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

我们可以看到，只允许访问 HTTPS 服务。对 HTTP 服务的访问失败，出现错误。我们可以有以下配置，这将允许访问两种协议:

```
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
 - number: 443
 name: https
 protocol: HTTPS
 resolution: DNS
 location: MESH_EXTERNAL
```

### 出口

在上一节中，我们限制了对一组有限的外部服务的访问。但是网格中运行的所有服务仍然可以连接到可用的外部服务。有时，企业要求必须评估所有外部流量，以确保其符合授权规则。必须对每个请求进行检查，以限制只有经过授权的人才能访问。此外，网状网络外的所有流量都必须从受监控的单一位置通过。Istio 为此定义了一个出口网关。这是一个可以拦截离开服务网格的流量的组件。参见图 5-6 。

![img/483921_1_En_5_Fig6_HTML.jpg](img/483921_1_En_5_Fig6_HTML.jpg)

图 5-6

出口

在前面的例子中，我们配置了对`en.wikipedia.org`的直接访问。现在，在以下配置中，我们已经定义了出口主机并截获了其中的所有请求:

```
---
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

之前的配置充分利用了 Istio 路由功能。我们在其中定义了以下行为:

*   对`en.wikipedia.org`的服务条目进行配置，以便网格内部的服务可以访问它。

*   我们定义了`wikipedia-egressgateway`，它可以处理匹配指定主机和端口的请求。

*   我们定义了一个`wiki-egress-gateway`虚拟服务。服务是两个组件之间的粘合剂。它针对以下内容进行了配置:

    *   虚拟服务处理对`en.wikipedia.org`的所有请求。它适用于网关和所有边车代理。

    *   源自边车的请求被路由至`istio-egressgateway`。网关部署在`istio-system`名称空间中。

    *   网关为`wikipedia-egressgateway`匹配这些传入的请求。然后，虚拟服务将网关发出的请求路由到服务入口主机。

这样，所有发往`en.wikipedia.org`的流量都会被`istio-egress`网关捕获。让我们应用配置并使用`wget`命令进行测试，如下所示：

```
$ kubectl create -f config/egress-gateway.yaml
gateway.networking.istio.io/wikipedia-egressgateway created
virtualservice.networking.istio.io/wiki-egress-gateway created
serviceentry.networking.istio.io/wikipedia created

$kubectl exec pod/frontend-deployment-c9c975b4-p8z2t -it -- sh -il
frontend-deployment-c9c975b4-p8z2t:/# wget -qSO - http://en.wikipedia.org/
 HTTP/1.1 301 Moved Permanently
 date: Sun, 11 Aug 2019 17:53:52 GMT
 server: envoy
 ......
```

我们可以查看`egressgateway`中的日志。它应该已经捕获了请求。

```
$microk8s.kubectl logs -l istio=egressgateway -c istio-proxy -n istio-system
......
[2019-08-11T17:53:52.214Z] "GET / HTTP/2" 301 - "-" "-" 0 0 395 355 "10.1.1.8" "Wget" "e2766b89-6b38-9744-9b02-fe9a32c6deea" "en.wikipedia.org" "103.102.166.224:80" outbound|80||en.wikipedia.org - 10.1.1.7:80 10.1.1.8:49880 -
```

## 摘要

在这一章中，我们向外部世界展示了我们的 Kubernetes 集群。一开始，我们定义了入口网关，以允许外部客户端连接到集群中运行的服务。我们还在边缘网关上配置了 SSL 终端。接下来，我们试图控制对运行在集群之外的服务的访问。我们将默认的`ALLOW_ANY`策略修改为`RESTRICTED_ONLY`。接下来，我们使用服务条目配置对 Istio 服务的访问。服务条目有助于监控外部连接。Istio 提供了出口网关，以便对服务条目定义的服务进行日志记录和访问控制。最后，我们使用出口网关来控制服务入口访问。