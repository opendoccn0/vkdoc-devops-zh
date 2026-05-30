# 七、扩展应用

我们已经在`ReplicaSet`和`Deployment`的规范中看到了一个`replicas`场。此字段指示应运行多少个 Pod 副本。

## 手动缩放

在声明形式中，可以编辑部署的规范来更改此字段的值:

```yaml
apiVersion: apps/v1 kind:
Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 4
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image:  nginx
        name: nginx
```

在命令形式中，命令`kubectl scale`用于改变该值:

```bash
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl scale deployment nginx --replicas=4
deployment.apps/nginx scaled
```

## 自动缩放

`HorizontalPodAutoscaler`资源(通常称为 **HPA** )可用于根据当前副本的 CPU 使用情况自动扩展部署。

`HPA`取决于集群上 Kubernetes 度量服务器 <sup>1</sup> 的安装。

要安装它，请运行:

```bash
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.3.7/components.yaml
```

您必须编辑`metrics-server`部署，以便向容器中启动的命令添加`--kubelet-insecure-tls`和`--kubelet-preferred-address-types=InternalIP`标志，并添加`hostNetwork: true:`

```bash
$ kubectl edit deployment metrics-server -n kube-system

    spec:
      hostNetwork: true ## add this line
      containers:
      - args:
        - --cert-dir=/tmp
        - --secure-port=4443
        - --kubelet-insecure-tls # add this line
        - --kubelet-preferred-address-types=InternalIP ## add this line
```

您可以使用以下命令检查`v1beta1.metrics.k8s.io` APIService 的状态:

```bash
$ kubectl get apiservice v1beta1.metrics.k8s.io -o yaml
[...]
status:
  conditions:
  - lastTransitionTime: "2020-08-15T15:38:44Z"
    message: all checks passed
    reason: Passed
    status: "True"
    type: Available
```

现在，您应该可以从以下命令中获得结果:

```bash
$ kubectl top nodes
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
Controller   95m          9%     1256Mi              34%
worker-0     34m          3%     902Mi               25%
worker-1     30m          3%     964Mi               26%
```

现在，您可以使用单个副本开始部署。请注意，CPU 资源请求是 HPA 工作的必要条件:

```bash
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl set resources --requests=cpu=0.05 deployment/nginx
deployment.extensions/nginx resource requirements updated
```

现在为该部署创建一个`HorizontalPodAutoscaler`资源，该资源能够以强制形式将部署从一个副本自动扩展到四个副本，CPU 利用率为 5%:

```bash
$ kubectl autoscale deployment nginx \
--min=1 --max=4 --cpu-percent=5
horizontalpodautoscaler.autoscaling/nginx autoscaled
```

或者以声明的形式:

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: nginx
spec:
  minReplicas: 1
  maxReplicas: 4
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx
  targetCPUUtilizationPercentage: 5
```

为了提高当前运行的 Pod 的 CPU 利用率，您可以使用`curl`命令对它发出大量请求:

```bash
$ kubectl get pods
NAME                     READY   STATUS    RESTARTS   AGE
nginx-xxxxxxxxxx-yyyyy   1/1     Running   0          31s
$ kubectl port-forward pod/nginx-xxxxxxxxxx-yyyyy 8084:80
Forwarding from 127.0.0.1:8084 -> 80
```

而在另一个终端中:

```bash
$ while : ; do curl http://localhost:8084; done
```

同时，您可以使用以下命令跟踪 Pod 的 CPU 利用率:

```bash
$ kubectl top pods
NAME                     CPU(cores)   MEMORY(bytes)
nginx-xxxxxxxxxx-yyyyy   3m           2Mi
```

一旦 CPU 利用率超过 5%，将自动部署第二个单元:

```bash
$ kubectl get hpa nginx
NAME    REFERENCE          TARGETS   MINPODS   MAXPODS   REPLICAS
nginx   Deployment/nginx   7%/5%     1         4         2

$ kubectl get pods
NAME                     READY   STATUS   RESTARTS   AGE
nginx-5c55b4d6c8-fgnlz   1/1     Running  0          12m
nginx-5c55b4d6c8-hzgfl   1/1     Running  0          81s
```

如果您停止`curl`请求并观察创建的 HPA，您可以看到，在 CPU 利用率再次降低 5 分钟后，复制副本的数量将再次设置为 1:

```bash
$ kubectl get hpa nginx -w
NAME    REFERENCE          TARGETS   MINPODS   MAXPODS   REPLICAS AGE
nginx   Deployment/nginx   4%/5%     1         4         2        10m
nginx   Deployment/nginx   3%/5%     1         4         2        10m
nginx   Deployment/nginx   0%/5%     1         4         2        11m
nginx   Deployment/nginx   0%/5%     1         4         1        16m
```

您可以检查 HPA 创建的事件:

```
$ kubectl describe hpa nginx
[...]
Events:
  Type   Reason            Age From                      Message
  ----   ------            --- ----                      -------
  Normal SuccessfulRescale 10m horizontal-pod-autoscaler New size: 2; reason: \
cpu resource utilization (percentage of request) above target
  Normal SuccessfulRescale 2m47s horizontal-pod-autoscaler New size: 1; reason: \
All metrics below target
```

Footnotes 1

[`https://github.com/kubernetes-sigs/metrics-server`](https://github.com/kubernetes-sigs/metrics-server)