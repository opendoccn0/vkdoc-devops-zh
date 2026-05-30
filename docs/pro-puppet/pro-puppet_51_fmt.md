# 从客户端请求头中获取认证信息

```
SetEnvIf X-Client-Verify "(.*)" SSL_CLIENT_VERIFY=$1
SetEnvIf X-SSL-Client-DN "(.*)" SSL_CLIENT_S_DN=$1
```

在负载均衡的 Puppet master 配置中，认证信息通过客户端请求头从前端负载均衡器传递到后端工作进程。这种设计允许异构的前端和后端 HTTP 系统协同工作，只要后端 HTTP 服务器能够读取 Puppet agent 证书的通用名称并判断该证书当前是否有效。后端 HTTP 服务器从请求头中读取信息后，会将其设置到两个环境变量中，供 Puppet 引用。

前端负载均衡器配置中的第三个重要部分（见清单 4-14）指示 Apache 将所有请求路由到 Puppet master 虚拟主机池。该部分由 `ProxyPass`、`ProxyPassReverse` 和 `ProxyPreserveHost` 三行组成。这三个语句告诉监听端口 8140 的 Apache 虚拟主机，应将所有 Puppet agent 请求转发到名为 `balancer://puppetmaster` 的 Puppet master 工作单元池。

![image](img/sq.jpg) **提示** 你可以在线找到关于 `mod_proxy` 及更多配置选项的详细信息，访问 `http://httpd.apache.org/docs/2.0/mod/mod_proxy.html`。

## 测试负载均衡器配置

我们现在即将使用 Puppet agent 测试新的 Puppet master 配置。在此之前，需要确保每个虚拟主机将日志信息记录到明确定义的位置。这样，当 Puppet agent 请求经过前端负载均衡器到达后端工作单元虚拟主机时，你便可以追踪该请求。

为简化操作，我们通过在每个配置文件中添加 `ErrorLog` 和 `CustomLog` 配置选项，将每个虚拟主机的日志事件分开，如清单 4-18 所示。

**清单 4-18**。配置前端日志记录

```
ErrorLog /var/log/httpd/balancer_error.log
CustomLog /var/log/httpd/balancer_access.log combined
CustomLog /var/log/httpd/balancer_ssl_requests.log "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"
```

只需在 `VirtualHost` 块中插入三行即可启用前端的日志记录。每个进入 Puppet master 基础设施的请求都会经过前端虚拟主机，并记录到 `balancer_access.log` 文件中。

工作单元虚拟主机不处理 SSL 加密流量，因此只需在 `VirtualHost` 块中插入两行配置。每个路由到特定工作单元的请求都会被记录到该工作单元的访问日志文件中。在清单 4-19 中，我们包含了工作单元的 TCP 端口号，以唯一标识日志文件及相关的工作单元。

**清单 4-19**。配置工作单元日志记录

```
ErrorLog /var/log/httpd/puppetmaster_worker_error_1.log
CustomLog /var/log/httpd/puppetmaster_worker_access_1.log combined
.
.
.
ErrorLog /var/log/httpd/puppetmaster_worker_error_2.log
CustomLog /var/log/httpd/puppetmaster_worker_access_2.log combined
```

当前端负载均衡器和后端工作单元虚拟主机均已配置为记录到各自的日志文件后，你需要重启 Apache 并确保日志文件已正确创建，如清单 4-20 所示。

**清单 4-20**。重启 Apache 并检查 `/var/log/httpd` 目录

```
[root@pupept-master-1 /etc/httpd/conf.d]# service httpd restart
Stopping httpd:                                            [  OK  ]
Starting httpd:                                            [  OK  ]
[root@pupept-master-1 /var/log/httpd]# ls -l {balancer,puppetmaster}*.log
-rw-r--r-- 1 root root 0 July 14 15:36 balancer_access.log
-rw-r--r-- 1 root root 0 July 14 15:36 balancer_error.log
-rw-r--r-- 1 root root 0 July 14 15:36 balancer_ssl_requests.log
-rw-r--r-- 1 root root 0 July 14 15:36 puppetmaster_worker_access_1.log
-rw-r--r-- 1 root root 0 July 14 15:36 puppetmaster_worker_access_2.log
-rw-r--r-- 1 root root 0 July 14 15:36 puppetmaster_worker_error_1.log
-rw-r--r-- 1 root root 0 July 14 15:36 puppetmaster_worker_error_2.log
```

有了合适的日志文件后，你现在可以使用 `puppet agent` 测试带单个后端工作单元的负载均衡器，在此之前需先关闭一个工作单元。清单 4-21 展示了该测试。

**清单 4-21**。禁用一个工作单元并测试 Puppet

```
[root@pupept-master-1 /etc/httpd/conf.d]# mv puppetmaster_worker_1.conf puppetmaster_worker_1.disabled
root@localhost: ∼ > puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for puppet-client-1
Info: Applying configuration version '1373830011'
Notice: puppet is runnning
Notice: /Stage[main]//Node[default]/Notify[puppet is runnning]/message: defined 'message' as 'puppet is runnning'
Notice: Finished catalog run in 0.06 seconds
```

