# 3. 命名空间

本章将探讨 Linux 容器的一个重要方面，即 Linux 命名空间。命名空间通过限制对内核资源（如挂载点、网络子系统等）的可见性来实现隔离，这些资源作用于不同命名空间内的进程。

如今，容器已成为云软件配置的事实标准。与虚拟机相比，容器启动速度快，开销更小。这些特性背后有着非常具体的原因。

正如第一章 1 所介绍的，基于虚拟机的虚拟化技术模拟了硬件，并以操作系统作为抽象层提供给上层使用。这意味着大量的操作系统代码和设备驱动程序会随资源配置而加载。相比之下，容器是对操作系统本身进行虚拟化。这意味着内核中存在一些支持这种隔离的数据结构。大多数时候，我们并不清楚其幕后的运作机制。

Linux 容器由三种 Linux 内核原语组成：

*   Linux 命名空间
*   Cgroups（将在第四章 4 深入介绍）
*   分层文件系统（将在第五章 5 深入介绍）

*命名空间*是一种数据结构，用于在 Linux 内核中提供逻辑隔离。命名空间控制着内核内部的可见性。所有控制都在进程级别定义。这意味着命名空间控制着一个进程能够看到内核中的哪些资源。可以把 Linux 内核想象成一个守护者，保护着操作系统的内存、特权 CPU 指令、磁盘以及其他只有内核才能访问的资源。运行在用户空间的应用程序只能通过陷阱来访问这些资源，此时内核接管控制权，并代表基于用户空间的应用程序执行这些指令。例如，一个想要访问磁盘上文件的应用程序，必须通过系统调用（该调用会在内部陷入内核）将该请求委托给 Linux 内核，然后内核代表该应用程序执行这个请求。

由于在单个 Linux 内核上可能并行运行着许多基于用户空间的应用程序，我们需要一种方法来在这些基于用户空间的应用程序之间提供隔离。*隔离*意味着应该对每个应用程序进行某种形式的沙箱化，使得应用程序中的某些资源被限制在该沙箱内。例如，我们可能想要一个文件系统沙箱，这意味着在该沙箱内，我们可以拥有自己独立的文件视图。这样一来，多个这样的沙箱可以在同一个 Linux 内核上运行，而互不干扰。

沙箱化是通过使用*命名空间*来实现的。

## 命名空间类型

本节将解释 Linux 内核中存在的不同命名空间，并讨论它们在内核中的实现方式。

### UTS

此命名空间允许进程看到一个独立的主机名，该主机名不同于宿主机全局命名空间中的主机名。

### PID

PID 命名空间内的进程拥有不同的进程树。它们有一个 PID 为 1 的 `init` 进程。然而，在数据结构层面，这些进程属于一个全局进程树，该进程树仅在宿主机级别可见。在命名空间内使用 `ps` 等工具或直接访问 `/proc` 文件系统，将列出该命名空间内进程树及其相关资源。

### Mount

挂载是最重要的命名空间之一。它控制着一个进程应该能够看到哪些挂载点。如果一个进程位于某个命名空间内，它只能看到该命名空间内的挂载。

稍作岔开讨论或许有助于解释挂载传播是如何与容器协同工作的。内核中的挂载由一种名为 `vfsmount` 的数据结构表示。所有挂载形成一个树状结构，子挂载结构持有对父挂载结构的引用。

此处展示的所有代码均取自 Linux 内核 4.15.18 版本：

```
struct vfsmount {
struct list_head mnt_hash;
struct vfsmount *mnt_parent;    /* 我们所挂载到的文件系统 */
struct dentry *mnt_mountpoint;  /* 挂载点的 dentry */
struct dentry *mnt_root;      /* 被挂载树的根 */
struct super_block *mnt_sb;     /* 指向超级块的指针 */
struct list_head mnt_mounts;  /* 子挂载列表，
在此锚定 */
struct list_head mnt_child;     /* 并通过其 mnt_child 遍历 */
atomic_t mnt_count;
int mnt_flags;
char *mnt_devname;              /* 设备名称，例如
/dev/dsk/hda1 */
struct list_head mnt_list;
};
```

每当调用一个挂载操作时，就会创建一个 `vfsmount` 结构体，并填充挂载点的 *dentry* 以及被挂载树的 *dentry*。*dentry* 是一种将 inode 映射到文件名的数据结构。

除了常规挂载，还有一种*绑定挂载*，它允许将一个目录（而非设备）挂载到一个挂载点上。绑定挂载的过程会创建一个指向该目录的 *dentry* 的 `vfsmount` 结构体。

容器的工作基于绑定挂载的概念。因此，当为一个容器创建卷时，这实际上是将宿主机上的一个目录绑定挂载到容器文件系统内的一个挂载点上。由于挂载发生在挂载命名空间内，因此 `vfsmount` 结构体的作用域被限定在该挂载命名空间内。这意味着，通过创建一个目录的绑定挂载，我们可以在容纳容器的命名空间内暴露一个卷。

### 网络

