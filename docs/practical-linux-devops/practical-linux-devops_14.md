# 这是我默认的 Ansible 'hosts' 文件。

```
nginx.devops.lab
rpi4.devops.lab
server22 ansible_host=10.128.1.99
[mynginx]
10.128.1.62
[webservers]
nginx.devops.lab
rpi4.devops.lab
10.128.1.62
```

清单 8-1: 一份 Ansible 清单文件

使用这个 Ansible 主机文件，你可以将前三项中的任意一项作为剧本中的 `hosts` 值，一次定位到特定节点；或者使用 `mynginx` 组定位到 `10.128.1.62` 主机；也可以使用 `webservers` 组同时定位到那三台服务器。你可以向一个组中添加多台服务器，这应该能让你理解为什么 DevOps 工程师喜欢使用自动化来一次配置大量服务器。唯一的障碍是你的工作站做了所有工作，因此它能管理的节点数量是有限的。

除了在系统范围内设置清单，你也可以在项目目录中创建清单文件。例如，在下面的例子中，你可以在 `~/ansible/inventory` 文件中创建与前述相同的内容，而不是编辑或创建 `/etc/ansible/hosts`。在运行剧本时，使用 `-i <清单文件名>` 标志来调用它，如下所示。

#### Ansible 剧本示例

Ansible 剧本是用 YAML 编写的，这是一种纯文本语言，几乎可以在任何纯文本编辑器中编写，例如 **Visual Studio Code (VS Code)**、**vi** 或 **记事本**。为了保持条理，最好在你的工作站上创建一个目录，并用 **Git** 初始化它，这样你就可以将代码推送到 GitHub 或 GitLab。在版本控制对于创建和共享代码至关重要的环境中，这是一种常见的 DevOps 实践，第 10 章将对此进行更详细的说明。你可以使用以下命令安装 Git：

```
$ sudo apt install git
```

在代码版本控制至关重要的环境中，在你的工作站上设置 Git 是一种常见的 DevOps 实践：

```
$ mkdir -p ~/ansible/files
$ mkdir -p ~/ansible/html
$ cd ~/ansible
$ git init .
```

打开 VS Code 或你喜欢的文本编辑器进行下一步操作，在 `~/ansible/` 目录中创建一个名为 `my-nginx-website.yml` 的文件。这将是你的 Ansible 剧本。添加以下内容，如清单 8-2 所示。

> **注意**：此 YAML 文档中的间距很重要。YAML 不识别制表符，因此你需要输入空格（或确保你的代码编辑器使用空格）。每个子元素以两个空格开头，像 `tasks` 和 `vars` 条目等内容都具有相同的缩进。

