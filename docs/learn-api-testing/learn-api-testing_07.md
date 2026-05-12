# 工具、框架和库

本章将帮助您深入了解用于测试基于 API 的软件应用程序和编写测试自动化脚本的工具。在本章中，您还将探索测试自动化脚本开发中使用的有用框架和库。

在开始本章之前，您应该阅读附录 B，并部署您将用作演示测试应用程序的示例应用程序。此外，您还应该通读示例应用程序中提供的 API 端点，您将使用这些端点来学习使用行业标准工具进行 API 测试。

在本章结束时，您应该对用于测试和编写自动化测试脚本的标准 API 测试应用程序、框架和库有很好的了解。

为了编写软件应用程序，我们使用 `IDE`（集成开发环境）。对于软件开发人员来说，在 `IDE` 中编写新代码并调试测试工程师报告的问题是一项日常工作。有一些 API 测试应用程序使得 API 的测试变得非常容易。您只需要在工具中添加一些配置即可测试 API 端点。在本书中，您将使用 Java 作为测试自动化语言来编写标准的测试自动化脚本。但是，您可以根据自己的判断使用任何其他语言。

对于快速的 API 测试，您可以使用我们将在以下小节中讨论的标准软件应用程序之一。此外，为了编写标准的测试脚本，您将了解一些框架和库，您将在后续章节中使用它们来编写测试框架。

## API 测试工具

让我们探讨业界用于测试 API 端点的软件/工具。`cURL` 是一个 Linux 工具。`Postman` 是基于浏览器/桌面的软件应用程序。`RestAssured` 是一个基于 Java 的开源框架，用于编写 `BDT`（行为驱动测试）脚本。

让我们在以下小节中逐一讨论它们。



### cURL

客户端 URL（cURL，即 Client URL）是一款用于两台机器间通信的 Linux 工具。它是最常见的用于测试 API 的命令行工具。我们来讨论一下如何使用这个工具进行 API 端点测试。它通常被开发者用来快速测试他们正在开发的 API。

每个应用在访问其资源前都需要进行身份验证。你将先从身份验证开始，然后结合 `cURL` 使用常见的 HTTP 方法来验证响应。这个工具也可以与各种编程语言结合使用，用于自动化测试。

##### 身份验证

对于拥有身份验证服务器来验证用户身份的 RESTful 服务，会生成一个令牌来访问服务器上的资源。必须通过 `cURL` 命令将其作为 bearer 令牌传递以进行身份验证。

对于联系人管理服务，身份验证端点是 `/auth/authenticate`。

由于这是一个 `POST` 方法，你需要将必要的参数传递给 `cURL` 命令。

应用就绪后，在终端窗口中输入以下命令以获取 bearer 令牌：

```
$ curl -d '{"userName": "admin", "password": "test123"}' -H 'Content-Type: application/json' http://localhost:8080/app/auth/authenticate -v
```

`-d` 用于传递数据。

`-H` 用于在请求头中传递元数据。

`-v` 用于详细输出，它包含响应头和授权 bearer 令牌。

以下是包含请求头的响应。授权令牌以粗体突出显示。

```
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> POST /app/auth/authenticate HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.64.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 44
>
* upload completely sent off: 44 out of 44 bytes
< HTTP/1.1 200
< Authorization: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sun, 03 Apr 2022 06:41:52 GMT
<
* Connection #0 to host localhost left intact
{"password":"$2a$10$cyztG895P5ViBcTF7WM60eQ7TRreIvXdNc/WWIgBIQT563PhOyCGe","username":"admin","enabled":true,"authorities":[{"authority":"ROLE_ADMIN"},{"authority":"ROLE_USER"},{"authority":"ROLE_MGR"}],"accountNonExpired":true,"accountNonLocked":true,"credentialsNonExpired":true}* Closing connection 0
```

#### POST

`POST` 方法包含一个从客户端发送到服务器的有效负载。你还需要在发送请求时传递令牌。从上面命令的输出中复制令牌，并将其传递给 `POST` 命令。

应用启动后，在终端窗口中输入以下命令：

```
$ curl -d '{ "firstName": "Firstname", "lastName": "Lastname", "email": "firstname@fl-testing.com"}' -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM' http://localhost:8080/app/api/v1/contacts -v
```

`-d` 用于传递数据；这是用于向联系人管理应用添加联系人的有效负载。

`-H` 用于在请求头中传递元数据；你正在请求头中传递一个 bearer 令牌以进行身份验证。

`-v` 用于详细输出。

