# 复习题

1.  在配置文件目录层级中，你会使用哪个命令来搜索身份服务的配置文件？

    1.  `find /etc -name *keystone.*`

    2.  `find /etc --name heat.*`

    3.  `find /var --name *keystone.*`

    4.  `find / --name heat.*`

2.  你可以在哪里找到来自 Cinder 服务的消息？（选择所有适用的选项。）

    1.  `/var/log/messages`

    2.  `/var/log/cinder/api.log`

    3.  `/var/log/cinder/scheduler.log`

    4.  `/var/log/cinder/backup.log`

3.  哪个命令可以备份所有 OpenStack 数据库？

    1.  `mysqlbackup --opt --all-db > /tmp/all-openstack.sql`

    2.  `mysqlbackup --opt --all-databases > /tmp/all-openstack.sql`

    3.  `mysqldump --opt --all-db > /tmp/all-openstack.sql`

    4.  `mysqldump --opt --all-databases > /tmp/all-openstack.sql`

4.  哪个命令可以列举所有计算主机？（选择所有适用的选项。）

    1.  `openstack hypervisor list`

    2.  `openstack host list`

    3.  `nova host-enumerate`

    4.  `nova hypervisor-list`

5.  哪个命令可以提供所有虚拟机的列表？

    1.  `openstack vm list`

    2.  `openstack server list`

    3.  `openstack host list`

    4.  `openstack instance list`

6.  哪个命令可以检查 RabbitMQ 消息服务器的状态？

    1.  `rabbitmqctl stat`

    2.  `rabbitmq status`

    3.  `rabbitmqctl status`

    4.  `rabbitmq state`

7.  哪个命令可以检查 Neutron 代理的状态？

    1.  `openstack network agent list`

    2.  `neutron plugin-list`

    3.  `openstack agent list`

    4.  `openstack network list`

8.  哪个命令可以查看指定路由器的详细信息？

    1.  `neutron router list router`

    2.  `neutron router show router`

    3.  `openstack router list router`

    4.  `openstack router show router`

## 答案

1.  A

2.  A、B、C、D

3.  D

4.  B、D

5.  B

6.  C

7.  A

8.  D