# 5. 搭建 LAMP 栈：Apache 和 PHP

LAMP 栈是 Linux 与 Apache、MariaDB 或 MySQL 以及 PHP 的组合，它为创建网站和 Web 应用提供了一个强大且通用的平台。这对于你的 Linux 实验室来说是一个完美的补充，因为它可以成为各种免费和自定义软件工具的基础。

在本章中，你将开始通过安装和配置 Apache 来搭建 LAMP 栈，让一台服务器提供两个独特的网站。作为该过程的一部分，你将安装 PHP 并部署基于 PHP 的 RainLoop 网络邮件应用，以配合上一章设置的邮件服务器工作。最后，你将使用 Docker 将你的部署容器化，以展示各个服务如何协同工作，从而实现更快速、可重复的编码。在下一章中，你将安装 MariaDB（或 MySQL）以完成整个栈。

## 为什么要用 LAMP？

Apache，正式名称为 Apache HTTP Server，是一款免费、开源、跨平台的 Web 服务器软件，为超过 65% 的网站提供支持。当与 PHP 编程语言、MariaDB 和 Linux 结合时，它成为诸如 WordPress、Drupal 和 Joomla 等流行内容管理平台，OpenCart 等购物车应用，以及 Webmin 和 Adminer 等管理工具的基础。Apache 稳定、文档齐全，并且已经过数十年的测试和运行，这意味着如果你需要帮助，可以轻松找到有用的在线示例、教程和技巧。

PHP 已经发展成为 Apache 的可靠伴侣，不仅为自定义应用提供了一个通用的环境，还提供了一个与*应用程序编程接口（API）* 交互的健壮框架。从 Spotify 音乐平台到 Facebook 再到 Weather Underground，许多流行的第三方应用都依赖于此。这些以及许多其他 API 允许你在自己的自定义应用中使用 LAMP 服务器来整合远程数据并操作第三方服务。

## 配置 Web 服务器虚拟机并安装软件包

按照第 2 章所述，通过在 Proxmox 中创建一个新的 Ubuntu 虚拟机（无论是从头创建还是克隆现有服务器）来开始你的 Web 服务器部署。为该服务器至少分配 16GB 存储、2GB 内存，并在你的私有网络上分配一个静态 IP 地址。由于你在第 4 章中创建的 *docker.devops.lab* 主机地址为 `10.128.1.6`，那么请给此服务器分配地址 `10.128.1.7`。你可以分配实验室子网（`10.128.1.0/24`）池中的任意 IP 地址，但为了简单起见，请使用下一个未使用的 IP 地址。

值得一提的是，Proxmox 提供了预构建的模板，可以一步到位为你提供完整的 LAMP 栈（以及其他栈）。如果你喜欢，可以随意尝试这些模板，但为了本章和下一章，你将从头开始部署一台服务器，以了解所有活动部件是如何组合在一起的。

## 更新 DNS 设置以添加网站

与本书中的其他步骤一样，你将从更新 DNS 服务器条目开始，以便能够使用真实域名（而不仅仅是 IP 地址）解析以下示例中的每个网站。在你的新虚拟机部署期间，请登录你的 DNS 服务器，并按照第 3 章所述为此服务器添加一个新的 *A 记录*条目。分别在正向和反向区域文件中输入`主机名`和`IP 地址`。同时添加一个名为 `myserver` 的 `CNAME` 条目，指向 *web.devops.lab*：

```
--snip--
web          IN A        10.128.1.7
myserver     IN CNAME    web
--snip--
```

在前面的示例中，完全限定域名（FQDN）被简化为其最基本的形式 `web` 和 `myserver`，不带末尾点号。当 DNS 处理单个域时，这些是有效的条目。`myserver CNAME` 条目充当 `web A` 记录的别名。两个地址——*web.devops.lab* 和 *myserver.devops.lab*——都会解析到具有相同 `10.128.1.7` 地址的主机。

尽管两个 DNS 名称解析到同一台物理主机，但 Apache 会将它们视为不同的目标，允许你在同一台服务器上创建两个不同的网站。你可以使用此技术在单个物理或虚拟服务器上创建任意数量的网站。

注意

在保存并运行 `rndc reload` 以应用你的 DNS 编辑之前，不要忘记递增每个 DNS 区域文件中的`序列号`。如果你对 DNS 条目进行了更改但未递增序列号，则你的更改将不会生效。

每次更改 DNS 后，在工作站上执行 `ping` 或 `dig` 命令来测试 DNS 条目：

```
$ ping web.devops.lab
$ dig web.devops.lab
$ dig myserver.devops.lab
```

`dig` 命令的输出应类似于以下内容：

```
; > DiG 9.11.2 > myserver.devops.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 42360
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2
;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: b5755587306b17e9d136aed85e8480a10761b848f40f5f41 (good)
;; QUESTION SECTION:
;myserver.devops.lab.         IN    A
;; ANSWER SECTION:
myserver.devops.lab.     172800  IN   CNAME  web.devops.lab.
web.devops.lab.          172800  IN   A      10.128.1.7
--snip--
```

输出包含大量信息，但最后两行显示了你所提出的"问题"的答案——你在 `dig` 命令后输入的内容——即你的 DNS 区域文件中的正确条目。

在 *web.devops.lab* 主机虚拟机启动并运行且 DNS 设置完成后，你就可以安装 Web 服务器的基础软件包了。

## 安装核心 LAMP 软件包

搭建 LAMP 栈需要的不仅仅是 Apache 基础应用；你还需要安装使 Apache 能够理解 PHP 并与 MariaDB 数据库通信的模块。这些模块允许你的 Web 服务器运行 PHP 文件，以便在请求页面时解释和编译代码。此外，你还需要安装一些软件包，以便稍后让你的 Web 服务器能够运行 RainLoop 网络邮件。

