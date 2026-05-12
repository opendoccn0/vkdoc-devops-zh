# 9. 角色：Ansible 的收纳袋

在整本书中，我们构建剧本的方式就像随手拿了个行李箱，把衣服、洗漱用品和配件一股脑扔进去，哪里放得下就塞哪里。就目前而言，这没什么问题，因为我们只定义了一个简单的用例——Web 服务器——但即便如此，我们正在执行的任务也越来越多，越来越有序，存在着失控的风险。

如果你从未使用过收纳袋，我们强烈建议你在下个假期前备上一些——它们能帮你把行李箱的混乱理出头绪。你可以将特定类型的所有物品（无论是衣服、洗漱用品、珠宝首饰、电子设备、电池等）放入一个或多个收纳袋中，这些收纳袋可以独立闭合和整理。这样做能让行李箱的主隔层保持整洁，并且让你能立即找到当前任务所需的相关收纳袋——无论是穿衣、给电池充电还是洗澡。只需打开相应的收纳袋，一切就绪。

就像整理行李箱一样，我们的 Ansible 剧本也能从混乱中理出头绪中受益。为此，我们有虚拟的收纳袋，或者 Ansible 称之为：*角色*。

角色包含了上述所有功能，甚至更多。它们实现了 Ansible 中可重用代码的理念。它们将实现特定任务集的功能分组到一个独立的*收纳袋*中，可以放入你的 Ansible 剧本中，并在许多其他剧本中反复使用。一些示例包括：用于安全升级系统包的角色、用于设置基本防火墙的角色、用于 SSH 访问服务器的角色，或者用于安装和配置简单安全 Web 服务器的角色。这种可重用性的概念是否成立，取决于你如何划分角色——对我们许多项目来说，这并不实用或必要（因为它可能会增加代码的碎片化，收益甚微），但这始终是可能的。

一个实际的例子可能是配置防火墙。你可以为每个防火墙规则分组定义一个单独的角色，例如“允许 Web 服务器入站”、“允许 Web 请求出站”等。但这样做会增加大量开销，收益却很小。更实际的解决方案是简单地创建一个基础防火墙角色，设置默认丢弃策略并允许 SSH 入站，同时为相关项目创建一个特定于领域的防火墙角色。这样既提供了可重用的核心组件，又不会走向不切实际且难以维护的极端。

说到这里，让我们来探索 Ansible 角色。

## 角色包含什么？

我们将角色定义为“*为实现特定任务集而进行的功能分组*”。角色的核心是一个目录结构，顶层是角色名称，下方是每个有助于实现角色功能的组件目录。角色的功能遵循 Ansible 本身的模式——一个角色可能包含你在本书中已学到的许多 Ansible 功能，包括：

1. 任务——就像我们的剧本一样
2. 处理器——就像我们的剧本一样
3. 变量——包括默认值和覆盖值
4. 文件和模板（由 `copy` 和 `template` 模块使用）
5. 依赖关系
6. 自定义模块

所有这些都分组在角色本身的子目录中，这意味着角色是一个隔离的代码分组，可以实现特定的结果。因为它包含了实现预期结果所需的一切，我们可以将这个角色放入另一个不同的 Ansible 剧本中，并实现相同的结果，而无需重新发明轮子。这就是为什么我们经常将角色视为可重用代码。

## 逐步讲解：Web 服务器安装

学习如何构建角色结构的最简单方法是通过实践。起初这可能看起来有点复杂，但到最后，一切都应该非常清晰，让你更想使用角色。

首先，为新角色创建目录结构。到目前为止，我们的剧本执行了两个不同的操作：

1. 安装和配置 Web 服务器
2. 设置防火墙规则，其中一条是 Web 服务器规则

我们有两个选项来处理防火墙规则，每个选项都有其自身的挑战：

1. 一个名为 `firewall` 的单一角色，包含所有防火墙规则。这样做的优点是将防火墙配置集中在一个地方，缺点是需要跨两个不同的角色来管理 Web 服务器的设置（HTTP 端口、防火墙）。
2. 一个通用的 `firewall` 角色，用于处理 SSH 访问等服务器特定配置，而将 Web 服务器特定的防火墙规则与允许其通过的服务一起放在 Web 服务器角色中。这样做的缺点是角色与代码库中使用的特定防火墙应用程序绑定。

