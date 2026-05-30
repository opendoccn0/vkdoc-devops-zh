# 八、在 GCP 创建和管理基础设施

DevOps 和云最重要的方面之一是基础架构。当我们在云中设计和实现基础设施时，我们总是希望结果是相同的。为此，创建和维护我们自己的虚拟映像非常重要。在本章中，你将学习如何在谷歌云平台(GCP)中创建和管理你自己的虚拟映像。

## 基础设施作为代码

你已经看到 DevOps 运动在 2008 年多伦多敏捷大会上正式诞生，当时 Patrick Debois 发表了演讲“敏捷基础设施和运营”在他的演讲中，Debois 介绍了一种将开发与基础设施和运营功能结合在一起的方法。于是，DevOps 运动诞生了。

这一愿景为我们称之为代码或 IaC 的*基础设施开辟了道路。当我们谈论 IaC 时，我们指的是可以以编程方式设计和发布的基础设施。例如，当我们创建与我们的软件相关的 Docker 映像时，或者当 Chef、Puppet 或任何其他配置软件被编程来准备我们的基础设施时。*

当我们考虑采用 IaC 时，主要是确保整个服务器的一致性，并在每次执行相同的操作时获得一致的操作结果。

采用 IaC 可以大大减少操作和发布时间。这是因为我们可以使用与生产中完全相同的软件来创建临时服务器，这意味着开发团队可以在类似于生产的环境中测试软件。这是可能的，因为我们定义了基础设施，并以类似于部署软件的方式部署它。

有了 IaC，当我们设计和实现我们的基础设施时，我们基本上促进了在开发中使用的过程。这样做是为了提高操作的一致性、系统的稳定性以及操作的可重复结果。

当我们在基础架构中采用 IaC 时，是因为我们想要实现一些特定的目标。

*   *简单支持*:当我们实现 IaC 时，支持更简单，因为更容易将功能状态返回给基础设施。

*   *制定基础设施变更程序*:有了 IaC，我们可以每天或每小时更新我们的基础设施。这是因为我们遵循发布软件时使用的相同程序。

*   *易故障恢复*:有了 IaC，在灾难发生的情况下，基础设施可以以确定的状态回来，因为我们可以添加软件，比如 Terraform 或者 GCD 来修复。

*   持续改进:IaC 每天都在改进我们的基础设施，因为我们遵循与软件开发相同的原则。任何小的改进都在产品化阶段发布，经过测试，最后发布到产品中。

云是 IaC 的自然环境。当我们在云环境中创建新机器时，我们会创建一个新的虚拟机(VM ),它具有特定版本的操作系统和特定版本的软件。当我们想要启动一个新的服务器时，我们可以轻松地启动我们创建的虚拟机，并将其作为新服务器的基础。

### 基础设施作为代码原则

要将我们的基础设施转向 IaC，我们必须遵循一些基本原则:

*   可重复性

*   一致性

*   一次性

这三项原则构成了 IaC 的支柱，我们在设计基础设施时必须牢记这三项原则。我们现在将更详细地考虑这些原则。

我们必须牢记的第一个原则是，每个基础设施都必须是可重复的。当我们设计 IaC 时，它必须是可重复的。当基础设施具有用于复制它的代码和/或过程时，该基础设施是可重复的，这些代码和/或过程总是具有相同类型的基础设施。

第二个原则直接来源于第一个原则。每个 IaC 都必须一致。这意味着，每次我们在基础架构中重建或添加新节点时，我们都必须得到相同的结果。至少，我们不能改变基础设施的定义。

我们必须遵循的最后一个原则是，每个 IaC 必须是可处置的。这意味着我们必须有能力在我们需要的每一个机会销毁、更新和调整大小。可处置的能力有助于扩展基础架构并在基础架构运行时修复问题。

要贯彻这个原则，必须遵循一定的做法。这些将推动我们的实施，并确保我们基础设施的正确功能。

*   *在文件*中定义基础设施:为了确保一致和可重复的过程，它必须总是给出相同的结果。为此，我们可以在一个文件中定义我们的基础结构。在这个文件中，我们可以定义基础设施所需的一切，例如，DNS、磁盘空间、操作系统等。将所有这些信息保存在一个文件中有助于以编程方式定义我们的基础设施。

*   *定义文档系统和流程:*明确定义系统或流程在我们的基础架构中的作用非常重要。为了实现这一点，记录系统和过程是非常重要的。拥有清晰的文档有助于长期维护基础设施。团队成员可以阅读脚本并遵循文档来进行改进或修复基础设施的问题。

*   *对基础设施文件进行版本控制*:为了维护基础设施的一致性，并建立一个良好的流程，对基础设施的定义文件进行版本控制是非常重要的。通过对文件进行版本控制，我们可以轻松地将基础架构恢复到任何定义的状态。这有助于流程的一致性和基础设施的可用性。在出现致命错误的情况下，为基础结构的文件进行版本控制对于回滚基础结构非常重要。

