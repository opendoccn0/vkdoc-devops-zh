# 九、GCP 的认证和访问管理

今天，识别用户对于保证我们应用的正确隐私级别是很重要的。在这种背景下，身份和访问管理(IAM)变得越来越重要。谷歌云平台(GCP)为定义我们的 IAM 和保证我们资源的隐私需求提供了一个很好的解决方案。

## 什么是身份和访问管理？

IAM 是一个框架，用于识别用户并只允许授权用户访问资源。IAM 是一个总括术语，用来描述一组定义用户访问级别的软件和规则。通过 IAM，我们定义了每个用户的访问级别。

用户可以是客户，在这种情况下，我们可以谈论客户身份管理(CIM)。对于雇主，我们谈论雇主身份管理(EIM)。IAM、CIM 和 EIM 都有相同的核心目标:唯一地识别用户并确保用户就是他/她。

当我们想到 IAM 框架时，我们必须考虑两个主要组件:

*   软件

*   管理

从 IT 的角度来看，软件是我们放置框架所需的所有工具。治理是我们定义的授权用户访问特定资源的规则。

当我们建立一个新的 IAM 框架时，是因为我们想要实现一些特定的目标。IAM 系统用于*识别*用户，然后*在系统上认证*用户。基于定义治理的规则，我们可以确定允许用户使用哪些 IT 资源。这为用户创建了一个*数字实体*。

### 定义数字实体

每天，我们都会了解到新的网络欺诈或网络攻击。这提出了一些关键的必要条件。我们必须确定了解我们交往的人。仅使用电子邮件地址和密码来识别用户是不够的，因为黑客可以窃取这些信息并伪造登录。

当我们创建一个数字实体时，我们想要确定我们的用户到底是谁。为此，我们直接从浏览器或手机收集一组数字实体。我们使用所有这些数据来识别用户。在收集了所有数据之后，当用户尝试一个动作时，例如新的登录，系统使用特定的收敛模式将旧数据与新数据进行比较。这将检查共同点，并使用特定的风险模式(例如基于风险的身份验证(RBA ))返回一个数字。该号码用于唯一识别用户。

当我们创建一个数字实体时，我们将该实体与一个或多个身份属性相关联。这些属性与实体相关联。例如，这可能包括医疗数据、电子邮件、电话号码、用户名、银行交易等。所有这些数据都是在我们每次使用数字实体时收集和增长的。算法使用所有这些交易来识别用户。例如，想象一下，我们只有来自同一浏览器、同一时间和同一地点的网上银行交易。如果我们改变一次浏览器、时间和地点，系统可以*挑战*我们，例如，要求我们引入另一个代码或回答一些安全问题。质询用户的一个基本示例是 2FA，即双因素身份认证。当我们使用谷歌认证器访问脸书等网站时，系统会要求我们在密码后输入另一个代码。这用于验证我们的身份，并允许我们访问网站。

### 数字身份的重要性

今天，几乎每个人都有数字生活——电子邮件、社交媒体账户、智能手机，可能还有网上银行账户。所有这些定义了我们的“数字生活”，在这种生活中，我们只能通过电子邮件和密码来识别。但是这些真的足以让我们认出自己吗？

仅在美国，在过去的三年中，身份盗窃的发生率迅速增加。标枪战略与研究公司(Javelin Strategy & Research)进行的一项研究显示，自 2012 年以来，近 6000 万美国公民成为身份盗窃的受害者，总计超过 1000 亿美元被盗，而在 2017 年，美国身份盗窃受害者人数上升至 1670 万。

### 注意

