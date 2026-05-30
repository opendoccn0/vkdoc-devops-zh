# 一切都是变量，这是事实！

我们正在为理解 Ansible 的核心概念及其各部分如何协同工作打下坚实基础。回顾第 3 章，在讨论清单时，我们曾触及*变量*的概念——为名为 `webservers` 的主机组定义一个名为 `http_port` 的变量，其值为 `8080`。自那以后，该变量一直没有被使用，因为尚未遇到明显的用例——但随着剧本复杂度的增加，变量将变得至关重要，尤其是在组织剧本结构时。

为什么不直接将值硬编码到使用 Ansible 推送到服务器的剧本或配置文件中呢？对于所有运行在 8080 端口的 Web 服务器来说，这或许可行——但负载均衡器呢？它应该运行在 80 端口上。

尽管让所有系统可重现是一个值得称赞的目标，但系统之间总会存在差异。我们可以通过确保一致的操作系统和软件包版本来限制这些差异，但 IP 地址、主机名、负载均衡器配置等最终总是需要保持唯一性。将这些配置信息硬编码到剧本中会很快变得复杂。为此，Ansible 提供了变量。简而言之，任务定义了系统的状态（安装了哪些软件、配置文件的位置、运行哪些服务），而变量则帮助处理系统之间的*差异*（配置文件、IP 地址、主机名）。

多年前，我（Pete）在规划家庭假期时有过一次相当不愉快的经历。鉴于互联网的存在，且线上商品通常更便宜，我决定自己处理家庭假期的预订。我安排了所有事项——出租车接送、航班，当然还有酒店——并且节省了不少钱。我对自己相当满意，但这种感觉转瞬即逝。由于工作上的问题，我不得不改变假期计划，但没关系，在线将所有预订提前一周更新似乎很容易——只是我忘了更新要送我们去机场的出租车公司。不用说，没有出租车来接我们，等我处理好这个问题时，我们已经错过了航班。幸运的是，我在几小时内改签到了另一趟航班，但由于我当时压力山大（压力不利于清晰思考），我没想到要更新接送服务或酒店。因此，我们落地后没有接送服务，等我们最终到达酒店时，他们已经取消了我们的预订。不用说，那是一次代价极其高昂且痛苦的教训。

去年，我不得不做同样的事，但为了避免冷汗直冒，我利用信用卡的礼宾服务预订了一切。然后，我又一次需要更改计划，但当我打电话给礼宾部时，他们向我保证会联系所有相关方，一切都会处理好。假期顺利进行，因为我没再自作聪明，整个旅程几乎没有压力（大部分情况下）。将一切集中管理有很多好处！

这与变量有什么关系？

请将上述故事代入你的生产基础设施场景。你需要更改服务的某个属性；也许你正在迁移到新供应商，因此所有 IP 地址都需要更改；或者你用另一个服务替换了现有服务，需要更改端口。你浏览剧本并进行更新。部署后，整个网站宕机了。出了什么问题？我们忘了同时更新防火墙规则、服务间通信的粘合配置等等。

这正是变量可以大显身手的地方——你的个人礼宾服务。在一个地方设置某个值（例如数据库的 IP 地址），并在整个剧本中使用它。

## 定义变量与优先级

在 Ansible 剧本中，变量可以在多个不同位置定义，理解各位置变量的优先级（即优先等级）对避免混淆至关重要。此处我们不会全部展开（否则会过度超前），而是聚焦简单剧本中最常见的变量定义方式：主机变量、剧本变量和组变量。

顾名思义，每种变量类型都分配给不同的属性：主机本身、剧本，或在清单中定义的主机组。此外，主机变量和组变量可以像第 3 章所述那样，在清单文件中直接声明，或通过特殊目录进行外部声明。变量定义越具体，其优先级就越高，这意味着它会覆盖来自较低优先级位置的同名变量——类似于清单文件中后声明的变量会覆盖先前声明的变量。通过以下示例可以更好地理解这一点。

打开清单文件 `inventory/webservers` 查看内容：

