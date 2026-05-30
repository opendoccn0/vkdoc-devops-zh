# 11. 运行博客

我们现在有了两个功能齐全的 Web 服务器，并由一个负载均衡器在它们之间分发进来的连接。下一步是使用内容管理系统使其变得有用。在本章中，我们将使用 WordPress 安装并配置第一个博客，其设置将利用到目前为止我们构建的所有内容。如果你是从这里开始阅读，并且没有现有的 Ansible 剧本，你可以在本书开头记录的源代码仓库中找到前一章的所有代码。

要建立一个可工作的 WordPress 网站，我们需要：

1.  一个数据库来存储凭据和博客文章
2.  对负载均衡器进行更改，以利用健康检查（确保我们只将请求发送到健康的 Web 服务器）和持久会话（确保来自同一用户的重复连接始终发送到同一台 Web 服务器）
3.  WordPress 本身，安装在两台 Web 服务器上

有了这些目标，让我们开始工作吧。

## 关于凭据的说明

为了节省时间和避免复杂性，本章我们将首先以明文形式存储凭据。这是我们在任何生产系统（或开发/预发布环境）中**绝对不会**做的事情，因为我们的秘密绝不应未加密地触及磁盘，以防落入不法之手。我们将在下一章深入探讨如何保护你的凭据。

## Web 服务器上的 PHP

首先，我们需要确保 Web 服务器上已安装 PHP，因为 WordPress 是一个 PHP 应用程序。为此，我们将修改现有的 `webservers` 角色，额外安装并配置一个名为 `php-fpm` 的软件包，该模块使 Web 服务器 nginx 能够直接执行 PHP 代码。

要安装第二个软件包，我们可以使用 `apt` 安装任务的循环；然而，某些模块在执行多元素操作时具有性能优化。`apt` 就是这样一个模块。与其循环执行 Ansible 任务（从而在目标主机上多次运行 `apt`），不如直接将软件包列表传递给 `apt` 模块，这样在主机上只需运行一次 `apt` 命令即可安装所有列出的软件包。这将显著提升速度。

为此，请编辑 `roles/webserver/tasks/main.yml`：

```
- name: 确保安装 nginx 和 php
  apt:
    name:
      - nginx
      - php-fpm
      - php-mysql
    state: present
```

我们还需要指示 nginx 使用新的 `php-fpm` 模块，这只需要对我们的配置模板进行简单修改：

`roles/webservers/templates/nginx-default.j2`

```
## 强制重新加载配置
server {
    listen {{ http_port }} default_server;
    root /var/www/html;
    # 使用默认的通配服务器名称
    server_name _;
    {% if status_url is defined -%}
    location /{{ status_url }} {
        stub_status on;
    }
    {%- endif %}
    index index.php index.html index.htm;
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }
}
```

## 设置数据库服务器

### 练习：构建数据库角色

请尝试自行设置一个数据库服务器。以下是您需要的配置：

1.  一个名为 `databases` 的新清单组，包含服务器 `db-001.local`，以便 Ansible 与其通信。可从 Web 服务器清单文件获得灵感。
2.  一个名为 `database` 的角色，目前可以简单安装 MySQL 软件包 `mysql-server` 以及让 Ansible 能够管理它的 Python 模块：`python3-pymysql`。
3.  一条防火墙规则，允许数据库服务器上的 `3306` 端口。
4.  一个名为 `重启 MySQL` 的处理程序，当进行配置更改时我们可以触发它。这应该*重启*而不是重新加载 MySQL。我们稍后将涵盖实际的配置。[提示：服务名称为 `mysql`。]
5.  在 `provision.yml` 中添加一个新的剧本，以 `databases` 主机组为目标，并使用新的 `database` 角色。
6.  使用 `vagrant up db-001` 启动数据库服务器。
7.  使用 Ansible 配置它。

如果您在上述任何步骤中遇到困难，请参考本书开头共享的源代码仓库中第 11 章的相关文件。

### 添加数据库配置

在创建数据库或尝试使用数据库凭据安装 WordPress 之前，我们需要从多个 Ansible 角色（即 `database` 和 `wordpress`）访问数据库的详细信息。这是因为我们需要在数据库服务器上配置相关用户帐户，然后将 WordPress 指向数据库服务器，并使用相同的凭据进行身份验证。

为此，我们将凭据添加到 `inventory/group_vars/all` 文件中，这意味着它们可供 Ansible 清单中的所有主机使用：

