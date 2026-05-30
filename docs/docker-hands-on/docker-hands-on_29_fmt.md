# 基于域名定义主机

```
acl host_test1 hdr(host) -i test1.domain.com
acl host_test2 hdr(host) -i test2.domain.com
use_backend test1 if host_test1
use_backend test2 if host_test2
```

```
backend test1 # test1.domain.com wordpress1 容器
balance roundrobin
option httpclose
option forwardfor
server s2 172.17.0.33:80 # wordpress1 容器 IP

backend test2 # test2.domain.com hello-world 容器
balance roundrobin
option httpclose
option forwardfor
server s1 172.17.0.19:80 # hello-world 容器 IP
```

在上述配置文件中，你需要将 `backend` 部分下的 IP 地址替换为应用程序容器的 IP 地址。`HAproxy` 的默认配置将被我们的 `haproxy.cfg` 文件覆盖。

7. 现在所有配置都已就绪。使用以下命令启动 `HAproxy` 容器。

```
docker run -d -p 80:80 --name lb -v ~/haproxy-config:/haproxy-override Dockerfile/haproxy
```

![](img/00153.jpeg)

8. 如果你执行 `docker ps`，可以查看正在运行的容器（`haproxy`、`wordpress`、`hello-world` 和 `MySQL`）。

```
docker ps
```

![](img/00154.jpeg)

现在让我们使用 `curl` 测试我们的应用。你可以通过向 `test1.domain.com` 和 `test2.domain.com` 发送 `curl` 请求来测试应用。如果你能将自定义域名映射到 Docker 主机，那么就可以从浏览器公开访问该应用。由于我们使用内部 DNS 条目，我们仅在内部使用 `curl` 进行测试。

9. 运行以下命令测试 `test1.domain.com`。

```
curl test1.domain.com
```

![](img/00155.jpeg)

如你所见，对于 `test1.domain.com`，`HAproxy` 将请求定向到了 `hello-world` 应用容器。同理，`test2.domain.com` 将被定向到 `wordpress1` 应用。