```
webservers:
  hosts:
    web-001.local:
    web-002:
      ansible_host: 192.168.98.112
  vars:
    http_port: 8080
```

在此示例中，`http_port` 在 *清单文件* 中的 `webservers` *组* 下定义，因此属于 *组变量*。

回顾第 3 章内容，探索此变量：

```
> ansible -m debug -a "var=http_port" all
web-002 | SUCCESS => {
    "http_port": 8080
}
lb-001.local | SUCCESS => {
    "http_port": "VARIABLE IS NOT DEFINED!"
}
web-001.local | SUCCESS => {
    "http_port": 8080
}
```

该变量应用于属于 `webservers` 组的两台主机，而属于 `load_balancers` 组的主机则未定义该变量，符合预期。

如果在其他位置定义同名但不同值的变量会发生什么？接下来创建一个 `group_vars` 目录——该目录可以位于清单目录（推荐）或剧本目录中：

```
> mkdir inventory/group_vars/
```

现在在 `inventory/group_vars/` 目录中创建一个名为 `all` 的新文件，内容如下：

```
> vi inventory/group_vars/all

http_port: 80
```

第一行的三个短横线（---）是 YAML 指令，用于声明 YAML 文档的开始。我们无需过分纠结其在 YAML 使用中的必要性——但值得知道这是有意为之。

这将同名变量 `http_port` 设置为与之前不同的值，以展示优先级——即哪个值会生效。执行以下命令查看结果：

```
> ansible -m debug -a "var=http_port" all
lb-001.local | SUCCESS => {
    "http_port": 80
}
web-002 | SUCCESS => {
    "http_port": 80
}
web-001.local | SUCCESS => {
    "http_port": 80
}
```

结果发生了变化。似乎 `group_vars/all` 中的 `http_port` 比清单文件中定义的组变量优先级更高，但同时还有其他变化：负载均衡主机现在也有了 `http_port` 值。

这是因为我们在 `group_vars` 目录中创建的文件名为 `all`。请记住，`all` 是 Ansible 中的隐式组，始终包含清单中的 *所有* 主机。这是定义默认变量值的绝佳方法——除非有更高优先级的变量覆盖，否则该值将应用于所有主机。

在本示例中，webservers 组的 `http_port` 应与负载均衡组不同——因此在 `inventory/group_vars` 目录下创建一个名为 `webservers` 的新文件（文件名应与目标组名称一致）：

```
http_port: 8080
```

再次运行相同命令，显示 **更具体** 的组变量会优先于更通用的 `all` 组变量：

```
> ansible -m debug -a "var=http_port" all
lb-001.local | SUCCESS => {
    "http_port": 80
}
web-002 | SUCCESS => {
    "http_port": 8080
}
web-001.local | SUCCESS => {
    "http_port": 8080
}
```

完美。目标越具体的组变量优先级越高。可以想象，我们还能比组级别更具体：主机变量永远比组变量更具体——因此为单台主机修改变量会覆盖所有其他设置。回到 `inventory/webservers`，修改 `web-002` 的主机变量，将 `http_port` 设为 `1234`：

```
webservers:
  hosts:
    web-001.local:
    web-002:
      ansible_host: 192.168.98.112
      http_port: 1234
  vars:
    http_port: 8080
```

然后再次运行相同命令：

```
> ansible -m debug -a "var=http_port" all
web-002 | SUCCESS => {
    "http_port": 1234
}
web-001.local | SUCCESS => {
    "http_port": 8080
}
lb-001.local | SUCCESS => {
    "http_port": 80
}
```

这就是变量优先级的精髓。变量定义越具体（即越接近绑定到单一实体），其优先级越高。简单来说：任务变量比剧本变量更具体，剧本变量比主机变量更具体，主机变量比组变量更具体，组变量比隐式组变量更具体，以此类推。这起初可能令人困惑——但随着您更多使用变量，很快就能掌握其要领。更多信息可随时查阅"变量优先级层次结构"。

### 修改 HTTP 端口

为了回到正轨，简化 `inventory/webservers` 文件：删除不再相关的原始 `http_port` 定义，并使 `web-002` 与 `web-001` 保持一致：