```
http_port: 80
https_port: 443
database:
  host: db-001.local
  name: wordpress
  username: wordpress_rw
  password: SomeSuperStrongPassword
  root_password: EvenStrongerPassword
```

我们使用 YAML 字典来对相关的配置项进行分组。这是组织配置项的一个好方法，因为我们可以通过它们的字典名.键来引用，例如 `database.username`。

### 扩展新的数据库角色

希望您已经成功创建了一个基本的数据库角色，该角色在数据库服务器 `db-001.local` 上安装了所需的 MySQL 软件包，并附带一个简单的处理程序，以便在需要时重启 MySQL。我们目前还没有任何触发该处理程序的任务，因为我们尚未进行任何配置更改。

现在，我们将扩展这个新角色，使用专为此设计的 Ansible 模块来配置 MySQL 并创建各种用户凭据，以供我们未来的 WordPress 安装使用。

您需要将这些新任务添加到您的数据库角色中，该角色应位于 `roles/database/tasks/main.yml`：

```
- name: 安装 MySQL
  apt:
    name:
      - mysql-server
      - python3-pymysql
    state: present

- name: 设置 root 密码
  mysql_user:
    name: root
    password: "{{ database.root_password }}"
    state: present
    login_user: root
    login_password: "{{ database.root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
    no_log: True

- name: 创建 wordpress 数据库
  mysql_db:
    name: "{{ database.name }}"
    state: present
    login_user: root
    login_password: "{{ database.root_password }}"

- name: 创建 wordpress 用户
  mysql_user:
    name: "{{ database.username }}"
    password: "{{ database.password }}"
    priv: "{{ database.name }}.*:ALL"
    host: "%"
    state: present
    login_user: root
    login_password: "{{ database.root_password }}"
    no_log: True

- name: 确保 MySQL 监听网络
  lineinfile:
    path: /etc/mysql/mysql.conf.d/mysqld.cnf
    regexp: '^bind-address'
    line: 'bind-address = 0.0.0.0'
  notify:
    - 重启 MySQL

- name: 防火墙 - 允许数据库连接
  ufw:
    rule: allow
    port: "3306"
  tags:
    - firewall
```

### `mysql_*` 模块

Ansible 提供了多个用于管理 MySQL 服务器的模块，使您能够以 Ansible 友好的方式直接创建数据库和用户、设置变量以及针对 MySQL 服务器执行查询。在这里，我们使用了两个这样的模块：

1.  `mysql_user`：用于创建、删除和编辑数据库用户
2.  `mysql_db`：用于创建、删除和编辑数据库

许多参数都使用变量完成，因为我们在一个 YAML 字典中定义了数据库名称、主机名、用户名、密码和 `root_password`（用于管理），这个字典通过 `group_vars` 在多个角色之间共享。您会注意到这些模块有一些 MySQL 特有的独特参数，即：

1.  `login_user` / `login_password` – 用于连接到 MySQL 执行管理操作的用户名和密码。此用户必须具有权限，能够创建/修改数据库和/或用户。
2.  `login_unix_socket` – 仅在第一个 `mysql_user` 任务中使用，我们在此处设置 root 用户的密码。此时，root 用户尚未设置密码，因此我们无法通过网络登录来执行管理操作；因此，我们使用一个称为 UNIX 套接字的特殊文件来连接到 MySQL 服务。
3.  `priv` / `host` – 这些是 MySQL 的特定术语，分别表示权限（用户拥有哪些访问权限）以及用户*可以*从哪些主机登录。如果您不指定此项，则默认值为 `localhost`，并且*不会*允许远程连接（例如来自 Web 服务器的连接）。

## 负载均衡器后端持久性

由于我们即将开始使用一个动态应用程序，它使用 Cookie 并具有身份验证功能，因此需要确保单个用户会话不会被负载均衡到多个不同的服务器。其原因在于我们的会话状态存储在我们首次访问的 Web 服务器上。如果后续请求被发送到另一台 Web 服务器，则会导致创建一个新会话，从而使我们退出登录，或丢失对会话状态的跟踪。

幸运的是，这是一个常见问题，因此 HAProxy 内置了对称为会话持久性功能的支持。我们还将添加健康检查——负载均衡器会向后端 Web 服务器发送一个简单的 HTTP 请求，以确保其仍然可用并能处理请求。这样做的结果是，当 Web 服务器发生故障或因维护而关闭时，负载均衡器会将其标记为故障，并且在它恢复正常之前，不会向其发送任何新请求。我们可以通过修改模板来启用这两个功能：

