# 第一个测试脚本

在上一章中，你从头开始开发了一个测试框架。本章是上一章的延伸。现在你将开发第一个测试脚本，执行它，并验证结果。

在本章结束时，你应该具备良好的知识，能够编写出开发时间短、易于开发且具备优秀测试脚本所有特征的测试脚本。

要使测试框架成功，测试人员应该能够编写出可读性强、代码行数少且开发时间短的测试脚本。

正如上一章所述，测试脚本应尽可能使用最少的代码行，并遵循第 7 章"测试脚本组件"部分提到的指南。

以下部分为开发测试脚本奠定了基础。

## 编写你的第一个测试

一个测试脚本包含以下测试端点的步骤：

1.  应用程序 URL。

2.  登录用户详情。

3.  身份认证。

4.  JWT 令牌。

5.  将 JWT 令牌作为请求标头传递给请求。

6.  使用所需的查询、负载等请求端点。

7.  读取响应。

8.  对响应对象执行断言。

对于测试脚本，这些步骤应该是无缝的，并且应该包含存储应用程序 URL、用户详情、JWT 令牌、在请求中传递等的局部变量。你已经借助 Java Spring 配置，将测试配置以配置类的形式开发了一套机制。请求和响应处理器将负责处理请求和响应。断言应该是测试脚本的一部分，不能是通用代码。

所有这些步骤对于每个测试脚本都是必需的，因此你可以将这些步骤放在一个公共类中，然后从测试脚本中调用这些公共代码。将这个公共类命名为`BaseTest.java`。

接下来，让我们在以下部分中处理`BaseTest.java`类。

### 基础测试

在上一章中，你从零开始开发了框架。现在，让我们对它进行扩展。

在`src/test/java`路径下的包`com.contact.mgmt.api.tests`中添加`BaseTest.java`，并添加用于身份认证、请求方法和捕获响应的代码。每个测试脚本都将继承`BaseTest`类。

#### 身份认证

身份认证非常简单，在`BaseTest`类中只需一行代码：

```java
protected void authentication() {
    this.jwtToken = new Authentication().init().getJwtToken();
}
```

`BaseTest`类将 JWT 存储在局部变量中，供请求处理器使用。

#### 请求处理器

请求处理器应该是流畅的，这有助于编写更少的代码。初始化请求处理器并添加以下方法：

```java
private RequestProcessor requestProcessor;
protected RequestProcessor request() {
    requestProcessor = new RequestProcessor();
    requestProcessor.setJwtToken(this.jwtToken);
    return requestProcessor;
}
```

该方法返回请求处理器对象，并有助于对请求方法进行流畅调用。

#### 响应处理器

一旦 API 向服务器请求了资源，你需要一种方法来存储服务器响应。请求处理器对象包含响应对象。你需要在请求处理器中设置响应对象。

以下方法负责为测试脚本处理响应：

```java
protected ResponseProcessor response() {
    ResponseProcessor responseProcessor = new ResponseProcessor();
    this.response = requestProcessor.getResponse();
    responseProcessor.setResponse(this.response);
    return responseProcessor;
}
```

该方法返回响应处理器对象，并有助于对响应方法进行流畅调用。

除此之外，你还可以添加`getJwtToken()`、`setJwtToken()`、`getResponse()`和`setResponse()`方法。这将在负面测试中非常有用。

这就是编写一个测试脚本所需的全部内容。请查看 GitHub 项目[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)中`auth`、`config`和`BaseTest`类的源代码。

### 第一个测试

让我们来处理`创建联系人`测试用例。以下是使用 API 端点创建联系人的步骤：

1.  使用管理员身份登录。

2.  获取 JWT 令牌。

3.  调用 HTTP `POST`方法，向创建联系人 API 端点`/api/v1/contacts`发送包含以下负载的请求

    ```json
    {
    "firstName": "Jagdeep",
    "lastName": "Jain",
    "email": "jj@gmail.com"
    }
    ```

    并将 JWT 作为 Bearer 令牌传递到 Authorization 标头中。

4.  验证响应状态码为 201。

你需要一个有效的 JWT、新联系人的负载以及端点。这些都包含在`BaseTest`类中。

在开始编写测试脚本之前，你需要在`src/test/resources/`路径下添加负载 JSON，创建`payload/contact/`文件夹结构，并添加`contact.json`文件，该文件包含你想要添加到联系人管理应用程序中的联系人详情。

创建一个名为`CreateContactTest.java`的新测试类 Java 文件，使其继承`com.contact.mgmt.api.tests`包下的`BaseTest`类。

