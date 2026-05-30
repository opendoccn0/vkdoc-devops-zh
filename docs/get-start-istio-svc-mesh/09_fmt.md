# 九、策略和规则

在微服务架构中，应用安全性是一个挑战。开发人员用各种语言构建业务流程微服务。所有这些应用都必须通过适当的身份验证和授权来保护。大多数企业都有一种进行身份验证和授权的方式。在本章中，我们将讨论 Istio 中提供的安全特性。之前我们看到每个 Istio 特性都是由 Envoy 代理驱动的。安全也不例外。Istio 使用 Envoy 代理提供安全特性。因此，它从业务服务中卸载了身份验证和授权逻辑。

## 证明

*认证*是为收到的请求建立用户身份的过程。但是在分布式体系结构中，单个用户请求跨越不同应用的多个子请求。验证用户身份的原始请求更容易，但是每个子请求还必须建立用户的身份。这通常是通过使用基于令牌的身份验证来实现的，比如 SSO、OAuth 等等。此外，分布式体系结构容易出现网络漏洞。在这样的体系结构中，应用通过一个它们都无法控制的网络进行通信。网络可能有能够伪造、复制、重放、更改、破坏和延迟响应的对手。为了有效地工作，应用必须能够信任通信交换。Istio 使用各种身份验证机制支持前面的所有需求。

### 传输认证

在微服务中，架构应用容易受到网络攻击。应用可以通过为它们的通信实现 TLS 协议来防范这些攻击。该协议旨在提供两个或多个通信应用之间的隐私和数据完整性。但是对于每个服务来说，实现 TLS 通信是昂贵且复杂的。Istio 服务网格通过使用特使代理支持 TLS 交换来减轻这一成本。

TLS 协议基于公钥基础设施(PKI)的概念。PKI 声明有一个定义身份的私钥。每个私钥也有一个公钥。公钥在颁发给应用的证书中指定。应用通过网络进行通信，使用它们的私钥加密请求，使用其他服务的公钥解密响应。为了成功工作，公钥/证书需要由可信方(证书颁发机构)签名。Istio 通过使用两个组件来实现 PKI 逻辑:Citadel 和 Node-Agent。Citadel 扮演证书权威的角色。它负责颁发证书。颁发证书的过程如下:

1.  Istio 节点代理生成一个私钥和一个证书签名请求(CSR)。

2.  Istio 节点代理将 CSR 及其密钥发送到 Citadel 进行签名。

3.  Citadel 验证与 CSR 相关联的凭证，并对 CSR 进行签名以生成证书。

4.  节点代理将从 Citadel 收到的证书和私钥发送给特使代理。

对于密钥和证书轮换，以周期性的间隔重复前面的过程。现在，每个边车都有一个证书-密钥对，因此它们可以使用以下步骤执行 TLS 通信:

1.  客户端特使开始与服务器端特使代理的相互 TLS 握手。

2.  在握手期间，客户端特使代理进行安全命名检查，以验证服务器证书中提供的服务帐户是否被授权运行目标服务。

3.  客户端特使代理和服务器端特使代理建立相互的 TLS 连接，并且 Istio 将流量从客户端特使代理转发到服务器端特使代理。

授权后，服务器端特使代理通过本地 TCP 连接将流量转发到服务器服务。

如图 9-1 所示，该流程要求所有交互都要进行 TLS 通信。为整个应用资产实现这个过程是一个挑战。在集群内部，Istio 提供了一个经济高效的解决方案。在服务网格中启用`mtls`模式通常被视为最佳实践。但是如果服务与部署在服务网格之外的应用进行通信，那么实现握手就会成为一个主要的障碍。因此，Istio 提供了一种许可模式，允许服务同时接受纯文本流量和双向 TLS 流量。这极大地简化了服务网格的启动过程。

![img/483921_1_En_9_Fig1_HTML.jpg](img/483921_1_En_9_Fig1_HTML.jpg)

图 9-1

加州城堡

Istio mutual TLS 身份验证是通过创建策略来配置的。该策略强制应用支持的交换类型。可以在不同的级别创建策略。创建后，该策略适用于指定级别下部署的所有服务。如果有多个级别的策略，则 Istio 会应用最具体的策略。

