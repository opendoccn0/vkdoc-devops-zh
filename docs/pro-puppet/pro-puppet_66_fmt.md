# Manage the Nagios monitoring service

class nagios::monitor {

  # Manage the packages

  package { [ 'nagios', 'nagios-plugins' ]:

    ensure => installed,

  }

  # Manage the Nagios monitoring service

  service { 'nagios':

    ensure    => running,

    hasstatus => true,

    enable    => true,

    subscribe => [ Package['nagios'], Package['nagios-plugins'] ],

  }

  # collect resources and populate /etc/nagios/nagios_*.cfg

  Nagios_host    <<||>> { notify => Service['nagios'] }

  Nagios_service <<||>> { notify => Service['nagios'] }

}

```

如您所见，这段代码配置 Puppet 管理 Nagios 包和服务。`nagios::monitor`类应包含在监控节点的目录（catalog）中。除了包和服务之外，该代码还从存储配置数据库中收集了另外两种资源类型：所有`nagios_host`和`nagios_service`资源。在收集这些主机和服务资源时，您添加了`notify`元参数，以确保如果有任何新节点将其信息导出到存储配置数据库，Nagios 监控服务会自动重新加载其配置。

![image](img/sq.jpg) **注意**：有关`nagios_host`和`nagios_service` Puppet 类型的更多信息可以在线获取。除了这两种基本的服务检查之外，还有许多与 Nagios 管理相关的额外资源类型。如果您需要让 Nagios 了解主机间的相互依赖关系以减少服务中断期间生成的通知数量，或管理自定义的 Nagios 服务检查和命令，请参阅位于`http://docs.puppetlabs.com/references/stable/type.html`的全面且最新的 Puppet 类型参考。

让我们看看如何在`Example.com`的 Puppet 配置中实现`nagios::monitor`类。在`site.pp`中将`nagios::monitor`类添加到监控节点的分类后，在节点`monitor1`上运行 Puppet agent，如清单 6-18 所示。

***清单 6-18***。首次运行 Puppet agent 以配置 Nagios

```