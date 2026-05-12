# /etc/init.d/slapd restart
```

现在，你已经添加了模式并配置了 LDAP 服务器，需要告知 Puppet 使用 LDAP 服务器作为其节点配置的来源。

![image](img/sq.jpg) **注意**  你的 LDAP 服务器可能无需重启即可接受新模式。我们在此建议重启，以防你的 LDAP 服务器不具备该能力。

## 在 Puppet 中配置 LDAP

LDAP 配置非常简单。我们来看一下 清单 5-7 中 `puppet.conf` 配置文件 `[master]` 部分所需的配置选项。

**清单 5-7**。  Puppet 中的 LDAP 配置

```
[master]
node_terminus = ldap
ldapserver = ldap.example.com
ldapbase = ou=Hosts,dc=example,dc=com
```

首先，我们将 `node_terminus` 选项设置为 `ldap`，以告知 Puppet 将 LDAP 服务器作为节点来源。接着，在 `ldapserver` 选项中指定 LDAP 服务器的主机名，本例中为 `ldap.example.com`。最后，在 `ldapbase` 选项中指定基础搜索路径。Puppet 建议将主机存储在主目录结构下的名为 `Hosts` 的组织单位（OU）中，但你可以根据环境进行配置。

如有必要，你可以使用 `ldapuser` 和 `ldappassword` 选项指定用户和密码，并通过 `ldapport` 选项覆盖默认的 LDAP 端口 389。提供有限的 TLS 或 SSL 支持，但前提是你的 LDAP 服务器不需要客户端证书。

![image](img/sq.jpg) **提示**  你可以在 `http://docs.puppetlabs.com/references/stable/configuration.html` 查看所有可能的 LDAP 选项的完整列表。

配置 Puppet 使用 LDAP 节点后，应重启 Puppet master 守护进程，以确保新配置生效。

现在，你需要将节点配置添加到 LDAP 服务器。让我们快速浏览一下 清单 5-8 中的 Puppet LDAP 模式。

**清单 5-8**。  LDAP 模式


```ldif
attributetype (  1.3.6.1.4.1.34380.1.1.3.10 NAME 'puppetClass'
        DESC 'Puppet 节点类'
        EQUALITY caseIgnoreIA5Match
        SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )

attributetype ( 1.3.6.1.4.1.34380.1.1.3.9 NAME 'parentNode'
        DESC 'Puppet 父节点'
        EQUALITY caseIgnoreIA5Match
        SYNTAX 1.3.6.1.4.1.1466.115.121.1.26
        SINGLE-VALUE )

attributetype ( 1.3.6.1.4.1.34380.1.1.3.11 NAME 'environment'
        DESC 'Puppet 节点环境'
        EQUALITY caseIgnoreIA5Match
        SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )

attributetype ( 1.3.6.1.4.1.34380.1.1.3.12 NAME 'puppetVar'
        DESC 'Puppet 变量设置'
        EQUALITY caseIgnoreIA5Match
        SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
objectclass ( 1.3.6.1.4.1.34380.1.1.1.2 NAME 'puppetClient' SUP top AUXILIARY
        DESC 'Puppet 客户端对象类'
        MAY ( puppetclass $ parentnode $ environment $ puppetvar ))
```

Puppet 模式由一个对象类 `puppetClient` 和四个属性组成：`puppetclass`、`parentnode`、`environment` 和 `puppetvar`。对象类 `puppetClient` 被分配给每个作为 Puppet 节点的主机。`puppetclass` 属性包含为该节点定义的所有类。在此阶段，你只能添加类，而不能添加定义。`parentnode` 属性允许你指定节点继承关系，`environment` 指定节点的环境，`puppetvar` 指定分配给该节点的任何变量。

此外，LDAP 节点条目中定义的任何属性都可以作为 Puppet 的变量使用。这种兼容性的工作方式与 Facter 事实（参见第 1 章）非常相似；例如，如果主机条目包含 `ipHost` 类，则该类的 `ipHostNumber` 属性可以作为变量 `$ipHostNumber` 使用。你还可以指定具有多个值的属性，这些属性将被创建为数组。

你还可以以与在清单节点定义中相同的方式定义默认节点：在目录中创建一个名为 `default` 的主机。分配给此主机的类将应用于任何与目录中的节点不匹配的节点。如果不存在默认节点且未找到匹配的节点定义，Puppet 将返回一个错误。

现在，你可以在 LDAP 目录中将你的主机或相关的对象类和属性添加到现有的主机定义中。你可以使用 LDIF 文件导入主机定义，或者使用你选择的工具（例如 phpLDAPadmin (`http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page`)）来操控目录。

清单 5-9 是一个包含节点定义示例的 LDIF 文件。

**清单 5-9**. LDIF 节点

```ldif