这里我们执行了 `puppet agent` 命令并从 Puppet master 获取了一个 catalog。Apache 负载均衡虚拟主机监听 `puppet.example.com` 的 8140 端口，接收了 Puppet agent 请求，将其转发到监听 18140 端口的后端 Puppet master 虚拟主机，然后将响应返回给 Puppet agent。

我们可以检查 Apache 日志来验证实际操作情况，如清单 4-22 和清单 4-23 所示。

**清单 4-22**。负载均衡器请求日志

```
[root@pupept-master-1 /etc/httpd/conf.d]# less /var/log/httpd/balancer_access.log
192.168.1.12 - - [14/Jul/2013:19:26:47 +0000] "GET /production/node/puppet-client-1?
HTTP/1.1" 200 3851 "-" "-"
192.168.1.12 - - [14/Jul/2013:19:26:49 +0000] "GET /production/file_metadatas/plugins?links=manage&checksum_type=md5&recurse=true&&ignore=---+%0A++-+%22.svn%22%0A++-+CVS%0A++-+%22.git%22
HTTP/1.1" 200 283 "-" "-"
192.168.1.12 - - [14/Jul/2013:19:26:51 +0000] "POST /production/catalog/puppet-client-1
HTTP/1.1" 200 978 "-" "-"
```

192.168.1.12 - - [14/Jul/2013:19:26:51 +0000] "PUT /production/report/puppet-client-1

HTTP/1.1" 200 14 "-" "-"

```

**清单 4-23**。第一个 Puppet master 工作单元请求日志

```

`[root@pupept-master-1 /etc/httpd/conf.d]# tail -f /var/log/httpd/balancer_error.log`

`[Sun Jul 14 19:26:47 2013] [error] (111)Connection refused: proxy: HTTP: attempt to connect to 127.0.0.1:18140 (127.0.0.1) failed`

`[Sun Jul 14 19:26:47 2013] [error] ap_proxy_connect_backend disabling worker for (127.0.0.1)`

`[root@pupept-master-1 /etc/httpd/conf.d]# less /var/log/httpd/puppetmaster_worker_access_1.log`

`127.0.0.1 - - [14/Jul/2013:19:26:47 +0000] "GET /production/node/puppet-client-1? HTTP/1.1" 200 3851 "-" "-"`

`127.0.0.1 - - [14/Jul/2013:19:26:51 +0000] "POST /production/catalog/puppet-client-1 HTTP/1.1" 200 978 "-" "-"`

```

在清单 4-22 中，你可以看到晚上 7:26 时传入的 Puppet agent catalog 请求。前端负载均衡器接收该请求，并根据清单 4-23 中 `balancer_error.log` 的显示，禁用了端口 18140 上的工作单元虚拟主机。这样 `balancer://puppetmaster` 池中还剩一个工作单元，它接收了该请求，如清单第二部分中 `puppetmaster_worker_access_1.log` 所示。最后，几秒钟后 Puppet agent 上传了 catalog run 报告。

然而，如果所有后端工作单元都被禁用，会发生什么呢？让我们来看看。为此，通过重命名配置文件来禁用 Puppet master 虚拟主机，如清单 4-24 所示。

**清单 4-24**。禁用 worker_2 并重启 Puppet

```

`[root@pupept-master-1 /etc/httpd/conf.d]# mv puppetmaster_worker_2.conf puppetmaster_worker_2.disabled`

`[root@pupept-master-1 /etc/httpd/conf.d]# service httpd restart`

`Stopping httpd:                                            [  OK  ]`

`Starting httpd:                                            [  OK  ]`

```

然后再次运行 `puppet agent`（清单 4-25）。

**清单 4-25**。测试 `puppet agent` 命令

```

`root@localhost: ∼ > puppet agent --test`

`Warning: Unable to fetch my node definition, but the agent run will continue:`

`Warning: Error 503 on SERVER: <!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">`

`<html><head>`

`<title>503 Service Temporarily Unavailable</title>`

`</head><body>`

`...`

```

我们发现，当后端 Puppet master 工作虚拟主机不可用时，Puppet agent 会收到错误 503。前端负载均衡器会遍历其 `puppetmaster_proxy.conf` 文件中 `Proxy balancer://puppetmaster` 部分定义的后端工作进程列表。由于找不到可用的后端工作进程，前端会向客户端返回 HTTP 错误代码 503“服务暂时不可用”。该 HTTP 错误代码也会出现在前端负载均衡器的错误日志文件中（列表 4-26）。

**列表 4-26**. Apache 前端负载均衡器错误日志

```

`root@pupept-master-1 /etc/httpd/conf.d]# tail -f /var/log/httpd/balancer_error.log`