在 Ubuntu 22.04 上安装以下 Apache 和 PHP 软件包：

```
$ sudo apt update && sudo apt install apache2 \
php8.1 libapache2-mod-php8.1 php8.1-common \
php8.1-curl php8.1-xml php8.1-mysql php-date \
php8.1-fpm php8.1-json php8.1-cli
```

注意

Ubuntu 22.04 使用 PHP 8.1，而较旧的 Ubuntu 20.04 使用 7.4，Ubuntu 18.04 使用 7.2。

有两个值得注意的软件包是 `libapache2-mod-php8.1` 和 `php8.1-mysql`。`libapache2-mod-php8.1` 软件包为 `apache2` 提供了 PHP 模块，使服务器能够理解和处理 `.php` 文件（以及你想要正确解析 PHP 的其他扩展名的文件）。没有这个模块，你的 Web 服务器将只会以纯文本形式显示 `.php` 文件。`php8.1-mysql` 软件包提供了允许 PHP 和 MariaDB（或 MySQL）相互通信的模块。在构建你要从数据库读取数据以及向数据库写入数据的 PHP 应用时，这个模块是必需的。

当软件包安装完成后，Apache 会自动启动，并且会运行两个重要的目录：`/var/www/html`，它是你文件的默认根目录；以及 `/etc/apache2/`，它包含默认的 Web 服务器配置文件。主配置文件是 `/etc/apache2/apache2.conf`，它定义了从应创建的日志文件、到应处理的并发请求数、再到站点级文件权限的所有内容。你可以根据不同的需求配置这些设置，但暂时保留默认设置。


## 创建两个 Web 服务器目录

如前所述，单个 Apache 实例可以为两个或更多不同的域名提供内容服务。为了了解其工作原理，我们将创建两个网站，因而需要两个网站目录：一个位于默认目录位置，另一个位于新目录中，用于存放运行简单应用程序所需的文件。

在退出 shell 之前，请在 `/var/www/` 下创建一个名为 `myserver` 的新目录，并将其所有权更改为 `www-data` Apache 用户。在每个命令前加上 `sudo` 以提供必要的 root 权限：

```
$ sudo mkdir /var/www/myserver
$ sudo chown www-data:www-data /var/www/myserver
```

这个新目录将成为您的第二个网站的文档存放位置。

要测试您的 Web 服务器，请打开浏览器并访问您提供的域名，本例中为 `http://web.devops.lab`。如果一切正常，说明您已成功修改 DNS 记录，网络配置正确，Web 服务器上的 80 端口已开放，且 Apache 已正确配置。虽然这看似小事，但看到欢迎页面时仍会让人感到欣慰。

注意

端口 80 和 443 是 Web 服务器的默认端口。在第 4 章创建 SMTP 服务器时，使用的是端口 25。

现在，将浏览器指向 `http://myserver.devops.lab` 来测试您创建的 `CNAME`。这一步略显平淡，因为它显示的是与刚才相同的欢迎页面。不过，只需对 Apache 进行一些修改，您就可以在同一台主机上快速定义两个完全独立的网站。

## 在 Apache 中定义两个不同的网站

为了创建两个独立的网站，您需要编辑 `/etc/apache2/apache2.conf` 中的 Apache 参数，并在 `/etc/apache2/sites-available` 目录中添加单独的站点配置文件。本质上，`apache2.conf` 文件为 Apache 设置了服务器全局配置值。这些设置与通常用于打开或关闭服务器上特定端口的防火墙规则不同。这个文件用于设置网站权限，例如哪些文件可以被提供，以及哪些远程机器可以访问它们。而 `/etc/apache2/sites-available` 中的命名文件则控制特定网站的参数，包括其文件存储的目录。

由于您将运行 `web` 和 `myserver` 两个站点，请打开 `/etc/apache2/apache2.conf` 并找到如下所示的默认指令：

```
--snip--

Options Indexes FollowSymLinks ➊
AllowOverride None ➋
Require all granted ➌

--snip--
```

此配置文件中的 `Indexes` 和 `FollowSymLinks` 指令 ➊ 告诉 Apache，如果缺少 `index.xhtml` 或 `index.php` 这类文件，允许服务器返回目录列表，并且可以跟随指向服务器其他位置的 `symlinks`（也称为软链接）。您可以通过将文件 `/var/www/html/index.xhtml` 重命名为 `/var/www/html/index`，然后访问 `http://web.devops.lab` 来测试此效果。由于上述配置中包含了 `Indexes` 选项，您将看到一个目录列表。

`AllowOverride None` 指令 ➋ 告诉 Apache 不要处理在外部 `.htaccess` 文件中找到的任何指令。这种文件可以放置在 Web 服务器目录的根目录或其任何子目录中。使用 `.htaccess` 文件是更改网站运行方式的便捷方法，但这样做也容易让用户破坏一些设置，例如设置会覆盖您安全策略的规则。这也是为什么默认将其设置为 `None` 的原因之一。如果您将该指令设置为 `AllowOverride All`，或为站点提供特定条目（例如要求授权），那么这些 `.htaccess` 指令将优先被 Web 服务器处理，从而取代 `apache2.conf` 中的指令。

`Require all granted` 指令 ➌ 告诉 Apache 允许来自*任何*域名的服务器的 HTTP 请求。您可以将此指令更改为 `Require host devops.lab`，以将其限制在您的 Linux 实验域内。

默认索引文件的可接受名称在模块配置文件 `/etc/apache2/mods-available/dir.conf` 中指定，其中包含 `index.xhtml` 和 `index.htm`。默认情况下，列表如下所示：

