# 从客户端请求头中获取认证信息

```
SetEnvIf X-Client-Verify "(.*)" SSL_CLIENT_VERIFY=$1
SetEnvIf X-SSL-Client-DN "(.*)" SSL_CLIENT_S_DN=$1
PassengerEnabled On
DocumentRoot /usr/share/puppet/rack/puppetmasterd_18140/public
<Directory  /usr/share/puppet/rack/puppetmasterd_18140>
   Options None
   AllowOverride None
   Order allow,deny
   allow from all
</Directory>
</VirtualHost>
```

请注意，`DocumentRoot` 已经改变。每个 Rack 应用都需要一个独立的 Rack 目录结构来运行。由于我们在同一台主机上放置了两个 Puppet master 应用以演示负载均衡，我们需要为每个应用创建目录（代码清单 4-15）。

**代码清单 4-15.** 为两个 Rack 环境创建目录

```
[root@pupept-master-1 ∼]# mkdir -p /usr/share/puppet/rack/puppetmasterd_18140/{public,tmp}
[root@pupept-master-1 ∼]# cp /usr/share/puppet/rack/puppetmasterd/config.ru /usr/share/puppet/rack/puppetmasterd_18140/config.ru
[root@pupept-master-1 ∼]# chown puppet /usr/share/puppet/rack/puppetmasterd_18140/config.ru
```

这里我们依赖于最初设置 Puppet 在 Passenger 下运行时留下的 `config.ru` 文件。如果您没有执行该步骤，请按照本章前面的代码清单 4-8 所示创建该文件。

同样关键的是，`config.ru` 文件必须由 `puppet` 用户所有，因为此参数决定了 Puppet master 进程的运行用户。

![image](img/sq.jpg) **注意** 后端工作进程正在监听本地接口 `127.0.0.1`。这可以防止网络系统访问未加密的纯文本后端工作虚拟主机。在生产部署中，后端虚拟主机通常与前端负载均衡器位于不同的机器上。必须注意确保未加密流量的安全与防护。通常，后端虚拟主机不应接受来自除前端负载均衡器之外的任何机器的连接。

第四步，重复步骤 3 的操作，确保将所有出现的数字 `18140` 修改为 `18141`。您将创建的文件是 `/etc/httpd/conf.d/puppetmaster_worker_2.conf`，并且需要修改其中的四行指令，即 `Listen`、`Virtualhost`、`DocumentRoot` 和 `Directory` 指令。

## 前端负载均衡器配置详情

在配置好第一个后端 Puppet master 工作进程后，我们需要配置前端虚拟主机。该前端虚拟主机将执行以下任务：

1.  终止 SSL 连接。
2.  认证客户端请求。
3.  在客户端请求头中设置认证信息。
4.  将请求转发给可用的后端工作进程之一。

前端负载均衡器的配置文件（代码清单 4-14）与原始的 Apache Passenger 配置文件非常相似，只是增加了一个反向代理配置段，并移除了 Passenger 和 Rack 的配置段。

代码清单 4-14 中的前端负载均衡器配置文件与代码清单 4-4 中的独立 Apache Puppet master 配置有三个主要区别。在负载均衡器虚拟主机配置的顶部，`Proxy` 配置段中定义了一个后端虚拟主机池。请注意，尽管到目前为止我们只配置了监听 `18140` 端口的一个虚拟主机，但列表中列出了两个虚拟主机：端口 `18140` 和端口 `18141`。

前端负载均衡器的部分职责是确定每个后端工作进程是否在线并可供处理请求。由于目前还没有工作虚拟主机在端口 `18141` 上可用，前端虚拟主机将自动将 `http://127.0.0.1:18141` 从轮换中移除，直到它变为可用。除非所有后端工作虚拟主机都被标记为离线，否则 Puppet agent 节点不会看到错误消息。

除了定义后端工作虚拟主机列表外，`Proxy` 配置段还将该集合命名为 `balancer://puppetmaster`。当向后端系统添加额外的后端虚拟主机时，应使用 `Proxy` 配置段中的 `BalancerMember` 关键字列出它们。一旦列出，它们将自动被添加到监听 `8140` 端口的前端虚拟主机所使用的后端工作进程轮换中。

前端虚拟主机配置文件的第二个重要部分是三条 `RequestHeader` 指令。这三条配置语句用于配置前端负载均衡器，以设置包含认证信息的三条客户端请求头。当后端 Puppet master 虚拟主机从负载均衡器接收到客户端请求时，它将检查这些客户端请求头，并根据其内容设置环境变量。Puppet master 进程在授权 Puppet agent 请求时将参考这些环境变量。

对于运行在 `mail.pro-puppet.com` 上的 Puppet agent，用于认证的客户端请求头如代码清单 4-16 所示。

**代码清单 4-16.** Puppet agent 认证与授权请求头

```
X-SSL-Subject: /CN=mail.pro-puppet..com
X-Client-DN: /CN=mail.pro-puppet.com
X-Client-Verify: SUCCESS
```

`X-SSL-Subject` 和 `X-Client-DN` 请求头包含相同的信息，即 Puppet agent 提交的已验证 SSL 证书中的通用名称。提供这两个头信息是为了支持除 Apache 之外的后端 HTTP 服务器。`X-Client-Verify` 请求头向后端工作进程指明负载均衡器是否能够验证客户端 SSL 证书的真实性。如果客户端证书由受信任的 CA 签名、不在证书吊销列表中且未过期，则此值在 Apache 中将为 `SUCCESS`。

在客户端请求头中设置的信息直接对应于在后端 Puppet master 虚拟主机中配置的 `SetEnvIf` 配置指令。我们可以在 `代码清单 4-17` 中配置的 `/etc/httpd/conf.d/puppetmaster_worker_1.conf` 中看到这些指令。

**代码清单 4-17.** 设置 Apache 环境变量

```
```