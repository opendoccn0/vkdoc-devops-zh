# 6. 服务弹性

在上一章中，我们学习了如何配置 `Ingress`、`Egress` 和 `ServiceEntry` 组件，以便与 Kubernetes 集群外部的世界进行交互。我们还学习了如何对微服务之间的请求进行加密。因此，现在我们可以将安全的应用程序部署在 Kubernetes 上，并且能够控制其与外部网络的交互。在理想情况下，这种配置足以运行生产级应用，但正如 Peter Deutsch 和 Sun Microsystems 的员工正确指出的那样，开发者们往往会忘记分布式计算的谬误。

人们在开发应用时，必须审视分布式系统中的这些谬误并加以解决。

*   网络被假定为可靠的。这种假设导致开发者几乎不针对网络错误编写错误处理代码。其结果是出现网络问题、应用程序卡顿和响应时间变长。当网络恢复后，卡顿的应用程序可能无法恢复正常功能，需要重启。

*   当使用网络作为通信通道时，所有响应都是瞬时的；换句话说，操作中不会引入任何延迟。

*   通信可用的带宽没有上限。在实际场景中，如果超过了带宽阈值，服务将无法通信。

图 6-1 展示了分布式系统中的挑战。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig1_HTML.jpg](img/483921_1_En_6_Fig1_HTML.jpg)

图 6-1 分布式系统中的挑战

此外，如果某个服务节点宕机或无响应，即使其他节点工作正常，也会导致故障。这会导致部分请求失败并影响最终用户。要解决这些场景，必须做到以下几点：

*   让应用程序能够处理服务中的网络故障，使其在网络恢复后能够自动恢复。

*   应用程序应能适应延迟增加的情况，并且最终不应影响最终客户。

*   在带宽阻塞或其他节点故障的情况下，服务应进行重试，或拥有类似于网络中断场景的处理程序。

以前，开发者使用 CORBA、EJB、RMI 等流行框架来使网络调用看起来像本地方法调用，但这使得系统容易发生级联故障，即一个服务的故障会传播到所有调用它的服务。Istio 通过 sidecar 提供了弹性实现，帮助开发者专注于业务逻辑。

## 应用设置

我们继续使用第 4 章和第 5 章中的示例。参见图 6-2。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig2_HTML.jpg](img/483921_1_En_6_Fig2_HTML.jpg)

图 6-2 Istio 示例应用

让我们快速浏览一下描述 `istio-frontent` 部署和服务、webapp 部署和服务的配置。参见代码清单 6-1、代码清单 6-2、代码清单 6-3 和代码清单 6-4。

```
apiVersion: v1
kind: Service
metadata:
name: frontendservice
spec:
selector:
app: frontend
ports:
- protocol: TCP
port: 80
targetPort: 8080
代码清单 6-4
frontend-service.yaml 用于暴露前端部署
```

```
apiVersion: v1
kind: Service
metadata:
name: webservice
spec:
selector:
app: webapp
ports:
- name: http-webservice
protocol: TCP
port: 80
targetPort: 5000
代码清单 6-3
webapp-service.yaml 用于暴露 Web 应用部署
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: frontend-deployment
labels:
app: frontend
spec:
replicas: 1
selector:
matchLabels:
app: frontend
template:
metadata:
labels:
app: frontend
spec:
containers:
- name: frontend
image: frontend-app:1.0
imagePullPolicy: Never
ports:
- containerPort: 8080
代码清单 6-2
frontend-deployment.yaml
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: webapp-deployment-7.0
labels:
app: webapp
version: v7.0
spec:
replicas: 2
selector:
matchLabels:
app: webapp
version: v7.0
template:
metadata:
labels:
app: webapp
version: v7.0
spec:
containers:
- name: webapp
image: web-app:7.0
imagePullPolicy: Never
ports:
- containerPort: 5000
代码清单 6-1
WebApp-deployment-v7.yaml
```

现在定义一个目标规则作为与 `webapp-service` 交互的中间层。它包含允许跨 Pod 分发流量的策略。参见代码清单 6-5。

```
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
name: webapp-destination
spec:
host: webservice
subsets:
- name: v0
labels:
version: v7.0
代码清单 6-5
Destination-rule.yaml
```

现在定义一个网关，使前端服务能够在 Minikube 中的 Kubernetes 集群外部访问。没有这个网关，Pod 和服务只能通过私有 IP 或域名在私有网络内部访问。参见代码清单 6-6。

