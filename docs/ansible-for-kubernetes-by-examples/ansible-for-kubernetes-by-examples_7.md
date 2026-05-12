# 6. 用于 K8s 管理的 Ansible

用于 Kubernetes 的 Ansible 通过自动化许多与部署和管理大规模分布式系统（如现代生产环境中使用的系统）相关的 manual 流程，帮助组织降低运营成本。这些任务包括：配置节点、设置网络配置，以及在集群环境中的多个节点上为持久数据存储设置存储卷。

所有这一切都可以通过使用 Ansible 易于使用的、以 YAML 格式编写的 playbook 快速完成。总的来说，由于其易用性和先进功能的结合，Ansible 在组织的 IT 架构中实施 Kubernetes 时提供了巨大优势。它允许开发人员和系统管理员快速创建复杂的配置，同时确保跨不同基础设施的一致性，无论这些基础设施是本地部署还是托管在公有云提供商（如 Amazon Web Services (AWS) EC2 实例）或其他运行 Linux 操作系统发行版（如 Ubuntu LTS 服务器版）的云提供商上。现代云原生应用程序采用了图 6-1 所示的工作流程。

![] (images/541143_1_En_6_Chapter/541143_1_En_6_Fig1_HTML.png)

一个流程图展示了现代云原生应用程序采用的工作流程。其流程为：DEV, SIT, UAT, 和 PROD。

**图 6-1** – DEV、SIT、UAT 和 PROD 工作流程

*   **DEV**：开发（软件开发团队）
*   **SIT**：系统集成测试（软件开发人员和 QA 工程师）
*   **UAT**：用户验收测试（选定的客户）
*   **PROD**：生产环境（公共用户）

组织采用 DEV、SIT、UAT 和 PROD 工作流程，是为了利用 Ansible 技术自动化任务的优势，并在执行的每个阶段拥有一致的环境，从而节省时间。

管理多个 Kubernetes 集群来创建 DEV、SIT、UAT 和 PROD 工作流程所需的四个环境，可能是一个耗费 IT 部门 IT 资源的艰巨过程。使用 Ansible 自动化此过程，你可以在这四个阶段之间拥有一致的环境，并专注于向目标受众和利益相关者分发云原生应用程序。



## Helm 包管理器

Helm 包管理器最初由微软创建并使用 GO 语言编写，作为开源项目提供，已成为 Kubernetes 打包和分发应用程序最便捷的方式。一个包包含 Kubernetes 应用程序运行所需的所有必要对象。Helm 是云原生计算基金会（Cloud Native Computing Foundation）的毕业项目。

Helm 常用于在 Kubernetes 集群中安装、升级和发布包。Helm 软件的主要优势如下：

*   创建标准化和可复用的模板
*   消除部署错误