以下是包含请求头的响应：

```
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> POST /app/api/v1/contacts HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.64.1
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM
> Content-Length: 88
>
* upload completely sent off: 88 out of 88 bytes
< HTTP/1.1 201
< Location: http://localhost:8080/app/api/v1/contacts/1004
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Transfer-Encoding: chunked
< Date: Sun, 03 Apr 2022 06:51:43 GMT
<
* Connection #0 to host localhost left intact
* Closing connection 0
```

`20X` 响应表示 `POST` 请求成功，并且已根据有效负载创建了记录。

在下一节中，你将通过 `GET` 调用来验证记录是否成功添加。

#### GET

`GET` 方法通常用于从服务器检索信息。你还需要在发送请求时传递令牌。API 期望提供 `contactId`；你将传递通过 `POST` 请求创建的联系人的 `contactId`。

应用启动后，在终端窗口中输入以下命令：

```
$ curl -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM’ http://localhost:8080/app/api/v1/contacts/1004 -v
```

`-H` 用于在请求头中传递元数据；你正在请求头中传递一个 bearer 令牌以进行身份验证。

`-v` 用于详细输出。

以下是包含请求头的响应：

```
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /app/api/v1/contacts/1004 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.64.1
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM
>
< HTTP/1.1 200
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sun, 03 Apr 2022 06:58:36 GMT
<
* Connection #0 to host localhost left intact
{"id":1004,"firstName":"Firstname","lastName":"Lastname","email":"firstname@fl-testing.com"}* Closing connection 0
```

`200` 响应表示 `GET` 请求成功，并且检索到了你使用 `POST` 方法创建的联系人。

在下一节中，你将使用 `PUT` 方法更新此记录。



#### PUT

`PUT` 方法通常用于更新服务器上的记录。发送请求时也需要传递令牌。

你创建的记录的 `id` 为 `1004`。因此，你需要在 URL 中传递 `id`，以告知服务器需要更新该 `id` 对应的记录。

启动应用程序后，在终端窗口中输入以下命令：

```
$ curl -d '{ "firstName": "Sudeep", "lastName": "Tripathy", "email": "st@learn-api-testing.com"}' -H 'Content-Type: application/json' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM' -X PUT http://localhost:8080/app/api/v1/contacts/1004 -v
```

`-d` 用于传递数据；这是将联系人添加到联系人管理应用程序的有效载荷。

`-H` 用于在请求头中传递元数据；你在请求头中传递 bearer 令牌用于身份验证。

`-X` 用于告知 `curl` 命令调用的是服务器上要执行的特定方法；你还在调用中添加了 `PUT`，以确保服务器将其理解为更新操作。

`-v` 用于详细输出。

以下是包含响应头的响应内容：

```
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> PUT /app/api/v1/contacts/1004 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.64.1
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM
> Content-Length: 85
>
* upload completely sent off: 85 out of 85 bytes
< HTTP/1.1 200
< Location: http://localhost:8080/app/api/v1/contacts/1004
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Transfer-Encoding: chunked
< Date: Sun, 03 Apr 2022 07:05:44 GMT
<
* Connection #0 to host localhost left intact
* Closing connection 0
```

`200` 响应表示 `PUT` 请求成功，因此你已成功更新了服务器上的资源。这可以通过 `GET` 调用来验证。

在下一节中，你将使用 `DELETE` 方法删除此记录。

#### DELETE

`DELETE` 方法通常用于删除服务器上的记录。发送请求时也需要传递令牌。

你创建的记录的 `id` 为 `1000`，因此你需要在 URL 中传递 `id`，以告知服务器需要删除该 `id` 对应的记录。

启动应用程序后，在终端窗口中输入以下命令：

```
$ curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM' -X DELETE http://localhost:8080/app/api/v1/contacts/1004 -v
```

`-H` 用于在请求头中传递元数据；你在请求头中传递 bearer 令牌用于身份验证。

`-X` 用于告知 `curl` 命令调用的是服务器上要执行的特定方法；你还在调用中添加了 `DELETE`，以确保服务器将其理解为删除操作。

`-v` 用于详细输出。

以下是包含响应头的响应内容：

```
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> DELETE /app/api/v1/contacts/1004 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.64.1
> Accept: */*
> Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTY0ODk2OTkxMiwiaWF0IjoxNjQ4OTY4MTEyfQ.VDbBzHLjjfDJgMmYZHwbR_l36l__0ZKy5XK8vhT3cZM
>
< HTTP/1.1 204
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Date: Sun, 03 Apr 2022 07:09:07 GMT
<
* Connection #0 to host localhost left intact
* Closing connection 0
```

