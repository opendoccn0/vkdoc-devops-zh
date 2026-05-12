# 因此我们需要在这里调用 run *here*。
run Puppet::Util::CommandLine.new.execute
```

最后，使用 `chown` 命令将 `config.ru` 文件的所有者更改为 `puppet` 用户：

```
 [root@pro-puppet-master-centos-II ∼]# chown puppet /usr/share/puppet/rack/puppetmasterd/config.ru
```



![image](img/sq.jpg) **提示** 如果你通过软件包安装了 Puppet，请检查`share`目录结构，查找软件包维护者提供的`config.ru`示例文件，该文件通常位于`/usr/share/puppet/ext/rack/files/config.ru`。如需最新的 Rack 配置文件，请查看最近发布的 Puppet 版本中的`ext`目录。你可以在`https://github.com/puppetlabs/puppet/tree/master/ext/rack/files`在线找到这些文件。

`config.ru` Rack 配置文件的所有权应归属于 `puppet` 用户及用户组。Passenger 会检查该文件的所有者，并在 Apache 启动时，将进程从 root 系统账户切换到权限较低的 Puppet 服务账户。

**APACHE 服务器名称**

在某些情况下，例如你在 Vagrant 中出于测试目的设置 Puppet 主服务器而没有 FQDN（完全限定域名）时，有时需要修改 `/etc/httpd/conf/httpd.conf` 中的 `ServerName` 属性，使其与你的证书名称保持一致。如果遇到这种情况，你会看到类似如下的错误信息：

`Starting httpd: httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1 for ServerName`

证书名称即颁发机构 CA（证书颁发机构）的名称。所有 x509 证书都有一个颁发者。可以通过运行以下 `openssl` 命令来查找 CA 证书的公用名（CN）以及有关证书的许多其他信息：

`[root@puppet-master-centos ∼]# openssl x509 -in /var/lib/puppet/ssl/certs/puppet-master-1.pdx.edu.pem -noout -text`

`...`
`Issuer: CN=Puppet CA:` `puppet-master-1.example.com`
`...`

证书名称即 CA 名称后面的字符串：

在 Apache 中测试 Puppet 主服务器

我们已经介绍了安装和配置 Apache 及 Passenger 所需的步骤。现在，你可以通过启动 Apache 服务来测试所做的更改了。在此之前，请务必仔细检查 `config.ru` 文件的所有权。如果存在证书问题，请确保现有的 SSL 证书已按照本章前面的清单 4-3 所示，在 Puppet 主服务器的 Apache 虚拟主机配置文件中进行了配置。你还需要确保 Puppet 主服务器尚未运行。要启动 Apache 和新的 Puppet 主服务器服务，你可以再次使用 `puppet resource` 命令，如清单 4-9 所示。

***清单 4-9***。启动 Apache

```