```
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
name: webapp-gateway
spec:
selector:
istio: ingressgateway # 使用 istio 默认控制器
servers:
- port:
number: 80
name: http
protocol: HTTP
hosts:
- "*"

apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: frontendservice
spec:
hosts:
- "*"
gateways:
- webapp-gateway
http:
- match:
- uri:
prefix: /
route:
- destination:
host: frontendservice
代码清单 6-6
gateway.yaml
```

部署服务后，我们使用 Minikube 的 IP 访问网关时的输出如图 6-3 所示。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig3_HTML.jpg](img/483921_1_En_6_Fig3_HTML.jpg)

图 6-3 应用输出

我们现在有一个运行中的应用了；让我们根据前面解释的谬误，看看可能出什么问题。

*   Webapp 服务的一个节点宕机了。前端服务调用 webapp 服务时，会在响应中看到 `UNKNOWN ERROR`。

*   某个 webapp 节点的响应时间比预期的要长。这可能是由于网络缓慢或节点本身有问题。前端服务会一直等待，直到收到响应。

*   某个 webapp 节点现在因接收到的请求超出预期而过载，但新的请求仍在不断涌入，这使问题进一步复杂化。

我们如何在一个环境中解决这些问题？

1.  如果前端服务收到指示服务宕机的错误，则重试该请求，并检查是否有其他节点可以处理相同的请求。

2.  前端服务应为请求添加超时时间，以避免用户长时间等待。之后，根据产品流程，它可以选择重试请求或向用户显示错误，从而避免浪费用户时间。

3.  如果某个节点或服务过载并反复返回错误，则应给它一些时间来冷却或从中恢复。为实现这一点，后续的传入请求应直接返回错误，而不是实际去访问服务。这个过程称为*熔断*，类似于家用电路中为防止电器永久性损坏而采取的措施。

让我们逐一分析这些场景，看看 Istio 如何帮助解决这些挑战。

## 负载均衡

负载均衡是一个常见概念，指将负载分布到多个节点以提高吞吐量和效率。负载均衡器是所有请求进入的节点，它负责将这些负载转发/代理到分布式节点。虽然这看似是一个好方法，但它恰恰造成了我们首要避免的单点故障问题。同时，由于所有请求都通过这个单一入口点路由，它也形成了瓶颈。

`Istio` 引入了客户端负载均衡的概念。请求服务可以根据负载均衡标准来决定将请求发送到何处。这意味着没有单点故障，且吞吐量更高。`Istio` 支持以下负载均衡技术：

*   **轮询（Round-robin）**：请求依次均匀地分布到所有节点。

*   **随机（Random）**：随机选择一个节点来服务请求。最终效果与轮询类似，但没有任何顺序。

*   **加权（Weighted）**：可以为实例添加权重，并根据百分比转发请求。

*   **最少请求（Least requests）**：这似乎是一种有效的技术，但取决于具体用例。它会将请求转发到截至当时收到请求数最少的节点。

`Istio` 利用平台的服务发现功能来获取新节点的详细信息，并将其存在通知到其他节点。其余节点会将新服务纳入其负载均衡中。让我们使用 `webapp 4.0` 来看看负载均衡器的实际运作。配置请参考清单 6-7。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: webapp-deployment-4
labels:
app: webservice
version: v4
spec:
replicas: 1
selector:
matchLabels:
app: webservice
version: v4
template:
metadata:
labels:
app: webservice
version: v4
spec:
containers:
- name: webapp
image: web-app:4.0
imagePullPolicy: Never
ports:
- containerPort: 5000

apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
name: webservice
spec:
host: webservice
subsets:
- name: v0
labels:
version: v7.0
- name: v1
labels:
version: v4
trafficPolicy:
loadBalancer:
simple: ROUND_ROBIN

apiVersion: v1
kind: Service
metadata:
name: webservice
spec:
selector:
app: webservice
ports:
- name: http-webservice
protocol: TCP
port: 80
targetPort: 5000

apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice
spec:
hosts:
- "*"
gateways:
- webapp-gateway
http:
- route:
- destination:
host: webservice
match:
- uri:
prefix: /
清单 6-7
部署配置与负载均衡配置
```

图 6-4 展示了服务上请求分布的输出。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig4_HTML.jpg](img/483921_1_En_6_Fig4_HTML.jpg)

图 6-4

轮询负载均衡

由于采用了轮询均衡，在大多数情况下，交替的请求会发送到每个版本。

## 请求重试

当服务调用因延迟或服务临时故障而失败时，最终用户会看到错误，我们假设用户可能会重试该请求。在微服务架构中，这种重试会在网络调用的每一层被放大。随着用户重试请求，每层请求失败的情况会组合增加。在图 6-2 中，假设网关和前端服务之间的调用失败，那么前端服务和 `webapp` 服务之间也有第二次失败的可能性。指望用户在没有任何失败之前不放弃是不现实的期望。解决方案是在每次网络调用时构建自动重试机制。

在微服务架构中，要么在每个网络调用中集成重试和超时（这会增加开发工作量和编码时间，且与业务逻辑无关），要么将其留给网络层来处理故障。

让我们对 `webapp` 服务做一个小的改动，使其随机返回 `503` 错误码，表示服务不可用。当服务过载且无法接受新请求，并导致部分已有请求失败时，就会发生这种情况。更改内容请参考清单 6-8。

```
from flask import Flask
import datetime
import time
import os
import random
app = Flask(__name__)
@app.route("/")
def main():
currentDT = datetime.datetime.now()
status = 200
if random.random() > 0.5:
status = 503
return "[{}]Welcome user! current time is {} ".format(os.environ['VERSION'],str(currentDT)), status
@app.route("/health")
def health():
return "OK"
if __name__ == "__main__":
app.run(host='0.0.0.0')
清单 6-8
在 Web 应用服务中修改代码，使其约 50% 的情况下返回错误
```

现在，让我们在网关上发送一些流量并查看结果。我们将使用 `siege` 对应用程序进行连续请求。见图 6-5。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig5_HTML.jpg](img/483921_1_En_6_Fig5_HTML.jpg)

图 6-5

服务节点返回错误时的请求输出

服务的停机或故障会传播给用户。通过简单地对失败的请求进行再次重试，可以提高可用性。与其更改代码，不如通过 Istio 的 `VirtualService` 组件来实现这一点。`VirtualService` 允许我们在请求失败时进行重试。默认情况下，`Envoy` 会在请求失败时重试一次。让我们按照清单 6-9 添加此配置。

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice
spec:
hosts:
- webservice
http:
- route :
- destination:
host: webservice
retries:
attempts: 1
清单 6-9
修改 webapp-virtualservice 以允许一次重试
```

只需使用 `istioctl` 应用此配置，然后再次发送相同的流量，并观察发送给用户的失败请求。

如图 6-6 所示，可用性已从 40% 提高到 80%。我们可以进一步增加重试次数，从而减少失败，但这会以响应时间为代价。每次失败的请求都需要时间，并且该时间会增加到调用服务的总响应时间里。见图 6-7。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig7_HTML.jpg](img/483921_1_En_6_Fig7_HTML.jpg)

图 6-7

调用服务的响应时间随每次重试而增加

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig6_HTML.jpg](img/483921_1_En_6_Fig6_HTML.jpg)

图 6-6

有了重试机制，最终用户获得了更高的可用性

尽管重试似乎是提高可用性的好方法，但在某些明显的情况下应避免使用重试。

-   重试应具有幂等性。如果响应会随请求次数而变化，则应避免重试请求。

-   如果某个请求已知会耗费大量时间，即属于开销高昂的请求，那么应避免重试。这可能导致后续请求也失败，并可能消耗额外的资源。

我们修改了代码，以测试应用程序在某个微服务出现错误时的耐久性。通过故障注入有一种更简单的方法。我们可以配置虚拟服务，故意注入一个故障来测试耐久性。让我们将 `webapp` 代码恢复到之前的版本，并使用 `VirtualService` 在服务中注入一个故障。清单 6-10 演示了终止注入，使得 50% 的请求失败。

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice
spec:
hosts:
- webservice
http:
- fault:
abort:
httpStatus: 503
percent: 50
route :
- destination:
host: webservice
retries:
attempts: 0
清单 6-10
修改后的 VirtualService 组件，用于强制注入故障
```

特意将重试次数设为零，以便使用 `siege` 演示失败的请求。图 6-8 显示了失败请求的输出。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig8_HTML.jpg](img/483921_1_En_6_Fig8_HTML.jpg)

图 6-8：`Istio` 故障注入下的 `Siege` 响应

这里失败的数量超过 50%，因为对 `webapp` 的请求也从代码内部开始失败。将重试次数改为 1 可以提高应用程序的可用性。

虽然当一个服务的部分 Pod 无响应或宕机时，重试可以解决问题（它尝试使用可用的 Pod 来服务请求），但如果一个 Pod 过载并且请求已放入队列中会发生什么？结果可能是响应在很长时间后才被提供，或者调用方服务在很长时间后才收到错误。在这两种情况下，最终用户都会受到响应延迟的影响。在用户放弃之前，超时成为一个重要因素。

### 超时请求

`Timeout` 是使系统可用性的一个重要组件。在对服务进行网络调用时，如果调用耗时过长，很难判断该服务是宕机了，还是仅仅响应慢或过载了。在这种情况下，调用方服务不能空闲等待请求完成，因为这种延迟会影响最终用户。另一种选择是快速失败，而不是让用户一直等待。`Istio` 提供了一个特性：如果响应时间超过阈值，则对请求进行超时处理。

让我们在 `webapp` 服务中注入一个故障，使得 50% 的请求的响应时间超过五秒。清单 6-11 显示了修改后的 `VirtualService` 配置。

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: webservice
spec:
hosts:
- webservice
http:
- fault:
delay:
fexedDelay: 5s
percent: 50
route :
- destination:
host: webservice
retries:
attempts: 0
清单 6-11
修改后的虚拟服务，强制为某些请求注入延迟
```

