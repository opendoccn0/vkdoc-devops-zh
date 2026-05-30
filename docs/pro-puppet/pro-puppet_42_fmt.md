# puppet resource service httpd ensure=running enable=true hasstatus=true

```puppet
service { 'httpd':
    ensure => 'running',
    enable => 'true'
}
```

针对 Apache Puppet 主服务器虚拟主机运行 Puppet 代理（清单 4-10）将允许你测试该系统：

**清单 4-10**。运行 Puppet

```bash
root@pro-puppet4:∼# puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for pro-puppet4
Info: Applying configuration version '1373245539'
Notice: /Stage[main]//Node[pro-puppet]/Package[emacs]/ensure: ensure changed 'purged' to 'latest'
Notice: Finished catalog run in 79.57 seconds
```

Puppet 代理不会提供任何迹象表明 Puppet 主服务器服务已从 Webrick 切换到 Apache。判断一切是否正常工作的最佳方法是查看 Apache 访问日志（参见清单 4-11）。Puppet 主服务器虚拟主机将使用综合访问日志来记录来自 Puppet 代理的传入请求。

**清单 4-11**。Apache 访问日志中的 Puppet 请求

```bash
[root@pro-puppet-master-centos-II ∼]# tail -f /var/log/httpd/access_log
10.0.3.124 - - [07/Jul/2013:21:58:16 -0400] "GET /production/node/pro-puppet4? HTTP/1.1" 200 3689 "-" "Ruby"
10.0.3.124 - - [07/Jul/2013:21:58:18 -0400] "GET /production/file_metadatas/plugins?
links=manage&recurse=true&&ignore=---+%0A++-+%22.svn%22%0A++-+CVS%0A++-+%22.git%22&checksum_type=md5
HTTP/1.1" 200 283 "-" "Ruby"
10.0.3.124 - - [07/Jul/2013:21:58:19 -0400] "POST /production/catalog/pro-puppet4 HTTP/1.1" 200
1239 "-" "Ruby"
10.0.3.124 - - [07/Jul/2013:21:58:20 -0400] "PUT /production/report/pro-puppet4
HTTP/1.1" 200 14 "-" "Ruby"
```

在 `access_log` 文件中，我们可以看到 Puppet 代理使用 URI `/production/node/pro-puppet4` 发出 HTTP GET 请求。我们还可以看到 Puppet 代理在请求 URI 中发送了关于自身的事实列表。Puppet 主服务器将模块和清单编译成配置目录，并通过 HTTP 提供此目录。状态码 200 表示此操作成功。在目录运行之后，Puppet 代理使用 PUT 请求向 URI `/production/catalog/pro-puppet4` 提交一份报告。你可以在第 10 章中找到关于 Puppet 报告及报告功能的更多信息。

除了 Apache 的 `access_log` 之外，Puppet 主服务器进程本身也会继续将自身信息记录到系统日志中。在基于 Enterprise Linux 的系统中，这些信息位于 `/var/log/messages`；在 Ubuntu/Debian 系统中，则位于 `/var/log/daemon`。

就是这样！你已经为 Puppet 主服务器添加了 Apache 和 Passenger 前端，这将使你能够扩展到管理数量更多的节点。

## 负载均衡多个 Puppet 主服务器

你已经用 Apache Web 服务器替换了 Webrick HTTP 服务器。然而，有时单台机器的容量可能无法满足需求。在这种情况下，你可以水平扩展而非垂直扩展 Puppet 主服务器。水平扩展利用集群中多台 Puppet 主服务器的资源，以获得比任何单个系统所能提供的更大的容量。这种配置可以适应拥有数万个受管理节点的环境。

有许多选项和策略可用于提供前端请求处理程序。我们将使用 HTTP 负载均衡将客户端请求引导至可用的后端服务。每个 Puppet 主服务器工作节点都独立配置，使用绑定到回环接口 `127.0.0.1` 不同端口的不同 Apache 虚拟主机配置。这样，可以在同一操作系统实例上配置和测试多个 Puppet 主服务器工作节点，并且可以轻松地重新分配到多个主机；你只需更改负载均衡器和工作节点配置文件中的监听 IP 地址和端口号即可。

### 负载均衡

有关负载均衡和可扩展 Web 架构的通用问题介绍，我们推荐维基百科上题为“负载均衡（计算）”的文章，网址为 `http://en.wikipedia.org/wiki/Load_balancing_(computing)`。其中，水平和垂直扩展的概念是需要重点考虑的。Puppet 主服务器在水平和垂直方向上都能很好地扩展，无论是通过增加更多并行工作的系统，还是通过增加内存和处理器资源。

### HTTP 负载均衡

扩展基于 HTTP 的 Web 服务以服务数万个客户端的问题已经存在相当长的时间。许多商业产品，如 Citrix NetScaler、Cisco IOS 和 F5 BIG-IP，提供了多种技术解决方案。也存在许多开源软件项目，包括 Apache 本身、HAProxy、Nginx 和 Pound。