```
DirectoryIndex index.xhtml index.cgi \
index.pl index.php index.xhtml index.htm

```

将其修改为如下形式，将 `index.php` 放在首位：

```
DirectoryIndex index.php index.xhtml index.cgi \
index.pl index.xhtml index.htm

```

当您之前安装 PHP 和 XML 模块时，`index.php`、`index.cgi` 和 `index.xhtml` 文件会自动添加到默认索引文件列表中。这意味着，如果在网站的根目录中找到任何一个匹配这些名称的文件，它将会被显示，而无需在 URL 中显式添加（例如 `http://web.devops.lab/index.php`）。

您的服务器将按照 `dir.conf` 文件中列出的文件名顺序，加载它找到的第一个匹配文件。因此，如果同一目录中同时存在 `index.xhtml` 文件和 `index.php` 文件，且 `index.xhtml` 在 `DirectoryIndex` 中排在首位，则服务器将加载 `index.xhtml` 而忽略 `index.php`。如果您在 `dir.conf` 中更改顺序，将 `index.php` 放在 `index.xhtml` 之前，服务器将默认加载 `index.php` 文件。请确保 PHP 文件列在首位。否则，如果 `index.xhtml` 和 `index.php` 文件同时放置在同一个 Web 目录中，访问像 `http://web.devops.lab` 这样的站点时，将加载 `index.xhtml` 文件，而不是 `index.php`。如果您正在运行 PHP 应用程序，这意味着默认 URL 将提供纯文本的 `index.xhtml` 文件，而不是包含所有脚本的 `index.php` 文件。文件列表顺序至关重要。

## 完成第一个网站的设置

默认情况下，`/etc/apache2/apache2.conf` 中的条目适用于位于 `/var/www` 下所有目录中的站点，包括网站文件的默认位置 `/var/www/html`，以及您在该目录树中创建的任何其他站点。如果您希望为 `myserver` 网站设置不同的指令，例如重定向某些 URL、加载额外的服务器模块或拒绝对特定文件的访问，则应在此文件中添加这些条目。有关 Apache 选项的更多信息，请参见 `https://httpd.apache.org/docs/2.4/sections.xhtml`。

注意

`apache2.conf` 中的 `<Directory>` 条目将其包含的指令应用于整个服务器，其中目录路径标识了 Web 服务器根目录的系统路径，默认为 `/var/www/`。由于此 `apache2.conf` 文件负责适用于所有网站的权限设置，因此它可以为每个网站包含单独的条目。

在 `/etc/apache2/apache2.conf` 中为 `myserver.devops.lab` 添加额外的站点特定指令，可能如下所示：

```
--snip--
 ➊
Options Indexes FollowSymLinks
AllowOverride None
Require all granted

 ➋
AllowOverride All

--snip--
```

第一个条目 ➊ 保持不变，适用于位于 `/var/www` 下的所有网站，现在包括 `html` 和 `myserver`。第二个条目 ➋ 包含一条指令 `AllowOverride All`，允许该站点从 `.htaccess` 文件中读取服务器设置，从而可以覆盖 `/etc/apache2/apache2.conf` 中的条目。尽管第一个条目中的 `Options` 和 `Require` 指令并未在第二个条目中显式定义，但它们仍然适用于 `myserver.devops.lab` 站点，因为其文档根目录位于 `/var/www/` 之下。唯一的区别是，`<Directory /var/www/myserver>` 条目覆盖了 `<Directory /var/www/>` 条目中的 `AllowOverride` 指令，从而允许 `myserver` 站点解析 `.htaccess` 文件。



## 正确配置 Apache 以提供网站服务

下一步需要映射服务器设置（网站名称和文件位置），这样当 Web 服务器收到针对特定域名的请求时，Apache 能够识别该请求，并从你之前设置的 `DocumentRoot` 目录中提供相应文件。

保存你的 `apache2.conf` 文件，然后在 `/etc/apache2/sites-available` 文件夹中找到默认的网站配置文件 `000-default.conf`。你需要将该文件编辑成如下示例所示的样子，将 `ServerName` 从 `www.example.com` 修改（或取消注释）为 `ServerName web.devops.lab`。文档根目录通常默认为 `/var/www/html`，但并不总是如此：

```
--snip--
ServerName web.devops.lab
ServerAdmin webmaster@localhost
DocumentRoot /var/www/html
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
--snip--
```

该文件为你的主站点设置了 `ServerName`，并将 `/var/www/html` 作为 `DocumentRoot`，同时还设置了日志路径和其他参数。你在此处应用的参数为你通过 `ServerName` 定义的网站中的所有网页设定了规则。由于 `000-default.conf` 中默认没有定义 `ServerName` 变量，因此需要取消该行的注释，并插入你默认服务器的主机名，在本例中为 `web.devops.lab`。

`000-default.conf` 文件以 `<VirtualHost>` 标签开头和结尾。每个 Apache 网站，即使是默认网站，都通过使用这些标签被设置为一个虚拟主机。此设置提供了灵活性，允许你在同一台服务器上创建任意数量的虚拟主机（即不同的网站）。你可以创建一个监听 80 端口的虚拟主机，再创建另一个监听 8080 端口的；可以让一个的文档根目录为 `/var/www/html`，另一个的为 `/var/www/myserver`，或者根据你的需要自定义每个指令。

保持该文件的其余部分不变并保存。在下一步中，此文件将成为你第二个网站的模板。你在单个 Apache Web 服务器上创建的每个网站都有自己的 `.conf` 文件，通常其名称与网站本身匹配，例如 `myserver.conf` 或甚至 `myserver.devops.lab.conf`。

## 创建并启用第二个网站

