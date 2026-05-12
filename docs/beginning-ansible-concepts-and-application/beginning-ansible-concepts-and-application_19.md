# 5. 内置模块：Ansible 模块

在前面的章节中，我们已经使用了一些简单的模块，即：使用 `hostname` 设置服务器的主机名，使用 `apt` 安装 nginx，使用 `shell` 执行任意命令，以及使用 `copy` 将配置文件推送到服务器。我们已经了解了如何调用模块并传入参数，这些参数告诉模块我们希望实现的目标。

现在，我们将深入探讨 Ansible 模块，以展示这些简单的概念如何通过使用各种参数转化为强大的力量——单个模块可以实现多种结果。我们可以用多种方式解释这些结果，有些结果甚至会影响整个剧本的成败。

我们已经通过两种不同的方式使用了模块：通过 Ansible 的 ad hoc 命令和通过在剧中定义一个任务。Ad hoc 命令非常适合针对一组主机运行单个模块，但它不提供可重复性；因此，现在我们将专注于将模块定义为剧本中的任务——因为这将占据我们 Ansible 使用的大部分场景。

Ansible 出厂即包含许多模块，其中一些常见的列在表 5-1 中，每个模块都旨在做好一件事。它们差异很大，由不同的个人和团队编写。你也可以编写自己的模块。它们可以用任何语言编写（虽然 Python 通常是首选语言）。它们可以实现你能想象到的任何针对主机的操作——无论是 Linux 服务器还是网络交换机。然而，所有 Ansible 模块都有几个共同特性：

1.  它们的参数应该是声明式的。
2.  它们的操作应该是幂等的。
3.  它们的输出应始终一致且能被 Ansible 理解。

有了这三个属性，模块就能无所不能。

表 5-1 描述了一些在 Ansible 学习之旅中可能会用到的重要模块，让你对可用模块的广度有所了解。

**表 5-1** 常用 Ansible 模块

| 模块 | 描述 |
| --- | --- |
| `Apt`/`yum` | 指示包管理器安装、卸载或升级软件包 |
| `Copy` | 将文件从 Ansible 控制节点复制到远程主机 |
| `Fetch` | 将文件从远程主机复制到 Ansible 控制节点 |
| `File` | 创建或删除文件、目录和链接；更改所有者和权限 |
| `Git` | 管理 git 仓库克隆，拉取更改，检出分支 |
| `Iptables`/`ufw` | 管理支持 iptables 或 ufw 的 Linux 服务器上的防火墙规则 |
| `Reboot` | 重启远程主机，支持超时和自定义消息 |
| `Service`/`systemd` | 通过大多数 Linux 服务管理器启动、停止、重启、启用和禁用服务 |
| `User` | 管理远程 Linux 主机上的用户账户 |
| `Wait_for` | 在继续执行剧本之前等待某事发生，例如超时或某个文件存在 |

## 模块从何而来？

由于 Ansible 是一个拥有非常活跃社区的开源项目，许多模块由不同的人群开发。有些是 Ansible 核心模块，意味着它们由 Ansible 工程团队自己编写，并且通常保证在未来保持向后兼容。其他模块，例如 `hostname`，是社区模块，意味着它们由 Ansible 社区创建和维护。随着 Ansible 规模的急剧增长，并被红帽公司纳入旗下（其在 Ansible 之上提供各种支持服务），这种区别变得重要起来。

大多数情况下，你可能无需担心这种区别，但在某些情况下，它未来可能会变得重要。如果你在需要严格安全合规性的环境中工作，或者已经与红帽签订了 Ansible 支持合同，那么你更可能坚持使用核心和认证模块。如果社区模块出现问题，你的问题得到快速响应的可能性就要小得多，你将依赖于那些本职工作并非 Ansible 的、非常聪明的个人，他们尽其所能提供帮助。



## 探索 `apt` 模块

让我们聚焦于一个模块，看看如何通过传递给它的参数来驾驭它。我们将探讨使用该模块的各种方式，包括其输出，以及 Ansible 如何理解当前状态，从而为你提供简单的状态更新。