请求的平均响应时间增加到了 2.5 秒，使得 50% 的用户需要等待五秒才能得到响应。图 6-9 显示了使用 `siege` 的性能。如果服务一直等待响应，这是一个常见场景。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig9_HTML.jpg](img/483921_1_En_6_Fig9_HTML.jpg)

图 6-9：注入延迟后的 `Siege` 响应

现在一种方法是在一秒内未收到响应时对请求进行超时。由于我们在 `webapp` 服务中注入了故障，我们将为前端服务添加一个超时。修改后的 `VirtualService` 配置如清单 6-12 所示。

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: frontendservice
spec:
hosts:
- "*"
gateways:
- webapp-gateway
http:
- match:
- uri:
prefix: /
route:
- destination:
host: frontendservice
timeout: 1s
retries:
attempts: 0
清单 6-12
修改后的前端虚拟服务，将超时设置为 1 秒
```

应用程序的 `siege` 输出显示了一些错误，但响应时间的上限为一秒。见图 6-10。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig10_HTML.jpg](img/483921_1_En_6_Fig10_HTML.jpg)

图 6-10：设置超时为一秒后的 `Siege` 响应

我们已经成功满足了一个条件：用户无需等待响应。现在让我们尝试满足用户收到 OK 响应的条件。为此，只需将失败的请求再重试一次。请注意，这意味着错误响应时间现在将增加到 1.5 秒，或者每次尝试 0.5 秒。配置的更改如清单 6-13 所示。

```
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
name: frontendservice
spec:
hosts:
- "*"
gateways:
- webapp-gateway
http:
- match:
- uri:
prefix: /
route:
- destination:
host: frontendservice
port:
number: 80
retries:
attempts: 1
perTryTimeout: 0.5s
清单 6-13
修改后的 Web 应用虚拟服务，将超时设置为 1 秒并将重试次数设置为 1
```

图 6-11 显示了所有请求都成功的 `siege` 结果，但这在某些情况下是以三次点击为代价的。从图中很容易看出，任何响应时间接近 1.5 秒的请求都被点击了三次。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig11_HTML.jpg](img/483921_1_En_6_Fig11_HTML.jpg)

图 6-11：三次重试且每次超时 0.5 秒下的 `Siege` 响应

随着点击次数的增加，我们确保用户能够获得响应，但从供应端来看；换句话说，提供响应的服务可能需要处理远超预期的请求。在某些场景下，服务会因请求过载而开始连续失败。即使超时能避免最终用户直面问题，服务依然会继续处理那些即使已经超时的请求，从而导致进一步的资源消耗。在这种情况下，服务将始终处于请求过载状态，如果应用程序全天候被使用，它可能永远无法恢复。

为了解决这个问题，服务需要一个冷却时间来完成所有挂起的请求（即使已超时），然后开始处理新的请求。这可以通过断路器来实现。

## 熔断器

熔断器在电器设备中相当常见。它能确保任何单一设备都不会过载电流。电流过载可能导致电路过热，进而引发火灾和整体故障。为避免这种情况，熔断器会切断过电流设备的电源供应。

在微服务架构中，最常见的问题是服务故障的级联效应。如果某个服务因故无响应，重复向其发送请求会增加延迟，并给该服务带来不必要的负载。熔断器能让过载的服务在开始处理新请求前获得一段冷却时间。图 6-12 展示了熔断器启用前后的请求行为。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig12_HTML.jpg](img/483921_1_En_6_Fig12_HTML.jpg)

图 6-12：熔断器启用

当服务 C 的连续故障次数超过阈值时，熔断器跳闸，在一段时间内，所有对服务 C 的调用都会立即失败。一段时间后，允许少量请求通过电路测试服务 C 是否已恢复。如果请求成功，则服务 C 恢复；否则，服务将再次保持熔断状态一段时间。图 6-13 展示了熔断器启用后服务的恢复过程。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig13_HTML.jpg](img/483921_1_En_6_Fig13_HTML.jpg)

图 6-13：服务恢复后熔断器释放

软件中的熔断器可以使用流行的客户端熔断器库来实现。如果使用 Java 作为开发语言，Netflix 的库 `Hystrix` 是客户端熔断器的一个例子。但这同样需要开发人员在应用程序内处理熔断逻辑，而这些逻辑与应用本身关系不大。同时，对于多语言应用，还需要用多种语言来实现。`Istio` 则将熔断器抽象出来，并使用 `Envoy` 配置来处理该过程。`Envoy` 在网络层实施熔断，而不是在应用代码层。

Istio 在连接池级别和负载均衡器级别实现了熔断器。

### 连接池熔断器

为每次调用每个服务都创建新连接是一个代价高昂的过程。它需要创建套接字、协商安全参数，然后通过网络进行通信，最后安全地关闭连接。与其为每个请求都这样做，不如维护一个连接池，以减少每次创建新连接的开销。`Envoy` 为 `Istio` 提供了开箱即用的支持；换句话说，它支持在诸如 `HTTP/1.1` 和 `HTTP/2` 等线路协议之上建立一个抽象连接池。

#### HTTP/1.1 连接池

它会创建一定数量的连接，其数量达到配置中声明的阈值。请求会在连接可用时被绑定到连接上。连接的可用性取决于现有连接是否空闲，或者由于连接数量仍低于配置阈值而创建新连接。如果某个连接中断，则会建立一个新的连接来替换它。

#### HTTP/2 连接池

它会为上游主机创建一个单一连接，并要求所有请求在该连接上多路复用。如果主机重置了连接，或者连接达到了其最大流限制，连接池会创建一个新连接并释放之前的连接。

`Istio` 在 `Envoy` 层抽象了上述连接池，并优化了连接。现在让我们看一个例子来了解熔断器是如何工作的。

我们将创建 `webapp` 服务的一个新版本，并在服务网格中为其创建一个新的部署。为了与旧版本区分，我们向代码中添加了 `0.5` 秒的延迟。代码清单 6-14 介绍了服务的新方法，该方法会向服务注入一个故障。

```markdown
# 向 Webapp 应用注入故障

