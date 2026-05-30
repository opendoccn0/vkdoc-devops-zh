# 配方：webserver

`package 'nginx'`  ➊

`package 'curl'`

`directory '/etc/nginx/ssl'` do  ➋

`owner 'root'`

`group 'root'`

`mode '0755'`

`action :create`

`end`

`openssl_x509_certificate '/etc/nginx/ssl/mycert.pem'` do

`common_name 'node[:fqdn]'`

`org 'Chef'`

`org_unit 'Lab'`

`country 'US'`

`mode '0600'`

`end`

`template '/etc/nginx/nginx.conf'` do  ➌

`source 'nginx.conf.erb'`

`owner 'root'`

`group 'root'`

`mode '0644'`

`notifies :restart, 'service[nginx]', :delayed`

`action :create`

`end`

`template '/etc/nginx/sites-available/default'` do

`source 'server.erb'`

`owner 'root'`

`group 'root'`

`mode '0644'`

`notifies :restart, 'service[nginx]', :delayed`

`action :create`

`end`

`template '/var/www/html/index.xhtml'` do

`source 'index.erb'`

`owner 'root'`

`group 'root'`

`mode '0644'`

`action :create`

`end`

`service 'nginx'` do  ➍

`action [:enable, :start]`

`end`

`service 'nginx'` do

`subscribes :reload, 'file[/etc/nginx/ssl/mycert.pem]', :immediately`

`end`

清单 8-4

`webserver.rb` 配方的内容

Chef 使用 `package` 资源自动安装最新版本的 `nginx` 和 `curl` 软件包 ➊。您也可以设置每个软件包的特定版本（这是一个良好的 DevOps 实践）。本配方为 SSL 证书创建了一个存放位置，并使用内置资源来生成它们 ➋。

下一组资源使用 `template` 资源将配置文件和 `.xhtml` 文件复制到目标节点 ➌。模板的优点是，您可以嵌入 Chef 从目标系统读取的元素，例如主机的 FQDN，如上一个示例中的 `node[:fqdn]` 所示。这样，您就可以在所有目标主机上使用相同的模板，而无需编辑任何内容。Chef 还提供了一个 `file` 资源，用于将文件从您的工作站原样复制到节点，这对于静态内容来说是一个不错的选择。

本配方以 `service` 资源结尾，这些资源`启用`并`启动 nginx`，并告诉目标节点在 SSL 证书发生变化时重新加载 `nginx`。`subscribes` 元素类似于 Ansible 的 `notify` 指令。

创建并保存配方后，在目录上运行内置的 Chef 代码检查器（linter）`Cookstyle`。`-a` 标志会自动纠正它发现的任何错误：

```
$ cookstyle -a
```

`Cookstyle` 是一种边编写代码边验证的好方法，如果您是 Chef 新手，它会特别方便。VS Code 插件也会在您编写时显示错误，帮助确保您的代码在继续之前是可靠的。

#### 创建模板

如前所述，Chef 模板文件可用于定义内容，其中的一些变量从目标系统本身填充。您的模板文件将成为每个目标节点上的静态文件，但将包含在应用 Cookbook 时定义的内容。

这个 NGINX 示例有三个模板：`nginx.conf.erb`、`server.erb` 和 `index.erb`。`.erb` 扩展名表示这是一个模板，但这些模板也使用 Ruby 作为基础语言。与前面的示例一样，您可以使用 Chef 生成器来创建模板文件：

```
$ cd ~/chef-repo/cookbooks/nginx
$ chef generate template nginx.conf
```

上述命令将在您的 `nginx` Cookbook 文件夹内的新 `./templates` 目录中创建 `nginx.conf.erb`。将清单 8-5 中的内容（与您使用 Ansible 配置 NGINX 时使用的内容相同）添加到新的 `.erb` 文件中。

```
user root;
worker_processes auto;
pid /run/nginx.pid;
events {
worker_connections 768;
}
http {
sendfile on;
tcp_nopush on;
tcp_nodelay on;
keepalive_timeout 65;
types_hash_max_size 2048;
include /etc/nginx/mime.types;
default_type application/octet-stream;
ssl_protocols TLSv1.2 TLSv1.3;
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
include /etc/nginx/sites-enabled/*;
}
清单 8-5
`nginx.conf` 模板文件，通用 NGINX 配置
```

接下来，创建服务器配置文件：

```
$ chef generate template server
```

此模板包含服务器配置内容，如清单 8-6 所示，包括动态提供的服务器名称，Chef 将根据其从目标节点收集的信息填充该名称。这显示在 `<%= ... %>` 内容中。在目标节点的配置文件中，此变量将根据该系统的唯一域名写入。

```
server {
listen 443 ssl;
server_name ;
ssl_certificate /etc/nginx/ssl/mycert.pem;
ssl_certificate_key /etc/nginx/ssl/mycert.key;
ssl_protocols TLSv1.2 TLSv1.3;
ssl on;
root /var/www/html;
}
清单 8-6
带有动态内容的虚拟主机 NGINX 服务器配置模板 `server.erb`
```

最后一个模板是您的 NGINX 服务器的 HTML 页面。它包含几个将写入服务器上静态 `index.xhtml` 文件的动态元素：

