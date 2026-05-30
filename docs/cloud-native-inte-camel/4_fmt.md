# 四、使用 Apache Camel 访问数据库

我们在实现 API 或集成时所做的大部分工作是移动数据。我们提供数据，消费数据，转换数据，复制数据，等等。这样，我们可以让前端系统或自动化系统完成它们的任务。为了在我们的路由中提供这种能力，在某些时候，我们将需要持久化数据，或者从专门从事持久化和数据搜索的系统中读取数据。通常它会涉及到数据库。

现在有大量的各种各样的数据库。我们有传统的 SQL 和表格数据库，我们有面向文档的数据库，我们有图形数据库，等等。它们中的每一个都适合特定的用例，对于每一个用例，都有不同的解决问题的可能性。这是我在本章中不打算越过的界限。Camel 提供了各种各样的组件来访问大多数类型的数据库。我无法在这一章中涵盖所有的内容。所以这里我们将关注关系数据库，因为它们有更标准化的访问方法，并且仍然是最常见的用例之一。

从集成的角度来看，我希望您知道如何使用 Camel 访问数据库，以及您需要在 Quarkus 上进行的配置，这样当您遇到数据库集成案例时，您将知道如何使用这些工具访问它。您将看到维护数据一致性的机制以及如何处理应用异常。

像往常一样，当我们讨论本章的主要主题时，我们将参与关于集成模式的讨论。你还会学到新的 Camel 概念。

## 关系数据库

我们从关系数据库开始，这是最常见的数据库使用案例。您将看到如何利用 Java 数据库连接规范(JDBC)和 Jakarta 持久性 API (JPA ),通过 Quarkus 和 Camel 与数据库进行交互。

这本书涵盖了很多不同的技术和用例，因为 Camel 是一个非常广泛的工具。我想让您了解 Camel 是如何工作的，它的概念是什么，同时也给你一些最常见用例的实际例子。连接到关系数据库出现在十大常见用例列表中。

因为我们讨论了许多不同的主题，所以方法总是去寻找最常见的需求和特性，这些需求和特性展示了特定组件是如何工作的，以及为什么应该使用它。我会给你一个基本的例子，展示如何解决它。从那以后，你可以继续你的研究，尝试实现更复杂的用例。这一章也不例外。

我希望您已经熟悉了关系数据库，尤其是 Java 如何处理它们，但是如果您是 Java 初学者，请不要担心。你仍然能够执行本书中的例子，并且理解正在做的事情。

不再拖延，让我们看看例子。

### JPA 的持久性

您需要一个用例来演示如何在 Camel 中使用 JDBC 和 JPA，所以让我们使用一个您已经知道的用例:联系人列表 API。让我们用一个实际的数据库替换内存中的对象集。

首先在 IDE 中打开`contact-list-api-jpa`项目。首先，您必须分析本例中使用的扩展。看清单 4-1 中的`pom.xml`。

```
...
<dependencies>
  <dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-rest</artifactId>
  </dependency>
  <dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jackson</artifactId>
  </dependency>
  <dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jpa</artifactId>
  </dependency>
  <dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-h2</artifactId>
  </dependency>
</dependencies>
...

Listing 4-1Project contact-list-api-jpa pom.xml Snippet
```

你已经知道的前两个依赖项。您使用了`camel-quarkus-rest`来提供其余的 DSL 和`camel-quarkus-jackson`,这样您就可以自动绑定传入和传出的 JSON。另外三个将帮助您进行关系数据库连接。

您可能已经注意到,`quarkus-jdbc-h2`有一个不同于其他依赖项的组 id。这个库不是 Camel 组件，而是一个 Quarkus 扩展，为给定的数据库提供 JDBC 驱动程序，并允许配置 Camel 组件将使用的数据源，在本例中为`camel-quarkus-jpa`。我们一会儿会谈到它。

让我们检查一下路线是如何变化的。看清单 4-2 。

```
public class ContactListRoute extends RouteBuilder {

public static final String MEDIA_TYPE_APP_JSON = "application/json";

@Override
public void configure() throws Exception {

  rest("/contact")
     .bindingMode(RestBindingMode.json)
    .post()
      .type(Contact.class)
      .outType(Contact.class)
      .consumes(MEDIA_TYPE_APP_JSON)
      .produces(MEDIA_TYPE_APP_JSON)
      .route()
         .routeId("save-contact-route")
         .log("saving contacts")
         .to("jpa:" + Contact.class.getName())
     .endRest()
   .get()
    .outType(List.class)
    .produces(MEDIA_TYPE_APP_JSON)
    .route()
      .routeId("list-contact-route")
      .log("listing contacts")
      .to("jpa:" + Contact.class.getName()+"?query={{query}}")
    .endRest();
}
}

Listing 4-2ContactListRoute.java File
```

这条路线与前一章中的路线基本相同，但是做了一些小的改动，使用关系数据库来“持久化”数据。我在引号中使用 persist 这个词，因为我不是将数据保存在文件中，而是将该文件保存在持久存储单元中。对于这个例子，我使用 **H2** 作为嵌入式内存数据库。这将允许您运行这个示例，而不必在您的机器上配置数据库实例，但是您不需要修改任何东西来使用它。因为这段代码使用 JDBC 和 JPA，所以对关系数据库的访问是标准化的。因此，如果它是 JDBC 兼容的，那么使用什么关系数据库并不重要。

由于 Quarkus 的工作方式，您需要使用 Quarkus 项目提供的扩展(依赖项)。单纯使用数据库社区或数据库提供商提供的 JDBC 驱动程序可能无法达到预期的效果。

从如何保存联系人开始，在`post()`操作中，唯一改变的是`to("jpa:" + Contact.class.getName())`调用。不是调用 bean 将 POJO 保存在内存集合中，而是调用由`camel-quarkus-jpa`扩展提供的组件将 POJO 保存在数据库中。这个组件生成器只需要实体 bean 类名，以确保正确的主体类型。您已经发送了正确的类型，因为您正在使用 JSON 绑定将传入的 JSON 转换成您需要的实体 bean，即`Contact`类。

看看现在`Contact`类是怎么定义的。参见清单 4-3 。

```
@Entity
public class Contact {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    public Integer id;

    @Column(unique = true)
    public String name;
    public String email;
    public String phone;

    public Contact() { }

}

Listing 4-3Contact.java File
```

你可以看到这个类的一些简化。不再有重载的构造函数，也没有`hash()`或`equals()`的实现。这个类现在表示关系数据库中的一个表，因此做了一些改变来反映关系表的特征。例如，一个表需要一个主键，所以我添加了一个顺序数字属性，当你在那个表中插入一个新行并把它命名为“`id`”时，这个属性会自动生成。“`id`”属性用`@Id`和`@GeneratedValue`进行了注释，表示这是主键，因此每个没有 id 值的新条目都将获得一个由数据库中的 identity 列生成的 id 值。

