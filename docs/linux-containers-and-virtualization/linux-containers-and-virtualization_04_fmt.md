# 4. 控制组（Cgroups）

在第三章中，你学习了如何使用命名空间控制 Linux 进程的可见性，并了解了它们在内核中的实现方式。本章我们将探讨另一个重要方面——资源控制，它使我们能够对各种内核资源应用配额。

正如你在第三章所学，命名空间能够限制进程对资源的可见性，这是通过将进程放入不同的命名空间来实现的。第三章还介绍了内核中涉及的数据结构，帮助你理解命名空间在 Linux 内核中是如何实现的。

现在，我们面临一个问题：“仅限制可见性对于虚拟化来说是否足够，还是我们需要做更多？”假设我们将 `tenant1` 的进程放在一个命名空间中，而将 `tenant2` 的进程放在另一个独立的命名空间中。尽管这些进程无法访问彼此的资源（如挂载点、进程树等），因为这些资源都限定在各自的命名空间内，但仅通过这种限定并无法实现真正的隔离。

举个例子，是什么阻止了 `tenant1` 启动一个可能通过无限循环来独占 CPU 的进程？有缺陷的代码可能会持续泄漏内存（例如，它可能占用操作系统页面缓存的一大块）。一个行为不当的进程可能会通过分叉（forking）创建大量进程，从而发起分叉炸弹（fork bomb），导致内核崩溃。

这意味着我们需要一种方法来对命名空间内的进程引入资源控制。这可以通过一种称为*控制组*的机制来实现，通常简称为*cgroups*。Cgroups 基于 cgroup 控制器的概念工作，并通过 Linux 内核中一个名为 `cgroupfs` 的文件系统来表示。

当前使用的 cgroup 版本是 cgroup v2。在本章中，我们将探讨 cgroups 工作原理的一些细节，以及内核代码中存在的一些 cgroup 控制器。我们还将研究 cgroups 在 Linux 内核中是如何实现的。但在此之前，让我们先简单了解一下 cgroups 到底是什么。

首先，要使用 cgroup，我们需要在某个挂载点上挂载 `cgroup` 文件系统，操作如下：

```
mount -t cgroup2 none $MOUNT_POINT
```

cgroup v1 和 v2 版本的区别在于：在 v1 中挂载时，我们可以指定挂载选项以启用特定控制器；而在 cgroup v2 中，则不能传递此类挂载选项。

## 创建一个示例 Cgroup

让我们创建一个名为 `mygrp` 的示例 cgroup。要创建 cgroup，我们首先需要创建一个用于存放 cgroup 工件的文件夹，操作如下：

```
mkdir mygrp
```

现在，我们可以使用以下命令创建一个 cgroup：

**注意：** `cgroup2` 从内核版本 `4.12.0-rc5` 开始支持。我使用的是 Ubuntu `20.04.6` LTS，其内核版本为 `5.15.0`。

```
mount -t cgroup2 none mygrp
```

我们创建了一个名为 `mygrp` 的目录，然后将 cgroup v2 文件系统挂载到该目录上。当我们进入 `mygrp` 目录时，可以看到多个文件：

- `cgroup.controllers`：此文件包含所支持的控制器。所有未在 cgroup v1 上挂载的控制器都会显示在这里。目前在我的系统上，`systemd` 挂载了一个 cgroup v1。以下显示所有控制器都已存在。

- 只有从 v1 中卸载控制器后，v2 才会显示这些控制器。有时我们可能需要添加内核引导参数 `systemd.unified_cgroup_hierarchy=1` 并重新引导内核，才能使这些更改生效。在我的机器上应用更改后，我看到了以下控制器。

- `cgroup.procs`：此文件包含根 cgroup 中的进程。当 cgroup 刚创建时，其中没有 PID。通过向此文件写入 PID，这些进程就成为该 cgroup 的一部分。

- `cgroup.subtree_control`：该文件保存了为直接子组启用的控制器。启用或禁用父级直接子组中的控制器只能通过向父级的 `cgroup.subtree_control` 文件写入来完成。例如，启用内存控制器的方法如下：

```
echo "+memory" > mygrp/cgroup.subtree_control
```

禁用它则使用：

```
echo "-memory" > mygrp/cgroup.subtree_control
```

- `cgroup.events`：这是 cgroup 核心接口文件。此接口文件是除根子组以外的子组所特有的。`cgroup.events` 文件反映了附加到该子组的进程数量，它包含一个项目——`populated: value`。当没有进程附加到该子组或其后代时，值为 `0`；当有一个或多个进程附加到该子组或其后代时，值为 `1`。

除了这些文件之外，还会创建特定于控制器的接口文件。例如，对于内存控制器，会创建一个 `memory.events` 文件，可用于监控像内存耗尽（OOM）这样的事件。类似地，PID 控制器具有像 `pids.max` 这样的文件，用于避免分叉炸弹等情况。

在我的示例中，我在 `mygrp` 下创建了一个子 cgroup。在 `child` 目录下可以看到以下文件。

