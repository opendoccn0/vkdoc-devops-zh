# 成为 Ansible Jinja

我们之前多次提到配置文件，以及跨多个配置文件使用集中化变量的能力。我们曾将一些自定义的静态网站内容推送到 Web 服务器，并通过 Web 浏览器查看。

但是什么将所有这些串在一起呢？*如何*在我们的 Web 内容中使用变量，或者将 `http_port` 添加到 nginx 配置文件中，以确保 Web 服务器真的在 8080 端口上运行？

引入 Jinja2。

Jinja2 是一种强大的模板语言，它允许你有效地将配置（网站文件、配置文件）与流程（这些文件应放置在哪里，应安装并运行哪些服务）分离开来。它使我们能够将重要内容集中放在一处。

以之前的示例为例，当时我们将一些静态网站内容推送到主机，然后使用 `lineinfile` 模块就地修改它。这种方式并不具有声明性，因为我们本质上创建了一个程序化的流程：先推送初始内容，再用另一个 Ansible 任务进行修改。这些任务必须按特定顺序运行，并定义明确的操作，而不是最终所需的状态。查看这样的剧本并理解主机的最终状态会是什么样子，是极其困难的。

Jinja2 和 Ansible 的 `template` 模块允许你通过创建所谓的模板文件，将网站内容与任务分离开来。这些模板文件的格式就是 Jinja2。

起初，你的模板文件主要包含你的内容：纯文本配置文件、HTML 文件等。但随着时间的推移，你将开始用动态数据替换配置的静态部分，例如变量、条件逻辑（`if` 语句），甚至遍历多个数据点来生成配置元素——从而带来更高的灵活性和更强的功能。由于所有内容都在一个模板文件中，因此很容易看到最终结果的样子，并且修改一个结构与最终结果完全一致的文件也非常直观。

事实上，在我们今天运营的生产环境中，整个防火墙配置（涵盖数千个动态服务）都是通过单个 Jinja2 模板定义的——这使得新开发人员能够轻松上手并快速理解防火墙的结构。

## 变量与 Jinja2

上一章介绍了变量以及如何在剧本中使用它们。我们遇到了这种奇怪的变量格式，变量名被大括号包围：`{{ http_port }}`。

当时可能不明显，但这正是 Jinja2 在发挥作用。Ansible 在许多地方都使用 Jinja2，尤其是在处理变量时，因为它提供了大量功能来增强这个不起眼的变量。在此例中，`{{ }}` 是给 Jinja2 的指令，要求其将内部的内容解释为一个*表达式*，该表达式将被打印出来以替换包括大括号在内的所有内容。你可以将其视为 Jinja2 的 `print` 语句。它可以简单到只打印一个变量，但我们也可以在表达式中包含数学运算或逻辑运算。认识到这种变量替换是由一个功能强大的模板引擎（具备许多优秀功能）执行的之后，我们可以发挥更多创意。它并非简单的变量替换。

## 过滤器

Ansible 中使用 Jinja2 最常用的功能之一就是过滤器。过滤器允许你在大型列表或字典（例如 `ansible_facts` 中的内容）中*查找*数据，并在使用变量时*转换*其值。有大量可用的过滤器，截至撰写本文时已超过 50 个，每个过滤器都对变量执行单一操作：比如替换某些内容；将值转换为大写或小写；对数字进行四舍五入；从数字列表中查找最小值、最大值或总和；按字母顺序对元素列表进行排序；或者对字符串进行清理，使其在 URL 解析等特定操作中安全使用。

多个过滤器可以串联应用于单个变量。这是通过我们所谓的管道来实现的——将一个操作的*输出*作为下一个操作的*输入*。这就像 Linux 中的管道；事实上，Jinja2 使用相同的管道字符（`|`）来实现它。

让我们看一个过滤器实际应用的示例。使用我们之前看过的魔法变量 `{{ inventory_hostname }}`，我们可以确保它始终是大写的。

创建一个名为 `hostname.yml` 的新剧本：

```yaml
- hosts: webservers
  become: true
  gather_facts: no
  tasks:
    - name: 原始 inventory_hostname 值
      debug:
        msg: "{{ inventory_hostname }}"
    - name: 大写的 inventory_hostname
      debug:
        msg: "{{ inventory_hostname | upper }}"
    - name: 原始 inventory_hostname 值
      debug:
        msg: "{{ inventory_hostname }}"
```

