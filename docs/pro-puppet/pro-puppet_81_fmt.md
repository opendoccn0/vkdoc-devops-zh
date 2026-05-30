# 排版后的文档

它遵循包（package）、文件（file）、服务（service）模型。然而，用于保护 VPN 的私有数据文件、证书和密钥文件位于模块的`files`目录中。这意味着该模块永远无法在组织外部共享。此外，Puppet 代码现在也无法在整个组织中普遍共享，因为私有数据必须保密。我们需要做的是将私有数据文件放入 Hiera 中。我们将使用`file`后端来实现这一点。

### File 后端

首先安装 Gem，如清单 12-46 所示。

***清单 12-46***。安装`hiera-file` Gem

```
root@puppet-master-hiera-ubuntu:∼# gem install hiera-file
Fetching: json_pure-1.8.0.gem (100%)
Fetching: hiera-1.2.1.gem (100%)
Fetching: hiera-file-1.1.0.gem (100%)
Successfully installed json_pure-1.8.0
Successfully installed hiera-1.2.1
Successfully installed hiera-file-1.1.0
3 gems installed
```

其次，创建一个`global.d`目录来存放文件，如清单 12-47 所示。

***清单 12-47***。为`file`后端创建目录结构

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# mkdir global.d
root@puppet-master-hiera-ubuntu:/etc/puppet/data# ls
defaults.yaml  dev.yaml  global.d  global.yaml  prod.yaml
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cd global.d/
root@puppet-master-hiera-ubuntu:/etc/puppet/data/global.d#
```

现在复制私有数据，如清单 12-48 和 12-49 所示。

***清单 12-48***。`openvpn`私钥

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data/global.d# cat openvpn.key
-----BEGIN RSA PRIVATE KEY-----
MIIBOgIBAAJBAK1PvMB2d3hpusQiLiE+CITS9o9Bya3Mo4fFADlNqocp8mkbTve6
XFM40QK6JQScNOISwyxlnamw9RozHyVQZXcCAwEAAQJBAIOx+7QkUVRmw00WzAbm
pIKJ7GGflClFP16EDE9+/P4HWbyyFhAl8f4pCE8D/RVQpgHuJRoECwHjLGPb8yev
1YECIQDX+ENiRazDPRKdAimoOCyPUON4zNebx/0KcCvOmavdHwIhAM1vV+PNF6mY
82GRYf7o5+s4AWaK72fMfe3V8qJSyxSpAiBJ0RE3BZmHIdi60YJrfMe+NGeLYnhP
Rou2haBzfRLBAQIgSzJndH4dHDpdVCh4O2ubgNEmShevHEqRCd7Xiq1NoskCIFBy
2d1c+mPqYP8Lo0PxIUbeRbX3JxeDq9JIyMN+2AMp
-----END RSA PRIVATE KEY-----
```

***清单 12-49***。`openvpn`证书

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data/global.d# cat openvpn.crt
-----BEGIN CERTIFICATE-----
MIIC0DCCAnoCCQCtVdpdbMLF6DANBgkqhkiG9w0BAQUFADCB7jELMAkGA1UEBhMC
V2UxHDAaBgNVBAgME2FyZSBxdWl0ZSBpbXByZXNzZWQxETAPBgNVBAcMCHRoYXQg
eW91MRowGAYDVQQKDBFhcmUgcmVhZGluZyB0aGlzLjEiMCAGA1UECwwZU2VyaW91
c2x5LCB0aGF0cyBhbWF6aW5nLjE9MDsGA1UEAww0WW91IHNob3VsZCBlbWFpbCB1
cyBhbmQgdGVsbCB1cyB0aGF0IHlvdSBmb3VuZCB0aGlzLjEvMC0GCSqGSIb3DQEJ
ARYga3J1bS5zcGVuY2VyK3Byb3B1cHBldEBnbWFpbC5jb20wHhcNMTMwOTEyMDA1
NjM5WhcNMjMwNjEyMDA1NjM5WjCB7jELMAkGA1UEBhMCV2UxHDAaBgNVBAgME2Fy
ZSBxdWl0ZSBpbXByZXNzZWQxETAPBgNVBAcMCHRoYXQgeW91MRowGAYDVQQKDBFh
cmUgcmVhZGluZyB0aGlzLjEiMCAGA1UECwwZU2VyaW91c2x5LCB0aGF0cyBhbWF6
aW5nLjE9MDsGA1UEAww0WW91IHNob3VsZCBlbWFpbCB1cyBhbmQgdGVsbCB1cyB0
aGF0IHlvdSBmb3VuZCB0aGlzLjEvMC0GCSqGSIb3DQEJARYga3J1bS5zcGVuY2Vy
K3Byb3B1cHBldEBnbWFpbC5jb20wXDANBgkqhkiG9w0BAQEFAANLADBIAkEArU+8
wHZ3eGm6xCIuIT4IhNL2j0HJrcyjh8UAOU2qhynyaRtO97pcUzjRArolBJw04hLD
LGWdqbD1GjMfJVBldwIDAQABMA0GCSqGSIb3DQEBBQUAA0EAYBUxl8+372+odv+P
pLq8r3c6lTMNHuz6Mzz/6kUz5F+QmZ/L8g3kVR2xXZtH9y/0BGtnukRUB8OznlVY
A9xbQw==
-----END CERTIFICATE-----
```

最后，让我们修改`hiera.yaml`，使其看起来像清单 12-50。

***清单 12-50***。将`file`后端添加到`hiera.yaml`

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat ../hiera.yaml
---
:backends:
  - yaml
  - file
:hierarchy:
  - defaults
  - %{clientcert}
  - %{environment}
  - global
:yaml:
  :datadir: /etc/puppet/data
:file:
  :datadir: /etc/puppet/data
:merge_behavior: deep
```

我们还应该执行几次查找，如清单 12-51 所示。