*   *首先测试基础设施*:我们在一个文件中定义我们的基础设施，并且我们使用一个程序将它放置到位。这意味着我们可以先测试基础设施，然后将其投入生产。例如，测试基础设施，创建一个临时基础设施来测试我们的定义文件。

*   *小改*:对基础设施进行小改总比大改好。基础设施中的一个小变化使得隔离问题的根本原因并修复它变得更加容易。如果我们在基础设施中发布一个大的改变，那么做起来会更加困难，我们必须回滚所有的东西，让基础设施再次工作。

当我们遵循这些实践时，我们可以为我们的基础设施定义一个状态，然后确保我们有这个特定的状态。我们创建被定义为*定义的配置状态*。

### 注意

通过*定义的配置状态*，我们指的是可以在特定的明确定义的状态下观察和发现的基础设施。这可以通过在文件中描述基础设施并在每一步定义基础设施的*状态*来实现。我们还可以*查询*基础设施，以获得特定时刻基础设施的答案。

当我们有一个处于已定义配置状态的基础设施时，我们可以很容易地观察和监控它。因为基础结构是在文件中定义的，所以我们可以定义基础结构每一步的状态，例如，我们可以在更新基础结构的某个特定部分时禁用该警报。这降低了噪音，使警报更有效。

### 作为代码的基础设施架构

当我们想要实现 IaC 时，我们本质上想要设计一个集中的系统来管理我们的基础设施。我们可以使用三种不同的方法来定义基础架构的定义文件:

*   宣言的

*   必要的

*   聪明的

*声明式*方法描述了*应该是什么样的*配置。使用声明性方法，我们定义了基础设施的期望状态。系统执行将基础设施置于我们定义的状态所需的所有操作。

*命令式*方法专注于*配置应该如何*。系统一个接一个地执行操作，将系统移动到定义的状态。

*智能*方法专注于*为什么*基础设施必须具有这种特定的状态和状况。该决策考虑了基础架构所有组件的状态，并分析了基础架构的共同组件的状态。为了配置基础设施，配置工具可以使用两种不同的方法:

*   拉

*   推

这两种方法的区别仅在于中央服务器如何配置客户端。使用 *pull* 方法，客户端询问中央服务器配置状态是什么。通过*推*方法，服务器告诉客户端配置状态是什么。

## 谷歌云平台中的基础设施代码

在 GCP，我们可以使用名为*Google Deployment Manager*(GDM)的工具创建 IaC。这允许我们通过以声明的方式创建 YAML 文件来定义基础架构的所有资源。

我们还可以使用 Python 或 Jinja2 模板来创建可配置的模板文件。例如，我们可以为负载均衡器、自动伸缩和实例组定义一个参数。有了 GDM，我们可以定义一个模板。这可以在我们的部署中重用，当然，也可以存储在存储库中。

GDM 是围绕一些基本组件构建的，我们必须了解这些组件才能有效地使用该工具。这些组件是

*   配置

*   模板

*   资源

*   类型

*   显示

*   部署

### 配置

配置是 YAML 文件，我们在其中定义部署所需的资源列表。这可以是整个基础架构，或者更有可能是我们基础架构的一部分。

要在文件中定义一个资源，我们必须使用语法`resources:`。每个资源必须由三个部分定义:

*   `name`:我们要创建的资源的名称

*   `type`:我们想要创建的资源类型

*   `properties`:为资源定义的参数

清单 8-1 中给出了一个示例资源文件。

```
resources:
- name: gcp-devops-vm
  type: compute.v1.instance
  properties:
    zone: us-central1-a
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp/zones/us-central1-a/machineTypes/f1-micro
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/rhel-6-v20180611
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp/global/networks/default
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
```

`Listing 8-1` Sample Configuration File

### 模板

当我们想要定义一个简单的映像时，这种配置很好，比如前面的清单，但是当我们想要定义一个更复杂的基础设施时，这是不够的。在这种情况下，我们可以创建一个模板。

模板本质上是一个可重用的配置。模板在外部文件中定义，在配置中用作`type`。该模板可以使用类似于 YAML 语法的 Jinja 2.8 语法编写，也可以使用 Python 2.7 编写。清单 8-2 展示了一个静态 Jinja 模板的例子。

```
- name: gcp-jinja-template
  type: compute.v1.instance
  properties:
    zone: us-central1-a
    machineType: zones/us-central1-a/machineTypes/n1-standard-1
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: global/networks/default
```

`Listing 8-2` Example of a Jinja Template

我们可以看到 Jinja 模板类似于一个普通的模板定义。使用 Python 给了我们更多的灵活性。这是因为我们可以使用语言和库来定义我们的模板。Python 中定义的模板示例如下(清单 8-3 )。

