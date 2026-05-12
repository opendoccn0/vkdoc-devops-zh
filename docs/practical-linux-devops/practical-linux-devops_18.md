# 清单 8-10  
一个示例 `kitchen.yml` 文件

```
```

上述示例对首次自动生成的默认 `kitchen.yml` 文件进行了几处编辑，即：告知 Test Kitchen 以 *特权* 模式构建并运行容器，使用最新版本的 *chef-client*，以及使用你之前创建的配置文件。此版本还显示 CentOS 条目被注释掉了，因为 `webserver.rb` 配方不包含处理 Ubuntu 与 Red Hat Linux 之间差异的逻辑。

*驱动程序*、*配置器* 和 *传输器* 元素均设置为 `dokken`，这将处理 Test Kitchen 如何创建容器并设置网络连接。*验证器* 设置为 `inspec`。请注意，在 *suites* 部分，Test Kitchen 有一个 *run_list*（分配给节点的 cookbooks）设置为 `recipe[nginx::default]`，这将应用你的 `default.rb` 和 `webserver.rb` 配方。同时，其 *inspec_tests* 值设置为你的 `compliance/profiles/nginx` 配置文件的相对路径。

要使此方案生效，你需要在工作站上运行 Docker。如果已配置好，请在 `./nginx` 目录的根目录下运行以下命令：

```
$ cookstyle -a
$ kitchen test
```

第一条命令使用 Cookstyle 检查你的代码；第二条命令创建一个 Ubuntu 20.04 镜像，应用你的两个 Cookbook 配方，运行 InSpec 配置文件扫描，如果一切顺利，则关闭并销毁所有内容。在此过程中，你会看到 Chef 在 Test Kitchen 执行操作时采取的行动。

你也可以分步执行 *创建*、*收敛*（应用你的 Chef 代码）、*验证* 和 *销毁* 测试环境，而不是一次性完成所有步骤：

```
$ kitchen create
$ kitchen converge
$ kitchen verify
$ kitchen destroy
```

逐一执行这些命令可以让你重新运行 *收敛* 和 *验证* 命令来更新并重新验证你的代码。这是测试驱动开发的一个关键原则，也是现代 DevOps 团队中常见的实践。

动手尝试修改你的 Chef 配方和 InSpec 配置文件，看看能否扩展你在此处完成的工作。你可以利用数百个 Chef 资源来配置和验证数千种系统设置——所有这些都无需手动登录目标系统。

## 结论

在本章中，你学习了如何使用 Ansible 和 Chef 部署 NGINX。这些原则可应用于你的 DevOps 实验室环境，并让你体会到，当你希望采用多种 DevOps 实践时，一些基本的 Linux 知识会带来多大的帮助。

花些时间尝试不同的 playbook 和 cookbook，以及用不同的方式来自动化你已完成的部分工作。查阅 Ansible 和 Chef 网站上的详细文档，了解如何扩展你所学的内容。

在下一章中，你将了解如何利用 **Webmin** 和你已学的自动化原则来管理和维护你的服务器。

## 9. 服务器管理与维护

在前面的章节中，你学习了如何部署多种服务器和工具，使你的 DevOps 实验室成为一个真正有用的环境，用于测试几乎任何现代软件技术。随着时间的推移管理这些系统是任何环境（无论是实验室还是企业）的关键方面，本章将介绍一些维护和保护实验室的最佳实践，就像你在 DevSecOps 团队中所做的那样。

在本章中，你将使用多种工具以图形化方式管理多个系统，学习如何备份服务器和数据库，并利用 Ansible 和 Chef 等自动化工具，以及 GitHub（或 GitLab）来进一步将你的基础设施定义为代码。

系统管理和维护的关键在于可见性。能够准确了解已安装了什么、正在运行什么、还有多少可用存储空间等信息，应该无需登录每个节点就能实现。

## 深入探究 Webmin

在第 7 章中，你部署了包含 Webmin（基于 PHP 的系统管理仪表板）的 NGINX 模板。如你所见，你可以使用 Webmin 仪表板轻松管理单一系统，也可以使用单一界面管理多个安装了 Webmin 的服务器。

需要明确的是，Webmin 在资源占用方面相当轻量，但并非所有地方都适合安装。能够访问该仪表板的人可能会造成很大破坏。话虽如此，对于初学者来说，Webmin 可以提供一种非常有用的方式来分析和配置 Linux 系统。

在本示例中，你将使用一个 Chef cookbook 在 Ubuntu 目标节点上安装 Webmin。Webmin 不作为 `apt` 包提供，因此你需要告知 Chef 下载 `.deb` 文件、安装一些依赖项，并且为了安全起见，在配置文件中添加一行内容，将到该服务器的流量限制在你的 DevOps 实验室子网内。你可以做更多事情，但这是一个不错的起点，能让你初步了解所涉及的步骤。

要创建一个新的 cookbook，请再次使用工作站 cookbooks 目录下内置的 Chef 生成器：

```
$ cd ~/chef-repo/cookbooks/
$ chef generate cookbook webmin -C "John Adams" -m "jadams@devops.lab" -I apache2 -k dokken
```

这将在 `metadata.rb` 文件中自动设置作者姓名、电子邮件和许可证（使用了 `-C`、`-m` 和 `-I` 标志），并创建名为 `webmin` 的目录及其所有基本子文件夹（包括 recipes）。同时，`-k` 标志会创建一个现成可用的 `kitchen.yml` 文件供 Test Kitchen 使用。完成后，编辑 `~/chef-repo/cookbooks/webmin/recipes/default.rb` 文件，并添加清单 9-1 中所示的内容。

```
# Cookbook:: webmin
# Recipe:: default
```



