# 9. 组织测试框架

在前几章中，您学习了 API 测试的若干概念，包括编码最佳实践、优秀测试脚本的要素以及 API 的测试内容。本章中，您将学习测试自动化框架的组成部分及其设计考量。

本章结束时，您将了解一个 API 测试框架应包含哪些内容，并能从零开始编写测试框架。

框架能让软件工程师用更少的代码行数更快、更轻松地编写代码。它们能提高源代码和软件的质量，并能提升生产力。一个好的框架可以减少样板代码。优秀的框架有助于编写整洁的代码。

> **注意**
> 自动化开发人员会花费大量时间开发测试脚本。如果开发耗时过长，则需修复测试框架。

使用测试框架的目标是编写更易读、可维护的整洁测试脚本。测试脚本应简短，并遵循第 7 章"测试脚本的组成部分"一节中提到的指导原则。测试框架应可在其他团队间复用，并能针对新需求进行扩展。

您将为联系人管理应用开发测试框架。有关部署该应用的说明，请参考附录 B。

接下来，让我们在以下小节中着手框架需求。

## 框架需求

框架应允许您通过所需的身份认证向服务器发送请求，并能读取响应以进行断言。它还应支持不同的测试配置设置。若发生任何错误，应能抛出具用户友好提示的异常。框架还应支持日志记录。非强制性需求包括支持 Sonar 等静态代码分析工具。

图 9-1 展示了 API 测试典型测试框架的组成部分。左侧是组件，右侧是对应的说明。

![](img/525090_1_En_9_Fig1_HTML.png)

*测试框架的组成部分*

让我们逐一了解这些组件，以及如何为 API 测试开发相应的组件。

## 请求

请求组件用于通过 HTTP 的 `GET`、`POST`、`PUT`、`DELETE`、`PATCH`、`HEAD`、`OPTION`、`CONNECT` 和 `TRACE` 方法向服务器发送请求。假设您想获取所有活跃联系人的列表，您应能利用此组件向服务器发送自定义请求。

这是一个重要组件，因此需确保其设计简单易扩展，实现干净易用。除运用坚实的设计原则外，您还可以使用标准设计模式。假设您想添加对其他 HTTP 方法及自定义参数的支持，开发者无需重写整个组件，而可以利用现有设计并扩展对新需求的支持。

### 响应

这是服务器发送给客户端的响应。虽然响应有多种格式，但最常用的是 JSON 和 XML。框架应能将响应以给定格式存储，以便进一步处理或在测试脚本中进行断言。此组件同样重要，因此其设计应能支持新需求。

## 异常

请求和响应在运行时可能抛出异常，因此您需要一种自定义异常处理技术，能在异常发生时给出友好的提示信息。您只需两个异常类别，如请求异常和响应异常，即可在调试时简化操作。

## 配置

测试框架需要测试配置、应用端点等信息。这由 Spring 配置支持，与上述组件类似，若要添加新配置，只需添加一个新类并在 Base Test 中创建一个实例即可。

## 用户认证

通常，用户认证是请求组件的隐式部分。但您需要使其明确可见，以便日后如需修改，可在不影响或不触碰其他组件的情况下完成。若要用不同认证类型进行测试，添加所需支持会更加容易。

## 处理器

您需要一个处理器，以便以易于理解的方式处理给定的请求和响应。处理器是一个非常重要的组件，因为它是暴露给测试脚本的代码。在编写测试脚本时，您需要以类似流式 API 的方式编写处理器类。

例如，对于给定的请求，您可能希望在一行代码中完成所有操作，如下所示：

```
request().get(getUpdateContact(), 1001);
```

这是通过 HTTP `GET` 方法向服务器发送的请求。端点是 `/contact/{contactId}`。

对于响应，您可以这样操作：

```
response().getResponse().getStatusCode();
```

这是来自服务器的响应，您正在读取返回给客户端的状态码。

## 模型

借助 Jackson API，JSON 到 Java 对象的映射变得简单，因此您需要一个模型类来将响应 JSON 存储到 Java 对象中。

