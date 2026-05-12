# 10. 故障排除

在 Istio 服务网格中排查问题相当复杂。有许多组件协同工作以提供所需行为，并且每个系统都有其自身的细微差别。几乎不可能考虑到所有情况。因此，在发生事件时，故障排除过程可能如同大海捞针。在本章中，我们将介绍一些可用于排查服务网格问题的工具。本章讨论的命令适用于裸金属 Kubernetes 安装。了解我们正在寻找什么配置非常重要。在基于云的集群中，可能需要稍有不同的命令。

## Configmaps

Istio 的许多功能由相应的功能标志驱动。我们在策略检查、请求追踪等功能中已经看到过这些标志。配置标志是确定某个功能如何配置的首要依据。它们可以回答一系列广泛的问题，例如：

- Envoy 代理使用了什么配置？
- 网关是如何工作的？
- Istio 的分布式追踪是否已启用，以及配置了哪个追踪提供程序？

这些标志是使用 Kubernetes ConfigMaps 定义的 Istio 配置的一部分。具体来说，Istio 由两个 ConfigMap 驱动。

- `istio`：此 ConfigMap 定义了 Istio Pilot、Mixer、Tracing、Prometheus、Grafana 等组件的配置。每个组件的配置选项都以组件名称为前缀。
- `istio-sidecar-injector`：此 ConfigMap 定义了 Istio Sidecar 的配置，包括 Pilot、Kubernetes API 服务器等的位置。

我们可以使用以下命令获取这些 ConfigMap：

```
$kubectl -n istio-system get cm istio -o jsonpath="{@.data.mesh}"
disablePolicyChecks: false
enableTracing: true
accessLogFile: "/dev/stdout"
#REMOVED for BREVITY
$kubectl -n istio-system get cm istio-sidecar-injector -o jsonpath="{@.data.config}"
policy: enabled
alwaysInjectSelector:
[]
template: |-
rewriteAppHTTPProbe: {{ valueOrDefault .Values.sidecarInjectorWebhook.rewriteAppHTTPProbe false }}
{{- if or (not .Values.istio_cni.enabled) .Values.global.proxy.enableCoreDump }}
initContainers:
#REMOVED for BREVITY
```

接下来，我们可以确定 Sidecar 是如何注入的。Istio 支持自动注入，前提是已为命名空间配置了此功能。我们可以使用以下命令列出所有启用了自动 `istion-sidecar` 注入的命名空间：

```
$kubectl get namespace -L istio-injection
NAME              STATUS   AGE    ISTIO-INJECTION
default           Active   221d   enabled
istio-system      Active   60d    disabled
kube-node-lease   Active   75d
kube-public       Active   221d
kube-system       Active   221d
```



## 代理

Istio 大部分功能都是通过 Envoy 代理来实现的。Istio 代理会与 Istio Pilot 连接以获取最新配置。因此，了解 Envoy 代理是否与 Pilot 中的最新策略保持同步至关重要。`istioctl proxy-status` 是一个用于获取所有代理状态的实用命令。

```
$ istioctl proxy-status
PROXY                                               CDS     LDS     EDS     RDS       PILOT                         VERSION
istio-ingress-6458b8c98f-7ks48.istio-system         SYNCED  SYNCED  SYNCED  NOT SENT  istio-pilot-75bdf98789-n2kqh  1.1.2
istio-ingressgateway-7d6874b48f-qxhn5.istio-system  SYNCED  SYNCED  SYNCED  SYNCED    istio-pilot-75bdf98789-n2kqh  1.1.2
productpage-v1-6c886ff494-hm7zk.default             SYNCED  SYNCED  SYNCED  STALE     istio-pilot-75bdf98789-n2kqh  1.1.2
ratings-v1-5d9ff497bb-gslng.default                 SYNCED  SYNCED  SYNCED  SYNCED    istio-pilot-75bdf98789-n2kqh  1.1.2
webservice-v1-55d4c455db-zjj2m.default              SYNCED  SYNCED  SYNCED  SYNCED    istio-pilot-75bdf98789-n2kqh  1.1.2
webservice-v2-686bbb668-99j76.default               SYNCED  SYNCED  SYNCED  SYNCED    istio-pilot-75bdf98789-tfdvh  1.1.2
webservice-v3-7b9b5fdfd6-4r52s.default              SYNCED  SYNCED  SYNCED  SYNCED    istio-pilot-75bdf98789-n2kqh  1
```