为了管理这个特定的代码库，我们将选择选项 2，因为它简化了变量的设置和服务的管理。如果你选择创建真正可重用的角色以用于多个操作系统，你的决定可能会不同，但 Ansible 足够灵活，可以同时支持这两种方式。

在 Ansible 控制节点上，确保你在正确的目录中，并创建两个新角色：

```
cd /vagrant
mkdir -p roles/webserver/tasks/
mkdir -p roles/webserver/templates/
mkdir -p roles/firewall/tasks/
```

向 `mkdir` 命令传递 `-p` 参数指示它创建所有必需的*父*目录。在这种情况下，`roles/`、`roles/webserver/` 以及 `roles/webserver/tasks/` 目录将按顺序依次创建。

### 移动任务

从前面章节的 `webservers.yml` 剧本中，我们需要将所有任务从剧本移动到一个新角色中，并放入刚创建的 `tasks` 目录下的特定文件中。我们通过将原始剧本中 `tasks:` 关键字下出现的所有任务剪切并粘贴到一个新文件中来完成此操作。

当包含一个角色时，Ansible 总是会在各个目录中查找名为 `main.yml` 的文件，角色任务的入口点是 `roles/[角色名称]/tasks/main.yml` 这个文件。

记得将非 Web 服务器的防火墙任务从 `webservers.yml` 移动到新的防火墙角色中，并将与 Web 服务器相关的防火墙任务移动到 Web 服务器角色中。请继续移动这些任务；最终的文件应如下所示：

`roles/webserver/tasks/main.yml`：

```
- name: 确保安装了 nginx
  apt:
    name: nginx
    state: present
- name: 配置 nginx
  template:
    src: nginx-default.j2
    dest: /etc/nginx/sites-available/default
  notify: "重新加载 Web 服务"
- name: 推送网站内容到 Web 根目录
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
- name: 防火墙 - 允许网站连接
  ufw:
    rule: allow
    port: "{{ http_port }}"
```

`roles/firewall/tasks/main.yml`：

```
- name: 防火墙 - 允许 SSH 连接
  ufw:
    rule: allow
    name: OpenSSH
- name: 防火墙 - 拒绝所有其他连接
  ufw:
    state: enabled
    policy: deny
```



### 迁移处理器

到目前为止，处理器（handlers）一直与任务一同定义在主 `webservers.yml` 剧本中。在讨论角色（roles）和模块化之际，我们来看看如何解放这些处理器。与 Ansible 中的其他内容一样，我们可以将充当处理器的任务提取到角色中的特殊位置：文件存放在 `files/`，模板存放在 `templates/`，而毫不意外地，我们会将处理器放在名为 `handlers/` 的目录中。

因此，在 `webserver/` 角色内，让我们创建新的 `handlers/` 目录，并添加一个名为 `main.yml` 的文件，其中包含我们的 "Reload nginx" 处理器。我们将把该处理器从 `webservers.yml` 剧本移至这个新的 `handlers/main.yml` 文件中：

```
> mkdir roles/webserver/handlers/
```

`roles/webserver/handlers/main.yml`：

```
- name: Reload nginx
  service:
    name: nginx
    state: reloaded
  listen: "Reload web services"
- name: Validate that the http_port is working
  wait_for:
    host: "{{ ansible_host }}"
    port: "{{ http_port }}"
    timeout: 5
  connection: local
  listen: "Reload web services"
```

### 迁移模板

与处理器类似，我们应该将与 Web 服务器相关的模板移至其对应的角色中，以便它们能良好地封装。在 ansible-controller 上，将我们之前创建的整个模板目录移动到这个新角色中：

```
> mv templates/ roles/webserver/
```

### 在剧本中使用新角色

对于已将所有处理器和任务迁移至角色的剧本，我们现在必须添加两个新任务，以告知 Ansible 在哪里可以找到我们刚刚创建的新角色，并让它们作为此剧本的一部分执行。因此，最终的 `webservers.yml` 文件现在应如下所示：

```
- hosts: webservers
  become: true
  tasks:
    - name: Setup firewall
      include_role:
        name: firewall
    - name: Build webservers
      include_role:
        name: webserver
```

### 验证结构

现在的目录结构应如下所示。如果不是，请重新阅读前面的部分，了解哪些内容从何处移动而来——我们提供了所有四个文件的完整文本，因此如果您确实需要重新开始，只需手动创建这些文件即可：