```
"""Creates a Compute Engine Instance."""

def GenerateConfig(context):
  """Generate configuration."""

  resources = []
# [START use_basic_template]
  resources.append({
      'name': 'gcp-template',
      'type': 'compute.v1.instance',
      'properties': {
          'zone': 'us-central1-a',
          'machineType': 'zones/us-central1-a/machineTypes/n1-standard-1',
          'disks': [{
              'deviceName': 'boot',
              'type': 'PERSISTENT',
              'boot': True,
              'autoDelete': True,
              'initializeParams': {
                  'sourceImage':
                      'projects/debian-cloud/globimg/debian-8'
              }
          }],
          'networkInterfaces': [{
              'network': 'global/networks/default'
          }]
      }
  })
# [END use_basic_template]
  return {'resources': resources}
```

`Listing 8-3` Python Template Definition

当我们使用 Python 定义模板时，有两个必要的要求:

*   代码必须定义一个名为`GenerateConfiguration`或`generate_configuration`的方法。如果两种方法都使用，编译器会优先考虑`generate_configuration`方法。

*   因为配置是在 YAML 文件中定义的，所以该方法必须返回有效的 YAML 文件。

在前面的代码中，我们简单地通过编写 YAML 文件定义了一个`GenerateConfiguration`方法。还有另一种方法来定义配置。我们可以使用一个 Python 变量，使文件的某些部分动态化(清单 8-4 )。

```
"""Creates a Compute Engine Instance."""

def GenerateConfig(context):
  """Generate configuration."""

  resources = []
# [START use_template_with_variables]
  resources.append({
      'name': 'gcp-' + context.env['deployment'],
      'type': 'compute.v1.instance',
      'properties': {
          'zone': 'us-central1-a',
          'machineType': ".join(['zones/', context.properties['zone'],
                                  '/machineTypes/n1-standard-1']),
          'disks': [{
              'deviceName': 'boot',
              'type': 'PERSISTENT',
              'boot': True,
              'autoDelete': True,
              'initializeParams': {
                  'sourceImage':
                      'projects/debian-cloud/globimg/debian-8'
              }
          }],
          'networkInterfaces': [{
              'network': 'global/networks/default'
          }]
      }

  })
# [END use_template_with_variables]
  return {'resources': resources}
```

`Listing 8-4` The Template Created with Python Variables

在前面的代码中，我们定义了一些变量来使配置更加动态，而不是只创建 YAML 文件。

使用 Python，我们可以很容易地创建一个非常复杂的动态配置，并且我们可以根据环境变量修改配置，例如修改名称。例如，当我们希望根据虚拟机运行的服务器来识别虚拟机时，这非常有用。

当我们定义了模板后，我们可以将它导入到我们的配置文件中。我们可以导入带有扩展名`.py`、`.jinja`或者任何非模板扩展名的模板，比如`.txt`。为了导入文件，我们可以指定文件的路径，如果我们想要指定一个名称，请指定名称。可以导入多个模板，当然，我们可以混合使用模板。例如，可以导入一个 Python 和一个 Jinja 模板(清单 8-5 )。

```
imports:
  - path: /path/to/gcp_template.jinja
  - path: gcp_new_template.py
    name: gcp_infrastructure.py

Listing 8-5Code to Import a Template in the Configuration File
```

当我们导入模板后，我们可以像在配置文件中使用`type`一样使用它(清单 8-6 )。

```
imports:
  - path: /path/to/gcp_template.jinja
resources:
 - name: my_gcp_template
 -type: /path/to/gcp_template.jinja

Listing 8-6Importing and Using a Template
```

可以使用没有配置文件的模板。为此，我们可以使用命令行并直接编译模板。相关命令如清单 8-7 所示。

```
gcloud deployment-manager deployments create my-vm-gcp \
    --template gcp_template.jinja \
    --properties zone:us-central1-b

Listing 8-7How to Invoke the Template by the Command Line
```

### 资源

资源表示单个 API 资源。这个 API 可以由 Google 提供，或者我们可以通过定义一个新的类型来创建我们的资源。例如，谷歌计算引擎就是一种资源。我们可以使用 Jinja 或 Python 模板创建我们的资源。资源是我们创建配置文件时必须定义的基本信息。

### 类型

资源用于定义我们想要做什么，但是类型用于标识资源并允许我们创建部署过程。

类型用于标识资源。有两种类型的资源:

*   *基础类型:*这是一个单一的资源，就像 Google Compute Engine。

*   *复合类型*:这是一个集合或资源。

基本类型本质上是 Google 提供的单一类型的资源，如 Google 计算引擎、基本存储或 SQL。

复合类型包含一个或多个模板。这些模板被预先配置为协同工作，当然，也可以使用 Python 或 Jinja 进行定义。复合类型通常用于定义模板的一部分，可以很容易地重用。例如，我们可以为我们的网络创建一个负载均衡器资源。

### 显示

清单是对我们原始配置的描述。这是只读的，通常用于提供关于部署的尽可能多的信息。我们使用清单来描述资源和配置类型。清单以如下形式返回值(清单 8-8 )。


