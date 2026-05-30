# 4. 你的第一个剧本

假设此时你已经按照前几章的练习操作完毕，并已具备以下条件：

1. Vagrant 环境已启动并正常运行
2. 包含正确分组的清单文件
3. Ansible 配置文件

若尚未满足上述条件，请下载本书附带的源代码，并从第 3 章目录中复制文件。

## 模块与任务

在前几章中，我们向你介绍了*模块*的概念，并使用了一个名为 *shell* 的模块，在目标主机上执行了诸如 *hostname* 之类的特定命令。*shell* 模块是 Ansible 内置模块的一个例子——这类模块很多，我们将在后续的学习中用到多种模块。第 5 章将深入探讨模块。

通常，我们通过使用 `ansible` 临时命令来使用 *shell* 模块，并传递 `-m` 参数指定要运行的模块，同时使用 `-a` 参数指定传递给模块的属性。我们也可以轻松地使用任何其他 Ansible 模块配合临时命令。以 `hostname` 模块为例，设置主机名的临时命令如下所示：

```
> ansible web-001 -m hostname -a name=web-001
```

这样操作固然不错，但这只是一个单一的模块，一个单一的“任务”。它不能像我们所承诺的那样，编排所有服务、配置和内容的状态。为此，我们需要一种称为剧本的东西，而 Ansible 剧本的核心正是这些*任务*的集合。

在 Ansible 剧本中，我们通过*任务*定义来表达我们希望使用一组特定属性执行某个模块。任务是模块的调用，针对一个或多个目标主机执行，以完成某些操作。一个任务可能会使用模块通过以下方式实现变更：

1. 直接在主机上运行 shell 命令
2. 安装应用程序
3. 修改系统配置文件
4. 上传新的配置文件
5. 同步网站内容
6. 重启服务

一个任务只做一件事。它可能多次执行这同一件事，例如针对多个主机的情况，甚至使用循环——我们稍后会讨论这些。但就目前而言，一个任务负责对目标主机执行一个操作、一次变更。

以下面这个示例任务来展示最合适：

```
- name: 设置主机名
  hostname:
    name: my-webserver
```

这个任务包含：

1. 一个名称——当使用 Ansible 运行剧本时会显示
2. 一个模块——此处为名为 `hostname` 的模块
3. 属性——此处为名为 `name` 的变量，其值为 `my-webserver`

执行此任务的结果是，名为 `hostname` 的模块会将目标主机的主机名设置为 `my-webserver`。

我们来试一下；我们可以像前面所示的那样，在*剧本*中运行上述任务（稍后将介绍），或者使用我们熟悉的 `ansible` 临时命令：

```
ansible web-001.local -m hostname -a name=web-001
web-001.local | SUCCESS => {
    "ansible_facts": {
        "ansible_domain": "",
        "ansible_fqdn": "web-001",
        "ansible_hostname": "web-001",
        "ansible_nodename": "web-001",
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "name": "web-001"
}
```

这个临时命令与之前定义的“任务”非常相似。我们使用 `-m` 标志指定要使用的*模块*：`hostname`，然后使用 `-a` 标志指定要传递给模块的*属性*。这些属性与我们为任务定义的 `name=my-webserver` 相匹配。这个示例的目的是向你展示：无论是使用临时命令还是剧本任务，模块及其属性在底层并无区别。

本质上，Ansible 剧本中的一个“任务”执行一个单一的*模块*，并使用你控制的属性。你可以把任务想象成在电脑上运行一个程序：你知道程序的名称（例如 `ssh`），也知道它需要的属性，比如你想要连接的服务器的 hostname。你相信每次运行该程序时，只要使用这些属性，它都会执行相同的操作——它经过了充分测试且可重复。

在这种情况下，`ssh` 就是*模块*，而 *hostname* 就是参数。

## 组织任务：剧本

剧本是 Ansible 真正的力量所在。剧本允许你将无数个“任务”组合在一起，针对清单中定义的一个、多个或所有服务器执行——无论是按功能分组（如 Web 服务器与邮件服务器），还是按环境分组（如预发布环境与生产环境）。将剧本最简形式视为三个核心组件之间的*粘合剂*：

