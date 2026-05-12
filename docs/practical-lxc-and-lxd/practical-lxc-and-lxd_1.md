# 目录

- 第 1 章：Linux 容器简介 1
    - 容器的定义 2
    - 容器的发展历史 3
    - 支持容器的特性 4
        - 控制组（Cgroups） 4
        - 命名空间（Namespaces） 6
        - 文件系统或根文件系统（rootfs） 8
        - 本章小结 9
- 第 2 章：安装 11
    - LXC 安装 11
    - 在 Ubuntu 上安装 LXC 12
    - LXC 默认配置 15
    - LXC 的网络设置 15
    - LXD 安装 18
    - LXD 对 LXC 的要求 18
    - 在 Ubuntu 上安装 LXD 19
    - 本章小结 21
- 第 3 章：LXC 与 LXD 快速入门 23
    - 使用 LXC 23
        - 模板 23
        - 基本用法 24
    - 使用 LXD 34
        - 使用远程 LXD 作为镜像服务器 34
        - 使用内置远程仓库 35
        - 手动导入镜像 35
        - 使用 LXD 运行你的第一个容器 35
        - 本章小结 38
- 第 4 章：LXC 与 LXD 资源 39
    - 默认 LXC 模板 39
    - 下载模板 39
    - 特定发行版的模板 43
    - LXD 镜像 49
    - LXD 镜像格式 49
    - 使用 LXD 镜像 53
    - 本章小结 58
- 第 5 章：常见的虚拟化和编排工具 59
    - libvirt 59
        - 启动容器 62
        - 连接到容器控制台 62
        - 监控容器资源利用率 64
        - 重启容器 64
        - 停止和销毁容器 64
        - 从 libvirt 中取消定义或删除容器 65
        - 虚拟机管理器图形界面 65
    - LXC 与 SaltStack 74
        - Salt Master 设置 75
        - 远程 Salt Minion 设置 77
        - Salt LXC 管理 80
    - LXC 与 Vagrant 82
    - LXD-WebGUI 85
        - LXD 配置 89
        - 使用 LXD-WebGUI 92
    - 本章小结 95
- 第 6 章：使用案例 97
    - 使用 Pelican 静态站点生成器 98
    - 在 LXC 内运行 Android CTS 102
    - 在 LXC 中运行单元测试 108
    - 在 LXC 内运行应用程序 109
    - 使用 LXC 部署 Memcached 实例 110
    - 使用 LXD 进行实时迁移 113
    - 运行其他架构 118
        - armhf 容器 119
        - ppc64el 容器 122
        - 在 LXC 中启动虚拟机镜像 123
    - 将 JuJu 与 LXD 结合使用 126
    - 本章小结 144
- 第 7 章：容器与安全 145
    - 控制组（Cgroups） 145
    - 权限能力 146
    - AppArmor 146
    - SELinux 147
    - Seccomp 147
    - 用户命名空间 148
    - 特权容器 148
    - 非特权容器 148
    - 容器与物联网（IoT） 149
    - 案例分析：Ubuntu Snappy Core 151
    - 本章小结 155

索引 157

**内容概要**

关于作者 xi  
关于技术审校者 xiii  
致谢 xv  
第 1 章：Linux 容器简介 1  
第 2 章：安装 11  
第 3 章：LXC 与 LXD 快速入门 23  
第 4 章：LXC 与 LXD 资源 39  
第 5 章：常见的虚拟化和编排工具 59  
第 6 章：使用案例 97  
第 7 章：容器与安全 145  
索引 157

**关于作者和关于技术审校者**

- 关于作者
- 关于技术审校者

## 1. Linux 容器简介

计算机科学是一个飞速发展的领域，要求该行业的每个人都要紧跟最新的技术进步。近年来，该行业迎来了分布式计算、并行处理、虚拟化、云计算以及最近的物联网（IoT）等新技术。每一项技术都为下一项技术铺平了道路，并为其他技术奠定了坚实的基础。例如，虚拟化彻底改变了云计算，并为其奠定了基础。自计算机发明之初，通过分时、多任务处理或最近的虚拟化趋势，充分利用计算机资源已成为普遍做法。

自 20 世纪 90 年代初 Linux 内核诞生以来，许多操作系统发行版都围绕 Linux 内核发展起来。然而，直到最近，GNU/Linux 还主要被那些具备配置和维护技能的高级用户广泛使用。随着几家 GNU/Linux 供应商引入了用户友好的界面，这种情况发生了变化，现在 GNU/Linux 在桌面、笔记本电脑等消费级用户中得到了更广泛的采用。随着基于 Linux 内核的 Android 手机的普及，Linux 在更广泛的用户群体中变得无处不在。

容器化是虚拟化的下一个合乎逻辑的步骤，这项技术引起了巨大的轰动。容器可以在操作系统级别和应用级别提供虚拟化。本书重点介绍如何将容器化技术与 Linux 内核结合使用。

容器的部分可能性如下：

- 提供沙盒化（隔离的）完整操作系统环境
- 允许将应用程序及其整个运行时环境打包和隔离
- 提供便携且轻量级的环境
- 有助于最大化数据中心的资源利用率
- 辅助不同的开发、测试和生产部署工作流程


好的，作为高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例进行翻译。


### 容器定义

容器可以定义为一个单一的操作系统镜像，它捆绑了一组隔离的应用程序及其依赖资源，使它们能够与宿主机分离运行。同一台宿主机上可以运行多个这样的容器。

容器可以分为两种类型：

-   **操作系统级别**：整个操作系统在宿主机内的隔离空间中运行，与宿主机共享同一个内核。
-   **应用程序级别**：一个应用程序或服务，以及该应用所需的最小进程，在宿主机内的隔离空间中运行。

容器化与传统虚拟化技术不同，并提供了许多优于传统虚拟化的优势：

-   与传统的虚拟机相比，容器更轻量。
-   与容器不同，虚拟机需要模拟层（软件或硬件），这会消耗更多资源并增加额外的开销。
-   容器与底层宿主机共享资源，并实现了用户空间和进程隔离。
-   由于容器的轻量特性，每台宿主机可运行的容器数量多于虚拟机数量。
-   与虚拟机较慢的启动过程相比，启动一个容器几乎是瞬间完成的。
-   容器是可移植的，无论底层宿主机操作系统为何，都能可靠地重建包含所需软件包的系统环境。

图 1-1 展示了虚拟机、Linux 容器（LXC）或操作系统级容器以及应用级容器在宿主机操作系统内的组织结构差异。

![A441185_1_En_1_Fig1_HTML.jpg](img/A441185_1_En_1_Fig1_HTML.jpg)

图 1-1. 比较虚拟机、LXC 或 OS 级容器以及应用级容器

### 容器历史

虚拟化是为了充分利用可用计算资源而发展起来的技术。虚拟化使得多个虚拟机能够在单一宿主机上运行，各自拥有独立的隔离空间，服务于不同目的。虚拟化通过虚拟机监控程序（hypervisor）实现了这种隔离的操作系统环境，虚拟机监控程序是一种计算机软件，位于宿主机操作系统和客户机或虚拟机操作系统之间。正如引言中所述，容器化是虚拟化合乎逻辑的下一步发展，它在操作系统级别和应用级别都提供了虚拟化。

容器技术以不同形式存在已久，但直到最近，随着 Linux 内核引入原生容器化支持，它在 Linux 世界中才变得广受欢迎。表 1-1 列出了一些早期的相关技术，这些技术引领我们走到了当前的技术水平。

表 1-1. 容器技术时间线

| 年份 | 技术 | 首次引入的操作系统 |
| --- | --- | --- |
| 1982 | `Chroot` | 类 Unix 操作系统 |
| 2000 | `Jail` | FreeBSD |
| 2000 | `Virtuozzo containers` | Linux, Windows (Parallels Inc. 版本) |
| 2001 | `Linux VServer` | Linux, Windows |
| 2004 | `Solaris containers (zones)` | Sun Solaris, Open Solaris |
| 2005 | `OpenVZ` | Linux (Virtuozzo 的开源版本) |
| 2008 | `LXC` | Linux |
| 2013 | `Docker` | Linux, FreeBSD, Windows |

> **注意：** 表 1-1 中涵盖的某些技术可能支持比所列出的更多的操作系统。大多数技术适用于各种形式的 Unix 操作系统，包括 Linux。

表 1-1 中列出的一些容器技术具有非常特定的用途，例如 `chroot`，它通过切换运行进程及其子进程的根目录来提供文件系统隔离。列出的其他技术提供了完整的操作系统级虚拟化，例如 `Solaris containers (zones)` 和 `LXC`。

现代通用的容器源自于 `LXC`，后者于 2008 年首次引入。`LXC` 之所以成为可能，是因为 Linux 内核自 2.6.24 版本开始添加了一些关键特性，这些特性将在下一节中描述。

### 实现容器的特性

容器依赖 Linux 内核中的以下特性，在宿主机内获得一个受限制或隔离的区域。这个区域与虚拟机密切相关，但无需虚拟机监控程序。

-   控制组（`cgroups`）
-   命名空间（Namespaces）
-   文件系统或根文件系统（rootfs）

#### 控制组 (Cgroups)

要理解 `cgroups` 的重要性，考虑一个常见场景：系统上运行的某个进程在某个特定时刻向系统请求某些资源，但不幸的是这些资源当前不可用，因此系统决定推迟该进程直到请求的资源可用。当其他进程释放这些资源时，所请求的资源可能变得可用。这会延迟进程的执行，这在许多应用程序中可能是不可接受的。当恶意进程消耗掉系统上所有或大部分可用资源，并且不允许其他进程执行时，就可能发生此类资源不可用的情况。

谷歌在 2007 年通过 `cgroups` 项目提出了一种新的通用方法来解决资源控制问题。控制组允许基于进程组来控制资源并进行资源核算。主线 Linux 内核于 2008 年首次包含了 `cgroups` 实现，这为 `LXC` 铺平了道路。

`Cgroups` 提供了一种机制，可以将一组任务或进程及其未来的子进程聚合成层次化组。这些组可以配置为具有所需的特定行为。

##### 列出 Cgroups

`Cgroups` 在 `/sys/fs/cgroup` 目录下的伪文件系统子系统中列出，该目录提供了当前运行系统中所有可用或已挂载的 cgroup 子系统的概览：

```
stylesen@harshu:∼$ ls -alh /sys/fs/cgroup
total 0
drwxr-xr-x 12 root root 320 Mar 24 20:40 .
drwxr-xr-x  8 root root   0 Mar 24 20:40 ..
dr-xr-xr-x  6 root root   0 Mar 24 20:40 blkio
lrwxrwxrwx  1 root root  11 Mar 24 20:40 cpu -> cpu,cpuacct
lrwxrwxrwx  1 root root  11 Mar 24 20:40 cpuacct -> cpu,cpuacct
dr-xr-xr-x  6 root root   0 Mar 24 20:40 cpu,cpuacct
dr-xr-xr-x  3 root root   0 Mar 24 20:40 cpuset
dr-xr-xr-x  6 root root   0 Mar 24 20:40 devices
dr-xr-xr-x  4 root root   0 Mar 24 20:40 freezer
dr-xr-xr-x  7 root root   0 Mar 24 20:40 memory
lrwxrwxrwx  1 root root  16 Mar 24 20:40 net_cls -> net_cls,net_prio
dr-xr-xr-x  3 root root   0 Mar 24 20:40 net_cls,net_prio
lrwxrwxrwx  1 root root  16 Mar 24 20:40 net_prio -> net_cls,net_prio
dr-xr-xr-x  3 root root   0 Mar 24 20:40 perf_event
dr-xr-xr-x  6 root root   0 Mar 24 20:40 pids
dr-xr-xr-x  7 root root   0 Mar 24 20:40 systemd
```



##### 内存子系统层次结构

让我们来看一个 `cgroups` 内存子系统层次结构的示例。它位于以下路径：

```
/sys/fs/cgroup/memory
```

该内存子系统层次结构包含以下文件：

```
root@harshu:/sys/fs/cgroup/memory# ls
cgroup.clone_children                    memory.memsw.failcnt
cgroup.event_control                     memory.memsw.limit_in_bytes
cgroup.procs                             memory.memsw.max_usage_in_bytes
cgroup.sane_behavior                     memory.memsw.usage_in_bytes
init.scope                               memory.move_charge_at_immigrate
lxc                                      memory.numa_stat
memory.failcnt                           memory.oom_control
memory.force_empty                       memory.pressure_level
memory.kmem.failcnt                      memory.soft_limit_in_bytes
memory.kmem.limit_in_bytes               memory.stat
memory.kmem.max_usage_in_bytes           memory.swappiness
memory.kmem.slabinfo                     memory.usage_in_bytes
memory.kmem.tcp.failcnt                  memory.use_hierarchy
memory.kmem.tcp.limit_in_bytes           notify_on_release
memory.kmem.tcp.max_usage_in_bytes       release_agent
memory.kmem.tcp.usage_in_bytes           system.slice
memory.kmem.usage_in_bytes               tasks
memory.limit_in_bytes                    user
memory.max_usage_in_bytes                user.slice
root@harshu:/sys/fs/cgroup/memory#
```

上述每个文件都包含了为其创建的控制组的相关信息。例如，最大内存使用量（以字节为单位）可通过以下命令获取（由于这是顶层层次结构，它列出了当前主机系统的默认设置）：

```
root@harshu:/sys/fs/cgroup/memory# cat memory.max_usage_in_bytes
```

上述值以字节为单位；它对应约 14.8GB 的内存，可供当前运行的系统使用。你可以在 `/sys/fs/cgroup` 目录下创建自己的 `cgroups`，并控制每个子系统。

#### 命名空间