现在查看清单 4-4 中的`application.properties`文件，并检查您是如何定义对数据库的访问的。

```
# datasource configuration
quarkus.datasource.db-kind = h2
quarkus.datasource.username = h2
quarkus.datasource.password = h2
quarkus.datasource.jdbc.url = jdbc:h2:mem:db;DB_CLOSE_DELAY=-1

# drop and create the database at startup
quarkus.hibernate-orm.database.generation=drop-and-create

query=select c from Contact c

Listing 4-4contact-list-api-jpa application.properties
```

Quarkus 中的大多数应用配置都是通过在`application.properties`文件中设置值来完成的，对于数据源也是如此。您只需要设置参数，Quarkus 就会为您创建连接工厂。我们来分析一下这些参数。

您首先用您将要使用的数据库设置`quarkus.datasource.db-kind`，在您的例子中是`H2`。

目前，除了`H2`，Quarkus 还提供以下选项:

*   Apache 德比

*   IBM DB2

*   马里亚 DB

*   搜寻配置不当的

*   关系型数据库

*   甲骨文数据库

*   一种数据库系统

用户名和密码是通用值。因为您使用的是嵌入式模式，所以您是在应用启动期间使用提供的信息创建数据库的，所以可以使用任何值。`quarkus.datasource.jdbc.url`有更多关于应该创建什么的信息。通过设置`mem:db`，你对`H2`说你想要创建一个名为`db`的内存数据库。只要 JVM 存在，您就希望该数据库在 JVM 中可用，这就是为什么`DB_CLOSE_DELAY`是负数的原因。剩下的配置与模式创建和用于搜索的 JPQL 查询相关。JPA 组件利用 Hibernate 作为 JPA 实现，您可以根据需要使用 Quarkus Hibernate 配置属性来设置 Hibernate。在这个例子中，您告诉 Hibernate，您希望在每次启动应用时重新创建数据库模式。这很有意义，因为每次应用启动时都会重新创建数据库本身。

搜索逻辑或 GET 操作也没有太大变化，但是现在您调用 JPA 组件来执行 JPQL 查询。通话中有新东西`to("jpa:"+Contact.class.getName()+"?query={{query}}")`。大括号之间的值取自属性文件。通过使用双括号，您可以访问属性文件中的值，并更改在路由中声明元素的方式。在这个例子中，您只设置了一个参数，但是您可以做更多的事情。

在未来的主题中，我们将更深入地探讨如何使用属性来编写 Camel 路线。现在，我们继续讨论对关系数据库的访问。

使用查询“`select c from Contact c`”可以返回 Contact 表中的每个条目，因为您使用的是 ORM，所以结果将是`Contact.class`的`List.class`。对于 HTTP 响应，该返回将自动转换为 JSON。

让我们试试这个应用。在您的终端上运行以下命令:

```
contact-list-api-jpa $ mvn quarkus:dev
```

您可以从搜索联系人条目开始。您知道那里什么也没有，但是您想检查应用的行为。你可以提出以下要求:

```
$ curl -v -w '\n' http://localhost:8080/contact
```

使用开关-v，这样您就知道 HTTP 响应代码是什么。您得到的响应应该类似于图 4-1 。

![img/514395_1_En_4_Fig1_HTML.jpg](img/514395_1_En_4_Fig1_HTML.jpg)

图 4-1

获取操作响应

如您所见，您从 API 获得了成功的响应。因为您还没有任何条目，所以您得到了一个空列表作为响应。不过，这可能是一种不受欢迎的行为。当您没有条目时，您可能希望用一个`204` HTTP 代码来响应，这意味着“`no content found.`”。在这种情况下，您需要在 JPA 组件响应之后添加验证逻辑，因为它总是会返回一个列表。

现在让我们使用 API 向数据库添加一个条目。在您的终端中运行以下命令:

```
$ curl -w '\n' -X POST 'http://localhost:8080/contact' \
-H 'Content-Type: application/json' \
--data-raw '{ "phone": "333333333", "name": "Tester Tester", "email": "tester@email.com"}'
```

您应该会收到类似于清单 4-5 的响应。

```
{
  "id": 1,
  "name": "Tester Tester",
  "email": "tester@email.com",
  "phone": "333333333"
}

Listing 4-5POST Operation Response
```

您没有发送 id，但是由于您的条目被保存，因此为其生成了一个新的 id。在这种情况下，JPA 组件的响应是数据库中的持久化对象。

在搜索它们之前，让我们再添加两个条目。在终端中运行以下命令:

```
$ curl -X POST 'http://localhost:8080/contact' \
-H 'Content-Type: application/json' \
--data-raw '{ "phone": "1111111", "name": "Jane Doe", "email": "jane.d@email.com"}'

$ curl -X POST 'http://localhost:8080/contact' \
-H 'Content-Type: application/json' \
--data-raw '{ "phone": "2222222", "name": "John Doe", "email": "john.d@email.com"}'
```

现在，您可以使用以下命令搜索联系人:

```
$ curl http://localhost:8080/contact
```

如果您只添加了这三个联系人，您的响应应该类似于清单 4-6 。

```
[{
  "id": 1,
  "name": "Tester Tester",
  "email": "tester@email.com",
  "phone": "333333333"
}, {
  "id": 2,
  "name": "Jane Doe",
  "email": "jane.d@email.com",
  "phone": "1111111"
}, {
  "id": 3,
  "name": "John Doe",
  "email": "john.d@email.com",
  "phone": "2222222"
}]

Listing 4-6GET Operation Response
```

### 使用 JPA 的参数化查询

在使用 JPA 组件的第一个示例中，您执行了一个简单的 find all 查询，但是通常您需要对查询进行参数化，以便只检索数据库中的特定条目。现在，您将学习如何使用 JPA 组件进行不同的搜索，以及如何将参数值动态传递给查询。

为了更多地了解 JPA 组件是如何工作的，您需要对`contact-list-api-jpa`项目做一些修改。让我们用一个新项目来代替在它上面应用更改:这个项目就是`contact-list-api-v2`。

在 IDE 中打开它。先来分析一下`RouteBuilder`；参见清单 4-7 。