在开始之前，我们需要修改 Ansible 配置文件。这是因为 Ansible 的更详细输出虽然有用，但默认格式可能有些难以阅读。因此，我们首先需要在 `ansible.cfg` 文件中设置一个配置选项，以更好地格式化输出。

打开或创建 `ansible.cfg` 文件，并确保内容如下所示。新增的行已加粗突出显示：

```
[defaults]
inventory = inventory
stdout_callback = yaml
```

这行新代码告诉 Ansible 使用一个 yaml 插件来将输出打印到屏幕上，这也被称为标准输出，或 stdout。

接下来，我们将在一个名为 `exploring-apt.yml` 的新文件中创建我们的剧本，并添加以下简单的任务：

```
- hosts: web-001.local
  become: true
  tasks:
    - name: 确保 nginx 已安装
      apt:
        name: nginx
        state: present
    - name: 卸载 tree 命令
      apt:
        name: tree
        state: absent
```

第一个任务“确保 nginx 已安装”与上一章中使用的任务完全相同。这声明了运行此任务的最终状态应使名为 `nginx` 的 apt 包处于 *present*（已安装）状态。

然而，第二个任务是新的。在这里，我们将状态 *present* 替换为了 *absent*（不存在）。请记住，我们采用声明式方法，并且该模块是幂等的——这意味着 Ansible 仅在需要将主机带入此状态时*才*进行更改。该模块负责找出*如何*实现。

我们要求 `apt` 模块确保名为 `tree` 的应用**不被**安装。

`tree` 是一个简单的应用，它以结构化的树形格式列出目录内容。它相当有用，但我们的 Web 服务器不需要它，因此移除它是安全的。

让我们运行这个剧本，使用 `ansible-playbook` 的一个新参数 *verbose*（详细模式），或简称 `-v`，让 Ansible 提供更详细的输出。得益于我们在本章开始部分所做的配置更改，此输出将使用 yaml 格式进行结构化。

```
> ansible-playbook exploring-apt.yml -v
PLAY [web-001.local] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-001.local] => changed=false
cache_update_time: 1596011857
cache_updated: false
TASK [卸载 tree 命令] ****
changed: [web-001.local] => changed=true
stderr: ''
stderr_lines: []
stdout: |-
Reading package lists...
Building dependency tree...
Reading state information...
The following packages will be REMOVED:
tree
0 upgraded, 0 newly installed, 1 to remove and 51 not upgraded.
Remv tree [1.7.0-5]
stdout_lines: 
PLAY RECAP ****
web-001.local  : ok=3 changed=1 unreachable=0 failed=0
```

如果你的输出显示任务状态不同，可能是因为你顺序执行了任务或重建了 vagrant 环境。这无需担心——Ansible 正在履行其职责，达到你期望的状态。

让我们逐步分析这两个任务的输出。首先，我们看看安装 nginx 的重复任务，由于使用了*详细模式*选项，它现在包含的信息比以前更多。

```
TASK [确保 nginx 已安装] ****
ok: [web-001.local] => changed=false
cache_update_time: 1596011857
cache_updated: false
```

在这里，和往常一样，我们看到了任务的状态以及主机名。然而，还有额外信息以 `key=value`（键值对）的形式呈现，例如 `changed=false`。这些值由模块本身发送回 Ansible，它们要么是直接提供给 Ansible 的信息，要么是帮助我们了解底层情况的调试信息。

Ansible 判定此任务的状态为“ok”，意味着无需进行任何更改。它是从模块中名为 `changed` 的字段推导出这一点的，该字段的值为 `false`。

只能取两个值（是或否）的变量称为布尔值。“是”由布尔值 True 表示，“否”由布尔值 False 表示。在 Ansible 中，布尔值不区分大小写，你可以使用 `yes`/`no`/`true`/`false`。

在这些之后，还有两个键值对，描述了*缓存*的状态。这是 `apt` 独有的概念，指的是当前可供安装的所有软件的缓存。在安装软件包之前，你通常会使用 `apt update` 更新此缓存，以确保获取到最新的可用版本。Ansible 中的 `apt` 模块也能够管理缓存，并在运行此任务时向我们报告其状态。

