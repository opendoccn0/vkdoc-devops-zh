# 4. 搭建邮件服务器

在 Gmail、Office 365 和 Yahoo 等云服务盛行的时代，人们很容易忘记，就在不久前，大家还要自行运行和维护自己的邮件服务器。尽管公有云服务功能强大且被广泛使用，但拥有自己的内部邮件服务对于收发日志通知、集成聊天或软件开发工具，或仅仅在实验室环境中进行通信仍然非常有用。

在本章中，你将安装两个开源邮件工具：`Postfix` 和 `Dovecot`。它们将协同工作，使你能够与实验室网络中的任何机器收发电子邮件。`Postfix` 提供 `简单邮件传输协议 (SMTP)` 所使用的发送机制。`Dovecot` 提供用于接收邮件的 IMAP 和 POP3 功能。IMAP 允许本地邮件客户端接收消息，并将其保存在远程服务器上。POP3 则从服务器拉取邮件，因此消息仅存储在本地邮件客户端机器上。在这两者中，IMAP 已成为电子邮件标准。在本地和远程服务器上都保留邮件的副本，意味着你可以从多个设备同时访问所有邮件，无论这些设备是独立的 PC、智能手机，还是像 RainLoop 这样的基于 Web 的邮件工具。在本章中，你将部署 IMAP，但也可以自由尝试 POP3。如果你希望能够离线查看邮件，或者带宽有限，POP3 可能是一个不错的选择。

除了在实验室的虚拟机上搭建邮件服务器外，你还将在使用 Docker 的容器化环境中创建相同的配置。这样，你将更深入地理解 `Postfix` 和 `Dovecot` 的工作原理，并学习部署和使用这些工具的不同方法。你还将设置一个虚拟机作为 Docker 主机。Docker 设置将让你体验现代应用程序的构建和部署方式，即将各个可独立更新和维护的服务分离开来。这意味着更快的部署速度，并且易于扩展，因为这些步骤都通过代码描述并实现了自动化。

最后，你将配置 Evolution 开源邮件客户端，使其与你的新邮件服务器配合工作。并且，由于你已经拥有一个可用的域名服务器（在第 3 章创建），你将更新 DNS 条目以确保一切正常运作。

## 设置 DNS 服务器以处理邮件

DNS 提供了一种专门用于管理邮件的 MX 记录类型，该记录作为邮件服务器主机的域范围指针。发送邮件时，远程的 `邮件传输代理 (MTA)` 会查询该域的 MX 记录，并收到你的邮件服务器的主机名（或多个主机名），然后尝试建立 SMTP 连接。如果连接成功，远程邮件服务器就会发送邮件，你便能在收件箱中收到它。

如果你只使用 IP 地址，邮件服务器可以在没有 MX 记录的情况下工作，但由于你正在积极使用 DNS，因此将此功能添加到实验室中会非常有用。从本质上讲，你是在按照企业的方式搭建实验室环境，规划并锁定配置，以提供稳定性和多功能性。

向 DNS 配置中添加 MX 记录很简单，但与其他 DNS 条目一样，它有特定的格式。在设置邮件服务器之前，请编辑你的 DNS 配置，为将成为邮件服务器的虚拟机同时添加一个 `MX` 记录和一个 `A` 记录。（你已经在上一章中添加了这个记录，但让我们更仔细地看看它。）

登录到你的 `dns01.devops.lab` 服务器，编辑正向地址记录文件，该文件位于 `/etc/bind/zones/devops.lab.zone`。在 `NS records` 条目下方，你应该添加一行如下所示的内容：

```
devops.lab.    IN      MX      0 mail.devops.lab.
```

这一行标识了邮件服务器的域（`devops.lab`）、记录类型（MX）、优先级（0）以及主机名（`mail.devops.lab`），该主机名将是响应 MX 请求的服务器。虽然有些反直觉，但 `0` 代表最高优先级，它告诉服务器在查找任何其他邮件服务器之前，优先检查 `mail.devops.lab`。对于单个邮件主机，此优先级数字可以是任何整数，通常小于 50。如果你有两个邮件服务器，并将第一个的优先级设为 10，第二个设为 20，那么 10 将是更高优先级并优先响应。

要设置邮件负载均衡，让两台服务器接收邮件，请添加第二个 MX 记录，其优先级与第一个相同，并将第二个 MX 记录指向另一个 A 记录主机，如下所示：

```
devops.lab.  IN    MX    10    mail1.devops.lab.
devops.lab   IN    MX    10    mail2.devops.lab.
```

与其他虚拟机主机一样，邮件服务器的主机名可以是任何你喜欢的名字，例如 `email.devops.lab` 或 `orange.devops.lab`。将其命名为 `mail` 是一种易于记忆的惯例。

你可能已经注意到 MX 记录不包含 IP 地址，这意味着网络上的其他主机仅通过在 MX 记录中指定邮件服务器主机名是无法找到该主机的，因此你还需要在同一个 DNS 正向区域文件中添加一个 A 记录：

```
mail.devops.lab.        IN    A     10.128.1.5
```

这些示例中每个域名后面的点号是正确解析所必需的。这些添加项将 `mail.devops.lab` 指定为你域内唯一的邮件服务器，并将所有请求转发到主机 `10.128.1.5`。如果你设置了两个邮件服务器，每个都需要各自的 A 记录。

注意

使用静态 IP 地址而不是由 DHCP 服务器分配的随机地址是有利的，因为 DHCP 地址可能（而且确实会）发生变化，这意味着你永远无法真正确定服务器在网络上的位置。对于电子邮件而言，这意味着你的邮件客户端配置会不断变化，这根本不切实际。

在退出正向区域文件之前，请通过将现有数字加 1 或将其设置为当前年月日时（例如 2022120100）来增加 `serial` 条目。此条目通常位于区域文件的顶部：