这里定义了三个任务，都使用 `debug` 模块来打印消息。消息中包含一个使用之前介绍的 Jinja2 变量格式的变量，只是第二个任务使用了一个*管道*，将 `inventory_hostname` 变量的输出作为名为 `upper` 的函数的输入。

运行此剧本并观察三个任务的输出：

```
> ansible-playbook hostname.yml
PLAY [webservers] ****
TASK [原始 inventory_hostname 值] ****
ok: [web-001.local] =>
   msg: web-001.local
ok: [web-002.local] =>
   msg: web-002.local
TASK [大写的 inventory_hostname] ****
ok: [web-001.local] =>
   msg: WEB-001.LOCAL
ok: [web-002.local] =>
   msg: WEB-002.LOCAL
TASK [原始 inventory_hostname 值] ****
ok: [web-001.local] =>
   msg: web-001.local
ok: [web-002.local] =>
   msg: web-002.local
```

来自 `debug` 模块的 `msg:` 输出，在 `大写的 inventory_hostname` 任务中已被转换为全大写字符——这是通过在剧本中应用于该变量的 `upper` 过滤器实现的。

需要注意的重要一点是最后一个任务的结果，我们第二次打印了 `inventory_hostname` 的原始值。该值仍然是清单中定义的小写形式。第二个任务中应用于 `inventory_hostname` 的过滤器**仅**应用于该变量的那个实例。变量的值在输出前被转换，但实际变量保持不变。

我们可以根据需要在变量上串联任意数量的过滤器；每个过滤器将依次应用。一个相当无意义的例子是将主机名转换为大写，然后再转换为小写。修改 `hostname.yml` 剧本中的过滤器以匹配此内容：

```yaml
    - name: 大写的 inventory_hostname
      debug:
        msg: "{{ inventory_hostname | upper | lower }}"
```

并重新运行剧本：

```
> ansible-playbook hostname.yml
TASK [大写的 inventory_hostname] ****
ok: [web-001.local] =>
   msg: web-001.local
ok: [web-002.local] =>
   msg: web-002.local
```

这是一个毫无意义的更改，但它清楚地展示了过滤器管道。首先，变量值作为输入传递给 `upper` 函数，该函数将字符串转换为大写，正如我们之前所看到的；然后 `upper` 函数的输出作为输入传递给 `lower` 函数，该函数再次将字符串转换为小写。此后没有更多过滤器应用，因此输出是最终过滤器之后的结果——在这种情况下，是一个小写的主机名。

### `default()` 过滤器

在使用变量时，通常希望在变量被使用时提供一个默认值。这可以确保即使变量后来因某种原因未定义，剧本也不会出错。一个很好的例子是我们的 `http_port`。目前，我们依赖 `group_vars/all` 文件来设置默认值，但这意味着我们的剧本本身不易于重用。如果我们把这个剧本给其他人，他们也需要在其 Ansible 项目的某个位置添加 `http_port` 变量；否则，由于未定义变量，剧本将无法执行。

为 `http_port` 设置默认值很有用，但如果不移除我们之前通过变量所做的所有工作，将无法看到效果，因此不如让我们添加一个新功能：nginx 状态页面。状态页面可以放在你选择的任何 URL 上，但我们应该默认为一个合理的值。

再次打开 `webservers.yml` 剧本，让我们在**重启 nginx 以应用新配置** 任务之前添加一个新任务来添加状态页面配置：

```
- hosts: webservers
become: true
tasks:
- name: 确保 nginx 已安装
apt:
name: nginx
state: present
- name: 更改 nginx 端口
replace:
path: /etc/nginx/sites-enabled/default
regexp: "listen [0-9]+"
replace: "listen {{http_port | default(80)}}"
- name: 确保 nginx 状态已启用
blockinfile:
path: /etc/nginx/sites-enabled/default
insertafter: "^server {"
block: |
location /{{ status_url }} {
stub_status on;
}
- name: 重启 nginx 以应用新配置
service:
name: nginx
state: reloaded
```

**注意**

新任务中 `block:` 后面的字符是一个管道（`|`）。这告诉 YAML 接下来的内容是多行值。多行值在缩进结束时结束，与 YAML 中的其他所有内容一样。

