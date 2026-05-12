# 10. 构建负载均衡器：控制流程

到目前为止，我们构建的剧本几乎没有需要进行关键决策或特殊流程控制的需求，因为我们只构建了一种类型的主机——Web 服务器。我们已经看到可以对多个主机运行同一个剧本，从而创建多个 Web 服务器。这正是 Ansible 的亮点所在。任何时候，我们都可以轻松地快速启动新的 Web 服务器并大规模横向扩展。我们可以通过一次剧本运行将基础设施迁移到新提供商，构建预发布环境来测试新功能，等等。

但仍有改进空间。目前，我们依赖剧本的结构来定义任务的执行顺序。这在小型剧本中效果良好，但随着规模扩大，各种任务和角色之间的依赖关系网络会变得难以管理，这经常导致错误。不过，Ansible 为我们提供了所有问题的解决方案；具体来说，我们可以通过多种机制控制流程，例如将剧本拆分为多个"场景"、使用可定位的标签（可以理解为：任务集的独特标签）以及条件判断——仅当满足特定条件时才执行特定任务（类似于大多数编程语言中的 `if` 语句）。

其他时候，我们可能需要在本地机器上仅运行一次特定任务（例如生成 API 密码，然后可在多个目标主机上使用）——Ansible 也能做到。我们可能希望重复执行某个任务多次，例如使用 `apt` 安装十个软件包——将任务定义十次效率低下，而且我们完全不需要这样做。

我们在前几章中已经涉及了其中一些概念；然而本章将更详细地解释所有这些内容。我们将修改现有剧本以展示标签的强大功能，同时引入新系统——负载均衡器，使我们能够同时利用两个 Web 服务器，同时为客户提供单一访问端点。我们将以多种不同形式使用条件判断，并对列表进行循环以正确配置负载均衡器，同时允许 Web 服务器无限横向扩展。从这里开始，我们将把所有内容整合在一起，真正实现一个可运行的解决方案。

## 负载均衡器简介

此前，我们构建了两个 Web 服务器，分别名为 `web-001` 和 `web-002`，并通过 Web 浏览器单独访问它们以确认能正常接受连接。在生产系统中，随着需求增长，我们可能拥有许多 Web 服务器，因此通常会在它们前面放置一个负载均衡器来分发传入连接。这可以减少单个服务器上的整体负载，消除 Web 服务器可能出现的单点故障（尽管在我们的示例中，负载均衡器本身引入了新的单点故障），并确保我们可以根据容量需求横向扩展 Web 服务器。

**注意：** 我们刻意保持设置简单，以便让你专注于 Ansible 本身。此处的示例设置通常不是运行大规模网站的最佳方法，但可以作为合理的自助入门起点。