```
$TTL 2d
@     IN SOA   dns01.devops.lab. jadams.devops.lab. (
2022040100      ; serial
3h              ; refresh
1h              ; retry
1w              ; expiry
1d )            ; minimum
--snip--
```

保存文件，然后编辑反向区域文件，在此示例中为 `/etc/bind/zones/10.128.zone`。

你无需在反向区域文件中添加 MX 记录，但请添加一条 `PTR` 记录，以便邮件服务器主机 VM 的配置方式与实验室中所有其他主机相同，为邮件主机提供反向区域记录：

```
5.1           IN    A      mail.devops.lab.
```

`5.1` 表示主机的 IP 地址，即 `10.128.1.5`，这是你将分配给邮件服务器的 IP 地址。

增加文件顶部的序列号，保存文件，然后运行以下命令以应用新的 DNS 规则：

```
$ sudo rndc reload
```

即使你的邮件服务器尚未设置或运行，也请先为服务器本身测试 DNS 解析：

```
$ ping -c 5 mail.devops.lab
PING mail.devops.lab (10.128.1.5) 56(84) bytes of data.
--snip--
```

`ping` 的输出应显示 DNS 服务器配置正确，能够将请求导向位于 `10.128.1.5` 的服务器。

使用 `dig` 检查 MX 记录应返回如下内容：

```
$ dig devops.lab MX
--snip--
;; 回答部分：
mail.devops.lab.          172800 IN    MX    0 mail.devops.lab.
--snip--
```

`dig` 命令应返回正确的邮件服务器主机名和优先级。事实上，`dig` 的 `回答部分` 应该看起来与你之前添加到 DNS 区域文件中的条目非常相似。



## 安装 Postfix 和 Dovecot

Postfix 和 Dovecot 在大多数 Linux 发行版中广泛可用。在本示例中，你将在将成为邮件服务器的 Ubuntu 虚拟机上安装这两个软件包。Postfix 和 Dovecot 足够轻量，可以与现有服务器上的其他应用程序一起运行，但独立的邮件服务器有助于调试，并确保其他应用程序配置不会引发冲突。

按照第 2 章所述创建新的 Ubuntu 虚拟机。为其提供一个唯一的 ID、一个名称（例如 `mail.devops.lab`）、32GB 的存储空间、至少一个 CPU、至少 1024MB 的 RAM，并将 DNS 服务器设置为 `10.128.1.3` 和 `10.128.1.4`（你的 `devops.lab` 名称服务器）。虚拟机构建完成后，启动它，并从控制台登录。

重启虚拟机以确保应用更新后的设置，然后使用 `ping` 命令测试邮件服务器的 IP 地址，以验证其网络设置是否正常。

接下来，通过 `ssh` 登录到 `mail.devops.lab` 主机：

```
$ ssh root@mail.devops.lab
```

更新你的软件包仓库，将系统升级到最新版本，并为了确保万无一失而重启：

```
$ sudo apt update && sudo apt upgrade -y
```

你将配置 Postfix 以使用现有的 Linux 系统用户作为活动电子邮件账户，这样就不必单独维护授权电子邮件用户列表。机器上的任何用户账户都将有权发送和接收电子邮件。创建新系统用户时设置的用户名和密码，就是你稍后在设置 Evolution（或其他）电子邮件客户端时将使用的凭据。

要添加其他用户，请输入以下命令：

```
$ sudo adduser jadams
```

系统将提示你提供密码和其他信息。在 Ubuntu 下，`adduser` 命令会自动为用户创建 `/home` 目录，并将 Shell 设置为系统默认的 Bash。

如果你使用的是不同版本的 Linux，可能需要使用 `useradd -m <username>` 命令创建用户，然后使用 `passwd` 命令设置该用户的密码：

```
$ sudo useradd -m <username>
$ sudo passwd <username>
```

系统用户需要有一个主目录，这是 Dovecot 存储用户邮件的默认位置。请仔细检查邮件服务器系统的 `/home` 目录是否存在，以确保你的用户目录（或多个目录）已创建：

```
$ ls /home/
jadams
```

由于你的用户的 `/home` 目录是 Dovecot 存储电子邮件文件夹和邮件的地方，因此该目录应由该特定用户拥有（且可写入）。使用 `ls` 命令进行检查：

```
$ ls -la /home
total 16
drwxr-xr-x  4 root     root     4096 Mar 23 21:11 .
drwxr-xr-x 24 root     root     4096 Mar 18 14:12 ..
drwxr-xr-x  2 jadams   jadams   4096 Mar 23 21:11 jadams
```

此输出显示 `/home` 文件夹本身——以及上层的 `/`——由 root 拥有，但 `/home/jadams` 由 `jadams` 用户拥有，这正是应有的状态。

如果用户的主目录不由用户名本身（上例中的 `jadams`）拥有，请使用以下命令修正：

```
$ sudo chown jadams:jadams /home/jadams -R
```

带有 `-R` 标志的 `chown` 命令会对该目录进行递归更改。

Dovecot 非常灵活，你可以将其配置为使用不同的邮件位置或其他与邮件相关的自定义设置。到目前为止描述的步骤遵循了基本默认设置。如果你想尝试这些设置，请查看配置文件：`/etc/dovecot/dovecot.conf`。

## 安装 Postfix

Postfix 是一个邮件传输代理（MTA），用于发送电子邮件，最常见的是通过 SMTP 协议。它广泛用于独立的邮件服务器，也用作从外部服务器传输邮件流量的中继。在本示例中，你将设置一个独立服务器。