可使用 `https://freecodegenerators.com/code-converters/json-to-pojo` 轻松地将 JSON 响应转换为 Java POJO。只需将响应粘贴到 JSON 中，然后单击"生成"按钮，即可获得所需的 Java POJO。添加空构造函数和全参构造函数，并添加 getter 和 setter 方法。如果 JSON 包含子对象或数组，它会显示一个新类。对每个类都执行相同操作。

请注意，没有偏好特定的转换器。由您自行选择。只需确保添加所需的构造函数以及 getter/setter 方法即可。

## 测试框架

您需要一个 XUnit 测试框架，该框架应支持开发符合第 7 章"测试脚本的组成部分"一节中讨论的优秀测试脚本规范的测试脚本。它应包含 `setup()`、`test()` 和 `tearDown()`。测试框架还应支持在需要时并行运行测试。

### 测试断言

你需要一个对集合或数据结构有良好支持且能流畅进行断言操作的测试断言框架。`Assertj` 就是一个支持良好的测试断言 API。

例如，对于下面代码中给出的响应码，你可能会想进行如下断言：

```
assertThat(response().getResponse().getStatusCode()).isEqualTo(200);
```

## 日志记录器

拥有日志记录器支持是好的，但对于编写测试脚本来说并非强制性要求。`Log4j` 在 Java 项目中广泛用于日志记录，在调试时尤其有用。

## 工具类

测试脚本可能会有生成毫秒/秒/分钟/小时等时间戳的需求，或者你可能需要对响应进行排序或执行应用程序测试中的其他常规需求。所有这些都可以归为测试框架工具组件的组成部分。

### 测试执行

你可能需要单独执行一个测试，但更多时候是作为一个测试套件执行，或者你只想执行一个测试类中的不同测试方法。理想情况下，测试框架会隐式提供所有这些能力。如果没有，那么你需要自行提供相应支持。

## 调试配置

`Maven` 支持设置调试配置。如果你使用的不是 Java 语言，则需要支持可按需启用的调试功能。

这不是强制性要求，但有它会很好。如果使用一些标准的打包工具，这种支持会隐式提供。

### 测试驱动类

你需要一个基础测试类，用于存放每个测试脚本都会用到的公共代码。基础测试类为测试脚本处理所有繁重的工作，这有助于编写简洁清晰且代码行数更少的测试脚本。整个测试脚本可以继承基础测试类，并高效地完成测试用例的工作。

现在你已经了解了 API 测试框架的所有组件。接下来让我们在以下章节中进行实现。先从打包和代码管理工具 Maven 开始。

## 搭建 Maven 项目

你需要一个 Maven 项目来管理测试项目，并用于构建、安装以及执行测试脚本/套件。按照附录 A 安装 Maven。

在你的主目录下创建一个名为 `learn-api-test` 的工作空间目录，并在终端窗口中执行以下命令：

```
$ mvn archetype:generate -DgroupId=com.learn.api.testing -DartifactId=api-test -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
```

该命令会在当前目录下创建一个名为 `api-test` 的项目。

让我们在下一节中添加依赖项。这将有助于开发测试框架的各个组件。

## 依赖项与插件

你将使用 `RestAssured` 处理 API 请求，使用 RestAssured 的 Response 进行断言，并使用 `Log4j` 处理与日志相关的需求。`TestNG` 是提供测试套件/并行测试执行等支持的测试框架；Java Spring Config 用于测试和应用程序配置，以读取测试属性并设置测试环境；`Assertj` 作为流畅的断言 API；Jackson 作为响应对象存储。你将使用这些对象来存储响应，并在测试断言时检索它。Maven 编译器插件用于编译特定 Java 版本的代码。Maven Surefire 插件用于测试执行和调试。还有一个可选的代码格式化插件。

创建好 Maven 项目后，按照以下章节所述，将依赖项添加到 `pom.xml` 中。

### RestAssured

你将使用 `RestAssured` 来测试 API 端点。使用版本 `4.5.0`。