我们将使用的特定负载均衡器名为 HAProxy（[haproxy.​org](http://haproxy.org)），这是一个免费的开源应用程序，快速且高效。几乎所有 Linux 发行版的包管理器都提供该软件，并且入门 HAProxy 相对简单；因此软件选择不会成为我们的障碍。

我们不会深入探讨 HAProxy 的配置概念，因为这超出了本书的范围，但本质上包括前端（访客传入的连接）和后端（一组执行我们的代码并返回内容的应用程序服务器）。

在下图中，我们展示了目标设置的样子，包括前端（用户 ➤ 负载均衡器）和后端（负载均衡器 ➤ Web 服务器）：

![](img/497007_1_En_10_Fig1_HTML.png)

**图 10-1** 负载均衡器目标设置

我们将使用 Ansible 剧本实现这种可重复的基础设施，并在本章中逐步添加功能。

## 安装负载均衡器

基于我们已经学到的知识，并使用前几章的 Ansible 代码，让我们为负载均衡器创建一个新角色。我们将此角色命名为 `load_balancer`：

```
> mkdir -p roles/load_balancer/{tasks,templates,handlers,meta}/
```

**注意：** 角色名称应仅包含小写字母 a–z、0–9 和 `_`（下划线）。角色名称来自目录名，因此我们必须确保目录符合此命名规范。

我们将从一个简单的角色开始，该角色将安装 HAProxy 并设置基本的配置文件管理。目前，它不会将流量转发到 Web 服务器；我们稍后会添加该功能。

### 为 HAProxy 创建新处理程序

由于我们将像修改 nginx 那样修改 HAProxy 的配置文件，我们需要一种在配置更改时有条件地重启服务的方法。为此，我们需要一个处理程序：

**roles/load_balancer/handlers/main.yml**

```
- name: 重载 HAProxy
  service:
    name: haproxy
    state: reloaded
```



### 添加简单的前端配置

前端至关重要，因为它指示 HAProxy 在特定端口上监听传入连接并处理这些请求。此配置非常基础，用于启动一个前端并启用 HAProxy 内置的统计端点，以便我们能够确认安装按预期工作：

**roles/load_balancer/templates/frontend.cfg.j2**

```
frontend awesome_ansible
bind *:{{ http_port }}
stats uri /haproxy?stats
```

### 添加防火墙依赖

与 Web 服务器一样，负载均衡器依赖核心防火墙的正确配置才能正常运行。现在，我们为该角色添加此依赖。为简单起见，我们可以直接从 Web 服务器角色复制依赖文件，因为内容完全相同：

```
> cp roles/{webserver,load_balancer}/meta/main.yml
```

> **注意：**
> 这里的花括号是一种称为花括号扩展的特殊 bash 约定。花括号内的值以逗号分隔，将被展开成两个独立的文本字符串或参数，最终结果与以下命令等效：
>
> `cp roles/webserver/.. roles/load_balancer/..`

### 整合所有内容

在接下来的角色中，我们将引入一个名为 `assemble` 的新模块。使用它是因为 HAProxy 本身不支持多个配置文件片段，为了确保配置的动态性和易于管理，我们使用 `assemble` 模块将多个配置文件合并（拼接）成单个所需的 `haproxy.cfg` 文件。

我们还将介绍一些更高级的概念，例如通过在 `copy` 模块上使用 `force: no` 选项来避免覆盖已存在的文件，以及通过在组装后传递验证命令给 `assemble` 模块来验证生成的配置文件。让我们付诸实践，看看效果如何：

**roles/load_balancer/tasks/main.yml**

```
- name: Install HAProxy
  apt:
    name: haproxy
    state: present
    cache_valid_time: 60
- name: Create configuration directory
  file:
    path: /etc/haproxy/fragments
    state: directory
- name: Copy original configuration file
  copy:
    src: /etc/haproxy/haproxy.cfg
    dest: /etc/haproxy/fragments/00_defaults.cfg
    remote_src: yes
    force: no
- name: Setup frontends
  template:
    src: frontends.cfg.j2
    dest: /etc/haproxy/fragments/40_frontends.cfg
- name: Build configuration from fragments
  assemble:
    src: /etc/haproxy/fragments/
    dest: /etc/haproxy/haproxy.cfg
    validate: "haproxy -f %s -c"
  notify: Reload HAProxy
- name: Firewall - Allow website connections
  ufw:
    rule: allow
    port: "{{ http_port }}"
```

**load_balancers.yml**

```
- hosts: load_balancers
  become: true
  tasks:
    - name: Build load balancers
      include_role:
        name: load_balancer
```

您可能会疑惑为什么主机组使用复数 `load_balancers`，而角色名称使用单数 `load_balancer`。这是因为该角色用于配置单个负载均衡器，但它可以被应用于包含在 `load_balancers` 主机组中的多个主机。

### 构建负载均衡器

现在运行 `load_balancers.yml` 剧本，如果以上所有步骤都顺利，您应该立刻得到一个正常运行的 HAProxy 安装。如此小的努力就能获得不错的结果！

如果尚未启动，您可能需要通过 vagrant 启动负载均衡器主机。现在就在您的本地机器上执行此操作：

```
> vagrant up lb-001
```

然后从 Ansible 控制器（使用 `vagrant ssh controller`）执行：

```
> ansible-playbook load_balancers.yml
PLAY [load_balancers] ****
TASK [Gathering Facts] ****
ok: [lb-001.local]
TASK [Setup Firewall] ****
TASK [firewall : Firewall - Allow SSH connections] ****
changed: [lb-001.local]
TASK [firewall : Firewall - Deny everything else] ****
changed: [lb-001.local]
TASK [Build load balancers] ****
TASK [load_balancer : Install HAProxy] ****
changed: [lb-001.local]
TASK [load_balancer : Create configuration directory] ****
changed: [lb-001.local]
TASK [load_balancer : Copy original configuration file] ****
changed: [lb-001.local]
TASK [load_balancer : Setup frontends] ****
changed: [lb-001.local]
TASK [load_balancer : Build configuration from fragments] ****
changed: [lb-001.local]
TASK [load_balancer : Firewall - Allow website connections] ****
changed: [lb-001.local]
RUNNING HANDLER [load_balancer : Reload HAProxy] ****
changed: [lb-001.local]
```

### 验证安装成功

假设一切按计划进行，剧本按预期完成，您现在应该有一个运行中的 HAProxy 服务并启用了统计功能。您可以通过前端从 HAProxy 访问这些统计信息，这意味着您可以在 Web 浏览器中访问以下 URL：

[`lb-001.local/haproxy?stats`](http://lb-001.local/haproxy?stats)

或

[`192.168.98.121/haproxy?stats`](http://192.168.98.121/haproxy?stats)

您应该会看到一个页面，显示我们之前创建的前端 `awesome_ansible` 的统计信息。

![图 10-2](img/497007_1_En_10_Fig2_HTML.jpg)  
*图 10-2 HAProxy 统计输出*

## 设置后端：配置模板中的循环

为了使负载均衡器发挥效用，它需要与后端的 Web 服务器通信以提供内容。用 HAProxy 的术语来说，一组接收连接的服务器被称为 `backend`（后端）。

我们有一个由两台 Web 服务器组成的后端池。HAProxy 需要知道如何连接到这两台 Web 服务器，因此 Ansible 需要将该配置推送到负载均衡器；然而，这里真正重要的是配置是 `动态的`。当我们稍后向设置中添加更多 Web 服务器时，我们不希望手动修改 `load_balancer` 角色中的某个配置文件；我们希望它能自动检测到变化并为我们重新配置负载均衡器。

这正是循环的用武之地。在 Ansible 中，主要有两种循环方式：

1.  在任务上使用 `loop`/`with_items` 参数（稍后使用）
2.  在模板内部使用，我们现在将使用这种方式

### 创建后端

让我们为后端创建一个新的配置模板，并快速了解如何定义循环来自动设置我们的后端 Web 服务器：

**roles/load_balancer/templates/backends.cfg.j2**

```
backend web_servers
    balance roundrobin
{% for host in groups.webservers %}
    server {{ host }} {{ host }}:{{ hostvars[host].http_port }}
{% endfor %}
```

> **注意：**
> 我们使用了一个特殊变量 `hostvars` 来访问直接分配给正在解析的特定主机的变量或 facts。通过这种方式，我们知道每个 Web 服务器的唯一 IP 和端口。

将此任务添加到角色中，直接放在 *Setup frontends（设置前端）* 任务下面：

```
- name: Setup frontends
  template:
    src: frontends.cfg.j2
    dest: /etc/haproxy/fragments/40_frontends.cfg
- name: Setup backends
  template:
    src: backends.cfg.j2
    dest: "/etc/haproxy/fragments/90_backends.cfg"
```

### 连接前端与后端

为了连接前端和后端，我们需要按如下方式修改位于 `roles/load_balancer/templates/frontends.cfg.j2` 的前端模板：

```
frontend awesome_ansible
    bind *:{{ http_port }}
    stats enable
    default_backend web_servers
```



### 执行剧本

```bash
> ansible-playbook load_balancers.yml
```

运行此剧本将在服务器上生成一个名为 `/etc/haproxy/fragments/backends.cfg` 的文件，其内容如下：

```bash
> ssh lb-001.local cat /etc/haproxy/fragments/backends.cfg
backend web_servers
balance roundrobin
server web-001.local web-001.local:8080
server web-002.local web-002.local:8080
```

通过网页浏览器访问前端，您应能获取到由 Web 服务器后端提供的内容：

[`http://lb-001.local/`](http://lb-001.local/)

或

[`http://192.168.98.121/`](http://192.168.98.121/)

您应该会看到来自某个 Web 服务器的网站内容。由于我们配置后端使用轮询方式进行负载均衡，刷新页面时，内容会依次从另一个 Web 服务器 `web-001` 和 `web-002` 提供。您可以通过我们之前在每台 Web 服务器的 `index.html` 中添加的主机名来辨别这一点。

**恭喜** – 您已成功搭建了一个可运行的负载均衡器！

## 整合

本书开篇提到，一个剧本可以包含多个剧幕（plays），每个剧幕由一组针对特定目标主机的任务集合组成。然而，我们目前为每类主机构建了两个独立的剧本：*webservers* 和 *load_balancers*。

仔细观察 `webservers.yml` 和 `load_balancers.yml` 这两个剧本，您可能会发现一些相似之处：

1. 我们在每个剧本中都运行了两次防火墙角色，一次作为依赖，一次作为显式的 `include_role`。这并未遵循 DRY（不要重复自己）原则。
2. 两个剧本看起来惊人的相似。

我们还引入了这些剧本之间的相互依赖关系。负载均衡器配置了动态后端配置，该配置会随着 Web 服务器数量的变化而改变。按照当前的剧本格式，只要对 Web 服务器的配置做出更改（例如添加新 Web 服务器或更改端口号），就需要同时执行 `webservers.yml` *和* `load_balancers.yml`。

因此，我们希望将它们合并为一个只需运行一次的单一剧本。但每个角色都针对不同的主机组，那么我们如何确保仅使用 Web 服务器角色来配置 Web 服务器，同时让负载均衡器使用 `load_balancer` 角色呢？这就需要引入多重剧幕（multiple plays）。

多重剧幕允许我们通过使用所有熟悉的构建块（例如被分组到剧幕中的 `include_role` 任务）来显式控制剧本的执行流程。请记住，剧幕的作用是将任务和角色与一组目标主机关联起来。

对于当前的剧本，我们将定义两个剧幕：

1.  目标为 Web 服务器主机组，并应用 webserver 角色
2.  目标为负载均衡器主机组，并应用 `load_balancer` 角色

### 构建单一配置剧本

为此，我们可以将所有现有剧本合并为一个，同时将重复的防火墙 `include_role` 迁移到一个新的剧幕中：

**provision.yml**

```yaml
- hosts: webservers
become: true
tasks:
- name: 构建 Web 服务器
include_role:
name: webserver
- hosts: load_balancers
become: true
tasks:
- name: 构建负载均衡器
include_role:
name: load_balancer
```

### 执行配置剧本

执行此剧本时，Ansible 将按顺序依次处理我们指定的每个剧幕。这意味着，防火墙将首先在所有主机上进行配置，然后进入下一个剧幕设置 Web 服务器，最后配置负载均衡器。

考虑到负载均衡器依赖于后端的 Web 服务器，这种顺序是合理的——我们需要在负载均衡器发挥作用之前确保后端服务器已经启动并可访问。所有主机都依赖于基本的防火墙设置，因此我们将该剧幕放在剧本的最前面。这样，当您以后再次查看这些剧本时，也无需记忆正确的执行顺序。

运行新剧本（由于现在应该已经很熟悉了，我们将不包含输出）：

```bash
> ansible-playbook provision.yml
```

## 使用标签

结构化的剧本非常出色；仅通过阅读高级别的剧本，就能非常清楚地知道将要运行什么以及以何种顺序运行。角色以描述结果而非动作的方式进行定义，而剧本来讲述一个故事。然而，在这光滑的外表之下，却隐藏着一个烦人的细节。

考虑这样一种情况：我们添加一条新的默认防火墙规则以允许访问某个新的管理工具，或者更改 SSH 端口。我们将需要对每台主机执行完整的剧本，这包括重新配置 Web 服务器、可能重启服务（取决于我们剧本的设计方式），从而在总体上浪费大量时间。随着我们规模扩大并覆盖全球的远程服务器，这一点尤为突出。防火墙任务分散在各个角色中，但如果我们可以*只*运行那些更新防火墙规则所必需的任务，而保持其他所有内容不变，岂不是更好？

一种实现方法是将所有防火墙规则都放在一个单一的防火墙角色中。但这感觉不对——我们会失去每个运维服务拥有其自身角色的灵活性，并降低其可重用性。例如，我们可能希望配置 Web 服务器监听使用 TLS 的 443 端口，并希望此防火墙规则位于 Web 服务器角色内，以便更新这些相互关联的配置时清晰明了、易于管理且可重用。相反，SSH 端口则需要在一个集中的位置定义，因为它对所有主机都是一致的，并且与 Web 服务器或负载均衡器组件无关。由此引入*标签*。

标签就是分配给任务的简单标记，我们可以在运行剧本时只定位特定的标签，结果只有被分配了该标签的任务才会被执行。所有其他任务都将被跳过。通过在我们所有角色中与防火墙配置相关的所有任务上添加 `tag: firewall`，我们就可以实现更改防火墙设置而无需触及任何其他内容的能力。



### 添加防火墙标签

我们需要找到并修改所有防火墙规则。这包括那些出现在 `webserver`、`load_balancer` 和 `firewall` 角色中的规则。你需要按照以下方式为每个任务添加 `firewall` 标签：

```
- name: 防火墙 - 允许网站连接
  ufw:
    rule: allow
    port: "{{ http_port }}"
  tags:
    - firewall
```

在 YAML 中，以这种方式定义的 `tags` 是一个值列表，其中每个元素（由连字符表示）都将应用于该任务。你也可以将单个标签分配为字符串，但作者倾向于为后续变更进行设计——因此，提前创建一个列表更有意义。

由于我们使用的是 `include_role`（动态包含），它在运行时解析而非预计算，而这些 `include_role` 定义在 Ansible 中只是任务，如果我们不为它们分配标签，那么在针对诸如 `firewall` 这样的标签执行时，它们将不会匹配，因此完全不会执行。显然，将 `firewall` 标签分配给 `webserver` 和 `load_balancer` 的 `include_role` 定义并不太合理，因为它们并非专门的防火墙角色；但这是传递标签的预期方式。然而，我们并不想在角色内部和剧本级别管理一个完整的标签清单。因此，我们需要告诉 Ansible *始终*包含*所有*角色，这样我们就能始终访问这些角色内部的标签。这是一个以前不存在的复杂性，可能让人非常困惑——幸运的是，解决方案很简单，但并不优雅。

我们通过为每个 `include_role` 添加一个名为 `always` 的特殊标签来实现这一点。还有一个相反的特殊标签 `never`，它会导致该任务在 Ansible 剧本执行期间永远不会运行。

为 `provision.yml` 剧本中的所有 `include_role` 添加 `always` 标签。

示例：

```
- hosts: webservers
  become: true
  tasks:
    - name: 构建 Web 服务器
      include_role:
        name: webserver
      tags:
        - always

- hosts: load_balancers
  become: true
  tasks:
    - name: 构建负载均衡器
      include_role:
        name: load_balancer
      tags:
        - always
```

我们介绍这些内容只是为了全面展示标签和 `include_role` 如何交互。配置和结构化剧本的方式有很多种，我们确实建议多阅读关于 `import_role`、`include_role` 及其对标签影响等方面的内容，才能真正理解何时以及如何有效使用每一种方式。

### 仅执行防火墙任务

要执行剧本运行，并且*仅包含*带有新标签 `firewall` 的任务，只需提供额外的 `tags` 参数：

```
ansible-playbook provision.yml --tags firewall
```

### 跳过防火墙任务

相反，要跳过所有带有 `firewall` 标签的任务，你可以简单地将 `skip-tags` 参数传递给 `ansible-playbook`：

```
ansible-playbook provision.yml --skip-tags firewall
```

## 使用循环的防火墙规则

我们尚未设置 HTTPS，以避免证书生成和管理的复杂性，但假设我们暂时已经设置好了。当前的防火墙规则任务仅为 `http_port` 的值定义了一条规则，该值在 `group_vars/all` 中默认为端口 80，并在 `group_vars/webservers` 中被覆盖为 8080 用于 Web 服务器。

如果我们随后要在 HTTP 旁边设置 HTTPS（运行在端口 443），就需要定义一个额外的防火墙规则。然而，我们不需要定义额外的任务，因为 Ansible 允许使用一个名为 `loop` 的关键字通过不同的输入值对单个任务进行循环。

**注意：** 你可能之前见过 `with_*` 的各种用法，例如 `with_items`、`with_dict` 等。虽然它们依然有效，但 Ansible v2.5 引入了 `loop` 关键字，现在推荐用于大多数用例。

### 添加 `https_port`

首先，让我们在 `group_vars/all` 中添加一个默认的 `https_port` 变量：

```yaml
http_port: 80
https_port: 443
```

现在，我们可以修改负载均衡器的防火墙任务，通过将它们指定为 YAML 列表来循环处理 `http_port` 和 `https_port` 的值。按如下方式修改 `roles/load_balancer/tasks/main.yml`：

```
- name: 防火墙 - 允许网站连接
  ufw:
    rule: allow
    port: "{{ item }}"
  loop:
    - "{{ http_port }}"
    - "{{ https_port }}"
  tags:
    - firewall
```

### 执行防火墙任务

使用之前创建的 `firewall` 标签，执行剧本并将任务限制为带有 `firewall` 标签的任务：

```
> ansible-playbook provision.yml --tags firewall
```

这一次，为负载均衡器配置防火墙规则的任务将看起来与之前的剧本运行截然不同：

```
TASK [load_balancer : 防火墙 - 允许网站连接] ****
ok: [lb-001.local] => (item=80)
changed: [lb-001.local] => (item=443)
```

我们可以在输出中看到该任务执行了两次，一次 `item` 的值为 80 (`http_port`)，另一次 `item` 的值为 443 (`https_port`)。因此，**两个**防火墙规则现在都将存在于目标主机上。

## 总结

恭喜！所有这些小步骤汇聚成了重要的成果——你现在有了两台 Web 服务器，可以一键扩展，前端是一个轮询负载均衡器，它处理所有进来的连接，并动态配置以映射到你提供的任意数量的后端 Web 服务器。每台主机上的防火墙都按需精确配置，并且可以在每次剧本运行时根据需要定位或排除。

我们使用了一些更高级的概念来管理 HAProxy 配置文件，包括片段和 `assemble` 模块。我们在配置模板内部（遍历组成员并使用主机变量）和任务内部（使用 `loop` 关键字）对多个项目进行了循环，以在负载均衡器上配置多个防火墙端口。希望你也在此过程中掌握了一些基本的 HAProxy 知识。

现在我们有了一个功能齐全的 Web 栈，下一章将重点放在使其变得有用上。我们将把一个 WordPress 网站部署到我们的 Web 服务器上，并通过向负载均衡器前端添加 TLS 来探究一些基本安全措施，这需要生成证书，从而进一步拓展我们的 Ansible 技能。然后，我们将*销毁*整个栈，并使用本书迄今为止创建的 Ansible 剧本从头重建，以展示这样一个看似危险且难以逾越的任务实际上可以变得多么简单。

