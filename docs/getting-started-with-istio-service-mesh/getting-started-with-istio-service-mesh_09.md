# 9. 策略与规则

在微服务架构中，应用程序安全是一项挑战。开发人员使用各种语言构建业务流程微服务。所有这些应用程序都必须通过适当的身份验证和授权来确保安全。大多数企业都有一种进行身份验证和授权的方式。在本章中，我们将讨论 `Istio` 提供的安全特性。之前我们看到，`Istio` 的每个特性都是由 `Envoy` 代理驱动的。安全性也不例外。`Istio` 使用 `Envoy` 代理提供安全特性。因此，它将身份验证和授权逻辑从业务服务中卸载出来。

## 身份验证

*身份验证* 是为接收到的请求建立用户身份的过程。但在分布式架构中，单个用户请求会跨越不同应用程序的多个子请求。验证原始请求的用户身份相对容易，但每个子请求也必须建立用户的身份。这通常通过使用基于令牌的身份验证（例如 SSO、OAuth 等）来完成。此外，分布式架构容易受到网络漏洞的攻击。在这种架构中，应用程序通过一个不受任何一方控制的网络进行通信。网络中可能存在能够伪造、复制、重放、篡改、破坏和延迟响应的 adversary。为了有效工作，应用程序必须能够信任通信交换。`Istio` 使用各种身份验证机制支持上述所有需求。



### 传输身份认证

在微服务架构中，应用程序容易遭受网络攻击。应用程序可以通过为其通信实现`TLS`协议来防范这些攻击。该协议旨在为两个或多个通信应用程序提供隐私和数据的完整性。但对于每个服务而言，实现`TLS`通信成本高昂且复杂。`Istio`服务网格通过支持使用`Envoy`代理进行`TLS`交换来分担这一成本。

`TLS`协议基于公钥基础设施（`PKI`）的概念运作。`PKI`表明，存在一个定义了身份的私钥。每个私钥还对应一个公钥。公钥被指定在颁发给应用程序的证书中。应用程序通过网络通信时，使用自己的私钥加密请求，并使用其他服务的公钥解密响应。为了成功运作，公钥/证书需要由受信任方（证书颁发机构）签名。`Istio`通过使用两个组件来实现`PKI`逻辑：`Citadel`和`Node-Agent`。`Citadel`扮演证书颁发机构的角色，负责颁发证书。颁发证书的过程如下：

1.  `Istio node agent`生成一个私钥和一个证书签名请求（`CSR`）。
2.  `Istio node agent`将其密钥随`CSR`一起发送给`Citadel`进行签名。
3.  `Citadel`验证与`CSR`关联的凭据，并对`CSR`进行签名以生成证书。
4.  `node agent`将从`Citadel`收到的证书和私钥一起发送给`Envoy`代理。

上述过程会定期重复进行，以实现密钥和证书的轮换。现在每个 sidecar 都拥有一个证书-密钥对，因此它们可以通过以下步骤执行`TLS`通信：

1.  客户端的`Envoy`与服务器端的`Envoy`代理启动双向`TLS`握手。
2.  在握手期间，客户端的`Envoy`代理执行安全命名检查，以验证服务器证书中呈现的服务账号是否被授权运行目标服务。
3.  客户端的`Envoy`代理和服务器端的`Envoy`代理建立双向`TLS`连接，然后`Istio`将流量从客户端的`Envoy`代理转发至服务器端的`Envoy`代理。

授权后，服务器端的`Envoy`代理通过本地`TCP`连接将流量转发至服务器服务。

如图 9-1 所示，此过程强制要求所有交互都使用`TLS`通信。为整个应用程序体系实施此过程颇具挑战性。在集群内部，`Istio`提供了一种经济高效的解决方案。在服务网格中启用`mtls`模式通常被视为最佳实践。但如果服务与部署在服务网格外部的应用程序通信，那么实施握手就会成为主要障碍。因此，`Istio`提供了一种宽容模式，允许服务同时接收明文流量和双向`TLS`流量。这极大地简化了服务网格的接入过程。

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig1_HTML.jpg](img/483921_1_En_9_Fig1_HTML.jpg)

**图 9-1** Citadel CA

`Istio`双向`TLS`身份认证是通过创建策略来配置的。该策略强制规定了应用程序所支持的交换类型。策略可以在不同级别创建。一旦创建，该策略将适用于指定级别下部署的所有服务。如果多个级别都存在策略，那么`Istio`将应用最具体的策略。