```
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>
    <version>4.5.0</version>
    <scope>test</scope>
</dependency>
```

### Log4j

对于记录日志消息，使用 Log4j。使用版本 `2.17.1` 及以上。请检查安全漏洞^(³⁶)。

```
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.17.1</version>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.17.1</version>
</dependency>
```

### TestNG

编写测试脚本时，使用 `TestNG` 版本 `7.5`。

```
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.5</version>
    <scope>test</scope>
</dependency>
```

### Spring Framework

测试配置时，使用 Spring Framework 版本 `5.3.15`。

```
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.3.15</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-beans</artifactId>
    <version>5.3.15</version>
</dependency>
```

### Assertj

对于测试断言，使用 `Assertj` `3.9.1`。

```
<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.22.0</version>
    <scope>test</scope>
</dependency>
```

### Jackson-Databind

为了从响应中读取输出并将其存储到 Java Bean 中以供断言，使用 `Jackson-Databind`。使用版本 `2.13.1`。

```
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>${jackson.version}</version>
</dependency>
```

### Maven 编译器插件

使用 Maven 编译器插件来编译 Maven 项目的源代码。根据你的项目需求指定 Java 版本的来源和目标。

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.9.0</version>
    <configuration>
        <source>1.8</source>
        <target>1.8</target>
    </configuration>
</plugin>
```

### Surefire 插件

使用 Surefire 插件来执行测试。你可以指定报告存储的目录以及是否打印摘要的布尔标志。将其设置为 `true` 会在控制台打印测试执行的摘要。

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>2.22.0</version>
    <configuration>
        <printSummary>true</printSummary>
        <reportsDirectory>test-output</reportsDirectory>
        <testFailureIgnore>true</testFailureIgnore>
    </configuration>
</plugin>
```

如果启用打印摘要（`printSummary` 设置为 `true`），则会在控制台显示测试执行结果的摘要。示例如下：

```
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.638 s - in com.contact.mgmt.user.GetCurrentUserTest
```

测试执行报告将存储在 `/test-output` 文件夹中。

为了进行调试，你可以启用 `debugForkedProcess`^(³⁷)。它会在 5005 端口进行监听，你可以使用调试指针在 Intellij 中启动调试器。

### Java 代码格式化插件

`fmt-maven-plugin` 插件在你执行测试时进行格式化。如果你有内部的格式化或代码检查工具，请不要使用此插件。

```
<plugin>
    <groupId>com.coveo</groupId>
    <artifactId>fmt-maven-plugin</artifactId>
    <version>2.13</version>
    <executions>
        <execution>
            <goals>
                <goal>format</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

请查看位于 [`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing) 的完整 `pom.xml` 文件。

## 请求

你需要开发能够获取请求参数并提供 `RestAssured` 响应对象的代码。`request` 包需要具备未来扩展的余地，因此设计时需考虑可扩展性并遵循设计原则。

所有请求方法的共同点在于它们都将返回 `RestAssured` 响应对象。因此，你可以对此进行抽象，并将其放入接口或抽象类中，并利用工厂设计模式来简化对象创建。这也有助于扩展性。如果你想添加新的请求类型，只需添加实现类，其余部分保持不变。

每个请求都有 `URL` 和 `token`；少数请求还有额外参数，如查询字符串或 `payload`。这些可以在抽象类中进行抽象。

现在，你需要编写实现类。由于你使用的是 `RestAssured`，该类将包含返回 `RestAssured` 响应对象的 `RestAssured` API 代码。

对于负面测试，输入可能是无效的。此时，实现类将抛出异常，例如无效 `payload` 抛出 `JSONException`，无效查询参数抛出 `IllegalArgumentException`。因此，你需要在实现的抽象类或接口中添加异常。

你已阅读过第 4 章中的 `RestAssured` 测试脚本。在实现类中，你可以使用相同的代码。唯一的变化是，现在它将由测试脚本调用，而不是作为测试脚本直接执行。

让我们快速浏览一下示例代码片段。

请求抽象通过一个抽象类完成，其代码如下：

