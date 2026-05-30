# 排版后的文本

`rrdgraph`报告处理器生成 RRD 文件、图表以及一些 HTML 文件来显示这些图表。这是一种非常快速简便的方式，用于实现 Puppet 配置活动的图表。

为了使用这个报告处理器，我们首先需要安装 RRDTools 和 RRD 的 Ruby 绑定。我们可以通过大多数平台和发行版的包管理器安装 RRDTools。不幸的是，Ruby 绑定在很多平台上支持度较差。它们可以通过源代码安装；或者，一些发行版确实提供了可用的包。Dag Wieers 在`http://dag.wieers.com/rpm/packages/rrdtool/`的仓库也提供了合适的`rrdtool-ruby` RPM 包，这些包应该能在大多数基于 RPM 的发行版上工作，包括 Red Hat、CentOS 和 Mandriva 版本。还有一个名为`ruby-rrd`的 Gentoo 开发包提供了所需的绑定；你应该可以通过`emerge`来安装它。

你可以在 Table 9-1 中看到 Debian/Ubuntu、Fedora 和 Red Hat 平台所需包的列表。

Table 9-1. rrdtools 的包名

![Tab09-1.jpg](img/Tab09-1.jpg)

![image](img/sq.jpg) **注意** 你的包管理器在安装 RRDTool 时可能会提示你安装额外的包。

你也可以通过以下两个 gem 之一来安装 RRD Ruby 绑定：`RubyRRDtool`或`librrd`：

```
$ sudo gem install RubyRRDtool
$ sudo gem install librrd
```

这两个 gem 都能生成合适的 RRD 图表。

要自定义 RRD 支持，你也可以在`puppet.conf`配置文件中更改一些配置选项：

```
[master]
rrddir = $vardir/rrd
rrdinternval = $runinterval
```

`rrddir`目录指定了生成的 RRD 文件的默认位置。它默认为`$vardir/rrd`，通常是`/var/lib/puppet/rrd`。`rrdinterval`指定了 RRD 预期接收数据的频率。它默认为`$runinterval`，以匹配代理向主服务器报告的频率。

在`$vardir/rrd`目录下，Puppet 会为每个向主服务器报告的代理创建一个目录。图表（以及用于显示它们的关联 HTML 文件）将生成在该目录中。Puppet 收集的每个指标都会生成一个图表。然后，你可以使用 Web 服务器从该目录提供内容并显示图表。

## `http`

`http`报告处理器将 Puppet 报告发送到一个 HTTP URL 和端口。Puppet 报告以 YAML 转储的形式，通过 HTTP POST 发送。你可以使用主服务器上`puppet.conf`配置文件中的`reporturl`配置选项来控制目标地址：

```
[master]
reporturl = http://localhost:3000/reports
```

这里报告目标被设置为其默认值，这假设你将报告发送到 Puppet Dashboard。

## `puppetdb`

从 1.5 版本开始，`PuppetDB`支持将报告发送到自身。你可以通过将`puppetdb`附加到 Puppet 主服务器的`puppet.conf`文件中的`reports`选项来向`PuppetDB`发送报告：

```
reports = store,puppetdb
```

你可以通过`puppetdb`的 API 访问报告：

```
http://docs.puppetlabs.com/puppetdb/latest/api/query/v3/events.html
http://docs.puppetlabs.com/puppetdb/latest/api/query/v3/reports.html
```

## 自定义报告

你并不局限于已有的报告处理器；Puppet 也允许你创建自己的报告处理器。有两种方法可以实现这一点。第一种是使用已有的存储报告（它们是 YAML 文件），并编写一个外部报告处理器来利用这些信息，例如生成图表或将其存储在外部数据库中。这些外部报告处理器可以很容易地用 Ruby 编写，以利用 Ruby 反序列化 YAML 文件并利用生成的对象的能力。你可以使用任何支持导入第三方 YAML 数据的工具。

第二种方法涉及编写你自己的报告处理器并将其添加到 Puppet 中。尽管 Puppet 有关于 facts、函数、类型和提供者的插件，但它没有自动分发自定义报告的方式。

![image](img/sq.jpg) **注意** 我们在 Chapter 10 中展示了如何分发其他形式的自定义代码，例如 facts。

相反，报告处理器存储在`lib/puppet/reports`目录下。例如，在一个 Ubuntu Puppet 主服务器上，我们会将自定义报告处理器添加到`/usr/lib/ruby/vendor_ruby/puppet/reports`目录，与现有的报告处理器放在一起。然后，我们在`reports`配置选项中指定新的报告。

现有的报告处理器是新处理器的绝佳模板。在 Listing 9-3 中，你可以看到 HTTP 报告处理器的 Ruby 代码。

**Listing 9-3**. HTTP 报告处理器