所有正在运行的代理将处于以下状态之一：

- `SYNCED`：表示 Sidecar 已随所有更改同步更新。
- `STALE`：表示存在更改，但 Sidecar 尚未获取这些更改。
- `NOT SENT`：表示没有更改。

如果某个代理在列表中缺失，则表示它未连接到 Istio Pilot。我们可以使用以下命令来查找代理配置：

```
$ istioctl proxy-config bootstrap -n istio-egressgateway-9b7866bf5-8p5rt.istio-system
{
"bootstrap": {
"node": {
"id": "router~172.30.86.14~ istio-egressgateway-9b7866bf5-8p5rt -system~istio-system.svc.cluster.local",
"cluster": "istio-ingressgateway",
"metadata": {
"POD_NAME": " istio-egressgateway-9b7866bf5-8p5rt ",
"istio": "sidecar"
},
"buildVersion": "0/1.8.0 //RELEASE"
},
### 为简洁起见，已移除
}
```

最后，我们可以检查代理的日志以了解其行为。可以使用 `logs` 命令访问代理日志。

```
$kubectl logs pod/frontend-deployment-78d98b75f4-rwkbm  istio-proxy
[2019-09-15T20:17:00.310Z] "GET / HTTP/2" 204 - 154 0 226 100 "10.0.35.28"
"" "cc21d9b0-cf5c-432b-8c7e-98aeb7988cd2" "" "tcp://10.0.2.1:8080"
[2019-09-15T20:17:01.102Z] "GET / HTTP/2" 204 - 154 0 226 100 "10.0.35.28"
"" "cc21d9b0-tfdvh-432b-n2kqh-75bdf98789" "" "tcp://10.0.2.1:8080"
```

## 路由

流量路由是 Istio 最重要的功能之一。您已在第 4 章和第 5 章中学习了流量路由。有时，虚拟服务（Virtual Service）将无法正常工作，并且关联的目标规则（Destination Rule）也可能失败。我们可以通过确定 Istio Sidecar 正在监听的端口来开始对流量路由进行故障排除。

```
$ istioctl proxy-config listeners istio-ingressgateway-75ddf64567-jtl68.istio-system
ADDRESS     PORT      TYPE
0.0.0.0     15090     HTTP
```

上述命令总结了代理正在监听的端口。要获取代理如何在特定端口上为流量设置的详细信息，我们需要更多细节。这可以通过以下命令完成：

```
$ istioctl proxy-config listeners istio-egressgateway-9b7866bf5-8p5rt.istio-system -o json --address 0.0.0.0 --port 15090
[
. . . . .
{
"address": {
"socketAddress": {
"address": "0.0.0.0",
"portValue": 15090
}
},
. . . . .
]
```

上述命令显示了用于指定端口的路由名称。我们可以通过以下命令找出该路由解析到哪些主机：

```
$ istioctl proxy-config routes frontend-v1-6549877cc8-67cc8 --name 8080 -o json
[
{
"name": "8080",
"virtualHosts": [
{
"name": "webservice.default.svc.cluster.local:8080",
"domains": [
"webservice.default.svc.cluster.local",
"webservice.default.svc.cluster.local:8080",
"webservice",
"webservice:8080",
"webservice.default.svc.cluster",
"webservice.default.svc.cluster:8080",
### 为简洁起见，已移除
],
"routes": [
{
"match": {
"prefix": "/"
},
"route": {
"cluster": "outbound|8080||webservice.default.svc.cluster.local",
"timeout": "0.000s"
},
...
```

我们可以看到不同的 Web 服务域名和 IP 地址被解析到一个出站地址。解析后的出站地址被配置到集群位置，可以通过以下命令确定：