```java
public abstract class HttpRequest {
    private String url;
    private String token;
    private Map query;
    private File payload;
    // getters and setters
    public abstract Response request() throws InvalidRequestException;
}
```

接下来，你需要添加实现类。查看下面的代码片段。你使用了 `RestAssured` API。

```java
public class GetRequestImpl extends HttpRequest {
    @Override
    public Response request() {
        Response response;
        try {
            response =
                given()
                    .header("Authorization", "Bearer " + getToken())
                    .contentType("application/json")
                    .when()
                    .get(getUrl());
        } catch (JSONException | IllegalArgumentException e) {
            log.error("error occurred while requesting " + getUrl());
            throw new InvalidRequestException("there is some problem with the request.", e);
        }
        return response;
    }
}
```

该实现类实现了抽象方法，并将用于测试脚本中以触发请求。它抛出了`InvalidRequestException`。

接下来，你需要创建一个`Factory`类，它将提供请求对象。以下是示例代码片段：

```java
public class HttpMethodFactory {
    public HttpRequest build(HttpMethodType type) {
        return type.createHttpRequest();
    }
}
```

它使用 Java 枚举根据请求类型创建所需对象。以下是枚举的示例代码片段：

```java
public enum HttpMethodType {
    GET {
        @Override
        public HttpRequest createHttpRequest() {
            return new GetRequestImpl();
        }
    },
    // few more here
    ;
    public abstract HttpRequest createHttpRequest();
}
```

这段代码根据输入创建实现类的实例。

你正在使用工厂设计模式，并通过`Factory`类来限制请求对象的创建。总体思路是，你需要编写易于理解、可扩展且遵循良好设计原则的请求组件代码。

最后一部分是`Base Test`如何处理请求对象。为此，你需要创建一个请求处理器类。查看下面的代码片段：

```java
public class RequestProcessor {
    private String jwtToken;
    private Response response;
    // getter and setter
    public void get(String endpoint) {
        HttpRequest httpGet = new HttpMethodFactory().build(HttpMethodType.GET);
        this.response = httpGet.setToken(jwtToken).setUrl(endpoint).request();
    }
}
```

该类为测试类提供了使用模式。

请求应以有意义的方式打包在一起，以便任何使用 API 框架的人都能轻松找到所需内容。

请查看 GitHub 项目中`request`包的完整源代码：`https://github.com/Apress/Learn-API-Testing`。

`RestAssured`请求返回`Response`对象。`Response`对象可以是 JSON 对象或数组。因此，你需要一种方法来存储和读取响应以进行断言。

由于你使用`Jackson`作为存储和读取响应的 Bean，代码应具备良好的可扩展性以应对未来需求。例如，如果你发现更好的新库或 API，应能在不大量修改源代码的情况下添加对其的支持。

你需要为每种 Java POJO 对象类型创建一个接口，并编写实现类来完成实际工作。这样，如果将来发现某个新库或 API 很有用，你只需快速添加对其的支持，而无需修改任何现有代码。

联系人管理应用的响应包含一个联系人模型，该模型由`Jackson-Databind`处理。这些类型各自返回不同的对象类型。联系人模型将返回`Contact`和`List<Contact>`。

你需要为每种响应类型开发一个抽象类，并且需要一个`Response`对象的 getter 和 setter，以便在测试脚本中获取/设置响应。观察响应类型，你会发现有两种不同的响应类型。因此，需要两个抽象类，每个抽象类都有自己的实现类。这是你在请求包中实现工厂设计模式的一个很好的例子。但现在你需要从一个单一来源获取对象，因此这是使用抽象工厂设计模式的最佳场景(³⁹)。

你需要在此处额外创建几个类：一个`AbstractFactory`类和一个`FactoryCreator`类。为了符合设计原则，每个抽象类都必须实现请求类型接口，我们称之为`ResponseMarket`。

让我们看看这些类的代码片段。

以下是抽象类：