我们可以看到控制器特定的文件，如 `memory.max`。名为 `memory.events` 的接口文件列出了不同的事件，例如 `oom`，这些事件可以被启用和禁用。

下一节将解释 cgroups 在内核中是如何实现的，以及它们如何实现资源控制。

## Cgroup 类型

根据我们想要控制的资源不同，cgroup 存在不同的类型。我们将介绍的两种 cgroup 类型如下：

- **CPU**：为用户空间进程提供 CPU 限制

- **块 I/O**：为用户空间进程提供块设备上的 I/O 限制

### CPU Cgroup

从内核的角度来看，我们来看一下 cgroup 是如何实现的。CPU cgroup 可以基于两种调度器实现：

- 完全公平调度器（CFS）

- 实时调度器（RT）

本章仅讨论完全公平调度器（CFS）。

CPU cgroup 提供了不同类型的 CPU 资源控制：

- `cpu.shares`：包含一个整数值，指定 cgroup 中任务可获得的 CPU 时间的相对份额。例如，在两个 cgroup 中，如果它们的 `cpu.shares` 都设置为 100，则任务将获得相等的 CPU 时间；但如果一个 cgroup 的 `cpu.shares` 设置为 200，则其任务获得的 CPU 时间是另一个 cgroup（`cpu.shares` 设置为 100）任务的两倍。`cpu.shares` 文件中指定的值必须为 2 或更高。

- `cpu.cfs_quota_us`：指定在一个周期（由 `cpu.cfs_period_us` 定义）内，cgroup 中所有任务可以运行的总时间（微秒，表示为 us）。一旦 cgroup 中的任务用完了配额指定的所有时间，它们将在该周期的剩余时间内被停止运行，直到下一个周期才能继续运行。

- `cpu.cfs_period_us`：指定从中划分出 cgroup 的 CPU 配额（`cpu.cfs_quota_us`）的周期，配额和周期参数按每个 CPU 进行操作。考虑以下示例：

  - 要允许 cgroup 在每秒内访问单个 CPU 0.2 秒，请将 `cpu.cfs_quota_us` 设置为 200000，`cpu.cfs_period_us` 设置为 1000000。

  - 要允许进程利用单个 CPU 的 100% 资源，请将 `cpu.cfs_quota_us` 设置为 1000000，`cpu.cfs_period_us` 设置为 1000000。

  - 要允许进程利用两个 CPU 的 100% 资源，请将 `cpu.cfs_quota_us` 设置为 2000000，`cpu.cfs_period_us` 设置为 1000000。

要理解这两种控制机制，我们可以深入研究 Linux CFS 任务调度器的各个方面。该调度器的目标是公平地分配 CPU 资源给系统中运行的所有任务。

我们可以将这些任务分为两种类型：

- **CPU 密集型任务**：例如加密、机器学习、查询处理等任务。

- **I/O 密集型任务**：使用磁盘或网络 I/O 的任务，例如数据库客户端。

调度器负责调度这两种类型的任务。CFS 使用 `vruntime` 的概念。`vruntime` 是 `sched_entity` 结构体的一个成员，而 `sched_entity` 又是 `task_struct` 结构体（在 Linux 中，每个进程由一个 `task_struct` 结构体表示）的一个成员：

```
struct task_struct {
    int prio, static_prio, normal_prio;
    unsigned int rt_priority;
    struct list_head run_list;
    const struct sched_class *sched_class;
    struct sched_entity se;
    unsigned int policy;
    cpumask_t cpus_allowed;
    unsigned int time_slice;
};
```

```c
struct sched_entity {
    /* For load-balancing: */
    struct load_weight        load;
    struct rb_node            run_node;
    struct list_head          group_node;
    unsigned int              on_rq;
    u64                       exec_start;
    u64                       sum_exec_runtime;
    u64                       vruntime;
    u64                       prev_sum_exec_runtime;
    u64                       nr_migrations;
    struct sched_statistics   statistics;
    #ifdef CONFIG_FAIR_GROUP_SCHED
    int                   depth;
    struct sched_entity      *parent;
    /* rq on which this entity is (to be) queued: */
    struct cfs_rq            *cfs_rq;
    /* rq "owned" by this entity/group: */
    struct cfs_rq            *my_q;
    /* cached value of my_q->h_nr_running */
    unsigned long            runnable_weight;
}
```

`task_struct` 结构体包含一个指向 `sched_entity` 的引用，而 `sched_entity` 则持有对 `vruntime` 的引用。

`vruntime` 通过以下步骤计算：

1. 计算进程在 CPU 上花费的时间。
2. 根据可运行进程的数量对计算出的运行时间进行加权。

