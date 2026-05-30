# 四、平台内 CI/CD

CI/CD 代表持续集成和交付，以及持续集成和部署。连续交付包括将代码编译或准备成合适版本的过程，而连续部署通过自动化过程安装或更新现有应用(通常在服务器上)。CI/CD 继续成熟并扩大其范围，从低级开发关注到中央平台操作。它已经超越了为独立软件包合并和编译应用的局限。CI/CD 正在取得新的进展，部署机器学习模型、无服务器功能，甚至基础设施供应。本章利用 CI/CD 来开发和交付用于在应用平台范围内实现数据科学功能的容器。本章使用 GitLab 为平台开发和生产运营提供 CI/CD 功能。

## 开发和运营

CI/CD 原则已经从驱动传统软件应用开发的孤立的构建和交付系统扩展开来。CI/CD 概念正在扩展到企业平台的操作组件中。从学术实验室到基于云的生产部署，数据科学领域，特别是机器学习领域有着广泛的实现和专门的流程。机器学习自动化已经接受了容器化，以及自动构建容器来包装复杂的逻辑和依赖关系。CI/CD 风格的流水线非常适合于容器化人工智能的实验、测试和生产部署，降低了部署和回滚功能的成本和复杂性。

## 平台集成

本章集成了 GitLab 和 Kubernetes，以形成平台开发和运营之间更紧密的关系。从 Kubernetes 集群内部的版本化源代码构建容器为在集成、交付和部署的所有阶段访问平台功能提供了新的机会。

在第二章中，图 2-3 说明了在单节点 Kubernetes (`k3s`)集群上运行的 GitLab 实例与通过`git`和`kubectl`命令从外部控制的远程开发集群之间的关系。从平台内部集成`git`和`kubectl`的能力提供了将开发能力引入平台的机会。Kubeflow 是一个流行的机器学习自动化平台，它通过包含`kubectl`的自定义 JupyterLab <sup>1</sup> 映像来拥抱这个概念。JupyterLab 映像由 JupyterHub <sup>2</sup> 提供，并使用 RBAC 定义的权限挂载一个 Kubernetes 服务帐户。以下练习借用了其中一些概念来演示 CI/CD 与数据科学功能的集成，作为更深入定制的起点(参见图 4-1 )。

![img/483120_1_En_4_Fig1_HTML.jpg](img/483120_1_En_4_Fig1_HTML.jpg)

图 4-1

与 GitLab 和 JupyterLab 的 CI/CD 集成

## 又一个发展集群

本章使用 Scaleway <sup>3</sup> (一家欧洲折扣云提供商)的四节点定制 Kubernetes 集群设置。尽管本书中的许多例子使用了不同的提供者，但是除了展示与供应商无关的方法以及概念和实现的可移植性之外，没有必要将服务分散到不同的提供者中。Scaleway 是一个经济高效的选项，可用于测试各种集群配置。以下集群使用一个 **DEV1-M** (3 个 CPU/4G RAM/40G SSD)作为 Kubernetes 主节点，三个 **DEV1-L** (4 个 CPU/8G RAM/80GB)作为工作节点。在撰写本文时，这个开发集群的总成本不到每小时 0.20 美元。Scaleway 提供了与 Vultr 和 Digital Ocean 类似的用户界面和选项。“开发环境”一章中的说明可能适用于 Scaleway 和许多其他供应商。

本章的剩余部分使用 GitLab 托管一个包含`Dockerfile`的存储库，使用新的数据科学和机器学习功能以及 kubectl 命令定制基本 JupyterLab 映像。这个映像是用 GitLab 的 CI 特性构建的，托管在 GitLab 映像注册表中。第二章讲述在单节点 Kubernetes 集群上建立 GitLab 然而，任何 GitLab 实例都是合适的。

### 角色访问控制

GitLab 使用具有`cluster-admin`权限的服务帐户令牌。请记住 GitLab integration“安全性是基于一种模型，在这种模型中，开发人员是可信的，因此应该只允许可信的用户控制您的集群。”<sup>4</sup>

为了与第 2 和第三章的清单组织保持一致，在 k8s git 项目中创建目录`cluster-apk8s-dev2/000-cluster/40-gitlab-integration`。

在清单 4-1 中名为`05-rbac.yml`的文件中创建 ServiceAccount 和 ClusterRoleBinding。

```
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: RoleBinding
metadata:
  name: data-lab
  namespace: data-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: data-lab
subjects:
  - kind: ServiceAccount
    name: data-lab
    namespace: data-lab
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: RoleBinding
metadata:
  name: hub
  namespace: data-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: hub
subjects:
  - kind: ServiceAccount
    name: hub
    namespace: data
```

Listing 4-1 ServiceAccount and ClusterRoleBinding for GitLab

应用 GitLab RBAC 配置:

```
$ kubectl apply -f 05-rbac.yml
```

### GitLab 集团库柏访问

虽然 GitLab 的 Kubernetes 集成是建立在信任开发者的基础上的，但并不是所有的项目/资源库，或者开发者，都需要访问 Kubernetes。GitLab 允许单个项目或小组分别集成 Kubernetes 集群。本章创建了一个名为 Data Science (ds)的新组，并将其与 Scaleway 上设置的新 dev2 集群集成。图 4-2 展示了如何建立一个新的 GitLab 组。