1. 清单——你希望管控的目标主机
2. 配置——诸如 `http_port` 这样的配置项
3. 任务——你希望针对这些主机执行的模块

在剧本的最高层级，我们定义了一个“play”。play 简单来说就是将一组主机与一组任务关联起来。允许一个剧本包含多个 play，使得 Ansible 能够管理多机器、多环境的部署。想象一下，你有多个需要升级的 Web 服务器，并且有一个负载均衡器——你的“plays”可能看起来像这样：

1. LB – 从后端服务器池中移除一个 Web 服务器
2. WEB – 将 Web 服务器的 nginx 升级到最新版本
3. WEB – 重启后端 Web 服务器
4. WEB – 测试升级后的 Web 服务器是否正常响应
5. LB – 将该 Web 服务器重新加入负载均衡器池
6. 重复——直到每个 Web 服务器都升级完毕

所有这一切都可以通过使用一个单独的剧本（即**一个** `ansible` 命令）来实现，其中包含多个 play，这些 play 按照特定顺序针对不同主机编排不同的任务。因此，你可能会在不同主机组之间来回切换；你可以在失败时停止，或者愿意接受 10% 的失败率。这种剧本设计允许将任何常规的手动流程以代码形式定义。

剧本功能极其强大。它们是 Ansible 的核心。即使只理解剧本，你也能从 Ansible 中获得巨大的力量。其他特性（如角色，我们将在后面讨论）主要用于帮助你随着剧本的增长而组织和复用它们。

## 构建你的行动手册

让我们从行动手册的基础开始。你应该亲自动手编写，以熟悉其结构和格式。请注意，缩进是**必须的**；它是 YAML 的一部分，就像 Python 一样。

许多文本编辑器（无论是原生支持还是通过插件）都能理解并辅助 YAML 格式化。首先，我们推荐使用 Sublime Text，因为它支持大多数平台。

在你的工作区创建一个名为 `webservers.yml` 的文件：

```
- hosts: webservers
  tasks:
    - name: Ensure nginx is installed
      apt:
        name: nginx
        state: present
```

让我们逐步解析：

```
- hosts: webservers
```

这是一个“剧本”的开头——定义了你要操作的目标主机。它遵循上一章讨论的主机模式规则——可以包含单个主机名、范围、在 Ansible 清单文件中定义的组名，或它们的任意组合。在本例中，我们的目标是清单文件中创建的 `webservers` 组。

```
tasks:
```

告诉 Ansible 接下来是我们想要在此剧本中执行的*任务*。随着行动手册的扩展，我们可能会用到其他关键字来保持条理，但这里我们只需定义 *tasks*。

```
- name: Ensure nginx is installed
  apt:
    name: nginx
    state: present
```

这个任务的结构应该与之前设置主机名时相似。这里我们给任务命名，然后告诉 Ansible 使用内置模块 `apt`，这是一个包管理器——负责在基于 Debian/Ubuntu 的操作系统上安装/移除软件包。

然后我们传入参数。在本例中：

1. `name` – 我们想要操作的软件包名称。
2. `state` – 我们希望软件包处于的状态，此处为 `present`，意为已安装。请注意，我们是在声明期望的状态，而不是告诉 Ansible 如何达到该状态。

**注意：** 这*也*可以作为一个临时命令来定义：

```
ansible -m apt -a "name=nginx state=present" host
```

### 执行行动手册

现在，让我们对两台 Web 服务器运行行动手册。这一次，我们将使用 `ansible-playbook` 命令，而不是用于对主机运行临时任务的 `ansible` 命令：

```
> ansible-playbook webservers.yml

PLAY [webservers] *****************************************************
TASK [Gathering Facts] *****************************************************
ok: [web-001.local]
TASK [Ensure nginx is installed] *****************************************************
fatal: [web-001.local]: FAILED! => {"changed": false, "cmd": "apt-get update", "msg": "E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)\nE: Unable to lock directory /var/lib/apt/lists/\n

to retry, use: --limit @/vagrant/ansible/webservers.yml.retry

PLAY RECAP *****************************************************
web-001.local              : ok=1    changed=0    unreachable=0    failed=1
```

