# 第 7 章 扩展应用程序

**`$`** `kubectl get hpa nginx -w`

```
NAME    REFERENCE           TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
nginx   Deployment/nginx   4%/5%     1         4         2          10m
nginx   Deployment/nginx   3%/5%     1         4         2          10m
nginx   Deployment/nginx   0%/5%     1         4         2          11m
nginx   Deployment/nginx   0%/5%     1         4         1          16m
```

您可以检查`HPA`创建的事件：

**`$`** `kubectl describe hpa nginx`

```
[...]
Events:
  Type     Reason            Age   From                       Message
  ----     ------            ---   ----                       -------
  Normal   SuccessfulRescale 10m   horizontal-pod-autoscaler  New size: 2; reason: \
                                                            cpu resource utilization (percentage of request) above target
  Normal   SuccessfulRescale 2m47s horizontal-pod-autoscaler  New size: 1; reason: \
                                                            All metrics below target
```