网络命名空间为容器提供了一套独立的网络子系统。这意味着网络命名空间内的进程将看到不同的网络接口、路由表和 iptables 规则。这实现了容器网络与宿主机网络的分离。在第六章 6 中，我们将通过一个示例研究同一宿主机上不同命名空间内的两个容器之间，以及同一宿主机内不同命名空间中的容器之间的数据包流向，届时将进一步深入探讨。

### IPC

此命名空间限制了 IPC 构造（如 POSIX 消息队列）的作用范围。同一命名空间内的两个进程之间，IPC 是启用的；但如果两个不同命名空间中的进程试图通过 IPC 通信，则会受到限制。

### Cgroup

此命名空间将 cgroup 文件系统的可见性限制在进程所属的 cgroup 内。如果没有这个限制，进程可以通过 `/proc/self/cgroup` 层级结构窥探全局的 cgroups。此命名空间实际上对 cgroup 本身进行了虚拟化。

除了这里提到的命名空间，截至本书写作时，还存在另一个称为时间命名空间的命名空间。

### 时间

时间命名空间有两个主要用途：

*   更改容器内部的日期和时间
*   调整从检查点恢复的容器的时钟

内核提供了对几种时钟的访问：`CLOCK_REALTIME`、`CLOCK_MONOTONIC` 和 `CLOCK_BOOTTIME`。后两个时钟是单调递增的，但它们的起始点定义不明确（当前起始点是系统启动时间，但 POSIX 标准规定是“自过去某个未指定的时间点起”），并且每个系统都不同。当一个容器从一个节点迁移到另一个节点时，所有时钟都会恢复到它们的一致状态。换句话说，它们必须从被保存时的同一时间点继续运行。



### Linux 命名空间的数据结构

现在你对命名空间有了基本的了解，可以进一步研究 Linux 内核中部分数据结构是如何在 Linux 容器场景下实现这种隔离的细节。这些结构所使用的术语就是 Linux 命名空间。

内核将每个进程表示为一个 `task_struct` 数据结构。下面展示了该结构的细节并列出其部分成员：

```
/* task_struct 成员预声明（按字母顺序排序）： */
struct audit_context;
struct backing_dev_info;
struct bio_list;
struct blk_plug;
struct capture_control;
struct cfs_rq;
struct fs_struct;
struct futex_pi_state;
struct io_context;
struct mempolicy;
struct nameidata;
struct nsproxy;
struct perf_event_context;
struct pid_namespace;
struct pipe_inode_info;
struct rcu_node;
struct reclaim_state;
struct robust_list_head;
struct root_domain;
struct rq;
struct sched_attr;
struct sched_param;
struct seq_file;
struct sighand_struct;
struct signal_struct;
struct task_delay_info;
struct task_group;
```

`nsproxy` 结构是一个容器结构，用于存放任务（进程）所属的不同命名空间：

```
struct nsproxy {
atomic_t count;
struct uts_namespace *uts_ns;
struct ipc_namespace *ipc_ns;
struct mnt_namespace *mnt_ns;
struct pid_namespace *pid_ns_for_children;
struct net           *net_ns;
struct time_namespace *time_ns;
struct time_namespace *time_ns_for_children;
struct cgroup_namespace *cgroup_ns;
};
extern struct nsproxy init_nsproxy;
```

`nsproxy` 结构包含了八个命名空间的数据结构。缺失的一个是用户命名空间，它属于 `task_struct` 中的 `cred` 数据结构。

有三个系统调用可用于将任务放入特定的命名空间：`clone`、`unshare` 和 `setns`。`clone` 和 `setns` 调用会创建一个 `nsproxy` 对象，然后添加任务所需的特定命名空间。

为了便于说明，本节的剩余部分将专门聚焦于网络命名空间。一个网络命名空间由一个 `net` 结构表示。该数据结构的部分内容如下所示：

```
struct net {
/* 第一个缓存行可能经常被修改。
* 请勿在此处放置以读取为主的字段。
*/
refcount_t           passive;       /* 用于决定何时释放网络
* 命名空间。
*/
refcount_t           count;        /* 用于决定何时关闭网络
* 命名空间。
*/
spinlock_t           rules_mod_lock;
unsigned int         dev_unreg_count;
unsigned int         dev_base_seq;   /* 受 rtnl_mutex 保护 */
int                  ifindex;
spinlock_t          nsid_lock;
atomic_t            fnhe_genid;
struct list_head    list;            /* 网络命名空间列表 */
struct list_head    exit_list;       /* 用于链接到在已死亡网络的 pernet exit
* 方法（pernet_ops_rwsem 读锁定），
* 或用于注销 pernet 操作
* （pernet_ops_rwsem 写锁定）。
*/
struct llist_node   cleanup_list;   /* 死囚区命名空间 */
#ifdef CONFIG_KEYS
struct key_tag          *key_domain; /* 操作标签的密钥域 */
#endif
struct user_namespace   *user_ns;    /* 所属用户命名空间 */
struct ucounts           *ucounts;
struct idr               netns_ids;
struct ns_common    ns;
struct list_head    dev_base_head;
struct proc_dir_entry    *proc_net;
struct proc_dir_entry    *proc_net_stat;
#ifdef CONFIG_SYSCTL
struct ctl_table_set      sysctls;
#endif
struct sock            *rtnl;        /* rtnetlink socket */
struct sock            *genl_sock;
struct uevent_sock     *uevent_sock;  /* uevent socket */
struct hlist_head      *dev_name_head;
struct hlist_head      *dev_index_head;
struct raw_notifier_head     netdev_chain;
```