`[Sun Jul 14 19:39:02 2013] [error] (111)Connection refused: proxy: HTTP: attempt to connect to`

`127.0.0.1:18141 (127.0.0.1) failed`

`[Sun Jul 14 19:39:02 2013] [error] ap_proxy_connect_backend disabling worker for (127.0.0.1)`

`[Sun Jul 14 19:39:03 2013] [error] (111)Connection refused: proxy: HTTP: attempt to connect to`

`127.0.0.1:18141 (127.0.0.1) failed`

`[Sun Jul 14 19:39:03 2013] [error] ap_proxy_connect_backend disabling worker for (127.0.0.1)`

`[Sun Jul 14 19:39:03 2013] [error] (111)Connection refused: proxy: HTTP: attempt to connect to`

`127.0.0.1:18140 (127.0.0.1) failed`

`[Sun Jul 14 19:39:03 2013] [error] ap_proxy_connect_backend disabling worker for (127.0.0.1)`

```

现在你已经看到了一个没有任何后端主控机工作的场景，让我们将两个工作进程都重新上线（列表 4-27）。

**列表 4-27**. 启用两个工作进程

```

`[root@pupept-master-1 /etc/httpd/conf.d]# mv puppetmaster_worker_1.disabled puppetmaster_worker_1.conf`

`[root@pupept-master-1 /etc/httpd/conf.d]# mv puppetmaster_worker_2.disabled puppetmaster_worker_2.conf`

`[root@pupept-master-1 /etc/httpd/conf.d]# service httpd restart`

`Stopping httpd:                                            [  OK  ]`

`Starting httpd:                                            [  OK  ]`

```

现在，两个后端 Puppet master 虚拟主机都已上线并可以响应请求。你可以使用 `passenger-status` 命令检查 Passenger 已启动的 Ruby 进程状态。它显示了当 Puppet agent 请求被路由到后端工作虚拟主机时，由 Passenger 启动的 Puppet master 进程 ID（参见列表 4-28）。

**列表 4-28**. `passenger-status` 命令

```

`[root@puppet-master-1 ∼]# passenger-status`

`Version : 4.0.10`

`Date    : Mon Jul 15 17:47:42 +0000 2013`

`Instance: 3153`

`----------- General information -----------`

`Max pool size : 2`

`Processes     : 2`

`Requests in top-level queue : 0`

`----------- Application groups -----------`

`/usr/share/puppet/rack/puppetmasterd_18141#default:`

`  App root: /usr/share/puppet/rack/puppetmasterd_18141`


Requests in queue: 0

* PID: 3249    Sessions: 0       Processed: 9       Uptime: 12h 26m 55s

  CPU: 0%      Memory  : 57M     Last used: 3m 53s

`/usr/share/puppet/rack/puppetmasterd_18140#default`:

App root: `/usr/share/puppet/rack/puppetmasterd_18140`

Requests in queue: 0

* PID: 3221    Sessions: 0       Processed: 10      Uptime: 12h 26m 57s

  CPU: 0%      Memory  : 57M     Last used: 3m 52s

你可以看到两个 Passenger 进程正在为前端提供服务。至此，我们已经配置了一个简单且可扩展的 Puppet master 实现。要进一步扩展，你现在需要做的就是按照这些步骤的子集，将额外的后端工作进程添加到配置和进程池中。

我们还选择在同一系统上配置前端和后端虚拟主机，这从每个后端配置文件和前端虚拟主机的 Proxy 部分中都使用了 `127.0.0.1` 可以看出。选择将所有工作进程运行在同一主机上，大大简化了连接新 Puppet agent 节点时 SSL 证书的签名流程。正如本章前面所述，在颁发新客户端证书的 Puppet master 系统之间，序列号和证书吊销列表必须保持同步。在下一节中，你将看到如何管理独立系统上的后端工作进程。

为了完成这个示例，让我们在一个完全不同的主机上启动一个 Puppet master 工作进程。这个主机和负载均衡器主机（分别是`puppet-master-2`和`puppet-master-1`）之间将进行未加密通信，因此你应该相应地设计你的网络架构。如果无法做到这一点，使用 IPsec 或 stunnel 构建安全的点对点隧道是一个不错的选择。像本章开头那样配置`puppet-master-2`，即作为在 Rack/Passenger/Apache 下运行的单一主机 Puppet master。脚本`build-puppetmaster-centos.sh`（可在其他补充材料中找到）将简化此过程。在`puppet-master-2`上，将`/etc/httpd/conf.d/puppetmaster.conf`的配置更改为列表 4-29 所示的内容。

**列表 4-29** Puppet master 2 的`puppetmaster.conf`文件

```
[root@puppet-master-2 /etc/httpd/conf.d]# cat /etc/httpd/conf.d/puppetmaster.conf

LoadModule passenger_module /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10/buildout/apache2/mod_passenger.so

PassengerRoot /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10

PassengerRuby /usr/bin/ruby
```
