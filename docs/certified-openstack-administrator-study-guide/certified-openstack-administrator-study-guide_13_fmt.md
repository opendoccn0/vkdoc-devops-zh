# 10. 故障排除

本章并不涉及认证 OpenStack 管理员考试要求的某一个特定主题。相反，它介绍了 OpenStack 的通用故障排除实践。请注意，备份 OpenStack 实例在第 9 章讨论，分析存储状态在第 5、7 和 9 章讨论。

## 故障排除的主要原则

对 OpenStack 进行故障排除通常并不直接，因为它由许多独立的项目组成，这些项目以不同的组合方式相互协作。这就是为什么关于故障排除的讨论放在本书接近结尾的地方。在学习故障排除技术之前，你需要了解前面章节的内容。

在故障排除过程中，最好遵循科学方法。以下是将其结构化为算法的主要步骤。

1.  尽可能清晰地定义问题。你可能需要确保该问题是可以重现的。

2.  收集所有相关信息。可以是日志文件、调试输出等。

3.  根据观察到的症状提出一个假设。

4.  测试该假设。你可以从最容易测试的假设开始，或者从概率较高的理论开始，或者混合进行。

5.  尝试根据测试结果修复问题。

6.  如果建议的修复方案不能解决问题，必须从头开始重复整个过程。

你应该注意通用调试中需要注意的问题。在开始修改配置文件之前，务必先备份一份副本。一次只做一个更改非常重要。最后，如果任何测试不成功，不要忘记将配置文件恢复到原始状态。

OpenStack 的故障排除技术在一定程度上依赖于通用的 GNU/Linux 故障排除技能。这方面的讨论超出了本书的范围。不过，表 10-1 总结了主要的 GNU/Linux 故障排除工具。

**表 10-1** 基本 GNU/Linux 故障排除命令

| GNU/Linux 命令 | 有用的选项和示例 |
| --- | --- |
| `ps`：报告当前进程列表 | 要查看系统上的每个进程，请使用`aux`选项。它可以与`grep`命令一起使用来搜索特定进程，或者你可以使用`pgrep`。 |
| `# ps aux \| grep cinder`<br>`cinder      1400  0.6  0.3 354936 126036 ?       Ss   08:52   1:19 /usr/bin/python3 /usr/bin/cinder-api --config-file /usr/share/cinder/cinder-dist.conf --config-file /etc/cinder/cinder.conf --logfile /var/log/cinder/api.log` |
| `top`：显示系统进程的动态视图。与`ps`输出不同，该命令会持续刷新视图。 | 你可以在`top`环境中使用交互式按键。`?` - 帮助，`q` - 退出，`l` - 切换负载标题行，`t` - 切换线程标题行，`m` - 切换内存标题行，`u` - 按用户名过滤进程，`M` - 按内存使用量降序排列进程，`P` - 按处理器利用率降序排列进程，`k` - 杀死进程。 |
| `df`：报告文件系统磁盘空间使用情况。 | 通常，`df`与`-h`选项一起使用，表示人类可读的格式（例如，1K 234M 2G）。 |
| `# df -h`<br>`Filesystem           Size  Used Avail Use% Mounted on`<br>`devtmpfs              16G     0   16G   0% /dev`<br>`tmpfs                 16G  4.0K   16G   1% /dev/shm`<br>`tmpfs                6.3G   50M  6.3G   1% /run`<br>`/dev/mapper/cs-root   60G  9.0G   51G  15% /`<br>`/dev/vda1           1014M  266M  749M  27% /boot`<br>`/dev/mapper/cs-home   30G  331M   29G   2% /home` |
| `du`：估算文件空间使用情况 | 通常使用与`df`中相同的`-h`选项。 |
| `# du -h /var/lib/glance/images/`<br>`889M     /var/lib/glance/images/` |
| `ip`：显示/操作路由、设备、策略路由和隧道 | 最常见的子命令是`show` - 用于显示 IP 信息，`route` - 用于显示路由信息。 |
| `# ip addr show ens3`<br>`2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000`<br>    `link/ether 52:54:00:4e:51:9f brd ff:ff:ff:ff:ff:ff`<br>    `altname enp0s3`<br>    `inet 192.168.122.10/24 brd 192.168.122.255 scope global dynamic noprefixroute ens3`<br>       `valid_lft 2923sec preferred_lft 2923sec`<br>    `inet6 fe80::5054:ff:fe4e:519f/64 scope link noprefixroute`<br>       `valid_lft forever preferred_lft forever` |
| `ss` 和 `netstat`：用于调查套接字的工具 | `ss` 命令与 `netstat` 命令类似，用于显示套接字统计信息。它们具有相似的选项。选项包括 `-t` - 显示 TCP 套接字，`-u` - 显示 UDP 套接字，`-a` - 显示监听和已建立的套接字，`-p` - 显示使用套接字的进程。 |
| `# ss -ta`<br>`State      Recv-Q   Send-Q Local   Address:Port                 Peer Address:Port`<br>`LISTEN     0        128              *:8776                          *:*`<br>`LISTEN     0        128              *:25672                         *:*`<br>`LISTEN     0        128              *:8777                          *:*`<br>`LISTEN     0        128          10.0.2.15:27017                     *:*`<br>`LISTEN     0        64           10.0.2.15:rsync                     *:*`<br>`LISTEN     0        50               *:mysql                         *:*` |
| `find`：在目录层次结构中搜索文件 | `find` 工具有很多选项：`-name` - 按名称查找，`-iname` - 类似于 `-name`，但匹配不区分大小写，`-group` 和 `-user` - 查找属于特定组或用户的文件，`-type` 与 `f` 或 `d` 结合使用可仅查找文件或目录。 |
| `# find /etc -name swift*`<br>`/etc/swift`<br>`/etc/swift/swift.conf`<br>`/etc/logrotate.d/openstack-swift` |

**注意**

传统上，网络接口被枚举为 `eth0`、`eth1`、`eth2`...在大多数现代 Linux 发行版中，默认的命名行为可能有所不同。接口的名称可以基于设备拓扑、类型和固件。例如，位于 PCI 插槽 0 和端口 3 上的以太网接口可以被命名为 `enp0s3`。