您可以通过名为 Artifact Hub [`https://artifactshub.io/`](https://artifactshub.io/) 的目录轻松搜索所有可用的 Helm 包（在编写本书时有 9161 个结果）。Helm 从被称为 "charts"（Helm 行话）的包中检索软件。这些包分布在各个仓库中。

要使用 Helm，您必须在工作站上安装 `helm` 命令行工具。您可以在官方网站 [`https://helm.sh/`](https://helm.sh/) 上找到该工具。Helm 适用于大多数现代操作系统：Linux（i386、amd64、arm、arm64、ppc64le 和 s390x）、macOS（Intel 和 Apple Silicon）以及 Windows（amd64）。也可以使用最常见的包管理器来安装 Helm：Homebrew、Chocolatey、Scoop、GoFish 和 Snap。

要报告集群内部署的 Helm 包，您可以使用手动命令 `helm list`。此命令会显示当前命名空间中安装的所有 Helm 包，以及它们的版本和其他信息。

您还可以使用 `helm status` 命令获取特定包的详细信息，例如其部署版本、发布历史以及在部署包时创建的资源列表。

此外，您可以使用 `helm history` 命令查看当前命名空间中已安装或已删除的发布列表。同时，`helm search` 命令可用于在已配置的仓库中搜索包。

`kubernetes.core` Ansible 集合使您能够自动化执行 Helm 中的任务，并以 Ansible 的方式获取相同的信息。以下模块专门用于与 Helm 相关的任务：

*   `helm`：使用包管理器 Helm 添加、更新和删除 Kubernetes 包
*   `helm_info`：获取部署到 Kubernetes 集群中的 Helm 包的信息
*   `helm_plugin`：添加、更新和删除 Helm 插件
*   `helm_plugin_info`：获取您的 Helm 插件的信息
*   `helm_repository`：添加、更新和删除 Helm 仓库
*   `helm_template`：渲染 Helm chart 模板

在下一节中，您将把 Ansible 模块应用于一些实际示例。

Ansible Helm 模块依赖于应在系统中安装的 `helm` 命令行工具。当 Ansible 无法使用 `helm` 工具时，代码执行将终止并显示以下致命运行时错误：

```
"msg": "Failure when executing Helm command. Exited 1
```

在大多数情况下，只需要安装 `helm` 工具即可。当某些依赖项缺失时，屏幕上的消息会显示确切缺失的库：

```
/bin/helm\", line 24, in \n    import glib\nModuleNotFoundError: No module named 'glib'\n"
```

该消息指出系统上缺少 `glib` Python 库。您可以安装以下内容：

```
$ pip install glib
```

## Helm 仓库

Helm 仓库使您能够像操作系统中的包管理器一样简单地安装包（Helm 行话中的 "charts"）。仓库是一个 Web 服务器，其中包含一个 `index.yaml` 文件和打包好的 charts。要管理 Helm 仓库，您可以使用手动命令 `helm repo` 或 Ansible 模块 `kubernetes.core.helm_repository`。该命令和 Ansible 模块允许您添加、删除和列出 Helm 仓库。

最著名且广泛使用的仓库是 *Bitnami* 仓库。Bitnami 以其用于 Web 应用和软件栈的安装程序和软件包库以及虚拟设备而闻名，于 2019 年 5 月被 VMWare 收购。Bitnami 仓库托管了诸如 Redis、PostgreSQL、MySQL、ExternalDNS、RabbitMQ、Apache Kafka、Keycloak、MongoDB、MinIO、Metrics Server、WordPress、Thanos、MariaDB、NGINX、ElasticSearch、MetalLB、InfluxDB、Apache ZooKeeper、Fluentd、Prometheus、Cassandra、Grafana、Harbor、Apache Spark、MariaDB Galera、Kibana、Odoo、Drupal、Contour、Memcached、Apache Tomcat、Apache AirFlow、Jenkins、Redmine、JupyterHub、Apache、Argo CD、HashiCorp Consul、MediaWiki、Moodle、Logstash、PyTorch、DokuWiki、Magento、Matomo、Prestashop、Apache Solr、ASP .NET Core、Kong、Apache MXNet、Parse、SonarQube、Joomla、EJBCA、HAProxy、OpenCart、phpBB、TensorFlow、Appsmith、Jaeger、Gitea、Pinniped 等包。

#### 添加 Helm 仓库

您可以通过使用 `helm repo` 命令手动添加一个新的 Helm 仓库：

```
$ helm repo add  
```

您可以使用 `kubernetes.core.helm_repository` Ansible 模块来自动化 Helm 仓库管理。

以下 `helm_repo_present.yml` Ansible Playbook 将 Bitnami 仓库添加到您的集群，或验证它是否已存在。当处理私有仓库时，您还可以指定证书颁发机构（CA）证书的路径（`ca_cert` 参数）和 API 密钥（`api_key` 参数），启用域凭据（`pass_credentials` 参数），并指定基本身份验证（`repo_username` 和 `repo_password` 参数）或 Helm 二进制文件的特定路径（`binary_path` 参数）。针对 `bitnami` 公共 Helm 仓库的完整 Ansible Playbook 如下所示。对于其他 Helm 仓库，只需自定义 `helm_chart_name` 和 `helm_chart_url` 变量即可，如演示代码 6-1 所示。

```
---
- name: k8s helm repo
  hosts: all
  vars:
    helm_chart_name: "bitnami"
    helm_chart_url: "https://charts.bitnami.com/bitnami"
  tasks:
    - name: helm repo present
      kubernetes.core.helm_repository:
        name: "{{ helm_chart_name }}"
        repo_url: "{{ helm_chart_url }}"
        repo_state: present
代码清单 6-1
helm_repo_present.yml 文件
```

您可以使用 `ansible-playbook` 命令并指定清单文件和 playbook 文件名来执行代码：

```
$ ansible-playbook -i inventory helm_repo_present.yml
```

当您想在 Ansible 控制器中执行 Playbook 代码时，请在清单中指定 `localhost`，如代码清单 6-2 所示。

```
localhost ansible_connection=local
代码清单 6-2
清单文件
```

使用 `ansible-playbook` 命令成功执行后的输出包括以下内容：

*   播放概要状态: `ok=2 changed=1`
*   任务状态:

```
TASK [helm repo present]
changed: [localhost]
```

执行完 Ansible Playbook 后，您的 Kubernetes 集群中就有了 `bitnami` 仓库。您可以使用手动 `helm` 命令来确认：

```
$ helm repo list
```

该报告会向您显示 Kubernetes 集群中已安装的 Helm 仓库的名称和 URL。



#### 移除 Helm 仓库

要移除一个仓库，你可以使用 `helm repo` 手动命令：

```
$ helm repo remove 
```

或者，你也可以在 Kubernetes 集群中使用 Ansible Playbook 来自动化此过程。如代码清单 6-3 所示，`helm_repo_absent.yml` Ansible Playbook 可从 Kubernetes 集群中移除 `bitnami` Helm 仓库。

```
- name: k8s helm repo
hosts: all
vars:
helm_chart_name: "bitnami"
tasks:
- name: helm repo removed
kubernetes.core.helm_repository:
name: "{{ helm_chart_name }}"
repo_state: absent
代码清单 6-3
helm_repo_absent.yml 文件
```

你可以在 Ansible 控制节点上执行此操作，并在清单中指定 `localhost`（参见代码清单 6-4）。

```
localhost ansible_connection=local
代码清单 6-4
清单文件
```

你可以使用 `ansible-playbook` 命令执行代码，并通过 `-i` 参数指定清单文件和 Playbook 文件名：

```
$ ansible-playbook -i inventory helm_repo_absent.yml
```

使用 `ansible-playbook` 命令成功执行后的输出将包含以下内容：

-   剧本执行状态汇总：`ok=2 changed=1`
-   任务状态：

```
TASK [helm repo removed]
changed: [localhost]
```

成功执行 Ansible Playbook 后，你的 Kubernetes 集群将移除 `bitnami` 仓库。你可以使用手动 `helm` 命令进行确认：

```
$ helm repo list
```

该命令的输出会显示你 Kubernetes 集群中已安装的 Helm 仓库的名称和 URL。

## Helm 包

当你的 Kubernetes 集群中配置了 Helm 仓库后，你可以安装任何你需要的 Helm 包。全球有许多可用的 Helm Charts。Helm 包也被称为 "Charts"。你可以使用手动 `helm` 命令或 Ansible `kubernetes.core.helm` 模块。

#### 安装 Helm 包

以下 Ansible Playbook 使用 Bitnami 仓库中的 `nginx` 图表安装流行的 NGINX Web 服务器。你可以使用上一节中的代码启用此仓库。请随意根据你的 Kubernetes 集群中的变量进行自定义：

- `chart_name`：要安装的图表名称 (`nginx-server`)
- `chart_ref`：用于获取图表的仓库名称 (`bitnami/nginx`)
- `myproject`：目标 Kubernetes 命名空间/OpenShift 项目的名称 (`ansible-examples`)

完整的 Ansible Playbook 如代码清单 6-5 所示。

```
- name: k8s helm
hosts: all
vars:
chart_name: "nginx-server"
chart_ref: "bitnami/nginx"
myproject: "ansible-examples"
tasks:
- name: helm chart present
kubernetes.core.helm:
name: "{{ chart_name }}"
namespace: "{{ myproject }}"
chart_ref: "{{ chart_ref }}"
release_state: present
代码清单 6-5
helm_present.yml 文件
```

你可以使用 `localhost` 清单在 Ansible 控制节点上执行代码，如代码清单 6-6 所示。

```
localhost ansible_connection=local
代码清单 6-6
清单文件
```

你可以使用 `ansible-playbook` 命令执行你的 `helm_present.yml` Ansible Playbook，并通过 `-i` 参数指定清单文件和 Playbook 文件名：

```
$ ansible-playbook -i inventory helm_present.yml
```

使用 `ansible-playbook` 命令成功执行后的输出将包含以下内容：

-   剧本执行状态汇总：`ok=2 changed=1`
-   任务状态：

```
TASK [helm chart present]
changed: [localhost]
```

利用 Ansible 的幂等性，当你以期望状态已存在的方式执行代码时，代码将仅返回 `ok` 状态。你可以在下一节中验证你的 Kubernetes 集群中 Helm "chart" 包的安装状态（参见报告 Helm 包一节）。

#### 移除 Helm 包

与安装 Helm "chart" 包的方式相同，你可以使用 Kubernetes 集群中的 Ansible Playbook 自动化其移除过程。请随意根据你的 Kubernetes 集群中的变量进行自定义：

- `chart_name`：要安装的图表名称 (`nginx-server`)
- `myproject`：目标 Kubernetes 命名空间/OpenShift 项目的名称 (`ansible-examples`)

完整的 Ansible Playbook 如代码清单 6-7 所示。

```
- name: k8s helm
hosts: all
vars:
chart_name: "nginx-server"
myproject: "ansible-examples"
tasks:
- name: helm chart absent
kubernetes.core.helm:
name: "{{ chart_name }}"
namespace: "{{ myproject }}"
release_state: absent
代码清单 6-7
helm_absent.yml 文件
```

当你在 Ansible 控制节点上执行代码时，会使用 `localhost` 清单（参见代码清单 6-8）。

```
localhost ansible_connection=local
代码清单 6-8
清单文件
```

`ansible-playbook` 命令会执行你的代码，并通过 `-i` 参数指定清单文件和 `helm_absent.yml` 文件名：

```
$ ansible-playbook -i inventory helm_absent.yml
```

使用 `ansible-playbook` 命令成功执行后的输出将包含以下内容：

-   剧本执行状态汇总：`ok=2 changed=1`
-   任务状态：

```
TASK [helm chart absent]
changed: [localhost]
```

你可以在下一节中验证你的 Kubernetes 集群中 Helm "chart" 包的已移除状态（参见报告 Helm 包）。

#### 报告 Helm 包

你可以使用手动 `helm` 命令或 Ansible `kubernetes.core.helm_info` 模块来验证已安装的 Helm "chart" 包的状态。`release_state` 参数可能很有用（默认为 `deployed` 和 `failed`）：

- `all`：显示所有版本
- `deployed`：仅显示已部署的版本
- `failed`：仅显示失败的版本
- `pending`：仅显示待处理的版本
- `superseded`：仅显示已被取代的版本
- `uninstalled`：仅显示已卸载的版本
- `uninstalling`：仅显示正在卸载的版本

请随意自定义以下代码的变量：

- `chart_name`：要安装的图表名称 (`nginx-server`)
- `myproject`：目标 Kubernetes 命名空间/OpenShift 项目的名称 (`ansible-examples`)

代码清单 6-9 中所示的 Ansible Playbook 完整代码显示了 Helm 图表。

```
- name: k8s helm
hosts: all
vars:
chart_name: "nginx-server"
myproject: "ansible-examples"
tasks:
- name: gather chart information
kubernetes.core.helm_info:
name: "{{ chart_name }}"
release_namespace: "{{ myproject }}"
代码清单 6-9
helm_info.yml 文件
```

代码清单 6-10 中所示的 `localhost` 清单在 Ansible 控制节点上执行代码。

```
localhost ansible_connection=local
代码清单 6-10
清单文件
```

你可以使用 `ansible-playbook` 命令执行代码，并指定清单文件和 Playbook 文件名：

```
$ ansible-playbook -i inventory helm_info.yml
```

使用 `ansible-playbook` 命令成功执行后的输出将包含以下内容：

-   剧本执行状态汇总：`ok=2 changed=1`
-   任务状态：

```
TASK [gather chart information]
changed: [localhost]
```

`helm_info.yml` 剧本的输出显示了有关已安装的 "chart" 包的信息：应用程序版本、图表版本、修订版本、状态以及更新日期时间。



## Helm 插件

Helm 插件是扩展 Helm 功能的软件插件。

如需手动报告集群内部署的 Helm 插件，可以使用 `helm plugin list` 命令。该命令将列出当前命名空间中安装的所有插件及其版本和其他信息。

此外，你可以使用 `helm plugin install` 命令安装插件，以及使用 `helm plugin update` 命令更新插件。`helm plugin uninstall` 命令可用于卸载插件。最后，`helm plugin status` 命令可用于获取特定插件的详细信息。你可以使用 `kubernetes.core.helm_plugin` Ansible 模块自动管理 Helm 插件。

#### 安装 Helm 插件

许多 Helm 插件通过新的软件组件来扩展 Helm 的功能。例如，名为 `helm env` 的 Helm 插件允许用户查看环境变量。以下 Ansible Playbook 会下载 `helm env` 插件的最新发行版，并将其安装到你的 Kubernetes 集群中。你可以自由定制插件路径和 Kubernetes 命名空间/OpenShift 项目变量：

- `myplugin_name`：要安装的插件名称（`env`）
- `myplugin_path`：从中获取插件的仓库名称（[`https://github.com/adamreese/helm-env`](https://github.com/adamreese/helm-env)）

完整的 Ansible Playbook 如清单 6-11 所示。

```yaml
- name: k8s helm plugin
  hosts: all
  vars:
    myplugin_name: "env"
    myplugin_path: "https://github.com/adamreese/helm-env"
  tasks:
    - name: helm plugin present
      kubernetes.core.helm_plugin:
        plugin_name: "{{ myplugin_name }}"
        plugin_path: "{{ myplugin_path }}"
        state: present
```

*清单 6-11 helm_plugin_present.yml 文件*

`localhost` 清单在 Ansible 控制器中执行你的代码（参见清单 6-12）。

```
localhost ansible_connection=local
```

*清单 6-12 清单文件*

你可以使用 `ansible-playbook` 命令执行代码：

```
$ ansible-playbook -i inventory helm_present.yml
```

使用 `ansible-playbook` 命令成功执行后，输出包括以下内容：

- Play 摘要状态：`ok=2 changed=1`
- 任务状态：

```
TASK [helm plugin present]
changed: [localhost]
```

你可以在下一节（参见报告 Helm 插件）中验证已安装的 Helm 插件。

代码的一个可能的改进是使用一个命名空间列表，并通过 Ansible Playbook 循环处理它们。

#### 移除 Helm 插件

当你的 Kubernetes 集群中不再需要某个插件时，你可以使用 `kubernetes.core.helm_plugin` Ansible 模块自动化移除过程。完整的 Ansible Playbook 如清单 6-13 所示。

```yaml
- name: k8s helm plugin
  hosts: all
  vars:
    myplugin_name: "env"
  tasks:
    - name: helm plugin absent
      kubernetes.core.helm_plugin:
        plugin_name: "{{ myplugin_name }}"
        state: absent
```

*清单 6-13 helm_plugin_absent.yml 文件*

`localhost` 清单在 Ansible 控制器中执行你的代码，如清单 6-14 所示。

```
localhost ansible_connection=local
```

*清单 6-14 清单文件*

你可以使用 `ansible-playbook` 命令执行此代码：

```
$ ansible-playbook -i inventory helm_absent.yml
```

使用 `ansible-playbook` 命令成功执行后，输出包括以下内容：

- Play 摘要状态：`ok=2 changed=1`
- 任务状态：

```
TASK [helm plugin absent]
changed: [localhost]
```

你可以在下一节（参见报告 Helm 插件）中验证已安装的 Helm 插件。

#### 报告 Helm 插件

你可以使用 `helm plugin list` 手动命令来报告集群内部署的 Helm 插件。该命令列出当前命名空间中安装的所有插件及其版本和其他信息。你可以使用 `kubernetes.core.helm_plugin_info` Ansible 模块自动化此过程。

清单 6-15 中所示的 Ansible Playbook 显示了安装在 `ansible-examples` 命名空间中的 `env` 插件的版本。

```yaml
- name: k8s helm plugin
  hosts: all
  vars:
    myplugin_name: "env"
  tasks:
    - name: helm plugin info
      kubernetes.core.helm_plugin_info:
      register: output
    - name: print plugin version
      ansible.builtin.debug:
        msg: "{{ (output.plugin_list | selectattr('name', 'equalto', myplugin_name) | list)[0].version }}"
```

*清单 6-15 helm_plugin_info.yml 文件*

你可以在你的 Ansible 控制器中使用 `localhost` 清单执行该代码，如清单 6-16 所示。

```
localhost ansible_connection=local
```

*清单 6-16 清单文件*

你可以使用 `ansible-playbook` 命令并指定 `-i` 参数（用于清单文件）和 playbook 文件名来执行你的 `helm_present.yml` Ansible Playbook：

```
$ ansible-playbook -i inventory helm_plugin_info.yml
```

使用 `ansible-playbook` 命令成功执行后，输出包括以下内容：

- Play 摘要状态：`ok=3 changed=0`
- 任务状态：

```
TASK [helm plugin info]
ok: [localhost]
TASK [print plugin version]
ok: [localhost]
```

## 部署监控工具

Prometheus 是一种基于时间序列数据的流行监控工具。在底层，它流式传输属于同一指标和同一组标记维度的带时间戳的值。Prometheus 的优势之一是与 Kubernetes 的深度集成。

你可以选择多种不同的方式在你的 Kubernetes 集群内部署监控工具：

- Prometheus Operator 和 `kube-prometheus`
- Ansible 角色 `cloudalchemy.prometheus`
- Helm Chart

Prometheus Operator 是 Kubernetes 原生解决方案，允许你部署和管理 Prometheus 及其组件，例如 Alertmanager 和 Grafana。它提供声明式配置，允许你指定监控堆栈的期望状态，Operator 将确保其始终保持最新。除了部署 Prometheus，Operator 还可用于配置监控规则、管理告警规则和设置仪表板。要部署 Prometheus Operator，你可以使用接下来讨论的不同选项。

### kube-prometheus

`kube-prometheus` 项目是使用 Prometheus Operator 通过 Prometheus 安装端到端 Kubernetes 集群监控的最简单方法。它通过将 Prometheus Operator 部署为 `kube-prometheus` 的一部分来部署它。`kube-prometheus` 项目会部署 Prometheus Operator，并默认调度一个名为 `prometheus-k8s` 的 Prometheus 任务，该任务带有告警和规则。默认部署包括多个 Prometheus 和 Alertmanager 实例、指标导出器（例如用于收集节点指标的 `node_exporter`）、将 Prometheus 链接到各种指标端点的抓取目标配置，以及用于通知集群中潜在问题的示例告警规则。此设置通过三个手动步骤完成：

1.  下载 `kube-prometheus` 项目：

    ```
    $ git clone https://github.com/prometheus-operator/kube-prometheus.git
    ```

2.  部署 `kube-prometheus`：

    ```
    $ kubectl create -f manifests/setup
    $ kubectl create -f manifests/
    ```

3.  转发 Prometheus、Alertmanager 和 Grafana 的端口：

    ```
    $ kubectl --namespace monitoring port-forward svc/prometheus-k8s 9090
    $ kubectl --namespace monitoring port-forward svc/alertmanager-main 9093
    $ kubectl --namespace monitoring port-forward svc/grafana 3000
    ```



### Ansible 集合

当你想要自动化安装 Prometheus 时，可以使用 Ansible 进行部署。你需要从 Ansible Galaxy 仓库获取名为 `prometheus.prometheus` 的 Ansible 集合。该集合要求安装 `community.crypto` 集合（由 `ansible-galaxy` 工具解析）。该集合中的 Prometheus 角色取代了先前已弃用的 `cloudalchemy.prometheus` Ansible 角色。

1.  手动安装集合：
    ```
    $ ansible-galaxy collection install prometheus.prometheus
    ```

2.  通过 `requirements.yml` 安装集合，如清单 6-17 所示。

    ```
    collections:
    - name: prometheus.prometheus
    清单 6-17
    requirements.yml 文件
    ```

在 Ansible 控制节点上运行时，该角色需要 `jmespath` Python 库和 `gnu-tar`，如清单 6-18 所示。

```
- name: install prometheus
hosts: all
roles:
- prometheus.prometheus.prometheus
vars:
prometheus_targets:
node:
- targets:
- k8s.ansiblepilot.com:9100
labels:
env: ansible-examples
清单 6-18
prometheus.yml 文件
```

`localhost` 清单会在 Ansible 控制节点中执行你的代码（参见清单 6-19）。

```
localhost ansible_connection=local
清单 6-19
清单文件
```

你可以使用 `ansible-playbook` 命令并指定清单文件和剧本文件名来执行代码：

```
$ ansible-playbook -i inventory prometheus.yml
```

使用 `ansible-playbook` 命令成功执行后的输出包括以下内容：

*   执行摘要状态：`ok=2 changed=1`
*   根据 `prometheus.prometheus.prometheus` 角色生成的许多消息

### Helm Chart

安装 Prometheus Operator 的另一种方式是通过 Helm Chart。你可以复用上一节（参见 Helm 包管理器）中的 Ansible 剧本，但使用不同的 Ansible 变量。你可以通过 `ansible-playbook` 命令的 `-e` 参数在命令行中指定额外的变量。这些额外变量会覆盖 Ansible 剧本中的值。

通过指定以下 URL 来启用名为 `prometheus-community` 的 Helm 仓库：

```
$ ansible-playbook -i inventory -e "helm_chart_name=prometheus-community" -e "helm_chart_url=https://prometheus-community.github.io/helm-charts" helm_repo_present.yml
```

从 `prometheus-community` Helm 仓库安装名为 `kube-prometheus-stack` 的 Helm Chart 包，操作如下：

```
$ ansible-playbook -i inventory -e "chart_name=kube-prometheus-stack" -e "chart_ref=prometheus-community/kube-prometheus-stack" helm_present.yml
```

## 从资源中获取日志

要从 Kubernetes 资源手动获取日志，你可以使用 `kubectl logs` 命令。此命令允许你查看 Pod 中某个容器的日志，或者检索 Deployment、StatefulSet 或 CronJob 等资源的日志。该命令的语法如下：

```
$ kubectl logs <资源名称> [-c <容器名称>]
```

如果未提供容器名称，将获取 Pod 中第一个容器的日志。例如，要查看 Deployment 的日志，你可以使用 `kubectl logs my-deployment` 命令。这将显示该 Deployment 中所有 Pod 的日志。要查看 Pod 中特定容器的日志，可以使用 `kubectl logs my-pod -c my-container` 命令。

清单 6-20 中所示的 Ansible 剧本从 `ansible-examples` 命名空间中的 `ansible-examples` Pod 获取日志。

```
- name: k8s log
hosts: all
vars:
myproject: "ansible-examples"
pod_name: "nginx-server"
tasks:
- name: get log from pod
kubernetes.core.k8s_log:
name: "{{ pod_name }}"
namespace: "{{ myproject }}"
register: log
- name: display log
ansible.builtin.debug:
var: log
清单 6-20
log_pod.yml 文件
```

而清单 6-21 中的 Ansible 剧本可以从不同的资源获取日志：Deployment、DeploymentConfig、StatefulSet 和 CronJob。

```
- name: k8s log
hosts: all
vars:
myproject: "ansible-examples"
myname: "nginx-server"
mykind: "Deployment"
tasks:
- name: get log from resource
kubernetes.core.k8s_log:
api_version: apps/v1
kind: "{{ mykind }}"
namespace: "{{ myproject }}"
name: "{{ myname }}"
register: log
- name: display log
ansible.builtin.debug:
var: log
清单 6-21
log_resource.yml 文件
```

`localhost` 清单会在 Ansible 控制节点中执行你的代码，如清单 6-22 所示。

```
localhost ansible_connection=local
清单 6-22
清单文件
```

你可以使用 `ansible-playbook` 命令执行代码（指定 `log_pod.yml` 或 `log_resource.yml` 文件）：

```
$ ansible-playbook -i inventory log_pod.yml
```

使用 `ansible-playbook` 命令成功执行后的输出包括以下内容：

*   执行摘要状态：`ok=2 changed=1`
*   屏幕上显示的日志消息

## 应用 JSON 补丁操作

JSON Patch 是一种用于描述 JSON 文档变更的格式。要手动对现有 Kubernetes 对象应用 JSON 补丁操作，可以使用 `kubectl patch` 命令。该命令接受两个参数——对象名称和一个 JSON 补丁文件。补丁文件应包含一个或多个 JSON 或 YAML 格式的操作，这些操作将应用于该对象。例如，要为现有 Pod 添加一个新标签，你可以创建一个包含清单 6-23 中 YAML 内容的补丁文件。

```
- op: add
path: /metadata/labels/new-label
value: new-value
清单 6-23
patch-file.yaml 文件

接下来，你可以使用以下命令将此补丁应用于 `nginx-server` Pod 对象：

```
$ kubectl patch pod nginx-server --patch "$(cat patch-file.yaml)"
```

这将向 Pod 添加新标签。你可以使用相同的命令配合不同的补丁文件来对集群中的其他对象进行更改。

你也可以使用清单 6-24 中所示的 Ansible 剧本自动化之前的操作。

```
- name: k8s patch
hosts: all
vars:
mypod: "nginx-server"
myproject: "ansible-examples"
tasks:
- name: patch a Pod
kubernetes.core.k8s_json_patch:
kind: Pod
namespace: "{{ myproject }}"
name: "{{ mypod }}"
patch:
- op: add
path: /metadata/labels/new-label
value: new-value
清单 6-24
patch.yml 文件
```

`localhost` 清单在 Ansible 控制节点中执行此代码，如清单 6-25 所示。

```
localhost ansible_connection=local
清单 6-25
清单文件
```

你可以使用 `ansible-playbook` 命令执行 `patch.yml` Ansible 剧本：

```
$ ansible-playbook -i inventory patch.yml
```

使用 `ansible-playbook` 命令成功执行后的输出包括以下内容：

*   执行摘要状态：`ok=2 changed=1`
*   任务状态：
    ```
    TASK [patch a Pod]
    changed: [localhost]
    ```



## 向 Pod 复制文件和目录

在 Kubernetes 中，向 Pod 复制文件或从 Pod 中复制出文件非常有用，尤其是在开发初期或进行某些调查时。对于手动操作，你可以使用 `kubectl cp` 命令。该命令允许你在 Pod 和本地文件系统之间复制文件和目录。命令的语法是 `kubectl cp <源路径> <目标路径>`，其中源路径可以是 Pod 或本地文件系统，目标路径也可以是 Pod 或本地文件系统。例如，要将文件从 Pod 复制到本地文件系统，可以使用以下命令：

```
$ kubectl cp :/path/to/file /local/destination/path
```

类似地，要将文件从本地文件系统复制到 Pod，可以使用以下命令：

```
$ kubectl cp /local/source/path :/path/to/destination
```

你可以使用 `kubernetes.core.k8s_cp` Ansible 模块来自动化此操作。参数 `state` 定义了默认操作是将数据从本地复制到 Pod（`to_pod` 选项），还是从 Pod 复制到本地（`from_pod` 选项）。清单 6-26 中的 Ansible Playbook 将`ansible-examples` 命名空间中名为 `nginx-server` 的 Pod 的 `/data` 目录中的数据复制到本地文件夹 `/tmp/data`。

```
- name: k8s copy
hosts: all
vars:
mypod: "nginx-server"
myproject: "ansible-examples"
remote_path: "/data"
local_path: "/tmp/data"
direction: "from_pod"
tasks:
- name: copy data
kubernetes.core.k8s_cp:
namespace: "{{ myproject }}"
pod: "{{ mypod }}"
remote_path: "{{ remote_path }}"
local_path: "{{ local_path }}"
state: "{{ direction }}"
清单 6-26
cp.yml 文件
```

你可以在 Ansible 控制器中使用 `localhost` 清单来执行代码，如清单 6-27 所示。

```
localhost ansible_connection=local
清单 6-27
清单文件
```

你可以通过使用 `ansible-playbook` 命令并指定 `-i` 参数来指定清单文件和 playbook 文件名，从而执行你的 `cp.yml` Ansible Playbook：

```
$ ansible-playbook -i inventory cp.yml
```

使用 `ansible-playbook` 命令成功执行的输出包括以下内容：

*   执行回顾状态：`ok=2 changed=1`
*   任务状态：

```
TASK [copy data]
changed: [localhost]
```

## 管理 Kubernetes 上的服务

要管理 Kubernetes 上的服务，你可以使用 `kubectl` 命令行工具。这个工具允许你在 Kubernetes 集群中创建、编辑、删除和查看服务。

要创建服务，你可以使用 `kubectl expose` 命令，该命令将一个部署或 Pod 作为参数。

要编辑服务，你可以使用 `kubectl edit` 命令，该命令将在编辑器中打开服务定义。

要删除服务，你可以使用 `kubectl delete` 命令，该命令将服务名称和命名空间作为参数。

要查看服务，你可以使用 `kubectl get` 命令，该命令将服务名称和命名空间作为参数。

你也可以使用 `kubectl describe` 命令来查看服务的详细信息。

你可以使用以下 Ansible Playbook（参见清单 6-28）来自动化管理 Kubernetes 集群上的服务。

```
- name: k8s service
hosts: all
tasks:
- name: expose https port with ClusterIP
kubernetes.core.k8s_service:
state: present
name: port-https
namespace: default
ports:
- port: 443
protocol: TCP
selector:
key: special
清单 6-28
service.yml 文件
```

你可以在 Ansible 控制器中通过指定清单中的 `localhost` 来执行代码，如清单 6-29 所示。

```
localhost ansible_connection=local
清单 6-29
清单文件
```

你可以使用 `ansible-playbook` 命令并指定 `-i` 参数来指定清单文件和 `playbook` 文件名，从而执行代码：

```
$ ansible-playbook -i inventory service.yml
```

使用 `ansible-playbook` 命令成功执行的输出包括以下内容：

*   执行回顾状态：`ok=2 changed=1`
*   任务状态：

```
TASK [expose https port with ClusterIP]
changed: [localhost]
```

## 污点节点

污点和容忍度是一种灵活的方式，可以引导 Pod 远离某些节点，或驱逐不应该运行的 Pod。污点节点的一个典型用例是利用具有特殊硬件（如 GPU）的特定节点，仅运行需要使用该专用硬件的 Pod，并阻止不需要该硬件的 Pod 运行。此外，当你需要在 Kubernetes 集群中执行维护时，也可以使用这个工具。

Kubernetes 污点用于将节点标记为无法调度任何不容忍该污点的 Pod。当需要对节点执行维护时，这非常有用，因为它确保节点上正在运行的任何现有 Pod 将保持运行，而任何新 Pod 将被重新调度到集群中的其他节点上。`taint` 命令的工作原理是向节点添加一个标签，然后使用该标签来标识哪些 Pod 不应被调度到该节点上。当维护完成时，可以移除这个标签，从而允许节点再次开始接受新的 Pod。

清单 6-30 中的 Ansible Playbook 对 `mynode` 变量中定义的节点设置污点，并设置 `NoExecute` 和 `NoSchedule` 属性的键和值。该 playbook 使用了 `kubernetes.core.k8s_taint` Ansible 模块，该模块于 2022 年 3 月在 `kubernetes.core` Ansible 集合的 2.3 版本中引入。

```
- name: k8s taint
hosts: all
vars:
mynode: "k8s.ansiblepilot.com"
tasks:
- name: taint node
kubernetes.core.k8s_taint:
state: present
name: "{{ mynode }}"
taints:
- effect: NoExecute
key: "key1"
value: "value1"
- effect: NoSchedule
key: "key1"
value: "value1"
清单 6-30
taint.yml 文件
```

你可以在 Ansible 控制器中通过指定清单中的 `localhost` 来执行代码，如清单 6-31 所示。

```
localhost ansible_connection=local
清单 6-31
清单文件
```

你可以使用 `ansible-playbook` 命令并指定 `-i` 参数来指定清单文件和 playbook 文件名，从而执行代码：

```
$ ansible-playbook -i inventory taint.yml
```

使用 `ansible-playbook` 命令成功执行的输出包括以下内容：

*   执行回顾状态：`ok=2 changed=1`
*   任务状态：

```
TASK [taint node]
changed: [localhost]
```



## 节点腾空、封锁或解除封锁

Kubernetes Drain 是一种工具，用于在对节点执行维护之前，安全地从该节点上驱逐所有 Pod。需要注意的是，规划一个维护窗口始终是良好的实践。Drain 操作通常与 Taint 操作结合使用。

当你运行 `drain` 命令时，Kubernetes 将尝试删除节点上的所有 Pod，但镜像 Pod 除外。镜像 Pod 由 ReplicationController、Job 或 DaemonSet 创建。`drain` 命令还允许你指定一个 `PodDisruptionBudget`，这将确保在驱逐过程中，节点上运行的 Pod 数量不会低于指定的最小值。一旦驱逐过程完成，你就可以安全地对节点执行维护操作，因为 Pod 将被安全地重新调度到集群中的其他节点上。

Kubernetes Cordon 将一个节点标记为“不可调度”，这意味着不会有新的 Pod 被调度到该节点上。当需要对节点进行维护时，这非常有用，因为它可以确保节点上任何现有运行的 Pod 保持运行，而任何新的 Pod 将被重新调度到集群中的其他节点上。`cordon` 命令通过将节点的 `unschedulable` 标志设置为 `true` 来工作，这将阻止 Kubernetes 调度器将任何新的 Pod 放置到该节点上。维护完成后，`unschedulable` 标志可以重置回 `false`，从而允许节点再次开始接受新的 Pod。

Kubernetes Uncordon 用于将节点标记为 `schedulable`（可调度），这意味着新的 Pod 可以被调度到该节点上。这与 `kubectl cordon` 命令相反，后者将节点标记为 `unschedulable`（不可调度），从而阻止新的 Pod 被调度到该节点上。`uncordon` 命令通过将节点的 `unschedulable` 标志设置为 `false` 来工作，允许 Kubernetes 调度器将新的 Pod 放置到该节点上。当节点上的维护已完成，并且你想允许新的 Pod 在该节点上开始运行时，这个命令非常有用。

清单 6-32 中显示的 Ansible Playbook 将节点设置为 `drain`（腾空）状态，但如果存在不由 ReplicationController、Job 或 DaemonSet 管理的 Pod，则会中止该操作。它使用了一个十分钟的宽限期。

```
- name: k8s drain
  hosts: all
  vars:
    mynode: "k8s.ansiblepilot.com"
    grace_period: 600
  tasks:
    - name: drain node
      kubernetes.core.k8s_drain:
        state: drain
        name: "{{ mynode }}"
        delete_options:
          terminate_grace_period: "{{ grace_period }}"
Listing 6-32
The drain.yml File
```

清单 6-33 中的 Ansible Playbook 将指定节点标记为 `unschedulable`，作为 Cordon 状态的一部分。

```
- name: k8s cordon
  hosts: all
  vars:
    mynode: "k8s.ansiblepilot.com"
  tasks:
    - name: cordon node
      kubernetes.core.k8s_drain:
        state: cordon
        name: "{{ mynode }}"
Listing 6-33
The cordon.yml File
```

同样，你可以执行 `uncordon` 操作，将选定的节点标记为 Kubernetes 集群中可调度的状态。相关的 Ansible Playbook 如清单 6-34 所示。

```
- name: k8s uncordon
  hosts: all
  vars:
    mynode: "k8s.ansiblepilot.com"
  tasks:
    - name: uncordon node
      kubernetes.core.k8s_drain:
        state: uncordon
        name: "{{ mynode }}"
Listing 6-34
The uncordon.yml File
```

清单 6-35 中显示的 `localhost` 清单在 Ansible 控制器上执行代码。

```
localhost ansible_connection=local
Listing 6-35
Inventory
```

你可以使用 `ansible-playbook` 命令并指定清单文件和 Playbook 文件名（`drain.yml`、`cordon.yml`、`uncordon.yml`）来执行代码：

```
$ ansible-playbook -i inventory drain.yml
```

使用 `ansible-playbook` 命令成功执行后，输出包括以下内容：

* Play 执行摘要状态： `ok=2 changed=1`
* 任务状态：

```
TASK [drain node]
changed: [localhost]
```

许多 IT 专业人士在升级集群中 Kubernetes 的新版本，或者通过主机名列表并在它们之间循环扩展时，会将这三个 Ansible Playbook 串联起来使用。

### Kubernetes 动态清单

Ansible 动态清单是 Ansible 的一项功能，它允许你从外部来源（例如云提供商、CMDB 和清单管理系统）自动生成和更新清单信息。这使用户能够动态部署基础设施和应用程序，并快速实现自动化。清单存储在一个 YAML 文件中，Ansible 使用它来确定要执行任务的目标主机。Ansible 动态清单可用于多种不同的用例，例如动态扩缩容、资源调配和应用程序部署。它可以用于管理混合数据中心环境，并确保为每个环境分配正确的资源。有关实际示例，请参见第 5 章的“Ansible 动态清单”部分。

### 回滚部署和 DaemonSet

部署可能会因为多种原因失败。你的 B 计划应该是执行回滚，恢复到上一个可正常工作的应用程序或服务版本。你可以执行此操作，从而对 Deployment 和 DaemonSet 触发回滚操作。清单 6-36 中的 Ansible Playbook 在 `ansible-examples` 命名空间中对 `nginx-server` 部署启动回滚。

```
- name: k8s rollback
  hosts: all
  vars:
    myproject: "ansible-examples"
    kind: "Deployment"
    name: "nginx-server"
  tasks:
    - name: rollback
      kubernetes.core.k8s_rollback:
        api_version: apps/v1
        kind: "{{ kind }}"
        name: "{{ name }}"
        namespace: "{{ myproject }}"
Listing 6-36
The rollback.yml File
```

清单 6-37 中显示的 `localhost` 清单在 Ansible 控制器上执行代码。

```
localhost ansible_connection=local
Listing 6-37
Inventory
```

你可以使用 `ansible-playbook` 命令并指定清单文件和 `playbook` 文件名来执行代码：

```
$ ansible-playbook -i inventory rollback.yml
```

使用 `ansible-playbook` 命令成功执行后，输出包括以下内容：

* Play 执行摘要状态： `ok=2 changed=1`
* 任务状态：

```
TASK [rollback]
changed: [localhost]
```

### 为 Deployment、ReplicaSet、Replication Controller 或 Job 设置新规模

你可以使用 `kubernetes.core.k8s_scale` Ansible 模块自动化设置 Deployment、ReplicaSet 或 Replication Controller 的副本数量，或 Job 的 parallelism 属性。请参见第 4 章的“扩展你的应用”部分。



## 安全性

安全性是一个广泛的概念，尤其是在许多组件相互连接的环境中，例如 Kubernetes 集群。Linux 内核拥有多个相互重叠的安全扩展（能力、SELinux、AppArmor 和 `seccomp-bpf`），可以通过配置这些扩展为程序提供最小权限。

Kubernetes 在该领域的参考是云原生安全的四个 C：

-   云（Cloud）
-   集群（Cluster）
-   容器（Container）
-   代码（Code）

首先，托管你集群的*云基础设施*需要得到充分保护，并且只允许受信任的网络访问集群端口。默认情况下，容器引擎可以从任何地方访问。网络防火墙有助于减轻这种行为。这样可以防止潜在的攻击者进行端口扫描，以发现你系统中的开放端口并进行连接。这是云原生中的第一个“C”，它影响整个基础设施的安全性，即使集群位于私有或公共云数据中心也是如此。

接下来是*集群安全*，它涉及潜在攻击者在你集群中执行命令的能力。潜在攻击者可能能够访问公开暴露的运行中的容器引擎（如 Docker 守护进程）以及 Kubernetes Dashboard，而无需正确的身份验证或授权机制。这可以通过使用网络策略和入口安全来防止。

下一个“C”是*容器*。潜在攻击者可以不受限制地运行任何选定的容器，即使是以特权模式运行，无论它来自哪个仓库或使用什么标签。

此外，当攻击者可以不受限制地在你的集群中运行恶意容器时，他们可以安装任何应用程序。几年前，Dirty Cow（CVE-2016-5195）利用 Linux 内核内存子系统写时复制（COW）中的一个漏洞，从容器获取对宿主系统的写访问权限，从而提升了权限。

你可以通过仅允许从安全的内部仓库运行容器、禁止以特权模式运行以及通过沙箱互相隔离来防止这种行为。

防止供应链攻击和最小化微服务漏洞的最佳方法是在*代码*层面采取行动。避免硬编码数据库凭据，从而通过环境变量传递关键信息，或者在未使用 TLS/SSL 的情况下暴露应用程序。这些都是不良的编码实践。

DevSecOps 运动主张尽可能早地在开发的代码设计阶段应用安全措施。

另一个重要的工具是在你创建容器镜像以及推送容器镜像时立即扫描漏洞。你必须在开发过程中尽快应用此方法。

你还可以使用尽可能小的镜像来减少容器镜像的攻击面，移除所有不必要的二进制文件。减少攻击面应该成为你的座右铭。

一个好的安全实践是使用 `scratch` 构建你的镜像。添加一个 `USER` 指令，以非 root 用户在容器内运行。你可以对镜像进行签名，以便只运行受信任的容器。大多数情况下，你使用 `FROM` 指令来派生你的容器。

最安全的方式是将 `scratch` 与多阶段构建相结合。通过这种方式，你可以获得一个只包含你的应用程序的精简镜像。这种方法在清单 6-38 中演示。

```
FROM fedora:latest as build
COPY hello.go /app
WORKDIR /app/
RUN go build -o hello
FROM scratch
COPY –from=build /app/hello /app/
ENTRYPOINT ["/app/hello"]
清单 6-38
Containerfile 文件
```

最终生成的容器只包含可执行文件 `/app/hello`。因此，它超级紧凑且非常安全，因为它没有不必要的二进制文件，也不需要所有未使用的操作系统库。

### AAA

每次你发出请求时，Kubernetes 都会使用身份验证、授权和审计这三个 A 来判断该请求是允许还是拒绝。这就是你的 Kubernetes 集群验证你是谁以及你有权执行哪些操作的方式。策略根据基于角色的访问控制（RBAC）或基于属性的访问控制（ABAC）来定义权限。相关策略定义了 Kubernetes 资源。Kubernetes RBAC 是执行 AAA 任务最常用的方法。策略用于决定是允许还是拒绝某个操作。以下缩写用于 AAA 上下文中：

-   `authn`：身份验证（你是谁？）
-   `authz`：授权（你被授权做什么？）
-   `auth`：审计（你被授权访问哪些区域？）

你可以使用 Kubernetes RBAC 来为你的 Kubernetes 集群中的资源提供授权。

### OpenID 身份提供商

*身份提供商*存储并验证用户的身份，确保其登录凭证在多个平台上的有效性。过去，Kerberos 是首选的身份验证系统，但它有时很复杂，所以如今，特别是对于 API 身份验证，更倾向于使用其他解决方案。

OpenID Connect（OIDC）是构建在 OAuth 2.0 之上的一个身份验证层。它是一种安全机制，允许应用程序联系身份服务，检索特定于用户的数据，并以安全的方式将一些信息返回给应用程序。你可以在许多移动应用和网站中看到 Facebook 和 Google 的登录按钮。它们使用你账户中存储的身份验证信息，这样你就不必在每个服务中都重新输入信息。GitHub、Microsoft 和 Azure ID 是其他流行的身份提供商。

Kubernetes 托管着一个每个集群一个的公共 OpenID Connect（OIDC）端点，该端点包含用于 JSON Web 令牌的签名密钥，允许外部系统（如 Amazon IAM）验证和接受 Kubernetes 签发的 OIDC 令牌。OIDC 联邦访问允许你通过安全令牌服务（STS）承担 RBAC 角色，从而使用 OIDC 提供商进行身份验证并接收用于承担角色的 JSON Web 令牌（JWT）。OpenID Connect 允许通过单点登录（SSO）登录你的 Kubernetes 集群。你可以使用现有的公共 OpenID Connect 身份提供商（例如 Google、GitHub、Microsoft、Amazon 等），也可以运行你自己的身份提供商，例如 `dex`、`Keycloak`、`CloudFoundry UAA` 或 Tremolo Security 的 `OpenUnison`。

### Calico

你可以使用 Calico 在你 Pod 的周围保护网络通信安全。Calico 在你的 Pod 中充当防火墙的角色。它使你能够在 Pod 内使用网络策略并应用零信任安全模型。这意味着默认情况下它将所有流量视为危险流量，你需要手动设置允许列表。安装 Calico 最简单的方法是通过 Tigera Operator。Tigera Operator 为通过 Kubernetes API 暴露的 Calico（定义为自定义资源定义）提供生命周期管理。

## 关键要点

使用 Ansible 技术自动化管理你的 Kubernetes 集群可以实现更快的维护窗口和更少的人为错误。你可以将自动化应用于小型和大型集群以及许多用例。使用 Helm 包管理器管理软件简化了标准软件生命周期维护流程的采用。Ansible 通过自动化集群维护和软件生命周期管理的每一个操作，减少了集群管理的辛劳。如今，创建另一个集群变得容易且成本低廉，特别是对于云提供商（Amazon、Google、Azure 等）。你将在下一章探索 Kubernetes 及其云计算机会。


  
# 7. 适用于 Kubernetes 云提供商的 Ansible  

云提供商是推动业务迈向新高度的绝佳资源。只需几次点击，就能获得更多资源。云计算是供应商提供的一种商业服务，它提供按需计算、存储、数据库和网络共享资源池，作为服务出售，你可以快速大规模部署。近年来，机器学习和人工智能资源也越来越受欢迎。  

全球分析师发现，云提供商服务的采用率逐年增长。Forrester 报告预测³，到 2023 年，全球企业组织中原生云技术的采用率将升至 50%。而 2021 年的采用率为 42%，2020 年为 33%。Gartner 预测⁴，2023 年终端用户在公共云服务上的支出将达到 5918 亿美元。其原因是，维护本地基础设施可能会消耗 IT 部门大量资源。近年来，可承受的总拥有成本（TCO）以及获得完全托管服务的可能性，吸引了众多组织将其应用迁移到云提供商。从应用角度来看，这并无变化，因为底层被视为平台无关，这得益于容器技术。你可以在本地 Kubernetes 集群中、通过云计算或混合基础设施运行 pod，而无需任何更改。`Ansible 动态清单`与云提供商结合使用非常有用，因为环境可能变化很快。随着你控制的机器和系统数量增加，你需要一个强大的工具来满足合规要求。`Ansible 动态清单`与云提供商 API 交互，检索 IT 环境中机器的标识符和 IP 地址。`Ansible 动态清单`广泛用于查询云提供商或 Kubernetes 集群基础设施（参见第 5 章的“Ansible 动态清单”部分）。  

在组织中采用云计算的主要好处之一是，你可以将 Kubernetes 控制平面的管理外包给供应商。采用表 7-1 所示的共享责任模型，这符合最新的国际安全和流程管理标准。通常，你需要为应用或服务设置网络配置。完成初始配置后，你可以在几分钟内启动全球规模的原生云应用。  

**表 7-1** 云计算共享责任模型  

| 责任 | 本地部署 | IaaS | PaaS | SaaS |  
| --- | --- | --- | --- | --- |  
| 应用配置 | 客户 | 客户 | 客户 | 客户 |  
| 身份与访问控制 | 客户 | 客户 | 共享 | 共享 |  
| 应用数据存储 | 客户 | 客户 | 共享 | 供应商 |  
| 应用 | 客户 | 客户 | 客户 | 供应商 |  
| 操作系统 | 客户 | 客户 | 供应商 | 供应商 |  
| 网络流量控制 | 客户 | 共享 | 供应商 | 供应商 |  
| 主机基础设施 | 客户 | 供应商 | 供应商 | 供应商 |  
| 物理安全 | 客户 | 供应商 | 供应商 | 供应商 |  

就像生活中的一切事物一样，你不能采用“一刀切”的方法。当本地资源不足、你的利益相关者分布在全球各地，或者你需要应对临时流量高峰时，云计算是一个可以应用于 IT 基础设施的强大工具。在这种情况下，混合部署更有意义。另一方面，复杂性也随之而来，因为你需要将本地基础设施与基础设施、机器、应用以及基于云的资源互联。这正是 Ansible 自动化工具大显身手的场景！  

## 云架构  

云提供商将其数据中心架构组织为区域和可用区。图 7-1 展示了亚马逊云服务（AWS）的全球基础设施地图，在撰写本书时，该地图分为 31 个地理区域内的 99 个可用区。区域直接影响最终用户的性能和服务。当你的用户仅位于世界某一部分时，将计算和存储部署得尽可能近以降低最终用户延迟更为方便。区域是一组连接到低延迟网络的数据中心。每个区域有多个数据中心。可用区是区域内独立的数据中心。你需要分布在多个可用区之间，以实现高可用性和冗余应用。实施这种应用架构可使服务更可靠，并容忍某些资源或可用区故障。  

![](img/541143_1_En_7_Fig1_HTML.jpg)  

一张世界地图标记了全球 31 个区域的亚马逊云服务位置。区域和可用区有两个不同的图例。  

**图 7-1** 亚马逊云服务（AWS）全球基础设施地图  

可用区是区域内完全独立的数据中心，拥有自己的电力系统、冷却系统和网络设备。每个区域至少有两个可用区。多个可用区可防范数据中心故障。冗余区域服务会自动跨区域复制你的数据和服务。  

请注意，某些功能可能并非在所有区域都可用。当你需要特定功能时，请查阅你的云提供商文档。你需要尽可能低的延迟，以便数据能尽快发送给最终用户。通常，不同区域的服务价格有所差异。  

大多数提供商在同一国家内提供配对区域。例如，`us-west-1` 和 `us-west-2`。这保证了如果你的首选区域因中断而失效，第二个区域将接管工作负载。如果中断影响多个区域，供应商将优先修复每个区域至少一个区域。计划维护始终按区域依次进行。服务复制也常在配对区域中提供。  

云提供商中有三种架构方法：  

* 基础设施即服务（IaaS）  
* 平台即服务（PaaS）  
* 软件即服务（SaaS）  

虚拟机是云提供商内部的构建块。它们有不同名称，但概念相同，有时隐藏在供应商完全托管的服务背后。虚拟机是云提供商提供的首个服务，共享公共硬件的资源。它们通常被称为基础设施即服务（IaaS）。你负责管理除硬件和虚拟机网络之外的一切。如今，所有云提供商都提供包含不同操作系统的虚拟机映像市场。  



## 云服务与基础设施管理

许多组织会计算管理硬件的总拥有成本（TCO），并在方便或高效时规划迁移。云提供商提供了门户和工具，用于启动、监控和管理大量虚拟机甚至混合云。他们还提供了符合公司指南的蓝图，并提供优化环境以实现安全性、高可用性和卓越性能的建议。定价可能很复杂，因为它是按小时计算的，但也足够灵活，可以在有限时间内启动测试机器。虚拟机的维护（操作系统更新、补丁、安全、存储等）可能会影响您的 IT 部门，您可能会决定转向云提供商提供的完全托管服务。这类服务被称为平台即服务（PaaS），因为您将资源管理委托给供应商，只需专注于向用户交付应用程序。这种模式有时也被称为完全托管平台。

容器是现代云计算的重要组成部分。容器的主要优势在于其自包含的依赖关系，这提高了在不同操作系统和硬件平台之间的可移植性，并提升了效率。容器减少了与维护相关的开销。

大多数供应商通过门户、API 和 CLI（通过客户端 SDK）提供 PaaS 服务来启动有限数量的容器。当容器数量增加时，您需要`Kubernetes`。

`Kubernetes`是在云端部署容器的通用平台，因为它被所有现代供应商广泛部署和采用。容器标准化了不同供应商之间的体验，实现了混合云 IT 数据中心，并确保了供应商之间一致的用户体验。当容器数量增加时，您需要一个系统来跟踪动态组件，并确保容器配置正确、文件系统一致且协同工作。正如您在之前章节中学到的，`Kubernetes`负责自动应用程序部署和自动扩展，以满足负载和客户流量需求。它经过了谷歌和许多全球组织的实战测试。

第三种架构设计称为软件即服务（SaaS）。一些供应商也将此类别称为“无服务器”或“函数”。这是最小的计算服务，可以通过标准网址（URL）触发。它执行一次然后停止。它是一种*无服务器*计算服务，因为您无需担心虚拟机的辛劳、维护或管理流程；只需专注于功能。最著名的无服务器服务是`Amazon Lambda`和`Azure Function`。这种架构设计实现了巨大的增长和灵活性，并通过减少无人使用时的资源浪费来节省成本。

在现代 IT 基础设施中，存储密钥是另一项重要任务。最便捷的方式是使用外部服务，例如`AWS Key Management Service`（AWS KMS）、`Google Cloud Key Management Service`（Cloud KMS）、`Azure Key Vault`或`Vault by Hashicorp`。这类服务有助于存储和检索`Kubernetes`密钥。密钥存储在客户拥有的密钥保管库客户管理密钥（CMK）或硬件安全模块（HSM）中。

信封加密技术（或数字信封）允许您将密钥存储在外部服务中，并通过双重加密机制使用它们。使用此方法，只有提供商可以读取信封，也只有客户可以读取消息内容。您需要使用存储在`Key Management Service`中的密钥来加密加密密钥。为了保持高安全级别，密钥轮换也是一个很好的建议。

您可以授予对密钥的临时访问权限；此功能有助于审计账户的使用场景。

## Amazon Web Services (AWS)

根据国际分析师的说法，`Amazon Web Services`可能是目前市场上最大的云提供商。`Amazon Web Services`覆盖 31 个区域，拥有 99 个可用区，并为 245 个国家和地区提供服务。`Amazon Elastic Compute Cloud`（EC2）提供基础设施即服务（IaaS）、多种平台即服务（PaaS）选项，以及通过`Amazon Lambda`服务提供的无服务器选项。

网络由`Virtual Private Clouds`（VPC）管理，您可以将其配置为公共和私有网段，流量通过网关进行调节。有多种存储服务（详见表 7-2）。最著名的是`Elastic Block Storage`（EBS），它提供持久化的块级存储，并具有从一个`EC2`实例附加到另一个实例的灵活性。`Amazon Simple Storage Service`（S3）则是一种对象存储服务，旨在提供 99.999999999%的持久性、99.99%的可用性以及卓越的可扩展性和安全性。

**表 7-2 Amazon Web Services IaaS, PaaS, SaaS 服务**

| IaaS | PaaS | SaaS |
| --- | --- | --- |
| `Amazon Elastic Compute Cloud` (AWS EC2) | `Amazon Elastic Kubernetes Service` (EKS)<br>`Amazon Elastic Container Service` (ECS) | `AWS Fargate` |

您可以试用`Amazon Web Services`一年，其中包括一些最流行产品的资源，例如每月 750 小时的 Linux、`Red Hat Enterprise Linux`（RHEL）或`SUSE Linux Enterprise Server`（SLES）、`t2.micro`或`t3.micro` EC2 实例，以及`RDS`实例（托管关系数据库服务，适用于 MySQL、PostgreSQL、MariaDB 或 SQL Server）。

您可以为`Amazon Web Services`基础设施中的资源生成`Ansible`动态清单。`aws_ec2`清单插件包含在`amazon.aws`集合中。您还可以与`Amazon Web Services`交互，并根据`Amazon EC2`实例元数据自动创建包含内部机器的清单组（参见第 5 章中“Ansible 动态清单”一节）。首先，您需要在`Ansible Controller`中安装`amazon.aws`集合。如果尚未安装，您可以使用所有`Ansible`安装中包含的`ansible-galaxy`命令进行安装：

```
$ ansible-galaxy collection install amazon.aws
```

您可以使用带有`list`选项的相同命令来验证`amazon.aws`集合是否安装成功：

```
$ ansible-galaxy collection list amazon.aws
```

`amazon.aws`集合需要安装`botocore`和`boto3` Python 库：

```
$ pip3 install botocore boto3
```

`aws_ec2`清单插件的最小化参数是`regions`，它指定要在 AWS 中查询的区域。最强大的功能是能够创建动态组。此功能根据`keyed_groups`选项读取主机变量。`keyed_groups`选项还定义了前缀和键格式。该插件的完整清单配置文件如清单 7-1 所示。

```
plugin: amazon.aws.aws_ec2
regions:
- us-east-1
filters:
tag:env: ansible-examples
keyed_groups:
- key: 'architecture'
prefix: arch
- key: instance_type
prefix: instance_type
- key: tags.type
prefix: tag_type
hostnames:
- ip-address
```
**清单 7-1 文件 `inventory.aws_ec2.yml`**

您需要在`Ansible`配置文件中启用`aws_ec2`清单插件，如清单 7-2 所示。

```
[inventory]
enable_plugins = amazon.aws.aws_ec2
```
**清单 7-2 文件 `ansible.cfg`**

重要的是要验证以下环境变量是否已定义，其中包含`AWS_ACCESS_KEY_ID`和`AWS_SECRET_ACCESS_KEY`：

```
export AWS_ACCESS_KEY_ID='AK123'
export AWS_SECRET_ACCESS_KEY='abc123'
```

您可以使用`ansible-inventory`或`ansible-playbook`命令行与`Ansible`动态清单插件进行交互。



```bash
$ ansible-inventory -i inventory.aws_ec2.yml --graph
```

此`ansible-inventory`命令会生成一个图表风格的输出，其中包含云提供商中的所有资源。

*   标签：`ansible-examples`
*   `graph`视图

```
    @all:
    |--@aws_ec2:
    |  |--ip-10-126-56-132.ec2.internal
    |  |--ip-10-125-56-129.ec2.internal
```

你可以使用`ansible-playbook`命令结合`ansible-examples`标签的 Ansible 动态清单来执行代码：

```bash
$ ansible-playbook -i inventory.aws_ec2.yml ping.yml
```

Amazon Elastic Kubernetes Service (Amazon EKS) 提供了许多选项来运行 Kubernetes 集群，具体取决于你希望拥有的控制权以及团队对 Kubernetes 的经验：

*   **AWS 完全托管节点**：如果你只想专注于数据平面并快速启动 Pod、服务等，AWS Fargate 由 Amazon Web Service 完全管理。
*   **托管节点**：如果你需要一些特殊的自定义节点，可以手动在 Amazon Virtual Private Cloud (Amazon VPC) 中添加 Amazon Elastic Compute Cloud (Amazon EC2) 实例。
*   **自管理节点**：为了获得最大程度的自定义，你还可以使用 Amazon VPC 中的 Amazon EC2 实例添加客户管理的节点。

Amazon 提供了一种共享责任模型，为创建基础设施提供了工具和基础设施。选择完全托管的服务（AWS Fargate）时，AWS 直接负责处理 Kubernetes 数据平面的任何故障。在另一种类型的服务中，责任可能仅在底层云基础设施实例发生故障时才有所不同。你可以专注于开发应用程序、数据和支持。

AWS Fargate 由 microVM (Firecracker) 技术驱动，这是一种用于无服务器计算的快速、安全的微型虚拟机。Amazon EKS-optimized Linux AMI 是 Amazon EKS 工作负载的默认 AMI。AWS 构建规范可在 GitHub 上获取，用于创建自定义 Linux AMI。例如，你可以使用 Bottlerocket，这是一种流行的、开源的、轻量级的、基于 Linux 的操作系统，专为运行容器而设计。

AWS Identity and Access Management (Amazon IAM) 管理身份验证、授权和审计（AAA）权限。RBAC 角色允许通过使用 ConfigMap 将 Kubernetes 和 IAM 内的角色进行映射，指定`mapRoles`属性。

你可以将 IAM 角色映射到 Kubernetes RBAC 以进行身份验证。

例如，你可以创建一个当前已配置为将`EksNodeRole` IAM 角色映射到`system:bootstrappers`和`system:nodes`组的`aws-auth` ConfigMap。`EksNodeRole` IAM 角色应用于服务于 Kubernetes 集群的控制平面。其中一个节点的 RBAC 中的用户名类似于`system:node:ip-node1.example.com`。如果某个节点未附加`EksNodeRole` IAM 角色，则它没有正确的 RBAC 权限，无法作为集群节点包含在内。

Amazon EKS 需要一个 Amazon VPC 网络才能运行。Kubernetes 集群节点主机（在自动扩展组中）部署在私有子网中。通过 NAT 网关将流量精细地启用至公有子网，该网关将私有子网与公有子网互连。AWS 云内的公有子网通过互联网网关连接到互联网。某些用例需要在公有子网中配置堡垒主机（在自动扩展组中）。你可以在安全组和/或网络安全组中控制进出节点的入站（入站）和出站（出站）流量。

Amazon 还创建了一个 Amazon EKS API，你可以使用它来与 Kubernetes 集群的控制平面进行交互。表 7-3 显示了 Kubernetes API 与 Amazon EKS API 之间的比较。

**表 7-3：Kubernetes API 与 Amazon EKS API 对比**

| **Kubernetes API** | • `kubectl`命令行工具<br>• Kubernetes 对象：Pods、deployment、namespace<br>• 标签化 |
|--------------------|-------------------------------------------------------------------------------------------|
| **Amazon EKS API** | • `eksctl`命令行工具<br>• 集群管理<br>• 托管节点组<br>• Fargate<br>• 标签化 |



`eksctl` 是亚马逊创建的一个额外命令行工具，用于与 Amazon EKS API 交互。它需要亚马逊命令行工具（`AWS CLI`）、`kubectl` 命令行工具以及 Kubernetes 的 IAM 权限（`eksClusterRole`）。有关 AWS 安全最佳实践的更多详细信息，请查阅 AWS 规范性指导。

以下 `eksctl` 命令在 `eu-west-1` 区域部署一个包含两个节点的小型 Amazon EKS 集群作为控制平面：

```
$ eksctl create cluster --name test-cluster --nodegroup-name test-nodes --node-type t3.small --nodes 2 --nodes-min 1 --nodes-max 5 --managed --version 1.21 --region eu-west-1 -–zones eu-west-1a,eu-west-1b --role-arn arn:aws:iam:1234567890:role/eksClusterRole
```

`eksctl` 命令的每个参数含义如下：

* `name`：Kubernetes 集群的名称，本例中为 `test-cluster`
* `nodegroup-name`：Amazon EKS 节点组名称，本例中为 `test-cluster`
* `node-type`：节点的 EC2 实例大小
* `nodes`：节点数量，本例中为 `2`
* `nodes-min`：Amazon EC2 自动扩缩配置节点组中的最小节点数，本例中为 `1`
* `nodes-max`：Amazon EC2 自动扩缩配置节点组中的最小节点数，本例中为 `5`
* `managed`：创建 Amazon EKS 托管节点组；本例中为一个 AWS 托管节点组
* `version`：Amazon EKS 集群的 Kubernetes 版本，本例中为 `1.21`
* `region`：部署 Amazon EKS 集群和节点组的 AWS 区域，本例中为 `eu-west-1`
* `zones`：（可选）限制部署 Amazon EKS 集群和节点组的 AWS 可用区，本例中为 `eu-west-1a` 和 `eu-west-1b`
* `role-arn`：（可选）使用 `eksClusterRole` 或 `eksNodeRole` 的 Amazon IAM 角色 ARN 标识符

您可以使用 `kubectl` 命令验证集群是否成功创建：

```
$ kubectl get nodes
```

对于每个 Kubernetes 节点，您将获得其发布版本：

```
NAME                                          STATUS   ROLES    AGE  VERSION
ip-172-16-11-31.eu-west-1.compute.internal    Ready       2m   v1.24.1-eks-fb459a0
ip-172-16-53-234.eu-west-1.compute.internal   Ready       2m   v1.24.1-eks-fb459a0
ip-172-16-82-159.eu-west-1.compute.internal   Ready       2m   v1.24.1-eks-fb459a0
```

正如预期，有三个实例：（`ip-172-16-11-31.eu-west-1.compute.internal`、`ip-172-16-53-234.eu-west-1.compute.internal` 和 `ip-172-16-82-159.eu-west-1.compute.internal`）在两分钟后处于 `Ready` 状态，版本为 1.24，确切地说是 Kubernetes `v1.24.1-eks-fb459a0` 版本。

当您在 Amazon 中请求大量资源和节点时，集群可能构建失败，因为当前的 Amazon 可用区没有足够的资源来满足您的请求。您将收到一个 `ROLLBACK_FAILED` 错误消息。您可以从 CloudFormation 控制台的“事件”（Events）选项卡中进行更详细的根本原因调查。

**注意：** Amazon Web Services Cloud9 (AWS Cloud9) 是一个完整的在线 IDE，它让您只需使用喜爱的浏览器和 CloudFormation 堆栈，就能轻松创建 AWS 云资源来编写、执行和调试代码。

另一个有趣的服务是 Amazon Elastic Container Registry (Amazon ECR)，它为 Docker 容器和开放容器倡议（OCI）制品提供了完全托管的注册表。其主要优势包括：99.99% 的服务等级协议、高可用性和可扩展性、静态加密（需要 AWS Key Management Service [KMS] 密钥）、漏洞扫描程序以及 IAM 集成。您可以发布公开或私有可见的镜像，并使用 IAM 存储库策略管理权限。不要将 Amazon Elastic Container Registry (ECR) 与 Amazon Elastic Container Service (ECS) 混淆。Amazon Elastic Container Service 通常比 Amazon Elastic Kubernetes Service (EKS) 更经济实惠。此外，它可以使用三种启动类型模型运行镜像：

* AWS Fargate
* Amazon EC2
* AWS Outposts 上的 Amazon ECS

使用 AWS Fargate 启动类型模型，您只需为容器化应用程序使用的资源付费。vCPU 和内存的数量按大小提供——从最小 0.25 vCPU 和 512 MB 内存到最大 2 GB，再到最大 16 vCPU 和 32 GB 至 120 GB 内存（以 8 GB 为增量）。

使用标准的 UNIX 工具链，您可以创建文件并将其发布到私有 SCM 存储库（`git`），生成 Docker 镜像（`docker build`），并将镜像推送（`docker push`）到容器注册表，本例中为 Amazon ECR。

AWS CodeCommit 是一个与 Git 兼容的托管源代码控制存储库。它支持安全的编码团队协作，并集成了其竞争对手（GitHub、GitLab 等）的所有流行功能。

亚马逊提供了 CodePipeline 服务，通过直观的、工作流式的分步用户界面，经由持续集成来发布软件。通过此服务，您可以创建 CI/CD 管道，这是一组自动化流程和工具，允许组织的开发人员和运维团队协同工作，以构建代码并将其部署到生产环境。

您可以在 AWS CodePipeline 中定义一个管道，将代码存储在 AWS CodeCommit 中，触发镜像构建，从而填充 AWS Elastic Container Registry。例如，AWS 中流行的交付管道使用 AWS CodePipeline、Wave 和 Flux。

AWS CloudWatch 是亚马逊在集群中使用有意义的指标数据的方式。AWS CloudWatch Container Insights 专用于容器数据收集。它收集指标和日志，在集群、节点、Pod、任务和服务级别进行聚合，并在仪表板（CPU、内存、磁盘、网络、容器数据）中可视化指标。可以将 EKS 控制平面配置为将日志发送到 CloudWatch 和数据平面 Fluentd 服务。Fluentbit 比 Fluentd 服务更轻量级，因此大多数情况下更受青睐。请注意，您需要启用 AIM 策略 `CloudWatchAgentServerPolicy` 才能将日志从 EKS 集群推送到 CloudWatch。

每个 API 指标都收集在日志组内的仪表板中。这是获取集群内数据的一种方式。此外，您可以启用 AWS X-Ray 来跟踪从后端到前端的服务，以便调试和分析系统中的任何延迟。传统的调试过程难以排查问题，并且需要组合不同的组件。

AWS X-Ray 分析流量请求，并将其组织成段和子段，以精确定位瓶颈并生成服务图表。然后，它会深入分析您的 API、数据库等的响应代码，以了解具体发生了什么。通常，您需要跟踪利用率、延迟、持续时间、获取原始指标、性能指标和错误指标，并在每次调查和解决过程中将它们结合起来。

查阅 Amazon Well-Architected Framework 可能会很有用，以审查一套架构最佳实践，从而交付卓越的运营以获得更好的投资回报率。这将使您能够保护数据和网络，提供可靠性，并在事件发生后进行恢复。



## Google Cloud Platform (GCP)

最成功的 Google 服务，例如 Google 地图、Google 相册、YouTube 和 Gmail，都运行在容器上。一些统计数据估计其基础设施中拥有 40 亿个容器。

Google Cloud 覆盖 35 个区域，拥有 106 个可用区，可供 200 多个国家和地区的用户使用，如图 7-2 所示。您可以通过 **$300** 的试用额度体验 Google Cloud Platform，这笔费用足以启动一个实验室并试用基本工具。

![](img/541143_1_En_7_Fig2_HTML.jpg)

一张世界地图标出了全球 35 个 Google Cloud Platform 区域。它标示了位于北美、南美、欧洲、亚洲和澳大利亚的 3 个可用区的*当前区域*，以及位于西南亚和非洲的 3 个可用区的*未来区域*。

**图 7-2** Google Cloud Platform (GCP) 全球基础设施地图

如表 7-4 所示，Google 提供名为 Google Compute Engine (GCE) 的基础设施即服务 (IaaS)，允许您作为客户访问强大的虚拟机。GCP Cloud Storage 可以方便地组织整个数据库、原始视频流，甚至是机器学习模型的矩阵。GCP Networking 被整合到一个易于使用的仪表板中。Google Cloud Identity and Access Management (IAM) 通过定义谁对哪些云资源拥有何种访问权限来管理访问控制。

Google Containers Registry (GCR) 是 GCP 中的容器注册表。您可以在 Kubernetes 清单文件中指定 `gcr.io` 作为容器源来与其交互。

**表 7-4** Google Cloud Platform IaaS、PaaS、SaaS 服务

| IaaS | PaaS | SaaS |
| --- | --- | --- |
| Google Compute Engine (GCE) | Google Kubernetes Engine (GKE) | Google Cloud Run |

您可以直接通过 Google Cloud Shell 或通过 Google Cloud Console 与 GCP 交互。当您在仪表板上选择 Console 按钮时，Shell 会出现在 Console 窗口的底部。创建帐户时，第一步是启用您要使用的服务的 API——在本例中是 Google Container API。此 API 启用 GCP 服务。在仪表板中，只需搜索 API & Services，然后搜索相关 API 进行启用。

Google Kubernetes Engine (GKE) 是 Google 托管的 Kubernetes 服务，用于管理您的部署，并使用 Google 基础设施扩展您的容器化应用程序。它集成了最新版本的 Kubernetes 以及针对 Google 基础设施的所有特定补丁。该服务与 Kubernetes API 完全兼容，支持四向自动扩缩、官方发布渠道、多集群支持，并可扩展到 15,000 个节点。使用 Google Kubernetes Engine (GKE) 的主要优势在于它紧跟 Kubernetes 开源项目的最新变化。

Google Kubernetes 集群由运行在 Google Compute Engine 上的虚拟机组成。在撰写本书时，AKS 和 GKE 服务之间存在两个差异。GKE 仅支持少数操作系统，并且区域级集群的服务级别协议 (SLA) 不同。第一个弱点是服务器节点只有两个可用的操作系统：Container-Optimized OS 和 Ubuntu。Container-Optimized OS 是针对运行 Docker 容器而优化的 Google Compute Engine 虚拟机操作系统映像。它由 Google 维护，基于开源 Chromium OS 项目。

请注意服务级别协议 (SLA)。Amazon Elastic Kubernetes Service (EKS) 提供 99.95% 的 SLA，而 GKE 仅为其区域级集群提供 99.95% 的 SLA。GKE 为其可用区级集群提供 99.5% 的 SLA。GKE 具有很大的灵活性，具体取决于您的工作负载和预算要求。最小的选项是单个可用区中的单个控制平面“可用区级集群”，但您可以升级到多可用区和区域级选项。

在 GCP 上运行的好处之一是它与 Cloud Controller Manager 完全集成，用于管理对集群的访问。作为一种托管服务，它将由 Google 管理的数据平面外包出去。然后您可以专注于部署您的应用程序或服务。集群是 GKE 服务的基础。一个集群至少包含一个控制平面和多个节点。该集群使用一些连接的 GCP 服务，例如 VPC 网络、持久磁盘、负载均衡器和云运维。每个节点由控制平面管理并运行您的 Pod（即用户 Pod）。一个完全在 Google Cloud 上的典型工作负载可以使用 Cloud Code 作为 IDE、Code Repository 作为 SCM，以及 Cloud Build 来创建容器镜像，这些镜像在部署到 GKE 之前存储在 Google Container Registry 中。您可以使用 Cloud Console UI、`gcloud` 命令行界面或 Google API 与您的集群进行交互。GKE 的主要优势之一是云监控和云日志记录 Google 服务之间的原生集成。这些服务通过 GKE 的云运维执行，默认已启用，并提供一个专门为 Kubernetes 定制的监控仪表板。您还可以收集应用程序日志以方便故障排除和进一步分析。

运行云原生应用程序的另一个选择是使用 Google Cloud Run 服务。这是 MailChimp、Airbus 和 MediaMarktSaturn 等公司使用的 Google 无服务器服务产品。它在一个完全托管的平台上支持最流行的计算机语言（GO、Python、Java、Node.js、.NET 和 Ruby），用于创建容器化且可扩展的应用程序。

您可以使用 `google.cloud` 集合中包含的 `gcp_compute` Ansible 清单插件来检索 Google Cloud Compute Engine 资源列表。

您可以使用所有 Ansible 安装中附带的 `ansible-galaxy` 命令来安装 `google.cloud` Ansible 集合：

```
$ ansible-galaxy collection install google.cloud
```

以下命令验证 `google.cloud` 集合是否安装成功：

```
$ ansible-galaxy collection list google.cloud
```

`google.cloud` 集合需要在您的 Ansible Controller 上安装 `requests` 和 `google-auth` Python 库：

```
$ pip3 install requests google-auth
```

清单 7-3 中的配置文件以 Ansible 动态清单格式返回资源列表。

```
[inventory]
enable_plugins = google.cloud.gcp_compute
```

**清单 7-3** `ansible.cfg` 文件

同时，清单 7-4 的 `inventory.gcp.yml` 列出了 `ansible-examples` 项目中的资源。

```
plugin: gcp_compute
projects:
- ansible-examples
auth_kind: serviceaccount
service_account_file: /home/ansible/credentials.json
```

**清单 7-4** `inventory.gcp.yml` 文件

`credentials.json` 文件是服务帐户凭据文件，其中包含通过 Google Cloud Console 下载的访问令牌。

与其他竞争对手一样，Google 拥有大量服务来简化您在云计算中的工作负载。



### Microsoft Azure 云服务

Microsoft Azure 提供与 Amazon Web Services 和 Google Cloud Platform 类似的构建模块，外加一些可能对 IT 专业人员有用的特定服务。Azure 覆盖超过 60 个区域，拥有超过 90 个可用区，可供超过 200 个国家和地区的用户使用。Azure 第一年提供一些免费服务，并且有超过 55 项服务永久免费。在撰写本书时，其免费试用版包含 750 小时的 `B1s` 可爆发虚拟机、一个标准层级注册表中的 100 GB 存储，以及 Azure 容器注册表中的 10 个 Webhook。

`Azure Compute` 是其基础设施即服务 (IaaS)。平台即服务 (PaaS) 和无服务器计算则有多种选择，可通过 `Azure Functions` 服务实现。详见表 7-5。

**表 7-5** Google Cloud Platform IaaS、PaaS、SaaS 服务

| IaaS | PaaS | SaaS |
| --- | --- | --- |
| `Azure Compute` | `Azure Kubernetes Service (AKS)` | `Azure Containers` |

`Azure Compute` 使用强大的 Microsoft Hyper-V 虚拟机监控程序技术来部署 Windows 和 Linux 虚拟机。`Azure Hybrid Benefit` 是一种许可模式，允许你在 Azure 虚拟机上使用带有软件保障的 Windows Server 和 SQL Server 许可证，以及 Red Hat 和 SUSE Linux 订阅。`Azure Spot Virtual Machines` 是一个选项，可使用大幅折扣的未用计算容量来运行你的工作负载。Azure 使用 `Azure Virtual Network (VNet)` 将虚拟机连接到公共和私有网段。还可以动态配置路由和访问控制列表，以增强安全控制。当你踏上云端之旅时，可能会发现 `Azure Migrate` 很有用。它有助于迁移 Linux 和 Windows，包括虚拟桌面基础设施资源。它为你的混合基础设施提供了全面的安全性和合规性概览。自 2022 年起，`Azure Compute Virtual Machines` 还支持最新的 Ampere Altra ARM 架构处理器（一种为云原生工作负载构建的完整多核服务器处理器片上系统解决方案）。

第一个特定的 Azure 服务是资源组。资源组对于 Azure 上的每个架构都至关重要。它们是逻辑容器，你可以将应用程序或项目所需的所有资源放入其中，并对它们进行分组管理。每个资源只存在于一个资源组中，可以移动到另一个资源组，并且可以来自不同区域。你可以对所有资源组应用通用的访问控制策略。

`Azure Resource Manager (ARM)` 是 Azure 上用于创建、更新和删除资源的部署管理器。你可以使用 `Azure Resource Manager API` 通过门户、PowerShell、`Azure CLI`、REST API 和客户端 SDK 进行交互。最佳实践是通过 `Azure Resource Manager` 将资源作为一个组进行部署、监控和管理，而不是手动逐个启动。主要优势如下：

- **一致性**：每次部署都会触发相同的工作流。
- **依赖性**：确保所有必要的资源在正确的时间就位。
- **访问控制**：应用通用策略。
- **标记**：轻松识别和应用标签。
- **计费**：简化审计和理解。

Azure 云服务提供商中的虚拟机被称为 `Azure compute`，并在整个平台中广泛使用。

Azure 将一组相同的、负载均衡的虚拟机称为`规模集`。基线是由规模集部署的单个镜像。如果规模集中的一台虚拟机停止运行或发生故障，其他虚拟机将继续工作并接管负载。规模集可以自动匹配工作负载，并根据需求添加或删除虚拟机。该服务是免费的，但你需为虚拟机付费。它可以管理数千个资源。`Azure Service Bus` 是一个消息总线接口，可用作 Event Driven Ansible 的事件源（参见第 8 章）。

与之前的云服务提供商一样，你可以使用 Ansible Inventory 插件检索资源列表。首先，你需要在 Ansible Controller 中安装 `azure.azcollection` Ansible 集合。可以使用所有 Ansible 安装中都包含的 `ansible-galaxy` 命令进行安装：

```
$ ansible-galaxy collection install azure.azcollection
```

你可以使用相同的命令并带上 `list` 选项来获取已安装 Ansible 集合的完整列表：

```
$ ansible-galaxy collection list azure.azcollection
```

`azure.azcollection` 集合需要 `requirements-azure.txt` 文件中列出的 Python 插件，你可以从项目的 GitHub 仓库中获取该文件并安装：

```
$ pip3 install -r requirements-azure.txt
```

`azure.azcollection` 集合的 `azure_rm` Ansible 清单插件会检索 `ansible-examples` Azure 资源管理器中的资源，如清单 7-5 所示。

```
plugin: azure_rm
include_vm_resource_groups:
- ansible-examples
auth_source: auto
清单 7-5
inventory.azure.yml 文件
```

你需要在 Ansible 项目中通过 `ansible.cfg` Ansible 配置文件启用动态清单，如清单 7-6 所示。

```
[inventory]
enable_plugins = azure.azcollection.azure_rm inventory
清单 7-6
ansible.cfg 文件
```

与其他 Ansible 动态清单插件一样，你可以使用 `ansible-inventory` 或 `ansible-playbook` 命令行与其交互：

```
$ ansible-inventory -i inventory.azure.yml --list
```

`ansible-inventory` 命令的输出是一个 JSON 文件，包含该云服务提供商的所有资源：

- 命名空间：`ansible-examples`
- `list` 视图

你可以使用 `ansible-playbook` 命令并结合 `ansible-examples` 资源组的 Ansible 动态清单来执行代码：

```
$ ansible-playbook -i inventory.azure.yml ping.yml
```

在 PaaS 产品方面，部署容器最简单的方式是通过用于容器的 Web 应用。Web 应用是 Azure 的一个托管平台。它可以托管你现有的容器镜像。该容器支持用主流计算机编程语言（Python、Node.js、.NET、Java、PHP 和 Ruby）编写的 Web 应用程序。此外，还有可用于托管和简化数据后端服务的 API 应用。

`Azure Container Instances (ACI)` 是 Azure 用于在容器中管理和部署应用程序的主要服务。该服务负责管理你在容器上的工作负载，而无需处理虚拟机的复杂性。例如，对于批量工作负载，你可以按需启动容器，处理数据，然后关闭容器化应用程序。使用此工作流，你可以降低成本和资源消耗。ACI 支持 Azure 门户、CLI 和 PowerShell。

当工作负载变大时，你可以使用 `Azure Kubernetes Service (AKS)` 进行编排。该服务设置快速，因为它已包含标准的 Azure 服务、身份和访问管理、弹性预置、与 Microsoft 编码工具的集成，以及通过 Azure Stack 实现的全球覆盖。

`Azure Container Registry (ACR)` 是谷歌管理的容器注册表，用于管理容器镜像文件和相关工件。



使用 `Azure Kubernetes Service (AKS)` 的主要优势在于其与其他 Azure 服务（例如 `Azure Active Directory (Azure AD)`）的丰富集成。

`Azure Kubernetes Service (AKS)` 是一项由 Azure 托管的 Kubernetes 服务，具有强化的安全性和快速的交付能力。由 Microsoft 负责管理控制平面，因此你可以专注于部署应用程序。`AKS` 还支持启用了 `NVIDIA GPU` 的节点池。

你可以使用 `Azure CLI`、`Azure PowerShell`、`Azure Portal` 以及模板驱动部署（`Terraform`、`Azure Resource Manager` 模板和 `Bicep`）与 `AKS` 集群进行交互。

## 其他供应商

由于众多供应商都将 Kubernetes 作为其云服务产品的一部分，因此需要一种方法来比较它们之间的主要功能。由 `CNCF` 发起的 `Certified Kubernetes Conformance Program`（认证 Kubernetes 一致性项目）实现了多个 Kubernetes 集群的互操作性。目前，已有 90 个经过认证的 Kubernetes 产品通过了 `Certified Kubernetes Software Conformance by CNCF (Sonobuoy)`（CNCF 认证的 Kubernetes 软件一致性测试）。软件一致性认证确保每个供应商的 Kubernetes 版本至少支持开源版本的社区 API。

`Certified Kubernetes Conformance Program` 的优势如下：

*   **一致性**：适用于任何 Kubernetes 安装环境
*   **及时更新**：每年至少更新至最新版本一次
*   **可确认性**：所有最终用户都可以运行认证一致性应用程序（`Sonobuoy`）

根据 `IDC`、`Forrester` 和 `Gartner` 等国际分析机构的报告，当前云计算市场中的 Kubernetes 产品主要分布在 `Akamai`、`Alibaba`、`Amazon Web Services`、`DigitalOcean`、`Google`、`Huawei`、`IBM`、`Microsoft`、`Oracle`、`OVHcloud`、`Tencent`、`Vultr`、`Zadara` 和 `Linode` 等公司。

*   `Rancher`（于 2020 年 7 月被 `SUSE` 收购）是一个企业级且用户友好的 Kubernetes 管理平台，拥有超过 37,000 名活跃用户。`SUSE` 是 `SUSE Enterprise Linux` 操作系统的母公司。
*   `Alibaba Cloud Container Service for Kubernetes (ACK)` 是最早获得认证的平台之一，集成了虚拟化、安全、存储和网络功能。
*   `DigitalOcean Kubernetes (DOKS)` 来自 `DigitalOcean Cloud`，是一个托管控制平面，类似于 `Amazon Elastic Kubernetes Service (EKS)` 等 PaaS 服务。它包括 `DigitalOcean CSI` 插件和 `Container Storage Interface (CSI) Driver for DigitalOcean Block Storage`。
*   `IBM Cloud Kubernetes` 自 2017 年 5 月起（前身为 `IBM Cloud Container Service`）成为首批完全托管的云上 Kubernetes 服务之一。它运行在 `IBM Cloud` 之上。
*   `Linode Kubernetes Engine (LKE)` 是一项以其简单的定价模式和在 `Linode` 基础设施上的易用性而闻名的服务。
*   `Oracle Container Engine for Kubernetes (OKE)` 在 `Oracle Cloud Infrastructure (OCI)` 中提供相同的服务。

面对如此众多的产品，做出正确的决定可能很困难。在这种情况下，竞争对最终用户来说是好事，因为企业之间相互竞争，以提供更好的服务、更优的价格、更高的 SLA 和更好的基础设施。在做出决定之前，请考虑其他替代方案。`Certified Kubernetes Conformance Program` 保证你始终可以在不同供应商之间迁移应用程序，从而避免了供应商锁定机制。

## 关键要点

`Ansible`、`Kubernetes` 和云提供商是强大工具、技术和经济高效方式的惊人组合，用于在全球范围内部署应用程序或服务。世界各地的组织都在考虑混合云，并学习如何更快地部署容器镜像并按需扩展。你已经了解了如何使用 `Ansible` 和正确的工具在云环境中轻松维护远程数据中心。你已经知道如何管理你的本地实验室或本地数据中心。当规模过大时，`Ansible Dynamic Inventory` 是用于同质化、扩展和维护你的机器群的关键工具。在下一章中，你将了解 `Ansible for Enterprise`。

脚注 1 2 3

# 8. Ansible for Enterprise

`Ansible` 的主要优势之一在于它能够标准化不同技术和编程风格（`Perl`、`bash`、`Puppet`、`Chef` 等）间的基础设施自动化。它是现代运维工程师的 `Swiss Army Knife`（瑞士军刀）工具，可轻松用于 `Infrastructure as Code (IaC)`、`Configuration as a Code (CaC)`、`Policy as a Code`、`Code pipelines`、编排（`K8s`）和事件驱动自动化中。

`Ansible` 几乎可以在任何地方运行。它使组织能够加速流程，提高效率和生产力。这是平台工程工具的兴起：用户驱动、自助式的基础设施和部署，扩展了持续集成和交付的原则，进一步提升了基础设施和运维（I&O）的敏捷性，使其更快、更高效、更安全，并符合国际标准。

当你作为企业组织的一部分时，使用 `Ansible` 的方式会略有不同。许多组织使用 `Ansible` 是因为需要管理的资源数量太大，无法手动处理。你还可以使用一些工具，使团队内部的协作更有效、更动态。如今，你可以在全球范围内管理资源和关系。此外，组织也拥抱内部流程的变革以快速决策。`Ansible` 自动化的主要优势之一是它产生的代码可以存储在通用的源代码控制仓库中，并可以在团队之间共享。`Red Hat Ansible Automation Platform` 正是围绕着创建团队可以日常使用的 Web 服务 API 和 Web 用户界面这一理念发展起来的。一些同事利用这个简单的 Web 界面来触发自动化，而所有操作都可以通过 `RESTful API` 来执行。



## Ansible 自动化平台

Ansible 自动化平台（AAP）是 Red Hat（红帽公司）推出的商业产品，该公司主导着 Ansible 项目。订阅 Ansible 自动化平台后，您将获得最新的软件以及来自 Red Hat 的官方支持、文档和额外资源。AAP 是一个基于 Ansible 的 IT 自动化产品平台，包括 Ansible Controller（原 Ansible Tower）、Ansible Core（原 Ansible Engine）、Automation Hub 以及其他企业级功能，具体如下：

- Ansible 认证内容集合
- 单点登录
- 基于角色的访问控制
- 多云支持
- Red Hat 支持与订阅服务

该平台使组织能够自动化 IT 运维、部署和扩展应用程序，并在本地、云和混合等多种环境中管理基础设施即代码（IaC）。

Ansible 自动化平台包含 Ansible Automation Controller（原 Ansible Tower）。这个基于 Web 的管理控制台提供了图形用户界面、基于角色的访问控制等功能，更易于在整个组织中管理和扩展 Ansible 自动化。

它包含一个 RESTful API 以及用于交互的企业级 Ansible 集合。同时，平台还包括 Ansible Core（原 Ansible Engine），这是平台的核心。Ansible 语言的发布提供了自动化配置、配置管理、应用程序部署以及满足其他众多 IT 需求的能力，订阅服务中还提供企业级支持。该平台包含更多与 Ansible Automation Controller 交互的产品，其中最重要的是 Ansible Automation Hub。正如 Ansible Galaxy 注册中心用于下载社区内容一样，企业界依赖 Ansible Automation Hub 来提供他们从中下载的 Ansible 资源和内容。Ansible Automation Hub 管理来自 Red Hat 产品团队、ISV 合作伙伴、社区以及私有贡献者的资源。

Ansible Automation Hub 中的合作伙伴名单日益增多，目前包括：Amazon、Arista、Aruba Networks、Check Point、Cisco、Citrix、CyberArk、Dell EMC、Dynatrace、F5 Networks、Fortinet、HPE、IBM、Juniper Networks、Kubernetes、Microsoft、NetApp、NVIDIA、1Password、SAP、ServiceNow、Splunk、TrendMicro 和 VMWare。

Ansible 自动化平台为 IT 组织提供了集中管理、可见性和可扩展性，并改进了团队和部门之间的协作。

Ansible 自动化平台的软件发布周期为每年两次，通常在 5 月和 11 月。2.x+版本完全采用了容器软件设计范式，并全面支持 Kubernetes 作为执行环境和操作系统。

在编写本书时，最新的发布版本是 2.3。其主要特点如下：

- 自动化执行环境
- 自动化网格
- 自动化服务目录

目前，Red Hat Ansible 自动化平台支持在 Red Hat Enterprise Linux 8 和 9 版本以及 Red Hat OpenShift 上运行。Ansible Automation Platform Operator 提供了在 OpenShift 环境中以云原生方式轻松安装部署 Ansible 自动化平台实例的能力。该 Operator 会在您的 OpenShift 集群中部署和管理自动化控制器和私有自动化中心实例。在编写本书时，用于安装 Ansible 自动化平台 2.3 的 Ansible Automation Platform Operator 可在 OpenShift Container Platform 4.9+上使用。它通过 Kubernetes 原生 Operator 部署 Ansible 自动化平台实例。这两种实例类型分别是 Ansible Controller 和 Private Automation Hub。

安装 Ansible Automation Platform Operator 最简单的方法是通过 Web 控制台中的 OperatorHub。只需搜索由 Red Hat 提供的 Ansible Automation Platform。最新版本是 2.3.0+0.1674778407，如图 8-1 所示。该 Operator 会处理所有必要的依赖项，例如 PostgreSQL 13。

![](img/541143_1_En_8_Fig1_HTML.png)

一张 Red Hat OpenShift 页面的截图。左侧面板包含多个选项。在 Operators 下方选择了 OperatorHub 选项。右侧面板列出了几个 Operator 和一个有效订阅的复选框。由 RedHat 提供的 Ansible Automation Platform 被高亮显示。

图 8-1 Ansible Automation Platform Operator

您可以指定一些安装参数，如图 8-2 所示。

![](img/541143_1_En_8_Fig2_HTML.png)

一张 Red Hat OpenShift 页面的截图。左侧面板包含多个选项。在 Operators 下方选择了 OperatorHub 选项。列出的一些必填字段包括安装模式、已安装命名空间和更新批准。底部有安装和取消按钮。

图 8-2 AAP Operator 安装参数

以下是 Ansible Automation Platform Operator 参数的完整列表：

- 更新通道：要安装的确切版本
- 安装模式：在集群范围内安装 Operator，或仅在特定命名空间中安装
- 已安装命名空间：自定义默认的“aap”命名空间
- 更新批准：手动或自动

一旦成功安装，您会收到如图 8-3 所示的确认信息。

![](img/541143_1_En_8_Fig3_HTML.png)

一张 Red Hat OpenShift 页面的截图。左侧面板包含多个选项。在 Operators 下方选择了 OperatorHub 选项。右侧有两个部分，分别包含一个带有勾选标记的 Ansible Automation Platform，以及文本“已安装的 Operator，准备就绪”。

图 8-3 AAP Operator 已安装

您可以在图 8-4 中看到 Operator 仪表板，它使您能够：

![](img/541143_1_En_8_Fig4_HTML.png)

一张 Red Hat OpenShift 页面的截图。左侧是带有菜单的侧面板，顶部是菜单栏。右侧是 Operator 详情。在选中的“详情”选项卡下，提到了 6 个不同的 API，每个 API 都有创建实例的选项。

图 8-4 AAP Operator 仪表板

- 自动化控制器（AC）：部署一个新的`AutomationController`实例。
- 自动化控制器备份（ACB）：备份控制器的部署，包括作业、清单和凭据。
- 自动化控制器恢复（ACR）：从`AutomationControllerBackup`恢复先前的控制器部署。您提供的部署名称将作为新创建的`AutomationController` CR 的名称。
- 自动化控制器作业模板（JT）：在控制器中定义一个新的作业模板。
- 自动化控制器作业（AJ）：通过控制器启动一个新作业。
- 自动化中心（AH）：部署一个新的自动化中心实例。
- 自动化中心备份（AHB）：备份中心的部署，包括所有托管的 Ansible 内容、密钥和数据库。默认情况下，将使用集群上的默认`StorageClass`创建一个持久卷声明来存储备份。
- 自动化中心恢复（AHR）：将先前的中心部署恢复到命名空间中。

![](img/541143_1_En_8_Fig5_HTML.png)

一张 Red Hat OpenShift 页面的截图。左侧是带有菜单的侧面板，顶部是菜单栏。右侧是 Operator 详情。在“所有实例”选项卡下，是一个包含 2 个已创建实例的列表。

图 8-5 AAP Operator 运行中的实例



# 排版后的文档

当所有实例完全运行后，您可以访问 Ansible Automation Platform 仪表板（参见图 8-6），您的自动化之旅就此开始。在交互式 Web 仪表板内部，您可以应用 RBAC 访问标准创建用户，从最常见的 SCM 获取 Ansible 项目，并使用作业模板运行自动化。每次执行 Ansible Playbook 都称为一次 *作业执行*。一次作业执行可以包含凭证和保管库，并且可以针对清单或主机执行。最大的优势之一是仪表板集中了您的体验。您可以在 IT 部门团队之间存储凭证、Ansible 保管库、密钥和安全令牌，使用 RBAC 自定义访问权限，并将 AAP 与最通用的企业级身份验证系统集成。

![](img/541143_1_En_8_Fig6_HTML.png)

Red Hat Ansible Automation Platform 的屏幕截图。背景中的侧面板在左侧包含菜单，从视图中选择了仪表板。前景是其启动弹出窗口。

**图 8-6** AAP 控制器作业仪表板

Ansible Controller 通过容器组和实例组执行自动化。Ansible Controller 允许您直接在实例成员、虚拟环境、Kubernetes 命名空间或 OpenShift 集群的项目中执行作业。

在实现基础设施即代码（IaC）时，创建 IaC Ansible 流水线会非常方便。这是一个使用 Ansible 的、以 Git 为中心的持续部署流水线。DevOps 团队创建 Ansible 资源并将其存储在 Git 仓库中。这些提交被 CI/CD 工具（通常是 Jenkins）拾取，或触发 Ansible Controller WebHook 以启动关联的作业（playbook）或工作流。

本书中的所有代码都可以在 Ansible Automation Platform 中使用，以便在您的 IT 部门团队之间轻松交互。

## Event-Driven Ansible

现代企业使用许多不同的 IT 系统和服务，这导致管理集成和模式 API 接口的复杂性增加。这通常会导致“意大利面条式基础设施”。访问一个集中式事件流服务，该服务作为具有事件驱动架构的消息总线，可以实现不同系统和服务之间更轻松的集成。结果是一个更灵活的系统，能够适应业务环境的变化。

自动化领域一个激动人心的发展是 Event-Driven Ansible（EDA）。它具有高度可扩展性和灵活的自动化能力。在本书撰写时，EDA 于 2022 年 10 月作为 Red Hat 的技术预览版发布。Event-Driven Ansible 包含一个使用 Drools 构建的决策框架。简而言之，它实现了响应系统事件并触发自动化的能力。通过这种方式，您可以应用 Event-Driven Ansible 和 Ansible Rulebook 更智能地工作。

想象一下应用“如果-这-那么-那”逻辑或最小化系统中断的平均解决时间（MTTR）的能力。这是智能自动化的最新演进，理解如何执行自动化脚本以减轻并快速修复 IT 基础设施中的任何事件。关键组件是 Event-Driven Ansible Server，它作为服务在系统中运行并监听事件。Ansible Rulebook（参见图 8-7），类似于 Ansible Playbook，向 EDA Server 解释 playbook 执行什么，并指定相关参数。

![](img/541143_1_En_8_Fig7_HTML.png)

一个流程图展示了规则书中参数的工作流。它按顺序流动：源、事件、规则、条件和动作。

**图 8-7** EDA 规则书的工作流

Event-Driven Ansible 自动化的构建块如下：

*   **事件**：来自源的任何更改
*   **规则**：对每个事件进行评估
*   **条件**：触发动作的事件表达式
*   **动作**：要执行的内容（playbook、模块、任务）

在规则书中，您可以定义事件的源：钩子、警报管理器、URL 和要监听的文件。对于每个源，您可以根据编写的规则定义并执行某些操作。每条规则定义了触发动作的条件。每条规则都有一些条件。条件逻辑上评估某些事件状态，并定义何时触发动作。例如，它可能来自警报管理器的事件，或当获得特定的 HTTP 状态码、新创建的文件或来自 webhook 的消息时。当满足条件时，可以触发一个或多个动作。最常见的动作是`run_playbook`。每个事件源决定了规则书中事件的类型。一个非常有趣的事件源是作为“消息总线”或 webhook 的 Apache Kafka。

在本书撰写时，以下源插件可用：

*   `alertmanager`：从 alertmanager 接收 webhook 事件
*   `Azure_Service_Bus`：接收 Azure Service Bus 事件
*   `kafka`：接收 Apache Kafka 主题消息
*   `url_check`：轮询 URL 并根据其状态发送事件
*   `watchdog`：当文件状态更改时发送事件
*   `webhook`：从 webhook 接收事件
*   `file`：从 YAML 文件加载事实，并在文件更改时重新加载
*   `tick`：生成具有递增索引的事件
*   `range`：生成具有递增范围的事件

安装 Ansible Event-Driven 需要两个组件：

*   Ansible `ansible.eda` 集合
*   Python `ansible-rulebook` 命令行工具

您可以使用`ansible-galaxy`命令或使用`requirements.yml`文件手动安装这些组件：

```bash
    $ ansible-galaxy collection install ansible.eda
    $ pip3 install ansible-rulebook
```

该工具需要 Java 11+ 运行时环境（Oracle、OpenJDK、GraalVM 等）以及正确设置的`JAVA_HOME`环境变量。您可以使用`ansible-rulebook`命令的`--version`参数验证成功安装，以检查软件的当前版本：

```bash
$ ansible-rulebook --version
```

清单 8-1 中的规则书在端口`8000`上暴露了一个 webhook，用于监听消息。每次您收到一条非空消息（一个条件）时，它会触发执行`playbook.yml` playbook，如清单 8-2 所示。

```
localhost ansible_connection=local
清单 8-3
清单文件
```

```yaml
- name: eda demo
  hosts: localhost
  tasks:
  - name: print a message
    ansible.builtin.debug:
      msg: "Event Driven Ansible"
清单 8-2
playbook.yml 文件
```

```yaml
- name: Listen for webhook events
  hosts: all
  sources:
  - ansible.eda.webhook:
      host: 0.0.0.0
      port: 8000
  rules:
  - name: webhook
    condition: event.payload.message != ""
    action:
      run_playbook:
        name: playbook.yml
清单 8-1
eda.yml 文件
```

您可以使用以下命令执行您的规则书：

```bash
$ ansible-rulebook --rulebook eda.yml -i inventory --verbose
```

当您需要更多调试信息时，可以添加可选参数`--verbose`。

您还可以使用 Ansible 规则书创建容器镜像，并将其部署在 Pod 中，以在 Kubernetes 上实现可扩展的 Event-Driven Ansible。

最新版本的 Ansible Automation Platform 2.3 将 Event-Driven Ansible 集成为开发者预览版。



## IT 趋势

越来越多的应用程序正从单体设备迁移到微服务软件设计模式。这是容器使用量增加以及 Kubernetes 容器编排工具被采纳的原因之一。编排器能帮助您部署高可用性应用程序，实现零停机。当流量需要更多资源时，它们会自动进行伸缩，从而使应用程序更加灵活。延迟正成为评估应用程序质量的关键指标。Kubernetes 还具备自愈基础设施的能力，当底层服务器、存储或网络发生故障等事件时，仍能运行您的应用程序。在灾难恢复或数据保护计划中，恢复点目标（RPO）和恢复时间目标（RTO）可实现最低的指标。

IT 基础设施正成为组织的核心。国际分析机构预测，威胁的复杂性和类型将逐年增加。容器和 Kubernetes 安全市场正在扩张。我们经常在新闻中听到勒索软件或供应链攻击。这方面最具影响力的事件是 2022 年 6 月发生的 SolarWinds 黑客攻击。黑客于 2019 年 9 月攻破了洋葱网络，恶意代码被注入 Orion 长达七个月。检测与响应网络安全专家及解决方案提供商 FireEye 是首家公开报告此次攻击的公司，并将 SolarWinds 黑客攻击称为“UNC2452”。该攻击是通过“Sunburst”后门进行的，该后门连接到一个外部命令与控制服务器。Orion 软件被武器化，从而获得了对多个全球 IT 基础设施的访问权限。

据报道，该恶意软件影响了 18,000 名 SolarWinds 客户，并对许多上市和私营公司造成了影响。诸如 FireEye、微软、英特尔、思科和德勤等知名组织，以及美国国土安全部、国务院、商务部和财政部等政府部门都受到了此次攻击的影响。这还严重损害了 SolarWinds 的声誉，可能需要数年时间才能恢复。

这一事件引发了公众舆论和共识，即企业需要更加关注隐私问题。法律要求公司报告数据泄露事件，并且在未来几年，我们将看到数据泄露索赔数量的增加。从 2018 年开始，随着欧洲通用数据保护条例（GDPR）的实施，许多数据保护框架被创建出来，以保护数据资产。例如，有欧盟-美国隐私盾协议、加利福尼亚州消费者隐私法案（CCPA）、巴西通用个人数据保护法（LGPD）以及南非个人信息保护法案（PoPIA）。

## Ansible 可信代码

为最小化供应链攻击的风险，在组织内仅使用可信代码至关重要。2022 年 11 月，红帽发布了以下内容：

* Ansible 可信 Ansible 集合
* 签名 Ansible 项目

Ansible 可信 Ansible 集合是 Ansible 自动化平台（Automation Hub）中的一个功能，它允许仅下载通过 GPG 密钥进行数字签名认证的内容。GNU 隐私保护（GPG）是一种流行的程序，用于通过已存储文件的数字签名来认证内容。

与 Ansible 认证内容进行数字签名的方式相同，您可以将相同技术用于内部内容。`ansible-sign` 命令行工具正是为项目签名和验证而设计的。您可以通过流行的操作系统包管理器或 Python 的 `pip` 安装程序来安装此工具。

通常，我们会将项目存储在 SCM 仓库（通常是 Git）中。用于签名的文件列表在 `MANIFEST.in` 文件中指定，我们可以在其中指定要包含或排除哪些文件。这是当今许多开源项目中使用的著名格式。您可以 `include`（包含）或 `exclude`（排除）单个文件，或者使用 `recursive-include`（递归包含）或 `recursive-exclude`（递归排除）目录，或者使用 `global-include`（全局包含）和 `global-exclude`（全局排除）仅匹配某些条件。

清单 [8-4] 是此项目的一个 `MANIFEST.in` 文件示例，它排除了 `.git` 目录，包含了 `inventory` 文件，并包含了 `playbooks` 目录下所有扩展名为 `yml` 的文件。

```
recursive-exclude .git *
include inventory
recursive-include playbooks *.yml
```

对此项目进行签名的完整命令如下：

```
$ ansible-sign project gpg-sign PROJECT_ROOT
```

同样，您可以使用此命令来验证项目：

```
$ ansible-sign project gpg-verify PROJECT_ROOT
```

一个已签名的项目会多出一个包含两个文件的 `.ansible-sign` 目录。第一个是 `sha256sum.txt` 文件，其中包含每个文件的 SHA256 哈希值。这已经是行业标准。第二个文件是 `sha256sum.txt.sig`，其中包含前一个文件的 GPG 签名。通过内容签名和验证，当签名验证有效时，您将获得成功。存在两个文件，校验和有效且签名有效。

以下是出现错误时可能的情况：

* 当文件被篡改或无效时，校验和无效
* 当签名被篡改或无效时，签名无效
* 当签名错误、过期或无法访问时，存在签名不匹配

该功能的好处超过了额外增加的工作量。我对结果感到满意。现在您知道了如何为您的项目使用 `ansible-sign` 工具。仔细审视该工具的设计，它已经支持在未来扩展更多选项和更多哈希技术。Sigstore 是一个用于签名、验证和保护软件的新标准，未来可能会被采用。

Ansible 企业客户可以每天使用签名 Ansible 项目功能，作为 Ansible 自动化平台 2.3（2022 年 11 月）或开源 AWX 21.7.0 及 AWX Operator v0.30.0（2022 年 10 月）的一部分。签名 Ansible 项目功能已在 AWX 和 Ansible 自动化控制器中实现。您可以启用使用 GPG 公钥类型创建凭据并在项目中选择该凭据的功能。内容验证将在未来的项目同步时自动进行。每次项目同步时，都会评估签名，如果不匹配，执行将被禁止。在底层，它使用 `ansible-sign` 工具来验证项目。


  
## 接下来是什么？

Ansible 和 Kubernetes 是两款受益于全球活跃社区的开源产品。从某种程度来说，整体视角比各个部分更具力量。Kubernetes 拥有超过 18,000 名 GitHub 贡献者，而 Ansible 有 5,100 名贡献者。

在这个快节奏的 IT 世界中，新趋势每天都在涌现。基于人工智能的自动化已经在崛起，预计未来几年自动化机器将接管越来越多的职业领域。有时机器能比人类更好、更快、更经济地完成任务；而有时机器也会造成重大错误。将人工智能应用于基础设施，可以极大地提升项目基础设施与运维（I&O）的效率。

自 2022 年 11 月 30 日 OpenAI 发布 ChatGPT 以来，该工具在互联网上受到了极大的热捧。全球各地的人们在各种场景下对其进行了测试。基于海量数据的 GPT-3（生成式预训练 Transformer）大语言模型的应用令人印象深刻。将这类技术应用于日常工作中可能会很有趣。在撰写本书时，你可以通过聊天框界面与该工具进行交互。该工具能生成一些 Ansible 代码，但你在运行这些代码前需要重新审视它们。

在 `AnsibleFest` 2022 上宣布的 Project Wisdom 将于 2023 年晚些时候发布，这是 Ansible 工程团队与 IBM 研究院紧密合作的成果。其目标是创建一个集成到 `VSCode` 编辑器中的 Ansible AI（`Ansible Lightspeed with IBM Watson Code Assistant`），根据 Ansible 任务文本来生成代码。

这类技术场景为 IT 专业人士创造了提升自我、学习新技能并参与机器进化的机会。连接数据、发挥创造力并想象未来的独特能力，对人类来说是改变游戏规则的本领。正如威廉·欧内斯特·亨利在《*Invictus*》中所说：“我们是自己命运的主宰：我们是自己灵魂的船长。”

直觉是你在某种情境中获得的那种未经言说、几乎难以察觉的预感。那种感觉有时非常正确，有时预示着某事即将发生，我们无法解释，但知道它是真实的。这看似神奇，但却是人类区别于机器的独特能力。直觉是一种宝贵的工具，我们可以用它来识别当下生活中需要改进的地方，而无需刻意思考。这就是人类的精髓。

## 感谢

Kubernetes 是一种用于容器编排的强大但复杂的技术。它解决了管理大量容器以部署云原生应用和服务的微服务的问题。你已学会如何使用 Ansible 自动化技术来简化和自动化许多日常运维操作。这些应用和服务被全球各地的人们使用——他们每天与网站、银行账户、电子商务互动，在餐厅预订座位、订购外卖/自取、叫出租车或订机票等等。微服务应用设计在短短几年内就在全球范围内变得非常普遍。

简而言之，Ansible 和 Kubernetes 是不断发展的开源产品。请查阅官方网站获取最新消息和更新。

我非常感激生活在信息时代，在这里创意可以在一夜之间变成商业，而作为个体，我们拥有平等的成功机会。

将 Ansible 自动化与 Kubernetes 结合，并通过云提供商进行容器编排，打开了无限的计算资源。人工智能和深度学习模型的应用正变得越来越快。总而言之，这个世界催生了一种全新的、即将改变我们生活的云原生应用。

未来是一片未知领域，而天空才是极限。我期待听到你成功的自动化故事。

“简洁是终极的精致。” ——列奥纳多·达·芬奇

请保持友善。这样生活会更美好。  


好的，作为一名高级文档工程师和翻译员，我将严格按照您的要求，将给定的英文文本翻译成中文，并保留所有 Markdown 格式。


# 索引 A

## AppArmor 配置文件
## AAP 操作器
### AAP 操作器参数
## Alpine Linux 发行版
## Amazon 可用区 (AZ)
## Amazon 命令行工具 (AWS CLI)
## Amazon EKS API
## Amazon Elastic Container Registry (Amazon ECR)
## Amazon Elastic Container Service (Amazon ECS)
## Amazon Elastic Kubernetes Service (Amazon EKS)
## Amazon Machine Image (AMI)
## Amazon Web Services (AWS)
### Ansible 优势
## 构建器进程
## 代码语言
## 集合
## 配置文件
## 配置管理
## 控制节点
## DevOps
## 执行环境
## Galaxy
## INI 格式
## 安装
## 清单
## 本地主机
## 开源 *对比* 商业选项
## Playbook
## 条件语句
### 事实
### 过滤器
### 处理程序
### 循环
## 魔法变量
### 插件
### 模板
### 变量
### Vault
## Playbook/清单插件
## 资源调配
## 角色
## 运行器进程
## Ubuntu Linux 系统
## UNIX 目标节点
## Windows 目标节点
## YAML 格式
## Ansible Automation Controller
## Ansible Automation Hub
## Ansible Automation Platform (AAP)
## `ansible-builder` 命令
## `ansible-builder` 命令行工具
## `ansible-builder` 工具
## `ansible.cfg` 文件
## Ansible 社区包
## Ansible 配置错误
## 安装
## `kubectl`
## `kubernetes.core` 集合
## `kubernetes.core.k8s` 模块
### OpenShift 集群
## `PyYAML`
## `jsonpatch`
## `kubernetes`
## `requirements.yml` 文件
### 资源
## `setup.py install` 方法
## Ansible Controller
## Ansible 动态清单
## Ansible 执行环境
## `ansible-builder`
### Ansible Playbook
## Ansible Runner
## `bindep.txt` 文件
## `context/Containerfile` 文件
## `execution-environment.yml` 文件
## `localhost` 连接
## `my_kube`
## `pip` 包管理器
## Red Hat
## `requirements.txt` 文件
## `requirements.yml` 文件
## `ansible-galaxy` 命令
## `ansible-inventory` 命令
## Ansible 模块
### Ansible Playbook
## `ansible-playbook` 命令
## `ansible-rulebook` 命令
## `ansible-runner` 工具
## `ansible-sign` 命令
## Ansible 故障排查
### `kubeconfig` 文件
#### `401 unauthorized` 致命错误消息
## Kubernetes
#### Kubernetes 身份验证
#### OpenShift 令牌
#### `x509` 错误
## Ansible 受信任的 Ansible 集合
## `AnsibleTurboModule` 类
## Apache Web 服务器容器
## AppArmor Linux 安全工具 *对比* SELinux
## 应用程序部署
## `Application.java`
## 应用程序
## 容器化
## Kubernetes 网络
### `ClusterIP` 服务
### `ExternalName` 服务
### `ingress` 对象（入口对象）
### `LoadBalancer` 服务（负载均衡器服务）
### `nodeport` 属性
### `NodePort` 服务
### 服务 Pod 状态
### YAML 文件
## Kubernetes 服务
### Ansible Playbook
### 清单文件
### `kubectl` 命令
## `nginx-example` 服务
### OpenShift 集群
## Pod 状态
## `service.yaml` 文档
## 利益相关方
## 弹性
## 扩展
## Ansible
### Ansible Playbook
## 自动缩放
## `changed` 状态
## `get` 参数
### 清单文件
## `k8s.gcr.io` 注册表
### `kubectl` 命令
### `nginx` 部署
## Pod 数量
## `READY` 列
## `scale` 参数
## `updation`
## `ansible-playbook` 命令
## 自动化
## Kubernetes
## `latest` 标签
## 日志
### `nginx` 部署
## Pod 实例
## `rollback` 选项（回滚选项）
## 滚动更新
## 扩展
## 数组变量
## 人工智能 (AI)
## 基于属性的访问控制 (ABAC)
## 认证、授权和计费 (AAA)
## 自动化控制器 (AC)
## 自动化控制器备份 (ACB)
## 自动化控制器作业 (AJ)
## 自动化控制器恢复 (ACR)
## 自动化中心 (AH)
## 自动化中心备份 (AHB)
## 自动化中心恢复 (AHR)
## AWS 完全托管节点
## AWS Identity and Access Management (Amazon IAM)
## AWS Key Management Service (AWS KMS)
## AWS X-Ray
## Azure Active Directory (Azure AD)
## Azure 计算
## Azure Container Instances (ACI)
## Azure Container Registry (ACR)
## Azure Kubernetes Service (AKS)
## Azure Resource Manager (ARM)
### 优势
## `azure_rm` Ansible 清单插件
## B
## 基础容器镜像 (BCI)
### Bitnami
## Borg
## 关键业务服务
## C
### Calico
## 加州消费者隐私法案 (CCPA)
## 认证 Kubernetes 一致性计划
### Charts
## 云计算
## 云密钥管理服务 (Cloud KMS)
## 云原生应用
## 云原生计算基金会 (CNCF)
## Kubernetes
### Kubernetes 发行版
#### Amazon EKS
#### OCP
#### 公有云
## 云原生环境
## 云提供商架构
## 云存储服务
## CloudWatch
## 集群自动缩放器 (CA)
#### `CMD` 指令
## CodePipeline
## 常见漏洞与暴露数据库 (CVE)
## 条件语句
## 配置即代码 (CaC)
## 配置类
## 配置文件
## 配置管理 (CM)
## Containerfile
## 容器注册表
### 容器
### 分析工具
### 优势
### 业务应用
### 定义
### 部署生命周期
## 容器存储接口 (CSI)
## 内容验证
## 持续交付 (CD)
## 持续集成与持续交付 (CI/CD)
## 持续集成 (CI)
## 封锁 (Cordon)
## `credentials.json` 文件
## 客户管理密钥 (CMK)
## D
## DaemonSets
## Debian 安全公告 (DSA)
## 深度学习 (DL)
## 部署
### 容器
### 传统虚拟化
## 开发者
## 开发模式 (Devmode)
## 数字信封
## 灾难恢复 (DR)
## 分发规范
### Docker
### Debian Linux
### Fedora/Red Hat Linux 平台
### Windows
## DockerCon
## 排空 (Drain)
## E
## `echo` 命令
## `eksctl` 命令
## Elastic Block Storage (EBS)
## Elastic Compute Cloud (EC2)
## Elastic Container Registry (ECR)
## Elastic Kubernetes Service (EKS)
## 企业客户
### 企业 Linux 发行版
## 信封加密技术
## 事件驱动型 Ansible (EDA)
## 额外变量
## F
## 容错 (FT)
## Fedora 系列 Linux 操作系统
### Fedora Linux
## 获取日志、资源
## Flatpak
## Fluentbit
#### `FROM` 指令
## 完整命令
## G
## `gather_facts` 变量
## 通用数据保护条例 (GDPR)
## 通用个人数据保护法
## 生成式预训练 Transformer (GPT-3)
## GitOps
### 持续部署
### Google
## Google Cloud Platform (GCP)
## Google Compute Engine (GCE)
## Google Container Engine (GKE)
## Google Containers Registry (GCR)
## Google Kubernetes Engine (GKE)
## Gradle 构建工具
## 图形处理单元 (GPU)
## Guestbook 应用
## H
## 硬件
## 硬件安全模块 (HSM)
## HashiCorp
## Hello 应用
### Alpine Linux
### 应用
### 浏览器
### 构建
### 部署到 Kubernetes
### 部署到 操作器
### Docker
### Dockerfile
#### `ADD` 指令
#### `CMD` 指令
#### `EXPOSE` 指令
#### `FROM` 指令
## `LABEL` 指令
#### `pip` 命令
#### `RUN` 指令
### 企业 Linux 发行版
### Fedora Linux
### Linux 基础镜像
### RHEL
### 源文件
### SUSE
### Ubuntu Linux
## Hello 应用
## Hello 容器
## `HelloController` 类
## `HelloController.java` 文件
## `Hello-deployment.yaml` 清单
## `Hello-service.yaml` 清单
## Helm
### Helm Chart
## Helm 包管理器
### 优势
### Charts
### 命令
### 目录
### `glib` Python 库
### `helm` 命令行工具
### `helm` 实用程序
### `kubernetes.core` Ansible 集合
### Microsoft
### 模块
## 任务
### 用途
## Helm 包
### 安装/卸载过程
### 报告
## Helm 插件
### 命令
### 安装/卸载过程
### 报告
## Helm 仓库
### 添加
### Bitnami
### `helm repo` 命令
### 移除过程
## Heroku 平台
## Hetzner-ocp4
## 高可用性 (HA)
## 水平 Pod 自动缩放器 (HPA)
## 混合云
## 虚拟机监视器软件
## I
## 幂等性
## 身份与访问管理 (IAM)
## 镜像规范
## 基础设施与运维 (I&O)
## 基础设施即服务 (IaaS)
## 基础设施即代码 (IaC)
## 集成开发环境 (IDE)
## 物联网 (IoT)
## IT 基础设施
## J
## Java 微服务
### 配置
### 演示
## Java Web 应用
## Jenkins 流水线
## 任务
## 任务执行
## 作业模板 (JT)
## JSON Patch 操作
## JSON Web Token (JWT)
## K
## `keyed_groups` 选项
## 密钥管理服务 (KMS)
## Kubeadm
## `kubectl`
### `kubectl` 命令
## Kubernetes
### 管理服务
## Kubernetes 注解
## `kubernetes.core.kustomize`
## Kubernetes 数据平面
## Kubernetes (K8)
### 优势
### Ansible 优势
### 容器镜像
### 控制平面 *对比* 数据平面
### 定义
### 特性
### Google
### K3s
### 对象
### 自愈能力
### 时间线
### 升级
### 用途
### YAML 文件
## Kubernetes 运维 (kOps)
### Kubespray
## Kustomization 目录
## Kustomization 文件
## `kustomization.yaml` 文件
## `kustomization.yml` 文件
## Kustomize 工具
## L
## `LABEL` 指令
## 实验室创建
### `hetzner-ocp4`
### Kubespray
### OpenShift Local
## 树莓派
### 虚拟机
## Lei Geral de Proteção de Dados (LGPD)
## Linux 容器 (LXC)
## `localhost` 清单
## M
## 机器学习 (ML)
## 魔法变量
## `main()` 方法
## 受管节点
## 手动操作
## Maven 或 Gradle 构建工具
## 平均解决时间 (MTTR)
## Mesos
## 消息总线
## `method` 参数
## 微服务
## 微服务软件设计模式
## 微型虚拟机 (microVM)
## Minikube
### `kubectl` 命令
### `memory/CPUs` 设置
### `memory` 参数
### `minikube` 命令行工具
### `minikube dashboard` 命令
### 节点输出
### 包
### 资源
### Ubuntu 22.04 LTS
### 虚拟机
## 现代操作系统
## 现代处理器芯片
## 监控工具部署
### Ansible 集合
### Helm Chart
### `kube-prometheus` 项目
## 多云
## `mysql.yaml` 文件
## N
### 命名空间
### 创建
### 报告
### 报告部署
### `ansible-galaxy`
### Ansible Playbook
### 应用
### 部署更改状态
### `deployment_list.yml` 文件
### `deployment.yaml` 文件
### 清单文件
### `jmespath` 库
### `json_query` 过滤器插件
### `kubectl` 命名空间
### Kubernetes 部署
### 消息
### 元数据
### `nginx` 部署
### 输出
### Pods 查询
### 查找插件
## 网络存储协议
## `nginx` 容器
## Nginx Web 服务器
## O
## Open Container Initiative (OCI)
## OpenID Connect (OIDC)
### OpenID 身份提供商
## OpenShift
## OpenShift Container Platform (OCP)
## 操作器 SDK
## Oracle Container Cloud Service (OCCS)
## 编排技术
## 编排工具
## 组织
## 空中下载技术 (OTA)
## P, Q
## Packer
## PersistentVolume
## PersistentVolumeClaims
## PHP Guestbook 应用
## `ping.yml` 文件
## `pip` 实用程序
## 平台即服务 (PaaS)
## Playbook
## PodDisruptionBudget (PDB)
## Podman
## Podman 容器引擎
## Pods
### Ansible Playbook
### 配置、卷
### 复制文件/目录
### 定义
### 清单文件
### kubectl
### Kubernetes 文件
### OpenShift 集群
### 输出
### 资源 CPU GPU 内存指标
### 命名空间
### 资源利用率
### 服务场景
## Pod 安全
## Pod 安全准入 (PSA)
## PodSecurityPolicy
## Pod 安全标准策略
## Pokémon Go
## Prometheus
## Prometheus 操作器
## 承诺理论
## 资源调配
## Python
### 守护进程
### 依赖项
### 库
### 包管理器
### 虚拟环境
## R
## 树莓派
## 恢复点目标 (RPO)
## 恢复时间目标 (RTO)
## Red Hat Ansible 自动化平台
## Red Hat Enterprise Linux (RHEL)
## Red Hat OpenShift
## Red Hat OpenShift Local
## Red Hat OpenShift Service on AWS (ROSA)
## Red Hat 安全公告 (RHSB)
## Redis 领导者部署
## Redis 服务 YAML 文件
## 注册变量
## ReplicaSet
## Replication Controller
## 基于角色的访问控制 (RBAC)
## 运行时规范
## S
## Scratch
## Seccomp
### `seccomp` 配置文件
### `audit.json` 文件
## Secrets
## Secure Token Service (STS)
## 安全
### AAA
### Calico
### 云基础设施
### 集群安全
### 代码
### 容器镜像
### 容器
### 指令
### OpenID 身份提供商
### 安全 Pod 资源
## 自管理节点
## 服务等级协议 (SLA)
## Simple Storage Service (S3)
## 单板计算机 (SBCs)
## 单点登录 (SSO)
## 单一数据源 (SSOT)
## Snap
## Snapcraft
## `snapd` 守护进程
## 软件即服务 (SaaS)
## 软件开发生命周期 (SDLC) 方法论
## 源代码管理系统 (SCM)
## Spring Boot
## `state` 参数
## 有状态应用
## 存储设备
## SUSE Linux Enterprise Server (SLES)
## 系统调用
## 系统集成测试 (SIT)
## T
## 污点节点
## 技术
## 总拥有成本 (TCO)
## 传统部署
## 传统基础设施
## 十二要素应用
## U
## 标准 `ubi`
### UBI 镜像
### 多服务 `ubi-init`
### UBI 镜像 Micro `ubi-micro`
### UBI 镜像 Minimal `ubi-minimal`
### UBI 镜像
## Ubuntu Linux 发行版
## Ubuntu 安全通知 (USN)
## 取消封锁 (Uncordon)
## 通用基础镜像 (UBI)
## UNIX 工具链
## 正常运行时间
## 用户定义变量
## V
## Vagrant
## Vagrantfile
## 供应商
## 垂直 Pod 自动缩放器 (VPA)
## 活跃社区
## 虚拟桌面基础设施 (VDI)
## 虚拟化部署
## 虚拟机 (VMs)
## 虚拟网络 (VNet)
## 虚拟私有云 (VPC)
## VMWare Tanzu 应用平台
## W, X, Y, Z
## Web 生成的 ZIP 文件存档
## Webhook
## `wordpress.yaml` 文件
