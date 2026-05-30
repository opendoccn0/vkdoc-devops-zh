
# Puppet 高级指南

## Pro Puppet 实战

### 内容概览

### 目录

### 第 4 章：扩展 Puppet

### 第 4 章：负载均衡与性能

### 第 5 章：外部化 Puppet 配置

### 第 6 章：导出与存储配置

### 第 7 章：Puppet 控制台

### 第 8 章：工具与集成

### 目录

### 第 1 章

### Puppet 概述与入门

### 排版后的内容

### Puppet 节点继承与变量作用域

### Puppet 变量作用域与模块管理

### 第 3 章

### 排版后的内容

### 以及 Passenger 性能调优设置：

### 将此值设置为主服务器 CPU 核心数的 1.5 倍左右：

### 在主进程服务了 1000 个请求后回收

### 如果进程空闲 10 分钟则停止

### 一个 `config.ru` 文件，用于所有兼容 rack 的 Web 服务器。

### 但 SSL 需要在此文件之外处理。

### 如果 puppet 不在你的 `RUBYLIB` 中：

### `$LOAD_PATH.unshift('/opt/puppet/lib')`

### 如果你想要调试：

### `ARGV << "--debug"`

### Rack 应用程序通常不以 root 身份启动。设置 `--confdir` 和 `--vardir`

### 以防止从 `~puppet/.puppet/puppet.conf` 读取配置以及写入

### 到 `~puppet/.puppet`

### 注意：我们不得不在这里使用 "CommandLine" 类

### 来启动应用程序，这很不幸，但它包含一些初始化逻辑

### （例如触发配置文件的解析），这些逻辑非常

### 重要。当我们的 API 和设置初始化逻辑清理干净后，

### 我们应该在这里做一些不那么糟糕的事情。

### 另外请注意，上面这里的 "$0 = master" 行是

### 一种魔法，它允许 CommandLine 类知道它

### 应该运行 master 模式。

### --cprice 2012-05-22

### 我们通常在一个 `Rack::Builder.new {}` 代码块内运行，

### 因此我们需要在这里调用 `run *here*`。

### `puppet resource service httpd ensure=running enable=true hasstatus=true`

### And the passenger performance tuning settings:

### Set this to about 1.5 times the number of CPU cores in your master:

### Recycle master processes after they service 1000 requests

### Stop processes if they sit idle for 10 minutes

### Available back-end worker virtual hosts

### NOTE the use of cleartext unencrypted HTTP.

### The following client headers record authentication information for downstream workers.

### 从客户端请求头中获取认证信息

### 从客户端请求头中获取认证信息

### And the passenger performance tuning settings:

### Set this to about 1.5 times the number of CPU cores in your master:

### Recycle master processes after they service 1000 requests

### Stop processes if they sit idle for 10 minutes

### Obtain Authentication Information from Client Request Headers

### Available back-end worker virtual hosts

### NOTE the use of cleartext unencrypted HTTP

### 第 5 章

### 外部化 Puppet 配置

### `/etc/init.d/slapd restart`

### LDIF 导出自: `ou=Hosts,dc=example,dc=com`

### `puppet agent --test`

### `puppet agent --test`

### `puppet agent --test`

### Manage the Nagios monitoring service

### `puppet agent --test`

### 此类导出 nagios 主机和服务检查资源

### `puppet agent --test`

### `puppet agent --test`

### `cat /usr/share/foreman-installer/foreman_installer/answers.yaml`

### 运行 `librarian-puppet show`

### 《Puppet 模块测试规范》

### 排版后的文本

### 第 10 章

### 扩展 Facter 和 Puppet


+   [排版后的文本](pro-puppet_77.md)

+   [第 11 章](pro-puppet_78.md)

+   [MCollective](pro-puppet_79.md)

+   [第 12 章 Hiera：将数据与代码分离](pro-puppet_80.md)

+   [排版后的文档](pro-puppet_81.md)