```java
public abstract class ContactResponse implements ResponseMarker {
    private Response response;
    // getter and setter
    public abstract Contact getContact() throws InvalidResponseException;
}
```

`Implementation`类包含`Jackson-Databind`代码并抛出`InvalidResponseException`：

```java
public class ContactResponseImpl extends ContactResponse {
    @Override
    public Contact getContact() {
        ObjectMapper objectMapper = new ObjectMapper();
        Contact contact;
        try {
            contact = objectMapper.readValue(getResponse().asString(), Contact.class);
        } catch (JsonProcessingException e) {
            log.error("error occurred while reading the response array.");
            throw new InvalidResponseException("there is some problem with the response.", e);
        }
        return contact;
    }
}
```

`Factory`类的代码与请求工厂类几乎相似。唯一的区别是你从抽象工厂创建工厂，因此需要一个名为`FactoryCreator`的额外类。参见以下代码：

```java
public class ResponseFactoryCreator {
    private ResponseFactoryCreator() {}
    public static ResponseAbstractFactory getFactory() {
        return new ResponseFactory();
    }
}
```

最后是响应处理器，它被测试脚本使用。响应处理器处理从服务器发送到响应对象中的响应。查看以下代码片段，了解响应是如何被处理的：

```java
public class ResponseProcessor {
    ResponseAbstractFactory responseFactory = ResponseFactoryCreator.getFactory();
    private Response response;
    // getter and setter
    public Contact getResponseContact() {
        return responseFactory.getContactResponse().setResponse(this.response).getContact();
    }
    // few more here
}
```

高亮行展示了通过`ResponseFactoryCreator`类创建的`ResponseFactory`的使用方式。

如上所述，其总体思路是你需要编写易于理解、可扩展且遵循良好设计原则的响应组件代码。毋庸置疑，这有助于构建模块化和可重用的代码。

请查看 GitHub 项目中响应包的完整源代码：[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)。

## 异常

当你传递无效的请求参数或发生错误时，请求和响应组件会抛出异常。因此，你需要添加用户友好的异常类，这些异常在抛出时带有友好的消息，有助于理解具体出了什么问题。

你需要创建`InvalidRequestException`和`InvalidResponseException`类文件，它们继承自标准的`RuntimeException`异常类。让我们看看这些类的代码片段：

```java
public class InvalidRequestException extends RuntimeException {
    public InvalidRequestException(String errorMessage, Throwable err) {
        super(errorMessage, err);
    }
}

public class InvalidResponseException extends RuntimeException {
    public InvalidResponseException(String errorMessage, Throwable err) {
        super(errorMessage, err);
    }
}
```

最好使用自定义异常，以提高代码的可读性，而且最重要的是，它有助于调试。

## 配置

你需要配置项目。这有助于在相同端点上测试多个环境，使用相同或不同的数据集。配置类通常位于`src/test/java`下。

让我们在以下部分中了解所需的配置类。

### 属性文件

在`src/test/resources`下的`properties`目录中创建特定于环境的属性文件。属性文件将特定于每个环境。例如，`dev.properties`用于开发环境，`test.properties`用于测试环境，`stage.properties`用于预发布环境，`prod.properties`用于生产环境。这些属性文件包含不同环境的测试数据。

添加另一个名为`REST-endpoints.properties`的文件。这将存储联系人管理应用的端点。

在`<env>.properties`文件中添加以下测试属性。目前，你将对所有环境只使用一个 URL。但在实际应用中，你会有不同的环境和不同的 URL，因此`url`属性将相应更改。

```properties
### URL
url=http://localhost:8080/app
```

在`REST-endpoints.properties`文件中添加以下属性；这些是联系人管理示例 Web 应用的端点：

```properties
### REST Endpoints
### Authentication
login=POST,/auth/authenticate
### Add Contact
contact.add=POST,/api/v1/contacts
### Contact List
contact.list=GET,/api/v1/contacts
### Find Contact
contact.find=GET,/api/v1/contacts/{id}
### Update Contact
contact.update=PUT,/api/v1/contacts/{id}
### Delete Contact
contact.delete=DELETE,/api/v1/contacts/{id}
```