Postfix 的核心功能是发送电子邮件，但它已发展成为一个复杂且安全的工具，例如，可以阻止未经授权的访问（这可能会将你无辜的邮件服务器变成垃圾邮件中继），或者合法地将电子邮件中继到另一台服务器，包括 [gmail.com](http://gmail.com) 或 Exchange 服务器。尽管功能强大，它仍然保持轻量，不需要大量的 CPU、RAM 或系统资源，特别是对于使用基本互联网站点功能的实验室环境。

在确保 `apt` 仓库更新后，安装 Postfix：

```
$ sudo apt install postfix
```

如果最新的 `postfix` 软件包已安装，请运行 `dpkg-reconfigure` 命令以逐步浏览默认设置屏幕：

```
$ sudo dpkg-reconfigure postfix
```

在安装过程中，系统会问你一系列问题，这些提示了 Postfix 的底层功能，你可以在 [`www.postfix.org/`](http://www.postfix.org/) 上详细了解。对于我们的目的，请在提示时选择以下默认设置：

* *邮件配置的一般类型*：互联网站点。
* *系统邮件名称*：devops.lab。
* 对于 root 邮件收件人，设置你之前添加的用户名。
* 对于要接受邮件的其他目的地，保留默认值（`mail.localdomain`、`localhost.localdomain` 和 `localhost`）。
* 强制对邮件队列进行同步更新？否。
* *本地网络*：除了默认的 localhost IP 范围之外，为你的实验室网络添加一个条目，在本示例中为 `10.128.1.0/24`，以确保实验室网络上的主机可以访问邮件服务器，并且它可以响应。这还可以防止其他网络访问它。
* *邮箱大小限制*：0（无限制）。
* *本地地址扩展字符*：+（默认值）。
* *要使用的互联网协议*：你可以选择全部、IPv6 或 IPv4。

回答完最后一个问题后，Postfix 会将其配置信息存储在 `/etc/postfix/main.cf` 中，你可以随时手动编辑该文件。如果确实编辑了它，请务必使用 `service reload postfix` 重新加载 Postfix，以确保服务器加载你的更改。



## 安装 Dovecot

现在可以安装 Dovecot 来提供 IMAP 和 POP3 电子邮件服务，这些服务负责将邮件投递到本地或远程电子邮件客户端（如 Evolution）。对于完整的电子邮件服务，Postfix 仅负责发送部分，而 Dovecot 则负责接收部分。在生产环境中，你可能会在部分服务器上单独安装 Postfix，并将其他服务器保留用于运行 Dovecot（实际存储邮件的地方）。Postfix 服务器将处理整个域名的邮件发送任务，而 Dovecot 服务器将为用户接收并存储所有收件箱、发件箱、草稿和已删除的邮件。

要在 Ubuntu 上安装同时支持 IMAP 和 POP3 功能的 Dovecot，你需要三个软件包：

```
$ sudo apt install dovecot-core dovecot-imapd dovecot-pop3d
```

对于基本操作，你无需更改默认配置。

Dovecot 安装完成后，重启 Postfix：

```
$ sudo systemctl restart postfix
```

确保 Postfix 和 Dovecot 正在运行且无错误：

```
$ systemctl status dovecot
$ systemctl status postfix
```

每个命令都应输出一屏信息。检查服务是否正常运行且无错误。

你的邮件服务器的两个部分现已配置完成并正在运行。Postfix 应在端口 25 上监听待中继的外发邮件连接，而 Dovecot 应在端口 143 上监听传入的邮件。要确认这一点，请使用检查监听端口的 `lsof` 命令：

```
$ sudo lsof -i -P -n | grep LISTEN
sshd     1108    root  3u  IPv4  30818  0t0  TCP *:22 (LISTEN)
master   1426    root  4u  IPv4  30820  0t0  TCP *:25 (LISTEN)
dovecot  1922    root  4u  IPv4  56361  0t0  TCP *:143 (LISTEN)
--snip--
```

此输出显示 `ssh`、`master`（Postfix）和 `imap`（Dovecot）服务正在监听，并列出了它们各自的端口 `22`、`25` 和 `143`。同时表明系统已准备好接收连接，并且邮件配置正确。

此配置使用了非加密 SMTP 和 IMAP 的默认端口。如果你采用更安全的设置，端口会有所不同。例如，传输层安全性协议 (TLS) 使用端口 587，而安全套接层 (SSL) 使用端口 465。类似地，安全的加密 Dovecot 设置会使用端口 993 而非 143。此处不涉及 TLS 和 SSL 配置，但建议你自行探索。对于像这样的纯局域网实验环境，无需加密，但即使是面向公网的私有服务也应使用加密端口。加密配置可能比较棘手，因此使用非加密端口是入门的好方法。

## 邮件服务器安全注意事项

每当你设置邮件服务器时，都会面临一些严重的安全风险，因此在操作过程中牢记以下几点非常重要。同时请记住，由于你的实验环境与更广泛的互联网隔离，无需过度担心，但考虑这些问题仍然很重要。

首先，你会注意到 Postfix 和 Dovecot 使用的是它们的默认邮件端口，分别是 25 和 143。对于实验环境来说，这没有问题，但在生产环境中，你很可能需要使用如前文所述的更安全的端口。在基础配置中，Dovecot 实际上默认使用端口 993（SSL/TLS IMAP）并采用自签名证书来处理安全连接。在生产环境中，你应该使用绑定到公共域名的签名证书。

当你创建用于托管 `mail.devops.lab` 服务器的虚拟机时，可以选择在 Proxmox 层面禁用防火墙过滤。你也可以使用像 `ufw`（Uncomplicated Firewall）这样的工具在服务器本身上设置防火墙规则。这是一个值得养成的好习惯。如果你的服务器端口完全开放，那么在实验环境中连接邮件客户端会很容易。在生产环境中，其缺点是同样会使连接邮件客户端变得容易。网络上充斥着渴望利用开放服务器的机器人和黑客，因此使用软件或硬件防火墙封锁端口非常重要，同时还需配置服务器仅允许来自特定域名或 IP 地址范围的流量。

最后一个需要考虑的因素是下一节中描述的 Sendmail 工具的强大功能。它使得发送伪造的电子邮件变得非常非常容易。例如，向类似 `jadams@foobar.com` 的邮件添加 `From:` 选项，将使邮件看起来像是来自你无法控制或不拥有的域名。如果恶意行为者获得了你邮件服务器的访问权限，他们也可以做同样的事情。

另外请记住，你的实验室邮件服务器（按以上描述配置）在互联网上并非*可路由*的。这意味着它无法从你的实验室外部发送和接收电子邮件。如果你尝试使用它向，例如 `someuser@gmail.com` 发送邮件，将会失败。但需要注意的是，你的邮件服务器可以被设置以合法的方式中继邮件，因此最佳实践永远是只部署你确定需要且仅在需要的地方部署的服务。某些应用程序在安装时会部署某种形式的邮件服务器作为其一部分。请注意这些潜在的安全漏洞，并确保你的集群中没有“非法”的邮件服务器。

## 初始电子邮件服务测试

在下一步设置完整的电子邮件客户端之前，我们先通过一个名为 Sendmail 的简单命令行应用程序来测试你的邮件服务器的功能。

Sendmail 是一个轻量级工具，允许你从终端发送电子邮件。在这种情况下，你将使用邮件服务器本身的 shell，请以系统用户身份（例如 `jadams@mail.devops.lab`）通过 SSH 登录到 `mail.devops.lab` 来执行以下步骤。

## 安装 Sendmail

Sendmail 软件包通常在许多 Linux 系统中是自动安装的，但你可以运行 `which` 命令来检查你的系统上是否存在：

```
$ which sendmail
/usr/sbin/sendmail
```

以上是 Ubuntu 系统上的返回结果，但你的系统可能不同。`/usr/sbin` 目录可能不在你的系统路径中，因此在下面的示例中，请使用完整路径来发送电子邮件。

如果 Sendmail 尚未安装，请安装它：

```
$ sudo apt install sendmail
```

由于 Sendmail 是一个命令行工具，它并不是很直观。它没有清晰的屏幕提示，要实际发送你的邮件，你需要在消息末尾键入 **CTRL + d**。

## 安装 mailutils

虽然 Sendmail 负责实际发送电子邮件，但如果没有命令行应用程序 mailutils，你将无法查看或阅读它们。它提供了一个系统邮件的接口，甚至会在你有新消息时提醒你。

使用以下命令安装它：

```
$ sudo apt install mailutils
```

与 Sendmail 不同，mailutils 实际上会安装多个组件来跟踪系统上的邮件。请查阅文档了解所有功能：

```
$ man mailutils
```

每当你在此系统上发送电子邮件时，mailutils 都会跟踪它。即使你之后使用图形化邮件客户端，你始终可以通过命令行界面查看你的电子邮件。



### 测试发送和接收邮件

安装好 `Sendmail` 和 `mailutils` 后，就可以开始测试你的邮件服务器了。首先执行 `/usr/sbin/sendmail` 命令，后面跟上目标邮件地址。在本例中，是从 `jadams@devops.lab` 发送给 `jadams@devops.lab`：

```
$ /usr/sbin/sendmail jadams@devops.lab
```

要添加邮件主题，请在邮件开头输入 `Subject:` 后跟任意主题内容。之后可以添加邮件正文，然后按 `CTRL + d` 发送邮件，如图 4-1 所示。你还可以使用其他选项，例如 `To:` 指定其他收件人，或 `From:` 让邮件看起来像是来自其他用户或域名。

![](img/523999_1_En_4_Fig1_HTML.jpg)

一张使用 `Sendmail` 发送示例邮件的截图，其中包含两行内容，分别展示了主题和正文的示例文本。

**图 4-1**

一封包含主题的示例邮件，使用 `Sendmail` 发送

邮件发送后，通过在命令行中调用 `mail` 应用程序来检查用户的邮件收件箱：

```
$ mail
```

如果一切正常，你会在主邮件列表中看到你的邮件。要查看某封邮件，请键入其对应的编号。要删除它，请输入“`delete #`”，例如“`delete 1`”。

如果没有看到邮件，说明出现了问题，你很可能收到一封邮件投递错误通知，可据此调试你的服务器。随时键入 `exit` 退出该应用程序，并务必查看 `man` 手册页以了解所有可用选项——包括如何使用 `mail` 发送和接收本地邮件：

```
$ man mail
```

## 设置邮件客户端以使用邮件服务器

你的 `mail.devops.lab` 服务器已启动并运行，现在可以配合 `Evolution` 使用了。`Evolution` 是一款免费可用的邮件客户端，预先安装在许多 Linux 发行版上。`Evolution` 是一款功能齐全、现代化的跨平台邮件客户端，使用起来简单直观。另一款流行的 Linux 邮件应用是 `Thunderbird`。这两款邮件客户端都提供邮件文件夹视图、HTML 邮件、签名，以及图形化邮件工具中应有的大部分功能。你的邮件服务器足够强大，可以使用任意数量的邮件客户端，因此如果你有偏好的应用程序，可以随意尝试，但这里我们将使用 `Evolution`。

如果你的 Ubuntu 工作站系统上尚未安装 `Evolution`，请输入以下命令进行安装：

```
$ sudo apt install evolution
```

首次启动 `Evolution` 时，它会提示你设置一个邮件帐户，并要求你提供相应的凭证（图 4-2）。如果你已经在使用 `Thunderbird` 或其他桌面邮件客户端并配置了公共邮件，只需在那里使用你的实验室邮件凭证创建一个新帐户即可。

![](img/523999_1_En_4_Fig2_HTML.png)

`Evolution` 中邮件帐户设置界面的截图，包含填写姓名、邮件地址（必填信息）以及别名等可选信息的输入框。

**图 4-2**

`Evolution` 中的邮件帐户设置界面

邮件地址使用你在创建 Ubuntu 虚拟机时输入的用户名以及邮件服务器的 MX 记录名称。在本例中，该用户的邮件地址是 `jadams@devops.lab`。DNS 知道将邮件请求转发到 `mail.devops.lab`。如果没有 MX 记录，你需要使用完整主机名，在本例中即 `jadams@mail.devops.lab`。

在帐户设置过程中添加这些基本信息后，`Evolution` 会自动定位并填充邮件服务器设置。它会利用 MX 记录并自动尝试一些常见配置，这样你就不必手动完成所有设置了，这很方便。默认情况下，你的邮件连接使用 `STARTTLS`，`Evolution` 应该能自动发现该协议以及你使用的端口 `25` 和 `143`（可能还有 `993`）。如果 `Evolution` 没有默认找到这些设置，请务必在**接收邮件**和**发送邮件**设置中添加它们。

添加帐户完成后，尝试收取邮件或发送一封邮件。系统应该会提示你批准一个证书。当你安装 `Postfix` 和 `Dovecot` 时，创建了一个自签名证书。由于是自签名的，它只提供最低级别的安全性；这适用于你的实验室环境，但不要在生产环境中使用。如果你有签名的证书，可以替换自签名证书来加固你的邮件服务器。这里我不再赘述，但这个过程在各种证书提供商（包括 `Let's Encrypt`）的文档中都有详细说明。

永久保存证书，然后再次尝试收取邮件或发送一封邮件。你应该会在你的*收件箱*和*已发送*邮件文件夹中看到一封新邮件。

如果遇到问题，特别是在将 SMTP 和 IMAP 服务器添加到邮件帐户时，请仔细检查你的 DNS 条目，并确保你使用的是为邮件服务器上 Ubuntu 用户设置的密码。请记住，用户名仅指帐户名称——本例中为 `jadams`——而不是完整的邮件地址。



## 在 Docker 容器中安装 Postfix 和 Dovecot

如你所见，安装邮件服务相当直接。在之前的虚拟机中安装 Postfix 和 Dovecot 的示例中，安装步骤配置了运行邮件服务所需的一切，包括添加 SSL 密钥以处理加密。再次强调，在生产环境中，你会替换这些自签名证书密钥，并做其他多项修改来加固你的设置。

不过，为了实验目的，让我们通过创建 Docker 主机、安装 `docker.io` 和 `docker-compose`、创建 `docker-compose.yml` 和 `Dockerfile`，并在其中运行邮件主机，将相同的邮件服务部署到 Docker 容器中。

通过这些容器化步骤，你可以直观地对比传统应用和现代应用的部署方式。如今，软件开发通常发生在容器中，这些容器是小型、独立、高度可移植的服务，易于复制和扩展。例如，不再需要为每个新 Postfix 主机创建新的虚拟机，而是可以从几个文件创建新容器，并确保相同的配置能部署到任何你需要的地方。这种灵活性、速度和可移植性使得容器非常受欢迎。

在许多 Linux 发行版中，开源的 Docker 容器运行时包（非企业版）被称为 `docker.io` 或 `docker-ce`。它是让你能够构建和运行 Docker 容器的引擎，而 `docker-compose` 是运行在 Docker 之上的独立应用程序。它允许你在简单的 `docker-compose.yml` 文件中定义容器服务，并在相关的 `Dockerfiles` 中扩展其构建时规范。使用 `docker-compose`，你可以轻松构建 Docker 镜像，这些镜像随后可用于运行包含你服务的容器。

在部署邮件服务器的 Docker 版本之前，请先关闭你刚刚创建的 `mail.devops.lab` 虚拟机服务器，以免与你即将创建的 Docker 服务器产生冲突。冲突的邮件服务器会导致很多麻烦，这个简单的步骤可以帮助你避免这些问题。

由于你要创建第二台邮件服务器，你需要设置 DNS 使其识别它。有几种方法可以做到这一点，包括按原样重用现有的 MX 记录（使用 `mail.devops.lab`）、修改现有记录、或完全添加新的 MX 记录。在此示例中，你将修改现有的区域记录，将 MX 条目替换为你的 Docker 主机的条目，此示例中为 `10.128.1.6`。请记住，MX 记录是域范围设置。

编辑你的正向和反向区域文件，在 MX 记录条目中将 `mail.devops.lab` 替换为 `docker.devops.lab`，并为 Docker 主机本身添加一个 A 记录。在此示例中，看起来像这样：

```
--snip--
devops.lab.         IN MX        0 docker.devops.lab.
--snip--
docker.devops.lab.  IN A         10.128.1.6
```

请确保在做出这些更改后增加 `serial` 值并运行 `rndc reload`，以确保应用了新的 DNS 设置。通过 ping `docker.devops.lab` 来测试更新。在此示例中，它应该解析为 `10.128.1.6`。

`dig` 命令应显示新服务器的主机名：

```
$ dig devops.lab MX
--snip--
;; 应答部分:
devops.lab.  2048   IN    MX     0 docker.devops.lab.
--snip--
```

在接下来的几步中，你将构建和配置两个 Docker 容器，一个用于 Postfix，一个用于 Dovecot，但我不会详细介绍 Docker 本身。你应该知道的是，容器比完整的虚拟机小得多。它们利用底层操作系统的内核和其他资源（这些资源位于容器外部），仅提供运行在容器内应用程序所需的服务。

创建容器时，通常只构建它来运行单个服务。这使得每个容器易于重建，也使得可以分别管理应用组件。当你完成以下示例以及第 5 章中稍复杂的示例后，这一点会更加明显。

你将设置一个新的 Linux 虚拟机作为你的 Docker 主机，但你可以通过阅读 [*https://docs.docker.com*](https://docs.docker.com) 上的文档来了解如何在其他平台上安装 Docker。我倾向于——至少一开始——使用单独的虚拟机来运行 Docker，因为安装会添加网络和其他配置，这些可能会令人困惑。如果你担心搞乱工作站，将 Docker 运行在单独的机器上也更安全。

对于 Docker 主机，再创建一个 Ubuntu 克隆（或从头创建的虚拟机），为其分配一个唯一的 IP 地址 `10.128.1.6` 以匹配你创建的 DNS 条目，并且如果你在工作站上手动添加了条目，还需要更新 `/etc/hosts` 和 `/etc/hostname` 文件。在继续之前，更新系统并重新启动。

在系统重启时，请再次检查你对 DNS 服务器所做的更改。名称和 IP 不必与我的示例匹配，但应与你自己实验室的 Docker 服务器设置一致。

Docker 提供了一个安装 Docker 和 `docker-compose` 的脚本，但此示例使用 Ubuntu 自身提供的软件包。请随意尝试 Docker 网站上提供的脚本版本。

输入以下命令来安装 Docker 运行时和 `docker-compose`：

```
$ sudo apt install docker.io docker-compose
```

安装完成后，将你的用户名添加到 `docker` 组，这样你就可以作为普通用户运行 Docker 命令；请务必使用你创建虚拟机时分配的用户名。这一简单的操作意味着你无需在每个 Docker 命令前输入 `sudo`：

```
$ sudo usermod -aG docker jadams
```

注销并重新登录以确保此配置已应用，然后运行一个简单的 `docker ps` 命令来列出正在运行的容器：

```
$ docker ps
```

当然，你还没有任何容器，所以不会看到任何结果，但如果命令运行无误且没有错误，你就知道作为普通用户运行 Docker 命令的权限已经设置好了。

使用 `docker-compose` 构建 Docker 容器至少需要一个 `docker-compose.yml` 文件，但你也会使用 `Dockerfiles`。这些文件确切地告诉 Docker 如何构建一个容器镜像，包括用于构建所有内容的基础 Linux 操作系统。例如，即使你的 Docker 主机运行的是 Ubuntu，容器也可以运行 Alpine、Fedora 或任何其他基础 Linux 操作系统镜像。

由于容器构建过程完全是自动化的，你需要提供邮件服务器构建的每个组件的详细信息，包括之前在虚拟机中构建邮件服务器时自动完成的事情。这是容器化应用部署的核心。你定义你想要的，然后你的应用服务每次都按照相同的方式构建。我会在我们进行的过程中解释这些。

登录你的 Docker 主机，创建一个名为 `mailserver` 的文件夹，使用 `cd` 进入该文件夹，并创建一个名为 `docker-compose.yml` 的文件。将以下内容添加到文件中：

注意

这是用 YAML 编写的，因此每行缩进使用两个空格，而不是制表符，以确保正确的间距。

```
version: '2.1'
services:  ➊
postfix:
restart: always
hostname: mail.devops.lab
build: ./postfix  ➋
container_name: postfix
ports:
- "25:25"  ➌
volumes:  ➍
- 'mail:/var/mail'
- 'home:/home'
- 'postfix-certs:/etc/ssl'
dovecot:
restart: always
hostname: mail.devops.lab
depends_on:
- postfix
build: ./dovecot  ➋
container_name: dovecot
ports:
- "143:143"  ➌
volumes:  x
- "mail:/var/mail"
- "home:/home"
- "dovecot-certs:/etc/dovecot/private"
volumes:  ➍
mail:
home:
postfix-certs:
dovecot-certs:
```



### Docker Compose 配置文件与服务构建

文件以 `services:` 条目开始，包含名为 `postfix` 和 `dovecot` 的服务 ➊。在 `postfix` 和 `dovecot` 下方所有缩进的参数都归属于各自的服务。`build:` ➋ 命令告诉 `docker-compose` 基于 `postfix` 和 `dovecot` 子目录中的文件构建容器镜像。`ports:` ➌ 条目告诉容器分别暴露端口 `25` 和 `143`，将容器的端口 25 和 143 映射到主机的端口 25 和 143。这些是 Postfix 和 Dovecot 所需的入站和出站端口，以便任何尝试连接到 `docker.devops.lab` 主机的系统都能访问它们。当你在虚拟机中部署这些应用时，这些端口会自动可用，但容器与主机系统是完全隔离的，不会继承这些设置。你必须显式定义它们。

最后，告诉 `docker-compose` 创建四个持久化卷（`volumes:` ➍），这些卷在容器停止或重启后仍会保留数据。如果没有持久化卷，用户的邮件和邮件文件夹在每次容器停止后会消失，系统证书也会改变，导致像 Evolution 这样的邮件客户端在每次容器启动时都需要重新请求授权。最后的 `volumes:` 条目（与 `services:` 保持相同的缩进）为 `postfix` 和 `dovecot` 服务中使用的持久化卷提供了名称 ➍。没有它们，容器构建将会失败。通过在每个容器中添加相同的卷，容器可以共享对这些目录中数据的访问，这简化了这两个服务协同工作的方式。

保存 `docker-compose.yml` 文件，然后在 `mailserver` 目录中创建一个名为 `postfix` 的新文件夹。在该文件夹中，创建一个名为 `Dockerfile` 的新文件，并添加以下内容：

```
FROM ubuntu:20.04
# Create a system user, a trusted network and other variables
ENV MYUSER jadams ➊
ENV MYPASS mypassword ➋
ENV TRUSTED_NETWORK 10.128.1.0/24 ➌
ENV HOSTNAME devops.lab ➍
ENV DEBIAN_FRONTEND noninteractive
# Install the debconf utilities, and in copy the pre-configured files
RUN apt update && apt install -y debconf-utils openssl ➎
RUN useradd -rm -d /home/${MYUSER} -s /bin/bash \
-p "$(openssl passwd -1 ${MYPASS})" ${MYUSER}
WORKDIR /usr/src/app ➏
COPY postfix-debconf ./
RUN sed -i "s|TRUSTED_NETWORK|${TRUSTED_NETWORK}|g" postfix-debconf ➐
RUN sed -i "s|HOSTNAME|${HOSTNAME}|g" postfix-debconf
RUN debconf-set-selections postfix-debconf ➑
# Install Postfix ➒
RUN apt install -y postfix
EXPOSE 25
CMD [ "/usr/sbin/postfix","start-fg"] ➓
```

### Dockerfile 详细说明

文件以基础操作系统 Docker 镜像开始，这很可能与你用于 `mail.devops.lab` 虚拟机的 Ubuntu 版本相同。`FROM` 告诉 `docker-compose` 下载并使用该特定版本的 Ubuntu 镜像。由于你使用的是 Ubuntu，后续所有命令都将针对该发行版，例如使用 `apt` 安装包。如果你使用的是 Fedora，这些包命令将使用 `yum`。

然后，`Dockerfile` 设置了五个环境变量，这些变量保存你可以传递给容器化应用及其内部运行的脚本的值。`MYUSER` ➊ 和 `MYPASS` ➋ 变量在运行的容器内创建一个具有该密码的用户。将这些设置为你需要的任何值。请注意，这种方式**非常不安全**，因为你的凭据会暴露。有使用 Docker secrets 的替代方法，这将是一个不错的业余项目供你自行探索。目前，这种暴露的方式使得整个过程更加清晰易懂。

`TRUSTED_NETWORK` ➌ 变量在此定义，稍后会被复制到 `postfix-debconf` 配置文件中，允许 `10.128.1.0/24` 子网上的任何服务器访问你的邮件服务器。这是一项安全措施，防止不在你网络上的系统使用你的系统发送和接收邮件。如果省略它，你实验网络中的机器将无法连接。

`HOSTNAME` ➍ 变量设置邮件服务器的主机名，同样使远程连接能够正常工作。在此示例中，重复使用你在虚拟机示例中使用的同一个主机名 `docker.devops.lab`。由于之前所做的 DNS 修改，它将正确解析到 Docker 主机。

第一个 `RUN` ➎ 命令告诉 `docker-compose` 更新 Ubuntu 仓库信息并安装 `debconf-utils` 和 `openssl`。前者是一个实用工具，允许你导入 Postfix 的配置数据（而不是像在虚拟机示例中那样交互式地输入这些信息），而 `openssl` 将在下一个 `RUN` 语句中用于为用户创建加密密码。接下来的 `RUN` 语句创建了一个 `Inbox` 文件夹、一个 `Sent` 文件夹，并为新创建的用户的 `mail` 目录设置了适当的权限。

`WORKDIR` ➏ 指令设置容器内的一个可选目录，用于存储你的配置文件。当 `postfix-debconf` 文件被复制到容器中时，它是从你工作站的 `postfix` 目录复制到容器的 `/user/src/app` 目录。这是一种便捷的方式，可以将你需要的文件（包括测试脚本、`*.tar` 文件和配置文件）填充到容器中。

下一步运行两条 `sed` 命令 ➐，将 `postfix-debconf` 中的纯文本占位符（`TRUSTED_NETWORK` 和 `HOSTNAME`）替换为环境变量 `10.128.1.0/24` 和 `devops.lab`。更改完成后，对 `postfix-debconf` 运行 `debconf-set-selections` 以导入这些值 ➑。完成所有预配置后，下一个 `RUN` 命令安装 Postfix 和 Dovecot，正如你在虚拟机中所做的那样 ➒。

`EXPOSE` 行在技术上来说是多余的，因为你已经在 `docker-compose.yml` 文件中定义了端口 25，但保留这一行作为访问 SMTP 所需端口的提醒也无妨。在此示例中，Docker 主机将端口 25 及稍后的端口 143 上的请求转发给监听这些端口的运行中的容器。

最后，`Dockerfile` 指示 `docker-compose` 执行启动 Postfix 前台进程的命令。

### 创建 postfix-debconf 配置文件

现在，在你的 `postfix` 文件夹中创建一个名为 `postfix-debconf` 的新文件。这将导入必要的 Postfix 设置，这样你就不需要手动输入它们（就像在虚拟机安装中那样）或编辑容器内的配置文件。我使用 `debconf`（一个显示系统上安装的各种应用的系统配置的实用工具）创建了以下示例。如果你在虚拟机邮件服务器上安装 `debconf` 并运行 `debconf-get-selections > postfix-debconf`，输出文件的内容将包括各种应用的设置，包括 Postfix。你需要删除所有与 Postfix 无关的内容，以便将信息用于你的 Postfix 容器，并且欢迎你自行尝试，但我的以下示例已经设置完毕。

将以下内容添加到 `postfix-debconf` 文件中：



`debconf` `postfix/destinations` `string` `HOSTNAME, mail, localhost.devops.lab, , localhost`
`debconf` `postfix/newaliases` `boolean` `false`
`debconf` `postfix/relayhost` `string`
`debconf` `postfix/kernel_version_warning` `boolean`
`debconf` `postfix/sqlite_warning` `boolean`
`debconf` `postfix/retry_upgrade_warning` `boolean`
`debconf` `postfix/mynetworks` `string` `127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 TRUSTED_NETWORK`
`debconf` `postfix/lmtp_retired_warning` `boolean` `true`
`debconf` `postfix/rfc1035_violation` `boolean` `false`
`debconf` `postfix/compat_conversion_warning` `boolean` `true`
`debconf` `postfix/procmail` `boolean` `false`
`debconf` `postfix/recipient_delim` `string` `+`
`debconf` `postfix/mailname` `string` `devops.lab`
`debconf` `postfix/main_cf_conversion_warning` `boolean` `true`
`debconf` `postfix/tlsmgr_upgrade_warning` `boolean`
`debconf` `postfix/chattr` `boolean` `false`
`debconf` `postfix/dynamicmaps_conversion_warning` `boolean`
`debconf` `postfix/root_address` `string`
`debconf` `postfix/mailbox_limit` `string` `0`
`debconf` `postfix/protocols` `select` `ipv4`
`debconf` `postfix/main_mailer_type` `select` `Internet Site`
`debconf` `postfix/mydomain_warning` `boolean`
`debconf` `postfix/relay_restrictions_warning` `boolean`

高亮显示的术语 `HOSTNAME` 和 `TRUSTED_NETWORK` 将在构建 Docker 镜像时，根据你在 *Dockerfile* 中定义的环境变量值自动替换。这是一种便捷的变量更新方式，无需编辑多个文件即可完成。

至此，Postfix 容器的配置已完成。你已经添加了构建和配置该服务所需的所有组件。如果你未使用我的 *Dockerfile* 示例中显示的默认值，请务必编辑 `MYUSER`、`MYPASS` 以及其他 `ENV` 变量，以满足你的需求。

这只是邮件服务器的一半，现在该创建 Dovecot 服务容器了。它还会设置与 Postfix Dockerfile 中匹配的用户名和密码，因此在此过程中，它会在创建相应的邮件目录并安装 Dovecot 软件包之前，先安装 `openssl`。

在新的 *dovecot* 子文件夹中创建一个新的 *Dockerfile*，并添加以下内容：

```
FROM ubuntu:20.04
# 创建一个系统用户
ENV MYUSER jadams
ENV MYPASS mypassword
ENV DOCKER_HOST 10.128.1.6
ENV DEBIAN_FRONTEND noninteractive
# 安装 openssl
RUN apt update && apt install -y openssl
RUN useradd -rm -d /home/${MYUSER} -s /bin/bash \
-p "$(openssl passwd -1 ${MYPASS})" ${MYUSER}
RUN mkdir -p /home/${MYUSER}/mail/INBOX && \ ➊
touch /home/${MYUSER}/mail/Sent && \
chown ${MYUSER}:${MYUSER} /home/${MYUSER}/mail -R
## 安装 Dovecot
RUN apt install -y dovecot-core dovecot-imapd dovecot-pop3d ➋
EXPOSE 143
CMD [ "/usr/sbin/dovecot","-F"]  ➌
```

第二个 *Dockerfile* 的开头与 Postfix 的类似，但随后会在容器内创建 Dovecot 存储邮件所需的文件夹，并设置正确的权限 ➊。这与你之前安装的 VM 版本中的操作应很相似。然后，该 *Dockerfile* 会指示 `docker-compose` 安装必要的 Dovecot 软件包 ➋，并在前台启动服务 ➌。

> **注意**：服务不能在 Docker 容器中*守护化*。如果它们这样做，容器将会不断重启。这就是为什么这些容器要在前台运行应用程序。对于 LXC 容器则并非如此，它们更像 VM，可以在没有显式守护进程在前台运行的情况下启动和运行。

总结一下这里发生的事情：你首先在 *docker-compose.yml* 文件中定义服务，然后创建 *Dockerfile* 为两个容器设置基础操作系统，安装运行 Postfix 和 Dovecot 所需的应用程序，配置环境变量，并通过最终的 `CMD` ➓ 在运行的容器中执行命令以启动邮件服务器服务。

如你所见，你必须定义你想要的一切（而不是你不需要的）。生成的容器与你之前的 VM 相比将很小，虽然它们是独立的，但它们会相互通信并共享提供电子邮件服务所需的一切。

现在，你可以构建已定义的 Docker 镜像并运行容器了。如果尚未进入 *mailserver* 目录，请导航到该目录（在终端中运行 `pwd` 命令可显示当前工作目录），然后运行

```
$ docker-compose up -d
```

就这样！这将首先构建 Docker 镜像，然后依据这些镜像启动容器。你将看到 shell 输出显示 `docker-compose` 正在执行构建步骤，包括下载每个容器中使用的 Ubuntu 镜像、运行 `apt` 更新以及其余命令。当构建完成时，它将释放控制台（`-d` 标志告诉 `docker-compose` 在后台启动容器并使其保持运行状态）。

执行 `docker ps` 命令确认你的容器正在运行：

```
$ docker ps
CONTAINER ID   IMAGE                COMMAND                    CREATED        STATUS          PORTS                  NAMES
a71e3f2c7599   mailserver_dovecot   "/usr/sbin/dovecot -F"     5 hours ago    Up 5 seconds    0.0.0.0:143->143/tcp   postfix
2b39252097d1   mailserver_postfix   "/usr/sbin/postfix s..."   5 hours ago    Up 23 minutes   0.0.0.0:25->25/tcp     postfix
```

前面示例输出中的标题跨两行显示，但它们表明名为 *dovecot* 的容器正在从名为 *mailserver_dovecot* 的镜像运行，且端口 `143` 已开放。它还创建了一个名为 *postfix* 的容器，该容器从名为 *mailserver_postfix* 的镜像运行，且端口 `25` 已开放。如你所见，`docker-compose` 会自动创建以容器文件所在目录根目录命名的 Docker 镜像。

如果你想知道这些容器有多小，可以运行 `docker ps -s` 来查看包含大小的输出。在我的示例中，*dovecot* 容器仅为 110MB，而 *postfix* 容器为 168MB。虽然相对较小，但它们包含了运行邮件服务所需的一切。

邮件服务器容器运行后，回到你工作站上的 Evolution 并添加一个新的电子邮件帐户，这次使用你在 *Dockerfile* 中设置的用户名和密码，以及格式为 `<用户名>@devops.lab` 的电子邮件地址。接受并保存证书凭据，你就可以开始收发邮件了！

## 结论

在本章中，你成功地将本地邮件服务器部署为虚拟机以及 Docker 容器。现在，你可以将该邮件系统用于实验室中任何其他需要电子邮件功能的服务器。

在下一章中，你将按照类似的步骤，使用 Linux、Apache 网络服务器、MySQL/MariaDB 数据库服务器以及 PHP 脚本语言来搭建一个 LAMP 服务器。配置完成后，你将能够创建任意数量的网站，包括用于文档或数据库驱动的 Web 应用程序的 MediaWiki 或 WordPress 站点。你还将学习如何部署 RainLoop 网络邮件应用程序，该应用程序利用 LAMP 技术栈，提供了基于浏览器的界面，可充分发挥你新邮件服务器的优势。