- **网格**：这是一个影响整个服务网格的全局策略。
- **命名空间**：此策略影响在特定命名空间中运行的服务。
- **服务**：此策略仅影响特定服务。

网格策略已部署在`Istio`中。该策略显示了与`Istio`安装捆绑在一起的配置。

```
$ kubectl get meshpolicies.authentication.istio.io -o yaml
apiVersion: v1
items:
- apiVersion: authentication.istio.io/v1alpha1
kind: MeshPolicy
metadata:
### 为简洁起见已删除
generation: 1
labels:
app: security
chart: security
heritage: Tiller
release: istio
name: default
spec:
peers:
- mtls:
mode: PERMISSIVE
kind: List
metadata:
resourceVersion: ""
selfLink: ""
```

我们可以看到`mtls`被设置为`PERMISSIVE`（宽容）模式。因此，我们之前能够从网格外部执行`curl`命令。现在我们可以为我们的 webapp 配置`STRICT`（严格）模式。在下面的代码中，我们将 web 服务配置为仅接受基于`mtls`的请求：

```
apiVersion: "authentication.istio.io/v1alpha1"
kind: "Policy"
metadata:
name: "strict-policy"
spec:
targets:
- name: webservice
peers:
- mtls:
mode: null
```

让我们部署该策略并从网格外部执行我们的`curl`命令。我们需要 web 服务的 IP 地址。（你可以使用`kubectl`来确定。）

```
$curl  http://10.152.183.230/
curl: (56) Recv failure: Connection reset by peer
```

在上面的`curl`命令中，我们尝试发送一个明文请求，该请求被`Envoy`代理丢弃。执行上述步骤后，我们会注意到 pod 开始失败。这是因为来自`Kubernetes`服务器的存活探测请求开始失败，并且该 pod 被标记为失败。见图 9-2。

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig2_HTML.jpg](img/483921_1_En_9_Fig2_HTML.jpg)

**图 9-2** 因 mtls 导致失败的 pod

作为第一步，我们必须修复来自`Kubernetes`服务器的请求。这可以通过在应用程序端口以外的端口上执行检查来实现。这将使这些请求绕过`Envoy`代理。或者，我们可以为这些检查配置`ProbeRewrite`。这会将检查请求发送到`Pilot-Agent`，再由`Pilot-Agent`将其发送到应用程序容器。在完成此操作之前，我们需要使用以下命令启用`ProbeRewrite`：

```
$ kubectl get cm istio-sidecar-injector -n istio-system -o yaml | sed -e "s/ rewriteAppHTTPProbe: false/ rewriteAppHTTPProbe: true/" | kubectl apply -f -
configmap/istio-sidecar-injector configured
```

之后，我们需要为我们的部署配置`rewriteAppHTTPProbers`注解。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: webapp-deployment-6.0
### 为简洁起见已删除
template:
metadata:
labels:
app: webapp
version: v6.0
annotations:
sidecar.istio.io/rewriteAppHTTPProbers: "true"
spec:
containers:
- name: webapp
### 为简洁起见已删除
```

现在 pod 应该不会再失败了。Pod 运行正常，但我们无法从网格外部执行`curl`命令。在网格中运行的服务已经设置好了密钥-证书对，因此我们可以尝试从前端 pod 中执行`curl`命令。

```
frontend-deployment-78d98b75f4-rwkbm:/# curl  http://webservice/
curl: (56) Recv failure: Connection reset by peer
```

请求仍然失败，并出现与之前相同的错误消息，因为`mtls`交换尚未发生。让我们了解下其内部机制。之前我们启用了应用程序服务器来强制使用`mtls`。现在，我们需要指示客户端执行`mtls`握手。这通过配置目标规则来完成。

```
apiVersion: "networking.istio.io/v1alpha3"
kind: "DestinationRule"
metadata:
name: "wb-rule"
namespace: "default"
spec:
host: webservice
trafficPolicy:
tls:
mode: ISTIO_MUTUAL
```

在第 4 章中，我们使用目标规则和虚拟服务来定义子集。在上述配置中，我们指示了`Envoy` sidecar 对 web 服务目标执行`mtls`握手。现在再次执行请求。我们可以看到它按预期工作了。



在之前的示例中，我们在服务级别启用了策略；或者，我们可以在网格或命名空间级别启用策略。这将使策略适用于配置范围内的所有服务。应用此类策略将要求特定的服务规则来覆盖它。

### 用户认证

`Istio`提供基于`OAuth`令牌的认证。每个请求都附带一个`OAuth`令牌。在响应请求之前，`Envoy`代理会使用配置的`OpenID`提供者验证该令牌。然后，令牌以`JSON Web Token（JWT）`格式发送。`Istio`认证按照以下步骤执行：

1.  向授权服务器发出初始请求，以交换凭据并生成令牌。生成的`JWT`与一组特定的用户角色和权限相关联。
2.  每个后续请求都必须指定该令牌，允许用户访问该令牌授权的路由、服务和资源。

`Envoy`代理验证该令牌。它还会在每个子请求上复制该令牌。请参见图 9-3。

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig3_HTML.jpg](img/483921_1_En_9_Fig3_HTML.jpg)

图 9-3 基于`JWT`的认证

`JWT`是一个开放标准（`RFC 7519`），它定义了一种紧凑且自包含的方式，以`JSON`对象的形式在各方之间安全地传输信息。由于该信息是经过数字签名的，因此可以被验证和信任。加密的令牌可用于指定与其关联的用户角色和权限。因此，它最常用于指定用户授权。

在我们继续之前，我们需要有一个`OpenID`提供者。`Istio`允许我们与许多提供者合作，例如`Auth0`、`Google Auth`等。在本章中，我们将使用`KeyCloak`（`http://KeyCloak.org`）。我们已在我们的一台工作站上部署了一个`KeyCloak`实例。请参见图 9-4。

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig4_HTML.jpg](img/483921_1_En_9_Fig4_HTML.jpg)