当你为第一个网站配置 Apache 时，`web.devops.lab` 默认是启用的。如果你使用 `ls -l` 命令查看 `/etc/apache2/sites-enabled` 目录，你会看到一个名为 `000-default.conf` 的链接文件，它指向回 `/etc/apache2/sites-available` 目录：

```
# ls -l /etc/apache2/sites-enabled
total
lrwxrwxrwx 1 root root 35 Apr  1 00:33 000-default.conf -> ../sites-available/000-default.conf
```

该文件存在于 `sites-enabled` 目录中，意味着该站点既可访问，也处于激活状态。

要创建第二个站点的配置文件，请使用 `cd` 命令进入 `/etc/apache2/sites-available` 目录，并在同一目录下将 `000-default.conf` 复制为一个名为 `myserver.conf` 的新文件。编辑新的 `myserver.conf` 文件，使其内容如下所示：

```
 ➊
ServerName myserver.devops.lab ➋
ServerAdmin webmaster@localhost
DocumentRoot /var/www/myserver ➌
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
```

此示例将服务器名称设置为 `myserver.devops.lab` ➋，并将 `DocumentRoot` 定位到 `/var/www/myserver` ➌。该网站还使用了默认的 80 端口 ➊，这意味着当 Apache 收到对 `http://myserver.devops.lab` 的请求时，它将提供来自 `/var/www/myserver` 目录的文件。Apache 监听请求，当它收到一个 `ServerName` 请求（即你网站的 URL）时，它会检查已启用的站点配置文件以寻找匹配项，并返回在你定义的 `VirtualHost` 的 `DocumentRoot` 目录中找到的页面。对 `http://web.devops.lab` 的请求将被单独处理，从 `/var/www/html` 提供内容。

为了让你的第二个网站有一些内容可以呈现给访客，请输入以下命令，将一行简单的文本输出到一个新的 `index.xhtml` 文件中：

```
$ echo "这是 myserver.devops.lab。" | sudo tee /var/www/myserver/index.xhtml
$ sudo chown www-data:www-data /var/www/myserver -R
```

这将在 `/var/www/myserver` 目录下放置一个 `index.xhtml` 文件，并通过 `chown` 命令将该文件的用户和组所有者更改为 `www-data`，为服务器提供一个用于测试的页面，并赋予默认的 Apache 用户和组访问它的权限。

在你的浏览器中看到这个简单的 `index.xhtml` 文件之前，你需要先启用 `myserver` 站点。Apache 包含一些工具，可以方便地启用站点（和模块）。运行 `a2ensite <配置文件名>`，然后重新加载 Apache 配置以应用更改：

```
$ sudo a2ensite myserver
$ sudo systemctl reload apache2
```

如果没有看到任何错误，你就可以测试你的两个网站了。打开一个浏览器，将其指向 `http://web.devops.lab`。你会看到 Apache2 Ubuntu 默认页面，告诉你网站已启动并正在运行，和之前一样。现在将浏览器指向 `http://myserver.devops.lab`。它应该会显示你那个简单的 `index.xhtml` 文件的内容：“这是 myserver.devops.lab。”

**注意**

不同的域名非常重要，这就是你要在 DNS 中设置它们的原因。它们提供了 Apache 可以用来引导 Web 请求的信息。两个网站都在 Web 服务器的 HTTP 端口 80 上监听请求，但域名告诉 Apache 为每个站点的内容使用不同的目录。如果你将浏览器指向 Web 服务器的 IP 地址，你**只会**看到默认站点，并且无法访问 `myserver` 站点。可以尝试访问 `http://10.128.1.7`。

现在你知道如何在单个 Web 服务器上创建任意数量的不同网站了，这比为每个要构建的站点都需要不同的物理或虚拟主机要简单得多（也高效得多）。

你可以自行尝试修改 `myserver.conf` 文件；尝试将默认端口从 80 改为 8080，并在 `/etc/apache2/ports.conf` 中添加 `Listen 8080`。完成这些编辑后，你可以使用 IP 地址（`http://10.128.1.7:8080`）来查看你的 `myserver` 站点（也可以通过域名 `http://myserver.devops.lab:8080` 访问）。使用不同的端口是将流量路由到 Web 服务器的常用方法。例如，你的 Proxmox 服务器使用的是 8006 端口而不是 80，这就是你通过 `http://<服务器名称或 IP>:8006` 访问其仪表板的原因。

## 拍摄快照以保留配置

在你的 Web 服务器启动并运行，并且正确配置了两个独特的网站之后，请在继续操作之前为宿主机拍摄一个 Proxmox 快照。快照会按系统当前状态制作一个副本，并允许你随时回滚到该状态。如果以后你把某些东西搞砸了，你总是可以回滚到 `web.devops.lab` 服务器的这个原始状态。

要拍摄快照，请进入 Proxmox 仪表板，在虚拟机列表中点击该服务器，然后在右侧面板中，点击 **快照** ➤ **拍摄快照**。为它命名并添加描述——我喜欢在快照名称中添加日期，并包含足够的信息来提醒我具体执行了哪些操作——然后应用。Proxmox 创建快照需要一点时间，你可以监控其进度。当快照创建完成时，Proxmox 会显示“任务 OK”，并且该快照将保持可用状态，以便你可以回滚到它。拍摄快照比从头重新创建虚拟机要快得多。

## 在你的网站中使用 PHP

既然你已经有快照作为备份，让我们开始使用 PHP 来创建和运行脚本化的软件应用程序，包括 RainLoop Webmail。你首先需要测试你的 PHP，以确保其安装和配置正确，能够处理任意数量的 PHP 脚本。

