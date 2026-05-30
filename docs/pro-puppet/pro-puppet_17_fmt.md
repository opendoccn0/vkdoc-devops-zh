# 排版后的内容

`puppet agent` 运行会像往常一样同步 facts 和其他 `pluginsync` 工件，然后精确输出预期的 Puppet 运行结果。另一个运行在 `–no-daemonize` 模式下的 Puppet master 窗口会输出与成功 Puppet 运行相关的内容：

```
Notice: Compiled catalog for pro-puppet-dev in environment production in 0.01 seconds
```

以这种方式运行 Puppet master 非常有用，因为它可以轻松地在你的 Puppet master 上复制配置。复制过程可以简单到像通过 `rsync` 同步 `/etc/puppet` 目录一样，也可以复杂到符合你的任何需求。一些组织会为每个模块和 manifests 文件单独设置版本控制仓库，有时还会为 Hiera 数据设置多个仓库，并为所有这一切配备相应的工具和编排流程。

运行本地 Puppet master 的第二个原因是为了简化与虚拟机相关的开发流程。

## 使用 Vagrant 开发 Puppet

在开发 Puppet 代码时，边开发边测试是个好习惯。要做到这一点，最佳方法之一是定期在全新的虚拟机上运行你的 Puppet manifests 文件。我们将结合使用两种工具，让这一过程既轻松又高效。

我们已经了解了如何在开发机器上本地运行 Puppet master。当这一设置就位后，你就可以在自己的机器上编写和修改 Puppet manifests 文件，而无需任何外部依赖。你还可以使用自己定制的开发环境（例如 `vim`、`emacs`、`geppetto` 或 `.gitconfig`）。当需要将代码推送到集中的代码仓库时，你可以直接操作；无需将信任交给一个不可信的虚拟机。

我们要使用的第二个工具是 Vagrant (`http://www.vagrantup.com/`)，这是一个虚拟化中间件，能让你流畅地启动、登录、销毁并重复这一过程。Vagrant 是一个 Ruby 脚本的集合，它对 VirtualBox 和 VMware 等软件虚拟机管理程序进行了封装。Vagrant 的工作流程始于下载或创建一个称为 base box 的 Vagrant 虚拟机模板。然后，从这个模板创建、启动一台虚拟机，并最终将其销毁。

这两种工具的整体模式如下：

1.  在本地开发机器上设置 Puppet master。

2.  检出组织的 Puppet 代码。

3.  下载一个代表你生产服务器负载的 Vagrant base box。

4.  对 Puppet 代码进行修改。

5.  启动 Vagrant 虚拟机。

6.  登录 Vagrant 虚拟机并执行一次测试性的 Puppet 运行。

7.  评估结果。

8.  销毁 Vagrant 虚拟机。

9.  重复步骤 4-8，直到满意为止。

我们假设你已经完成了步骤 1 和 2，正如本章前面所演示的那样。但是，我们会做一处更改：将 Puppet master 设置为自动签名模式：

```
root@pro-puppet-dev:/etc/puppet# echo '*' > autosign.conf
```

然后，在 `puppet.conf` 文件的 `[main]` 或 `[master]` 部分添加键值对 `autosign = true`。

## Vagrant 初始设置

使用 Vagrant 下载一个 box 原型。大多数常见的 Linux 实用程序都有标准构建版本。你的站点可以使用像 Packer 和 Veewee 这样的工具来构建定制的 Vagrant box，以代表你的环境。现在，我们仅使用一个默认的 Ubuntu Precise box，如清单 3-17 所示。

*清单 3-17*. 在 Vagrant 中添加模板

```
PS C:\Users\skrum> vagrant box add precise64 http://puppet-vagrant-boxes.puppetlabs.com/ubuntu-server-12042-x64-vbox4210.box
.box
Downloading or copying the box...
Extracting box...ate: 5495k/s, Estimated time remaining: --:--:--)
The box you're attempting to add already exists:

Name: precise64
Provider: virtualbox
```

请注意，本节中的 Vagrant 命令是在 Windows 上运行的。Vagrant 与平台无关，在 Windows、Mac 和 Linux 上的行为完全相同。这也是它成为一种流行且强大的开发辅助工具的原因之一。

接下来我们将使用`vagrant init`命令创建一个基本的 Vagrant 文件。该文件可以被修改以支持多 VM 设置和高级配置。`vagrant init`命令会创建一个非常简单的文件，帮助我们入门（清单 3-18）。

**清单 3-18** 在 Vagrant 中创建实例

```
PS C:\Users\skrum\Documents> vagrant init precise64
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
```

## 启动 Vagrant Box

在清单 3-19 中，我们将使用`vagrant up`启动虚拟机。

**清单 3-19** 启动 Vagrant 机器

```
PS C:\Users\skrum\Documents> vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
[default] Clearing any previously set forwarded ports...
[default] Fixed port collision for 22 => 2222\. Now on port 2200.
[default] Creating shared folders metadata...
[default] Clearing any previously set network interfaces...
[default] Preparing network interfaces based on configuration...
[default] Forwarding ports...
[default] -- 22 => 2200 (adapter 1)
[default] Booting VM...
[default] Waiting for machine to boot. This may take a few minutes...
[default] Machine booted and ready!
[default] Mounting shared folders...
[default] -- /vagrant
```

Vagrant 已启动虚拟机，并设置从主机本地端口到虚拟机 SSH 端口的端口转发。Vagrant 还提供了一个简单的`vagrant ssh`命令来连接到虚拟机——无需密码，无需麻烦；它“开箱即用”。这在清单 3-20 中演示。

**清单 3-20** 登录到虚拟机

```
PS C:\Users\skrum\Documents> vagrant ssh
Welcome to Ubuntu 12.04.2 LTS (GNU/Linux 3.5.0-23-generic x86_64)

* Documentation:  https://help.ubuntu.com/
Last login: Mon Oct 21 12:15:04 2013 from 10.0.2.2

vagrant@ubuntu-server-12042-x64-vbox4210:~$
```

我们以`vagrant`用户身份登录，这是一个非特权用户。按如下方式获取超级用户权限：

```
vagrant@ubuntu-server-12042-x64-vbox4210:~$ sudo -i
```

## 在 Vagrant Box 上配置 Puppet

接下来，我们必须告知客户端 Puppet master 的位置。在我们的示例设置中，Puppet master 运行在主机上。它也可以运行在一个独立的、更持久的虚拟机上。我们需要做的是将`puppet`名称别名化到 Puppet master 的 IP 地址。我们将通过配置 Vagrant box 的主机文件来完成此操作：

```
root@ubuntu-server-12042-x64-vbox4210:~# echo '192.168.134.131 puppet' >> /etc/hosts
```

## 使用 Vagrant 测试 Puppet

接下来，我们将在清单 3-21 中执行一次 Puppet 测试运行。

