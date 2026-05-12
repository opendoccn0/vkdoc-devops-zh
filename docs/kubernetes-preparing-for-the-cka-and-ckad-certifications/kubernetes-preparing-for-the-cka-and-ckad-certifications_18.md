# 第 7 章 扩展应用程序

**`$`** `kubectl get pods`

```
NAME                              READY   STATUS    RESTARTS   AGE
nginx-xxxxxxxxxx-yyyyy            1/1     Running   0          31s
```

**`$`** `kubectl port-forward pod/nginx-xxxxxxxxxx-yyyyy 8084:80`

```
Forwarding from 127.0.0.1:8084 -> 80
```

并在另一个终端中执行：

**`$`** `while : ; do curl http://localhost:8084; done`

同时，您可以通过以下命令跟踪`Pod`的`CPU`利用率：

**`$`** `kubectl top pods`

```
NAME                              CPU(cores)   MEMORY(bytes)
nginx-xxxxxxxxxx-yyyyy            3m           2Mi
```

一旦`CPU`利用率超过 5%，将自动部署第二个`Pod`：

**`$`** `kubectl get hpa nginx`

```
NAME    REFERENCE           TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
nginx   Deployment/nginx   7%/5%     1         4         2          [...]
```

**`$`** `kubectl get pods`

```
NAME                              READY   STATUS    RESTARTS   AGE
nginx-5c55b4d6c8-fgnlz           1/1     Running   0          12m
nginx-5c55b4d6c8-hzgfl           1/1     Running   0          81s
```

如果您停止`curl`请求并观察创建的`HPA`，可以看到在`CPU`利用率再次降低 5 分钟后，副本数将重新设置为 1：