在 2006 年于渥太华举行的 Linux 研讨会上，Eric W. Bierderman 发表了题为“全球 Linux 命名空间的多个实例”的论文（可在 [`https://www.kernel.org/doc/ols/2006/ols2006v1-pages-101-112.pdf`](https://www.kernel.org/doc/ols/2006/ols2006v1-pages-101-112.pdf) 获取）。该论文提议向 Linux 内核添加十个命名空间。他提出这些额外命名空间的灵感来源于 2002 年引入的现有文件系统挂载命名空间。提议的命名空间如下：

- 文件系统挂载命名空间（`mnt`）
- UTS 命名空间
- IPC 命名空间（`ipc`）
- 网络命名空间（`net`）
- 进程 ID 命名空间（`pid`）
- 用户和组 ID 命名空间
- 安全模块与命名空间
- 安全密钥命名空间
- 设备命名空间
- 时间命名空间

命名空间对全局系统资源提供了一种抽象，使得定义在其中的进程将该资源视为一个自身独有的、隔离的特定全局资源实例。命名空间用于实现容器；它们在容器和宿主机系统之间提供了所需的隔离。

随着时间的推移，Linux 内核中实现了不同的命名空间。截至撰写本文时，Linux 内核中已实现了七个命名空间，如表 1-2 所列。

**表 1-2.** 现有 Linux 命名空间

| 命名空间 | 常量 |  隔离内容 |
| --- | --- | --- |
| Cgroup | `CLONE_NEWCGROUP` | Cgroup 根目录 |
| IPC | `CLONE_NEWIPC` | System V IPC、POSIX 消息队列 |
| 网络 | `CLONE_NEWNET` | 网络设备、栈、端口等 |
| 挂载 | `CLONE_NEWNS` | 挂载点 |
| PID | `CLONE_NEWPID` | 进程 ID |
| 用户 | `CLONE_NEWUSER` | 用户和组 ID |
| UTS | `CLONE_NEWUTS` | 主机名和 NIS 域名 |

让我们通过一个使用网络命名空间的简单示例来了解命名空间的工作原理。

##### 简单网络命名空间

命名空间通过将适当的 clone 标志传递给 `clone()` 系统调用来创建。对于网络命名空间，有一个命令行接口可用于演示简单的网络命名空间，如下所示：

**注意：** 创建网络命名空间需要 root 权限。

1.  创建一个名为 `stylesen-net` 的网络命名空间：

    ```
    # ip netns add stylesen-net
    ```

2.  要列出新创建的网络命名空间中的所有设备，请执行以下命令。此示例显示了默认的回环（loopback）设备。

    ```
    # ip netns exec stylesen-net ip link list
    1: lo:  mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    ```

3.  尝试 ping 回环设备：

    ```
    # ip netns exec stylesen-net ping 127.0.0.1
    connect: Network is unreachable
    ```

4.  尽管回环设备可用，但它尚未启用。启用回环设备并再次尝试 ping：

    ```
    # ip netns exec stylesen-net ip link set dev lo up
    # ip netns exec stylesen-net ping 127.0.0.1
    PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
    64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.045 ms
    64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.059 ms
    64 bytes from 127.0.0.1: icmp_seq=3 ttl=64 time=0.097 ms
    64 bytes from 127.0.0.1: icmp_seq=4 ttl=64 time=0.084 ms
    64 bytes from 127.0.0.1: icmp_seq=5 ttl=64 time=0.095 ms
    ^C
    --- 127.0.0.1 ping statistics ---
    5 packets transmitted, 5 received, 0% packet loss, time 4082ms
    rtt min/avg/max/mdev = 0.045/0.076/0.097/0.020 ms
    ```

因此，我们可以创建网络命名空间并向其中添加设备。可以创建任意数量的网络命名空间，然后在这些独立命名空间中的可用设备之间设置不同的网络配置。

#### 文件系统或 rootfs

容器所需的另一个组件是磁盘镜像，它提供了容器的根文件系统（`rootfs`）。`rootfs` 由一组文件组成，其结构类似于任何基于 GNU/Linux 的机器上挂载在根目录的文件系统。`rootfs` 的大小比典型的操作系统磁盘镜像要小，因为它不包含内核。容器与宿主机共享同一个内核。

通过让 `rootfs` 仅包含应用程序并配置其共享宿主机的 `rootfs`，可以进一步减小其大小。使用写时复制（COW）技术，多个容器可以共享单个精简的只读磁盘镜像。

### 本章小结

本章通过将容器与使用虚拟机的传统虚拟化技术进行对比，向你介绍了容器技术的世界。你还了解了容器技术的简要历史以及为支撑现代容器技术而引入的重要 Linux 内核特性。本章最后概述了实现容器化的三个基本特性（`cgroups`、命名空间和 `rootfs`）。

## 2. 安装

本章将介绍在 Ubuntu GNU/Linux 系统中安装 LXC 和 LXD 的步骤。如果你已经安装了 LXC 和 LXD 并且环境可正常运行，则可以安全地跳过本章。

LXC 受到所有现代 GNU/Linux 发行版的支持，并且你的发行版的标准软件仓库中应该已经存在 LXC 软件包。

本书中的安装、插图以及示例均使用 LXC 用户空间工具版本 2.0.7 和 LXD 版本 2.12。截至撰写本文时，这些是 Ubuntu Zesty Zapus（17.04）版本中可用的默认版本。除非另有说明，此处使用的宿主机操作系统是 Ubuntu Zesty Zapus（17.04）。



### LXC 安装

LXC 的安装涉及用户空间工具的部署，这些工具利用底层内核特性来运行容器。典型的 LXC 安装会包含以下组件：

- 一套用户空间工具
- 模板
- 库
- 语言绑定

目前上游支持两个版本的 LXC 用户空间工具：

- LXC 1.0（支持至 2019 年 6 月 1 日）
- LXC 2.0（支持至 2021 年 6 月 1 日）

#### 在 Ubuntu 上安装 LXC

在任何一个基于 Ubuntu 的系统上，由于默认软件仓库中软件包丰富，安装 LXC 并通过以下命令安装其用户空间工具：

**注意：** Ubuntu 是一个基于 Debian 的发行版。此安装方法适用于任何基于 Debian 的 GNU/Linux 发行版。对于非 Debian 系的发行版，请通过其各自的包管理器查找安装 LXC 的方法。

```
$ sudo apt install lxc
正在读取软件包列表... 完成
正在分析软件包的依赖关系树
正在读取状态信息... 完成
将会同时安装下列附加软件包：
bridge-utils cloud-image-utils debootstrap distro-info dns-root-data
dnsmasq-base libaio1 libboost-random1.62.0 libiscsi7 liblxc1 libpam-cgfs
librados2 librbd1 lxc-common lxc-templates lxc1 lxcfs python3-lxc
qemu-block-extra qemu-utils sharutils uidmap
建议安装：
cloud-utils-euca shunit2 qemu-user-static btrfs-tools lvm2 lxctl
sharutils-doc bsd-mailx | mailx
下列【新】软件包将被安装：
bridge-utils cloud-image-utils debootstrap distro-info dns-root-data
dnsmasq-base libaio1 libboost-random1.62.0 libiscsi7 liblxc1 libpam-cgfs
librados2 librbd1 lxc lxc-common lxc-templates lxc1 lxcfs python3-lxc
qemu-block-extra qemu-utils sharutils uidmap
升级了 0 个软件包，新安装了 23 个，卸载了 0 个，有 0 个软件包未被升级。
需要下载 6,255 kB 的归档。
解压缩后会消耗 25.6 MB 的额外磁盘空间。
您希望继续执行吗？[Y/n] y
获取:1 http://in.archive.ubuntu.com/ubuntu zesty/main amd64 bridge-utils amd64 1.5-9ubuntu2 [29.2 kB]
----------输出已截断----------
正在设置 librbd1 (10.2.7-0ubuntu0.17.04.1) ...
正在设置 qemu-block-extra:amd64 (1:2.8+dfsg-3ubuntu2.2) ...
正在设置 qemu-utils (1:2.8+dfsg-3ubuntu2.2) ...
正在设置 cloud-image-utils (0.30-0ubuntu2) ...
正在设置 liblxc1 (2.0.7-0ubuntu2) ...
正在设置 python3-lxc (2.0.7-0ubuntu2) ...
正在设置 lxc-common (2.0.7-0ubuntu2) ...
正在设置 lxc1 (2.0.7-0ubuntu2) ...
已创建符号链接 /etc/systemd/system/multi-user.target.wants/lxc-net.service → /lib/systemd/system/lxc-net.service。
已创建符号链接 /etc/systemd/system/multi-user.target.wants/lxc.service → /lib/systemd/system/lxc.service。
正在设置 lxc dnsmasq 配置。
正在设置 lxc (2.0.7-0ubuntu2) ...
正在设置 lxc-templates (2.0.7-0ubuntu2) ...
正在处理用于 libc-bin (2.24-9ubuntu2) 的触发器 ...
正在处理用于 systemd (232-21ubuntu3) 的触发器 ...
正在处理用于 ureadahead (0.100.0-19) 的触发器 ...
$
```

**注意：** 建议在安装 LXC 软件包之前，先对 Ubuntu Zesty 主机系统执行 `apt update` 和 `apt upgrade`，以获取 LXC 直接或间接依赖的软件包的最新版本。

如上所示安装 LXC 后，主机系统中将可以使用以下命令：

```
lxc-attach               lxc-create              lxc-snapshot
lxc-autostart            lxc-destroy             lxc-start
lxc-cgroup               lxc-device              lxc-start-ephemeral
lxc-checkconfig          lxc-execute             lxc-stop
lxc-checkpoint           lxc-freeze              lxc-top
lxc-clone                lxcfs                   lxc-unfreeze
lxc-config               lxc-info                lxc-unshare
lxc-console              lxc-ls                  lxc-usernsexec
lxc-copy                 lxc-monitor             lxc-wait
```

上述每个命令都有其专用的手册页，为命令的用法、可用选项以及附加信息提供了便捷的参考。

为了 LXC 用户空间工具能在主机操作系统中正常工作，必须确保运行中的主机内核已启用所有 LXC 支持所需的内核特性。这可以通过您刚安装的 LXC 软件包所提供的 `lxc-checkconfig` 命令来验证。`lxc-checkconfig` 命令输出中列出的所有项的状态都应显示为 `enabled`；否则，请尝试重启系统。`lxc-checkconfig` 命令的输出示例如下：

```
$ lxc-checkconfig
未在 /proc/config.gz 找到内核配置；正在搜索...
已在 /boot/config-4.10.0-22-generic 找到内核配置
--- Namespaces (命名空间) ---
Namespaces: enabled
Utsname namespace: enabled
Ipc namespace: enabled
Pid namespace: enabled
User namespace: enabled
Network namespace: enabled
--- Control groups (控制组) ---
Cgroup: enabled
Cgroup clone_children flag: enabled
Cgroup device: enabled
Cgroup sched: enabled
Cgroup cpu account: enabled
Cgroup memory controller: enabled
Cgroup cpuset: enabled
--- Misc (杂项) ---
Veth pair device: enabled
Macvlan: enabled
Vlan: enabled
Bridges: enabled
Advanced netfilter: enabled
CONFIG_NF_NAT_IPV4: enabled
CONFIG_NF_NAT_IPV6: enabled
CONFIG_IP_NF_TARGET_MASQUERADE: enabled
CONFIG_IP6_NF_TARGET_MASQUERADE: enabled
CONFIG_NETFILTER_XT_TARGET_CHECKSUM: enabled
FUSE (for use with lxcfs): enabled
--- Checkpoint/Restore (检查点/恢复) ---
checkpoint restore: enabled
CONFIG_FHANDLE: enabled
CONFIG_EVENTFD: enabled
CONFIG_EPOLL: enabled
CONFIG_UNIX_DIAG: enabled
CONFIG_INET_DIAG: enabled
CONFIG_PACKET_DIAG: enabled
CONFIG_NETLINK_DIAG: enabled
File capabilities: enabled
注意：在引导新内核之前，您可以检查其配置
用法： CONFIG=/path/to/config /usr/bin/lxc-checkconfig
$
```

**注意：** 在上例中安装 LXC 软件包的主机系统运行的是 "Linux 4.10.0-22-generic #24-Ubuntu SMP Mon May 22 17:43:20 UTC 2017 x86_64 GNU/Linux" Linux 内核版本，该版本是 Ubuntu Zesty Zapus 安装中的默认版本，未对 Linux 内核或主机系统进行任何修改。

#### LXC 默认配置

`/etc/lxc/default.conf` 是使用标准 Ubuntu 软件包安装的 LXC 的默认配置文件。此配置文件为在主机系统上创建的所有容器提供默认配置。特定于容器的覆盖配置可以在单个容器的配置文件中进行设置，该文件通常位于 `/var/lib/lxc/{container-name}/config`。

安装后，默认配置文件 `/etc/lxc/default.conf` 包含以下内容：

```
$ cat /etc/lxc/default.conf
lxc.network.type = veth
lxc.network.link = lxcbr0
lxc.network.flags = up
lxc.network.hwaddr = 00:16:3e:xx:xx:xx
$
```

网络将被设置为虚拟以太网连接类型——即，对于将要创建的每个容器，从网络桥接 `lxcbr0` 使用 `veth`。

#### LXC 的网络设置

默认情况下，容器运行在一个隔离的操作系统环境中。如果操作系统需要与容器外部的系统通信，则需要为其配置网络。Ubuntu Zesty 的 LXC 软件包包含一个使用桥接的 LXC 默认网络设置。

如果您的操作系统不包含默认的网络设置，那么以下部分将非常有用。根据您的网络需求，设置 LXC 网络的方法不止一种。让我们看几种简单的方法来做到这一点。



##### 使用桥接网络

最新的 LXC 软件包包含一些默认的网络脚本，这些脚本在启用后会为 LXC 容器设置桥接网络。这可以通过创建一个包含以下配置的文件 `/etc/default/lxc-net` 来实现：

**注意：** 使用以下命令安装 `bridge-utils`（如果尚未安装）。`bridge-utils` 软件包提供了建立桥接网络的相关工具。

```
$ sudo apt install bridge-utils
```

```
USE_LXC_BRIDGE="true"
LXC_BRIDGE="lxcbr0"
LXC_ADDR="10.0.0.1"
LXC_NETMASK="255.255.255.0"
LXC_NETWORK="10.0.0.0/24"
LXC_DHCP_RANGE="10.0.0.2,10.0.0.254"
LXC_DHCP_MAX="253"
LXC_DHCP_CONFILE=""
LXC_DOMAIN=""
```

通过这些设置，借助脚本 `/usr/lib/x86_64-linux-gnu/lxc/lxc-net`，在主机系统中创建的每个容器都会生成一个默认的桥接网络。

**注意：** 安装 LXC 软件包后，文件 `/etc/default/lxc-net` 并不会自动存在，需要由用户手动创建。

或者，编辑文件 `/etc/lxc/default.conf`，将以下内容：

```
lxc.network.type = empty
```

替换为：

```
lxc.network.type = veth
lxc.network.link = lxcbr0
lxc.network.flags = up
lxc.network.hwaddr = 00:18:5e:xx:xx:xx
```

这些设置将使得每个新创建的容器都使用基于 `lxc-net` 服务的网络。

使用上述任一配置后，按如下方式启动或重启 `lxc-net` 服务：

```
$ sudo service lxc-net restart
```

这将确保在主机系统上创建的每个容器都能正常使用网络。

##### 使用 libvirt 默认网络

此方法优于使用桥接网络进行设置。使用桥接网络有时会变得复杂，尤其是在使用笔记本电脑进行测试并且需要桥接 Wi-Fi 网络接口（如果可用）时。桥接 Wi-Fi 网络接口是一个繁琐的过程，涉及大量配置，而 libvirt 可以极大地简化网络设置，特别是在类似这样的复杂情况下。

安装所需的软件包并启动虚拟桥接：

```
$ sudo apt install libvirt-clients libvirt-daemon-system ebtables dnsmasq
$ sudo virsh net-start default
$ /sbin/ifconfig -a
```

应该会看到一个新的虚拟桥接，如下所示：

```
virbr0: flags=4099  mtu 1500
inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
ether 52:54:00:ad:2c:7a  txqueuelen 1000  (Ethernet)
RX packets 0  bytes 0 (0.0 B)
RX errors 0  dropped 0  overruns 0  frame 0
TX packets 0  bytes 0 (0.0 B)
TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

通过编辑 `/etc/lxc/default.conf` 文件，将所有容器连接到这个新的虚拟桥接，使其内容为：

```
$ sudo cat /etc/lxc/default.conf
lxc.network.type = veth
lxc.network.flags = up
lxc.network.link = virbr0
```

接下来，使默认的虚拟网络桥接接口在主机启动时自动启动：

```
$ sudo virsh net-autostart default
$ sudo virsh net-info default
名称:            default
UUID:            xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
状态:            激活
持久性:          是
自动启动:        是
桥接:            virbr0
```

##### 其他资源

以下其他有用的资源可能有助于您在基于 Debian 的操作系统中为 LXC 设置网络：

*   网络设置：[`https://wiki.debian.org/LXC#network_setup`](https://wiki.debian.org/LXC#network_setup)
*   简单桥接：[`https://wiki.debian.org/LXC/SimpleBridge`](https://wiki.debian.org/LXC/SimpleBridge)
*   伪装桥接：[`https://wiki.debian.org/LXC/MasqueradedBridge`](https://wiki.debian.org/LXC/MasqueradedBridge)
*   VLAN 网络：[`https://wiki.debian.org/LXC/VlanNetworking`](https://wiki.debian.org/LXC/VlanNetworking)

### LXD 安装

LXD 在 LXC 的基础上构建，为用户提供了全新且更优的 LXC 使用体验。LXD 使用 `liblxc` 及其 Go 语言绑定来创建和管理容器。

LXD 由三个组件构成：

*   系统级守护进程 (`lxd`)
*   命令行客户端 (`lxc`)
*   OpenStack Nova 插件 (`nova-compute-lxd`)

LXD 在基于 Ubuntu 的发行版中支持良好，但尚未为 Debian 打包。Ubuntu Zesty Zapus (17.04) 中可用的最新 LXD 软件包版本是 2.12。

#### LXD 对 LXC 的要求

LXD 2.x 需要 LXC 2.0.0 或更高版本，并且需要包含以下构建选项：

*   `apparmor`（如果使用 LXD 的 apparmor 支持）
*   `seccomp`

为了运行包括 Ubuntu 在内的各种发行版的最新版本，还应该安装 LXCFS。


好的，以下是按照您的要求翻译的文本。


#### 在 Ubuntu 上安装 LXD

在拥有庞大软件包仓库的 Ubuntu 系统上，安装 LXD 需执行以下命令。此安装使用了一个 Ubuntu Zesty Zapus (17.04) 主机，其上可用的最新 LXD 版本为 2.12。

```
$ sudo apt install lxd
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
ebtables libgolang-1.7-std1 libgolang-github-gorilla-context1
libgolang-github-gorilla-mux1 libgolang-github-gorilla-websocket1
libgolang-github-gosexy-gettext1 libgolang-github-mattn-go-colorable1
libgolang-github-mattn-go-sqlite3-1 libgolang-github-olekukonko-tablewriter1
libgolang-github-pborman-uuid1 libgolang-gocapability1
libgolang-golang-x-crypto1 libgolang-golang-x-net1 libgolang-golang-x-text1
libgolang-gopkg-flosch-pongo2.v3-1
libgolang-gopkg-inconshreveable-log15.v2-1 libgolang-gopkg-lxc-go-lxc.v2-1
libgolang-gopkg-tomb.v2-1 libgolang-gopkg-yaml.v2-1 libgolang-goprotobuf1
libgolang-petname1 lxd-client
Suggested packages:
criu lxd-tools
The following NEW packages will be installed:
ebtables libgolang-1.7-std1 libgolang-github-gorilla-context1
libgolang-github-gorilla-mux1 libgolang-github-gorilla-websocket1
libgolang-github-gosexy-gettext1 libgolang-github-mattn-go-colorable1
libgolang-github-mattn-go-sqlite3-1 libgolang-github-olekukonko-tablewriter1
libgolang-github-pborman-uuid1 libgolang-gocapability1
libgolang-golang-x-crypto1 libgolang-golang-x-net1 libgolang-golang-x-text1
libgolang-gopkg-flosch-pongo2.v3-1
libgolang-gopkg-inconshreveable-log15.v2-1 libgolang-gopkg-lxc-go-lxc.v2-1
libgolang-gopkg-tomb.v2-1 libgolang-gopkg-yaml.v2-1 libgolang-goprotobuf1
libgolang-petname1 lxd lxd-client
0 upgraded, 23 newly installed, 0 to remove and 0 not upgraded.
Need to get 11.7 MB of archives.
After this operation, 56.6 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu zesty/main amd64 ebtables amd64 2.0.10.4-3.5ubuntu1 [80.1 kB]
----------OUTPUT TRUNCATED----------
Unpacking libgolang-goprotobuf1 (0.0∼git20161116.0.224aaba-3ubuntu1) ...
Selecting previously unselected package lxd.
Preparing to unpack .../22-lxd_2.12-0ubuntu3_amd64.deb ...
Adding system user `lxd' (UID 126) ...
Adding new user `lxd' (UID 126) with group `nogroup' ...
Creating home directory `/var/lib/lxd/' ...
Adding group `lxd' (GID 133) ...
Done.
Unpacking lxd (2.12-0ubuntu3) ...
Processing triggers for ureadahead (0.100.0-19) ...
Setting up libgolang-1.7-std1 (1.7.4-2ubuntu1) ...
Setting up libgolang-gopkg-flosch-pongo2.v3-1 (3.0+git20141028.0.5e81b81-0ubuntu7) ...
Setting up libgolang-github-mattn-go-sqlite3-1 (1.1.0∼dfsg1-2ubuntu4) ...
Processing triggers for libc-bin (2.24-9ubuntu2) ...
Setting up libgolang-gopkg-lxc-go-lxc.v2-1 (0.0∼git20161126.1.82a07a6-0ubuntu3) ...
Processing triggers for systemd (232-21ubuntu3) ...
Setting up ebtables (2.0.10.4-3.5ubuntu1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/ebtables.service → /lib/systemd/system/ebtables.service.
----------OUTPUT TRUNCATED----------
Setting up lxd (2.12-0ubuntu3) ...
Created symlink /etc/systemd/system/multi-user.target.wants/ → lxd-containers.service/lib/systemd/system/lxd-containers.service.
Created symlink /etc/systemd/system/sockets.target.wants/lxd.socket → /lib/systemd/system/lxd.socket.
Setting up lxd dnsmasq configuration.
To go through the initial LXD configuration, run: lxd init
Processing triggers for libc-bin (2.24-9ubuntu2) ...
Processing triggers for systemd (232-21ubuntu3) ...
Processing triggers for ureadahead (0.100.0-19) ...
$
```

**注意：** 建议在安装 LXD 软件包之前，先在 Ubuntu 主机系统上运行 `apt update` 和 `apt upgrade`，以便获取 LXD 直接或间接依赖的最新版本软件包。

该软件包会创建一个新的 `lxd` 组，用于控制对 `lxd` 服务的访问。为方便起见，您主机系统上 `admin` 和 `sudoers` 组中的所有用户将自动添加到此组。如果您需要授予其他用户 `lxd` 访问权限，请也将他们添加到 `lxd` 组。

要继续从当前 shell 会话与 `lxd` 交互，请使用以下命令：


```
$ groups
stylesen adm cdrom sudo dip plugdev lpadmin sambashare
$ newgrp lxd
$ groups
lxd adm cdrom sudo dip plugdev lpadmin sambashare stylesen
$
```


否则，您必须关闭当前 shell 会话并启动一个新会话，该会话在启动时即应用了正确的组成员身份。

正如软件包安装时所提示的，运行 `lxd init` 命令以完成 LXD 的初始配置。如果您对默认值满意，只需按 Enter 键接受它们并启动 `lxd` 服务。以下是 `lxd` 初始配置运行的示例输出：

```
$ sudo lxd init
Do you want to configure a new storage pool (yes/no) [default=yes]?
Name of the new storage pool [default=default]:
Name of the storage backend to use (dir) [default=dir]:
Would you like LXD to be available over the network (yes/no) [default=no]? yes
Address to bind LXD to (not including port) [default=all]:
Port to bind LXD to [default=8443]:
Trust password for new clients:
Again:
Would you like stale cached images to be updated automatically (yes/no) [default=yes]?
Would you like to create a new network bridge (yes/no) [default=yes]?
What should the new bridge be called [default=lxdbr0]?
What IPv4 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]?
What IPv6 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]?
LXD has been successfully configured.
$
```

请记住您之前提供的信任密码，客户端将使用此密码来联系此 LXD 服务器。如果稍后您忘记了在 `lxd init` 期间设置的信任密码，可以在 LXD 服务器上运行以下命令来设置新密码，其中 `secret-password` 将是您的新密码：

```
$ sudo lxc config set core.trust_password secret-password
```

### 总结

在任何基于 Ubuntu 或 Debian 的发行版中，利用各自的软件包仓库来安装 LXC 和 LXD 是非常容易的。在其他常见发行版中安装和配置 LXC 和 LXD 同样简单。

## 3. LXC 与 LXD 入门

至此，您应该已经在主机上拥有了一个可正常工作的 LXC 和 LXD 安装。本章将指导您了解 LXC 和 LXD 的基本用法。

### 使用 LXC

LXC 是一种在宿主机内运行的容器，可运行一个与宿主机隔离的、功能完备的操作系统。LXC 与宿主机共享同一个内核。为了创建不同操作系统的容器，我们使用模板，这些模板是用于引导特定操作系统的脚本。



#### 模板

LXC 中提供的模板是特定于操作系统的脚本。LXC 安装所支持的每个操作系统都有一个专用的脚本。此外，还有一个名为“download”的通用脚本，它可以通过一个通用接口安装许多不同的操作系统。截至目前，download 模板可以安装表 3-1 中描述的操作系统发行版。

表 3-1.

LXC 2.0.7 - 支持的发行版、版本及架构

| 发行版 | 支持的版本 | 支持的架构 |
| --- | --- | --- |
| Alpine | 3.1, 3.2, 3.3, 3.4, 3.5, edge | amd64, armhf, i386 |
| ArchLinux | current | amd64, i386 |
| CentOS | 6, 7 | amd64, i386 |
| Debian | jessie, sid, stretch, wheezy | amd64, arm64, armel, armhf, i386, powerpc, ppc64el, s390x |
| Fedora | 22, 23, 24, 25 | amd64, i386 |
| Gentoo | current | amd64, i386 |
| openSUSE | 13.2, 42.2 | amd64 |
| Oracle | 6, 7 | amd64, i386 |
| Plamo | 5.x, 6.x | amd64, i386 |
| Ubuntu | precise, trusty, xenial, yakkety, zesty | amd64, arm64, armhf, i386, powerpc, ppc64el, s390x |

关于表 3-1，请注意以下几点：

- Debian Wheezy 在 arm64 和 ppc64el 架构上不受支持。
- Oracle 7 在 i386 架构上不受支持。
- Ubuntu Precise 在 ppc64el 和 s390x 上不受支持。Ubuntu Trusty 在 s390x 上不受支持。

#### 基本用法

图 3-1 展示了 LXC 容器的生命周期及其可能进入的各种状态。

![A441185_1_En_3_Fig1_HTML.jpg](img/A441185_1_En_3_Fig1_HTML.jpg)

图 3-1.

LXC 容器生命周期

一个简单的 LXC 生命周期包含以下步骤：

1.  `lxc-create`: 使用给定的操作系统模板和选项创建一个容器。
2.  `lxc-start`: 启动刚才创建的容器。
3.  `lxc-ls`: 列出主机系统中的所有容器。
4.  `lxc-attach`: 在容器内获取一个默认的 shell 会话。
5.  `lxc-stop`: 停止正在运行的容器，就像关闭一台机器的电源一样。
6.  `lxc-destroy`: 如果容器不再使用，则将其销毁。

##### 使用 Download 模板

让我们通过使用通用 download 模板创建一个 Debian Jessie 容器，来看看上述步骤在实践中是如何进行的。

###### lxc-create

`lxc-create` 命令使用给定的操作系统模板和提供的选项（如果有）创建容器。如下所示，`-t` 选项指定了用于创建容器的模板，在我们的示例中是 download 模板。`-n` 选项对于大多数 LXC 命令是必需的，它指定了容器的名称，或者说容器标识名称，它是一个字母数字字符串。

```
$ sudo lxc-create -t download -n example-debian-jessie
Setting up the GPG keyring
Downloading the image index

DIST      RELEASE    ARCH     VARIANT    BUILD

alpine    3.1        amd64    default    20170319_17:50
alpine    3.1        armhf    default    20161230_08:09
----------OUTPUT TRUNCATED----------
archlinux current    amd64    default    20170505_01:27
archlinux current    i386     default    20170504_01:27
centos    6          amd64    default    20170504_02:16
centos    6          i386     default    20170504_02:16
----------OUTPUT TRUNCATED----------
debian    stretch    amd64    default    20170504_02:41
debian    stretch    arm64    default    20170504_22:42
----------OUTPUT TRUNCATED----------
fedora    25         amd64    default    20170505_02:42
fedora    25         i386     default    20170504_01:27
gentoo    current    amd64    default    20170503_14:12
gentoo    current    i386     default    20170504_14:12
opensuse  13.2       amd64    default    20170320_00:53
opensuse  42.2       amd64    default    20170504_00:53
oracle    6          amd64    default    20170505_11:40
oracle    6          i386     default    20170505_12:47
----------OUTPUT TRUNCATED----------
plamo     6.x        amd64    default    20170504_22:05
plamo     6.x        i386     default    20170504_22:05
----------OUTPUT TRUNCATED----------
ubuntu    zesty      ppc64el  default    20170430_03:49
ubuntu    zesty      s390x    default    20170504_03:49

Distribution: debian
Release: jessie
Architecture: amd64
Downloading the image index
Downloading the rootfs
Downloading the metadata
The image cache is now ready
Unpacking the rootfs

You just created a Debian container (release=jessie, arch=amd64, variant=default)
To enable sshd, run: apt-get install openssh-server
For security reason, container images ship without user accounts
and without a root password.
Use lxc-attach or chroot directly into the rootfs to set a root password
or create user accounts.
$
```

现在，您已经创建了一个名为 `example-debian-jessie` 的 Debian Jessie 容器，使用的是 amd64 架构。正如 `lxc-create` 命令末尾所指出的，容器中没有设置任何用户账户或 root 密码。稍后您可以使用 `lxc-attach` 在容器中启动一个 shell 会话，以便进行此类更改。

默认情况下，`lxc-create` 命令在 `/var/lib/lxc/{container-name}` 目录中创建容器；例如，新容器将在 `/var/lib/lxc/example-debian-jessie` 目录中创建。以下是容器目录的内容：

```
$ sudo ls -alh /var/lib/lxc/example-debian-jessie
total 16K
drwxrwx---  3 root root 4.0K Jun 12 14:47 .
drwx------  4 root root 4.0K Jun 12 14:46 ..
-rw-r--r--  1 root root  844 Jun 12 14:47 config
drwxr-xr-x 22 root root 4.0K May  4 08:55 rootfs
$ sudo ls /var/lib/lxc/example-debian-jessie/rootfs
bin   dev  home  lib64    mnt  proc  run     selinux  sys  usr
boot  etc  lib   media    opt  root  sbin    srv      tmp  var
$
```

此容器特定的配置文件存在于 `/var/lib/lxc/example-debian-jessie/config`，其内容如下所示：

```
$ sudo cat /var/lib/lxc/example-debian-jessie/config
# Template used to create this container: /usr/share/lxc/templates/lxc-download
# Parameters passed to the template: --release jessie --arch amd64
# Template script checksum (SHA-1): 740c51206e35463362b735e68b867876048a8baf
# For additional config options, please look at lxc.container.conf(5)
# Uncomment the following line to support nesting containers:
#lxc.include = /usr/share/lxc/config/nesting.conf
# (Be aware this has security implications)
# Distribution configuration
lxc.include = /usr/share/lxc/config/debian.common.conf
lxc.arch = x86_64
# Container specific configuration
lxc.rootfs = /var/lib/lxc/example-debian-jessie/rootfs
lxc.rootfs.backend = dir
lxc.utsname = example-debian-jessie
# Network configuration
lxc.network.type = veth
lxc.network.link = lxcbr0
lxc.network.flags = up
lxc.network.hwaddr = 00:16:3e:44:8e:e8
$
```

默认的容器创建路径可以使用 `-P` 选项覆盖，如下所示，它将在 `/tmp` 目录中创建容器：

```
$ sudo lxc-create -P /tmp/ -t download -n example-debian-jessie
```

注意

许多 `lxc-*` 命令接受 `-P` 选项来访问特定路径上的容器。请参考各个 `lxc-*` 命令的手册页，了解哪些命令接受 `-P` 选项。



##### `lxc-start`

在使用容器之前，我们必须先通过`lxc-start`命令启动它。`lxc-start`中的`-d`选项会使容器以后台守护进程模式启动，此时启动过程的输出不可见：

```
$ sudo lxc-start -d -n example-debian-jessie
```

由于`-d`是默认模式，因此不必显式指定它。如果希望以前台模式启动容器，可以使用`-F`选项。这对于查看调试信息和完整的启动过程输出非常有用。以下是以前台模式启动容器时产生的示例输出：

```
$ sudo lxc-start -F -n example-debian-jessie
systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPARMOR)
Detected virtualization 'lxc'.
Detected architecture 'x86-64'.
Welcome to Debian GNU/Linux 8 (jessie)!
Set hostname to .
Failed to install release agent, ignoring: No such file or directory
Cannot add dependency job for unit dbus.socket, ignoring: Unit dbus.socket failed to load: No such file or directory.
[  OK  ] Reached target Remote File Systems (Pre).
[  OK  ] Reached target Paths.
[  OK  ] Reached target Encrypted Volumes.
----------OUTPUT TRUNCATED----------
Starting Getty on tty4...
[  OK  ] Started Getty on tty4.
Starting Getty on tty3...
[  OK  ] Started Getty on tty3.
Starting Getty on tty2...
[  OK  ] Started Getty on tty2.
Starting Getty on tty1...
[  OK  ] Started Getty on tty1.
Starting Console Getty...
[  OK  ] Started Console Getty.
[  OK  ] Reached target Login Prompts.
[  OK  ] Reached target Multi-User System.
Starting Update UTMP about System Runlevel Changes...
[  OK  ] Started Cleanup of Temporary Directories.
[  OK  ] Started Update UTMP about System Runlevel Changes.
Debian GNU/Linux 8 example-debian-jessie console
example-debian-jessie login:
```

##### `lxc-ls`

此命令列出宿主系统中可用的容器：

```
$ sudo lxc-ls
example-debian-jessie
$
```

`lxc-ls`还可以通过`--fancy`选项显示更多信息：

```
$ sudo lxc-ls --fancy
NAME                    STATE   AUTOSTART GROUPS IPV4         IPV6
example-debian-jessie RUNNING 0        -        10.0.3.206 -
$
```

`lxc-ls`在获取宿主系统所有容器的概览时非常实用。

##### `lxc-attach`

我们的容器`example-debian-jessie`现已启动并运行。要登录或获取容器的 shell 访问权限，我们可以首先使用`lxc-attach`。`lxc-attach`命令用于在运行中的容器内启动一个进程；或者，若未提供命令，则`lxc-attach`会在运行中的容器内提供一个 shell 会话，如下所示：

```
$ sudo lxc-attach -n example-debian-jessie
root@example-debian-jessie:/# ls
bin   dev  home  lib64    mnt  proc  run     selinux  sys  usr
boot  etc  lib   media    opt  root  sbin    srv      tmp  var
root@example-debian-jessie:/# passwd
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
root@example-debian-jessie:/# exit
$
```

注意

上面的示例运行展示了如何在容器内重置 root 密码。

##### `lxc-stop`

当我们完成对容器的操作后，可以停止容器。停止容器相当于关闭机器电源；我们可以在将来随时重新启动容器。同样，使用`lxc-stop`时必须通过`-n`选项提供容器名称：

```
$ sudo lxc-stop -n example-debian-jessie
```

容器停止后，`lxc-ls --fancy`的输出将显示容器状态为`STOPPED`，如下所示，同时也表明相应的 IPv4 地址已被释放：

```
$ sudo lxc-ls --fancy
NAME                  STATE   AUTOSTART GROUPS IPV4 IPV6
example-debian-jessie STOPPED 0       -       -       -
$
```

##### `lxc-destroy`

要从宿主系统中永久删除一个容器，请使用`lxc-destroy`命令。此命令不可逆，容器内的任何数据或更改都将丢失。仅当您不再需要该容器时才使用此命令。同样，此命令通过`-n`选项指定要销毁的容器名称：

```
$ sudo lxc-destroy -n example-debian-jessie
Destroyed container example-debian-jessie
$
```

#### 使用操作系统模板

在本节中，我们将按照与上一节相同的步骤，使用特定的操作系统模板创建一个容器。您可以在`/usr/share/lxc/templates`中找到所有可用的 LXC 操作系统模板脚本。在 LXC 2.0.7 安装中，表 3-2 中显示的模板是可用的。

表 3-2. LXC 2.0.7 中的操作系统模板脚本

| `lxc-alpine` | `lxc-debian` | `lxc-plamo` |
| --- | --- | --- |
| `lxc-altlinux` | `lxc-fedora` | `lxc-slackware` |
| `lxc-archlinux` | `lxc-gentoo` | `lxc-sparclinux` |
| `lxc-busybox` | `lxc-openmandriva` | `lxc-sshd` |
| `lxc-centos` | `lxc-opensuse` | `lxc-ubuntu` |
| `lxc-cirros` | `lxc-oracle` | `lxc-ubuntu-cloud` |

在这个例子中，我们以 fedora 模板为例进行说明。

提示

要查找任何模板可用的选项，请对模板使用`--help`选项，该选项将提供该特定模板的完整使用信息。例如：

```
$ sudo lxc-create -t fedora --help
```



##### `lxc-create`

针对特定操作系统的模板，最好显式指定操作系统发行版版本，而不是让模板脚本选择默认版本。这在下面的`lxc-create`命令执行中展示，该命令使用名为`example-fedora-25`的 Fedora 模板创建了一个容器，并将 Fedora 发行版版本指定为 25：

```
$ sudo lxc-create -t fedora -n example-fedora-25 -- --release=25
Host CPE ID from /etc/os-release:
Checking cache download in /var/cache/lxc/fedora/x86_64/25/rootfs ...
Downloading fedora minimal ...
Fetching release rpm name from http://ftp.jaist.ac.jp/pub/Linux/Fedora/releases/25/Everything/x86_64/os//Packages/f...
%  Total %   Received % Xferd Average Speed  Time     Time     Time     Current
Dload   Upload Total    Spent    Left     Speed
100 392   100 392      0 0     820     0      --:--:-- --:--:-- --:--:-- 820
100 297k  0   297k     0 0     140k    0      --:--:-- 0:00:02  --:--:-- 361k
----------输出已截断----------
Bootstrap Environment testing...
Fedora Installation Bootstrap Build...
Downloading stage 0 LiveOS squashfs file system from archives.fedoraproject.org...
Have a beer or a cup of coffee. This will take a bit (∼300MB).
----------输出已截断----------
receiving incremental file list
LiveOS/
LiveOS/squashfs.img
----------输出已截断----------
Container rootfs and config have been created.
Edit the config file to check/enable networking setup.
You have successfully built a Fedora container and cache. This cache may
be used to create future containers of various revisions. The directory
/var/cache/lxc/fedora/x86_64/bootstrap contains a bootstrap
which may no longer needed and can be removed.
A LiveOS directory exists at /var/cache/lxc/fedora/x86_64/LiveOS.
This is only used in the creation of the bootstrap run-time-environment
and may be removed.
The temporary root password is stored in:
'/var/lib/lxc/example-fedora-25/tmp_root_pass'
The root password is set up as expired and will require it to be changed
at first login, which you should do as soon as possible. If you lose the
root password or wish to change it without starting the container, you
can change it from the host by running the following command (which will
also reset the expired flag):
chroot /var/lib/lxc/example-fedora-25/rootfs passwd
$
```

> **注意**
> 
> Fedora 模板使用`curl`下载一些工件，因此如果`curl`不可用，需要使用以下命令安装它：
> ```
> $ sudo apt install curl
> ```

如前所述，Fedora 模板设置了临时 root 密码。现在我们可以启动容器了。

##### `lxc-start`

启动容器的方法在不同模板之间没有变化：

```
$ sudo lxc-start -n example-fedora-25
```

##### `lxc-ls`

让我们查看容器列表及其状态信息：

```
$ sudo lxc-ls --fancy
NAME                    STATE    AUTOSTART GROUPS IPV4           IPV6
example-fedora-25       RUNNING  0                10.0.3.207 -
$
```

##### `lxc-attach`

现在，让我们在运行的容器`example-fedora-25`中启动一个 shell 会话：

```
$ sudo lxc-attach -n example-fedora-25
[root@example-fedora-25 /]# passwd
Changing password for user root.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
[root@example-fedora-25 /]# exit
$
```

##### `lxc-stop`

以下命令停止正在运行的容器`example-fedora-25`：

```
$ sudo lxc-stop -n example-fedora-25
$ sudo lxc-ls --fancy
NAME                    STATE   AUTOSTART GROUPS IPV4 IPV6
example-fedora-25       STOPPED 0       -       -       -
$
```

##### `lxc-destroy`

要从主机系统中永久删除容器`example-fedora-25`，我们使用如下所示的`lxc-destroy`命令。请记住：此命令是不可逆的，容器内的任何数据或更改都将丢失。仅当您不再需要该容器时，才使用此命令。

```
$ sudo lxc-destroy -n example-fedora-25
Destroyed container example-fedora-25
$
```

### 使用 LXD

与 LXC 使用操作系统模板脚本来创建容器不同，LXD 使用镜像作为其容器的基础。它会从远程镜像存储下载基础镜像，或利用本地镜像存储中的可用镜像。镜像存储本质上是通过网络暴露的 LXD 服务器。

> **注意**
> 
> 有点令人困惑的是，LXD 也提供了一个`lxc`命令。这与前面描述的 LXC 包中的`lxc`命令不同。在本节的其余部分，我们使用的`lxc`命令是针对 LXD 的。LXD 使用`liblxc`API，因此产生了命名问题。

LXD 将要使用的镜像存储可以通过三种方式填充：

*   使用远程 LXD 作为镜像服务器
*   使用内置镜像远程仓库
*   手动导入镜像

#### 使用远程 LXD 作为镜像服务器

将远程镜像服务器添加为远程镜像存储后，您可以立即开始使用它。以下输出说明了这一点：

```
$ lxc remote add stylesen 192.168.1.8
$ lxc launch stylesen:image-name your-container
```

这里，`192.168.1.8`是您已配置且可从主机访问的 LXD 镜像服务器，`stylesen`是您为远程 LXD 镜像服务器提供的短名称。

#### 使用内置远程仓库

默认情况下，LXD 包配置了三个远程仓库和一个通过本地 Unix 套接字通信的本地镜像存储（`local`）。三个默认的远程仓库如下：

*   `images`：用于非 Ubuntu 发行版
*   `ubuntu`：用于稳定的 Ubuntu 镜像
*   `ubuntu-daily`：用于每日构建的 Ubuntu 镜像

要获取远程仓库列表，请使用以下命令：

```
$ lxc remote list
If this is your first time using LXD, you should also run: lxd init
To start your first container, try: lxc launch ubuntu:16.04
+---------------+---------------------+-----------------+--------+--------+
|       NAME    |         URL         |   PROTOCOL      | PUBLIC | STATIC |
+---------------+---------------------+-----------------+--------+--------+
| images  | https://images.linuxcontainers.org | simplestreams  | YES | NO  |
+---------------+---------------------+-----------------+--------+--------+
| local (default) | unix://                    |   lxd        | NO  | YES |
+---------------+---------------------+-----------------+-----+-----|-----+
| ubuntu  | https://cloud-images.ubuntu.com/releases | simplestreams | YES  | YES |
+---------------+---------------------+-----------------+--------+--------+
| ubuntu-daily | https://cloud-images.ubuntu.com/daily | simplestreams | YES  | YES |
+---------------+---------------------+-----------------+-----+-----+-----+
$
```

#### 手动导入镜像

您可以按照位于[`https://github.com/lxc/lxd/blob/master/doc/image-handling.md`](https://github.com/lxc/lxd/blob/master/doc/image-handling.md) 的规范手动创建 LXD 兼容的镜像文件。您可以使用以下命令导入使用此规范创建的镜像：

```
# lxc image import  --alias 
```



### 使用 LXD 运行你的第一个容器

在创建第一个容器之前，如果尚未运行过 `lxd init`，请按如下方式执行：

```
$ lxd init
Do you want to configure a new storage pool (yes/no) [default=yes]?
Name of the new storage pool [default=default]:
Name of the storage backend to use (dir) [default=dir]:
Would you like LXD to be available over the network (yes/no) [default=no]? yes
Address to bind LXD to (not including port) [default=all]:
Port to bind LXD to [default=8443]:
Trust password for new clients:
Again:
Would you like stale cached images to be updated automatically (yes/no) [default=yes]?
Would you like to create a new network bridge (yes/no) [default=yes]?
What should the new bridge be called [default=lxdbr0]?
What IPv4 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]?
What IPv6 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]?
LXD has been successfully configured.
$
```

你可以使用 `ubuntu:` 镜像存储库，通过以下命令导入或复制一个 Ubuntu 云镜像：

```
$ lxc image copy ubuntu:16.04 local: --alias ubuntu-xenial
Image copied successfully!
$
```

将镜像导入到 `"local:"` 镜像存储库后，你可以使用以下命令启动第一个容器：

```
$ lxc launch ubuntu-xenial first-lxd-container
Creating first-lxd-container
Starting first-lxd-container
$
```

上述命令将创建并启动一个名为 `first-lxd-container` 的新 Ubuntu 容器，可以通过以下命令确认：

```
$ lxc list
+--------------+---------+-----------+-----------+------------+-----------+
| NAME     | STATE   | IPV4           | IPV6           | TYPE       | SNAPSHOTS |
+--------------+---------+-----------+-----------+------------+-----------+
| first-   | RUNNING | 10.79\. 218.118 | fd42:fb6:bc78: | PERSISTENT | 0         |
lxd-                 (eth0)          699c:216:3eff:
container                            fe54:28d (eth0)
+--------------+---------+-----------+-----------+------------+-----------+
$
```

如果没有指定容器名称，LXD 将为其生成一个随机名称。

要进入正在运行的容器的 shell，请使用以下命令：

```
$ lxc exec first-lxd-container -- /bin/bash
root@first-lxd-container:∼# ls /
bin   dev  home  lib64  mnt  proc  run   snap  sys  usr
boot  etc  lib   media  opt  root  sbin  srv   tmp  var
root@first-lxd-container:∼#
```

要直接运行命令而不启动 shell，请使用以下命令：

```
$ lxc exec first-lxd-container -- apt-get update
```

或者，你可以使用 `lxc-tools` 软件包提供的 `lxc-console` 命令连接到 LXD 容器：

```
$ sudo lxc-console -n first-lxd-container -P /var/lib/lxd/containers -t 0
Connected to tty 0
Type  to exit the console,  to enter Ctrl+a itself
Ubuntu 16.04.2 LTS first-lxd-container console
first-lxd-container login:
$
```

LXD 容器默认创建在 `/var/lib/lxd/containers/` 目录下。例如，上述 LXD 容器（`first-lxd-container`）创建在 `/var/lib/lxd/containers/first-lxd-container` 中，而该路径是一个符号链接，指向 `lxc init` 期间定义的存储池。由于 `lxc-console` 默认在 `/var/lib/lxc/` 目录下查找容器（因为它是为 LXC 容器设计的），因此你需要传递 `-P` 选项来指定 LXD 容器的默认路径。我们可以通过以下命令查看 LXD 容器创建默认路径的结构：

```
$ sudo ls -alh /var/lib/lxd/containers/
total 16K
drwx--x--x   2 root root 4.0K Jun 12 14:21 .
drwxr-xr-x   12 lxd  nogroup 4.0K Jun 12 14:22 ..
lrwxrwxrwx   1 root root         65 Jun 12 14:21 first-lxd-container -> /var/lib/lxd/storage-pools/default/containers/first-lxd-container
-rw-r--r--   1 root root 2.8K Jun 12 14:22 lxc-monitord.log
$ sudo ls -alh /var/lib/lxd/containers/first-lxd-container/
total 24K
drwxr-xr-x+  4 165536 165536 4.0K Jun 12 14:22 .
drwxr-xr-x   3 root   root   4.0K Jun 12 14:21 ..
-r--------   1 root   root   2.2K Jun 12 14:22 backup.yaml
-rw-r--r--   1 root   root   1.6K May 16 20:56 metadata.yaml
drwxr-xr-x v 22 165536 165536 4.0K May 16 19:49 rootfs
drwxr-xr-x   2 root   root   4.0K May 16 20:56 templates
$ sudo ls /var/lib/lxd/containers/first-lxd-container/rootfs/
bin   dev  home  lib64    mnt  proc  run     snap  sys  usr
boot  etc  lib   media    opt  root  sbin    srv   tmp  var
$
```

要将文件从容器的文件系统复制到你的普通系统中，请使用以下命令：

```
$ lxc file pull first-lxd-container/etc/hosts .
```

要将文件放入容器中，请使用以下命令：

```
$ lxc file push hosts first-lxd-container/tmp/
```

要停止正在运行的容器，请使用以下命令，该命令将停止容器但保留其镜像，以便以后可以重新启动：

```
$ lxc stop first-lxd-container
$ lxc list
+---------------------+---------+------+------+------------+-----------+
|       NAME          |  STATE  | IPV4 | IPV6 |    TYPE    | SNAPSHOTS |
+---------------------+---------+------+------+------------+-----------+
| first-lxd-container | STOPPED |      |      | PERSISTENT | 0         |
+---------------------+---------+------+------+------------+-----------+
$
```

要永久移除或删除容器，请使用以下命令：

```
$ lxc delete first-lxd-container
$ lxc list
+------+-------+------+------+------+-----------+
| NAME | STATE | IPV4 | IPV6 | TYPE | SNAPSHOTS |
+------+-------+------+------+------+-----------+
$
```

### 总结

在本章中，你创建、启动了由 LXC 和 LXD 各自创建的容器，并登录其中。使用这些工具创建容器非常容易。它们轻量且易于使用，你可以在几秒钟内启动并运行。到目前为止，我们只了解了容器的一些基本用法，以便让操作系统正常工作。更高级的使用场景将在后续章节中介绍。

## 4. LXC 与 LXD 资源

本章讨论可用于创建 LXC 和 LXD 容器的各种资源。它借助图解阐述了一些 LXC 模板和 LXD 镜像的内部工作原理。LXC 安装提供了用于创建各种操作系统发行版容器的模板。每个模板都是一个 shell 脚本，它下载或引导一个包含使用 `lxc-create` 命令创建容器所需基本内容的精简系统。

### 默认 LXC 模板

`lxc-create` 命令使用 `-t` 选项将模板作为参数。我们将介绍一些常用模板及其提供的选项。

典型的 LXC 安装中可用的默认模板如下：

```
lxc-alpine              lxc-centos              lxc-fedora
lxc-oracle              lxc-sshd                lxc-altlinux
lxc-cirros              lxc-gentoo              lxc-plamo
lxc-ubuntu              lxc-archlinux           lxc-debian
lxc-openmandriva        lxc-slackware           lxc-ubuntu-cloud
lxc-busybox             lxc-download            lxc-opensuse
lxc-sparclinux
```

上一章介绍了 LXC 用于创建 LXC 容器的一些模板脚本。如你所见，download 模板与其他模板有很大不同；它使用镜像服务器来提供创建不同操作系统发行版容器所需的基础文件。其他模板则在宿主机上执行完整的发行版引导，这既耗时又依赖于宿主机资源。在接下来的几个小节中，让我们更深入地了解 download 模板和发行版特定模板的工作原理。



#### 下载模板

下载模板提供了一种通过通用接口创建不同操作系统发行版容器的方法。如前所述，下载模板使用镜像服务器来下载创建容器所需的初始数据。它使用预打包、高度压缩、经过签名的容器镜像，这些镜像来自中央镜像服务器（例如 `https://images.linuxcontainers.org/`），这提供了一种更快、更可靠的容器创建方式。镜像服务器存储着不同操作系统发行版的镜像构建。这些镜像的格式将在本章后续的“LXD 镜像格式”部分中介绍。

在资源较少的主机上，下载模板非常有用，因为它使用的是预先构建的镜像，而不是在主机上构建镜像。构建镜像涉及引导一个最小的根文件系统（rootfs）并将目标操作系统发行版的所有基础软件包安装到其中。如果网络连接速度较慢，在主机上构建镜像可能是一个耗时的过程。下载模板提供了以下选项（来自 `download template --help` 菜单）：

```
LXC 容器镜像下载器
特殊参数：
[ -h | --help ]: 打印此帮助信息并退出。
[ -l | --list ]: 列出所有可用镜像并退出。
必需参数：
[ -d | --dist  ]: 发行版名称
[ -r | --release  ]: 发行版名称/版本
[ -a | --arch  ]: 容器的架构
可选参数：
[ --variant  ]: 镜像的变体（默认值："default"）
[ --server  ]: 镜像服务器（默认值："images.linuxcontainers.org"）
[ --keyid  ]: GPG 密钥 ID（默认值：0x...）
[ --keyserver  ]: 使用的 GPG 密钥服务器
[ --no-validate ]: 禁用 GPG 验证（不推荐）
[ --flush-cache ]: 刷新本地副本（如果存在）
[ --force-cache ]: 即使过期也强制使用本地副本
LXC 内部参数（请勿手动传递！）：
[ --name  ]: 容器名称
[ --path  ]: 容器的路径
[ --rootfs  ]: 容器根文件系统的路径
[ --mapped-uid  ]: UID 映射（用户命名空间）
[ --mapped-gid  ]: GID 映射（用户命名空间）
```

以下是使用下载模板创建基于 Arch Linux 的容器的示例：

```
$ sudo lxc-create -t download -n archlinux-test -- --dist archlinux --release current --arch amd64
正在设置 GPG 密钥环...
正在下载镜像索引...
正在下载根文件系统...
正在下载元数据...
镜像缓存已就绪
正在解压根文件系统...

您刚刚创建了一个 ArchLinux 容器（发行版=current，架构=amd64，变体=default）
出于安全原因，容器镜像不附带用户账户
也没有 root 密码。
请使用 lxc-attach 或直接 chroot 进入根文件系统来设置 root 密码
或创建用户账户。
$
```

让我们更仔细地看看创建上述 Arch Linux 容器所涉及的步骤。下载模板执行以下操作：

1.  它从镜像服务器（`http://images.linuxcontainers.org/`）下载镜像索引，以确定是否可以使用提供的参数找到请求的发行版。索引包含每个可用镜像的基本信息，例如发行版、架构、创建时间戳以及镜像文件在服务器中的路径。镜像索引文件包含类似下面所示的几行内容：

    ```
    alpine;3.1;amd64;default;20170319_17:50;/images/alpine/3.1/amd64/default/20170319_17:50/
    ```

    例如，所请求的 Arch Linux 发行版的镜像文件在服务器上的路径为：`https://images.linuxcontainers.org/images/archlinux/current/amd64/default/20170505_01:27/` 该位置包含以下文件：

    ```
    SHA256SUMS            2017-05-05 04:34        232
    SHA256SUMS.asc        2017-05-05 04:34        819
    lxd.tar.xz            2017-05-05 04:34        604
    lxd.tar.xz.asc        2017-05-05 04:34        819
    meta.tar.xz           2017-05-05 04:34        556
    meta.tar.xz.asc       2017-05-05 04:34        819
    rootfs.tar.xz         2017-05-05 04:34        114M
    rootfs.tar.xz.asc     2017-05-05 04:34        819
    ```

    注意：上述列表可能有所不同，并且这里的链接有可能失效。服务器通过一个构建系统进行更新，该系统会删除不相关或旧的文件。此列表是编写本章时的文件列表。

2.  然后，下载模板会针对所请求的特定发行版，从镜像服务器 URL 下载 `rootfs.tar.xz`。这为所请求的 Arch Linux 发行版的特定版本和架构提供了特定的根文件系统。

3.  下载根文件系统之后，接着下载元数据文件。它包含设置 Arch Linux 容器所需的一些基本信息。以下是 `meta.tar.xz` 文件中存在的文件：

    ```
    config  config-user  create-message  excludes-user  expiry templates
    ```

    上述文件的内容如下：

    ```
    $ cat config
    lxc.include = LXC_TEMPLATE_CONFIG/archlinux.common.conf
    lxc.arch = x86_64
    $ cat config-user
    lxc.include = LXC_TEMPLATE_CONFIG/archlinux.common.conf
    lxc.include = LXC_TEMPLATE_CONFIG/archlinux.userns.conf
    lxc.arch = x86_64
    $ cat create-message
    您刚刚创建了一个 ArchLinux 容器（发行版=current，架构=amd64，变体=default）
    出于安全原因，容器镜像不附带用户账户
    也没有 root 密码。
    请使用 lxc-attach 或直接 chroot 进入根文件系统来设置 root 密码
    或创建用户账户。
    $ cat excludes-user
    $ cat expiry

    $ cat templates
    /etc/hostname
    /etc/hosts
    $
    ```

4.  从镜像服务器下载的上述文件会缓存在 `/var/cache/lxc/download` 文件夹中，并为每个发行版单独存放一棵目录树。只要镜像服务器中的时间戳匹配或有效期仍然有效，该缓存将用于后续创建相同类型的容器。

5.  根文件系统被提取到 `/var/lib/lxc/{容器名称}`，其中 `容器名称` 是通过 `-n` 选项提供的容器名称。

6.  提取根文件系统后，会对容器进行最小化设置，使其能够启动，并安装任何已请求的软件包。

因此，使用下载模板创建了一个具有所请求发行版、版本和架构的容器。

#### 特定发行版模板

本节将介绍两个发行版的模板：Debian 和 Fedora。



##### Debian 模板

Debian 模板提供了以下选项，这些选项与下载模板所提供的选项有很大不同：

Debian 模板专属选项可以通过在 `--` 之后传递给 `lxc-create`，具体如下：

```
lxc-create --name=名称 [-lxc-create 选项] -- [-模板选项]
用法: /usr/share/lxc/templates/lxc-debian -h|--help -p|--path= [-c|--clean] [-a|--arch=] [-r|--release=]
[--mirror=] [--security-mirror=]
[--package=]
选项 :
-h, --help             输出此帮助文本
-p, --path=路径        保存此虚拟机配置和根文件系统的目录
-a, --arch=架构        容器架构。可选值包括：i686、x86_64、
amd64、armhf、armel、powerpc。默认为宿主架构。
-r, --release=发行版   Debian 发行版。可选值包括：wheezy、jessie、stretch、sid。
默认为当前稳定版。
--mirror=镜像源       安装期间使用的 Debian 镜像源。覆盖 MIRROR
环境变量（见下文）。
--security-mirror=安全镜像源
用于安全更新的 Debian 镜像源。覆盖
SECURITY_MIRROR 环境变量（见下文）。
--packages=包名 1,包名 2,...
要安装的额外软件包列表。用逗号分隔，不含空格。
-c, --clean            仅清理缓存后终止
--enable-non-free      同时包含 Debian 的 contrib 和 non-free 仓库。
环境变量:
MIRROR                 要使用的 Debian 软件包镜像源。另请参阅上面的 --mirror 选项。
默认为 'http://httpredir.debian.org/debian'
SECURITY_MIRROR        要使用的 Debian 软件包安全镜像源。另请参阅上面的 --security-mirror 选项。
默认为 'http://security.debian.org/'
```

以下是使用 Debian 模板创建基于 Stretch 的容器的示例：

```
$ sudo lxc-create -t debian -n stretch-test -- --release stretch --packages=wget,iputils-ping --mirror=http://deb.debian.org/debian/ --security-mirror=http://deb.debian.org/debian-security/
debootstrap 位于 /usr/sbin/debootstrap
检查 /var/cache/lxc/debian/rootfs-stretch-amd64 中的缓存下载...
gpg：密钥盒 '/var/cache/lxc/debian/archive-key.gpg' 已创建
gpg：目录 '/home/stylesen/.gnupg' 已创建
gpg：新配置文件 '/home/stylesen/.gnupg/dirmngr.conf' 已创建
gpg：新配置文件 '/home/stylesen/.gnupg/gpg.conf' 已创建
gpg：/home/stylesen/.gnupg/trustdb.gpg：信任数据库已创建
gpg：密钥 7638D0442B90D010：公钥 "Debian Archive Automatic Signing Key (8/jessie) " 已导入
gpg：处理总数：1
gpg：           已导入：1
gpg：未找到最终信任的密钥
正在下载 Debian 最小系统 ...
I: 正在检索 InRelease
----------输出已截断----------
I: 基础系统安装成功。
下载完成。
正在复制根文件系统到 /var/lib/lxc/stretch-test/rootfs...正在生成区域设置（这可能需要一段时间）...
en_IN.en_IN...字符映射文件 `en_IN' 未找到：没有那个文件或目录
完成
生成完毕。
update-rc.d：错误：找不到 checkroot.sh 的 LSB 脚本
update-rc.d：错误：找不到 umountfs 的 LSB 脚本
update-rc.d：错误：找不到 hwclockfirst.sh 的 LSB 脚本
正在创建 SSH2 RSA 密钥；这可能需要一些时间 ...
----------输出已截断----------
invoke-rc.d：无法确定当前运行级别
invoke-rc.d：policy-rc.d 拒绝了启动的执行。
当前默认时区：'Etc/UTC'
现在本地时间为： 2017 年 5 月 24 日 星期三 15:13:39 UTC。
现在世界标准时间为： 2017 年 5 月 24 日 星期三 15:13:39 UTC。
Root 密码为 'root'，请更改！
正在安装软件包：wget iputils-ping
命中：1 http://deb.debian.org/debian stretch InRelease
----------输出已截断----------
正在处理 libc-bin (2.24-10) 的触发器...
W: --force-yes 已被弃用，请使用以 --allow 开头的选项之一代替。
$
```

我们来分析创建上述 Debian 容器所涉及的步骤：

1.  Debian 模板使用 `debootstrap` 创建一个最小化的 Debian 系统，其中包含提供的参数，如 `release`、`mirror` 和 `security_mirror`。如果请求的根文件系统在 `/var/cache/lxc/debian/` 目录下尚不存在，则在此文件夹中引导该最小化 Debian 系统。在 `/var/cache/lxc/debian/` 中创建的根文件系统会被复制到 `/var/lib/lxc/{容器名称}`，其中 `容器名称` 是通过 `-n` 选项传递的容器名称。  
2.  复制根文件系统后，Debian 模板脚本为新创建的容器设置基本配置。

以下是一些 Debian 模板独有的选项：

*   选项 `--packages` 接受一个逗号分隔的软件包列表，这些软件包应安装到新创建的容器中。一旦最小化的 Debian 系统根文件系统被复制到容器位置，下载模板脚本会使用 `apt` 将 `--packages` 选项提供的软件包列表安装到新创建的容器中。这发生在容器启动之前，作为容器创建过程的一部分。当我们希望在启动到容器之前，让容器设置好所有工具和已安装的软件包时，这个功能非常方便。
*   选项 `--mirror` 和 `--security-mirror` 接受 Debian 镜像源的 URL，这些镜像源将用于下载所需的任何软件包，无论是用于引导过程还是请求的额外软件包列表。某些用户可能拥有本地 Debian 镜像源，可以从中安装软件包以节省互联网带宽；否则，用户可以指向一个地理位置接近的镜像源以加快下载速度。



##### Fedora 模板

Fedora 模板提供以下选项来创建基于 Fedora 的容器：

```
来自 /etc/os-release 的主机 CPE ID：
用法：
/usr/share/lxc/templates/lxc-fedora -n|--name=
[-p|--path=] [-c|--clean] [-R|--release=]
[--fqdn=] [-a|--arch=]
[--mask-tmp]
[-h|--help]
必需参数：
-n,--name      容器名称，用作该容器的标识符
可选参数：
-p,--path      容器将被创建的路径，
默认为 /var/lib/lxc。
--rootfs       实际根文件系统的路径。
-c,--clean     清理缓存
-R,--release   新容器的 Fedora 发行版。
如果主机是 Fedora，则默认为主机的发行版。
--fqdn         完全限定域名 (FQDN)，用于 DNS 和系统命名
-a,--arch      定义容器架构 [i686,x86_64]
--mask-tmp     阻止 systemd 使用 tmpfs 覆盖挂载 /tmp。
-h,--help      打印此帮助信息
```

以下是使用 Fedora 模板创建基于 Fedora 25 发行版容器的示例：

```
$ sudo lxc-create -t fedora -n fedora-test -- --release 25
来自 /etc/os-release 的主机 CPE ID：
检查 /var/cache/lxc/fedora/x86_64/25/rootfs 中的缓存下载...
正在下载 Fedora 最小系统 ...
从 http://mirror.rise.ph/fedora/linux/releases/25/Everything/x86_64/os//Packages/f... 获取发布版 rpm 名称
  % Total    % Received % Xferd  平均速度   时间    时间   时间  当前
                                 下载   上传   总耗时  剩余  速度
----------输出已截断----------
引导环境测试...
Fedora 安装引导构建...
正在从 archives.fedoraproject.org 下载第 0 阶段 LiveOS squashfs 文件系统...
喝杯啤酒或咖啡。这需要一些时间（约 300MB）。
----------输出已截断----------
完成！
修复 rpm 数据库
下载完成。
将 /var/cache/lxc/fedora/x86_64/25/rootfs 复制到 /var/lib/lxc/fedora-test/rootfs ...
将根文件系统复制到 /var/lib/lxc/fedora-test/rootfs ...
将 root 密码存储在 '/var/lib/lxc/fedora-test/tmp_root_pass' 中
正在使 root 用户密码过期。
passwd: 成功
正在安装 fedora-release 软件包
重定向到 '/usr/bin/dnf -y install fedora-release'（参见 'man yum2dnf'）
无法设置区域设置，默认使用 C
Fedora 25 - x86_64                              4.7 MB/s |  50 MB     00:10
Fedora 25 - x86_64 - 更新                       2.0 MB/s |  23 MB     00:11
上次元数据过期检查：2017 年 5 月 25 日星期四 22:59:00 前 0:00:11。
软件包 fedora-release-25-2.noarch 已安装，跳过。
依赖关系已解决。
无需执行任何操作。
完成！
容器根文件系统和配置已创建。
编辑配置文件以检查/启用网络设置。
您已成功构建了一个 Fedora 容器和缓存。此缓存可
用于创建不同修订版本的未来容器。目录
/var/cache/lxc/fedora/x86_64/bootstrap 包含一个引导程序
该引导程序可能不再需要，可以删除。
/var/cache/lxc/fedora/x86_64/LiveOS 中存在一个 LiveOS 目录。
这仅用于创建引导运行时环境
并且可以删除。
临时 root 密码存储在：
'/var/lib/lxc/fedora-test/tmp_root_pass'
root 密码已被设置为过期，要求在首次登录时
更改，您应尽快更改。如果丢失了
root 密码或希望在不启动容器的情况下更改它，您
可以通过在主机上运行以下命令来更改它（该命令也会
重置过期标志）：
chroot /var/lib/lxc/fedora-test/rootfs passwd
$
```

创建上述 Fedora 容器涉及以下步骤：

1.  Fedora 模板会使用提供的参数（如发行版）下载一个最小的 Fedora 系统。如果请求的根文件系统尚不存在，则此最小 Fedora 系统将在 `/var/cache/lxc/fedora/` 文件夹中创建。
2.  在此最小 Fedora 系统内，设置所需的 Fedora 镜像源，并使用 `yum` 包管理器安装基本软件包。
3.  将 `/var/cache/lxc/fedora/` 中创建的根文件系统复制到 `/var/lib/lxc/{容器名称}`，其中 `容器名称` 是通过 `-n` 选项传递的容器名称。
4.  复制根文件系统后，Fedora 模板脚本会为新创建的容器设置基本配置。该模板还会生成一个 root 密码并将其复制到容器目录内的特定位置。

**注意**

要查看任何 LXC 模板脚本提供的不同选项，请使用以下命令（其中 `{名称}` 是模板的名称）：

```
$ /usr/share/lxc/templates/lxc-{名称} --help
```

所有 LXC 模板脚本都使用 `/var/cache/lxc/` 作为缓存文件夹，以存储不同发行版的最小引导根文件系统。后续用于创建已存在于缓存中的容器的 `lxc-create` 命令将使用缓存中的根文件系统，而不是从互联网下载所有内容，从而加快创建速度。每个模板对缓存使用不同的失效机制。

### LXD 镜像

LXD 使用镜像来创建容器，并且与 LXC 不同，它没有其他机制。LXD 使用与下载模板相同的镜像服务器来提供基于镜像的工作流程，并具有高级缓存和预加载支持，以保持主机缓存中的镜像为最新。由 LXD 创建的容器是从镜像服务器获取的镜像或本地创建的具有特定格式的镜像创建的。

#### LXD 镜像格式

LXD 镜像格式易于理解。LXD 镜像格式的标准内容如下：

*   容器文件系统
*   元数据文件，描述
    *   镜像的创建时间
    *   镜像的过期时间
    *   镜像支持的架构
*   可选地，一组用于配置容器的文件模板

LXD 支持两种镜像格式：

*   统一镜像（单个 tarball）
*   拆分镜像（两个 tarball）

**注意**

LXD 用于基于操作系统的容器，与应用程序容器无关。因此，LXD 不支持本文撰写时可用的任何特定于应用程序容器的标准镜像格式。换句话说，LXD 既不支持 Docker 镜像格式，也不支持其他虚拟机镜像格式。



#### 统一镜像

统一镜像格式是一个自包含的单个 tarball 压缩包，其中包含了支持 LXD 镜像所需的所有文件。这是过去官方提供的 LXD 镜像所使用的格式（如今官方镜像采用分割镜像格式，详见下一节）。该压缩包可以选择压缩或未压缩，镜像压缩包的 SHA256 校验和用作镜像标识符。

统一镜像压缩包的内容如下：

- `rootfs/`
- `metadata.yaml`
- `templates/ （可选）`

一个典型的 `metadata.yaml` 文件示例如下：

```
architecture: "x86_64"
creation_date: 1495726848
properties:
architecture: "x86_64"
description: "Ubuntu 16.04 LTS server (20170525)"
os: "ubuntu"
release: "xenial"
templates:
/etc/hostname:
when:
- create
- copy
template: hostname.tpl
/var/lib/cloud/seed/nocloud-net/meta-data:
when:
- create
- copy
template: cloud-init-meta.tpl
/var/lib/cloud/seed/nocloud-net/network-config:
when:
- create
- copy
template: cloud-init-network.tpl
/var/lib/cloud/seed/nocloud-net/user-data:
when:
- create
- copy
template: cloud-init-user.tpl
properties:
default: |
#cloud-config
{}
/var/lib/cloud/seed/nocloud-net/vendor-data:
when:
- create
- copy
template: cloud-init-vendor.tpl
properties:
default: |
#cloud-config
{}
/etc/init/console.override:
when:
- create
template: upstart-override.tpl
/etc/init/tty1.override:
when:
- create
template: upstart-override.tpl
/etc/init/tty2.override:
when:
- create
template: upstart-override.tpl
/etc/init/tty3.override:
when:
- create
template: upstart-override.tpl
/etc/init/tty4.override:
when:
- create
template: upstart-override.tpl
```

该 `metadata.yaml` 文件包含两个必填字段：`architecture` 和 `creation_date`。`architecture` 字段指定镜像适用的架构，`creation_date` 字段以 UNIX `time_t` 格式指定镜像的创建日期。元数据文件中提供的其他额外属性（extra）是为了方便用户使用，它们提供了镜像的详细描述。这些额外属性可供 `lxc image list` 等命令使用，也可用于对特定镜像执行键/值搜索。用户可以通过 `lxc image edit` 命令编辑这些额外属性，但 `architecture` 和 `creation_date` 字段是不可变的。

> **注意**  
> UNIX `time_t`（也称为 POSIX 时间）是一种描述时间点的时间系统，定义为自协调世界时（UTC）1970 年 1 月 1 日星期四 00:00:00（称为纪元）以来所经过的秒数。

#### 模板

LXD 模板使用 pongo2 模板引擎实现模板语法。模板提供了一种在容器生命周期内生成或重新生成某些文件的方法。在自定义镜像中，也可以添加自定义模板来更改或动态配置容器内的某些特定文件。前面讨论的 `metadata.yaml` 文件中的模板，其 `when` 键可以取以下值之一：

- `create`：在基于该镜像创建新容器时运行
- `copy`：在基于现有容器创建新容器时运行
- `start`：每次容器启动时运行

模板执行期间可以使用以下上下文：

- `trigger`：触发模板的事件名称
- `path`：正在应用模板的文件路径
- `container`：容器属性的键/值映射（名称、架构、特权模式和临时性）
- `config`：容器配置的键/值映射
- `devices`：分配给该容器的设备的键/值映射
- `properties`：`metadata.yaml` 中指定的模板属性的键/值映射

> **注意**  
> pongo2 是 pongo 的后继者，是一种类似 Django 语法的模板语言。该项目可自 [`https://github.com/flosch/pongo2`](https://github.com/flosch/pongo2) 获取。

#### 分割镜像

分割镜像格式包含两个独立的 tarball 压缩包，一个用于根文件系统（rootfs），另一个用于元数据（metadata）。元数据文件包含以下内容：

- `expiry`
- `create-message`
- `templates` （可选）
- `config-user`
- `config`
- `excludes-user`

根文件系统压缩包则在其根目录下直接包含容器根文件系统。解压后的 `rootfs.tar` 文件列表应包含以下文件夹：

```
$ ls
bin   dev  home  lib64  opt   root  sbin  sys  usr
boot  etc  lib   mnt    proc  run   srv   tmp  var
$
```

这两个压缩包可以选择压缩或未压缩，每个压缩包可以自行选择压缩算法，两者不必使用相同的压缩算法。这是目前撰写本文时 LXD 项目官方生成镜像所使用的格式。镜像标识符是元数据压缩包和根文件系统压缩包（按此顺序）拼接后的 SHA256 校验和。例如，要计算镜像标识符，可以在元数据和根文件系统压缩包上使用以下命令：

```
$ cat meta.tar.xz rootfs.tar.xz | sha256sum
119fd125d0c4f67525096aa5d34759cf15971fd667915dd84ad509b3d18c1848  -
$
```

许多操作系统发行版都会提供根文件系统压缩包，该压缩包可以直接用作根文件系统压缩包而无需任何修改。这是分割镜像格式相比于旧版单一镜像格式的主要优势。



#### 使用 LXD 镜像

镜像通常从远程镜像服务器获取并缓存在本地 LXD 镜像存储中，然后用于创建容器。这意味着首次使用某个镜像时，下载可能需要一些时间，但后续使用通常会快得多。

在镜像服务器上，可以通过多种不同的方式来引用镜像，例如使用镜像的短哈希、完整哈希或别名。以下是通过不同镜像标识符创建 Debian Stretch 容器的一些示例：

```
$ sudo lxc launch images:debian/stretch test-container-1
Creating test-container-1
Starting test-container-1
$ sudo lxc launch images:93e45634460f test-container-2
Creating test-container-2
Starting test-container-2
$ sudo lxc launch images:93e45634460fcd6d8107a2d9ddfb06dba18634d134ac26819af74b33d31add11 test-container-3
Creating test-container-3
Starting test-container-3
$
```

由于镜像已缓存在本地 LXD 镜像存储中，我们也可以从本地镜像存储启动容器，如下所示：

```
$ sudo lxc launch local:93e45634460f test-container-4
Creating test-container-4
Starting test-container-4
$
```

或者，我们只需执行以下操作，其中如果未指定，则默认理解为 `local:`：

```
$ sudo lxc launch 93e45634460f test-container-5
Creating test-container-5
Starting test-container-5
$
```

如前所述，当首次从远程镜像服务器创建容器时，LXD 会自动缓存镜像。它会下载镜像，将其标记为已缓存，并记录镜像的来源。如果该镜像在一段时间内（默认为 10 天）未被使用，LXD 会自动从本地镜像存储中删除缓存的镜像。默认情况下，LXD 每 6 小时检查一次远程服务器上的镜像更新，并在有新版本可用时更新本地缓存。所有这些行为都可以在 LXD 配置中进行控制。

要将未使用镜像从本地缓存中删除的默认天数（10 天）更改为其他值，请使用以下命令：

```
$ sudo lxc config set images.remote_cache_expiry 5
```

你也可以使用以下命令将自动更新间隔从默认的 6 小时修改为 24 小时，以检查远程服务器上的新版本更新：

```
$ sudo lxc config set images.auto_update_interval 24
```

要仅更新设置了 `--auto-update` 标志的缓存镜像，请使用以下命令：

```
$ sudo lxc config set images.auto_update_cached false
```

要查看在本地镜像存储/服务器上设置的配置参数，请使用以下命令。我们之前设置的配置参数如下所示：

```
$ sudo lxc config show
config:
core.https_address: '[::]:8443'
images.auto_update_cached: "false"
images.auto_update_interval: "24"
images.remote_cache_expiry: "5"
$
```

#### 复制镜像

LXD 提供了一种从远程镜像服务器复制镜像到本地镜像存储的方法，而无需立即创建或启动容器。复制的镜像稍后可用于创建容器——当你拥有网络连接时想缓存某些镜像，然后在断网时使用这些缓存的镜像创建容器，这会非常有用。

```
$ sudo lxc image copy images:debian/jessie local:
Image copied successfully!
$
$ sudo lxc image list
+-------+-------------+------+-------------+------+--------+---------------+
|别名   | 指纹        |公开  | 描述        | 架构  | 大小   | 上传日期      |
+-------+-------------+------+-------------+------+--------+---------------+
|       | 489c3fa793c4| 否   |Debian jessie |x86_64| 94.17MB| 2017 年 5 月 26 日 |
        |amd64        |      |             |      |        | 上午 9:20 (UTC)|
                                                                    (20170504_02:41)
+-------+-------------+------+-------------+------+--------+---------------+
$
```

为了避免在本地镜像存储中复制后的镜像需要记住晦涩的指纹作为镜像标识符，你可以在复制镜像时创建一个别名，如下所示：

```
$ sudo lxc image copy images:debian/stretch local: --alias debian-stretch
Image copied successfully!
$ sudo lxc image list debian
+---------+-------------+-------+-------------+-------+------+-------------+
| 别名    | 指纹        |公开   | 描述        | 架构   | 大小  | 上传日期    |
+---------+-------------+-------+-------------+-------+------+-------------+
|debian-  | 93e45634460f| 否    | Debian stretch|x86_64|95.98MB| 2017 年 5 月 26 日|
|stretch  |amd64        |      |             |       |      | 上午 9:14 (UTC)|
                                                                     (20170504_02:41)
+---------+-------------+-------+-------------+-------+------+-------------+
$
```

#### 导入镜像

如前文“LXD 镜像格式”部分所述的各种 LXD 镜像格式，可以使用本节描述的 `lxc import` 命令导入到本地镜像存储。

要导入单个压缩包或统一压缩包，并为其指定一个别名以便引用，请使用以下命令：

```
$ sudo lxc image import xenial-server-cloudimg-amd64-lxd.tar.xz --alias custom-xenial
Image imported with fingerprint: a1fca7830c07fb024fa246fb02798e3627caafd793bba81397e6a7bd8b5f547e
$ sudo lxc image list
+--------+-------------+--------+-------------+------+------+-------------+
| 别名   | 指纹        | 公开   | 描述        | 架构  | 大小  | 上传日期    |
+--------+-------------+--------+-------------+------+------+-------------+
|custom- | a1fca7830c07| 否     | Ubuntu 16.04 |x86_64|0.00MB| 2017 年 5 月 26 日|
| xenial |             |        | LTS server   |      |      | 上午 9:23 (UTC)|
                                                                      (20170525)
+--------+-------------+--------+-------------+------+------+-------------+
$

```

要导入拆分后的压缩包（即两个独立的压缩包）并指定别名，请使用以下命令：

```
$ sudo lxc image import meta.tar.gz rootfs.tar.xz --alias split-xenial
Image imported with fingerprint: e127122143e88dd7f18eae7e60cfecdc6f0c4fc5b469689def6f4a0c70fab0d7
$ sudo lxc image list
+--------+-------------+--------+------------+-------+------+--------------+
| 别名   | 指纹        | 公开   | 描述       | 架构  | 大小  | 上传日期     |
+--------+-------------+--------+------------+-------+------+--------------+
| split- | e127122143e8| 否     | Ubuntu 16.04|x86_64|81.93MB| 2017 年 5 月 26 日 |
| xenial |             |        | LTS server  |       |      | 上午 9:30 (UTC)|
                                                                       (20170525)
+--------+-------------+--------+------------+-------+------+--------------+
$
```



##### 查看与编辑镜像信息

要获取镜像的详细信息，请使用以下命令：

```
$ sudo lxc image info ubuntu:16.04
指纹: 8fa08537ae51c880966626561987153e72d073cbe19dfe5abc062713d929254d
大小: 153.70MB
架构: x86_64
公开: 是
时间戳:
创建时间: 2017/05/16 00:00 UTC
上传时间: 2017/05/16 00:00 UTC
过期时间: 2021/04/21 00:00 UTC
最后使用时间: 从未
属性:
描述: ubuntu 16.04 LTS amd64 (release) (20170516)
操作系统: ubuntu
发行版: xenial
版本: 16.04
架构: amd64
标签: release
序列号: 20170516
别名:
- 16.04
- 16.04/amd64
- default
- default/amd64
- lts
- lts/amd64
- x
- x/amd64
- xenial
- xenial/amd64
自动更新: 已禁用
$
```

使用 `lxc image edit` 命令可以在文本编辑器的帮助下编辑镜像信息，执行命令时会弹出编辑器：

```
$ sudo lxc image edit split-xenial
```

注意

在上述命令中，您可以通过别名或指纹来引用镜像。

在文本编辑器中显示的待编辑内容如下所示：

```
### 这是镜像属性的 yaml 表示形式。
### 以 '#' 开头的行将被忽略。
###
### 每个属性由一行表示：
### 示例如下：
###  description: My custom image
auto_update: false
properties:
architecture: x86_64
description: Ubuntu 16.04 LTS server (20170525)
os: ubuntu
release: xenial
public: false
```

#### 删除镜像

您可以通过以下方式从镜像仓库中删除镜像：

```
$ sudo lxc image delete 3e50ba589426
```

最后一个参数可以使用镜像别名或指纹。

#### 导出镜像

如果您想将 LXD 镜像发送给其他人，可以使用导出镜像的选项：

```
$ sudo lxc image export split-xenial
输出位于 .
$ ls * -alh
-rw------- 1 root root 82M 5 月 26 15:10 e127122143e88dd7f18eae7e60cfecdc6f0c4fc5b469689def6f4a0c70fab0d7.tar.xz
-rw------- 1 root root 456 5 月 26 15:10 meta-e127122143e88dd7f18eae7e60cfecdc6f0c4fc5b469689def6f4a0c70fab0d7.tar.gz
$
```

### 总结

在本章中，您了解了 LXC 的各种模板以及它们如何利用模板提供的某些有趣选项来工作。LXD 处理从镜像服务器下载的镜像，并使用镜像的本地缓存版本创建容器。您了解了 LXD 支持的两种不同镜像格式，并学习了如何操作远程和本地镜像服务器。

## 5. 常用虚拟化与编排工具

LXC 提供操作系统级容器，如您在前几章中所见。本章我们将介绍可用于管理 LXC 容器的各种工具。这里讨论的一些工具是通用的，适用于不同的容器化和虚拟化技术，而另一些则是 LXC 特有的。从某种意义上说，LXD 可以被视为一种提供新用户空间体验来管理 LXC 的工具。

### libvirt

libvirt 是一个可与多种虚拟化技术配合使用的库，并提供与这些技术交互的通用接口。借助 libvirt 的 LXC 驱动程序，libvirt 同样可用于管理 LXC 容器。在 Ubuntu 上安装 libvirt 很简单，您可以通过以下命令完成：

```
$ sudo apt install libvirt-bin lxc
```

您可以通过以下命令查看安装的 `libvirt-bin` 软件包版本：

```
$ sudo dpkg -s libvirt-bin | grep '^版本:'
版本: 2.5.0-3ubuntu5.1
$
```

在撰写本文时，Ubuntu 17.04 中可用的 `libvirt-bin` 版本为 2.5.0。上述命令也应安装 libvirt 的 LXC 驱动程序，但您可以通过以下命令再次确认其安装情况：

```
$ /usr/lib/libvirt/libvirt_lxc -h
/usr/lib/libvirt/libvirt_lxc: 选项需要一个参数 -- 'h'
语法: /usr/lib/libvirt/libvirt_lxc [选项]
选项
-b, --background
-n 名称, --name 名称
-c 文件描述符, --console 文件描述符
-v VETH, --veth VETH
-s 文件描述符, --handshakefd 文件描述符
-S 名称, --security 名称
-N 文件描述符, --share-net 文件描述符
-I 文件描述符, --share-ipc 文件描述符
-U 文件描述符, --share-uts 文件描述符
-h, --help
$
```

如前所述，libvirt 是一个用于管理虚拟机或容器的库，具体取决于 libvirt 库中可用的不同驱动程序。许多命令行工具使用 libvirt。其中一个工具是 `virsh`，您可以通过指定虚拟机监控程序连接 URI 参数为 `lxc:///` 来使用它管理 LXC，即 `virsh -c lxc:///`。您不必在每个 `virsh` 命令后都传递 `-c` 选项，而是可以将 `LIBVIRT_DEFAULT_URI` 环境变量设置为 `lxc:///`，以便将 LXC 作为默认连接 URI。

libvirt 使用 XML 定义来管理容器或虚拟机。让我们为将由 libvirt 管理的容器创建一个简单的 XML 定义。XML 定义如下所示：

```
$ cat lxc-vm1.xml

lxc-vm1

exe
/sbin/init

destroy
restart
destroy

/usr/lib/libvirt/libvirt_lxc

```

此 XML 配置文件可用于在 libvirt 中创建域并将其保存到磁盘：

```
$ sudo virsh -c lxc:/// define lxc-vm1.xml
域 lxc-vm1 已从 lxc-vm1.xml 定义
```

保存的 XML 配置可以按如下方式查看：

```
$ sudo virsh -c lxc:// dumpxml lxc-vm1

lxc-vm1
232530c7-2ddf-40d5-9082-670dfd87b2b3

exe
/sbin/init

destroy
restart
destroy

/usr/lib/libvirt/libvirt_lxc

$
```

此 XML 转储显示了一些原始配置中未定义的额外参数，例如 `uuid`、`currentMemory` 以及内存的 `unit`、`mac address` 等。这些是由 `virsh define` 使用默认值自动生成的。

现在域已定义，让我们创建一个基于 Debian Stretch 的 LXC 容器，该容器应与之前 XML 配置中定义的名称相同（即 `lxc-vm1`）：

```
$ sudo lxc-create -t debian -n lxc-vm1 -- --release stretch
```

注意

在前面的章节中，您已经了解到默认情况下容器是在 `/var/lib/lxc/{容器名称}` 目录内创建的。此目录应通过 `-n` 选项在 XML 配置的 `source dir` 参数中使用，该参数指向容器的 rootfs（使用先前给定的`容器名称`）。还有其他方法可以指向 rootfs 而无需使用 `lxc-create` 命令，您可以借助 libvirt 的文档来探索这些方法。

管理 LXC 容器所需的一切都已就绪，现在我们来看看一些用于管理我们新创建的 LXC 容器的管理命令。

#### 启动容器

使用 `virsh start` 命令启动容器：

```
$ sudo virsh -c lxc:/// start lxc-vm1
域 lxc-vm1 已启动
$
```

使用 `virsh list` 命令查看容器的当前状态：

```
$ sudo virsh -c lxc:/// list
Id      名称                           状态

22595 lxc-vm1                          运行中
$
```



#### 连接到容器控制台

要连接到上一节中启动的容器，请使用`virsh connect`命令，如下所示：

```
$ sudo virsh -c lxc:/// console lxc-vm1
Connected to domain lxc-vm1
Escape character is ^]
systemd 232 running in system mode. (+PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ +LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD +IDN)
Detected virtualization lxc-libvirt.
Detected architecture x86-64.
Welcome to Debian GNU/Linux 9 (stretch)!
Set hostname to .
container-getty@3.service: Cannot add dependency job, ignoring: Unit container-getty@3.service is masked.
container-getty@2.service: Cannot add dependency job, ignoring: Unit container-getty@2.service is masked.
container-getty@1.service: Cannot add dependency job, ignoring: Unit container-getty@1.service is masked.
container-getty@0.service: Cannot add dependency job, ignoring: Unit container-getty@0.service is masked.
container-getty@4.service: Cannot add dependency job, ignoring: Unit container-getty@4.service is masked.
[  OK  ] Reached target Swap.
[  OK  ] Reached target Remote File Systems.
[  OK  ] Started Forward Password Requests to Wall Directory Watch.
[  OK  ] Listening on Journal Audit Socket.
[  OK  ] Listening on Journal Socket.
[  OK  ] Listening on /dev/initctl Compatibility Named Pipe.
[  OK  ] Listening on Journal Socket (/dev/log).
[  OK  ] Reached target Sockets.
[  OK  ] Created slice System Slice.
----------OUTPUT TRUNCATED----------
[  OK  ] Started Getty on tty1.
[  OK  ] Started Getty on tty3.
[  OK  ] Started Console Getty.
[  OK  ] Started Getty on tty2.
[  OK  ] Started Getty on tty4.
[  OK  ] Reached target Login Prompts.
[  OK  ] Started OpenBSD Secure Shell server.
[  OK  ] Reached target Multi-User System.
Starting Update UTMP about System Runlevel Changes...
[  OK  ] Started Update UTMP about System Runlevel Changes.
Debian GNU/Linux 9 lxc-vm1 tty1
lxc-vm1 login:
```

如果容器中有多个控制台，你可以使用以下命令根据控制台设备名称连接到不同的控制台。在 LXC 中，控制台设备通常被命名为`console0`、`console1`、`console2`等。

```
$ sudo virsh -c lxc:/// console lxc-vm1 --devname console0
```

注意

使用`^]`或按 `Ctrl+]` 退出控制台，这与从 telnet 终端退出的方式类似。

#### 监控容器利用率

你可以使用一个名为`virt-top`的命令来监控主机上所有容器的资源利用率和活动。此命令不会随`libvirt-bin`一起默认安装，因此你必须单独安装它，操作如下：

```
$ sudo apt install virt-top
$ sudo virt-top -c lxc:///
(will open a "top" like interface to show container activities)
$
```

#### 重启容器

使用`virsh reboot`命令如下所示来重启一个 LXC 容器。该命令首先通过设备节点`/dev/initctl`向`init`进程发送消息；如果容器中不存在此设备，那么该命令会向 LXC 容器内的`PID 1`发送`SIGHUP`信号。

```
$ sudo virsh -c lxc:/// reboot lxc-vm1
Domain lxc-vm1 is being rebooted
$
```

#### 停止并销毁容器

使用`virsh shutdown`命令如下所示来请求优雅地关闭 LXC 容器。该命令首先通过设备节点`/dev/initctl`向`init`进程发送消息；如果容器中不存在此设备，那么它会向 LXC 容器内的`PID 1`发送`SIGHTERM`信号。

```
$ sudo virsh -c lxc:/// shutdown lxc-vm1
Domain lxc-vm1 is being shutdown
$
```

如果优雅关闭不起作用，请使用`virsh destroy`命令强制停止容器：

```
$ sudo virsh -c lxc:/// destroy lxc-vm1
Domain lxc-vm1 destroyed
$
```

注意

`virsh destroy`命令用于关闭容器，而不是像`lxc-destroy`（在第 [4] 章节中介绍）那样用于删除或移除容器。

#### 从 libvirt 中取消定义或删除容器

要从 libvirt 中删除或取消定义容器，请使用`virsh undefine`命令：

```
$ sudo virsh -c lxc:/// undefine lxc-vm1
Domain lxc-vm1 has been undefined
$ sudo virsh -c lxc:/// dumpxml lxc-vm1
error: failed to get domain 'lxc-vm1'
error: Domain not found: No domain with matching name 'lxc-vm1'
$
```

注意

建议在停止容器后取消定义容器。否则，正在运行的容器将从持久状态变为临时状态。如果你想知道更多，可以在 libvirt 文档中阅读关于持久状态和临时状态的内容。



### 虚拟机管理器图形界面

`virt-manager` 是一个用于管理虚拟机的桌面应用程序。它最初是为配合 KVM 使用而创建的，但后来增加了对其他虚拟化技术（如 XEN）以及容器（如 LXC）的支持。如果容器提供图形控制台，它还可以使用内置的 VNC 或 SPICE 客户端查看器显示该控制台。`virt-manager` 使用 libvirt lxc 驱动来管理 LXC 容器；因此，要在 `virt-manager` 中管理 LXC 容器，必须安装 `libvirt-bin`。在 Ubuntu 中使用以下命令安装虚拟机管理器桌面应用程序：

```
$ sudo apt install virt-manager
```

可以通过在 Ubuntu Dash 中搜索“virtual”来启动虚拟机管理器 GUI 应用程序，如图 5-1 所示。

![A441185_1_En_5_Fig1_HTML.jpg](img/A441185_1_En_5_Fig1_HTML.jpg)

图 5-1. 在 Ubuntu Dash 中搜索虚拟机管理器

或者，你也可以通过终端使用以下命令打开虚拟机管理器：

```
$ sudo virt-manager
```

无论哪种方式，应用程序都会打开一个如图 5-2 所示的 GUI。

![A441185_1_En_5_Fig2_HTML.jpg](img/A441185_1_En_5_Fig2_HTML.jpg)

图 5-2. 虚拟机管理器初始界面

要在 `virt-manager` 中处理 LXC 容器，你需要为 LXC 添加一个新的连接类型。默认连接类型（如图 5-2 所示）是 QEMU/KVM。从菜单中选择 文件 ➤ 添加连接，如图 5-3 所示。

![A441185_1_En_5_Fig3_HTML.jpg](img/A441185_1_En_5_Fig3_HTML.jpg)

图 5-3. 选择添加连接

将打开“添加连接”对话框，如图 5-4 所示。

![A441185_1_En_5_Fig4_HTML.jpg](img/A441185_1_En_5_Fig4_HTML.jpg)

图 5-4. 添加连接对话框

然后从“虚拟机监控程序”下拉菜单中选择 LXC 连接 `Libvirt-LXC (Linux 容器)`，如图 5-5 所示。

![A441185_1_En_5_Fig5_HTML.jpg](img/A441185_1_En_5_Fig5_HTML.jpg)

图 5-5. 选择 LXC 连接

保持其余设置不变，然后点击“连接”。这将列出在虚拟机管理器应用程序中新添加的连接类型，如图 5-6 所示。

![A441185_1_En_5_Fig6_HTML.jpg](img/A441185_1_En_5_Fig6_HTML.jpg)

图 5-6. 列出连接类型

在开始使用 `virt-manager` 管理 LXC 容器之前，你需要先使用 `lxc-create` 命令创建一个 LXC 容器，如下所示：

```
$ sudo lxc-create -t debian -n lxc-vm1 -- --release stretch
```

**注意：** 这是必需的，因为 `virt-manager` 期望存在一个操作系统目录树，而 `virt-manager` 尚不支持创建操作系统目录树。这在新建虚拟机屏幕中也会显示为一条警告。

让我们创建一个 LXC 操作系统级容器，然后使用 `virt-manager` 进行管理。点击“创建新虚拟机”图标，如图 5-7 所示。

![A441185_1_En_5_Fig7_HTML.jpg](img/A441185_1_En_5_Fig7_HTML.jpg)

图 5-7. 点击创建新虚拟机

这将打开“创建新虚拟机”向导的步骤 1，如图 5-8 所示。在此步骤中，你应该选择“操作系统容器”，因为这是你打算使用 LXC 创建的类型。“连接”字段应设置为 `Libvirt-LXC`。点击“前进”。

![A441185_1_En_5_Fig8_HTML.jpg](img/A441185_1_En_5_Fig8_HTML.jpg)

图 5-8. 创建新虚拟机向导的步骤 1

在“创建新虚拟机”向导的步骤 2 中，如图 5-9 所示，提供一个现有的操作系统根目录。这是你在启动向导之前已经使用 `lxc-create` 命令创建的 LXC 容器。使用此容器的 rootfs，它默认会创建在 `/var/lib/lxc/{容器名称}/rootfs` 目录下，如图 5-9 所示。点击“前进”。

![A441185_1_En_5_Fig9_HTML.jpg](img/A441185_1_En_5_Fig9_HTML.jpg)

图 5-9. 创建新虚拟机向导的步骤 2

在“创建新虚拟机”向导的步骤 3 中，提供 LXC 容器应使用的内存和 CPU 值。最大允许值如图 5-10 所示。点击“前进”。

![A441185_1_En_5_Fig10_HTML.jpg](img/A441185_1_En_5_Fig10_HTML.jpg)

图 5-10. 创建新虚拟机向导的步骤 3

在“创建新虚拟机”向导的步骤 4 中，如图 5-11 所示，为容器命名并选择网络设置。在大多数情况下，默认的 NAT 网络应该可以工作。

![A441185_1_En_5_Fig11_HTML.jpg](img/A441185_1_En_5_Fig11_HTML.jpg)

图 5-11. 创建新虚拟机向导的步骤 4

点击“完成”开始在 `virt-manager` 中创建容器，创建进度如图 5-12 所示。

![A441185_1_En_5_Fig12_HTML.jpg](img/A441185_1_En_5_Fig12_HTML.jpg)

图 5-12. 正在创建虚拟机

创建容器后，`virt-manager` 会在一个单独的窗口中弹出容器的控制台。你可以使用此控制台与容器进行交互，如图 5-13 所示。

![A441185_1_En_5_Fig13_HTML.jpg](img/A441185_1_En_5_Fig13_HTML.jpg)

图 5-13. 容器控制台

图 5-14 显示了刚刚在 `virt-manager` 中创建的容器的概览。点击其他导航菜单项，如性能、CPU、内存、引导选项、NIC、控制台 1 和文件系统，可以获取关于容器其他参数的详细信息。

![A441185_1_En_5_Fig14_HTML.jpg](img/A441185_1_En_5_Fig14_HTML.jpg)

图 5-14. 容器概览

该容器将列在 `virt-manager` 图形界面中，如图 5-15 所示，这为管理容器提供了一种便捷的方式。

![A441185_1_En_5_Fig15_HTML.jpg](img/A441185_1_En_5_Fig15_HTML.jpg)

图 5-15. 列出容器

虚拟机管理器的图形界面非常简单且易于上手。`virt-manager` 还提供了其他命令，例如下面这些，用于执行各种可以从命令行进行的虚拟机管理任务；您已经了解了如何安装 `virt-top` 命令来监控容器活动。您可以自行探索列出的其他命令。

```
virt-admin                   virt-login-shell             virt-viewer
virt-clone                   virt-xml                     virt-convert
virt-pki-validate            virt-xml-validate            virt-host-validate
virt-sanlock-cleanup         virt-install                 virt-top
```



### 使用 SaltStack 管理 LXC

SaltStack 是一个高度灵活且功能强大的配置管理与远程执行系统，可用于从中央位置管理计算基础设施，从而最大限度减少维护所需的手动或重复步骤。SaltStack 几乎可以管理任何类型的计算机系统。当需要维护大量计算机系统时，SaltStack 就能大显身手。本节假定读者已具备 SaltStack 相关知识。我们将要搭建的环境需满足以下列表中的要求。尽管可以配置任意数量的 minion，但为了演示，我们将只创建一台 salt minion 机器。图 5-16 展示了此环境的示意结构。

-   将机器 1 配置为 salt master 服务器。
-   将机器 2 配置为 salt minion。
-   借助 salt 在机器 1 上创建两个 LXC 容器，因为 salt master 本身也是一个 minion。
-   借助 salt 在机器 2 上创建三个 LXC 容器。

![A441185_1_En_5_Fig16_HTML.jpg](img/A441185_1_En_5_Fig16_HTML.jpg)

图 5-16. SaltStack 环境示意图

**注意：** salt master 和 salt minion 这两台机器均使用 Ubuntu Server 17.04（Zesty Zapus）作为操作系统。

#### Salt Master 设置

我们将从设置 salt master 服务器开始。在我的本地网络中，salt master 机器安装了 Ubuntu Server 17.04，其 IP 地址为 `192.168.1.9`，该地址将用于与机器通信。登录到将用作 salt master 服务器的机器，并安装 SaltStack——包括 salt master 和 salt minion 守护进程包，操作如下：

```
stylesen@salt-master:∼$ sudo apt install salt-master salt-minion salt-ssh salt-cloud
```

**注意：** 我们正在设置的 salt master 服务器也将充当 salt minion，这样我们就可以通过 SaltStack 控制 salt master 服务器。

在 salt 查找各种文件的默认位置创建必要的目录：

```
stylesen@salt-master:∼$ sudo mkdir -p /srv/salt
stylesen@salt-master:∼$ sudo mkdir -p /srv/formulas
stylesen@salt-master:∼$ sudo mkdir -p /srv/pillar
```

打开文件 `/etc/salt/master`，并在文件末尾添加以下内容：

```
file_roots:
base:
- /srv/salt
- /srv/formulas
pillar_roots:
base:
- /srv/pillar
```

**注意：** 配置文件 `/etc/salt/master` 使用 YAML 格式编写，因此请注意不要混用空格和制表符，并保持缩进一致。

在上述配置中，`base` 指定了默认环境。首先定义了 `file_roots` 部分，它指定了 salt master 查找配置管理指令的位置。同样，`pillar_roots` 部分指定了 pillar 配置的目录。

##### Minion 配置

由于 master 也将充当 minion，我们还需要在 master 服务器上设置 minion 配置。为此，请编辑文件 `/etc/salt/minion`，并在文件末尾添加以下内容：

```
master: 127.0.0.1
```

这指定了此 minion 的 salt master 服务器就是它自己，因为 minion 和 master 在同一台机器上。

##### 重启守护进程

完成上述所有设置后，重启守护进程以应用新的配置更改：

```
stylesen@salt-master:∼$ sudo service salt-master restart
stylesen@salt-master:∼$ sudo service salt-minion restart
```

##### 接受 Minion 密钥

我们需要验证并接受在此（master）机器上运行的 minion 的密钥。列出 salt master 已知的所有密钥：

```
stylesen@salt-master:∼$ sudo salt-key --list all
Accepted Keys:
Denied Keys:
Unaccepted Keys:
salt-master
Rejected Keys:
stylesen@salt-master:∼$
```

上一行中显示的待接受密钥是标签为 `salt-master` 的 salt minion 的密钥，该标签是 master 机器的主机名。现在，按如下方式手动验证 minion 和 `salt-master` 的指纹：

```
stylesen@salt-master:∼$ sudo salt-call key.finger --local
local:
e5:89:95:ca:7b:c1:ed:80:09:4a:32:e1:9b:1f:c7:47:05:ab:c2:de:a0:d3:c0:0e:f9:80:fa:1d:b0:25:c4:c3
stylesen@salt-master:∼$ sudo salt-key -f salt-master
Unaccepted Keys:
salt-master:  e5:89:95:ca:7b:c1:ed:80:09:4a:32:e1:9b:1f:c7:47:05:ab:c2:de:a0:d3:c0:0e:f9:80:fa:1d:b0:25:c4:c3
stylesen@salt-master:∼$
```

确认密钥匹配后，将其标记为已接受：

```
stylesen@salt-master:∼$ sudo salt-key -a salt-master
The following keys are going to be accepted:
Unaccepted Keys:
salt-master
Proceed? [n/Y] y
Key for minion salt-master accepted.
stylesen@salt-master:∼$ sudo salt-key --list all
Accepted Keys:
salt-master
Denied Keys:
Unaccepted Keys:
Rejected Keys:
stylesen@salt-master:∼$
```

使用 salt 的 `test.ping` 模块测试设置是否工作正常，操作如下：

```
stylesen@salt-master:∼$ sudo salt '*' test.ping
salt-master:
True
stylesen@salt-master:∼$
```

现在，salt master 服务器设置已完成，同一台机器上运行着一个 salt minion。

#### 远程 Salt Minion 设置

远程 salt minion 的设置与上一节演示的本地 minion 设置类似，但明显的细微差别在于它是在另一台机器上完成的。在我的本地网络中，salt minion 机器的 IP 地址为 `192.168.1.7`，该地址将用于与机器通信。登录到远程机器并安装 salt minion 守护进程，操作如下：

```
stylesen@salt-minion:∼$ sudo apt install salt-minion
```

安装 `salt-minion` 包后，我们将再次手动验证指纹。登录到 salt master 机器并获取密钥；我们将特别需要 `master.pub` 的值：

```
stylesen@salt-master:∼$ sudo salt-key -F master
Local Keys:
master.pem:   49:07:9e:6a:d3:ed:47:98:46:6a:e7:a0:02:5e:60:e9:35:43:3c:c8:95:5d:77:f8:4d:bd:e6:9d:b2:ef:ea:36
master.pub:   b5:61:ed:2f:fe:6e:f9:53:d0:57:a7:fa:7a:57:68:cb:6e:74:04:37:ab:eb:28:9d:43:43:ed:f4:52:ee:ec:ec
Accepted Keys:
salt-master:  e5:89:95:ca:7b:c1:ed:80:09:4a:32:e1:9b:1f:c7:47:05:ab:c2:de:a0:d3:c0:0e:f9:80:fa:1d:b0:25:c4:c3
stylesen@salt-master:∼$
```

在 `salt-minion` 机器上，修改 minion 配置文件 `/etc/salt/minion`，并在文件末尾附近添加以下内容：

```
master: 192.168.1.9
master_finger: 5:61:ed:2f:fe:6e:f9:53:d0:57:a7:fa:7a:57:68:cb:6e:74:04:37:ab:e\
b:28:9d:43:43:ed:f4:52:ee:ec:ec
```

将 salt master 服务器的 IP 地址从 `192.168.1.9` 更改为你网络中的适当值。`master_finger` 是从 salt master 获取的 `master.pub` 值。

完成上述配置更改后，按如下方式重启 salt minion 守护进程：

```
stylesen@salt-minion:∼$ sudo service salt-minion restart
```



##### 接受 Minion 密钥

Minion 现在应联系 Salt Master 以发送其密钥，供 Master 接受。这可以通过以下命令完成：

```
stylesen@salt-minion:∼$ sudo salt-call key.finger --local
local:
f8:2c:c5:b3:b6:52:37:68:de:b5:5f:25:f6:70:a7:1b:91:2a:16:a4:e9:43:56:d7:54:dd:bb:33:c2:f4:16:95
stylesen@salt-minion:∼$
```

在 Salt Master 机器上，列出密钥，手动验证指纹，然后如下接受密钥：

```
stylesen@salt-master:∼$ sudo salt-key --list all
已接受密钥:
salt-master
已拒绝密钥:
未接受密钥:
salt-minion
已驳回密钥:
stylesen@salt-master:∼$ sudo salt-key -f salt-minion
未接受密钥:
salt-minion:  f8:2c:c5:b3:b6:52:37:68:de:b5:5f:25:f6:70:a7:1b:91:2a:16:a4:e9:43:56:d7:54:dd:bb:33:c2:f4:16:95
stylesen@salt-master:∼$ sudo salt-key -a salt-minion
以下密钥将被接受：
未接受密钥:
salt-minion
是否继续？[n/Y] y
已接受 minion salt-minion 的密钥。
stylesen@salt-master:∼$ sudo salt-key -a salt-minion
以下密钥将被接受：
未接受密钥:
salt-minion
是否继续？[n/Y] y
已接受 minion salt-minion 的密钥。
stylesen@salt-master:∼$ sudo salt-key --list all
已接受密钥:
salt-master
salt-minion
已拒绝密钥:
未接受密钥:
已驳回密钥:
stylesen@salt-master:∼$
```

使用以下命令测试向 minion 发送消息：

```
stylesen@salt-master:∼$ sudo salt '*' test.ping
salt-minion:
True
salt-master:
True
stylesen@salt-master:∼$
```

至此，我们已成功设置好第二个 minion。接下来，我们将继续了解如何在 SaltStack 的帮助下在 minion 上创建 LXC 容器。

#### Salt LXC 管理

为了在 minion 中创建 LXC 容器，我们必须创建配置文件。配置文件是在 Master 或 Minion 配置文件中定义的配置项。

> **注意**：本节假定已在 `salt-master` 和 `salt-minion` 两台机器上安装 LXC。LXC 的安装将在第 2 章中详细说明。

让我们在 Salt Master 配置文件 `/etc/salt/master` 中添加一个简单的容器配置文件，内容如下。同时还需要一个网络配置文件，以便容器创建时具备网络功能。

```
lxc.container_profile:
debian_stretch:
template: debian
options:
release: stretch
arch: amd64
debian_jessie:
template: debian
options:
release: jessie
arch: amd64
lxc.network_profile:
debian_stretch:
eth0:
link: virbr0
type: veth
flags: up
debian_jessie:
eth0:
link: virbr0
type: veth
flags: up
```

配置完成后，按计划在 `salt-master` 机器上使用以下命令创建两个容器：

```
stylesen@salt-master:∼$ sudo salt salt-master lxc.create container1 profile=debian_stretch template=debian network_profile=debian_stretch
salt-master:

result:
True
state:

new:
stopped
old:
None
stylesen@salt-master:∼$
```

第二个容器可以从第一个容器克隆而来，如下所示：

```
stylesen@salt-master:∼$ sudo salt salt-master lxc.clone container2 orig=container1
salt-master:

result:
True
state:

new:
stopped
old:
None
stylesen@salt-master:∼$
```

现在，我们可以在 Salt Master 服务器上使用 `lxc-ls` 命令查看容器是否存在：

```
stylesen@salt-master:∼$ sudo lxc-ls --fancy
名称    状态     自动启动 组  IPV4 IPV6
container1 停止中  0            -       -       -
container2 停止中  0            -       -       -
stylesen@salt-master:∼$
```

类似地，让我们通过从 `salt-master` 执行 salt 命令，在 `salt-minion` 机器上创建三个基于 Debian Jessie 的 LXC 容器，如下所示：

```
stylesen@salt-master:∼$ sudo salt salt-minion lxc.create container3 profile=debian_jessie template=debian network_profile=debian_jessie
salt-minion:

result:
True
state:

new:
stopped
old:
None
stylesen@salt-master:∼$ sudo salt salt-minion lxc.create container4 profile=debian_jessie template=debian network_profile=debian_jessie
salt-minion:

result:
True
state:

new:
stopped
old:
None
stylesen@salt-master:∼$ sudo salt salt-minion lxc.create container5 profile=debian_jessie template=debian network_profile=debian_jessie
salt-minion:

result:
True
state:

new:
stopped
old:
None
stylesen@salt-master:∼$
```

我们可以通过在 `salt-minion` 机器上执行以下命令，来确认这三个容器已在 `salt-minion` 机器上创建：

```
stylesen@salt-minion:∼$ sudo lxc-ls --fancy
名称    状态     自动启动 组  IPV4 IPV6
container3 停止中  0            -       -       -
container4 停止中  0            -       -       -
container5 停止中  0            -       -       -
stylesen@salt-minion:∼$
```



### LXC 与 Vagrant

Vagrant 是一款流行的虚拟机管理器，用于管理基于 VirtualBox 的虚拟机。Vagrant 已通过提供插件扩展至可管理其他类型的虚拟机。借助 `vagrant-lxc` 提供插件，Vagrant 可用于管理 LXC 容器，该插件在 Ubuntu Zesty 中作为软件包提供。要使用 `vagrant-lxc` 提供插件，请按如下方式安装：

```
$ sudo apt install vagrant-lxc
```

在 Vagrant 术语中，新实例称为 vagrant box。要创建 vagrant box，首先需要创建一个目录来存放该 box，如下所示。容器本身仍会创建在默认位置 `/var/lib/lxc`。

```
$ mkdir vagrant-box-holder
$ cd vagrant-box-holder/
$
```

在此目录中，创建一个名为 `Vagrantfile` 的 Vagrant 配置文件。Vagrant 会查找这个确切名称的配置文件。该 Vagrant 文件的内容如下，用于创建我们的 LXC 容器：

```
Vagrant.configure(2) do |config|
config.vm.hostname = "vagrant-debian-jessie-lxc"
config.vm.box = "debian/jessie64"
config.vm.box_url = "https://atlas.hashicorp.com/debian/boxes/jessie64"
config.vm.provider :lxc do |lxc, override|
lxc.container_name = "vagrant-debian-jessie-lxc"
lxc.customize 'network.type', 'veth'
lxc.customize 'network.link', 'lxcbr0'
end
end
```

前面大多数参数的含义应该很明了，并且对于任何 Ruby 语言开发者来说都很熟悉。我们来看一下每个参数的作用：

*   `config.vm.hostname` 定义 vagrant box 的主机名。
*   `config.vm.box` 是 box 镜像名称，它将从 `config.vm.box_url` 指定的 box 镜像 URL 下载。
*   所有以 `lxc.*` 开头的参数都是 LXC 容器的配置参数。

要通过 Vagrant 创建我们的 LXC 容器的 vagrant box，请 `cd` 到包含 `Vagrantfile` 的 `vagrant-box-holder` 目录，然后运行 `vagrant up`，如下所示：

```
$ sudo vagrant up
Bringing machine 'default' up with 'lxc' provider...
==> default: Box 'debian/jessie64' could not be found. Attempting to find and install...
default: Box Provider: lxc
default: Box Version: >= 0
==> default: Loading metadata for box 'https://atlas.hashicorp.com/debian/boxes/jessie64'
default: URL: https://atlas.hashicorp.com/debian/boxes/jessie64
==> default: Adding box 'debian/jessie64' (v8.7.0) for provider: lxc
default: Downloading: https://atlas.hashicorp.com/debian/boxes/jessie64/versions/8.7.0/providers/lxc.box
==> default: Successfully added box 'debian/jessie64' (v8.7.0) for 'lxc'!
==> default: Importing base box 'debian/jessie64'...
==> default: Checking if box 'debian/jessie64' is up to date...
==> default: Setting up mount entries for shared folders...
default: /vagrant => /home/stylesen/vagrant-box-holder
==> default: Starting container...
==> default: Waiting for machine to boot. This may take a few minutes...
default: SSH address: 10.0.3.188:22
default: SSH username: vagrant
default: SSH auth method: private key
default:
default: Vagrant insecure key detected. Vagrant will automatically replace
default: this with a newly generated keypair for better security.
default:
default: Inserting generated public key within guest...
default: Removing insecure key from the guest if it's present...
default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
==> default: Setting hostname...
$
```

因此，vagrant box 已通过 LXC 提供插件创建并启动。我们可以按如下方式查看新创建的 vagrant box：

```
$ sudo lxc-ls --fancy
NAME                    STATE   AUTOSTART GROUPS IPV4           IPV6
vagrant-debian-jessie-lxc RUNNING 0             -          10.0.3.188 -
$
```

我们可以使用 Vagrant 的方式通过 `vagrant ssh` 登录到 vagrant box，如下所示：

```
$ sudo vagrant ssh
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
vagrant@vagrant-debian-jessie-lxc:~$ ls /
bin   dev  home  lib64    mnt  proc  run   selinux  sys  usr    var
boot  etc  lib   media    opt  root  sbin  srv      tmp  vagrant
vagrant@vagrant-debian-jessie-lxc:~$
```

`lxc-attach` 也应该能够正常工作：

```
$ sudo lxc-attach -n vagrant-debian-jessie-lxc
root@vagrant-debian-jessie-lxc:/#
```

### LXD-WebGUI

LXD-WebGUI 是一个用 AngularJS 编写的轻量级 LXD Web 管理界面。由于此 Web 界面的编写方式，它不需要任何特殊的应用服务器或数据库服务器即可运行。这使得 LXD 可以在访问 Web 界面的同一系统中安装和初始化。此外，LXD 应该可通过网络访问。

如果你之前没有按照第 2 章所述，在安装 LXD 时运行 `sudo lxd init`，请运行以下命令：

```
$ sudo lxd init
Do you want to configure a new storage pool (yes/no) [default=yes]? yes
Name of the new storage pool [default=default]: default
Name of the storage backend to use (dir, lvm) [default=dir]: dir
Would you like LXD to be available over the network (yes/no) [default=no]? yes
Would you like stale cached images to be updated automatically (yes/no) [default=yes]? yes
Would you like to create a new network bridge (yes/no) [default=yes]? yes
What should the new bridge be called [default=lxdbr0]? lxdbr0
What IPv4 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]? auto
What IPv6 address should be used (CIDR subnet notation, "auto" or "none") [default=auto]? auto
LXD has been successfully configured.
$
```

LXD-WebGUI 仍处于测试版发布状态。它无法作为原生 Ubuntu 软件包从 Ubuntu 软件源获取。以下内容说明了如何使用 Node 包管理器（`npm`）安装 LXD-WebGUI 的依赖项，并从其 git 源码安装 LXD-WebGUI 本身：

使用以下命令安装 `npm`：

```
$ sudo apt install npm
```

然后通过 `npm` 安装两个包，分别是 `bower` 和 `http-server`：

```
$ sudo npm install -g bower
npm WARN deprecated bower@1.8.0: ..psst! While Bower is maintained, we recommend Yarn and Webpack for *new* front-end projects! Yarn's advantage is security and reliability, and Webpack's is support for both CommonJS and AMD projects. Currently there's no migration path but we hope you'll help us figure out one.
/usr/local/bin/bower -> /usr/local/lib/node_modules/bower/bin/bower
/usr/local/lib
`-- bower@1.8.0
$ sudo npm install -g http-server
```

按如下方式将 `nodejs` 符号链接或复制为 `node`：

```
$ sudo ln -s /usr/bin/nodejs /usr/bin/node
```

按如下方式克隆 LXD-WebGUI 的 git 仓库：

```
$ git clone https://github.com/dobin/lxd-webgui.git lxd-webgui.git
$ cd lxd-webgui.git/
```

注意

`git` 是一个分布式版本控制系统。如果你之前没有安装过 `git`，请使用以下命令安装：

```
$ sudo apt install git-all
```

使用 `bower`（之前通过 `npm` 安装）安装 LXD-WebGUI 的所有 Web 依赖项：



```sh
$ bower install
bower not-cached        https://github.com/angular/bower-angular.git#∼1.4.0
bower resolve           https://github.com/angular/bower-angular.git#∼1.4.0
----------OUTPUT TRUNCATED----------
无法为 angular 找到合适的版本，请通过输入下方数字之一来选择：
1) angular#1.4.14 解析为 1.4.14，由 angular-loader#1.4.14、angular-mocks#1.4.14、angular-route#1.4.14 要求
2) angular#∼1.4.0 解析为 1.4.14，由 angular-seed 要求
3) angular#¹.2 解析为 1.4.14，由 ng-table#0.8.3 要求
4) angular#>=1.4.0 解析为 1.4.14，由 angular-bootstrap#1.3.3 要求
5) angular#>=1.2.18 解析为 1.4.14，由 ui-select#0.16.1 要求
6) angular#1.6.4 解析为 1.6.4，由 angular-sanitize#1.6.4 要求
在选项前添加 ! 以将其永久保存到 bower.json
? 选择 6
bower install           angular-mocks#1.4.14
bower install           angular-sanitize#1.6.4
bower install           angular-route#1.4.14
bower install           angular-bootstrap#1.3.3
bower install           ui-select#0.16.1
bower install           html5-boilerplate#5.2.0
bower install           angular#1.6.4
bower install           components-font-awesome#4.7.0
bower install           angular-loader#1.4.14
bower install           angular-ui#0.4.0
bower install           ng-table#0.8.3
bower install           bootstrap#3.3.7
bower install           underscore#1.8.3
bower install           jquery#3.2.1
angular-mocks#1.4.14 bower_components/angular-mocks
└── angular#1.6.4
angular-sanitize#1.6.4 bower_components/angular-sanitize
└── angular#1.6.4
angular-route#1.4.14 bower_components/angular-route
└── angular#1.6.4
angular-bootstrap#1.3.3 bower_components/angular-bootstrap
└── angular#1.6.4
ui-select#0.16.1 bower_components/ui-select
└── angular#1.6.4
html5-boilerplate#5.2.0 bower_components/html5-boilerplate
angular#1.6.4 bower_components/angular
components-font-awesome#4.7.0 bower_components/components-font-awesome
angular-loader#1.4.14 bower_components/angular-loader
└── angular#1.6.4
angular-ui#0.4.0 bower_components/angular-ui
ng-table#0.8.3 bower_components/ng-table
└── angular#1.6.4
bootstrap#3.3.7 bower_components/bootstrap
└── jquery#3.2.1
underscore#1.8.3 bower_components/underscore
jquery#3.2.1 bower_components/jquery
```

请注意问题 `在选项前添加 ! 以将其永久保存到 bower.json`，我们回答了 6，这将选择 Angular 版本 1.6.4——列表中最高的最新版本。

为 `http-server` 创建 SSL 证书，然后在端口 8000 启动服务器以提供 `lxd-webgui` 服务，操作如下：

```sh
$ openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes
正在生成 2048 位 RSA 私钥
.........................................++++
.......................................................................+++
无法写入 'random state'
正在将新的私钥写入 'key.pem'