在这种情况下，`cache_updated` 被设置为 `false`，意味着模块在运行此任务时**没有**更新 apt 缓存。它还报告了 `cache_update_time`，表示缓存上次更新的时间（以 Unix 时间戳形式）。

你为什么要关心这个？嗯，如前所述，在安装软件包之前，你通常希望更新缓存。然而，这并不是一个非常幂等的操作——因为每次使用 `apt` 模块时都更新缓存，会在远程主机上反复进行更改。为了实现幂等性，`apt` 模块允许我们仅在自上次更新过去一定时间后才刷新缓存。我们稍后会这样做——但首先让我们深入了解第二个任务的输出：

```
TASK [卸载 tree 命令] ****
changed: [web-001.local] => changed=true
stderr: ''
stderr_lines: []
stdout: |-
Reading package lists...
Building dependency tree...
Reading state information...
The following packages will be REMOVED:
tree
0 upgraded, 0 newly installed, 1 to remove and 51 not upgraded.
Remv tree [1.7.0-5]
stdout_lines: 
```

这个任务不同。Ansible 报告的状态是“changed”而不是“ok”，意味着它对远程主机进行了更改。它从 `changed` 的值为 `true`（或 yes）推导出这一点。

然后，Ansible 提供了一些我们之前未见过的额外键值对：`stderr`、`stderr_lines`、`stdout` 和 `stdout_lines`。这些直接指向在远程主机上运行模块的输出——那些带有后缀 `_lines` 的变量与不带后缀的变量内容相同，只是它们被分割成了程序化的 `list`（列表），以便于解析（就像在 Python 中使用 `str.split()` 函数一样）。

`stderr`，即标准错误，报告作为错误消息一部分发送的输出。在这种情况下，它是空的，因为没有报告错误。`stdout`，即标准输出，报告模块的正常输出，就像你在命令行上运行 `apt uninstall tree` 时所看到的输出一样。

该模块可以发回任何相关信息。Ansible 仅直接依赖几条关键信息：

1.  是否有错误？如果该键值被返回，则假定没有错误。
2.  是否有内容发生了更改？

其他所有信息要么用于调试，要么用于帮助你控制 Ansible 剧本的执行流程，我们将在后面更详细地介绍这些内容。



### 更新 apt 缓存

如前所述，我们可以指示 `ansible` 模块在需要时更新 `apt` 缓存。为此，我们需要告诉模块缓存的合理时限是多少——换句话说，缓存可以有多久未更新而无须更新。

目前，我们可以使用一个较短的时间，以确保下一次运行 Ansible 时会执行更新。请注意，我们只关心安装包时缓存是最新的，而不是删除包时。这是因为缓存决定了将要安装的包的版本以及从哪里获取该包——这些信息会频繁变化。

```
- hosts: web-001.local
  become: true
  tasks:
  - name: 确保 nginx 已安装
    apt:
      name: nginx
      state: present
      cache_valid_time: 60
  - name: 卸载 tree 命令
    apt:
      name: tree
      state: absent
```

`cache_valid_time` 参数以秒为单位取值，表示缓存允许的最大时长（以秒计）。再次运行该剧本，记得加上*详细*标志：

```
> ansible-playbook exploring-apt.yml -v
PLAY [web-001.local] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-001.local] => changed=false
  cache_update_time: 1596015102
  cache_updated: true
TASK [Uninstall tree command] ****
ok: [web-001.local] => changed=false
PLAY RECAP ****
web-001.local  : ok=3 changed=0 unreachable=0 failed=0
```

请注意，我们设置了 `cache_valid_time` 的任务现在报告 `cache_updated` 值为 `true`（或 yes）。这是因为自上次更新以来已经过去了超过 60 秒。如果你想亲眼看到这个效果，可以在 60 秒内连续运行两次相同的剧本（或者设置更长的 `cache_valid_time`），并观察输出是否因时间是否已过期而变化。

这就是我们如何从基础构建——通过传递的参数和我们对返回输出的理解，获得对模块操作方式的更多控制和更大灵活性。

### 升级软件包