在最初的 Web 服务器安装过程中，你添加了 PHP 和 MariaDB (MySQL) 的模块，因此你无需再安装任何其他东西来使你的服务器正确处理 `.php` 文件。当你安装 PHP 模块时，它会被自动启用，因此，如果你列出 `/etc/apache2/mods-enabled` 目录的内容，你会看到输出中包含 `php8.1.conf` 和 `php8.1.load`。



### 测试 PHP 安装

下一步是测试 PHP 是否正常工作且配置正确。在 `/var/www/html` 目录下创建一个包含 `phpinfo()` 命令的 `test.php` 文件：

```
$ sudo vi /var/www/html/test.php
```

这个简单的 `phpinfo()` 命令会在加载时被解释和编译，当你在 `http://web.devops.lab/test.php` 访问它时，它会显示你的 Web 服务器详细信息（包括系统信息和已安装的模块）。

访问该页面后，你会看到 `phpinfo()` 生成的浅紫色和灰色表格。滚动页面查看各种设置。你会找到配置信息、系统变量以及关于服务器和 PHP 模块本身的大量数据。如果遇到任何问题，这里是开始故障排除的好地方。

如果由于某种原因 `test.php` 无法正常加载，请使用 `a2enmod` 命令（Apache2 启用模块的缩写）确保 PHP 模块已启用：

```
$ sudo a2enmod php8.1
Enabling module php8.1.
To activate the new configuration, you also need to run:
systemctl restart apache2
```

`a2enmod` 命令与你之前用于启用 `myserver` 网站的 `a2ensite` 命令类似。未启用的 Apache 站点配置将无法工作，这些站点及其功能（如 PHP）在运行 `a2enmod` 命令并重新加载（或重启）Apache 之前不会生效。

当 `a2enmod` 命令完成后，它会提示你通过输入以下命令重新加载 `apache2`：

```
$ sudo systemctl restart apache2
```

如果此命令成功执行，它将不会提供任何输出，但你可以使用 `status` 命令确认 Apache 正在运行：

```
$ systemctl status apache2
● apache2.service - The Apache HTTP Server
Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset:
Drop-In: /lib/systemd/system/apache2.service.d
└─apache2-systemd.conf
Active: active (running) since Wed 2022-04-20 16:00:07 UTC; 3min 27s ago
Process: 25672 ExecStop=/usr/sbin/apachectl stop (code=exited, status=0/SUCCES
Process: 12611 ExecReload=/usr/sbin/apachectl graceful (code=exited, status=0/
Process: 25677 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCC
Main PID: 25705 (apache2)
Tasks: 10 (limit: 4659)
-- snip --
```

这里你可以看到服务正在运行，它曾被停止、优雅地重新加载并启动。

> **注意：** 每当对 Web 服务器配置进行更改时，请务必重新加载或重启 `apache2`。

启用 PHP 后，你可以开始创建和部署基于 Web 的应用程序，例如 RainLoop。Apache 现在可以解释 PHP 代码，在请求 `.php` 文件时进行编译，并相应地返回内容。这是创建能够返回数据库内容、执行基于用户输入触发操作的函数等功能的动态网页的核心。当然，PHP 并不是你唯一的选择。你可以让 Apache 识别许多编程语言，包括 Perl、Python 和 Ruby，并且，正如你将在下一章中看到的，还可以识别许多外部工具和数据库，例如 MariaDB。

> **注意：** 良好的实践是不要将 `test.php` 这样的文件遗留到生产服务器的网站目录中。`phpinfo()` 命令会提供对 Web 服务器的详细洞察，使黑客容易利用它。

## 安装 RainLoop Web 邮件客户端

当你使用 Apache 和 PHP 设置好 Web 服务器后，就可以安装一个基于 Web 的应用程序来展示其高级功能了。具体来说，你将安装 RainLoop 的社区版，这是一个基于浏览器的电子邮件客户端，可用于连接到你在第 4 章中创建的 Postfix 和 Dovecot 邮件服务器。

**RainLoop 电子邮件客户端** RainLoop 是几种可用的 Web 邮件程序之一，它适合你的 Linux 实验室，因为它具有一系列易于理解和使用功能与特性，尤其是如果你熟悉像 Gmail 这样的工具。它通过 Web 浏览器提供所有典型的电子邮件功能，例如发送和接收电子邮件以及创建用于存储邮件的文件夹。RainLoop 社区版可从 `www.rainloop.net/repository/webmail/rainloop-community-latest.zip` 免费获取。

### 设置 RainLoop

要安装 RainLoop，请通过终端 shell 登录到 `web.devops.lab`，并使用 `wget` 下载 RainLoop 的 `.zip` 文件，但首先要安装 `unzip` 以便解压它：

```
$ sudo apt install unzip
$ wget https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip
$ sudo unzip rainloop-community-latest.zip -d /var/www/html/
```

使用 `-d` 标志运行 `unzip` 命令，可以让你告诉 `unzip` 将 RainLoop 解压到目标目录（省去一些步骤），本例中是将其解压到位于 `/var/www/html/` 的默认网站目录的文档根目录中。与安装二进制文件（例如 `.exe`、`.rpm` 或 `.deb` 包）不同，RainLoop 应用程序实际上只是一个装满 `.php` 文件和配置文件的文件夹。通过解压缩，你将文件移动到了网站根目录下的特定目录。

### 设置 RainLoop 权限

为了使 RainLoop 正常工作，请设置其所需目录和文件的权限。它的目录必须对公众可执行，文件必须对公众可读。

在 `/var/www/html` 目录内运行以下命令来查找目录和文件并更改其权限：

```
$ cd /var/www/html
$ sudo find . -type d -exec chmod 755 {} \;
$ sudo find . -type f -exec chmod 644 {} \;
$ sudo chown -R www-data:www-data .
```