我们正在使用另一个名为 `blockinfile` 的新模块，类似于 `lineinfile`，只是这个模块允许你提供要插入的整个文本块。我们还引入了一个新变量 `{{ status_url }}`，但到目前为止我们实际上还没有在任何地方定义它。

让我们运行剧本，看看会发生什么：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [收集事实] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [更改 nginx 端口] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [确保 nginx 状态已启用] ****
fatal: [web-001.local]: FAILED! =>
msg: |-
The task includes an option with an undefined variable. The error was: 'status_url' is undefined
The error appears to be in 'webservers.yml': line 16, column 7, but may
be elsewhere in the file depending on the exact syntax problem.
The offending line appears to be:
- name: Ensure nginx status is enabled
^ here
```

我们遇到了一个错误；新任务失败了。Ansible 打印的错误消息显示，我们试图使用的变量 `status_url` 是*未定义的*，意味着没有为此变量设置任何值。实践中，人们希望剧本能够使用合理的默认值工作。

再次打开 `webservers.yml`，修改该变量，添加一个有意义的默认值，在本例中为 `'status'`：

```
- name: 确保 nginx 状态已启用
blockinfile:
path: /etc/nginx/sites-enabled/default
insertafter: "^server {"
block: |
location /{{status_url | default('status')}} {
stub_status on;
}
```

现在再次运行同一个剧本，对未定义变量应用了默认过滤器。

```bash
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Change the nginx port] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx status is enabled] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Reload nginx for new config] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Allow website connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Deny everything else] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Validate that the http_port is working] ****
ok: [web-002.local]
ok: [web-001.local]
```

一切似乎都按预期运行。我们的默认过滤器已经从上一次运行中遇到的错误中恢复过来。让我们确认 nginx 状态页面确实可以通过默认 URL `/status` 访问：

[`http://web-001.local:8080/status/`](http://web-001.local:8080/status/)

或者

[`http://192.168.98.111:8080/status/`](http://192.168.98.111:8080/status/)

## 模板化

所以 Jinja2 有过滤器，并且它们非常强大——我们可以用多种方式操作字符串、列表和字典，设置默认值，甚至可以串联组合多个过滤器。但这只是 Jinja2 的起点。它真正的亮点在于作为一种*模板化*语言，这一点在 Ansible 中体现得淋漓尽致。

模板化允许你将内容和配置与操作分离开来，并进一步允许你使用变量和条件逻辑（例如 `if` 语句）在多个服务器上获得一致的配置，仅在每个主机、组或区域需要不同的配置部分进行差异化处理。举一个非常简单的例子，假设在我们的 `index.html` 主页上，我们希望插入提供页面的主机名。这是一个很好的第一步，因为它可以帮助你后期判断负载均衡器是否按预期工作。

在深入了解模板的细节之前，我们应该先熟悉一下 `template` 模块。与 Ansible 中的所有任务一样，模板只是我们从剧本中执行的另一个模块。一如既往，无论是通过 `ansible-doc` 还是在 Ansible 文档网站上，它都有详细的文档说明。事实上，在创建 `webservers.yml` 剧本时，我们使用了一个名为 `copy` 的模块将 `index.html` 主页从本地 Ansible 控制节点复制到 Web 服务器。我们向 `copy` 模块传递了名为 `src`（源文件名）和 `dest`（目标文件名）的属性。该模块会在相对于 Ansible 剧本名为 `files` 的目录中查找源文件——这正是我们之前创建的目录。

`template` 模块与 `copy` 模块非常相似；但是，在将文件复制到远程主机之前，`template` 模块会将源文件传递给 Jinja2，由模板引擎进行处理——这意味着我们可以直接在源文件中添加变量和控制结构。与 `copy` 模块期望在名为 `files` 的目录中找到源文件类似，`template` 模块期望在名为 `templates` 的目录中找到源文件。

### 模板化 index.html

在控制节点上的 Ansible 工作目录中，使用 `mkdir` 命令创建一个名为 `templates` 的新目录：

```
mkdir templates
```

创建一个名为 `templates/index.html.j2` 的新文件：

```
My website, served from {{ inventory_hostname }}
```

**注意** 我们在文件名末尾添加了 `.j2` 后缀，以表明这是一个 Jinja2 文件。这不是硬性要求，只是最佳实践。

请注意，Jinja2 变量就在模板中。由于模板在复制到服务器之前会被 Jinja2 解析，因此我们可以在模板内部使用 Jinja2 提供的所有功能。

现在在 `webservers.yml` 剧本中，将原来的 `index.html` 的 `copy` 任务替换为新的 `template` 任务，即：

```
- name: Push website content to the web root
  copy:
    src: index.html
    dest: /var/www/html/
    mode: u=rw,g=r,o=r
```

替换为：

```
- name: Push website content to the web root
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: u=rw,g=r,o=r
```

就是这样。你已经创建了你的第一个模板，而且它和我们之前用 Ansible 做的任何其他事情感觉差别不大。让我们运行剧本看看会发生什么：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Change the nginx port] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx status is enabled] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Reload nginx for new config] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
changed: [web-002.local]
changed: [web-001.local]
```

推送网站内容到 Web 根目录的任务产生了一次变更。这是因为新内容与 Web 服务器上已有的原始内容不同。与 Ansible 的其他模块一样，`template` 模块是*幂等*的，这意味着如果我们再次运行相同的剧本，该模块不会再做进一步更改。

要实际看到这个变化，你需要通过 Web 浏览器访问两个 Web 服务器并观察差异：

[`http://web-001.local:8080/`](http://web-001.local:8080/) 或 [`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

