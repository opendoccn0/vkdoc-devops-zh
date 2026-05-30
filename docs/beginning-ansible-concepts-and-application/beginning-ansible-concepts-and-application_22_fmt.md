# 8. 处理变更

一切都在变化。没有什么比这更真实的了，尤其是在管理你经常处于不断变化状态的基础设施时。配置文件、内容和应用程序版本时刻都在变化。这意味着我们需要一种方法，在变更发生时进行处理，而在其他时候则保持原样，以免破坏当前运行良好的部分。这是幂等性的核心原则。

想想你手机上的消息应用。如果你每次拿起手机都不得不检查消息应用以确定是否有新消息需要处理，你会浪费多少时间和精力？这会对你的生活服务造成多大的干扰？影响会非常大！这就是为什么我们有通知。通常，消息应用的图标上会显示一个带有数字的小红点，其设计目的就是*通知*我们某些事情发生了变化。无论你收到了多少条消息，只需要一个通知就能知道这个应用需要你关注。实际上，每一条消息都是唯一的，我们会为每一条消息收到一个通知——但无论消息数量多少，我们只需要打开应用一次就能阅读所有消息。

如果我们能用 Ansible 剧本为我们的服务做同样的事情，那岂不是很棒？嗯，我们很幸运！Ansible 正好提供了这样的功能，即*处理器*——这是一种特殊类型的任务，专门设计用于*处理通知*。

你可能已经注意到，我们之前通过两个具体任务来处理 nginx 配置的更改：一个是*推送配置文件*，另一个是*重启 nginx*。重启 nginx 这个任务，就其本质而言，是**不**幂等的——它总是会重启 nginx。在现实世界中，我们不希望每次运行 Ansible 剧本时都重启 nginx，因为这会影响服务（想想：短暂的服务中断）。如果没有任何变化，为什么要为我们的用户制造不必要的干扰呢？我们只应该在配置实际发生变化时才重启或重新加载配置。

## 什么是处理器？

尽管处理器的名称不同，并且在你的 Ansible 剧本目录结构中存放的位置也不同，但它本质上只是另一个*任务*。根据这个定义，处理器可以执行任务能做的任何事情；它可以调用任何模块，并搭配任意组合的属性。

然而，与普通任务相反，处理器不会作为剧本的一部分运行。处理器**仅当**它被剧本中的另一个任务直接*通知*有变更时才会运行。这类似于：除非你有通知，否则打开你的消息应用意义不大。这是一种特定的条件逻辑形式，其执行依赖于其他任务的输入。

## 编写你的处理器

我们将再次使用第 7 章中简单的 nginx 配置。如果你手头没有该配置，请下载源代码并在名为 `chapter08` 的目录中找到它。

打开剧本 `webservers.yml` 并确保内容如下。如果你是从这里开始，则需要完整的文件内容；否则，请关注**粗体**部分的增加内容：

```
- hosts: webservers
  become: true
  handlers:
    - name: 重新加载 nginx
      service:
        name: nginx
        state: reloaded
  tasks:
    - name: 确保 nginx 已安装
      apt:
        name: nginx
        state: present
    - name: 配置 nginx
      template:
        src: nginx-default.j2
        dest: /etc/nginx/sites-available/default
      notify: "重新加载 nginx"
    - name: 将网站内容推送到 web 根目录
      template:
        src: index.html.j2
        dest: /var/www/html/index.html
    - name: 防火墙 - 允许 SSH 连接
      ufw:
        rule: allow
        name: OpenSSH
    - name: 防火墙 - 允许网站连接
      ufw:
        rule: allow
        port: "{{ http_port }}"
    - name: 防火墙 - 拒绝所有其他连接
      ufw:
        state: enabled
        policy: deny
    - name: 验证 http_port 是否正常工作
      wait_for:
        host: "{{ ansible_host }}"
        port: "{{ http_port }}"
        timeout: 5
      connection: local
```

如前所述，处理器只是定义在剧本中不同位置的任务。在本例中，它们被放在 *handlers*（处理器）标题下，而不是 *tasks*（任务）标题下——这告诉 Ansible 以不同的方式对待它们。

运行此剧本，我们可以看到刚刚添加的处理器是*惰性的*，意味着它**不会**被运行：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Ensure nginx is installed] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Configure nginx] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Reload nginx for new config] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow website connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Deny everything else] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Validate that the http_port is working] ****
ok: [web-002.local]
ok: [web-001.local]
```

纵观以上输出，名为“*Reload nginx*”的新处理器根本没有运行。然而，我们可以注意到原始任务“*Reload nginx for new config*”被标记为 `changed`，这正暴露了我们在本章开头讨论的问题——即无论配置是否变化，这个剧本都会**总是**重新加载 nginx。

但我们添加的处理器呢？它什么也没做。虽然我们添加了处理器，但还没有通知它变更，因此它没有运行。它不知道自己应该运行。让我们再次修改剧本，这次是**删除**原始的“*Reload nginx for new config*”任务，并为新的“*Reload nginx*”处理器**添加**通知：

```
- hosts: webservers
  become: true
  handlers:
    - name: 重新加载 nginx
      service:
        name: nginx
        state: reloaded
  tasks:
    - name: 确保 nginx 已安装
      apt:
        name: nginx
        state: present
    - name: 配置 nginx
      template:
        src: nginx-default.j2
        dest: /etc/nginx/sites-available/default
      notify: "重新加载 nginx"
    [删除]
    - name: 为新配置重新加载 nginx
      service:
        name: nginx
        state: reloaded
    - name: 将网站内容推送到 web 根目录
      template:
        src: index.html.j2
        dest: /var/www/html/index.html
    [为节省篇幅，截断部分内容]