`find` 命令与 `-type` 标志一起使用，适当地对目录（`-d`）和文件（`-f`）应用不同的读取、写入和执行属性。`chown` 命令将文件和目录的所有权更改为 `www-data` 系统用户，这是 Ubuntu 上 Apache 的默认用户。这在其他 Linux 发行版上可能不同。例如，在基于 Red Hat 的系统上，用户是 `apache`。



### 通过管理面板配置 RainLoop

完成基本设置后，您便可以通过 RainLoop 的网页管理面板完成邮件服务器配置。RainLoop 在安装时会自动创建所需的文件夹和文件，并利用 Apache 和 PHP 来提供应用服务。如果您按照之前的说明完成了安装，请打开浏览器并访问 `http://web.devops.lab/?admin`。使用默认凭据 `admin/12345` 登录。

通过“安全”菜单更改默认的 `admin` 密码。接着，点击**域**，将 RainLoop 配置为与您的邮件服务器协同工作，如图 5-1 所示。您需要设置两个参数（有关电子邮件的基础知识，请参阅第 4 章）：一个用于发送邮件（Postfix），另一个用于接收邮件（Dovecot）。对于邮件服务器目标，请使用您的 `mail.devops.lab` 虚拟机或 `docker.devops.lab` 容器化设置。请确保您计划使用的方案的 DNS 记录已正确配置。

![](img/523999_1_En_5_Fig1_HTML.png)

一张 RainLoop 域配置面板的截图，其中包含用于 IMAP 和 SMTP 的下拉框，并带有测试和更新详细信息的选项。

**图 5-1** RainLoop 域配置，已启用 STARTTLS 和短登录

IMAP 和 SMTP 服务器地址均为 `mail.devops.lab`，使用的端口号（分别为 143 和 25）与您在第四章设置 Evolution 时所用的相同。请务必为每个服务从**安全**下拉菜单中选择 **STARTTLS**，并在 **SMTP** 下取消勾选**使用身份验证**。如果您希望仅使用电子邮件用户名（例如 `jadams`，而非 `jadams@devops.lab`）登录，请勾选**使用短登录**复选框。输入所有设置后，点击**测试**。如果一切显示为绿色且工作正常，请点击**添加**（或**更新**）保存配置。

在离开管理面板之前，点击**登录**菜单，将默认域设置为 `devops.lab`，如图 5-2 所示。保持**尝试确定用户域**复选框为未勾选状态。这些是开始使用 RainLoop 所需的最低限度设置；您之后可以自行探索 RainLoop 的其他菜单。

![](img/523999_1_En_5_Fig2_HTML.jpg)

一张 RainLoop 管理面板登录屏幕菜单的截图，其中包含用于默认域的文本框和用于尝试确定用户域的复选框。

**图 5-2** 为 RainLoop 设置默认域名

注销并访问 `http://web.devops.lab`（不带 `/?admin`）。您会注意到登录表单与管理面板的不同之处，即第一个框中显示的是“电子邮件”。输入电子邮件用户名（例如 `jadams`，不带 `@devops.lab`）和您的密码。您应该会看到主要的**收件箱**视图。如果您之前使用 Evolution 发送和接收过电子邮件，这些邮件也会出现在 RainLoop 中。

> **注意：** 此电子邮件无需 `mail` 子域名即可使用，因为您已在 DNS MX 记录中配置了 `mail.devops.lab`。

## 将 Apache、PHP 和 RainLoop 部署为 Docker 容器

现在您已经了解了 Web 服务器各个部分的工作方式，接下来尝试使用可互操作的 Docker 容器（也称为*微服务*）进行相同的部署，搭建一个网页邮件服务器。与虚拟机部署不同，容器版本将每个组件拆分为独立的服务，即 `httpd`（Apache 和 PHP）、`rainloop`、`postfix` 和 `dovecot`，但它们都运行在同一台物理主机上，因此可以相互交互并轻松共享网络和存储卷。在之前的虚拟机示例中，Apache、PHP 和 RainLoop 运行在一台服务器上，而 Postfix 和 Dovecot 运行在另一台服务器上。这完全没问题，但也意味着有许多独立的移动部件，这会使维护和故障排除变得更加困难和耗时。容器允许您更改或更新应用程序的单个方面，而无需触及其它部分。

### 容器如何交互

每个不同的 Docker 服务，包括 `httpd` 和 `rainloop`，都将独立运行，但在同一台物理主机上，它们可以通信并共享存储。您还需要创建持久卷，可以将其视为每个服务都能看到和使用的共享驱动器。通过将 Apache 和 RainLoop 创建为独立服务，您可以修改其中一个而无需修改另一个。以这种方式构建应用程序时，您可以进行小的服务更改和更新，而无需重新部署所有内容。

### 准备 Docker 主机

与第四章中容器化版本的邮件服务器一样，您将在 Docker 主机 `docker.devops.lab` 上部署这些容器。为避免冲突，请确保您的 DNS MX 记录指向您的 Docker 主机，并且您为 Docker 邮件服务器部署的容器和镜像已停止，方法是执行一个简单的 `ping` 命令：

```
$ ping docker.devops.lab
```

要停止 Docker 主机上所有正在运行的容器，请执行以下命令：

```
$ docker container stop $(docker ps -aq)
```

该命令会返回所有正在运行容器的 ID 并停止它们。要移除这些容器（以便稍后可以重用容器名称），您可以运行 prune 命令来清除它们：

```
$ docker container prune
```

### 为 RainLoop 创建 Docker 上下文