*   **Mesh** :这是一个影响整个服务网格的全局策略。

*   **名称空间**:该策略影响在特定名称空间中运行的服务。

*   **服务**:这个策略只影响一个特定的服务。

Istio 中已经部署了网格策略。该策略显示了与 Istio 安装捆绑在一起的配置。

```
$ kubectl get meshpolicies.authentication.istio.io -o yaml
apiVersion: v1
items:
- apiVersion: authentication.istio.io/v1alpha1
  kind: MeshPolicy
  metadata:
    ## REMOVED for BREVITY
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

我们可以看到`mtls`被设置为`PERMISSIVE`模式。因此，我们已经能够从网格外部执行`curl`命令。我们现在可以为我们的 webapp 配置`STRICT`模式。在下面的代码中，我们将 web 服务配置为只接受基于`mtls`的请求:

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

让我们从网格外部部署策略并执行我们的`curl`命令。我们需要 web 服务的 IP。(你可以用`kubectl`来确定这一点。)

```
$curl  http://10.152.183.230/
curl: (56) Recv failure: Connection reset by peer
```

在前面的`curl`命令中，我们正在尝试一个纯文本请求，该请求被特使代理丢弃。完成前面的步骤后，我们会注意到 pod 开始出现故障。这是因为来自 Kubernetes 服务器的活性探测请求开始失败，并且 pod 被标记为失败。见图 9-2 。

![img/483921_1_En_9_Fig2_HTML.jpg](img/483921_1_En_9_Fig2_HTML.jpg)

图 9-2

由于 mtls 导致 pod 故障

作为第一步，我们必须修复来自 Kubernetes 服务器的请求。这可以通过检查应用端口以外的端口来实现。这将绕过特使代理。或者，我们可以为检查配置`ProbeRewrite`。这将把检查请求发送到`Pilot-Agent`，?? 将把它们发送到应用容器。在我们完成这个之前，我们需要使用下面的命令启用`ProbeRewrite`:

```
$ kubectl get cm istio-sidecar-injector -n istio-system -o yaml | sed -e "s/ rewriteAppHTTPProbe: false/ rewriteAppHTTPProbe: true/" | kubectl apply -f -
configmap/istio-sidecar-injector configured
```

之后，我们需要为我们的部署配置`rewriteAppHTTPProbers`注释。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment-6.0
  ## REMOVED for BREVITY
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
        ## REMOVED for BREVITY
```

现在 Pods 应该不会再出故障了。pod 运行良好，但是我们不能从网格外部运行`curl`命令。网格中运行的服务已经建立了密钥-证书对，所以我们可以从我们的前端 pod 尝试一个`curl`命令。

```
frontend-deployment-78d98b75f4-rwkbm:/# curl  http://webservice/
curl: (56) Recv failure: Connection reset by peer
```

请求仍然失败，并显示相同的错误消息，因为没有发生`mtls`交换。让我们了解一下引擎盖下发生了什么。以前，我们让应用服务器执行`mtls`。现在，我们需要指导客户执行`mtls`握手。这是通过配置目标规则来完成的。

