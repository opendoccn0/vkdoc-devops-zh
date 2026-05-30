# systemctl status `nova` -n 0

● `openstack-nova-conductor.service` - OpenStack Nova 调度器服务器

Loaded: loaded (`/usr/lib/systemd/system/openstack-nova-conductor.service`; enabled; vendor preset: disabled)

Active: active (running) since Fri 2022-07-22 08:52:33 CEST; 1h 2min ago

Main PID: 4085 (`nova-conductor`)

Tasks: 19 (limit: 204820)

Memory: 385.9M

CPU: 56.945s

CGroup: `/system.slice/openstack-nova-conductor.service`

├─4085 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4790 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4791 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4792 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4793 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4794 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4796 `/usr/bin/python3` `/usr/bin/nova-conductor`

├─4797 `/usr/bin/python3` `/usr/bin/nova-conductor`

└─4798 `/usr/bin/python3` `/usr/bin/nova-conductor`

● `openstack-nova-scheduler.service` - OpenStack Nova 调度器服务器

Loaded: loaded (`/usr/lib/systemd/system/openstack-nova-scheduler.service`; enabled; vendor preset: disabled)

Active: active (running) since Fri 2022-07-22 08:52:33 CEST; 1h 2min ago

Main PID: 4086 (`nova-scheduler`)

Tasks: 5 (limit: 204820)

Memory: 197.1M

CPU: 37.323s

CGroup: `/system.slice/openstack-nova-scheduler.service`

├─4086 `/usr/bin/python3` `/usr/bin/nova-scheduler`

├─4773 `/usr/bin/python3` `/usr/bin/nova-scheduler`

├─4774 `/usr/bin/python3` `/usr/bin/nova-scheduler`

├─4775 `/usr/bin/python3` `/usr/bin/nova-scheduler`

└─4776 `/usr/bin/python3` `/usr/bin/nova-scheduler`

● `openstack-nova-compute.service` - OpenStack Nova 计算服务器

Loaded: loaded (`/usr/lib/systemd/system/openstack-nova-compute.service`; enabled; vendor preset: disabled)

Active: active (running) since Fri 2022-07-22 08:52:45 CEST; 1h 4min ago

Main PID: 1408 (`nova-compute`)

Tasks: 25 (limit: 204820)

Memory: 151.3M

CPU: 35.221s

CGroup: `/system.slice/openstack-nova-compute.service`

└─1408 `/usr/bin/python3` `/usr/bin/nova-compute`

● `openstack-nova-novncproxy.service` - OpenStack Nova NoVNC 代理服务器

Loaded: loaded (`/usr/lib/systemd/system/openstack-nova-novncproxy.service`; enabled; vendor preset: disabled)

Active: active (running) since Fri 2022-07-22 08:50:28 CEST; 1h 6min ago

Main PID: 1410 (`nova-novncproxy`)

Tasks: 1 (limit: 204820)

Memory: 99.7M

CPU: 2.940s

CGroup: `/system.slice/openstack-nova-novncproxy.service`

└─1410 `/usr/bin/python3` `/usr/bin/nova-novncproxy --web /usr/share/novnc/`

如本示例所示，所有服务都在同一台主机上运行。在生产环境中，除 `nova-compute` 外，所有服务均在控制节点上运行，而 `nova-compute` 则运行在计算节点上。

根据 OpenStack 文档，虽然计算 API 和元数据 API 可以使用独立的、提供基于 Eventlet 的 HTTP 服务器的脚本来运行，但通常认为使用支持 WSGI 的通用 HTTP 服务器（如 Apache 或 Nginx）来运行它们，性能和灵活性更好。特别是在 PackStack 示例中，Web 服务器 Apache 被用作 WSGI 服务。您可以通过查看 `/etc/httpd/conf.d/` 目录来找到 WSGI 服务的 Apache 配置。