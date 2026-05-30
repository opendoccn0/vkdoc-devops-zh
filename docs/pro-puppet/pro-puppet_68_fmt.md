# 此类导出 Nagios 主机和服务检查资源

```puppet
class nagios::export::target {

  @@nagios_host { $::fqdn:

    ensure  => present,

    alias   => $::hostname,

    address => $::ipaddress,

    use     => 'generic-host',

  }

  @@nagios_service { "check_ping_${::hostname}":

    check_command       => 'check_ping!100.0,20%!500.0,60%',

    use                 => 'generic-service',

    host_name           => $::fqdn,

    notification_period => '24x7',

    service_description => "${::hostname}_check_ping"

  }

}
```

在列表 6-19 中，你配置了两个导出资源，其中一个资源向监控节点提供目标主机本身的信息。此资源在收集这些资源的节点的`/etc/nagios/*.cfg`中定义一个 Nagios 主机。`nagios_host`资源的标题被设置为`$::fqdn`事实的值。使用完全限定域名作为资源标题可确保存储配置数据库中没有重复资源。此外，你使用`$hostname`事实中的短主机名为目标主机添加了一个别名。最后，目标节点的地址被设置为来自 Facter 的`$ipaddress`变量。

一旦描述了目标主机的资源被导出，代码还会为主机导出一个基本的服务检查。如你所见，此服务检查向目标节点执行基本的 ICMP `ping`命令。资源的`host_name`参数也通过`$fqdn`事实从 Facter 提供。`check_command`参数看起来有点令人困惑，确实如此，因为它直接使用了 Nagios 配置文件语法。从左到右阅读`check_ping`行，我们将其解读为：当 ping 时间超过 100 毫秒或丢包率达到 20% 时，Nagios 将发出警告；如果`ping`命令完成时间超过 500 毫秒或丢包率超过 60%，Nagios 还会发出严重警报。通知周期也设置为每天 24 小时，每周 7 天，即默认 Nagios 配置提供的通知周期。最后，你使用 Facter 设置的主机短名称为服务配置了一个描述性标签。

让我们看看当目标节点被归类到`nagios::target`类时，`monitor1`节点是如何自动配置的。首先，在一个名为`target1`的新系统上运行 Puppet agent（列表 6-20）。

**列表 6-20**.`target1`上的 Puppet agent 导出 Nagios 检查

```puppet
```