```
public class ContactListRoute extends RouteBuilder {

    public static final String MEDIA_TYPE_APP_JSON = "application/json";

    @Override
    public void configure() throws Exception {

        declareInterface();
        declareGetListContactRoute();
        declareSearchContactByIdRoute();
        declareSaveContactRoute();

    }

    private void declareInterface(){
        rest("/contact")
        .bindingMode(RestBindingMode.json)
        .post()
            .type(Contact.class)
            .outType(Contact.class)
            .consumes(MEDIA_TYPE_APP_JSON)
            .produces(MEDIA_TYPE_APP_JSON)
            .to("direct:create-contact")
        .get()
            .outType(List.class)
            .produces(MEDIA_TYPE_APP_JSON)
            .to("direct:list-contacts")
        .get("/{id}")
            .outType(Contact.class)
            .produces(MEDIA_TYPE_APP_JSON)
            .to("direct:search-by-id");
    }

...

Listing 4-7 `ContactListRoute.java` Snippet

我决定改变我宣布路线的方式，因为现在路线开始变得有点复杂。我没有声明嵌套在 REST DSL 中的路由逻辑，而是决定将每个路由分开，并使用`direct`调用它们。这样我可以提高代码的可读性，并且通过小的部分来解释事情会更容易。

`declareInterface()`方法负责声明 REST API 接口。注意新的 GET 操作，但是这个操作使用了 path 参数。这个想法是，对于这种情况，您将总是检索单个结果，这就是为什么您将`outType()`改为`Contact.class`，而不是`List.class`。

先从`id`的搜索开始。看看清单 4-8 中的路由是如何实现的。

```
private void declareSearchContactByIdRoute(){
from("direct:search-by-id")
  .routeId("search-by-id-route")
  .log("Searching Contact by id = ${header.id}")
  .setBody(header("id").convertTo(Integer.class))

  .to("jpa:" + Contact.class.getName()+ "?findEntity=true");
}

Listing 4-8 `declareSearchByContactId` Method

```

这里，您在 JPA 组件声明中使用了一个新的查询参数`findEntity`。当`findEntity`设置为真时，组件将试图寻找在组件 URI 路径参数中声明的类的单个实例，在本例中为`Contact.class.getName()`。该组件将使用消息体作为选择操作的键。这就是你需要`header()` fluent builder 的原因。由于`Contact`类的键是一个`Integer`对象，fluent 构建器从消息头中提取作为 URL 参数传递的值，将其解析为一个`Integer`对象，并将其设置在消息体中。

让我们试试这部分代码。你不需要发送几个帖子请求就可以搜索到一些东西。看看资源目录中的`import.sql`文件(清单 4-9 )。

```
INSERT INTO CONTACT(NAME,EMAIL,PHONE,COMPANY) VALUES
('John Doe','john.d@email.com','1111111','MyCompany');
INSERT INTO CONTACT(NAME,EMAIL,PHONE,COMPANY) VALUES
('Jane Doe','jane.d@email.com','2222222','MyCompany');
INSERT INTO CONTACT(NAME,EMAIL,PHONE,COMPANY) VALUES
('Tester Test','test@email.com','00000000','Another Company');

Listing 4-9 `import.sql` File

```

这个文件用于在 Hibernate 创建模式后执行 DML 命令。这样，在开始测试之前，您可以运行几个 insert 命令来填充数据库。如果您想添加更多的条目，您仍然可以使用 POST 操作，但是现在您不需要这样做来测试搜索。

启动应用，并在终端中运行以下命令:

```
contact-list-api-v2 $ mvn quarkus:dev

```

您可以像这样通过`id`开始搜索:

```
$ curl -w '\n' http://localhost:8080/contact/2

```

结果应该如图 4-2 所示。

![img/514395_1_En_4_Fig2_HTML.jpg](img/514395_1_En_4_Fig2_HTML.jpg)

图 4-2

按 Id 响应搜索

现在，让我们看看列表搜索路线是什么样子的；参见清单 4-10 。

```
private void declareGetListContactRoute(){
 from("direct:list-contacts")
 .routeId("list-contact-route")
 .choice()
 .when(simple("${header.company} != null"))
  .log("Listing contacts by company = ${header.company}")
  .to("jpa:" + Contact.class.getName()+ "?query={{query.company}}&parameters=#mapParameters")
 .otherwise()
  .to("jpa:"+Contact.class.getName()+"?query={{query.all}}");
}

Listing 4-10 `declareGetListContactRoute` Method

```

现在，list contacts route 将能够进行两种不同的搜索，检索所有联系人，或者查找给定公司的联系人。您可能已经注意到，在 insert 语句中，一个新字段被添加到了实体`Contact`中，即 company。此字段表示联系人列表中联系人的一些共同之处，有助于举例说明使用特定动态参数进行搜索的工作方式。

您必须使用带有选择的条件流，因为两个搜索具有相同的路径和方法。唯一的区别是，当您想要基于公司进行搜索时，您必须在 HTTP 请求中将公司名称作为查询参数进行传递。所以你检查`header.company`是否为空，如果不是，你基于公司名称进行搜索。否则，您将检索所有条目。如果您查看`query.company`属性值，您会发现现在您在 JPQL 查询中使用了“`where`”子句。参见清单 4-11 。

```
...
query.all=select c from Contact c
query.company=select c from Contact c where c.company = :company

Listing 4-11 `application.properties` File Snippet

```

该查询使用一个命名参数`:company`作为`where`子句的条件。如果您返回到路由并查看 JPA 组件声明，除了查询之外，您还将一个 bean 引用作为参数用“`parameters=#mapParameters`”传递。此查询参数需要一个对`Map<String,Object>`对象的引用。看看清单 4-12 所示的类中的最后一个方法。

```
@Produces()
@Named("mapParameters")
public Map createMapParameters(){
  Map<String, Object> parameters = new HashMap<>();
  parameters.put("company", "${header.company}" );
  return  parameters; }

Listing 4-12createMapParameters Method
```

您正在使用 CDI 注册一个包含查询所需参数的命名 bean。您使用 JPQL 命名参数作为映射的键，并且可以将任何对象设置为值。在这种情况下，您使用一个`Simple`表达式来动态地从每个交换的消息头中检索值。由于头返回值将是一个`String`对象，所以不需要担心对象解析。

我们来试试这些操作。在应用运行时，执行以下命令以返回所有条目:

```
$ curl http://localhost:8080/contact
```

要根据公司名称进行搜索，您可以使用以下命令:

```
$ curl http://localhost:8080/contact?company=Another%20Company
```

在本例中，将只返回一个结果，如图 4-3 所示，因为您只有一个公司名称等于“`Another Company.`的条目

![img/514395_1_En_4_Fig3_HTML.jpg](img/514395_1_En_4_Fig3_HTML.jpg)

图 4-3

按公司名称搜索响应

您还可以使用头以更动态的方式传递参数。清单 4-13 显示路线。

```
private void declareGetListContactRoute(){
from("direct:list-contacts")
.routeId("list-contact-route")
.choice()
.when(simple("${header.company} != null"))
.log("Listing contacts by company = ${header.company}")
.process(new Processor() {
  @Override
  public void process(Exchange exchange) throws Exception {
    Map<String, Object> parameters = new HashMap<>();
    parameters.put("company", "${header.company}" );
    exchange.getMessage().setHeader(
       JpaConstants.JPA_PARAMETERS_HEADER, parameters);
  }
})
.to("jpa:"+Contact.class.getName()+"?query={{query.company}}")
.otherwise()
.to("jpa:"+Contact.class.getName()+"?query={{query.all}}");
}

Listing 4-13Alternative Way to Pass Parameters
```