查看位于[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)的配置属性。

我们将在以下部分中讨论配置类。

### Spring

Java Spring 配置用于加载属性文件。这有助于在运行测试时设置特定于环境的测试数据。

例如，如果您想从命令行提示符在特定环境中运行冒烟测试，可以将值传递给给定变量`-Denv=<environment>`，然后`<environment>.properties`文件中存在的测试数据将被加载用于测试执行。

在`src/test/java`中创建一个名为`com.contact.mgmt.api.config`的包，并创建一个名为`SpringBeanConfiguration`的 Java 文件。添加以下代码行：

```java
@Configuration
@ComponentScan
public class SpringBeanConfiguration {
    @Bean
    public static PropertySourcesPlaceholderConfigurer propertyConfig() {
        return new PropertySourcesPlaceholderConfigurer();
    }
}
```

这是`org.springframework`为属性文件配置提供的标准代码。

接下来，您需要创建一个配置类，它将在运行时使用属性文件。在同一包中创建另一个名为`TestConfig`的 Java 文件，并添加以下代码行：

```java
@Configuration
@PropertySource("classpath:properties/${env}.properties")
public class TestConfig {
    @Value("${url}")
    private String url;
    public String getUrl() {
        return url;
    }
}
```

检查注解`@PropertySource`。它包含属性文件的路径，该文件将用于设置特定于环境的测试数据。

环境变量`${env}`的值将从命令提示符中获取，其值分别为`dev`、`test`、`stage`和`prod`。

请查看以下示例。在此命令中，环境设置为`test`。这是将要执行测试的测试环境。

```
-Denv=test
```

### 应用程序配置

您需要访问联系人管理端点，为此您需要创建另一个配置文件。将其命名为`ContactManagementConfig.java`，并在包`com.contact.mgmt.api.config`中创建一个 Java 类。此类将用于读取 API 端点。以下是`ContactManagementConfig`类的示例代码片段：

```java
@Configuration
@PropertySource("classpath:properties/REST-endpoints.properties")
public class ContactManagement {
    @Value("${login}")
    private String LOGIN;
    @Value("${contact.add}")
    private String ADD_CONTACT;
    public String authentication() {
        return LOGIN.split(",")[1];
    }
    public String addContact() {
        return ADD_CONTACT.split(",")[1];
    }
}
```

第一行读取端点属性文件；这是在 Spring 配置中读取属性文件的标准方式。

第二行从 REST API 端点属性文件中读取属性`login`并将其存储到局部变量`LOGIN`中。

认证由以下代码行完成：

```java
public String authentication() {
    return LOGIN.split(",")[1];
}
```

它将登录端点`auth/authenticate`返回给调用方。您调用`split`是因为您需要读取逗号后面的字符串，即实际的端点。请查看下一节中的`REST-endpoints.properties`以了解属性内容。

### 应用程序上下文

您需要设置 Spring 应用程序上下文。`ApplicationContext.java`为您完成了所需的工作。它使您能够访问从测试脚本调用的`TestConfig`和`ContactManagement`对象。将此类添加到与其他配置文件相同的包`com.contact.mgmt.api.config`下。

### 应用程序配置

应用程序配置将借助`ApplicationContext`（它返回 URL）和`ContactManagementConfig`（它返回端点）帮助提供应用程序的完整 URL。请查看以下`AppConfig.java`的代码片段。此类也需要添加到`com.contact.mgmt.api.config`包中。

```java
public class AppConfig {
    private static ApplicationContext applicationContext = new ApplicationContext();
    public static String getUrl() {
        return applicationContext.getUrl();
    }
    public static ContactManagementConfig getContactManagementConfig() {
        return applicationContext.getContactManagementConfig();
    }
}
```

### 测试脚本的完整 URL

现在您需要在测试脚本中获取端点的完整 URL。这可以通过一个枚举类完成，如下面的`ContactManagement.java`代码片段所示。将此类添加到与前面部分添加的其他配置类相同的包中。您将在下一章编写第一个测试脚本时看到此类的用法。

