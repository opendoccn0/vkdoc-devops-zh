# 文档排版

此文件中列出的每个变量都将通过您在此处提供的引用名称进行调用。例如，`ssh_key` 和 `ip` 将在您的 `main.tf` 文件中分别以 `var.ssh_key` 和 `var.ip` 的形式被引用。

第一个变量 `ssh_key` ➊ 是您本地工作站系统上的公钥内容，例如 `~/.ssh/id_rsa.pub`。**切勿**使用前面示例中的内容。请使用 `cat` 命令查看您自己的 `id_rsa.pub` 文件内容，并将该内容粘贴到引号之间的默认值字段中。同时请注意，以这种方式暴露您的 SSH 密钥是不安全的。您可以使用像 HashiCorp Vault 这样的工具来共享机密信息，但这里不再赘述具体方法。

第二个变量 `lxc_proxmox_host_name` ➋ 是您想要给 Proxmox 上的 LXC 实例指定的名称。这可以是您想要的任何字符串，但应与您使用的命名约定保持一致。

第三个变量 `lxc_template_name` ➌ 定义了用于创建实例的 LXC 模板。此示例引用了 Proxmox 主机上**本地**存储设备中可用的模板 `ubuntu-20.04-standard_20.04-1_amd64.tar.gz`。如果您的主机上还没有此模板，请前往您的 Proxmox 控制面板，打开您的主 PVE 实例，点击**本地**存储设备，然后点击 **CT 模板**。接着点击 **模板** 按钮，选择您想要使用的模板。请注意，`variables.tf` 文件包含了完整的 Proxmox 路径 `local:vztmpl/<tempate.tar.gz>`。

`root_password` 变量 ➍ 包含从您的工作站登录到新创建的 LXC 主机时使用的默认密码。您可能还记得，在手动创建 LXC 时，系统会要求您输入一个 root 密码。这就是那个值。当然，这是一种非常不安全的密码存储方式，**不推荐**用于生产环境部署。Terraform 提供了其他工具（包括使用 HashiCorp Vault）来混淆这些值。

`cidr` 变量 ➎ 保存了 LXC 容器的 IP 地址和子网掩码，格式如 `10.128.1.51/24`。您可能记得，在手动创建 Proxmox LXC 时，必须添加完整的 CIDR，而不仅仅是 IP 地址。

最后一个变量是 `ip` ➏，它使用了在 `cidr` 变量中提供的同一个 IP 地址，但不包含子网掩码（`/24`）。当 Terraform 需要使用 `root` 和 `root_password` 登录正在运行的 LXC 时，会使用此变量。

在您的项目目录中创建新的 `main.tf` 文件并添加清单 11-4 示例代码中的内容之前，请先保存此文件。

```
terraform {
required_providers {  ➊
proxmox = {
source  = "telmate/proxmox"
version = "2.9.6"
}
}
}
provider "proxmox" {  ➋
pm_api_url = "https://pve01.devops.lab:8006/api2/json"
}
resource "proxmox_lxc" "advanced_features" {  ➌
target_node      = "pve01"
hostname         = var.lxc_proxmox_host_name
ostemplate       = var.lxc_template_name
password         = var.root_password
unprivileged     = true
ssh_public_keys  = var.ssh_key
searchdomain     = "devops.lab"
start            = true
rootfs {  ➍
storage = "zfs"
size    = "2G"
}
network {  ➎
name   = "eth0"
bridge = "vmbr0"
ip     = var.cidr
gw     = "10.128.1.1"
}
connection {  ➏
type  = "ssh"
user  = "root"
host  = var.ip
private_key = "${file("~/.ssh/id_rsa")}"
}
provisioner "file" { ➐
source = "nginx.yml"
destination = "/root/nginx.yml"
}
provisioner "remote-exec" { ➑
inline = [
"apt update",
"apt install -y ansible",
"/usr/bin/ansible-playbook /root/nginx.yml"
]
}
}
```

**Listing 11-4**
用于创建 Proxmox LXC 的 Terraform 代码 `main.tf`