正如您所看到的，在这个例子中，您不需要在组件配置中将 bean 引用作为查询参数传递。使用`JPA_PARAMETERS_HEADER`头动态发送参数。

特别是对于这个例子，第一种方法更好，因为您没有真正改变参数值，因为您正在使用`Simple`。在这里，当您需要使用仍然需要动态传递的不同对象类型时，您有了一个参考。

### 处理

在处理数据库时，一个非常重要的问题是如何使数据保持一致的状态。当然，数据库已经实现了许多保证数据一致性的机制，但是数据库不能控制访问它的应用是否正在执行正确的操作来改变数据库状态。我所说的正确操作是指改变数据库状态，并使其与使用它的系统或应用保持一致。

当您开发路由时，大多数情况下您将连接至少两个不同的端点。在前面的例子中，您对数据库使用了 REST 接口，并使用 Camel 实现了数据库中持久化的 REST 服务。尽管这是一个完全功能性的实现，但这不是一个集成。您只是使用 Camel 来实现一项服务。

让我们将持久性需求放在一个集成场景中。看图 4-4 。

![img/514395_1_En_4_Fig4_HTML.jpg](img/514395_1_En_4_Fig4_HTML.jpg)

图 4-4

集成期间保持数据

> *假设你在一家公司工作，该公司的应用需要访问合作伙伴提供的特定系统。不是直接访问系统，而是由架构团队决定，应用应该通过一个集成层来使用该服务，除了其他事情之外，该层应该通过将请求保存在数据库中来审核发送到合作伙伴系统的内容。*

在一个粗略且过于简单的表示中，路线可能看起来像清单 4-14 。

```
from("{{rest.interface.definition}}")
.to("{{database.component.definition}}")
.to("{{partner.system.endpoint}}");

Listing 4-14Model Route
```

在一个理想的世界里，这每次都行得通，但是这个世界从来都不是我们所期望的那样，不是吗？如果合作伙伴的系统在交易过程中出现故障，会发生什么情况？数据库中可能有他们从未收到的请求条目。这将在您的数据库数据中产生不一致，它不能反映集成中真正发生的事情。

为了解决这一问题和许多其他同步情况，您可以在路由中实现事务。

让我们看看如何用 Camel 解决这个问题。在您的 IDE 中打开`contact-list-api-transacted`项目。让我们从分析清单 4-15 中的`RouteBuilder`开始。

```
public class ContactListRoute extends RouteBuilder {

@Override
public void configure() throws Exception {

rest("/contact")
.bindingMode(RestBindingMode.json)
.post()
  .type(Contact.class)
  .outType(Contact.class)
  .consumes(APP_JSON)
  .produces(APP_JSON)
  .route()
    .routeId("save-contact-route")
    .transacted()
    .log("saving contacts")
    .to("jpa:" + Contact.class.getName())
    .log("Pausing the Transaction")
    .process(new Processor() {
    @Override
    public void process(Exchange exchange) throws Exception {
        Thread.sleep(7000);
    }
    })
    .log("Transaction Finished")
  .endRest()
.get()
  .outType(List.class)
  .produces(APP_JSON)
  .route()
    .routeId("list-contact-route")
  .to("jpa:"+Contact.class.getName()+ "?query={{query.all}}");
}
}

Listing 4-15ContactListRoute.java Snippet
```

我对这个例子做了一些修改。我简化了搜索，所以现在只有搜索。我还删除了`import.sql`，因为我们在测试中不需要数据库中的任何条目，但是主要的变化是在保存联系路径上。`transacted()`调用表明我们希望这些路由交换执行被处理，这意味着路由中的操作只有在交换完成时才会被提交。

事务行为取决于所使用的组件。并不是所有的都支持事务。它们必须能够在失败的情况下执行后期提交和回滚操作，例如，这对于 HTTP 客户端来说是不可能的。在这种情况下，我们使用与事务兼容的 JPA 组件，它将自动加入事务。

为了实现这一点，需要另一种配置。请看清单 4-16 中的`pom.xml`。


```
...
<dependencies>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-rest</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-jackson</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-jdbc-h2</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-jta</artifactId>
    </dependency>
  </dependencies>
```

**Listing 4-16** `pom.xml` 文件依赖项片段

如果你查看`camel-quarkus-jpa`的依赖项，你会看到`quarkus-hibernate-orm`。如前所述，Hibernate 是 Quarkus 选择的 JPA 实现。该扩展使用`quarkus-narayana`实现 JTA (Jakarta Transaction API)。因此，要使这个事务管理器对 Camel 可用，您需要`camel-quarkus-jta`扩展。它使 Camel 能够使用 Narayana 事务管理器作为事务策略。

让我们试试这个代码。打开三个终端窗口或标签。其中一个将用于运行应用。第二个用于发送 POST 请求，将实体保存到数据库中，第三个用于将数据持久化到数据库中。

在第一个窗口或选项卡中，运行以下命令:

```
contact-list-api-transacted $ mvn quarkus:dev
```

一旦应用启动，您可以像这样发送帖子:

```
$ curl -X POST 'http://localhost:8080/contact' -H 'Content-Type: application/json' --data-raw '{ "phone": "2222222", "name": "John Doe", "email": "john.d@email.com"}'
```

JPA 调用完成后，线程会休眠 7 秒钟。这将证明，即使您已经“处理”了更改，数据也没有在数据库中持久化，因为事务没有被提交。

在第三个窗口中，您可以列出如下联系人:

```
$ curl http://localhost:8080/contact
```

您将看到，在这 7 秒钟内，window cURL 将只返回一个空列表，但是一旦 7 秒钟过去，您将在应用日志中看到“`Transaction Finished`”，GET 请求将返回您在 POST 命令中发送的实体。

配置事务时要记住的一件重要事情是如何定义事务边界。我说的界限是指你的事务应该在哪里开始，在哪里结束。这可以通过为事务设置适当的传播行为来实现。

有六种传播策略可供选择。他们是

*   `PROPAGATION_REQUIRED`:默认选项。如果没有启动事务，则启动事务，或者保持现有的事务。

*   `PROPAGATION_REQUIRES_NEW`:如果没有启动，则启动一个事务。如果有一个已启动，它会挂起它并启动一个新的。

*   `PROPAGATION_MANDATORY`:如果没有启动事务，它会启动一个异常。

*   `PROPAGATION_SUPPORTS`:有事务就加入；否则，它不处理任何事务。

*   `PROPAGATION_NOT_SUPPORTED`:如果有事务，它将被该边界挂起，该流程部分将在没有事务的情况下工作。

*   `PROPAGATION_NEVER`:如果有交易，则发起异常。它不需要交易就可以工作。

在示例中，我们将使用默认选项，因为这是最常见的情况。