```

重要提示

编写剧本时请注意缩进。`notify` 关键字与模块名称的缩进级别一致；它是任务的属性，而不是模块本身的属性。

让我们再次运行该剧本：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Configure nginx] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Push website content to the web root] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow website connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Deny everything else] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Validate that the http_port is working] ****
ok: [web-001.local]
ok: [web-002.local]
```

仍然没有新处理器运行的迹象。哪里出了问题？完全没有问题。被设置为通知处理器“`Configure nginx`”的任务对两个 web 服务器主机都显示 `ok` 状态，意味着它没有发生变更。

这是一个重要的观察点——除非有必要，否则处理器不会被通知。Ansible 确定需要通知的**唯一条件**是任务是否对主机做了*变更*，在这种情况下状态会显示 `changed`（还记得本书前面详细模式下的 `changed: true/false` 吗？）。在本例中，执行通知的任务是“`Configure nginx`”，并且它没有发生变更。

让我们修改配置模板，看看处理器如何运行。打开配置文件 `templates/nginx-default.j2` 并添加一行注释：

```
## 默认服务器配置
server {
    listen {{ http_port }} default_server;
    root /var/www/html;
    server_name _;
    {% if status_url is defined -%}
    location /{{ status_url }} {
        stub_status on;
    }
    {%- endif %}
}
```

完成后，再次运行剧本：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Ensure nginx is installed] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Configure nginx] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow website connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Deny everything else] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Validate that the http_port is working] ****
ok: [web-001.local]
ok: [web-002.local]
RUNNING HANDLER [Reload nginx] ****
changed: [web-002.local]
changed: [web-001.local]
```

这次，配置任务“`Configure nginx`”报告它已对两个 web 服务器主机（`web-001` 和 `web-002`）做了变更，并且在剧本运行结束时，出现了一条新消息“`RUNNING HANDLER`”，随后是我们之前编写的“`Reload nginx`”处理器在两个主机上运行。

### 处理器仅运行一次

需要注意的是，一个处理器可以在整个剧本中被通知任意多次。可能有多个任务需要触发一个处理器，例如升级软件包、添加模块、更改配置、修改内容、重启后端服务等——所有这些任务都可以通知*同一个*处理器。Ansible 会管理这些通知，使得该处理器只在剧本末尾运行一次。这确保了任何正在运行的服务受到最小的必要中断。

### 处理程序通常会在最后执行

在前面的剧本执行中，还需注意的另一件事是，验证 `http_port` 是否正常工作的任务是在**重新加载 Nginx** 的处理程序*之前*执行的。在这个特定的运行中，这恰好是可行的，因为 Nginx 已经在之前的运行中配置完成，因此已经在正确的端口上监听；然而，这种情况并非总是如此。如果我们在一个全新的主机上运行 Ansible，那么“`验证 http_port 是否正常工作`”的任务将会失败，因为 Nginx 尚未重启以加载其新配置。

这种顺序很重要。处理程序通常在一个任务块的末尾运行。目前，它们是在剧本的末尾运行（请记住一个剧本可以包含多个 play），但稍后当我们开始研究角色时，会看到一个“任务块”可以拆分为多个剧本概念，例如 `pre_tasks`、`roles` 和 `post_tasks`。在每个任务块的末尾，该部分的处理程序都会运行。

处理程序总是按照它们在剧本文件中定义的顺序运行，而不是按照它们被通知的顺序运行。这一点非常重要，如果你有多个必须以特定顺序运行的处理程序，那么你必须按照这个顺序编写它们——通知它们的顺序不会产生任何影响。当你在一个结构化的剧本中从许多不同的地方通知处理程序时，这非常有用，因为你无需担心为了适应处理程序的顺序而重新调整剧本的流程。

你可以打破此规则，通过“刷新”处理程序来强制它们在你的剧本中的任何时候运行。如果你知道在处理程序运行之后才能继续执行下一组任务，那么这会很有用，并且它可以出现在剧本中的任何位置。它通过使用一个新关键字 `meta` 来触发：

```
- hosts: webservers
become: true
handlers:
- name: Reload nginx
service:
name: nginx
state: reloaded
tasks:
- name: Ensure nginx is installed
apt:
name: nginx
state: present
- name: Configure nginx
template:
src: nginx-default.j2
dest: /etc/nginx/sites-available/default
notify: "Reload nginx"
- meta: flush_handlers
```

现在，“`重新加载 Nginx`”处理程序将在“`配置 Nginx`”任务之后立即运行，而不再像以前那样在任务组末尾运行。重要的是，它会在 `http_port` 验证任务之前运行。

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Configure nginx] ****
changed: [web-002.local]
changed: [web-001.local]
RUNNING HANDLER [Reload nginx] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow website connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Deny everything else] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Validate that the http_port is working] ****
ok: [web-001.local]
ok: [web-002.local]
```

