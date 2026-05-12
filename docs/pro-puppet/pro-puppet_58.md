# NOTE the use of cleartext unencrypted HTTP
<Proxy balancer://puppetmaster>
  BalancerMember http://127.0.0.1:18140
  BalancerMember http://127.0.0.1:18141
  BalancerMember http://192.168.1.11:8140
</Proxy>
...
```

这里，`puppet-master-2`的 IP 地址是 192.168.1.11，它已被添加到其他平衡成员旁边。

最后，我们可以在两台服务器上重启 Apache 守护进程，并尝试使用客户端进行连接（列表 4-31）。

**列表 4-31**. 重启 httpd
```


```bash
[root@puppet-master-2 ∼]# service httpd restart
停止 httpd：                                                [  OK  ]
启动 httpd：                                                [  OK  ]

[root@puppet-master-1 ∼]# service httpd restart
停止 httpd：                                                [  OK  ]
启动 httpd：                                                [  OK  ]

root@puppet-client-1: ∼ > puppet agent --test
信息：检索插件
信息：为 puppet-client-1 缓存目录
信息：应用配置版本 '1373865649'
注意：puppet 正在运行
注意：/Stage[main]//Node[default]/Notify[puppet is runnning]/message：将 'message' 定义为 'puppet is runnning'
注意：目录运行在 0.05 秒内完成
```

我们可以查看负载均衡器上的日志，确认外部工作节点已加入集群（清单 4-32）。

**清单 4-32. Puppet 日志**

```bash
[root@puppet-master-1 ∼]# tail -f /var/log/httpd/balancer_
balancer_access.log        balancer_error.log         balancer_ssl_requests.log
[root@puppet-master-1 ∼]# tail -f /var/log/httpd/balancer_access.log
192.168.1.12 - - [15/Jul/2013:04:49:54 +0000] "POST /production/catalog/ puppet-client-1.hsd1.or.comcast.net HTTP/1.1" 200 978 "-" "-"
192.168.1.12 - - [15/Jul/2013:04:49:54 +0000] "PUT /production/report/ puppet-client-1.hsd1.or.comcast.net HTTP/1.1" 200 14 "-" "-"
192.168.1.12 - - [15/Jul/2013:05:18:46 +0000] "GET /production/node/ puppet-client-1.hsd1.or.comcast.net? HTTP/1.1" 200 3851 "-" "-"
192.168.1.12 - - [15/Jul/2013:05:18:47 +0000] "GET /production/file_metadatas/plugins?links=manage&checksum_type=md5&recurse=true&&ignore=---+%0A++-+%22.svn%22%0A++-+CVS%0A++-+%22.git%22 HTTP/1.1" 200 283 "-" "-"
```

![image](img/sq.jpg) **注意** 每个 Puppet 主服务器都有自己的`/etc/puppet/modules`和`/etc/puppet/manifests`目录。这两个目录在两台主机上包含相同的文件至关重要。可以调整第 3 章中描述的动态环境工作流和脚本来自动完成此操作。其他解决方案包括在两台主机上使用 NFS 挂载，或者在其中一个 Puppet 主服务器上运行由`inotify`触发的`rsync`。

## 进一步扩展

到目前为止，在本章中，你已经将 Puppet 主服务器服务配置为独立的 Apache 虚拟主机。为了水平扩展 Puppet 主服务器系统，你配置了多个 Apache 虚拟主机，它们协同工作在反向代理负载均衡器之后。接着，你在代理之后添加了一个外部 Puppet 主服务器以进一步提高容量。由于第二个 Puppet 主服务器仅处理第一个 Puppet 主服务器之后的请求，它提高了性能，但并未增加可用性。要达到具有高可用性 Puppet 工作节点的程度，我们需要构建更多的基础设施。我们需要平衡 Puppet 主服务器工作节点，使它们对等且冗余。这意味着将它们置于同一个代理之后，并将 Puppet CA 服务外部化到另一台主机上。最终，我们将为 Puppet CA 服务构建冗余。

## Puppet 证书颁发机构服务外部化

当一个单一的 Puppet 主服务器作为所有 Puppet 请求的端点时，无论是 CA 流量还是常规流量，CA 服务的配置都很简单。要消除这个单点故障，复杂性必然会增加。我们将把 Puppet CA 服务迁移到一个新的主机上，实际上是一对提供高可用性的主机。

我们将向你展示如何使用热（活动）备用 CA 模型来保持证书数据同步。这种架构允许你将所有 Puppet CA 数据保存在一个地方，从而最大限度地减少维护 Puppet 主服务器基础设施所需的工作（参见图 4-2）。

![9781430260400_Fig04-02.jpg](img/9781430260400_Fig04-02.jpg)

**图 4-2. Puppet agent HTTPS 负载均衡**

为此，你需要配置一个第二系统来定期同步 Puppet CA 文件。如果活动的 Puppet CA 系统离线，前端负载均衡器会自动将证书请求重定向到热备用系统。通过保持 CA 同步，热备用系统将准备好为新的主机提供证书签名请求。

热备用模型要求前端的 Apache 负载均衡器将所有来自所有 Puppet agent 节点的证书请求重定向到一组特定的 Puppet 主服务器工作节点。我们将演示如何做到这一点，并展示如何测试新配置。最后，我们将展示如何使主 Puppet CA 下线进行维护，以及如何重新上线，包括处理 Puppet agent 已将证书请求提交给热备用系统的情况。

## Puppet CA 工作节点配置

构建高可用性 Puppet 证书颁发机构系统的第一步是再构建两台具有 Puppet/Rack/Passenger/Apache 堆栈的主机。我们将这两台新主机分别称为`puppet-ca-1`和`puppet-ca-2`。你可以再次按照本章前面的说明进行操作，或者运行补充材料中包含的脚本。之后，我们可以将它们配置为我们现有 Puppet 基础设施的 CA 服务器。首先清除现有的 SSL 文件以确保一个干净的起始点，如 清单 4-33 所示。

**清单 4-33. 清除 Puppet SSL 文件**

```bash
[root@puppet-ca-1 ∼]# rm -fr /var/lib/puppet/ssl
[root@puppet-ca-2 ∼]# rm -fr /var/lib/puppet/ssl
```

我们这样做是为了确保初始设置中的任何内容都不会泄漏到我们正在设置的新配置中。

## 为 CA 主机创建端点证书

使用`puppet agent`命令生成一个证书（清单 4-34），并由当前的 CA 服务器进行签名。这是 Puppet CA 服务器将用作其 SSL 端点的证书。

**清单 4-34. 为`puppet-ca-2`创建并签署证书**

```bash
[root@puppet-ca-2 ∼]# rm -fr /var/lib/puppet/ssl/
[root@puppet-ca-2 ∼]# puppet agent --test
信息：为 puppet-ca-2.pro-puppet.com 创建一个新的 SSL 密钥
信息：缓存 ca 的证书
信息：为 puppet-ca-2.pro-puppet.com 创建一个新的 SSL 证书请求
信息：证书请求指纹 (SHA256)：23:89:D3:02:D5:09:C4:DD:AF:CC:18:E3:EF:39:8E:2C:BC:
FB:48:47:63:84:2A:3B:C7:8D:2D:EE:41:A1:A8:D8
退出；未找到证书且 waitforcert 已禁用
[root@puppet-ca-2 ∼]#

[root@puppet-master-1 ∼]# puppet cert list
  "puppet-ca-2.pro-puppet.com" (SHA256) 23:89:D3:02:D5:09:C4:DD:AF:CC:18:E3:EF:39:8E:2C:BC:FB:48:47:63:84:2A:3B:C7:8D:2D:EE:41:A1:A8:D8
[root@puppet-master-1 ∼]# puppet cert sign puppet-ca-2.pro-puppet.com
注意：已签署 puppet-ca-2.pro-puppet.com 的证书请求
注意：正在删除文件 Puppet::SSL::CertificateRequest puppet-ca-2.pro-puppet.com 在 '/var/lib/puppet/ssl/ca/requests/puppet-ca-2.pro-puppet.com.pem'

[root@puppet-ca-2 ∼]# service httpd restart
停止 httpd：                                                [失败]
启动 httpd：                                                [  OK  ]
```