第一个示例旨在展示提交过程是如何工作的，但是事务的另一个非常重要的功能是在失败的情况下回滚操作。我们来测试一下。在`contact-list-api-transacted`项目的`ContactListRoute.java`中执行清单 4-17 中的更改，这里不使用线程休眠，而是抛出一个异常。

```
...
.process(new Processor() {
    @Override
    public void process(Exchange exchange) throws Exception {
        throw new Exception("Testing Rollback Exception.")
    }
})
...
```

**Listing 4-17** `ContactListRoute.java` 更改

如果已经停止，请再次运行该应用。尝试发出另一个发布请求。您将收到一个错误，一个包含栈跟踪的 HTML 响应页面。如果您尝试列出所有联系人，您将收到一个空列表作为响应。

该事务防止您将数据库置于不一致的状态。手术还没结束，所以你不可能在数据库里登记。

现在移除`transacted()`调用。您可以这样注释该行:`//.transacted()`

做同样的测试。您仍然会收到一条错误消息作为响应，但是现在您的数据库中有了一个不应该存在的条目。

为了正确处理事务，您还需要指定处理故障的方法。到目前为止，我一直以乐观的方式编码，不考虑某些操作在执行过程中可能会失败。很明显，这里的目的是让代码简单易懂，但我也想特别谈谈 Camel 提供异常处理的不同方式。接下来我们将深入探讨这个问题。

## 处理异常

预料到可能发生的异常并为它们做好准备是一个非常重要的编程实践，当我们谈论集成时更是如此。我们不能真正相信另一边的东西，即使是我们自己编写的应用。网络并不总是可靠的，应用可能会崩溃，硬件可能会出现故障，因此我们需要让应用准备好处理异常，以避免丢失数据或使系统处于不一致的状态。接下来，您将看到用 Camel 处理异常的不同方法。

### 尝试-捕捉-最终

类似于我们使用 Java 处理异常时所做的，Camel 也有可以在路由声明中使用的`try/catch/finally`子句。让我们看一些如何做的例子。

首先在 IDE 中打开`camel-try-catch`项目。让我们分析清单 4-18 中显示的`TryCatchRoute.java`文件。

```
public void configure() throws Exception {
rest("/tryCatch")
.bindingMode(RestBindingMode.json)
.post()
.type(Fruit.class)
.outType(String.class)
.consumes(APP_JSON)
.produces(TEXT_PLAIN)
.route()
 .routeId("taste-fruit-route")
 .doTry()
   .choice()
   .when(simple("${body.name} == 'apple' "))
     .throwException(new Exception("I don't like this fruit"))
   .otherwise()
     .setBody(constant("I like this fruit!"))
 .endDoTry()
 .doCatch(Exception.class)
   .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(500))
   .setBody(exceptionMessage())
 .doFinally()
   .setHeader(Exchange.CONTENT_TYPE,constant(TEXT_PLAIN))
   .log("Exchange processing completed!")
.endRest();
}
```

**Listing 4-18** `TryCatchRoute.java` 代码片段


这条路线有一个简单的逻辑来演示`try/catch/finally`如何与 Camel 一起工作。这个 REST API 有一个单独的操作，它接收一个作为 JSON 的`Fruit.class`对象，并验证水果名称是否为“`apple`”。如果是“`apple`”，抛出异常说“`I don't like this fruit`”；否则，它会用一个简单的短语“`I like this fruit!`”来响应。所以我把这条路线叫做`taste-fruit-route`。顺便说一下，我确实喜欢苹果：这只是一个例子。

这里的一个新东西是你如何使用`Simple`语言来执行一个方法。通过设置“`${body.name}`”你知道体内的对象有一个方法叫`name`，返回的是一个你可以和字符串`apple`比较的对象。让我们看看清单 4-19 中的`Fruit.java`文件。

```java
@Entity
public class Fruit {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Integer id;

  @Column(unique = true)
  private String name;

  public String getName() {

      return name;
  }

  public void setName(String name) {
      this.name = name;
  }

  public Integer getId() {
      return id;
  }

  public void setId(Integer id) {
      this.id = id;
  }
}
```

**Listing 4-19** `Fruit.java` 文件

在前面的例子中，我为类属性使用了公共访问修饰符，以使代码更小，但是在这个例子中，我需要一个方法来使`Simple`表达式工作，这就是我选择使用 getters 和 setters 的原因。

为了使用`Simple`进行方法调用，您需要将`camel-quarkus-bean`扩展添加到项目中。

一旦满足条件，就使用 DSL `throwException()`抛出一个异常。这个异常将被您的`doCatch()`子句捕获，该子句将通过设置正确的响应头和适当的消息给客户端来处理这个异常。如果抛出异常，`doFinally()`子句将被独立执行，因此您可以使用它为响应设置正确的`Content-Type`，并记录交换处理已完成。

`exceptionMessage()`调用是一个值构建器，它封装了一个像这样的`Simple`表达式：`"${exception.message}"`。

我们来测试一下这条路线。打开终端并运行应用：

```bash
camel-try-catch$ mvn quarkus:dev
```

您可以发送这样的请求：

```bash
$ curl -w '\n' -X POST http://localhost:8080/tryCatch \
-H 'Content-Type: application/json' -d '{"name":"grape"}'
```

由于这不是苹果，所以你不会落入例外，如图 4-5 。

![img/514395_1_En_4_Fig5_HTML.jpg](img/514395_1_En_4_Fig5_HTML.jpg)

**图 4-5** TryCatch 路由响应

尝试一个将导致引发异常的请求：

```bash
$ curl -w '\n' -X POST http://localhost:8080/tryCatch \
-H 'Content-Type: application/json' -d '{"name":"apple"}'
```

你会得到如图 4-6 的答案。

![img/514395_1_En_4_Fig6_HTML.jpg](img/514395_1_En_4_Fig6_HTML.jpg)

**图 4-6** 会引发异常。

如您所见，`try/catch/finally`的工作方式与 Java 语言非常相似。您可以有多个`doCatch()`子句，您可以将一个`try/catch/finally`嵌套在一个`doTry()`中，等等。

让我们看看带有`try/catch`的事务处理路由是什么样子的。在与之前相同的项目中，打开`TryCatchTransactedRoute.java`文件，如清单 4-20 所示。

```java
public class TryCatchTransactedRoute extends RouteBuilder {

@Override
public void configure() throws Exception {
rest("/tryCatchTransacted")
  .bindingMode(RestBindingMode.json)
  .post()
    .type(Fruit.class)
    .outType(String.class)
    .consumes(APP_JSON)
    .produces(TEXT_PLAIN)
    .route()
      .transacted()
      .routeId("save-fruit-route")
     .doTry()
     .to("jpa:" + Fruit.class.getName())
     .choice()
     .when(simple("${body.name} == 'apple' "))
     .throwException(new Exception("I don't like this fruit"))
        .otherwise()
        .setHeader(Exchange.CONTENT_TYPE,constant(TEXT_PLAIN))
        .setBody(constant("I like this fruit!"))
      .endDoTry()
      .doCatch(Exception.class)
        .setHeader(Exchange.HTTP_RESPONSE_CODE,constant(500))
        .setHeader(Exchange.CONTENT_TYPE,constant(TEXT_PLAIN))
        .setBody(exceptionMessage())
        .markRollbackOnly()
    .endRest()
  .get()
    .outType(List.class)
    .produces(APP_JSON)
    .route()
     .routeId("list-fruits")
     .to("jpa:"+Fruit.class.getName()+"?query={{query.all}}");
  }
}
```