图 9-4 KeyCloak

现在，我们需要在`KeyCloak`中添加用户。这些用户将有权访问我们的`Kubernetes`应用程序。为此，我们首先需要在`KeyCloak`中选择/添加一个`realm`。在`KeyCloak`中，一个`realm`可以拥有由`ID`-`secret`对指定的客户端。这些客户端可以等同于生态系统中的不同应用程序。反过来，这些应用程序中的每一个都有用户。这是通过为每个客户端创建不同的用户来映射的。每个创建的用户可以有不同的属性/权限。前面的描述是对`KeyCloak`安全提供者的一个概括性介绍。`KeyCloak`的详细信息超出了本书的范围。请参考`KeyCloak`文档以了解更多信息。

以下是向`KeyCloak`添加用户的步骤。如果我们已经在`OpenID`提供者中设置了用户，则可以跳过此部分。

1.  使用管理员帐户登录到`KeyCloak`管理控制台。
2.  `Master`下拉菜单显示现有的`realm`；单击`Add Realm`并创建一个`K8s-dev` `realm`。
3.  现在选择`K8s-dev` `realm`，然后单击`Users`打开用户列表页面。
4.  打开`Add User`页面。为用户名输入一个名称，然后单击`Save`。
5.  在`User`页面上，单击`Credentials`选项卡为新的用户设置临时密码。输入一个新密码并确认。

在我们当前的示例中，我们创建了一个`K8s-dev` `realm`。该`realm`包含一个用于 Web 服务和前端应用程序的客户端`ID`。这两个客户端都有一个映射到它们的用户。此时，我们还没有为这些用户添加任何额外的权限。请参见图 9-5。

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig5_HTML.jpg](img/483921_1_En_9_Fig5_HTML.jpg)

图 9-5 KeyCloak 配置

执行完前面配置后，我们将获得`OpenID`端点的详细信息。这些端点用于执行用户认证和令牌验证。以下是我们将使用的一些重要端点：

```
issuer             "http://172.18.0.1:8181/auth/realms/k8s-dev"
authorization_endpoint     "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/openid-connect/auth"
token_endpoint      "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/openid-connect/token"
jwks_uri     "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/openid-connect/certs"
```

现在，我们将使用先前提供的端点配置`Istio`用户认证。我们将创建一个策略，如上一节所示。

```
apiVersion: "authentication.istio.io/v1alpha1"
kind: "Policy"
metadata:
  name: "user-auth"
spec:
  targets:
  - name: webservice
  origins:
  - jwt:
      issuer: http://172.18.0.1:8181/auth/realms/k8s-dev
      jwksUri: http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/openid-connect/certs
  trigger_rules:
  - excluded_paths:
    - exact: /health
  principalBinding: USE_ORIGIN
```

在之前的配置中，我们完成了以下操作：

