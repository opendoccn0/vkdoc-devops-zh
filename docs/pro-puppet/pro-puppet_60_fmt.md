# 外部化 Puppet 配置

在第 2 章中，我们讨论了向 Puppet 定义主机或节点的方式。我们讨论过在 Puppet 清单文件中以节点声明的各种形式来指定它们。我们还提到，Puppet 有能力将节点信息存储在外部源中。这避免了需要在清单文件中手动指定大量节点的问题，这种手动的解决方案既耗时又难以扩展。

Puppet 有两种将节点信息存储在外部的办法：

*   外部节点分类

*   LDAP 服务器分类

第一种能力称为**外部节点分类**（External Node Classification，ENC），它是一个基于脚本的集成系统，Puppet 会向它查询节点数据。此脚本返回 Puppet 可以用来定义节点并配置主机的类、继承关系、变量和环境配置。

![image](img/sq.jpg) **提示** 外部节点分类器也是 Puppet Enterprise 和 Foreman 等工具能够集成到 Puppet 中并提供节点信息的手段之一，您将在第 7 章中看到这一点。

第二种能力允许您查询**轻型目录访问协议**（Lightweight Directory Access Protocol，LDAP）目录以获取节点信息。这种集成方式的使用频率低于 ENC，但它特别有用，因为您可以指定一个现有的 LDAP 目录（例如您的资产管理数据库或 LDAP DNS 后端）作为节点数据源。

使用外部节点分类（无论是通过 ENC 还是 LDAP）是扩展 Puppet 实现以管理大量主机的推荐方法。一些站点已经开始使用 `hiera` 做类似的事情，相关内容将在第 12 章中讨论。大多数使用 Puppet 管理数千个节点的站点（例如 Google 和 Zynga）都利用外部节点分类系统来处理大量节点。与其管理包含数百、数千甚至数万个节点声明的文件，不如改用以下语法：

```
node mail.example.com { ... }
node web.example.com { ... }
node db.example.com { ... }
...
```

这种能力允许您指定一个单一的节点信息来源，并可以快速、轻松地更改该信息，而无需编辑文件。

好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对给定的英文文本进行精准翻译。

在本章中，我们将讨论将节点信息存储在外部源中的两种方法。首先，我们将介绍如何创建一个外部节点分类器，并提供一些简单的示例供您参考；然后，我们将演示如何使用 LDAP 节点分类器。

## 外部节点分类