**清单 3-21** 执行一次 Puppet 测试运行

```
root@ubuntu-server-12042-x64-vbox4210:~# puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for ubuntu-server-12042-x64-vbox4210.hsd1.or.comcast.net
Info: Applying configuration version '1382954099'
Notice: puppet is running
Notice: /Stage[main]//Node[vbox]/Notify[puppet is running]/message: defined 'message' as 'puppet is running'
Info: Creating state file /var/lib/puppet/state/state.yaml
Notice: Finished catalog run in 0.06 seconds
```

我们看到 Puppet 清单已运行完毕，我们可以检查文件系统和进程表来评估我们的工作成果。

## 销毁并重新创建 Vagrant Box

迭代周期的下一步是登出 Vagrant box，销毁它，然后创建一个新的（见清单 3-22 至 3-24）。

**清单 3-22** 登出 Vagrant box

```
root@vagrant-ubuntu-precise-64:~# exit
logout
vagrant@vagrant-ubuntu-precise-64:~$ exit
logout
Connection to 127.0.0.1 closed.
```

**清单 3-23** 销毁 Vagrant box

```
PS C:\Users\skrum\Documents> vagrant destroy
Are you sure you want to destroy the 'default' VM? [y/N] y
[default] Forcing shutdown of VM...
[default] Destroying VM and associated drives...
```

**清单 3-24** 重新创建 Vagrant box

```
PS C:\Users\skrum\Documents> vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
[default] Clearing any previously set forwarded ports...
[default] Fixed port collision for 22 => 2222\. Now on port 2200.
[default] Creating shared folders metadata...
[default] Clearing any previously set network interfaces...
[default] Preparing network interfaces based on configuration...
[default] Forwarding ports...
[default] -- 22 => 2200 (adapter 1)
[default] Booting VM...
[default] Waiting for machine to boot. This may take a few minutes...
[default] Machine booted and ready!
[default] Mounting shared folders...
[default] -- /vagrant

PS C:\Users\skrum\Documents> vagrant ssh
Welcome to Ubuntu 12.04.2 LTS (GNU/Linux 3.5.0-23-generic x86_64)

* Documentation:  https://help.ubuntu.com/
Last login: Mon Oct 21 12:15:04 2013 from 10.0.2.2

vagrant@ubuntu-server-12042-x64-vbox4210:~$
```

**注意**：你可以使用 Vagrant 快照插件（如`https://github.com/scalefactory/vagrant-multiprovider-snap`）来减少启动和关闭 Vagrant box 所花费的时间。

通过工具`rspec-puppet`和`rspec-system`对模块进行自动化测试，将在第 8 章中演示。

## 环境

为了演示环境，我们为在第 1 章中首次介绍的`Example.com` Pty Ltd 组织创建另一台主机。这台新主机名为`mailtest.example.com`，它的引入是为了让`Example.com`在不影响生产邮件服务器的情况下测试对其电子邮件服务器的更改。你可以从图 3-1 中看到这个新节点。

![9781430260400_Fig03-01.jpg](img/9781430260400_Fig03-01.jpg)

**图 3-1** `Example.Com` Pty Ltd 网络

首先，我们在`mailtest.example.com`上安装了 RedHat Enterprise Linux 操作系统，以便与 Puppet 已在`mail.example.com`上管理的操作系统相匹配。由于我们已经有了管理`mail.example.com`主机的配置，因此无需创建任何新的清单——我们可以重用现有的清单来配置新的`mailtest.example.com`主机。

**注意**：本章开始展示 Puppet 在重用配置方面的强大功能：无需从头开始新配置，我们可以使用现有的 Puppet 清单来创建新的邮件服务器。

## 模块维护

在典型的生产环境中，你的模块将放置在版本控制系统中。具体如何操作由你决定，但有两种流行的竞争模型。两者各有优点。

*   第一种方法是将每个模块作为独立的仓库。

*   第二种方法是为整个`modules/`目录使用一个仓库。

## 外部模块工具

如果你打算重用来自外部来源的模块（而且你应该这样做），有几种工具你应该了解。

第一个工具叫做 Puppet-Librarian。它会从 Puppet Forge 下载一个模块，计算所有依赖项，然后将它们也安装到你的`modules/`目录中。这有时会引发问题，这也正是创建`r10k`的原因。

`R10k`类似`Puppet-Librarian`，但不会试图执行如此智能的行为。相反，它让您自行解决依赖安装问题。许多人偏爱此工具，因为它简单且成功率高。大量工作也投入在使`r10k`成为快速部署工具上。`R10k`在第 8 章中有所介绍。

## 配置 Puppet 环境

要配置`Puppet`环境，需要将它们添加到`Puppet`主服务器的配置中。如果将每个环境添加到`Puppet`主服务器，那么每个`Puppet`代理在向主服务器请求目录时，就可以请求特定的环境。

配置`Puppet`主服务器和代理以使用环境的第一步，是在`Puppet`主服务器上的`/etc/puppet.conf`配置文件中，为每个要支持的环境添加一个配置段。现在，我们通过创建清单 3-25 中所示的三个环境来完成此操作。

**清单 3-25. `puppet.conf`中的 Puppet 主服务器环境**

```
[production]
  modulepath = $confdir/modules
  manifest = $confdir/manifests/site.pp

[development]
  modulepath = $confdir/environments/development/modules
  manifest = $confdir/environments/development/manifests/site.pp

[testing]
  modulepath = $confdir/environments/testing/modules
  manifest = $confdir/environments/testing/manifests/site.pp
```

如您所见，`Puppet`配置文件的每个环境部分都定义了两个设置：`modulepath`和`manifest`。`modulepath`设置定义了将应用于每个环境的模块路径，而`manifest`指定了应用于该环境的`site.pp`文件。回顾第 1 章，`site.pp`是告诉`Puppet`为我们的客户端加载哪个配置的文件。这些设置允许每个环境拥有不同的模块和配置集。

![image](img/sq.jpg) **注意** 在设置环境时，应重启`Puppet`主服务器进程以激活配置更改。如第 1 章所述，重启过程取决于`Puppet`在主服务器上的安装方式。大多数系统包含一个`init`脚本来完成此任务。

在第 1 章和第 2 章中，我们向您介绍了如何构建模块来存储`Puppet`配置。为了充分利用环境，您的`Puppet`清单应组织成模块。在本章中，我们使用已创建的模块来管理生产环境，即清单 3-25 中定义的`production`环境。

## 填充新环境

在`Puppet`主服务器上定义了多个环境后，需要使用已在生产环境中创建的`Puppet`模块和清单来填充这些新的搜索路径。在第 2 章的“版本控制您的模块”部分，我们的假设公司使用`Git`版本控制系统配置了`Puppet`模块。我们将扩展文件组织，并引入一种在`Puppet`环境之间管理和迁移更改的策略。