哦不！我们收到了一个非常难看的错误信息！眼下根本看不明白问题出在哪里——不幸的是，Ansible 不太擅长解析错误并为许多模块提供人类可读的输出。

在本例中，仔细查看错误输出，我们应该会看到大量关于**权限被拒绝**的提示，正如前面高亮显示的那样。这是因为我们连接 `web-001` 和 `web-002` 主机时，没有指定具有管理员（root）权限的用户。在 Ubuntu 中，只有拥有管理权限的用户才能管理软件包安装。因此当 Ansible 需要更改软件包状态时，我们就收到了这个权限被拒绝的消息。

**高级用户提示：** 通过将输出格式配置选项设置为 `debug`，可以使输出更易读。只需在 `ansible.cfg` 文件的 `[defaults]` 部分添加以下内容：

`stdout_callback = debug`

### 成为无所不能的 Root 用户

这个问题会影响我们通过 Ansible 行动手册运行的大多数命令；因此，在通过 Ansible 连接时，我们*需要成为*root 用户。

这是通过使用一个 Ansible 关键字实现的：`become` —— 意味着将当前连接用户的权限提升至管理员权限。有很多方法可以实现这一点，但这里我们先假设最常见的方式（也是 Ansible 的默认方式）：*sudo*。

幸运的是，我们不需要告诉 Ansible 使用 `sudo`。我们只需声明我们想要成为另一个用户即可。我们可以在不同级别进行设置：

1. 全局地在 Ansible 配置文件中。

2. 在清单文件中按主机或组（包括 `all` 组）设置。

3. 针对整个行动手册，不考虑我们目标主机。

4. 在任务级别，控制哪些任务是只读的，哪些是可写的。实践中，这在大多数情况下并不实用。

为了我们的目的，让我们在行动手册中添加 `become`。我们喜欢这样做是因为它明确——意味着通过阅读行动手册就能清楚我们依赖于管理权限。当在全局或通过清单中的主机设置时，我们更可能在未来认为这种行为是理所当然的，或忘记它的存在。

修改行动手册 `webservers.yml`：

```
- hosts: webservers
  become: true
  tasks:
    - name: Ensure nginx is installed
      apt:
        name: nginx
        state: present
```

现在再次运行行动手册，这次希望没有错误：

```
> ansible-playbook webservers.yml
```

稍等片刻后，你应该会看到一些有趣的输出——这时你开始意识到 Ansible 的真正威力。

```
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-001]
ok: [web-002]
TASK [Ensure nginx is installed] ****
changed: [web-002]
changed: [web-001]

PLAY RECAP ****
web-001  : ok=2 changed=1 unreachable=0 failed=0
web-002  : ok=2 changed=1 unreachable=0 failed=0
```

我们执行了一个名为 `webservers` 的“剧本”。这个名称来源于我们在行动手册中定位的主机。请记住，一个行动手册中可以有多个剧本——总是针对特定的主机组。

```
TASK [Gathering Facts] ****
ok: [web-001]
ok: [web-002]
TASK [Ensure nginx is installed] ****
changed: [web-002]
changed: [web-001]
```

我们看到两个任务。奇怪，我们在行动手册中只指定了一个任务。

第一个任务，如前所述，正在执行 `setup` 模块。Ansible 将此任务命名为 *Gathering Facts*（收集事实）——它会在你定义的*每个*剧本开始时自动运行。这些事实的值会被导入到你的行动手册中，并可作为变量使用，我们稍后会看到。

第二个任务是我们安装 `nginx` 的任务。请注意，输出显示了 `webservers` 组中的两个目标主机各占一行，并且状态为 `changed`。这个状态始终会是以下几种之一：

- `ok` – 目标主机无需修改。

- `changed` – 主机上的配置已被修改。

- `unreachable` – 无法联系到主机。

- `failed` – 尝试进行更改时发生错误。

```
PLAY RECAP ****
web-001  : ok=2 changed=1 unreachable=0 failed=0
web-002  : ok=2 changed=1 unreachable=0 failed=0
```

然后我们看到了剧本汇总（Play Recap）——列出了剧本定位的每个主机，以及每个主机遇到的每种任务状态的数量。