```
webservers:
  hosts:
    web-001.local:
    web-002.local:
```

为了验证一切无误，请对比输出结果：

```
> ansible -m debug -a "var=http_port" all
lb-001.local | SUCCESS => {
"http_port": 80
}
web-002.local | SUCCESS => {
"http_port": 8080
}
web-001.local | SUCCESS => {
"http_port": 8080
}
```

#### 测试你的变更

更改运行中 Web 服务器的 HTTP 端口可能被视为一项有风险的变更。有很多地方可能会出错。也许是配置有问题，或者 Web 服务没有在预期的端口上正常启动。因此，让我们在更改端口之前，向剧本中添加一个简单的测试。同时，我们还会删除一些旨在熟悉各种模块的任务。

编辑 `webservers.yml` 剧本，使其类似如下内容：

```yaml
- hosts: webservers
become: true
tasks:
- name: Ensure nginx is installed
apt:
name: nginx
state: present
- name: Push website content to the web root
copy:
src: index.html
dest: /var/www/html/
mode: u=rw,g=r,o=r
- name: Firewall - Allow SSH connections
ufw:
rule: allow
name: OpenSSH
- name: Firewall - Allow website connections
ufw:
rule: allow
name: "Nginx Full"
- name: Firewall - Deny everything else
ufw:
state: enabled
policy: deny
- name: Validate that the http_port is working
wait_for:
port: "{{ http_port }}"
timeout: 5
```

目前这应该不会成功，因为它在使用 `{{ http_port }}` 定义的 `http_port` 变量，而我们还没有更新正在运行的 nginx。这一点很重要——我们先定义一个会失败的测试用例，然后再执行操作使该测试用例通过。

那些花括号 `{{ }}` 很重要；它们告诉 Ansible，我们期望存在一个具有该名称的变量，并用该变量的值替换它。运行这个剧本，看看会发生什么：

```text
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Ensure nginx is installed] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Push website content to the web root] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Firewall - Allow website connections] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Firewall - Deny everything else] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Validate that the http_port is working] ****
fatal: [web-001.local]: FAILED! => changed=false
elapsed: 5
msg: Timeout when waiting for 127.0.0.1:8080
fatal: [web-002.local]: FAILED! => changed=false
elapsed: 5
msg: Timeout when waiting for 127.0.0.1:8080
```

很好。正如预期的那样，我们的测试失败了；因为 Web 服务器端口尚未更改，`wait_for` 模块无法在 `8080` 的 `http_port` 上连接到它。

现在让我们修改 nginx 端口，使其使用 `http_port` 变量。为此，我们将使用 `replace` 模块——该模块会在文件中搜索正则表达式，并将其替换为新值。有更好的方法可以实现这一点，我们将在后面的章节中介绍。

在显示的任务*之间*插入以下任务：

```yaml
- hosts: webservers
become: true
tasks:
- name: Ensure nginx is installed
apt:
name: nginx
state: present
- name: Change the nginx port
replace:
path: /etc/nginx/sites-enabled/default
regexp: "listen [0-9]+"
replace: "listen {{ http_port }}"
- name: Reload nginx for new config
service:
name: nginx
state: reloaded
- name: Push website content to the web root
copy:
src: index.html
dest: /var/www/html/
mode: u=rw,g=r,o=r
```

这两个任务指示 Ansible 将配置文件中的内容替换为包含 `http_port` 变量值的内容，然后重新加载 nginx 服务以应用配置更改。显然，这不是幂等的——因为每次我们运行剧本时，nginx 都会被重启。我们将在后面的章节中解决这个问题。

现在，让我们运行这个剧本，看看端口的变化：

```text
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [Ensure nginx is installed] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [Change the nginx port] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [Reload nginx for new config] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [Push website content to the web root] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [Firewall - Allow SSH connections] ****
ok: [web-001.local]
ok: [web-002.local]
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

很好！这次在更改端口并重新加载 nginx 之后，我们之前添加的测试显示为 ok。这意味着一切正常，对吧？使用新端口浏览一下看看：

[`http://web-001.local:8080/`](http://web-001.local:8080/)