您即将被要求输入将包含在证书请求中的信息。
您即将输入的内容称为专有名称或 DN。
有很多字段，但您可以留空其中一些。
对于某些字段，将有一个默认值，
如果输入 '.'，则该字段将留空。

国家名称（2 字母代码）[AU]:IN
州或省名称（全名）[Some-State]:TamilNadu
地区名称（例如，城市）[]:Chennai
组织名称（例如，公司）[Internet Widgits Pty Ltd]:Linaro Ltd
组织单位名称（例如，部门）[]:LAVA
通用名称（例如，服务器 FQDN 或您的名称）[]:lxd.stylesen.org
电子邮件地址 []:sk@stylesen.org
$ http-server -S -a 0.0.0.0 -p 8000
正在启动 http-server，通过 https 提供 ./ 服务
可访问地址：
https://127.0.0.1:8000
https://192.168.1.4:8000
按 CTRL-C 停止服务器
```

#### LXD 配置

首先创建一个自签名证书以向 LXD 验证身份：

```sh
$ openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes
正在生成 2048 位 RSA 私钥
.........................................................................+++
........+++
无法写入 'random state'
正在将新的私钥写入 'key.pem'

您即将被要求输入将包含在证书请求中的信息。
您即将输入的内容称为专有名称或 DN。
有很多字段，但您可以留空其中一些。
对于某些字段，将有一个默认值，
如果输入 '.'，则该字段将留空。