### 使用 listen 对处理程序进行分组

尽管上述方法确实有效，但在你的剧本中到处使用 `flush_handlers` 很快就会变得令人困惑，并且在某种程度上违背了其目的。一个更好的选择可能是也将 `http_port` 验证做成一个处理程序，并在对 Nginx 配置进行更改时也触发它。然而，一个任务只能通知一个处理程序。

有时，将处理程序分组并一起通知会很有用。想象一下，当你对应用服务进行更改时，你还想重新加载前端 Web 服务器；或者当重新加载数据库服务时，你也必须重新加载该服务的消费者，以便它能够平滑地重新连接。使用原始的处理程序很难做到这一点。

为此，Ansible 支持一种称为“订阅”的概念，即让处理程序订阅一个*通知主题*，并让你的任务通知该*主题*发生了更改，而不是直接通知处理程序。把这想象成订阅一个数字电视套餐——你选择了娱乐套餐，结果可以观看任意数量的额外电视频道，但你的账单只显示你订阅的*主题*（娱乐）；并且许多其他人可能也订阅了相同的主题并收到相同的频道。通知主题和处理程序也是如此——许多处理程序订阅一个主题，你则通知该主题发生了更改。结果是，一旦主题被通知发生了更改，所有已订阅的处理程序都将在相应的时间运行。

需要记住的一点是，你不需要严格定义你的主题。它被监听/通知的事实就意味着它隐式存在；没有特殊的咒语来创造它。这使得它的使用变得极其简单，只需告诉处理程序监听该主题上的通知即可，*此外*还可以像我们之前看到的那样进行通常的直接通知。

让我们修改我们的处理程序以使用一个通知主题，并移除我们在上一步中添加的 `flush_handlers` 任务。我们还将把 `http_port` 验证任务迁移为一个处理程序，并让它订阅*同一个*通知主题：

```yaml
- hosts: webservers
  become: true
  handlers:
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
  tasks:
    - name: Ensure nginx is installed
      apt:
        name: nginx
        state: present
    - name: Configure nginx
      template:
        src: nginx-default.j2
        dest: /etc/nginx/sites-available/default
        force: yes
      notify: "Reload web services"
    - name: Push website content to the web root
      template:
        src: index.html.j2
        dest: /var/www/html/index.html
    - name: Firewall - Allow SSH connections
      ufw:
        rule: allow
        name: OpenSSH
    - name: Firewall - Allow website connections
      ufw:
        rule: allow
        port: "{{ http_port }}"
    - name: Firewall - Deny everything else
      ufw:
        state: enabled
        policy: deny
```

现在，修改 `template/nginx-default.j2` 文件并移除我们之前添加的注释行。该行的内容并不重要；我们只是确保 Ansible 中的配置文件与服务器上的不同，以触发一个“更改”。然后运行剧本：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Configure nginx] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [Push website content to the web root] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow website connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Deny everything else] ****
ok: [web-002.local]
ok: [web-001.local]
RUNNING HANDLER [Reload nginx] ****
changed: [web-002.local]
changed: [web-001.local]
RUNNING HANDLER [Validate that the http_port is working] ****
ok: [web-002.local]
ok: [web-001.local]
```

这两个处理程序都运行了，这次是基于它们订阅了相同的通知主题“*重新加载 Web 服务*”。我们可能有很多处理程序都订阅了这个通知主题——一旦收到通知，所有订阅了该主题的处理程序都会被通知运行。这是管理重新加载服务时复杂交互的一个极好方法。

同样重要的是要注意，处理程序是按照它们在剧本中编写的顺序运行的。通知它们的方式或时间无关紧要，它们将*始终*按照定义的顺序运行。在这种情况下，这一点至关重要，因为我们在测试 Nginx 是否可访问之前必须重新加载它。

## 练习：修改升级剧本，仅在需要时重启

在软件包升级时实施重启的简单方法是使用一个处理器，在升级包任务完成后直接执行重启。这在测试阶段可能完全够用，但可能会导致时间浪费。在 Debian/Ubuntu 系统上，并非所有软件包升级都需要重启；实际上需要重启的情况很少。为此，当可能需要进行重启时，系统会创建一个名为 `/var/run/reboot-required` 的文件。

修改 `upgrade.yml` 剧本以考虑这一情况。

我们以自动重启为例来熟悉 Ansible 的概念。在生产环境中，你几乎不会仅仅因为某个软件包更新提示需要重启就简单地重启主机。你需要考虑多种因素，包括维护窗口期、自动故障转移等。