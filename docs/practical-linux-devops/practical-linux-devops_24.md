# 11. 使用 Terraform 自动化系统部署

随着你深入 DevOps 工作流，当你开始真正使用基础设施即代码来自动化系统和应用程序部署时，你会发现 Git 技能非常实用。你可以通过编写少量代码文件描述需求，便能在几分钟内启动全新的系统，而无需手动部署系统或制作镜像模板（或克隆快照）。核心理念是一次定义，随处重复部署。

到目前为止你在这本书中学到的一切，都是为使用 Terraform 做准备。Terraform 是一款流行的工具，可用于在本地、AWS 和 Azure 等公有云以及你的 Proxmox DevOps 实验室中配置系统。在本章中，你将使用 Terraform 纯粹通过代码创建 Linux 实例，而这些代码你可以反复使用，每次都能获得完全相同的结果。

## 安装 Terraform

Terraform 是 HashiCorp 的开源工具之一，可免费下载并安装在大多数现代操作系统上，包括流行的 Linux 发行版、Windows、macOS、FreeBSD 和 OpenBSD。你可以下载二进制文件（如`.deb`、`.rpm`、`.exe`等），也可以添加 HashiCorp 仓库并通过系统的包管理器安装。本例采用后一种方式。

在你的 Linux 工作站上，执行清单 11-1 所示的命令来添加仓库密钥、HashiCorp 仓库本身，然后安装 Terraform。本例使用 Ubuntu，但其他 Linux 平台的安装说明可在[`https://terraform.io/downloads`](https://terraform.io/downloads)找到。

```
$ curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
$ sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
$ sudo apt update && sudo apt install terraform
清单 11-1
在 Ubuntu 或 Debian 工作站上安装 Terraform
```

上述操作会将应用程序安装到`/usr/bin/terraform`，该路径应已在系统 PATH 中，无需额外操作即可使用。通过运行帮助命令测试安装：

```
$ terraform -help
Usage: terraform [global options] <subcommand> [args]
...
```

## 使用 Docker 的 Terraform 示例

HashiCorp 网站上有许多优秀的入门示例，包括如何使用 Terraform 配置运行 NGINX Web 服务器的 Docker 容器。这是一个很好的起点，可以突出典型 Terraform 项目文件`main.tf`的组成部分。这些文件定义了*提供者*（你希望用来配置系统的目标平台，如 Docker、AWS、Proxmox、VMware 等）和*资源块*，它们描述了要安装和配置的内容。

查看清单 11-2 中的示例，了解这些元素如何在简单的`main.tf`文件中发挥作用。在工作站上的新目录`~/terraform-repo/nginx`中创建此文件：

```
$ mkdir -p ~/terraform-repo/nginx
```

**注意**

这些示例在您的笔记本电脑或工作站上同时运行 Docker 和 Terraform，但您也可以将容器部署在单独的 Docker 主机`docker.devops.lab`上。要使用该远程 Docker 主机，请将您的`main.tf`中的`docker {}`提供者行修改为以下内容：

```
provider "docker" {
  host = "ssh://user@docker.devops.lab:22"
}
```

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker" ➊
      version = "~> 2.13.0"
    }
  }
}
provider "docker" {} ➋
resource "docker_image" "nginx" { ➌
  name         = "nginx:latest"
  keep_locally = false
}
resource "docker_container" "nginx" { ➍
  image = docker_image.nginx.latest
  name  = "tutorial"
  ports {
    internal = 80
    external = 8000
  }
}
清单 11-2
一个简单的 Terraform main.tf 文件，用于在 Docker 中创建 NGINX 容器
```

Terraform 的`main.tf`文件以`terraform {}`块开头，该块描述了所需的*提供者*。提供者的形式多种多样，HashiCorp 维护着一个注册中心，你可以在其中找到官方和社区贡献的选项。在上述示例中，提供者 ➊ 由特定的*source*和*version*定义。然后在`main.tf`文件的主体部分通过`provider "docker" {}` ➋ 调用该提供者。这些提供者可以有自己的参数（例如添加远程 Docker 主机），你将在后续的 Proxmox 示例中看到这一点。

上述 Docker 示例中的`main.tf`文件包含两个*资源*块。第一个 ➌ 使用原生`docker_image`下载并使用 NGINX 镜像。这类似于执行`docker pull nginx:latest`。第二个资源 ➍ 使用之前定义的`nginx.latest`镜像创建 Docker 容器本身。容器被命名为（`"tutorial"`），其内部端口 80 被映射到外部端口 8000。

这些是非常基础的 Terraform 资源，但已经暗示了该工具更强大的能力，以及它定义基础设施即代码的能力。你描述要配置的内容，Terraform 为你完成工作。无论你使用什么平台——Linux 或其他——Terraform 都知道如何实现。稍后，你将使用资源来定义 Proxmox LXC 模板、存储和网络参数、文件等。

## 使用 Git 跟踪你的工作

既然你正在使用 Git，现在初始化目录来开始跟踪你的工作：

```
$ cd terraform-repo/
$ git init
$ git remote add origin git@github.com:username/terraform-repo.git
```



为了远程跟踪此仓库，按照第 10 章的描述，在你的 GitHub（或 GitLab）仓库中添加一个`terraform-repo`。在使用 GitHub 或其他版本控制系统与 Terraform 配合时，切勿泄露密码和其他安全密钥，否则恶意行为者可能访问你的基础设施。为避免跟踪（或推送）Terraform 特定的文件，在一个新的`terraform-repo/nginx`目录中创建一个`.gitignore`文件，内容如下。这将阻止你的 Terraform 状态文件上传到 Git 仓库：

```
.terraform*
```

## Terraform：你的第一批基础设施

要将你的`main.tf`代码转化为一个正在运行的容器，请执行以下命令。`terraform init`通过下载所需的任何插件（本例中是 Docker 提供程序插件）来初始化项目。接着使用`terraform plan`确认你的代码有效，最后用`terraform apply`构建它：

```
$ cd ~/terraform-repo/nginx
$ terraform init
$ terraform plan
$ terraform apply
```

当你执行`terraform init`时，终端将显示输出，表明它正在下载并初始化 Docker 提供程序。运行`terraform plan`和`terraform apply`将输出 Terraform 部署 NGINX 容器所要执行的步骤。按提示输入“yes”确认。

要确认容器已创建并正在运行，使用一个简单的 Docker 命令：

```
$ docker ps
```

如果你在自己的工作站上运行，请打开浏览器窗口并导航到`http://localhost:8000`查看结果。如果你部署在`docker.devops.lab`主机上，请使用[`http://docker.devops.lab:8000`](http://docker.devops.lab:8000)。