国家名称（2 字母代码）[AU]:IN
州或省名称（全名）[Some-State]:TamilNadu
地区名称（例如，城市）[]:Chennai
组织名称（例如，公司）[Internet Widgits Pty Ltd]:Linaro Ltd
组织单位名称（例如，部门）[]:LAVA
通用名称（例如，服务器 FQDN 或您的名称）[]:lxd-api.stylesen.org
电子邮件地址 []:sk@stylesen.org
```

将新创建的证书转换为 PKCS#12 证书，该证书可作为客户端证书加载到用户的网络浏览器中：

```sh
$ openssl pkcs12 -export -out cert.p12 -inkey key.pem -in cert.pem
输入导出密码：
验证 - 输入导出密码：
```

> **注意**  
> 在执行上述命令期间，如果收到 `unable to write 'random state'` 的错误，请执行以下命令删除由 root 创建的 `.rnd` 文件，然后重新运行上述命令以生成 PKCS#12 客户端证书：
> ```sh
> $ sudo rm ∼/.rnd
> ```

PKCS#12 客户端证书现在已生成，位于当前目录中，文件名为 `cert.p12`。以下列表显示了如何在 Chrome 和 Firefox 中加载客户端证书：

*   在 Chrome 中：点击右上角有三个垂直点的图标，选择设置，点击页面底部的高级，点击管理证书，点击导入，点击下一步启动证书导入向导，点击浏览，然后选择 `cert.p12` 证书。
*   在 Firefox 中：从编辑菜单中选择首选项，点击左侧菜单中的高级，点击页面上的证书选项卡，点击查看证书启动证书管理器向导，点击导入然后选择 `cert.p12` 证书。

> **注意**  
> 如果在证书导入过程中提示输入密码，请提供之前客户端证书创建时输入的相同 `导出密码`。

现在，我们需要将在同一目录中生成的 `cert.pem` 客户端证书添加为 LXD 的受信任证书，操作如下：

```sh
$ sudo lxc config trust add cert.pem
```

以下命令用于配置 LXD 在端口 9000 上侦听，并允许从 `lxd-webgui` 运行的本地主机端口 8000 访问，同时还包含一些运行 LXD API 服务器的 HTTP 特定配置：

```sh
$ sudo lxc config set core.https_address 0.0.0.0:9000
$ sudo lxc config set core.https_allowed_methods "GET, POST, PUT, DELETE, OPTIONS"
$ sudo lxc config set core.https_allowed_headers "Origin, X-Requested-With, Content-Type, Accept"
$ sudo lxc config set core.https_allowed_credentials "true"
$ sudo lxc config set core.https_allowed_origin "*"
$ sudo service lxd restart
```

现在，LXD API 服务器将在端口 9000 上侦听，可以通过以下方式验证：

```sh
$ netstat -ant | grep 9000
tcp6    0        0 :::9000              :::*                LISTEN
```

使用正确的 IP 地址和端口从您的网络浏览器访问 LXD API 服务器，如果从同一台机器提供服务，则使用 `https://localhost:9000/`，然后选择您要用于身份验证的证书，并单击“确定”，如图 5-17 所示。