**Listing 4-20** `TryCatchTransactedRoute.java`

这条路线与前一条不同。它不仅会分析水果名称，还会在数据库中保存一个水果。水果名称必须有唯一的值，正如您在`Fruit`类声明中看到的，如果您试图用重复的名称保存水果，将会抛出一个违反约束的异常。这个路径还有一个 GET 操作，允许您从数据库中检索一个水果列表。

你可能已经注意到的一件事是没有`doFinally()`子句。这是因为您必须处理事务回滚的方式。如果你分析`doCatch()`块，最后一步是`markRollbackOnly()`。这意味着您将在此时回滚事务，但不会抛出异常，这意味着异常得到了正确处理。在这之后，什么都不会执行，这就是为什么要在调用之前通过设置消息头和消息体来准备响应。这也是你在这里没有使用`doFinally()`的原因。只有在没有异常发生的情况下，它才会被执行。

测试这条路线。在应用运行的情况下，运行以下命令两次：

```bash
$ curl -X POST http://localhost:8080/tryCatchTransacted \
-H 'Content-Type: application/json' -d '{"name":"pineapple"}' -w '\n' -v
```

在您第二次请求时，您将收到类似于图 4-7 的内容。

![img/514395_1_En_4_Fig7_HTML.jpg](img/514395_1_En_4_Fig7_HTML.jpg)

**图 4-7** TryCatchTransacted 路由响应

内容类型和 HTTP 状态代码正是您在`doCatch()`块中设置的，响应主体是异常消息。

现在试着发送“`apple`”作为请求：

```bash
$ curl -X POST http://localhost:8080/tryCatchTransacted \
-H 'Content-Type: application/json' -d '{"name":"apple"}'
```

然后检查数据库中是否有"`apple`":

```
$ curl http://localhost:8080/tryCatchTransacted
```

使用`transactioned plus try/catch`允许您捕获异常，向客户端提供经过处理的响应，并回滚可能导致数据库不一致的操作，但这不是唯一的方法。让我们学习一个新的。

### 错误处理程序

使用`try/catch/finally`是处理局部异常的一种简单方法，在这种情况下，您可以捕获路径内给定块的异常。我决定从它们开始，因为它们类似于我们在 Java 语言中所拥有的，但是除了路由中的映射块之外，还有其他方法来处理异常。让我们看看他们。

Camel 附带了处理异常的预定义策略，称为错误处理程序。有四种错误处理程序，它们分为两类，事务处理和非事务处理。

未交易的有

*   `DefaultErrorHandler`:默认错误处理程序。它会将异常传播回调用者。

*   `DeadLetterChannel`:它允许消息在发送到死信端点之前重新传递。

*   当你想使用任何一个提供的错误处理程序时，使用它。

对于事务处理的路由，我们有`TransactionErrorHandler`，这是这种路由的默认错误处理程序。

尽管我以前没有提到过错误处理程序，但我们一直在使用它们。如果以您正在测试的事务处理路由为例，如果您在测试期间查看日志，您将会看到如下日志条目:

```
[org.apa.cam.jta.TransactionErrorHandler] (vert.x-worker-thread-3) Transaction rollback (0x2627d493) redelivered(false) for (MessageId: 0C577FF9615449E-0000000000000001 on ExchangeId: 0C577FF9615449E-0000000000000001) due exchange was marked for rollbackOnly
```

这是一个关于`TransactionErrorHandler`如何工作的例子。您不必配置它。因为您的路由是事务性的，如果没有指定一个`TransactionErrorHandler`,将会创建一个新的路由并分配给该路由。

不再拖延，让我们看看如何配置错误处理程序。

首先在 IDE 中打开`camel-dead-letter`项目。这个项目有三个不同的`RouteBuilders`，每个都有不同的目的。让我们从负责声明您将与之交互的接口的`RouteBuilder`开始。打开清单 4-21 所示的`RestRoute.java`文件。

```
public class RestRoute extends RouteBuilder {

  @Override
  public void configure() throws Exception {

    rest("/deadLetter")
    .consumes(TEXT_PLAIN)
    .produces(TEXT_PLAIN)
    .post()
    .route()
     .routeId("rest-route")
     .log("Redirecting message")
     .wireTap("seda:process-route")
     .setBody(constant("Thanks!"))
    .endRest();

  }
}
```

Listing 4-21 `RestRoute.java` File

在本例中，您公开了一个 REST 接口，该接口接受带有`text/plain`主体的 POST 请求。然后，接收到的消息被*窃听*到使用 SEDA 组件的另一个路由，之后，在向客户端返回响应之前，消息体被更改。

首先，我们先明确一下`wiretap()`是什么。Wire Tap 是一种集成模式，它允许使用来自原始交换的数据复制交换或生成新的交换，并将其异步发送到另一个端点。这里的消息模式是`inOnly`，因为主路由不会等待端点响应。

另一个对路线开发很有价值的新事物是 SEDA。该组件基于分阶段的事件驱动架构，将创建一个内存队列，以便您可以在不同的线程中处理消息。通过这种方式，您可以异步发送消息副本，由另一个线程进行处理。

看看清单 4-22 中显示的声明 SEDA 消费者的`RouteBuilder`。

```
public class ProcessRoute extends RouteBuilder {

@Override
public void configure() throws Exception {

    errorHandler(deadLetterChannel("seda:dead-letter")
    .maximumRedeliveries(1)
    .useOriginalMessage()
    .onExceptionOccurred(new Processor() {
      @Override
      public void process(Exchange exchange) throws Exception
      {
        log.error("Exception Message : " +
           exchange.getException().getMessage()) ;
        log.error("Current body:\"" +
             exchange.getMessage().getBody() +"\"");
      }
    }));

    from("seda:process-route")
    .routeId("process-route")
    .bean("exceptionBean")
    .log("Message Processed with body : ${body}");

    }
}
```

Listing 4-22 `ProcessRoute.java`

这条路线背后的想法是向您展示使用错误处理程序的不同可能性。这里您声明了一个`deadLetterChannel`错误处理程序，并设置了一些策略来定义这个错误处理程序应该如何工作。

有两种方法可以声明错误处理程序，即使用路径生成器范围或使用路径范围。在本例中，您使用的是路由生成器作用域，因此如果您在此路由生成器中添加另一个路由器，此新路由也将使用已定义的配置(除非它是事务处理路由)。由于这个错误处理程序的例子影响了一个单一的路由，您可以像清单 4-23 那样声明它。