```
config:
  content: |
    resources:
    - name: gcp-first-vm
      type: compute.v1.instance
      properties:
        zone: us-east1-b
        machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/f1-micro
        disks:
        - deviceName: boot
          type: PERSISTENT
          boot: true
          autoDelete: true
          initializeParams:
            sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-9
        networkInterfaces:
        - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
          accessConfigs:
          - name: External NAT
            type: ONE_TO_ONE_NAT
    - name: gcp-second-vm
      type: compute.v1.instance
      properties:
        zone: us-east1-b
        machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/g1-small
        disks:
        - deviceName: boot
          type: PERSISTENT
          boot: true
          autoDelete: true
          initializeParams:
            sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-9
        networkInterfaces:
        - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
          accessConfigs:
          - name: External NAT
            type: ONE_TO_ONE_NAT
expandedConfig: |
  resources:
  - name: gcp-first-vm
    properties:
      disks:
      - autoDelete: true
        boot: true
        deviceName: boot
        initializeParams:
          sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-9
        type: PERSISTENT
      machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/f1-micro
      networkInterfaces:
      - accessConfigs:
        - name: External NAT
          type: ONE_TO_ONE_NAT
        network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      zone: us-east1-b
    type: compute.v1.instance
  - name: gcp-second-vm
    properties:
      disks:
      - autoDelete: true
        boot: true
        deviceName: boot
        initializeParams:
          sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-9
        type: PERSISTENT
      machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/g1-small
      networkInterfaces:
      - accessConfigs:
        - name: External NAT
          type: ONE_TO_ONE_NAT
        network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      zone: us-east1-b
    type: compute.v1.instance
id: '2742029496220147117'
insertTime: '2018-08-16T13:49:06.882-07:00'
layout: |
  resources:
  - name: gcp-first-vm
    type: compute.v1.instance
  - name: gcp-second-vm
    type: compute.v1.instance
name: manifest-1534452546871
selfLink: https://www.googleapis.com/deploymentmanager/v2/projects/practicaldevopsgcp-197023/global/deployments/gcp-vm-deployment/manifests/manifest-1534452546871
```

Listing 8-8: Example of a Manifest

我们可以看到清单描述了在我们的部署中实际定义和安装的所有资源。

### 部署

部署是部署和管理的资源的集合。我们可以使用配置文件和命令行来创建部署。执行部署的命令如清单 8-9 所示。

```
gcloud deployment-manager deployments create gcp-first-deployment \
    --config gcp-vm.yaml
```

Listing 8-9: Command for Creating a New Deployment in GCP

要定义配置文件，我们必须使用`--config`选项，后跟配置文件的名称。当部署完成时，我们可以通过使用以下命令(清单 8-10 )来查看部署是否正确配置:

```
gcloud deployment-manager deployments describe gcp-first-deployment
```

Listing 8-10: Command to Describe the Deployment

## 从谷歌云部署管理器开始

到目前为止，您已经看到了 Google Cloud Deployment Manager 的基本概念。至此，我们可以开始定义自己的 IaC 了。

如您所知，我们可以通过创建配置文件来定义我们的基础架构，并且可以通过命令行来创建部署。这实质上是在我们的基础设施中部署我们的资源。第一步是定义我们的配置文件。首先，我们用 Debian 映像创建一个简单的虚拟映像。该文件如清单 8-11 所示。


```
resources:
- type: compute.v1.instance
  name: gcp-first-configuration-vm
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-central1-f/machineTypes/f1-micro
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-9
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
```

Listing 8-11 The First Configuration File for Our Google Cloud

### 注意