```yaml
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

在第四章中，我们使用虚拟服务的目的地规则来定义子集。这里，在前面的配置中，我们已经指示 Envoy sidecar 为 web 服务目的地执行一次`mtls`握手。现在再次执行请求。我们可以看到它像预期的那样工作。

在前面的示例中，我们已经在服务级别启用了策略；或者，我们可以在网格或名称空间级别启用策略。这将使它适用于在配置的作用域下运行的所有服务。应用这样的策略需要特定的服务规则来覆盖它。

### 用户认证

Istio 提供基于 OAuth 令牌的身份验证。每个请求都伴随着一个 OAuth 令牌。在响应请求之前，特使代理用配置的 OpenID 提供者验证令牌。然后，令牌以 JSON Web 令牌(JWT)格式发送。Istio 认证按照以下步骤执行:

1.  向授权服务器发出初始请求，以交换凭证并生成令牌。生成的 JWT 与一组特定的用户角色和权限相关联。

2.  每个后续请求必须指定令牌，允许用户访问该令牌允许的授权路由、服务和资源。

特使代理验证令牌。它还在每个子请求上复制令牌。见图 9-3 。

![img/483921_1_En_9_Fig3_HTML.jpg](img/483921_1_En_9_Fig3_HTML.jpg)

图 9-3

基于 JWT 的认证

JWT 是一个开放标准(RFC 7519 ),它定义了一种紧凑且独立的方式，以 JSON 对象的形式在各方之间安全地传输信息。该信息经过数字签名，可以被验证和信任。加密的令牌可用于指定与其相关联的用户角色和权限。因此，它最常用于指定用户授权。

在我们继续之前，我们需要一个 OpenID 提供者。Istio 允许我们与许多提供商合作，如 Auth0、Google Auth 等等。在这一章中，我们将使用 KeyCloak ( [`http://KeyCloak.org`](http://keycloak.org) )。我们在一个工作站上部署了一个 KeyCloak 实例。见图 9-4 。

![img/483921_1_En_9_Fig4_HTML.jpg](img/483921_1_En_9_Fig4_HTML.jpg)

图 9-4

凯克洛克

现在，我们需要在 KeyCloak 中添加用户。这些用户将可以访问我们的 Kubernetes 应用。为此，我们需要首先在 KeyCloak 中选择/添加一个领域。在 KeyCloak 中，一个领域可以拥有由 ID-secret 对指定的客户端。客户端可以等同于生态系统中的不同应用。反过来，这些应用都有用户。这是通过为每个客户端创建不同的用户来映射的。每个创建的用户可以有不同的属性/权限。前面的描述是对 KeyCloak 安全提供者的 50，000 英尺的看法。KeyCloak 的细节超出了本书的范围。请参考 KeyCloak 文档以了解更多信息。

以下是将用户添加到 KeyCloak 的步骤。如果我们已经在 OpenID 提供程序中设置了用户，我们可以跳过这一部分。

1.  使用管理员帐户登录到 KeyCloak 管理控制台。

2.  主下拉菜单显示现有领域；单击添加领域并创建一个 K8s-dev 领域。

3.  现在选择 K9s-dev 领域并单击 Users 打开用户列表页面。

4.  打开“添加用户”页面。输入用户名，然后单击保存。

5.  在“用户”页面上，单击“凭据”选项卡为新用户设置临时密码。键入新密码并确认。

在我们当前的例子中，我们创建了一个 K8s-dev 领域。该领域包含 web 服务和前端应用的客户端 ID。这两个客户端都有一个用户映射到它。此时，我们还没有为这些用户添加任何额外的权限。参见图 9-5 。

![img/483921_1_En_9_Fig5_HTML.jpg](img/483921_1_En_9_Fig5_HTML.jpg)

图 9-5

键盘锁配置

在执行了前面的配置之后，我们将获得 OpenID 端点的详细信息。这些端点用于执行用户身份验证和令牌验证。以下是我们将使用的几个重要端点:

```
issuer             "http://172.18.0.1:8181/auth/realms/k8s-dev"
authorization_endpoint     "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/OpenID  -connect/auth"
token_endpoint      "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/OpenID  -connect/token"
jwks_uri     "http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/OpenID  -connect/certs"
```

现在，我们将使用之前提供的端点来配置 Istio 用户身份验证。我们将创建一个策略，如前一部分所示。

```yaml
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
      jwksUri: http://172.18.0.1:8181/auth/realms/k8s-dev/protocol/OpenID  -connect/certs
      trigger_rules:
      - excluded_paths:
        - exact: /health
  principalBinding: USE_ORIGIN
```

在之前的配置中，我们完成了以下工作:

1.  我们将 JWT 设置配置为指向我们的 k8s-dev 领域。

2.  现在，在我们的代理中可能有两个安全主体。一个来自`mtls`配置，另一个来自用户身份令牌。在这种情况下，我们从用户令牌配置绑定主体。