对`puppet-ca-1`执行相同操作。

## 将 CA 数据同步到 CA 主机

将 SSL 目录从`puppet-master-1`复制到`puppet-ca-1`和`puppet-ca-2`，如 清单 4-35 所示。

**清单 4-35. 复制 SSL 目录**



```text
[root@puppet-master-1 ∼]# `rsync -PHaze ssh /var/lib/puppet/ssl/ca puppet-ca-1:/var/lib/puppet/ssl/`
sending incremental file list
ca/
ca/ca_crl.pem
        1023 100%    0.00kB/s    0:00:00 (xfer#1, to-check=14/16)
ca/ca_crt.pem
        1903 100%    1.81MB/s    0:00:00 (xfer#2, to-check=13/16)
ca/ca_key.pem
        3243 100%    1.03MB/s    0:00:00 (xfer#3, to-check=12/16)
ca/ca_pub.pem
         775 100%  151.37kB/s    0:00:00 (xfer#4, to-check=11/16)
ca/inventory.txt
         768 100%  125.00kB/s    0:00:00 (xfer#5, to-check=10/16)
ca/serial
           4 100%    0.49kB/s    0:00:00 (xfer#6, to-check=9/16)
ca/private/
ca/private/ca.pass
          20 100%    1.95kB/s    0:00:00 (xfer#7, to-check=5/16)
ca/requests/
ca/signed/
ca/signed/puppet-client-1.pro-puppet.com.pem
        1931 100%  125.72kB/s    0:00:00 (xfer#10, to-check=2/16)
ca/signed/puppet-master-1.pro-puppet.com.pem
        2061 100%  125.79kB/s    0:00:00 (xfer#11, to-check=1/16)

sent 14064 bytes  received 256 bytes  3182.22 bytes/sec
total size is 17734  speedup is 1.24
[root@puppet-master-2 ∼]# `rsync -PHaze ssh /var/lib/puppet/ssl/ca puppet-ca-1:/var/lib/puppet/ssl/`

[root@puppet-ca-1 ∼]# `ls /var/lib/puppet/ssl/ca/`
total 44
drwxrwx--- 5 puppet 4096 Jul 15 04:49 .
drwxr-xr-x 3 root   4096 Jul 17 05:38 ..
-rw-rw-r-- 1 puppet 1023 Jul 14 18:35 ca_crl.pem
-rw-rw---- 1 puppet 1903 Jul 13 06:25 ca_crt.pem
-rw-rw---- 1 puppet 3243 Jul 13 06:25 ca_key.pem
-rw-r----- 1 puppet  775 Jul 13 06:25 ca_pub.pem
-rw-r--r-- 1 puppet  768 Jul 15 04:49 inventory.txt
drwxrwx--- 2 puppet 4096 Jul 13 06:25 private
drwxr-xr-x 2 puppet 4096 Jul 15 04:49 requests
-rw-r--r-- 1 puppet    4 Jul 15 04:49 serial
drwxrwx--- 2 puppet 4096 Jul 15 04:49 signed
[root@puppet-ca-2 ∼]# `ls /var/lib/puppet/ssl/ca/`
```

再次强调，理解使用 `rsync` 命令时尾部斜杠的含义至关重要。我们在此所做的，是将 `puppet-master-1` 中的 `/var/lib/puppet/ssl/ca` 文件夹放入 `puppet-ca-1` 和 `puppet-ca-2` 的 `/var/lib/puppet/ssl` 文件夹中，然后使用 `ls` 工具验证操作是否正确。

## 在 CA 主机上配置 Apache

接下来，我们需要修改 `/etc/httpd/conf.d/puppetmaster.conf` 文件，使其指向正确的 `SSLCertificateFile` 和 `SSLCertificateKeyFile`；同样，这些文件是在我们运行 `puppet master` 时生成的，位于 `/var/lib/puppet/ssl/` 目录下。我们还需要设置 `SSLProxyEngine` 变量，并注释掉或删除在将请求传递到 Rack 之前设置证书验证标头的行，如清单 4-36 所示。

***清单 4-36***.  `puppet-ca-2` 的 `/etc/httpd/conf.d/puppetmaster.conf` 文件

```
LoadModule passenger_module /usr/lib/ruby/gems/1.8/gems/passenger-4.0.8/buildout/apache2/mod_passenger.so
PassengerRoot /usr/lib/ruby/gems/1.8/gems/passenger-4.0.8
PassengerRuby /usr/bin/ruby

# And the passenger performance tuning settings:
PassengerHighPerformance On
# Set this to about 1.5 times the number of CPU cores in your master:
PassengerMaxPoolSize 6
# Recycle master processes after they service 1000 requests
PassengerMaxRequests 1000
# Stop processes if they sit idle for 10 minutes
PassengerPoolIdleTime 600

Listen 8140
<VirtualHost *:8140>
    SSLEngine On

# Only allow high security cryptography. Alter if needed for compatibility.
    SSLProtocol             All -SSLv2
    SSLCipherSuite          HIGH:!ADH:RC4+RSA:-MEDIUM:-LOW:-EXP
    SSLCertificateFile      /var/lib/puppet/ssl/certs/puppet-ca-1.pro-puppet.com.pem
    SSLCertificateKeyFile   /var/lib/puppet/ssl/private_keys/puppet-ca-1.pro-puppet.com.pem
    SSLCertificateChainFile /var/lib/puppet/ssl/ca/ca_crt.pem
    SSLCACertificateFile    /var/lib/puppet/ssl/ca/ca_crt.pem
    SSLCARevocationFile     /var/lib/puppet/ssl/ca/ca_crl.pem
    SSLVerifyClient         optional
    SSLVerifyDepth          1
    SSLOptions              +StdEnvVars +ExportCertData

# These request headers are used to pass the client certificate
    # authentication information on to the puppet master process
    #RequestHeader set X-SSL-Subject %{SSL_CLIENT_S_DN}e
    #RequestHeader set X-Client-DN %{SSL_CLIENT_S_DN}e
    #RequestHeader set X-Client-Verify %{SSL_CLIENT_VERIFY}e

PassengerEnabled On
    DocumentRoot /usr/share/puppet/rack/puppetmasterd/public/
    <Directory /usr/share/puppet/rack/puppetmasterd/>
        Options None
        AllowOverride None
        Order Allow,Deny
        Allow from All
    </Directory>
</VirtualHost>
```

再次说明，您的 Passenger 版本无疑会与本示例配置中的不同。与 Puppet master 服务相比，Puppet 证书服务非常轻量，因此调整 Passenger 并非必要，但您也可以根据托管该服务的机器性能来设置池大小。Puppet CA 服务可以轻松地在单线程的现代机器上运行。

![image](img/sq.jpg) **提示** 两个主机在 `/var/lib/puppet/ssl/ca` 目录中拥有相同的文件，但每个主机也有自己唯一的证书和密钥。

现在，我们应该重启 Apache 服务以确保更改生效，但此时 `puppet-master-1` 上运行的 HTTPS 反向代理尚未配置为将任何请求路由到这两个 Puppet CA 工作节点。

## 配置负载均衡器以在高可用配置中使用外部 CA

现在，我们需要配置前端负载均衡器，将所有与证书相关的请求重定向到新的 CA 服务器。我们将 `puppet-ca-1` 配置为默认 CA，`puppet-ca-2` 配置为热备 CA。将清单 4-37 中所示的配置放入 `/etc/httpd/conf.d/puppetmaster_proxy.conf` 文件中。

