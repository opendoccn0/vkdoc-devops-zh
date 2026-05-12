# 监控指标

*   `bytesReceived`
*   `bytesSent`
*   `requestCount`
*   `errorCount`
*   `loadTime`
*   `processingTime`
*   `maxTime`
*   `cacheSize`
*   `HeapMemoryUsage`
*   `currentThreadsBusy`
*   `currentThreadCount`
*   `threadBacklog`
*   `maxThreads`
*   `threadPriority`
*   `CollectionTime`
*   `CollectionCount`
*   `OpenFileDescriptorCount`
*   `CommittedVirtualMemorySize`
*   `TotalSwapSpaceSize`
*   `FreeSwapSpaceSize`
*   `ProcessCpuTime`
*   `SystemLoadAverage`
*   `CurrentThreadCpuTime`

2.  在对这些应用指标监控一段时间后，我收集了在不同场景和负载量下关于应用性能的充分信息。现在，我可以带着这份监控档案将应用投入生产环境。

3.  在带着详细的监控档案将应用投入生产环境后，我判定只需要以下指标，因为其他指标并未提供关于应用性能的任何有用信息：

*   `requestCount`
*   `errorCount`
*   `loadTime`
*   `HeapMemoryUsage`
*   `currentThreadsBusy`
*   `currentThreadCount`
*   `CommittedVirtualMemorySize`
*   `TotalSwapSpaceSize`
*   `FreeSwapSpaceSize`
*   `ProcessCpuTime`
*   `SystemLoadAverage`

![image](img/sq.jpg) **注意** 在测试期间对你的应用进行详细的监控后，哪些指标需要监控就会变得一目了然。任何特定组织决定监控哪些指标，都将基于不同的测试场景，并最终取决于哪些信息能为应用的性能提供有价值的洞察，以及能在故障期间为问题排查提供帮助。在此生产测试完成之前，DevOps 组织很难说明哪些是应监控的相关指标，除非它已有关于特定应用或应用类型的性能和运行方式的数据。

