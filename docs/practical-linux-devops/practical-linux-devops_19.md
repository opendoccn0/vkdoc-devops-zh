# 版权声明：2022，约翰·亚当斯

```ruby
if platform?('ubuntu') ➊
%w(perl libnet-ssleay-perl openssl libauthen-pam-perl libpam-runtime libio-pty-perl apt-show-versions python unzip).each do |pkg| ➋
package pkg do
action :install
end
end
remote_file '/root/webmin_1.994.deb' do ➌
source 'http://prdownloads.sourceforge.net/webadmin/webmin_1.994_all.deb'
owner 'root'
group 'root'
mode '0755'
action :create_if_missing
end
dpkg_package 'webin' do ➍
source '/root/webmin_1.994.deb'
action :install
end
bash 'append-trusted-ips' do ➎
user 'root'
code > /etc/webmin/miniserv.conf
EOF
notifies :restart, 'service[webmin]', :immediately
not_if 'grep -q "allow=10.128.1.0/24 LOCAL" /etc/webmin/miniserv.conf'
end
service 'webmin' do ➏
supports status: true
action [:enable, :restart]
end
end
```

清单 9-1：在 Ubuntu 节点上安装和配置 Webmin 的 Chef 烹饪手册

本示例烹饪手册从平台检查 ➊ 开始，该检查仅会将后续配置应用于运行 Ubuntu 操作系统的节点。Chef 包含数十种平台*类型*，因此你可以针对不同平台包含不同的逻辑步骤。查看 [`https://docs.chef.io/infra_language/checking_platforms/`](https://docs.chef.io/infra_language/checking_platforms/) 以了解所有类型。

Webmin 需要安装一系列先决条件才能运行 ➋。此部分定义了必需的 Ubuntu/Debian 软件包（`%w` 告诉它将每个独立的单词分割成一个名为 `pkg` 的数组），并且 `package` 资源会安装每个软件包的最新版本。为了安装 Webmin 软件包，烹饪手册使用 `remote_file` 资源 ➌ 下载它并将其放置在本地 `/root/` 目录中。下一步使用 `dpkg_package` 资源来安装它 ➍。

> **注意**  
> 包含你想要安装的软件包的特定版本是一种良好的 DevOps 实践，但为了简化示例，我省略了这些版本。

为了进一步保护 Webmin 服务器的安全，设置允许的子网可以阻止来自 DevOps 实验室网络之外的访问。即使你的实验室网络无法被外部世界访问，这也是一个很好的安全步骤。在步骤 ➎ 中，使用 `bash` 资源，如果该行尚不存在，则在 Webmin 配置文件 `/etc/webmin/miniserv.conf` 中追加一行。此配置同时允许 `10.128.1.0/24` 和 `LOCAL` IP `127.0.0.1`。

最后一步是启用并启动 Webmin 服务 ➏。此部分也在 `append-trusted-ips` 部分中被引用，该部分使用 `notifies :restart, 'service[webmin]', :immediately`，以便如果目标服务器上此配置行发生更改，服务器将重启 Webmin 服务。

## 使用 Chef 部署 Webmin

完成烹饪手册和配置文件后，就可以将此配置应用于节点了。以下示例针对一个名为 *ubuntu04.devops.lab* 的节点。你将再次使用临时 `chef-run` 命令，该命令将在应用配置之前在目标节点上安装 Chef 客户端。此命令假定你对 *ubuntu04* 节点拥有 root SSH 登录权限：

```bash
$ chef-run ssh://root@ubuntu04.devops.lab root -i ~/.ssh/id_rsa
```

## 验证你的 Webmin 安装

检查 Webmin 是否在此第二服务器上运行的最快方法是使用端口 10000 登录，例如 [`https://ubuntu04.devops.lab:10000`](https://ubuntu04.devops.lab:10000)。但是，你也可以使用 Chef 通过创建一个为你执行此操作的 InSpec 配置文件来验证设置。

正如你之前所见，Chef InSpec 是一个命令行工具，可用于远程验证 Linux、Windows 或 macOS 系统，而无需在其上安装代理。稍后，你将使用它通过 Linux 基线配置文件扫描系统，该配置文件测试系统的强化和安全性。

对于此步骤，使用 Chef Workstation 内置生成器创建一个 InSpec 配置文件来测试你的 Webmin 配置。使用与第 8 章中相同的系统路径，操作如下所示：

```bash
$ cd ~/chef-repo/cookbooks/webmin/compliance/profiles
$ inspec init profile webmin
```

你的 *webmin* 配置文件将包含一个单独的 *控制项*，其中包含四个 `describe` 资源来验证你的配置。将主默认配置文件从 `example.rb` 重命名为 `default.rb`，并添加清单 9-2 中所示的内容。

```ruby
control 'webmin' do ➊
impact 0.7
title 'Webmin installed'
desc 'Ensure Webmin is installed'
describe package('webmin') do ➋
it { should be_installed }
its('version') { should cmp '1.994' }
end
describe port(10000) do ➌
it { should be_listening }
end
describe file('/etc/webmin/miniserv.conf') do ➍
it { should exist }
its('content') { should match(%r{allow=10.128.1.0/24 LOCAL}) }
end
describe service('webmin') do ➎
it { should be_enabled }
it { should be_running }
end
end
```

清单 9-2：用于验证 Ubuntu 上 Webmin 配置的 Chef InSpec 配置文件

此配置文件在一个单一控制项 ➊ 中完成了所需的一切。包含的*资源*确保 Webmin 已安装（具有特定版本）➋，端口 10000 已打开 ➌，主配置文件包含允许的子网行 ➍，并且 Webmin 服务已启用并正在运行 ➎。

你可以从工作站使用以下命令运行此配置文件：

```bash
$ cd ~/chef-repo/cookbooks/webmin
$ inspec exec compliance/profiles/webmin -t ssh://ubuntu04 -i ~/.ssh/id_rsa
```

如果一切顺利，你将看到类似以下输出：

```
✓  webmin: Webmin installed
✓  System Package webmin is expected to be installed
✓  System Package webmin version is expected to cmp == "1.994"
✓  Port 10000 is expected to be listening
✓  File /etc/webmin/miniserv.conf is expected to exist
✓  File /etc/webmin/miniserv.conf content is expected to match /allow=10.128.1.0\/24 LOCAL/
✓  Service webmin is expected to be enabled
✓  Service webmin is expected to be running
```

你可以以类似的方式将此烹饪手册应用于你的 `nginx.devops.lab` 服务器（以及其他服务器），并在下一步中在你的集群中使用它们。

## 设置 Webmin 进行多服务器管理

通过使用主仪表板菜单中的 **Webmin** ➤ **Webmin 服务器索引** 将其他启用 Webmin 的服务器添加到你的“主”Webmin 界面，是从单个仪表板访问和与服务器交互的快捷方式。这不如从同一个仪表板实际管理整个服务器集群有用，因此你需要添加 *cluster-webmin* 模块才能使一切按这种方式工作。

重申一下，这里的想法是使用一个 Webmin 安装作为你的仪表板，用于控制多个系统，这些系统上分别运行着 Webmin。这样，你可以从一个仪表板应用配置，并使它们在你的集群中生效。这对于创建用户和组、执行 shell 命令、安装软件包以及通常在你的实验室中同步基础配置来说非常方便。这最适合像你的 DevOps 实验室这样的小型集群中的临时命令。

对于此示例，你可以使用在第 8 章中创建的 `nginx.devops.lab` 机器作为主界面。避免使用 Turnkey 模板版本，因为它会将 Webmin 设置为使用不同的基础端口（不是 10000）。

### 添加其他 Webmin 服务器

设置集群的第一步是首先添加其他启用 Webmin 的服务器。在 Webmin 仪表板中，导航到 **Webmin** ➤ **Webmin 服务器索引**。单击 **广播搜索服务器** 按钮，如图 9-1 所示，将自动在你的 DevOps 实验室网络中搜索运行 Webmin 的系统。

![](img/523999_1_En_9_Fig1_HTML.jpg)

“广播搜索服务器”屏幕包含登录信息选项，以及立即扫描并自动查找 Webmin 服务器以及将来自动查找的选项。

**图 9-1：** Webmin 服务器索引视图。单击 *广播搜索服务器* 可自动查找并添加你 DevOps 实验室中的其他 Webmin 服务器。



片刻之后，您将看到类似清单 9-3 中输出示例的结果。请注意，此示例除了用于广播的服务器（本例中为 `nginx.devops.lab`）外，还发现了另外两台启用了 Webmin 的服务器。

```
Broadcasting for servers on addresses 10.255.255.255 , 255.255.255.255 , 00 , 10.128.1.255 ..
Found this server at https://nginx.devops.lab:10000/
Found new server at https://ubuntu04.devops.lab:10000/
Found new server at https://mail.devops.lab:10000/
Listing 9-3
The results of using Broadcast for servers in Webmin
```

您会发现在**Webmin** ➤ **Webmin 服务器索引**菜单（或通过单击**返回服务器**按钮）下找到的每个 Webmin 服务器的仪表板上都会出现一个图标。单击该图标，它将打开一个新的浏览器选项卡，并将您带到该服务器的 Webmin 登录页面。相反，将鼠标悬停在服务器图标上，选择右上角的设置图标即可编辑条目。这将显示服务器设置，如图 9-2 所示。您可以保留所有默认设置，但需将**通过 Webmin 使用用户名登录**设置为远程系统上的一个特权用户。本例使用 `root` 及其 root 密码。

![](img/523999_1_En_9_Fig2_HTML.png)

“编辑服务器”屏幕提供了用于编辑主机名、端口、服务器类型、描述、成员资格、状态等的服务器选项。

**图 9-2** 编辑服务器，将链接类型设置为“通过 Webmin 使用用户名登录”

如果**服务器类型**与操作系统（例如 Ubuntu Linux）不匹配，请在保存设置之前继续从菜单中选择正确的类型，并为您想要集中管理的任何其他 Webmin 服务器重复这些步骤。

## 添加集群功能

为了利用 Webmin 中的其他集群功能，您需要添加一个名为 *cluster-webmin* 的模块。在您的主 Webmin 仪表板中，导航至 **Webmin** ➤ **Webmin 配置** ➤ **Webmin 模块**。您将通过*标准模块（来自 [`www.webmin.com`](http://www.webmin.com)）*来安装一个模块。在搜索框中输入 *cluster* 并单击地球图标。您将看到一个可过滤的选项列表，如图 9-3 所示。

![](img/523999_1_En_9_Fig3_HTML.jpg)

屏幕在过滤出术语“cluster”后显示了一些选项。第一列列出了所有模块，如集群仪表盘副本、集群仪表盘定时任务等。右侧提供了每个模块的定义。

**图 9-3** 从 Webmin 模块仪表板添加 `cluster-webmin` 模块

单击 *cluster-webmin* 链接，使其出现在**选择**按钮旁边的框中，然后单击**选择**。回到主 Webmin 模块屏幕，将**授予访问权限选项**设置为 `root` 并单击**安装模块**。如果在安装此模块时遇到错误，请检查您运行的是否是最新版本的 Webmin。您可以在 Chef 配方中（在部署前）更新版本，或使用主 Webmin **仪表板**页面上提供的内置 Webmin 升级工具。

下载和安装该模块只需片刻时间。完成后，您将在主 Webmin 仪表板菜单左侧看到一个新的**集群**条目。接下来转到那里，选择**集群** ➤ **集群 Webmin 服务器**。在这里，您可以添加在广播步骤中发现的机器并配置集群。如果您没有看到预期的服务器，请仔细检查您是否在上一步中选择了**通过 Webmin 使用用户名登录**选项。那些先前添加的系统将出现在“添加服务器”菜单中，如图 9-4 所示。

![](img/523999_1_En_9_Fig4_HTML.jpg)

集群 Webmin 服务器屏幕显示了受管理的服务器和添加服务器的选项。在受管理的服务器下列出了一台 Debian 服务器。在“添加服务器”按钮旁边的下拉菜单中选择了 Ubuntu。

**图 9-4** 单击“添加服务器”按钮以将选定的服务器添加到您的集群

添加后，您将在**集群 Webmin 服务器**仪表板窗口中看到该服务器的图标。您现在可以添加其他集群功能，例如安装软件包、下发 shell 命令和创建用户。对于大多数这些功能，您必须手动将集群节点添加到这些功能中，这是一种安全功能，默认情况下假设功能最少，而不是对系统进行完全开放的访问。

## 测试一些集群操作

要试用您的新集群设置，请使用**集群** ➤ **集群 Shell 命令**工具。一个简单的命令可能是 `uname -a`，它显示有关正在运行的系统的信息。选择一个或多个集群节点即可查看结果！这只是您可以从 Webmin 仪表板发出的集群命令的一个示例。其他一些内置功能包括在集群范围内设置系统用户密码、创建 cron 作业、安装软件包等。也许最有用的是 *shell 命令*工具，它使您能够同时在所有节点上运行几乎任何 Linux 命令。尝试几个命令，例如 `df -Th` 以同时查看所有节点上的磁盘空间统计信息。

## 一种更 DevOps 的系统分析方法

Webmin 是一个强大的工具，可以在相对小型的服务器群上运行即席命令，但这种方法基本上是手动的，并且无法确保您的系统随着时间的推移保持所需的状态。也无法阻止其他人对系统进行更改，从而导致配置漂移。在您的 DevOps 实验室中，这可能不是问题，但当您扩展规模或在工程团队中工作时，这种能力是必须的。为了实现这一目标，最好使用配置管理和合规性工具，用代码定义您的系统，并用编码策略进行验证。第 8 章中的 NGINX 示例就是这种方法的一个很好的例子。

## 使用 Chef InSpec 扫描系统

将策略作为代码创建——将配置和合规性结合在一个步骤中——的美妙之处在于，您可以创建自己的配置文件，或者利用开源社区应用更复杂的示例。一个好的开始方法是使用这些公开可用的 InSpec 配置文件，例如 Linux 基线。它包含超过 100 项测试来加固系统。一个公共 GitHub 仓库包含各种类似的加固配置文件，您可以在原始系统上使用它们；这些系统可以由 Ansible、Chef 或 Puppet 管理，也可以是 Docker 和 Kubernetes 主机。这些 *DevSec 加固框架* 文件可在 [`https://github.com/dev-sec`](https://github.com/dev-sec) 获取。其他公开可用的配置文件可在 Chef Supermarket 找到，这是一个免费 cookbook、配方和配置文件的来源，网址为 [`https://supermarket.chef.io/tools?q=profiles`](https://supermarket.chef.io/tools%253Fq%253Dprofiles)。尝试使用这些文件以感受 InSpec 的工作原理。

### 应用 Linux 基准配置文件

您可以编写简单的 InSpec 配置文件来针对任何系统（Linux、Windows 或 macOS）运行，就像您之前所做的那样，但如果您刚刚入门，利用免费提供的复杂代码会很有用。以下示例就是这种情况，它使用了 [`https://github.com/dev-sec/linux-baseline`](https://github.com/dev-sec/linux-baseline) 配置文件。这些以及其他基于 GitHub 的配置文件可以下载并在本地运行，或者您也可以直接从云端应用它们。这是一个以极少的工作量获得强大扫描结果的好方法。

`InSpec` 通过从 GitHub 获取一个 `.tar.gz` 文件，解压并将其应用到您的目标上来实现这一点。对于 Linux 基线，请在您的工作站（您之前已安装 Chef Workstation 及其工具的位置）上运行以下命令，并针对您的任何一个 Linux 系统。要使此操作成功，运行命令的文件夹必须是一个启用了 Git 的目录：




`$ cd ~/chef-repo`
`$ inspec exec https://github.com/dev-sec/linux-baseline -t ssh://root@ubuntu04.devops.lab [-i ~/.ssh/id_rsa]`

前面例子包含一个可选的 `-i` 标志，用于指定之前与目标系统共享的 SSH 密钥。执行结果会根据系统及其当前配置情况而有所不同。在原始 Ubuntu 节点上，InSpec 会在终端报告该配置文件包含 57 个控制项，涵盖 169 个不同测试。其中 27 个控制项通过，30 个失败。

InSpec 使用豁免机制允许您忽略某些控制项（以及其中包含的所有 InSpec 资源）。豁免机制编译在一个 YAML 文件中，包含您要忽略的控制项名称、忽略时长以及豁免理由。这是使用公共资源的好方法，但需要根据需求进行微调。

## 创建 InSpec 豁免文件

以下示例将重新运行相同的 Linux 基准配置文件，但会添加一个标志来包含您创建的豁免文件。该文件会明确告知 InSpec 忽略某些控制项。

文件格式如图 9-4 所示。您可以根据需要创建多个块，每个需要豁免的控制项对应一个块：

```yaml
control_id:
expiration_date: YYYY-MM-DD
run: false
justification: "reason for waiving this control"
```

访问 `linux-baseline` 的 GitHub 站点，您可以在 [`https://github.com/dev-sec/linux-baseline/tree/master/controls`](https://github.com/dev-sec/linux-baseline/tree/master/controls) 查看所有列出的控制项文件。这些控制项被整齐地分类到 `os_spec.rb`、`package_spec.rb` 和 `sysctl_spec.rb` 文件中。以下示例中使用的豁免项引用了这些文件中的控制项。

首先，确定一些对小测试有意义的控制项，例如：

*   `os-02`
*   `package-02`
*   `package-03`
*   `sysctl-01`
*   `sysctl-14`

创建豁免文件前，先测试在目标系统上仅运行这些控制项的结果。这可以通过添加 `--controls=` 标志，后跟要运行的控制项名称来实现。所有未明确列出的其他控制项将被忽略：

```
$ inspec exec https://github.com/dev-sec/linux-baseline-t ssh://root@ubuntu04 --controls=os-02 os-03 package-02 package-03 sysctl-01 sysctl-14
```

注意，除了 `sysctl-14` 之外，所有 InSpec 测试均通过。`sysctl-14` 用于禁用接受所有 IPv4 重定向数据包，如图 9-5 所示：

```
Profile: DevSec Linux Security Baseline (linux-baseline)
Version: 2.8.2
Target:  ssh://root@ubuntu04:22
✓  os-03: Check owner and permissions for /etc/passwd
✓  File /etc/passwd is expected to exist
✓  File /etc/passwd is expected to be file
✓  File /etc/passwd is expected to be owned by "root"
✓  File /etc/passwd is expected not to be executable
...
✓  package-02: Do not install Telnet server
✓  System Package telnetd is expected not to be installed
✓  package-03: Do not install rsh server
✓  System Package rsh-server is expected not to be installed
✓  sysctl-01: IPv4 Forwarding
✓  Kernel Parameter net.ipv4.ip_forward value is expected to eq 0
✓  Kernel Parameter net.ipv4.conf.all.forwarding value is expected to eq 0
×  sysctl-14: Disable acceptance of all IPv4 redirected packets (2 failed)
×  Kernel Parameter net.ipv4.conf.default.accept_redirects value is expected to eq 0
expected: 0
got: 1
(compared using ==)
×  Kernel Parameter net.ipv4.conf.all.accept_redirects value is expected to eq 0
expected: 0
got: 1
(compared using ==)
Profile Summary: 4 successful controls, 1 control failure, 0 controls skipped
Test Summary: 15 successful, 2 failures, 0 skipped
```

要使用 InSpec 豁免文件忽略失败的 `sysctl-14` 控制项，请创建一个 `waiver.yml` 文件，内容如图 9-6 所示，并将其保存在新目录 `~/chef-repo/profiles/waivers/inspec-test/` 中：

```yaml
sysctl-14:
expiration_date: 2024-12-31
run: false
justification: "Disabling redirection of IPv4 packets not needed"
```

```
$ mkdir -p ~/chef-repo/profiles/waivers/inspec-test/
```

注意，`control-id` 是实际控制项 `sysctl-14` 的名称。通过使用此豁免文件，InSpec 会忽略该控制项（`run: false`），并在 2024 年底过期此豁免。它还包括一个说明，供他人阅读并理解此特定豁免存在的初衷。

> **注意**: 以下示例同时使用了 `--controls` 和 `--waiver-file` 标志，但通常不会同时使用。这里添加 `--controls` 标志是为了限制终端输出。

```
$ inspec exec https://github.com/dev-sec/linux-baseline -t ssh://root@ubuntu04 --controls=os-03 package-02 package-03 sysctl-01 sysctl-14 --waiver-file ~/chef-repo/profiles/waivers/inspec-test/waiver.yml
```

执行后，InSpec 豁免生效，不会运行 `sysctl-14` 控制项。终端输出中还包含了来自 `waiver.yml` 文件的说明行，如图 9-7 所示：

```
Profile: DevSec Linux Security Baseline (linux-baseline)
Version: 2.8.2
Target:  ssh://root@ubuntu04:22
✓  os-03: Check owner and permissions for /etc/passwd
✓  File /etc/passwd is expected to exist
✓  File /etc/passwd is expected to be file
...
✓  package-02: Do not install Telnet server
✓  System Package telnetd is expected not to be installed
✓  package-03: Do not install rsh server
✓  System Package rsh-server is expected not to be installed
✓  sysctl-01: IPv4 Forwarding
✓  Kernel Parameter net.ipv4.ip_forward value is expected to eq 0
✓  Kernel Parameter net.ipv4.conf.all.forwarding value is expected to eq 0
↺  sysctl-14: Disable acceptance of all IPv4 redirected packets
↺  Skipped control due to waiver condition: Disabling redirection of IPv4 packets not needed
```

通过使用豁免机制，您可以充分利用复杂的公共 InSpec 配置文件，同时通过忽略不需要的测试，使其更符合您的实际需求。要真正解决这些合规失败问题，您可以使用 Ansible、Chef 或其他配置管理工具来自动化这些设置。这是一种真正的 DevOps 工作流程，消除了手动配置，并避免了大多数系统故障和安全漏洞的关键原因：人为错误。

## 应用 InSpec 配置文件的其他方式

在结束本节之前，有必要介绍运行配置文件来扫描节点合规性的其他方式。第一种方式使用 Chef Supermarket 中的公共配置文件；第二种方式使用您自己创建的配置文件。

### 通过 Chef Supermarket 应用 InSpec 配置文件

Chef Supermarket 位于 [`https://supermarket.chef.io`](https://supermarket.chef.io)，是各种 Chef 特定内容的集散地，主要包括 cookbook、recipe 和配置文件。您可以像使用前面的 Git 示例一样引用它们：

```
$ inspec supermarket exec dev-sec/linux-baseline -t ssh://root@ubuntu04
```

在此示例中，InSpec 在命令中使用了 `supermarket`，并引用了 `dev-sec/linux-baseline` 配置文件。通过这种表示法，InSpec 知道在哪里找到 `supermarket.chef.io` 站点以及您想要的配置文件。一些用户部署自己的 Chef Supermarket 仓库，用于托管、引用和使用其独特的、经过验证的代码。这种方法可以为其 DevOps 工作流增加一层信任。




### 创建并应用你自己的 InSpec 配置文件

`InSpec` 灵活且相当直观，让你能轻松创建自己的合规配置文件。你之前已经了解了如何使用 Chef 生成器创建一个包含在 cookbook 中的配置文件，但你也可以通过创建一个 `my-inspec-test.rb` 文件并包含你想要测试的任何 `InSpec` 资源，以更简单的方式创建测试。

**注意**：像这样的文件并不一定需要包含相同的控制结构，但遵循该模式是个好主意。

在本例中，创建一个简单的配置文件来测试目标系统上是否存在某个特定用户，例如 `jadams`。你的 `my-inspec-test.rb` 文件应包含以下内容：

```
describe user('jadams') do
it { should exist }
end
```

要在你的目标系统上运行此测试，请执行以下命令，该命令需要几秒钟时间，并会显示类似于清单 9-8 所示的输出：

```
Profile: tests from my-inspec-test.rb (tests from my-inspec-test.rb)
Version: (not specified)
Target:  ssh://root@ubuntu04:22
User jadams
✓  is expected to exist
Test Summary: 1 successful, 0 failures, 0 skipped
Listing 9-8
The terminal output after running your small InSpec scan
```

```
$ inspec exec path/to/my-inspec-test.rb -t ssh://root@ubuntu04
```

开始编写配置文件和测试可能会有些棘手，但 `InSpec` 内置了一个工具，允许你直接在 shell 中测试 `InSpec` 资源命令，而无需创建文件。这是在将一切提交为代码之前进行调试和测试的好方法。

要使用此工具，请使用 `inspec shell` 定位到你想要交互的节点：

```
$ inspec shell -t ssh://root@ubuntu04
```

这将让你进入一个终端会话，在远程节点上会显示 `inspec>` 提示符。在那里，你可以使用 `InSpec` 资源逐行编写测试：

```
describe user('jadams') do [ENTER]
it { should exist } [ENTER]
end [ENTER]
```

你可以通过这种方式使用近 500 种 Chef `InSpec` 资源中的任意一种来验证语法并测试各种*匹配器*，这些匹配器是引用系统上特定值（例如软件包版本）的方法。

## 一些有用的备份工具

当你创建系统并开始构建应用程序时，很容易忘记自己拥有什么，或者更糟的是——丢失工作成果。为了将这些风险降至最低，最好备份你的系统、数据和代码。由于你正在使用 Proxmox 环境，使用系统快照功能是在现有状态下备份系统的好方法。如果你搞砸了什么，可以回滚到早期版本并继续前进。

### 设置 Proxmox 复制

Proxmox 还具有*复制*功能，可以设置为自动将 VM 或 LXC 从一个 Proxmox 节点备份到另一个节点。要使用此功能，你的实验集群中至少需要两个 Proxmox 节点。设置完成后，单击你想要复制的 Proxmox 服务器，然后在右侧菜单中选择 **Replicate**。单击 **Add** 后，你可以在配置窗口中设置参数，如图 9-5 所示。

![](img/523999_1_En_9_Fig5_HTML.jpg)

创建复制任务界面有目标、计划、速率限制、注释和启用复选框等选项，默认情况下会为特定的 CT/VM ID 选中启用复选框。左侧有一个帮助按钮，右侧有一个创建按钮。

**图 9-5** 在 Proxmox 仪表盘中设置复制

复制会将你的系统复制到完全不同的主机上，因此，如果驱动器发生故障或底层系统因某种原因宕机，你可以从副本中恢复系统。

### 备份 MariaDB 数据

如果你正在为自己的应用程序或类似 WordPress 这样的平台创建数据库，那么备份数据是个好主意。为此，复制服务器是可行的，但拥有原始 SQL 以便在必要时重建和重新填充数据库也是一个好办法。这可以通过 `mysqldump` 轻松完成。

该命令适用于 MariaDB 和 MySQL，并将数据库的内容输出到你定义的文件中。它有许多参数，你可以添加这些参数来设置你想要的选项（使用 `man mysqldump` 了解更多）。以下是一些示例：

```
$ mysqldump -u [user] -p [password]--all-databases > mydatabases.sql
$ mysqldump -u [user] -p [password] --database db1 db2 > db01_dump.sql
```

输出的 `.sql` 文件就是如此。它们是数据库、表、内容等的文本表示形式。这些文件可以通过一个简单的命令来恢复你的数据库（或将其复制到另一个运行 MariaDB 的新系统）：

```
$ msyql -u [user] -p [password] [database-name] < db01_dump.sql
```

这些文件也可以被导入到安装了 Adminer 的数据库服务器。只需登录 Adminer 并选择 **Import** 选项即可重建数据库模式及其所有内容。

除了恢复数据库，你还可以在自动化脚本中使用这些 `mysqldump` 输出文件。这样，你就可以在服务器上安装 MariaDB，并作为该过程的一部分，使用你转储的 `.sql` 文件导入必要的数据库结构和内容。通过将一切（服务器应用程序、用户、内容等）代码化，你可以随意重建整个系统。

### 使用 Git 存储你的代码

尽管你可能不认为 Git 是一种备份解决方案，但当它与自动化和合规代码一起使用时，它提供了一种远程保存和跟踪代码的可靠方式。如果使用 Chef 或 Ansible，请养成创建 Git 仓库的习惯——GitHub 和 GitLab 都是不错的选择——来存储你的内容。你可以使用内置的 Proxmox Turnkey 模板部署你自己的 GitLab 服务器，这将为你的 DevOps 实验室增色不少。

## 结论

在本章中，你学习了在 DevOps 实验室中管理、维护和备份系统的不同方法。随着软件工程世界的不断进步，你会发现将基础设施代码化不仅是配置节点的更具弹性的选择，也是验证这些配置并在数十或数千个节点上复制它们的选择。在下一章中，你将通过深入研究 GitLab，学习一些扩展实验室的方法。

## 10. 使用 Git 扩展你的 DevOps 能力

在阅读本书的过程中，你已经接触了不少不同的 Linux 和开源技术，并且现在拥有了一些不错的实践经验。这些经验为你打下了自动化和容器化技术的基础，这些技术可以帮助你处理更复杂的任务，并将手动配置转化为代码。DevOps 的核心在于可重复的操作，从而消除大量繁琐的手动工作。

在本章中，你将通过更深入地了解 *Git* 来探讨扩展该理念——基础设施即代码——的一些方法。现代 DevOps 团队使用版本控制系统以有序的方式管理分布广泛的代码，而版本控制则为基础设施（裸机、虚拟机和容器）和应用程序的持续集成与持续交付（CI/CD）提供了支持。无论你将自己归类为开发人员还是运维人员，工具都在变得越来越统一，而 Git 正是这一切的核心。



```markdown
## Git 入门

在前面的章节中，您还没有机会深入了解 *Git*，这是一个版本控制工具，能让您对代码进行版本管理、远程存储和共享。在 DevOps 中，使用 Git 已成为一种常态，尤其是在 GitHub、GitLab 和 Bitbucket 这类知名网站上。在接下来的部分中，您将了解一些基本的 Git 命令，创建并使用一个公共 Git 仓库，以及使用 Proxmox 部署您自己的 GitLab 服务器。Git 本身值得用整本书来阐述；事实上，市面上有很多相关书籍可供您参考。我不会假装深入探讨细节，但会提供一些入门所需的基础知识。您将从一个免费的 GitHub 账户开始，在您的实验室环境中感受 Git 的使用，然后继续设置您自己的 GitLab 服务器。

## 创建 GitHub 账户

GitHub 是入门版本控制的一个好地方，因为它已经非常成熟，相对易于使用，并且为您提供无限数量的公共和私有仓库。免费账户还为您提供 2,000 分钟的 GitHub Actions（用于自动化软件开发工作流，通常称为持续集成/持续部署或 CI/CD），在您的公共仓库上指定共享代码所有者，以及其他功能。对于您的 DevOps 实验室环境，一个免费的 GitHub 账户就能提供足够的性能来完成您的工作。

首先，访问 [*github.com*](http://github.com) ，通过提供一个有效的电子邮件地址（**不是**您的实验室电子邮件地址）并设置一个用户名来注册账户。您的用户名将成为您独特的公共 GitHub 空间的主页，地址为 [*https://github.com/your-user-name*](https://github.com/your-user-name)。例如，我的地址是 [*https://github.com/jtonello*](https://github.com/jtonello)*，* 本书中的代码示例都可以在那里找到（也可以在 Apress 的 GitHub 仓库中找到：[`https://github.com/Apress/Practical-Linux-DevOps`](https://github.com/Apress/Practical-Linux-DevOps)）。

创建好账户后，返回您的 Linux 工作站终端，在本地安装和配置 Git。本节重点介绍命令行工具，但您也可以单独体验当前可用的一些酷炫图形工具。您还可以将远程 GitHub 仓库与 VS Code 编辑器集成，以无缝地与您的账户协同工作，这是一种实时跟踪您工作变更的便捷方法。

在 Ubuntu 系统上，安装 Git 很简单，只需执行以下命令：

```
$ sudo apt update && apt install git
```

尽管 Git 小巧轻量，但它实际上非常强大。它可以跟踪您代码的变更，允许您在本地创建和提交不同版本的工作，并将内容推送到远程，从而可以广泛共享。需要明确的是，Git 本身在没有 GitHub（或 GitLab、Bitbucket 或类似的公共存储）的情况下也能很好地工作。养成使用 Git 的习惯——并在工作时执行 Git 命令——是一种尝试代码新变体的绝佳方式，而无需对所有内容进行笨重的复制。如果您喜欢工作的新版本，您可以将其提升（称为*合并*），并回退到之前提交的工作版本。

要在您的工作站上配合 GitHub 使用 Git，您需要设置几个本地系统变量，即您的用户名和 GitHub 账户邮箱：

```
$ git config --global user.name "John Adams"
$ git config --global user.email "jadams@foobar.com"
```

通过全局设置这些变量，您是在告诉 Git 谁拥有代码，以及在将代码推送到远程 GitHub 仓库时应使用哪个账户。在团队环境中，这可以方便地追踪谁在何时何地进行了哪些更改。`--global` 标志会在系统范围内（针对您的 Linux 用户）设置这些配置，因此无论您在系统的哪个位置创建代码，Git 都能知道是您在操作。这些全局配置保存在您的 Linux 主目录中：

```
$ cat ~/.gitconfig
[user]
name = John Adams
email = jadams@foobar.com
```

这些基本设置足以让您入门，但让我们通过创建 SSH 密钥并将其添加到 GitHub 账户设置中，来在工作站和 GitHub 之间建立一个安全连接。这将使您能够以安全的方式将代码推送到 GitHub 的公共和私有仓库，以及从中拉取代码。私有仓库顾名思义，[github.​com](http://github.com) 上的其他用户无法看到您的工作，除非您明确授予他们权限。这就是分布式软件开发团队如何彼此存储和共享敏感代码，但不与世界共享的方式。

首先，创建一个新的 SSH 密钥，专门用于 GitHub。您可以使用之前生成的 `id_rsa` 密钥，但它可能有权访问您的所有系统，这会带来一些安全方面的顾虑。相反，创建一个全新的密钥，并给它一个便于您记住其用途的名称：

```
$ ssh-keygen -t rsa -b 4096 -C "jadams@foobar.com" \
-N '' -f $HOME/.ssh/github_rsa
```

此命令创建一个新的 SSH 密钥，而不会提示您回答配置问题。在这个例子中，您将加密类型设置为 RSA，提供了您的电子邮件地址，未设置密码（`-N ''`），并将生成的公钥和私钥分别保存为 `~/.ssh` 目录下的 `github_rsa` 和 `github_rsa.pub`。

要使用这个新的 SSH 密钥与 GitHub 进行安全的、无需密码的远程站点访问，请将 `github_rsa.pub` 公钥添加到您的 GitHub 账户。通过浏览器登录 GitHub，点击屏幕右上角的账户图标，然后选择 **Settings**。在左侧菜单中，点击 **SSH and GPG keys**，然后点击绿色的 **New SSH key** 按钮。您会看到一个类似图 10-1 示例的表单。

![](img/523999_1_En_10_Fig1_HTML.jpg)

SSH 密钥屏幕提供了在下方添加新标题和密钥的选项。图中显示了密钥开头的部分内容，以供说明。

**图 10-1** 在 GitHub 中添加新的 SSH 密钥以实现安全通信

为这个新条目提供一个 **Title**（例如您工作站的主机名或类似 *My-Workstation* 的名称），然后将您新创建的 `~/.ssh/github_rsa.pub` 文件的内容粘贴到 **Key** 框中：

```
$ cat ~/.ssh/github_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDUQpuzXn0bas3SJJJwdp5eQy9PGC6b/TWmeL1OnXpQYX1qqjP5hACJqcGEGu3p5q25dfXHpXseSBDlGNjs1WRBQ3RS9c3yc0L8bInN6c5EtFmY4ZKwf8v2LASq4hzJ3YYikAjY3bxvJyExA1LkTAh9BRcum7Epv9mxPA1VOwJgUQcxyKrsZaUWlJj5rvu9F8uOGUOQCawjvP9Ut8dgUYkUzwuJf1CHCsn9Qz40vczextd98mlY4k7wBFryCqJ9bsGfsUsECGKSwao6LggmQ5u4W1TQls3pKk42owmqMh6ybCPf3rQ== jadams@foobar.com
```

点击 **Add SSH key** 按钮保存此条目后不久，您会收到一封来自 GitHub 的电子邮件，通知您有新的公钥添加到了您的账户，这是一个不错的安全功能。

## 使用 SSH 进行推送的优势

您可能遇到过个人或公司的 GitHub 仓库，并使用类似以下命令下载了代码（称为*克隆*）：

```
$ git clone https://github.com/ubuntu/thunderbird.git
$ git clone git@github.com:ubuntu/thunderbird.git
```

这些是访问公共和私有 GitHub 仓库及其内容的标准方式。如果仓库是私有的，系统会要求您输入密码或令牌以获得访问授权。使用 SSH 密钥后，[*github.com/your-user-name*](http://github.com/your-user-name) 和您的工作站之间会预先建立授权。这在克隆公共代码时没什么大不了的，但在将代码推送到 GitHub（或其他版本控制系统）时，它会让生活更轻松。您无需输入密码或令牌来确认您的身份和权限，但您执行的操作是安全的，体验也是无缝的。
```


## 创建新的 Git 仓库

如今，借助 GitHub 及类似的云服务，你可以通过基于 Web 的管理面板轻松创建新的项目仓库。为了能够共享代码（本质上也是为了备份），你可以将代码从工作站推送到远程的 GitHub 仓库。

请访问你的 [github.com/your-user-name](http://github.com/your-user-name) 账户，点击 *Repositories* 标签页，然后点击绿色的 **New** 按钮来添加一个新仓库。输入一个仓库名称，选择 Public 或 Private，并确保 *README*、`.gitignore` 和 *Choose a license* 这些复选框**未被勾选**，如图 10-2 所示。

![](img/523999_1_En_10_Fig2_HTML.png)

这个用于创建新仓库的界面提供了导入选项，下方还有一个包含所有者、类型、添加文件以及许可证等详细信息的模板。

**图 10-2** 在 GitHub 上创建一个新仓库

就是这样。你的 GitHub 仓库账户现在会在主面板的 *Repositories* 视图中显示出该仓库。

## 创建一些内容

在这一步中，你将开始在工作站上使用 Git，稍后再将其推送到你的新 GitHub 仓库。尽管你之前已经有一些包含前几章代码的目录，但本示例请从一个全新的目录开始。

```
$ cd ~
$ mkdir my-test-repo
```

在该新文件夹内，使用 Git 对其进行初始化：

```
$ cd ~/my-test-repo
$ git init
```

`init` 命令会在该文件夹内创建一个新的`.git` 目录，Git 正是通过它来跟踪你正在处理的代码。你可以在目录中添加一个`.gitignore` 文件，告诉 Git 不要跟踪代码库中的某些文件或文件夹。例如，如果你在 `my-test-repo` 中有一个名为 `private-stuff` 的子目录，你可以创建一个包含该条目的 `.gitignore` 文件：

```
$ vi .gitignore
```



## 排除 private-stuff 文件夹

`private-stuff`

任何列在 `.gitignore` 中的文件或文件夹都将被完全忽略。在本例中，这意味着 `private-stuff` 文件夹及其中的所有内容。当然，这只是一个基础示例。你可以用 `.gitignore` 做很多高级的事情，包括忽略所有特定类型的文件（`*.pub`）等等。

Git 通过追踪文件并维护其相关信息来运作。使用 `git add` 和 `git commit` 即可开启追踪，你进行的每次提交本质上都是对当前 *分支（branch）* 工作内容的一次快照。Git 使用 *分支（branches）* 来管理同一仓库（repo）中的不同内容，让你能够在本质上全新的文件中对现有代码进行修改，同时保留原始文件不变。这样做的好处是，在修改文件之前，你无需预先备份那些已知“稳定”的文件。

让我们用一个简单的文本文件来看看这是如何运作的。在 `~/my-test-repo` 中添加一个新文件，比如 `example.txt` 文件：

```
$ echo "这是一段文本内容。" > example.txt
```

如果你查看这个文件夹的 `git status`，你的文件会与其他一些关于当前分支的信息一起显示，当前分支默认为 *master（主分支/master）*：

```
$ git status
位于分支 master
尚无提交
未跟踪的文件:
（使用 "git add <file>..." 以包含要提交的内容）
.gitignore
example.txt
提交为空，但是存在尚未跟踪的文件（使用 "git add" 建立跟踪）
```

这个输出告诉你，你位于默认分支（*master*）上，并且该分支下有文件，但 Git 尚未对其进行任何操作。通过执行 `git add` 后跟 `git commit` 来改变这一状况：

```
$ git add .
```

这里的 `.` 告诉 Git 将当前文件夹 `my-test-repo` 中的所有内容都添加到其追踪列表中。你也可以使用 `git add example.txt` 来添加单个文件。需要注意，如果 `git add` 执行成功，它将不会产生任何输出。可以再次使用 `git status` 来查看发生了什么变化。

当你在下一个示例中执行 `git commit` 时，Git 会根据 `git add` 步骤知晓应该包含哪些文件。尝试如下操作，添加 `-m` 标志来为你的提交添加一条消息。这是一个必需的步骤，它允许你为提交本身添加描述信息，例如更改了哪些内容：

```
$ git commit -m "初次提交。"
[master (根提交) 8f9acf2] 初次提交。
已更改 2 个文件，新增 3 行插入（+）
create mode 100644 .gitignore
create mode 100644 example.txt
```

与 `git add` 不同，这个命令会提供输出。如果你再次运行 `git status`，你会看到 Git 已经开始追踪你的工作，并且知道你已保存（*提交/committed*）了你的工作。同时，这也会设置 *HEAD（头指针/head）*，即当前最新的代码追踪版本：

```
$ git status
位于分支 master
无文件要提交，干净的工作区
```

如果你运行 `git show`，你会看到 `example.txt` 文件的内容以及与你称为 *初次提交* 相关的提交信息。

现在，编辑你的 `example.txt` 文件，添加一行新内容，使其内容如下：

```
这是一段文本内容。
这是更多的一些内容。
```

如果你现在执行 `git add` 和 `git commit`，Git 会识别出这个文件的这两个版本，并将向你展示差异：

```
$ git add .
$ git commit -m "第二次提交。"
$ git show example.txt
commit b90729532d55b5e2e27bbfc7e0ed6d20770126b2 (HEAD -> master)
Author: John Adams 
Date:   Sat Mar 5 17:28:00 2022 -0500
第二次提交
diff --git a/example.txt b/example.txt
index 55e90be..302c049 100644
--- a/example.txt
+++ b/example.txt
@@ -1 +1,3 @@
这是一段文本内容。
+
+这是更多的一些内容。
```

输出中最后两行开头的加号（`+`）显示了 `example.txt` 在 *初次提交* 和 *第二次提交* 之间的变化。如果你想回滚这次提交——告诉 Git 你想要撤销最新的已保存版本——你可以使用 `git reset`：

```
$ git reset --soft HEAD~1
```

在这里，Git 移除了第二次提交，这意味着它现在将你的 `example.txt` 视为第一次提交后的状态。`--soft` 标志告诉它不要修改你的 `example.txt` 文件，而只是取消提交。要实际回滚到文件的第一个版本并丢弃所有更改，请使用 hard 标志：

```
$ git reset --hard HEAD~1
HEAD is now at 8f9acf2 初次提交。
```

如果你查看 `example.txt` 文件，你会发现刚刚添加的内容已经消失了。此时运行 `git status` 会显示所有内容都已恢复到与第一次提交一致的状态。通过这种方式，你可以开始了解如何编辑文件并维持活动历史记录。

回滚提交对于小改动来说没有问题，但如果你正在重构整个应用程序的代码或进行其他修复，最佳方法是使用 *分支（branches）*。分支会对你起始分支（通常是 *master* 或 *main*）中的工作进行某种快照，并允许你开始进行更改和提交，而绝不会改动文件的原始版本。

你可以通过执行一行命令来尝试，该命令会创建一个新分支并将你切换到该分支。这会让你的原始内容保持不变，你做出的任何更改仅在新分支中可见：

```
$ git checkout -b newbranch
切换到一个新分支 'newbranch'
```

执行 `git branch` 命令来显示你当前所在位置：

```
$ git branch
master
* newbranch
```

`newbranch` 前面的星号表示你正在该分支中工作，该分支包含来自你的 `my-test-repo` 文件夹的所有文件，但你在该分支中 *提交* 的更改不会覆盖 *master* 分支中的文件。例如，编辑 `example.txt` 文件并添加一行新文本。然后运行 `git add` 和 `git commit` 命令：

```
$ git add .
$ git commit -m "我的修改。"
[newbranch fe130be] 修复提交
更改了 1 个文件，新增 2 行插入（+）
```

如果你 *cat* 查看此分支中的 `example.txt` 文件，你会看到最新的内容。切换回原始分支并 *cat* 查看 `example.txt` 文件，你会看到原始内容：

```
$ cat example.txt
$ git checkout master
$ cat example.txt
```

从你工作站上的目录视图来看，你会看到一个单独的 `example.txt` 文件，但 Git 知晓你所做的更改，并且正在追踪这个单一文件的两个不同版本。

典型的 DevOps 工作流就是这样运作的。开发者将 Git 仓库（repo）克隆到本地机器，为其新内容创建新分支，进行代码更改，提交这些更改，将这些更改推送到共享的 Git 仓库（例如 GitHub），然后将这些更改合并回 *master* 或 *main* 分支（通常是在其他人批准修改之后）。*合并（Merging）* 允许较新的内容覆盖旧内容，并且 Git 会维护更改的历史记录，因此如果必要，可以轻松回滚。所有这些操作都无需创建代码的备份副本，因为备份副本很容易变得非常混乱。

## 分享你的代码

到目前为止，你所有的操作——编辑和提交——都是在你的本地机器上完成的。现在让我们加入远程功能。这是通过告诉 Git 你的 GitHub 仓库并设置所谓的 *远程源（remote origin）* 来实现的。通过设置一个或多个 *源（origins）*，你是在告诉你的本地 Git 有关远程 `github.com/your-user-name/my-test-repo` 的信息，因此你执行的任何 *推送（push）* 或 *克隆（clone）* 操作都将使用该目的地。在特定的本地代码文件夹中，你只需执行一次此操作：

```
$ git remote add origin git@github.com:your-user-name/my-test-repo
```

该命令使用 `git@github.com` 语法，而不是 `https`，因此它利用了共享的 SSH 密钥。系统不会提示你输入凭据。如果操作成功，终端中将不会显示任何输出，但 Git 已经记录了它在执行 `git push` 时应引用的远程 GitHub 仓库，使用 `origin` 作为指向远程 `github.com/your-user-name/my-test-repo` 目的地的映射。由于你已经添加了文件并至少完成了一次提交，你可以直接执行 *git push* 而不需要准备工作，但通常推送之前会先执行 `add` 和 `commit`：

> **注意：** 如果这是你第一次使用共享 SSH 密钥连接到 GitHub，你会收到一条安全警告，例如：
> `The authenticity of host 'github.com (192.168.1.89)' can't be established.`
> `ECDSA key fingerprint is SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM.`
> `Are you sure you want to continue connecting (yes/no/[fingerprint])?`
> 输入 “yes” 以继续。

```
$ git add .
$ git commit -m "关于我提交的详细信息。"
$ git push origin master
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 273 bytes | 273.00 KiB/s, done.
Total 2 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:your-user-name/my-test-repo
8f9acf2..f03d72c  master -> master
```

在尝试使用分支之前，先在 GitHub 上检查你的 `github.com/your-user-name/my-test-repo` 以查看结果。到目前为止，你已经提交了 `example.txt` 和 `.gitignore` 文件，并将它们推送到了你的 `github.com/your-user-name/my-test-repo` 的 *master* 分支。在下一个示例中，你将切换到你的新分支，对文件进行一些更改，提交这些更改，然后将它们推送到同一个仓库，但推送至一个新的匹配远程分支。

切换分支：

```
$ git checkout -c newbranch
切换到分支 'newbranch'
```

> **注意：** 较新版本的 Git 允许你使用 *git checkout* 或 *git switch* 在本地分支之间切换。

对 `example.txt` 文件进行一些编辑，然后提交这些更改：

```
$ git add .
$ git commit -m "一些编辑"
[newbranch 7ea5afc] 一些编辑
更改了 1 个文件，新增 2 行插入（+）
```

使用 `git push` 命令将这些更改推送到 GitHub。不过，这里要指定你的新分支 `newbranch`，而不是 *master* 分支：

```
$ git push origin newbranch
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 327 bytes | 327.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:your-username/my-test-repo
b862ab7..7ea5afc  newbranch -> newbranch
```

当你访问 `github.com/your-user-name/my-test-repo` 时，你可以通过选择 *分支（Branches）* 菜单来查看 *master* 和 `newbranch` 两个分支的内容，如图 10-3 所示。查看每个分支中 `example.txt` 文件的内容，你会注意到你的原始文件保持不变且完好无损。

![](img/523999_1_En_10_Fig3_HTML.jpg)

> 一个测试仓库界面，提供了将分支或标签从 master 切换到新分支的选项，并在末尾显示查看所有分支的选项。

**图 10-3** GitHub 中的分支视图

典型工作流的最后一步是 *合并（merge）* 这两个分支。这告诉 Git 用一个分支的内容覆盖另一个分支的内容。为了使 *master* 分支上的 `example.txt` 版本与你对 `newbranch` 版本的 `example.txt` 所做的编辑保持一致，请执行 `git merge`：

```
$ git checkout master
切换到分支 'master'
$ git merge newbranch
更新 72ed737..cf772ca
快进（Fast-forward）
example.txt | 2 ++
更改了 1 个文件，新增 2 行插入（+）
```

如果你执行 `git push origin master`，那么 GitHub 上 *master* 分支的 `example.txt` 内容将与 `newbranch` 版本相同，并且 GitHub 将向你显示历史记录。因此，即使你已经覆盖了原始内容，你仍然可以回顾过去查看编辑历史。在将代码合并到 master 或 main 分支之后，完成后删除新分支被认为是一种良好的做法：

```
$ git branch -d newbranch
```

这些示例只是 Git 的冰山一角，但你可以开始看到在使用代码时 Git 的价值，尤其是在开发 *Dockerfiles* 和基础设施即代码（infrastructure as code）时。在下一节中，你将把 GitLab 部署到你的 DevOps 实验室中，以便体验本地版本控制。

## 创建 GitLab 主机

许多公司有安全策略和规定，不允许他们选择使用像 GitHub 这样的公共版本控制云服务，因此他们选择自行托管。自托管 Git 服务器意味着你可以建立与其它软件开发工具（如 Jenkins，用于自动化软件构建、测试和部署）的安全连接。在下面的示例中，你将使用功能丰富的 GitLab。

GitLab 可以通过添加软件包仓库并使用系统的包管理器，安装在大多数现代 Linux 发行版上。GitLab 使用电子邮件进行通知，因此你可以在设置过程中利用你的 `mail.devops.lab` 服务器，而无需在 GitLab 旁边安装另一个 Postfix 服务器。

由于你运行的是 Proxmox，你可以利用 Turnkey Linux 的 GitLab 模板，但我发现这个实现存在一些问题。相反，你可以从在 Proxmox 服务器上创建一个全新的 VM 或 LXC 主机开始，使用 Ubuntu 20.04 或更高版本。为该节点分配 32GB 磁盘、两个 CPU 核心、4096MB 内存，并在你的 DevOps 实验室子网上分配一个 IP 地址，例如 `10.128.1.40/24`。你需要确保新的 GitLab 主机能够通过其主机名（例如 `gitlab.devops.lab`）访问，因此请在 DNS 服务器中添加一个条目。

为了更方便地访问此服务器，请确保在创建此 LXC 时添加一个 SSH 密钥。在创建容器时，将 `~/.ssh/id_rsa.pub` 的内容用于 LXC 的 **SSH 公钥** 值。

当机器启动后，从你的工作站通过 SSH 连接到它以继续执行后续步骤。使用 `root` 和你在创建主机时设置的密码登录。

首先，更新主机并确保它安装了几个必需的软件包，包括 `openssh-server`，它允许你通过 SSH 连接到该节点：