```
@Override
public void configure() throws Exception {

from("seda:process-route")
.routeId("process-route")
.errorHandler(deadLetterChannel("seda:dead-letter")
  .maximumRedeliveries(1)
  .useOriginalMessage()
  .onExceptionOccurred(new Processor() {
  @Override
  public void process(Exchange exchange) throws Exception {
    log.error("Exception Message : " +
       exchange.getException().getMessage());
    log.error("Current body: \"" +
      exchange.getMessage().getBody()+"\"");
  }
  }))
.bean("exceptionBean")
.log("Message Processed with body : ${body}");

 }
}
```

Listing 4-23 `ProcessRoute` with Route Scope

观察错误处理程序配置。第一个参数是设置在所有尝试之后消息应该发送到哪里。在这里，您将发送原始消息，即发送到 SEDA 队列的消息，在对"`seda:dead-letter`"重试一次后，当重试期间出现异常时，将调用一个处理器来记录有关交换的一些信息。

让我们看看死信路线是什么样子的。打开清单 4-24 所示的`DeadLetterRoute.java`文件。

```
public class DeadLetterRoute extends RouteBuilder {

    @Override
    public void configure() throws Exception {

        from("seda:dead-letter")
        .routeId("dlq-route")
        .log("Problem with request \"${body}\"");

    }

}
```

`Listing 4-24 DeadLetterRoute.java File`

这个路由唯一做的事情就是记录它收到的消息体。这将帮助我演示不同的配置如何影响路由逻辑。

关于流程路线，最后要评论的是被调用的 bean。该 bean 将根据处理尝试的次数生成异常。让我们检查一下。打开清单 4-25 所示的`ExceptionBean.java`文件。

```
@Singleton
@Named("exceptionBean")
@Unremovable
public class ExceptionBean {

    private static final Logger LOG = Logger.getLogger(ExceptionBean.class);

    int counter;

    public void analyze(Message message) throws Exception{

        ++counter;

        LOG.info("Attempt Number " + counter);

        message.setBody(UUID.randomUUID().toString());

        if(counter < 3){
            throw new Exception("Not Now!");
        }
    }
}
```

`Listing 4-25 ExceptionBean.java File`

这个 singleton 有一个`int`计数器来记录路由尝试的次数。它通过设置一个随机 UUID 来改变主体，如果尝试的次数少于三次，它将抛出一个异常，这将激活错误处理程序。

所以我们来试试吧。打开终端，运行以下命令启动应用:

```
camel-dead-letter $ mvn quarkus:dev
```

一旦应用启动并运行，您可以像这样向 REST API 发送一个请求:

```
$ curl -X POST  http://localhost:8080/deadLetter -H 'Content-Type: text/plain' -d "testing dead letter"
```

查看应用日志。它将像清单 4-26 一样。

```
[rest-route] [INFO] Redirecting message
[co.ap.in.ExceptionBean] [INFO] Attempt Number 1
[co.ap.in.ro.ProcessRoute] [ERROR] Exception Message : Not Now!
[co.ap.in.ro.ProcessRoute] [ERROR] Current body: "7b3cc16c-d409-4166-b12d-b23299729999"
[co.ap.in.ExceptionBean] [INFO] Attempt Number 2
[co.ap.in.ro.ProcessRoute] [ERROR] Exception Message : Not Now!
[co.ap.in.ro.ProcessRoute] [ERROR] Current body: "2520a0db-a75c-4324-9f0c-722aa073c60d"
[dlq-route] [INFO] Problem with request "testing dead letter"
```

`Listing 4-26 Application Logs Snippet`

正如您在日志中看到的，有两次尝试让 bean 调用工作。在每一次尝试中，在抛出异常之前都修改了消息体，但是当错误处理程序达到重试次数的限制时，"`dlq-route`"就会收到原始消息并打印出来。

您可以进行第二次请求，现在不会抛出任何异常。您将会看到如下的日志条目:

```
[process-route] [INFO] Message Processed with body : cb65c846-993a-4835-9e90-f077961f90b2
```

这意味着`process-route`能够进行到最后一步。

您还可以探索其他策略和参数，比如在每次重试之间添加一个延迟，使用修改后的消息并将其发送到死信地址，或者甚至根据表达式语言定义重试的截止时间。设置错误处理程序时有很多可能性。在考虑如何处理异常时，请记住这一点:

*   我故意放了一个异步`inOnly`例子。我对死信配置所做的不适合需要向客户端提供同步答案的消费者。在本例中，我们正在处理可以在以后处理的消息，拥有一个可以保存消息的死信通道有助于在将来重放它们，或者只是进行故障排除。

*   在这个例子中，我使用一个 bean 强制一个异常，但是它可以是任何可以抛出异常的组件。在这种情况下，您可以使用 redelivery 来重试对组件的调用。当我们访问一个可能暂时没有响应的外部端点时，这一点特别有趣。

让我们继续学习处理异常的新方法。

### 一个例外条款

您看到了如何使用`try/catch/finally`处理异常来包围 route 块。在错误处理程序示例中，演示了如何以更通用的方式处理异常，在路线生成器级别或路线级别定义错误处理程序。使用这种新方法，您仍然可以用这种更广泛的方式来分配处理程序，并根据异常类型来专门化它们。让我们来学习一下`onException()`子句。

在您的 IDE 中，打开`camel-on-exception`项目。这个项目有三个路径构建器，演示了使用`onException()`的不同方法。让我们从一条`non-transacted`类型的路线开始，因此打开清单 4-27 中所示的`OnExceptionRoute.java`文件。

```
public class OnExceptionRoute extends RouteBuilder {

@Override
public void configure() throws Exception {

onException(Exception.class)
.handled(true)
.log(LoggingLevel.ERROR, "Exception Handled")
.setHeader(Exchange.HTTP_RESPONSE_CODE, constant(500))
.setBody(exceptionMessage());

onException(DontLikeException.class)
.handled(true)
.log(LoggingLevel.ERROR,"DontLikeException Handled")
.setHeader(Exchange.HTTP_RESPONSE_CODE, constant(500))
.setBody(constant("There is a problem with apples, try another fruit."));

rest("/onException")
  .bindingMode(RestBindingMode.json)
  .post()
    .type(Fruit.class)
    .outType(String.class)
    .consumes(APP_JSON)
    .produces(TEXT_PLAIN)
    .route()
      .routeId("taste-fruit-route")
      .choice()
      .when(simple("${body.name} == 'apple' "))
        .throwException(new DontLikeException())
      .otherwise()
        .throwException(new Exception("Another Problem."))
      .end()
      .log("never get executed.")
     .endRest();
 }}
```

`Listing 4-27 OnExceptionRoute.java File`