延续包管理的主题，`apt` 模块不仅可以安装和删除软件包，还可以升级已安装的软件包。由于是声明式的，我们不需要告诉 Ansible 如何执行升级——只需说明我们希望软件包处于升级后的状态。

为了确保单个软件包始终是最新的，我们*可以*告诉 `apt` 模块我们希望该软件包是最新的可用版本。例如，以下任务：

```
- name: 确保 nginx 已安装
  apt:
    name: nginx
    state: latest
    cache_valid_time: 60
```

运行此命令后，nginx 将*仅当*当前安装的版本不是最新版本时才会升级。如果下次运行剧本时它仍不是最新版本，它将会被升级。

表面上看，这似乎是个好主意，但需要提醒一句——这种操作会破坏对我们生产环境至关重要的幂等性。突然之间，针对*同一台*服务器多次运行*同一个*剧本，若软件包有可用更新，第二次运行时服务器将不再处于相同状态，因为它会自动升级。

理解 `apt` 的工作方式在此也至关重要：通过 `apt` 升级软件包时，已升级的服务会**自动重启**，这意味着我们意图良好的确保 Web 服务器上 nginx 始终为最新版本的剧本，可能会导致生产环境停机。

如果你想深入探究这个概念，我们在本章末尾提供了一个可选练习。

### 升级所有软件包

假设你真的想要升级系统中的所有软件包。这应该是一个经过选择和深思熟虑的操作，因此应在单独的剧本中执行，而不是在生产环境剧本中将 `latest` 作为状态使用。

或者，要实现对远程主机上所有软件包的升级，`apt` 模块提供了一个 `upgrade` 参数。让我们创建一个升级剧本，可以针对任意远程主机运行以执行完整的软件包升级。创建一个新文件 `upgrade.yml`：

```
- hosts: web-001.local
  become: true
  tasks:
  - name: 升级所有软件包
    apt:
      upgrade: dist
      update_cache: yes
```

此任务告诉 `apt` 模块，它应始终在采取任何操作之前更新缓存（毕竟，升级需要最新的软件包）。然后它告诉模块执行发行版升级，即升级主机上的所有软件包，包括核心操作系统（如内核）。

运行此剧本将对远程主机执行完整升级，任何已升级的服务都将自动重启。请记住，这可能会导致生产环境中断：

```
> ansible-playbook upgrade.yml -v
PLAY [web-001.local] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
TASK [Upgrade all packages] ****
changed: [web-001.local] => changed=true
  msg: |-
    Reading package lists...
    Building dependency tree...
    Reading state information...
    Calculating upgrade...

PLAY RECAP ****
web-001.local : ok=2 changed=1 unreachable=0 failed=0
```

使用详细标志后，Ansible 会显示升级的完整输出，其中可能包含大量软件包名称和状态更新。此剧本运行后，远程主机上的软件包将完全更新；然而，可能需要重启系统才能完全应用其中一些更新。幸运的是，有一个模块可以处理此问题。

```
- hosts: web-001.local
  become: true
  tasks:
  - name: 升级所有软件包
    apt:
      upgrade: dist
      update_cache: yes
  - name: 重启主机
    reboot:
```

这里引入了一个新模块——看似简单的 `reboot` 模块，不带任何参数会导致主机立即重启（这毫不意外），然后等待主机重新启动，再允许剧本继续执行。

## 学习模块

现在应该开始看出 `apt` 模块功能极其强大。它可以安装、卸载和升级软件包；管理 `apt` 缓存；自动移除不再需要的软件包；以及许多其他功能。这仅仅是一个*模块*，而这样的模块有成百上千个。

随着新功能和模块不断涌现，Ansible 是一个令人兴奋且不断发展的应用程序。显然，我们需要一种可靠的方法来学习如何使用每个模块。

要了解你的模块可用的属性，可以使用 `ansible-doc` 命令，如第 2 章所述：

```
> ansible-doc apt
```

这份文档分为多个部分，包括描述我们为 `apt` 讲解的每个元素的部分：

1. 可以传递给模块的选项或参数
2. 模块各种用法的示例
3. 通过 `ansible-playbook` 任务使用详细标志时可见的返回值