以及

[`http://web-002.local:8080/`](http://web-002.local:8080/) 或 [`http://192.168.98.112:8080/`](http://192.168.98.112:8080/)

每个服务器显示的网站现在都应该包含提供该页面的 Web 服务器主机名——这完全来自 Ansible 控制节点上的一个模板文件，使用了 Jinja2 变量。

### 模板配置文件

模板的另一个实用场景是创建包含动态内容的配置文件——无论这些文件是推送到单台主机还是数千台主机——模板都能为你的 playbook 带来灵活性和可读性。不妨回想一下当前配置 nginx 的方式：逐个任务地使用 `replace`、`lineinfile` 和 `blockinfile` 这类模块进行操作。久而久之，这些 playbook 会变得庞大且笨重；想要理解最终应用到 Web 服务器上的配置几乎是不可能完成的任务，而且这也不是我们宝贵时间的正确用法。

在 Ansible 中，有一种更加优雅的方式来表达你的配置文件并将其推送到主机，那就是使用模板。

为了实现这一点，我们既不直接修改核心的 `nginx.conf` 文件，也不使用 Ansible 模块来修改它，而是通过修改 nginx 配置目录中的 `sites-enabled/default` 文件，借助片段（snippet）的强大功能来实现。片段或包含文件允许你放入由主文件引用的额外配置文件。这对于需要动态修改配置的配置管理工具（如 Ansible）来说，是完美的解决方案。

如果你不熟悉 nginx 的配置结构，也没关系——我们会一起逐步讲解。

创建一个新文件 `templates/nginx-default.j2`：

```
server {
listen {{ http_port }} default_server;
root /var/www/html;
server_name _;
location /{{ status_url | default('status') }} {
stub_status on;
}
}
```

现在打开 `webservers.yml` 并**删除**以下任务：

```
- name: 确保 nginx 状态页面已启用
blockinfile:
path: /etc/nginx/sites-enabled/default
insertafter: "^server {"
block: |
location /{{ status_url | default('status') }} {
stub_status on;
}
- name: 修改 nginx 端口
replace:
path: /etc/nginx/sites-enabled/default
regexp: "listen [0-9]+"
replace: "listen {{ http_port }}"
```

在这些位置，*在* `重新加载 nginx 以应用新配置` 这个任务**之前**，**添加**以下用粗体标出的任务：

```
- name: 确保 nginx 已安装
apt:
name: nginx
state: present
- name: 配置 nginx
template:
src: nginx-default.j2
dest: /etc/nginx/sites-available/default
mode: u=rw,g=r,o=r
- name: 重新加载 nginx 以应用新配置
service:
name: nginx
state: reloaded
```

这应该能确保 nginx 配置模板先在 Ansible 控制节点上渲染，然后再被推送到 Web 服务器。那些不美观的任务已被替换为一个单一的模板任务，以及一个清晰明了的配置文件，该文件与最终在远程主机上的配置非常相似，只不过包含了一些重要的变量。现在让我们运行这个 playbook：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [收集 facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [配置 nginx] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [重新加载 nginx 以应用新配置] ****
changed: [web-002.local]
changed: [web-001.local]
```

新的配置已通过新增的 `配置 nginx` 任务推送出去，并且 nginx 已重新加载以应用新配置。现在我们必须确认 nginx 确实仍在提供我们的内容：

[`http://web-001.local:8080/`](http://web-001.local:8080/) 或 [`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

以及

[`http://web-002.local:8080/`](http://web-002.local:8080/) 或 [`http://192.168.98.112:8080/`](http://192.168.98.112:8080/)

理解这个模板文件是如何被渲染并推送到远程主机的，是值得的。我们可以通过手动连接到远程主机并查看该文件来实现这一点。在 Ansible 控制节点上只需一个命令即可完成：

```
> ssh web-001.local cat /etc/nginx/sites-available/default
server {
listen 8080 default_server;
root /var/www/html;
server_name _;
location /status {
stub_status on;
}
}
```

如你所见，变量已被替换为各自的值，并且使用了`default()`过滤器来自动补全状态页面的路径。

## 控制流程

也许，我们没有定义`status_url`是有原因的。可能只是我们忘记了，因此有一个合理的默认值。但如果预期是：**如果**没有设置`status_url`，那么它**就不应该**被启用呢？出于安全原因，当 Web 服务器面向公网时，这种情况经常发生，这样你就不会将内部状态信息泄露给外界。

### 条件判断

要实现这一点，我们需要将应用于`status_url`的默认过滤器替换为其他东西——即*条件判断*。条件判断是指只有当特定测试条件通过时，才会运行特定的代码分支。最常见的应用是使用**if**语句来确定条件是否为真，如果为真则执行某个操作，否则不做任何事。

打开`templates/nginx-default.j2`并添加一个条件检查，确保`status_url`在添加之前已被定义：

```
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

这里出现了一个神奇的新咒语，类似于 Jinja2 的打印语句，但又略有不同：`{% ... %}`。这些特殊字符告诉 Jinja2，它应该将里面的内容作为*语句*来处理，在这里是一个*if*语句。可以在语句内部引用变量，并且它们不需要通常的转义序列`{{ }}`，因为该语句本身已经在被 Jinja2 处理了——正如这里`status_url`的情况。Jinja2 语句是使用 Python 处理的，因此会有很多相似之处——例如，`is defined`是一种特殊的写法，表示该变量已被赋予一个值。你可能还记得之前第一次添加`status_url`时，Ansible 报错说变量未定义。这正是该语句要检查的状态。

最后，我们必须结束这个 if 语句。在语句开始`{% if ... %}`和语句结束`{% endif %}`之间的所有内容，**仅当**该语句为真时，才会被打印或包含在生成的文件中。

**注意：**你可能在这个例子中注意到，在语句转义序列的前后各有一个连字符。这是用于空白控制的，我们稍后会简要介绍。

为了看到实际效果，在清单文件中为`web-002.local`添加一个`status_url`的主机变量。打开`inventory/webservers`：

```
webservers:
hosts:
web-001.local:
web-002.local:
status_url: "status"
```

预期结果是`web-001.local`不会配置状态页面，而`web-002.local`会配置——所有这些都来自同一个模板文件。让我们运行这个 playbook 看看：

```
> ansible-playbook webservers.yml
> ssh web-001.local cat /etc/nginx/sites-available/default
server {
listen 8080 default_server;
root /var/www/html;
server_name _;
}
> ssh web-002.local cat /etc/nginx/sites-available/default
server {
listen 8080 default_server;
root /var/www/html;
server_name _;
location /status {
stub_status on;
}
}
```

只有`web-002.local`按预期配置了状态页面。`web-001.local`没有配置，因为`status_url`变量并未为`web-001.local`定义。

**提示：**如果你开始发现你的配置差异越来越大，以至于需要成堆的条件判断，那么可能是时候将其拆分成两个或更多不同的模板了，并利用如今大多数应用程序都支持的包含文件。

### 循环

除了`if`语句，我们还可以使用另一种流程控制——`for`循环。`for`循环允许你遍历一个列表或字典（例如`ansible_facts`中的那些），并对列表或字典中的每个元素执行操作。这对于从列表生成配置文件非常有用，例如防火墙规则，或者为负载均衡器后端支持的每个 Web 服务器生成配置块（我们稍后会构建这样的示例）。

现在，我们将通过网站内容提供来自`ansible_facts`的更详细信息，以展示如何在 Ansible 模板中使用`for`循环。

打开`templates/index.html.j2`并添加一个新的`for`循环：

```
My website, served from {{ inventory_hostname }}

IP Addresses:
{% for ip in ansible_all_ipv4_addresses %}
{{ ip }}
{% endfor %}
```

这里，我们要求 Jinja2 遍历名为`ansible_all_ipv4_addresses`的 ansible fact 中的每个元素（这是一个列表），并在每次`for`循环迭代时，将列表中的当前值赋给名为`ip`的变量。然后，我们在`for`循环的内容中像使用普通 Jinja2 变量一样使用该变量，最后以与之前结束`if`语句相同的方式结束循环。

让我们再次运行 playbook 并查看结果：

```
> ansible-playbook webservers.yml
```

现在，通过 Web 浏览器访问每个 Web 服务器，可以看到`ansible_all_ipv4_addresses`这个 ansible fact 已成为网页内容的一部分。要了解此模板解析后的实际内容，你可以再次使用 SSH 来显示文件的内容：

[`http://web-001.local:8080/`](http://web-001.local:8080/) 或 [`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

以及

[`http://web-002.local:8080/`](http://web-002.local:8080/) 或 [`http://192.168.98.112:8080/`](http://192.168.98.112:8080/)

```
> ssh web-001.local cat /var/www/html/index.html
My website, served from web-001.local

IP Addresses:
10.0.2.15
192.168.98.111
```

这是`for`循环的最简单形式，用于遍历元素列表。当处理字典时，需要注意的是，还需要做一些额外的工作，因为字典项本身是键值对，而不仅仅是简单的元素。

让我们快速添加一个新的`for`循环，这次使用一个字典：

```
My website, served from {{ inventory_hostname }}

IP Addresses:
{% for ip in ansible_all_ipv4_addresses %}
{{ ip }}
{% endfor %}

Operating System:
{% for key, value in ansible_lsb.items() %}
{{ key }}: {{ value }}
{% endfor %}
```

现在我们需要两个变量来分配元素，而不是一个——这是因为一个字典项由一个键和一个值组成。让我们通过`ansible_lsb`来更好地理解这一点：

```
> ansible -m setup -a 'filter=ansible_lsb' web-001.local
web-001.local | SUCCESS => {
"ansible_facts": {
"ansible_lsb": {
"codename": "focal",
"description": "Ubuntu 20.04.1 LTS",
"id": "Ubuntu",
"major_release": "20",
"release": "20.04"
},
"discovered_interpreter_python": "/usr/bin/python3"
},
"changed": false
}
```

注意键值对，例如`codename: focal`。在`for`循环中，第一个变量（恰如其分地命名为`key`）将接收左边的元素，即键（`codename`）。第二个变量将接收右边的元素，即值（`focal`）。

后缀`.items()`是一个特殊函数，用于确保将键和值这两个值传递给`for`循环。

让我们运行这个 playbook 并查看结果：

```
> ansible-playbook webservers.yml
> ssh web-001.local cat /var/www/html/index.html
My website, served from web-001.local

IP Addresses:
10.0.2.15
192.168.98.111

IP Addresses:
id: Ubuntu
description: Ubuntu 20.04.3 LTS
release: 20.04
codename: focal
major_release: 20
```

## 空白字符

默认情况下，Jinja2 会对模板中的空白字符执行一些操作——如果生成的文件对空白字符有严格的控制要求（例如某些依赖于缩进的配置文件格式），这可能会让你措手不及。

因此，理解 Jinja2 如何处理空白字符以及如何操纵它以获得所需结果就变得非常重要。这曾让很多人多次陷入困境，有时甚至令人抓狂。以下是一个简短总结，但关键在于多尝试操作并观察结果。

空白字符定义为：

1.  空格

2.  制表符

3.  换行符

在 Jinja2 中使用语句时，默认情况下，语句起始和结束位置周围的空白字符不会被修改；但是，Ansible 2.4 及更高版本更改了该配置，以确保表达式行末尾的换行符被自动移除。

以以下代码为例：

```
{% if say_hello %}
Hello, world
{% endif %}
```

这些语句末尾的空白字符（包括换行符）将被 Jinja2 自动移除；然而，语句**之前**的空白字符不会被移除。因此，`if`语句之前的空白字符（空格）实际上会贡献到你的内容中，为了清晰起见，用以下星号表示：

```
****    Hello, world
****
```

这些星号表示由于模板中语句**之前**的空白字符而添加的空白字符。由于语句末尾的换行符被自动移除，该缩进空白字符被应用于下一行；在这个例子中，`Hello, world`文本和`</div>`行都增加了额外的缩进。为了更直观地理解，请看添加了相同星号的模板：

```
****{% if say_hello %}
Hello, world
****{% endif %}
```

为了解决这个问题，我们可以在`%`字符旁边直接添加一个减号，指示 Jinja2 根据需要移除语句之前和之后的空白字符。在这种情况下，我们希望移除语句之前的空白字符，对吗？*提醒：换行符被视为空白字符*，这使得直接移除它可能是个坏主意。

```
{%- if say_hello %}
Hello, world
{%- endif %}
```

这将移除语句之前的换行符和空格，意味着`<div>`之后的换行符以及`world`一词之后的换行符都将被移除，从而得到：

```
    Hello, world
```

这确实是一个棘手的情况。Ansible 默认移除语句末尾换行符的特性，实际上让我们很难达成所愿。保持理智最明智的选择就是干脆不要缩进 Jinja2 语句：

```
{% if say_hello %}
Hello, world
{% endif %}
```

从而得到正确的格式：

```
Hello, world
```

## 总结

Jinja2 和模板虽然功能强大，但需要学习的内容也很多。关键在于保持简洁，并仔细构建你的模板——理解哪些部分需要动态化，哪些部分需要保持静态。

根据我们的经验，过滤器是 Jinja2 最常用的功能之一。请记住，Ansible 变量是使用 Jinja2 解析的，因此过滤器也可以直接放置在剧本中。它们可以通过多种方式操作数据，并且有数十种过滤器可供选择——即便是现在，我们也会经常查阅文档，以便为特定场景找到最佳的过滤器。有用于修改文本的过滤器、对数字集合执行算术运算的过滤器、从众多值中随机选择一个值的过滤器，甚至还有用于搜索字典、只返回匹配特定字符串的元素的过滤器（例如对于 `ansible_mounts` 这样的场景非常有用）。过滤器为 Jinja2 提供了强大的动力。

我们展示了如何在剧本中使用一个特定的过滤器，来为变量定义一个默认值，以防该变量未被其他方式定义。当处理具有明确默认值的元素（例如 `http_port` 默认使用 80 端口）时，这尤其有用。

接着，我们将这些概念整合起来，为网页内容创建了一个模板。这使我们能够将变量融入到原本静态的内容页面中，并将我们的 nginx 配置文件纳入 Ansible 剧本，同时利用动态变量（如 HTTP 端口）和条件语句来决定是否启用特殊的状态 URL。

然后，我们学习了一些简单的 `for` 循环，使我们能够以 Ansible 事实的形式迭代处理某些数据，并将更多动态内容（如 IP 地址和操作系统信息）添加到我们的网页中。这种模式的一个关键好处是，当我们为主机添加更多 IP 地址时，我们永远不需要再碰这个模板——每次运行剧本时，这些 IP 地址都会自动被拉取到渲染后的模板中。

最后，我们探讨了空白字符，这是 Jinja2 中一个棘手的话题，它很容易以各种奇怪而奇妙的方式让你犯错。关于如何管理空白字符有明确的规则，但它并不总是直观的——因此你可能需要仔细思考这一点。在大多数情况下，这影响不大，但对于那些依赖于特定缩进或格式的配置文件，你应该了解空白字符是如何被处理的。

这是对一个广泛主题的简要介绍。Jinja2 简单而强大。它本身足以写成一本书，因此我们强烈建议你在网上搜索并通过实践来更深入地了解 Jinja2。