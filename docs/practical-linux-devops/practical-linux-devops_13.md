# 7. Web 服务器替代方案

在最近两章中，你已经对 Apache 进行了充分实践，配置了一个强大的 LAMP 堆栈来处理各种基于 Web 的应用程序。在本章中，你将了解一个常见的替代方案——流行的 `NGINX` Web 服务器。最后，你还会尝试几种适用于只需要轻量级快速解决方案的 Web 服务器替代方案。

在深入探讨 `NGINX` 之前，先尝试部署一个 `WordPress` 服务器。`WordPress` 是一个 PHP 应用，它使用 `MariaDB`（`MySQL`）作为后端来存储网站的所有内容。这是一种免费、灵活且强大的方式来部署具有专业外观的网站，更重要的是，它还提供一个良好的所见即所得界面，供一个或多个贡献者用来构建网站内容。

凭借你已有的 LAMP 堆栈知识，安装 `WordPress` 轻而易举。它充分利用了你现有的 LAMP 环境；并且与其他基于 PHP 的应用一样，只需下载一个 `.zip` 或 `.tar` 文件，并将其解压到新的或现有的 Web 目录（例如 `/var/www/html/`）即可完成安装。

## 部署 WordPress

安装 `WordPress` 最简单的方法是启动 Proxmox 上现有的 LAMP 虚拟机（或 LXC），通过 SSH 登录，然后下载最新版本。使用 `wget` 下载文件，并使用 `-O` 标志将其直接输出到你的网站目录。在命令末尾添加的 `-nc` 标志告诉 `wget` *不要覆盖*（即不覆盖）同名文件：

```
$ ssh user@lamp.develops.lab
$ sudo wget https://wordpress.org/latest.tar.gz -O /var/www/html/latest.tar.gz -nc
```

该文件是压缩格式，因此你可以使用 `gunzip` 解压 `.gz` 文件，这会留下另一个名为 `latest.tar` 的压缩文件。或者，你可以直接使用带有 `-z` 标志的 `tar` 命令，一步完成解压和解包操作：

```
$ sudo tar -xzvf /var/www/html/latest.tar.gz
```

结果将生成一个新目录 `/var/www/html/wordpress`，该目录初始归 `root` 所有，这可能会导致权限问题。使用 `chown` 命令将所有权更改为 `web-data` 用户：

```
$ sudo chown www-data:www-data /var/www/html/wordpress -R
```

