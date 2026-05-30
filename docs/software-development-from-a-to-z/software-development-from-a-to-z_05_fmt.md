# 5. 后端开发

我们已经走了很长一段路！我们希望你和我们一样兴奋，因为这是第一个我们要编写代码的章节。

在上一章中，我们讨论了产品的设计实现。你看到了所有内容是如何从概念阶段，经过流程图、设计稿和线框图，最终发展到其视觉终稿的：像素级完美。

在本章中，我们将开始构建我们的项目。首先搭建后端应用，它将为后续的前端应用提供一切所需支持。我们将从项目的初始化引导开始，使其能够以一种便于后续部署的方式构建。我们将讨论数据存储、应用结构化的方法，并设计出良好的架构，以尽可能减少未来可能的不便之处。

请记住，本章将介绍许多新术语，我们会提供一些定义和简要说明，但不会深入探讨任何细节。其目的是让你最终了解构建后端应用需要哪些要素，以及这些要素如何协同工作。本章会包含一些实践部分，但正如你所想，这个项目相当庞大，因此我们只会通过简要示例指导你如何引导一个项目以及一些小的实现细节，让你对后端应用的构建方式有个大致了解。

### 注意

如果你因为更倾向于其他主题（比如前端）而想跳过本章，我们建议你三思。我们认为，即使你更倾向于开发流程的某一方面，了解各部分如何协同工作也是非常重要的。别担心，我们不会深入过多细节，只会介绍引导后端项目所需的所有步骤，以及设计后端应用时需要考虑的事项。希望你现在已经被说服，并会继续关注！

## 关于技术栈……

我们之所以选择以下技术栈，是因为我们认为这是最能解释清楚、也最有热情去讲解的技术栈。我们并非说这是最好的技术栈——实际上，我们不相信存在“最好的技术栈”；我们相信，针对你想做的事情，会有一组好的技术栈——根据项目的性质，有些会比其他的更合适。

有几种因素可以帮助你决定选择什么：可能是因为你更熟悉某种编程语言，或者你觉得某种语言能更好地解决你的特定问题，又或者你只是受限于公司已经在此技术栈上进行了前期投入而不得不使用它。我们通常不参与这类讨论，因为它们往往毫无结果。

我们决定用 Java 8 来编写后端应用。为什么？主要是因为 Rui 使用 Java 工作已有近 15 年，他相信 Java 不仅是一门非常适合学习的语言，也非常适合生产环境。再说一次，不讨论，这只是 Rui 的个人观点，并非普遍真理！

所有示例，如安装、命令等，都将使用 Ubuntu Linux 16.04 LTS 版本完成。如果你使用的是其他系统，则需要将我们这里的所有操作与你的系统相匹配，但我们相信这并不难做到。

本章的材料名为“courses-incomplete”。它包含完整项目，但有些部分需要你补全才能使其运行。对于某些练习（如身份验证练习），你需要使用完整实现的项目。

## 定义后端应用

首先，让我们定义我们实际在讨论什么。当我们谈论前端和后端时，我们指的是客户端-服务器模型。因此，后端是运行在云端某台服务器上的部分，除其他事项外，它还负责在一般意义上处理数据。这意味着它负责接收来自客户端的请求以提供数据，以便客户端进行展示。

这看似简单，但后端涉及众多主题。数据存储在哪里？如何访问数据？谁能看到什么数据？所有这些主题都由后端应用处理。我们将尝试为你分解这些内容，让你能理解在我们刚刚描述的场景中扮演角色的所有参与者。

## 引导项目

现在我们决定用 Java 进行实现，我们需要找到构建项目的方法。构建项目包含了最终使项目可执行的所有必要步骤。在我们的具体案例中，这意味着编译所有模块依赖项，并创建一个可以在应用服务器上运行的包。为此，我们可以编写脚本，或者假设我们可以手动完成，但请相信我们，如今项目规模增长得非常快，没有合适的构建自动化工具几乎不可能构建它们。我们将使用 Maven，因为它是构建 Java 项目普遍接受的、事实上的标准工具。

Maven 运行在 Java 上，所以我们先安装 Oracle 的 Java 开发工具包，因为我们还需要它来编译和运行项目。为此，我们将使用一个第三方仓库。打开终端并开始输入以下内容：

```
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default
```

如果一切顺利，当你运行 `java -version` 时，你应该会看到类似下面的内容。

```
java version "1.8.0_102"
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
```

忽略 `_102`，只要它以 `1.8` 开头，我们就准备就绪。现在我们来安装 Maven。也使用一个第三方仓库：

```
sudo add-apt-repository -y ppa:natecarlson/maven3
sudo apt-get update
sudo apt-get --assume-yes install maven3
sudo ln -sf /usr/bin/mvn3 /usr/bin/mvn
```

全部搞定？只需运行 `mvn -version`，你应该会看到类似下面的内容：

```
Apache Maven 3.2.1 (ea8b2b07643dbb1b84b6d16e1f08391b666bc1e9; 2014-02-14T18:37:52+01:00)
Maven home: /usr/share/maven3
Java version: 1.8.0_102, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-8-oracle/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.12.2-041202-generic", arch: "amd64", family: "unix"
```