回顾第 7 章，你需要添加`setup()`和`test()`。目前，你不需要`tearDown()`，因为你没有重置任何配置。由于你使用 JWT 进行身份认证，令牌在时间戳过期之前都有效。因此，如果你强制使令牌失效或将其列入黑名单，测试脚本将开始失败，因为测试是并行运行的。你不希望强制使令牌失效。

最好是在测试套件执行完毕后再运行无效 JWT 测试。此外，如果安全测试已经将身份认证作为安全测试计划的一部分进行了测试，这可能会是重复工作。

以下是测试脚本中的代码片段：

```java
public class CreateContactTest extends BaseTest {
    @BeforeTest
    public void setup() {
        authentication();
    }

    @Test(description = "verify response of POST /api/v1/contacts", priority = 1)
    public void testAddContact() {
        String NEW_CONTACT = "src/test/resources/payload/contact" + "/contact" + ".json";
        request().post(ContactManagement.ADD_CONTACT.url(), new File(NEW_CONTACT));
        assertThat(response().getResponse().getStatusCode()).isEqualTo(201);
        assertThat(response().getResponse().getStatusLine()).isEqualTo("HTTP" + "/1.1 " + "201 ");
    }
}
```

在`setup()`方法中，你调用`authentication()`方法来获取 JWT 令牌。`BaseTest`类会将 JWT 令牌存储在实例变量中。

在`testAddContact()`方法中，由于在`BaseTest`类的上下文中已经拥有了 JWT 令牌，你现在可以对联系人管理应用程序调用 HTTP `POST`方法来创建一个联系人。

HTTP 请求如测试方法中高亮显示的代码所示。你可以看到它是一个流畅的调用，这提高了测试脚本的可读性，并缩短了开发时间。

你还希望团队中的每个人都能一眼理解测试，因此需要添加描述。

以下代码行展示了如何在一行中添加测试摘要。这应该是软件测试自动化最佳实践的一部分。

```java
@Test(description = "verify response of POST /api/v1/contacts", priority = 1)
```

看一下测试脚本。它只是一个单行测试。你只需调用`POST` HTTP 方法，然后执行断言。所有常规操作都由`BaseTest`类处理。这就是你今后为其余端点编写测试脚本的方式。

请查看 GitHub 位置[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)上的完整源代码。

你已经开发了第一个测试，如果按这个速度继续，几分钟内，许多测试就会准备就绪；它们都属于某个测试套件或其它套件。

让我们在下一节中讨论如何开发一个测试套件。

#### 测试套件

TestNG 提供了各种选项，可以帮助你根据需求配置测试套件。让我们探讨如何做到这一点。

### TestNG XML

你需要先在`/resources/test-suite/`文件夹下创建一个 TestNG XML 文件。创建一个`build-acceptance.xml`文件，并添加以下内容：

TestNG 有助于在`test`、`class`或`method`级别并行执行测试。你可以在 XML 中的`parallel`参数中指定级别，还可以通过`thread-count`参数指定线程数。

你还需要在`pom.xml`的`build`标签内指定 TestNG XML 文件的路径。当在 Maven 命令中包含某个 profile 时，它会执行该 TestNG 文件中指定的测试套件。

以下是 Maven profile 的代码片段：

```
e2e

org.apache.maven.plugins
maven-surefire-plugin
${maven.surefire.plugin.version}

src/test/resources/test-suites/build-acceptance.xml

```