或者

[`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

**哎呀。** 似乎出了问题。网站无法加载，只显示超时页面：

![](img/497007_1_En_6_Figa_HTML.jpg)

#### 防火墙

问题出在哪里？我们原本有一个测试来验证 `nginx` 是否在新端口上正常工作——它显示一切正常。但重要的是要理解，Ansible 中的每个任务都是在远程主机上运行的，而不是从控制器的视角运行。在此例中，`wait_for` 实际上是在 web 服务器本身上运行一个模块，等待端口 `8080` 变为可用状态。因为测试是在 web 服务器本地进行的，所以它不会经过防火墙。此外，由于我们一开始没有使用变量，在修改 `http_port` 时也忘了更新防火墙规则——这意味着防火墙仍然在阻止外部对端口 `8080` 的连接。

这看起来可能有点刻意，但类似的情况经常发生。特别是随着 playbook 规模增大、变得更为复杂，包含许多独立但又相互作用的可动部件时，出现这类错误的空间就非常大。即使我们考虑了失败案例，我们仍然被一个糟糕的测试给坑了。

这就是为什么我们使用变量进行配置，并将可变性远离 playbook 的状态声明。

让我们修复这个测试；修改任务使其包含以下行：

```yaml
- name: 验证 http_port 是否正常工作
  wait_for:
    host: "{{ ansible_host }}"
    port: "{{ http_port }}"
    timeout: 5
    connection: local
```

新增的第一行告诉 `wait_for` 要连接到特定的 `host` 来执行检查。在这里，我们使用了一个名为 `ansible_host` 的变量——这是一个始终存在的魔法变量，其值为 Ansible 用于与远程主机通信的主机名或 IP 地址。有很多可用的魔法变量，我们稍后会介绍其中的一部分。

新增的第二行 `connection: local` 告诉 Ansible 我们希望这个特定任务在本地主机（即运行 Ansible playbook 的机器）上运行，而不是像通常那样在远程主机上运行。现在，`wait_for` 将经过远程主机的防火墙来执行检查——让我们重新运行 playbook 看看会发生什么：

```
TASK [验证 http_port 是否正常工作] ****
fatal: [web-001.local]: FAILED! => changed=false
  elapsed: 6
  msg: Timeout when waiting for web-001.local:8080
fatal: [web-002.local]: FAILED! => changed=false
  elapsed: 6
  msg: Timeout when waiting for web-002.local:8080
```

很好。现在我们的测试似乎正常工作了，并且发现了我们无法像预期那样使用端口 `8080` 与 `web-001.local` 和 `web-002.local` 通信。是时候使用 `http_port` 变量来修复防火墙规则了。修改名为 `Firewall - Allow website connections` 的任务，使其使用 `http_port` 而不是提供的 `Nginx Full` 规则：

```yaml
- name: 防火墙 - 允许网站连接
  ufw:
    rule: allow
    port: "{{ http_port }}"
```

再次重新运行同一个 playbook；这一次，防火墙应该会使用新端口进行更新，并且 `wait_for` 测试应该会通过：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [收集事实] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [确保 nginx 已安装] ****
ok: [web-001.local]
ok: [web-002.local]
TASK [更改 nginx 端口] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [为新配置重新加载 nginx] ****
changed: [web-001.local]
changed: [web-002.local]
TASK [将网站内容推送到 web 根目录] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [防火墙 - 允许 SSH 连接] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [防火墙 - 允许网站连接] ****
changed: [web-002.local]
changed: [web-001.local]
TASK [防火墙 - 拒绝其他所有连接] ****
ok: [web-002.local]
ok: [web-001.local]
TASK [验证 http_port 是否正常工作] ****
ok: [web-001.local]
ok: [web-002.local]
```

看起来很棒。防火墙任务做出了更改，因为我们将其修改为使用 `http_port`，并且 `wait_for` 测试通过了。现在进行最终验证，能否通过 web 浏览器访问？

[`http://web-001.local:8080/`](http://web-001.local:8080/)

或

[`http://192.168.98.111:8080/`](http://192.168.98.111:8080/)

## 变量命名

你可以根据需要为变量命名，随意使用描述性名称；就像前面的例子一样，我们使用了 `http_port`。这个名称清楚地定义了变量的用途——你应该在变量名中包含尽可能多的上下文信息。

只需要遵循两条规则：

1.  变量只能包含字母、数字和下划线。

2.  变量必须以字母开头，不能以数字或下划线开头。

如果你遵循这些规则，Ansible 就会对你的变量感到满意。理解变量可以包含多种数据类型也很重要。到目前为止，我们只接触了键值对变量——但 Ansible 也支持列表和字典。

列表是一个包含多个值的变量，可以对其进行迭代（稍后会详细介绍！）。例如，我们可能有一个需要通过防火墙启用的端口列表：

```yaml
web_ports:
```

而字典则由嵌套变量组成，可以包含其下的任何类型。YAML 清单本身就是字典的形式：

```yaml
webservers:
  hosts:
    web-001.local:
    web-002.local:
      http_port: 1234
```

你可以使用与 Python 和其他编程语言相同的格式来引用字典结构中的特定值。例如，如果我们想知道 `web-002.local` 的 `http_port`，可以使用：

```
webservers['hosts']['web-002.local']['http_port']
```

这可能会让人感到困惑，但随着你在接下来的章节中看到并更多地使用它，它会变得更直观。

## 魔法变量

Ansible 中有一些变量被定义为魔法变量。这基本上意味着这些变量将始终存在，并且它们会神奇地拥有一个值来反映 Ansible 的内部状态。这些变量不能直接设置——如果你尝试为某个魔法变量赋值，Ansible 会覆盖它。因此，大多数魔法变量都以 `ansible_` 开头，但并非全部。

我们可以在 playbook 中使用这些魔法变量，就像使用其他任何变量一样——也就是说，在我们的 playbook 中，我们可以了解 Ansible 的内部状态。假设我们从数据中心获得了一台新服务器，其默认主机名为 `Ubuntu`。我们希望将远程主机的主机名设置为与 Ansible 清单文件中的名称一致，而不是手动登录到主机去更改主机名。使用魔法变量 `inventory_hostname`，我们可以轻松地在所有主机上实现这一点：

```yaml
- name: 设置远程主机名
  hostname:
    name: "{{ inventory_hostname }}"
```

随着我们逐步学习接下来的章节，更多魔法变量的用途会变得清晰。例如，我们可能根据主机是否属于某个特定组（如 staging 或 production）来控制是否执行某个任务。我们可能需要查找清单中另一台主机的信息，例如 web 服务器的 IP 地址，以便配置负载均衡器。

所有这一切都通过使用魔法变量成为可能。

## 这是事实！

除了变量和魔法变量之外，Ansible 还提供了另一种你可能已经听说过的变量类型——事实（facts）。虽然我们还没有使用过*事实*，但你或许还记得，每个 playbook 的第一个任务都包含一个隐式（即并非我们添加的）任务，名为*收集事实（Gathering Facts）*。顾名思义，这是 Ansible 在收集有关远程主机的事实。

事实是关于 Ansible 当前操作的主机所已知的真实信息。它们是在*收集事实*任务期间，由一个名为`setup`的模块自动收集的，其中包含 Ansible 已经了解到的关于主机本身的信息——这些是 Ansible 在连接到该主机之前不可能知道的信息。这包括诸如操作系统类型和版本、内存大小、网络和磁盘配置，以及许多其他关于主机的事实。

为了了解这些事实具体是什么样子，让我们使用一个临时命令（ad hoc command）直接运行`setup`模块：

```
> ansible -m setup web-001.local
web-001.local | SUCCESS => {
"ansible_facts": {
"ansible_all_ipv4_addresses": [
"10.0.2.15",
"192.168.98.111"
],
"ansible_all_ipv6_addresses": [
"fe80::d0:42ff:fe45:d944",
"fe80::a00:27ff:feaf:cb04"
],
"ansible_apparmor": {
"status": "enabled"
},
"ansible_architecture": "x86_64",
"ansible_bios_date": "12/01/2006",
"ansible_bios_version": "VirtualBox",
"ansible_cmdline": {
"BOOT_IMAGE": "/boot/vmlinuz-4.15.0-101-generic",
"console": "ttyS0",
"ro": true,
"root": "LABEL=cloudimg-rootfs"
}
}
```

此命令的输出很长，并且会快速滚出屏幕；你可以向上滚动查看，或者如果你熟悉的话，也可以将输出通过管道传递给`less`命令：`ansible -m setup web-001.local | less`

让我们截取一段输出快照，审视一下我们看到了什么：

```
web-001.local | SUCCESS => {
"ansible_facts": {
"ansible_all_ipv4_addresses": [
"10.0.2.15",
"192.168.98.111"
],
"ansible_distribution": "Ubuntu",
"ansible_distribution_major_version": "18",
"ansible_distribution_release": "bionic",
"ansible_distribution_version": "18.04",
}
}
```

从这里，你可以开始更多地了解 Ansible 正在与之通信的远程主机——你可以将这些信息包含到你的配置文件中，甚至可以基于操作系统类型和版本有条件地运行任务。

请注意，事实从`setup`模块返回时，是以一个大型字典的形式呈现的，其顶层键名为`ansible_facts`。这是一个特殊的键，它告诉 Ansible 将该键下的所有值合并到其已知的、关于该主机的*事实*中。`setup`模块并没有做什么神奇的事情——它只是在远程主机上收集大量信息，然后通过特殊变量`ansible_facts`将其返回给 Ansible。实际上，通过返回`ansible_facts`字典，**任何**模块都可以返回额外的事实，这些事实将被合并到该主机已知的事实中。例如，仔细看看我们在第 5 章中更改主机名操作的输出：

```
web-001 | SUCCESS => {
"ansible_facts": {
"ansible_domain": "",
"ansible_fqdn": "web-001",
"ansible_hostname": "web-001",
"ansible_nodename": "web-001"
},
"changed": false,
"name": "web-001 "
}
```

`hostname`模块返回了它自己的`ansible_facts`，这些信息将被合并到当前关于该远程主机的事实中。在这个例子中，`hostname`模块刚刚更改了主机名，这意味着原来与主机名相关的`ansible_facts`将不再准确，除非`hostname`模块更新它们。这正是它所做的事情。

### 使用事实

使用事实就像使用变量一样简单，并且事实是全局作用域的，这意味着它们在你的 playbook 中的任何位置都可用。想象一下，我们运行了多台运行不同操作系统的服务器（我们通常不会这样选择，但遗留系统确实存在）。你可能需要为不同的操作系统提供不同的 Ansible 任务集——尤其是在包名和不同的防火墙技术方面。

为了实现这一点，你可以使用名为`ansible_distribution`的事实，它告诉你正在运行的是哪种 Linux 发行版——例如 Ubuntu、Debian 和 Red Hat。在此示例中，我们将服务器的主机名设置为使用发行版名称：

```
- name: 设置远程主机名
hostname:
name: "{{ ansible_distribution }}-001"
```

要了解所有内置的事实，只需使用前面的命令`ansible -m setup web-001`列出它们，并将`web-001`替换为相关的主机名。

### 禁用事实收集

有时，你可能不希望自动为主机收集事实。当操作数千台主机时，事实收集可能需要时间，对于某些远程主机甚至需要数秒，这会导致长时间的延迟。如果你的 playbook 不依赖于`setup`模块收集的任何事实，那么你可以*禁用*其自动运行。一个很好的例子是，你只想更改一个配置文件并有条件地重新加载某个服务——这种情况下不需要任何事实。

一个我们可能希望这样做的场景是`upgrade.yml` playbook——它根本不依赖这些事实：

```
- hosts: web-001.local
  become: true
  gather_facts: no
  tasks:
    - name: 升级所有软件包
      apt:
        upgrade: dist
        update_cache: yes
    - name: 重启主机
      reboot:
```

如果我们现在重新运行这个 playbook，我们会注意到那个我们早已熟悉的、在 play 开始时隐式存在的“收集事实”任务已经不见了。这样就减少了一次 SSH 连接，远程主机上也减少了一次执行。

整个 playbook 因此完成得更快，特别是当这些远程主机分布在慢速链路上时。

### 注册您的执行结果

在您的剧本中，各个任务之间难免会存在一些交互。想象一下，您要去商店买些杂货，但钱包里没有现金。当地的杂货店还不支持 Apple Pay 之类的移动支付，所以您得先去自动取款机取些现金，才能付钱买杂货。

您走到 ATM 前，插入卡片，输入密码，然后屏幕显示：

> *“错误：服务当前不可用”*

您没有取到现金，也就买不到杂货。这里存在一个**依赖关系**：没有现金，去杂货店就完全没有意义。然而，这正是我们的`upgrade.yml`剧本当前所做之事。它不知道是否取到了钱就去杂货店了。它每次运行时都会重启远程主机，不管软件包是否已升级，甚至不管是否需要重启。

为了解决这个问题，我们可以在任务之间共享信息，就像我们理解取钱和买杂货之间的联系一样。我们可以**注册**一个任务的结果，也就是将结果存入一个变量；然后，我们可以在另一个独立的任务中引用该变量，从而在它们之间建立联系。在这个例子中，我们将注册 apt 升级任务的结果，并在重启任务中引用该变量。

`debug`模块可用于检查已注册变量的值，帮助我们更好地理解如何使用它。应该暂时删掉重启任务，否则您将花大量时间等待主机重启。

现在我们来做出这些修改：

```
- hosts: web-001.local
  become: true
  gather_facts: no
  tasks:
    - name: 升级所有软件包
      apt:
        upgrade: dist
        update_cache: yes
      register: upgrade_result
    - name: 检查 upgrade_result
      debug:
        var: upgrade_result
```

注意

请注意缩进。`register`关键字与`name:`和`apt:`（模块名）对齐，因为它是任务本身的功能，而非模块的功能。

运行此剧本并检查输出：

```
> ansible-playbook upgrade.yml

PLAY [web-001.local] ****

TASK [升级所有软件包] ****
ok: [web-001.local]

TASK [检查 upgrade_result] ****
ok: [web-001.local] =>
  upgrade_result:
    changed: false
    failed: false
    msg: |-
      Reading package lists...
      Building dependency tree...
      Reading state information...
      Calculating upgrade...
      0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
    stderr: ''
    stderr_lines: []
    stdout: |-
      Reading package lists...
      Building dependency tree...
      Reading state information...
      Calculating upgrade...
      0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
    stdout_lines:
      - Reading package lists...
      - Building dependency tree...
      - Reading state information...
      - Calculating upgrade...
      - 0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

`upgrade_result` 变量现在包含了一组熟悉的变量：`changed`、`failed`、`stderr`、`stdout` 等等。已注册的变量包含了在*详细*模式下运行 Ansible 时，您从模块本身看到的所有键值对。

现在我们不仅可以访问模块的完整输出，还能访问那些关键的 Ansible 结果变量 `changed` 和 `failed`，因此可以修复*升级*和*重启*之间的依赖关系。我们应该仅在发生升级时，或者当 `apt` 模块报告任务已`changed`（更改）了远程主机时，才执行重启：

```
- hosts: web-001.local
  become: true
  gather_facts: no
  tasks:
    - name: 升级所有软件包
      apt:
        upgrade: dist
        update_cache: yes
      register: upgrade_result
    - name: 重启主机
      reboot:
      when: upgrade_result.changed
```

`when:` 是任务的一个特殊关键字，用于使任务条件化，意味着仅当 `when:` 语句为真时，任务才会运行。我们将在后续章节中更详细地介绍这一点。

结果是，当我们运行此剧本时，重启任务**仅当**升级任务做出了更改时才会运行：

```
> ansible-playbook upgrade.yml

PLAY [web-001.local] ****

TASK [升级所有软件包] ****
ok: [web-001.local]

TASK [重启主机] ****
skipping: [web-001.local]
```

我们可以看到，当升级任务返回 ok（意味着没有需要更新的内容）时，重启任务被*跳过*了。如果您确实应用了更新，请等待剧本完成（意味着重启已完成），然后立即再次运行它。这次，应该没有任何更新需要应用，您的输出应该与此类似。

## 总结

这一章内容不少。我们探讨了如何定义自己的变量以及在哪里定义它们。变量优先级在 Ansible 生态系统中尤其重要，理解哪些变量会覆盖其他变量是一项巨大的优势，它允许您在全球级别设置合理的默认值，这些默认值可以被后面的特定主机或剧本覆盖。

一旦 `http_port` 被正确配置并且变量优先级按预期工作，便更新了 `webservers.yml` 剧本，使其在 nginx 配置中使用 `http_port`。我们准备了一个测试用例来验证这一点是否按预期发生，但结果却不太理想。我们揭示了所有任务都在远程主机上执行，而仅从主机自身测试 Web 服务器的可达性并不总能反映完整情况。在这个案例中，nginx 在新端口上运行得非常完美，但防火墙仍然只允许连接现在不再使用的旧端口。

使用 `http_port` 变量，您可以在一个中心位置配置端口，并设置剧本以配置路径中的所有必要组件，确保端口更改不会影响您的整体系统。想象一下，未来您有一个负载均衡器指向这些 Web 服务器；更改 Web 端口不仅需要修改 nginx 和防火墙，还需要修改负载均衡器的配置。使用变量管理此类更改可以降低错误风险。

然后，我们讨论了一些重要的记录管理主题，例如如何为变量命名。Ansible 对变量命名有少量、清晰的要求——如果您遵守这些要求，您的变量就会按预期工作。Ansible 中还有一些*魔术变量*——即 Ansible 理解的关于其内部状态的信息，但这些信息并非从远程主机学习得来（那些是*事实*），例如清单中用于告诉 Ansible 如何连接到主机的 hostname，或用于连接主机的用户名。

接着，我们转向了最有用的变量集之一：*事实*！在您的 Ansible 旅程中，您会爱上事实，尤其是当您开始管理网络或磁盘配置时。我们了解了如何在您自己的剧本中使用事实，并且事实是动态的——在主机上运行的每个模块都有能力向 Ansible 返回额外的事实。当您熟练使用模块后，可以使用几个可用的事实收集模块，例如 `ec2_metadata_facts` 用于从 AWS EC2 实例收集元数据并将其导入 Ansible 事实。

有时，在每次剧本运行开始时禁用自动事实收集任务是有用的，特别是当您的剧本完全不依赖任何事实时。对于短小的维护类型剧本（如 `upgrade.yml`）来说，情况通常如此，并且这可以改善剧本的运行时间，尤其是在对数千台主机运行时。

最后，我们了解了如何使用 `register:` 关键字在任务之间通信状态。这使我们能够在执行一个任务时读取另一个任务的状态，这样我们就不会在没取到现金的情况下去杂货店了。

最后，请记住，它们都只是变量！

## 变量优先级层次

变量优先级，按优先级升序排列。列表中编号越大表示优先级越高，意味着越靠后的条目将始终覆盖来自编号较低条目中同名的变量：

1. 命令行值（例如，`-u user`）

2. 角色默认值

3. 清单文件或脚本组变量

4. 清单 `group_vars/all`

5. 剧本 `group_vars/all`

6. 清单 `group_vars/*`

7. 剧本 `group_vars/*`

8. 清单文件或脚本主机变量

9. 清单 `host_vars/*`

10. 剧本 `host_vars/*`

11. 主机事实/缓存 `set_facts`

12. 剧本变量

13. 剧本 `vars_prompt`

14. 剧本 `vars_files`

15. 角色变量（定义在 `role/vars/main.yml` 中）

16. 块变量（仅适用于块中的任务）

17. 任务变量（仅适用于该任务）

18. `include_vars`

19. `set_facts`/注册变量

20. 角色（和 `include_role`）参数

21. 包含参数

22. 额外变量（始终具有最高优先级）

来源：[`docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html`](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html)