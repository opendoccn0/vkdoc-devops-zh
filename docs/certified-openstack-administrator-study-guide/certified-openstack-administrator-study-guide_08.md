# ls /etc/httpd/conf.d/*wsgi*
/etc/httpd/conf.d/10-aodh_wsgi.conf     /etc/httpd/conf.d/10-keystone_wsgi.conf  /etc/httpd/conf.d/10-nova_metadata_wsgi.conf
/etc/httpd/conf.d/10-gnocchi_wsgi.conf  /etc/httpd/conf.d/10-nova_api_wsgi.conf  /etc/httpd/conf.d/10-placement_wsgi.conf
```

让我们检查 Keystone 服务目录中是否存在 Nova 服务。

```
$ source keystonerc_admin
$ openstack service show nova
+-------------+----------------------------------+
| 字段        | 值                               |
+-------------+----------------------------------+
| description | OpenStack 计算服务               |
| enabled     | True                             |
| id          | 44cb0eddaae5494f83d07bb48278eed6 |
| name        | nova                             |
| type        | compute                          |
+-------------+----------------------------------+
```

为了进行故障排除，您可能还需要知道 Nova 端点所在的位置。

```
$ openstack endpoint list | grep nova
| 0b36f879db4647568c29579f1347d386 | RegionOne | nova         | compute        | True    | public    | http://192.168.122.10:8774/v2.1                  |
| 551894b71129448eb9efc934f7d1a374 | RegionOne | nova         | compute        | True    | internal  | http://192.168.122.10:8774/v2.1                  |
| c1a044e51e794cf09e672a7ec29619fd | RegionOne | nova         | compute        | True    | admin     | http://192.168.122.10:8774/v2.1                  |
```

Nova 服务在 `192.168.122.10` IP 地址和 `8774` 端口上监听传入连接。

您可能还需要检查 Nova 的日志文件。借助 `lsof` 命令，您可以枚举日志文件以及正在使用这些文件的服务。

```