1.  我们配置了`JWT`设置，使其指向我们的`K8s-dev` `realm`。
2.  现在，我们的代理中可能存在两个安全主体。一个来自`mtls`配置，另一个来自用户身份令牌。在这种情况下，我们从用户令牌配置绑定主体。
3.  我们从认证中排除了`/health` URL，因为`Kubernetes`使用它进行存活检查。如果我们阻止此路径，那么 Pod 将开始失败，就像我们启用`mtls`时所看到的那样。

`JWT`令牌认证可以针对特定路径启用或禁用。此外，我们可以添加多个`JWT`块来处理不同的路径。如果对某个请求路径禁用了所有`JWT`，那么认证也会通过，好像没有定义任何认证一样。现在，让我们通过执行以下`curl`命令来测试我们的配置：

```
$curl  -v http://10.152.183.230/
< HTTP/1.1 401 Unauthorized
< content-length: 29
< content-type: text/plain
< date: Thu, 05 Sep 2019 08:50:03 GMT
< server: istio-envoy
< x-envoy-decorator-operation: webservice.default.svc.cluster.local:80/*
<
Origin authentication failed.
```

该服务返回了`401`错误代码。要使其正常工作，我们需要向请求添加一个`JWT`。让我们先通过发送一个`OAuth`请求来生成一个。我们将使用`Postman`生成，但你也可以使用任何其他合适的方法。目标是获得一个可以传递在`authorization`头中的`JWT`值。

我们可以按照以下方式使用`Postman`：

![../images/483921_1_En_9_Chapter/483921_1_En_9_Fig6_HTML.jpg](img/483921_1_En_9_Fig6_HTML.jpg)

图 9-6 JWT 令牌

1.  在`Postman`中选择`Authorization`选项卡，并将类型设置为`OAuth 2.0`。
2.  单击`Get New Access Token`。这将打开一个新表单，我们需要在其中填写来自`OpenID`配置的值。
3.  填写正确的值后，单击`Request Token`。请参见图 9-6。

然后它会要求输入登录凭据。成功登录后，它会发回一个令牌。我们需要复制该值并将其发送到认证头中。



```
$curl --header "Authorization: Bearer $TOKEN" -v http://10.152.183.230/
> GET / HTTP/1.1
> Host: 10.152.183.230
> User-Agent: curl/7.58.0
> Accept: */*
> Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJpejZyRi1RQUw4STVlNFRDcVdaSE9SLWpLN1A2UjVEUnR2d2ZsZk5MSnZVIn0.eyJqdGkiOiI4NzYyOGQ4Ni04MTg3LTQ1ZGEtOWRiMi1iZGIyNThkYzk5MGMiLCJleHAiOjE1Njc2MTkyMDcsIm5iZiI6MCwiaWF0IjoxNTY3NjE4OTA3LCJpc3MiOiJodHRwOi8vMTcyLjE4LjAuMTo4MTgxL2F1dGgvcmVhbG1zL2s4cy1kZXYiLCJhdWQiOiJhY2NvdW50Iiwic3ViIjoiNmY3MTNlMDMtOWYyNC00MmMyLTgzMDktZWI2ZGY0NmZiNzU1IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoid2Vic2VydmljZS11c2VyIiwiYXV0aF90aW1lIjoxNTY3NjE4MDQyLCJzZXNzaW9uX3N0YXRlIjoiYzNhOTk1NWMtYTA5YS00NGFlLWE3NzEtMzM3OTE0OTRjZTg1IiwiYWNyIjoiMCIsImFsbG93ZWQtb3JpZ2lucyI6WyIqIl0sInJlYWxtX2FjY2VzcyI6eyJyb2xlcyI6WyJvZmZsaW5lX2FjY2VzcyIsInVtYV9hdXRob3JpemF0aW9uIl19LCJyZXNvdXJjZV9hY2Nlc3MiOnsid2Vic2VydmljZS11c2VyIjp7InJvbGVzIjpbInVzZXIiXX0sImFjY291bnQiOnsicm9sZXMiOlsibWFuYWdlLWFjY291bnQiLCJtYW5hZ2UtYWNjb3VudC1saW5rcyIsInZpZXctcHJvZmlsZSJdfX0sInNjb3BlIjoib3BlbmlkIHByb2ZpbGUgZW1haWwiLCJlbWFpbF92ZXJpZmllZCI6ZmFsc2UsInByZWZlcnJlZF91c2VybmFtZSI6InJhaHVsIiwiZW1haWwiOiJyYWh1bEBrOHMuY29tIn0.aHrwRFT2jG0FFBEhNA-bbaY-NxGIGGDBqn9XxqvHUJLIagnjhkTZGioH44kog_A_LT9IeGj2bMeOBeb0NQn4K1a-c66EpQa4bwt9kcsFfcSKb1Z1dtOhp8tg7jjST93220dq9h9SqHdrMbhJ_eL0rdOKs5VE8DiOOONaP1OkQj4B5Ya58VMuIEAeajgOsSivRRKZlseXp-kr2rPlS2fbPmGFPCfxZl_OEygGaiKWPyQ79DvI_ecEDKxUmg4iLtp86ieVWcu6H_X6ETHmdk9QInWTXI4ORHygd9loY0BoDFtVG9K3STPv9Cn6eDwn6jHCuyyEJ9V0k-2OXqqopF-ggA
>
< HTTP/1.1 200 OK
< content-type: text/html; charset=utf-8
< content-length: 62
< server: istio-envoy
< date: Wed, 04 Sep 2019 17:44:50 GMT
< x-envoy-upstream-service-time: 3
< x-envoy-decorator-operation: webservice.default.svc.cluster.local:80/*
<
* Connection #0 to host 10.152.183.230 left intact
[6.0]Welcome user! current time is 2019-09-05 17:44:50.140684
```