这个 Terraform 文件将复现在 Proxmox 上创建 LXC 实例时所需的手动步骤，但所有内容都以代码形式呈现。您在执行过程中应该能识别出各个元素。

与之前的 Docker 示例类似，这个 `main.tf` 以 `terraform {}` 代码块 ➊ 开头，这一次引用了 `telmate/proxmox` 源和版本。这用于定义 `provider` 代码块 ➋，其中包含了您的 Proxmox 主机的 URL。

真正的工作始于 `proxmox_lxc resource` 代码块 ➌，它定义了目标节点——使用了您节点的具体名称，该名称可能与您的 DevOps 实验室域名匹配，也可能不匹配。该代码块还引用了您在 `variables.tf` 中创建的四个变量。请注意，`searchdomain` 只是一个字符串值，您可以将其添加到变量中，但此处展示它是为了演示内联语法。最后一个元素是 `start = true`，它告诉 Proxmox 在创建 LXC 后启动它。

`proxmox_lxc resource` 代码块内部的 `rootfs` 部分 ➍ 定义了您要使用的 Proxmox 存储设备（此处设置为 `zfs`；您的可能是 `local-lvm`）。网络部分 ➎ 定义了 LXC 的网络配置。它使用您的 `var.cidr` 来表示 IP 地址和子网掩码。`gw` 条目是您 DevOps 实验室的网关 IP 地址。

`connection` 代码块 ➏ 在您的工作站和新的 LXC 之间建立 SSH 连接。这使得 Terraform 能够登录到该实例并执行您想要的任何任务，这也是您之前设置 `start = true` 的原因。如果实例没有启动，Terraform 就无法执行任何配置步骤。连接块使用您在 `variables.tf` 中设置的 `var.ip` 以及本地系统的私有 `id_rsa` 密钥值来完成安全登录。

`connection` 代码块后面是第一个 `provisioner` 代码块 ➑，它使用 `file` 配置器将文件从您的工作站复制到 LXC。在这种情况下，它是一个简单的 Ansible 剧本，名为 `nginx.yml`，如清单 11-5 所示，您应该将其创建在当前的 project 目录中。除了这个简单的例子，您也可以引用之前任何 Ansible 剧本。这只是一个在真实节点上运行 Ansible 的快速示例，但您可以使用其他 Terraform 配置器将剧本从本地工作站应用到远程节点。

```
---
- hosts: localhost
tasks:
- name: Install NGINX
apt:
name: nginx
state: latest
update_cache: true
```

**Listing 11-5**
一个非常简单的用于部署 NGINX 的 Ansible 剧本，保存在 `nginx.yml` 中

您项目 `main.tf` 文件中的最后一个 `provisioner` 代码块 ➒ 使用 `remote-exec` 资源在正在运行的 LXC 上执行命令。您可以包含多个 `provisioner` 代码块来执行系统启动并运行后的各种操作。它们使用 `connection` 代码块中的信息，并且配置器可用于复制文件、创建目录、安装代理和应用程序等等。

### 使用 Terraform 创建您的 LXC

在创建好 `variables.tf`、`main.tf` 和 `nginx.yml` 文件并设置好环境变量后，您现在就可以初始化、计划和应用您的代码了。在您工作站的项目目录中执行以下命令：

```
$ cd ~/terraform-repo/proxmox-lxc
$ terraform init
$ terraform plan
$ terraform apply
```

与之前的 Docker 示例类似，`init` 命令会安装 provider 插件（这次是 `telmate/proxmox`）并开始追踪您的项目。`plan` 和 `apply` 命令开始执行 Terraform 操作以配置您的节点。

如果在 Terraform 步骤中遇到错误，请确保您的环境变量已设置：

```
$ echo $PM_USER
terraform-prov@pve
$ echo $PM_PASS
password
```

配置完成后，检查您的 Proxmox 控制面板以确认 LXC 已创建。由于您已将该实例设置为使用`root`和您的`id_rsa`密钥，您可以通过运行以下命令从工作站 shell 进入该实例：

```
$ ssh root@10.128.1.51
```