![A441185_1_En_5_Fig17_HTML.jpg](img/A441185_1_En_5_Fig17_HTML.jpg)

图 5-17. 选择客户端证书

一旦证书警告被接受，LXD API 服务器将做出响应，如图 5-18 所示。



![A441185_1_En_5_Fig18_HTML.jpg](img/A441185_1_En_5_Fig18_HTML.jpg)

**图 5-18.** LXD API 服务器响应

#### 证书的必要性

以下列表说明了证书的必要性：

- `LXD` 通过端口 9000 可用的 HTTPS Web 服务器提供基于 REST 的 API，该服务器需要服务器证书。
- `LXD-WebGUI` 通过端口 8000 可用的 Web 服务器以 HTTPS 方式提供服务，该服务器同样需要服务器证书。
- 对 `LXD` API 的认证通过存储在用户 Web 浏览器中的客户端证书执行。`LXD-WebGUI` 向 `LXD` API 服务器发送 HTTP 请求，这些请求也应通过此客户端证书进行认证。

#### 使用 LXD-WebGUI

现在，我们已准备就绪，可以访问托管在端口 8000 的 `LXD-WebGUI`。当我们访问 `LXD-WebGUI` 服务器时，将打开如图 5-19 所示的“设置”页面。

![A441185_1_En_5_Fig19_HTML.jpg](img/A441185_1_En_5_Fig19_HTML.jpg)

**图 5-19.** 设置页面