您又回到了水果的例子，但是这一次无论您选择哪个水果，都会抛出一个异常(但是如果您在请求中发送`"apple"`,它会有不同的响应消息。).

这里的想法是向您展示您可以在相同的路径中处理不同种类的异常，也向您展示您可以有不同的`onException()`声明范围。

这里我使用了 route builder 范围，因为只有一条路由，这使得路由可读性更好。

两个声明的异常是`handle()`，这意味着这些异常不会传播回调用者，在本例中是 HTTP 客户端。通过说异常已被处理，如果路由是`inOut`，执行将在抛出异常的地方停止，并且在将响应发送回客户端之前执行`onException()`块。这就是为什么行`log("never get executed.")`永远不会被执行。

试试这段代码。从终端启动应用:

```
camel-on-exception $ mvn quarkus:dev
```

一旦应用启动，发送如下请求:

```
$ curl -w '\n' -X POST http://localhost:8080/onException \
-H 'Content-Type: application/json' -d '{"name": "apple"}'
```

您将得到如图 4-8 所示的响应。

![img/514395_1_En_4_Fig8_HTML.jpg](img/514395_1_En_4_Fig8_HTML.jpg)

图 4-8

一个例外路由响应

当谈到事务路由时，使用`onException()`并没有什么不同。你只需要记住你需要标记回滚的路径。请看清单 4-28 中的`OnExceptionTransactedRoute.java`文件示例。

```
public class OnExceptionTransactedRoute extends RouteBuilder {

@Override
public void configure() throws Exception {
rest("/onExceptionTransacted")
  .bindingMode(RestBindingMode.json)
  .post()
    .type(Fruit.class)
    .outType(String.class)
    .consumes(APP_JSON)
    .produces(TEXT_PLAIN)
    .route()
      .routeId("save-fruit-route")
      .onException(Exception.class)
       .handled(true)
       .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(500))
       .setHeader(Exchange.CONTENT_TYPE, constant(TEXT_PLAIN))
       .setBody(exceptionMessage())
       .markRollbackOnly()
      .end()
      .transacted()
      .to("jpa:" + Fruit.class.getName())
     .choice()
     .when(simple("${body.name} == 'apple' "))
     .throwException(new Exception("I don't like this fruit"))
     .otherwise()
        .setHeader(Exchange.CONTENT_TYPE,constant(TEXT_PLAIN))
        .setBody(constant("I like this fruit!"))
    .endRest()
  .get()
   .outType(List.class)
   .produces(APP_JSON)
   .route()
    .routeId("list-fruits")
    .to("jpa:"+Fruit.class.getName()+"?query={{query.all}}" );

    }
}
```

Listing 4-28 `OnExceptionTransactedRoute.java` File

在本例中，您在一个路由范围中使用了`onException()`，并且和前面的例子一样，将异常标记为`handled(true)`。在`onException()`块中，通过设置消息头和消息体来准备对客户端的响应。一旦完成所需的设置，就可以将交换设置为回滚。

这条路线就像`try/catch`的例子一样。它将回滚任何带有“`apple`”的条目，以及任何具有先前保存的名称的条目。它还有一个 GET 操作，因此您可以检查数据库中的值。

在应用仍在运行的情况下，发送一个将被 API 接受的请求:

```
$ curl -X POST http://localhost:8080/onExceptionTransacted \
-H 'Content-Type: application/json' -d '{"name": "grape"}'
```

重复相同的请求，然后尝试发送带有“`apple`”的请求:

```
$ curl -X POST http://localhost:8080/onExceptionTransacted \
-H 'Content-Type: application/json' -d '{"name": "apple"}'
```

现在，您可以查看数据库中有多少水果:

```
$ curl http://localhost:8080/onExceptionTransacted
```

只有第一个非 apple 请求会被持久化，因此您将收到一个列表，其中只有一个项目，如下所示:

```
[{"id":1,"name":"grape"}]
```

还有一个例子可以探究如何用 Camel 处理异常。这一次，您将处理异常并继续原来的路由，因为异常没有发生。

在 IDE 中打开清单 4-29 中的`OnExceptionContinuedRoute.java`文件。

```
public class OnExceptionContinuedRoute extends RouteBuilder {

@Override
public void configure() throws Exception {

onException(Exception.class)
.continued(true)
.log(LoggingLevel.ERROR, "Exception Handled")
.setHeader(Exchange.HTTP_RESPONSE_CODE, constant(500))
.setBody(exceptionMessage());

rest("/onExceptionContinued")
  .bindingMode(RestBindingMode.json)
  .post()
  .type(Fruit.class)
  .outType(String.class)
  .consumes(APP_JSON)
  .produces(TEXT_PLAIN)
  .route()
    .routeId("continued-route")
    .choice()
    .when(simple("${body.name} == 'apple' "))
  .throwException(new DontLikeException("Try another Fruit."))
    .otherwise()
      .setBody(constant("I like this fruit."))
    .end()
    .setHeader(Exchange.CONTENT_TYPE, constant(TEXT_PLAIN))
    .log("Gets Executed.")
  .endRest();

    }
}
```

Listing 4-29 `OnExceptionContinuedRoute.java`

这段代码是`OnExceptionRoute`的简化版本，因为我只需要一个`onException()`子句来展示`continued()`是如何工作的。正如你所看到的，你没有使用`handled()`，而是使用了`continued()`，这意味着异常将被捕获，然后`onException()`块将被执行，然后你将返回到抛出异常的原始路径。这就是为什么要在选择之后设置内容类型头。有没有得到异常并不重要；这最后一段代码将被执行。

随着应用的运行，尝试在请求中发送一个`"apple"`:

```
curl -X POST http://localhost:8080/onExceptionContinued \
-H 'Content-Type: application/json' -d '{"name": "apple"}'
```

您将像前面的示例一样收到经过处理的响应，但是请查看应用日志。您会发现日志条目是路由的最后一部分，向您显示原始路由继续。日志条目将如下所示:

```
2021-05-31 08:56:55,224 INFO  [continued-route] (vert.x-worker-thread-1) Gets Executed.
```

您探索了在 Camel 中执行错误处理的三种不同方式。当然，在每种机制中可以应用更多的配置，但是在这里，您探索了错误处理的主要方面和案例。一旦理解了它们中的每一个，您将能够为您的给定用例选择最好的一个。

## 摘要

在本章中，您关注了如何持久化和消费来自关系数据库的数据，以及在操作数据时保持数据一致性的技术。随着您的进步，您看到了使用 Camel 执行错误处理的不同方式。

在本章中，您学习了以下主题:

*   如何使用`quartus`配置数据源和`hibernate`

*   如何使用`camel-quarkus-jpa`来保存和消费关系数据库中的数据

*   如何使用`quartus`和`camel`配置`jta`事务

*   事务处理和非事务处理路由的不同错误处理策略

在下一章中，我们将关注使用消息传递的异步通信以及这种方法带来的架构可能性。