```
- hosts: webservers
  remote_user: root
  become: true
  vars:
    document_root: /var/www/html
    app_root: html
  tasks:
    - name: Update apt cache and install Nginx
      apt:
        name: nginx
        state: latest
        update_cache: true
    - name: Copy website files to the server's document root
      copy:
        src: "{{ app_root }}"
        dest: "{{ document_root }}"
        mode: preserve
    - name: Apply Nginx template
      template:
        src: files/nginx.devops.conf
        dest: /etc/nginx/sites-available/default
      notify: Restart Nginx
    - name: Enable new site
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
      notify: Restart Nginx
    - name: Allow all access to tcp port 80
      ufw:
        rule: allow
        port: '80'
        proto: tcp
  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

清单 8-2：用于在节点上配置 NGINX 的 Ansible 剧本内容

如果你仔细查看 YAML 剧本文件，会发现很多内容似曾相识。然而，这几行代码非常强大，提供了相当大的能力。让我们来看看各个元素。

所有 Ansible 剧本都以 `hosts:` 元素开始，它引用一个单独的主机，或者像这个例子中，引用我的 `/etc/ansible/hosts` 或项目特定清单文件中名为 `webservers` 的清单组。应用此文件时，它将定位到该清单组中列出的服务器，即上例中显示的 `nginx.devops.lab`、`rpi4.devops.lab` 和 `10.128.1.62`。本部分还告诉 Ansible 以 `root` 用户身份连接到这些远程系统，并以提升的权限运行。如果系统上有其他特权用户（这比以 root 身份登录更好！），你可以用它们代替。

`vars:` 部分定义了一些稍后在剧本文件中使用的变量。这是一种方便的方法，可以在一个地方添加配置，并在其他地方使用它们。这使得编辑和调试更容易。`document_root` (`/var/www/html`) 设置了 Web 内容的提供位置，`app_root` 值告诉 Ansible 在你的工作站上查找一个相对于剧本文件的、名为 `html` 的文件夹，以从中复制内容。在这个例子中，我的工作站上的 `~/ansible/html` 文件夹中有一个 `index.xhtml` 文件。我还在 `~/ansible/files` 文件夹中有一个名为 `nginx.devops.conf` 的文件，其内容如清单 8-3 所示，这与第 7 章中的示例基本相同。

```
server {
    listen 80;
    server_name nginx.devops.lab;
    root /var/www/html;
    index index.xhtml;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

清单 8-3：将被复制到目标节点的静态网站配置文件

Ansible 剧本的 `tasks:` 部分定义了要在你的 Web 主机上执行的实际步骤，包括安装 `nginx`、复制我的 `nginx.devops.conf` 文件和 HTML 内容、从 `sites-available` 配置文件创建符号链接到 `sites-enabled`、确保防火墙中打开了端口 80，以及重启 `nginx` 服务器。`handlers:` 部分被上面的任务引用，以告知服务器如果任何这些设置发生更改，则重新启动 `nginx`。

### 应用 NGINX 剧本

完成 `my-nginx-website.yml` 后，你现在就可以自动化配置你的节点了。由于所有指令（包括目标主机）都已配置在文件中，只需在你的 `~/ansible` 目录中执行以下命令即可：

```
$ ansible-playbook my-nginx-website.yml
```

如果你在项目目录 (`~/ansible/inventory`) 中使用清单文件，可以使用 `-i` 标志来调用它，如下例所示：

```
$ ansible-playbook -i inventory my-nginx-website.yml
```

在终端中，你会看到 Ansible 执行各个步骤并应用你的配置。完成后，你可以将浏览器指向目标服务器的 IP 或主机名地址来查看结果！凭借这一点代码，你可以以完全相同的方式配置任何基于 Linux 的系统，而无需手动登录。

### 使用 Chef 自动化 NGINX

正如你所见，Ansible 可以使节点配置变得快速且一致。然而，它没有任何内置的方法来测试部署前或部署后的代码。使用 Chef，你可以自动化节点配置，使用 Docker 和 Vagrant（配合 VirtualBox）等工具在本地环境中进行测试，并运行实时扫描以验证一切。

首先，下载 Chef Workstation，这是一套免费的工具包，提供了开始创建 Chef cookbook（用于配置节点的代码）和 profile（用于扫描节点的代码）所需的一切。它还包含许多其他工具和功能，使你能够扩展到真正的企业级部署。

在 [`www.chef.io/downloads/tools/workstation`](http://www.chef.io/downloads/tools/workstation) 下载 Chef Workstation

在你的 Linux 系统（本例中为 Ubuntu）上安装该软件包后，编辑你的 `~/.bashrc` 文件以初始化 shell 环境，使其能够使用嵌入的 Chef 资源，例如 Ruby。这确保你无需安装其他任何东西即可使其工作。将以下 "eval" 语句放在文件末尾：

```
$ vi ~/.bashrc
...
eval "$(chef shell-init bash)"
...
```

当然，你可以每次在工作站上打开 shell 终端时运行 `chef shell-init bash`，但这条语句确保你每次打开新终端时都会自动设置好。

> **注意**：如果你不知道如何使用 Ruby 编码，不必担心。Chef 语言直观易学，即使你从未接触过 Ruby 语言。

### 创建 Chef Cookbook 和配方

如前所述，Chef Workstation 附带了使用基于 Ruby 的 Chef 语言所需的工具。如果你不了解 Ruby 语言，也不必担心。Chef 的领域特定语言（DSL）易于阅读和理解。如果你使用 VS Code 作为代码编辑器，只需点击几下即可将官方 Chef 扩展添加到你的环境中。该插件内置了代码补全和错误检查功能。

要创建一个 NGINX cookbook，在你的工作站上新建一个文件夹来存放代码。Chef 有生成器可以为你完成大部分工作，包括生成 Chef 仓库（用于存放所有自动化内容的目录）、cookbook、配方、profile、模板等。

首先，生成一个仓库：

```
$ cd ~
$ chef generate repo chef-repo
```

此命令将在你的主目录中创建 `~/chef-repo` 文件夹，并自动创建许多子文件夹和文件。进入 `~/chef-repo/cookbooks/` 文件夹，使用类似的 `chef generate` 命令创建你的 NGINX cookbook，并添加 `-k dokken` 标志，让 Chef 自动创建一个与 Docker 配合使用的 Test Kitchen `kitchen.yml` 文件。Test Kitchen 允许你在单独的测试目标节点上尝试代码之前，先在本地完全测试和验证你的 Chef 代码：

```
$ cd ~/chef-repo/cookbooks
$ chef generate cookbook nginx -k dokken
```

再次，Chef 会创建 `~/chef-repo/cookbooks/nginx` 文件夹以及几个子文件夹和文件。其中有一个 `compliance` 文件夹，用于存放 Chef profile。这些是单独的文件，用于测试和验证 cookbook 设置的所有内容是否按预期工作。`~/chef-repo/cookbooks/nginx/compliance/profiles` 文件夹是创建可用于扫描节点的一个或多个 Chef profile 的地方。

不要因为 `chef cookbook generate` 命令创建的所有文件而气馁。在这个例子中，你不会用到所有内容。重要的元素是 `~/chef-repo/cookbooks/nginx/` 目录中的以下内容：

```
├── compliance/
├── kitchen.yml
├── metadata.rb
├── recipes/
└── templates/
```

在开始其他操作之前，编辑 `metadata.rb` 文件总是一个好习惯，添加你的姓名、电子邮件和应用程序版本号，例如 `0.1.0`。随着你的需求和应用程序的变化，你可以在更新 cookbook 版本时增加版本号。在离开此文件之前，确保 `chef_version` 至少设置为 `'>= 17.5'`，以便利用下一步中描述的功能。

创建 cookbook 可以通过一些手动 Linux shell 命令完成，但最好使用内置的 Chef 生成器。创建用于 Chef InSpec（Workstation 工具之一）的 profile 也是一样。为此，在 `compliance/profiles/` 文件夹中使用 `inspec init profile <profile 名称>` 命令：

```
$ cd ~/chef-repo/cookbooks/nginx/compliance/profiles
$ inspec init profile nginx
```

再次，Chef 创建了一个 `nginx` 文件夹，其中包含一个 `controls` 子目录（内含 `example.rb`）和一个 `inspec.yml` 文件。将 `example.rb` 文件重命名为 `default.rb`。你将稍后编辑它。

如果你打开 `inspec.yml` 文件，你会注意到 Chef 生成器为你完成了大部分内容，包括版本 `0.1.0`。在以后迭代你的 InSpec profile 时，增加版本号是一个好做法。请注意，Chef 将你的 cookbook 和 InSpec profile 视为两个独立的东西，可以分别进行版本控制。例如，你的 cookbook 版本可以在 `metadata.rb` 文件中设置为 `0.1.0`，而 `inspec.yml` profile 版本可以设置为 `0.3.0`。它们不需要同步。

### 创建 Chef 配方

在 Chef 中，配方是包含基础设施配置代码的文件。就像使用 Ansible 的 YAML 示例一样，Chef 配方使用内置资源包含各种各样的任务，以自动化你想要做的事情。因为配方是 Ruby 文件，你可以添加逻辑，使配方能够根据目标节点的平台、特定操作系统和许多其他系统值执行不同的操作。

你可能已经注意到 `recipes` 文件夹中已经包含了一个 `default.rb` 文件。你可以根据需要添加任意多的配方，但在这个例子中，除了存放 Web 服务器配置的 `default.rb` 之外，你只需再创建一个即可。使用内置的 Chef 生成器创建这第二个配方：

```
$ cd ~/chef-repo/cookbooks/nginx
$ chef generate recipe webserver
```

运行此命令后，你的 cookbook 的 `recipes` 文件夹中会出现一个名为 `webserver.rb` 的新文件。Chef 会自动添加 `.rb` 扩展名。

打开 `./recipes/default.rb` 文件并添加以下行。这些行告诉 Chef 使用你的 `webserver.rb` 文件以及你将在下一步创建的 NGINX profile。路径使用了 Chef 表示法：