***清单 4-37***.  来自 `/etc/httpd/conf.d/puppetmaster_proxy.conf` 的备用 Puppet CA 负载均衡器配置片段

```
...
<Proxy balancer://puppetmasterca>
  # Puppet CA 活动工作节点
  BalancerMember https://puppet-ca-1:8140
  # Puppet CA 热备节点
  BalancerMember https://puppet-ca-2:8140 status=+H
</Proxy>
...
```

如清单 4-37 所示，新的 `Proxy` 部分配置了负载均衡器：当请求发送到名为 `puppetmasterca` 的均衡器时，先连接 `https://puppet-ca-1:8140`，然后连接 `https://puppet-ca-2:8140`。选项 `status=+H` 告知前端第二个成员是热备节点。

配置好后端 Puppet CA 工作节点后，现在必须配置负载均衡器，以便将证书请求（且仅限证书请求）路由到这两个工作节点。此配置清单将放入主 Apache 前端虚拟主机块中，如清单 4-38 所示。

***清单 4-38***.  负载均衡器证书请求路由配置

```
# ProxyPass 指令的顺序很重要
# 将所有 Puppet agent 的 CA 请求指向一组特定的工作节点。
ProxyPassMatch ^(/.*?)/(certificate.*?)/(.*)$ balancer://puppetmasterca
ProxyPassReverse ^(/.*?)/(certificate.*?)/(.*)$ balancer://puppetmasterca
# 将所有其他 Puppet agent 请求指向默认的工作节点组。
 ProxyPass / balancer://puppetmaster/
 ProxyPassReverse / balancer://puppetmaster/
 ProxyPreserveHost On
```

在此，我们配置了负载均衡器，使其处理匹配特定模式（表明与证书相关）的请求。我们配置负载均衡器将这些请求定向到名为 `balancer://puppetmasterca` 的工作节点组，该组在清单 4-38 中定义。使用这组工作节点可确保：如果 `puppet-ca-1` 在线，负载均衡器会将请求发送到该节点；如果 `puppet-ca-1` 宕机，则发送到 `puppet-ca-2`；如果两者都不可用，则返回 HTTP 状态码 503 “服务暂时不可用”。



`ProxyPassMatch`指令配置一个正则表达式，用于匹配 Puppet agent 请求 URI 中的内容。在此案例中，我们将包含证书的 URI 配置在第二个路径元素中作为匹配项。这确保了无论环境或 Puppet agent 名称如何，证书请求都能被正确路由。

在`puppet-ca-1`和`puppet-ca-2`上配置完两个后端 Puppet CA 工作节点虚拟主机后，需要在`puppet-master-1`上重启 Apache，如清单 4-39 所示。

***清单 4-39***. 重启 Apache

```
# service httpd restart
Stopping httpd:                                            [  OK  ]
Starting httpd:                                            [  OK  ]
```

测试高可用 CA 配置

让我们用一个名为`puppet-client-2.pro-puppet.com`的新系统来测试新配置，如清单 4-40 所示。

***清单 4-40***. 运行`puppet agent`以生成新的客户端证书

```
root@puppet-client-2: ∼ > puppet agent --test
Info: Creating a new SSL key for puppet-client-2.pro-puppet.com
Info: Caching certificate for ca
Info: Creating a new SSL certificate request for puppet-client-2.pro-puppet.com
Info: Certificate Request fingerprint (SHA256): 16:61:3D:A6:06:24:59:F4:15:06:B2:57:52:59:6A:33:85:23:C4:24:D8:B3:E3:E5:C0:90:96:5A:20:FA:C5:5D
Exiting; no certificate found and waitforcert is disabled
```

一旦新的 Puppet agent 创建了证书签名请求并提交给负载均衡器，我们可以检查 Apache 日志，确保 CA 请求被正确路由到监听端口 18142 的工作节点上。

在清单 4-41 中，你可以看到日志的第二行和第三行出现多个 HTTP 404 状态结果。Apache 返回 404 "Not Found"状态，因为 Puppet 节点`puppet-client-2.pro-puppet.com`是一个新节点，该系统没有已签名的证书或证书请求。直到我们使用`puppet cert --sign`命令签署新的证书请求，Puppet CA 工作节点会持续向`puppet-client-2.pro-puppet.com`上的 Puppet agent 返回 404 "Not Found"状态码。

***清单 4-41***. 因证书错误导致的 HTTP 404 状态结果

```
 [root@puppet-ca-1 ∼]# tail -f /var/log/httpd/access_log
192.168.8.10 - - [07/Aug/2013:11:04:18 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 200 1944 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:04:18 +0000] "GET /production/certificate_revocation_list/ca? HTTP/1.1" 200 1259 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:54:41 +0000] "GET /production/certificate/ca? HTTP/1.1" 200 1903 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:54:41 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 200 1944 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:07 +0000] "GET /production/certificate/ca? HTTP/1.1" 200 1903 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:08 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 404 57 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:08 +0000] "GET /production/certificate_request/puppet-client-2.pro-puppet.com? HTTP/1.1" 404 65 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:08 +0000] "PUT /production/certificate_request/puppet-client-2.pro-puppet.com HTTP/1.1" 200 4 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:08 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 404 57 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:55:08 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 404 57 "-" "-"
```

为了确保 Puppet agent 被路由到正确的工作系统，你需要签署新的证书请求（清单 4-42）。

***清单 4-42***. 签署客户端的证书请求

```
[root@puppet-ca-1 ∼]# puppet cert list
  "puppet-client-2.pro-puppet.com" (SHA256) 16:61:3D:A6:06:24:59:F4:15:06:B2:57:52:59:6A:33:85:23:C4:24:D8:B3:E3:E5:C0:90:96:5A:20:FA:C5:5D
[root@puppet-ca-1 ∼]# puppet cert sign puppet-client-2.pro-puppet.com
Notice: Signed certificate request for puppet-client-2.pro-puppet.com
Notice: Removing file Puppet::SSL::CertificateRequest puppet-client-2.pro-puppet.com at '/var/lib/puppet/ssl/ca/requests/puppet-client-2.pro-puppet.com.pem'
```

证书签署后，你可以再次在新节点上运行 Puppet agent，确保该 agent 能够从 master 下载其目录。由于客户端使用其证书进行客户端证书认证，这证明了从证书颁发机构到 Puppet master 再到客户端的证书链是正常运行的。清单 4-43

***清单 4-43***. 签署客户端的证书请求

```
root@puppet-client-2: ∼ > puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for puppet-client-2.pro-puppet.com
Info: Applying configuration version '1375876603'
Notice: puppet is runnning
Notice: /Stage[main]//Node[default]/Notify[puppet is runnning]/message: defined 'message' as 'puppet is runnning'
Notice: Finished catalog run in 0.04 seconds
```

你还可以再次检查日志（清单 4-44），确认现在 Puppet agent 拥有已签署的证书后，是否出现了 HTTP 状态码 200：

***清单 4-44***. 跟踪 Apache 访问日志

```
[root@puppet-ca-1 ∼]# tail -2 /var/log/httpd/access_log
192.168.8.10 - - [07/Aug/2013:11:59:58 +0000] "GET /production/certificate/puppet-client-2.pro-puppet.com? HTTP/1.1" 200 1944 "-" "-"
192.168.8.10 - - [07/Aug/2013:11:59:58 +0000] "GET /production/certificate_revocation_list/ca? HTTP/1.1" 200 1397 "-" "-"
```

你可以看到两条日志条目，分别对应 Puppet agent 下载其已签署证书和 Puppet CA 工作节点维护的证书撤销列表。两条记录均包含 HTTP 状态码 200 "OK"，表明 Puppet agent 已成功从 Puppet CA 传输了证书和撤销列表。

