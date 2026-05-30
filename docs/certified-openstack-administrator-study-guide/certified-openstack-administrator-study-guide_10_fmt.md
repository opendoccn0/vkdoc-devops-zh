# 复习题

1.  哪个服务充当数据库与`nova-compute`服务之间的代理服务？

    1.  `nova-conductor`

    2.  `nova-nonvncproxy`

    3.  `nova-api`

    4.  `nova-scheduler`

2.  哪条命令可以添加一个名为`m5.tiny`的新配置模板，该模板拥有 5 GB 磁盘、2 vCPU 和 500 MB 内存？

    1.  `nova flavor-create --is-public true m5.tiny auto 500 2 5`

    2.  `openstack flavor create --public --ram 500 --disk 5 --cpus 2 m5.tiny`

    3.  `openstack flavor create --public --ram 500 --disk 5 --vcpus 2 m5.tiny`

    4.  `openstack flavor-create --public --ram 500 --disk 5 --vcpus 2 m5.tiny`

3.  私有 SSH 密钥应设置何种 GNU/Linux 权限？

    1.  `640`

    2.  `660`

    3.  `600`

    4.  `620`

4.  哪条命令允许普通用户查看项目的 Nova 配额？

    1.  `nova quota-list`

    2.  `openstack quota show`

    3.  `nova show-quota`

    4.  `openstack quota show --all`

### 答案

1.  A

2.  C

3.  C

4.  B