该数据结构的一个元素是这个网络命名空间所属的用户命名空间。除此之外，主要的结构部分是 `net_ns_ipv4`，它包含了路由表、网络过滤规则等：

```
struct netns_ipv4 {
#ifdef CONFIG_SYSCTL
struct ctl_table_header    *forw_hdr;
struct ctl_table_header    *frags_hdr;
struct ctl_table_header    *ipv4_hdr;
struct ctl_table_header    *route_hdr;
struct ctl_table_header    *xfrm4_hdr;
#endif
struct ipv4_devconf        *devconf_all;
struct ipv4_devconf        *devconf_dflt;
struct ip_ra_chain __rcu *ra_chain;
struct mutex         ra_mutex;
#ifdef CONFIG_IP_MULTIPLE_TABLES
struct fib_rules_ops  *rules_ops;
bool                       fib_has_custom_rules;
unsigned int               fib_rules_require_fldissect;
struct fib_table __rcu    *fib_main;
struct fib_table __rcu    *fib_default;
#endif
bool                  fib_has_custom_local_routes;
#ifdef CONFIG_IP_ROUTE_CLASSID
Int                   fib_num_tclassid_users;
#endif
struct hlist_head    *fib_table_hash;
bool                  fib_offload_disabled;
struct sock          *fibnl;
struct sock  * __percpu    *icmp_sk;
struct sock         *mc_autojoin_sk;
struct inet_peer_base      *peers;
struct sock  * __percpu    *tcp_sk;
struct fqdir         *fqdir;
#ifdef CONFIG_NETFILTER
struct xt_table      *iptable_filter;
struct xt_table      *iptable_mangle;
struct xt_table      *iptable_raw;
struct xt_table      *arptable_filter;
#ifdef CONFIG_SECURITY
struct xt_table      *iptable_security;
#endif
struct xt_table      *nat_table;
#endif
int sysctl_icmp_echo_ignore_all;
int sysctl_icmp_echo_ignore_broadcasts;
int sysctl_icmp_ignore_bogus_error_responses;
int sysctl_icmp_ratelimit;
int sysctl_icmp_ratemask;
int sysctl_icmp_errors_use_inbound_ifaddr;
struct local_ports ip_local_ports;
int sysctl_tcp_ecn;
int sysctl_tcp_ecn_fallback;
int sysctl_ip_default_ttl;
int sysctl_ip_no_pmtu_disc;
int sysctl_ip_fwd_use_pmtu;
int sysctl_ip_fwd_update_priority;
int sysctl_ip_nonlocal_bind;
int sysctl_ip_autobind_reuse;
/* 如果路由设备发生变化，我们是否应该破坏输出数据包？ */
int sysctl_ip_dynaddr;
```

这就是 `iptables` 和路由规则如何被限定在网络命名空间范围内。

这里其他相关的数据结构是 `net_device`（内核表示网卡/设备的方式）和 `sock`（套接字数据结构的表示形式）。这两个结构允许将设备限定在网络命名空间内，同时也允许将套接字限定在该命名空间内。这两个结构每次只能属于一个命名空间。我们可以通过 `iproute2` 工具将设备移动到另一个命名空间。

以下是一些用于处理网络命名空间的用户空间命令：

*   `ip netns add testns`：添加一个网络命名空间
*   `ip netns del testns`：删除指定的命名空间
*   `ip netns exec testns sh`：在 `testns` 命名空间内执行一个 shell

## 向命名空间添加设备

要向命名空间添加设备，首先创建一个 `veth` 对设备（该设备可用于连接两个命名空间）：

```
ip link add veth0 type veth peer name veth1
```

然后将 `veth` 对的一端添加到网络命名空间 `testns`：

```
ip link set veth1 netns testns
```

另一端（`veth0`）位于主机命名空间中，因此任何发送到 `veth0` 的流量最终都会到达 `testns` 命名空间中的 `veth1`。

假设我们在 `testns` 命名空间中运行一个 HTTP 服务器，这意味着监听套接字被限定在 `testns` 命名空间范围内，正如之前在 `sock` 数据结构中解释的那样。因此，一个要传递到 `testns` 命名空间内应用程序 IP 和端口的 TCP 数据包将被传递到该命名空间内限定的套接字。

这即是内核如何虚拟化操作系统以及各种子系统（如网络、IPC、挂载等）的方式。



## 总结

在本章中，你学习了 Linux 命名空间以及它们如何实现基于用户空间的应用程序间的隔离。我们还探讨了内核中不同的数据结构是如何被用来实现不同命名空间的。接下来，我们将研究 Linux 内核如何为不同的基于用户空间的进程提供资源限制，以防止某个进程独占操作系统的资源。