3.  我们已经从身份验证中排除了`/heath` URL，因为它被 Kubernetes 用于活性检查。如果我们阻塞这条路径，那么 pod 将开始失效，就像我们启用`mtls`时看到的那样。

可以为特定路径启用或禁用 JWT 令牌身份验证。此外，我们可以添加多个 JWT 块来处理不同的路径。如果对请求路径禁用了所有 jwt，则身份验证也会通过，就像没有定义任何 jwt 一样。现在让我们通过执行这些`curl`命令来测试我们的配置:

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

该服务返回 401 错误代码。为了让它工作，我们需要在请求中添加一个 JWT。让我们首先通过发送 OAuth 请求来生成一个。我们将使用 Postman 生成它，但是您也可以使用任何其他合适的方法。目的是获得一个可以在授权头中传递的 JWT 值。

我们可以按以下方式使用 Postman:

![img/483921_1_En_9_Fig6_HTML.jpg](img/483921_1_En_9_Fig6_HTML.jpg)

图 9-6

JWT 令牌

1.  在 Postman 中选择 Authorization 选项卡，并将类型设置为 OAuth 2.0。

2.  单击获取新的访问令牌。这将打开一个新的表单，我们需要在其中填写来自 OpenID 配置的值。

3.  定位正确的值后，单击请求令牌。参见图 9-6 。

然后它会询问登录凭证。成功登录后，它会发回一个令牌。我们需要复制该值，并在身份验证头中发送它。

## 批准

在上一节中，我们完成了身份验证。这意味着我们已经确定了用户的身份。但是不允许所有用户访问应用的所有部分。控制对仅允许部分的访问的过程被称为*授权*。基于角色的访问控制(RBAC)通常用于限制用户使用适用于他们的功能。不得允许用户在其领域之外执行操作。Istio 在特使代理中运行 RBAC 引擎。代理从 Pilot 获取适用的 RBAC 策略。它将请求中的 JWT 与配置的授权策略进行比较。因此，它要么允许，要么拒绝请求。

默认情况下，Istio 禁用基于角色的访问控制。作为第一步，我们需要让 RBAC 支持 Istio。这可以通过应用以下配置来实现:

```yaml
apiVersion: "rbac.istio.io/v1alpha1"
kind: ClusterRbacConfig
metadata:
  name: default
spec:
  mode: 'ON_WITH_INCLUSION'
  inclusion:
    namespaces: ["default"]
```

前面的配置为“默认”命名空间启用了 RBAC 控制。值得注意的是，`ClusterRbacConfig`是一个单独的集群范围的对象，名为`default`。该模式还有其他值可用于微调 RBAC:

*   **关** : Istio 授权被禁用。

*   **ON**:mesh 中的所有服务都启用 Istio 授权。

*   **ON_WITH_INCLUSION** : Istio 授权仅对 INCLUSION 字段中指定的服务和名称空间启用。

*   **ON_WITH_EXCLUSION** :除了在 EXCLUSION 字段中指定的服务和名称空间之外，为网格中的所有服务启用 Istio 授权。

我们可以尝试使用`curl`命令来访问服务，但是它会以 403 响应失败。

```bash
$ curl --header "Authorization: Bearer $TOKEN" -v http://10.152.183.230/
< HTTP/1.1 403 Forbidden
< content-length: 19
< content-type: text/plain
RBAC: access denied
```

启用 RBAC 后，我们需要定义角色/权限。权限可以在服务级别定义。它们还可以针对路径、HTTP 方法和请求头进行微调。这些权限是使用`ServiceRole`配置定义的。

```yaml
---
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRole
metadata:
  name: http-viewer
spec:
  rules:
  - services: ["webservice"]
    methods: ["GET"]
```

之前的配置定义了一个用于访问`webservice`的`http-viewer`角色。需要将定义的角色分配给用户。可以为用户或通过其令牌的属性识别的用户进行分配。或者，也可以保持匿名访问。在应用中，我们可能希望允许 GET 请求，以便用户可以查看数据。但是 POST 请求需要基于角色的授权。因此，让我们为执行更新再定义一个角色。