![image](img/sq.jpg) **注意** 如果您尚未安装`Git`并希望现在安装，请参考第 2 章中的`Git`安装信息。

我们将使用`Git`来确保我们的三个新环境：`main`（或生产环境）、`development`和`testing`，都获得一份与`production`环境相同的副本。版本控制系统还允许我们在必要时轻松地使这三个环境保持同步，同时也允许我们在尝试新更改时让它们发生分歧。具有相同模块和清单的三个环境，使我们能够在开发或测试环境中快速进行更改，而不会影响生产环境。如果满意，我们可以轻松地将更改合并到`production`环境中。

![image](img/sq.jpg) **注意** 许多有多个人员向`Puppet`配置提交更改的组织将从代码审查流程中受益。有关`Puppet`开发社区使用的代码审查流程的信息，请访问`https://github.com/puppetlabs/puppet/blob/master/CONTRIBUTING.md`。

在第 2 章中，我们将`/etc/puppet/modules`目录初始化为一个`Git`仓库。一旦存在`Git`仓库，就可以克隆一次或多次。一旦有多个克隆，任何仓库的更改都可以获取并合并到任何其他仓库。

### 创建克隆

现在，让我们为`development`和`testing`环境创建一个`/etc/puppet/modules` Git 仓库的克隆。

首先，需要创建必要的目录结构来包含清单 3-26 中的新模块搜索路径。

**清单 3-26. 创建 development 和 testing 环境**

```
$ cd /etc/puppet
$ mkdir –p environments/development
$ mkdir –p environments/testing
```

接下来，将您在第 2 章中创建的原始模块仓库克隆到开发环境中（清单 3-27）。

**清单 3-27. 复制代码**

```
$ cd /etc/puppet/environments/development
$ git clone ../../modules
Initialized empty Git repository in
/etc/puppet/environments/development/modules/.git/
```

此命令创建了一个新的 Git 仓库副本，称为“克隆”，并自动设置了一个对我们克隆来源仓库的引用。这个名为“origin”的引用指向了该仓库被克隆的原始仓库。实际上，原始仓库位于`production` Puppet 环境中，因此您可以添加另一个名称，以便在获取更新时更加清晰，如清单 3-28 所示。

**清单 3-28. 使用 Git 远程仓库**

```
$ cd /etc/puppet/environments/development/modules
$ git remote add production /etc/puppet/modules
$ git remote –v
production      /etc/puppet/modules (fetch)
production      /etc/puppet/modules (push)
```

如您所见，我们在开发环境的模块仓库中添加了一个指向生产环境模块仓库的远程引用。这个远程引用允许`Git`获取更改。

与您刚刚设置的开发环境类似，您还将在清单 3-29 中将生产环境模块克隆到测试环境中。

**清单 3-29. 将生产环境克隆到 testing 环境**

```
$ cd /etc/puppet/environments/testing
$ git clone ../../modules
Initialized empty Git repository in
/etc/puppet/environments/testing/modules/.git/
$ cd modules
$ git remote add production /etc/puppet/modules
$ git remote add development /etc/puppet/environments/development/modules
```

请注意，我们还将开发仓库作为远程仓库添加到了测试环境仓库中。这将允许您将开发仓库中所做的更改获取到测试仓库。

![image](img/sq.jpg) **提示** 如需了解关于使用环境和 Subversion（而非 Git）进行分支与合并策略的更多信息，请参阅 `http://projects.puppetlabs.com/projects/1/wiki/Branch_Testing`。

## 对开发环境进行更改

现在三个环境中都已填充相同的 Puppet 模块，您可以在不影响生产环境的情况下进行更改。我们将采用的基本工作流程是：先在开发分支编辑并提交更改。这模拟了从开发环境迁移到测试环境，最终进入生产环境的常见开发生命周期。

首先，我们在开发环境中运行 Puppet 代理来测试所做的更改。随后，如果开发环境中一切顺利，您可以将此更改合并到测试或生产环境中。

![image](img/sq.jpg) **提示** 在大型 Puppet 部署中，需要管理来自多个团队的更改时，通常会选择一部分主机针对测试环境运行。生产环境仓库会定期与测试环境进行同步。

我们将编辑第 2 章中创建的 `postfix` 配置文件模板，以此探索 Puppet 如何隔离我们创建的三个环境。我们将在 `development` 环境中编辑 `main.cf.erb` 文件，然后在此环境中运行 Puppet 代理以查看更改。随后，我们还将在尚未更改的 `production` 环境中运行 Puppet 代理，以确保所做的更改不会对其产生任何影响。

首先，使用您喜欢的文本编辑器编辑 `/etc/puppet/environments/development/modules/postfix/manifests/` 目录下的 `init.pp` 文件，并在文件最顶部添加新的一行，使其内容如清单 3-30 所示。

**清单 3-30** Puppet 代码中的语法错误

```
This is a syntax error, since it is clearly not puppet code.

class postfix {
  include postfix::install
  include postfix::config
  include postfix::service
}
```

顶部的这一行是错误内容，因为它只是纯英文语句，并非 Puppet 代码。

现在您已对开发环境进行了更改，Git 将通知您仓库状态已发生变化，如清单 3-31 所示。

**清单 3-31** 使用 `git` 查看状态

```
$ git status
# On branch master
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working
directory)
#
#       modified:   init.pp
#
no changes added to commit (use "git add" and/or "git commit -a")
```

Git 已注意到您对 `main.cf.erb` 文件进行了更改，并在 `modified` 行上告知了您。正如您在第 2 章中学到的，我们必须将工作目录中更改过的文件添加到索引，然后将索引提交到仓库。在执行此操作之前，您应再次确认要修改的行将包含在新提交中（清单 3-32）。

**清单 3-32** 使用 `git` 显示差异

```
$ git diff
diff --git a/postfix/manifests/init.pp b/postfix/manifests/init.pp
index 3331237..2be61e0 100644
--- a/postfix/manifests/init.pp
+++ b/postfix/manifests/init.pp
@@ -1,3 +1,4 @@
+This is a syntax error, since it is clearly not puppet code.

class postfix {
  include postfix::install
  include postfix::config
```

请注意以单个加号开头的行。这表明您已添加了一行，并且当我们提交更改时（如清单 3-33 中我们将使用 `git commit` 命令进行的操作），此新增内容将被记录。

**清单 3-33** 提交更改（签入）

```
$ git commit –a –m 'Updated postfix class’
[master 0fb0463] Updated postfix class
 1 files changed, 1 insertions(+), 1 deletions(-)
```

您已成功更改开发环境。但在我们的 `mailtest.example.com` 系统上测试更改之前，我们先回顾一下您在 Puppet master 上所做的环境配置更改。

- master 上的 `puppet.conf` 现在包含一个 `development` 和一个 `testing` 部分。

