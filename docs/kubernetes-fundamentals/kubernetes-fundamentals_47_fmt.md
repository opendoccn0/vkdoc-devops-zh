# Kubernetes 中的身份认证是如何工作的？

与任何计算系统类似，Kubernetes 中的访问控制始于身份认证过程。传入的请求首先会被认证，以检查发出请求的用户是否为有效用户。在 Kubernetes 中，有两种类型的用户：普通用户和服务账号用户。服务账号由 Kubernetes 管理，而普通用户则与任何其他用户类似。

对于普通用户，用户（即传入的请求）可以提供一个由 Kubernetes 集群的证书颁发机构（CA）签名的数字证书。一旦传入的请求提供了该证书，就会发生两件事。

- 检查该证书是否由集群的 CA 或根 CA 签名。如果它是由其中任何一个签名的，那么请求就会被成功认证。

- 证书的通用名称字段的值将被用作用户名，并且该值将成为该请求的用户/用户名。

对于服务账号，传入的请求会使用存储为 `Secrets` 的服务账号凭证进行身份认证。一旦你创建了一个有效的服务账号，你就可以在集群内部和外部的对象中使用该服务账号进行身份认证。如果你没有显式创建服务账号，那么当你创建集群时，Kubernetes 会创建一个 `default` 服务账号。

普通用户和服务账号之间的关键区别在于，普通用户账号并非由 Kubernetes 系统创建和维护，而服务账号则由 Kubernetes 系统创建和维护。

## 如果请求认证失败会发生什么？

如果请求认证失败，会立即返回一个 `HTTP 401 Unauthorized` 响应。

## 当创建 Pod 但未指定服务账号时会发生什么？

当你创建一个 Pod 但未显式指定服务账号时，Kubernetes 会将 `default` 服务账号附加到该 Pod，然后身份认证将基于该 `default` 服务账号。

你可以使用 `kubectl get pod <<<<POD_NAME>>>> -o yaml` 命令检查 `spec.serviceAccount` 字段，以验证 `default` 服务账号是否已附加到 Pod，如图 5-33 所示。

![一个包含 7 行日志片段的截图。它包括安全上下文、安全合规配置文件类型、服务账号、服务账号名称、终止宽限期秒数以及容忍度的功能。](img/606829_1_En_5_Fig33_HTML.jpg)

**图 5-33** – 描述与 Pod 关联的服务账号的命令日志

## 如何创建和使用服务账号进行身份认证？

你可以使用以下命令创建服务账号，并验证服务账号是否创建成功，如图 5-34 所示：

![一个包含几行日志片段的截图。它包括 h agrawal 7777 at cloudshell、kubec t l get service accounts、kubec t l create service account h a service account 1、以及返回 service account slash h a service account 1 created 的 kubec t l get service accounts 的功能。](img/606829_1_En_5_Fig34_HTML.jpg)

**图 5-34** – 描述成功创建服务账号的执行日志

- `kubectl create serviceaccount ha-service-account-1`

- `kubectl get serviceaccounts`

创建服务账号后，要使用它，你需要使用 `kubectl create token ha-service-account-1` 命令创建一个 JSON Web 令牌（JWT）令牌，如图 5-35 所示。

![一个包含几行代码片段的截图。它包括 h agrawal 7777 at cloudshell 和返回一长串字母数字代码的 kubec t l create token h a service account 1 的功能。](img/606829_1_En_5_Fig35_HTML.jpg)

**图 5-35** – 描述成功生成 JWT 的执行日志

将会生成一个长的 JWT 令牌，如图 5-35 所示，你可以将该令牌作为持有者令牌（Bearer Token）放入你的 HTTP 请求头中。以下是一个包含持有者令牌的 HTTP 头示例。请注意，持有者令牌并非 Kubernetes 的概念；它是 HTTP 协议提供的身份认证机制之一。

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjRLcDU3Ymxqb...
```

由于服务账号是另一种 Kubernetes 对象，除了 `kubectl create serviceaccount` 命令之外，你还可以使用其模板/规范文件来创建服务账号。列表 5-13 展示了一个创建服务账号的规范。

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ha-service-account-2
```

**列表 5-13** – 一个服务账号对象

你可以将列表 5-13 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建后，你可以使用 `kubectl get serviceaccounts` 命令检查服务账号是否成功创建，如图 5-36 所示。

![一个包含 6 行日志片段的截图。它包括 h agrawal 7777 at cloudshell 和返回 3 个账号的名称、密钥和年龄的 kubec t l get service accounts 的功能。](img/606829_1_En_5_Fig36_HTML.jpg)

**图 5-36** – 描述成功创建服务账号的执行日志

## 有哪些身份认证机制？

在 Kubernetes 中，你可以使用三种主要机制来对传入请求进行身份认证。

- 数字证书