```
$ chef generate template index
```

将以下内容添加进去，如清单 8-7 所示。请注意 `<%= ... %>` 标签中的元素。这些信息将在配置期间由 Chef 获取并写入静态的 `index.xhtml` 文件中。

```
<html>
<head>
<title>由 Chef 创建的 Nginx 站点</title>
</head>
<body>
<h1>这是由 Chef 管理的 Nginx</h1>
<p>主机名：<%= node['hostname'] %></p>
<p>FQDN：<%= node['fqdn'] %></p>
<p>IP 地址：<%= node['ipaddress'] %></p>
<p>平台：<%= node['platform'] %></p>
</body>
</html>
清单 8-7
包含动态内容的 `index.erb` 文件
```

配置好这些模板后，再看一下您之前创建的 `webserver.rb` 配方。您可以看到 `template` 资源使用在 `./cookbooks/nginx/templates` 目录中找到的模板（如清单 8-8 中的片段所示），定义了结果文件在节点上的路径。

```
...
template '/etc/nginx/nginx.conf' do ➊
source 'nginx.conf.erb' ➋
owner 'root'
group 'root'
mode '0644'
notifies :restart, 'service[nginx]', :delayed
action :create
end
...
清单 8-8
Chef 模板资源，显示节点路径和本地源路径
```

在上面的示例中，➊ 是将在节点上创建的文件 `/etc/nginx/nginx.conf`。`source` 指令指向 `./cookbooks/nginx/templates/nginx.conf.erb`➋。

在下一步中，您将创建一个合规性配置文件，您可以使用它来验证 Chef 配方中定义的所有配置是否正确。

#### 创建 Chef InSpec 配置文件

Chef `profiles`（配置文件）包含 `controls`（控制项），允许您将各种操作分离到逻辑组中。在以下示例中，您将创建两个控制项。一个将包含 `configuration`（配置）测试；另一个将包含 `security`（安全）测试。复杂的配置文件可以包含数百个控制项。

注意

在生产环境中，您将使用 Chef Infra Server 来存储您的 Cookbook、配置文件和其他内容，并使用 Chef Automate 以图形方式与关于所有节点的数据进行交互。在本示例中，您不会使用这些，但此处概述的方法为您使用它们做好了准备。

配置文件与配方有很多共同点，但与应用配置不同，配置文件描述的是 `resources`（资源），这些资源定义您想要的系统状态。以下配置文件位于 `./compliance/profiles/nginx/controls/default.rb`，仅包含可用于验证 NGINX 已按您的要求安装和配置的一小部分测试。

编辑上面的 `default.rb` 文件（从之前由 `inspec init` 命令创建的原始 `example.rb` 重命名而来），并添加清单 8-9 中所示的内容。

```
control 'nginx-config' do  ➊
impact 0.7
title 'Nginx 配置'
desc 'Nginx 配置'
describe port(80) do
it { should_not be_listening }
end
describe port(443) do
it { should be_listening }
end
describe package('nginx') do
it { should be_installed }
end
describe http('https://localhost:443/', ssl_verify: false) do  ➋
its('status') { should cmp 200 }
its('body') { should match /由 Chef 创建的 Nginx 站点/ }
end
end
control 'nginx-security' do ➌
impact 1.0
title 'Nginx TLS 安全'
desc '不支持 TLSv1.1'
describe ssl(port: 443).protocols('tls1.1') do
it { should_not be_enabled }
end
describe ssl(port: 443).protocols('tls1.2') do
it { should be_enabled }
end
end
```

清单 8-9
`default.rb` 配置文件的内容，包含用于验证 NGINX 节点的测试

第一个控制项 `nginx-config`➊，包含关于配置文件的信息（严重级别，评分范围从 0.0（轻微）到 1.0（严重））、一个 `title`（标题）和一个 `description`（描述）。此控制项中的四个 `describe` 资源检查以确保端口 80 没有监听，端口 443 正在监听，NGINX 已安装，并且网站本身返回了正确的内容部分 ➋。第二个控制项 `nginx-security`（nginx-安全）使用了两个 `describe` 资源来检查服务器是否未使用 TLS 1.1，而是使用了 TLS 1.2 ➌。

您可能会想，“嗯，我可以把这个配置文件用于我用 Ansible 配置的节点吗？”答案是肯定的！即使 Ansible 节点在初始配置时没有使用 Chef，像这样的 Chef InSpec 配置文件也可以用于任何目标节点，无论它们最初是如何配置的。

### 应用并测试您的 Chef 配置

在以下步骤中，您将运行 Chef 所谓的 `ad hoc`（特定）命令，这些命令是一次性的，适用于一次配置一两个节点。它有更适合生产环境的替代方案，但接下来的步骤对于您的小型实验室环境是有效的。

在运行这些命令之前，在您的 `nginx` Cookbook 目录的根目录下再次运行 `cookstyle -a`：

```
$ cd ~/chef-repo/cookbooks/nginx
$ cookstyle -a
```