## 授权

在上一节中，我们完成了身份验证。这意味着我们已经确定了用户的身份。但并非所有用户都被允许访问应用程序的所有部分。仅控制对允许部分的访问权限的过程被称为*授权*。通常使用基于角色的访问控制（RBAC）来将用户限制在与其相关的功能上。绝不允许用户执行超出其权限范围的操作。Istio 在 Envoy 代理中运行一个 RBAC 引擎。代理从 Pilot 获取适用的 RBAC 策略。它将请求中的 JWT 与已配置的授权策略进行比较。根据比较结果，它将允许或拒绝该请求。

默认情况下，Istio 会禁用基于角色的访问控制。第一步，我们需要为 Istio 启用 RBAC。这可以通过应用以下配置来完成：

```
apiVersion: "rbac.istio.io/v1alpha1"
kind: ClusterRbacConfig
metadata:
  name: default
spec:
  mode: 'ON_WITH_INCLUSION'
  inclusion:
    namespaces: ["default"]
```

此前的配置为 "default" 命名空间启用了 RBAC 控制。需要注意的是，`ClusterRbacConfig` 是一个单例的集群范围对象，名称为 `default`。模式还有其他值可用于微调 RBAC：

*   **OFF**：禁用 Istio 授权。
*   **ON**：为网格中所有服务启用 Istio 授权。
*   **ON_WITH_INCLUSION**：仅为`inclusion`字段中指定的服务和命名空间启用 Istio 授权。
*   **ON_WITH_EXCLUSION**：为网格中所有服务（除了`exclusion`字段中指定的服务和命名空间）启用 Istio 授权。

我们可以尝试使用 `curl` 命令访问该服务，但会失败，并返回 403 响应。

```
$ curl --header "Authorization: Bearer $TOKEN" -v http://10.152.183.230/
< HTTP/1.1 403 Forbidden
< content-length: 19
< content-type: text/plain
RBAC: access denied
```

一旦启用了 RBAC，我们就需要定义角色/权限。可以在服务级别定义权限。还可以针对路径、HTTP 方法和请求头进行微调。这些权限通过 `ServiceRole` 配置来定义。

```
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRole
metadata:
  name: http-viewer
spec:
  rules:
  - services: ["webservice"]
    methods: ["GET"]
```

此前的配置定义了一个用于访问 `webservice` 的 `http-viewer` 角色。定义的角色需要分配给用户。可以为单个用户或通过其令牌属性标识的用户进行分配。或者，也可以将其保留为匿名访问。在应用程序中，我们可能希望允许 GET 请求，以便用户可以查看数据。但是 POST 请求需要基于角色的授权。因此，让我们再定义一个用于执行更新的角色。

```
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRole
metadata:
  name: http-update-webservice
spec:
  rules:
  - services: ["webservice"]
    methods: ["POST"]
```

我们为 POST 方法添加了更新角色，但也可以通过 URL 路径进行限制。现在，我们需要将 `http-viewer` 权限分配给所有人，而只将 `http-update-webservice` 分配给经过身份验证的用户。这可以通过配置 `ServiceRoleBinding` 来完成。