完成后，你可以使用以下简单命令销毁容器（以及 Terraform 部署）：

```
$ terraform destroy
```

系统将提示你确认此步骤，这是避免意外杀死容器的好方法。之后如果你运行`docker ps -a`，会看到该容器已被移除。

你可能会想：“天哪，创建 NGINX 容器似乎很麻烦。”是的，这稍微复杂一些，但在现代 DevOps 工作流中，这种方法使你能够确认容器镜像和标签，为应用程序认证不同的操作系统平台，允许团队共享和重用代码（通过 Git），通过 CI/CD 流水线进一步自动化部署等等。这种可见性使工程师能够自由工作并在高层次上协作。

## 将 Terraform 与 Proxmox 配合使用

简单的 Docker 示例让你初步了解了使用 Terraform 的一些功能和语法，但让我们尝试一些更复杂的内容，使用 Proxmox 的提供程序。在这个例子中，你将使用一个名为`telmate/proxmox`的特定 Terraform 提供程序，为 Proxmox 主机定义一个特殊的 API URL，并引用一个特定的 Proxmox LXC 模板供 Terraform 使用。你还将使用一个独立的`variables.tf`文件来存储将在`main.tf`文件中使用的变量。这是一种更清晰的工作流，将代码的不同元素分开，使其更容易在其他无关项目中跟踪和重用。

尽管以下示例使用了 LXC，你也可以从你上传到 PVE 主机的.iso 文件部署新的 Proxmox 虚拟机，克隆现有的 Proxmox 机器，等等。

### 配置 Proxmox 以配合 Terraform