```
$ istioctl proxy-config cluster frontend-v1-6549877cc8-67cc8  --fqdn webservice.default.svc.cluster.local -o json
[
{
"name": "outbound|8080||webservice.default.svc.cluster.local",
"type": "EDS",
"edsClusterConfig": {
"edsConfig": {
"ads": {}
},
"serviceName": "outbound|8080||webservice.default.svc.cluster.local"
},
"connectTimeout": "1.000s",
"circuitBreakers": {
"thresholds": [
{}
]
}
}
]
```

最后，我们可以验证集群位置的位置端点。

```
$ istioctl proxy-config endpoints frontend-v1-6549877cc8-67cc8 --cluster "outbound|8080||webservice.default.svc.cluster.local"
ENDPOINT             STATUS      OUTLIER CHECK     CLUSTER
172.17.0.17:8080     HEALTHY     OK                outbound|8080||webservice.default.svc.cluster.local
172.17.0.18:8080     HEALTHY     OK                outbound|8080||webservice.default.svc.cluster.local
172.17.0.5:8080      HEALTHY     OK                outbound|8080||webservice.default.svc.cluster.local
```

目标规则也用于在客户端配置双向 TLS 认证。但有时目标规则不起作用，并且握手会失败并返回 503 错误码。在这种情况下，我们必须检查目标规则是否违反了现有配置。

```
$ istioctl authn tls-check istio-ingressgateway-75ddf64567-jtl68.istio-system
HOST:PORT                                           STATUS  SERVER     CLIENT  AUTHN POLICY                                 DESTINATION RULE
grafana.istio-system.svc.cluster.local:3000         OK      HTTP       HTTP    grafana-ports-mtls-disabled/istio-system     -
istio-citadel.istio-system.svc.cluster.local:8060   OK      HTTP/mTLS  HTTP    default/                                     -
istio-citadel.istio-system.svc.cluster.local:15014  OK      HTTP/mTLS  HTTP    default/                                     -
```

### 总结

在本章中，我们讨论了排查 Istio 问题的命令。我们展示了如何使用 Kubernetes `cm` 命令来查找 Istio 配置详情。之后，我们查看了代理日志并检查了 Istio 中部署的目标规则。Istio 是一个复杂的分布式应用程序，很难理解每一个细微之处。在出现故障时，您可以使用本章涵盖的命令来调试配置以进行根因分析。

## 索引

### A, B

应用程序，Kubernetes 容器创建部署配置 Web 应用程序容器 Web 请求处理器 YAML 文件 应用程序日志 应用程序监控 应用程序设置 架构，Istio 控制平面 数据平面 混合器 适配器 属性 堡垒 配置模型 厨房 Pilot 平台无关组件 服务日志 拓扑 身份验证 基于令牌的流程 传输 用户 授权

### C

断路器 级联服务与断路器 连接池 HTTP/1.1 HTTP/2 模式 多语言应用程序 服务恢复 云基础设施 云原生环境 云原生微服务 集群发现服务（CDS） 连接池配置 容器运行时接口（CRI） 控制器管理器 端点控制器 节点控制器 副本控制器



### D

目标规则 连接池 Kubernetes 集群 负载均衡 异常点检测 VirtualService 组件 分布式架构 分布式追踪 定义 已部署服务 Envoy 代理 HTTP 标头 Jagger 操作符 NodePort 地址 可观测性 命名空间 服务网格 Docker 安装 Linux macOS Windows

### E, F

端点发现服务 (EDS) Envoy 配置 Envoy 代理 外部服务访问属性 出口 HTTP 服务网格 节点 Pod 网络 服务条目 Sidecar 代理

### G

Grafana 仪表板 数据流 安装 相关方 告警 Webhook 渠道

### H

HTTP 过滤器 Hystrix 断路器

### I