```python
from flask import Flask
import datetime
import time
import os
import random
app = Flask(__name__)
global status
status = 200
@app.route("/")
def main():
    currentDT = datetime.datetime.now()
    if (status == 200):
        time.sleep(0.5)
    return "[{}]Welcome user! current time is {} ".format(os.environ['VERSION'],str(currentDT)), status
@app.route("/health")
def health():
    return "OK"
@app.route("/addfault")
def addfault():
    global status
    if (status == 200):
        status = 503
    else:
        status = 200
    return "OK"
if __name__ == "__main__":
    app.run(host='0.0.0.0')
```

**代码清单 6-14** 向 Webapp 应用注入故障

代码清单 6-15 显示了新的部署配置。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: frontendservice
spec:
  hosts:
  - "*"
  gateways:
  - webapp-gateway
  http:
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: frontendservice
        port:
          number: 80
    retries:
      attempts: 1
      perTryTimeout: 0.5s
```

**代码清单 6-15** `Webapp-deployment-v7.1.yaml`

让我们修改目标规则（`DestinationRule`）以同时容纳 `v7.0` 和 `v7.1`（参见代码清单 6-16）。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: webservice
spec:
  host: webservice
  subsets:
  - name: v0
    labels:
      version: v7.0
  - name: v1
    labels:
      version: v7.1
```

**代码清单 6-16** 修改后的目标规则，添加了 `v7.1`

通过这些更改，让我们使用 `siege` 来检查应用的性能。请参见图 6-14。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig14_HTML.jpg](img/483921_1_En_6_Fig14_HTML.jpg)

**图 6-14** 使用 `v7.0` 和 `v7.1` webapp 的应用性能