下面的示例针对的是在 Proxmox 的 LXC 中运行的一个名为 `ubuntu05` 的 Ubuntu 节点。我已经预先共享了一个 SSH 密钥，因此我可以添加 `-i` 标志来指向我的密钥文件，并为了清晰起见添加 `--user` 标志。`chef-run` 命令默认使用 root 用户，如果已经设置并添加了 SSH 密钥，Chef 会知道这些凭据并使用它们。

在您的工作站上，从您的 `nginx` 目录内运行以下命令：

```
$ chef-run ubuntu05.devops.lab recipes/default.rb -i ~/.ssh/id_rsa --user root
```

在 shell 中，您将看到 Chef 正在执行其操作，首先安装 `chef-client` 代理，然后安装并配置您的节点。`chef-client` 小巧轻便，但功能非常强大。它在节点上完成所有工作，而不是在您的工作站上，并且可以设置为无需您任何交互即可定期运行。这是一个伟大的 DevOps 原则，它可以确保您的节点得到配置，并随着时间的推移始终保持这种状态，而无需任何人工干预。

当 `chef-run` 完成后，再次运行它。您会看到后续运行快了多少。这是因为 Chef 识别出所有内容都已配置完毕，不需要执行任何操作或进行任何更改，这个概念称为 `幂等性`。

在此示例中运行 `chef-run` 时，您实际上是在一个步骤中同时进行配置和验证。验证结果会以绿色（通过）或红色（失败）的测试结果显示在您的终端中。要验证您的配置而不运行 `chef-run`（由于您已经使用 `include_profile` 资源将配置文件作为 `default.rb` Cookbook 的一部分包含进来，它会报告节点的状态），您可以单独运行 Chef InSpec。它不需要 `chef-client` 也能工作，因此，可以同时在您的 Chef 和 Ansible 节点上尝试：

```
$ cd ~/chef-repo/cookbooks/nginx
$ inspec exec compliance/profiles/nginx -t ssh://root@ubuntu05
$ inspec exec compliance/profiles/nginx -t ssh://root@rpi4
```

在每种情况下，您都应该看到全部绿色的结果和成功的确认！

```
配置文件：Nginx 配置文件 (nginx)
版本：0.1.0
目标：ssh://root@ubuntu05:22
✓  nginx-config: Nginx 配置
✓  预期端口 80 未在监听
✓  预期端口 443 正在监听
✓  系统软件包 nginx 预期已安装
✓  对 https://localhost:443/ 的 HTTP GET 请求状态预计 cmp == 200
✓  对 https://localhost:443/ 的 HTTP GET 请求主体预期匹配 /由 Chef 创建的 Nginx 站点/
✓  nginx-security: Nginx TLS 安全
✓  预期在 ubuntu05:443 上协议为 "tls1.1" 的 SSL/TLS 未启用
✓  预期在 ubuntu05:443 上协议为 "tls1.2" 的 SSL/TLS 已启用
配置文件摘要：2 个控制成功，0 个控制失败，0 个控制跳过
测试摘要：7 个成功，0 个失败，0 个跳过
```

### 使用 Test Kitchen 进行测试

当您首次使用 `-k dokken` 标志创建 Cookbook 时，Chef 在您的 `~/chef-repo/cookbooks/nginx` 目录的根目录下创建了一个 `kitchen.yml` 文件，该文件设置为使用 Docker 在本地测试您的配置。让我们看看它是如何工作的。

`Test Kitchen` 在您安装 Chef Workstation 时已安装，并且它具有插件，使您能够使用 Docker、Vagrant，甚至 AWS 和 Azure 等云账户进行本地测试。Dokken (Docker) 版本要求您的工作站上安装了 Docker。Vagrant 版本需要 Vagrant 应用程序和像 VirtualBox 这样的工具来创建本地虚拟机，您可以在其中测试实例。在本示例中，您将使用 Docker。

如果您之前没有在 Linux 工作站上安装 Docker，请执行以下命令：

```
$ sudo apt install docker.io docker-compose
```

安装完成后，将您的用户添加到系统上的 docker 组：

```
$ sudo usermod -aG docker $USER
```

注销并重新登录以启用该组设置，然后运行快速测试以确保您的用户有权限运行 Docker：

```
$ docker ps
```

带有 Dokken 的 `Test Kitchen` 会启动更像真实虚拟机的容器，因此您可以进行全面的测试。您还可以将代码部署到多种 Linux 发行版上，`Test Kitchen` 将创建所有内容，应用您的代码，并在一个步骤中进行测试。从 DevOps 的角度来看，这使得快速的代码迭代成为可能，并且生成的代码可以自信地应用到真实的测试和生产服务器上。

查看 `~/chef-repo/cookbooks/nginx` 目录根目录下的 `kitchen.yml` 文件。将其修改为类似清单 8-10 中的示例。

```yaml
driver:
  name: dokken
  privileged: true              # 允许 systemd 服务
  chef_version: latest
provisioner:
  name: dokken
transport:
  name: dokken
verifier:
  name: inspec
platforms:
  - name: ubuntu-20.04
    driver:
      image: dokken/ubuntu-20.04
      pid_one_command: /bin/systemd
      intermediate_instructions:
        - RUN /usr/bin/apt-get update
```