在第四章的 Docker 邮件服务器示例中，您在 `docker.devops.lab` 上创建了一个名为 `myserver` 的目录，作为所有 Dockerfile 的根目录。您可以重用该目录并为新服务添加子文件夹，或者创建一个名为 `rainloop` 的新目录。我们选择后者，以暂时保持各部分的独立性。

在新 `rainloop` 目录中，创建四个子目录，每个子目录对应一个容器服务：

```
$ mkdir -p rainloop/{httpd,rainloop,postfix,dovecot}
```

在 `rainloop` 目录的根目录下，创建一个包含以下内容的 `docker-compose.yml` 文件：

```
version: '2.1'
services:
httpd:
build: ./httpd
restart: always
ports:
- "80:80"
container_name: httpd
volumes:
- 'rainloop:/var/www/html/rainloop'
rainloop:
build: ./rainloop
restart: always
container_name: rainloop
volumes:
- 'rainloop:/var/www/html/rainloop'
postfix:
restart: always
hostname: docker.devops.lab
build: ./postfix
container_name: postfix
ports:
- "25:25"
volumes:
- 'mail:/var/mail'
- 'home:/home'
- 'postfix-certs:/etc/ssl'
dovecot:
restart: always
hostname: docker.devops.lab
depends_on:
- postfix
build: ./dovecot
container_name: dovecot
ports:
- "143:143"
volumes:
- "mail:/var/mail"
- "home:/home"
- "dovecot-certs:/etc/dovecot/private"
volumes:
mail:
home:
postfix-certs:
dovecot-certs:
rainloop:
```

这与您在第四章创建的邮件服务器版本类似，但增加了两个服务（`httpd` 和 `rainloop`），以及两个容器共享的一个额外持久卷（该卷在容器重启时保留数据），这意味着 `httpd` 和 `rainloop` 容器都可以访问存储在那里的数据。`httpd` 容器（使用 PHP 构建 Apache）开放了端口 80 以处理 Web 请求。当它从 `/var/www/html/rainloop` 提供文件时，得益于共享卷，它实际上访问的是您在单独的 `rainloop` 容器中部署的文件。

和之前一样，`docker-compose.yml` 文件中定义的 `postfix` 和 `dovecot` 服务指向包含 Dockerfile 的子目录，并且它们分别暴露了端口 25 和 143。

在 `rainloop/dovecot` 目录中，重复使用上一章中使用的同一个 `dovecot` Dockerfile。同样地，在 `rainloop/postfix` 目录中，重复使用您创建的 `postfix` Dockerfile 和 `postfix-debconf` 文件。能够重用 Dockerfile 是容器化环境的优势之一；无需从头开始，并且每次都以相同的方式部署每个服务。



### 为 RainLoop 应用添加其他 Docker 容器

你要添加到现有 RainLoop 服务中的第一个全新容器服务是 `httpd`，它包含一个 `Dockerfile` 和一个在容器启动时执行的 `entry.sh` 脚本。像 `entry.sh` 这样的 Bash 脚本通常会被添加到容器项目中，用于在正在运行的容器内执行命令。相比之下，`Dockerfile` 构建的镜像预装了软件包和配置，但有些操作需要在容器实际运行时执行，例如获取实时 IP 地址。

在 `rainloop/httpd` 目录中，创建一个包含以下内容的 `Dockerfile`：

```
FROM ubuntu:22.04
ENV DOCKER_HOST 10.128.1.6
ENV MAIL_HOST docker.devops.lab
ENV DEBIAN_FRONTEND noninteractive
RUN apt update && apt install -y apache2 \
php8.1 \
libapache2-mod-php8.1 \
php8.1-common \
php8.1-curl \
php8.1-xml \
php8.1-mysql \
php-date \
php8.1-fpm \
php8.1-json \
php8.1-cli
ENV APACHE_RUN_USER www-data  ➊
ENV APACHE_RUN_GROUP www-data
ENV APACHE_LOG_DIR /var/log/apache2
ENV APACHE_RUN_DIR /var/www/html ➋
WORKDIR /usr/src/app
COPY entry.sh .
CMD ["bash", "entry.sh"] ➌
```

这个 `Dockerfile` 包含了之前在你的 `web.devops.lab` 虚拟机上安装 Apache 和 PHP 时所运行的相同命令。它还包含了一些环境变量，用于配置 Apache 以 `www-data` 用户身份运行 ➊，并将 `/var/www/html` ➋ 设置为网站的默认文档根目录。该目录将通过持久卷与 `rainloop` 服务容器共享。这些默认设置在你于虚拟机上安装 Apache 时已自动应用，但在此处你正在显式地定义它们。

为了向正在运行的容器添加变量，而不是在 Docker 构建过程中添加，你将在 `Dockerfile` 的最后一步运行一个 Bash 脚本，以输入正确的值，然后启动 Apache。

`entry.sh` ➌ 文件会将条目写入 `/etc/hosts` 和 `/etc/hostname`，从而为名称解析设置 IP 地址和主机名，以及设置完全限定域名以防止 Apache 出现警告。然后，它会以前台模式运行 `apache2` 服务来启动容器。

为此，请在 `rainloop/httpd` 目录中创建一个名为 `entry.sh` 的新文件，并添加以下内容：

```
#!/bin/bash
echo "${DOCKER_HOST}   ${MAIL_HOST}" >> /etc/hosts ➊
echo "${MAIL_HOST}" > /etc/hostname ➋
exec /usr/sbin/apache2 -D FOREGROUND ➌
```

这个 Bash 脚本 `entry.sh` 所做的编辑，是将 `Dockerfile` 中设置的 `ENV` 变量的内容，通过 `echo` 命令写入正在运行容器中的 `/etc/hosts` ➊ 和 `/etc/hostname` ➋ 文件。

**注意**