- 持有者令牌

- 认证代理

你可以在集群中配置其中一种或所有身份认证机制，在这种情况下，每种机制都会认证请求，如果其中任何一个通过了认证，则该请求被视为成功认证；如果没有任何一个通过认证，则该请求被视为未经过认证。

### 什么是授权？

在本节中，我们将讨论授权在 Kubernetes 中的工作原理。图 5-37 描述了 Kubernetes 可用的几种授权机制。

![](img/606829_1_En_5_Fig37_HTML.jpg)

一张授权机制的分类图，分为节点、ABAC、RBAC 和 Webhook。ABAC 和 RBAC 进一步细分为策略文件、角色、集群角色、角色绑定和集群角色绑定。

**图 5-37** Kubernetes 授权机制

#### 授权在 Kubernetes 中如何工作？

与任何计算系统类似，一旦请求通过身份验证，下一步就是授权，即检查用户是否被允许执行指定的操作。系统会检查传入请求的所有组件是否获得授权，如果其中任何一个组件检查失败，则请求会被标记为未授权。

在授权过程中，会从已验证的请求中提取某些属性，每个属性都会在授权过程中被使用。但已验证的请求中必须包含三项内容：用户名、操作（读取、创建、更新或删除）以及受该操作影响的对象。

图 5-38 描述了授权过程中被验证的重要请求属性。

![](img/606829_1_En_5_Fig38_HTML.jpg)

一张授权属性框图，中央有一个键连接到用户名和对象 ID、API、K8s API 命令、命名空间、组、请求路径和 HTTP 方法，并附有各自的描述和示例。

**图 5-38** 授权过程中使用的请求属性

#### 如果请求授权失败会发生什么？

如果授权请求失败，会立即返回一个 `HTTP 403 Forbidden` 响应。

#### 有哪几种授权机制？

在 Kubernetes 中，你可以使用四种主要机制来检查授权。

-   节点

-   ABAC

-   RBAC

-   Webhook

你可以在集群中配置其中一种或全部授权机制。在这种情况下，每个机制都会执行授权检查。如果其中任何一个通过了授权，则该请求被视为成功授权；如果没有任何一个通过授权，则该请求被视为未授权。

基于属性的访问控制（ABAC）机制允许你根据策略文件对传入请求进行授权。例如，如果你想为 Bob 提供对所有命名空间中对象的访问权限，那么你的 ABAC 策略文件将如下所示：

```
{
"apiVersion":"abac.authorization.kubernetes.io/v1beta1",
"kind":"Policy",
"spec":{
"user":"Bob",
"namespace":"*",
"resource":"*",
"apiGroup":"*"
}
}
```

基于角色的访问控制（RBAC）机制允许你根据已定义的角色对传入请求进行授权。使用 RBAC，你可以创建四种类型的 Kubernetes 对象来允许或拒绝访问，如图 5-37 所示。

### 什么是准入控制？

在本节中，我们将讨论准入控制如何在 Kubernetes 中工作。

#### 准入控制在 Kubernetes 中如何工作？

在 Kubernetes 中，准入控制器负责准入控制。通常，准入控制器要么变更（mutates）传入请求（添加或删除请求中的信息），要么验证（validates）传入请求。但准入控制器也有可能同时变更和验证传入请求。如果一个准入控制器同时变更和验证传入请求，那么它会先变更请求，然后再验证请求。一旦请求成功完成变更和验证，它就会被持久化存储到`etcd`数据存储中。如果请求在任何环节被拒绝，则会连同错误信息一同返回。图 5-39 展示了 Kubernetes 中一些重要的准入控制器。

![Kubernetes 准入控制器框图](img/606829_1_En_5_Fig39_HTML.jpg)

一张 Kubernetes 准入控制器（AC）框图，包括变更型和验证型的准入控制器：`AlwaysPullImages`、`DefaultStorageClass`、`LimitRanger`、`NamespaceExists` 和 `NodeRestriction`，并附有各自的描述。

**图 5-39** Kubernetes 准入控制器

准入控制器的目的是在身份验证和授权之上增加一层访问控制和安全性，它不仅能验证传入请求，还能变更传入请求以使其符合集群安全策略。传递给准入控制器的请求始终是已经过身份验证和授权的请求。因此，准入控制器执行的检查是对传入请求进行的最后一批检查。

与身份验证和授权类似，准入控制器可以允许或拒绝传入请求。一旦准入控制器允许了传入请求，该请求就会被持久化存储到`etcd`数据存储中。但与身份验证和授权不同的是，准入控制器还可以修改传入请求。

### 有多少种准入控制器？

准入控制器的数量会因你运行的 Kubernetes 版本而异。截至 Kubernetes v1.27，大约有 35 个准入控制器。图 5-39 展示了其中一些当前处于活跃状态的准入控制器。