- Puppet master 进程已重启以激活对 `puppet.conf` 的更改。

- 您在开发环境和测试环境中更新了 `modulepath` 和 `manifest` 参数。

您将模块 VCS 仓库克隆到 `/etc/puppet/environments/{testing,development}/modules`。

- 您更新了 `postfix` 模块并将更改提交到开发仓库。

## 使用 Puppet Agent 测试新环境

既然您已经在 Puppet master 系统上配置了多个环境，并对开发环境进行了更改，那么您就能够使用 Puppet agent 测试此更改。要告诉 Puppet 使用 production 之外的环境，请使用 `environment` 配置参数或命令行选项：

```
# puppet agent --noop --test --environment=testing
```

![image](img/sq.jpg) **提示** 在 Puppet 3.0 及更早版本中，节点上的 Puppet 配置决定了该节点使用的环境。Puppet master 不直接控制计算机连接哪个环境。在问题#2834 解决后，这一点可能会改变；请关注 `http://projects.puppetlabs.com/issues/2834` 以获取最新信息。如果您希望从 Puppet master 管理环境，我们建议让 Puppet 管理节点的 `puppet.conf` 文件，并在管理的配置文件中指定 environment 参数。问题解决后，将可以使用外部节点分类器或 Puppet master 来设置环境。

在测试环境中对 `mailtest.example.com` 运行 Puppet agent，应产生与在生产环境中运行 agent 相同的结果。

![image](img/sq.jpg) **提示** 我们建议养成使用 `--noop` 命令行选项测试 Puppet 更改的习惯。如第 1 章所述，`--noop` 选项告诉 Puppet 检查系统当前状态与配置目录是否一致，但它不会管理节点上的资源。这提供了一种安全的方法来确定 Puppet 是否会进行更改。这也是 Puppet 的一个独特功能，其他工具不具备。

您可以通过简单地移除 `environment` 命令行选项来在生产环境和测试环境之间切换。默认环境是 `production`（在 `puppet.conf` 文件的 `main` 部分中定义）；因此，您只需不指定环境即可切换回 `production` 环境：

```
# puppet agent --noop --test
```

请注意，在两个环境之间切换时，没有资源发生变化。这是因为 `testing` 环境是 `production` 环境的一个克隆，并且您没有对这两个环境中的任何一个进行任何更改。但在上一节中，您对 `development` 环境中的 `postfix` 模块进行了更改，我们预计 Puppet agent 会使用此更改更新 `postfix` 的 `main.cf` 配置文件。

让我们在列表 3-34 中检查一下 `development` 环境。

***列表 3-34***。 在 `development` 环境中测试更改

```
# puppet agent --noop --test --environment=development
err: Could not retrieve catalog from remote server: Error 400 on SERVER:
Error: Syntax error at 'is' at /etc/puppet/environments/development/modules/postfix/manifests/init.pp:1 on
 node mailtest.example.com/config.pp:17

warning: Not using cache on failed catalog
err: Could not retrieve catalog; skipping run
```

与我们运行 Puppet agent 的 `testing` 和 `production` 环境不同，在 `development` 环境中这次运行导致了错误。实际上，错误如此严重，以至于我们甚至没有从 Puppet master 收到有效的配置目录。发生了什么？

请注意，Puppet master 返回的错误消息提供了清单中发生错误的准确行号。Puppet 解析器被我们写在 `postfix init.pp` 类开头的无意义内容卡住了。如果我们针对生产环境运行 Puppet agent，可以在列表 3-35 中看到一切仍然正常。

***列表 3-35***。 验证 `production` 环境稳定

```
# puppet agent --test --noop
...
notice: Finished catalog run in 0.68 seconds
```

让我们回去通过删除开头的无意义内容来修复 `postfix` 类的问题。如您在列表 3-36 中所见，我们修复了文件第一行的问题。

***列表 3-36***。 修复的 Git diff

```
diff --git a/postfix/manifests/init.pp b/postfix/manifests/init.pp
index 3331237..241b4bb 100644
--- a/postfix/manifests/init.pp
+++ b/postfix/manifests/init.pp
@@ -1,3 +1,4 @@
+#The main postfix class

class postfix {
  include postfix::install
  include postfix::config
  include postfix::service
```

这个 `git` 输出显示我们将第一行改为了一个文档注释。

现在，当我们在 `development` 环境中运行 Puppet agent 时，不再收到错误：

```
# puppet agent --test --noop --environment=development
```

这个验证步骤使我们能够进行更改并在隔离的环境中进行测试，而不会影响其 agent 在`production`环境中运行的 Puppet 节点。既然您确信我们的更改不会破坏`production`，您可以提交更改，如列表 3-37 所示。

***列表 3-37***。 提交更改到`git`

```
$  git add
/etc/puppet/environments/development/modules/postfix/manifests/init.pp
$ git commit -m 'Addeddocs comment to postfix class..'
Created commit d69bc30: Added docs comment to postfix class.
 1 files changed, 2 insertions(+), 1 deletions(-)
```

在下一节中，我们研究将这样的更改合并到`testing`和`production`环境的工作流。此工作流帮助开发者和系统管理员团队在通过使用 Puppet 环境对系统进行更改的同时协同工作，而不影响生产系统。

## 环境分支与合并

如前一节所示，在 Puppet 中配置多个环境需要三件事：

- 修改 Puppet master 上的 Puppet 配置文件

- 填充`modulepath`中指定的目录

- 在每个目录中维护一个版本控制工作副本

版本控制系统的一个关键好处是能够管理和组织一群人的贡献。在本节中，我们将探讨一组人如何使用 Puppet 环境、版本控制以及*分支*的概念来有效地协调和管理他们对配置系统的更改。分支是仓库中共享共同历史的独立开发线。分支可以是我们的`development`环境的一个副本，并对其进行了更改；它与`development`环境共享共同历史，但也有自己的历史。分支允许多个人维护环境的副本，独立工作，并可能在分支之间合并更改，或合并回主开发线。

# 深入探讨我们的假设公司

以我们假设的公司为例，设想我们有一个由系统管理员、开发人员和运维人员组成的三人小组。在本练习中，我们将探讨这个团队如何高效地进行修改，使这些修改互不影响、能够合并到主开发与测试分支中，并最终部署到生产基础设施上。

## 搭建中央仓库

在小团队能够协同工作之前，你需要对版本控制系统做一些微调。`Git` 与其他版本控制系统（如 `Subversion`）的不同之处在于，每个仓库都是独立且完整的，无需从中央仓库检出。然而，在团队协作时，建立一个集中存储变更追踪的中心位置会非常方便。