你还可以看到，活跃 Puppet CA 工作节点的访问日志中没有包含任何目录请求。检查两个负载均衡的 Puppet master 工作节点的访问日志，确保目录请求被正确路由到这两个系统（清单 4-45）。

***清单 4-45***. 跟踪 Apache Puppet Master 工作节点日志

```
[root@puppet-master-1 ∼]# tail -f /var/log/httpd/puppetmaster_worker_access_1.log
127.0.0.1 - - [07/Aug/2013:12:01:51 +0000] "GET /production/node/puppet-client-2.pro-puppet.com? HTTP/1.1" 200 2917 "-" "-"
127.0.0.1 - - [07/Aug/2013:12:01:51 +0000] "GET /production/file_metadatas/plugins?checksum_type=md5&links=manage&recurse=true&ignore=---+%0A++-+%22.svn%22%0A++-+CVS%0A++-+%22.git%22& HTTP/1.1" 200 283 "-" "-"
127.0.0.1 - - [07/Aug/2013:12:01:51 +0000] "POST /production/catalog/puppet-client-2.pro-puppet.com HTTP/1.1" 200 973 "-" "-"
127.0.0.1 - - [07/Aug/2013:12:01:52 +0000] "PUT /production/report/puppet-client-2.pro-puppet.com HTTP/1.1" 200 14 "-" "-"
```

请注意，目录请求仍然由前端负载均衡器定向到本地运行在`puppet-master-1`和远程`puppet-master-2`上的工作节点，而证书请求则被定向到`puppet-ca-1`上的活跃 Puppet CA 服务器。

至此，你已经配置了前端 HTTPS 负载均衡器，将所有证书相关请求定向到单个 Puppet CA 工作节点。这种重定向确保了证书撤销列表和`serial.txt`文件得到正确维护。

同步热备 Puppet CA 目录



既然证书请求已得到妥善处理，下一步就是配置热备 Puppet CA 工作节点。如果主 Puppet CA 工作节点发生故障，另一个工作节点应迅速接替响应证书请求的责任。我们将利用负载均衡器重定向请求的能力，以便快速故障转移到备份 Puppet CA 工作节点。

你已经配置了负载均衡器，将辅助工作节点作为热备使用，并在主工作节点离线时自动激活。接下来，你需要配置一个定时任务，以自动在主工作节点和辅助工作节点之间同步 CA 目录。最后，你将测试新配置，并执行故障转移和故障恢复回主 Puppet CA 工作节点的练习。

使用 `rsync` 将证书颁发机构目录从 `puppet-ca-1` 复制到热备服务器 (`puppet-ca-2`)。此命令也可以配置为 `cron` 任务或 `inotify` 钩子，以保持热备目录内容最新：

首先，移除辅助 CA 服务器 `puppet-ca-2` 上的 `ssl/ca` 目录：

```
[root@puppet-ca-2 ∼]# rm -fr /var/lib/puppet/ssl/ca/
```

然后将 `ca` 文件从 `puppet-ca-1` 复制过来，如清单 4-46 所示。

**清单 4-46**. 在 `ca` 文件上运行 `rsync`

```
[root@puppet-ca-1 ∼]# rsync -delete -PHaze ssh /var/lib/puppet/ssl/ca puppet-ca-2:/var/lib/puppet/ssl/
sending incremental file list
ca/
ca/ca_crl.pem
        1442 100%    0.00kB/s    0:00:00 (xfer#1, to-check=23/25)
ca/ca_crt.pem
        1903 100%    1.81MB/s    0:00:00 (xfer#2, to-check=22/25)
ca/ca_key.pem
        3243 100%    3.09MB/s    0:00:00 (xfer#3, to-check=21/25)
ca/ca_pub.pem
         775 100%  252.28kB/s    0:00:00 (xfer#4, to-check=20/25)
ca/inventory.txt
        1970 100%  480.96kB/s    0:00:00 (xfer#5, to-check=19/25)
ca/serial
           4 100%    0.78kB/s    0:00:00 (xfer#6, to-check=18/25)
ca/private/
ca/private/ca.pass
          20 100%    3.91kB/s    0:00:00 (xfer#7, to-check=14/25)
ca/requests/
ca/signed/
ca/signed/puppet-ca-1.pro-puppet.com.pem
        1935 100%  269.95kB/s    0:00:00 (xfer#10, to-check=11/25)
ca/signed/puppet-ca-2.pro-puppet.com.pem
        1935 100%  209.96kB/s    0:00:00 (xfer#12, to-check=9/25)
...
```

此 `rsync` 命令将主 CA 目录同步到备用 CA 目录，并删除存在于目标目录但源目录中不存在的所有文件。

现在，让我们创建一个每分钟执行一次的 `cron` 任务，以将文件从 `puppet-ca-1` 同步到 `puppet-ca-2`。这需要基于主机的信任或基于无密码 SSH 密钥的信任才能工作。请使用你的安全模型允许的任何同步系统。

```
[root@puppet-ca-1 ∼]# crontab -l
* * * * *  rsync -delete -PHaze ssh /var/lib/puppet/ssl/ca puppet-ca-2:/var/lib/puppet/ssl/ >/dev/null
```

这里使用 `rsync` 工具来同步两个目录的内容。`-delete` 标志确保删除目标中存在但源中不存在的文件。

## Puppet CA 热备

一旦证书数据同步完毕，你就可以测试 Puppet CA 服务器之间的故障转移。我们将停止主 CA 服务器上的 Apache。我们期望负载均衡器配置能够自动将证书请求重定向到热备服务器（清单 4-47）。

**清单 4-47**. 停止 Apache

```
[root@puppet-ca-1 ∼]# service httpd stop
Stopping httpd:                                            [  OK  ]
```

一旦主 Puppet CA 工作节点不可访问，你可以使用 `curl` 命令测试证书请求是否自动重定向到辅助工作节点，如清单 4-48 所示。

**清单 4-48**. 在 Puppet 主服务器上使用 `curl` 测试重定向

```
[root@puppet-master-1 ∼]# curl --silent -o /dev/null -D /dev/stdout -q -k -H "Accept: s"https://localhost:8140/production/certificate/ca
HTTP/1.1 200 OK
Date: Wed, 14 Aug 2013 08:57:14 GMT
Server: Apache/2.2.15 (CentOS)
X-Powered-By: Phusion Passenger 4.0.10
Content-Length: 1903
Status: 200 OK
Content-Type: text/plain; charset=UTF-8
Connection: close
```

你可以在日志中看到此 `curl` 的结果（清单 4-49 和 4-50）。

**清单 4-49**. 读取 Apache Balancer 日志

```
[root@puppet-master-1 ∼]# tail -f /var/log/httpd/balancer_error.log
[Wed Aug 14 08:57:14 2013] [error] (111)Connection refused: proxy: HTTPS: attempt to connect to 192.168.8.13:8140 (puppet-ca-1) failed
[Wed Aug 14 08:57:14 2013] [error] ap_proxy_connect_backend disabling worker for (puppet-ca-1)
```

**清单 4-50**. 读取 Apache Puppet Master Worker 访问日志

```
$ tail -n1 /var/log/httpd/puppetmaster_worker_access_18143.log
127.0.0.1 - - [04/Dec/2010:15:42:36 -0800] "GET /production/certificate/ca
HTTP/1.1" 200 839 "-" "curl/7.15.5 (x86_64-redhat-linux-gnu) libcurl/7.15.5
OpenSSL/0.9.8b zlib/1.2.3 libidn/0.6.5"

[root@puppet-ca-2 ∼]# tail -f /var/log/httpd/access_log
192.168.8.10 - - [14/Aug/2013:08:57:14 +0000] "GET /production/certificate/ca HTTP/1.1" 200 1903 "-" "curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.14.0.0 zlib/1.2.3 libidn/1.18 libssh2/1.4.2"
```

