# `apt install -y curl openssh-server ca-certificates tzdata perl`

你不需要在此服务器上添加 Postfix，因为所有通信都将使用你的 `mail.devops.lab` 服务器。执行以下命令为 `gitlab-ee` 包添加 Ubuntu 仓库：

```
# curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | bash
```

GitLab 更新版本会自动启用 Let's Encrypt，但在你的 DevOps 实验室环境中，服务器无法从互联网访问，这很可能会失败。为避免此问题，编辑 `/etc/gitlab/gitlab.rb`，将以下行从 `true` 改为 `false`：

```
$ vi /etc/gitlab/gitlab.rb
...
letsencrypt['enable'] = false
...
```

现在可以执行实际安装。在命令前加上 `EXTERNAL_URL` 环境变量，将其设置为与你 `gitlab.devops.lab` 主机的 FQDN 一致：

```
# EXTERNAL_URL="https://gitlab.devops.lab" apt install gitlab-ee
```

此过程需要几分钟才能完成。安装完成后，系统会将 `root` 密码输出到 `/etc/gitlab/initial_root_password` 文件中。查看该文件获取初始密码：

```
# cat /etc/gitlab/initial_root_password
dokZGqHxbfIi5M2zCXp7TxVB9zxikCs6RYgyQtd7ICM=
```

**注意：** 请将此密码保存到你的工作站某处备用。GitLab 会在安装后 24 小时删除 `initial_root_password` 文件。

在离开 GitLab 主机前，通过编辑 `/etc/gitlab/gitlab.rb` 配置它使用你的 `mail.devops.lab` 邮件服务器。复制原文件，并将内容替换为清单 10-1 所示的内容：

```
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "mail.devops.lab"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_domain'] = "devops.lab"
gitlab_rails['smtp_enable_starttls_auto'] = false
gitlab_rails['smtp_openssl_verify_mode'] = 'none'
gitlab_rails['smtp_tls'] = false
gitlab_rails['smtp_ssl'] = false
gitlab_rails['smtp_force_ssl'] = false
gitlab_rails['service_desk_email_host'] = "mail.devops.lab"
gitlab_rails['service_desk_email_port'] = 993
gitlab_rails['service_desk_email_ssl'] = false
gitlab_rails['service_desk_email_start_tls'] = true

# 如果你的 SMTP 服务器不喜欢默认的
# 'From: gitlab@gitlab.example.com' 发件人地址，
# 可以通过此设置更改 'From' 地址。
gitlab_rails['gitlab_email_from'] = 'gitlab@devops.lab'
gitlab_rails['gitlab_email_reply_to'] = 'noreply@devops.lab'
```

**清单 10-1** – 通过编辑 `/etc/gitlab/gitlab.rb` 配置 GitLab 使用你的实验室邮件服务器

```
# cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab_original.rb
# vi /etc/gitlab/gitlab.rb
```

**注意：** 如果你不记得 Postfix 设置，或在配置时遇到困难，可以在你的邮件服务器上运行 `postconf -n` 命令查看详细信息。

### 生成 SSL 密钥

GitLab 集成了一个运行器（Runner）——一个可以运行 CI/CD 作业的独立服务器——要让其与你 Proxmox 实验室中运行的自签名证书配合工作可能会比较棘手。为解决此问题，请编辑 GitLab 服务器的 SSL 配置文件 `/etc/ssl/openssl.cnf`，在 `[ v3_ca ]` 标题下添加清单 10-2 所示的内容。

```
...
[ v3_ca ]
basicConstraints = CA:false
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names
[alt_names]
DNS.1 = gitlab.devops.lab
...
```

**清单 10-2** – 在 GitLab 服务器的 `/etc/ssl/openssl.cnf` 中添加配置，使自签名证书正常工作

编辑并保存后，执行以下命令为你的 `gitlab.devops.lab` 服务器生成新证书。这将包含你在创建证书时添加到 `openssl.cnf` 文件中的 `subjectAltName`（SAN）：

```
# openssl req -x509 -nodes -days 3650 \
-newkey rsa:2048 \
-keyout /etc/gitlab/ssl/gitlab.devops.lab.key \
-out /etc/gitlab/ssl/gitlab.devops.lab.crt
openssl req -newkey rsa:4096 -x509 -sha512 -days 3650 -nodes -out /etc/gitlab/ssl/gitlab.devops.lab.crt -keyout /etc/gitlab/ssl/gitlab.devops.lab.key -subj "/C=US/ST=New_York/L=Syracuse/O=devops-lab/CN=gitlab.devops.lab/" -addext "subjectAltName = DNS:gitlab.devops.lab"
```

你可以将自己的地理位置信息替换为“New York”和“Syracuse”。接着执行命令，使用 Diffie-Hellman（DH）密钥交换基于证书生成 `.pem` 密钥。请耐心等待，此过程可能需要较长时间：