```
require 'puppet'
require 'puppet/network/http_pool'
require 'uri'

Puppet::Reports.register_report(:http) do
  desc <<-DESC
  Send report information via HTTP to the `reporturl`. Each host sends
  its report as a YAML dump and this sends this YAML to a client via HTTP POST.
  The YAML is the `report` parameter of the request."
  DESC

  def process
    url = URI.parse(Puppet[:reporturl])
    req = Net::HTTP::Post.new(url.path)
    req.body = self.to_yaml
    req.content_type = "application/x-yaml"
    Net::HTTP.new(url.host, url.port).start {|http|
      http.request(req)
    }
  end
end
```

从这个例子可以看出，创建你自己的报告处理器非常容易。

![image](img/sq.jpg) **提示** 其他关于 Puppet 报告处理器的想法包括：新报告的 RSS 订阅、IRC、XMPP 或即时消息，以及 SMS 通知。你也可以解析报告中的特定事件，或整理指标用于其他类型的性能管理系统。

首先，你需要引入 Puppet 本身：`require 'puppet'`。然后，你只需指定`Puppet::Reports.register_report`方法以及你正在创建的新报告处理器的名称。你可以在 Listing 9-4 中看到一个简单的报告处理器示例。

**Listing 9-4**. 一个自定义摘要报告

```
require 'puppet'
require 'puppet/network/http_pool'
require 'uri'

Puppet::Reports.register_report(:http) do
  desc <<-DESC
    Send reports via HTTP or HTTPS. This report processor submits reports as
    POST requests to the address in the `reporturl` setting. The body of each POST
    request is the YAML dump of a Puppet::Transaction::Report object, and the
    Content-Type is set as `application/x-yaml`.
  DESC

  def process
    url = URI.parse(Puppet[:reporturl])
    body = self.to_yaml
    headers = { "Content-Type" => "application/x-yaml" }
    use_ssl = url.scheme == 'https'
    conn = Puppet::Network::HttpPool.http_instance(url.host, url.port, use_ssl)
    response = conn.post(url.path, body, headers)
    unless response.kind_of?(Net::HTTPSuccess)
      Puppet.err "Unable to submit report to #{Puppet[:reporturl].to_s} [#{response.code}] #{response.msg}"
    end
  end
end
```

在这个报告处理器中，我们定义了一个名为`process`的方法来存放报告的核心逻辑。我们从报告中提取了一些信息：使用`self.host`方法获取主机，使用`summary`方法获取更改摘要。你还可以使用`self.logs`和`self.metrics`方法访问报告的日志和指标。

我们还将我们的摘要报告写入一个以 Puppet 代理主机命名的目录下，该目录位于我们使用`reportdir`配置选项的值指定的报告目录下。

然后，我们可以在`puppet.conf`文件中将我们的报告名称添加到 Puppet 的`reports`选项里。

`conf`配置文件：

```
reports=store,log,summary
```

重启 Puppet 主服务器并执行一次 Puppet 运行后，将生成新的报告。在我们的示例中，最终报告保存在名为`summary.txt`的文件中，内容如下：

```
Changes:             Total: 1
Events:              Success: 1
                     Total: 1
Resources:           Changed: 1
                     Out of sync: 1
                     Total: 8
Time:                Config retrieval: 0.19
                     File: 0.05
                     Filebucket: 0.00
                     Schedule: 0.00
```

![image](img/sq.jpg)

**提示** 您可以在现有报告代码中查看如何使用和提取报告数据的其他示例，网址为`https://github.com/puppetlabs/puppet/tree/master/lib/puppet/reports`。

## 其他 Puppet 报告器

本书的原始作者之一 James Turnbull 编写了以下报告处理器及更多其他处理器，这些处理器均可在其 GitHub 页面上获取。

*   IRC：`https://github.com/jamtur01/puppet-irc`

*   PagerDuty：`https://github.com/jamtur01/puppet-pagerduty`

*   HipChat：`https://github.com/jamtur01/puppet-hipchat`

*   Campfire：`https://github.com/jamtur01/puppet-campfire`

## 总结

本章介绍了 Puppet 报告的基础知识，包括如何配置报告，以及每种报告类型及其配置的详细信息。

我们还展示了如何利用 YAML 格式的报告数据，或通过自定义报告处理器进行处理，来创建您自己的自定义报告。

## 资源

*   报告参考：`http://docs.puppetlabs.com/references/latest/report.html`

*   报告与报告功能：`http://docs.puppetlabs.com/guides/reporting.html`

*   现有报告：`https://github.com/puppetlabs/puppet/tree/master/lib/puppet/reports`

*   PuppetDB 报告 API：`http://docs.puppetlabs.com/puppetdb/latest/api/query/v3/reports.html`
```