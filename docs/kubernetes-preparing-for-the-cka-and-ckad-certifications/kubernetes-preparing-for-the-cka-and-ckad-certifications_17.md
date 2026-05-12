# 第 7 章 扩展应用程序

您可以启动一个只有一个副本的`Deployment`。请注意，`HPA`工作需要`CPU`资源请求：

**`$`** `kubectl create deployment nginx --image=nginx`

```
deployment.apps/nginx created
```

**`$`** `kubectl set resources --requests=cpu=0.05 deployment/nginx`

```
deployment.extensions/nginx resource requirements updated
```

现在，为此`Deployment`创建一个`HorizontalPodAutoscaler`资源，以命令式形式将该`Deployment`从 1 个副本自动扩展到 4 个副本，`CPU`利用率为 5%：

**`$`** `kubectl autoscale deployment nginx \`
`--min=1 --max=4 --cpu-percent=5`

```
horizontalpodautoscaler.autoscaling/nginx autoscaled
```

或以声明式形式：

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

要提高当前运行`Pod`的`CPU`利用率，您可以使用`curl`命令向其发送大量请求：