`roles/load_balancer/templates/backends.cfg.j2`

```
backend web_servers
balance roundrobin
cookie SERVERID insert indirect nocache
{% for host in groups.webservers %}
server {{ host }} {{ host }}:{{ hostvars[host].http_port }} check cookie {{ host }}
{% endfor %}
```

让我们来看看这些新增内容。

```
cookie SERVERID insert indirect nocache
```

这行指令指示 HAProxy 在初始请求时设置一个新 Cookie，用于标识通过轮询方式选择的服务器，以便后续请求可以使用该 Cookie。

`check cookie {{ host }}`

`check` 关键字指示 HAProxy 对后端服务器执行健康检查，以确保其仍然可用，如果不可用则将其从服务器池中移除。接下来的 `cookie <name>` 告知 HAProxy，应将主机与设置了 `SERVERID` 的 Cookie 进行匹配，这意味着所有使用带有相关 `SERVERID` 的 Cookie 的后续请求也将被发送到相应的后端服务器。

## 安装 WordPress

WordPress 是一个免费的开源内容管理系统，最初设计为博客管理系统，但多年来已扩展至满足许多不同的用例。如今，它为全球大量不同类型的网站提供支持；截至 2021 年 4 月，在全球排名前 1000 万的网站中，有 41% 以某种形式使用了 WordPress^(¹)。

它使用 PHP 编写，并使用 MySQL 数据库来存储其认证信息和托管内容；因此，我们现在拥有了将 WordPress 成功安装到 Web 服务器所需的一切条件。

### 创建 WordPress 角色

WordPress 角色将负责在 Web 服务器的 Web 根目录中下载、安装和配置 WordPress。为了实现这一点，我们将引入一个名为 `unarchive` 的新 Ansible 模块。此模块设计用于将 zip 或 gzip 等归档文件提取到指定的目标目录，同时对生成的文件和目录设置相关的所有者、组和权限。

创建新角色为 `roles/wordpress/tasks/main.yml`：

```
- name: 下载并解压 WordPress
  unarchive:
    src: https://wordpress.org/latest.tar.gz
    remote_src: True
    owner: root
    group: www-data
    dest: "/var/www/html/"
    creates: "/var/www/html/wordpress"
- name: 配置 WordPress
  template:
    src: "wp-config.php.j2"
    dest: "/var/www/html/wordpress/wp-config.php"
    owner: root
    group: www-data
    mode: 'u=rw,g=r,o='
```

你会看到这些模块上使用了几个有趣的参数来管理权限。它们都有特定的用途：

1.  `remote_src` – 这指示 `unarchive` 模块在远程服务器上查找 `src` 归档文件，而不是在本地 Ansible 控制器上。默认行为是在本地查找归档文件，将其推送到目标主机，然后解压。
2.  `creates` – 将此选项与文件名一起传递给模块，指示 Ansible 仅在该文件**不**存在时才执行任务。当文件存在时，Ansible 将跳过此任务。它仅适用于那些本身无法判断是否应执行的模块，例如 `unarchive`、`shell`、`command` 等。
3.  `owner / group / mode` – 这些字段指示 Ansible 使用相关的文件属性（例如拥有文件的用户和组以及访问权限）来创建文件。

### 创建 wp-config.php.j2 模板

在包含 `Vagrantfile` 的源代码仓库中，我们包含了此步骤所需的 `wp-config.php.j2` 模板文件。你可以将其从那里复制到 `roles/wordpress/templates/` 目录。我们这样做是因为完整地手动输入所有内容很繁琐 – WordPress 需要几个随机生成的密钥以及一些样板代码，并且没有好的变通方法。

供参考，文件内容如下：

```
<?php
// ** MySQL 设置 ** //
define('DB_NAME', '{{ database.name }}');
define('DB_USER', '{{ database.username }}');
define('DB_PASSWORD', '{{ database.password }}');
define('DB_HOST', '{{ database.host }}');
// ** 身份验证唯一密钥 ** //
define('AUTH_KEY', '{{ lookup('password',
'/dev/null length=128') }}');
define('SECURE_AUTH_KEY', '{{ lookup('password',
'/dev/null length=128') }}');
define('LOGGED_IN_KEY', '{{ lookup('password',
'/dev/null length=128') }}');
define('NONCE_KEY', '{{ lookup('password',
'/dev/null length=128') }}');
// ** WordPress 数据库表前缀 ** //
$table_prefix = 'wp_';
/** WordPress 目录的绝对路径。 */
if ( ! defined( 'ABSPATH' ) ) {
    define( 'ABSPATH', __DIR__ . '/' );
}
/** 设置 WordPress 变量和包含的文件。 */
require_once ABSPATH . 'wp-settings.php';
```