为了让 Terraform 与 Proxmox 正确通信，你需要在 DevOps 实验室主机上进行一些设置。这些设置创建一个具有执行自动化任务权限的*角色*和*用户*。这些设置可以通过 Proxmox（PVE）主机的命令行或直接从 Proxmox 仪表板应用。以下示例使用 shell 命令，如果你的 Proxmox 集群中有多个 PVE 主机，只需执行一次。在仪表板视图中，这些操作在**数据中心**级别的***权限***菜单下完成。

首先打开一个终端 shell 连接到你的 Proxmox 主机（例如`ssh root@pve01.devops.lab`），然后执行以下三个命令。第一个创建一个具有各种权限的*角色*；第二个创建一个*用户*；第三个将角色附加给用户。`pveum`命令是 Proxmox VE 用户管理器：

```
# pveum role add TerraformProv -privs "VM.Allocate VM.Clone VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Monitor VM.Audit VM.PowerMgmt Datastore.AllocateSpace Datastore.Audit"
# pveum user add terraform-prov@pve --password
# pveum aclmod / -user terraform-prov@pve -role TerraformProv
```

用户名——在前面示例中显示为`terraform-prov`——可以是任何你想要的，但给它起一个易于识别和记忆的名称会很有帮助。此用户还具有与 Proxmox 集群交互的相当多的权限，因此最好为此目的创建一个唯一的用户。

为了让 Terraform 知道你的新`terraform-prov`用户，你必须返回你的 Linux 工作站设置一些环境变量。你可以每次打开新终端时动态设置，但更简单的方法是将这些值添加到你的`~/.bashrc`文件中。这样，每次打开新终端进行 Terraform 工作时它们都会被设置。

用`vi`或你喜欢的文本编辑器打开`~/.bashrc`，滚动到文件底部，并添加以下行。`PM_PASS`中的*密码*值应与创建前面用户时提供的密码匹配：

```
...
export PM_USER="terraform-prov@pve"
export PM_PASS="password"
```

要激活这些变量，要么在工作站上关闭并重新打开终端，要么运行`source ~/.bashrc`加载它们。现在你已准备好继续创建 Terraform 文件。

### 创建 variables.tf 文件

在你的`~/terraform-repo/`目录中，创建一个名为`proxmox_lxc`的新项目文件夹。使用 Terraform 时，你制作的每个项目都应放在自己的文件夹中。创建一个包含`*.terraform*`的`.gitignore`文件，这样这些文件就不会被 Git 跟踪。以下示例将`.gitignore`从你的 NGINX 项目文件夹复制到新项目中：

```
$ mkdir -p ~/terraform-repo/proxmox_lxc
$ cd ~/terraform-repo/proxmox_lxc
$ cp ~/terraform-repo/nginx/.gitignore .
```

你将从在这个新项目文件夹中创建`variables.tf`并添加清单 11-3 中所示的内容开始。

```
variable "ssh_key" {  ➊
default = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDDG5RdyV5UglPZgO0hTK70DODTDGDwRB8Eh9oisqzPNi7He6Tc8uD0GJhufGnYIt5kswMptyVWjvzp09y2wip0aC1yAkFkhlgvwd73GaHbP5syRzHkBL+TWEcPU8T0U/YYOx8TpNI+JTy9fNt6sF3ROrbLh3AQR5C25aBY29ydTXP3AI2r9vx88oIZwktHHBy4H716aPFDj2YhFu4s22E6vfXjPuva8EOUU/JcgEUXN75Aw96I3WzXef4mp/iUBVagJ8li4KN1Zd0mfcpeFqkV1SrupBMZrBbDKDoGVeg0/dNE/fdHGo8fbNB9W34f8WpyMqlP1GWcZiwC+7l100ZH jadams@foo.bar"
}
variable "lxc_proxmox_host_name" {  ➋
default = "ubuntu-lxc-01"
}
variable "lxc_template_name" {  ➌
default = "local:vztmpl/ubuntu-20.04-standard_20.04-1_amd64.tar.gz"
}
variable "root_password" {  ➍
default = "password"
}
variable "cidr" {  ➎
default = "10.128.1.51/24"
}
variable "ip" { ➏
default = "10.128.1.51"
}
```
> 清单 11-3 Terraform `variables.tf`文件的内容