我们执行的第一条命令是一个标准的 `curl` HTTP 请求。我们未显示请求体内容，而是在标准输出上显示 HTTP 响应头。HTTP 头输出提供了响应状态的指示，任何非 200 状态都表示出错。

在请求 Puppet CA 证书后，你可以查看前端负载均衡器的错误日志文件，以了解请求是如何被处理的。正如预期的那样，负载均衡器无法将请求转发到主 Puppet CA 工作节点。负载均衡器正确地故障转移到热备 Puppet CA 工作节点，并将请求转发给了它。

查看 `puppet-ca-2` 的 `/var/log/httpd/access.log` 中的访问日志，我们可以看到传入的请求以及响应的 HTTP 200 “OK” 状态码。

现在，我们要确保在热备证书颁发机构处于活动状态时，我们仍然能够配置新的 Puppet 托管节点。转到一台新主机，我们进行一次测试运行，如清单 4-51 所示。

**清单 4-51**. 测试新代理

```
[root@puppet-client-3 ∼]# puppet agent --test
Info: Creating a new SSL key for puppet-client-3.pro-puppet.com
Info: Caching certificate for ca
Info: Creating a new SSL certificate request for puppet-client-3.pro-puppet.com
Info: Certificate Request fingerprint (SHA256): EA:F7:C1:6A:C8:91:3F:85:8D:1E:33:AA:AD:D7:9E:DC:CF:C3:70:1E:D5:01:94:2B:38:E7:11:19:FB:D6:27:EA
Exiting; no certificate found and waitforcert is disabled
```

第一次运行 Puppet 代理时，会生成一个新的证书请求并提交给 Puppet 主服务器（清单 4-52）。

**清单 4-52**. 列出待处理的证书队列

```
[root@puppet-ca-2 ∼]# puppet cert list
  "puppet-client-3.pro-puppet.com" (SHA256) EA:F7:C1:6A:C8:91:3F:85:8D:1E:33:AA:AD:D7:9E:DC:CF:C3:70:1E:D5:01:94:2B:38:E7:11:19:FB:D6:27:EA
```

由于主 Puppet CA 工作节点离线，我们期望在备用目录中看到待处理的证书请求（清单 4-53）。

**清单 4-53**. 在备用 Puppet CA 上签署 CSR



```
[root@puppet-ca-2 ∼]# puppet cert sign puppet-client-3.pro-puppet.com
Notice: Signed certificate request for puppet-client-3.pro-puppet.com
Notice: Removing file Puppet::SSL::CertificateRequest puppet-client-3.pro-puppet.com at '/var/lib/puppet/ssl/ca/requests/puppet-client-3.pro-puppet.com.pem'
```

最后，你可以在 `puppet-client-3` 上运行代理，以验证一切是否按预期工作（清单 4-54）。

**清单 4-54.** 测试 Puppet 功能

```
[root@puppet-client-3 ∼]# puppet agent --test
Info: Caching certificate for puppet-client-3.pro-puppet.com
Info: Caching certificate_revocation_list for ca
Info: Retrieving plugin
Info: Caching catalog for puppet-client-3.pro-puppet.com
Info: Applying configuration version '1376471067'
Notice: puppet is runnning
Notice: /Stage[main]//Node[default]/Notify[puppet is runnning]/message: defined 'message' as 'puppet is runnning'
Notice: Finished catalog run in 0.08 seconds
```

## 主 Puppet CA 故障恢复

现在，故障转移至辅助 CA 已经正常工作，新证书可以正常签署。让我们测试一下重新激活主 Puppet CA 工作节点的过程。当主工作节点重新上线时，负载均衡器会自动开始使用它，因此整个过程就变成了将辅助证书颁发机构同步回主 CA 目录的问题。你需要在重新激活 Apache 服务器以允许流量返回主证书颁发机构之前，同步这些变更。

与将主 CA 目录同步到备用位置的 `rsync` 命令类似，清单 4-55 中所示的 `rsync` 命令反转了方向，在通过主机防火墙重新启用主 CA 之前，将备用 CA 目录同步到主位置。

**清单 4-55.** 如何将备用 CA 通过 `rsync` 同步回主 CA

```
[root@puppet-ca-2 ∼]# rsync -delete -PHaze ssh /var/lib/puppet/ssl/ca puppet-ca-1:/var/lib/puppet/ssl/
sending incremental file list
ca/
ca/inventory.txt
        2058 100%    1.30MB/s    0:00:00 (xfer#1, to-check=21/27)
ca/serial
           4 100%    3.91kB/s    0:00:00 (xfer#2, to-check=20/27)
ca/requests/
ca/signed/
ca/signed/puppet-client-3.pro-puppet.com.pem
        1944 100%    1.85MB/s    0:00:00 (xfer#3, to-check=6/27)

sent 2553 bytes  received 106 bytes  759.71 bytes/sec
total size is 40852  speedup is 15.36

[root@puppet-ca-1 ∼]# service httpd start
Starting httpd:                                            [  OK  ]
```

你执行了两个简单的任务来重新激活主 Puppet CA 工作节点。首先，你在清单 4-55 中将 CA 目录从备用节点同步过来。请注意，自从热备用工作节点激活以来，有三个文件发生了变化。在你为 `puppet-client-3.pro-puppet.com` 签署证书请求时，这三个文件发生了更改。在同步 CA 目录后，你立即在主 Puppet CA 工作节点上启动了 Apache。

![image](img/sq.jpg) **注意** 当故障恢复到主 Puppet CA 工作节点时，证书请求仍被定向到热备用节点的短暂延迟。此延迟取决于负载均衡器轮询故障工作节点以检查其是否重新上线的频率。如果在 Puppet CA 切换上线期间处理了大量证书请求，建议将备用 CA 上的 CA 目录设置为对 `puppet` 用户和组只读，以防止同步后发生变更。

## 负载均衡备选方案

到目前为止，我们一直依赖使用 Apache 的 HTTP 负载均衡器来扩展 Puppet。然而，以下备选技术和实现也可以达到同样的效果：

*   DNS 轮询
*   DNS SRV 记录
*   TCP 负载均衡
*   IP 任播
*   无主 Puppet

现在我们来逐一审视它们。

### 使用 DNS 轮询进行负载均衡

我们也可以使用 DNS 轮询来轻松地将所有证书请求重定向并集中到单个 Puppet CA 工作节点上。

DNS 轮询通常用于将提供相同服务的一组工作进程集群化。在这种配置中，重定向到不同工作节点是在名称解析阶段完成的，而不是使用反向 HTTP 代理。因此，Puppet 主节点基础设施无法再根据客户端请求做出重定向决策。此外，如果某个特定的 Puppet 主工作节点离线，DNS 系统不会检查该工作节点的状态，因此，当一部分 Puppet 代理系统被定向连接到故障工作节点时，它们将收到超时错误。由于 DNS 轮询存在这些缺点，我们建议尽可能部署 HTTP 负载均衡来扩展 Puppet。

与我们的 HTTP 负载均衡一样，所有与证书相关的请求应整合到一个工作节点系统上，以减轻证书序列号和证书吊销列表在 Puppet CA 系统之间出现分歧的问题。为此，Puppet 代理支持配置一个不同于获取配置目录的 Puppet 主服务器的 Puppet CA 服务器。在使用 DNS 轮询配置 Puppet 时，建议在所需的 Puppet 主工作节点数量之外，再维护一个单一的 Puppet CA 工作节点。Puppet 代理配置应设置 `--ca_server` 配置选项，以绕过 DNS 轮询配置并直接联系相应的 Puppet CA 工作节点。

### 使用 DNS SRV 记录进行负载均衡

