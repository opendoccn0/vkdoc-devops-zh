# 终止的 Pod 会发生什么？

Pod 垃圾收集器（PodGC）是主节点中的一个控制器，当终止的 Pod 数量超过配置的阈值时，它会清理这些终止的 Pod。

`terminated-pod-gc-threshold` 字段指定了在 GC 进程开始清理之前，工作节点上可以存在的终止 Pod 的最大数量。将该值指定为 0 可以禁用针对终止 Pod 的垃圾回收。

