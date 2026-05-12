# puppet agent --test
info: Caching catalog for mail.example.com
info: Applying configuration version '1293584061'
notice: /Stage[main]//Node[default]/Sshkey[ web.example.com_rsa ]/ensure: created
notice: /Stage[main]//Node[default]/Sshkey[ web.example.com_dsa ]/ensure: created
info: FileBucket adding /etc/ssh/ssh_known_hosts as {md5}815e87b6880446e4eb20a8d0e7298658
notice: /Stage[main]//Node[default]/Notify[hello]/message: defined 'message' as 'Hello World!'
notice: Finished catalog run in 0.04 seconds
```

正如预期，Web 主机导出的两个 SSH 公钥资源被成功收集到邮件主机上。通过导出和收集两个`sshkey`资源，您可以依赖所有`Example.com`主机自动识别其他所有主机的身份，即使新主机加入网络也是如此。只要 Puppet 频繁运行，每个系统都将拥有一个包含网络中所有其他系统公钥的`known_hosts`文件。

在下一个示例中，您将看到此功能如何允许自动将工作节点添加到负载均衡器池。

## 导出负载均衡器工作节点资源

在前面的示例中，您导出了 SSH 公钥资源并将其存储在配置数据库中，以便网络中的每台主机都能收集到其他所有主机的公钥标识。沿着同样的思路，但在更小的范围内，您也可以将资源导出到网络中的单个节点，例如负载均衡器。

在此示例中，HTTP 工作节点将导出仅由负载均衡器收集的配置资源。这种组合消除了每次向网络中添加新工作节点时手动重新配置负载均衡器的需要。

每个负载均衡器工作节点将导出一个表示负载均衡器配置的定义资源类型。现在让我们看看如何配置`Example.com`系统。本例中使用的负载均衡器软件是 Apache。作为`Example.com`操作员，您使用放入`/etc/httpd/conf.d.members/`目录的文件片段来建模 HTTP 工作节点的配置。首先，让我们看一下清单 6-13 中显示的定义资源类型。

**清单 6-13**. 负载均衡器工作节点定义资源类型

```
define balancermember($url) {
  file { '/etc/httpd/conf.d.members/worker_${name}.conf':
    ensure  => file,
    owner   => 'root',
    group   => 'root',
    mode    => '0644',
    content => "BalancerMember $url \n",
  }
}
```

此配置文件片段包含一行内容，即负载均衡器池中某个成员的 URL。Puppet 推荐使用定义资源类型，因为当定义类型本身被导出时，该类型中声明的所有资源都将被导出。

负载均衡器的配置类似于第 4 章讨论扩展 Puppet 时介绍的 Apache 配置。如果不使用导出资源，您可能会静态定义负载均衡器配置，如清单 6-14 所示。

**清单 6-14**. 负载均衡器前端配置

```
<Proxy balancer://puppetmaster>
  BalancerMember http://puppetmaster1.example.com:18140
  BalancerMember http://puppetmaster2.example.com:18140
  BalancerMember http://puppetmaster3.example.com:18140
</Proxy>
```

在此示例中，已经静态定义了三个 Puppet 主节点工作节点。要增加容量，您需要在此 Apache 配置块中添加第四行。导出资源允许您省去这个手动步骤，并在新工作节点上线并由 Puppet 配置时自动添加配置。为此，您将所有`BalancerMember`语句替换为一个`Include`语句，以读取所有文件片段。在 Puppet 清单中，这些配置语句使用`balancermember`定义类型进行建模，如清单 6-15 所示。

**清单 6-15**. 在负载均衡器配置中包含导出的文件片段

```
<Proxy balancer://puppetmaster>
  Include /etc/httpd/conf.d.members/*.conf
</Proxy>
```


好的，作为高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例格式，将给定的英文文本翻译成中文。

译文：


一旦配置 Apache 使其包含`conf.d.members`目录中的所有文件，您就不再需要手动逐行添加。而是通过使用导出的资源（exported resources）来配置 Puppet 管理各个文件片段。

用于导出每个负载均衡器成员的 Puppet 配置与我们之前看到的 SSH 主机密钥示例非常相似。Puppet 配置非常简单。每个工作节点需要为自身导出一个`balancermember`资源：

```
class worker {
  @@balancermember { $::fqdn:
    url => "http://${::fqdn}:18140",
  }
}
```

请注意，您使用完全限定域名（FQDN）作为资源的标题。这样，您可以确保不会出现重复的资源声明，因为每个工作节点的`fqdn`事实（fact）值都应该是唯一的。以这种方式声明定义的类型（defined resource）会将两个资源导出到存储配置数据库中：`balancermember`资源和其包含的文件资源（如清单 6-14 所示）。这两个资源都不会在工作节点本身上被收集。

自动化配置的最后一步是在负载均衡器节点本身上收集所有导出的资源，如清单 6-16 所示。

***清单 6-16***。收集导出的负载均衡器工作节点

```
class loadbalancer_members {
  Balancermember <<| |>> { notify => Service['apache'] }
}
```

这段代码使用了双尖括号语法从存储配置数据库中收集所有`balancermember`资源。此外，它还使用了一个参数块，以通知 Apache 服务 Puppet 对`balancermember`资源所做的任何更改。与虚拟资源（virtual resources）一样，可以指定一个参数块来向收集到的资源添加额外的参数。在此示例中，您看到了一个使用 Apache 的`Include`配置语句的文件片段模式的简化版本。Web 服务器工作节点可以使用定义的类型（defined resource type）轻松地在 Puppet 中对其配置进行建模。利用这种技术，您可以导出负载均衡器资源，以便在新成员上线时自动重新配置前端负载均衡器。

在下一节中，您将看到当新主机被添加到网络时，导出资源如何成为自动重新配置中央 Nagios 监控系统的理想方案。

## 自动化 Nagios 服务检查

到目前为止，您已经了解了当新机器上线时，导出资源如何使 Puppet 能够自动重新配置`Example.com`系统。您已经了解了如何自动化管理 SSH 的 known hosts 密钥以提高安全性，以及如何在负载均衡器池中添加额外容量时自动重新配置 Apache。

在导出资源的最后一个示例中，您将再次扮演`Example.com`的操作员，配置 Puppet 以在新系统上线时自动监控它们。监控服务可用性是所有站点都面临的问题。Puppet 帮助快速、轻松地解决这个问题，并减少了管理监控系统所需的时间和精力。

此示例专门针对 Nagios。Puppet 内置了用于 Nagios 的原生类型（native types）和提供器（providers）。然而，本节中的概念适用于任何需要在新主机上线并需要被监控时重新配置中央系统的软件。

在 Nagios 中，执行服务检查的系统称为监控系统。监控系统上运行的 Nagios 服务会查看`/etc/nagios`目录下的配置文件，以确定哪些目标系统需要被监控。对于`Example.com`，我们希望当新目标系统上线时，Puppet 能够自动重新配置监控系统。

为实现这一目标，您首先在 Puppet 中配置两个类。第一个类名为`nagios::monitor`，负责管理 Nagios 服务并收集由`nagios::target`类导出的服务检查资源。现在让我们来看一下这两个类（参见清单 6-17）。

***清单 6-17***。收集 Nagios 资源

```