### 检查结果

为了确认 `nginx` 已按预期安装，请在你的电脑上打开一个网络浏览器，访问其中一台 Web 服务器的 URL：[`http://192.168.98.111/`](http://192.168.98.111/)。

你应该会看到"Welcome to nginx"页面。

恭喜——你已经成功执行了你的第一个 Ansible 行动手册！

#### 推送文件

显然，仅安装 `nginx` 本身并不那么有用。我们本可以使用前一章中的临时命令来完成安装 – 所以，让我们更有创意一些，实际将我们自己的主页推送到服务器上。

首先，创建一个非常简单的首页。在你的工作目录中创建一个名为 `files` 的目录，并在其中创建一个名为 `index.html` 的新文件，内容如下：

```
This is my website which was setup using Ansible
```

回到 `webservers.yml` 剧本，添加一个新任务，将这个 `index.html` 文件推送到 Web 服务器主机：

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
```

这里，我们使用 `copy` 模块将文件从本地目录推送到远程主机。注意：我们未在 `src` 中指定我们所创建的 `files` 目录。这是因为 `copy` 模块会自动在 `files` 目录中查找文件。我们总是指定生成文件应具有的 `mode`（权限）——明确这一点很重要，但 Ansible 并不强制要求。这样做可以防止错误，例如意外公开你本不想公开的内容，或为环境引入安全风险。同时，在需要时，这也能简化安全审计工作。

### 执行剧本

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002]
ok: [web-001]
TASK [Ensure nginx is installed] ****
ok: [web-002]
ok: [web-001]
TASK [Push website content to the web root] ****
changed: [web-002]
changed: [web-001]
PLAY RECAP ****
web-001  : ok=3 changed=1 unreachable=0 failed=0
web-002  : ok=3 changed=1 unreachable=0 failed=0
```

现在，运行成功后，我们设置好的 Web 服务器应该可以提供我们的内容。通过访问或刷新 [`http://192.168.98.111/`](http://192.168.98.111/) 页面，检查 Web 服务器 `web-001` 上的网页内容。现在你应该看到自定义的主页。`web-002` 也应该如此，其地址为 [`http://192.168.98.112/`](http://192.168.98.112/)。

#### 关于幂等性的说明

你会注意到第二次运行该剧本的输出中有一个特别重要的点。与之前显示 `changed` 不同，nginx 安装任务的状态现在显示为 `ok` —— 意味着无需进行任何更改。

这就是我们所说的 Ansible 具有“幂等性”。当我们声明一个任务时，我们是在定义我们希望该模块将主机置于的状态。所有模块都被设计为幂等的，这意味着如果不需要采取任何操作，则不会发生任何更改。稍后我们将看到这的真正威力，届时我们将在配置文件更改时重启服务——如果配置文件*总是*被更改，那岂不是糟糕透顶？我们的用户可不会对服务不断宕机感到高兴。

你可以通过再次运行完全相同的剧本（不对代码做任何更改）来亲自尝试：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002]
ok: [web-001]
TASK [Ensure nginx is installed] ****
ok: [web-002]
ok: [web-001]
TASK [Push website content to the web root] ****
ok: [web-001]
ok: [web-002]
PLAY RECAP ****
web-001  : ok=3 changed=0 unreachable=0 failed=0
web-002  : ok=3 changed=0 unreachable=0 failed=0
```

请注意，这次目标服务器上**没有任何更改**。这是因为没有任何东西需要更改。服务器上的 `index.html` 文件与我们尝试推送的文件完全相同——在这种情况下，Ansible 将不会执行任何操作。

现在，将 `files/index.html` 中的内容修改为：

```
Welcome to my Ansible-provisioned website!
```

然后再次运行你的剧本，注意没有进行其他任何更改来告诉 Ansible 执行不同操作：

```
> ansible-playbook webservers.yml
PLAY [webservers] ****
TASK [Gathering Facts] ****
ok: [web-002]
ok: [web-001]
TASK [Ensure nginx is installed] ****
ok: [web-002]
ok: [web-001]
TASK [Push website content to the web root] ****
changed: [web-002]
changed: [web-001]
PLAY RECAP ****
web-001: ok=3 changed=1 unreachable=0 failed=0
web-002: ok=3 changed=1 unreachable=0 failed=0
```

太好了！Ansible 识别出主机上已存在的 `index.html` 文件与本地的 `index.html` 文件**不同**，并为我们更新了它。

### 语法检查你的剧本

作者们非常推崇尽早且频繁地进行测试。有许多方法可以提高代码质量，但早期可以做的一件简单事情就是对我们的 Ansible 剧本进行语法检查。可以将其视为测试 `nginx` 配置文件语法的等效操作。它确认你没有犯任何可能导致剧本无法运行的简单语法错误。

对我们之前的剧本执行此操作，只需运行：

```
> ansible-playbook webservers.yml --syntax-check
playbook: webservers.yml
```

输出显示没有错误；语法是正确的。

我们来故意引入一个错误。打开 `webservers.yml`，并添加一个格式无效的任务（本例中为主机名缩进错误）：

```
- name: 这是一个有问题的任务
hostname:
name: bad-indentation
```

现在，再次运行语法检查：

```
> ansible-playbook webservers.yml --syntax-check
ERROR! Syntax Error while loading YAML.
did not find expected '-' indicator
The error appears to have been in '/vagrant/ansible/webservers.yml': line 18, column 5, but may be elsewhere in the file depending on the exact syntax problem.
The offending line appears to be:
hostname:
invalid: parameter
^ here
```

错误消息不是很明显，因为此输入可能出现了多种问题。但它确实向你显示了有问题的行，并指出你的剧本有错误。

现在，尝试在不进行语法检查的情况下运行剧本：

```
ansible-playbook webservers.yml
ERROR! Syntax Error while loading YAML.
did not find expected '-' indicator
The error appears to have been in '/vagrant/ansible/webservers.yml': line 18, column 5, but may be elsewhere in the file depending on the exact syntax problem.
The offending line appears to be:
hostname:
invalid: parameter
^ here
```

同样的错误。`ansible-playbook` 在执行剧本之前会自动对其进行语法检查。这非常方便。

别忘了从你的剧本中移除这个有问题的任务；否则，在下次探索时你将忙于调试语法错误！

那么，为什么还要手动运行 `syntax-check` 呢？手动语法检查是尽早发现错误的好方法——特别是在你未必想要对目标主机运行剧本，或者可能没有 SSH 密钥等访问权限的情况下。想象一下，你想将这些检查作为持续集成系统中测试套件的一部分，或者在执行 `git push` 之前进行验证，以防止损坏的代码到达你的 Git 仓库。

## 总结

Ansible 拥有剧本，剧本包含剧情，剧情包含任务。任务本质上就是通过属性调用模块的一种手段。

这就是 Ansible 的核心结构。其他所有内容都是这些基础构建块的某种组合或扩展，旨在帮助你以巧妙的方式组织、保护和控制剧情中的任务流程，从而高效地实现任何流程的自动化。

随着你基础知识的积累，你将开始审视复杂的剧本，并看到遵循声明式和幂等性任务所带来的简洁性。你会开始看到这种结构以增加亮点的方式重复出现。

在本章中，你编写了你的第一个 Ansible 剧本，并亲身体验了只需几行代码就能生成一个包含基本内容的、可运行的 web 服务器。你针对多台服务器运行了该剧本——为你新的 web 服务器创建了两个完全相同的副本。值得思考的是，无论你是在管理 1 台还是 100 台 web 服务器，你编写的代码都不会改变。作为参考，我们的团队目前满怀信心地部署了超过 3000 台生产服务器，使用的正是开发阶段为 10 台服务器编写的同一些 Ansible 剧本。

接着，我们以实践的方式探索了幂等性——这是一个尤其重要的主题。这使得您可以针对同一台主机多次重新运行同一个剧本——如果不需要更改，则不会进行任何更改。

最后，我们介绍了 Ansible 的安全网之一：语法检查。无论你是否要求，这都会在任何代码执行之前发生。还有许多其他（且更好的）测试剧本的方法——我们将在后续章节中进一步介绍。但至少你知道，如果你的剧本中存在任何语法错误，你总会得到反馈。