> **注意：** 如果连接到 `LXD` API 服务器时出现连接错误，请取消选中 `Send XHRs with credentials`（发送带凭据的 XHR），尤其是在通过除 `localhost` 之外的 IP 地址从不同机器访问时。在此处阅读更多关于 XHR 的信息：[`https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials)。

让我们使用 `LXD-WebGUI` 创建一个新容器。在创建容器之前，请查看图 5-20，了解此 LXD 服务器中可用的镜像。

![A441185_1_En_5_Fig20_HTML.jpg](img/A441185_1_En_5_Fig20_HTML.jpg)

**图 5-20.** LXD 服务器中的可用镜像

> **注意：** 图 5-20 中显示的可用镜像是已复制到 `local:` 镜像服务器中的镜像。详细信息请参阅第 4 章的“导入镜像”部分。

让我们使用 `lxd-webgui` 创建一个基于 Debian Stretch 的容器，为此我们需要转到“添加容器”页面，如图 5-21 所示。

![A441185_1_En_5_Fig21_HTML.jpg](img/A441185_1_En_5_Fig21_HTML.jpg)

**图 5-21.** 添加容器页面

点击 **Add Container**（添加容器）按钮，容器将立即被创建并列出在“容器”页面上。该容器将以 `Stopped`（已停止）状态被添加，如图 5-22 所示。

![A441185_1_En_5_Fig22_HTML.jpg](img/A441185_1_En_5_Fig22_HTML.jpg)

**图 5-22.** 容器列表

对于特定容器，点击 **Actions**（操作）列中的 **Start**（启动）按钮以启动容器运行。一旦容器开始运行，我们就可以在网页上直接访问容器的控制台，如图 5-23 所示。

![A441185_1_En_5_Fig23_HTML.jpg](img/A441185_1_En_5_Fig23_HTML.jpg)

**图 5-23.** 运行中的容器

点击 **Details**（详情）按钮以获取关于该容器的更多信息，如图 5-24 所示。

![A441185_1_En_5_Fig24_HTML.jpg](img/A441185_1_En_5_Fig24_HTML.jpg)

**图 5-24.** 容器详情

`LXD-WebGUI` 为管理 LXD 容器提供了一个轻量级、易于使用的图形用户界面。

### 总结

容器类似于虚拟化；许多常见的虚拟化管理工具都能够处理容器。当需要管理大量容器集群时，使用管理工具就变得至关重要。本章仅介绍了少数管理和编排工具，尽管市场上有很多可用的工具。几乎所有现代编排工具（如 `Ansible`、`Puppet` 等）都以插件形式提供 LXC 集成。已经熟悉特定管理或编排工具的用户可以继续毫无困难地使用它们来管理容器。

## 6. 使用案例

学习新技术是值得追求的，但要完全理解该技术，你需要将其付诸实践。既然你已经从前面章节中牢固掌握了 LXC 和 LXD 的知识，本章将推荐一些使用案例，你可以按照这些案例在实践中应用 LXC 和 LXD。当然，除了本章讨论的内容之外，LXC 和 LXD 还有许多其他可能的应用。本章描述的使用案例为你自行探索其他可能性奠定了极好的基础。

LXC 和 LXD 的一些常见使用案例源于以下需求：

- 需要一个隔离的开发环境而不污染你的宿主机
- 生产服务器内的隔离，以及在同一台服务器上独立运行多个服务的可能性
- 需要使用同一软件的多个版本或不同的操作系统环境测试东西
- 尝试不同的 GNU/Linux 发行版的新版本，而无需将其安装在物理宿主机上
- 尝试某个软件或开发栈，该软件或栈在试用后可能会或可能不会被使用
- 在你的主要开发机器或生产服务器中安装多种类型的软件，并进行长期维护
- 在实际执行任何安装或维护任务之前，在生产机器上进行预演
- 通过为不同用户或客户端运行多个服务，实现服务器资源的更好利用和供应
- 高密度虚拟私有服务器托管，在其中需要隔离但又不需要完全虚拟化的开销
- 与虚拟机中复杂的访问方法相比，从容器的层面更容易访问宿主机硬件
- 具有不同定制配置的多个构建环境


### 使用 Pelican 静态网站生成器

在本节中，我们将探讨如何在容器内使用名为 Pelican 的静态网站生成器来安装和设置一个静态网站。Pelican 采用 Python 编写。

首先，通过以下命令创建一个名为 `ubuntu-pelican` 的 Ubuntu Zesty 容器：

```
$ sudo lxc-create -t ubuntu -n ubuntu-pelican -- --release zesty
```

容器创建完成后，使用以下命令启动并登录到容器：

```
$ sudo lxc-start -n ubuntu-pelican
$ sudo lxc-attach -n ubuntu-pelican
root@ubuntu-pelican:/#
```

与所有基于 Debian 的系统一样，在安装任何软件之前，确保系统保持最新状态是一个良好实践。更新系统可确保您拥有最新版本的软件包，并且安全更新（如有）已应用到系统中。在我们刚刚创建的 Ubuntu 容器内，通过以下命令执行此操作：

```
root@ubuntu-pelican:/# apt update
root@ubuntu-pelican:/# apt upgrade
```

现在系统已确认保持最新状态，我们将安装 Pelican、Emacs 文本编辑器、net-tools 以及 Apache2 Web 服务器，以提供由 Pelican 生成的静态页面。以下命令将安装必要的软件包：

```
root@ubuntu-pelican:/# apt install pelican emacs25-nox net-tools apache2
```

Pelican 现在已安装在容器中。我们已准备好使用 Pelican 启动一个新网站项目：

```
root@ubuntu-pelican:/# pelican-quickstart
Welcome to pelican-quickstart v3.7.1.
This script will help you create a new Pelican-based website.
Please answer the following questions so this script can generate the files
needed by Pelican.
> Where do you want to create your new web site? [.] demosite
> What will be the title of this web site? Demo Static Website
> Who will be the author of this web site? stylesen
> What will be the default language of this web site? [en]
> Do you want to specify a URL prefix? e.g., http://example.com   (Y/n) n
> Do you want to enable article pagination? (Y/n) y
> How many articles per page do you want? [10]
> What is your time zone? [Europe/Paris] Asia/Kolkata
> Do you want to generate a Fabfile/Makefile to automate generation and publishing? (Y/n) y
> Do you want an auto-reload & simpleHTTP script to assist with theme and site development? (Y/n) y
> Do you want to upload your website using FTP? (y/N) n
> Do you want to upload your website using SSH? (y/N) n
> Do you want to upload your website using Dropbox? (y/N) n
> Do you want to upload your website using S3? (y/N) n
> Do you want to upload your website using Rackspace Cloud Files? (y/N) n
> Do you want to upload your website using GitHub Pages? (y/N) n
Done. Your new project is available at /demosite
root@ubuntu-pelican:/#
```

通过上述脚本，Pelican 已在 `/demosite` 目录中引导了我们的新网站项目：

```
root@ubuntu-pelican:/# cd demosite/
root@ubuntu-pelican:/demosite# ls
content         fabfile.py      output                 publishconf.py
develop_server.sh       Makefile       pelicanconf.py
root@ubuntu-pelican:/demosite#
```

在 Pelican 快速启动过程中，我们选择了使用 Makefile 来自动化生成和发布。因此，Pelican 在此目录中创建了一个 `Makefile`，所以我们还需要在容器中安装 `make`（一个构建工具）来生成我们的静态网站：

```
root@ubuntu-pelican:/demosite# apt install make
```

如下所示，我们在 `content` 目录内创建一个 `pages` 目录，用于存放演示站点的所有静态页面。然后，使用 `content/pages/` 目录中的 `home.md` 文件以及示例内容，在我们的演示站点中创建主页。

```
root@ubuntu-pelican:/demosite# mkdir content/pages
root@ubuntu-pelican:/demosite# emacs content/pages/home.md
root@ubuntu-pelican:/demosite# cat content/pages/home.md
Title: My Home Page
Category: Home
Tags: pelican, publishing, demo, sample
Authors: Senthil Kumaran S
This is the home page of this demo site.
root@ubuntu-pelican:/demosite #
```

现在，我们已拥有一个包含单个页面的简单演示站点，接下来使用 `make` 生成网站，操作如下：

```
root@ubuntu-pelican:/demosite# make html
pelican /demosite/content -o /demosite/output -s /demosite/pelicanconf.py
Done: Processed 0 articles, 0 drafts, 1 page and 0 hidden pages in 0.08 seconds.
root@ubuntu-pelican:/demosite#
```

上述命令在 `output` 目录中生成网站的静态文件，如下所示：

```
root@ubuntu-pelican:/demosite# ls output/ -alh
total 36K
drwxr-xr-x 4 root root 4.0K Jun 10 17:12 .
drwxr-xr-x 4 root root 4.0K Jun 10 17:08 ..
-rw-r--r-- 1 root root 2.2K Jun 10 17:12 archives.html
-rw-r--r-- 1 root root 2.2K Jun 10 17:12 authors.html
-rw-r--r-- 1 root root 2.1K Jun 10 17:12 categories.html
-rw-r--r-- 1 root root 2.1K Jun 10 17:12 index.html
drwxr-xr-x 2 root root 4.0K Jun 10 17:12 pages
-rw-r--r-- 1 root root 2.2K Jun 10 17:12 tags.html
drwxr-xr-x 4 root root 4.0K Jun 10 17:08 theme
root@ubuntu-pelican:/demosite#
```

接下来，我们将网站内容复制到 Apache2 Web 根目录，这样 Apache2 Web 服务器将会提供我们的网站服务：

```
root@ubuntu-pelican:/demosite# cp output/* /var/www/html/ -rf
```

要访问我们新发布的网站，我们需要使用以下命令找出容器的 IP 地址：

```
root@ubuntu-pelican:/demosite# ifconfig eth0
eth0: flags=4163  mtu 1500
inet 192.168.122.150  netmask 255.255.255.0  broadcast 192.168.122.255
inet6 fe80::216:3eff:fee2:98da  prefixlen 64  scopeid 0x20
ether 00:16:3e:e2:98:da  txqueuelen 1000  (Ethernet)
RX packets 72250  bytes 105161334 (105.1 MB)
RX errors 0  dropped 0  overruns 0  frame 0
TX packets 28468  bytes 1931727 (1.9 MB)
TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
root@ubuntu-pelican:/demosite#
```

现在我们知道了容器的 IP 地址是 `192.168.122.150`。使用此 IP 地址通过 Web 浏览器访问网站，将打开我们演示站点的索引页面，如图 6-1 所示。

![A441185_1_En_6_Fig1_HTML.jpg](img/A441185_1_En_6_Fig1_HTML.jpg)

图 6-1. Pelican 生成的演示站点

点击我们演示站点上的“My Home Page”链接，将跳转到如图 6-2 所示的主页。

![A441185_1_En_6_Fig2_HTML.jpg](img/A441185_1_En_6_Fig2_HTML.jpg)

图 6-2. 演示站点主页

如上所示，我们可以在 LXC 容器内使用 Pelican 静态网站生成器发布一个静态网站。



### 在 LXC 中运行 Android CTS

这是我开始研究 LXC 的主要场景。为了与智能手机、平板电脑等 Android 设备通信，我们使用了诸如 `fastboot` 和 `adb` 之类的工具。Android 兼容性测试套件 (CTS) 是一组在 Android 设备上运行的测试，用于检查被测设备 (DUT) 的兼容性。CTS 是一个庞大的测试套件，运行时间很长。它由一台主机驱动；主机将测试发送到 DUT，并在每个测试用例在 DUT 上完成后收集测试结果。根据您运行的 CTS 版本，主机上可能需要安装特定版本的 Java 和其他工具。这使得在同一台机器上维护和使用多个版本的 CTS 变得困难。在这种情况下使用 LXC 将帮助我们运行 CTS，并可以选择从不同的操作系统和不同的 Java 版本运行 CTS。

在本节中，我将演示如何从运行 Debian Jessie 的 LXC 容器中运行 CTS。DUT 是一台已加载工厂镜像并启用用户调试模式的 Nexus 4 手机。Nexus 4 中的 Android 工厂镜像是 Lollipop（即 5.1.1，LMY48T）。CTS 版本是 Android 5.1 R20 兼容性测试套件 (CTS) - ARM，这是撰写本文时可用的最新兼容 CTS。设置如图 6-3 所示。

![A441185_1_En_6_Fig3_HTML.jpg](img/A441185_1_En_6_Fig3_HTML.jpg)

图 6-3. LXC 与 Nexus 4 的通信

> **注意**  
> 本节假设您具备一定的 Android 知识，包括如何使用 Android 工具（如 `fastboot` 和 `adb`）。此外，您应该知道如何让 DUT 进入 fastboot 模式并启用用户调试模式。

在本用例中，Debian Jessie 是我们的容器操作系统。Android 5.1 R20 兼容性测试套件 (CTS) - ARM 需要 OpenJDK 版本 7.0，该版本在 Debian Jessie 中可用。这是之前强调的灵活运行特定版本软件能力的一个很好演示。

首先，创建、启动并连接到一个 Debian Jessie LXC 容器：

```
$ sudo lxc-create -t debian -n jessie-cts -- --release jessie --packages "systemd,systemd-sysv"
$ sudo lxc-start -n jessie-cts
$ sudo lxc-attach -n jessie-cts
root@jessie-cts:/#
```

和之前一样，更新并升级 `jessie-cts` 容器内的软件包，以确保我们拥有最新的软件包和安全更新：

```
root@jessie-cts:/# apt update
root@jessie-cts:/# apt upgrade
```

首先，我们将了解如何通过 `adb` 或 `fastboot` 从 LXC 容器访问 Android 设备。当 Nexus 4 通过 USB 线缆插入我的主机时，我在 `lsusb` 输出中看到以下内容：

```
$ lsusb
Bus 002 Device 005: ID 17ef:1013 Lenovo
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 005: ID 138a:0017 Validity Sensors, Inc. Fingerprint Reader
Bus 001 Device 004: ID 5986:0706 Acer, Inc
Bus 001 Device 003: ID 8087:0a2b Intel Corp.
Bus 001 Device 002: ID 058f:9540 Alcor Micro Corp. AU9540 Smartcard Reader
Bus 001 Device 016: ID 0835:1601 Action Star Enterprise Co., Ltd
Bus 001 Device 015: ID 17ef:1013 Lenovo
Bus 001 Device 035: ID 18d1:4ee2 Google Inc. Nexus 4 (debug)
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
$
```

> **注意**  
> `lsusb` 是一个通过 `usbutils` 软件包提供的命令。如果主机和 LXC 容器 `jessie-cts` 中尚未安装 `usbutils`，请使用以下命令进行安装：
> 
> ```
> $ sudo apt install usbutils
> ```

上面的输出显示 Nexus 4 (Google Inc.) 连接在 USB 总线 001 上，设备号为 023。Nexus 4 设备的实际路径转换如下：

```
/dev/bus/usb/001/035
```

在 LXC 内部，尽管 Nexus 4 出现在 `lsusb` 输出中如下所示，但 `adb` 或 `fastboot` 还无法访问此设备：

```
root@jessie-cts:/# lsusb
Bus 002 Device 005: ID 17ef:1013 Lenovo
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 005: ID 138a:0017 Validity Sensors, Inc. Fingerprint Reader
Bus 001 Device 004: ID 5986:0706 Acer, Inc
Bus 001 Device 003: ID 8087:0a2b Intel Corp.
Bus 001 Device 002: ID 058f:9540 Alcor Micro Corp. AU9540 Smartcard Reader
Bus 001 Device 016: ID 0835:1601 Action Star Enterprise Co., Ltd
Bus 001 Device 015: ID 17ef:1013 Lenovo
Bus 001 Device 035: ID 18d1:4ee0 Google Inc.
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
root@jessie-cts:/#
```

在容器内安装 `fastboot`、`adb` 和所有其他必需的软件包，并尝试如下所示访问设备。LXC 容器无法看到 Nexus 4。

```
root@jessie-cts:/# apt install openjdk-7-jdk aapt android-tools-adb android-tools-fastboot wget unzip
----------输出已截断----------
root@jessie-cts:/# fastboot devices
root@jessie-cts:/# adb start-server
root@jessie-cts:/# adb devices
List of devices attached
root@jessie-cts:/#
```

要使该设备可从容器内访问，请在主机上使用以下命令。此时 DUT 处于 `fastboot` 模式。

```
$ sudo lxc-device -n jessie-cts add /dev/bus/usb/001/035
```

现在，我们可以在容器内通过 `fastboot` 或 `adb` 访问 Nexus 4，如下所示：

```
root@jessie-cts:/# fastboot devices
04f228d1d9c76f39    fastboot
root@jessie-cts:/#
```

重新启动 DUT 以使用其上安装的 Android 操作系统：

```
root@jessie-cts:/# fastboot reboot
rebooting...
finished. total time: 3.017s
root@jessie-cts:/#
```

每次 Nexus 4 断开 USB 端口连接并重新连接（也包括 `reboot` 或 `reboot-bootloader`）时，USB 总线内的设备编号都会更改，尽管总线编号保持不变。例如，每次 `reboot` 或 `disconnect` 后，设备路径将递增如下：

```
after reboot:  /dev/bus/usb/001/035
after reboot:  /dev/bus/usb/001/036
...
after reboot: /dev/bus/usb/001/0NN
```

这种行为使得一致地引用 DUT 变得困难，因为每次您都必须检查 `lsusb` 的输出来识别设备编号。为了使事情更加确定和简单，我在 `/etc/udev/rules.d/51-android.rules` 中添加了以下 `udev` 规则：

```
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="4ee2", ATTRS{serial}=="04f228d1d9c76f39", MODE="0666", GROUP="plugdev", SYMLINK+="android-nexus4"
```

> **注意**  
> `ATTRS{serial}` 和 `SYMLINK+="android-nexus4"` 可以帮助我们一致地唯一标识 Nexus 4 设备，并为其创建符号链接，而无需担心总线上的 USB 设备编号。

添加上述规则后，重新加载 `udev` 规则，以便规则在不重启主机的情况下生效：

```
$ sudo service udev stop
Warning: Stopping udev.service, but it can still be activated by:
systemd-udevd-control.socket
systemd-udevd-kernel.socket
$ sudo udevadm control --reload-rules
$ sudo service udev start
```

完成上述配置后，我们得到一个如下所示的设备：

```
$ ls -alh /dev/android-nexus4
lrwxrwxrwx 1 root root 15 Jun 11 01:15 /dev/android-nexus4 -> bus/usb/001/036
$
```

现在，使用以下命令将 Android 设备添加到容器应该更容易了：

```
$ sudo lxc-device -n ubuntu-cts add /dev/android-nexus4
```

在容器内，我们可以通过 `adb` 如下访问 Nexus 4：

```
root@ubuntu-cts:/# adb kill-server
root@ubuntu-cts:/# adb start-server
* daemon not running. starting it now on port 5037 *
* daemon started successfully *
root@ubuntu-cts:/# adb devices
List of devices attached
04f228d1d9c76f39    device
root@ubuntu-cts:/#
```

> **注意**  
> 通过 `adb` 访问 LXC 容器内的设备时，请确保主机也没有运行 `adb` 守护进程，否则它将掩盖容器内 `adb` 设备的可见性。

让我们使用以下命令下载 CTS 并解压压缩文件：



```bash
root@jessie-cts:/# wget -c https://dl.google.com/dl/android/cts/android-cts-5.1_r6-linux_x86-arm.zip
root@jessie-cts:/# unzip android-cts-5.1_r6-linux_x86-arm.zip
----------输出已截断----------
root@jessie-cts:/#
```

我们按如下方式开始运行 CTS 测试：

```bash
root@jessie-cts:/# ./android-cts/tools/cts-tradefed run cts --plan Android --disable-reboot
Android CTS 5.1_r6
Using commandline arguments as starting command: [run, cts, --plan, Android, --disable-reboot]
06-11 02:25:41 I/DeviceManager: Detected new device 04f228d1d9c76f39
06-11 02:25:41 I/TestInvocation: Starting invocation for 'cts' on build '5.1_r6' on device 04f228d1d9c76f39
06-11 02:25:41 I/04f228d1d9c76f39: Created result dir 2017.06.11_02.25.41
06-11 02:25:41 I/CtsTest: ABIs: [armeabi-v7a]
06-11 02:25:52 I/04f228d1d9c76f39: Collecting device info
06-11 02:25:53 I/CtsTest: Start test run of 84 packages, containing 65,097 tests
06-11 02:25:53 I/CtsTest: Installing prerequisites
06-11 02:25:06 I/04f228d1d9c76f39: -----------------------------------------
06-11 02:25:06 I/04f228d1d9c76f39: Test package armeabi-v7a android.JobScheduler started
06-11 02:25:06 I/04f228d1d9c76f39: -----------------------------------------
06-11 02:25:40 I/04f228d1d9c76f39: android.jobscheduler.cts.TimingConstraintsTest#testCancel PASS
06-11 02:25:45 I/04f228d1d9c76f39: android.jobscheduler.cts.TimingConstraintsTest#testScheduleOnce PASS
06-11 02:25:00 I/04f228d1d9c76f39: android.jobscheduler.cts.TimingConstraintsTest#testSchedulePeriodic PASS
----------输出已截断----------
root@jessie-cts:/#
```

同样的原理也应用于 Linaro 自动化验证架构（LAVA），它可以自动运行广泛的测试，包括在 Android DUT（被测设备）上运行 CTS。要查看 LAVA 中运行的一些示例任务以及结果是如何收集的，请访问 [`https://validation.linaro.org/`](https://validation.linaro.org/)。想要了解更多关于 LAVA 的信息，可以在 [`https://validation.linaro.org/static/docs/v2/`](https://validation.linaro.org/static/docs/v2/) 找到有用的文档。

### 在 LXC 中运行单元测试

LXC 容器可用于运行不同项目的单元测试。LXC 提供了在不同操作系统和发行版上运行单元测试的灵活性。如果编写得当的脚本，它可以成为跨平台自动化运行单元测试的强大工具。在本节中，我们将了解如何在 Debian Stretch 容器中为 Scrapy 项目运行单元测试。Scrapy 是一个快速、高级的网页爬取和网页抓取框架，用于爬取网站并从网页中提取结构化数据。

创建容器，并在创建过程中预安装我们将使用的所有软件包：

```bash
$ sudo lxc-create -t debian -n stretch-scrapy-unit-test -- --release stretch --packages "python,git-all,python-pip,python-setuptools,python-dev,libssl-dev,tox,build-essential"
```

让我们启动容器，并在连接到容器后克隆 Scrapy 的 Git 仓库：

```bash
$ sudo lxc-start -n stretch-scrapy-unit-test
$ sudo lxc-attach -n stretch-scrapy-unit-test
root@stretch-scrapy-unit-test:/#  git clone https://github.com/scrapy/scrapy.git scrapy.git
Cloning into 'scrapy.git'...
remote: Counting objects: 45066, done.
remote: Compressing objects: 100% (22/22), done.
remote: Total 45066 (delta 6), reused 12 (delta 5), pack-reused 45039
Receiving objects: 100% (45066/45066), 15.38 MiB | 1.93 MiB/s, done.
Resolving deltas: 100% (24435/24435), done.
root@stretch-scrapy-unit-test:/#
```

在 `scrapy.git` 目录下，运行 `tox`。这将安装运行 Scrapy 项目单元测试所需的全部依赖项，然后运行单元测试，如下所示：

```bash
root@stretch-scrapy-unit-test:/scrapy.git# tox
py27 create: /scrapy.git/.tox/py27
py27 installdeps: -rrequirements.txt, botocore, Pillow != 3.0.0, leveldb, -rtests/requirements.txt
py27 inst: /scrapy.git/.tox/dist/Scrapy-1.4.0.zip
py27 installed: asn1crypto==0.22.0,attrs==17.2.0,Automat==0.6.0,backports.shutil-get-terminal-size==1.0.0,blessings==1.6,botocore==1.5.65,bpython==0.16,brotlipy==0.7.0,certifi==2017.4.17,cffi==1.10.0,chardet==3.0.4,click==6.7,constantly==15.1.0,coverage==4.4.1,cryptography==1.9,cssselect==1.0.1,curtsies==0.2.11,decorator==4.0.11,docutils==0.13.1,enum34==1.1.6,Flask==0.12.2,funcsigs==1.0.2,greenlet==0.4.12,hyperlink==17.1.1,idna==2.5,incremental==17.5.0,ipaddress==1.0.18,ipython==5.4.1----------输出已截断----------
identity==17.0.0,simplegeneric==0.8.1,six==1.10.0,testfixtures==5.1.1,traitlets==4.3.2,Twisted==17.5.0,urllib3==1.21.1,urwid==1.3.1,w3lib==1.17.0,wcwidth==0.0.1.7,Werkzeug==0.12.2,zope.interface==4.4.1
py27 runtests: PYTHONHASHSEED='2963483774'
py27 runtests: commands[0] | py.test --cov=scrapy --cov-report= scrapy tests
============================= test session starts ==========================
platform linux2 -- Python 2.7.13, pytest-2.9.2, py-1.4.34, pluggy-0.3.1
rootdir: /scrapy.git, inifile: pytest.ini
plugins: twisted-1.5, cov-2.2.1
collected 1688 items
----------输出已截断----------
tests/test_cmdline/__init__.py .....
tests/test_settings/__init__.py .................................
tests/test_spiderloader/__init__.py ............
tests/test_utils_misc/__init__.py ....
============ 1669 passed, 5 skipped, 14 xfailed in 345.75 seconds ============
_________________________________ summary _________________________________
py27: commands succeeded
congratulations :)
root@stretch-scrapy-unit-test:/scrapy.git#
```

通过上述简单的步骤，我们获得了在不同平台上运行单元测试的便利，而无需担心在宿主机上安装软件。你可以应用类似的逻辑来搭建需要安装多种软件的复杂开发环境。

### 在 LXC 内部运行应用程序

为了在 LXC 容器中快速运行应用程序，我们可以使用 `lxc-execute`，它会在由 `lxc-create` 先前定义的容器内运行特定的命令。它还接受一个配置文件，用于定义在最初创建容器时不可用的参数。指定的命令通过一个名为 `lxc-init` 的中间进程在容器内运行。`lxc-init` 进程将作为第一个进程启动，PID 为 1，而我们想要运行的应用程序将作为 PID 2 启动。

我们将创建一个基于 Debian Stretch 的容器，并预安装 Apache2：

```bash
$ sudo lxc-create -t debian -n stretch-apache2 -- --release stretch --packages "apache2"
```

像平常一样，此命令创建了容器，但并未启动它。

我们不要正常启动容器，而是仅在此容器中启动 Apache2：

```bash
$ sudo lxc-execute -n stretch-apache2 -- /etc/init.d/apache2 start &
[2] 4862
[1]   Done                      sudo lxc-execute -n stretch-apache2 -- /etc/init.d/apache2 start
init.lxc.static: initutils.c: mount_fs: 36 failed to mount /proc : Device or resource busy
Starting Apache httpd web server: apache2AH00557: apache2: apr_sockaddr_info_get() failed for stretch-apache2
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1. Set the 'ServerName' directive globally to suppress this message
.
$
```

上述命令仅在容器内运行 `apache2` 进程。容器信息如下：

```bash
$ sudo lxc-info -n stretch-apache2
Name:           stretch-apache2
State:          RUNNING
PID:            4877
CPU use:        0.16 seconds
BlkIO use:      8.00 KiB
Memory use:     9.84 MiB
KMem use:       3.35 MiB
Link:           veth43CQKX
TX bytes:       796 bytes
RX bytes:       4.03 KiB
Total bytes:   4.81 KiB
$
```



### 使用 LXC 部署 Memcached 实例

`Memcached` 是一个分布式、通用内存对象缓存系统。在本节中，我们将介绍一种使用默认配置快速部署基于容器的 `Memcached` 服务器的简单方法。将以下内容保存到名为 `memcached-init.sh` 的文件中：

```
#!/bin/sh
LXC_NAME=$1
# 创建包含某些预装软件包的容器。
sudo lxc-create -q -t debian -n $LXC_NAME -- --release jessie --arch amd64 --packages systemd,systemd-sysv,memcached,emacs24-nox,openssh-server,inetutils-ping,wget,netcat
echo "已成功创建 $LXC_NAME 容器"
# 启动容器。
sudo lxc-start -d -n $LXC_NAME
# 复制一些文件。
sleep 10
sudo cp -v ./memcached.conf /var/lib/lxc/$LXC_NAME/rootfs/etc/
sudo lxc-attach -n $LXC_NAME -- service memcached restart
sudo cp -v ./resolv.conf /var/lib/lxc/$LXC_NAME/rootfs/etc/
```

此脚本将创建并运行一个安装了 `Memcached` 的 LXC 容器。`memcached.conf` 和 `resolv.conf` 的文件内容如下，分别指定了 `Memcached` 配置和名称服务器：

`memcached.conf` 文件内容：

```
# memcached 默认配置文件
# 2003 - Jay Bonci 
# 本配置文件由 Debian GNU/Linux 发行版自带的 start-memcached 脚本读取。
# 以守护进程方式运行 memcached。此命令是隐含的，无需为守护进程运行显式指定。
# 更多信息请参阅本软件包附带的 README.Debian 文件。
-d
# 将 memcached 的输出记录到 /var/log/memcached
logfile /var/log/memcached.log
# 输出详细信息
# -v
# 输出更详细的信息（同时打印客户端命令）
# -vv
# 启动时内存上限为 64 兆。此值较为合理，也是守护进程的默认值。
# 请注意，守护进程会增长到此大小，但启动时不会立即占用这么多内存。
-m 1000
# 默认连接端口为 11211
-p 11211
# 以 root 用户身份运行守护进程。如果此配置文件中没有 -u 命令，start-memcached 默认以 root 身份运行。
-u memcache
# 指定监听哪个 IP 地址。默认监听所有 IP 地址。
# 此参数是 memcached 为数不多的安全措施之一，请确保它监听的是有防火墙保护的接口。
-l 0.0.0.0
# 限制同时传入的连接数。守护进程默认值为 1024。
# -c 1024
# 锁定所有分页内存。执行此操作前请参阅 README 和主页。
# -k
# 内存耗尽时返回错误（而非移除条目）
# -M
# 最大化核心文件限制
# -r
```

`resolv.conf` 文件内容：

```
nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver 192.168.1.1
```

**注意**

上述所有文件应位于同一目录中。

如下所示调用 `memcached-init.sh` 脚本来创建并运行 `memcached-1` LXC 容器：

```
$ chmod +x ./memcached-init.sh
$ ./memcached-init.sh memcached-1
已成功创建 memcached-1 容器
'./memcached.conf' -> '/var/lib/lxc/memcached-1/rootfs/etc/memcached.conf'
'./resolv.conf' -> '/var/lib/lxc/memcached-1/rootfs/etc/resolv.conf'
$
```

现在我们的 `memcached-1` 服务器已准备就绪，监听在端口 `11211` 上：

```
$ sudo lxc-attach -n memcached-1
root@memcached-1:/# netstat -ant
活动的互联网连接（服务器和已建立连接）
Proto   Recv-Q    Send-Q  Local Address      Foreign Address     State
tcp     0         0       0.0.0.0:22         0.0.0.0:*           LISTEN
tcp     0         0       0.0.0.0:11211      0.0.0.0:*           LISTEN
tcp6    0         0       :::22              :::*                LISTEN
root@memcached-1:/#
```

部署第二个 `Memcached` 服务器同样简单：

```
$ ./memcached-init.sh memcached-2
已成功创建 memcached-2 容器
'./memcached.conf' -> '/var/lib/lxc/memcached-2/rootfs/etc/memcached.conf'
'./resolv.conf' -> '/var/lib/lxc/memcached-2/rootfs/etc/resolv.conf'
$ sudo lxc-attach -n memcached-2
root@memcached-2:/# netstat -ant
活动的互联网连接（服务器和已建立连接）
Proto  Recv-Q  Send-Q  Local Address        Foreign Address         State
tcp    0       0       0.0.0.0:11211        0.0.0.0:*               LISTEN
tcp    0       0       0.0.0.0:22           0.0.0.0:*               LISTEN
tcp6   0       0       :::22                :::*                    LISTEN
root@memcached-2:/#
```

使用上述脚本和文件，我们可以快速部署任意数量的 `Memcached` 服务器。



### 使用 LXD 进行实时迁移

LXD 提供了一种对容器进行检查点保存和恢复的功能。检查点保存是将容器的特定状态保存到磁盘，而恢复则是从已保存的检查点将容器恢复到特定状态。当一台主机上保存的检查点在另一台主机上恢复时，这被称为实时迁移。我们将使用用户空间检查点/恢复工具（CRIU）来实现容器的实时迁移。

首先，在宿主机上安装 CRIU，命令如下：

```
$ sudo apt install criu
```

我们将启动一个 LXD Ubuntu 16.04 容器来演示实时迁移：

```
$ sudo lxc launch ubuntu:16.04 container1
Creating container1
Starting container1
$
```

可以通过以下方式为上述容器创建快照：

```
$ sudo lxc snapshot container1 checkpoint-1
```

这将生成一个无状态快照，其中容器的状态不会保存到磁盘：

```
$ sudo lxc info container1 | grep checkpoint-1
checkpoint-1 (taken at 2017/06/11 08:08 UTC) (stateless)
$
```

当容器状态被保存后，我们可以从快照中恢复容器，而无需从头启动。相反，它可以利用快照中保存的状态启动并开始运行服务。要将容器的当前状态保存到磁盘，请使用以下命令：

```
$ sudo lxc snapshot container1 checkpoint-2 --stateful
$ sudo lxc info container1 | grep checkpoint-2
checkpoint-2 (taken at 2017/06/11 08:09 UTC) (stateful)
$
```

类似地，我们可以停止和启动容器，并通过以下方式保留状态：

```
$ sudo lxc stop container1 --stateful
```

上述命令将容器状态写入磁盘。如果你查看 LXD 存储区域，可以看到它是如何存储的：

```
$ sudo ls /var/lib/lxd/containers/container1/state
cgroup.img      fs-23060.img     mountpoints-12.img  rule-9.img
core-132.img    fs-33.img        netdev-9.img        seccomp.img
core-1.img      fs-89.img        netlinksk.img       sigacts-132.img
core-23057.img  ids-132.img      netns-9.img         sigacts-1.img
core-23058.img  ids-1.img        packetsk.img        sigacts-23057.img
core-23059.img  ids-23057.img    pagemap-132.img     sigacts-23058.img
core-23060.img  ids-23058.img    pagemap-1.img       sigacts-23059.img
core-33.img     ids-23059.img    pagemap-23057.img   sigacts-23060.img
core-89.img     ids-23060.img    pagemap-23058.img   sigacts-33.img
dump.log        ids-33.img       pagemap-23059.img   sigacts-89.img
eventpoll.img   ids-89.img       pagemap-23060.img   signalfd.img
fdinfo-2.img    ifaddr-9.img     pagemap-33.img      stats-dump
fdinfo-3.img    inetsk.img       pagemap-89.img      timerfd.img
fdinfo-4.img    inotify.img      pages-1.img         tmpfs-dev-47.tar.gz.img
fdinfo-5.img    inventory.img    pages-2.img         tmpfs-dev-53.tar.gz.img
fdinfo-6.img    ip6tables-9.img  pages-3.img         tmpfs-dev-54.tar.gz.img
fdinfo-7.img    ipcns-var-10.img pages-4.img         tmpfs-dev-55.tar.gz.img
fdinfo-8.img    iptables-9.img   pages-5.img         tmpfs-dev-56.tar.gz.img
fdinfo-9.img    mm-132.img       pages-6.img         tty.img
fifo-data.img   mm-1.img         pages-7.img         tty.info
fifo.img        mm-23057.img     pages-8.img         tty-info.img
fs-132.img      mm-23058.img     pstree.img          unixsk.img
fs-1.img        mm-23059.img     reg-files.img       userns-13.img
fs-23057.img    mm-23060.img     remap-fpath.img     utsns-11.img
fs-23058.img    mm-33.img        route6-9.img
fs-23059.img    mm-89.img        route-9.img
$
```

`container1` 的详细信息显示了可用的快照，并且 `container1` 的状态为已停止：

```
$ sudo lxc info container1
Name: container1
Remote: unix:/var/lib/lxd/unix.socket
Architecture: x86_64
Created: 2017/06/04 23:55 UTC
Status: Stopped
Type: persistent
Profiles: default
Snapshots:
checkpoint-1 (taken at 2017/06/11 08:08 UTC) (stateless)
checkpoint-2 (taken at 2017/06/11 08:09 UTC) (stateful)
$
```

让我们启动容器，并恢复其状态：

```
$ sudo lxc start container1
$ sudo lxc info container1
Name: container1
Remote: unix:/var/lib/lxd/unix.socket
Architecture: x86_64
Created: 2017/06/04 23:55 UTC
Status: Running
Type: persistent
Profiles: default
Pid: 22560
Ips:
eth0:  inet      10.186.2.185                veth56JKGX
eth0:  inet6     fe80::216:3eff:fe97:8202    veth56JKGX
lo:    inet      127.0.0.1
lo:    inet6     ::1
Resources:
Processes: 8
CPU usage:
CPU usage (in seconds): 0
Memory usage:
Memory (current): 120.53MB
Memory (peak): 125.00MB
Network usage:
eth0:
Bytes received: 2.42kB
Bytes sent: 426B
Packets received: 19
Packets sent: 5
lo:
Bytes received: 0B
Bytes sent: 0B
Packets received: 0
Packets sent: 0
Snapshots:
checkpoint-1 (taken at 2017/06/11 08:08 UTC) (stateless)
checkpoint-2 (taken at 2017/06/11 08:09 UTC) (stateful)
$
```

现在让我们将容器（`container1`）迁移到另一台已配置 LXD 的主机。（该主机的 IP 地址在我本地网络中是 `192.168.1.8`。）在尝试实时迁移之前，请先在此宿主机上安装 CRIU。让该主机按如下方式监听网络：

```
$ sudo lxc config set core.https_address [::]:8443
$ sudo lxc config set core.trust_password secret
```

在拥有 `container1` 的主机上完成上述设定后，按如下方式添加该主机为远程仓库：

```
$ sudo lxc remote add stylesen 192.168.1.8
Certificate fingerprint: 31343766313334336264366335333539653562373930323064623465333662656464653862633265373265353565396535313334356463396638373235393134
ok (y/n)? y
Admin password for stylesen:
Client certificate stored at server:  stylesen
$
```

我们现在可以看到 `stylesen` 已被列为一个远程 LXD 服务器：

```
$ sudo lxc remote list
+---------+----------------------------------+----------+--------+--------+
|   NAME  |               URL                | PROTOCOL | PUBLIC | STATIC |
+---------+----------------------------------+----------+--------+--------+
| images  | https://images.linuxcontainers.org | simplestreams | YES | NO   |
+---------+----------------------------------+---------------+-----+------+
| local (default) | unix://                  |      lxd      | NO  | YES  |
+---------+----------------------------------+---------------+-----+------+
| stylesen| https://192.168.1.8:8443         |      lxd      | NO  | NO   |
+---------+----------------------------------+---------------+-----+------+
| ubuntu  | https://cloud-images.ubuntu.com/releases| simplestreams | YES | YES   |
+---------+----------------------------------+---------------+-----+------+
| ubuntu-daily| https://cloud-images.ubuntu.com/daily| simplestreams | YES | YES   |
+---------+----------------------------------+---------------+-----+------+
$
```

在实时迁移之前，让我们看看远程服务器 `stylesen` 上有哪些容器可用：

```
$ sudo lxc list stylesen:
+------+-------+------+------+------+-----------+
| NAME | STATE | IPV4 | IPV6 | TYPE | SNAPSHOTS |
+------+-------+------+------+------+-----------+
$
```

使用以下命令将 `container1` 迁移到远程 LXD 服务器 `stylesen`：

```
$ sudo lxc move container1 stylesen:
```

现在容器已被实时迁移到远程 LXD 服务器 `stylesen`，因此列出我们本地 `local` LXD 服务器时将不会显示 `container1`：

```
$ sudo lxc list local: container1
+------+-------+------+------+------+-----------+
| NAME | STATE | IPV4 | IPV6 | TYPE | SNAPSHOTS |
+------+-------+------+------+------+-----------+
```

在远程 LXD 服务器 `stylesen` 上，我们可以看到 `container1` 已迁移并开始运行。



```
$ sudo lxc list stylesen:
+-------------+---------+----------+-----------+--------------+-----------+
|NAME      |STATE   |    IPV4   |IPV6              |  TYPE    | SNAPSHOTS |
+-------------+---------+----------+-----------+--------------+-----------+
|container1|RUNNING |10.186.2.185|fd42:17c8:cc98:282b:|PERSISTENT|  2        |(eth0)       216:3eff:fe97:8202 (eth0)
+-------------+---------+----------+-----------+--------------+-----------+
$
```

图 6-4 描述了实时迁移的场景。

![A441185_1_En_6_Fig4_HTML.jpg](img/A441185_1_En_6_Fig4_HTML.jpg)

图 6-4.

实时迁移场景

因此，LXD 结合 CRIU 提供了一种将容器从一台主机实时迁移到另一台主机的方法，这在许多不同场景中可能会派上用场。

#### 运行其他架构

LXC 存在一个限制，即只能基于主机的内核架构运行。不支持在 `amd64` 之上运行 `armhf` 容器，因为底层 CPU 无法处理所请求的新架构。但是，ubuntu 模板可以通过使用 `qemu-user-static` 包来调用特定架构的模拟器，从而运行其他架构。

`qemu-user-static` 包为不同的架构提供了模拟器。在撰写本文时，`qemu-user-static` 支持的一些有趣架构如下：

*   SPARC
*   ARM
*   AArch64
*   PowerPC
*   x86
*   mips
*   MicroBlaze

这开启了使用不同架构进行试验的广泛可能性，而无需实际硬件。例如，考虑为不同架构进行构建，或者设置一个将在不同架构上构建二进制文件的构建系统。按如下方式安装 `qemu-user-static`：

```
$ sudo apt install qemu-user-static
$
```

安装 `qemu-user-static` 后，我们可以使用以下命令查看可用的受支持目标模拟器二进制文件：

```
$ update-binfmts --display
qemu-aarch64 (enabled):
package = qemu-user-static
type = magic
offset = 0
magic = \x7f\x45\x4c\x46\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\xb7\x00
mask = \xff\xff\xff\xff\xff\xff\xff\x00\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff\xff
interpreter = /usr/bin/qemu-aarch64-static
detector =
qemu-microblaze (enabled):
package = qemu-user-static
type = magic
offset = 0
magic = \x7f\x45\x4c\x46\x01\x02\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\xba\xab
----------输出截断----------
$
```

在宿主机中，我可以看到已启用的架构及其对应的解释器位置，如表 6-1 所示。

表 6-1.

模拟器架构及其解释器位置

| 已启用架构 | 解释器位置 |
| --- | --- |
| qemu-aarch64 | /usr/bin/qemu-aarch64-static |
| qemu-microblaze | /usr/bin/qemu-microblaze-static |
| qemu-arm | /usr/bin/qemu-arm-static |
| qemu-m68k | /usr/bin/qemu-m68k-static |
| qemu-ppc64le | /usr/bin/qemu-ppc64le-static |
| qemu-ppc64abi32 | /usr/bin/qemu-ppc64abi32-static |
| qemu-sparc64 | /usr/bin/qemu-sparc64-static |
| qemu-sparc | /usr/bin/qemu-sparc-static |
| qemu-mips64el | /usr/bin/qemu-mips64el-static |
| qemu-sparc32plus | /usr/bin/qemu-sparc32plus-static |
| qemu-ppc64 | /usr/bin/qemu-ppc64-static |
| qemu-ppc | /usr/bin/qemu-ppc-static |
| qemu-mipsel | /usr/bin/qemu-mipsel-static |
| qemu-alpha | /usr/bin/qemu-alpha-static |
| qemu-cris | /usr/bin/qemu-cris-static |
| qemu-mips | /usr/bin/qemu-mips-static |
| qemu-mips64 | /usr/bin/qemu-mips64-static |
| qemu-s390x | /usr/bin/qemu-s390x-static |
| qemu-armeb | /usr/bin/qemu-armeb-static |

##### armhf 容器

我们将使用 `qemu-user-static` 和 ubuntu 模板创建一个基于 ARM 的容器，如下所示：

```
$ sudo lxc-create -t ubuntu -n zesty-armhf -- --release zesty --arch armhf --packages "wget"
Checking cache download in /var/cache/lxc/zesty/rootfs-armhf ...
Installing packages in template: apt-transport-https,ssh,vim,language-pack-en
Downloading ubuntu zesty minimal ...
I: Running command: debootstrap --arch armhf --foreign --verbose --components=main,universe --include=apt-transport-https,ssh,vim,language-pack-en zesty /var/cache/lxc/zesty/partial-armhf http://ports.ubuntu.com/ubuntu-ports
I: Retrieving InRelease
I: Checking Release signature
I: Valid Release signature (key id 790BC7277767219C42C86F933B4FE6ACC0B21F32)
I: Retrieving Packages
----------输出截断----------
update-initramfs: deferring update (trigger activated)
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
Setting up mountall:amd64 (2.54ubuntu1) ...
Processing triggers for libc-bin (2.24-9ubuntu2) ...
Processing triggers for dbus (1.10.10-1ubuntu2) ...
Processing triggers for systemd (232-21ubuntu3) ...
Processing triggers for initramfs-tools (0.125ubuntu9) ...
W: --force-yes is deprecated, use one of the options starting with --allow instead.
Current default time zone: 'Etc/UTC'
Local time is now:      Sun Jun 11 04:38:10 UTC 2017.
Universal Time is now:  Sun Jun 11 04:38:10 UTC 2017.
##
# The default user is 'ubuntu' with password 'ubuntu'!
# Use the 'sudo' command to run tasks as root in the container.
##
$
```

创建容器的宿主机使用 `amd64`（或 `x86_64`）架构，如下所示：

```
$ uname -a
Linux hanshu 4.10.0-21-generic #23-Ubuntu SMP Fri Apr 28 16:14:22 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
$ file /bin/pwd
/bin/pwd: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=b8ff2ce5a5ef32ab15d8afb775a4c3e0ddd41e99, stripped
$
```

现在，让我们启动我们新创建的基于 `armhf` 的容器并进行验证，如下所示：

```
$ sudo lxc-start -n zesty-armhf
$ sudo lxc-attach -n zesty-armhf
root@zesty-armhf:/# uname -a
Linux zesty-armhf 4.10.0-21-generic #23-Ubuntu SMP Fri Apr 28 16:14:22 UTC 2017 armv7l armv7l armv7l GNU/Linux
root@zesty-armhf:/# file /bin/pwd
/bin/pwd: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, BuildID[sha1]=155a8b5547327c505dc2662b6bc8c86238a2e4bd, stripped
root@zesty-armhf:/#
```

让我们尝试安装 "hello" `armhf` 的 Debian 软件包，看看它是否能在该 `armhf` 容器中工作：

```
root@zesty-armhf:/# wget http://http.us.debian.org/debian/pool/main/h/hello/hello_2.10-1%2bb1_armhf.deb
--2017-06-11 05:17:05--  http://http.us.debian.org/debian/pool/main/h/hello/hello_2.10-1%2bb1_armhf.deb
Resolving http.us.debian.org (http.us.debian.org)... 64.50.236.52, 128.61.240.89, 208.80.154.15, ...
Connecting to http.us.debian.org (http.us.debian.org)|64.50.236.52|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 54540 (53K)
Saving to: 'hello_2.10-1+b1_armhf.deb'
hello_2.10-1+b1_arm 100%[===================>]  53.26K   111KB/s    in 0.5s
2017-06-11 05:17:06 (111 KB/s) - 'hello_2.10-1+b1_armhf.deb' saved [54540/54540]
root@zesty-armhf:/# dpkg -i hello_2.10-1+b1_armhf.deb
Selecting previously unselected package hello.
(Reading database ... 14199 files and directories currently installed.)
Preparing to unpack hello_2.10-1+b1_armhf.deb ...
Unpacking hello (2.10-1+b1) ...
Setting up hello (2.10-1+b1) ...
root@zesty-armhf:/# which hello
/usr/bin/hello
root@zesty-armhf:/# /usr/bin/hello
Hello, world!
root@zesty-armhf:/#
```



##### ppc64el 容器

类似地，我们来尝试运行基于 `ppc64el` 架构的 Ubuntu Zesty 容器。`ppc64el` 是一种 64 位小端序的 PowerPC 架构：

```
$ sudo lxc-create -t ubuntu -n zesty-ppc64el -- --release zesty --arch ppc64el
Checking cache download in /var/cache/lxc/zesty/rootfs-ppc64el ...
Installing packages in template: apt-transport-https,ssh,vim,language-pack-en
Downloading ubuntu zesty minimal ...
I: Running command: debootstrap --arch ppc64el --foreign --verbose --components=main,universe --include=apt-transport-https,ssh,vim,language-pack-en zesty /var/cache/lxc/zesty/partial-ppc64el http://ports.ubuntu.com/ubuntu-ports
I: Retrieving InRelease
I: Checking Release signature
I: Valid Release signature (key id 790BC7277767219C42C86F933B4FE6ACC0B21F32)
I: Retrieving Packages
----------OUTPUT TRUNCATED----------
Current default time zone: 'Etc/UTC'
Local time is now:      Sun Jun 11 05:08:33 UTC 2017.
Universal Time is now:  Sun Jun 11 05:08:33 UTC 2017.
##
# The default user is 'ubuntu' with password 'ubuntu'!
# Use the 'sudo' command to run tasks as root in the container.
##
$
```

让我们启动这个基于 `ppc64el` 架构的容器，并查看它内部运行的内容，操作如下：

```
$ sudo lxc-start -n zesty-ppc64el
$ sudo lxc-attach -n zesty-ppc64el
root@zesty-ppc64el:/# uname -a
Linux zesty-ppc64el 4.10.0-21-generic #23-Ubuntu SMP Fri Apr 28 16:14:22 UTC 2017 ppc64le ppc64le ppc64le GNU/Linux
root@zesty-ppc64el:/# file /bin/pwd
/bin/pwd: ELF 64-bit LSB shared object, 64-bit PowerPC or cisco 7500, version 1 (SYSV), dynamically linked, interpreter /lib64/ld64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=730338a76710095bd2b651ce823cc9c014333e0f, stripped
root@zesty-ppc64el:/#
```

让我们尝试安装 `ppc64el` 架构的 Debian "hello" 软件包，并验证它是否能在此容器中运行：

```
root@zesty-ppc64el:/# wget http://http.us.debian.org/debian/pool/main/h/hello/hello_2.9-2%2bdeb8u1_ppc64el.deb
--2017-06-11 05:23:04--  http://http.us.debian.org/debian/pool/main/h/hello/hello_2.9-2%2bdeb8u1_ppc64el.deb
Resolving http.us.debian.org (http.us.debian.org)... 208.80.154.15, 64.50.236.52, 64.50.233.100, ...
Connecting to http.us.debian.org (http.us.debian.org)|208.80.154.15|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 50314 (49K) [application/octet-stream]
Saving to: 'hello_2.9-2+deb8u1_ppc64el.deb'
hello_2.9-2+deb8u1_ 100%[================>]  49.13K   112KB/s       in 0.4s
2017-06-11 05:23:05 (112 KB/s) - 'hello_2.9-2+deb8u1_ppc64el.deb' saved [50314/50314]
root@zesty-ppc64el:/# dpkg -i hello_2.9-2+deb8u1_ppc64el.deb
Selecting previously unselected package hello.
(Reading database ... 14284 files and directories currently installed.)
Preparing to unpack hello_2.9-2+deb8u1_ppc64el.deb ...
Unpacking hello (2.9-2+deb8u1) ...
Setting up hello (2.9-2+deb8u1) ...
root@zesty-ppc64el:/# which hello
/usr/bin/hello
root@zesty-ppc64el:/# /usr/bin/hello
Hello, world!
root@zesty-ppc64el:/#
```

如上所示，借助 ubuntu 模板，我们可以运行基于（几乎！）任何架构的容器。有时需要合适的根文件系统（rootfs）并进行一些调整，才能使特定架构与宿主机环境兼容。

### 在 LXC 中启动虚拟机镜像

在 LXC 中运行专为虚拟机设计的原始格式镜像也是可行的。在宿主机上使用 `wget` 获取原始磁盘镜像，操作如下：

```
$ wget http://images.validation.linaro.org/kvm/jessie.img.gz
--2017-06-11 15:06:38--  http://images.validation.linaro.org/kvm/jessie.img.gz
Resolving images.validation.linaro.org (images.validation.linaro.org)... 51.148.40.7
Connecting to images.validation.linaro.org (images.validation.linaro.org)|51.148.40.7|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 181109804 (173M) [application/x-gzip]
Saving to: 'jessie.img.gz'
jessie.img.gz        100%[=================>] 172.72M  1.23MB/s   in 2m 48s
2017-06-11 15:09:27 (1.03 MB/s) - 'jessie.img.gz' saved [181109804/181109804]
$
```

注意

此处下载的 `jessie.img.gz` 镜像中，第一个分区是其根分区。

按如下方式解压镜像，这将在当前目录中创建文件 `jessie.img`：

```
$ gzip -d jessie.img.gz
$ ls -alh jessie.img
-rw-rw-r-- 1 stylesen stylesen 954M May 29  2014 jessie.img
$
```

使用以下命令安装 `kpartx`，这是一个用于从原始镜像中的可用分区创建设备映射的工具：

```
$ sudo apt install kpartx
```

按如下方式使用 `kpartx` 创建必要的循环设备：

```
$ sudo kpartx -a jessie.img
$ ls /dev/mapper/ -alh
total 0
drwxr-xr-x  2 root root         80 Jun 11 15:13 .
drwxr-xr-x 21 root root 4.1K Jun 11 15:13 ..
crw-------  1 root root 10, 236 Jun 10 22:17 control
lrwxrwxrwx  1 root root         7 Jun 11 15:13 loop0p1 -> ../dm-0
$
```

创建一个名为 `vm-img-lxc.conf` 的 LXC 配置文件，内容如下：

```
$ cat vm-img-lxc.conf
lxc.network.type = veth
lxc.network.flags = up
lxc.network.link = lxcbr0
lxc.utsname = vm-img-lxc
lxc.tty = 2
lxc.pts = 2048
lxc.rootfs = /dev/mapper/loop0p1
lxc.arch = amd64
lxc.cap.drop = sys_module mac_admin
```

现在启动容器，观察它如何引导虚拟机镜像。



```text
$ sudo lxc-start -n vm-img-lxc -f vm-img-lxc.conf -F
Mount failed for selinuxfs on /sys/fs/selinux:  No such file or directory
INIT: version 2.88 booting
Using makefile-style concurrent boot in runlevel S.
findfs: unable to resolve 'UUID=e91502e4-0fcb-41f9-9147-8cec6d059660'
mount: block device pstore is write-protected, mounting read-only
mount: cannot mount block device pstore read-only
udev does not support containers, not started ... (warning).
Setting the system clock.
hwclock: Cannot access the Hardware Clock via any known method.
hwclock: Use the --debug option to see the details of our search for an access method.
Unable to set System Clock to: Sun Jun 11 09:48:46 UTC 2017 ... (warning).
findfs: unable to resolve 'UUID=e91502e4-0fcb-41f9-9147-8cec6d059660'
Activating swap...done.
Usage: mountpoint [-q] [-d] [-x] path
mount: you must specify the filesystem type
Cannot check root file system because it is not mounted read-only. ... failed!
mount: cannot remount block device UUID=e91502e4-0fcb-41f9-9147-8cec6d059660 read-write, is write-protected
findfs: unable to resolve 'UUID=e91502e4-0fcb-41f9-9147-8cec6d059660'
mount: cannot remount block device tmpfs read-write, is write-protected
mount: cannot remount block device tmpfs read-write, is write-protected
mount: cannot remount block device proc read-write, is write-protected
mount: cannot remount block device sysfs read-write, is write-protected
mount: cannot remount block device tmpfs read-write, is write-protected
mount: cannot remount block device devpts read-write, is write-protected
Activating lvm and md swap...done.
Checking file systems...fsck from util-linux 2.20.1
done.
Cleaning up temporary files... /tmp.
Mounting local filesystems...done.
Activating swapfile swap...done.
findfs: unable to resolve 'UUID=e91502e4-0fcb-41f9-9147-8cec6d059660'
Cleaning up temporary files....
Setting kernel variables ...sysctl: permission denied on key 'vm.min_free_kbytes'
failed.
Configuring network interfaces...Internet Systems Consortium DHCP Client 4.2.4
Copyright 2004-2012 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/
Listening on LPF/eth0/c6:f8:a6:45:f5:6c
Sending on   LPF/eth0/c6:f8:a6:45:f5:6c
Sending on   Socket/fallback
DHCPREQUEST on eth0 to 255.255.255.255 port 67
DHCPNAK from 10.0.3.1
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 3
DHCPREQUEST on eth0 to 255.255.255.255 port 67
DHCPOFFER from 10.0.3.1
DHCPACK from 10.0.3.1
bound to 10.0.3.24 -- renewal in 1597 seconds.
done.
Cleaning up temporary files....
INIT: Entering runlevel: 2
Using makefile-style concurrent boot in runlevel 2.
Starting enhanced syslogd: rsyslogd.
----------输出已截断----------
```

按如下方式使用`lxc-console`登录到容器：

```
$ sudo lxc-console -n vm-img-lxc
Debian GNU/Linux jessie/sid debian tty1
debian login: root
Password:
Last login: Sun Jun 11 09:53:05 UTC 2017 on tty1
Linux debian 4.10.0-21-generic #23-Ubuntu SMP Fri Apr 28 16:14:22 UTC 2017 x86_64
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
root@debian:∼#
```

输入`<Ctrl+a q>`退出控制台。该镜像的 root 密码是`root`。

使用以下命令停止容器；无需销毁，因为根文件系统是通过循环设备挂载的。

```
$ sudo lxc-stop -k -n vm-img-lxc
```

### 将 JuJu 与 LXD 结合使用

JuJu 是一款应用建模工具，可用于在公有云和私有云上部署、配置、扩展和运维软件。JuJu 支持 LXD。在本节中，我们将探索如何将 JuJu 和 LXD 配合使用：将除 JuJu 和 LXD 本身之外的所有内容安装在 LXD 容器中，而 JuJu 和 LXD 则安装于宿主机上。

我们在宿主机上使用以下命令安装 JuJu：

```
$ sudo apt install juju
```

首先创建一个 JuJu 控制器，它是 JuJu 的管理服务。使用以下命令将其安装为一个独立的 LXD 容器：

```
$ juju bootstrap localhost juju-controller
Since Juju 2 is being run for the first time, downloading latest cloud information.
Fetching latest public cloud list...
Updated your list of public clouds with 1 cloud and 11 cloud regions added:
added cloud:
- oracle
added cloud region:
- aws/ca-central-1
- aws/eu-west-2
- azure/canadacentral
- azure/canaeast
- azure/uksouth
- azure/ukwest
- azure/westcentralus
- azure/westus2
- google/asia-northeast1
- google/asia-southeast1
- google/us-west1
ERROR creating LXD client: juju doesn't support ipv6\. Please disable LXD's IPV6:
$ lxc network set lxdbr0 ipv6.address none
and rebootstrap
$
```

正如图所示，当 JuJu 首次运行时，它会更新其公有云列表。上述命令因错误而失败，提示 JuJu 不支持 IPv6，但贴心地给出了用于在 LXD 中禁用 IPv6 的命令；因此，请运行以下命令：

```
$ lxc network set lxdbr0 ipv6.address none
```

在 LXD 中禁用 IPv6 后，重新尝试引导 JuJu 控制器：

```
$ juju bootstrap localhost juju-controller
Creating Juju controller "juju-controller" on localhost/localhost
Looking for packaged Juju agent version 2.0.2 for amd64
To configure your system to better support LXD containers, please see: https://github.com/lxc/lxd/blob/master/doc/production-setup.md
Launching controller instance(s) on localhost/localhost...
- juju-d729dc-0 (arch=amd64)
Fetching Juju GUI 2.7.3
Waiting for address
Attempting to connect to 10.186.2.131:22
Logging to /var/log/cloud-init-output.log on the bootstrap machine
Running apt-get update
Running apt-get upgrade
Installing curl, cpu-checker, bridge-utils, cloud-utils, tmux
Fetching Juju agent version 2.0.2 for amd64
Installing Juju machine agent
Starting Juju machine agent (service jujud-machine-0)
Bootstrap agent now started
Contacting Juju controller at 10.186.2.131 to verify accessibility...
Bootstrap complete, "juju-controller" controller now available.
Controller machines are in the "controller" model.
Initial model "default" added.
$
```

通过以下命令确认 JuJu 控制器正在运行：

```
$ lxc list juju
+-------------+---------+---------------------+------+---------+-----------+
|   NAME      |  STATE  |       IPV4          | IPV6 |  TYPE   | SNAPSHOTS |
+-------------+---------+---------------------+------+---------+-----------+
| juju-d729dc-0 | RUNNING | 10.186.2.131 (eth0)    |       | PERSISTENT| 0          |
+-------------+---------+---------------------+------+---------+-----------+
$
```

要验证 JuJu 是否设置正确，请使用`juju status`命令，如下所示：

```
$ juju status
Model   Controller      Cloud/Region           Version
default  juju-controller  localhost/localhost  2.0.2
App  Version  Status  Scale  Charm  Store  Rev  OS  Notes
Unit  Workload  Agent  Machine  Public address  Ports  Message
Machine  State  DNS  Inst id  Series  AZ
$
```

现在 JuJu 控制器已成功设置。我们可以看到在控制器设置过程中已安装了 JuJu 图形用户界面。我们稍后将会查看 JuJu 图形用户界面。在访问图形用户界面 Web 应用程序之前，请通过以下命令获取凭据：



```
$ juju show-controller --show-password
juju-controller:
details:
uuid: 011cc077-c1b4-4323-847f-d78080093bfe
api-endpoints: ['10.186.2.131:17070']
ca-cert: |
-----BEGIN CERTIFICATE-----
MIIDrDCCApSgAwIBAgIUDSACo861iQXuFKZjFG+WoHzfy0cwDQYJKoZIhvcNAQEL
BQAwbjENMAsGA1UEChMEanVqdTEuMCwGA1UEAwwlanVqdS1nZW5lcmF0ZWQgQ0Eg
Zm9yIG1vZGVsICJqdWp1LWNhIjEtMCsGA1UEBRMkN2E3NzAzZmItZTY1OS00MjEz
LThkYjAtMWE4NGNlMDg0N2E4MB4XDTE3MDYwNDEzMjcwMFoXDTI3MDYxMTEzMjcw
MFowbjENMAsGA1UEChMEanVqdTEuMCwGA1UEAwwlanVqdS1nZW5lcmF0ZWQgQ0Eg
Zm9yIG1vZGVsICJqdWp1LWNhIjEtMCsGA1UEBRMkN2E3NzAzZmItZTY1OS00MjEz
LThkYjAtMWE4NGNlMDg0N2E4MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKC
AQEA5nhETDPrpixCklGf8SNyKUd1QQKOsDFumwz46HCWDxBOPXbJ58eVXAN7pM5Y
1sKhrPIRXI+lQ/FWjlGFZVp1jBAG+Y+hNw+vk8Od+KAEimamv7uTFsSkBEGa7P8T
k/7HFu+LpkrGcaP37NYFBNyq2iNap60MrpJUv2WGF+/PvR3hE/sZIiE4+U9sDuGB
k4Rj+IJPIzrL2gyKYobV9UmYPNhEaYrsUXv7mCRNaMIvxDabjFCpL8ycEjunSKN2
vR+z5sZgcPyjqXqukRU0WH5BUxWNdXUJ3Rms4G4nvgZl0AjPlQa+ujAU1rh6/z1C
UqAyaLMv50FJDW0K0igFGdHR0QIDAQABo0IwQDAOBgNVHQ8BAf8EBAMCAqQwDwYD
VR0TAQH/BAUwAwEB/zAdBgNVHQ4EFgQUH3ZOs+HFIwvyTSulTBAflbykYi8wDQYJ
KoZIhvcNAQELBQADggEBAMg/lfIQfp0SVW24z00Tg0QFpMUn2L0ake+3qO5VwpF4
5i3CERAAk0MgMVNOC7cZ4+RowNYUylrG+dCeD0Td+ZlvhlDZDhfdlE2G21tskd1R
vmFG6CJg85IEKlQ29ZW9rITNy0JWVEZz/qDUIv9z49kS39A172xIH/ouujXISwK9
SxBPHve3LNzoAh+PE25NgDywrhPXwjpWD9uL1XrD/g3heGE5zw7ckscXVutVS1OE
LMWTXyck1Q/XSUH4SMHb4tj3y4ONEWySQjjKO2DAwklKC+Pjbwgkx6vvCvFz9L3i
pBp6V8q0GtpuVHn0OUGVtHjQLtMPr87pl6YOe2ix/3w=
-----END CERTIFICATE-----
cloud: localhost
region: localhost
agent-version: 2.0.2
controller-machines:
"0":
instance-id: juju-d729dc-0
models:
controller:
uuid: dc86e29d-c9f4-4fb9-868e-db264fd729dc
machine-count: 1
default:
uuid: 4a1c7ebd-aca2-4f83-89a2-07aace2fdcbf
current-model: admin/default
account:
user: admin
access: superuser
password: 9b520684687f26eadda5bf3df94b37b5
$
```

上述输出显示了控制器实例的各种信息，以及用于登录 JuJu Web GUI 的账户凭据。执行以下命令，在 Web 浏览器中访问 JuJu GUI；如果该命令尝试在 Web 浏览器中打开 GUI 失败，请将指定的 URL 复制并粘贴到 Web 浏览器中：

```
$ juju gui
正在浏览器中打开 Juju GUI。
如果未能打开，请打开此 URL：
https://10.186.2.131:17070/gui/4a1c7ebd-aca2-4f83-89a2-07aace2fdcbf/
$
```

Web 浏览器会打开登录页面，如图 6-5 所示，你可以在其中输入先前通过 `juju show-controller --show-password` 获取的凭据。

![A441185_1_En_6_Fig5_HTML.jpg](img/A441185_1_En_6_Fig5_HTML.jpg)

图 6-5.

JuJu 控制器登录页面

输入凭据并点击 Login 后，将显示如图 6-6 所示的 JuJu 控制器 GUI。

![A441185_1_En_6_Fig6_HTML.jpg](img/A441185_1_En_6_Fig6_HTML.jpg)

图 6-6.

JuJu 控制器主页

要使用 JuJu 控制器 GUI 部署 charm 或 bundle，请点击屏幕中央显示工具提示“Add a charm or bundle to get started”的绿白两色加号图标，这应该会打开 JuJu Store 页面，如图 6-7 所示（其中包含 charm 和 bundle 的有用定义）。

![A441185_1_En_6_Fig7_HTML.jpg](img/A441185_1_En_6_Fig7_HTML.jpg)

图 6-7.

JuJu Store

点击 View all the charms 按钮查看推荐 charms 页面。向下滚动页面，将鼠标悬停在“rabbitmq server”上，行右侧应会出现一个绿白两色加号图标，如图 6-8 所示。点击该图标，通过 JuJu 安装 charm。

![A441185_1_En_6_Fig8_HTML.jpg](img/A441185_1_En_6_Fig8_HTML.jpg)

图 6-8.

推荐 charms 页面

图 6-9 展示了 JuJu 控制器 GUI 中 LXD 容器上新可用的 charm rabbitmq-server。

![A441185_1_En_6_Fig9_HTML.jpg](img/A441185_1_En_6_Fig9_HTML.jpg)

图 6-9.

Rabbitmq-server charm 已安装

如右下角按钮所示，我们需要提交更改以部署实际的 LXD 容器。点击 Commit changes 按钮，应会打开 Machines to be deployed 页面，如图 6-10 所示。

![A441185_1_En_6_Fig10_HTML.jpg](img/A441185_1_En_6_Fig10_HTML.jpg)

图 6-10.

Machines to be deployed 页面

点击页面底部的 Deploy 按钮，部署并启动安装了 rabbitmq-server 的 LXD 容器。图 6-11 显示 rabbitmq-server 已安装，在 JuJu 控制器 GUI 中显示了 rabbitmq-server 图标。

![A441185_1_En_6_Fig11_HTML.jpg](img/A441185_1_En_6_Fig11_HTML.jpg)

图 6-11.

Rabbitmq-server 已安装在 JuJu 中

使用以下命令查看为 rabbitmq-server 创建的额外 LXD 容器：

```
$ lxc list juju-
+--------------+---------+--------------------+------+---------+-----------+
|     NAME     |  STATE  |     IPV4           | IPV6 |   TYPE  | SNAPSHOTS |
+--------------+---------+--------------------+------+---------+-----------+
| juju-2fdcbf-1 | RUNNING | 10.186.2.160 (eth0) |      | PERSISTENT | 0            |
+--------------+---------+--------------------+------+---------+-----------+
| juju-d729dc-0 | RUNNING | 10.186.2.131 (eth0) |      | PERSISTENT | 0           |
+--------------+---------+--------------------+------+------------+--------+
$
```

到目前为止，我们安装了一个“charm”，即 JuJu 术语中简单的单服务器应用程序。现在尝试安装一个在 JuJu 术语中称为 bundle 的更复杂应用，它是一个服务的集合，可以跨多个 LXD 容器部署。转到 JuJu Store 页面（如图 6-7 之前所示），方法是点击 JuJu 控制器主页上的绿白两色加号图标。在 JuJu Store 页面上，点击 View all the bundles 按钮打开推荐 bundles 页面，如图 6-12 所示。

![A441185_1_En_6_Fig12_HTML.jpg](img/A441185_1_En_6_Fig12_HTML.jpg)

图 6-12.

推荐 bundles 页面

部署图 6-12 中推荐 bundles 列表顶部的 mediawiki bundle，方法是将鼠标悬停在其上并点击加号图标。mediawiki bundle 需要一个 Web 服务器和一个 MySQL 服务器，是跨越两个 LXD 容器的最简单的 bundle，如图 6-13 所示。

![A441185_1_En_6_Fig13_HTML.jpg](img/A441185_1_En_6_Fig13_HTML.jpg)

图 6-13.

Mediawiki JuJu bundle 已安装

点击 Commit changes 按钮提交 bundle 更改并进行部署，以开始运行 mediawiki bundle。使用以下命令查看为运行 mediawiki bundle 创建的额外容器：

```
$ lxc list juju-
+-------------+---------+---------------------+-----+-----------+----------+
|    NAME     |  STATE  |      IPV4           | IPV6|   TYPE    | SNAPSHOTS|
+-------------+---------+---------------------+------+----------+----------+
| juju-2fdcbf-1 | RUNNING | 10.186.2.160 (eth0) |     | PERSISTENT | 0        |
+-------------+---------+---------------------+-----+------------+---------+
| juju-2fdcbf-2 | RUNNING | 10.186.2.225 (eth0) |     | PERSISTENT | 0        |
+-------------+---------+---------------------+-----+------------+---------+
| juju-2fdcbf-3 | RUNNING | 10.186.2.87 (eth0)  |     | PERSISTENT | 0        |
+-------------+---------+---------------------+-----+------------+-----v---+
| juju-d729dc-0 | RUNNING | 10.186.2.131 (eth0) |     | PERSISTENT | 0        |
+-------------+---------+---------------------+-----+-----------+---------+
$
```



LXD 容器（例如 `juju-2fdcbf-2` 和 `juju-2fdcbf-3`）是为 MediaWiki 组件包创建的。让我们通过在 Web 浏览器中访问 IP 地址 `10.186.2.225` 来访问刚刚部署在 LXD 容器中的 MediaWiki 组件包，其中 IP 地址 `10.186.2.225` 是运行 Apache Web 服务器以提供 MediaWiki 服务的机器。图 6-14 显示了正在运行的 MediaWiki。

![A441185_1_En_6_Fig14_HTML.jpg](img/A441185_1_En_6_Fig14_HTML.jpg)

图 6-14.

正在运行的 MediaWiki

要找出 JuJu 创建的每个 LXD 容器正在运行哪个服务，请使用以下命令：

```
$ juju status
Model   Controller      Cloud/Region           Version
default  juju-controller  localhost/localhost  2.0.2
App             Version Status Scale Charm       Store      Rev  OS     Notes
mediawiki       1.19.14 active 1/1   mediawiki   jujucharms 3    ubuntu
mysql           5.5.55  active 1/1   mysql       jujucharms 29   ubuntu
rabbitmq-server 3.5.7   active 1     bitmq-server jujucharms 62   ubuntu
Unit               Workload  Agent      Machine  Public address  Ports     Message
mediawiki/1        active    allocating  1         10.186.2.225     80/tcp    Unit is ready
mysql/1            active    allocating   2         10.186.2.87     3306/tcp  Unit is ready
rabbitmq-server/0* active    idle         0         10.186.2.160     5672/tcp  Unit is ready
Machine  State    DNS             Inst id        Series  AZ
0        started  10.186.2.160    juju-2fdcbf-1  xenial
1        started  10.186.2.225    juju-2fdcbf-2  trusty
2        started  10.186.2.87     juju-2fdcbf-3  trusty
Relation  Provides         Consumes         Type
db        mediawiki        mysql            regular
cluster   mysql            mysql            peer
cluster   rabbitmq-server  rabbitmq-server  peer
$
```

关于 JuJu GUI 的介绍就到这里！您可以通过浏览 JuJu GUI 链接来探索其他 JuJu 控制器选项。

接下来，我们将尝试引导一个复杂且可伸缩的 JuJu 组件包，以便从命令行安装 WordPress。该组件包将在总共六个 LXD 容器上安装 WordPress、HAProxy、Memcached、Nagios 和 MariaDB。运行以下命令：

```
$ juju deploy cs:∼arosales/wordpress-site
Located bundle  "cs:∼arosales/bundle/wordpress-site-3"
Deploying charm "cs:haproxy-41"
Deploying charm "cs:trusty/mariadb-7"
Deploying charm "cs:trusty/mariadb-7"
Deploying charm "cs:memcached-17"
Deploying charm "cs:nagios-15"
Deploying charm "cs:trusty/wordpress-5"
application wordpress exposed
Related "haproxy:reverseproxy" and "wordpress:website"
Related "wordpress:cache" and "memcached:cache"
Related "wordpress:db" and "mariadb:db"
Related "mariadb-slave:slave" and "mariadb:master"
Related "nagios:nagios" and "wordpress:juju-info"
Deploy of bundle completed.
$
```

JuJu 创建所有必需的 LXD 容器并通过上述 wordpress 组件包安装启动服务需要几分钟时间。完成后，发出以下命令以查看已创建的六个附加容器：

```
$ lxc list juju-
+--------------+---------+-------------------+------+-----------+----------+
|     NAME     |  STATE  |     IPV4          | IPV6 |    TYPE   |SNAPSHOTS |
+--------------+---------+-------------------+------+-----------+----------+
| juju-2fdcbf-1| RUNNING | 10.186.2.160 (eth0) |      | PERSISTENT | 0        |
+--------------+---------+-------------------+------+-----------+----------+
| juju-2fdcbf-10 | RUNNING | 10.186.2.83 (eth0) |      | PERSISTENT | 0        |
+--------------+---------+-------------------+------+-----------+----------+
| juju-2fdcbf-2| RUNNING | 10.186.2.225 (eth0)|      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+----------+-----------+
| juju-2fdcbf-3| RUNNING | 10.186.2.87 (eth0)|      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-2fdcbf-5 | RUNNING | 10.186.2.142 (eth0) |      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-2fdcbf-6| RUNNING | 10.186.2.21 (eth0)|      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-2fdcbf-7| RUNNING | 10.186.2.118 (eth0) |      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-2fdcbf-8| RUNNING | 10.186.2.212 (eth0) |      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-2fdcbf-9 | RUNNING | 10.186.2.173 (eth0)|      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
| juju-d729dc-0 | RUNNING | 10.186.2.131 (eth0)|      | PERSISTENT | 0       |
+--------------+---------+-------------------+------+------------+---------+
$
```

安装完成后，JuJu GUI 会显示已安装的 wordpress 组件包，如图 6-15 所示。

![A441185_1_En_6_Fig15_HTML.jpg](img/A441185_1_En_6_Fig15_HTML.jpg)

图 6-15.

安装了 wordpress 组件包的 JuJu

我们可以通过刚刚创建的、IP 地址为 `10.186.2.83` 的 `juju-2fdcbf-10` LXD 容器访问 WordPress 网站。使用 Web 浏览器访问此容器时，会看到准备好的 WordPress 安装页面，如图 6-16 所示。

![A441185_1_En_6_Fig16_HTML.jpg](img/A441185_1_En_6_Fig16_HTML.jpg)

图 6-16.

正在运行的 WordPress 网站

作为该组件包一部分安装的其他服务，如 `haproxy`、`nagios`、`mariadb` 和 `memcached`，可以通过它们各自的 IP 地址在创建的每个 LXD 容器上进行访问。

我们可以选择一次性销毁 JuJu 创建的所有 LXD 容器，方法如下销毁 JuJu 控制器：

```
$ juju destroy-controller juju-controller --destroy-all-models
WARNING! This command will destroy the "juju-controller" controller.
This includes all machines, applications, data and other resources.
Continue? (y/N):y
Destroying controller
Waiting for hosted model resources to be reclaimed
Waiting on 1 model, 9 machines, 9 applications
...Waiting on 1 model
All hosted models reclaimed, cleaning up controller machines
$ lxc list juju-
+------+-------+------+------+------+-----------+
| NAME | STATE | IPV4 | IPV6 | TYPE | SNAPSHOTS |
+------+-------+------+------+------+-----------+
+------+-------+------+------+------+-----------+
$
```

### 总结

如本章所示，LXC 和 LXD 是能够解决许多问题的强大容器技术。这只是一个入门指南，提供了一些用例来帮助您开始，但还有更多的用例可以整合 LXC 和 LXD。从开发到数据中心管理，再到部署，Linux 容器提供了无限的可能性。

## 7. 容器与安全

软件在安全的情况下才被视为生产就绪。安全性在处理操作系统时至关重要，而这正是 LXC 使用系统级容器所明确提供的。Linux 容器的基本思想是通过隔离环境共享资源，这就引出了一个安全问题：这种隔离是否安全？资源共享是否公平？当 LXC 刚起步时，许多安全方面的考虑并未得到解决，但随着 LXC 的发展，已经添加了许多安全特性，并且根据某些推荐的配置，最新的 LXC 版本被认为是安全的，我们将在本章中探讨这些配置。LXD 从一开始就被设计为安全，并且随着时间的推移也在不断改进。

在 LXC 中，通过以下方式确保安全性：

-   控制组 (cgroups)
-   能力 (Capabilities)
-   AppArmor
-   SELinux
-   Seccomp
-   用户命名空间 (User namespaces)

让我们看看如何将这些特性与 LXC 一起配置，以使 LXC 部署变得安全。这些安全特性的配置可能因您的用例而异。



### Cgroups

我们在第 1 章讨论了资源分配问题，以及 cgroups 如何用于控制不同进程的资源分配。使用容器时，我们可以设置 cgroup 值来控制分配给每个容器的资源。这些设置既可以直接写入 LXC 配置文件，也可以通过`lxc-cgroup`命令进行更改。CPU 和内存是通过 cgroups 控制的非常常见的资源，不过 cgroups 也可用于更复杂的资源约束。LXC 配置文件中的以下几行将设置该容器可以访问的 CPU 核心，并限制使用此配置创建的特定容器的内存：

```
lxc.cgroup.cpuset.cpus = 0-1,3
lxc.cgroup.memory.limit_in_bytes = 1073741824
```

第一行表示该容器可以使用 CPU 核心 0、1 和 3（即，在一个总共有四个核心的主机上，除了核心 2 之外的所有核心）。第二行表示该容器可使用的最大内存为 1024MB（限制以字节为单位）。同样的值也可以通过以下`lxc-cgroup`命令进行设置：

```
$ sudo lxc-cgroup -n stretch-test cpuset.cpus 0,3
$ sudo lxc-cgroup -n stretch-test cpuset.cpus 0,3
$ sudo lxc-cgroup -n stretch-test memory.limit_in_bytes 1073741824
$ sudo lxc-cgroup -n stretch-test memory.limit_in_bytes 1073741824
$
```

这些只是几个例子；还有更多 cgroups 子系统可以控制。请参阅[`https://www.kernel.org/doc/Documentation/cgroup-v1/`](https://www.kernel.org/doc/Documentation/cgroup-v1/)以探索所有可以在 LXC 中使用 cgroups 设置的参数。

注意

要使用`lxc-cgroup`命令，容器应处于`RUNNING`状态。

### Capabilities

Linux capabilities 支持可用于控制容器启动时应保留或丢弃的能力列表。从 Linux 内核 2.2 版本开始，就添加了对 capabilities 的支持；Linux 将赋予“root”的权限划分为不同的单元。在 LXC 配置文件中，为了保留或丢弃 capabilities，需要设置以下值：

```
lxc.cap.drop
lxc.cap.keep
```

有关可用 capabilities 的完整列表，请查看`capabilities(7)`手册页。

### AppArmor

AppArmor 是一种工具，它允许管理员通过每个程序的配置文件来限制程序的能力。要设置 AppArmor 配置文件，请在 LXC 配置文件中使用以下参数：

```
lxc.aa_profile
```

设置完成后，指定的 AppArmor 配置文件将在容器启动前应用。Ubuntu 17.04 在默认安装中提供了以下标准 AppArmor 配置文件：

*   `lxc-default`：当`lxc.aa_profile`未设置时加载的默认配置文件。
*   `lxc-default-with-mounting`：此配置文件允许挂载 btrfs、zfs、ext4 等文件系统。
*   `lxc-default-cgns`：此配置文件禁止挂载 devpts，因为如果允许，可能会重新挂载 devpts。
*   `lxc-default-with-nesting`：此配置文件允许容器嵌套，这在默认情况下是受限制的。

我们也可以编写自己的自定义 AppArmor 配置文件，并将其放入`/etc/apparmor.d/lxc`目录中。当在`lxc.aa_profile`中定义新的配置文件，并使用以下命令重新加载 AppArmor 时，AppArmor 将加载该文件：

```
$ sudo service apparmor reload
```

### SELinux

SELinux 是另一个内核安全机制，其作用范围与 AppArmor 类似。可以使用 LXC 配置文件中的以下参数设置不同的 SELinux 策略：

```
lxc.se_context
```

为了使其生效，需要在 LXC 容器中运行的操作系统镜像支持 SELinux。在这种情况下，LXC 将在启动容器前强制应用 SELinux 策略。RHEL、CentOS 和 Oracle 6.5 在`/usr/share/lxc/selinux/lxc.te`中有一个默认的 SELinux 策略，可以通过在 LXC 配置文件中进行如下设置来选择。该文件本身包含构建策略模块的说明。

```
lxc.se_context = system_u:system_r:lxc_t:s0:c62,c86,c150,c228
```

### Seccomp

Seccomp 是 Linux 内核的一个特性，从 2.6.12 版本开始引入。Seccomp 限制（过滤）程序可以进行的系统调用。如果存在 seccomp 策略文件，可以通过配置文件中的以下参数配置 LXC 来使用它：

```
lxc.seccomp
```

一个简单的 seccomp 策略文件如下所示，它只允许`syslog`系统调用。根据容器的用例，宿主机的 Linux 内核可以过滤容器发起的对不同系统调用的访问。每个系统调用应通过其 ID 而不是名称来引用。不幸的是，ID 因架构而异。

```
Whitelist
```

要了解更多关于 seccomp 的详细信息，请参阅其文档。

### User Namespaces

LXC 支持用户命名空间，这是保护 LXC 容器安全的首选方法。用户命名空间通过为现有用户分配用户 ID（UID）和组 ID（GID）范围来配置，除了 root 之外的现有系统用户将映射到 LXC 容器内用户对应的这些 UID/GID 范围。

基于用户命名空间，LXC 容器可以分为两种类型：

*   特权容器
*   非特权容器

#### 特权容器

特权容器由宿主机上的 root 用户启动；容器启动后，容器内的 root 用户将映射到宿主机上具有 UID 0 的 root 用户。这在大多数发行版中创建 LXC 容器时是默认设置，且没有应用默认的安全策略。当容器内的 root 用户获取到宿主机的资源访问权限时，这可能导致访问宿主机的资源。限制这种访问的唯一方法是使用先前描述的方法，例如 seccomp、SELinux 和 AppArmor。但要编写一个能够实现所需安全性的策略可能会很复杂。

一旦有人获得了宿主机上 root 的访问权限，就违背了运行隔离容器的目的；一个不可信的用户可能会对宿主机造成损害。如果你信任容器的用户，那么使用特权容器是可以的。但否则，这是最不安全的配置。



#### 非特权容器

在大多数配置中，推荐使用非特权容器来创建和运行容器。在这种情况下，容器内用户的 UID/GID 范围会被映射到宿主机上一个较低权限的账户上。这样，即便攻击者在容器内获得了 root 访问权限，当 root 被映射到系统用户时，只要该映射的系统用户没有 sudo 或超级用户级别的权限，就不会对宿主机造成任何潜在危害。

非特权容器通过以下三种方法实现：

*   `lxc-user-net`：一个 Ubuntu 专用的脚本，用于在宿主机上创建 veth 对并桥接它们。
*   `newuidmap`：用于设置 UID 映射。
*   `newgidmap`：用于设置 GID 映射。

要使非特权容器正常工作，宿主机的 Linux 内核需要支持用户命名空间。用户命名空间在 Linux 内核版本 3.12 之后得到了良好的支持。使用以下命令检查用户命名空间是否启用：

```
$ lxc-checkconfig | grep "User namespace"
User namespace: enabled
$
```

我们来看看如何通过 UID/GID 映射来设置非特权容器。在容器配置中添加以下内容，即可启用 UID/GID 映射：

```
lxc.id_map = u 0 100000 65536 lxc.id_map = g 0 100000 65536
```

然后，在 `/etc/subuid` 和 `/etc/subgid` 文件中进行以下更改，为将要运行容器的特定用户添加映射：

```
$ sudo cat /etc/subuid | grep "cole"
cole:100000:65536
$ sudo cat /etc/subgid | grep "cole"
cole:100000:65536
```

在此例中，`cole`是宿主机上一个较低权限的用户。完成上述配置后，我们就可以创建非特权容器了。

### 容器与物联网（IoT）

物联网（IoT）正在迅速发展，在不久的将来将会有海量的互联“物体”。这种不断增长的设备连接数量将计算机科学的各个领域推向了极限，并提出了更高的要求。当如此多的设备互联时，安全至关重要，这也是物联网世界中一个活跃的研究课题。

我们需要创新的方式来部署和管理这些物联网设备上安装的软件，并在安全补丁发布时快速应用更新。与目前物联网设备激增及未来持续增长的规模相比，当今使用的服务器和其他计算机往往体积更大，但数量更少。如何可靠地向这些物联网设备交付软件是一个主要问题。传统的软件部署、交付和更新是通过拉取模型完成的，即每台计算机在有可用更新时从中央服务器拉取更新。如果在这些更新过程中出现问题，有成熟的自动化或手动回滚方法。但这些方法在物联网设备规模上并不适用。我们不应要求用户保持其设备更新，而是需要一种机制，能够以可靠的方式向这些设备推送更新。这种机制应确保最新的安全更新能够及时到达这些设备，并且不依赖于设备用户的系统管理技能。

容器可以帮助实现一种向这些物联网设备部署和应用更新的新机制，许多处理物联网设备的片上系统（SoC）供应商和其他操作系统供应商正在考虑这种机制。从高层来看，部署在这些设备上的宿主操作系统将是一个能够运行容器的极简操作系统。容器将在这些宿主操作系统之上运行，以提供物联网设备所需的各种服务。宿主操作系统应得到加固，并且大部分情况下不应暴露给外部世界。它将作为一个管理工具来管理其上安装的容器。

运行在宿主操作系统之上的容器可以是系统级容器，也可以是应用级容器，具体取决于用例。为物联网设备软件建立这样的架构具有某些优势：

*   对宿主操作系统施加限制意味着设备出错的几率更小。
*   当在容器内安装更新时，可以采用基于事务的更新方式；当更新出现异常或错误时，我们可以在该容器内进行回滚，或者直接替换该容器。
*   可以可靠地对容器应用更新，而不会干扰宿主操作系统。
*   只要有可用的更新，就可以多次传递更新，并且使用推送机制来更新设备内运行的不同容器。
*   容器在隔离空间中运行，当每个容器都配备了必要的隔离机制时，这将确保对一个容器的更新不会影响其他容器。

许多物联网设备带有双启动分区，这可以用来在将内核设为默认之前暂存内核更新。当宿主操作系统有新的内核更新时，会将其应用到辅助启动分区，然后尝试用该分区启动设备。如果启动失败，则使用旧的启动分区。这可以确保在关键内核更新后，设备不会处于不一致的状态。这有助于确保设备内的基础或宿主操作系统始终能正常工作，并能够可靠地向其上运行的容器推送更新。

设备还需要向一个云提供商注册，容器可以从该云提供商获取更新。更新在云端可用，然后注册到云端的设备接收这些更新并刷新它们的容器。应注意使用如 SSL、VPN 等方法，以安全的方式将更新从云端传送到设备。


#### 案例研究：Ubuntu Snappy Core

Ubuntu Snappy Core 是一个操作系统，其工作方式如前一节所述，旨在将容器化引入物联网设备。Ubuntu Snappy Core 由 Canonical 公司开发，该公司也是 Ubuntu 操作系统的开发商。Ubuntu snaps 本质上是一种功能强大的压缩包，它们是安全、沙盒化的容器化应用程序，与底层系统及其他应用程序隔离。它们用于允许在不同的设备和桌面上安全地安装应用程序。

这个操作系统的 snap 包被称为 `ubuntu-core`。它是第一个被安装的 snap 包，包含一个用于运行和管理其他 snap 包的最小根文件系统。后续的 snap 包则安装在 `ubuntu-core` 之上。

让我们在我们的主机（运行 Ubuntu 17.04）上简单安装一个 `hello-world` snap 包。在开始之前，请确保主机上已安装 `snapd`。如果没有，请使用以下命令安装：

```
$ sudo apt install snapd
```

`snapd` 是一个管理系统，它使用事务机制帮助安装和更新 snap 包，并管理旧版本 snap 包的垃圾回收。与 `apt` 类似，使用 `snap` 命令从 Canonical 安装 `hello-world` snap 包，操作如下：

```
$ sudo snap install hello-world
2017-06-15T06:51:29+05:30 INFO cannot auto connect core:core-support-plug to core:core-support: (slot auto-connection), existing connection state "core:core-support-plug core:core-support" in the way
2017-06-15T06:51:31+05:30 INFO cannot auto connect core:core-support-plug to core:core-support: (slot auto-connection), existing connection state "core:core-support-plug core:core-support" in the way
hello-world 6.3 from 'canonical' installed
$ cd /snap/hello-world/current
$ tree.
.
├── bin
│   ├── echo
│   ├── env
│   ├── evil
│   └── sh
└── meta
├── gui
│   └── icon.png
└── snap.yaml
3 directories, 6 files
$
```

这里重要的文件是 `meta/snap.yaml`，它描述了 snap 包的安全需求及其与系统的集成。对于我们刚刚安装的 `hello-world` snap 包，其内容如下：

```
$ cat meta/snap.yaml
name: hello-world
version: 6.3
architectures: [ all ]
summary: The 'hello-world' of snaps
description: |
This is a simple snap example that includes a few interesting binaries
to demonstrate snaps and their confinement.
* hello-world.env  - dump the env of commands run inside app sandbox
* hello-world.evil - show how snappy sandboxes binaries
* hello-world.sh    - enter interactive shell that runs in app sandbox
* hello-world      - simply output text
apps:
env:
command: bin/env
evil:
command: bin/evil
sh:
command: bin/sh
hello-world:
command: bin/echo
$
```

要运行我们刚刚安装的 `hello-world` snap 包，请使用以下命令：

```
$ which hello-world
/snap/bin/hello-world
$ hello-world
Hello World!
$
```

我们可以使用以下命令查看系统中安装的所有 snap 包：

```
$ snap list
Name            Version  Rev   Developer  Notes
core            16-2     1689  canonical  -
hello-world     6.3      27    canonical  -
$
```

还有一个用于管理 snap 包的 GUI 网络应用程序，叫做 `Snapweb`。它本身也可以作为一个 snap 包安装，如下所示：

```
$ sudo snap install snapweb
snapweb 0.26.1 from 'canonical' installed
$ sudo snapweb.generate-token
Snapweb Access Token:
SLzikVGA5aFeAF4JhE9mFj1uHepN0jaNgpHn7Y2y0TdnzPWChXp5ACKjIc7Mi4HW
Use the above token in the Snapweb interface to be granted access.
$
```

`Snapweb` 运行在 4201 端口，可以通过网络浏览器访问，如图 7-1 所示。使用前面输出中生成的令牌登录 `Snapweb`。

![A441185_1_En_7_Fig1_HTML.jpg](img/A441185_1_En_7_Fig1_HTML.jpg)

**图 7-1.** Snapweb 登录页面

登录后，可以使用如图 7-2 所示的简单 `Snapweb` 界面来管理 snap 包。

![A441185_1_En_7_Fig2_HTML.jpg](img/A441185_1_En_7_Fig2_HTML.jpg)

**图 7-2.** Snapweb 仪表板

此处展示 `Snapweb` 界面仅用于演示目的。它可能不适用于用于物联网的非常小的设备，在这些设备上，建议使用 `snap` 命令行工具。

### 总结

可以通过选择非特权容器并使用其他可用的安全机制来确保容器的安全。容器还可以提供一种可靠的方式在物联网设备中部署、管理和更新软件。我们通过 Ubuntu Snappy Core 回顾了这样一个实现的案例研究。还有其他可用的替代方案，它们使用不同的容器化技术和基础操作系统，采用或多或少相似的架构来向物联网设备交付软件。

**索引**

A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z

- `A`  
  - Android 兼容性测试套件 (CTS)  
  - Android 设备，添加命令配置  
  - Debian Jessie DUT 安装  
  - fastboot  
  - Nexus 4 运行 CTS 测试  
  - AppArmor  
  - LXC 容器内的应用程序  
  - `armhf` 容器  
- `C`  
  - 用户空间检查点/恢复 (CRIU)  
  - 容器  
    - 应用层  
    - 控制组 (Cgroups)  
    - 内存子系统层次结构  
    - 伪文件系统子系统  
    - 定义  
    - 磁盘映像  
    - 历史  
    - 命名空间  
    - Linux 内核  
    - 网络  
    - 操作系统级技术  
    - 时间线  
    - 传统虚拟化  
  - 控制组 (Cgroups)  
- `D`  
  - 基于 Debian 的操作系统  
  - 基于 Debian Stretch 的容器  
  - Debian 模板  
  - 默认 LXC 模板  
  - 发行版特定模板  
    - Debian 模板  
    - Fedora 模板  
    - 下载模板  
  - 被测设备 (DUT)  
- `E`  
  - 模拟器架构  
- `F, G, H`  
  - Fedora 模板  
- `I`  
  - 映像  
    - 复制  
    - 删除  
    - 导出  
    - 格式  
    - 分割映像模板  
    - 统一映像标识符  
    - 导入  
    - 查看和编辑信息  
  - 安装  
    - 默认配置网络设置  
    - 桥接  
    - 基于 Debian 的操作系统  
    - `libvirt` 默认网络  
    - Ubuntu 用户空间工具  
  - 物联网 (IoT)  
- `J, K`  
  - JuJu  
    - 引导  
    - 软件包页面  
    - 控制器登录页面  
    - 控制器运行中  
    - 已部署页面  
    - GUI 网络应用程序  
    - 在主机上安装  
    - IPv6  
    - 登录  
    - LXD 容器安装 mediawiki  
    - JuJu 软件包安装  
    - mediawiki 运行中  
    - rabbitmq-server 安装  
    - 推荐 charm 页面  
    - `status` 命令  
    - 商店  
    - WordPress 软件包安装  
    - 站点运行中  
- `L`  
  - `libvirt`  
    - 容器控制台连接  
    - 基于 Debian Stretch 的 LXC 容器  
    - 删除容器  
    - LXC 驱动  
    - 管理虚拟机  
    - 监控容器利用率  
    - 重启  
    - 停止和销毁  
    - `virsh start` 命令  
    - 虚拟化技术  
    - XML 配置文件  
    - XML 定义  
  - Linaro 自动化验证架构 (LAVA)  
  - Linux 容器 (LXC)  
    - 下载模板  
    - `lxc-create` 命令  
    - `lxc-ls` 命令  
    - `lxc-start`  
    - `lxc-stop`  
    - `lxc-attach`  
    - `lxc-destroy`  
    - 生命周期操作系统模板脚本  
    - `lxc-attach`  
    - `lxc-create`  
    - `lxc-destroy`  
    - `lxc-ls`  
    - `lxc-start`  
    - `lxc-stop`  
    - SaltStack  
    - 模板  
    - Vagrant  
  - Linux 命名空间  
  - 实时迁移  
  - LXD  
    - 内置远程仓库  
    - 兼容的映像文件  
    - 手动安装  
    - LXC 需求  
    - Ubuntu 远程映像服务器  
    - 运行第一个容器  
  - LXD 网页 GUI  
    - 安装网页依赖项 bower  
    - 配置安装 npm install  
    - 网页依赖项 bower  
    - 轻量级网页管理界面  
    - 服务器访问设置  
    - Ubuntu 软件包  
- `M, N, O`  
  - Memcached  
- `P`  
  - Pelican 静态站点生成器  
  - `ppc64el` 容器  
- `Q`  
  - `qemu-user-static` 软件包  
- `R`  
  - 推出基于容器的 Memcached 服务器  
- `S`  
  - SaltStack  
    - 定义  
    - LXC 管理  
    - 远程 Salt Minion 设置  
    - Salt Master 设置  
      - 接受 Minion 密钥  
      - Minion 配置  
      - 重启守护进程设置示意图  
  - Seccomp  
  - 安全  
    - AppArmor  
    - Cgroups  
    - Linux 能力  
    - Seccomp  
    - SELinux  
    - 用户命名空间  
    - 特权容器  
    - 非特权容器  
  - SELinux  
  - `snapd`  
  - `Snapweb` 界面  
  - 分割映像格式  
  - 片上系统 (SoC)  
- `T`  
  - 传统虚拟化  
- `U`  
  - Ubuntu Snappy Core  
  - 统一映像  
  - 运行单元测试  
  - 用户命名空间  
    - 特权容器  
    - 非特权容器  
- `V, W, X, Y, Z`  
  - Vagrant  
  - 虚拟化  
  - 虚拟机管理器 GUI  
    - 添加连接对话框  
    - 连接类型  
    - 内置容器控制台  
    - VNC 安装命令  
    - 列出容器  
    - LXC 连接屏幕  
    - 在 Ubuntu Dash 中搜索  
    - 虚拟机向导创建步骤  
    - 虚拟机映像启动