```yaml
---
apiVersion: "rbac.istio.io/v1alpha1"
kind: ServiceRole
metadata:
  name: http-update-webservice
spec:
  rules:
  - services: ["webservice"]
    methods: ["POST"]
```

我们已经为 POST 方法添加了更新角色，但是可以使用 URL 路径对其进行限制。现在我们需要将`http-viewer`权限分配给每个人，并且只将`http-update-webservice`分配给经过身份验证的用户。这是通过配置`ServiceRoleBinding`完成的。

```yaml
---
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

前面的绑定将`http-viewer`角色分配给所有用户。或者，我们可以验证用户主体，并为其分配相应的角色。这是通过以下配置实现的:

```
---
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

前面的绑定将`http-update-webservice`角色分配给具有`jwt`和`webservice`范围的请求。`request.auth.claims`用于读取 JWT 的不同部分。应用先前的`ServiceRole`和`ServiceRoleBinding`配置。现在我们可以试试`curl`命令。它应该像预期的那样工作。

## 规则

在上一节中，我们实施了身份验证和授权策略。但是策略也可以用于实施应用规则。这对运营团队非常有用，他们可以创建规则来管理资源利用或控制应用黑名单/白名单，等等。值得注意的是，这些需求是基于运行时行为的，因此非常多样化。使用规则引擎而不是开发定制代码来实现这些不断变化的需求是一个好主意。Istio 支持使用混合器组件进行规则验证。以前，我们配置了 Mixer 组件来与 Jagger 等第三方扩展一起工作。混合器由三部分组成。

*   **处理器**:定义适配器配置

*   **实例**:定义请求需要捕获的属性

*   **规则**:将一个处理程序与能够发送所需数据的实例相关联

特使代理向 Istio Pilot 发送请求。Pilot 调用 Mixer，Mixer 捕获实例配置中定义的数据，并将其发送给处理程序。以前，处理程序在外部系统中捕获数据。或者，处理程序可以对接收到的请求执行布尔检查。特使代理可以基于检查响应来允许或拒绝请求。像大多数其他特性一样，Istio 提供了一个`disablePolicyChecks`标志来切换规则检查。让我们首先使用以下命令来启用它:

```
$ kubectl get cm istio -n istio-system -o yaml | sed -e "s/ disablePolicyChecks: true/ disablePolicyChecks: false/" | kubectl apply -f -
configmap/istio configured
```

在以下示例中，我们将配置一个白名单规则。基本上，我们希望只允许从我们的前端服务访问 webapp。不应允许任何其他来源。为此，我们需要用一个`listentry`模板配置一个`listchecker`处理程序。

```
---
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
  name: whitelist
spec:
  compiledAdapter: listchecker
  params:
    overrides: ["frontend"]
    blacklist: true
---
apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
  name: appsource
spec:
  compiledTemplate: listentry
  params:
    value: source.labels["app"]
---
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

我们现在可以执行我们的`curl`命令，该命令将失败，并出现以下错误:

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

但是如果我们尝试对我们的前端服务做一个`curl`，我们将得到预期的响应。在前面的代码中，我们实现了白名单，通过更改处理程序的`blacklist`属性，可以将它切换到黑名单。到目前为止，我们已经使用了应用白名单。Istio 捆绑了几个处理程序，可用于执行各种检查，如配额管理、简单拒绝等。

## 摘要

在本章中，我们使用了 Istio 的安全特性。我们研究了 Istio 提供的两种身份验证。所有服务通信都使用相互 TLS 模式来实现传输身份验证。这使得服务器和客户端必须拥有私钥和证书对。Istio 实现了 PKI 逻辑，简化了服务网格中的`mtls`握手。Istio 支持一种`PERMISSIVE`模式来提供纯文本交互。这简化了与部署在服务网格之外的服务的交互。Istio 使用 JWT 格式的基于 OAuth 的令牌提供用户身份验证。接下来，我们讨论了使用 Istio RBAC 的授权。RBAC 可用于为服务、路径、HTTP 方法和请求属性构建细粒度的权限。最后，我们讨论了 Istio 规则引擎，它可用于执行检查，如黑名单、请求配额等。
```