在本节中，你将把 `/etc/puppet/modules` 仓库克隆到 `/var/lib/puppet/git/modules.git`，并将此位置用作“中央”仓库。这仅仅是约定上的中央仓库；从技术上讲，这个仓库与本章中我们一直使用的其他 `Git` 仓库并无区别。一旦你指定了中央仓库的位置，所有人都将克隆这个仓库，并将他们的变更提交回去以供审查和测试。下面我们就来走一遍流程。在 `Puppet` 主服务器上使用裸 `Git` 仓库并非生产环境的最佳选择。建议使用诸如 `Gitolite` 这样的 `Git` 服务器。不过，裸 `Git` 仓库已经包含了使用 `Puppet` 演示迭代开发流程所需的所有核心要素。

### 为模块创建裸仓库

首先，你需要创建一个包含 `Puppet` 模块的“裸”仓库（清单 3-38）。`Git` 中的裸仓库是一个包含提交历史但没有工作副本的仓库。我们创建裸仓库是为了确保文件不会在中央位置被意外直接修改。所有修改必须通过推送到此位置的提交来完成。我们将以 `Puppet` 用户（通常以 `puppet` 身份运行）的身份执行这些步骤，以确保不同用户修改仓库时文件权限和所有权保持一致。

***清单 3-38***。为 `Git` 创建中央仓库

```
$ cd /var/lib/puppet

$ mkdir git

$ chown puppet:puppet git

$ sudo -H -u puppet -s

$ cd /var/lib/puppet/git

$ git clone --bare /etc/puppet/modules modules.git

初始化 /var/lib/puppet/git/modules.git/ 中的空 Git 仓库
```

![image](img/sq.jpg) **注意** 我们建议将中央版本控制仓库初始存储在 `Puppet` 用户的主目录中。不同系统可能有所不同，在你的平台上可能不是 `/var/lib/puppet`。

## 进行个人修改

有了中央仓库后，小组中的每个人就可以检出自己的私人副本进行工作了。我们建议他们在自己的主目录中进行。修改将在此完成，并提交到中央仓库以供审查。

在管理员较少的小型环境中，特别是人员仍在熟悉 `Puppet` 和 `Git` 的测试环境中，可以执行上述工作流。其基本流程如下：

1.  从中央仓库克隆 `Puppet` 仓库。
2.  进行修改，然后将测试分支推送到中央仓库。
3.  切换到开发环境目录，从中央仓库检出该分支。
4.  在测试机器上运行 `puppet --test --environment=development`。
5.  重复步骤 2-4，直到生成良好的代码。
6.  在本地克隆中将分支合并到 `master`，然后推送到中央仓库。
7.  切换到 `production` 环境目录，检出 `master` 分支。

![image](img/sq.jpg) **提示** 为防止拼写错误被接受到仓库中，建议在版本控制系统中将 `puppet parser validate` 作为预提交钩子执行。大多数版本控制系统支持通过钩子脚本来接受或拒绝提交。如果你使用 `Subversion` 或 `Git`，可以在 `http://projects.puppetlabs.com/projects/1/wiki/Puppet_Version_Control` 上找到预提交钩子示例。此时也可以运行 `puppet-lint` 命令。

## 使用 Git 分支实现动态 Puppet 环境

`Puppet` 环境是快速测试 `Puppet` 代码变更的强大工具。有一种方法可以通过版本控制系统中的后接收钩子动态创建它们。后接收钩子是一个简单的程序或 shell 脚本，在 `Git` 服务器成功推送后运行。由此衍生出一个新的工作流：

1.  从中央仓库克隆 `puppet` 仓库。
2.  进行修改，然后将名为 `feature1` 的测试分支推送到服务器。
3.  `Git` 服务器触发一个后接收钩子，执行以下操作：
    1.  创建新目录 `/etc/puppet/environments/feature1`。
    2.  在 `feature1` 目录中执行 `Git` 克隆中央仓库的操作。
    3.  检出 `feature1` 分支。
4.  前往测试机器并执行 `puppet --test --environment=feature1`。
5.  重复步骤 2–4，直到生成良好的代码。
6.  将 `feature1` 分支合并到 `master`，并推送到 `Git` 服务器。
7.  `Git` 服务器再次触发同一个后接收钩子，此时钩子检测到正在更新某个环境，仅执行更新操作。

这个工作流与之前的工作流非常相似，但环境的创建由脚本完成。关键的优化在于，所有非 `master`/`production` 的 `Git` 分支都是测试分支。无需花时间将代码库移动到测试环境中；一旦推送，代码会自动放入测试环境。`Git` 钩子足够智能，能够判断何时创建新环境、何时更新环境以及何时删除不再需要的环境。这意味着现代编码中的分支、开发、测试和合并模型可以在你的 `Puppet` 代码仓库中充分发挥作用。手动测试环境的工作流程繁琐且容易出错，而动态 `Git` 环境全部自动创建，并通过经过实验验证的程序化代码运行。

配置此功能的第一步是进一步修改 `Puppet` 主服务器的 `puppet.conf` 文件，使其如清单 3-39 所示。现在可以安全地移除 `[production]` 节。

***清单 3-39***。在 `puppet.conf` 中设置动态环境

```
[main]

 modulepath=/etc/puppet/environments/$environment/modules/

 manifest=/etc/puppet/environments/$environment/manifests/site.pp
```

这里我们使用了`$environment`变量，它会展开为环境名称。由于我们在`environments`目录下有一个`Puppet`仓库的克隆，因此这可以完美运行。`production`环境是默认环境，也是未做特殊配置的节点默认签入的环境。这意味着你应该将`Git`仓库的`master`分支命名为`production`。为此，请导航到`Git`服务器上裸仓库的顶级目录，并按照清单 3-40 进行修改。

***清单 3-40***。将中央仓库的默认分支设置为`production`

```
root@pro-puppet:puppet.git# ls

HEAD            config          hooks           info            objects         packed-refs     refs

root@pro-puppet4:∼# cat HEAD

ref: refs/heads/master

root@pro-puppet4:∼# echo "ref: refs/heads/production" > HEAD

root@pro-puppet4:∼# cat HEAD

ref: refs/heads/production
```

此修改将使新的克隆和拉取默认使用`production`分支。

如果您正在使用 Hiera 和 YAML 后端（其配置和使用将在第 12 章介绍），那么您就需要做出选择。在某些情况下，您可能希望为所有环境设置一个 Hiera 目录；而在其他情况下，您可能希望为每个环境设置独立的 Hiera 目录。对于后者，通常的做法是在 Puppet 清单 Git 仓库中创建一个`data`目录。实现这一策略有多种方法。最直接的方法是将 Hiera YAML 文件存放在 Git 仓库中名为`data`的目录下。其他常用（但更复杂）的方法包括使用第二个仅用于 Hiera 文件的 Git 仓库，并利用`git subtree`或`git submodule`将其附加到 Puppet 清单 Git 仓库中。在本示例中，我们假设您使用的是直接存放在 Puppet 清单 Git 仓库中的 Hiera 文件。`hiera.yaml`配置与`puppet.conf`配置非常相似，如清单 3-41 所示。