***清单 12-51***。使用`file`后端

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera openvpn.key
-----BEGIN RSA PRIVATE KEY-----
MIIBOgIBAAJBAK1PvMB2d3hpusQiLiE+CITS9o9Bya3Mo4fFADlNqocp8mkbTve6
...
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera openvpn.crt
-----BEGIN CERTIFICATE-----
MIIC0DCCAnoCCQCtVdpdbMLF6DANBgkqhkiG9w0BAQUFADCB7jELMAkGA1UEBhMC
...
```

为了形成一个完整的循环，我们现在可以重新审视 Puppet 类中的文件资源，并将它们改为清单 12-52 中展示的片段。

***清单 12-52***。`modules/openvpn/manifests/init.pp`文件

```
 file { '/etc/openvpn/openvpn.crt':
   ensure  => present,
   content => template('openvpn.crt'),
 }

 file { '/etc/openvpn/openvpn.key':
   ensure  => present,
   content => template('openvpn.key)',
 }
```

请注意参数已从`source`更改为`content`。我们已经成功地将私有数据文件移出了 Puppet。此外，由于使用了 Hiera，我们可以为生产环境和管理/后端环境设置不同的证书/密钥对。还要注意，用于`hiera-file`的`datadir`可以是任何目录；唯一不能做的是指定多个`datadir`。

当配置了多个后端和多个层次结构时，Hiera 通过迭代第一个后端的每个层次级别，然后迭代第二个后端的每个层次级别，以此类推，来查找键。

## JSON 后端

接下来我们将安装并使用 JSON 后端。一般来说，JSON 和 YAML 后端本质上是等价的，大多数站点应该选择其中一个并坚持使用。

首先，为 JSON 数据创建一个新目录，使其与 YAML 数据分开，如清单 12-53 所示。

***清单 12-53***。为 JSON 后端创建目录结构

```
root@puppet-master-hiera-ubuntu:/etc/puppet# mkdir json_data
root@puppet-master-hiera-ubuntu:/etc/puppet# cd json_data/
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data# ls
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data#
```

现在按照清单 12-54 中的指示安装 `hiera-json` Gem。

***清单 12-54***。安装 JSON 后端

```
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data# gem install hiera-json
Fetching: json-1.8.0.gem (100%)
Building native extensions.  This could take a while...
Fetching: hiera-json-0.4.0.gem (100%)
Successfully installed json-1.8.0
Successfully installed hiera-json-0.4.0
2 gems installed
```

接下来修改 `hiera.yaml`，如清单 12-55 所示。

***清单 12-55***。将 JSON 后端添加到 `hiera.yaml`

```
---
:backends:
  - yaml
  - file
  - json
:json:
  :datadir: /etc/puppet/json_data
```

接下来创建一个测试 JSON 文件，如清单 12-56 所示。其作用域、层次结构和合并行为与之前的 YAML 示例完全相同。

***清单 12-56***。`/etc/puppet/json_data/global.json` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data# cat global.json
{
    "group_restrict": "yes",
    "groups": [
       "admin",
       "dev",
       "hr"
    ],
    "openvpn_server": "vpn.pro-puppet.com",
    "max_conns": 45
}
```

你还可以使用 Hiera 中可用的变量进行字符串插值。代码清单 12-57 演示了其效果。

***代码清单 12-57***。`/etc/puppet/json_data/defaults.json` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data# cat defaults.json
{
    "banner": "Welcome to %{hostname}"
}
root@puppet-master-hiera-ubuntu:/etc/puppet/json_data# hiera banner hostname=puppet-master-hiera-ubuntu
Welcome to puppet-master-hiera-ubuntu
```

同样的行为也适用于 YAML 后端。建议你将数据目录纳入 Git 等版本控制系统进行管理。

## MySQL 后端

之前我们设置并使用了位于本地文件系统中的 Hiera 后端。现在，我们将以 MySQL 为例，介绍外部 Hiera 后端的使用方法。

首先，按照代码清单 12-58 所示安装 `hiera-mysql` Gem。请注意，为了成功安装该 Gem，你可能需要在系统上安装其他软件包。

***代码清单 12-58***。安装 MySQL 后端

```
root@puppet-master-hiera-ubuntu:/etc/puppet# gem install hiera-mysql
Building native extensions.  This could take a while...
Fetching: hiera-mysql-0.2.0.gem (100%)
Successfully installed mysql-2.9.1
Successfully installed hiera-mysql-0.2.0
2 gems installed
```

配置 MySQL 超出了本书的讨论范围，但我们将给出一个示例，其中包含运行在 `localhost` 上的 MySQL 服务器，数据库名为 `hiera`，用户名为 `puppet`，密码为 `puppet`，数据表为 `puppet`，数据如代码清单 12-59 所示。我们还将展示 `hiera.yaml` 的相关部分（代码清单 12-60）以及一个使用示例（代码清单 12-61）。

***代码清单 12-59***。MySQL `puppet` 表

```
mysql> select * from puppet;
+-------------------+-------------+
| hiera_key         | hiera_value |
+-------------------+-------------+
| database_password | hunter2     |
| ldap_password     | hunter3     |
| root_password     | hunter4     |
+-------------------+-------------+
3 rows in set (0.00 sec)
```

***代码清单 12-60***。添加 MySQL 后端

```
root@puppet-master-hiera-ubuntu:/etc/puppet# cat hiera.yaml
---
:backends:
  - yaml
  - file
  - json
  - mysql
  ...
:mysql:
  :host: localhost
  :user: puppet
  :pass: puppet
  :database: hiera
  :query: SELECT hiera_value FROM puppet WHERE hiera_key='%{key}'
:logger: console
```

***代码清单 12-61***。使用 MySQL 后端

```
root@puppet-master-hiera-ubuntu:∼# hiera database_password
hunter2
root@puppet-master-hiera-ubuntu:∼# hiera ldap_password
hunter3
```

MySQL 后端可以配置为按顺序执行多个查询以及设置其他选项。有关完整文档，请参阅 `https://github.com/crayfishx/hiera-mysql/blob/master/README.md`。

到目前为止，我们已经讨论了使用纯文本文件（YAML 和 JSON 后端）与 Hiera 配合的两种方式。我们还介绍了 `file` 后端，它用于传输任意内容的数据块。此外，我们还讨论了如何使用 MySQL 后端从外部数据源获取配置数据。接下来，我们将解决使用 `hiera-gpg` 后端保护磁盘数据安全的问题。该后端允许数据以加密形式存储在磁盘上，并在被馈送到 Puppet 主服务器之前，由 Hiera 后端实时进行 `gpg` 解密。

## gpg 后端

按照代码清单 12-62 所示安装 Gem。

***代码清单 12-62***。安装 GPG 后端

```
root@puppet-master-hiera-ubuntu:∼# gem install hiera-gpg
Fetching: gpgme-2.0.2.gem (100%)
Building native extensions.  This could take a while...
Fetching: hiera-gpg-1.1.0.gem (100%)
Successfully installed gpgme-2.0.2
Successfully installed hiera-gpg-1.1.0
```

2 gems installed

然后，按照代码清单 12-63 所示创建一个 `gpg` 密钥。确保你在 root 用户的 home 目录下执行以下操作。

***代码清单 12-63***。生成 `gpg` 密钥

```
root@puppet-master-hiera-ubuntu:∼# gpg --gen-key

gpg (GnuPG) 1.4.11; Copyright (C) 2010 Free Software Foundation, Inc.

This is free software: you are free to change and redistribute it.

There is NO WARRANTY, to the extent permitted by law.

gpg: directory `/root/.gnupg' created

gpg: new configuration file `/root/.gnupg/gpg.conf' created

gpg: WARNING: options in `/root/.gnupg/gpg.conf' are not yet active during this run

gpg: keyring `/root/.gnupg/secring.gpg' created

gpg: keyring `/root/.gnupg/pubring.gpg' created

Please select what kind of key you want:

   (1) RSA and RSA (default)

   (2) DSA and Elgamal

   (3) DSA (sign only)

   (4) RSA (sign only)

Your selection? 1

RSA keys may be between 1024 and 4096 bits long.

What keysize do you want? (2048) 4096

Requested keysize is 4096 bits

Please specify how long the key should be valid.

         0 = key does not expire

      <n>  = key expires in n days

      <n>w = key expires in n weeks

      <n>m = key expires in n months

      <n>y = key expires in n years

Key is valid for? (0) 3y

Key expires at Mon 12 Sep 2016 04:15:13 AM UTC

Is this correct? (y/N) y

You need a user ID to identify your key; the software constructs the user ID

from the Real Name, Comment and Email Address in this form:

    "Heinrich Heine (Der Dichter) <heinrichh@duesseldorf.de>"

Real name: Puppet Master <puppet@pro-puppet.com>

Invalid character in name

Real name: Puppet Master

Email address: puppet@pro-puppet.com

Comment: Hiera-gpg

You selected this USER-ID:

    "Puppet Master (Hiera-gpg) <puppet@pro-puppet.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o

You need a Passphrase to protect your secret key.

We need to generate a lot of random bytes. It is a good idea to perform

some other action (type on the keyboard, move the mouse, utilize the

disks) during the prime generation; this gives the random number

generator a better chance to gain enough entropy.

Not enough random bytes available.  Please do some other work to give

the OS a chance to collect more entropy! (Need 278 more bytes)

                           ..+++++

Not enough random bytes available.  Please do some other work to give

the OS a chance to collect more entropy! (Need 198 more bytes)

............+++++

gpg: /root/.gnupg/trustdb.gpg: trustdb created

gpg: key C5FBDE79 marked as ultimately trusted

public and secret key created and signed.

gpg: checking the trustdb

gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model

gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u

gpg: next trustdb check due at 2016-09-12

pub   4096R/C5FBDE79 2013-09-13 [expires: 2016-09-12]

      Key fingerprint = 2C1A F200 9434 B823 31AC  2176 4601 6C41 C5FB DE79

uid                  Puppet Master (Hiera-gpg) <puppet@pro-puppet.com>

sub   4096R/51B40164 2013-09-13 [expires: 2016-09-12]
```

密钥就绪后，我们可以使用代码清单 12-64 来填写 `hiera.yaml` 文件。

***代码清单 12-64***。向 `hiera.yaml` 添加 `gpg` 后端

```
---

:backends:

  - yaml

  - file

  - json

  - mysql

  - gpg

:gpg:

  :datadir: /etc/puppet/gpg_data
```

接下来，按照代码清单 12-65 所示创建数据目录。

***代码清单 12-65***。

# 为 GPG 后端创建数据目录

```
root@puppet-master-hiera-ubuntu:/etc/puppet# mkdir gpg_data

root@puppet-master-hiera-ubuntu:/etc/puppet# cd gpg_data/

root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# ls
```

然后创建一个包含一些数据的 `default.yaml` 文件（注意，稍后我们会将其删除），如清单 12-66 所示。

**清单 12-66.** `/etc/puppet/gpg_data/defaults.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# cat defaults.yaml

---

very_secure_password: P0nies!
```

现在我们来加密这个文件。首先，使用清单 12-67 中的命令获取八字符的 `short-keyid`。

**清单 12-67.** 显示 GPG `short-keyid`

```
root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# gpg --list-keys

/root/.gnupg/pubring.gpg

------------------------

pub   1024R/3309614B 2013-09-13 [expires: 2016-09-12]
```

uid                  Puppet Master (Hiera-gpg) <puppet@pro-puppet.com>

sub   1024R/1C969AEE 2013-09-13 [expires: 2016-09-12]

然后使用密钥 ID 加密该文件（清单 12-68）。

**清单 12-68.** 加密 YAML 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# gpg --encrypt -o defaults.gpg -r 3309614B defaults.yaml

root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# ls

defaults.yaml  defaults.gpg

root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# mv defaults.yaml ..

root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# hiera -d very_secure_password
```

在生产环境中，您应该完全移除 `defaults.yaml`，甚至可以进一步使用 `shred` 工具。`gpg` 命令行工具也可以从 `STDIN` 读取数据，因此您或许无需将未加密的数据写入磁盘。我们在清单 12-68 中只是将其移开，因为我们考虑到您可能需要对其进行调试。

现在，让我们在清单 12-69 中进行一次查找。

**清单 12-69.** 使用 `gpg` 后端

```
root@puppet-master-hiera-ubuntu:/etc/puppet/gpg_data# hiera -d very_secure_password

DEBUG: Fri Sep 27 00:48:37 +0000 2013: Hiera YAML backend starting ...

DEBUG: Fri Sep 27 00:48:37 +0000 2013: [gpg_backend]: Loaded gpg_backend

DEBUG: Fri Sep 27 00:48:37 +0000 2013: [gpg_backend]: Lookup called, key very_secure_password resolution type is priority

DEBUG: Fri Sep 27 00:48:37 +0000 2013: [gpg_backend]: GNUPGHOME is /root/.gnupg

DEBUG: Fri Sep 27 00:48:37 +0000 2013: [gpg_backend]: loaded cipher: /etc/puppet/gpg_data/defaults.gpg

DEBUG: Fri Sep 27 00:48:38 +0000 2013: [gpg_backend]: result is a String ctx #<GPGME::Ctx:0x7fb29caaedc0>

txt

---

very_secure_password: P0nies!

DEBUG: Fri Sep 27 00:48:38 +0000 2013: [gpg_backend]: GPG decrypt returned valid data

DEBUG: Fri Sep 27 00:48:38 +0000 2013: [gpg_backend]: Data contains valid YAML

DEBUG: Fri Sep 27 00:48:38 +0000 2013: [gpg_backend]: Key very_secure_password found in YAML document, Passing answer to hiera

DEBUG: Fri Sep 27 00:48:38 +0000 2013: [gpg_backend]: Assigning answer variable P0nies!
```

通过这种方式，可以将机密信息提交到 Git 仓库并共享，而不会泄露信息。还可以通过向 `-r` 标志添加更多密钥 ID 来将文件加密给多个密钥。最佳实践是：在每个 Puppet Master 上使用不同的密钥，并将文件加密给每个 Puppet Master，以及允许知晓这些机密的系统管理员的个人/工作密钥。

现在，让我们更深入地了解 Hiera 函数的调用。

## 深入理解 Hiera 函数

Hiera 在 Puppet 中作为一个函数使用。函数相关内容已在第 2 章中介绍过。

`hiera()` 函数具有一些更深层次的功能，我们将在下文中探讨。在 Puppet 内部，我们可以使用 `hiera()` 函数调用来执行 Hiera 查找，如清单 12-70 所示。

**清单 12-70.** 一个 Hiera 函数调用

```
class foo {

  $msg = hiera('msg')

  notify { $msg: }

}
```

`hiera()` 函数实际上接受三个参数。第一个参数是要查找的键。第二个参数是可选的，即在查找失败时使用的默认值。清单 12-71 展示了其用法。

**清单 12-71.** 带默认值的 Hiera 函数调用

```
class foo {

  $msg = hiera('msg', "lookup on key failed")

  notify { $msg: }

}
```

清单 12-72 使其更加具体。

**清单 12-72** 带默认值的 Hiera 函数示例

```
class ssh {

  $root_login = hiera('root_login', 'without-password')

  file { '/etc/ssh/sshd_config':

    ensure  => file,

    content => template('ssh/sshd_config.erb'),

  }

}
```

这里的 `ssh` 类在 Hiera 中查找有关如何处理 root 登录的规则（稍后由模板实现）；如果未找到针对该节点的规则，则默认为 `'without-password'`。为 Hiera 查找提供合理的默认值是不错的做法；默认情况下，如果没有默认值且 Hiera 查找失败，则会中止 Puppet 运行。中止发生在目录编译期间，即在应用任何资源之前。

`hiera()` 函数的第三个参数也是可选的；它是一个层级覆盖。这意味着您可以针对一次特定的查找，在层级列表的顶部插入一个层级。通常不建议使用此功能，因为它会降低可读性和预期行为的可预测性。

## 其他 Hiera 函数

除了 `hiera()` 函数之外，还有其他一些 Hiera 函数需要了解。`hiera_array()` 函数调用返回数组类型，并且能够使用在 `hiera.yaml` 中设置的任何合并行为；请注意，默认的 `hiera()` 函数调用无法执行合并，尽管它可以返回数组和哈希表。类似地，`hiera_hash()` 函数调用返回哈希类型，并且能够使用在 `hiera.yaml` 中设置的任何合并行为。这三个函数都接受与前文所述相同的参数。此外，还有一个 `hiera_include()` 函数，可用于包含类；我们将在“将 Hiera 用作 ENC”部分的一个更完整的示例中进行讨论。请注意，`hiera_array()` 和 `hiera_hash()` 会从多个层级找到的单个结果中创建数据类型。

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat defaults.yaml

---

foo: 'bar'

root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.yaml

---

foo: 'baz'

root@puppet-master-hiera-ubuntu:/etc/puppet/data# puppet apply -e '$foo = hiera_array("foo") notify { $foo: }'

Notice: Compiled catalog for puppet-master-hiera-ubuntu.green.gah in environment production in 0.21 seconds

Notice: baz

Notice: /Stage[main]//Notify[baz]/message: defined 'message' as 'baz'

Notice: bar

Notice: /Stage[main]//Notify[bar]/message: defined 'message' as 'bar'

Notice: Finished catalog run in 0.05 seconds
```

## 模块数据绑定

Hiera 在 Puppet 内部最重要的用途之一完全不涉及 `hiera()` 函数。这是一种称为“数据绑定”的技术，听起来比实际情况要可怕一些。数据绑定的概念仅仅意味着在 Puppet 中隐式地进行键查找。让我们看一下清单 12-73 中的参数化类。

**清单 12-73.** 模块数据绑定示例

```
class ssh(
  $root_login = 'without-password',
) {
  file { '/etc/ssh/sshd_config':
    ensure  => file,
    content => template('ssh/sshd_config.erb'),
  }
}
```

我们已看到此类作为列表 12-74 呈现。

**列表 12-74**。模块数据绑定的另一个示例

```
class ssh {
  $root_login = hiera('root_login', 'without-password')
  file { '/etc/ssh/sshd_config':
    ensure  => file,
    content => template('ssh/sshd_config.erb'),
  }
}
```

这两个类各有优点，但我们可以使用数据绑定来组合它们的功能。绑定数据意味着参数化类对其参数执行 `Hiera` 查找。这特别有用，因为它消除了类只为了将参数传递给其他类而必须接受参数的需求。

列表 12-75 提供了一个非常简单的示例。

**列表 12-75** 模块数据绑定的第三个示例

```
root@puppet-master-hiera-ubuntu:/etc/puppet# cat modules/science/manifests/init.pp
class science(
  $param1 = 'default in module',
  $param2 = 'default in module',
  $param3 = 'default in module',
){
  notify { "param1: ${param1}": }
  notify { "param2: ${param2}": }
  notify { "param3: ${param3}": }
}

root@puppet-master-hiera-ubuntu:/etc/puppet# cat manifests/site.pp
class { 'science':
  param3 => 'passed in',
}

root@puppet-master-hiera-ubuntu:/etc/puppet# cat data/defaults.yaml
---
science::param2: 'looked up in hiera'
```

那么这一切意味着什么呢？首先，我们有一个接受三个参数的类，所有参数在模块中都有默认值。其次，我们有一个类实例化块，它特别覆盖了一个参数的默认值。第三，我们有一个 `Hiera` 数据条目 `science::param2: 'looked up in Hiera'`。这种特殊的 `Hiera` 语法是模块数据绑定的一部分。`science::` 部分对数据进行命名空间化，并告诉 `Puppet` 我们正在为 `science` 类定义一个变量。`param2` 部分是被作为参数传递给类的变量名。

那么会发生什么？优先级顺序从高到低如下：

1.  显式传递的参数
2.  `Hiera` 数据绑定
3.  模块默认值

列表 12-76 显示了输出。

**列表 12-76**。应用来自列表 12-73 的模块数据绑定示例

```
root@puppet-master-hiera-ubuntu:/etc/puppet# puppet apply manifests/site.pp
Notice: Compiled catalog for puppet-master-hiera-ubuntu.green.gah in environment production in 0.14 seconds
Notice: param2: looked up in hiera
Notice: /Stage[main]/Science/Notify[param2: looked up in hiera]/message: defined 'message' as 'param2: looked up in hiera'
Notice: param3: passed in
Notice: /Stage[main]/Science/Notify[param3: passed in]/message: defined 'message' as 'param3: passed in'
Notice: param1: default in module
Notice: /Stage[main]/Science/Notify[param1: default in module]/message: defined 'message' as 'param1: default in module'
Notice: Finished catalog run in 0.04 seconds
```

## Hiera 示例

接下来，让我们考虑一个使用 `Hiera` 数据控制配置的更大示例。在列表 12-77 中，我们看到一个来自 `openstack-infra` Puppet 清单的节点定义。

**列表 12-77**。来自 Openstack 清单的节点定义

```
node 'review.openstack.org' {
  class { 'openstack_project::review':
    github_oauth_token              => hiera('gerrit_github_token'),
    github_project_username         => hiera('github_project_username'),
    github_project_password         => hiera('github_project_password'),
    mysql_password                  => hiera('gerrit_mysql_password'),
    mysql_root_password             => hiera('gerrit_mysql_root_password'),
    email_private_key               => hiera('gerrit_email_private_key'),
    gerritbot_password              => hiera('gerrit_gerritbot_password'),
    ssl_cert_file_contents          => hiera('gerrit_ssl_cert_file_contents'),
    ssl_key_file_contents           => hiera('gerrit_ssl_key_file_contents'),
    ssl_chain_file_contents         => hiera('gerrit_ssl_chain_file_contents'),
    ssh_dsa_key_contents            => hiera('gerrit_ssh_dsa_key_contents'),
    ssh_dsa_pubkey_contents         => hiera('gerrit_ssh_dsa_pubkey_contents'),
    ssh_rsa_key_contents            => hiera('gerrit_ssh_rsa_key_contents'),
    ssh_rsa_pubkey_contents         => hiera('gerrit_ssh_rsa_pubkey_contents'),
    lp_sync_key                     => hiera('gerrit_lp_sync_key'),
    lp_sync_pubkey                  => hiera('gerrit_lp_sync_pubkey'),
    lp_sync_consumer_key            => hiera('gerrit_lp_consumer_key'),
    lp_sync_token                   => hiera('gerrit_lp_access_token'),
    lp_sync_secret                  => hiera('gerrit_lp_access_secret'),
```

Openstack 基础设施团队可以将这些 `Puppet` 清单公开，因为节点定义或 `Puppet` 清单/模块中不再有任何秘密数据。所有这些数据都通过节点定义中的 `hiera()` 调用传入。Openstack-infra 不会向公众分享他们的 `Hiera` 数据。

同时请注意这里的 `Puppet` 编码模式，其中包含了许多参数的单体类 `openstack::review` 被引入。这个角色类将触发任何“完成任务”的类（有时称为配置文件或砖块类），以便创建 `MySQL` 数据库和设置 `Apache`。定义要将哪些参数传递给这些砖块模块的逻辑在 `openstack::review` 类中执行。

`sysadmins` 键正在被查找，并意味着它是一个数组类型。Openstack 将此变量传递几次，然后使用它在每个节点上的 `Exim` 配置中设置 `root@` 电子邮件别名。

## `create-resources()` 函数

如果 `sysadmins` 键返回一个哈希（字典）呢？让我们看看这在列表 12-78 中可能是什么样子。

**列表 12-78**。`global.yaml` 中的系统管理员哈希

```
root@puppet-master-hiera-ubuntu:/etc/puppet# cat data/global.yaml

---

sysadmins:

  'spencer':

    uid: 1861

    gid: 300

    groups: root

  'william':

    uid: 11254

    gid: 300

    groups: root
```

现在让我们在列表 12-79 中使用 `Hiera` 命令行工具确认行为。

**列表 12-79**。系统管理员哈希的 Hiera 查找

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera sysadmins

{"spencer"=>{"uid"=>1861, "groups"=>"root", "gid"=>300}, "william"=>{"uid"=>11254, "groups"=>"root", "gid"=>300}}
```

现在我们可以使用名为 `create_resources()` 的函数从这个哈希生成 `Puppet` 资源，如列表 12-80 所示。

**列表 12-80**。`create_resources` 示例

```
$sysadmins = hiera('sysadmins')

create_resources(user, $sysadmins)
```

清单 12-81 展示了输出结果。

**清单 12-81**。应用清单 12-80 中的 `create_resources` 示例

```
root@puppet-master-hiera-ubuntu:/etc/puppet# puppet apply create_resources.pp

Notice: Compiled catalog for puppet-master-hiera-ubuntu.green.gah in environment production in 0.11 seconds

Notice: /User[spencer]/ensure: created

Notice: /User[william]/ensure: created

Notice: Finished catalog run in 0.32 seconds
```

### Hiera 作为 ENC（外部节点分类器）

Hiera 可以通过使用 `hiera_include` 函数作为外部节点分类器。让我们看看具体实现方式。记住，我们的层次结构如清单 12-82 所示。

**清单 12-82**。`hiera.yaml` 中的默认层次结构

```
:hierarchy:

  - defaults

  - %{clientcert}

  - %{environment}

  - global
```

我们尚未使用 `%{clientcert}`。该变量是 Puppet agent 端证书的通用名称字段，同时也在节点定义中使用。我们可以在这里使用 `%{clientcert}` 来将每个节点的配置放入 Hiera。清单 12-83 展示了具体内容。

**清单 12-83**。用于 ENC 的 Hiera 示例文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.yaml

---

classes:

  - sudo

  - ssh

  - updates

root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat server01.yaml

---

classes:

  - ldap

root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat server02.yaml

---

classes:

  - postgres
```

让我们使用命令行工具来探究这些数据的行为。请注意，我们在 Hiera 中使用了 `-a` 标志来强制进行数组查找和数组合并行为，如清单 12-84 所示。

**清单 12-84**。使用 Hiera 作为 ENC

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a classes clientcert=server00

["sudo", "ssh", "updates"]

root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a classes clientcert=server01

["ldap", "sudo", "ssh", "updates"]

root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a classes clientcert=server02

["postgres", "sudo", "ssh", "updates"]
```

这里我们可以看到，某些类被应用于所有机器；如果某台机器匹配了另一个 Hiera 查找，它就会获得这些类的并集。

最后，让我们演示在清单中的使用。清单 12-85 包含了整个基础设施的 `site.pp` 文件。

**清单 12-85**。使用 Hiera 作为 ENC 时的 `site.pp`

```
node default {

  hiera_include('classes')

}
```

我们可以在清单 12-86 的 Puppet 运行中看到其行为。

**清单 12-86**。应用清单 12-85 中的 `site.pp`

```
root@puppet-master-hiera-ubuntu:/etc/puppet# puppet apply manifests/site.pp

Notice: Compiled catalog for puppet-master-hiera-ubuntu.green.gah in environment production in 0.17 seconds

Notice: using sudo class

Notice: /Stage[main]/Sudo/Notify[using sudo class]/message: defined 'message' as 'using sudo class'

Notice: using updates class

Notice: /Stage[main]/Updates/Notify[using updates class]/message: defined 'message' as 'using updates class'

Notice: using ssh class
```

Notice: `/Stage[main]/Ssh/Notify[using ssh class]/message`: defined `message` as `using ssh class`

如何通过这种方法对类进行参数化？我们会回退到使用模块数据绑定，如清单 12-87 所示。

**清单 12-87**. 使用 Hiera ENC 进行参数化类

```
root@puppet-master-hiera-ubuntu:/etc/puppet# cat data/server01.yaml

---

classes:

  - ldap

  - mysql

mysql::password: 'changeme'
```

```
这将为`mysql`类的`password`参数设置值`changeme`，且仅针对`server01`节点。

### Hiera-2

最后，让我们简要地看一下 Hiera 的未来。在撰写本文时，Puppet 3.3.0 刚刚发布。该版本包含 Hiera-2 的实验性版本。Hiera-2 将 Hiera 数据引入模块内部。因此，公共模块可以与其配置一起嵌入 Hiera 中共享，从而避免被广泛批评的`params.pp`模式。您现在就可以按照`https://github.com/pro-puppet/puppet-module-startrek`上的说明开始使用此实验性功能。

## 总结

在本章中，我们介绍了 Hiera 工具。我们引入了将数据与代码分离的理念。您学习了如何安装 Hiera 以及如何将 Hiera 反向移植到您的 Puppet 2.7 基础设施中。您学习了如何配置`hiera.yaml`文件；随后您熟悉了编写数据文件和使用 Hiera 命令行工具的方法。您了解了 Hiera 的层次化行为及其强大之处。您学习了 Hiera 中简单字符串之外的数据结构，以及如何合并模式来构建它们。

然后我们讨论了用于存储 Hiera 数据的一系列后端：`YAML`和`JSON`用于简单存储，`file`用于存储原始文件，`MySQL`用于与现有 CMDB 交互，以及`gpg`用于加密磁盘上的配置。我们未涉及的是编写您自己的 Hiera 后端，这超出了本书的范围。对于熟练的 Ruby 程序员来说，这个过程相对简单。目前，最好的资源是现有后端的源代码。其中大多数代码行数不超过 200 行。

接下来，我们讨论了`hiera()`函数的其他可选参数：`default`和`override`。`default`选项比`override`参数有用得多。然后我们讨论了其他相关的 Hiera 函数。

之后，我们讨论了模块数据绑定，这是 Hiera 中最重要的概念之一。最后，我们展示了一些在 Puppet 清单中使用 Hiera 的示例。

## 资源

-   Hiera 主页：`http://projects.puppetlabs.com/projects/hiera`
-   Hiera 错误跟踪器：`http://projects.puppetlabs.com/projects/hiera/issues`
-   Hiera 源码：`https://github.com/puppetlabs/hiera`
-   Puppet Labs Hiera 文档：`http://docs.puppetlabs.com/hiera/1/index.html`
-   JSON 后端：`https://github.com/puppetlabs/hiera-json`
-   `gpg`后端：`https://github.com/crayfishx/hiera-gpg`
-   `file`后端：`https://github.com/adrienthebo/hiera-file`
-   MySQL 后端：`https://github.com/crayfishx/hiera-mysql`
-   数据绑定：`http://docs.puppetlabs.com/puppet/3/reference/release_notes.html#automatic-data-bindings-for-class-parameters`
-   更多关于数据绑定的信息：`http://docs.puppetlabs.com/hiera/1/puppet.html#automatic-parameter-lookup`
-   Hiera-2：`https://github.com/pro-puppet/puppet-module-startrek`
-   模块中的数据：`https://github.com/hlindberg/misc-puppet-docs/blob/master/data-in-modules.md`

# 索引

![images](img/sq.jpg)  A, B

-   ActiveMQ
-   自动签名模式

![images](img/sq.jpg)  C

-   自定义 facts
    -   外部 facts
    -   可执行 facts
    -   结构化 facts
    -   Puppet 配置
        -   facts/plugins 目录
        -   lib 目录
        -   模块
        -   pluginsync.setting 配置
        -   puppet.conf 文件
        -   测试 facts
            -   [home fact](#9781430260400_Ch10.xhtml#cXXX.

-   `lib/ruby/facter`
-   `writing facts`
-   `case statements`
-   `complex fact`
-   `confine statement`
-   `Facter.add` 方法
-   `Facter` 方法
-   `operatingsystem` 事实
-   `osfamily` 事实
-   自定义函数
-   `fail` 函数
-   `hexdigest` 方法
-   `lookupvar` 函数
-   `newfunction` 方法
-   Puppet 配置
-   `lib` 目录
-   `pluginsync` 设置
-   `split` 函数
-   `pluginsync`
-   `template` 函数
-   编写函数
-   `validate_array`
-   `validate_bool`
-   `validate_hash`
-   自定义提供器
-   `httpauth` 提供器
-   `ensurable` 方法
-   `exists?` 方法
-   `flush` 方法
-   Webrick 库
-   Puppet 配置
-   `lib` 目录
-   `pluginsync` 设置
-   `repo` 类型
-   `shells` 提供器
-   `cron` 类型
-   `default_target` 变量
-   `desc` 方法
-   `ensure` 属性
-   创建 subversion 提供器
-   `create` 方法
-   `delete` 方法
-   `ensurable` 语句
-   `exists?` 方法
-   `fileutils`
-   Git 工具
-   测试
-   HTTPAuth 类型
-   `pluginsync`
-   自定义类型
-   `httpauth` 类型
-   `defaultto` 方法
-   `ensurable` 方法
-   `newvalues`
-   `validate` 方法
-   `isnamevar` 方法
-   Puppet 配置
-   `lib` 目录
-   `pluginsync` 设置
-   `repo` 类型
-   `shells` 类型
-   `default_target` 变量
-   `ensurable` 语句
-   `target` 参数
-   测试
-   HTTPAuth 类型
-   `pluginsync`
-   类型创建
-   `ensurable` 语句
-   `isnamevar` 方法
-   `lib/puppet/type` 目录
-   `munge` 钩子
-   `path` 参数
-   `repo` 类型
-   `source` 参数
-   `validate` 钩子

## D

-   Debian 软件包 (DEB)
-   开发与部署（*另请参阅* 环境）
-   命令与模式操作
-   清单文件
-   `printf`
-   测试 Puppet 行为
-   前台 Puppet 主服务器
-   布局
-   输出
-   `puppet agent` 命令
-   清单文件
-   GitHub
-   `modulepath`
-   模块测试环境
-   `noop` 模式
-   Puppet 模块
-   `ssh` 类
-   `stdlib` 模块
-   测试自动依赖
-   概述
-   Vagrant（*参见* Vagrant）

## E

-   环境
-   分支与合并
-   裸仓库
-   优势
-   中央仓库
-   个人变更
-   需求
-   创建克隆
-   配置 Puppet 环境
-   开发环境
-   `example.com` pty 网络
-   外部模块
-   Git 分支（动态环境）（*参见* Git 分支（动态环境））
-   模块维护
-   填充
-   测试
-   导出资源
-   负载均衡工作节点
-   Apache 配置
-   `BalanceMember` 语句
-   `balancermember` 资源
-   `conf.d.members` 目录
-   前端配置
-   HTTP 工作节点
-   `Include` 语句
-   `nagios_service` 资源
-   `check_command` 参数
-   `nagios_host` 资源
-   `nagios::monitor` 类
-   `nagios::target` 类
-   `ping` 命令
-   SSH 公钥主机
-   `host_aliases` 参数
-   `known_hosts` 文件
-   `puppet agent`
-   `ssh::hostkeys` 类
-   `sshkey` 资源
-   `ssh::knownhosts` 类

161c) `外部节点载体（ENC）` `外部节点分类（ENC）` `后端节点分类器` `MySQL 数据库` `SQL 语句` `YAML 数据` `配置节点` `external_nodes` `node_terminus` `puppet.conf` `puppet_node_classifier` `Foreman` `Google` `覆盖节点配置` `基于 Perl 的节点分类器` `libyaml-perl 软件包` `perl-YAML 软件包` `Ruby 节点分类器` `生产环境` `puppetserver 变量` `YAML 哈希` `Shell 脚本` `节点声明` `puppet_node_classifier` `$puppetserver` `简单节点分类器` `YAML` `database.yml` `缩进与语法` `参数化类` `三个连字符（-）` `YAML 文档` `YAML 哈希` `Zynga` ![images](img/sq.jpg) F `Facter 软件包` `Foreman` `配置` `连接客户端` `下钻` `主机页面` `PuppetCA` `导入数据` `Puppet 类` `Puppet 主服务器` `安装` `Debian 软件包（DEB）` `禁用 TFTP` `生成的文件` `PuppetDB 安装` `RedHat 软件包（RPM）` `运行 Puppet 主服务器` `保存并退出` `欢迎页面` `报告` `事件节点` `事件报告` `搜索事实` `使用 ENC` `添加类` `参数化类` ![images](img/sq.jpg) G `Git 分支（动态环境）` `中央仓库` `Git 钩子` `Hiera 配置` `puppet.conf 文件` `工作流程` ![images](img/sq.jpg) H `Hiera` `后端` `文件后端` `gpg 后端` `JSON 后端` `manifests/init.pp 文件` `MySQL 后端` `openvpn 模块` `命令行工具` `复杂层次结构` `动态层次结构` `探索层次结构` `hiera 查找` `puppet 中的 hiera 查找` `syslog_server` `结合 puppet 使用 syslog_server` `YAML 数据文件` `配置` `数据目录` `hiera.yaml 文件` `create-resources() 函数` `数据结构` `数组合并` `哈希合并` `返回数据` `外部节点分类器（ENC）` `函数` `hiera_array() 函数` `hiera() 函数` `hiera_hash() 函数` `hiera_include() 函数` `ssh 类` `Hiera-2` `安装` `列出软件包` `模块数据绑定` `mysql::db` `抽象参数` `db_password` `hiera() 函数` `Openstack 清单` `分层数据存储。*参见* Hiera` `主机。*另请参见* 模块` `安装` `集成和引导（Kickstart 文件）` `网络` `节点配置（*参见* 节点配置）` `操作系统` `特定角色的应用程序` ![images](img/sq.jpg) I、J、K `幂等性` `继承` `安装` `代理和主服务器` `Apple Mac OS X` `命令行` `facter 安装` `Mac OSX pkg 文件` `验证` `BIG-IP F5 设备` `Debian` `Microsoft Windows` `MSI 文件，图形` `使用 PowerShell` `OpenIndiana` `其他平台` `puppetmaster 软件包` `Red Hat Enterprise Linux（RHEL）` `EPEL 仓库` `facter 软件包`

# 索引

## 8c
- puppet 实验室仓库
- puppet 包
- RubyGems
- solaris 10 和 10–11
- 源码压缩包
- ubuntu
- ![images](img/sq.jpg)  L
  - LDAP 服务器分类
  - 安装 Ruby 库
  - ruby-ldap 包
  - 源码包
  - openLDAP 服务器
  - puppet.conf 配置
  - 基础节点
  - dapport 选项
  - 环境属性
  - ipHostNumber 属性
  - ldapbase 选项
  - ldappassword 选项
  - LDAP 模式
  - ldapserver 选项
  - ldapuser 选项
  - LDIF 节点
  - node_terminus 选项
  - parentnode 属性
  - puppetclass 属性
  - puppetClient
  - puppetvar 属性
  - puppet 模式文档
  - include 语句
  - openLDAP 服务器
  - slapd.conf 配置
  - 存储节点配置
- 轻量级目录访问协议
- 负载均衡多个 Puppet 主节点
  - 配置
    - Apache 设置工作正常
    - 创建目录
    - passenger.conf
    - puppetmaster_proxy.conf 文件
    - puppetmaster_worker_1.conf 文件
    - 工作进程
    - 前端虚拟主机
    - 基于 HTTP 的 Web 服务
    - 概述
  - 测试
    - Apache 前端负载均衡器错误
    - 禁用后端工作进程
    - 启用两个工作进程
    - 前端日志记录
    - passenger-status 命令
    - Puppet 日志
    - puppetmaster.conf 文件
    - Puppet 代理组
    - 请求日志
    - 重启 Apache 并检查
    - 重启 httpd
    - 工作进程并测试 Puppet
    - 工作进程日志记录
- ![images](img/sq.jpg)  M
  - 邮件传输代理
  - 清单
  - Marionette Collective
    - 寻址主机，元数据
      - 运行 mco package install
      - 运行 mco service restart
      - 服务和包插件
    - 代理插件
      - 安装
      - NRPE
      - 运行 mco facts
      - 运行 mco find
      - 运行 mco help
      - 运行 mco puppet runonce
      - 运行 mco puppet status
      - 运行 mco puppet summary
    - 命令与控制工具
    - 在 GitHub 上
    - 安装与配置
      - 代理角色
      - 证书
      - 客户端节点
      - mcollective 守护进程
      - mco-master 节点
      - 权限
      - 测试
      - 通过 puppet 模块
      - 使用 RabbitMQ
    - 消息传递架构
    - 发布/订阅消息技术
    - STOMP
  - Microsoft Windows
    - MSI 文件，图形界面
    - 使用 PowerShell
  - 模型
    - 客户端-服务器模型
    - 配置/声明式语言
    - 资源抽象层
    - 事务层
  - 模块
    - Apache 和网站
      - Apache 定义
      - 自动加载
      - ERB 模板
      - 布局
      - VirtualHost 配置文件
      - VirtualHost 模板
      - 网站
    - 文件结构
    - 函数
    - init.pp
    - 管理 SSH
      - 链式存在
      - 目录结构
      - ssh
      - 存根 ssh 类
    - mysql 模块
      - 审计模式
      - 模块结构
      - mysql
    - postfix
      - 文件目录
      - postfix
      - require 函数
    - puppet
      - puppet
      - 结构
    - sudo 模块
    - 模板
    - 版本控制系统（*参阅* 版本控制系统）
- ![images](img/sq.jpg)  N, O
  - Nagios 远程插件执行器插件
  - 网络时间协议
  - 节点配置
    - [默认节点](#9781430260400_Ch02.xhtml#cXXX.

-   外部来源
-   继承
-   节点定义
-   Puppet 风格指南
-   相似主机
-   变量作用域
-   类继承
-   概念
-   声明式语言
-   参数化类
-   作用域
-   `ssh` 类
-   ![images](img/sq.jpg) P, Q
-   包类型
-   处理器
-   http 报告处理器
-   日志报告处理器
-   守护进程工具
-   syslogfacility 选项
-   puppetdb 报告处理器
-   报告配置
-   rrdgraph 报告处理器
-   `rrddir` 目录
-   `rrdtools` 包
-   RubyRRDtool
-   存储报告
-   tagmail 报告处理器
-   puppet.conf 配置
-   tagmail.conf 文件
-   标签映射配置
-   Puppet
-   3.1.x 版本
-   注意事项
-   组件
-   定义
-   外部节点分类（ENC）
-   防火墙配置
-   首次代理连接
-   node1.pro-puppet.com
-   puppetca 二进制文件/puppet cert
-   服务器选项
-   签名选项
-   测试选项
-   waitforcert
-   INI 风格配置
-   安装（*参见* 安装）
-   LDAP 服务器分类
-   主配置段
-   模型
-   客户端-服务器模型
-   配置/声明式语言
-   资源抽象层
-   事务层
-   节点定义
-   Puppet 主服务器
-   site.pp 文件
-   存储节点信息
-   sudo 模块
-   目录
-   文件分桶
-   files 目录
-   init.pp 文件
-   元参数
-   模块路径
-   MTA
-   noop 模式
-   `$::osfamily` 事实
-   结构
-   sudo 类
-   Puppet 与 Facter
-   自定义事实（*参见* 自定义事实）
-   自定义类型，开发（*参见* 自定义类型）
-   FACTER_datacenter
-   函数，开发（*参见* 自定义函数）
-   提供者，开发（*参见* 自定义提供者）
-   Puppetboard
-   仪表盘 *参见* (*参见* Puppet DB)
-   未来进展
-   安装
-   Puppet 配置
-   过期陈旧资源
-   PuppetDB
-   puppet node 命令
-   导出配置与存储配置
-   puppetdb 类
-   puppetdb 日志
-   Puppet 主服务器
-   导出的资源
-   存储的配置
-   虚拟资源
-   Puppet 控制台
-   Foreman
-   连接客户端
-   导入数据
-   安装
-   报告
-   搜索事实
-   使用 ENC
-   Puppetboard
-   仪表盘（*参见* Puppet DB）
-   未来进展
-   安装
-   Puppet 企业控制台
-   添加类
-   连接 PE 代理
-   安装
-   库存服务
-   实时管理
-   Puppet DB
-   事实
-   节点
-   查询
-   报告
-   Puppet Forge
-   生成模块
-   克隆的骨架
-   demoapp 模块
-   生成动作
-   params.pp 文件
-   puppet apply
-   puppet module 工具
-   puppet librarian
-   apache 模块
-   librarian-puppet init
-   librarian-puppet install
-   Puppetfile.lock
-   puppetlabs/stdlib
-   puppet-lint
-   puppetlabs/rsync 模块
-   puppet-lint.rc
-   Puppet 模块命令
-   Puppet 模块，Geppetto
-   重复属性
-   导出模块 I
-   导出模块 II
-   导入项目
-   无效属性

-   `standalone application`
-   `tool tips`
-   `validate_bool`
-   `r10K`
-   `configuration`
-   `deploy command`
-   `GitHub`
-   `gitignore`
-   `Git repository`
-   `librarian-puppet`
-   `modules directory`
-   `RubyGems`
-   `support dynamic environment`
-   `search and install modules`
-   `mysql::db provider`
-   `MySQL module`
-   `mysql::server class`
-   `puppet module`
-   `README.md file`
-   `search command`
-   `testing modules`
-   `Puppet master`

![images](img/sq.jpg)  R
-   `RabbitMQ`
-   `Red Hat Enterprise Linux (RHEL)`
-   `EPEL repositories`
-   `facter package`
-   `puppet labs repository`
-   `puppet package`
-   `RubyGems`
-   `RedHat packages (RPM)`
-   `Reporting puppet`
-   `configuration`
-   `puppet.conf configuration`
-   `puppet master`
-   `report directory`
-   `reportdir option`
-   `store reports`
-   `custom reporting`
-   `HTTP report processor`
-   `Puppet::Reports.register_report method`
-   `reportdir configuration`
-   `reports configuration`
-   `require puppet`
-   `self.host method`
-   `self.logs method`
-   `self.metrics method`
-   `YAML files`
-   `GitHub page`
-   `transcation report`
-   `events`
-   `log messages`
-   `metrics`
-   `Ruby`
-   `YAML file`
-   `Reporting processors`

![images](img/sq.jpg)  S
-   `Scale Puppet`
-   `anycast`
-   `Apache and Passenger`
-   `configuration file`
-   `Debian/Ubuntu LTS`
-   `enterprise Linux`
-   `installation`
-   `server name`
-   `CA worker configuration`
-   `configure Apache`
-   `endpoint certificates`
-   `HA configuration`
-   `sync CA data-CA hosts`
-   `testing`
-   `certificate requests`
-   `CA worker configuration`
-   `hot standby`
-   `hot standby CA worker`
-   `HTTPS load balancing`
-   `primary CA directory`
-   `DNS round robin`
-   `DNS SRV records`
-   `identification`
-   `load-balancing multiple Puppet masters (*see* Load-balancing multiple Puppet masters)`
-   `masterless Puppet`
-   `measuring performance`
-   `splay time`
-   `strategies`
-   `TCP load balancer`
-   `testing (Apache)`
-   `Splay time`
-   `STOMP (Simple Text-Oriented Messaging Protocol)`
-   `Sudo module`
-   `catalog`
-   `file bucketing`
-   `files directory`
-   `init.pp file`
-   `metaparameter`
-   `module path`
-   `MTA`
-   `noop mode`
-   `$::osfamily fact`
-   `structure`
-   `sudo class`

![images](img/sq.jpg)  T, U
-   `Testing modules`
-   `rspec-puppet`
-   `collectd class`
-   `contain_package function`
-   `file_line resource`
-   `fixtures.yml file`
-   `Gemfile`
-   `pdxcat/collectd module`
-   `puppetlabs_spec_helper gem`
-   `purge_config parameter`
-   `raise_error check`
-   `Rakefile`
-   `spec_helper library`
-   `with_content file`
-   `rspec-system`
-   `collectd module`
-   `gitignore file`
-   `nodeset.yml file`
-   `puppetlabs_spec_helper gem`
-   `RSPEC_DESTROY variable`
-   `TravisCI`
-   `Markdown build image`
-   `README.md`
-   `rspec-puppet tests`
-   `travis.yml file`

![images](img/sq.jpg)  V
-   `Vagrant`
-   `booting box`
-   `configuring Puppet`
-   `destroying and re-creating`
-   `initial setup`
-   `overall pattern`
-   `testing Puppet`
-   `Version control system (VCS)`
-   `gitignore`
-   `Git package`
-   `Red Hat and Ubuntu`

sudo 模块    Vim 包    虚拟资源  
声明错误    声明与实现  
accounts::virtual 类    `realize()` 函数  
实现飞船运算符    webapp 类  
重复资源    mysql 类  
已指定参数集合    `realize()` 函数  
实现飞船运算符    `realize()` 函数  
webapp 包    关系链式语法  
apache 账户    箭头关系语法  
参数    语法箭头  
波浪箭头    资源声明  
飞船语法    webapp 类  

![images](img/sq.jpg)  W, X  
等待证书  

![images](img/sq.jpg)  Y, Z  
Yet ain’t 标记语言 (YAML)
```