完整的报告可在 [`www.javelinstrategy.com/coverage-area/2018-identity-fraud-fraud-enters-new-era-complexity#`](https://www.javelinstrategy.com/coverage-area/2018-identity-fraud-fraud-enters-new-era-complexity%2523) 获得。

根据思科进行的研究，到 2021 年，每个人平均将有四台设备连接到网络。这个数字表明了为什么数字身份将变得越来越重要。

如果我们想一想我们每天都在做什么，我们可以估计在日常活动中我们通过网络(主要是互联网)移动了多少数据。例子可能包括使用谷歌地图寻找更快或替代的工作路线，或者使用信用卡在我们最喜欢的咖啡店购买冰镇星冰乐，或者只是在我们的智能手机上查看电子邮件。对于这些基本活动，我们通过网络移动大量数据。所有这些数据形成了一个与我们的数字生活相连的“实体”，因为它识别了我们的品味、位置和银行细节。

在这种情况下，定义安全的数字身份至关重要。这是因为当我们进行交易时，交易者必须确信我们是我们应该成为的人。

现在我们知道，数字实体是定义我们的一组属性。每次我们点一杯冰镇星冰乐，登录我们的电子邮件账户，或者在我们喜欢的社交媒体网站上发帖，我们都在为我们的数字生活增加一个实体，这增加了我们的数字实体。我们的数字实体本质上类似于我们的 DNA。当我们考虑开发云应用时，我们必须制定一套规则来唯一地识别用户并保护他/她的数字实体。

## IAM 和数字实体

IAM 在定义和保护数字实体方面起着非常重要的作用。IAM 系统可以包含四个基本功能:

*   纯粹的认同

*   用户访问

*   批准

*   联合识别

这四个功能涵盖了 IAM 的各个方面。定义我们的数字实体的第一个也是最重要的功能是*纯粹的识别。*这可以使用小型公理集合来构建，这些公理集合了所有的东西来定义用户的唯一身份。因为我们可以无限制地定义用户，所以我们定义了一个“纯身份”因为没有约束，所以没有为特定系统专门定义用户。当我们定义一个纯粹的身份时，我们实质上定义了一组用于新的数字实体的属性。

我们可以从图 9-1 中看到我们如何创建我们的数字实体。我们可以看到我们的身份如何对应于特定用户的数字实体。当我们识别出用户后，我们可以对不同的帐户使用相同的数字身份，例如邮件帐户、银行帐户等。我们可以看到，我们的身份是使用不同的*属性*构建的。这些属性用于唯一识别我们。特别是，如果我们考虑 RBA 系统，属性为我们提供了唯一标识用户的代码。

![img/464715_1_En_9_Fig1_HTML.png](img/464715_1_En_9_Fig1_HTML.png)

图 9-1

我们如何定义和创建我们的数字身份

### 注意

*基于风险的认证*是非静态认证系统。通过这种类型的身份验证，系统会收集用户的特定信息，并为每条信息分配一个“权重”基于每个属性的权重，系统决定是否允许用户进入系统。我们可以看到这一决定的结果，例如，当我们试图从另一个国家登录时，谷歌或我们的银行要求我们回答安全问题。

IAM 系统的另一个功能是*用户访问*。用户访问将特定用户连接到他/她的数字实体。我们使用纯身份来定义用户是否可以访问系统。在访问时，我们创建一个数字实体，在整个系统中使用。

用户访问涉及 IAM 系统的另一个功能:*授权*。当我们谈到授权时，我们必须考虑系统中允许用户访问的所有操作、组和资源。

IAM 系统的最后一个功能是*联合识别*。联合身份通常被称为单点登录(SSO)。当我们想到联合识别时，我们使用我们的数字实体来访问我们系统的外部资源。这意味着我们使用我们的数字实体无需输入密码。

IAM 系统是为管理用户而生的。这意味着我们可以创建、删除和更新用户的身份。这些功能创建了一个实体，并允许用户在系统上执行操作。IAM 系统的主要组件和功能包括

*   证明

*   批准

*   角色

所有这些操作和功能都由 IAM 连接和管理。我们的数字实体成为我们的数字 DNA，这是一种独特的品质，允许我们在系统内移动和导航。

### 证明

*认证*是 IAM 系统的第一步。身份验证是我们识别实体并验证它声称是什么/谁的阶段。当用户尝试进入系统(例如，输入用户名和密码)时，系统会对用户进行身份验证。在这个阶段，我们定义我们的数字实体。

### 批准

授权是每个 IAM 系统的第二步。授权是我们定义数字实体可以做什么的阶段。这是在每个特定应用的上下文中定义的。例如，用户可以被授权运行财务报告，但不能修改它。授权由一组规则定义。这些规则定义了我们的实体被允许做什么。

### 角色

*角色*是定义用户被授权做什么的基础。角色是一组组和操作。角色用于集中管理用户执行的操作。每个实体都有一些附属的角色，这定义了实体有权执行或访问的操作或组。

## 谷歌云平台中的 IAM

如果我们想要一个有效的 IAM，那么在云中拥有一个正确定义的 IAM 是必不可少的。这是因为应用的性质。在云中，我们让所有用户访问相同的数据库和相同的共享资源。在这种情况下，为资源定义正确的粒度对于定义对资源的访问是至关重要的。

GCP 提供了一个非常简单和先进的系统来管理 IAM。有可能有非常精细的粒度，这允许管理员描述云中和 Google 生态系统中资源的个性化访问。有了 GCP，就有可能定义一个 IAM，让我们管理*谁*拥有*什么*访问*哪个*资源的身份，角色。Google Cloud IAM 允许我们向特定的*成员*授予访问权限，为每个成员分配一个或多个角色。分配的成员和角色用于回答 IAM 的三个问题:

*   谁

*   什么

*   哪个

Google IAM 的成员可以是以下类型之一:

*   谷歌账户

*   服务帐户

*   谷歌集团

*   g 套件域

*   云身份域

*谷歌账户*可以由任何拥有与谷歌账户相关的电子邮件地址的成员组成。它可以是与`google.com`或任何其他域相关联的身份。这包括开发人员、管理员或任何其他与 GCP 交互的人。

第二个成员是服务帐户。这本质上是一个属于特定应用的帐户。它用于代替用户调用 API。我们可以根据需要创建任意多的服务帐户。这些用于对不同的应用进行逻辑分段。

*Google Group* 是 Google 账户和服务账户的命名集合。每个组都有一个唯一的电子邮件标识。Google Group 允许我们创建一个组，并将多个用户关联到该组。通过组，管理员可以同时将一个角色与多个用户相关联。

G 套件域是所有谷歌账户的分组。这代表一个组织的互联网域名。当我们创建一个 G Suite 域时，我们可以根据需要在域中创建任意多的用户。这是根据特定角色对用户进行分组的一种便捷方式。

最后的成员是*云身份域*。这代表了一个虚拟的用户组。与 G Suite 域一样，我们可以使用这个组轻松地向一组人授予访问权限。

除了前面的成员，我们还有一些特殊的标识符。这些用于表示与 Google 帐户连接的用户。这些标识符是:

*   这是一个特殊的标识符，代表通过 Google 帐户或服务帐户认证的任何人。这个标识符并不代表所有的匿名用户或未经验证的用户。

*   `allUsers`:这是一个特殊的标识符，用于对所有用户进行分组，无论是否经过验证。一些 GCP API 限制标识符为`allUsers`的用户访问。在这种情况下，用户组只需要经过身份验证的用户。

当 Google IAM 必须对用户进行身份验证时，它会根据一组特定的规则来指示允许用户执行什么操作。这些规则基本上由三个要素组成:

*   资源

*   许可

*   角色

*资源*用于授予对特定 GCP 资源的访问权限。这些例子包括项目、计算引擎和云存储。通常，当我们给一个项目分配一个权限时，该项目下的所有资源都具有相同的权限。有些资源是不同的，例如，云发布/订阅。在这种情况下，我们使用更详细的粒度为发布者而不是订阅者分配不同的权限。

我们必须牢记的一个重要概念是*权限*。这定义了允许用户在特定资源中执行什么操作。在云 IAM 中，我们可以使用以下语法定义权限:

```
<service>.<resource>.<verb>
```

例如，`pubsub.subscription.consume`，当我们定义一个权限时，通常(但不总是)与 1:1 REST 方法相关联。这意味着，通常情况下，每个 GCP 服务都会暴露给 REST 服务，而 REST 服务本身也会被暴露。

GCP IAM 中定义的最后一个元素是*角色*。角色是权限的集合。在 GCP IAM 中，我们可以将权限直接分配给用户，但是我们也可以将角色分配给特定的用户，然后定义分配给该角色的所有权限集。

在 Google IAM 中，有三种主要的角色类型:

*   原始角色

*   预定义角色

*   自定义角色

*原始角色*是 GCP 现在的历史角色。他们是

*   物主

*   编者ˌ编辑

*   电视观众

这些角色在引入 Google Cloud IAM 之前就已经存在，并且是同心的。所有者角色包括编辑者和查看者角色。表 9-1 中总结了基本角色及其相关权限。

表 9-1

*IAM 中的三种角色类型*

| **角色名称** | **角色头衔** | **权限** |
| --- | --- | --- |
| `roles/viewer` | 电视观众 | 此角色允许用户只读操作，但不修改现有数据。 |
| `roles/editor` | 编者ˌ编辑 | 该角色拥有所有查看者权限，以及修改数据状态的权限。 |
| `roles/owner` | 物主 | 该角色还具有编辑权限。此外，它还可以执行以下操作:管理角色和权限设置开单项目 |

另一类角色是*预定义角色*。这些扩展了基本角色，并允许我们为特定的服务功能创建更精细的粒度。通过预定义的角色，我们可以将特定于用户的角色分配给特定的应用。一个用户可以被分配多个角色。预定义的角色允许我们为 GCP 的所有项目创建角色，例如:

*   项目

*   应用引擎

*   BigQuery(大查询)

*   云大表

*   云计费

*   云数据流

*   云数据探测器

*   云数据存储

*   安静点

对于每个项目，我们可以定义一组特定的角色。例如，这允许用户拥有 Kubernetes 引擎的管理员角色和计算引擎的查看者角色。

我们可以在 GCP IAM 上定义的最后一种角色是*自定义角色*。这包括我们根据我们的系统定义的所有角色。当我们创建一个自定义角色时，我们可以混合一个或多个角色，或者从一个角色获得特定的权限并将其与另一个角色混合。当我们创建一个定制角色时，我们定义了一个新的特定角色，它被设计来满足我们的治理需求。

### 注意

自定义角色非常强大，但需要注意。首先，我们必须确保我们想要创建的角色可以应用到我们想要与之关联的对象。并非所有对象都具有相同类型的权限。这是因为并非所有的对象都是相同的。您将在本章的后面看到如何创建自定义角色。

## 谷歌 IAM 策略

首先，要了解如何在 GCP 创建角色，我们必须了解 IAM 策略是如何工作的。要创建一个新角色，我们必须阐明一个 *IAM 策略*。这是用于定义谁拥有什么类型的访问权限的语句集合。策略连接到资源，用于控制对资源的访问。

图 9-2 中的图表显示了 Google IAM 的结构。Google 中的每个 IAM 都由 IAM 策略对象表示。该对象由绑定列表创建。每个绑定都是成员及其相关角色的列表。清单 9-1 中显示了一个 IAM 策略的示例。

![img/464715_1_En_9_Fig2_HTML.jpg](img/464715_1_En_9_Fig2_HTML.jpg)

图 9-2

Google IAM 结构

```
{
  "bindings": [
    {
      "role": "roles/storage.objectAdmin",
      "members": [
        "user:cgpdevops@devops.com",
        "serviceAccount:my-other-app@appspot.gserviceaccount.com",
        "group:admin@devops.com",
        "domain:gcpdevops.com"
      ]
    },
    {
      "role": "roles/storage.objectViewer",
      "members": ["user:test@devops.com"]
    }
  ]
}
```

创建新 IAM 策略的代码非常简单。首先我们定义角色:`"role": "roles/storage.objectAdmin"`。角色的格式为`roles/<name of the role>`。当我们必须定义我们想要使用的角色时，我们可以定义与该角色相关联的成员。

```
"members": [
  "user:cgpdevops@devops.com",
  "serviceAccount:my-other-app@appspot.gserviceaccount.com",
  "group:admin@devops.com",
  "domain:gcpdevops.com"
]
```

此部分将 Google 成员与角色相关联。在前面的代码中，我们将所有四个成员与同一个角色相关联。这是因为我们可以将一个或多个成员与一个或多个角色相关联。

## 创建和管理 IAM 策略

IAM 策略的目标是允许用户在项目中拥有一定级别的访问权限。到目前为止，我已经讨论了 IAM 策略的一般概念。现在是时候了解如何创建 IAM 策略来管理我们云的安全性了。IAM 策略用于授予特定用户对特定资源的访问权限。IAM 策略可以通过两种方式创建:使用 GCP 控制台和发送带有策略的 JSON 文件，或者通过`setIamPolicy()`方法。

创建策略的常见模式是*读取*实际策略，然后*更新*策略。这可能会产生问题。例如，想象下面的基本场景。两个用户必须同时将 IAM 策略更新到一个对象。用户 1 发送请求，稍有延迟，用户 2 发送相同的请求。作为回报，User1 接收策略，然后更新策略。用户 2 拥有较旧的策略，然后决定更新 IAM 策略，这将覆盖用户 1 设置的策略。

这种情况比你想象的更常见。在 Google IAM 中解决这个问题，我们可以使用`etag`。只有在设置了 IAM 策略的情况下，该值才允许我们更改 IAM 策略。它用于防止前面描述的并发情况。Google 将与策略相关的`etag`与新策略进行比较。如果`etag`不同，角色不会更新。首先，为了更新策略，我们必须使用`getIamPolicy()`方法收集实际的策略。这就回报了策略与实际的`etag`。我们可以使用我们收集的`etag`来更新策略。如果前面的策略没有`etag`，它就不会发送`etag`。这是因为谷歌不更新策略。

### 注意

当我们想要管理角色时，`etag`值非常有用，但是并不是所有的角色都有一个`etag`。首先，要更新一个策略，我们必须读取实际的策略，如果需要的话，获取`etag`值，但是并不是所有的策略都设置了`etag`。如果策略没有`etag`，我们就不能为策略设置`etag`。这是因为谷歌拒绝更新。如果我们希望整个策略有一个`etag`，我们可以用正确的`etag`值销毁并重新创建策略。

我们可以用一些不同的方式更新策略。

*   JSON 文件通过`gcloud`

*   通过 REST 的 API

*   通过 Java 代码的 API

*   安慰

现在你将看到如何使用 Google 允许的不同方法来创建角色。

### 创建 JSON 文件

创建新 IAM 策略的第一种方法是使用 JSON 文件来定义它。这种方式可能是最常见和最快的，因为我们只需创建 JSON 文件并使用 GCP 控制台。使用这种方法，我们可以很容易地集成 IaC。我们可以创建我们的 JSON 文件，并将其存储在我们存储文件的位置，以定义基础设施，并且随着我们发布的每个版本，发布新的 IAM 策略。为了修改实际的 IAM 策略，我们可以连接到`gcloud`或 Google 控制台，并执行读取实际策略和写入 JSON 文件的命令。命令是

`gcloud projects get-iam-policy <your project name> --format json > iam.json`

这个命令在我们的路径中创建新的 JSON 文件，其中包含实际的策略。我们可以打开文件，阅读我们实际拥有的内容。在我的例子中，它就像清单 9-2 中的那样。

```json
{
  "bindings": [
    {
      "members": [
        "serviceAccount:service-152799671751@compute-system.iam.gserviceaccount.com"
      ],
      "role": "roles/compute.serviceAgent"
    },
    {
      "members": [
        "serviceAccount:service-152799671751@container-engine-robot.iam.gserviceaccount.com"
      ],
      "role": "roles/container.serviceAgent"
    },
    {
      "members": [
        "serviceAccount:152799671751-compute@developer.gserviceaccount.com",
        "serviceAccount:152799671751@cloudservices.gserviceaccount.com",
        "serviceAccount:service-152799671751@containerregistry.iam.gserviceaccount.com",
        "serviceAccount:service-152799671751@containerregistry.iam.gserviceaccount.com"
      ],
      "role": "roles/editor"
    },
    {
      "members": [
        "user:pierluigi.riti@gmail.com"
      ],
      "role": "roles/owner"
    }
  ],
  "etag": "BwVt1uqAKmk=",
  "version": 1
}
```

Listing 9-2 The Actual IAM Policy Connected with the Project

您可以看到 IAM 策略定义了一个`etag`和版本。该版本是只读的。我们不需要更新版本。要创建新的策略，我们用编辑器打开 IAM 文件，并向策略添加新成员或从中删除成员。

如果我们想添加另一个用户帐户作为我们的 GCP 的所有者，我们必须创建新成员并将他们与角色相关联。我们必须将以下内容添加到 IAM 代码中:

```json
{
  "members": [
    "user:example1@gmail.com"
  ],
  "role": "roles/viewer"
}
```

当我们添加这个部分时，我们将邮件与查看者的角色联系起来。我们可以更新 IAM 文件，然后执行它。要执行该文件，我们必须使用以下命令:

```bash
gcloud projects set-iam-policy <your project name> iam.json
```

该命令的结果显示了添加到 Google Cloud 中的用户(清单 9-3 )。

```bash
pierluigi_riti@practicaldevopsgcp-197023:~$ gcloud projects set-iam-policy practicaldevopsgcp-197023 iam.json
Updated IAM policy for project [practicaldevopsgcp-197023].
bindings:
- members:
  - serviceAccount:service-152799671751@compute-system.iam.gserviceaccount.com
  role: roles/compute.serviceAgent
- members:
  - serviceAccount:service-152799671751@container-engine-robot.iam.gserviceaccount.com
  role: roles/container.serviceAgent
- members:
  - serviceAccount:152799671751-compute@developer.gserviceaccount.com
  - serviceAccount:152799671751@cloudservices.gserviceaccount.com
  - serviceAccount:service-152799671751@containerregistry.iam.gserviceaccount.com
  - user:example.1@gmail.com
  role: roles/editor
- members:
  - user:pierluigi.riti@gmail.com
  role: roles/owner
- members:
  - user:example.1@gmail.com
  role: roles/viewer
etag: BwVzp_aDURQ=
version: 1
```

Listing 9-3 The Cloud IAM Policy Result

### 注意

使用 JSON 文件，不可能创建用户所有者。只有使用`setIamPolicy`方法才能做到这一点。这是因为当我们邀请新的所有者时，他或她必须接受电子邮件中的邀请，并加入 Google Cloud 帐户。

除了使用 JSON 文件之外，还可以使用命令行添加具有角色的单个成员。使用`gcloud projects add-iam-policy-binding`命令可以做到这一点。这将向绑定添加一个用户。为此，命令如下:

```bash
gcloud projects add-iam-policy-binding practicaldevopsgcp-197023 \
                      --member user:example2@gmail.com --role roles/editor
```

该命令使用现有成员插入另一个用户，但不创建新成员。要创建新成员，我们必须使用 Cloud IAM 中的现有功能。

### 通过 REST 使用 API

修改 Google IAM 的另一种方法是调用`setIamPolicy`。这是一个 RESTful web 服务。我们必须调用它并发送主体来更新 IAM。REST 调用的终点是

```text
https://cloudresourcemanager.googleapis.com/v1/projects/<add your project name>:setIamPolicy
```

我们必须为请求创建主体。在这种情况下，我们必须创建一个策略，因为通过设置一个新的策略，格式类似于以前用于 JSON 的格式（清单 9-4）。

```json
{
  "policy":{
    "bindings":[
      {
        "role":"roles/owner",
        "members":[
          "user:email1@gmail.com",
          "user:email2@gmail.com",
          "user:email3@gmail.com"
        ]
      },
      {
        "role":"roles/editor",
        "members":[
          "serviceAccount:example1app@appspot.gserviceaccount.com"
        ]
      }
    ]
  }
}
```

**清单 9-4** `setIamPolicy` 请求体

当我们发送请求时，Google IAM 解析它并创建一个特定的响应。响应的结果如清单 9-5 所示。

```json
{
  "bindings":[
    {
      "role":"roles/owner",
      "members":[
        "user:email1@gmail.com",
        "user:email2@gmail.com",
        "user:email3@gmail.com"
      ]
    },
    {
      "role":"roles/editor",
      "members":[
        "serviceAccount:my-other-app@appspot.gserviceaccount.com"
      ]
    }
  ]
}
```

**清单 9-5** 来自 Google IAM API 的响应

### 注意

当我们使用 API 时，我们必须确保将 OAuth 2.0 集成到我们的系统中。这是因为在另一个案例中，请求被拒绝。这是谷歌管理的另一个安全层，旨在提高与云相关的安全性。

### 通过 Java 代码创建 API

GCP 提供了一个 API 来创建 IAM。这个库在我们的 Java 项目中使用，它允许我们创建或修改 IAM 策略。图书馆在

```java
import com.google.api.services.cloudresourcemanager.model.Policy;
import com.google.api.services.cloudresourcemanager.model.SetIamPolicyRequest;
import com.google.api.services.cloudresourcemanager.model.GetIamPolicyRequest;
import com.google.api.services.cloudresourcemanager.model.Binding;
```

这个对象允许我们创建 IAM 策略和管理它所必需的绑定。下面是我们可以使用这个对象创建的代码片段（清单 9-6）。

```java
import com.google.api.services.cloudresourcemanager.model.Policy;
import com.google.api.services.cloudresourcemanager.model.SetIamPolicyRequest;
import com.google.api.services.cloudresourcemanager.model.GetIamPolicyRequest;
import com.google.api.services.cloudresourcemanager.model.Binding;
import java.util.LinkedList;
import java.util.Arrays;

...

String[] myViewers = new String[] {"user:testviewer1@gmail.com",
    "user:testviewer2@gmail.com"};

// The name of the role, using the format `roles/<role-name>`.
String targetRole = "roles/viewer";

Policy policy =
    client.projects().getIamPolicy(projectId,
    new GetIamPolicyRequest()).execute();

Binding targetBinding = null;

// Make a local copy of the bindings for modification.
LinkedList<Binding> bindings =
    new LinkedList<Binding>(policy.getBindings());

// Search for the existing binding having role name of
// targetRole.
for (Binding binding : bindings) {
    if (binding.getRole().equals(targetRole)) {
        targetBinding = binding;
    break;
    }
}

// If no matching targetBinding is found, construct a new Binding object
// and add it to the bindings list.
if (targetBinding == null) {
    targetBinding = new Binding();
targetBinding.setRole(targetRole);
bindings.add(targetBinding);
}

// Finally, set the list of members as the members of targetBinding.
targetBinding.setMembers(Arrays.asList(myViewers));

// Write the policy back into the project by calling SetIamPolicy.
SetIamPolicyRequest setIamPolicyRequest = new SetIamPolicyRequest();
    setIamPolicyRequest.setPolicy(policy);
client.projects().setIamPolicy(projectId,
    setIamPolicyRequest).execute();
...
```

**清单 9-6** 使用 Java 代码的代码片段

### 使用控制台

创建新策略的最后一种方法是使用 GCP 控制台。这是管理成员和策略的最简单方式。

要通过控制台管理角色和策略，请遵循以下简单步骤：

1.  打开 Google 控制台，从菜单中选择 `IAM & admin`（参见图 9-3）。

    ![img/464715_1_En_9_Fig3_HTML.jpg](img/464715_1_En_9_Fig3_HTML.jpg)

    **图 9-3** GCP 控制台上的 IAM 菜单

2.  然后选择 `IAM`。这将打开 `IAM` 面板，从中可以管理 Google IAM。从面板中，可以添加或删除成员或角色、管理身份等（图 9-4）。

    ![img/464715_1_En_9_Fig4_HTML.jpg](img/464715_1_En_9_Fig4_HTML.jpg)

    **图 9-4** IAM 许可委员会

董事会允许我们创建和维护云中的所有角色。我们可以用简单的方式导航角色、权限和身份。使用委员会可以让我们有效地管理 IAM 策略中涉及的角色和其他实体。

## 结论

本章讨论了 Google IAM 策略。首先，我介绍了 IAM 是什么，以及它在云环境中的重要性。在我介绍了在 GCP 创建 IAM 的不同方法之后。Google IAM 提供了一个非常灵活和强大的工具来管理整个系统的安全性，并提供了基于特定项目级别启动治理的灵活性。我们可以很容易地设计我们的治理模型，并通过 JSON 文件创建和维护它。这使我们能够改进我们的 IaC 系统，并将其与我们的安全策略相结合。将 Google IAM 策略与 IaC 相结合可以大幅减少系统中的安全问题，这意味着更多的安全性和更少的 SOC 安全异常。