Istio CLI 身份认证策略 注销 实验 身份认证 Grafana 仪表板 指标 VirtualService Kubernetes 配置 注册 验证 Istio 环境 架构 适配器 属性 Citadel 组件 配置模型 控制面 数据面 服务 Galley Pilot 功能 安装 GKE Helm 验证 服务网格 服务 设置 工作 Istio 网关 入口配置 curl 命令 负载均衡器 服务网格 Minikube 服务器 Sidecar 代理 流量路由 虚拟服务 Web 服务 wget 命令 Istio Mixer

### J

JSON Web 令牌 (JWT)

### K

Kubectl 安装 Linux macOS Windows Kubernetes (K8s) 架构 自动停止 应用行为 容器创建 部署框架 Master 组件 API 服务器 控制器管理器 调度器 部署状态 术语 部署 镜像 Kubectl 命名空间 Replicaset 服务 Statefulset Worker 容器注册表 Kube-proxy 节点代理 Pods 运行时容器 Kubernetes 集群, 设置 Docker 安装 Java Kubectl 安装 Minikube 仪表板 Minikube 安装 Python Ubuntu 终端 VirtualBox 虚拟机 Kubernetes 日志

### L

标签 语言库 断路器 实践方法 Java IDE Maven 项目 POM 文件 REST 控制器 服务 输出 服务发现 Eureka 服务器 框架 LoadBalancer 注解 服务注册表 监听器发现服务 (LDS) 监听器过滤器 负载均衡 部署 配置 最少请求 随机 节点 轮询 权重

### M

微服务架构 管理员 敏捷性 调试 异构 无限带宽 基础设施 创新 语言库 可维护性 监控 可靠 网络 可扩展性 安全网络 传输成本 零延迟 微服务应用 设置 部署 Minikube 安装 Linux macOS Windows Mixer 子系统 适配器 优势 处理程序 实例 即插即用方法 规则 系统监控 使用案例 YAML 配置 单体架构 应用设计 开发团队 功能 扩展问题 陡峭学习曲线

### N

命名服务端口 网络过滤器

### O

openssl 命令 编排平台 异常点检测

### P, Q

多语言环境 Prometheus 自定义指标 仪表板 Istio 网格 限制指标 网格请求 PromQL siege 请求 安装 指标流 公钥基础设施 (PKI)

### R

弹性 重试 请求成本 响应时间 最终用户 可用性 前端服务 Istio 故障注入 网络层 服务节点 VirtualService 组件 Web 应用服务 基于角色的访问控制 (RBAC) 路由发现服务 (RDS) 规则

### S

密钥发现服务 (SDS) 安全套接层 (SSL) 客户端证书链 HAProxy/Nginx -H 主机标头 HTTPS 协议 Istio 密钥 openssl 命令 PASSTHROUGH 模式 Pod 位置 Kubernetes 密钥 TLS 认证 服务级安全 服务分析 定义 协议无关 Sidecar 模式 TLS 安全 流量控制机制 服务网格, Istio 路由 服务发现 服务弹性, Istio 分布式系统 服务 Kubernetes clusterIP ExternalName 类型 交互 LoadBalancer 类型 NodePort Pods 访问 Web 应用 Sidecar 模式 认证 组件 CDS EDS LDS RDS SDS Envoy 架构 优势 集群 过滤器 端口 监听器 负载均衡 路由 服务 验证 spring-cloud 依赖

### T

技术债 超时 请求, 服务 siege, 延迟注入 虚拟服务 配置修改 追踪 传输认证 证书颁发机构 Citadel CA curl 命令 目标规则 命名空间 级别 PKI 策略 rewriteAppHTTPProbers 注解 服务网格 TLS 通信 故障排查 Configmaps 路由

### U

用户认证 Istio 配置 JWT KeyCloak OAuth 令牌

### V

虚拟服务, Istio 金丝雀发布 定义 部署与验证 匹配方法 组件 目标解析 DNS 名称 Docker 镜像 转发 HTTP 属性 查找 命名服务端口 Pod 端口 Python 应用 重写 路由 请求 单一服务 版本标签 webapp-deployment 命令 加权分发

### W, X, Y, Z

权重分发服务 wget 命令