`204` 响应表示 `DELETE` 请求成功，因此你已成功删除了服务器上的资源。这可以通过 `GET` 调用来验证，该调用将不会返回任何记录。

其他 HTTP 方法的使用方式类似。

以上是通过命令提示符使用 cURL 命令进行 API 测试的基础知识。在下一节中，你将使用另一个流行工具通过 GUI 测试相同的 API 端点。

cURL 命令位于 [`https://github.com/apress/learn-api-testing`](https://github.com/apress/learn-api-testing)。

#### Postman

Postman 是一款用于开发和测试 API 的行业标准 GUI 工具。它具有多种优势，例如通过导入/导出功能与其他团队成员共享测试。此外，可以使用单个工作区来开发/共享测试。你还可以在集合级别添加身份验证、参数化和断言，这些可被其下所有 API 测试使用。简而言之，你可以以专业的方式组织测试，与 cURL 相比，使用 Postman 进行协作要方便得多。

你将使用与上一节相同的 API 端点来演示 Postman GUI。你还将学习如何配置测试并添加断言。

#### 工作区

工作区是存放集合的地方（见图 4-1）。你可以创建多个工作区。它就像 Eclipse 或任何其他 IDE 中的项目工作区。

![](img/525090_1_En_4_Fig1_HTML.jpg)

**图 4-1** – Postman 集合

#### 全局变量/环境变量

Postman 具有全局变量（见图 4-2）的概念，可以在当前工作区的任何地方使用。环境变量可以在 API 的请求调用中使用。

![](img/525090_1_En_4_Fig2_HTML.jpg)

**图 4-2** – Postman 全局变量和环境变量

#### 集合

Postman 集合有助于对相似的 API 调用进行分组（见图 4-3）。你还可以在集合内创建文件夹以进行子分组。

在集合内，你可以使用全局变量、设置身份验证、执行测试和运行预请求脚本。所有 API 调用都可以访问其所属的集合，是否使用取决于 API 的配置。

![](img/525090_1_En_4_Fig3_HTML.jpg)

**图 4-3** – Postman 集合



##### 身份验证

你可以通过 `auth/authenticate` API 调用将 JWT 令牌设置为全局变量之一，并在所有 API 端点中将其用作授权标头。

图 4-4 展示了用于存储 `auth_token` 全局变量的脚本。

![](img/525090_1_En_4_Fig4_HTML.jpg)

*图 4-4 – 使用 Postman 全局变量设置 JWT 令牌*

该集合已配置为使用该全局变量，如图 4-5 所示。

![](img/525090_1_En_4_Fig5_HTML.png)

*图 4-5 – Postman 集合配置*

#### 参数

测试参数可以在集合中配置。图 4-6 显示 `test_url` 变量被配置为 `http://localhost:8080`。

![](img/525090_1_En_4_Fig6_HTML.jpg)

*图 4-6 – Postman 变量配置*

#### 断言

你可以在集合级别设置断言，这些断言会在每次 API 请求之后运行。你也可以在请求级别配置额外的断言。

有关断言代码，请参见图 4-7 中的第 `#4` 行。这是一种 JavaScript 语法。

![](img/525090_1_En_4_Fig7_HTML.jpg)

*图 4-7 – Postman 断言*

有关测试脚本断言的详细信息，请查阅 Postman 文档^(²⁶)。Postman 测试位于 `https://github.com/apress/learn-api-testing`。你可以在开始下一节之前将其导入到你的工作区中。这将帮助你快速理解请求。

## 请求

请求定义了你想要测试的 API 端点。在 Postman GUI 中，点击你想创建请求的给定集合上的三个点，并选择添加请求菜单选项。图 4-8 展示了为给定集合添加新请求的导航操作。

![](img/525090_1_En_4_Fig8_HTML.jpg)

*图 4-8 – Postman 的添加请求选项*

##### HTTP 方法

创建请求后，点击方法下拉菜单并选择适当的 HTTP 方法。图 4-9 展示了为给定请求选择 `POST` 作为方法类型。

![](img/525090_1_En_4_Fig9_HTML.jpg)

*图 4-9 – Postman POST 请求*

##### 身份验证

你需要使用在集合中配置为全局变量的请求身份验证。从请求子菜单中点击授权，并将授权设置为 `Inherit auth from parent`。

##### 变量

变量用于配置测试。例如，你可以配置测试应用程序 URL，并在 API 端点中使用该变量。

变量使用花括号。例如，在 `POST` 调用的请求中，你使用 `{{test_url}}` 作为应用程序 URL。

身份验证和变量使用如图 4-10 所示。

![](img/525090_1_En_4_Fig10_HTML.jpg)

*图 4-10 – Postman 授权*

授权通过 JWT 令牌完成。这是由 `auth/authenticate` 调用设置的。你需要传递用户凭据以从授权服务器获取授权令牌。图 4-11 展示了传递用户凭据以获取授权令牌。

你已经在“身份验证”部分看到了如何在全局变量 `auth_token` 中存储授权令牌。这将设置全局变量，后续的请求调用将使用相同的变量进行身份验证。

![](img/525090_1_En_4_Fig11_HTML.jpg)

*图 4-11 – 用户凭据*

##### 控制台

与请求的交互可以在 Postman 控制台中查看。最好打开控制台，因为它有助于调试请求。

从请求的测试子菜单中，你也可以添加 JavaScript 代码来打印响应。可以将以下代码片段添加到 `auth/authenticate` 调用的测试子菜单中，以确保设置了 `auth_token` 全局变量：

```
console.info(pm.globals.get("auth_token"));
```

图 4-12 展示了在*测试*子菜单中使用了上述代码片段的 `auth/authenticate` 请求。

![](img/525090_1_En_4_Fig12_HTML.jpg)

*图 4-12 – Postman 测试*

点击 Postman GUI 左下角可见的控制台按钮，打开控制台。图 4-13 展示了控制台。

![](img/525090_1_En_4_Fig13_HTML.png)

*图 4-13 – Postman 控制台*



#### POST

对于`POST`请求，您需要传入载荷、提供授权，并添加测试（如有）。

1.  点击**Body**子菜单，添加所需载荷，从子菜单中选择**raw**，然后选择**JSON**。在文本区域中添加载荷。
2.  点击**Auth**子菜单，选择**继承自父级**。
3.  点击**Tests**子菜单，添加用于断言的 JavaScript 代码。

让我们使用联系人管理示例应用程序来测试给定的端点。  
从集合中触发`auth/authenticate`端点以获取身份验证令牌。

从集合中选择**Create Contact**端点，点击请求上的**Send**按钮。查看控制台日志以获取详细信息。它将显示`201`作为响应状态码，表示请求成功。

#### GET

对于`GET`请求，没有载荷。对于所有选择继承自父级的请求，授权的步骤类似。

从集合中选择**Find Contact**端点，点击请求上的**Send**按钮。查看控制台日志以获取详细信息。它将显示`200`作为响应状态码，表示请求成功。

#### PUT

对于`PUT`请求，添加所需的载荷。从集合中选择**Update Contact**端点，点击请求上的**Send**按钮。查看控制台日志以获取详细信息。它将显示`200`作为响应状态码，表示请求成功。

#### DELETE

对于`DELETE`请求，没有载荷。从集合中选择**Delete Contact**端点，点击请求上的**Send**按钮。查看控制台日志以获取详细信息。它将显示`204`作为响应状态码，表示联系人已删除。然后再次点击**Find Contact**；它将显示`404`作为响应状态码，表示请求出现问题。

图 4-14 显示了控制台中的所有请求。

![](img/525090_1_En_4_Fig14_HTML.png)

显示从学习 API 测试部分的销售联系人应用 - Spring J W T 中访问删除联系人操作的屏幕截图。一段包括开闭括号的四行代码分别将状态和消息读取为 404 和未找到 ID 为 xxx 的联系人。下方控制台部分显示了一系列请求。

**图 4-14**  
显示请求的 Postman 控制台

Postman 对于开发人员和测试人员来说都是一个相当不错的工具，尤其是当 API 处于开发阶段时^(²⁷)。在下一节中，您将探索 RestAssured。

Postman 脚本位于[`https://github.com/apress/learn-api-testing`](https://github.com/apress/learn-api-testing)。

### RestAssured

RestAssured 是一个开源的 REST API 测试框架，由 Johan Haleby^(²⁸)开发并维护。它支持多种语言，如 Java、Kotlin 和 Scala。它允许测试人员专注于测试本身，而无需担心请求如何发送到服务器以及如何从服务器读取响应，从而简化了测试人员的工作。它是一个完整的工具包，您可以在其中编写代码向服务器发送请求、从服务器读取响应并执行各种断言。

RestAssured 拥有自己的 DSL，并基于*given/when/then*模式工作。您将在后续章节中利用其特性编写更健壮和原子化的测试。

您将使用 RestAssured 执行与使用 cURL 和 Postman 相同的操作。

按照以下简单步骤设置 Maven 项目：

```
$ mvn archetype:generate -DgroupId=com.contact.mgmt -DartifactId=restassured-tests -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
```

将目录切换到创建的项目，并用所需的依赖项更新`pom.xml`。您可以用以下代码片段覆盖现有的`pom.xml`：

```
<project>
    <groupId>com.contact.mgmt</groupId>
    <artifactId>restassured-tests</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    <name>联系人管理 API 测试</name>
    <url>http://maven.apache.org</url>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>5.6.2</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.vintage</groupId>
            <artifactId>junit-vintage-engine</artifactId>
            <version>5.6.2</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.rest-assured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>4.5.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.2</version>
            </plugin>
        </plugins>
    </build>
    <dependency> <!-- 如果需要指示其为测试依赖 -->
        <groupId>io.rest-assured</groupId>
        <artifactId>rest-assured</artifactId>
        <version>4.5.0</version>
        <scope>test</scope>
    </dependency>
</project>
```

高亮显示的是 RestAssured 依赖项。

创建一个测试类`ContactManagementTest.java`。

如下定义变量。这是被测试的应用程序 URL。

```
private final String app = "http://localhost:8080/app";
```

要获取授权令牌，请在测试类中添加以下方法：

```
private String getJwtToken() {
    String admin = "src/test/resources/admin.json";
    String url = app + "/auth/authenticate";
    return
        given()
            .body(new File(admin))
            .contentType("application/json")
        .when()
            .post(url).getHeader("Authorization");
}
```

- `admin`变量是身份验证载荷。
- `post(url).getHeader("Authorization")`从响应中读取令牌并返回给调用者。

让我们为`Create`、`Find`、`Update`和`Delete`添加测试方法。

#### 创建联系人

为`Create Contact`添加以下代码片段：

```
@Test
@DisplayName("创建联系人")
public void tesAddContact() {
    String addContact = "src/test/resources/contact.json";
    String url = app + "/api/v1/contacts";
    given()
        .body(new File(addContact))
        .header("Authorization", "Bearer " + getJwtToken())
        .contentType("application/json")
    .when()
        .post(url)
    .then()
        .statusCode(201);
}
```

- `addContact`是包含您需要创建的联系人详情的请求载荷。
- `String url = app + "/api/v1/contacts";`是创建联系人的端点。
- `post(url)`是 HTTP `POST`方法。
- `then().statusCode(201);`对响应状态码执行断言。

#### 更新联系人

为`Update Contact`添加以下代码片段：

```
@Test
@DisplayName("更新联系人")
public void tesUpdateContact() {
    String updateContact = "src/test/resources/updateContact.json";
    String url = app + "/api/v1/contacts/{id}";
    HashMap query = new HashMap();
    query.put("id", 1001);
    given()
        .body(new File(updateContact))
        .header("Authorization", "Bearer " + getJwtToken())
        .contentType("application/json")
    .when()
        .put(url, query)
    .then()
        .statusCode(200);
}
```

- `updateContact`是包含您需要更新的联系人详情的请求载荷。
- `String url = app + "/api/v1/contacts/{id}";`是更新联系人的端点。
- `query.put("id", 1001);`用于传递查询参数。
- `put(url, query)`是 HTTP `PUT`方法。
- `then().statusCode(200);`对响应状态码执行断言。

#### 查找联系人

为`Find Contact`添加以下代码片段：


```java
@Test
@DisplayName("查找联系人")
public void tesFindContact() {
    String url = app + "/api/v1/contacts/{id}";
    HashMap query = new HashMap();
    query.put("id", 1002);
    given()
        .header("Authorization", "Bearer " + getJwtToken())
        .contentType("application/json")
        .when()
        .get(url, query)
        .then()
        .statusCode(200);
}
```

`String url = app + "/api/v1/contacts/{id}";` 是用于查找联系人的端点。  
`query.put("id", 1002);` 用于传递查询参数。  
`get(url, query)` 是 HTTP `GET` 方法。  
`then().statusCode(200);` 对响应状态码执行断言。

添加以下用于“查找联系人”的代码片段：

```java
@Test
@DisplayName("删除联系人")
public void tesDeleteContact() {
    String url = app + "/api/v1/contacts/{id}";
    HashMap query = new HashMap();
    query.put("id", 1003);
    given()
        .header("Authorization", "Bearer " + getJwtToken())
        .contentType("application/json")
        .when()
        .delete(url, query)
        .then()
        .statusCode(204);
}
```

`String url = app + "/api/v1/contacts/{id}";` 用于传递查询参数。  
`query.put("id", 1003);` 用于传递查询参数。  
`delete(url, query)` 是 HTTP `DELETE` 方法。  
`then().statusCode(204);` 对响应状态码执行断言。

让我们执行测试。在终端窗口中输入以下命令：

```
$ mvn clean test
```

测试执行结果如下所示。

```
[INFO] Scanning for projects...
[INFO] Building Contact Management API Test 1.0-SNAPSHOT
[INFO]  T E S T S
[INFO] com.contact.mgmt.api.tests.ContactManagementTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.849 s - in com.contact.mgmt.api.tests.ContactManagementTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
[INFO] Total time: 7.547 s
[INFO] Finished at: 2022-04-03T14:37:58+05:30
[INFO] Final Memory: 18M/211M
```

你可以看到所有测试都已通过。

这是编写基于 `RestAssured` 的 API 测试的最简单方法。在第 9 章和第 10 章中，你将从头开始开发一个测试框架，并编写基于 `RestAssured` 框架构建的原子测试。

`RestAssured` 项目位于 [`https://github.com/apress/learn-api-testing`](https://github.com/apress/learn-api-testing)。

## 框架/库

一个标准的测试脚本包含一个测试方法和一个用于记录步骤和错误的日志记录器。输出结果存储在某种数据结构中，以便在脚本末尾进行断言。此外，测试脚本应可配置，以便在任何测试环境中运行。本节仅概述这些框架/库。在后续章节中，当你开发框架时，将更深入地探索这些框架/库。

如果你对这些框架/库不熟悉，请查阅相关的使用文档。

### TestNG

编写测试自动化需要一个框架，这有助于规范测试脚本。`TestNG` 是一个在软件测试社区中广泛使用的框架。

`JUnit` 是单元测试框架，在 Java 开发人员中非常流行。`TestNG` 借鉴了 `JUnit` 的测试编写风格，并在开源社区中获得了良好的支持。

`TestNG` 有其自身的优势，例如使用基于 XML 的文档创建测试套件、注解、并行测试执行、数据提供程序等功能，这些使其成为测试框架的优选。

你将使用 `TestNG` 来编写 API 测试。在接下来的章节中，当你开始编写测试脚本时，将了解一些特性。

你可以在 [`https://testng.org/doc/`](https://testng.org/doc/) 了解更多关于 `TestNG` 的信息。

### Log4j

就像软件源代码一样，测试脚本也需要日志记录。`Log4j` 是一个流行的库，用于记录测试执行期间的步骤和异常。这是调试测试的好方法。你将在测试框架中使用此库。

`Log4j` 是一个 XML 文档，你可以在其中定义测试脚本如何根据上下文和日志级别（如 `INFO`、`WARN` 或 `ERROR`）记录文本。

鉴于最近的 `Log4j` 漏洞，请查阅 `Log4j` 文档，以找到适合在测试框架中使用的版本。

### Jackson-Databind

API 返回 JSON 格式的数据，作为测试人员，你需要解析响应以进行断言。最好的 JSON 转 Java 库之一是 `Jackson-Databind`。你将在测试框架中使用它来存储 API 响应，以提高易用性和可读性。毋庸置疑，`assertj` 在断言 Java 对象方面表现出色。

### HashMap

某些 API 需要在 URL 中包含参数。借助 `HashMap`，你可以参数化 API。`HashMap` 是你在测试框架中将要使用的 Java 集合。

### Assertj

每个测试都需要断言。虽然 `TestNG` 提供了测试断言，但 `assertj` 是最便捷的，因为它提供易于使用的方法并支持多种断言，包括 Java 集合。

接下来，你将学习如何使用 `assertj` 中的功能。同时，你应阅读位于 [`https://assertj.github.io/doc/`](https://assertj.github.io/doc/) 的文档。

### Java Spring

Java Spring 拥有最优秀的框架之一。它消除了大量样板代码，并提供了现成的包来配置测试的执行方式。

你将使用 Java Spring 的 `@Configuration`、`@PropertySource` 和 `@ComponentScan` 注解以及 Spring Bean 来配置 API 测试和测试环境。你将在后续章节中看到具体用法。

## 总结

在本章中，你了解了测试软件应用程序 API 的标准工具。此外，你还了解了有用的框架和库，这些将在接下来的章节中使用。在下一章中，你将学习测试金字塔。