```java
public enum ContactManagement {
    ADD_CONTACT {
        @Override
        public String url() {
            return AppConfig.getUrl() + AppConfig.getContactManagementConfig().addContact();
        }
    },
    UPDATE_CONTACT {
        @Override
        public String url() {
            return AppConfig.getUrl() + AppConfig.getContactManagementConfig().updateContact();
        }
    },
    FIND_CONTACT {
        @Override
        public String url() {
            return AppConfig.getUrl() + AppConfig.getContactManagementConfig().findContact();
        }
    },
    GET_ACTIVE_CONTACTS {
        @Override
        public String url() {
            return AppConfig.getUrl() + AppConfig.getContactManagementConfig().getActiveContacts();
        }
    },
    DELETE_CONTACT {
        @Override
        public String url() {
            return AppConfig.getUrl() + AppConfig.getContactManagementConfig().deleteContact();
        }
    };
    public abstract String url();
}
```

查看位于[`github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)的配置类的完整源代码。

### 测试数据

您需要测试数据来测试应用程序。例如，对于登录和获取令牌，您需要有一个认证载荷。要创建或更新联系人，您需要一个请求载荷。

以下各节展示了存储测试数据的示例。

#### JSON 文件

在`src/test/resources`下添加一个名为`authentication`的文件夹，创建一个名为`adminPayload.json`的 JSON 文件，并向该 JSON 文件添加以下内容：

```json
{
    "userName": "admin",
    "password": "test123"
}
```

这是`auth/authenticate`用于认证服务器的`userName`和`password`载荷。这是该联系人管理应用中唯一的用户。

`auth/authenticate`将在成功登录后发送 JWT。

#### POST 和 PUT HTTP 方法的载荷

在`src/test/resources`下添加一个名为`payload/contact`的文件夹，创建名为`contact.json`和`updateContact.json`的 JSON 文件，并向 JSON 文件添加以下内容。您将在测试脚本中将这些 JSON 文件用作`POST`和`PUT`请求的载荷。

`contact.json`：

```json
{
    "firstName": "Jagdeep",
    "lastName": "Jain",
    "email": "jj@gmail.com"
}
```

`update_contact.json`：

```json
{
    "firstName": "Praveen",
    "lastName": "Jain",
    "email": "pj@gmail.com"
}
```

查看 GitHub 项目中位于[`github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)的完整源代码。

## 用户认证

认证是测试脚本的入口点。每个测试脚本都从设置用户认证开始，然后访问端点。该类封装了`RestAssured` API，并提供用于访问端点的`JWT`令牌。它会返回`RestAssured`响应对象，从中你可以获取`JWT`令牌。

在`com.contact.mgmt.api.auth`下创建一个名为`Authentication`的类。以下是展示认证过程的`RestAssured`代码：

```java
public Authentication init() {
    String endPoint = getTestConfig().getUrl() + getContactManagement().authentication();
    try {
        String requestPayload = "src/test/resources/authentication/adminPayload.json";
        Response response =
            given()
                .body(new File(requestPayload))
                .contentType("application/json")
            .when()
                .post(endPoint);
        this.response = response;
        this.jwtToken = response.getHeader("Authorization");
        setJwtToken(this.jwtToken);
    } catch (JSONException | IllegalArgumentException e) {
        log.error("认证过程中发生错误。");
        throw new InvalidRequestException(
            "认证时出现问题。", e);
    }
    return this;
}
```

JSON 负载是以文件形式传递的，因此请求体中包含`File`对象。

`application/json`是负载的内容类型。

`url`是被测应用的 URL。

查看 GitHub 项目中的认证类，地址为[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)。

## 处理器

这是测试框架中最重要的部分。它帮助你用最少的代码行编写清晰的测试脚本。你需要一种流畅的方式来访问请求和响应。我在之前讨论请求和响应类时已经介绍过请求和响应处理器。

`RequestProcessor`类用于从测试脚本请求资源。它包含从测试脚本调用的 HTTP 方法。