```
├── ansible.cfg
├── inventory
│   ├── group_vars
│   │   ├── all
│   │   └── webservers
│   └── webservers
├── roles
│   ├── firewall
│   │   └── tasks
│   │       └── main.yml
│   └── webserver
│       ├── handlers
│       │   └── main.yml
│       └── tasks
│           └── main.yml
│       ├── templates
│       │   ├── index.html.j2
│       │   └── nginx-default.j2
└── webservers.yml
```

现在我们必须运行剧本。在此阶段，我们已经做了大量更改，包括剧本执行的顺序和结构，因此对目标主机进行硬重置是合理的，以确保我们的剧本仍按预期工作。针对已配置好的现有 Web 服务器运行，所有任务将仅返回 `ok`。相反，让我们销毁并重新创建 Web 服务器主机，就像它们是全新的服务器一样。为此，您需要离开控制器，通过注销然后指示 vagrant 销毁 web-* 主机：

```
vagrant@ansible-controller$ logout
vagrant destroy web-001 web-002
web-002: Are you sure you want to destroy the 'web-002' VM? [y/N] y
==> web-002: Forcing shutdown of VM...
==> web-002: Destroying VM and associated drives...
web-001: Are you sure you want to destroy the 'web-001' VM? [y/N] y
==> web-001: Forcing shutdown of VM...
==> web-001: Destroying VM and associated drives...
vagrant up web-001 web-002
[lots of output whilst the hosts are configured]
```

当我们现在运行剧本时，我们正在构建两个全新的 Web 服务器；希望这与之前的运行差别不大，只是现在您的代码被整洁地封装在逻辑排列的打包立方体（即角色）中：

```
> vagrant ssh controller
> cd /vagrant
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Setup firewall] ****
TASK [firewall : Firewall - Allow SSH connections] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [firewall : Firewall - Deny everything else] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [Build webservers] ****
TASK [webserver : Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [webserver : Configure nginx] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [webserver : Push website content to the web root] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [webserver : Firewall - Allow website connections] ****
ok: [web-001.local]
ok: [web-002.local]
RUNNING HANDLER [webserver : Reload nginx] ****
changed: [web-001.local]
changed: [web-002.local]
RUNNING HANDLER [webserver : Validate that the http_port is working] ****
ok: [web-001.local]
ok: [web-002.local]
```

首先，让我们查看前面剧本运行的输出。它看起来与之前的运行略有不同；有一个 TASK 标题显示我们在主剧本中为 `include_role` 任务指定的名称——这显示为一个任务，因为它确实是一个任务，一个包含角色的任务。从该角色执行的每个任务然后都会将角色名称（`webserver`）作为任务名称的前缀，这使得每个任务属于哪个角色一目了然。这在调试剧本因规模增大而出错的具体位置时特别有用。

这意味着现在应该可以通过 Web 浏览器访问该网站：