![img/483120_1_En_4_Fig2_HTML.jpg](img/483120_1_En_4_Fig2_HTML.jpg)

图 4-2

创建 GitLab 组

#### 配置 Kubernetes 集群集成

配置新的数据科学 GitLab 组以控制 Kubernetes 集群(参见图 4-3 ):

![img/483120_1_En_4_Fig3_HTML.jpg](img/483120_1_En_4_Fig3_HTML.jpg)

图 4-3

gitlab group kublers configuration menu-gitlab 群组库设定功能表

1.  在组的左侧菜单中选择 **Kubernetes** 。

2.  选择选项卡**添加现有集群**。

3.  为集群提供一个名称，在本例中为 **dev2** 。

4.  提供主节点上公开的 Kubernetes API 的全限定 URL(例如， [`https://n1.dev2.apk8s.dev:6443`](https://n1.dev2.apk8s.dev:6443) )。

5.  提供群集 CA 证书。该证书很容易在默认名称空间的`default-token`中找到。要检索所需 PEM 格式的证书，首先在默认名称空间中列出秘密:`kubectl get secrets`。如果这是一个新的星团，那么`default-token`将可能是唯一的秘密。使用以下命令，用`default-token`替换`<secret name>`:

    ```
    kubectl get secret \
      $(kubectl get secret | grep default-token | awk '{print $1}') -o jsonpath="{['data']['ca\.crt']}" \
    | base64 --decode
    ```

6.  从上一节中设置的`gitlab-admin`服务帐户中提供服务令牌。使用以下命令:

    ```
    kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep gitlab-admin | awk '{print $1}')
    ```

7.  确保 RBAC 已启用。

#### 启用依赖关系

本章使用安装在 **dev2** 集群上的 GitLab Runner <sup>5</sup> 来构建带有 GitLab CI 的定制容器。 <sup>6</sup> 完成数据科学组的 Kubernetes 整合(见图 4-4 ):

1.  提供一个基本域。虽然在本章中没有使用，GitLab 可以使用这个基域进行自动开发 <sup>7</sup> 和 Knative <sup>8</sup> 集成。`dev2`的设置遵循第三章中的 DNS 指令，为`*.dev2`分配多个`A`记录，并分配每个工作节点的公共 IP 地址。`dev2.apk8s.dev`的任何子域都将解析为集群上的一个工作节点。

2.  安装 Helm 柄。 <sup>9</sup> GitLab 将 Helm 安装到集群上一个名为`gitlab-managed-apps`的新命名空间中。GitLab 使用 Helm 图在幕后管理其依赖的应用。Helm Tiller 可能已经安装在集群中，并且正在另一个命名空间中运行；但是，GitLab 需要自己的 Helm 柄。安装可能需要几分钟。新发布的头盔 3 不需要头盔 Helm 杆，请查看 GitLab 文档了解已安装的版本。

3.  最后，安装 GitLab Runner。安装可能需要几分钟。

![img/483120_1_En_4_Fig4_HTML.jpg](img/483120_1_En_4_Fig4_HTML.jpg)

图 4-4

在 Kubernetes 集群上安装应用

## 自定义 JupyterLab 映像

Jupyter 笔记本 <sup>10</sup> (图 4-8 )正在成为基于 Python 的数据科学的主要工具。Jupyter 笔记本结合了实时可运行代码和基于 markdown 的文本片段，非常适合描述和演示计算过程及其相应的结果。JupyterLab 是下一代 Jupyter 笔记本电脑，结合了更新的用户界面和集成的文件浏览器，以及用于运行多个笔记本和终端的选项卡。JupyterLab(见图 4-6 )提供了一个健壮的集成开发环境，能够在一个容器中运行。

JupyterHub 是一个应用，设计用于在单个或多用户环境中提供 Jupyter 笔记本。“数据科学”一章探讨了如何使用 JupyterHub 来提供定制的 JupyterLab 映像。在平台内运行 JupyterHub 使软件开发人员、数据科学家和统计人员能够直接访问平台服务，包括文件系统、数据库、事件队列和对 Kubernetes API 的许可访问，如图 4-5 所示。

![img/483120_1_En_4_Fig5_HTML.jpg](img/483120_1_En_4_Fig5_HTML.jpg)

图 4-5

Kubernetes 星团中的 JupyterLab

本章演示了如何使用 GitLab CI 来自动化构建自定义 JupyterLab 容器映像并将其推入 GitLab 的集成容器注册表的过程。

![img/483120_1_En_4_Fig6_HTML.jpg](img/483120_1_En_4_Fig6_HTML.jpg)

图 4-6

使用 Python 和 Octave 内核的自定义 JupyterLab，以及`kubectl`

### 存储库和容器源

在 GitLab 组数据科学(ds)中创建一个名为`notebook-apk8s`的新项目。该项目从一个 Dockerfile 文件开始。

用清单 4-2 的内容创建一个名为`Dockerfile`的文件。

```
FROM jupyter/minimal-notebook:7a3e968dd212

USER root

ENV DEBIAN_FRONTEND noninteractive
RUN apt update \
    && apt install -y apt-transport-https curl iputils-ping gnupg
RUN curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg \
    | sudo apt-key add -
RUN echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" \
    | sudo tee -a /etc/apt/sources.list.d/kubernetes.list

RUN apt update \
    && apt install -y kubectl git gcc mono-mcs musl-dev octave \
    && rm -rf /var/lib/apt/lists/*

# kubefwd for local development and testing
RUN apt-get clean && apt-get autoremove --purge
RUN wget https://github.com/txn2/kubefwd/releases/download/v1.8.4/kubefwd_amd64.deb \
    && dpkg -i kubefwd_amd64.deb \
    && rm kubefwd_amd64.deb

USER $NB_UID

# Installs data science and machine learning Python packages
RUN pip install --no-cache \
    rubix \
    python-gitlab \
    scipy \
    numpy \
    pandas \
    scikit-learn \
    matplotlib \
    tensorflow \
    torch \
    torchvision \
    fastai \
    octave_kernel \
    jupyterlab-git

# JupyterLab and server extensions
RUN jupyter labextension install @jupyterlab/git
RUN jupyter labextension install @jupyterlab/plotly-extension
RUN jupyter serverextension enable --py jupyterlab_git
```

清单 4-2 自定义 JupyterLab

新的`Dockerfile`扩展了官方的最小 Jupyter 笔记本容器， <sup>11</sup> 增加了 Kubernetes 配置实用程序`kubectl`以及几个流行的基于 Python 的机器学习库。Jupyter 笔记本支持除 Python 之外的大量语言，包括 Octave、<sup>12</sup>MathWorks 对 MATLAB <sup>13</sup> 的开源替代。

通过构建本地 Docker 映像来测试新的`Dockerfile`。从包含`Dockerfile,`运行的目录中:

```
docker build -t jupyterlab-apk8s
```

构建自定义 Jupyter 笔记本可能需要几分钟时间。基本的`jupyter/minimal-notebook`大约有 3GB，在添加了十几个机器学习和数据科学包及其依赖项之后，新的`jupyterlab-apk8s`映像将近 7GB。

### 本地测试

在用于构建新容器的同一本地工作站上，用 Docker 运行并测试新容器。尽管新的`jupyterlab-apk8s`映像旨在从集群内部运行，但是安装了一个名为`kubefwd`的实用程序，以适应从远程 Kubernetes 集群到本地服务名称的端口转发。使用以下命令启动`jupyterlab-apk8s`:

```
docker run --rm --name jl -p 8888:8888 \
  -v "$(pwd)":"/home/jovyan/work" \
  -v "$HOME/.kube/apk8s-dev2":"/home/jovyan/.kube/config" \
  --user root \
  -e GRANT_SUDO=yes \
  -e JUPYTER_ENABLE_LAB=yes -e RESTARTABLE=yes \
  jupyterlab-apk8s:latest
```

`docker run`命令将当前工作目录挂载到`/home/jovyan/work,`容器以用户`jovyan,`的身份运行，容器内的初始工作目录是`/home/jovyan/`。下一个卷挂载(`-v`)公开了新`dev2`集群的配置`apk8s-dev2`。参数`--user root`以 root 用户身份启动容器，并且是 kubefwd 实用程序所需的`sudo`访问所必需的，并通过`-e GRANT_SUDO=yes`启用。关于 Jupyter 笔记本底座容器暴露的特性列表，请参见官方文档 <sup>14</sup> 。

Note

用户`jovyan`是 Jupyter 社区的惯例，用于所有官方的 Jupyter 笔记本图片。名词 Jovian 是虚构的木星居民。

在启动新的 Jupyter Notebook 容器时，查看包含令牌的连接指令的初始日志输出。从容器输出中检索令牌后，访问 URL: `http://localhost:8888?token=<token>`

图 4-6 表示新`jupyterlab-apk8s`容器的运行实例。

### 端口转发

新的`jupyterlab-apk8s`容器旨在运行在由 JupyterHub 提供的 **dev2** 集群中。然而，在本地工作站上的测试可以在`kubefwd` <sup>15</sup> `(developed by the author)`的帮助下模拟集群内的环境，该软件先前安装在`jupyterlab-apk8s`中用于本地测试支持。

在 Docker 容器内(在`localhost:8888`)，在运行 Jupyter 笔记本内标题为**其他**的部分下，选择**终端**。一旦终端启动，提供以下命令来端口转发在 **dev2** 集群上的`monitoring`名称空间中运行的所有服务(参见图 4-7 ):

![img/483120_1_En_4_Fig7_HTML.jpg](img/483120_1_En_4_Fig7_HTML.jpg)

图 4-7

端口转发远程 Kubernetes 集群

```
sudo kubefwd svc -n monitoring
```

实用程序`kubefwd`将远程 Kubernetes 集群上的 Pods backing 服务连接到本地工作站(在本例中为 Jupyter 笔记本)上的一组匹配的 DNS 名称和端口，并进行端口转发。一旦`kubefwd`开始运行，就可以连接到 [`http://prometheus-k8s.monitoring:9200`](http://prometheus-k8s.monitoring:9200) 等服务，就像它们来自远程集群一样。

### 测试笔记本

创建一个新的笔记本来测试自定义 Jupyter 容器`jupyterlab-apk8s`。在运行笔记本的文件菜单下，选择**新建**和**笔记本**，在下拉列表中选择 **Python 3** 内核。将清单 4-3 中的 Python 代码输入到第一个输入单元格中，点击标签下菜单栏中的 **play** 按钮，或者使用键盘快捷键 **Shift-Enter** (见图 4-8 )。

```python
import requests

response = requests.get('http://prometheus-k8s:9090/api/v1/query',
    params={'query': "node_load1"})

if response.status_code == 200:
    print("Got 200 response from Prometheus")

for node_data in response.json()['data']['result']:
    value = node_data['value'][1]
    name = node_data['metric']['instance']
    print(f'Node {name} has a 1m load average of {value}')
```

Listing 4-3 Python communicating with Prometheus

新创建的 Jupyter Notebook，`Untitled.ipynb`执行单个单元，该单元向 Prometheus 返回连接状态以及 dev2 集群中每个 Kubernetes 节点的当前一分钟平均负载，如图 4-8 所示。

![img/483120_1_En_4_Fig8_HTML.jpg](img/483120_1_En_4_Fig8_HTML.jpg)

图 4-8

与 Prometheus 交流

### 额外学习

如果你是数据科学或机器学习的新手，这个定制的笔记本包含几个流行的库和框架供你入门。人工智能和机器学习的热门在线课程经常使用 Jupyter 笔记本或 MATLAB/Octave。Coursera 使用 MATLAB/Octave 提供了最受欢迎的机器学习课程之一 <sup>16</sup> ，由斯坦福大学教授、谷歌大脑联合创始人吴恩达教授。Udacity 提供了一门介绍性的纳米学位课程，名为*用 Python 进行 API 编程*、<sup>、 17 、大量使用 Jupyter 笔记本。杰瑞米·霍华德的 <sup>18</sup> fast.ai 在*程序员机器学习入门* <sup>19</sup> 课程中提供了一种独特的自上而下的方法，fast.ai Python 库包含在这个自定义映像中。</sup>

Jupyter 笔记本环境并不局限于预装的 Python 库；开发人员和数据科学家可以使用`pip install`来扩展 Python 环境，以满足他们的需求。命令`jupyter labextension` <sup>20</sup> 和`jupyter serverextension`也可用于扩展和定制 Jupyter 生态系统。 <sup>21</sup>

## 自动化

新的 Jupyter Notebook `jupyterlab-apk8s` 容器映像(在本章前面创建并在上一节测试)无需进一步修改即可使用。因为这个容器不包含专有代码或业务逻辑，所以它可能被上传到任何公共容器注册中心，包括 Docker Hub。以下命令使用 apk8s Docker Hub 帐户标记新映像，并将其推送到注册表，使其可供公众使用:

```
docker tag jupyterlab-apk8s:latest \
apk8s/jupyterlab-apk8s:latest

docker push apk8s/jupyterlab-apk8s:latest
```

不是所有的容器都应该是可公开访问的，因为它们可能包含专有的业务逻辑或数据。除了私有容器注册的安全方面之外，保持对这些资产的控制，同时避免供应商锁定，也是一个很好的实践。幸运的是，开源 GitLab(安装在第二章)自带内置容器注册表。

构建`jupyterlab-apk8s`容器是一个简单的手动过程。新构建的`jupyterlab-apk8s`容器的版本与创建它的代码没有耦合。一个开发人员可能很容易做出改变，却忘记为其他开发人员推出新版本。自动化不仅解决了在代码版本和映像版本之间实施耦合的问题，而且还开放了添加测试套件和安全检查的能力。

本章的剩余部分使用 GitLab CI 来自动构建和存储前面定义的`jupyterlab-apk8s`容器。早些时候在 GitLab 中建立的新数据科学组已经被配置为通过 GitLab Runners 在新的 **dev2** 集群上执行 GitLab CI 操作。下一节将介绍如何为自动化容器构建和版本控制编写 GitLab CI 配置。

### GitLab 我们

如今有大量功能强大的 CI/CD 工具可用。Jenkins、Buildbot、Drone、Concourse 和许多其他设计良好的工具暴露了对复杂的软件集成、交付和部署过程自动化的复杂而稳定的方法的高度需求。

GitLab CI 与 GitLab 本身有深度融合，需要它运行；然而，这并不意味着一个项目只能由 GitLab 管理。Git VCS 允许多个远程，允许一个项目存在于多个托管的存储库中，如 GitHub 或 Bitbucket。GitLab 还支持基于*拉*和*推*的项目与存储库镜像的同步。 <sup>22</sup> 本书没有管理另一个应用，而是专门使用 GitLab CI 来集成 GitLab 和 Kubernetes。

GitLab CI 需要一个 GitLab 项目和一个 GitLab Runner。在本章的前面，一个名为 Data Science ( `gitlab.apk8s.dev/ds`)的 GitLab 组被配置，在为该组配置 Kubernetes 访问之后，安装了一个 GitLab Runner。在这个新的数据科学小组中，项目`jupyterlab-apk8s` ( `gitlab.apk8s.dev/ds/jupyterlab-apk8s`)得到了开发，并包括在前面部分构建和测试的单个`Dockerfile`。调用 GitLab CI 需要一个文件`.gitlab-ci.yml`，这将在下一节中介绍。

### 。吉塔实验室

当 GitLab 项目中的任何源存储库包含一个名为`.gitlab-ci.yml`的文件时，该文件的存在会调用 GitLab CI，它会创建一个新的流水线并开始运行所有定义的作业。在新的`jupyterlab-apk8s`项目中创建一个名为的文件，并添加清单 4-4 的内容。

```
stages:
  - build
  - test
  - deploy

tag_build:
  stage: build
  only:
    - tags@ds/jupyterlab-apk8s
  image:
    # debug version is required for shell
    name: gcr.io/kaniko-project/executor:debug-v0.10.0
    entrypoint: [""]
  script: |
    # configure kaniko
    export KCFG=$(printf '{"auths":{"%s":{"username":"%s","password":"%s"}}}' \
      "$CI_REGISTRY" "$CI_REGISTRY_USER" "$CI_REGISTRY_PASSWORD")
    echo $KCFG > /kaniko/.docker/config.json

    /kaniko/executor --context $CI_PROJECT_DIR --dockerfile $CI_PROJECT_DIR/Dockerfile \
    --destination $CI_REGISTRY_IMAGE:$CI_COMMIT_TAG \
    --destination $CI_REGISTRY_IMAGE:latest
```

Listing 4-4 GitLab CI pipeline configuration

新的`.gitlab-ci.yml`配置文件包含一个名为`tag_build`的作业。作业名称由用户定义，可以包含任何描述性文本。GitLab CI 流水线有三个默认阶段:构建、测试和部署。`tag_build`作业被分配了`stage`、`build`，并且仅在`ds/jupyterlab-apk8s`项目接收到推送到该项目的新标签时运行。

GitLab CI/CD 流水线配置，如清单 4-4 所示，通过规则和脚本为 GitLab 运行者提供构建和部署指令。有关流水线配置的详细信息，请参考 GitLab 的官方文档。 <sup>23</sup>

#### 加尼科

从 Docker 容器中构建容器映像需要安装主机服务器的 Docker 套接字。这种方法有相当大的安全隐患，使用 GitLab CI 和 Kubernetes 等自动化 CI/CD 解决方案很难实现。为了解决这个问题，Google 开发了 Kaniko， <sup>24</sup> 项目，专门设计为“在容器或 Kubernetes 集群中从 docker 文件构建容器映像的工具”

`tag_build`作业使用 Kaniko 映像。GitLab CI 检查指定的`git`标签并运行`/kaniko/executor`，指定`Dockerfile`。在执行程序被调用之前，Kaniko 配置 JSON 文件在`/kaniko/.docker/config.json`生成，向`ds/jupyterlab-apk8s`项目的容器注册中心提供认证凭证。

#### 综合环境变量

GitLab CI 为作业中指定的映像容器提供了一组广泛的环境变量 <sup>25</sup> 。`tag_build`作业使用环境变量`CI_REGISTRY`、`CI_REGISTRY_USER`和`CI_REGISTRY_PASSWORD`为 Kaniko 提供`ds/jupyterlab-apk8s`项目的容器注册中心的认证凭证。变量`CI_REGISTRY_IMAGE`是基于项目的映像的路径——在本例中是`reg.gitlab.apk8s.dev/ds/jupyterlab-apk8s`。最后，`CI_COMMIT_TAG`是触发该作业的`git`标签，用于与标签`latest`一起标记容器。

### 运行流水线

一旦标签被提交到包含文件`.gitlab-ci.yml`的`ds/jupyterlab-apk8s`存储库，GitLab CI 流水线就会被触发。标记提交，如下所示:

```
git commit v0.0.1
```

推送新标签:

```
git push origin v0.0.1
```

最后，打开网络浏览器至`<gitlab>/ds/jupyterlab-apk8s/pipelines`(见图 4-9 )。点击流水线**运行**状态查看作业。

![img/483120_1_En_4_Fig9_HTML.jpg](img/483120_1_En_4_Fig9_HTML.jpg)

图 4-9

GitLab 我们的流水线

流水线详图(见图 4-10 )显示了`.gitlab-ci.yml`配置文件中定义的作业`tag_build`。容器工作流的最佳实践将涉及测试阶段的工作，包括功能测试和容器安全检查。

Container security

有大量专门介绍 CI/CD 和容器安全的书籍和资源。尽管超出了本书的范围，CoreOS 的 Clair <sup>26</sup> 等工具通过静态分析检查容器漏洞。纤毛， <sup>27</sup> 也通过 CoreOS，保证了网络的连通性。这两个项目都有很好的文档记录，并且支持 Kubernetes 部署。

![img/483120_1_En_4_Fig10_HTML.jpg](img/483120_1_En_4_Fig10_HTML.jpg)

图 4-10

GitLab CI 流水线作业

接下来，点击`tag_build`任务，在 web 终端中查看其流程，如图 4-11 所示。`jupyterlab-apk8s`映像包含大量的依赖项，可能需要 20 到 30 分钟来构建。

![img/483120_1_En_4_Fig11_HTML.jpg](img/483120_1_En_4_Fig11_HTML.jpg)

图 4-11

GitLab CI 运行作业

构建完成后，在数据科学组项目 **jupyterlab-apk8s** 的`reg.gitlab.apk8s.dev/ds/jupyterlab-apk8s`注册表中会有一个新的映像，标签为`v0.0.1`和`latest`，如图 4-12 所示。

![img/483120_1_En_4_Fig12_HTML.jpg](img/483120_1_En_4_Fig12_HTML.jpg)

图 4-12

GitLab 容器注册表

## Kubernetes 中的手动测试

前面几节描述了一个名为 Data Science (ds)的 GitLab 组和项目 **jupyterlab-apk8s** 的创建，以及一个 GitLab CI 配置，该配置构建了一个定制的 Jupyter 笔记本容器，现在在`reg.gitlab.apk8s.dev/ds/jupyterlab-apk8s:v0.0.1`可用。

新的 Jupyter 笔记本旨在由 JupyterHub 进行配置，稍后将在数据科学一章中介绍。在 **dev2** 集群上手动测试新的`jupyterlab-apk8s`映像可以通过使用`kubectl`使用几个命令来完成。

`jupyterlab-apk8s`项目的 GitLab 容器注册是私有的，从 **dev2** 集群对其进行拉取需要带有访问令牌的 Kubernetes 秘密。通过单击左侧导航栏中的**设置**，选择**存储库**，并单击**部署令牌**部分中的扩展按钮，为`jupyterlab-apk8s` GitLab 项目注册表创建一个访问令牌。

创建一个名为 **k8s** 的令牌，跳过**在**字段到期，并检查作用域中的 **read_registry** (见图 4-13 )。

![img/483120_1_En_4_Fig13_HTML.jpg](img/483120_1_En_4_Fig13_HTML.jpg)

图 4-13

GitLab 部署令牌

### 准备名称空间

创建名称空间`notebook-testing`(在 dev2 集群中)，缩进以测试定制笔记本:

```
kubectl create namespace notebook-testing
```

用 GitLab 生成的密钥和值添加一个`docker-registry` Secret。图 2-13 显示了一个生成的令牌，带有密钥`gitlab+deploy-token-3`和值`W8x6_MxWxMYKRTfhMstU`。运行以下命令，在`notebook-testing`名称空间中创建新的密码(相应地更改用户名、密码、服务器和电子邮件):

```
kubectl create secret docker-registry \
    ds-jupyterlab-apk8s-regcred \
    --namespace=notebook-testing \
    --docker-server=reg.gitlab.apk8s.dev \
    --docker-username=gitlab+deploy-token-3 \
    --docker-password=W8x6_MxWxMYKRTfhMstU \
    --docker-email=cjimti@gmail.com
```

接下来，用新的 `docker-registry` 秘密更新名称空间的默认 Kubernetes 服务帐户。Kubernetes 使用默认服务帐户的 `docker-registry` 秘密向 GitLab 容器注册中心进行认证。

使用以下命令编辑现有的默认服务帐户:

```
kubectl edit sa default -n notebook-testing
```

添加清单 4-5 中的最后两行并保存。

> **Note**
> 另一种方法是将当前的服务帐户清单保存到文件 `kubectl get sa default -n notebook-testing -o yaml > ./sa.yaml`，编辑 `sa.yaml`，并使用 `kubectl apply -f sa.yml` 重新应用。

```yaml
#...
apiVersion: v1
kind: ServiceAccount
metadata:
  creationTimestamp: "2019-08-01T20:18:34Z"
  name: default
  namespace: notebook-testing
  resourceVersion: "21353"
  selfLink: /api/v1/namespaces/notebook-testing/serviceaccounts/default
  uid: 2240fc34-b050-4ccb-9f96-f4f378842dbd
secrets:
- name: default-token-dhj94
imagePullSecrets:
- name: ds-jupyterlab-apk8s-regcred
```

**Listing 4-5** Editing the notebook-testing default Service Account

### 运行笔记本

上一节配置了 `notebook-testing` 名称空间中的默认服务帐户，该帐户能够根据 `ds/jupyterlab-apk8s` 项目提供的 GitLab 注册表进行身份验证。运行容器进行测试意味着几乎不需要保存和版本化声明性配置。Kubectl 提供了一个命令性的 `kubectl run` <sup>28</sup> 命令，该命令可以生成一个最小的 Pod 配置，用于临时任务，比如测试、调试、实验或者仅仅是演示功能。

下面的 `kubectl` 命令启动一个名为 `test-notebook` 的 Pod。当完成时，Pod 被设置为移除其配置，并且永远不会通过标志 `--rm=true` 和 `--restart=Never` 自动重启。环境变量 `JUPYTER_ENABLE_LAB=yes` 通知 Jupyter 笔记本在更新后的 JupyterLab 模式下启动。

发出以下命令，观察类似图 4-14 的输出:

![img/483120_1_En_4_Fig14_HTML.jpg](img/483120_1_En_4_Fig14_HTML.jpg)

**图 4-14** 运行自定义 Jupyter 笔记本电脑

```
kubectl run -i -t test-notebook \
  --namespace=notebook-testing \
  --restart=Never --rm=true \
    --env="JUPYTER_ENABLE_LAB=yes" \
  --image=reg.gitlab.apk8s.dev/ds/jupyterlab-apk8s:v0.0.1
```

容器 `jupyterlab-apk8s` 很大，根据网络条件，可能需要几分钟来下载、创建和启动 Pod。一旦 Pod 运行，从输出日志中复制生成的令牌，如图 4-14 所示。

默认情况下，Jupyter 笔记本监听端口 8888。在这样的测试和演示中，通常将 Pod 容器直接转发到本地工作站，而不是配置服务和入口。

> **Caution**
> Jupyter 笔记本有意并有目的地允许远程代码执行。将 Jupyter 笔记本暴露给公共接口需要适当的安全考虑，在“索引和分析”和“AIML 平台化”章节中会进一步讨论。

使用以下命令将 `test-notebook` Pod 端口转发:

```
kubectl port-forward test-notebook 8888:8888 \
-n notebook-testing
```

一旦 `kubectl` 开始将本地工作站上的端口 8888 转发到 Pod 中的端口 8888，使用容器输出中提供的令牌(如图 4-14 所示)在 web 浏览器中打开 `jupyterlab-apk8s`。浏览至

```
http://localhost:8888/?token=3db...1e5
```

新的 Jupyter 笔记本的加载和操作应该与本章前面的本地测试一样(见图 4-6 )，只是这次是在 **dev2** Kubernetes 集群中。下一节将介绍如何使用 GitLab API 用户令牌从笔记本存储库中提取和推送文件。

### 知识库访问

各种机器学习自动化和无服务器平台使用 CI/CD 组件以及 VCS(版本控制系统)库来构建和部署容器化的工作负载。下面是一个简单的方法来演示一个源自集群的 CI/CD 流水线，在这个例子中，从 `jupyterlab-apk8s` 运行容器中修改 `jupyterlab-apk8s` 映像。

从 **用户设置** 中创建一个 GitLab **个人访问令牌**(可以在用户头像下的下拉菜单中找到)。令牌名称仅用于参考。检查 **api** 范围，点击“创建个人访问令牌”(见图 4-15 )。记录生成的令牌值，因为这不会再次显示；但是，用户可以随时生成新令牌。

![img/483120_1_En_4_Fig15_HTML.jpg](img/483120_1_En_4_Fig15_HTML.jpg)

**图 4-15** GitLab 部署令牌

在网络浏览器中返回到运行自定义 Jupyter 笔记本 `jupyterlab-apk8s` 的 `test-notebook` 窗格。在启动器选项卡中，在标题为 **其他** 的部分下，选择 **终端**。一旦命令提示符可用，克隆 `jupyterlab-apk8s`、`and` 的源代码，用之前生成的令牌替换它:

```
export GL_TOKEN=JDYxbywCZqS_N8zAsB6z
export GL_PROJ=gitlab.apk8s.dev/ds/jupyterlab-apk8s.git
git clone https://oauth2:$GL_TOKEN@$GL_PROJ
```

> **Caution**
> 和其他开发者分享这个跑步笔记本，暴露了你的个人 GitLab 令牌。“索引和分析”和“AIML 平台化”这两章演示了笔记本和存储库访问的替代方法。

在本书的后面，“平台化区块链”一章使用 Python 包 `web3` 和 `py-solc` 从用户提供的 Jupyter 笔记本电脑中与集群内以太坊区块链网络进行通信。“流水线”一章使用 Python 包 `paho-mqtt` 开发测试 MQTT 客户机和事件监听器。将这些包添加到自定义的 JupyterLab 容器中可以确保开发人员始终可以使用一组标准的依赖项。额外的包很容易在运行时添加。

> **Note**
> `jupyterlab-apk8s` 容器很大，包含许多可能不是所有开发人员都使用的包和应用。开发者也可能需要额外的包。本书中定义的 `jupyterlab-apk8s` 容器是为了演示的目的。一个可选的实践包括创建一套侧重于特定开发领域的基本定制笔记本。

接下来，打开克隆项目中的 docker 文件，编辑包含 `pip install` 命令的 `RUN` 层。添加 Python 包 `paho-mqtt`、`web3` 和 `py-solc`，如清单 4-5 所示。

# Installs blockchain, data science, and machine learning
# python packages
```
RUN pip install --no-cache \
    rubix \
    python-gitlab \
    scipy \
    numpy \
    pandas \
    scikit-learn \
    matplotlib \
    tensorflow \
    torch \
    torchvision \
    fastai \
    octave_kernel \
    jupyterlab-git \
    paho-mqtt \
    web3 \
    py-solc
```

Listing 4-5 Source fragment from Dockerfile

最后，提交更改，标记 commit `v0.1.2`，并将其推回远程:

```
git commit -a -m "Blockchain and IoT packages."
git tag v0.1.2
git push origin v0.1.2
```

在本章的前面，项目`ds/jupyterlab-apk8s`被配置为在新标签被推送到存储库时触发 GitLab CI 流水线。一旦 CI 流水线完成，容器`reg.gitlab.apk8s.dev/ds/jupyterlab-apk8s:v0.1.2`将变得可用。

## GitOps

GitOps，<sup>29</sup> 是 Weaveworks 推广的一个流程，<sup>30</sup> 是 Kubernetes CI/CD 范围内的另一个潮流概念。GitOps 包括应用对`git push`事件的反应。GitOps 主要关注与 Git 存储库中的配置所描述的状态相匹配的 Kubernetes 集群。简单来说，GitOps 的目标是用`git push`取代`kubectl apply`。广受欢迎和支持的 GitOps 实现包括 ArgoCD、<sup>31</sup> Flux、<sup>32</sup> 和 Jenkins X. <sup>33</sup>

## 摘要

本章从较高的层面介绍了 CI/CD 概念，以及从开发和运营的角度来看它们的适用范围。使用在 Vultr 运行的单节点(k3s) Kubernetes 集群和在 Scaleway 运行的四节点定制 Kubernetes 集群展示了应用(平台)级别的多集群、多云协调。运行多个责任划分明确的小型集群是一种新兴的架构模式。本章开发了一个定制的 Jupyter 笔记本，使用 GitLab CI 流水线构建，并被手动部署和用于进一步开发其功能。

本章没有涉及部署。部署通常被定义为 CI/CD 流程中的最后一步，并且与特定的应用及其生产需求高度相关。

本章的总体目标是将 CI/CD(以一种简单的方式)作为一个平台特性来呈现，展示扩展到独立开发关注点之外的机会，并将这种强大的机制集成到企业应用平台的核心中。新的软件平台是可扩展的，容器化的工作负载是扩展在 Kubernetes 上开发的平台的自然手段。在 Kubernetes 生态系统中，开发和部署容器都是可能的。正如本章所展示的，提供一个可以从内部无限扩展的平台是可能的。

下一章将介绍数据，特别是进入数据库、索引、事件队列和文件系统的数据流水线。数据是本书中介绍的平台的核心，从数据的收集、分析、处理和呈现到从人工智能的推理或物联网事件触发的智能合同上的区块链交易结果中产生的新数据。接下来的章节打算从平台的角度开始处理数据。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

[`https://jupyterlab.readthedocs.io`](https://jupyterlab.readthedocs.io)

 2

[`https://jupyterhub.readthedocs.io`](https://jupyterhub.readthedocs.io)

 3

[`www.scaleway.com`](http://www.scaleway.com)

 4

[`https://gitlab.apk8s.dev/help/user/project/clusters/index#security-implications`](https://gitlab.apk8s.dev/help/user/project/clusters/index%2523security-implications)

 5

[`https://docs.gitlab.com/runner/`](https://docs.gitlab.com/runner/)

 6

[`https://docs.gitlab.com/ce/ci/`](https://docs.gitlab.com/ce/ci/)

 7

[`https://docs.gitlab.com/ee/topics/autodevops/`](https://docs.gitlab.com/ee/topics/autodevops/)

 8

[`https://knative.dev/`](https://knative.dev/)

 9

[`https://helm.sh/docs/glossary/#tiller`](https://helm.sh/docs/glossary/%2523tiller)

 10

[`https://jupyterlab.readthedocs.io/en/stable/user/notebook.html`](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html)

 11

[`https://github.com/jupyter/docker-stacks/tree/master/minimal-notebook`](https://github.com/jupyter/docker-stacks/tree/master/minimal-notebook)

 12

[`www.gnu.org/software/octave/`](http://www.gnu.org/software/octave/)

 13

[`www.mathworks.com/products/matlab.html`](http://www.mathworks.com/products/matlab.html)

 14

[`https://jupyter-docker-stacks.readthedocs.io/en/latest/using/common.html`](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/common.html)

 15

[`https://github.com/txn2/kubefwd`](https://github.com/txn2/kubefwd)

 16

[`www.coursera.org/learn/machine-learning`](http://www.coursera.org/learn/machine-learning)

 17

[`www.udacity.com/course/ai-programming-python-nanodegree--nd089`](http://www.udacity.com/course/ai-programming-python-nanodegree%252D%252Dnd089)

 18

[`www.fast.ai/about/#jeremy`](http://www.fast.ai/about/%2523jeremy)

 19

[`http://course18.fast.ai/ml`](http://course18.fast.ai/ml)

 20

[`https://jupyterlab.readthedocs.io/en/stable/user/extensions.html`](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html)

 21

[`https://blog.jupyter.org/99-ways-to-extend-the-jupyter-ecosystem-11e5dab7c54`](https://blog.jupyter.org/99-ways-to-extend-the-jupyter-ecosystem-11e5dab7c54)

 22

[`https://docs.gitlab.com/12.1/ce/workflow/repository_mirroring.html`](https://docs.gitlab.com/12.1/ce/workflow/repository_mirroring.html)

 23


[`https://docs.gitlab.com/ee/ci/yaml/`](https://docs.gitlab.com/ee/ci/yaml/)

24

[`https://github.com/GoogleContainerTools/kaniko`](https://github.com/GoogleContainerTools/kaniko)

25

[`https://docs.gitlab.com/ce/ci/variables/`](https://docs.gitlab.com/ce/ci/variables/)

26

[`https://github.com/coreos/clair`](https://github.com/coreos/clair)

27

[`https://github.com/cilium/cilium`](https://github.com/cilium/cilium)

28

[`https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#run`](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands%2523run)

29

[`www.gitops.tech/`](http://www.gitops.tech/)

30

[`www.weave.works/`](http://www.weave.works/)

31

[`https://argoproj.github.io/argo-cd/`](https://argoproj.github.io/argo-cd/)

32

[`https://github.com/fluxcd/flux`](https://github.com/fluxcd/flux)

33

[`https://jenkins-x.io/`](https://jenkins-x.io/)

34

[`https://content.pivotal.io/blog/kubernetes-one-cluster-or-many`](https://content.pivotal.io/blog/kubernetes-one-cluster-or-many)