**清单 3-41.** *用于动态环境的 Hiera 配置*

```
:backends:

  - yaml

  - file

:hierarchy:

  - environments/%{::environment}/data/fqdn/%{::fqdn}

  - environments/%{::environment}/data/osfamily/%{::osfamily}/common

  - environments/%{::environment}/data/common

:yaml:

  :datadir: /etc/puppet/

:file:

  :datadir: /etc/puppet/
```

Hiera 配置的更多细节将在第 12 章中介绍。

## Git 钩子

我们需要创建一个`post-receive`钩子。波特兰州立大学的计算机行动团队（CAT）是 Git 动态环境原始实现的开发者。他们在 GitHub 上提供了一个由两个组件组成的钩子供任何人使用。一个小的 Shell 脚本作为`post-receive`钩子，通过 SSH 登录到 Puppet 主服务器，以运行钩子的第二个组件。我们需要在两个方向上设置`ssh-key auth`。Git 服务器上的 Git 用户需要能够以 Puppet 用户的身份`ssh`到 Puppet 主服务器，而 Puppet 主服务器上的 Puppet 用户需要对 Puppet 清单 Git 仓库的所有分支具有读取权限。完成这些设置后，让我们安装清单 3-42 中的双组件钩子。

**清单 3-42.** *安装 Puppet 钩子*

```
root@pro-puppet:∼# cd /tmp/

root@pro-puppet:/tmp# git clone https://github.com/pdxcat/puppet-sync.git

root@pro-puppet:/tmp# ls

puppet-sync

root@pro-puppet:/tmp# cd puppet-sync/

root@pro-puppet:/tmp/puppet-sync# ls

README.textile  extra  post-receive  puppet-sync

root@pro-puppet:/tmp/puppet-sync# cd ∼git/repositories/puppet.git

root@pro-puppet:∼git/repositories/puppet.git# ls

HEAD            config          hooks           info            objects         packed-refs     refs

root@pro-puppet:∼git/repositories/puppet.git# cp /tmp/puppet-sync/post-receive hooks/post-receive

root@pro-puppet:∼git/repositories/puppet.git# scp puppet-sync puppet@puppemaster:/usr/local/bin/puppet-sync
```

所有文件就位后，重新启动 Puppet 主服务器以重新读取`puppet.conf`，并尝试在清单 3-43 中推送一个测试分支。

**清单 3-43.** *测试 Puppet 钩子*

```
dev@machine:∼/puppet$ ls

data            extras          manifests       modules

dev@machine:∼/puppet$ git co -b testing_environment

Switched to a new branch 'testing_environment'

dev@machine:∼/puppet$ git push origin testing_environment

Total 0 (delta 0), reused 0 (delta 0)

remote: Trying puppet@puppetmaster

remote: .----------------------------------------------- PuppetSync ---

remote: | Host        : promaster.example.com

remote: | Branch      : testing_environment

remote: | Deploy To   : /etc/puppet/environments/testing_environment

remote: | Repository  : git@gitserver.example.com:puppet.git

remote: `--------------------------------------------------------------
```

如果一切顺利，您可以对着这个新环境运行 Puppet，如清单 3-44 所示。

**清单 3-44.** *使用 Puppet 客户端测试动态环境*

```
root@pro-puppet-client# puppet agent --test --environment=testing_environment

Info: Retrieving plugin

Info: Loading facts in ...

....

Info: Caching catalog for pro-puppet-client.example.com

Info: Applying configuration version '1367388457'

Notice: Finished catalog run in 19.36 seconds
```

一个常见错误是在测试一个不存在的环境时显示的，如清单 3-45 所示。

**清单 3-45.** *当客户端连接到一个不存在的环境时 Puppet 给出的错误*

```
root@pro-puppet-client# puppet agent --test --environment=testing_environ

Info: Retrieving plugin

Error: /File[/var/lib/puppet/lib]: Could not evaluate: Could not retrieve information from
```


environment `testing_environ` source(s) `puppet://puppetmaster.example.com/plugins`

Notice: `/File[/var/lib/puppet/lib/puppet]`: Dependency `/File[/var/lib/puppet/lib]` has failures: true

Warning: `/File[/var/lib/puppet/lib/puppet]`: Skipping because of failed dependencies

Notice: `/File[/var/lib/puppet/lib/puppet/provider]`: Dependency `/File[/var/lib/puppet/lib]` has failures: true

Warning: `/File[/var/lib/puppet/lib/puppet/provider]`: Skipping because of failed dependencies

Notice: `/File[/var/lib/puppet/lib/puppet/provider/database_user]`: Dependency `/File[/var/lib/puppet/lib]` has failures: true

Warning: `/File[/var/lib/puppet/lib/puppet/provider/database_user]`: Skipping because of failed dependencies

Notice: `/File[/var/lib/puppet/lib/puppet/provider/database_user/mysql.rb]`: Dependency `/File[/var/lib/puppet/lib]` has failures: true


您应该学会识别这个错误，因为它既常见又不易察觉。

一旦 Git 动态环境方法就位，您和您的团队就可以进行分支和合并操作了。将经过测试的代码投入生产环境，只需将一个测试分支合并到生产分支，然后推送到 Git 服务器即可。PuppetSync 甚至足够智能，可以处理强制推送和变基操作！

## 总结

您已经了解了 Puppet 环境如何使贡献者团队高效地工作。Puppet 环境结合现代的版本控制系统，使团队能够同时并行地进行更改，而不会互相干扰。单个团队成员进行更改的流程总结如下：

1. 在本地主题分支中开发更改。
2. 针对主分支进行变基，以移除任何不必要的提交。
3. 将主题分支发布到中央仓库，创建一个动态环境。
4. 使用 `puppet agent --test --environment` 测试更改。
5. 合并到生产分支并推送；代码现已上线！

## 资源

* Debian 稳定版、测试版、不稳定版发布和发行版：
  `http://www.debian.org/doc/FAQ/ch-ftparchives.en.html`
* Puppet Labs 环境精选文档：
  `http://docs.puppetlabs.com/guides/environment.html`

# 第 4 章

![image](img/frontdot.jpg)

# 扩展 Puppet

你已经看到，使用默认配置在少量节点上启动并运行 `puppet` 代理和主控仅需极少量工作。然而，要将 Puppet 扩展到处理数百个节点，则是一项复杂得多的任务。但许多安装场景已成功使用 Puppet 管理着数百、数千乃至数万个节点。本章中，我们将介绍许多经过验证的用于扩展 Puppet 的策略。

