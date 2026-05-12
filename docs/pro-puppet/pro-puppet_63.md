# puppet agent --test
info: Caching catalog for mail.example.com
info: Applying configuration version '1293584061'
notice: /Stage[main]//Node[default]/Sshkey[ mail.example.com_dsa ]/ensure: created
notice: /Stage[main]//Node[default]/Sshkey[ mail.example.com_rsa ]/ensure: created
notice: Finished catalog run in 0.02 seconds
```

注意从存储配置数据库中收集到的两个`sshkey`资源，即从`mail.example.com`主机导出的 SSH `dsa`和`rsa`公钥。

在清单 6-11 中，您在 Web 服务器上运行 Puppet，预期会收集到 Web 主机和邮件主机的公钥。

**清单 6-11**. 在`web.example.com`上第二次运行 Puppet 代理

```