通常，通过在线文档来阅读和理解模块会更简单，只需在此网站顶部的搜索框中输入模块名称：[`https://docs.ansible.com/ansible/`](https://docs.ansible.com/ansible/)。



以下是遵循所有指定规则重新格式化的 Markdown 文本。

## 探索更多模块

到目前为止，我们已经通过 `webservers.yml` 剧本让一个 Web 服务器运行并包含了一些自定义内容，而且通过 `upgrade.yml` 剧本，该服务器已经处于完全更新状态。但它实际上并没有*做*太多事情，对吧？

现在，我们将修改 `webservers.yml` 剧本，并添加一系列新任务。这里的目标是探索几个新模块，并熟悉它们的格式，同时：

1. 安装 nginx
2. 使用各种模块管理一些内容
3. 设置一个基本的防火墙

```
- hosts: webservers
become: true
tasks:
- name: 确保 nginx 已安装
apt:
name: nginx
state: present
- name: 将网站内容推送到 Web 根目录
copy:
src: index.html
dest: /var/www/html/
mode: u=rw,g=r,o=r
- name: index.html 也称为 main.html
file:
state: link
src: /var/www/html/index.html
dest: /var/www/html/main.html
- name: 更新网站内容
lineinfile:
path: /var/www/html/index.html
line: "Just re-decorating a little!"
- name: 防火墙 - 允许 SSH 连接
ufw:
rule: allow
name: OpenSSH
- name: 防火墙 - 允许网站连接
ufw:
rule: allow
name: "Nginx Full"
- name: 防火墙 - 拒绝所有其他连接
ufw:
state: enabled
policy: deny
```

这里有很多需要消化的内容。但关键是熟悉这种格式。所有这些任务看起来都很相似——有些正在执行相当复杂的任务，例如配置防火墙。但 Ansible 的声明式格式清晰地表明了在运行该剧本后远程主机应处于的状态。

让我们仔细看看其中一些模块：

```
- name: index.html 也称为 main.html
file:
state: link
src: /var/www/html/index.html
dest: /var/www/html/main.html
```

`file` 模块可以对文件和目录执行许多操作——添加、删除以及设置所有权和权限。在这里，它被要求确保源和目标之间存在一个 `link`。这是一个 Linux 概念，其中链接本质上是原始文件的快捷方式；其正确名称是符号链接。当访问目标文件 `main.html` 时，你实际上看到的是源文件 `index.html` 的内容。

```
- name: 更新网站内容
lineinfile:
path: /var/www/html/index.html
line: "Just re-decorating a little!"
```

`lineinfile` 模块可用于声明特定文件中应该或不应该存在某一行。在这里，没有指定状态，因此它采用默认值 `state: present`。大多数模块对最常见的操作都有合理的默认值。例如，我们没有指定该行应存在于文件中的*哪个位置*，因此默认情况下，`lineinfile` 会将其插入到文件末尾。

```
- name: 防火墙 - 允许 SSH 连接
ufw:
rule: allow
name: OpenSSH
```

最后，我们使用 `ufw` 模块。UFW（Uncomplicated Firewall）是 Ubuntu 服务器提供的一个简单防火墙，旨在易于维护。这个 Ansible 模块让它变得轻而易举——这些任务在防火墙中添加了几条规则，以允许 OpenSSH 和 nginx 通过防火墙，然后以默认模式（拒绝所有其他连接）启动防火墙。这应该会导致 Web 服务器仅允许通过 SSH 的连接（因为 Ansible 使用它来管理主机）和 Web 流量，同时阻止其他所有连接。

让我们运行这个剧本；输出现在应该很熟悉了：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [将网站内容推送到 Web 根目录] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [index.html 也称为 main.html] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [更新网站内容] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [防火墙 - 允许 SSH 连接] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [防火墙 - 允许网站连接] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [防火墙 - 拒绝所有其他连接] ****
changed: [web-001.local]
changed: [web-002.local]
```

为了证明一切按预期工作，请通过你的 Web 浏览器访问新的 `main.html`——如果你能访问到，说明防火墙已按预期允许了你的连接：

[`http://web-001.local/main.html`](http://web-001.local/main.html)

如果你无法通过该 URL 访问网站，请尝试：

[`http://192.168.98.111/main.html`](http://192.168.98.111/main.html)

## 总结

本章介绍了各种模块，它们工作的原因和方式，以及如何利用 Ansible 简单的声明式剧本格式发挥如此强大的功能。

我们深入探讨了一个单独的模块 `apt`，以真正理解如何操作传递给模块的参数，来指示它执行我们预期的精确操作。我们看到了模块参数是如何声明式的，我们表达的是我们希望模块将服务器置于的状态，而不是告诉它如何达到该状态。模块本身已经包含了判断“是否”以及“如何”实现目标的逻辑。

在熟悉了 `apt` 之后，我们创建了一个新剧本，旨在升级远程主机上的所有软件包，然后重新启动它们——引入了几个新模块，展示了重启服务器并等待其再次上线后再继续操作是多么简单。这可以扩展到许多用例，使用类似的模块来等待特定的网络事件或文件被创建。

最后，我们扩展了简单的 `webservers.yml` 剧本，使其包含更多任务。每一个任务都使用一个模块，每个模块都有一个专业领域，并尽职尽责地执行它。我们看到了管理像防火墙这样复杂的事物可以如此简单，以及如何通过一个简单的 `file` 或 `lineinfile` 任务来修改服务器上的文件。有数百个可用的模块，多到记不住。当你需要使用 Ansible 做某事时，去他们的网站上搜索——几乎总有一个模块可以实现你想要的功能。



## 可选练习：探究“apt latest”的幂等性

为了探究在 `apt` 模块中使用 `state: latest` 时缺乏幂等性的问题，我们将首先构建一个稍微进阶的剧本。每个任务不会详细探究，但输出结果将不言自明。

创建一个名为 `apt-latest.yml` 的新剧本：

```
- hosts: web-001.local
become: true
tasks:
- name: 确保 nginx 已安装
apt:
name: nginx
state: present
cache_valid_time: 60
- name: 确定 nginx 启动时间
systemd:
name: nginx
state: started
check: true
register: nginx
- name: 打印当前 nginx 启动时间
debug:
msg:"{{nginx.status.ExecMainStartTimestamp}}"
- name: 添加包含更新版本的 nginx PPA
apt_repository:
repo: ppa:nginx/stable
- name: 确保 nginx 为最新版本（触发升级）
apt:
name: nginx
state: latest
update_cache: yes
- name: 确定 nginx 启动时间
systemd:
name: nginx
state: started
check: true
register: nginx
- name: 打印当前 nginx 启动时间
debug:
msg:"{{nginx.status.ExecMainStartTimestamp}}"
```

运行上述剧本并观察名为“打印当前 nginx 启动时间”的任务输出。我们预期，在前几个任务执行后，`nginx` 已被安装并运行；随后添加一个新的 `apt` 仓库（一个使用 `apt` 安装包的软件源），其中包含比当前已安装版本更新的 `nginx`。下一个任务将确保安装 `nginx` 的 *最新* 版本，从而触发升级，最后我们再次打印启动时间。

以下该剧本的输出显示，`nginx` 的启动时间确实发生了变化，证明了如其名称所示，`state: latest` 会导致服务重启：

```
> ansible-playbook apt-latest.yml
PLAY [web-001.local] ****
TASK [收集事实] ****
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-001.local]
TASK [确定 nginx 启动时间] ****
ok: [web-001.local]
TASK [打印当前 nginx 启动时间] ****
ok: [web-001.local] =>
msg: Wed 2020-07-29 10:48:34 UTC
TASK [添加包含更新版本的 nginx PPA] ****
changed: [web-001.local]
TASK [确保 nginx 为最新版本（触发升级）] ****
changed: [web-001.local]
TASK [确定 nginx 启动时间] ****
ok: [web-001.local]
TASK [打印当前 nginx 启动时间] ****
ok: [web-001.local] =>
msg: Wed 2020-07-29 10:49:09 UTC
PLAY 复盘 ****
web-001.local : ok=8 changed=2 unreachable=0 failed=0
```