-   你将了解如何通过 Apache 网络服务器，让单个 `puppet` 主控系统处理数百个节点。
-   我们还将演示如何配置多个 `puppet` 主控系统，通过负载均衡器处理数千个节点。
-   自始至终，我们会提出一系列建议，帮助你避免与性能和可扩展性相关的常见陷阱。
-   我们将演示一种无主控的 Puppet 配置。在这种配置中，每个节点都拥有 `puppet` 代码的完整检出，并通过 `cron` 在本地运行 `puppet apply`。这种方法可实现无限扩展和冗余；节点不再共享任何单一瓶颈。
-   最后，你将学习如何衡量 `puppet` 主控基础设施的性能，以便判断何时需要增加容量。我们还会提供两个小型脚本来避免“惊群效应”并衡量目录编译时间。

不过，首先我们需要回顾一下在此过程中将面临的一些挑战。

## 识别挑战

在本书前面部分，你已经了解了一点 Puppet 的客户端-服务器配置，以及使用 SSL 来保护代理和主控之间连接的知识。Puppet 使用 SSL，具体来说是 HTTPS 协议进行通信。因此，当我们在扩展 Puppet 时，实际上是在扩展一个网络服务，其中许多问题（及解决方案）与传统网络扩展问题重叠。因此，在扩展 Puppet 时，我们需要应对以下两个挑战：

-   扩展传输层
-   扩展 SSL

第一个挑战要求我们提高性能并增加主控与代理之间可能连接的数量。第二个挑战要求我们对用于保护主控与代理之间连接的 SSL 证书实施良好管理。这两个挑战都需要改变 Puppet 的开箱即用配置。

在第 1 章中，我们使用 `puppet master` 命令启动了 Puppet 主控。默认的 Puppet 主控配置使用的是基于 Ruby 的 Webrick HTTP 服务器。Puppet 附带 Webrick 是为了省去设置像 Apache 这样的网络服务器来处理 HTTPS 请求的步骤。虽然 Webrick 服务器提供了快速简便的测试环境，但它不是一个可扩展的解决方案，只应用于评估、测试和开发 Puppet 安装。在生产环境中，需要像 Apache 或 Nginx 这样更健壮的网络服务器来处理客户端的请求数量。因此，扩展 Puppet 的首要任务是替换默认的 Webrick HTTP 服务器。在下一节中，我们首先在单个 `puppet` 主控系统上用 Apache 网络服务器替换 Webrick，然后展示如何将这一策略扩展到运行在负载均衡器后面的多个 `puppet` 主控系统。

对 Puppet 开箱即用配置的第二个改变是管理 SSL 证书。Puppet 使用 SSL 证书来保护代理和主控之间的连接。Puppet 主控会存储每一份已签发证书的副本以及一个证书吊销列表。这些信息需要在 Puppet 工作节点之间保持同步。因此，结合代理和主控之间的传输机制，我们将探讨在可扩展的 Puppet 部署中处理 SSL 证书的两种主要选项：

-   使用单个证书颁发机构 (CA) Puppet 主控
-   在多个 Puppet 主控之间分发同一个 CA

## 结合 Apache 与 Passenger 运行 Puppet 主控

我们将演示的第一个扩展示例是 Apache 网络服务器与一个名为 Phusion Passenger 的模块的组合。这个模块也被称为 `mod_rails`、`mod_passenger` 或简称 Passenger。Passenger 是一个 Apache 模块，允许嵌入 Ruby 应用程序，类似于 `mod_php` 或 `mod_perl` 允许嵌入 PHP 和 Perl 应用程序。Passenger 模块不是 Apache 网络服务器附带的标准模块，因此必须单独安装。Passenger 可作为 RubyGem 包获取，也可以从 `http://www.modrails.com/` 下载并安装。在某些发行版中，Passenger 可能可通过软件包获取。我们将深入讨论 Passenger 的安装。

对于拥有 1000 到 2000 个 Puppet 管理节点的网络，一个在 Apache 和 Passenger 内运行的单个 `puppet` 主控系统通常就足够了。在本章稍后部分，我们将研究如何运行多个 `puppet` 主控系统，以提供高可用性或支持更大数量的 Puppet 管理节点。这些更复杂的配置都将建立在我们此处介绍的基本 Apache 和 Passenger 配置之上。我们还将基于第 2 章中创建的 Puppet 主控配置以及第 3 章中引入的环境结构进行构建。

首先，你需要安装 Apache 和 Passenger，然后配置 Apache 以处理 Puppet 代理的 SSL 认证和验证，最后将 Apache 连接到 `puppet` 主控，并确保一切按预期工作。

在我们扩展 Puppet 的过程中，区分前端 HTTP 请求处理器和后端 Puppet 主控工作进程这两个概念非常重要。前端请求处理器负责接受来自 Puppet 代理的 TCP 连接，选择适当的后端工作进程，将请求路由给该工作进程，接受响应，最后将响应返回给 Puppet 代理。前端请求处理器和后端工作进程之间的这种区分，是扩展网络服务时的一个常见概念。

### 安装 Apache 和 Passenger

首先，你需要安装 Apache 和 Passenger。这两者都相对简单且易于设置。

#### 在 Debian/Ubuntu LTS 上安装 Apache 和 Passenger

在 Debian/Ubuntu 上安装 Puppet 主控非常简单，因为 Puppet Labs 从其 `apt.puppetlabs.com` 仓库提供了一个包来完成所有工作。

首先，按照第 1 章中的描述设置 `apt.puppetlabs.com` 仓库。其次，安装 `puppetlabs-passenger` 包：

```
root@pro-puppet-master:∼# apt-get install puppetmaster-passenger
```

这将安装所有依赖项并设置好你的 Puppet 主控。你可以将之前章节中的模块和清单复制到 `/etc/puppet` 目录下。该包通过检测机器的完全限定域名 (FQDN) 为你创建了一个证书颁发机构，并启动了服务。有点令人困惑的是，Puppet 主控是通过 `apache2` 服务来控制的。因此，例如重启 Puppet 主控的命令如下：

```
root@pro-puppet-master:∼# service apache2 restart
```

![图片](img/sq.jpg) **注意** 当你在 Puppet 主控上吊销一个证书时，需要重启 Apache 才会生效。这是因为 Apache 只在启动时读取 CRL（证书吊销列表）文件。在调试 Puppet 工具链中任何地方的证书和 SSL 错误时，频繁重启 Apache 是一个好习惯，因为它会进行大量的证书缓存。

如果适用，禁用 Webrick 服务器：

```
root@pro-puppet-master-ubuntu:∼# update-rc.d -f puppetmaster remove
```

#### 在 Enterprise Linux 上安装 Apache 和 Passenger

预编译的 Passenger 软件包可能并不适用于您的平台，因此配置过程会稍显复杂。本节将介绍如何在企业级 Linux 系统（如 CentOS、RedHat Enterprise Linux 和 Oracle Enterprise Linux）上安装 Apache 和 Passenger。

