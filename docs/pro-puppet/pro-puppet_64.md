# puppet agent --test
info: Caching catalog for web.example.com
info: Applying configuration version '1293584061'
notice: /Stage[main]//Node[default]/Sshkey[ .example.com_rsa ]/ensure: created
notice: /Stage[main]//Node[default]/Sshkey[ mail.example.com_dsa ]/ensure: created
notice: /Stage[main]//Node[default]/Sshkey[ web.example.com_rsa ]/ensure: created
notice: /Stage[main]//Node[default]/Sshkey[ web.example.com_dsa ]/ensure: created
notice: Finished catalog run in 0.43 seconds
```

此处，`web.example.com`上的 Puppet 代理总共收集了四个 SSH 主机密钥资源。来自邮件主机和 Web 主机的`rsa`和`dsa`密钥从 PuppetDB 拉取，并在 Web 主机上创建。

最后，在`mail.example.com`主机上再次运行 Puppet 代理，应能收集并管理由 Web 主机导出的两个公钥。清单 6-12 展示了如何验证这一点。

**清单 6-12**. 在`mail.example.com`上第三次运行 Puppet 代理

```