请查看 GitHub 上完整的`pom.xml`：[`https://github.com/Apress/Learn-API-Testing`](https://github.com/Apress/Learn-API-Testing)。

## 执行测试

一旦你为某个特性开发了测试脚本，就可以创建测试套件，并通过一条命令执行所有测试。以下部分展示了如何执行测试套件以及单个测试脚本。

### 执行测试套件

在终端窗口中执行以下命令来运行测试套件：

```
$ mvn clean test -Pe2e -Denv=test
```

`mvn clean test`是执行测试的标准命令。

`mvn -Pe2e`用于传递 Maven profile，该 profile 已配置了 TestNG XML。

`-Denv`用于传递执行测试脚本的目标环境。

### 执行单个测试

在终端窗口中执行以下命令来运行单个测试：

```
$ mvn clean test -Dtest=CreateContactTest -Denv=test
```

由于你使用 Maven 作为构建和打包工具，因此可以调用所有可用的 Maven 命令。

`-Dtest`用于传递测试类名。

如需更多命令，请参考 Maven 文档^(⁴¹)。

## 执行结果

TestNG 提供了良好的 HTML 格式执行结果报告。让我们在下一节中查看 TestNG 的执行报告。

### TestNG 报告

在第 9 章中，你已在“依赖和插件”部分配置了`/test-output`文件夹下的 TestNG 报告。打开`index.html`文件，检查如图 10-1 所示的执行结果。

![](img/525090_1_En_10_Fig1_HTML.png)

上述图片展示了从`index.html`文件中获取的 Surefire 套件执行结果。选中的是“信息”下的“时间”。结果显示，`testAddContact`方法和`CreateContactTest`类的总运行时间为 131 毫秒。页面顶部有“切换复古主题”按钮。

**图 10-1** Surefire 测试结果

在左侧“结果”菜单下，你可以看到`1 method, 1 passed`，同时也能看到该方法的名称。

## 日志记录

在开发测试时，你不可避免地想要检查请求和响应。RestAssured 提供了一个可用于查看执行日志的方法：

### `log().all()`

```
given().log().all()
.header("Authorization", "Bearer " + auth)
.contentType("application/json")
.when()
.get(url, param);
```

上述代码片段展示了如何在请求代码中使用`log().all()`。

执行结果如下控制台输出所示：

```
[INFO] Running com.contact.mgmt.api.tests.CreateContactTest
Request method:    POST
Request URI:    http://localhost:8080/app/api/v1/contacts
Proxy:          
Request params:    
Query params:      
Form params:       
Path params:       
Headers:          Authorization=Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0NTI2MTUwNCwiaWF0IjoxNjQ1MjU5NzA0fQ.pHl3OBgOBejSv8sJ4LIKgdQFxnQacMyLKyoK96QuXcw
Accept=*/*
Content-Type=application/json
Cookies:                 
Multiparts:            
Body:
src/test/resources/payload/contact/contact.json
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.128 s - in com.contact.mgmt.api.tests.CreateContactTest
```

## 响应时间

RestAssured 提供了`time()`和`timeIn()`方法，可用于测量响应时间。如果你想确保响应时间不超过最大响应时间，这些方法还可以用于断言。

请查看以下代码行：

```
Response response =
given()
.body(payload)
.header("Authorization", "Bearer " + auth)
.contentType("application/json")
.when()
.post(url);
log.info(response.time());
log.info(response.timeIn(TimeUnit.SECONDS));
```

这将打印出响应时间。`TimeUnit`还有其他选项，因此你可以获取`MILLISECONDS`、`MICROSECONDS`、`NANOSECONDS`、`DAYS`、`HOURS`和`MINUTES`等时间单位。

## 调试

当单个测试或测试套件偶尔失败时，你需要调试测试脚本。以下步骤有助于在 Intellij IDE 中设置调试器：

1.  点击 **运行** ➤ **编辑配置**。

2.  点击加号图标（+）并选择 **远程 JVM 调试***。

3.  将名称设置为`api-test-config`。

4.  将主机更新为`localhost`，端口设置为`5005`（如果尚未设置）。

5.  点击 **确定**。

这些步骤创建了一个调试配置，用于后续的调试过程。

打开`pom.xml`，并将`<debugForkedProcess>true</debugForkedProcess>`更新为`true`。

现在在命令行中执行测试。终端窗口将显示以下信息：

```

T E S T S

Listening for transport dt_socket at address: 5005
```

一旦控制台显示测试正在监听端口`5005`，请点击 IDE 中的调试器图标。如果你设置了调试断点，测试将在断点处停止，你可以选择继续或结束测试。

在 IDE 中，它将如图 10-2 所示。

![](img/525090_1_En_10_Fig2_HTML.jpg)

上图展示了 API 测试调试时的命令提示符，显示与目标 VM 的连接和断开，地址为`localhost:5005`，传输方式为`socket`。顶部有“控制台”和“调试器”选项卡，当前选中了“控制台”选项卡。

**图 10-2** Intellij IDE 控制台

## 总结

在本章中，你学习了如何扩展测试框架并添加了一个`BaseTest`类，该类负责测试脚本所需的基础工作。你还添加了 TestNG XML 来创建测试套件。你学习了如何运行单个测试以及测试套件，还了解了如何查看执行报告。你现在知道了 RestAssured 的`log().all()`和`response.time()`方法，以及如何调试测试执行。

本章正式结束了 API 测试的学习。在下一章中，你将学习如何查看和使用 API 文档进行 API 测试。

脚注 1