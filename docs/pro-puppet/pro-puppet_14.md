# Puppet 节点继承与变量作用域

Puppet 在节点级别支持继承，但这已不再被认为是最佳实践。目前，Puppet 代码中普遍不鼓励使用继承。然而，从 Puppet 3.0 开始，如清单 2-4 演示的节点继承完全受支持，不会抛出任何弃用警告，并且目前还没有计划从语言中移除该功能。通过参数化类和 Hiera（我们将在本章稍后简要探讨，并在第 12 章中再次深入讨论）可以最好地实现灵活配置。尤其是当你刚开始使用 Puppet 时，不要害怕写得冗长。

**清单 2-4**. 节点继承

```
node basenode {
    include  sudo
    include  mailx
}

node
  'web.example.com'
  inherits basenode {
    include apache
}
```

`basenode` 节点包含 `sudo` 和 `mailx` 类，而 `web.example.com` 节点除了包含这些类之外，还包含了 `apache` 类。

![image](img/sq.jpg) **注意** *Puppet 样式指南*明确建议尽可能避免使用继承。将大多数节点设置为继承自基础节点仍然是一种相对常见的模式。更好的解决方案是使用参数化类和一个胶水类在节点级别定义高级行为。请参考 OpenStack Puppet 基础设施中此模式的示例：`https://github.com/openstack-infra/config/blob/master/manifests/site.pp`。

## 变量作用域

节点继承这个主题是讨论 Puppet 中一个重要且有时棘手的概念的好地方：变量作用域。

![image](img/sq.jpg) **注意** Puppet 中的变量作用域已发生显著变化。在 Puppet 3.0 之前的版本中，变量作用域是**动态的**。在现代 Puppet（即 3.0 以上版本）中，作用域不再是动态的。这主要影响类继承。有四种可用的作用域：顶级作用域、节点作用域、父作用域和局部作用域。

假设我们决定在节点中配置一些变量，如下例所示：

```
node 'pro-puppet.example.com'
{
  $location = 'dc1'
  ...
  $location = 'dc2'
}
```

在大多数编程语言中，变量 `$location` 会先被赋值为 `'dc1'`，然后在下次赋值时变为 `'dc2'`。但在 Puppet 中，这两个相同的语句会导致错误：

```
错误：无法在 /etc/puppet/manifests/node.pp:4 重新赋值变量 location
```

为什么会这样？Puppet 是一种**声明式语言**。允许变量重新赋值需要依赖文件中的顺序来确定变量的值，而在声明式语言中，顺序并不重要。这样做的主要结果是：你不能在变量最初被定义的同一个*作用域*内（例如我们的节点中）重新定义它。

那么什么是*作用域*？每个类、定义或节点都会引入一个新的作用域，同时还有一个顶级作用域，用于定义在这些结构之外的所有内容。在任何时候，Puppet 都有四种可用的作用域：顶级作用域、节点作用域、父作用域和局部作用域。顶级作用域是在 `site.pp` 或导入的清单中声明的任何内容。可以通过在变量前加上 `::` 来显式访问顶级作用域。最佳实践是将事实变量写作 `$::osfamily`，以便在顶级作用域中使用该事实，从而防止该变量在任何地方被覆盖。节点作用域是由节点定义的大括号包围所创建的作用域。不幸的是，节点作用域是匿名的，因此无法显式地检索它。在节点作用域设置的变量在局部作用域中仍然可用，除非它在局部作用域或父作用域中被覆盖。局部作用域是单个类或定义类型的作用域。在 Puppet 3 中，父作用域是通过使用 `inherits` 关键字显式继承的类的作用域，如清单 2-5 所示。

**清单 2-5**. 类继承

```
class ssh::params {
  case $::osfamily {
  'Debian': { $sshd_package  = 'ssh' }
  'RedHat': { $sshd_package  = 'openssh-server' }
  default:  {fail("Login class does not work on osfamily: ${::osfamily}")}
  }
}

class ssh inherits ssh::params {
  package { $::ssh::params::sshd_package:
    ensure => installed,
  }
}

include ssh
```

在此示例中，`ssh::params` 类被包含在 `ssh` 类的局部作用域中。变量 `$::ssh::params::sshd_package` 是一种编写 `$sshd_package` 变量的方式，使其只能引用单一的声明；这符合 *Puppet 样式指南*。我们还遵循样式指南，为我们的 `case` 语句提供了一个默认分支，该分支会导致目录编译失败，从而确保不会发生意外行为。访问 `ssh::params` 类的类似方式是使用 `include` 关键字，如清单 2-6 所示。

**清单 2-6**. 使用 `include` 替代 `inherits` 的 `ssh` 类

```
class ssh::params {
  case $::osfamily {
  'Debian': { $sshd_package  = 'ssh' }
  'RedHat': { $sshd_package  = 'openssh-server' }
  default:  {fail("Login class does not work on osfamily: ${::osfamily}")}
  }
}

class ssh {
  include ssh::params
  package { $::ssh::params::sshd_package:
    ensure => installed,
  }
}

include ssh
```

![image](img/sq.jpg) **提示** *Puppet 样式指南*可在 `http://docs.puppetlabs.com/guides/style_guide.html` 获取。它描述了编码最佳实践以及良好的 Puppet 代码应该是什么样子的。

使用这种方法，我们避免了 `inherits` 关键字，并且可以包含多个类。但这种方法在**参数化类**中无效。这些类在被调用时会接受参数。让我们修改示例，如清单 2-7 所示，为 `ssh` 类使用参数化类。

**清单 2-7**. 参数化类

```
class ssh::params {
  case $::osfamily {
    'Debian': {
      $sshd_package  = "ssh"
      $sshd_service  = "ssh"
    }
    'RedHat': {
      $sshd_package  = "openssh-server"
      $sshd_service  = "sshd"
    }
    default:  {fail("Login class does not work on osfamily: ${::osfamily}")}
  }
}

class ssh (
  manage_package = false,
  manage_service = false,
  package_name   = $::ssh::params::sshd_package
) inherits ssh::params  {

if manage_package == true {
    package { $package_name:
      ensure => installed,
    }
  }

if manage_service == true {
    service { $::ssh::params::sshd_service:
      ensure => running,
    }
  }

}

class { 'ssh':
  manage_package => true,
  manage_service   => true,
}
```

这里我们增加了代码的复杂度，但也提高了其灵活性和能力。请注意，参数化类的实例化语法与任何其他资源相同。在这种情况下，我们使用 `ssh inherits ssh::params`，因为这是设置作用域的唯一方式，以便我们能够从 `ssh::params` 类中访问 `ssh` 类默认参数中所需的变量。这是 Puppet 模块开发者中可接受的标准做法。

清单 2-7 及之后的代码示例都是有效的 Puppet 代码。然而，在 Puppet 代码中，每个类应该放在自己的文件中，并且这些文件应根据 *Puppet 样式指南* 的规定命名并放置在目录结构中。这些代码示例被合并到一个文件中，以便示例简短易懂。本书中使用的所有代码都可以在 `http://www.apress.com/9781430260400` 找到。



