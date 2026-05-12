# puppet agent --test
info: Caching catalog for target1
info: Applying configuration version '1294374100'
notice: Finished catalog run in 0.02 seconds
```

看起来在 `target1` 上运行的 Puppet agent 实际上并没有管理任何资源。确实如此；`nagios::target` 类中导出的资源实际上是被导出到存储配置数据库，而不是在节点上被管理。它们并未在节点 `target1` 上被收集，这就是为什么列表 6-20 的输出没有提到它们的原因。

我们期望 `monitor1` 节点上的 Puppet agent 能够收集由 `target1` 节点导出的资源。让我们在列表 6-21 中查看结果。

**列表 6-21**. Puppet agent 在 `monitor1` 上收集资源

```