我们将在之前创建的单一 Puppet Master 配置基础上进行扩展，然后将工作负载拆分到两台 Puppet Master 系统上。我们将使用 Apache Web 服务器处理传入的 Puppet Agent 请求，并将它们路由到可用的后端 Puppet Master。如果需要额外的容量，我们可以添加更多的 Puppet Master 进程。此配置还具有高可用性优势。如果某个 Puppet Master 系统出现故障或需要停服，前端的负载均衡器将停止向该 Master 进程路由 Puppet Agent 请求。

我们将配置两个 Puppet Master Apache 虚拟主机，这与我们在上一节中创建的虚拟主机非常相似。但有一个重要的区别：我们将为 Apache 虚拟主机禁用 SSL。相反，我们将配置一个新的前端 Apache 虚拟主机，用于授权传入的 Puppet Agent 请求并处理流量的 SSL 加密和解密。这个前端负载均衡器将终止 SSL 连接，对 Puppet Agent 请求进行身份验证（或不验证），然后将此身份验证信息传递给后端的 Puppet Master Worker 进行授权。

您将了解 Apache 如何通过使用客户端请求头来传递身份验证信息，以及后端虚拟主机如何根据这些客户端请求头的值来为 Puppet Master 设置环境变量。

![image](img/sq.jpg) **注意** 请务必记住，本节讨论的负载均衡配置会在负载均衡器处进行授权并终止 SSL 连接。前端负载均衡器与后端 Puppet Master 系统之间的所有流量都是未加密的。直接对 Worker 虚拟主机的请求很容易被伪造，因此只应允许来自负载均衡器的请求。如果此配置不适合您的环境，请考虑使用 TCP 负载均衡器以保留 SSL 加密并将其传递给后端的 Puppet Master 虚拟主机。本章末尾将介绍 TCP 负载均衡器的用法。

## Puppet Master Worker 配置

当 Puppet Master 在负载均衡器后面运行时，多个 Puppet Master 进程将运行在负载均衡器后面的不同主机上。负载均衡器将监听 Puppet 端口 `8140`。传入的请求将被分派到可用的后端 Worker 进程，如图 Figure 4-1 所示。本章提供的示例配置将 Puppet CA 和 Worker 都配置在同一台主机上，并使用绑定到环回接口的唯一 TCP 端口。

![9781430260400_Fig04-01.jpg](img/9781430260400_Fig04-01.jpg)

Figure 4-1。Puppet Master Workers

要开始我们的负载均衡配置，您需要将上一节中配置的现有 Puppet Master 虚拟主机配置复制为两个额外的虚拟主机配置。这两个虚拟主机都将禁用 SSL。然后，您需要创建第三个虚拟主机，该虚拟主机在标准的 Puppet Master 端口 `8140` 上监听并启用 SSL。这个虚拟主机将把请求转发给任何可用的后端虚拟主机。这实际上不会带来任何性能提升，但它将使我们能够分离构建功能性的 Puppet HTTP 代理与构建多节点 Puppet 配置的关注点。

![image](img/sq.jpg) **注意** 不建议在同一台服务器上运行两个 Puppet Master 虚拟主机。此举旨在模拟在负载均衡器后面运行两台运行 Puppet 的服务器。在本章稍后的部分，我们将构建该配置；这只是一个分步构建系统的中间步骤。

首先，如果您按照前面的示例操作，请将现有的 Puppet Master 配置文件 `/etc/httpd/conf.d/passenger.conf` 移走，以免干扰我们的新设置：

```
[root@pupept-master-1 ∼]#mv /etc/httpd/conf.d/passenger.conf /etc/httpd/conf.d/passenger_moved_aside
```

然后，从一个干净的起点开始，我们将在 `/etc/httpd/conf.d` 目录下创建以下四个文件，以使 Apache 负载均衡设置正常工作：

*   `passenger.conf`：包含 Passenger 配置。
*   `puppetmaster_proxy.conf`：将终止 SSL，重写一些请求头，并将请求代理/负载均衡到 Worker。
*   `puppetmaster_worker_1.conf`：将包含一个虚拟主机，并指向一个 Rack 目录，用于提供 Puppet 请求。
*   `puppetmaster_worker_2.conf`：也将包含一个虚拟主机，但指向一个不同的 Rack 配置目录；此 Worker 同样用于提供 Puppet 请求。

首先，创建文件 `/etc/httpd/conf.d/passenger.conf`，用于存储 Passenger 配置。如 Listing 4-12 所示，此文件直接复制了旧配置文件顶部的部分内容。

### Listing 4-12。新的 `passenger.conf` 文件的内容

```
[root@pupept-master-1 ∼]#cat /etc/httpd/conf.d/passenger.conf

LoadModule passenger_module /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10/buildout/apache2/mod_passenger.so

PassengerRoot /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10

PassengerRuby /usr/bin/ruby
```