Puppet 目前支持使用 DNS SRV 记录作为一项实验性功能，允许客户端发现其 Puppet 主服务器和 Puppet CA 服务器。这可以用于在无限数量的主工作节点之间对 Puppet 代理进行负载均衡，并且可以实现 CA 服务与 Puppet 主服务的清晰分离。目前存在一些缺点；例如，SRV 记录只能在使用时排除硬编码的服务器名称。无法回退到 `puppet.conf` 中写入的服务器名称，也无法设置超时以在查找可能失败时提前退出。如果你有兴趣部署此解决方案，请查看 `docs.puppetlabs.com` 上的当前文档。

### 使用 TCP 负载均衡器进行负载均衡

本章示例的核心是使用 Apache 代理负载均衡器实现的。这意味着一个服务器创建一个 SSL 和 HTTP 端点，然后打开到另一个服务器或一组服务器的新连接。还有另一种负载均衡，即 TCP 负载均衡，它在 TCP/IP 协议栈的较低层级上运行。

在这种模型中，运行 HA proxy 的负载均衡器将终止来自 Puppet 客户端的所有 TCP 会话，然后打开到一组 Puppet 主工作节点的新 TCP 会话。SSL 在 Puppet 主工作节点上终止，整个对话是加密的，对 HA proxy 不可见。SSL 证书签名通过创建一个单独的 CA 服务器并填充客户端配置以设置 `caserver` 配置选项来处理。

在这种配置中，每个工作节点的 `puppetmaster.conf` 看起来与之前的 `puppet-master-1` 非常相似。清单 4-56 是一个来自运行 Passenger 3.x 的 Ubuntu 12.04 主机的 puppetmaster 配置文件。

**清单 4-56.** 用于 Ubuntu 12.04 上 HA-proxy 和 Passenger 3 的 Puppet 主工作节点 vhost

```
# you probably want to tune these settings
PassengerHighPerformance on
PassengerMaxPoolSize 12
PassengerPoolIdleTime 1500
# PassengerMaxRequests 1000
PassengerStatThrottleRate 120
RackAutoDetect Off
RailsAutoDetect Off

Listen 8140
```



本配置示例展示了 HA 代理的配置文件，并说明如何通过`dns_alt_names`实现 Puppet 主服务器的负载均衡。以下是排版后的内容：

```
<VirtualHost *:8140>
        SSLEngine on
        SSLProtocol -ALL +SSLv3 +TLSv1
        SSLCipherSuite ALL:!ADH:RC4+RSA:+HIGH:+MEDIUM:-LOW:-SSLv2:-EXP

SSLCertificateFile      /var/lib/puppet/ssl/certs/puppet-master-4.pro-puppet.com.pem
        SSLCertificateKeyFile   /var/lib/puppet/ssl/private_keys/puppet-master-4.pro-puppet.com.pem
        SSLCertificateChainFile /var/lib/puppet/ssl/certs/ca.pem
        SSLCACertificateFile    /var/lib/puppet/ssl/certs/ca.pem
        # 如果 Apache 对 CRL 上的无效签名报错，您可以尝试禁用
        # CRL 检查（注释掉下一行），但不建议这样做。
        SSLCARevocationFile     /var/lib/puppet/ssl/ca/ca_crl.pem
        SSLVerifyClient optional
        SSLVerifyDepth  1
        # 需要`ExportCertData`选项来支持代理证书过期警告
        SSLOptions +StdEnvVars +ExportCertData

# 如果使用负载均衡器或代理，则需要设置此标头
        RequestHeader unset X-Forwarded-For

RequestHeader set X-SSL-Subject %{SSL_CLIENT_S_DN}e
        RequestHeader set X-Client-DN %{SSL_CLIENT_S_DN}e
        RequestHeader set X-Client-Verify %{SSL_CLIENT_VERIFY}e

DocumentRoot /usr/share/puppet/rack/puppetmasterd/public/
        RackBaseURI /
        <Directory /usr/share/puppet/rack/puppetmasterd/>
                Options None
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>
</VirtualHost>
```

然后包含 HA 代理配置，该配置允许跨多个工作进程进行负载均衡（清单 4-57）。

**清单 4-57**. HA Proxy 配置

```
global
  chroot  /var/lib/haproxy
  daemon
  group  haproxy
  log  10.0.2.1 local0
  maxconn  4000
  pidfile  /var/run/haproxy.pid
  stats  socket /var/lib/haproxy/stats
  user  haproxy

defaults
  log  global
  maxconn  8000
  option  redispatch
  retries  3
  stats  enable
  timeout  http-request 10s
  timeout  queue 1m
  timeout  connect 10s
  timeout  client 1m
  timeout  server 1m
  timeout  check 10s

listen puppet
  bind 10.0.2.10:8140
  mode  tcp
  balance  source
  option  ssl-hello-chk
  timeout client  1000000
  timeout server  1000000
  server puppet-master-4.pro-puppet.com puppet-master-4.pro-puppet.com:8140  check
  server puppet-master-5.pro-puppet.com puppet-master-5.pro-puppet.com:8140  check
```

在此示例中，两个 Puppet 主工作进程（`puppet-master-4`和`puppet-master-5`）都在运行 Apache 和 Passenger。它们的证书已使用 DNS 替代名称`puppet.pro-puppet.com`签名。这意味着它们既可以在自己的身份下监听，也可以在`puppet.pro-puppet.com`的 IP 地址上监听。该 IP 地址在 DNS 中分配给`10.0.2.10`，由 HA 代理持有。由于流量在较低层级进行隧道传输，证书验证对代理而言是透明的。这意味着两个 Puppet 主服务器都需要能够识别为`puppet.pro-puppet.com`。实现这一目标的方法是使用额外的 DNS 名称（称为`dns_alt_names`）签署它们的证书。

首先，使用`--dns_alt_names`标志创建证书（通过`puppet agent --test`），如清单 4-58 所示。

**清单 4-58**. 在`puppet-master-5`上创建带有`dns_alt_name`的证书请求

```
root@puppet-master-5:∼# puppet agent --test --dns_alt_names=puppet,puppet.pro-puppet.com,puppet-master-5,puppet-master-5.pro-puppet.com
Info: Creating a new SSL key for puppet-master-5.testcorpn.lan
Info: Caching certificate for ca
Info: Creating a new SSL certificate request for puppet-master-5.testcorp.lan
Info: Certificate Request fingerprint (SHA256): FF:65:C9:F0:FF:4A:3B:2D:BA:6D:01:21:8E:6E:86:30:92:8F:BC:7B:B9:93:C5:0E:C3:20:66:06:D8:F6:AA:A7
Exiting; no certificate found and waitforcert is disabled
```

其次，列出 CA 服务器队列中待处理的证书（清单 4-59）。

**清单 4-59**. 在 Puppet CA 服务器上列出待处理的证书请求

```
[root@puppet-ca-1 ∼]# puppet cert list
  "puppet-master-5.testcorp.lan" (SHA256) FF:65:C9:F0:FF:4A:3B:2D:BA:6D:01:21:8E:6E:86:30:92:8F:BC:7B:B9:93:C5:0E:C3:20:66:06:D8:F6:AA:A7 (alt names: "DNS:puppet", "DNS:puppet-master-5", "DNS:puppet-master-5.testcorp.lan", "DNS:puppet-master-5.pro-puppet.com", "DNS:puppet.pro-puppet.com")
```

最后，使用`--allow-dns-alt-names`标志签署证书（清单 4-60）。

**清单 4-60**. 签署带有`dns_alt_names`的证书请求