首先，按照第 1 章所述，安装 Puppet Labs 的 `yum` 仓库。然后安装 `puppet-server` 软件包。接着运行一次 `puppet-master` 以生成所有必要的证书。最后禁用 Puppet Webrick 服务器。代码清单 4-1 总结了这一安装顺序。

**代码清单 4-1**. 在企业级 Linux 上初始设置 Puppet 主服务器

```
[root@pro-puppet-master-centos ∼]# yum install puppet-server

[root@pro-puppet-master-centos ∼]# puppet master

[root@pro-puppet-master-centos ∼]# pgrep -lf puppet

725 /usr/bin/ruby /usr/bin/puppet master

[root@pro-puppet-master-centos ∼]# ls /etc/init.d/puppet*

puppet        puppetmaster  puppetqueue

[root@pro-puppet-master-centos ∼]# /etc/init.d/puppet stop

Stopping puppet agent:                                     [FAILED]

[root@pro-puppet-master-centos ∼]# /etc/init.d/puppetmaster stop

Stopping puppetmaster:                                     [  OK  ]

[root@pro-puppet-master-centos ∼]# /etc/init.d/puppetqueue stop

Stopping puppet queue:                                     [FAILED]

[root@pro-puppet-master-centos ∼]# chkconfig puppetmaster off
```

![image](img/sq.jpg) **注意** 输出中的 `failed` 消息仅表示这些服务最初是关闭状态。在此处关闭它们只是为了向读者清晰地展示。Puppet Queue 是遗留组件，应始终保持关闭状态。

在代码清单 4-1 中，我们使用 `yum` 命令确保安装了 Apache 和 Apache SSL 库。同时确保 Apache 服务当前未运行。下一步是获取 Passenger，它作为一个可加载到 Apache 的模块实现，类似于 `mod_ssl` 或 `mod_perl`。代码清单 4-2 展示了具体步骤。

**代码清单 4-2**. 在企业级 Linux 上安装 Apache

```
[root@pro-puppet-master-centos ∼]# puppet resource package httpd ensure=present

Notice: /Package[httpd]/ensure: created

package { 'httpd':

  ensure => '2.2.15-28.el6.centos',

}

[root@pro-puppet-master-centos ∼]# puppet resource package mod_ssl ensure=present

Notice: /Package[mod_ssl]/ensure: created

package { 'mod_ssl':

  ensure => '2.2.15-28.el6.centos',

}

[root@pro-puppet-master-centos ∼]# puppet resource service httpd ensure=stopped

service { 'httpd':

  ensure => 'stopped',

}
```

为了在企业级 Linux 系统上安装 Passenger，我们需要通过 RubyGems 进行安装。这并不是安装 Passenger 的唯一方法，但却是目前推荐的方法。首先从软件包安装 RubyRems，如代码清单 4-3 所示。

**代码清单 4-3**. 安装 `rubygems`、`rack` 和 `passenger` 软件包

```
[root@pro-puppet-master-centos ∼]# puppet resource package rubygems ensure=present

package { 'rubygems':

  ensure => '1.3.7-1.el6',

}

[root@pro-puppet-master-centos ∼]# puppet resource package rack ensure=present provider=gem

Notice: /Package[rack]/ensure: created

package { 'rack':

  ensure => ['1.5.2'],

}

[root@pro-puppet-master-centos ∼]# puppet resource package passenger ensure=present provider=gem

Notice: /Package[passenger]/ensure: created

package { 'passenger':

  ensure => ['4.0.5'],

}
```

![image](img/sq.jpg) **注意** 在代码清单 4-3 中，我们为 `puppet resource` 命令添加了另一个参数：使用 `gem` 提供程序从 RubyGems 安装软件包。选择使用哪个提供程序是 Puppet 非常强大的功能之一，也是使其区别于其他工具的特性之一。在大多数系统上，提供程序的选择是自动的；也就是说，Puppet 默认会在 RedHat 系统上使用 `yum` 提供程序，但如果你想从 RubyGems 安装一个 gem，则必须手动指定要使用的提供程序。所有主流动态语言的软件包存档都有相应的软件包提供程序：例如 Python 的 `pip`，Perl 的 `CPAN`。Puppet Forge 上有一些模块为 Puppet 提供了对 NPM 提供程序的支持。提供程序的选择也适用于其他类型；例如，用户类型可以通过默认的 `useradd` 管理，或者通过 LDAP 管理。使用 `gem` 提供程序有一些注意事项，即在通过系统软件包（或通过其他方式（如 RVM 或源码）将可用的 `gem` 二进制文件放入路径）安装 `rubygems` 软件包之前，该提供程序无法正常工作。

从 Gems 安装需要我们编译并安装实际的 Apache 模块。RubyGem 包含一个脚本，可以非常简单地完成此操作：

```
[root@pro-puppet-master-centos ∼]# passenger-install-apache2-module
```

`passenger-install-apache2-module` 脚本的输出很长，此处已省略。该脚本非常友好，并且乐意建议安装额外的软件包以启用正确的编译。有关使用 RubyGems 安装 Passenger 的更多信息和故障排除提示，请参阅：

```
http://www.modrails.com/documentation/Users%20guide%20Apache.html
```

通常，安装 Passenger 依赖项基本上归结为以下命令：

```
[root@pro-puppet-master-centos ∼]# yum install curl-devel ruby-devel httpd-devel apr-devel apr-util-devel
```

![image](img/sq.jpg) **提示** 有关已知可与 Puppet 配合使用的 Passenger 版本（以及更新的安装文档）的最新信息，请在线访问 `http://docs.puppetlabs.com/guides/passenger.html`。

## 配置 Apache 和 Passenger

再次提醒，如果你还没有这样做，请确保至少启动了一次 Puppet 主服务器，以创建你将配置 Apache 使用的 SSL 证书。然后，Apache 将验证 Puppet 代理证书是否由生成的 Puppet CA 签名，并提供一个证书供 Puppet 代理用来验证服务器的真实性。一旦 SSL 证书就位，通过启用 Passenger 模块并为 Puppet 主服务器服务创建一个 Apache 虚拟主机来配置 Apache。该虚拟主机配置 Apache 监听 TCP 端口 8140，并使用 SSL 和使用为 Puppet 主服务器生成的证书加密所有流量。该虚拟主机还配置 Passenger 使用系统的 Ruby 解释器，并提供名为 `config.ru` 的 Rack 配置文件的路径（代码清单 4-4）。

**代码清单 4-4**. Apache Passenger 和 Puppet 主服务器 vhost 示例配置文件

```
[root@pro-puppet-master-centos ∼]# cat /etc/httpd/conf.d/passenger.conf

LoadModule passenger_module /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10/buildout/apache2/mod_passenger.so

PassengerRoot /usr/lib/ruby/gems/1.8/gems/passenger-4.0.10

PassengerRuby /usr/bin/ruby
```