[`http://web-001.local:8080/`](http://web-001.local:8080/)

或

[`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

### 角色结构

回顾一下，`roles/` 目录的结构现在应如本章开头所述，我们可以通过在 ansible-controller 上使用 `tree` 命令查看：

```
> tree roles
roles/
├── firewall
│   └── tasks
│       └── main.yml
└── webserver
    ├── handlers
    │   └── main.yml
    ├── tasks
    │   └── main.yml
    └── templates
        ├── index.html.j2
        └── nginx-default.j2
```

我们可以看到，任务、处理器和模板都已移入 webserver 角色，而防火墙角色只有任务。一个角色可以包含所需功能的任意数量（多或少）——例如，完全可以有一个角色*仅*包含处理器，而没有任务。

## 角色默认变量

当前的 webserver 角色相当模块化，并且很容易重用，因为它包含了执行所需的大部分代码。唯一缺失的部分是角色中使用的变量 `http_port`。目前，这是使用 `group_vars` 和 `host_vars` 全局定义的；然而，对于一个真正可重用的角色，我们不应假设代码将部署到的 Ansible 环境的状态。因此，我们至少应该在角色内为角色中使用的任何变量提供默认值。

提供默认变量非常简单：我们在角色中创建一个名为 `defaults` 的新目录。在此目录内，与其他目录一样，放置一个名为 `main.yml` 的文件，并在其中添加变量及其角色的默认值：

`roles/webserver/defaults/main.yml`：

```
http_port: 80
```

就是这样。如果调用了 `webserver` 角色，并且 `http_port` 变量未设置，则将应用此默认值。



## 角色依赖关系

您创建的一些角色会依赖于其他角色。在我们的剧本中已经有一个很好的例子：基础防火墙配置应在执行 Web 服务器角色之前存在，这样才能正确应用防火墙规则。对于像我们这样的小型剧本，这并非大问题，因为我们可以控制流程顺序。但随着剧本规模扩大和相互依赖关系变得复杂，我们可以使剧本更加动态。

我们真正关心的是搭建 Web 服务器，而正是 Web 服务器依赖于防火墙配置。我们的剧本只需关注 Web 服务器的搭建，让 Web 服务器角色自行处理其与防火墙的依赖关系，这样我们就不必对剧本的过程性过于严格。

现在我们就来实现这一点。首先，从 `webservers.yml` 剧本中移除防火墙的 `include_role`，只保留 Web 服务器角色，然后将防火墙角色添加为 Web 服务器角色的依赖项。

将 `webservers.yml` 修改为如下内容：

```
- hosts: webservers
become: true
tasks:
- name: 构建 Web 服务器
include_role:
name: webserver
```

我们不再在剧本中调用防火墙角色。如果现在重新运行，防火墙规则将无法创建。为了确保防火墙角色在*需要时*被调用，我们需要为 Web 服务器角色添加依赖项。为此，我们将在 Web 服务器角色目录中创建一个名为 `meta` 的元数据文件：

```
> mkdir roles/webserver/meta
roles/webserver/meta/main.yml:

dependencies:
- role: firewall
```

现在，再次运行剧本——我们应该会看到，尽管剧本没有显式调用防火墙角色，但防火墙任务总是在 Web 服务器任务*之前*运行。这得益于我们创建的依赖关系：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [收集事实] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [构建 Web 服务器] ****
TASK [防火墙 : 防火墙 - 允许 SSH 连接] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [防火墙 : 防火墙 - 拒绝所有其他连接] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [webserver : 确保 nginx 已安装] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [webserver : 配置 nginx] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [webserver : 推送网站内容到 Web 根目录] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [webserver : 防火墙 - 允许网站连接] ****
ok: [web-001.local]
ok: [web-002.local]
```

很好。我们的依赖关系已生效。这次，防火墙角色任务出现在主标题 "TASK [构建 Web 服务器]" 下，因为它们现在是该角色的依赖项。需要注意的是，同一个依赖项可以添加到多个角色中，Ansible 会确保该依赖项在这些角色之前仅运行一次——如果该依赖项（此处为防火墙）之前已经运行过，Ansible 默认不会再次运行，无论有多少其他角色依赖它。

如果您确实需要该依赖项每次调用都运行一次，则可以在依赖角色的元数据文件中设置 `allow_duplicates: true`（本例中为防火墙角色），告知 Ansible 此角色可以多次运行。对于我们的用例，这并非必要。

## 包含：动态与静态

在本章中，我们一直使用 `include_role` 任务从剧本中调用角色。Ansible 提供了两种在剧本中调用角色的方式，各有优缺点。这两种方法是：

1. `include_role` – 用于我们现有的剧本
2. `import_role` – 目前未使用，原因我们稍后解释

Ansible 将 `include_role` 称为*动态*包含。相比之下，`import_role` 被称为*静态*导入。这种区别很重要，因为它会影响您使用角色的方式。静态导入在剧本执行开始、任何任务运行之前解析——被导入角色的所有任务、处理器、变量等一次性复制到剧本中，就像它们按顺序写在主剧本中一样。任务列表、变量和处理器列表在*任何*任务执行之前生成并合并。

由于角色以这种方式导入，角色内定义的处理器等对象全局可用于 Ansible 剧本中的任何任务，包括其他角色——这意味着您可以随时从另一个角色通知导入角色内的处理器。

相比之下，动态包含在剧本运行到达 `include_role` 任务时才会被 Ansible 解析。这意味着在剧本执行开始时，角色内的变量和处理器**不**可用于其他任何内容，因为 Ansible 尚未读取它们。

您可以通过让 Ansible 提供 `webservers.yml` 剧本的任务列表来轻松观察这一点，该剧本使用了 `include_role`：

```
$ ansible-playbook webservers.yml --list-tasks
playbook: webservers.yml
play #1 (webservers): webservers      TAGS: []
tasks:
构建 Web 服务器  TAGS: []
设置防火墙    TAGS: []
```

Ansible 只列出了两个任务，即剧本中定义的两个 `include_role` 任务。它无法列出这些角色内部的任何任务，因为尚未解析它们。在剧本执行到达这些任务之前，它们无法使用。

将此输出与使用 `import_role` 时的输出进行对比：

```
playbook: webservers.yml
play #1 (webservers): webservers      TAGS: []
tasks:
webserver : 确保 nginx 已安装     TAGS: []
webserver : 配置 nginx       TAGS: []
webserver : 推送网站内容到 Web 根目录  TAGS: []
webserver : 防火墙 - 允许网站连接  TAGS: []
防火墙 : 防火墙 - 允许 SSH 连接      TAGS: []
防火墙 : 防火墙 - 拒绝所有其他连接      TAGS: []
```

与 `include_role` 相反，由于 Ansible 在执行任何操作之前将角色导入其全局命名空间，因此您可以看到它能够了解该角色内的所有任务。

这具有一些实际意义。由于它们只在剧本开始被精确导入一次，您无法对导入进行循环——但可以对包含进行循环。这对您的剧本可能重要，也可能不重要。

此外，当 Ansible 将角色*导入*到剧本中时，它必须在剧本执行之前解析该角色中使用的所有条件和变量。这在某些情况下会引入限制，例如您可能通过添加在运行剧本任务时学到的新事实来动态生成配置。如果在静态导入期间 Ansible 遇到任何未定义的变量，它将抛出错误——这意味着您需要为角色中使用的所有变量准备默认值，即使它们稍后会被动态生成。这曾经是默认的工作方式，并且非常混乱。您会创建大量不必要的开销，最终导致复杂的代码路径。

因此，我们建议始终使用 `include_role`，除非您有非常充分的理由不这样做。我们在使用两者方面都有丰富的经验，通常发现 `include_role` 更加灵活，同时不会引入太多缺点。这样做的主要代价是无法有效地列出和使用依赖角色内标签或任务名称的功能，例如 `--start-at-task`。了解两者的存在及其区别很有用——在使用时，请务必注意后续任务如何被包含到您的剧本中，这将有助于您在调试剧本时解释它们的行为。



## 旧式角色

虽然我们现在不再使用它们，但值得一提旧式的角色定义方式，因为未来几年你很可能在生产代码库中见到它们。`include_role` 和 `import_role` 是相对较新的功能（Ansible 2.3 和 2.4）；在此之前，从剧本中使用角色的公认方式是使用不同的顶级关键字（如 `tasks:`），但命名为 `roles:` —— 其行为等同于 `import_role`，与 `include_role` 完全不同。

以下示例展示了在我们当前的 `webservers.yml` 剧本中会如何呈现：

```
- hosts: webservers
  become: true
  roles:
    - webserver
    - firewall
```

请注意，如果使用此方式，你本质上是在使用 `import_role`，它会将角色的所有元素导入全局剧本，并带来前文所述的所有潜在复杂性。

## 本章小结

在本章中，我们为混乱的 Ansible 剧本引入了秩序。我们介绍了行李箱的收纳整理盒（说真的，现在就去买几个吧——我们永远觉得不够用！），并将同样的逻辑应用到使用角色的 Ansible 剧本中。

角色或许是 Ansible 中最棒的功能之一。看似简单却功能强大，它们是 Ansible 中可重用代码的基础，让我们得以"偷懒"。需要编写的代码越少，能实现的逻辑越简单，我们（以及所有人）的生活就越好。我们逐步将现有的 Ansible 剧本拆分为角色，这个过程比最初想象的要复杂。我们将剧本拆分为两个角色：一个用于 Web 服务器设置，另一个用于防火墙配置。

在本章末尾，我们探讨了使用角色的不同方式：导入和包含。我们解释了实际区别，以及 Ansible 在处理这两种截然不同的任务类型时的行为。通常我们更倾向于使用 `include_role`；它相对容易理解，并支持更高级的逻辑，例如对角色进行循环。然而它也有一些缺点，因此请根据具体用例谨慎选择。两种方式都是有效的 Ansible 用法，你会在实际项目中看到多种风格。