内核使用 `update_curr` 函数，该函数定义在文件 [`https://elixir.bootlin.com/linux/latest/source/kernel/sched/fair.c`](https://elixir.bootlin.com/linux/latest/source/kernel/sched/fair.c) 中。

```c
/*
 * Update the current task's runtime statistics.
 */
static void update_curr(struct cfs_rq *cfs_rq)
{
    struct sched_entity *curr = cfs_rq->curr;
    u64 now = rq_clock_task(rq_of(cfs_rq));
    u64 delta_exec;

    if (unlikely(!curr))
        return;

    delta_exec = now - curr->exec_start;
    if (unlikely((s64)delta_exec < 0))
        delta_exec = 0;

    curr->exec_start = now;

    schedstat_set(curr->statistics.exec_max,
                  max(delta_exec, curr->statistics.exec_max));

    curr->sum_exec_runtime += delta_exec;
    schedstat_add(cfs_rq->exec_clock, delta_exec);

    curr->vruntime += calc_delta_fair(delta_exec, curr);
    update_min_vruntime(cfs_rq);

    if (entity_is_task(curr)) {
        struct task_struct *curtask = task_of(curr);

        trace_sched_stat_runtime(curtask, delta_exec, curr->vruntime);
        cgroup_account_cputime(curtask, delta_exec);
        account_group_exec_runtime(curtask, delta_exec);
    }

    account_cfs_rq_runtime(cfs_rq, delta_exec);
}
```

该函数首先计算 `delta_exec`，即当前任务在 CPU 上花费的时间。然后，这个 `delta_exec` 作为参数传递给另一个名为 `calc_delta_fair` 的函数调用。该调用返回进程运行时相对于可运行进程数量的加权值。一旦计算出 `vruntime`，它就会被存储为 `sched_entity` 结构体的一部分。

此外，作为更新任务 `vruntime` 的一部分，`update_curr` 函数会调用 `update_min_vruntime`。该函数计算所有可运行进程中 `vruntime` 的最小值，并将其作为最左节点添加到红黑树中。然后，CFS 调度器可以查看红黑树，以调度具有最小 `vruntime` 的进程。

基本上，CFS 调度器会更频繁地调度 I/O 密集型任务，但在单次运行中会给予 CPU 密集型任务更多时间。这也可以通过前面讨论的 `vruntime` 概念来理解。由于 I/O 任务大部分时间都在等待网络/磁盘，它们的 `vruntime` 值往往小于 CPU 任务。这意味着 I/O 任务将更频繁地被调度。而 CPU 密集型任务一旦被调度执行，将获得更多时间。通过这种方式，CFS 试图实现任务的公平调度。

让我们暂停一下，思考一下这种调度方式可能导致的一个潜在问题。

假设你有两个进程，A 和 B，属于不同的用户。每个进程获得 50% 的 CPU 份额。假设拥有进程 A 的用户启动了另一个进程，称为 A1。现在 CFS 将给每个进程 33% 的份额。这实际上意味着进程 A 和 A1 的用户现在获得了 66% 的 CPU。一个典型的例子是像 PostgreSQL 这样的数据库，它会为每个连接创建一个进程。随着连接数的增长，进程数也会增长。如果采用公平调度，每个连接往往会抢占同一台机器上运行的其他非 PostgreSQL 进程的份额。

这个问题导致了组调度（group scheduling）的出现。为了理解这个概念，让我们看看另一个内核数据结构：

```
/* CFS-related fields in a runqueue */
struct cfs_rq {
    struct load_weight load;
    unsigned int nr_running;
    unsigned int h_nr_running;       /* SCHED_{NORMAL, BATCH, IDLE} */
    unsigned int idle_h_nr_running;  /* SCHED_IDLE */
    u64 exec_clock;
    u64 min_vruntime;
    #ifndef CONFIG_64BIT
    u64 min_vruntime_copy;
    #endif
    struct rb_root_cached tasks_timeline;
    /*
     * 'curr' points to currently running entity on this cfs_rq.
     * It is set to NULL otherwise (i.e. when none are currently running).
     */
    struct sched_entity *curr;
    struct sched_entity *next;
    struct sched_entity *last;
    struct sched_entity *skip;
};
```

此结构体的`nr_running`成员保存了可运行任务的数量。`curr`成员是一个指向当前正在运行的调度实体或任务的指针。

此外，`sched_entity`结构体现在已被表示为一个层次化的数据结构。

```c
struct sched_entity {
/* 用于负载均衡： */
struct load_weight     load;
struct rb_node         run_node;
struct list_head       group_node;
unsigned int           on_rq;
u64                    exec_start;
u64                    sum_exec_runtime;
u64                    vruntime;
u64                    prev_sum_exec_runtime;
u64                    nr_migrations;
struct sched_statistics     statistics;
#ifdef CONFIG_FAIR_GROUP_SCHED
Int                        depth;
struct sched_entity      *parent;
/* 此实体（将要）排队所在的运行队列： */
struct cfs_rq            *cfs_rq;
/* 此实体/组“拥有”的运行队列： */
struct cfs_rq            *my_q;
/* my_q->h_nr_running 的缓存值 */
unsigned long             runnable_weight;
#endif
#ifdef CONFIG_SMP
/*
* 各实体的负载平均值跟踪。
*
* 放入单独的缓存行以避免与上方频繁读取的值冲突。
*/
struct sched_avg avg;
#endif
};
```

这意味着现在可以有与进程（`task_struct`）无关的`sched_entities`结构体。相反，这些实体可以代表一组进程。每个`sched_entity`现在都维护自己的运行队列。一个进程可以被移入子调度实体，这意味着该进程将成为子调度实体所拥有的运行队列的一部分。这个运行队列可以代表该组中的进程。

调度器中的代码流程将执行以下操作：

- 调用`Pick_next_entity`方法来选取最佳调度候选。我们假设此时只有一个组在运行。这意味着与`sched_entity`进程关联的红黑树是空的。该方法现在尝试获取当前`sched_entity`的子`sched_entity`，并检查`cfs_rq`，该`cfs_rq`中包含了该组已入队的进程。之后进程被调度。

`vruntime`基于组内进程的权重。这使我们能够实现公平调度，并防止组内的进程影响其他组内进程的CPU使用率。

理解了进程可以分组之后，我们来看看如何对组应用带宽限制。另一个在`sched.h`中定义的数据结构`cfs_bandwidth`起到了作用：

```c
struct cfs_bandwidth {
#ifdef CONFIG_CFS_BANDWIDTH
raw_spinlock_t         lock;
ktime_t                period;
u64                quota;
u64                runtime;
s64                hierarchical_quota;
u8                 idle;
u8                 period_active;
u8                 distribute_running;
u8                 slack_started;
struct hrtimer         period_timer;
struct hrtimer         slack_timer;
struct list_head   throttled_cfs_rq;
/* 统计信息： */
Int                nr_periods;
Int                nr_throttled;
u64                throttled_time;
#endif
};
```

该结构体跟踪组的运行时配额。当在公平调度器实现文件的`account_cfs_rq_runtime`方法中进行检查时，会使用`cff_bandwith_used`函数返回一个布尔值。如果没有剩余运行时配额，则调用`throttle_cfs_rq`方法。它会将任务从`sched_entity`的运行队列中出队，并设置限速（throttle）标志。函数实现如下所示：

```c
static void throttle_cfs_rq(struct cfs_rq *cfs_rq)
{
    struct rq *rq = rq_of(cfs_rq);
    struct cfs_bandwidth *cfs_b = tg_cfs_bandwidth(cfs_rq->tg);
    struct sched_entity *se;
    long task_delta, idle_task_delta, dequeue = 1;
    bool empty;
    se = cfs_rq->tg->se[cpu_of(rq_of(cfs_rq))];
    /* 限速期间冻结层次结构可运行平均值 */
    rcu_read_lock();
    walk_tg_tree_from(cfs_rq->tg, tg_throttle_down, tg_nop, (void *)rq);
    rcu_read_unlock();
    task_delta = cfs_rq->h_nr_running;
    idle_task_delta = cfs_rq->idle_h_nr_running;
    for_each_sched_entity(se) {
        struct cfs_rq *qcfs_rq = cfs_rq_of(se);
        /* 被限速的实体或按需限速（throttle-on-deactivate） */
        if (!se->on_rq)
            break;
        if (dequeue) {
            dequeue_entity(qcfs_rq, se, DEQUEUE_SLEEP);
        } else {
            update_load_avg(qcfs_rq, se, 0);
            se_update_runnable(se);
        }
        qcfs_rq->h_nr_running -= task_delta;
        qcfs_rq->idle_h_nr_running -= idle_task_delta;
        if (qcfs_rq->load.weight)
            dequeue = 0;
    }
    if (!se)
        sub_nr_running(rq, task_delta);
    cfs_rq->throttled = 1;
    cfs_rq->throttled_clock = rq_clock(rq);
    raw_spin_lock(&cfs_b->lock);
    empty = list_empty(&cfs_b->throttled_cfs_rq);
    /*
     * 添加到列表的 _ 头部 _，这样已经开始运行的
     * distribute_cfs_runtime 函数将不会看到我们。如果 distribute_cfs_runtime
     * 没有运行，则添加到尾部，这样后面的运行队列就不会被饿死。
     */
    if (cfs_b->distribute_running)
        list_add_rcu(&cfs_rq->throttled_list, &cfs_b->throttled_cfs_rq);
    else
        list_add_tail_rcu(&cfs_rq->throttled_list, &cfs_b->throttled_cfs_rq);
    /*
     * 如果我们是第一个被限速的任务，请确保带宽定时器正在运行。
     */
    if (empty)
        start_cfs_bandwidth(cfs_b);
    raw_spin_unlock(&cfs_b->lock);
}
```

这解释了 CPU cgroups 如何允许任务/进程分组，并可以使用 CPU 份额机制在组内实施公平调度。这也解释了如何在组内实现配额和带宽限制。现在我们讨论另一种 cgroup 类型，它对块 I/O 实施资源限制。

### 块 I/O 控制组

块 I/O 控制组的目的有两个：

- **为各个控制组提供公平性**：使用一种名为完全公平队列的调度器

- **执行块 I/O 限流**：对每个控制组的块 I/O（包括字节数和 IOPS）强制执行配额

在深入探讨块 I/O 控制组如何实现之前，我们先绕个小弯，研究一下 Linux 块 I/O 的工作原理。图 4-1 是一个高层级框图，展示了块 I/O 请求如何从用户空间流向设备。

![img/500466_2_En_4_Fig1_HTML.jpg](img/500466_2_En_4_Fig1_HTML.jpg)

一个展示用户空间和内核中执行的操作的框图。用户空间包括进程 1 到 4。内核包括页面缓存、VFS、文件系统、块层、驱动程序和磁盘。

**图 4-1** 块 I/O 请求从用户空间流向设备

应用程序通过文件系统或内存映射文件发出读/写请求。无论哪种情况，请求都会到达页面缓存（用于缓存文件数据的内核缓冲区）。对于基于文件系统的调用，虚拟文件系统（VFS）处理系统调用，并调用底层已注册的文件系统。

下一层是块层，实际 I/O 请求在此处构建。块层中有三个重要的数据结构：

- `request_queue`：这是一种单队列架构，每个设备有一个请求队列。块层与 I/O 调度器协同工作，将请求加入此队列。设备驱动程序抽取请求队列并将请求提交给实际设备。

- `request`：`request` 结构表示要传递给 I/O 设备的单个 I/O 请求。`request` 由一组 `bio` 结构组成。

- `bio`：`bio` 结构是块 I/O 的基本容器。在内核中，`bio` 结构定义于 `<linux/bio.h>`，它表示正在处理（活跃）的块 I/O 操作，这些操作以段列表的形式存在。段是内存中连续的一块缓冲区。

从图表来看，`bio` 结构如图 4-2 所示。

![img/500466_2_En_4_Fig2_HTML.jpg](img/500466_2_En_4_Fig2_HTML.jpg)

一个流程图包含以下内容：`struct bio`、`bio_vec` 和 `page`。右下角的标签写着：参与块 I/O 操作的页面结构。

**图 4-2** `bio` 结构表示正在处理（活跃）的块 I/O 操作，这些操作以段列表的形式存在

`bio_vec` 表示一个特定的段，并有一个指针指向在特定偏移量处保存块数据的页面。

请求被提交到请求队列，并由设备驱动程序抽取。在 Linux 内核中实现块 I/O 控制组所涉及的重要数据结构如下所示：

```c
struct blkcg {
    struct cgroup_subsys_state css;
    spinlock_t lock;
    struct radix_tree_root blkg_tree;
    struct blkcg_gq __rcu *blkg_hint;
    struct hlist_head blkg_list;
    struct blkcg_policy_data *cpd[BLKCG_MAX_POLS];
#ifdef CONFIG_CGROUP_WRITEBACK
    struct list_head cgwb_list;
    refcount_t cgwb_refcnt;
#endif
    struct list_head all_blkcgs_node;
};
```

该结构表示块 I/O 控制组。每个块 I/O 控制组都映射到一个请求队列，如前所述：

```c
/* 一个块 I/O 控制组与一个请求队列之间的关联 */
struct blkcg_gq {
    /* 指向关联的 request_queue 的指针 */
    struct request_queue *q;
    struct list_head q_node;
    struct hlist_node blkcg_node;
    struct blkcg *blkcg;
    /*
     * 每个 blkg 会单独出现拥塞，其拥塞状态
     * 会传播到对应的 bdi_writeback_congested。
     */
    struct bdi_writeback_congested *wb_congested;
    /* 所有非根 blkcg_gq 保证能够访问父节点 */
    struct blkcg_gq *parent;
    /* 此 blkcg-q 对的请求分配列表 */
    struct request_list rl;
    /* 引用计数 */
    atomic_t refcnt;
    /* 此 blkg 是否在线？受 blkcg 和 q 锁两者保护 */
    bool online;
    struct blkg_rwstat stat_bytes;
    struct blkg_rwstat stat_ios;
    struct blkg_policy_data *pd[BLKCG_MAX_POLS];
    struct rcu_head rcu_head;
    atomic_t use_delay;
    atomic64_t delay_nsec;
    atomic64_t delay_start;
    u64 last_delay;
    int last_use;
};
```

每个请求队列都与一个块 I/O 控制组相关联。

### 理解公平性

此处的*公平性*指每个 cgroup 应公平地分担发往设备的 I/O。为实现此目标，必须配置 CFQ（完全公平排队）调度器。在没有 cgroup 的情况下，CFQ 调度器为每个进程分配一个队列，然后为每个队列分配一个时间片，从而实现公平性。

*服务树*是一个活动队列/进程的列表，调度器在其上运行。基本上，CFQ 调度器处理服务树上队列的请求。

引入`cgroup`后，就引入了*CFQ 组*的概念。现在，调度不再按进程进行，而是在组级别进行。这意味着每个`cgroup`有多个服务树，组队列在这些服务树上进行调度。然后还有一个全局服务树，CFQ 组在其上进行调度。

CFQ 组结构定义如下：

```c
struct cfq_group {
    /* 必须是第一个成员 */
    struct blkg_policy_data pd;
    /* 组服务树成员 */
    struct rb_node rb_node;
    /* 组服务树键 */
    u64 vdisktime;
    /*
     * 此 cfqg 下活跃 cfqg 的数量及其权重之和。
     * 这包括此 cfqg 的 leaf_weight 和所有子项的权重，
     * 但不包括更远后代的权重。
     *
     * 如果 cfqg 在服务树上，则其为活跃状态。一个活跃的 cfqg
     * 也会激活其父节点，并贡献给父节点的 children_weight。
     */
    int nr_active;
    unsigned int children_weight;
    /*
     * vfraction 是此 cfqg 中任务有权获得的 vdisktime 比例。
     * 它通过从该 cfqg 到根节点逐级累加比率来确定。
     *
     * 它采用固定点格式，基数为 CFQ_SERVICE_SHIFT，并且服务树上所有
     * vfraction 的总和约为 1。由于舍入误差以及 cfqg 进入和离开服务树
     * 引起的波动，总和可能略有偏差。
     */
    unsigned int vfraction;
    /*
     * 有两个权重 - (内部)权重是此 cfqg 相对于兄弟 cfqg 的权重。
     * leaf_weight 是此 cfqg 相对于子 cfqg 的权重。对于根 cfqg，
     * 为了向后兼容，两个权重保持同步。
     */
    unsigned int weight;
    unsigned int new_weight;
    unsigned int dev_weight;
    unsigned int leaf_weight;
    unsigned int new_leaf_weight;
    unsigned int dev_leaf_weight;
    /* 当前在此组中的 cfqq 数量 */
    int nr_cfqq;
    /*
     * 每组繁忙队列的平均值。用于工作负载切片计算。
     * 我们为每个优先级类别创建数组，但在运行时仅用于 RT 和 BE 类别，
     * IDLE 类别的槽位保持未使用状态。这主要是为了避免混淆和 gcc 警告。
     */
    unsigned int busy_queues_avg[CFQ_PRIO_NR];
    /*
     * 含有请求的 rr 队列列表。我们为 RT 和 BE 类别维护服务树。
     * 这些树根据工作负载类型细分为 SYNC、SYNC_NOIDLE 和 ASYNC 子类。
     * 对于 IDLE 类别，没有子分类，所有 CFQ 队列都位于单个服务树 service_tree_idle 上。
     * 计数器嵌入在 cfq_rb_root 结构中。
     */
    struct cfq_rb_root service_trees[2][3];
    struct cfq_rb_root service_tree_idle;
    u64 saved_wl_slice;
    enum wl_type_t saved_wl_type;
    enum wl_class_t saved_wl_class;
    /* 在分派列表或驱动程序内部的请求数 */
    int dispatched;
    struct cfq_ttime ttime;
    struct cfqg_stats stats;       /* 此 cfqg 的统计信息 */
    /* 每个优先级情况的异步队列 */
    struct cfq_queue *async_cfqq[2][IOPRIO_BE_NR];
    struct cfq_queue *async_idle_cfqq;
};
```

每个 CFQ 组都包含一个可在`cgroup`中配置的 "io weight" 值。CFQG 的`vdisktime`决定了其在 "cfqg 服务树" 上的位置，然后根据 "io weight" 进行计费。

### 理解限制

*限制*提供了一种对块 I/O 应用资源限制的方法。这使内核能够控制用户空间进程可以获取的最大块 I/O。内核通过块 I/O`cgroup`实现这一点。

通过一组不同的函数来对每个`cgroup`的块 I/O 进行限制。第一个函数是`blk_throttl_bio`，它在`blk-throttle.c`中定义（参见 [`https://elixir.bootlin.com/linux/latest/source/block/blk-throttle.c`](https://elixir.bootlin.com/linux/latest/source/block/blk-throttle.c)）：

```
bool blk_throtl_bio(struct request_queue *q, struct blkcg_gq *blkg, struct bio *bio)
{
    struct throtl_qnode *qn = NULL;
    struct throtl_grp *tg = blkg_to_tg(blkg ?: q->root_blkg);
    struct throtl_service_queue *sq;
    bool rw = bio_data_dir(bio);
    bool throttled = false;
    struct throtl_data *td = tg->td;
    WARN_ON_ONCE(!rcu_read_lock_held());
    /* 参见 throtl_charge_bio() */
    if (bio_flagged(bio, BIO_THROTTLED) || !tg->has_rules[rw])
        goto out;
    spin_lock_irq(q->queue_lock);
    throtl_update_latency_buckets(td);
    if (unlikely(blk_queue_bypass(q)))
        goto out_unlock;
    blk_throtl_assoc_bio(tg, bio);
    blk_throtl_update_idletime(tg);
    sq = &tg->service_queue;
again:
    while (true) {
        if (tg->last_low_overflow_time[rw] == 0)
            tg->last_low_overflow_time[rw] = jiffies;
        throtl_downgrade_check(tg);
        throtl_upgrade_check(tg);
        /* Throtl 是 FIFO 的 - 如果 bio 已经排队，我们应该将其入队 */
        if (sq->nr_queued[rw])
            break;
        /* 如果超出限制，则跳出循环以入队 */
        if (!tg_may_dispatch(tg, bio, NULL)) {
            tg->last_low_overflow_time[rw] = jiffies;
            if (throtl_can_upgrade(td, tg)) {
                throtl_upgrade_state(td);
                goto again;
            }
            break;
        }
        /* 在限制内，让我们计费并直接分派 */
        throtl_charge_bio(tg, bio);
        /*
         * 即使 bio 没有排队，我们也需要修剪切片，
         * 否则可能发生 bio 长时间未排队，而切片持续扩展的情况，
         * 导致修剪长时间不被调用。现在如果限制突然降低，
         * 我们将以新的低速率考虑到目前为止分派的所有 IO，
         * 新排队的 IO 会获得非常长的分派时间。
         *
         * 因此，即使 bio 没有排队，也要继续修剪切片。
         */
        throtl_trim_slice(tg, rw);
        /*
         * @bio 未受限制地通过了这一层。向上爬升。
         * 如果我们已经在顶层，它可以被直接执行。
         */
        qn = &tg->qnode_on_parent[rw];
        sq = sq->parent_sq;
        tg = sq_to_tg(sq);
        if (!tg)
            goto out_unlock;
    }
    /* 超出限制，入队到 @tg */
    throtl_log(sq, "[%c] bio. bdisp=%llu sz=%u bps=%llu iodisp=%u iops=%u queued=%d/%d",
            rw == READ ? 'R' : 'W',
            tg->bytes_disp[rw], bio->bi_iter.bi_size,
            tg_bps_limit(tg, rw),
            tg->io_disp[rw], tg_iops_limit(tg, rw),
            sq->nr_queued[READ], sq->nr_queued[WRITE]);
    tg->last_low_overflow_time[rw] = jiffies;
    td->nr_queued[rw]++;
    throtl_add_bio_tg(bio, qn, tg);
    throttled = true;
    /*
     * 更新 @tg 的分派时间，如果 @bio 之前 @tg 是空的，则强制调度分派。
     * 强制调度不太可能造成不当延迟，因为如果 @tg 的分派时间不在未来，
     * @bio 很可能会被直接分派。
     */
    if (tg->flags & THROTL_TG_WAS_EMPTY) {
        tg_update_disptime(tg);
        throtl_schedule_next_dispatch(tg->service_queue.parent_sq, true);
    }
out_unlock:
    spin_unlock_irq(q->queue_lock);
out:
    bio_set_flag(bio, BIO_THROTTLED);
#ifdef CONFIG_BLK_DEV_THROTTLING_LOW
    if (throttled || !td->track_bio_latency)
        bio->bi_issue.value |= BIO_ISSUE_THROTL_SKIP_LATENCY;
#endif
    return throttled;
}
```

以下代码片段检查 `bio` 是否可以被分派以推送到设备驱动程序：

```
if (!tg_may_dispatch(tg, bio, NULL)) {
    tg->last_low_overflow_time[rw] = jiffies;
    if (throtl_can_upgrade(td, tg)) {
        throtl_upgrade_state(td);
        goto again;
    }
    break;
}
```

`tg_may_dispatch` 的定义如下所示：

`static bool tg_may_dispatch(struct throtl_grp *tg, struct bio *bio, unsigned long *wait)`

`bool rw = bio_data_dir(bio);`

`unsigned long bps_wait = 0, iops_wait = 0, max_wait = 0;`

```
/*
* 当前，组的整个状态机依赖于组 bio 列表中第一个排队的 bio。
* 因此，如果组 bio 列表中已有其他 bio 排队，则不应使用不同的 bio 调用此函数。
*/
`BUG_ON(tg->service_queue.nr_queued[rw] && bio != throtl_peek_queued(&tg->service_queue.queued[rw]));`
/* 如果 `tg->bps` = -1，则带宽无限制 */
if (`tg_bps_limit(tg, rw)` == `U64_MAX` && `tg_iops_limit(tg, rw)` == `UINT_MAX`) {
    if (wait)
        *wait = 0;
    return true;
}
/*
* 如果上一个时间片已过期，则启动一个新的时间片；否则，续订/延长现有时间片，
* 以确保它从现在起至少持续 `throtl_slice` 时间间隔。
* 新时间片仅针对空的节流组启动。如果有排队的 bio，
* 则意味着应存在一个活跃的时间片，并且应将其延长。
*/
if (`throtl_slice_used(tg, rw)` && !(`tg->service_queue.nr_queued[rw]`))
    `throtl_start_new_slice(tg, rw)`;
else {
    if (`time_before(tg->slice_end[rw]`, `jiffies + tg->td->throtl_slice`))
        `throtl_extend_slice(tg, rw, jiffies + tg->td->throtl_slice)`;
}
if (`tg_with_in_bps_limit(tg, bio, &bps_wait)` && `tg_with_in_iops_limit(tg, bio, &iops_wait)`) {
    if (wait)
        *wait = 0;
    return true;
}
max_wait = `max(bps_wait, iops_wait)`;
if (wait)
    *wait = max_wait;
if (`time_before(tg->slice_end[rw]`, `jiffies + max_wait`))
    `throtl_extend_slice(tg, rw, jiffies + max_wait)`;
return false;
```

该代码片段：

```
if (tg_with_in_bps_limit(tg, bio, &bps_wait) &&
    tg_with_in_iops_limit(tg, bio, &iops_wait)) {
    if (wait)
        *wait = 0;
    return true;
}
```

这决定了该 `bio` 是否在该 cgroup 的限制之内。显而易见，它同时检查了该 cgroup 的每秒字节数限制和每秒 I/O 数限制。

如果未超出限制，则该 `bio` 首先被计入该 cgroup：

```
/* 在限制之内，让我们计费并直接分派 */
throtl_charge_bio(tg, bio);
static void throtl_charge_bio(struct throtl_grp *tg, struct bio *bio) {
    bool rw = bio_data_dir(bio);
    unsigned int bio_size = throtl_bio_data_size(bio);
    /* 将 bio 计入该组 */
    tg->bytes_disp[rw] += bio_size;
    tg->io_disp[rw]++;
    tg->last_bytes_disp[rw] += bio_size;
    tg->last_io_disp[rw]++;
    /*
    * BIO_THROTTLED 用于防止同一个 bio 被多次节流，
    * 因为一个被节流的 bio 在最终被发出时，会再次经过 blk-throtl。
    * 当一个 bio 被计入一个 tg 时，设置此标志。
    */
    if (!bio_flagged(bio, BIO_THROTTLED))
        bio_set_flag(bio, BIO_THROTTLED);
}
```

此函数将 `bio`（`bytes` 和 `iops`）计入 `throttle` 组。然后它将 `bio` 传递给父级，如下面的代码所示：

```
/*
* @bio 已穿过此层且未被节流。
* 向上攀升。如果我们已经在顶层，
* 可以直接执行它。
*/
qn = &tg->qnode_on_parent[rw];
sq = sq->parent_sq;
tg = sq_to_tg(sq);
```

如果超出了限制，代码将采取不同的流程。将调用以下代码片段：

```
throtl_add_bio_tg(bio, qn, tg);
throttled = true;
```

让我们更详细地看看 `throtl_add_bio_tg` 函数：

```
/**
* throtl_add_bio_tg - 将 bio 添加到指定的 throtl_grp
* @bio: 要添加的 bio
* @qn: 要使用的 qnode
* @tg: 目标 throtl_grp
*
使用 @qn 将 @bio 添加到 @tg 的 service_queue。如果未指定 @qn，
则使用 tg->qnode_on_self[]。
*/
static void throtl_add_bio_tg(struct bio *bio, struct throtl_qnode *qn,
                               struct throtl_grp *tg)
{
    struct throtl_service_queue *sq = &tg->service_queue;
    bool rw = bio_data_dir(bio);
    if (!qn)
        qn = &tg->qnode_on_self[rw];
    /*
    * 如果 @tg 当前在相同方向上没有任何排队的 bios，
    * 则排队 @bio 可能会改变 @tg 何时应被分派。
    * 标记 @tg 为空。这将在下一次 tg_update_disptime() 时自动清除。
    */
    if (!sq->nr_queued[rw])
        tg->flags |= THROTL_TG_WAS_EMPTY;
    throtl_qnode_add_bio(bio, qn, &sq->queued[rw]);
    sq->nr_queued[rw]++;
    throtl_enqueue_tg(tg);
}
```

此函数将 `bio` 添加到 `throttle` 服务队列。该队列充当一种用于节流 `bio` 请求的机制。该服务请求随后被排空：

```
/**
* blk_throtl_drain - 排空被节流的 bios
* @q: 要为其排空被节流的 bios 的 request_queue
*
通过 ->make_request_fn() 分派 @q 上所有当前被节流的 bios。
*/
void blk_throtl_drain(struct request_queue *q)
__releases(q->queue_lock) __acquires(q->queue_lock)
{
    struct throtl_data *td = q->td;
    struct blkcg_gq *blkg;
    struct cgroup_subsys_state *pos_css;
    struct bio *bio;
    int rw;
    queue_lockdep_assert_held(q);
    rcu_read_lock();
    /*
    * 在 blkg 树上进行后序遍历的同时排空每个 tg，
    * 以便所有 bios 都传播到 td->service_queue。
    * 直接遍历 service_queue 树会更好，但 blkg 遍历更容易。
    */
    blkg_for_each_descendant_post(blkg, pos_css, td->queue->root_blkg)
        tg_drain_bios(&blkg_to_tg(blkg)->service_queue);
    /* 最后，将 bios 从顶级 tg 转移到 td */
    tg_drain_bios(&td->service_queue);
    rcu_read_unlock();
    spin_unlock_irq(q->queue_lock);
    /* 所有 bios 现在都应在 td->service_queue 中，发出它们 */
    for (rw = READ; rw < REQ_OP_LAST; rw++)
        while ((bio = bio_list_pop(&td->service_queue.queued[rw], NULL)))
            generic_make_request(bio);
    spin_lock_irq(q->queue_lock);
}
```

## 总结

本章我们探讨了如何使用 Linux 内核中名为 cgroups 的机制来约束租户的资源。我们介绍了 Linux 内核中支持 cgroups 的各种数据结构。我们还检查了一些代码示例，展示了如何从用户空间应用程序启用 cgroups。