```
[root@puppet-ca-1 ∼]# puppet cert sign puppet-master-5.testcorp.lan --allow-dns-alt-names
Notice: Signed certificate request for puppet-master-5.testcorp.lan
Notice: Removing file Puppet::SSL::CertificateRequest puppet-master-5.testcorp.lan at '/var/lib/puppet/ssl/ca/requests/puppet-master-5.testcorp.lan.pem'
```

## Anycast

在某些情况下，当存在多个数据中心或站点时，`anycast`是扩展和划分 Puppet 基础设施的一个选项。`anycast`服务通常用于需要最高正常运行时间的服务，例如 DNS。`anycasting`意味着在运行动态路由协议（如 BGP 或 OSPF）的主机上运行 Puppet 主服务器或负载均衡虚拟 IP。`Quagga`是在 Unix/Linux 系统上实现这些协议的常见守护进程。Linux 机器通过 BGP、OSPF 或其他路由协议链路，直接将 Puppet 运行的虚拟 IP 路由注入到数据中心核心路由器的路由表中。这可以在多个数据中心完成。所有指向该 Puppet IP 的 IP 流量将遵循最短成本路径，这意味着将连接到本地 Puppet 主服务器。如果该设备发生故障，BGP/OSPF 会话将终止，上游路由器将使用第二短成本路径，这意味着会查找另一个`anycasted`的 Puppet 主服务器。这是一个高级配置，应仅与您的网络团队密切配合执行。

## Masterless Puppet

使用 Puppet 基础设施进行大规模扩展的一种简单方法是在每台机器上运行 Puppet 独立客户端。Puppet 可以通过`cron`每小时运行一次，并使用本地代码来配置节点。挑战在于将代码推送到每台服务器。这可以通过 NFS 挂载或在运行`puppet agent`之前执行`git`拉取（或您版本控制系统的等效操作）来实现（清单 4-61）。

**清单 4-61**. 创建环境目录并克隆 Puppet 代码的生产签出版本

```
[root ∼ ]# mkdir -p /etc/puppet/environments/
[root environments]# git clone git@git.pro-puppet.com:puppet production
Cloning into 'production'...
done.
[root@pdxudev01 environments]# ls
production
```

清单 4-62 展示了我们创建的内容。

**清单 4-62**. 检查我们签出的 Puppet 代码



```[root@box1 /etc/puppet/environments]# find . | grep -v '.git'
.
./production
./production/data
./production/data/dev.yaml
./production/data/defaults.yaml
./production/data/box1.yaml
./production/data/global.yaml
./production/data/production.yaml
./production/manifests
./production/manifests/site.pp
./production/modules
./production/modules/mysql
./production/modules/mysql/manifests
./production/modules/mysql/manifests/init.pp
./production/modules/mysql/Modulefile
./production/modules/mysql/README
./production/modules/workstation
./production/modules/workstation/manifests
./production/modules/workstation/manifests/init.pp
./production/modules/workstation/Modulefile
./production/modules/workstation/README
./production/modules/ldap
./production/modules/ldap/manifests
./production/modules/ldap/manifests/init.pp
./production/modules/ldap/Modulefile
./production/modules/ldap/README
./production/modules/sudo
./production/modules/sudo/manifests
./production/modules/sudo/manifests/init.pp
./production/modules/sudo/Modulefile
./production/modules/sudo/README
```

我们需要使用 `grep -v` 来过滤掉 Git 目录，因为它们会干扰此处展示的结构。可以看到，一组清单（manifests）、一组模块（modules）以及一组 Hiera 数据都已被复制到了 `production` 目录中。Hiera 将在第 12 章中深入介绍；现在你只需要知道，Hiera 数据文件需要放置在 `data` 目录中。

这是一个很好的开始，但我们仍然需要一个相应的 `puppet.conf` 文件，如代码清单 4-63 所示。

***代码清单 4-63***.  适用于无 master 模式下 `box1.pro-puppet.com` 的`Puppet.conf`

```
[main]
    # Puppet 日志目录。
    # 默认值为 '$vardir/log'。
    logdir = /var/log/puppet

# Puppet PID 文件存放位置。
    # 默认值为 '$vardir/run'。
    rundir = /var/run/puppet

# SSL 证书存放位置。
    # 默认值为 '$confdir/ssl'。
    ssldir = $vardir/ssl
    certname = box1.pro-puppet.com
    modulepath = /etc/puppet/environments/$environment/modules
    manifests = /etc/puppet/environments/$environment/site.pp
```

请注意，我们在此处仍在设置 `certname`，并且应为每个独立主机设置唯一的值。有了这个配置文件，我们就可以首次运行 `puppet apply` 了（代码清单 4-64）。

***代码清单 4-64***.  手动运行 `puppet apply`

```
[root@box1 /e/p/environments]# puppet apply production/manifests/site.pp
Notice: /Stage[main]//Node[default]/Notify[puppet is runnning]/message: defined 'message' as 'puppet is runnning'
Notice: Finished catalog run in 0.09 seconds
```

但是 `site.pp` 长什么样呢？它看起来与有 master 模式下的 Puppet 完全相同（代码清单 4-65）。

***代码清单 4-65***.  用于无 master 模式 Puppet 的 `site.pp` 文件

```
[root@box1 /etc/puppet]# cat environments/production/manifests/site.pp

node 'box1.pro-puppet.com' {

class { 'mysql':
    databases => ['prod','staging','dev']
  }

class { 'sudo': }
}

node 'box2.pro-puppet.com' {

class { 'ldap':
    allow_connections => 'localonly',
  }

class { 'sudo': }
}

node 'box3.pro-puppet.com' {

class { 'workstation':
    roles => ['webdev', 'dba']
  }

class { 'sudo': }
}
```

Puppet 仍然通过 `certname` 来查找节点定义。

更进一步，如果我们想使用 Hiera，就需要为每个客户端创建一个 `hiera.yaml` 文件（代码清单 4-66）。

***代码清单 4-66***.  每个客户端所需的 `/etc/puppet/hiera.yaml` 文件

```
[root@box1 /etc/puppet]# cat hiera.yaml

:backends:
  - yaml
:hierarchy:
  - %{environment}/data/defaults
  - %{environment}/data/%{clientcert}
  - %{environment}/data/%{environment}
  - %{environment}/data/global

:yaml:
  :datadir:
    - /etc/puppet/environments/
```

这里的环境配置允许我们拥有感知环境的数据，正如我们在第 3 章中展示的那样。同样，Hiera 将在第 12 章中全面讨论。你读完本章后可以直接跳转到那里。

更进一步，你可能还想将无 master 模式下的 Puppet 连接到 PuppetDB 或 Dashboard。这虽然是可行的配置，但超出了本书的范围。我们最后需要的是一个用于触发 Puppet 运行的 `cron` 任务：

```
0 * * * * (cd /etc/puppet/environments/production && git pull && puppet apply /etc/puppet/environments/production/manifests/site.pp ) >/dev/null
```

在这个例子中，单个 Puppet 客户端在编译目录（catalog）和应用配置时，其自身就成了瓶颈。唯一的依赖是从 Git 服务器进行 Git 克隆，而扩展只读 Git 访问是相对简单的。

## 性能测量

目录检索时间是衡量一个或多个 Puppet master 性能的主要指标。目录编译是一个对 I/O、CPU 和内存消耗都非常大的过程。所有导入的清单都必须从文件系统中找到并读取，然后使用 CPU 和内存来解析和编译目录。为了测量这一过程，你可以使用一个简单的 `curl` 脚本定期获取已编译的目录。如果该命令耗时超过了环境的正常范围，则强烈表明需要为 Puppet master 基础设施增加更多容量。

利用配置 Apache 负载均衡器时设置的不加密 Puppet master 后端工作进程，你可以编写一个小脚本来测量节点 `test.example.com` 的目录编译时间。

为此，你需要了解目录请求的四个组成部分：