就这样。我们已经为开发设置好了环境，但我们还需要一个非常重要的东西：编辑器。同样，这个讨论可能会花很长时间且毫无结果，所以我只提一下我们喜欢用的那个。它叫做 IntelliJ IDEA，你可以从 [`www.jetbrains.com/`](https://www.jetbrains.com/) 免费下载社区版。

## 构建自动化工具：Maven

在 Rui 看来，Maven 的酷炫之处在于它易于使用、易于阅读，并且拥有众多能简化工作的插件。由于我们的项目依赖多个外部库，需要编写大量配置才能创建它，但我们不打算在此处这样做。我们认为让你直接了解项目是如何启动的会更有趣，因为后续的操作都大同小异。

Maven 提供了一种通过原型（archetype）来引导项目或创建项目骨架的方式。在我们的案例中，我们不会使用任何现有的原型，而是从头开始手动创建项目。为了定义项目，我们使用 `pom.xml`（项目对象模型）文件。每个这样的文件都定义了一个 Maven 模块。让我们从根目录下的 `pom.xml`（项目的入口点）开始。首先，创建一个用于存放项目的文件夹，比如命名为 `courses`。只需切换到你想存放所有文件的目录，创建 `courses` 文件夹，并在其中创建如下 `pom.xml` 文件：

```
mkdir projects
cd projects
mkdir courses
cd courses
cat  pom.xml

4.0.0
com.example
courses
1.0-SNAPSHOT
pom

EOF
```

我们使用了一些 shell 命令（例如用于创建文件夹的 `mkdir`）。如果你不熟悉这些命令，请自行搜索（[`http://lmgtfy.com/?q=shell+commands`](http://lmgtfy.com/%253Fq%253Dshell%252Bcommands) ）。

这是项目的根模块。你现在就可以通过执行 `mvn install` 来构建它。由于它是空的，目前还不会构建任何内容。我们建议你此时打开一个你喜欢的集成开发环境（IDE，我们就用之前提到过的 IntelliJ IDEA）。你要定义的第一项内容是项目坐标，即能够唯一标识项目的值：

1.  `groupId`：应该保持唯一，通常大多数项目会使用公司或项目的域名。在我们的例子中，我们会使用 `com.example`。

2.  `artifactId`：与存放该模块的文件夹名称一致，这里我们使用 `courses`。

3.  `version`：我们项目的当前版本号。

4.  `packaging`：模块的类型。这里我们指定为 `pom` 模块，这意味着它是一个用于容纳其他模块的模块。

由于我们的项目仍在开发中，尚未发布，我们使用后缀 `-SNAPSHOT`。不必担心这个，如果你想了解更多，可以查阅文档；这里你只需要大致了解它的含义：它告诉 Maven 你的项目仍在开发中，可能会发生变化。

由于我们的项目是一个 Java 项目，我们需要以某种方式编译它，为此 Maven 已经提供了一个插件来帮你完成。让我们把它包含在根目录下的 `pom.xml` 中：

```
(...)

1.8
3.7.0

maven-compiler-plugin
${maven.compiler.plugin.version}

${java.version}
${java.version}

maven-compiler-plugin

(...)
```

将依赖和插件的版本号放在根 POM 的属性部分总是一个好主意，这样它们就能在所有子模块间共享。这使得将来的升级以及确保所有模块使用相同版本变得更加容易。没错……你可能会在某个时候需要为特定模块使用不同的版本，但你可以稍后覆盖该定义，所以不必担心。

我们刚才指定的是，我们将使用 Java 1.8 编写项目，并且希望生成 Java 1.8 的包。插件管理部分是你指定要使用的插件、版本和配置的地方。构建部分意味着你希望该项目使用刚才在管理部分定义的插件配置。这样做之后，项目中的每个模块都将使用此配置，意味着你无需为每个模块重复编写。

你可能会在整个项目中用到通用的功能，因此创建一个存放通用函数的模块是一种很好的做法。通常这个模块是一个尽可能少依赖其他库的简单模块，所以尽量不要引入重量级框架。在我们的例子中，我们将创建一个名为 `commons` 的模块：

```
mkdir commons
cd commons
cat  pom.xml

4.0.0
commons
1.0-SNAPSHOT
jar

com.example
courses
1.0-SNAPSHOT
../pom.xml

EOF
```

这样，我们创建了一个名为 `commons` 的模块，它继承了根模块的所有配置，正如我们在 `parent` 部分所声明的那样。正如你可能注意到的，这个新模块与之前的不同：它不是一个容纳其他模块的模块，而是生成一个实际的 JAR 制品。JAR 本质上就是一个包含可运行代码的 `zip` 文件。我们还需要做一件事来完成根模块与新建的 “`commons`” 子模块之间的关联。我们需要告诉根模块这个子模块属于它。为此，我们在根 POM 中创建一个名为 `modules` 的部分，并包含 `commons` 模块：

```
(...)

commons

(...)
```

如前所述，项目的配置会变得相当庞大，因此我们邀请你查看最终版本并探索它，熟悉其结构，但同样不必过于担心。这个小练习的目的仅仅是让你学习相关术语以及如何使用 Maven 从头开始创建一个项目。如果你现在在项目的根目录下运行 “`maven install`”，你会看到 “`commons`” 模块也被构建了：

```
(...)
[INFO] Reactor Summary:
[INFO]
[INFO] course .................................... SUCCESS [  0.479 s]
[INFO] commons ....................................... SUCCESS [  1.314 s]
[INFO] -------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] -------------------------------------------------------------------
[INFO] Total time: 1.947 s
[INFO] Finished at: 2018-04-23T22:22:46+02:00
[INFO] Final Memory: 10M/193M
[INFO] -------------------------------------------------------------------
```

我们刚刚完成的工作是使用 Maven 创建了一个项目结构。尽管还没有代码或任何可构建的内容，但这就是如何从头开始搭建项目。我们刚刚创建的这个结构已经具备了扩展能力，因此我们可以开始添加更多的依赖、插件，甚至可以创建新的模块！如果你对完整项目的样子感兴趣，可以查看完整项目。

#### 数据库

如前所述，后端负责处理数据。这意味着它负责获取和存储这些数据，为此它需要使用数据库。

在软件工程中，大部分情况下我们提到数据库时，指的是关系型数据库（RDBMS），但任何形式的有组织数据都可以被称为数据库。数据库有多种类型：持久化数据库、内存数据库、关系型数据库、列式存储数据库、文档存储数据库，甚至是纯文本文件。随着时间推移和新型数据库的出现，这个列表会越来越长，但在我们的案例中，我们将讨论关系型数据库。

尽管非关系型数据库近年来获得了极大的普及，但关系型数据库仍然被广泛使用。让我们列出关系型数据库的一些优缺点，以便你准确理解我们在讨论什么。

### 优点

1.  数据结构化，避免了重复

2.  对数据施加约束，减少了来自应用程序的错误数据

3.  数据之间的关系可以设置约束，通过确保关系确实存在来安全地建立关系。

4.  支持事务，意味着我们可以创建一个会话，执行一系列操作，如果出错了，所有操作都会被回滚，最终恢复到之前的状态。

5.  与其他会话隔离；在引入更改的会话通过提交关闭之前，其他会话看不到任何更改（这实际上取决于隔离级别，但这超出了本解释的范围）。

### 缺点

1.  不易水平扩展（通过增加更多实例而非仅升级硬件）。顺便提一句，通常大多数供应商甚至不提供此类功能。这也是 NoSQL 数据库被开发出来的原因——就是为了解决这个问题。Amazon AWS 的 Aurora RDBMS 提供了一种折中方案，可以构建一个读取负载分布式的集群。我必须说，聊胜于无！

2.  数据是规范化的，这意味着有时为了收集一些简单的信息，我们需要创建复杂的查询或连接，这会导致性能上的缺陷。

3.  不支持复杂对象，因为它们主要处理简单类型，如数字、字符串、日期等。

这是否意味着我们应该总是使用 RDBMS？当然不是！我们应该使用更适合我们需求的方式。总的来说，Rui 总是喜欢考虑一种混合方法，使用 RDBMS 来结构化数据，并在需要复杂对象时使用具有搜索能力的文档存储，例如。

在我们的案例中，出于开发目的，我们将使用一个无需安装和配置的数据库。它被称为 H2，我们可以将其作为嵌入式数据库使用，这意味着它将运行在我们的应用程序内部。当然，对于生产环境来说，这不是一个选项，但对于开发来说，它是一个相当不错的解决方案，所以我们无需关心其他所有问题。如果我们后来决定更换数据库，也没问题，因为我们将使用一个**对象关系映射（ORM）**库，它会将所有指令抽象并翻译成我们想要使用的数据库供应商的语言。这之所以可能，主要是因为*SQL*（结构化查询语言，一种用于与数据库“对话”以存储、修改和检索数据的特殊语言）是一个标准，并且大多数供应商都遵循该标准。

在设计数据库模式时，我们经常使用*实体关系（ER）*图，其中我们列出实体（表）及其关系。为了我们正在构建的示例的目的，我们将只处理两个实体：`user`和`course`，如图 5-1 所示。

![../images/465171_1_En_5_Chapter/465171_1_En_5_Fig1_HTML.jpg](img/465171_1_En_5_Fig1_HTML.jpg)

**图 5-1** `user`和`course`表的实体关系图

在图中，我们正在建立用户和课程实体之间的关系。这种关系是一种`N 对 N`关系，意味着一个用户可以注册多个课程，一个课程也可以被多个用户注册；因此，一个名为`user_course`的新实体应运而生。这个新实体将包含来自`user`和`course`实体的主键。这些键在这个新实体中被称为外键。

在我们继续之前，让我们定义一下我们刚才提到的一些术语。我们邀请您进一步了解它们；维基百科和谷歌可以帮助您。

1.  **表列和行**：表是一种以列和行形式保存数据的结构。数据通过行进入表，而列则规定那里有什么数据（与 Excel 表格非常相似）。

2.  **主键**：唯一标识表中单一行的一个键。在现代模式中，主键通常是在行创建时分配给该行的一个数字。

3.  **外键**：用于标识另一表中某个行的键。在这种情况下，如果你将用户键与课程键结合起来，就可以说用户 X 正在学习课程 Y。

4.  **关系**：定义表之间如何相互关联。`N 对 N`关系会产生另一个表，该表包含两个表的主键作为外键；`1 对 N`关系不会产生更多表，但会在关系的`N`端产生一个外键，引用“1”端的主键。

这些是你需要了解的关于关系数据库的最基本知识。如果你喜欢冒险，你仍然可以谷歌搜索“第一、第二、第三范式”，但这些概念按照通常描述的方式并不容易理解。

所以，在这个阶段，我们有三个需要关心的表：`user`、`course`以及它们的关系表`user_course`。SQL 语句主要有两种类型：*数据定义语言（DDL）*和*数据操作语言（DML）*。它们顾名思义：前者用于创建或定义（模式）数据如何存储和组织，后者用于与我们定义的模式交互——插入、更新和删除数据。我们不会详细讨论它们，因为我们有一个很棒的工具来为我们做这件事。它叫做`liquibase`，是一个开源库，帮助我们定义数据库模式并跟踪其变更。我们邀请您查看 liquibase 项目——特别是`changelog.xml`文件——以了解整个数据库结构。太复杂了？让我们尝试只匹配我们在本章前面定义的那些内容：

我们首先定义一个名为`users`的表，包含`id`、`username`、`password`等字段。然后我们定义一个表`courses`，目前只包含`id`和一些其他元数据，如创建时间和更新时间（对于跟踪变更特别有用）。接着我们定义一个关系表`user_course`，我们在此指定它与`user`表和`course`表相关联。注意主键——在这里，我们可以完全认为主键可以是`user_id`和`course_id`的组合，但我们希望用户能够多次注册同一门课程，但不是在同时。你先注册一门课程，完成它，然后想重新开始——一个全新的、所有内容（测验、答案等）都是空白的课程实例，这看起来是完全合理的。

既然您对这一切如何运作感到好奇，请打开我们的项目并整体编译它（项目的根文件夹）：

```
mvn clean install -DskipTests
```

完成此操作后，运行以下命令来创建数据库：

```
cd liquibase
mvn liquibase:update
```

这将在您的`/tmp`目录中创建一些数据库文件。如果您使用的是 Windows，您可能需要在`liquibase`项目的`pom.xml`文件的`url`参数中以及`persistence-layer.properties`文件（位于`persistence-layer`模块内）中更改临时文件夹。至此，您已经在系统中创建了一个简单的数据库。如果您再次运行此命令，您会注意到什么也不会发生，因为没有新的变更日志需要应用。现在，如果您想添加一列，例如，您可以创建新的变更集，编译项目，然后再次运行该命令，只有那个新的变更会运行。很酷，不是吗？

如果出于某种原因，您在尝试时数据库出现问题，或者您想删除它，只需删除`tmp`文件夹中所有以`courses`开头的文件：

```
rm /tmp/courses.*
```

关于数据库，我们就讲到这里。如果您对这个主题感兴趣并想更深入地研究，互联网上有大量资料。我们邀请您去查看一下！

### 身份认证

身份认证是向某个实体证明你确实是所声称身份的方式。要实现这一点，就需要一个权威机构介入。一个很好的示例如下：当你前往另一个国家时，会随身携带护照。抵达目的地后，你必须将护照交给负责的官员。在这个示例中，你是试图进行身份认证的实体，护照是你的认证凭证，而官员是认证者，即根据是否信任签发护照的权威机构来决定是否允许你通行。

在软件工程中也是如此。有多种实现身份认证的方式、方法和技巧，你猜怎么着：没错，并不存在一种适用于所有场景的最佳方式；每种情况都是特例。即便是 `HTTP Basic Auth`（一种最不推荐的身份认证方式，因为用户名和密码在同一次请求中同时传输，且每次请求都必须携带）也有其用武之地。我们项目将使用的 `OAuth2` 协议，在请求验证用户时也会用到 `HTTP Basic Auth`；支付服务提供商（`PSP`）也使用 `Basic Auth` 向商户服务器推送通知，还有其他一些超出本节范围的例子。

`OAuth2` 是当今最流行的身份认证协议之一。我们认为它之所以如此流行，是因为其支持将身份认证委托给受信任的权威机构这一特性。想象一下，你想构建自己的网站，但不想实现自己的身份认证机制。你可以简单地将这部分委托给谷歌或脸书等服务商。但这只是 `OAuth2` 提供的认证模式之一，称为 `授权码授权`。在我们的示例中，将使用 `资源所有者密码凭证授权`，这意味着用户需要提供用户名和密码来向我们的权威机构进行身份认证。准备好了吗？让我们开始吧！本练习使用完整项目 `courses`。

切换到项目目录并编译：

```
mvn clean install -DskipTests
```

然后切换到名为 `rest-api` 的模块并运行它（如果没有设置数据库，只需在 `liquibase` 模块内运行 `mvn liquibase:update`）。

```
mvn tomcat7:run
```

我们为模块配置了一个 `tomcat7` Maven 插件，这样便可以用服务器运行应用程序。Tomcat 是运行 Java 应用程序的*事实上*的标准服务器之一，当然还有很多其他选择。这将会开启一个监听 8080 端口的服务。现在让我们尝试认证一个用户：

```
curl -u webapp:test -X POST localhost:8080/oauth/token -H "Content-type: application/x-www-form-urlencoded" -d "grant_type=password&username=test@example.com&password=123456a$"
```

你会看到响应为：

```
{"error":"invalid_grant","error_description":"Bad credentials"}
```

实际上，这是正常的……该用户在我们的数据库中还不存在！让我们注册它：

```
curl -v -X POST localhost:8080/api/v1/public/users -H "Content-type: application/json" -d '{"username":"test@example.com","password":"123456a$"}'
curl -u webapp:test -X POST localhost:8080/oauth/token -H "Content-type: application/x-www-form-urlencoded" -d "grant_type=password&username=test@example.com&password=123456a$"
```

现在响应包含两个令牌：

```
{"access_token":"7977c2f9-6664-4bdf-9bab-8d8ce6f0bc44","token_type":"bearer","refresh_token":"587d6ee2-5cb2-479d-b64f-9bd8724f56e1","expires_in":86399,"scope":"read write"}
```

让我们描述一下刚才的操作。为了在认证服务器上认证用户，我们需要使用 `HTTP Basic Auth` 来验证对认证服务器的调用；因此我们使用凭据 `webapp`（用户）和 `test`（密码）。然后，我们在请求体中传递用户凭据（即我们刚刚创建的凭据）。作为结果，我们收到两个令牌：

1. **访问令牌**：用于后续请求的令牌。此令牌用于访问服务器资源，通常生命周期较短。这提高了安全性，因为即使有人出于某种原因获取了此令牌，也无法长期使用。

2. **刷新令牌**：当当前使用的访问令牌过期时，用于获取新访问令牌的令牌。

如果我们刚收到的访问令牌过期，可以不必再次发送用户凭据来续期（例如，你在 1 或 2 天后打开手机上的应用时，无需再次输入凭据）。要续期令牌，需要执行以下操作：

```
curl -u webapp:test -X POST localhost:8080/oauth/token -H "Content-type: application/x-www-form-urlencoded" -d "grant_type=refresh_token&refresh_token=587d6ee2-5cb2-479d-b64f-9bd8724f56e1"
```

然后你会收到一对新的访问令牌和刷新令牌。为简化我们的设置，所有令牌都存储在内存中。这意味着重新启动服务器或之后在生产环境中向服务器集群添加新服务器时，这些令牌将失效。这很容易解决，只需将其存储在持久化存储（如数据库）中，或使用 `JSON Web 令牌（JWT）`——这是一种自包含令牌，令牌本身描述了用户及其安全属性。现在你可以开始使用令牌发起如下请求（记住，你的令牌是不同的！）：

```
curl -v -X GET localhost:8080/api/v1/secured/users/me -H "Content-type: application/json" -H "Authorization: bearer 7977c2f9-6664-4bdf-9bab-8d8ce6f0bc44"
```

你将得到类似如下的响应：

```
{"id":1,"password":null,"name":null,"age":null,"gender":null,"username":"test@example.com"}
```

最后，我们想向你介绍一个与身份认证密切相关的术语：**授权**。人们常常混用这两个概念，但实际上它们非常清晰。我们已经将身份认证定义为验证某人是否确实是其所声称身份的机制，而授权则基本上是指他们被授权访问什么。例如，目前我们的在线教育平台只向学生提供访问权限，但将来会向管理员和教师提供访问权限。授权通常是通过在用户认证时分配角色来完成的。在我们的案例中，我们分配了`STUDENT`角色。将来，我们可能需要在数据库中存储一些元数据，以便在用户登录时注入适当的角色。

## 开发

让我们开始编写代码！本节将使用`courses-incomplete`项目。在开始之前，先描述一下应用程序的结构。我们将应用程序拆分为逻辑模块，其中一些模块也对应物理模块。技术栈如下（图 5-2）。

![../images/465171_1_En_5_Chapter/465171_1_En_5_Fig2_HTML.jpg](img/465171_1_En_5_Fig2_HTML.jpg)

图 5-2

应用程序技术栈

层级结构采用自包含模块的方式，上层的模块可以看到其下方的所有模块，反之则不行。这样做是一种良好实践，因为将来如果有新项目，可以更轻松、更清晰地在这些模块上复用。我们来举一个现实中的例子：很可能在某个时候需要一个客户管理系统（CMS）。由于它将在同一个数据库上运行，我们可以轻松共享持久层，其中已经拥有所有映射到数据库实体和关系的对象。现在让我们简要介绍每个模块及其在项目中的作用。

### 数据库

数据库模块是我们为项目选择的数据库引擎。在本例中，我们选择了`H2`。领域层与该模块之间的桥梁是通过`Spring Data`、`Hibernate`和`H2`驱动程序实现的。这些抽象层有助于我们在未来更换数据库引擎，而无需过多担心与数据库本身的交互。通常，我们在大多数项目中都可以依赖这些抽象层，但有时也需要绕过它们，以便使用框架不支持的一些特性。这在一定程度上是可以接受的，但需要知道，一旦这样做，可能会引入某些依赖，这些依赖在未来可能变得难以处理。因此，如果可能，应尽量避免。

### 持久层

持久层是我们创建用于与数据库交互的一系列功能。在该层中，我们通过`Java`对象定义了数据库在应用程序中的视图。我们还定义了一组仓库（`Repository`），它们本质上就是上层模块用于获取和存储数据的一组查询。这些仓库使用我们定义的实体来映射数据表、表的列以及表之间的关系。

### 服务层

这是大部分业务逻辑所在的位置。该模块负责与持久层交互，以存储、修改和检索数据。在此模块中，我们还会在数据存储之前进行校验，并定义如何处理错误操作。例如，如果上层模块尝试获取不存在的数据，我们会抛出一个错误；如果尝试存储已存在的数据，我们会抛出另一个错误。这些错误由上层模块以它们认为最佳的方式进行处理，可以被抑制，也可以通过适当的错误代码传播，例如，传递给发起调用的客户端。

### 服务 API

服务 API 是一组接口，由服务层实现，这样上层模块就无需处理服务层实际实现的细节。这一点可能不那么显而易见，但它更多是一种防止项目复杂度增长的方式。设想未来我们想添加一个支付模块。这个支付模块很可能也需要使用服务层的功能，但我们希望将其独立出来。这样，我们可以将该模块放在一旁，由于 API 是已知的，它仍然能够与服务层进行通信。

### REST API 与转换层

REST API 通过 REST 端点将我们的应用程序暴露给外部世界。它负责将我们与客户端沟通的方式，转换为与后端应用程序沟通的方式。例如，前端应用程序中使用的用户对象，其结构或数据可能与内部使用的不同。REST API 了解这一点，并可以借助转换层来回转换数据，以确保通信正确进行。此外，你可能已经注意到，我们在 API 中引入了版本控制。这是当今最重要的事情之一，因为每个知名产品现在都出现在多个平台上，尤其是移动应用。如果你只考虑由你维护的前端应用程序，并且用户每次想使用时都会拉取最新代码，那么我们就不需要版本控制，对吧？我们可以控制一切，可以同时进行修改并发布所有更新。但移动应用呢？用户不会在发布后立即更新他们的移动应用——有时甚至会连续数月使用旧版本！如果出于某种原因，你需要在 API 中引入破坏性变更，你可以继续支持旧版本，而仅在新版本（即你为了兼容其他版本而分叉出来的版本）中应用此变更。设计 API 时，必须始终牢记版本控制。你不需要立刻知道该做什么以及怎么做，但应该做好准备；在我们的案例中，我们的准备措施是为版本一提供专用的 URL，并为该版本提供专用的格式。

### 实现注册功能

对于此练习，使用`courses-incomplete`项目。

你还记得第 3 章中的“`注册表单`”功能吗？现在让我们从零开始实现它的后端部分，这样你就能体会如何在后端实现一个端到端的功能。

因此，我们需要允许用户在平台上自行注册。你可能已经注意到，API 中有两个不同的领域：`secured`（安全）和`public`（公共）。它们不言自明：公共领域不需要身份验证，而安全领域需要。由于用户在注册之前当然无法进行身份验证，因此此端点必须是公共的。打开`PublicUserController.java`文件。现在我们需要再次向你介绍一些新信息。在设计 REST API 时，我们依赖 HTTP 方法来执行特定类型的操作：

1.  **GET**：用于检索数据。在任何情况下，调用此类请求时都不应修改数据，除非你想进行某种跟踪，但绝不能涉及数据本身。发起 GET 请求的客户端绝不会期望数据会发生变化。GET 端点是**零等**的，意味着调用它们不会产生任何副作用。

2.  **POST**：我们使用此方法来创建新实体。这意味着，如果你试图创建另一个相同的实体——例如，两个用户名相同的用户——操作必须失败。更多细节见稍后的示例。

3.  **PUT**：用于更新整个实体。这意味着当用户发出此类调用时，预期整个对象将被发送的新对象替换。

4.  **PATCH**：替换实体中非空的元素。例如，如果我们只想更新用户的姓名，而不是整个用户，则应使用此方法。这是更新数据的首选方式。通常，我们不鼓励使用 PUT，而推荐使用 PATCH。

5.  **DELETE**：使用此方法删除实体。有时删除并非真正的物理删除，而只是使其失效，不再在列表或检索（GET）中可见；可能类似于某种脏标记。

好了，回到我们的示例！我们想要实现创建新用户的方法，因此需要暴露一个`POST`方法。

```java
@RequestMapping(method = RequestMethod.POST)
@ResponseStatus(HttpStatus.CREATED)
public UserV1Dto create(@RequestBody UserV1Dto userV1Dto) {
    return transformationsV1.user2Dto(userService.create(userV1Dto.toUser()));
}
```

我们在这里做的是：将`UserV1Dto`转换为我们服务层（及其下层）能够理解的对象——`userV1Dto.toUser()`。然后，我们通过服务 API 将此用户对象发送到服务层。稍后我们会深入探讨这一点；现在我们先关注这里发生的情况。接着，服务会返回一个经过信息补充的相同对象，例如添加了用户 ID（因为用户 ID 仅在将用户存储到数据库时才会创建）。我们获取这个结果，再次将其转换为`UserV1Dto`，并以默认响应状态`CREATED`（201）返回给用户。尽可能使用并充分利用合适的 HTTP 状态码；前端客户端会感谢你的。你可能注意到我们没有指定端点，但别担心——实际上，我们在类级别上指定了`/api/v1/public/users`。在这种情况下，创建实体的端点与端点的根路径相同，但方法当然是`POST`。

现在让我们来看一下服务层的实现。我们需要执行以下操作：检查用户是否已存在，如果存在则失败；验证输入——主要是用户名和密码；并将信息存储在数据库中，返回一个 ID 以便后续引用该用户。为了验证用户的电子邮件地址，我们使用正则表达式（`regex`）。幸运的是，我们不需要自己编写这个正则表达式，因为很多人已经做过这项工作，而且说实话，这种事情通常是你引入 bug 的地方……所以让我们使用一个已有的实现（来自[`http://emailregex.com/`](http://emailregex.com/)）。


(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:a-z0-9?\.)+a-z0-9?|\[(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])

挺大的，你不觉得吗？一般来说，冒险自己编写这些正则表达式可能不是个好主意。这两个正则表达式已经在代码中，所以你不需要做任何事情。让我们编写创建用户的逻辑。

```java
@Transactional
@Override
public User create(User user) throws AlreadyExistsServiceException {
    validateUserCreation(user);
    if (userRepository.findByUsernameIgnoreCase(user.getUsername()) != null) {
        throw new AlreadyExistsServiceException("用户名已存在。");
    }
    final String salt = UUID.randomUUID().toString();
    user.setPassword(passwordEncoder.encode(user.getPassword() + salt));
    user.setSalt(salt);
    return userRepository.save(user);
}
```

Salt？那是什么鬼？先别急！我们调用验证方法——之后会详细介绍——然后验证完成后，首先需要知道的是是否已经存在具有相同用户名（在本例中是电子邮件地址）的用户。如果存在，则抛出一个异常。这里抛出的异常类型很重要，因为我们在`rest-api`层设置了一个异常转换控制器，它会将这个异常转换为相应的 HTTP 错误码（你可以在`DefaultExceptionHandler.java`中查看）。检查通过后，我们将处理用户密码。Salt 技术是一种将数据库中的密码进一步打乱的好方法。这很有用，因为当我们在数据库中对密码进行哈希处理时，相同的输入总是会产生相同的输出，这就是为什么可以这样做。想象一下，如果有人窃取了我们的数据库数据。他们首先要做的就是将所有相同的哈希密码分组。然后他们会试图找出最流行的密码，这很可能是最脆弱的候选密码，因为它是常见密码。一旦我们的黑客高手破解了那个流行密码，就意味着所有拥有相同哈希值的其他用户都使用这个密码！糟透了……Salt 正好解决了这个问题。通过向密码中添加随机信息，哈希后的密码将始终不同，所以如果出于某种原因，黑客偶然破解了一个密码，即使其他用户有相同的密码，也会大大增加他们的破解难度。很酷，对吧？而且还如此简单。当然，这意味着在验证用户时，我们需要考虑到这一点并做完全相同的事情：将 salt 添加到用户输入中，然后与数据库中存储的哈希密码进行比较。

完成这些后，我们将生成的所有数据、哈希密码和 salt 一起设置好，然后保存用户。至于验证，如果你仍然感兴趣，它其实很简单：

```java
protected void validateUserCreation(User user) {
    Preconditions.checkNotNull(user, "用户不能为 null。");
    Preconditions.checkNotNull(user.getUsername(), "用户名不能为 null。");
    Preconditions.checkNotNull(user.getPassword(), "密码不能为 null。");
    if (!EMAIL_REGEX.matcher(user.getUsername()).matches()) {
        throw new PreconditionFailedServiceException("用户名无效。");
    }
    if (!PASSWORD_REGEX.matcher(user.getPassword()).matches()) {
        throw new PreconditionFailedServiceException("密码无效。");
    }
}
```

让我们试试看！编译所有代码（在项目根目录下执行`mvn install -DskipTests`）。然后进行一些测试：

```bash
curl -v -X POST localhost:8080/api/v1/public/users -H "Content-type: application/json" -d '{"username":"test@example.","password":"secret"}'
```

响应：

```json
{"reason":"前置条件失败：用户名无效。"}
```

另一个测试：

```bash
curl -v -X POST localhost:8080/api/v1/public/users -H "Content-type: application/json" -d '{"username":"test@example.com","password":"secret"}'
```

```json
{"reason":"前置条件失败：密码无效。"}
```

```bash
curl -v -X POST localhost:8080/api/v1/public/users -H "Content-type: application/json" -d '{"username":"test@example.com","password":"w1secret$"}'
```

```json
{"id":1,"password":null,"name":null,"age":null,"gender":null,"username":"test1@example.com"}
```

现在，如果你用同一个用户再试一次：

```bash
curl -v -X POST localhost:8080/api/v1/public/users -H "Content-type: application/json" -d '{"username":"test@example.com","password":"w1secret$"}'
```

```json
{"reason":"该资源已存在：用户名已存在。"}
```

在继续讲解更多示例之前，让我们先说明一下使用 REST 时 URL 结构是如何工作的。我们已经讨论过方法。这一点很重要，因为方法结合 URL 定义了操作集合。一般来说，一个好的实践是，当你的 URL 指向实际资源（如用户、课程、程序等）时，使用复数形式的名词。对于操作，目前没有共识；有些人使用动词，其他人使用下划线和动词（例如，`_search`、`_start`、`_stop`）。总的来说，我们喜欢使用下划线的方法，因为它清楚地表明你正在执行某些操作，而不是处理一般资源。让我们定义一个表格，展示操作、URL 结构及其结果。示例以用户资源为例，如表 5-1 所示。

**表 5-1** 用户资源上的 REST 方法

| URL | GET | POST | PUT | PATCH | DELETE |
| --- | --- | --- | --- | --- | --- |
| `../users` | 获取用户列表（禁止） | 创建新用户 | 用新用户列表替换现有列表（未使用且有些危险） | 未使用 | 删除用户集合 |
| `../users/1` | 获取 ID 为 1 的用户 | 未使用 | 替换 ID 为 1 的用户数据为新数据 | 更改 ID 为 1 的用户特定数据 | 删除 ID 为 1 的用户 |

现在别太紧张！随着你需求的增长，你会学会它们的。

让我们加入`PATCH`功能。你还记得它吗？它用于更新实体的信息，但只更新我们想要的字段（非空字段）。所以，这个调用必须在用户已认证的情况下进行，因此我们需要在 URL 树的“安全”分支上操作。打开`SecuredUserController.java`文件并开始编写`PATCH`方法的代码。


```
@RequestMapping(value= "/{id}", method = RequestMethod.PATCH)
public UserV1Dto patch(@AuthenticationPrincipal UserDetailsImpl user,
@PathVariable("id") Long id,
@RequestBody UserV1Dto userV1Dto) {
if (!id.equals(user.getId())) {
throw new ForbiddenServiceException("不是你的用户。");
}
return transformationsV1.user2Dto(userService.patch(id, userV1Dto.toUser()));
}
```

或许你未曾料到，但在此实现中，有两个方面需要斟酌。第一是：如果用户已处于会话中，为何仍需传递`id`？实际上，我们并不需要传递它，但这样做能遵循 REST 标准。因此，我们强烈建议你即使在不必要的情况下也如此操作。不过，若你真这么做，务必小心。在我们的案例中，我们添加了验证逻辑，用于检查被编辑的用户是否确实是资源的实际所有者；若不是，则直接抛出禁止访问异常，该异常会映射为`403` (禁止) 错误码。这样你的 API 就为未来做好了准备。请记住，当前我们只允许学生操作，但未来可能会允许客服编辑部分用户信息，有了这种设计，就已经是半准备好了！至于其余代码，似乎不言自明；我们只需说明：你在方括号内指定一个变量（此处为`id`），并使用`@PathVariable`将其值注入到`Long id`变量中。

那么，服务层呢？目前我们只为用户名实现了`PATCH`方法，但我们可以将它扩展到所有可编辑的属性（当然不包括`id`！）。请特别注意密码，它需要额外处理，而不仅仅是简单替换。

```java
@Override
@Transactional
public User patch(Long id, User user) {
// 记住：如果用户不存在，此方法会抛出未找到异常！
final User storedUser = get(id);
if (user.getName() != null) {
storedUser.setName(user.getName());
}
// 未来可添加更多属性！
return userRepository.save(storedUser);
}
```

这很简单，不是吗？咱们来试试吧！

```bash
curl -v -X PATCH localhost:8080/api/v1/secured/users/2 -H "Content-type: application/json" -H "Authorization: bearer 35d8cda1-0f54-411e-a2a1-b57c8cf42b75" -d '{"name": "test"}'
```

我们刚才尝试修改一个不属于我们的用户，因此得到如下响应：

```json
{"reason":"Forbidden: Not your user."}
```

现在，我们改用我们自己的用户试试：

```bash
curl -v -X PATCH localhost:8080/api/v1/secured/users/1 -H "Content-type: application/json" -H "Authorization: bearer 35d8cda1-0f54-411e-a2a1-b57c8cf42b75" -d '{"name": "test"}'
```

我们得到了更新后的结果！

```json
{"id":1,"password":null,"name":"test","age":null,"gender":null,"username":"test@example.com"}
```

如你所见，用户名现在是“`test`”。让我们验证一下它是否真的被持久化了。

```bash
curl -v -X GET localhost:8080/api/v1/secured/users/me -H "Content-type: application/json" -H "Authorization: bearer 35d8cda1-0f54-411e-a2a1-b57c8cf42b75"
```

确实如此！

```json
{"id":1,"password":null,"name":"test","age":null,"gender":null,"username":"test@example.com"}
```

我们希望你已经理解了其工作原理。大多数情况都大同小异。我们并不推崇`PUT`，而更倾向于用`PATCH`来编写所有代码，不过也可能存在一些需要使用`PUT`的场景。总之，`PUT`方法如果忘记实现某些部分，可能会导致错误，因为所有数据都会被覆盖。

至于`DELETE`，基本类似——我们将`id`作为路径变量接收并执行操作，这通常并不意味着真正的删除，而是停用。

我们已经为你准备了一个测试套件，可以开始编写一些测试了。现在进入这个主题吧！

### 测试

我们将有一个专门的章节介绍测试，会描述最常见的测试类型及其适用时机。不过，对我们刚编写的代码进行一些测试也是合理的。我们将进行一些单元测试，或者更准确地说，是集成测试，因为我们会用到数据库或认证系统等其他系统。

这类测试通常通过调用一组操作，并将结果与我们期望的结果进行断言来完成。让我们看看`/me`的例子。我们做的是：认证用户，然后调用`/me`端点，并期望返回的用户与会话中的用户（即我们认证的那个用户）相同。于是，我们编写了如下代码：

```java
@Test
public void getUserInTheSessionTest() throws Exception {
final MockHttpServletResponse result = mockMvc.perform(get("/api/v1/secured/users/me")
.header("Authorization", "bearer " + getAccessToken())
.contentType(MediaType.APPLICATION_JSON))
.andReturn()
.getResponse();
assertThat(result.getStatus()).isEqualTo(HttpStatus.OK.value());
final UserV1Dto user = readJson(result.getContentAsString(), UserV1Dto.class);
assertThat(user.getUsername()).isEqualTo(testUser.getUsername());
}
```

测试用户由`AbstractRestApiTest.java`类为每个测试预先设置。我们检查的是 HTTP 结果码是否为`OK`类型，并且返回的用户是否是我们认证时使用的实际用户。

我们该如何测试创建用户呢？需要覆盖几种情况，比如用有效数据创建用户，用无效数据（如无效的用户名或密码）创建，甚至尝试注册一个已存在的用户。下面就是针对后一种情况的测试。

```java
@Test
public void createAUserTwiceTest() throws Exception {
final MockHttpServletResponse result = mockMvc.perform(post("/api/v1/public/users")
.contentType(MediaType.APPLICATION_JSON)
.content(writeJson(UserV1Dto.builder().withUsername("ex1@example.com")
.withPassword("123456a$").build())))
.andReturn()
.getResponse();
assertThat(result.getStatus()).isEqualTo(HttpStatus.CREATED.value());
final MockHttpServletResponse result2 = mockMvc.perform(post("/api/v1/public/users")
.contentType(MediaType.APPLICATION_JSON)
.content(writeJson(UserV1Dto.builder().withUsername("ex1@example.com")
.withPassword("123456a$").build())))
.andReturn()
.getResponse();
assertThat(result2.getStatus()).isEqualTo(HttpStatus.CONFLICT.value());
}
```

第一次调用时，我们期望得到`CREATED` HTTP 状态码；第二次调用则期望`CONFLICT`错误码。请随意添加更多测试——熟悉测试框架吧！编写测试很有趣，而且能为你的代码在未来变更时提供保障。这是你代码的第一道防线，所以请善用它！为了运行测试，你需要一个测试数据库，但别担心，我们已经为你准备好了！切换到`liquibase`模块，然后运行

```
mvn liquibase:update -Ptest
```

这会在你的`/tmp`文件夹中创建一个测试数据库（再次提醒，Windows 用户可能需要修改路径）。现在切换回`rest-api`模块。如果你运行`mvn test`，将会运行该模块中的所有测试；你也可以通过指定类名仅运行一个类中的测试，如下所示：

```
mvn test -Dtest=RestApiUserTest
```

你甚至可以通过在测试变量中添加测试名称来指定单个测试：

```
mvn test -Dtest=RestApiUserTest#getUserInTheSessionTest
```

## 总结

在本章中，我们讨论了后端应用程序的结构化方式以及一些常用的技术。我们从定义数据库层开始，然后是服务层，一直到达应用的顶层入口点，即`rest-api`。

我们提供了一些实现示例，以便你能够接触使用 Java 的 Spring 框架进行后端开发。最后，我们创建了一些集成测试来覆盖部分代码库。

在下一章中，我们将开始实现应用的前端。我们会将其与刚完成的后端连接起来，包括认证和资源操作。敬请期待！