`ResponseProcessor`类处理响应，以便进行流畅的断言。这些类充当了`RestAssured` API、响应处理器实现和测试脚本之间的桥梁。

你将在下一章中探索其用法。

## 模型

`Jackson-Databind`用于 JSON 到 Java 对象的转换，为此你需要一个能够将响应存储为 Java 对象的模型类。因此，你需要创建一个`Contact`模型作为 POJO（Plain Old Java Object）。

请查看`Contact` POJO 的模型包。它将存储由`Jackson-Databind`处理过的响应。

## 测试框架

你期望测试框架能为你完成所有常规工作。`TestNG`是 Java 社区中流行的测试框架之一。我们来了解它对于高效测试用例开发和执行需要哪些条件。

你需要添加一个测试 XML 文件来设置测试套件。需要在 Maven 配置文件中添加该文件，以便执行测试套件。

在`src/test/resources/test-suite/`文件夹下创建一个名为`build-acceptance-tests.xml`的新文件，并向其中添加以下内容。你将在下一章中添加测试名称。

在`pom.xml`中添加以下代码行来测试测试套件：

```
buildAcceptance

org.apache.maven.plugins
maven-surefire-plugin
${maven.surefire.plugin.version}

src/test/resources/test-suites/build-acceptance-tests.xml
```

在前面的章节中，你已经将所需的所有组件添加到了测试框架中。

你可以从 GitHub 仓库下载完整的源代码，地址为 [`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)。

## 日志记录器

将`log4j.xml`文件添加到`src/java/main/resources`目录下，将`log4j-test.xml`文件添加到`src/test/java/resources`目录下，并添加以下代码行。这是用于控制台日志记录的配置。该配置不言自明。如需更多信息，请参阅官方文档 [`https://logging.apache.org/log4j/2.x/manual/configuration.html`](https://logging.apache.org/log4j/2.x/manual/configuration.html)。

```
%-5p | %d{yyyy-MM-dd HH:mm:ss} | [%t] %C{2} (%F:%L) - %m%n
```

重要的是要理解日志级别；你对`com.contact.mgmt`包下的所有文件使用`info`日志级别，对`org.springframework`使用`error`日志级别。

## 工具类

你需要一个用于执行常规工作（如对响应进行排序等）的工具类。该类可以添加到`src/main/java`下的`util`包中。以下是`Util`类的示例代码片段：

```
public class Util {
private Util() {}
public static List sortList(List list) {
Collections.sort(list);
return list;
}
}
```

将函数设置为静态，使其无需创建类的实例即可被调用。

### 测试执行

`TestNG`和 Maven 对测试执行提供了出色的支持。你可以在`TestNG`中创建测试套件，并将此测试套件作为 XML 文件提供给 Maven 配置文件。Maven 有多种选项来执行测试套件和测试用例。即使在方法级别，只要测试方法没有依赖关系，你也可以执行测试。

## 调试配置

在 Maven Surefire 标题下添加依赖项和插件时，你已经了解到，如果将`debugForkedProcess`标志设置为`true`，则可以调试测试执行路径。在下一章编写第一个测试脚本时，你将探索调试功能。

## 测试驱动器

测试驱动器是一个概念，用于通过提供测试脚本执行常规任务所需的所有有用方法来驱动测试脚本。你将在下一章中开发`BaseTest`类，它包含测试脚本所需的所有常规方法。`BaseTest`类是测试脚本的驱动器。

## 总结

在本章中，你了解了测试框架的组件以及如何组织它们。你添加了所需的断言、测试依赖项，以及编写测试脚本所需的所有其他组件。你添加了测试 API 端点所需的所有组件，例如请求、响应、HTTP 认证以及 HTTP 方法`GET`、`POST`、`PUT`和`DELETE`。你还添加了读取响应以及请求和响应在测试脚本中如何处理的支持。借助 Spring Bean 配置，你了解到可以在不同环境中执行测试。

在下一章中，你将编写第一个测试脚本，执行它，并检查结果。