### 将角色添加到 Web 服务器剧本

最后，我们必须将新的 `wordpress` 角色添加到我们的剧本中。由于我们需要将 WordPress 安装到 Web 服务器上，因此将 `wordpress` 角色添加到 `webservers` 剧本是合理的。

修改文件 `provision.yml`：

```
- hosts: webservers
become: true
tasks:
- name: 构建 Web 服务器
include_role:
name: webserver
tags:
- always
- name: 安装 WordPress
include_role:
name: wordpress
tags:
- always
```

### 完成安装

仅此而已。我们迄今为止创建的剧本应能完全配置数据库服务器、负载均衡器和 Web 服务器，并安装和配置 WordPress。开始使用 WordPress 的唯一剩余步骤是通过 Web 浏览器访问它并配置你的第一个用户账户。

通过负载均衡器访问新的 WordPress 网站：

[`http://lb-001.local/wordpress/`](http://lb-001.local/wordpress/)

或

[`http://192.168.98.121/wordpress/`](http://192.168.98.121/wordpress/)

你应该会看到如图 11-1 所示的屏幕，你可以使用你认为合适的详细信息完成设置。

![](img/497007_1_En_11_Fig1_HTML.jpg)

图 11-1

用于创建初始用户的 WordPress 设置向导

如果你收到 403 或 502 错误，很可能是你在 Web 服务器角色中忘记安装 `php-fpm` 包，或者没有在 `nginx-default.conf.j2` 模板中添加相关配置。

点击 *安装 WordPress* 按钮后，你将看到标准 WordPress 管理员登录屏幕。只需使用提供的凭据登录，你就会进入管理员仪表板，可以在其中创建新的博客文章、修改现有文章以及管理你的 WordPress 站点。

要查看已发布的 WordPress 网站，你可以直接访问 [`http://lb-001.local/wordpress/`](http://lb-001.local/wordpress/)，若要随时返回管理面板，请使用 [`http://lb-001.local/wordpress/wp-admin/`](http://lb-001.local/wordpress/wp-admin/)。

## 总结

恭喜！你现在拥有了一个功能完备、负载均衡的 WordPress 安装环境，可以发布自己的博客了。诚然，它目前仅在本地运行，但这已是巨大的成就——既然你已经有了`ansible`剧本，将其迁移到云托管基础设施就相对简单了；只需修改清单文件，使其指向“真正的”服务器或虚拟机即可。

在这个阶段，一件很棒的事情就是确认这一切确实可行。为此，我们将摧毁整个基础设施，然后从头开始重建——在 30 分钟内恢复到可投产状态。别光听我们说，请亲自尝试一下。

```
> vagrant destroy web-001 web-002, lb-001, db-001
> vagrant up
```

**注意**：`vagrant up` 会花费一些时间，因为它需要重新配置所有被销毁的主机，包括软件安装。

现在，重新连接到你的 `ansible` 控制器并运行剧本：

```
> vagrant ssh controller
> cd /vagrant
> ansible-playbook provision.yml
```

就是这样！再次访问负载均衡器地址并重新设置 WordPress，你应该就可以再次开始运行了。

## 本章小结

本章是我们迄今所有辛勤工作的结晶。我们现在拥有一个行业标准的内容管理系统，运行在两台 Web 服务器上，并且可以随时扩展到三台或更多。我们有一个共享数据库服务器，存储所有用户凭证和内容。我们有一个负载均衡器，它以轮询方式将传入的连接分发到多个后端 Web 服务器，通过健康检查将 Web 服务器相应地从池中移入或移出，并有会话持久性来确保 WordPress 能正确跟踪我们的会话并保持登录状态。

比所有这些更棒的是，我们可以摧毁整个环境，仅运行一个名为 `provision.yml` 的剧本，就能在*几分钟内*重新启动并运行。我们可以通过增加更多主机来随意扩展。我们可以将整个环境迁移到世界上任何地方运行的物理机或虚拟机上。^(²)

接下来，我们将深入探讨 Ansible 的更高级主题，例如如何使用 Vault 保护你的秘密，以及通过利用 Galaxy 提供的社区模块来扩展 Ansible 的能力。

脚注 1   2