编写一个`ENC`非常简单。`ENC`只是一个脚本，它接收一个节点名，例如`mail.example.com`，然后以 YAML 数据的形式返回该节点的配置。YAML（即“YAML Ain’t Markup Language”(http://www.yaml.org/)）是一种用于多种编程语言的序列化语言。YAML 对人类友好，这意味着它结构清晰且易于阅读。它通常用作配置文件格式；例如，Ruby on Rails 应用程序中使用的数据库配置文件`database.yml`就是一个 YAML 文件。

一些简单的 YAML 示例能让您了解其工作原理。YAML 以哈希形式表示，其中结构至关重要。我们先从指定一个项目列表开始：

```
- foo
- bar
- baz
- qux
```

YAML 文档的开头用三个破折号`---`标识。每个`ENC`都需要以这三个破折号作为其输出的开头。然后，您会得到一个项目列表，每个项目前面都有一个破折号。

您也可以表达为某个项目赋值的概念，例如：

```
foo: bar
```

这里我们添加了三个破折号，然后表示项目`foo`的值是`bar`。您还可以表达项目的分组集合（这是我们将在`ENC`中广泛使用的一个功能）：

```
foo:
 - bar
baz:
 - qux
```

我们再次以三个破折号开头，然后指定了正在创建的列表的名称：`foo`和`baz`。在每个列表中都有列表项，每个项前同样带有一个破折号，但这次缩进了一个空格以表明它是该列表的成员。

这种缩进非常重要。要使 YAML 有效，其结构必须正确。这有时可能是一个真正的挑战，但您可以使用一些工具来构建合适的 YAML。例如，VIM 语法高亮可以识别 YAML（如果您正在编辑的文件具有`.yml`或`.yaml`扩展名），或者您可以使用出色的在线 YAML 解析器来确认您生成的 YAML 是否有效：`http://yaml-online-parser.appspot.com/`。

但在生成您的第一个 YAML 节点之前，您需要配置 Puppet 以使用外部节点分类器；此外，您还需要执行基于文件的节点配置。

![image](img/sq.jpg) **注意** 您可以在`http://www.yaml.org/start.html`看到一个更完整的结构化 YAML 示例。

## 使用外部节点分类器配置节点

要使用外部节点，首先需要告诉 Puppet 使用分类器来配置节点，而不是使用节点定义。通过在 Puppet 主服务器上的`puppet.conf`配置文件的`[master]`部分中指定`node_terminus`选项以及分类器的名称和位置来实现。您可以在代码清单 5-1 中看到这一点，其中指定了一个名为`puppet_node_classifier`的分类器，位于`/usr/bin`目录下。

***代码清单 5-1.*** `external_nodes` 配置选项

```
[master]
node_terminus = exec
external_nodes = /usr/bin/puppet_node_classifier
```

`node_terminus`配置选项用于为除默认平面文件清单之外的节点源配置 Puppet。可用的选项有`plain`、`exec`和`ldap`。`exec`选项告诉 Puppet 使用外部节点分类器脚本。

分类器可以用任何语言编写，包括 Shell 脚本、Ruby、Perl、Python 以及其他多种语言。唯一的要求是该语言能够输出正确的 YAML 数据。例如，您可以轻松地为分类器添加一个数据库后端，该后端查询数据库以获取相关主机名，并返回关联的类和任何变量。如果`ENC`脚本返回非零状态，Puppet 将忽略执行结果，并将该节点视为未找到。

以下是一些用不同语言编写的节点分类器示例。

![image](img/sq.jpg) **注意** 您可以在 Puppet 清单和外部节点分类器中同时指定节点。但是，要使其正常工作，您的`ENC`必须返回一个空的 YAML 哈希。

## Shell 脚本中的外部节点分类器

在代码清单 5-2 中，您可以看到一个非常简单的节点分类器，即代码清单 5-1 中指定的`puppet_node_classifier`脚本。该分类器是用 Shell 脚本编写的。

***代码清单 5-2.*** 一个简单的节点分类器

```
#!/bin/sh
cat <<"END"

classes:
  - base
parameters:
  puppetserver: puppet.example.com
environment: production
END
exit 0
```

代码清单 5-2 中的脚本每次被调用时都会返回相同的类和变量，无论传递给脚本的主机名是什么。例如，调用

```
$ /usr/bin/puppet_node_classifier web.example.com
```

将返回：

```

classes:
  - base
parameters:
  puppetserver: puppet.example.com
```

`classes`块包含了属于该节点的类列表，而`parameters`块包含了该节点指定的变量列表。在此示例中，该节点包含了`base`类，并有一个名为`$puppetserver`的变量，其值为`puppet.example.com`。

Puppet 将使用这些数据来构建一个节点定义，就像您定义了一个`node`语句一样。该节点定义看起来像代码清单 5-3。

***代码清单 5-3.*** 来自代码清单 5-2 的分类器的节点定义

```
node web.example.com {
       $puppetserver = 'puppet.example.com'
       include base
}
```

这是我们能设计出的最简单的`ENC`。此脚本的更复杂变体可以根据传递给分类器的特定节点名称返回不同的结果，就像在您的清单文件中，不同的节点会用不同的类、定义和变量进行配置一样。

![image](img/sq.jpg) **提示** 在您的`ENC`中指定的任何参数都将是顶级作用域变量。

## YAML 中的参数化类

可以在 YAML 中将参数传递给类。使用`ENC`来填充传递给类的参数意味着您外部数据存储中的信息可以在 Puppet 模块中产生逻辑。这个功能非常强大，其语法如下所示：

```
classes:
 - base
ntp:
  servers:
0.pool.ntp.org
1.pool.ntp.org
manageservice: "false"
parameters:
  puppetserver: puppet.example.com
```

## Ruby 外部节点分类器

让我们再看一个`ENC`的例子，这次它是指定主机列表，如果未找到主机则返回一个空的 YAML 哈希。这个`ENC`是用 Ruby 编写的，您可以在代码清单 5-4 中看到它。

***代码清单 5-4.*** Ruby 节点分类器

```ruby
#!/usr/bin/env ruby

require 'yaml'

node = ARGV[0]
default = { 'classes' => []}

# 主机名必须匹配: 'hostname.example.com'
unless node =∼ /(^\S+)\.(\S+\.\S+)$/
  print default.to_yaml
  exit 0
end

hostname = $1

base = { 'environment' => 'production',
         'parameters' => {
                    'puppetserver' => 'puppet.example.com'
         },
         'classes' => [ 'base' ],
       }
```

```ruby
case hostname
  when /^web?\w+$/
     web = { 'classes' => 'apache'  }
     base['classes'] << web['classes']
     puts YAML.dump(base)
  when /^db?\w+$/
     db = { 'classes' => 'mysql'  }
     base['classes'] << db['classes']
     puts YAML.dump(base)
  when /^mail?\w+$/
     mail = { 'classes' => 'postfix'  }
     base['classes'] << mail['classes']
     puts YAML.dump(base)
  else
    print default.to_yaml
end

exit 0
```

这个简单的 ENC 会捕获传入的节点名称，如果该名称不是一个格式正确的完整域名（FQDN），则通过返回一个空哈希（在`default`变量中定义）来拒绝它。

代码随后设置了一些基本默认值，包括`puppetserver`变量、环境和基类。然后 ENC 获取 FQDN 的主机名部分，并将其与一系列主机名进行比对，例如将其与`web`、`web1`、`web123`等匹配，数据库和邮件主机同理。

例如，如果你向 ENC 传递了一个名为`web.example.com`的节点，它将返回以下 YAML 哈希：

```yaml
parameters:
  puppetserver: puppet.example.com
classes:
 - base
 - apache
environment: production
```

这将产生如下的节点定义：

```puppet
node web.example.com {
  $puppetserver = puppet.example.com
  include base
  include apache
}
```

这将指定该节点属于`production`环境。

如果 ENC 没有匹配到任何主机名，它将返回一个空的 YAML 哈希，如下所示：

```yaml
classes: []
```

## 一个用 Perl 编写的外部节点分类器

在清单 5-5 中，你可以看到另一个节点分类器，这个是用 Perl 编写的。

***清单 5-5***. 基于 Perl 的节点分类器

```perl
#!/usr/bin/perl -w
use strict;
use YAML qw( Dump );

my $hostname = shift || die "No hostname passed";

$hostname =∼ /^(\w+)\.(\w+)\.(\w{3})$/
    or die "Invalid hostname: $hostname";

my ( $host, $domain, $net ) = ( $1, $2, $3 );

my @classes = ( 'base', $domain );
my %parameters = (
    puppetserver   => "puppet.$domain.$net"
    );
my $environment = "production";

print Dump( {
    classes     => \@classes,
    parameters  => \%parameters,
  environment => \$environment,
} );
```

在清单 5-5 中，我们创建了一个 Perl 节点分类器，它使用了 Perl YAML 模块。YAML 模块可以通过 CPAN 或你的发行版的包管理系统安装。例如，在 Debian 上它是`libyaml-perl`包，在 Fedora 上它是`perl-YAML`包。

该分类器将我们的主机名分割成多个部分；它假设输入将是一个完整域名，如果没有传递主机名或传递了结构不恰当的主机名，则会失败。然后，分类器使用这些部分来分类节点并设置参数。如果你使用主机名`web.example.com`调用此节点分类器，它将返回以下节点分类结果：

```yaml
classes:
  - base
  - example
parameters:
  puppetserver: puppet.example.com
```

这将导致 Puppet 中的节点定义结构如下：

```puppet
node 'web.example.com' {
       include base
       include example

$puppetserver = "puppet.example.com"
}
```

## 后端化节点分类

最后，如前所述，你也可以使用数据库作为节点分类脚本的后端，如清单 5-6 所示。

***清单 5-6***. 一个数据库后端的节点分类器

```perl
#!/usr/bin/perl -w
use strict;
use YAML qw( Dump );
use DBI;

my $hostname = shift || die "No hostname passed";

$hostname =∼ /^(\w+)\.(\w+)\.(\w{3})$/
    or die "Invalid hostname: $hostname";

my ( $host, $domain, $net ) = ( $1, $2, $3 );

# MySQL Configuration
my $data_source = "dbi:mysql:database=puppet;host=localhost";
my $username = "puppet";
my $password = "password";

# Connect to the server
my $dbh = DBI->connect($data_source, $username, $password)
    or die $DBI::errstr;

# Build the query
my $sth = $dbh->prepare( qq{SELECT class FROM nodes WHERE node = '$hostname'})
    or die "Can't prepare statement: $DBI::errstr";

# Execute the query
my $rc = $sth->execute
    or die "Can't execute statement: $DBI::errstr";

# Set parameters
my %parameters = (
    puppet_server   => "puppet.$domain.$net"
    );

# Set classes
my @class;
while (my @row=$sth->fetchrow_array)
 { push(@class,@row) }

# Check for problems
die $sth->errstr if $sth->err;

# Disconnect from database
$dbh->disconnect;

# Print the YAML
print Dump( {
    classes     => \@class,
    parameters  => \%parameters,
} );
```

此节点分类器将连接到本地主机上运行的一个名为`puppet`的 MySQL 数据库。接收脚本将使用主机名查询数据库，并返回一组要分配给节点的类。节点和类将存储在一个表中。接下来的几行组成一条 SQL 语句，用于创建一个非常简单的表来实现此功能：

```sql
CREATE TABLE 'nodes' (
'node' varchar(80) NOT NULL,
'class' varchar(80) NOT NULL ) TYPE=MyISAM;
```

然后，这些类以及你设置的任何参数（你也可以将其放在数据库的另一个表中），会被返回并作为所需的 YAML 数据输出。

![image](img/sq.jpg) **提示** 你还可以在节点分类器脚本中访问 factor 值。在调用分类器之前，`$vardir/yaml/facts/`目录会填充一个以节点命名的 YAML 文件，其中包含 factor 值，例如`/var/lib/puppet/yaml/facts/web.example.com.yaml`。可以查询此文件以获取 factor 值。

所有这些外部节点分类器都非常简单，并且可以轻松扩展以提供更复杂的功能。请务必记住，外部节点会覆盖清单文件中的节点配置。如果你启用了外部节点分类器，清单文件中任何重复的节点定义将不会被处理；它们会被 Puppet 忽略。

## 在 LDAP 中存储节点配置

除了外部节点分类器，Puppet 还允许将节点信息存储在 LDAP 目录中。许多组织已经在 LDAP 目录中存储了关于其环境的各种信息，例如 DNS、用户和组数据。这允许组织利用这些已存储在 LDAP 目录中的现有资产，或者将配置与 Puppet 解耦并集中管理。此外，它还允许支持 LDAP 的应用程序访问你的配置数据。

![image](img/sq.jpg) **注意** 使用 LDAP 节点会覆盖清单文件和 ENC 中的节点定义。如果使用 LDAP 节点定义，则不能在清单文件或 ENC 中定义节点。

### 安装 Ruby LDAP 库

使用 LDAP 进行节点配置的第一步是确保安装了 Ruby LDAP 库。首先，检查 LDAP 库是否存在：

```bash
# ruby -rldap -e "puts :installed"
```

如果此命令没有返回`installed`，则表示库未安装。你可以通过发行版的包管理系统安装它们，或者从 Ruby/LDAP 网站下载。对于 Red hat 及其衍生版以及 Ubuntu/Debian，这是`ruby-ldap`包。

如果你的发行版没有对应的包，你可以从 Ruby/LDAP 网站以 RPM 或源码包的形式下载所需的库。Ruby/LDAP 网站位于`http://ruby-ldap.sourceforge.net/`。

检出当前的 Ruby LDAP 源码：

```bash
$ svn checkout http://ruby-activeldap.googlecode.com/svn/ldap/trunk/ ruby-ldap-ro
```

然后，进入生成的目录，编译并安装代码：

```bash
$ cd ruby-ldap-ro
$ ruby extconf.rb
$ sudo make && make install
```

### 设置 LDAP 服务器

接下来，你需要设置 LDAP 服务器。我们假定你已有运行中的服务器，或能够自行搭建。对于 LDAP 服务器，你可以使用 `OpenLDAP`、`Red Hat Directory Server`（或 `Fedora Directory Server`）、`Sun's Directory Server` 或其他多种服务器。为了演示如何使用 LDAP 节点定义，我们将使用 `OpenLDAP`。

![image](img/sq.jpg) **提示**  关于设置 `OpenLDAP` 的快速入门指南，可参考 `http://www.openldap.org/doc/admin23/quickstart.html`。

## 添加 Puppet 模式

现在，我们需要将 Puppet 模式添加到 LDAP 目录的配置中。

![image](img/sq.jpg) **注意**  某些目录服务器可能需要对默认 LDAP 模式进行调整或转换，但该模式适用于 `OpenLDAP`。

Puppet 模式文档位于 Puppet 源码包中的 `ext/ldap/puppet.schema` 文件中，你也可以从项目的 Git 仓库 `https://github.com/puppetlabs/puppet/blob/master/ext/ldap/puppet.schema` 获取。

我们需要将其添加到模式目录和 `slapd.conf` 配置文件中。例如，在 Ubuntu 或 Debian 主机上，模式目录为 `/etc/ldap/schema`，`slapd.conf` 配置位于 `/etc/ldap` 目录中。在 Red Hat 上，配置文件位于 `/etc/openldap`，模式文件位于 `/etc/openldap/schema`。将 `puppet.schema` 文件复制到相应目录，例如在 Ubuntu 上：

```bash
$ cp puppet/ext/ldap/puppet.schema /etc/ldap/schema
```

现在，你可以在 `slapd.conf` 配置文件中添加一条 `include` 语句；文件中应已存在若干可参考的示例语句：

```
include         /etc/ldap/schema/puppet.schema
```

或者，你可以向正在运行的 `OpenLDAP` 服务器添加模式，操作如下：

```bash
$ ldapadd -x -H ldap://ldap.example.com/ -D "cn=config" -W -f puppet.ldif
```

为了用新模式更新 `OpenLDAP`，你可能还需要重启服务器。