这些主机名条目并非严格必要，因为 Docker 容器可以通过名称相互解析，这要归功于 Docker 处理其自身网络和名称解析的方式。也就是说，此应用中的每个容器都可以通过名称自动解析 `docker-compose.yml` 文件中列出的任何其他容器，例如 `postfix`，而不仅仅是其 IP 地址。稍后，在配置 RainLoop 的 SMTP 和 IMAP 设置时，你可以使用容器名称 `postfix` 和 `dovecot` 作为服务器目标，而无需使用 `docker.devops.lab`，RainLoop 也能正常工作。

`entry.sh` 中的最后一条命令以前台模式启动 Apache。`-D FOREGROUND` ➌ 参数对于确保容器启动并保持运行状态至关重要。如果你尝试在没有此标志的情况下启动 Apache，容器将持续不断地重启。

最后，通过在新建的 `rainloop/rainloop` 目录中添加一个定义 RainLoop 服务的 `Dockerfile`，来创建第二个新服务：

```
FROM ubuntu:22.04
RUN apt update && apt install -y wget unzip ➊
RUN wget https://www.rainloop.net/repository/webmail/rainloop-community-latest.zip ➋
RUN mkdir -p /var/www/html/rainloop
RUN unzip rainloop-community-latest.zip -d /var/www/html/rainloop && \ ➌
chown -R www-data:www-data /var/www/html/rainloop/ && \  ➍
find /var/www/html/rainloop/ -type d -exec chmod 750 {} \; && \
find /var/www/html/rainloop/ -type f -exec chmod 640 {} \;
CMD tail -f /dev/null ➎
```

如你所见，这个 `Dockerfile` 包含了之前在虚拟机上构建 RainLoop 时通过命令行执行的所有指令。其中安装了 `wget` 和 `unzip` ➊，下载了 RainLoop 的社区版 ➋ 并将其解压到 `/var/www/html/rainloop` ➌，并且适当地更改了文件和目录权限 ➍。这与虚拟机版本略有不同。也就是说，访问 RainLoop 的 URL 将是 `http://docker.devops.lab/rainloop`。`Dockerfile` 中的最后一行 ➎ 本身不执行任何操作，除了在 `rainloop` 容器内创建一个前台服务。RainLoop 没有自己的服务，因为它只是一个包含 `.php` 及相关文件的文件夹，所以这条 `tail` 命令可以防止容器持续重启。

### 启动多容器 RainLoop Docker 应用

一切就绪后，运行 `docker-compose up -d` 来构建镜像、部署你的容器，并在完成后释放终端。这条简单的命令将构建容器镜像，然后启动你所有的容器：

```
$ cd ~/myserver/rainloop
$ docker-compose up -d
```

片刻之后，你将看到显示容器正在构建和启动的输出。现在你将拥有四个容器——`postfix`、`dovecot`、`httpd` 和 `rainloop`——它们可以相互通信并协同工作。由于它们都只包含所需的软件包，因此比单独的虚拟机小得多。它们占用的系统资源也更少，从而能够快速启动和重启。

当 `docker-compose` 完成后，以与之前相同的方式访问 RainLoop 的管理员和电子邮件登录页面，地址分别为 `http://docker.devops.lab/rainloop/?admin` 和 `http://docker.devops.lab/rainloop/`。在创建新域时，请记住，对于 SMTP 和 IMAP 服务器地址，你可以使用 `docker.devops.lab`，也可以仅使用 `postfix` 和 `dovecot`。如果你使用后者，你会注意到在 RainLoop 仪表板中，这些主机名被正确解析，这凸显了容器共享网络并具有正常工作的名称解析功能这一事实。`httpd` 容器将使用这些容器名称来正确解析这两个邮件服务。

### 排查 Docker 部署问题

如果你在 Docker 容器部署中遇到问题，可能是因为与先前生成的 Docker 镜像、容器和卷存在冲突。你可以使用 `docker system prune` 命令清除所有内容，但请小心操作。它将删除你迄今为止构建和部署的所有内容。它不会删除你的 `Dockerfile` 或你在主 `rainloop` 目录中创建的任何文件，但会删除之前运行 `docker-compose up` 命令时创建的容器、镜像和卷。

以下命令会停止并删除 Docker 项目，本质上为你提供了一个全新的起点。运行所有这些命令将删除你的镜像、容器和卷。当你将来进行任何 Docker 构建时，将会创建新的镜像、容器和全新的卷：

```
$ docker container stop $(docker ps -aq)
$ docker container rm $(docker ps -aq)
$ docker ps -a
$ docker image prune -a
$ docker volume prune
```

在容器中重建你的 Web 服务器，将使你清楚地了解你的技术栈如何工作，以及 Docker 如何使你能够将不同的服务组合在一起，构成一个强大的应用。



## 结论

在本章中，您已成功搭建了一台具备 PHP 功能的 Apache Web 服务器，并让它与现成的 Web 邮件程序 RainLoop 协同工作，该程序能够从您自己的实验室邮件服务器发送和接收电子邮件。这些核心能力——包括在单台服务器上设置多个虚拟主机以及添加 PHP——使您能够部署任意数量的自研或现成的 Web 应用。这仅仅是您所能实现功能的开端。

Docker 版本使用容器部署了相同的配置，让您初步体验了如何利用微服务来部署需要多个独立组件的应用。此练习还演示了服务之间如何交互，以及如何将其他服务转变为容器化应用以扩展其功能。

在下一章中，您将通过安装开源数据库服务器 MariaDB 来完成 LAMP 技术栈的构建。添加 MariaDB 将使您能够开发和使用更广泛的 Web 应用，包括简单的脚本以及像 WordPress 这样强大的 Web 内容管理工具。

