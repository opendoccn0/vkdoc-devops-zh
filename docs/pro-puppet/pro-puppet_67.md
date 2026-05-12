# puppet agent --test
info: Caching catalog for monitor1
info: Applying configuration version '1294374100'
notice: /Stage[main]/Nagios::Monitor/Package[nagios]/ensure: created
info: /Stage[main]/Nagios::Monitor/Package[nagios]: Scheduling refresh of Service[nagios]
notice: /Stage[main]/Nagios::Monitor/Package[nagios-plugins]/ensure: created
info: /Stage[main]/Nagios::Monitor/Package[nagios-plugins]: Scheduling refresh of Service[nagios]
notice: /Stage[main]/Nagios::Monitor/Service[nagios]/ensure: ensure changed 'stopped' to 'running'
notice: /Stage[main]/Nagios::Monitor/Service[nagios]: Triggered 'refresh' from 2 events
notice: Finished catalog run in 14.96 seconds
```

请注意，在`monitor1`上首次运行 Puppet agent 配置时，并未提及任何关于管理`Nagios_host`或`Nagios_service`资源的内容。这是因为还没有任何节点被分类为`nagios::target`类，因此存储配置数据库中没有导出的主机或服务资源。

`Example.com`的操作员配置 Puppet，使用`nagios::target`类导出 Nagios 服务资源和主机资源。如清单 6-16 所示，该类仅包含导出的资源。这些资源在任何节点上都不会被管理，直到它们像清单 6-19 中那样被收集。



# `导出 Nagios 主机与服务资源`

```