我们可以轻易地区分出 `v7.1` 是响应时间在 `0.5+` 秒的那个版本。在实验中，所有调用似乎都成功了，但在实际环境中，如果并发用户增加，`0.5` 秒的延迟可能会不断累积，导致调用服务（前端服务）排队等待。这将增加服务的响应时间，导致我们之前步骤配置的超时发生，但同时仍然让服务处理请求。因此，假设在经历一定数量的响应失败后服务会宕掉，我们可以配置一个熔断器，防止服务被其无法处理的更多请求所淹没。让我们创建一个规则来演示请求失败，并观察熔断器的工作。

代码清单 6-17 显示了一个目标规则，限制了连接到 `v7.1` 的连接数和每个连接的最大请求数。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: webservice-circuitbreaker
spec:
  host: webservice
  subsets:
  - name: v1
    labels:
      version: v7.1
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
```

**代码清单 6-17** 限制连接数的 `v7.1` 目标规则

使用此配置，我们将用并发请求冲击该服务。此限制的结果如图 6-15 所示。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig15_HTML.jpg](img/483921_1_En_6_Fig15_HTML.jpg)

**图 6-15** 用四个并发请求冲击服务

与之前的结果相比，我们的大部分请求在 `0.1` 秒内完成。从用户的角度来看，错误数量有所增加，但服务获得了一个冷却期，以便将负载降至阈值以下。在我们的例子中，由于我们将 `maxConnections` 限制设置为 `1`，我们能够轻松地在例子中演示这一点。

## 负载均衡器熔断机制

到目前为止，我们已经了解了在性能低下的情况下，服务如何避免流量冲击，但这会增加用户收到的错误数量。如果只是临时故障，这还可以接受，但如果故障持续很长时间，最终用户就会一直收到这些错误。在这种情况下，解决办法应该是将该服务节点从集群中移除，直到其恢复。Istio 会尝试检测表现异常或异常的节点，并将其从负载均衡器中移除。

让我们重新配置目标规则，添加对异常节点的检查，并在必要时将其从负载均衡器中移除。清单 6-18 展示了修改后的配置。

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: webservice-circuitbreaker
spec:
  host: webservice
  subsets:
  - name: v1
    labels:
      version: v7.1
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      baseEjectionTime: 10s
      consecutiveErrors: 1
      interval: 1s
      maxEjectionPercent: 100
```

**清单 6-18** `v7.1` 版本的目标规则：添加用于移除异常节点的配置

在此配置中，如果连续发生多次错误，则弹出故障节点。它会以 `interval` 指定的频率持续检查该节点是否恢复正常。我们还允许在必要时弹出服务的所有副本。有关向服务添加故障及完整结果的说明，请参考图 6-16。现在异常节点已被弹出，每个请求的最大响应时间都低于 `0.15` 秒。

![../images/483921_1_En_6_Chapter/483921_1_En_6_Fig16_HTML.jpg](img/483921_1_En_6_Fig16_HTML.jpg)

**图 6-16** 从负载均衡器中移除异常节点，所有请求均指向 webapp 服务的 `v7.0` 版本

熔断器本身足以避免灾难，但并不能解决分布式系统的全部问题。

### 弹性

整个系统的架构不仅要能够处理最终用户的请求，还要确保应用程序持续运行以处理未来的请求。结合所有这些 Istio 特性，您应该能获得一个稳定的系统，如下所示：

1. 最终用户请求服务响应。如果响应耗时过长，请求会超时。
2. 一旦请求超时，不必让最终用户重试请求，而是在每个网络跳点进行重试。这次，请求应发送到不同的 Pod，假设之前的 Pod 可能遇到了临时故障。
3. 通过负载均衡将后续请求分发到服务的不同 Pod，确保没有单个 Pod 过载。
4. 由于使用的是客户端负载均衡，负载均衡器本身不会过载。如果客户端宕机，在其替代品启动之前，其副本可以接管工作。
5. 如果某个节点无响应，使用熔断器为其提供一个冷却期，同时调用方服务可以尝试将请求发送到其他节点。
6. 如果冷却期不足，则将该节点从服务池中弹出，以避免后续请求，直到该服务恢复。

### 总结
```

在本章中，我们了解了 Istio 的弹性机制。我们看到了重试和超时如何向最终用户隐藏应用程序中的错误和延迟。负载均衡至关重要，因为重试可能会在同一个实例上再次失败。采用无单点故障概念的客户端负载均衡可以防止针对单个节点的请求被节流以进行均衡。熔断器和连接池则试图保持应用程序服务处于健康状态，防止其过载以及网络连接的开销。在下一章中，我们将介绍如何使用 Grafana 和 Prometheus 等工具进行应用程序度量与监控。