当我们创建基础设施时，我们可以为我们的 VM 指明系列，如前面的代码所示。我们可以在这里找到我们操作系统的所有系列: [`https://cloud.google.com/compute/docs/images#os-compute-support`](https://cloud.google.com/compute/docs/images#os-compute-support) 。

在这个配置文件中，我们指出了定义我们的虚拟机所必需的一些信息。我们定义了一个`zone`，在我们的例子中是`us-east1-b`；一个`machineType`，在我们这里是`f1-micro`；启动盘；和一个随机的 IP 地址。这些值是识别和部署我们的虚拟机所必需的。我们现在必须部署我们的基础设施。为此，我们必须使用命令行。我们用于部署的命令是

```
gcloud deployment-manager deployments create gcp-first-deployment --config gcp_vm.yaml
```

### 注意

YAML 文件是一个空间敏感文件。在这本书出版的时候，一些映像可能已经被删除。因此，建议您从与本书相关的 Git 下载该文件。

该命令实质上就是我们描述的创建新部署的内容。我们现在可以在 Google Cloud 控制台中构建或导入文件并运行它。它部署我们的资源并显示操作的结果(清单 8-12 )。

```
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud deployment-manager deployments create gcp-first-deployment --config gcp_vm.yaml
The fingerprint of the deployment is 4Sb9EZuc2qx92SWmbnmLig==
Waiting for create [operation-1534453555625-57393cf1b7c2b-27da25f9-d094a48e]...done.
Create operation operation-1534453555625-57393cf1b7c2b-27da25f9-d094a48e completed successfully.
NAME                        TYPE                 STATE      ERRORS   INTENT
gcp-first-configuration-vm  compute.v1.instance  COMPLETED  []
```

Listing 8-12 Result of the Google Deployment of Our Resource

我们现在已经成功完成了第一部分基础设施的安装。我们可以看到我们新的基础设施的细节，并且可以描述它。我们必须用来描述基础设施的命令是

```
gcloud deployment-manager deployments describe gcp-first-deployment
```

这个命令返回关于我们部署的详细信息(清单 8-13 )。

```
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud deployment-manager deployments describe gcp-first-deployment
---
fingerprint: 4Sb9EZuc2qx92SWmbnmLig==
id: '4465263803798936028'
insertTime: '2018-08-16T14:05:55.750-07:00'
manifest: manifest-1534453555753
name: gcp-first-deployment
operation:
  endTime: '2018-08-16T14:06:14.117-07:00'
  name: operation-1534453555625-57393cf1b7c2b-27da25f9-d094a48e
  operationType: insert
  progress: 100
  startTime: '2018-08-16T14:05:56.070-07:00'
  status: DONE
  user: pierluigi.riti@gmail.com
NAME                        TYPE                 STATE      INTENT
gcp-first-configuration-vm  compute.v1.instance  COMPLETED
```

Listing 8-13 Command Used to Describe the Deployment

这个命令告诉我们，我们的 VM 已经创建好了，可以使用了。如果我们转到计算引擎并连接到它，我们可以通过计算引擎页面直接检查并连接到虚拟机(图 8-1 )。

![img/464715_1_En_8_Fig1_HTML.jpg](img/464715_1_En_8_Fig1_HTML.jpg)

图 8-1 计算引擎页面，显示了我们的第一个配置

因为我们使用 GDM 创建了基础设施，所以我们也可以使用 GDM 页面检查配置。我们可以在工具菜单下找到资源(图 8-2 )。

![img/464715_1_En_8_Fig2_HTML.jpg](img/464715_1_En_8_Fig2_HTML.jpg)

图 8-2 “部署管理器”页面

现在我们可以看到代码定义了我们的第一个基础设施。为了完成生命周期，我们必须学会如何摧毁基础设施。我们用来摧毁基础设施的命令是

```
gcloud deployment-manager deployments delete gcp-first-deployment
```

这显示了一个关于删除我们的基础结构的确认问题。我们可以按 y 确认操作。这将删除我们的基础结构。该操作可能需要几分钟才能完成。结果是一条消息通知我们基础设施已经被删除(清单 8-14 )。

```
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud deployment-manager deployments delete gcp-first-deployment
The following deployments will be deleted:
- gcp-first-deployment
Do you want to continue (y/N)?  y
Waiting for delete [operation-1534453886807-57393e2d8ebd8-e48703b3-d3b921ed]...done.
Delete operation operation-1534453886807-57393e2d8ebd8-e48703b3-d3b921ed completed successfully.
```

Listing 8-14 Command to Delete an Infrastructure

您已经学习了如何创建基本的 IaC，但是我们的示例非常简单。真正的基础设施比简单的虚拟机更复杂。让我们把注意力转向如何创建更复杂的基础设施，更重要的是，如何使用模板来定义我们的基础设施。

## 升级我们的基础设施

当我们定义基础架构时，我们并不只有一台虚拟机。我们的基础设施可以有多个单一资源。例如，我们可以拥有不同的虚拟机、负载均衡器等。在上一节中，您定义了一个只有一个虚拟机的配置文件。现在，您将看到如何使用我们的示例创建一个包含多个资源的配置文件。假设我们想要为我们的基础架构创建两个简单的虚拟机。为此，我们将另一个虚拟机添加到前面的虚拟机中。其文件如下（列表 8-15）。

```yaml
resources:
- name: gcp-first-vm
  type: compute.v1.instance
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/f1-micro
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
- name: gcp-second-vm
  type: compute.v1.instance
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/g1-small
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
```

Listing 8-15 The Configuration File with Two Different VMs

在这个文件中，我们创建了另一个不同大小的虚拟机。为了创建一个新资源，在本例中是一个虚拟机，我们可以向我们的部署添加另一个`resource`。在我们的案例中，我们从

```yaml
- name: gcp-second-vm
  type: compute.v1.instance
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/g1-small
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/global/networks/default
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
```

您可以看到，我们重新开始了一个新的部分来定义一个新的资源。我们不必重新打开另一个资源部分。这是因为，在一个资源下，我们可以拥有多个单一资源。我们现在可以部署我们的资源，查看在系统上创建的两个实例。部署的命令是

```bash
gcloud deployment-manager deployments create gcp-second-deployment --config gcp-two-vm.yaml
```

结果显示了两个虚拟机的状态（列表 8-16）。

```
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud deployment-manager deployments create gcp-vm-deployment --config gcp-two-vm.yaml

The fingerprint of the deployment is tReLCx9Y7aa7QzguA54V2Q==
Waiting for create [operation-1534452546303-5739392f27419-af9ff154-2b46debe]...done.
Create operation operation-1534452546303-5739392f27419-af9ff154-2b46debe completed successfully.
NAME           TYPE                      STATE      ERRORS  INTENT
gcp-first-vm   compute.v1.instance       COMPLETED  []
gcp-second-vm  compute.v1.instance       COMPLETED  []
```

Listing 8-16 Result When We Deploy Both VM Images

### 扩展和定制我们的部署

您已经学习了如何用一两个资源创建一个简单的配置文件。这很好，但仍不足以创建我们的部署。当我们在配置文件中创建多个资源时，我们可能会遇到与资源之间的依赖关系相关的问题，例如，当我们使用我们创建的第一个网络时。默认情况下，GDM 并行创建所有资源，这意味着我们不确定在需要时资源是否到位。

GDM 帮助我们定义使用资源的顺序。我们可以为资源创建一个层次结构，由 GDM 决定安装资源的顺序和并行度。我们不能推动部署的顺序，但是我们可以以动态的方式定义类型的依赖关系。我们可以通过定义一个引用来实现。

该引用用于强制 Deployment Manager 依赖于依赖项，然后仅当所有依赖项都可用时才创建特定的资源。在我们的部署中使用引用为我们提供了一些优势。

*   我们可以给部署经理一个命令来解析资源。例如，想象一下，我们必须创建一个连接了网络的虚拟机。部署管理器首先创建网络，然后在网络可用时创建虚拟机。

*   我们可以使用引用来自引用配置的内部资源。我们可以用一个`selfLink`来表示内部资源。例如，我们可以添加对特定 IP 网络的引用，并使用它来定义我们的网络

可以使用以下语法在我们的配置文件中指明资源

```
$(ref.RESOURCE_NAME.PROPERTY)
```

假设我们想为之前的虚拟机指定一系列 IP 地址。为此，我们首先必须在配置文件中创建资源，然后将我们的 VM 引用到这个新资源。要创建网络资源，我们首先必须将其添加到配置文件的末尾。我们添加的是

```yaml
- name: gcp-network
  type: compute.v1.network
  properties:
    IPv4Range: 10.10.0.1/16
```

既然我们已经创建了新的网络资源，我们需要连接我们之前的配置文件上的网络接口，并用下面的代码更新它（清单 8-17）。

```
networkInterfaces:
- network: $(ref.gcp-network.selfLink)
```

How we can see we use the reference for use the previous configuration network we had created, the final file is like that:

```yaml
resources:
- name: gcp-first-vm
  type: compute.v1.instance
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/f1-micro
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: $(ref.gcp-network.selfLink)
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
- name: gcp-second-vm
  type: compute.v1.instance
  properties:
    zone: us-east1-b
    machineType: https://www.googleapis.com/compute/v1/projects/practicaldevopsgcp-197023/zones/us-east1-b/machineTypes/g1-small
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/globimg/debian-8
    networkInterfaces:
    - network: $(ref.gcp-network.selfLink)
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
- name: gcp-network
  type: compute.v1.network
  properties:
    IPv4Range: 10.10.0.1/16
```

Listing 8-17 Configuration File with the Two VMs and the Network Configuration

我们现在尝试新的配置文件。部署配置文件的命令是

```
gcloud deployment-manager deployments create gcp-two-vm-network --config gcp-two-vm-network.yaml
```

操作结果如清单 8-18 所示。

```
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud deployment-manager deployments create gcp-two-vm-network --config gcp-two-vm-network.yaml
The fingerprint of the deployment is FTlZdQbTWsmDfmCGHfbZZQ==
Waiting for create [operation-1534455595680-5739448b44101-0e70d587-5dc88e00]...done.
Create operation operation-1534455595680-5739448b44101-0e70d587-5dc88e00 completed successfully.
NAME                TYPE                 STATE      ERRORS  INTENT
gcp-first-vm        compute.v1.instance  COMPLETED  []
gcp-network         compute.v1.network   COMPLETED  []
gcp-second-vm       compute.v1.instance  COMPLETED  []
```

Listing 8-18 Resource Created with the Network Reference

我们可以看到，分配给虚拟机的新 IP 只是打开 Google Cloud 控制台，然后转到 Google Compute Engine 部分。这表示实例和分配的新 IP(见图 8-3 )。

![img/464715_1_En_8_Fig3_HTML.jpg](img/464715_1_En_8_Fig3_HTML.jpg)

图 8-3 地址由新网络资源分配的两个虚拟机映像

新的内部 IP 现在是我们先前在网络中定义的系列之一。因为我们已经定义了资源，所以虚拟机和网络只在一个配置文件中。如果我们转到部署管理器页面，我们只会看到一个配置(图 8-4 )。

![img/464715_1_En_8_Fig4_HTML.jpg](img/464715_1_En_8_Fig4_HTML.jpg)

图 8-4 部署管理器页面，显示新的配置文件

现在我们可以看到只有一个部署文件，但是在其中，我们可以创建多个资源。这有助于我们构建基础设施。我们可以创建多个配置文件，并在其中部署不同的资源。我们现在可以清理环境，并学习如何使用 Python 构建一个模板来创建更动态的配置。要清理环境，我们可以使用以下命令:

```
gcloud deployment-manager deployments delete gcp-two-vm-network
```

### 为我们的部署创建模板

有了 GDM，使用一个简单的配置文件就可以很容易地创建 IaC。我们可以使用引用来管理跨资源的依赖关系，但是如果我们想要有更大的灵活性，我们必须使用模板。

使用模板给了我们使用编程语言定义和创建资源的灵活性。模板是使用 Jinja 语法或 Python 语言编写的独立文件。在我们的例子中，我们使用 Python 语言。我们要做的是使用 Python 语法重新创建我们为两个网络虚拟机开发的配置文件。当我们定义一个 Python 模板时，我们必须遵守两个简单的规则。

*   我们必须定义一个`GenerateConfig()`或`generate_config()`文件。在我们定义两者的情况下，Python 使用了`generate_config()`。

*   我们必须返回一个有效的 YAML 文件。

当我们使用模板进行配置时，我们可以创建一个模块，我们可以重用它来定义代码片段。我们可以使用模板来定义我们在配置中使用的资源。

为了展示如何在一个单独的文件中创建一个定义两个虚拟机的模板，第一个文件类似于清单 8-19 。

```
COMPUTE_URL_BASE = 'https://www.googleapis.com/compute/v1/'

def GenerateConfig(unused_context):
  """Creates the first virtual machine."""

  resources = [{
      'name': 'gcp-first-template',
      'type': 'compute.v1.instance',
      'properties': {
          'zone': 'us-east1-b',
          'machineType': ".join([COMPUTE_URL_BASE, 'projects/practicaldevopsgcp-197023',
                                  '/zones/us-east1-b/',
                                  'machineTypes/f1-micro']),
          'disks': [{
              'deviceName': 'boot',
              'type': 'PERSISTENT',
              'boot': True,
              'autoDelete': True,
              'initializeParams': {
                  'sourceImage': ".join([COMPUTE_URL_BASE, 'projects/',
                                          'debian-cloud/global/',
                                          'images/family/debian-8'])
              }
          }],
          'networkInterfaces': [{
              'network': '$(ref.a-new-network.selfLink)',
              'accessConfigs': [{
                  'name': 'External NAT',
                  'type': 'ONE_TO_ONE_NAT'
              }]
          }]
      }
  }]
  return {'resources': resources}
```

`Listing 8-19A Template Resource Created with Python`

Python 代码在方法`GenerateConfiguration()`中为我们想要定义的资源定义了 YAML 文件。这段代码中有趣的部分是这一行

```
'network': '$(ref.a-new-network.selfLink)',
```

我们本质上使用一个引用来定义模板中的配置文件。这开始揭示模板的真正力量。

模板本质上是一段我们可以重用的配置代码。当我们使用模板时，我们的配置文件导入模板，然后用它来定义资源。例如，这允许我们创建一个通用组件，如 VM、负载均衡器、Docker 配置等。，并在整个项目中重用它。

因为文件保存在 Python 文件中，所以可以很容易地在我们的代码库中保存和版本化。我们可以定义基础设施的不同版本，发布我们需要的版本，当然，也可以回滚基础设施。为了测试，我们现在可以使用一个虚拟机，我们可以为我们的配置文件创建第一个版本，看起来像清单 8-20 。

```
imports:
- path: gcp-first-template.py

resources:
- name: gcp-vm-1
  type: gcp-first-template.py
- name: gcp-network
  type: compute.v1.network
  properties:
    IPv4Range: 10.10.0.1/16
```

`Listing 8-20The First Version of Our Configuration File Using the Template`

在这种情况下创建的配置文件非常紧凑，易于阅读。配置文件首先导入模板。这是通过`imports`部分完成的。

```
imports:
- path: gcp-first-template.py
```

在导入项下，我们标明了`path`。这表明了我们想要在配置文件中导入的文件的路径。导入文件后，我们可以在`resources`部分使用它。与任何其他资源一样，我们定义了资源的名称和`type`。在本例中，类型是我们之前导入的模板文件。

```
- name: gcp-vm-1
  type: gcp-first-template.py
```

这一行定义并使用了我们的模板。我们可以在配置文件中定义任意多的模板。这些可以用来定义非常复杂的配置文件，并重用我们之前定义的资源。

该文件使用模板文件中定义的资源。这并没有更好的可重用性，因为我们为所有的资源赋予了相同的类型。对于一个完整的可重用模板，我们必须将其模块化。我们可以通过使用模板中的环境变量来做到这一点。

### 用环境变量定义模板

使用环境变量，我们可以创建一个模板，我们可以跨区域、区域和项目重用它。环境变量在配置文件中定义，然后可以针对我们想要创建的特定项目进行个性化设置。我们可以在模板中使用下面的代码引用一个环境变量:`context.properties["property-name"]`。如果我们想在配置文件中定义属性，我们可以使用`context.env["environment name"]`，以防我们想使用 Google Cloud 的环境变量。我们现在可以改变我们之前的模板，为我们的资源定义一个环境变量(清单 8-21 )。

```
def GenerateConfig(context):
  """Creates the virtual machine with environment variables."""

  resources = [{
      'name': context.env['name'],
      'type': 'compute.v1.instance',
      'properties': {
          'zone': context.properties['zone'],
          'machineType': ".join(['https://www.googleapis.com/compute/v1/',
                                  'projects/practicaldevopsgcp-197023/zones/',
                                  context.properties['zone'], '/machineTypes/',
                                  context.properties['machineType']]),
          'disks': [{
              'deviceName': 'boot',
              'type': 'PERSISTENT',
              'boot': True,
              'autoDelete': True,
              'initializeParams': {
                  'sourceImage': ".join(['https://www.googleapis.com/compute/v1/', 'projects/',
                                          'debian-cloud/global/',
                                          'images/family/debian-8'])
              }
          }],
          'networkInterfaces': [{
              'network': '$(ref.' + context.properties['network']
                         + '.selfLink)',
              'accessConfigs': [{
                  'name': 'External NAT',
                  'type': 'ONE_TO_ONE_NAT'
              }]
          }]
      }
  }]
  return {'resources': resources}
```

**Listing 8-21** Adding an Environment Variable to the Template

在此模板中，我们添加了以下环境变量:

*   `context.properties['network']`
*   `context.properties['zone']`
*   `context.properties['machineType']`

这些变量用于在我们的模板中创建一个不同的值。在这种情况下，不同的值使我们能够使用不同的机器类型和不同的网络在不同的区域中部署资源。我们需要修改配置文件，以使用环境变量。在配置文件中，我们必须添加变量，并定义我们想要分配给它的值。新的配置文件如清单 8-22 所示。

```python
COMPUTE_URL_BASE = 'https://www.googleapis.com/compute/v1/'

def GenerateConfig(context):
  """Creates the virtual machine with environment variables."""

  resources = [{
      'name': context.env['name'],
      'type': 'compute.v1.instance',
      'properties': {
          'zone': context.properties['zone'],
          'machineType': ".join([COMPUTE_URL_BASE, 'projects/',
                                  context.env['project'], '/zones/',
                                  context.properties['zone'], '/machineTypes/',
                                  context.properties['machineType']]),
          'disks': [{
              'deviceName': 'boot',
              'type': 'PERSISTENT',
              'boot': True,
              'autoDelete': True,
              'initializeParams': {
                  'sourceImage': ".join([COMPUTE_URL_BASE, 'projects/',
                                          'debian-cloud/global/',
                                          'images/family/debian-8'])
              }
          }],
          'networkInterfaces': [{
              'network': '$(ref.' + context.properties['network']
                         + '.selfLink)',
              'accessConfigs': [{
                  'name': 'External NAT',
                  'type': 'ONE_TO_ONE_NAT'
              }]
          }]
      }
  }]
  return {'resources': resources}
```

**Listing 8-22** New Template with the Environment and Properties Files Defined in the Context

我们需要更新配置文件，以便将新变量发送到模板文件。新的配置文件如清单 8-23 所示。

```yaml
imports:
- path: gcp-first-template.py

resources:
- name: gcp-vm-1
  type: gcp-first-template.py
- name: gcp-network
  type: compute.v1.network
  properties:
    machineType: f1-micro # Sets the 'machineType' template property
    zone: us-east1-b # Sets the 'zone' template property
    network: gcp-network # Sets the 'network' template property
    IPv4Range: 10.10.0.1/16
```

**Listing 8-23** New Configuration File Created

我们可以使用相同的命令来部署资源。使用环境和属性变量有助于定义一个完全可重用的模板。我们可以定义我们的变量，并在区域、地区以及项目中重用它。

## 结论

在本章中，我们看到了如何使用 GDM 来定义 IaC。GDM 是一个使用定义文件创建基础设施的非常强大的工具。使用一个文件来定义我们的基础设施允许我们的基础设施版本化。在 GDM，我们可以使用模板定义基础架构。模板是一段可重用的代码，它定义了基础设施的资源。模板可以模块化，增加一些环境和属性值。属性值在配置文件中定义。相反，环境变量直接从 GCP 获得。IaC 是 DevOps 最重要的实践之一，为了定义、开发和维护我们的基础设施，学习它是至关重要的。