*   包含环境、目录和节点信息的 URI，用于获取目录
*   SSL 认证头
*   事实及其值的列表
*   一个告知 Puppet master 客户端接受哪些编码格式的头信息

所有这些信息都可以在 Apache 访问日志中找到（见代码清单 4-67）。事实列表很容易获取：正常运行 Puppet agent，然后检查 HTTP 访问日志，并将 URL 复制到一个脚本中即可。

***代码清单 4-67***.  基于 Apache 访问日志的 Curl URL

```
[root@puppet-master-1 ∼]# tail -f /var/log/httpd/balancer_access.log
192.168.8.12 - - [14/Aug/2013:10:14:50 +0000] "GET /production/node/puppet-client-4.pro-puppet.com? HTTP/1.1" 200 3842 "-" "-"
```

GET 动词后面的路径包含 `/production/node/puppet-client-4.pro-puppet.com`。这表示来自 production 环境、针对主机 `puppet-client-4.pro-puppet.com` 的目录请求。URL 的查询部分包含两条信息：事实列表的格式，以及事实列表本身。这些信息被编码在 URL 的 `facts_format` 和 `facts_query` 参数中。自 Puppet 3 起，这些参数已是可选的，因为默认情况下它们通过头部信息发送，但你仍然可以将它们附加到请求末尾以进行测试。要构造完整的 URL，请在代码清单 4-67 的 URL 前添加 `http://127.0.0.1:8141`，即 Apache worker 虚拟主机的地址。代码清单 4-68 展示了操作员用来测量目录编译时间的命令。

***代码清单 4-68***.  一个 `curl` 目录请求命令

```
[root@puppet-master-1 ∼]# time curl -v -H "Accept: pson, yaml" \
   -H "X-Client-DN: /CN=puppet-client-test.pro-puppet.com" \
   -H "X-Client-Verify: SUCCESS"  \
'http://127.0.0.1:18140/production/node/puppet-client-test.pro-puppet.com'
```



*   即将连接至 `127.0.0.1` 端口 `18140` (`#0`)
*   正在尝试 `127.0.0.1`... 已连接
*   已连接到 `127.0.0.1` (`127.0.0.1`) 端口 `18140` (`#0`)
> `GET /production/node/puppet-client-test.pro-puppet.com HTTP/1.1`
> `User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.14.0.0 zlib/1.2.3 libidn/1.18 libssh2/1.4.2`
> `Host: 127.0.0.1:18140`
> `Accept: pson, yaml`
> `X-Client-DN: /CN=puppet-client-test.pro-puppet.com`
> `X-Client-Verify: SUCCESS`
>
< `HTTP/1.1 200 OK`
< `Date: Thu, 15 Aug 2013 04:59:46 GMT`
< `Server: Apache/2.2.15 (CentOS)`
< `X-Powered-By: Phusion Passenger 4.0.8`
< `Content-Length: 103`
< `Status: 200 OK`
< `Connection: close`
< `Content-Type: text/pson`
<
*   正在关闭连接 `#0`
`{"document_type":"Node","data":{"environment":"production","name":"puppet-client-test.pro-puppet.com"}}`
`real    0m0.320s`
`user    0m0.002s`
`sys     0m0.005s`

将此命令放入脚本中，并在 Puppet master 工作节点上执行，可以让我们了解目录编译时间何时超出正常阈值。

## 分散时间（Splay Time）

与目录编译时间相关，当所有系统的时间同步，并配置为在特定时间通过 `cron` 守护进程运行时，Puppet agent 进程有时会出现“惊群”问题。目录编译过程非常消耗处理器资源，如果 Puppet master 在短时间内收到过多请求，系统可能会开始抖动并性能下降。

我们建议，当通过 `cron` 运行 Puppet agent 时，应引入一个小的随机分散时间，以确保并非所有 Puppet agent 节点都在完全相同的时刻请求其配置目录。`Example.com` 运营商遵循这一建议，并使用 清单 4-69 中展示的 Puppet agent 包装脚本来执行从 `cron` 启动的 Puppet agent。

**清单 4-69**. 用于分散 Puppet agent 请求时间的 Bash 脚本

```
#! /bin/bash
set -e
set -u
sleep $((RANDOM % 300))
exec puppet agent --no-daemonize --onetime
```

此 Shell 脚本中的 `sleep` 命令会导致 0 到五分钟的延迟。对于拥有数百个 Puppet agent 管理节点的环境，这种随机延迟将确保发往 Puppet Master 工作节点的传入请求在短时间内分散开来。当运行 `puppet agent` 守护进程时，`puppet.conf` 中的 `splay` 选项也能帮助避免惊群问题。

## 本章小结

在本章中，您以多种方式配置了 Puppet master 基础设施。具体来说，您将 Apache Web 服务器配置为反向 HTTPS 代理，用于处理传入的 Puppet agent 管理节点的 SSL 验证和身份认证。一旦认证通过，Apache 系统便充当 HTTP 负载均衡器，自动将请求分发到一定数量的后端 Puppet master 工作虚拟主机。

此外，我们还展示了如何以特殊方式处理传入的证书请求，将所有证书请求转发到一个单一的 Puppet CA Worker 进程，并配备一个热备用的进程以实现冗余。将证书请求集中到一个 Puppet CA Worker 上，减轻了在多个 Worker 之间同步 Puppet CA 证书吊销列表、序列号和索引所带来的开销和问题。

除了 HTTP 负载均衡，我们还介绍了几种替代技术和实现方案。

最后，您学习了如何衡量 Puppet master Worker 的目录编译时间，并使用分散时间（splay time）来避免 Puppet master 过载。

## 拓展阅读

您可以使用外部 CA（例如您站点的根 CA）来配置您的 Puppet 基础设施，而不是使用自包含且自签名的根 CA。有关此信息，请查阅以下资源。在第 8 章中，您将学习如何使用 PuppetDB 来扩展 `storeconfigs` 服务。

## 参考资料

*   使用 Passenger：`http://docs.puppetlabs.com/guides/passenger.html`
*   使用多 master：`http://docs.puppetlabs.com/guides/scaling_multiple_masters.html`
*   使用外部 CA：`http://docs.puppetlabs.com/puppet/3/reference/config_ssl_external_ca.html`
*   Apache 配置参考：`http://httpd.apache.org/docs/2.2/`
*   Apache Mod Proxy Balancer：`http://httpd.apache.org/docs/2.2/mod/mod_proxy_balancer.html`
*   DNS 轮询：`http://en.wikipedia.org/wiki/Round_robin_DNS`
*   使用 Jordan Sissel（前 Loggly 员工，现 Dreamhost 员工）实现无 Master Puppet：`http://semicomplete.com/presentations/puppet-at-loggly/puppet-at-loggly.pdf.html`
*   使用 Capistrano 实现无 Master Puppet：`https://www.braintreepayments.com/braintrust/decentralize-your-devops-with-masterless-puppet-and-supply-drop`
*   Puppet Splay：`http://docs.puppetlabs.com/references/latest/configuration.html#splay`
*   HA Proxy 负载均衡器：`http://haproxy.1wt.eu/`
*   Anycast：`http://en.wikipedia.org/wiki/Anycast`
*   DNS SRV 记录：`http://en.wikipedia.org/wiki/SRV_record`
*   Puppet DNS SRV 记录：`http://docs.puppetlabs.com/guides/scaling_multiple_masters.html#option-4-dns-srv-records`
*   Puppet REST API：`http://docs.puppetlabs.com/guides/rest_api.html`
*   Rsync：`http://en.wikipedia.org/wiki/Rsync`
*   证书颁发机构：`http://en.wikipedia.org/wiki/Certificate_authority`
*   X.509 证书：`http://en.wikipedia.org/wiki/X.509`
*   Puppet 运行基础：`http://docs.puppetlabs.com/learning/agent_master_basic.html`