```
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRoleBinding
metadata:
  name: bind-http-viewer
spec:
  subjects:
  - user:  "*"
  roleRef:
    kind: ServiceRole
    name: "http-viewer"
```

此前的绑定将 `http-viewer` 角色分配给所有用户。或者，我们可以验证用户主体并为其分配相应的角色。这在以下配置中完成：

```
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRoleBinding
metadata:
  name: bind-http-update
spec:
  subjects:
  - properties:
      request.auth.claims[scope]: "webservice"
  roleRef:
    kind: ServiceRole
    name: "http-update-webservice"
```

此前的绑定将 `http-update-webservice` 角色分配给具有 `webservice` 范围的 `jwt` 的请求。`request.auth.claims` 用于读取 JWT 的不同部分。应用之前的 `ServiceRole` 和 `ServiceRoleBinding` 配置。现在我们可以尝试 `curl` 命令。它应该会按预期工作。



## 规则

在上一节中，我们实施了身份认证和授权的策略。但策略也可用于实施应用规则。这对运维团队非常有用，他们可以创建规则来管理资源利用率或控制应用白名单/黑名单等。需要注意的是，这些需求基于运行时行为，因此种类繁多。使用规则引擎而非开发自定义代码来实现这些不断变化的需求是个好主意。Istio 支持使用 Mixer 组件进行规则验证。之前我们配置 Mixer 组件与 Jaeger 等第三方扩展协同工作。Mixer 由三部分组成。

- `Handler`：定义适配器配置
- `Instance`：定义需要为请求捕获的属性
- `Rule`：将 handler 与能够发送所需数据的 instances 关联起来

Envoy 代理将请求发送到 Istio Pilot。Pilot 调用 Mixer，Mixer 根据 instance 配置中定义的规则捕获数据，并将其发送给 handler。之前，handler 在外部系统中捕获数据。或者，handler 可以对收到的请求执行布尔检查。Envoy 代理可以根据检查结果允许或拒绝请求。与大多数其他功能类似，Istio 提供了一个 `disablePolicyChecks` 标志来切换规则检查。让我们先使用以下命令启用它：

```
$ kubectl get cm istio -n istio-system -o yaml | sed -e "s/ disablePolicyChecks: true/ disablePolicyChecks: false/" | kubectl apply -f -
configmap/istio configured
```

在下面的示例中，我们将配置一个白名单规则。基本上，我们希望只允许从前端服务访问 webapp。任何其他来源都不应被允许。为此，我们需要使用 `listentry` 模板配置一个 `listchecker` handler。

```
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
name: whitelist
spec:
compiledAdapter: listchecker
params:
overrides: ["frontend"]
blacklist: true

apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
name: appsource
spec:
compiledTemplate: listentry
params:
value: source.labels["app"]

apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
name: checksrc
spec:
match: destination.labels["app"] == "webapp"
actions:
- handler: whitelist
instances: [ appsource ]
```

现在我们可以执行 `curl` 命令，该命令将失败并显示以下错误：

```
$curl -v  http://10.152.183.230/
> GET / HTTP/1.1
> Host: 10.152.183.146
> User-Agent: curl/7.58.0
> Accept: */*
>
* Empty reply from server
* Connection #0 to host 10.152.183.
curl: (52) Empty reply from server
```

但是，如果我们尝试对前端服务执行 `curl`，将会得到预期的响应。在前面的代码中，我们实现了白名单，并且可以通过更改 handler 的 `blacklist` 属性将其切换为黑名单。到目前为止，我们操作的是应用白名单。Istio 捆绑了一些 handler，可用于执行多种检查，例如配额管理、简单拒绝等。

### 总结

在本章中，我们探讨了 Istio 的安全特性。我们了解了 Istio 提供的两种身份认证。传输认证是通过对所有服务通信使用双向 TLS 模式实现的。这要求服务器和客户端必须拥有私钥和证书对。Istio 实现了 PKI 逻辑，简化了服务网格中的 `mtls` 握手。Istio 支持 `PERMISSIVE` 模式以提供明文交互。这简化了与服务网格外部部署的服务的交互。Istio 使用基于 JWT 格式的 OAuth 令牌提供用户认证。接下来，我们讨论了使用 Istio RBAC 进行授权。RBAC 可用于为服务、路径、HTTP 方法和请求属性构建细粒度权限。最后，我们讨论了 Istio 规则引擎，它可用于实施诸如黑名单、请求配额等检查。

