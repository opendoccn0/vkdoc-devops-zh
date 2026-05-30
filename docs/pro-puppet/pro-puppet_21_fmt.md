# 如果进程空闲 10 分钟则停止

`PassengerPoolIdleTime` 600

`Listen` 8140

```apache
<VirtualHost *:8140>
    SSLEngine On

    # 仅允许高安全性加密。若需兼容性可酌情修改。
    SSLProtocol             All -SSLv2
    SSLCipherSuite          HIGH:!ADH:RC4+RSA:-MEDIUM:-LOW:-EXP
    SSLCertificateFile      /var/lib/puppet/ssl/certs/pro-puppet-master-centos.pem
    SSLCertificateKeyFile   /var/lib/puppet/ssl/private_keys/pro-puppet-master-centos.pem
    SSLCertificateChainFile /var/lib/puppet/ssl/ca/ca_crt.pem
    SSLCACertificateFile    /var/lib/puppet/ssl/ca/ca_crt.pem
    SSLCARevocationFile     /var/lib/puppet/ssl/ca/ca_crl.pem
    SSLVerifyClient         optional
    SSLVerifyDepth          1
    SSLOptions              +StdEnvVars +ExportCertData

    # 这些请求标头用于将客户端证书
    # 认证信息传递给 puppet master 进程
    RequestHeader set X-SSL-Subject %{SSL_CLIENT_S_DN}e
    RequestHeader set X-Client-DN %{SSL_CLIENT_S_DN}e
    RequestHeader set X-Client-Verify %{SSL_CLIENT_VERIFY}e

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

![image](img/sq.jpg) **提示** 如需有关优化 Passenger 的更多信息，请参阅 `http://www.modrails.com/documentation/Users%20guide%20Apache.html`。

这个配置文件可能看起来有些庞大，但我们会逐一审视，并确保它已针对你的环境正确配置。

该文件配置了两项内容：`mod_passenger` 和 Puppet 虚拟主机。此处的配置依赖于 Passenger 4.0.10 版本。你可能需要将 `LoadModule` 一行更改为 `mod_passenger.so` 的实际路径，并且也可能需要更改 `PassengerRoot` 行。清单 4-5 展示了一个查找 `mod_passenger.so` 位置的技巧，不过运行该命令会耗费一些时间。

**清单 4-5**. 查找 `mod_passenger.so`

```bash
[root@pro-puppet-master-centos-II ∼]# find /usr -name 'mod_passenger.so'
/usr/lib/ruby/gems/1.8/gems/passenger-4.0.10/buildout/apache2/mod_passenger.so
```

如果上面方法不行，请尝试 清单 4-6 中的版本。

**清单 4-6**. 使用更大范围查找 `mod_passenger.so`

```bash
[root@pro-puppet-master-centos-II ∼]# find / -name 'mod_passenger.so'
/usr/lib/ruby/gems/1.8/gems/passenger-4.0.10/buildout/apache2/mod_passenger.so
```

将 `PassengerMaxPoolSize` 设置为你的 Puppet master 上 CPU 核心数量的 1.5 倍。你可以通过运行以下命令来查找计算机的核心数：

```bash
[root@pro-puppet-master-centos-II ∼]# facter processorcount
```

特别是，`RequestHeader` 语句是导致 Puppet 新手和资深用户都感到困惑的常见来源。使用此配置文件示例时，请务必将 `pro-puppet-master-centos` 替换为你自己 Puppet master 系统的 FQDN。使用 清单 4-7 中所示的命令可以轻易找到 FQDN。

**清单 4-7**. 查找完全限定域名

```bash
[root@pro-puppet-master-centos-II ∼]# facter fqdn.
Pro-puppet-master-centos-II
```

你还可以通过直接查看 `/var/lib/puppet/ssl/certs` 和 `/var/lib/puppet/ssl/private` 目录来了解证书的名称。这些证书由 Puppet 在首次以 master 模式运行时创建。

在 VirtualHost 段落之前的那一行，`Listen 8140`，确保 Apache 绑定并监听 TCP 端口 8140，这是 Puppet master 服务器的标准端口。

接下来，虚拟主机段落以 `<VirtualHost *:8140>` 开头。请参考 Apache 2.2 版配置参考文档（`http://httpd.apache.org/docs/2.2/`）以获取有关配置 Apache 虚拟主机的更多信息。

为 Puppet master 专用的虚拟主机启用了 SSL，即开启 `SSLEngine` 并设置 `SSLCipherSuite` 参数。除了启用 SSL 加密流量之外，还提供了证书以证明 Puppet master 服务的身份。接着，使用 `SSLCARevocationFile` 参数启用了吊销功能。随着我们签发和吊销新的 Puppet agent 证书，`puppet cert` 命令会自动保持 `ca_crl.pem` 文件的更新。

最后，Apache 被配置为验证 Puppet agent 证书的真实性。此验证的结果作为标准环境变量存储在环境中。在 Passenger 内部运行的 Puppet master 进程将检查由 `SSLOptions` 和 `StdEnvVars` 配置设置的环境变量，以便对 Puppet agent 进行授权。在紧随 SSL 配置之后的部分中，验证 Puppet agent 证书的结果既作为客户端请求标头存储，也存储在标准环境变量中。在本章稍后的内容中，你将了解到下游工作者如何通过查询客户端请求标头，使用标准环境变量来提供身份验证。

Puppet master 虚拟主机的最后一部分是 Rack 配置。Rack 为 Web 服务器提供了一个通用的 API，用于与像 Puppet 这样的 Ruby HTTP 服务交换请求和响应。Rack 通常用作 Ruby 应用程序（如 Puppet）和 Web 服务器（如 Apache 或 Nginx）之间的中间件。此段配置在 `/usr/share/puppet/rack/puppetmaster` 目录中查找一个名为 `config.ru` 的特殊文件（参见清单 4-8）。

要安装 Rack 配置文件，我们必须首先构建出 Rack 应用程序接口所需的目录结构：

```bash
[root@pro-puppet-master-centos-II ∼]# mkdir -p /usr/share/puppet/rack/puppetmasterd/{public,tmp}
```

然后创建 清单 4-8 中所示的 Rack 配置文件 `config.ru`。

**清单 4-8**. Puppet master Rack 配置文件

```bash
[root@pro-puppet-master-centos-II ∼]# cat /usr/share/puppet/rack/puppetmasterd/config.ru
```