设置好权限后，在浏览器中访问你的服务器，例如 [`web.devops.lab/wordpress`](https://web.devops.lab/wordpress)，即可看到图形化安装界面，如图 7-1 所示。使用 `WordPress`，你无需手动编辑刚刚下载的任何文件。

![](img/523999_1_En_7_Fig1_HTML.png)

`WordPress` 欢迎屏幕要求用户准备好数据库托管详情，或从 Web 主机获取这些信息以创建 `wp-config` 文件。

图 7-1

WordPress 初始设置界面的浏览器视图（选择语言后）

`WordPress` 会告知你它将尽力为你完成所有设置，并告诉你如何在必要时进行一些基本调整。要完成图形化安装，你需要：

*   `WordPress` 数据库的名称
*   数据库的用户名和密码
*   `MariaDB` 主机名

为了创建数据库（并为其分配用户），请回顾一下第 6 章的内容。你可以从命令行登录 `MariaDB`，或使用 `Adminer` 来完成这些任务。

首先，从命令行登录 LAMP 主机或全新虚拟机上的 `MariaDB`/`MySQL` shell：

```
$ mysql -u root -p
```

注意

如果由于权限原因导致 `mysql` 命令执行失败，你可以以 `sudo mysql -u root -p` 的形式运行上述命令，或者将你的用户添加到系统的 `mysql` 组中：`$ sudo usermod -aG mysql $USER`。请务必注销并重新登录以激活这些新权限。

登录后，执行 SQL 命令以创建新数据库：

```
MariaDB [(none)]> CREATE DATABASE wordpress;
```

创建一个具有访问 `wordpress` 数据库及其所有表权限的唯一用户。这是一项很好的安全措施，有助于区分你分配给 `MariaDB` 的各种用户和角色：

```
MariaDB [(none)]> CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'mypassword';
```

创建用户后，授予其访问 `wordpress` 数据库及其所有表的权限，在以下示例中标识为 `wordpress.*`：

```
MariaDB [(none)]> USE wordpress;
MariaDB [mydatabase]> GRANT CREATE, SELECT, INSERT, UPDATE, DELETE ON wordpress.* TO 'wordpress'@'localhost';
```

退出前，运行命令更新用户权限：

```
$ FLUSH PRIVILEGES;
```



### 创建 WordPress 系统用户

你的新 WordPress 站点实际上只是一个文件夹，但它可能没有正确的权限让图形化安装程序继续运行。也就是说，WordPress 需要能够*写入*网站目录中的某些文件，而不仅仅是读取它们。

要解决此问题，首先将 `/var/www/html/wordpress` 目录的权限更改为 `www-data`：

```
$ sudo chown www-data:www-data /var/www/html/wordpress -R
```

尾部的 `-R` 标志使更改递归生效，这意味着该文件夹及其所有子文件夹和文件现在归 `www-data` 所有。

在继续之前，最后一步是创建一个名为 `wordpress` 的新系统用户，并将该用户添加到 `www-data` 组。这将允许该用户读取和写入 WordPress 应用程序文件夹（你刚刚授予了 `wordpress` 该文件夹的所有权）：

```
$ sudo adduser wordpress
$ sudo usermod -aG www-data wordpress
```

### 完成 WordPress 安装

有了数据库名称、用户名和密码，就可以继续进行图形化的 WordPress 安装了。在设置界面中，输入你在 MariaDB 中创建的值，请注意，WordPress 在该视图中要求的*用户名*和*密码*就是你创建数据库用户时设置的值，在图 7-2 所示的示例中分别为 `wordpress` 和 `mypassword`。

![](img/523999_1_En_7_Fig2_HTML.jpg)

数据库连接设置界面，包含用于填写名称、用户名、密码、数据库主机和表前缀的文本框，以及一个提交按钮。

**图 7-2** 在 WordPress 设置中输入与刚刚在 MariaDB 中创建相同的值

如果一切顺利，WordPress 会提示你已准备好运行安装。在此步骤中，它会自动在你的 MariaDB 数据库中创建多个表，并用一些虚拟数据填充它们，以便你入门。如果出现*写入*错误，请仔细检查你的 `/var/www/html/wordpress` 目录权限。该文件夹应由 `www-data` 拥有，并且可读可写（模式 `755`）。

在 WordPress 进行配置时，它会提示你输入网站标题、用户名、密码、电子邮件以及搜索引擎可见性。这些内容可以随意设置，但请务必记下你输入的内容。对于电子邮件，你可以使用新的邮件服务器地址，例如 `jadams@devops.lab`。

WordPress 只需片刻即可完成安装。完成后，它会将你带到登录界面，你就可以开始运行了！

我不会在这里详细介绍如何使用 WordPress（网上有很多好资源），但欢迎您自由调整网站外观、添加插件和创建内容。

在继续安装和使用 NGINX Web 服务器之前，需要注意的是，你也可以在那里使用 WordPress。你安装的 NGINX 版本将包含 PHP 和 MariaDB，均为 WordPress 和其他 Web 应用程序做好了准备。

## 安装并配置 NGINX

与 Apache 一样，NGINX 也是一种常见的开源 Web 服务器。它因为轻量、易于配置，并且在服务静态网页（如 HTML 或 PHP 文件）方面特别高效而越来越受欢迎。事实上，一些研究表明，在服务静态页面方面，它比 Apache 快多达 2.5 倍。

当你继续阅读本节时，你会注意到许多 NGINX 的配置看起来很熟悉。例如，与 Apache 一样，使用 NGINX 可以在单个服务器上设置两个具有不同域名的不同网站。NGINX 也有 `sites-available` 和 `sites-enabled` 的配置目录，因此你对 Apache Web 服务器工作方式的熟悉程度在这里将很有价值。

### 手动安装 NGINX

在安装 NGINX 方面，你有很多选择，包括使用 Proxmox 模板（包含 *FastCGI* 和 MariaDB 以运行你的 PHP 应用程序）、在 Docker 主机上部署容器，或者通过一些基本的命令行操作手动安装。为了让你熟悉 NGINX，我们将从后者开始。

在此示例中，在 Proxmox 中部署一个基本的 Ubuntu 或 Debian LXC。它不需要超过一个核心和 512MB 的 RAM，但给该实例一个静态 IP 地址，例如 `10.128.1.61/24` 或你的 DevOps 实验室子网中下一个可用的地址。

在启动机器时，转到你的 DNS 服务器并在区域文件中添加两个条目。在你目前使用的示例中，这些文件是：

- `/etc/bind/zones/devops.lab.zone`
- `/etc/bind/zones/10.128.zone`

在第一个文件中，增加 `Serial` 条目，然后添加一个 `A` 记录和一个 `CNAME`。这里的想法是创建两个指向同一服务器的不同域名，就像你在 Apache 示例中所做的那样。这些添加到你的 `devops.lab.zone` 文件中的新条目将如下所示：

```
...
nginx.devops.lab.  IN    A       10.128.1.61
nginx2.devops.lab. IN    CNAME   nginx
```

你的 `10.128.zone` 文件中的单个条目将如下所示：

```
...
61.1  IN    PTR    nginx.devops.lab.
```

保存这些文件并通过运行 `rndc reload` 更新 DNS。你可以通过从你的工作站 ping 这两个新域名来测试你的 DNS。



### 配置 NGINX

在你新创建的 Ubuntu 或 Debian 基础实例上，通过 `sudo apt install nginx` 命令安装 `nginx` 包。这将创建 `/etc/nginx` 目录，所有配置文件都存储在此处。

与 Apache 类似，NGINX 有一个基础的 `nginx.conf` 文件，其中包含了 Web 服务器的所有核心设置。你在服务器上创建的虚拟主机网站都将继承此文件中列出的基础配置。你也可以直接在 `nginx.conf` 中定义虚拟主机，但这样做并不推荐，因为这会使配置文件变得臃肿且难以维护。更好的做法是在 `/etc/nginx/sites-available/` 目录中创建不同的站点，同时认识到它们会继承主 `nginx.conf` 文件中的某些功能。

在大多数情况下，`nginx.conf` 中的默认设置可以保持不变。此文件中有两行尤其重要。第 4 行内容如下：

```
...
include /etc/nginx/modules-enabled/*.conf;
...
```

这行配置告诉 NGINX 在该目录中查找你想与网站配合使用的任何服务器模块。

在 Ubuntu 22.04 的第 60 行（Ubuntu 20.04 的第 62 行），有一条类似的指令，告诉 NGINX 在哪里查找应该启用的站点。在本例中，你将拥有 `default` 站点（访问 `http://nginx.devops.lab` 时提供）和 `nginx2` 站点（访问 `http://nginx2.devops.lab` 时提供）：

```
...
include /etc/nginx/sites-enabled/*;
...
```

对于本例，你将保持默认网站（虚拟主机）不变，并为 `nginx2` 创建第二个站点。与 Apache 一样，NGINX 在配置方面有很多选择，包括启用 SSL（端口 443）以及添加 FastCGI 以支持 PHP 和其他功能的指令。现在，我们从基础开始。

在你的 `/var/www` 目录下创建一个名为 `nginx2` 的新文件夹，用于存放你的 HTML 文件：

```
$ sudo mkdir /var/www/nginx2
$ sudo chown www-data:www-data /var/www/nginx2
```

继续操作，在该目录中添加一个简单的 `index.xhtml` 文件，例如：

```
$ echo "NGINX 2 website" | sudo tee /var/www/nginx2/index.xhtml
```

有了这个文件，你将能快速看出该站点与默认网站的区别。

放置好 `index.xhtml` 文件后，继续在 `/etc/nginx/sites-available/` 目录中创建一个名为 `nginx2.devops.conf` 的配置文件。该文件将告诉 NGINX 监听 80 端口，从 `/var/www/nginx2/` 提供内容，并默认查找 `index.xhtml` 文件。它还将设置一个默认操作，即如果 URL 路径中没有明确指定文件（例如 `http://nginx2.devops.lab/` 与 `http://nginx2.devops.lab/index.xhtml` 对比），则加载 `index.xhtml` 文件。

内容如下：

```
server {
listen 80;
server_name nginx2.devops.lab;
root /var/www/nginx2;
index index.xhtml;
location / {
try_files $uri $uri/ =404;
}
}
```

要启用此站点，你需要为其创建一个符号链接到 `/etc/nginx/sites-enabled` 目录：

```
$ sudo ln -s /etc/nginx/sites-available/nginx2.devops.conf /etc/nginx/sites-enabled/nginx2.devops.conf
```

重新加载 NGINX 以运行测试，确认服务器进程正在运行：

```
$ sudo nginx -s reload
$ sudo nginx -t
```

**注意**：你也可以运行 `sudo nginx -s restart`，但如果由于配置错误导致失败，服务器将会停止运行。而 `reload` 操作则会尝试应用配置，但如果出现错误，不会杀死服务器进程。

就是这样！现在访问两个不同的 URL——`nginx.devops.lab` 和 `nginx2.devops.lab`——来查看结果。

## 使用 Proxmox 模板安装 NGINX

从头开始让 NGINX 运行起来相当直接，但 Proxmox 提供了一个现成的模板，你可以用其实现同样的目的。Turnkey 版本包括 NGINX 以及 Webmin（一个用于管理整个系统的图形化工具）、PHP (FastCGI)、MariaDB/MySQL 和 Adminer（一个基于浏览器的数据库交互工具）。如果你希望快速搭建一个网站，或许还想毫不费力地安装 WordPress 或其他应用程序，那么这个选项是一个不错的选择。

要安装此模板，请转到你的主 Proxmox 仪表板，点击 Proxmox 主机下的 *local* 存储图标，然后点击 **CT Templates** 菜单项。在该视图中，点击 **Templates** 按钮。这将弹出一个窗口，你可以从中选择名为 `turnkey-nginx-php-fastcgi` 的模板，如图 7-3 所示。

![](img/523999_1_En_7_Fig3_HTML.png)

**图 7-3**：在 Proxmox 中选择并下载 `turnkey-nginx-php-fastcgi` 模板

与你创建的其他 LXC 一样，为该系统指定一个名称、静态 IP 地址、一个核心和 1024MB 内存。如果你计划运行一个需要更强性能的 Web 应用程序，可以调整这些参数，但这些基本配置足以让你入门。

**注意**：如果你打算重用之前使用的 IP 地址（`10.128.1.61/24`），请销毁那个容器并创建一个新的。否则，请使用新的 IP 地址并相应地设置 DNS。否则，将会产生 IP 冲突，并导致一些真正的问题。

对于此类 Proxmox 模板，部分配置是在你首次登录后完成的。考虑到这一点，部署该模板，然后切换到 Proxmox 的 **Console** 视图，使用 `root` 和你设置的密码登录。

登录后，你会看到一系列屏幕，提示你为数据库设置 `root` 密码、设置用于报告的 admin 邮箱（你可以使用 "jadams@devops.lab" 作为示例），以及一些确认屏幕。可以随时跳过 *Backup and Migration* 选项。完成后，退出配置控制台。如果操作有误，你可以随时以 `root` 身份登录并运行 `turnkey-init` 命令来重新运行此配置。

如果你使用了之前示例中设置的 IP 地址（`10.128.1.61/24`），只需要将浏览器指向 `https://nginx.devops.lab`。你会收到自签名证书的警告（可以继续操作），然后会注意到内置的控制面板，它可以访问图形化 shell、Webmin 和 Adminer，如图 7-4 所示。

![](img/523999_1_En_7_Fig4_HTML.jpg)

**图 7-4**：基于 Turnkey 模板的 NGINX 仪表板，可访问 shell、Webmin 和 Adminer

这些都是可以用来管理 NGINX 服务器的便捷工具。**Webmin** 的登录用户是 `root`，密码是你首次创建 Proxmox 实例时设置的。如果你点击 **Adminer** 按钮并输入你的凭据——`adminer` 和你在后期配置步骤中设置的密码——你就可以登录并开始创建数据库、表和内容。

作为练习，尝试使用之前的说明创建一个独立的网站。你也可以在此服务器上部署 WordPress；只需确保创建了前面解释过的必要数据库和用户设置即可。

## 当只需要一点 HTTP 时

虽然有时候你需要像 Apache 或 NGINX 这样的完整 Web 服务器，但有时你只需要一个小型 HTTP 服务器来测试某些功能，无论是在你的工作站、容器中，还是在只需要临时 Web 服务的服务器上。针对这些情况，有一些现成的选项可以使用 Python 和 PHP CLI。



### Python 3 `http.server`

大多数现代 Linux 系统都预装了 Python 3，这是一种强大的编程语言，具有许多内置功能，包括 HTTP 服务。如果你的系统没有安装 Python 3，可以使用你的软件包管理器进行安装，例如：

```
$ sudo apt install python3
```

Python 包含多种功能，但现在你只需尝试使用 `http.server`，它会在运行命令的目录（默认）或你定义的目录中启动一个非常小的网络服务器。这是一种测试网络访问、简单 HTML 页面或目录列表的有用方法。我实际上曾将其作为一种快速而粗糙的文件服务器，用于从另一台机器访问并下载文件到我的工作站。

首先在你的 Linux 工作站上尝试一下，进入你的 `Downloads` 目录并启动 `http.server`：

```
$ cd ~/Downloads
$ python3 -m http.server
```

这是该命令最基本的选项，使用了默认设置。它会立即开始在当前目录的 8000 端口上提供内容。当你打开一个网页浏览器并导航到 `http://localhost:8000` 时，你将看到 `Downloads` 目录的内容。

你可以通过将端口号添加到命令末尾来使用其他端口，例如：

```
$ python3 -m http.server 8088
```

你也可以通过添加 `-d` 标志来指定当前工作目录以外的其他目录：

```
$ python3 -m http.server -d /var/www/html 8088
```

请注意，这些示例没有使用通用的 HTTP 端口 80。该端口（以及所有 1024 以下的端口）是被保留的，只有以 `root` 身份运行上述命令时才能使用（例如，使用 `sudo`）：

```
$ sudo python3 -m http.server -d /var/www/html 80
```

请继续尝试这个有用的服务，并考虑在你想测试简单的 Web 服务或网络连接时，在小型容器中使用它。

### 使用 PHP CLI 内置服务器

在第 6 章中，你使用 Apache、PHP 和 MariaDB 安装了一个完整的 LAMP 栈，但有时你只需要一个简单的测试环境来测试你的 PHP 代码。为此，你可以使用 PHP CLI，这是一种针对该语言的命令行解释器，允许你从 shell 运行 PHP 命令或将 PHP 文件作为网页提供。

要在你的 Linux 工作站或虚拟机上实现这一点，你需要安装 `php-cli`。它是一个广泛可用的软件包，不会给你的机器增加太多开销。使用你的 Linux 软件包管理器进行安装，例如：

```
$ sudo apt install php-cli
```

与 Python 3 服务器一样，`php-cli` 集成的服务器会暴露运行该命令的目录中的内容。可以通过添加目标目录标志 `-t` 来改变这种行为。使用该标志运行时的命令可能如下所示：

```
$ php -S localhost:8080 -t ~/Documents
```

与 Python 服务器不同，`php-cli` 服务器理解并解析 PHP 文件，这与你的 LAMP 栈（除了数据库部分）非常相似。这对于测试非常有用，并且可以通过在一个简单文件中使用 `phpinfo()` 命令来轻松观察到。在你想要提供服务的文件夹中放置一个包含以下内容的 `index.php` 文件：

```
<?php phpinfo(); ?>
```

当你启动该目录中的服务器并打开浏览器查看时，你会看到 PHP 配置页面，就像你在 LAMP 服务器上看到的那样。如果并将此页面与从完整 LAMP 栈访问的相同文件进行并排比较，你会注意到一些差异，但对于基本测试来说，`php-cli` 集成的服务器是难以超越的。

#### 在容器中运行 `php-cli`

下一章将深入探讨你的网络服务器的容器化和自动化部署，但值得花点时间展示如何通过几个简单的命令在 Docker 主机上运行 `php-cli` 服务器。如果你的需求有限，这是一种快速创建支持 PHP 的网络服务器的方法，而无需在你的工作站上永久安装任何东西。

幸运的是，开发 PHP 的优秀维护者提供了许多容器镜像，包括一个安装了 `php-cli` 的镜像，例如 `php:8.1-cli`。这意味着你只需在 Docker 主机（或安装了 Docker 的工作站）上运行该镜像，并在片刻之内就能使用集成的网络服务器。

在使用这个预构建的 Docker 镜像来运行你的容器时，需要记住的重要事项是，它默认不会暴露你的网络服务器端口，也不会自动连接到你的 DevOps 实验室网络。如果你直接运行默认镜像，它会运行一秒钟然后停止，这没什么用。通过定义一个端口、将网络设置为你的 Docker 主机的网络，并使用诸如 `tail -f /dev/null` 这样的命令来让容器在启动后保持运行，你可以解决所有这些问题。

在你的 Docker 工作站或主机上运行的命令可能如下所示：

```
$ docker run --rm --expose 8080 --network host --name php-server -d php:8.1-cli tail -f /dev/null
```

首次运行时，Docker 会将 `php:8.1-cli` 镜像下载到你的本地机器。后续运行会快得多，因为它们会重用已下载的镜像。

上面的示例将容器命名为 `php-server`，暴露了 8080 端口，设置了网络，并运行了 `tail` 命令来保持容器运行。`--rm` 标志会移除任何先前同名的容器，而 `-d` 标志则告诉 Docker 在后台运行容器并释放终端。拥有一个正在运行的容器是必要的，这样你就可以执行 `docker exec` 命令并在容器内部运行 PHP 服务器。

容器运行后，执行以下命令以在 8080 端口上启动服务器：

```
$ docker exec -it php-server php -S localhost:8080
```



本示例指导 Docker 访问名为 `php-server` 的运行中容器，并执行 PHP 服务器命令。您可以为容器添加一个 `volume`，将工作站上的文件夹映射至容器内的文件夹，从而能够将 `.php` 文件保存在本地，并由容器提供这些文件的服务。您将在第 8 章中看到相关功能的示例。

## 总结

在本章中，您学习了如何手动或使用 Proxmox 模板部署 NGINX，以及如何使用简单的 Web 服务器进行测试。这些原则可在您的 DevOps 实验环境中应用，并让您体会到，当您希望采用各种 DevOps 工具和实践时，一些基本的 Linux 知识能发挥巨大的帮助作用。

在下一章中，您将更深入地探讨如何将您的 Web 服务器容器化，并使用自动化技术快速且一致地部署它们。

## 8. 容器化与自动化部署

现代软件工程采纳了 DevOps 工作流程，它强调了一些在多种环境中快速开发、测试和部署软件的关键原则。即使那些并非纯粹“软件”公司的企业也受技术驱动，它们采用 DevOps 来一致地管理运行在本地数据中心、亚马逊和 Azure 等公共云以及边缘设备（通常是树莓派这类基于 ARM 的计算设备）上的系统。

在本章中，您将更仔细地审视使 DevOps 成为可能的机制，特别是容器和自动化。表 8-1 解释了一些核心 DevOps 原则，当您探索这些技术时，可以回头参考此表。

### 表 8-1：一些核心 DevOps 原则

| 实践 | 为何重要？ |
| --- | --- |
| 自动化 | 自动化常规及高级的服务器和应用程序配置、安全、部署和测试，以避免人为错误，并解放员工以更聪明地工作。 |
| 通用工具 | 开发、安全和运维（DevSecOps）团队应使用并理解相同的工具和语言，以便改善合作、加快工作速度，并避免应用蔓延。 |
| 沟通 | 在开发人员和架构师之间共享通用语言，鼓励线上和线下的协作与信任。 |
| 敏捷开发 | 使用并整合持续集成/持续交付（CI/CD）实践，以确保可靠且快速的应用程序构建、测试和部署。 |
| 安全前置 | 公司政策、规则以及第三方法规应从一开始就内建于系统环境和应用程序中，而非事后才考虑。 |
| 左移 | 尽早（而非延迟）进行协作和测试。 |
| 可观测性与持续反馈 | 实时了解宕机、问题、漏洞、配置错误和修复情况至关重要——同时，在修复工作流程中的协作和透明度也必不可少。 |
| 持续测试 | 在构建、测试和部署阶段测试代码、环境和策略。 |
| 文化实践（自主、信任和学习） | 开发者应有信心自主创建经批准的环境和代码。代码共享等实践建立信任，工作文化应支持学习和大胆尝试，而非谨小慎微。 |
| 广泛使用开源软件 | 通过依靠开发者社区及其专业知识，而非从零开始创建一切，来加速开发。借鉴庞大开发者社区的力量，交付更好的应用。 |
| 更快的价值实现与成果交付 | DevOps 实践者部署代码频率高出 45 倍，从提交到部署速度快 2500 倍，从事故中恢复快 2600 倍，且变更失败率低 7 倍。 |

### 从容器与微服务角度思考

理解了 DevOps 原则，就更容易明白将应用容器化的价值。它使应用开发变得一致且可重复，更重要的是，使其能够成功部署到任何平台。在本节中，您将通过使用 Docker 部署 NGINX 来了解这一过程。

正如您在上一章所学到的，部署 NGINX 相当直接。掌握了这些知识，您就能更好地理解如何使用 Docker 完成同样的工作。在生产环境中，NGINX 容器可以作为各种应用的前端，这些应用各自运行在独立但又相互连接的容器中。这在根据需求扩展应用时尤其有用。例如，像沃尔玛这样的公司可以在需求高峰期（如圣诞节期间）迅速为其零售网站增加容量，然后在假期结束后再缩减规模。

### 部署 NGINX 容器

在容器中启动基本的 NGINX 非常简单，您可以通过命令行尝试，也可以创建一个完整的 `docker-compose.yml` 文件和关联的 `Dockerfile` 来实现。NGINX （以及其他方面）的优秀人员提供了该应用程序的多个不同版本，包括一个仅包含 NGINX 的基础 Docker 镜像，以及带有 PHP、Perl 和实用预装模块的其他版本。请查看 `https://hub.docker.com` 了解一些选项。

让我们尝试使用命令行启动基础容器。当然，您也可以使用 `docker-compose.yml` 创建更复杂的 Docker 部署，但这里的方法将帮助您入门。

由于 Docker 命令行参数会自动引用 Docker Hub，您可以通过简单的 `docker run nginx` 命令运行一个 NGINX 容器，但添加一些配置使其更实用是值得的。

登录到您的 `docker.devops.lab` 主机（如果您在工作站上运行 Docker，也可使用工作站），并创建一个名为 `nginx` 的目录，其中包含一个名为 `files` 的子目录：

```
$ mkdir -p ~/nginx/files
```

在 `files/` 目录中放置一个 `index.xhtml` 文件，内容可自定。它可以是完整的 HTML 或一些简单文本。在本示例中，该文件将通过传递 `-v`（卷）标志被复制到 NGINX 镜像（及容器）中，并将其找到的一个或多个文件放置到运行中容器的 `/usr/share/nginx/html/` 目录中。以下命令还为容器指定了一个名称，并将默认端口 80 的流量转发到端口 8088，以避免与您可能在 Docker 主机上运行的其他 Web 服务器冲突。`-d` 标志指示 Docker 构建并运行容器，然后释放终端：

```
$ docker run --name mynginx -v /home/$USER/nginx/files:/usr/share/nginx/html:ro -p 8088:80 -d nginx
```

此默认镜像使用 `/usr/share/nginx/html/` 作为 NGINX 服务器的根目录（而非 `/var/www/html/`）。`ro` 将文件夹及其包含的文件设置为只读，这意味着您无法以除 `root` 之外的任何用户身份编辑它。第一次运行此命令时，Docker 会从 Docker Hub 下载 `nginx` 镜像，并根据该文件构建容器。在后续运行时，Docker 将使用本地 `nginx` 镜像，您的部署会快得多。

构建完成后，确认您的容器正在运行：

```
$ docker ps
```



将浏览器指向你的 Docker 主机，务必在 URL 中添加端口号：[`http://docker.devops.lab:8088`](http://docker.devops.lab:8088)。你将看到 `index.xhtml` 文件的内容。该容器创建时使用了 `-v` 标志，将你的 `~/nginx/files/` 文件夹映射到了运行中容器的 NGINX 基础目录。这意味着你可以在 Docker 主机（或工作站）上编辑 `index.xhtml` 文件，然后刷新浏览器即可实时查看更改。如果你使用 `docker exec -it mynginx /bin/bash` 登录容器进行编辑，同样可行，但下次从原始镜像启动容器时，你的更改将会丢失。通过映射卷，你可以快速编辑 HTML 代码，而无需重新部署 NGINX 容器。

## 自动化你的 NGINX 部署

凭借现在掌握的 NGINX 基本配置知识，是时候尝试自动化你的 Web 服务器部署了。自动化（也称为基础设施即代码）是一种定义本地或云实例中运行所需一切的方式，无需手动登录或手工编辑配置文件。在 DevOps 世界中，自动化对于管理数百、数千甚至数十万台虚拟机或 AWS、Azure、Kubernetes 及其他公有云实例至关重要。它使工程师能够用简单的代码定义所需内容，并在任何需要运行此类服务器或应用程序的地方重新应用。

> **注意**  
> 需要补充说明的是，下一节描述的基础设施自动化通常不是一种系统*预置*工具。也就是说，你必须首先创建某种类型的虚拟机、LXC 或云实例来进行配置。像 HashiCorp Vagrant 和 Terraform，以及 AWS AMI 模板这样的工具可以处理预置，而 Ansible 和 Chef 等工具则可以配置原始实例。

自动化 NGINX 的部署（并设置所有自定义配置）是一个很好的起点，因为如今 DevOps 工程师处理的大部分工作都包含某种 Web 组件。此外，你已经知道 NGINX 应该如何呈现和运行，因此自动化步骤会显得熟悉。

### 使用 Ansible 实现自动化

许多 DevOps 工程师从 Ansible 开始他们的自动化之旅，这是一款免费的开源工具，可针对 Linux、Windows 和 macOS 系统。它无需代理，这意味着你无需在目标机器上安装任何东西即可工作。它使用 SSH 连接 Linux 和 macOS 主机，使用 WinRM 连接 Windows 主机。

如果你想了解自动化如何将原始系统配置成所需状态，可以在 Proxmox 中启动一个新的 Ubuntu 或 Debian LXC。在该步骤中添加本地 SSH 密钥以实现无密码登录，或者之后在工作站上使用 `ssh-copy-id` 命令，例如：

```
$ ssh-copy-id root@ansible.devops.lab
```

如果你尚未在 Linux 工作站上创建本地 SSH 密钥，请使用以下命令创建。提示时不要添加密码：

```
$ ssh-keygen
```

默认情况下，这会在系统的 `/home/<user>/.ssh/` 目录中放置 `id_rsa` 和 `id_rsa.pub` 文件。当你运行前面的 `ssh-copy-id` 命令时，它会将密钥对的公钥部分复制到远程主机，这样以后使用 SSH 登录时就不需要输入密码了。

> **注意**  
> 如果你手头有树莓派设备，也可以将其用作目标之一。你需要先在树莓派上安装操作系统，例如 Raspberry Pi OS 或 Ubuntu，但你可以像配置其他物理或虚拟系统一样，以相同的方式自动化 NGINX 配置。

要使用 Ansible，你需要在工作站上安装 `ansible` 软件包，该软件包可在标准的 Ubuntu（和其他 Linux）仓库中找到：

```
$ sudo apt update && sudo apt install ansible -y
```

Ansible 使用*清单*的概念来标识一个或多个你希望配置的目标系统。你可以通过域名或 IP 地址添加单个机器，甚至可以创建机器组。这些将在称为 Ansible 剧本的配置文件中被引用。通过之前共享的 SSH 密钥，你将能够运行 Ansible 命令，而无需每次都输入密码。

默认情况下，清单文件（在 Ubuntu 20.04 LTS 中）位于 `/etc/ansible/hosts`，并且它包含许多基础示例供你入门。如果该文件夹在你的 Ubuntu 版本（包括 21.10 和 22.04 LTS）中不存在，请使用以下命令创建它：

```
$ sudo mkdir -p /etc/ansible
```

代码清单 8-1 是一个 Ansible 主机文件示例，其中包含单独的条目，一个名为 `mynginx` 的组仅包含单台服务器的 IP 地址，以及一个名为 `webservers` 的组标识了多台服务器：



