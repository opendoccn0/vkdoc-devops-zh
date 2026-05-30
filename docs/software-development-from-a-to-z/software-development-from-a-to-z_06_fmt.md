# 6. 前端开发

在本章中，我们将戴上前端开发者的帽子，将设计师所做的一切与上一章开发的后端连接起来。

你有没有意识到，我们所谈论的每一个角色实际上都是将某物与某物连接起来？产品经理连接业务需求和开发，设计师将产品和业务目标与用户需求连接起来，后端开发者将数据与产品连接起来，最后（实际上还没完），我们的前端开发者将连接后端和设计。没错，软件开发就是将多个模块连接起来。

我们软件工程师的目标是连接人与技术。有些人将技术及其进步视为问题，而我们想要证明它实际上是问题的解决者。让我们一步一步共同实现它。在上一章中，我们为数据准备了幕后工作。在本章中，我们将使用准备好的端点将数据呈现给用户，并在用户界面中展示出来。

这里同样需要编程，所以请接受一个事实：没有代码就没有软件创建，并准备好编写一些代码。“但我在上一章已经写过一些代码了，”有人可能会说。是的，没错。然而，这有些不同。后端代码与前端代码的主要区别在于，你可以直接在浏览器中立即看到前端代码的结果。

### 注意

如果你完全确定前端不适合你，或许可以跳过本章，直接进入测试和 DevOps 部分。或者，你可能已经是一位经验丰富的前端开发者，本章对你来说可能略显基础；但如果你认为编码很难，你并不擅长这个，而且上一章已经让你写了足够多的代码，请花一分钟深呼吸，重新考虑一下。

在本章中，我们将经历一个有趣的过程，展示编程界面并让它们呈现你想要的任何外观是多么容易。

### 免责声明

本章中出现的所有代码示例均在 Chrome、Safari 和 Firefox 浏览器中测试过。我们不保证这些示例能在 Internet Explorer 中运行。

## 让我们开始编码吧！

打开你喜欢的文本编辑器，输入“`Hello my dear friend! &hearts;`”，完全按照这个格式。然后将此文件保存为 `hello.html`。

如果你在 macOS 上使用 TextEditor，请选择 格式 -> 制作纯文本

保存文件后，双击打开它。你会看到浏览器窗口打开，如图 6-1 所示。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig1_HTML.jpg](img/465171_1_En_6_Fig1_HTML.jpg)

图 6-1

你的第一个 HTML 文件在浏览器中呈现

你还想探索更多吗？或者这还不够有说服力？再次在编辑器中打开该文件，只需添加几行内容：

```
Hello my dear friend!
&hearts;
```

保存文件，在浏览器中打开，你会看到类似图 6-2 的内容。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig2_HTML.jpg](img/465171_1_En_6_Fig2_HTML.jpg)

图 6-2

为文本添加颜色、处理图片以及居中内容

每次刷新页面时，猫咪图片都会变化。实际上，这就是互联网的运作方式——它充满了猫咪，其他一切都只是噪音。

每次想更换猫咪图片都得刷新页面，这有点烦人。让我们再添加最后一行代码。在文本编辑器中打开文件，添加以下内容：

```
Hello my dear friend! &hearts;

const src = 'http://thecatapi.com/api/images/get?format=src&type=gif'
setInterval(() => {
document.getElementsByTagName('img')[0].src = src + '&ts=' + Date.now()
}, 3000)
```

你可以从 `beforeyouskip.html` 文件中复制这段代码。

在浏览器中刷新页面并查看。你会看到每 3 秒钟猫咪图片就会变化一次。

你还在看吗？我们知道猫咪很迷人，但我们还有一些工作要做。

仅用几行代码，你就能够将页面内容居中、添加图片和文字颜色，并让页面上的内容无需刷新就能变化。这有多么神奇？即使编程过程不足以说服你继续阅读本章，我相信猫咪也能做到。那么，让我们试着理解什么是前端，以及它从何处开始。

## 前端从哪里开始？

我们已经讨论过设计，也实现了一些深入的幕后后端部分。前端从哪里开始？实际上，它已经开始了。在设计时，我们就已经在考虑前端开发者将如何实现它。在后端工作时，我们已经在思考如何将数据传递给前端。

那么，什么是前端？前端是我们应用程序的可见部分，也是它与后端之间的连接。因此，除了作为应用程序的门面，前端还有一些不可见的部分，将这个门面连接到位于后端的“大脑”。

此外，前端应用程序必须获取数据，并以有吸引力且动态的方式展示它。你还记得我们画的那张解释前端组成部分的图吗，如图 6-3 所示？

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig3_HTML.jpg](img/465171_1_En_6_Fig3_HTML.jpg)

图 6-3

HTML、CSS 和 JS：前端开发的三大支柱

你可以看到它基本上由三部分组成：HTML（超文本标记语言）、CSS（层叠样式表）和 JS（JavaScript）。这些是什么？HTML 代码定义了我们界面的结构；CSS 定义其样式；JS 定义其如何随时间变化，并负责与后端通信，同时确保所有数据变化都能传递到我们的界面。这就是前端开发的三大支柱。当然，你可能听说过很多关于 Web 开发的东西——很多流行词汇，如 less、sass、react、redux、vue.js、bootstrap、material design、serverless（呃）——但请记住，最终浏览器真正理解并能够解释的只有这三样东西：HTML、CSS 和 JavaScript。基本上，浏览器会解析我们的 HTML 代码，用 CSS 代码为其设置样式，并解释 JavaScript 代码以执行我们指示的任何操作。

实际上，在上一节中你已经使用过这三种技术了！检查一下——我们的文档结构由 HTML 定义：

```
Hello my dear friend! &hearts;
```

样式（颜色、对齐等）由 CSS 定义：

```
Hello my dear friend! &hearts;
```

最后，页面的动态部分（更换猫咪图片）由 JavaScript 定义：

```
const src = 'http://thecatapi.com/api/images/get?format=src&type=gif'
setInterval(() => {
document.getElementsByTagName('img')[0].src = src + '&ts=' + Date.now()
}, 3000)
```

所以，你已经尝试过所有这些了。同时，我们也发现前端在开发过程的早期阶段就开始了。你现在可能问自己：前端在哪里以及何时结束？实际上，它永远不会结束。一旦你的应用程序发布到生产环境，你就会发现自己处于一个持续变更和改进的过程中。你必须确保你的产品符合现代网络标准、新用户的需求以及新的业务目标。你的主要愿望是始终保持在领先地位。这就是为什么为你的应用程序开发前端的过程，以及与之相关的任何过程，永远不会停止——除非你决定退出你的产品，让它独自在广阔而野性的网络世界中自生自灭。

让我们更详细地讨论三大支柱中的每一个。

### 标记（Markup）与 DOM

标记是我们应用程序的骨架。标记定义了页面的结构及其内容的占位符。二十多年来（自 1993 年发展以来），HTML 一直用于创建网页和 Web 应用程序。

简而言之，HTML 文档由一组标签、标签的属性以及这些标签的内容组成。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig4_HTML.jpg](img/465171_1_En_6_Fig4_HTML.jpg)

图 6-4 浏览器如何渲染带有`title`属性的段落

- **HTML 标签**：可被视为一个容器，用于定义其所包含内容的语义。每个标签都写在尖括号中（例如，`<p>` - 段落标签）。标签可以打开和关闭——例如，`<p>`定义了一个段落的开始，而`</p>`定义了其结束。

- **HTML 属性**：某些标签可以有一些属性，这些属性除了定义标签的语义外，还能进一步描述和定义该标签。属性可以有不同的值。属性写在开始标签内，其值写在后跟等号的引号内。例如，`title`属性可以应用于任何标签，当鼠标悬停在包含此`title`的元素上时，会产生文本浮现的效果（例如，`<p title="my nice paragraph">`）。

- **HTML 标签的内容**：标签内出现的任何文本都是页面的内容。浏览器会将其渲染并显示为文本，同时应用相应标签及其属性的语义和基本样式。例如，图 6-4 将渲染为一个简单的段落，当鼠标悬停在其上时会显示标题：`<p title="my nice paragraph">Hello reader!</p>`

有许多不同的标签可以用来构建文档结构。我们已经讨论过段落标签`<p>`，也见过用于图像的标签`<img>`，但在介绍其他标签之前，我们先来谈谈 DOM。

### 文档对象模型（Document Object Model）

DOM（文档对象模型）基本上是浏览器在打开任何网页时创建的一种结构。由于其浏览器渲染引擎从上到下读取标记代码，DOM 被表示为一棵树（图 6-5）。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig5_HTML.jpg](img/465171_1_En_6_Fig5_HTML.jpg)

图 6-5 DOM 树表示

在此图中，您已经可以看到有一个称为`html`的根元素，以及称为`head`和`body`的元素。在继续介绍其他 HTML 标签之前，我们先来讨论它们。

所以，`<html>`元素包含了您的整个网页。它告诉浏览器此文档是一个`html`文档，因此浏览器确切地知道如何读取和解释它。在`html`标签内部有两个主要的容器：`<head>`和`<body>`。`<head>`标签包含了您网页的所有元数据——其标题、描述、语言、任何与搜索引擎优化（SEO）相关的数据、`favicon`路径等。

所有将出现在您页面上的内容都应包含在`body`标签内。这实际上是有道理的：`head`用于简短的描述性信息，而`body`用于所有其他内容。因此，没有内容的 HTML 文件的基本结构如下所示：

```
<html>
  <head>
    ...
  </head>
  <body>
    ...
  </body>
</html>
```

请注意，标签就像包含内容的盒子。盒子可以包含其他盒子，而这些盒子又可以包含其他的盒子。因此，`html`标签包含`head`和`body`标签，而`body`标签又将包含许多其他定义网页结构和内容的标签。

### 标题（Headings）

让我们讨论一些标签。我们已经讨论过段落标签：`<p>`。`p`标签内的内容将作为一个新段落显示。

如果您想突出显示页面的标题，可以使用标题标签。标题标签从最大的标题`<h1>`开始，一直到最小的标题`<h6>`。因此，中间还有`<h2>`、`<h3>`、`<h4>`和`<h5>`。尝试在您的 HTML 文件中为不同标题标签创建内容，并在浏览器中查看效果：

```
<h1>Hello reader!</h1>
<h2>Hello reader!</h2>
<h3>Hello reader!</h3>
<h4>Hello reader!</h4>
<h5>Hello reader!</h5>
<h6>Hello reader!</h6>
```

其显示效果将如图 6-6 所示。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig6_HTML.jpg](img/465171_1_En_6_Fig6_HTML.jpg)

图 6-6 HTML 标题标签（从`h1`到`h6`）

### 超链接（Hyperlinks）

当然，没有超链接就没有互联网。您使用维基百科吗？您是否曾经遇到过这样的情况：您本来想查找例如暹罗猫的资料，却在 5.5 小时后了解到了关于区块链技术和大麻合法化影响的一切？维基百科的超链接真是防不胜防。让我们看看产生这种“恶”的 HTML 标签是什么。这个标签叫做锚点，写作`<a>`。您还记得属性吗？这个标签只有在您向其提供一个名为`href`的属性时才起作用（`href`意指**超文本引用**）。这很合理，对吧？如果我们想把某人送到某个地方，我们应该提供给他们一个去哪里引用的指引。标签的实际内容将是您希望作为链接显示在页面上的文本。假设我们想把用户送到谷歌网站，并且希望单词“google”作为超链接出现在页面上。那么标记代码将如下所示：

```
<a href="https://google.com">Google</a>
```

您也可以引用自己网站的其他页面，只需提供相对于这些页面的路径即可。

路径可以是相对路径，也可以是绝对路径。绝对路径意味着您提供从您（或任何其他）服务器根目录开始的完整路径；相对路径意味着您提供相对于当前文档的路径。

因此，例如，如果我们有一个名为`hyperlink1.html`的页面，并且想引用用户到位于同一路径下的另一个名为`hyperlink2.html`的页面，我们可以这样做：

```
<a href="hyperlink2.html">Go to the second page</a>
```

请查看本章代码文件夹中的`hyperlink1.html`和`hyperlink2.html`这两个 HTML 页面。

默认情况下，链接会在您当前所在的同一标签页中打开。如果您希望链接在新标签页中打开，可以提供另一个名为`target`的属性，其值为`_blank`：

```
<a href="https://google.com" target="_blank">Google in new tab</a>
```

#### 图片

正如互联网离不开超链接，它也离不开图片。你已经使用过图片标签，它写作`<img>`。它必须有一个名为`src`（图片源）的属性，但它不包含任何内容，因为其内容实际上由图片源定义。由于所有 HTML 标签都必须被打开和关闭，它自我关闭。这类标签被称为“自闭合”标签。因此，它写作：

```
<img src="path/to/image.jpg">
```

与锚标签的`href`属性类似，`src`属性也可以使用绝对或相对值。因此，你可以将图片放在 HTML 文件附近，并在`src`属性中提供相对路径。例如，如果我们把一张名为`cat.png`的图片放在`img`文件夹内，可以使用`img`标签像这样显示它：

```
<img src="img/cat.png">
```

默认情况下，图片会以其原始尺寸显示。有时这并不合适，因为图片大小可能与页面布局不符。为了解决这个问题，HTML 规范允许你在`img`标签上使用`width`和`height`属性。如果你只指定其中一个属性，另一个会按比例缩放。尺寸可以用绝对值（例如像素）指定：

```
<img src="img/cat.png" width="500">
```

或者用相对值，即百分比（这是相对于父元素的百分比）。如果我们的图片是`body`标签的直接子元素，那么相对宽度将相对于 body，并占据我们指定的屏幕精确比例：

```
<img src="img/cat.png" width="50%">
```

检查名为`image.html`文件中的代码。尝试调整浏览器页面的大小。你会注意到，用像素指定宽度的图片始终保持不变，而用百分比指定大小的图片会根据浏览器的大小相应调整。

当网页元素能够轻松适应打开它们的设备大小时，意味着它们具有响应性和自适应性。响应式和自适应是当今网络非常重要的概念。设备种类繁多，你希望自己的产品能在所有设备上运行。或者……也许并非如此？这就是理解用户至关重要的原因。你必须很好地了解哪些设备使用最频繁，并确保你的产品在这些设备上表现完美。如今，软件是基于“移动优先”的范式构建的，这意味着首要任务是确保产品在移动设备上显示良好。这很好理解——如今人们使用移动设备的频率远高于桌面设备。

#### 表单

既然我们开始谈论用户，那就来思考一下与他们的互动和沟通。很多时候，除了向用户展示一些内容，你还希望接收用户的一些数据或确认信息。

当我写下这些文字时，是 2018 年 5 月 25 日，这意味着欧盟《通用数据保护条例》今天生效了。在向用户索要数据时，千万不要低估这项法律的威力！但在你考虑法律之前，你可能想知道如何使用 HTML 向用户索要数据，对吧？HTML 规范有一种使用`<form>`标签实现的方法。在`form`标签内部，你可以放置许多用于索要用户数据的输入项。我们来谈谈这些输入字段。

输入标签（`<input>`）也是自闭合标签，可以拥有多个用于指定具体输入字段类型的属性。默认情况下，你甚至不需要提供任何属性，输入类型就是`text`。这是一个通用的输入框，你可以写入任何文本：

```
<input type="text">
```

它会在网页上渲染，如图 6-7 所示。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig7_HTML.jpg](img/465171_1_En_6_Fig7_HTML.jpg)

图 6-7 激活和未激活的输入标签

通过为输入标签提供一个名为`type`的属性，可以实现不同类型的输入。其值可以非常多样，例如：

- `password`
- `number`
- `date`
- `e-mail`
- `checkbox`
- `range`
- `search`

例如，这个表单：

```
姓名：<input type="text">
密码：<input type="password">
年龄：<input type="number">
邮箱：<input type="e-mail">
你最喜欢的颜色：<input type="checkbox">
出生日期：<input type="date">
```

将会渲染如图 6-8 所示。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig8_HTML.png](img/465171_1_En_6_Fig8_HTML.png)

图 6-8 包含不同类型输入字段的表单

请查看`form.html`文件中包含不同类型输入字段的代码。当然，现在你可能会问：“好吧，那我该拿这些数据做什么呢？”这是一个合理的问题，在这一点上，单纯的 HTML 是不够的。我们需要以某种方式收集这些数据，并将其交给后端进行处理、存储或执行某些操作。我们稍后再回到这个问题。

除了为页面元素提供一些语义外，你还想给页面一些结构，并定义一些重要的分区。这就是为什么 HTML 规范为你提供了一个非常重要的元素，叫做 `<div>`。`<div>` 标签意为“分区”。这个标签本身没有任何附加的样式，但它对于将内容块彼此分开并设置不同样式非常有用。

### 内联元素和块级元素

你可能已经注意到，有些元素出现在同一行，而有些则出现在下一行。所有元素都具有的一个非常重要的特性与相对于前一个元素的位置有关。它可以是以下两种之一：

- **内联元素**：出现在它们被调用的同一行。例如，`<a>`、`<img />`、`<span>` 是内联元素。

- **块级元素**：占据整行，下一个元素将从新的一行开始渲染。`<div>`、`<p>`、标题元素（`<h1>`–`<h6>`）是块级元素。

你可能已经注意到，我们提到了 `<span>` 元素作为内联元素的一个例子。`<span>` 元素是一个小型且不可见的标签，不提供任何上下文或特定样式。然而，它和 `<div>` 一样是一个非常重要的标签，因为它可以在内联中使用，以不同于行中其他内容的方式为包裹的内容设置样式。例如，

```
敏捷的棕色狐狸跳过了懒惰的狗
```

这段代码将会渲染如图 \[6-9] 所示。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig9_HTML.jpg](img/465171_1_En_6_Fig9_HTML.jpg)

图 6-9 使用 Span 元素为整个短语中的一个词设置样式

关于 HTML，我们可以谈很多，包括它的规范、不同的标签（我们还没有涵盖，例如，列表标签 `<ul>` 和 `<ol>`，或媒体标签如 `<video>` 或 `<audio>`）、它们的属性，以及使用这种简单而强大的标记语言可以实现的各种神奇效果，但我们相信，我们已经提供了足够的信息，让你能够搜索到关于这个主题你感兴趣的内容。让我们通过这个简单的练习来检验一下。

#### 关于 HTML 的练习

创建一个简单的 HTML 页面，包含以下内容：

- 显示你名字的标题

- 你的照片

- 关于你自己的几个段落

- 指向你社交主页的链接（例如，LinkedIn、GitHub），如果没有社交账号，可以只提供一个指向 [`www.apress.com/`](https://www.apress.com/) 的链接

- 添加一个简单的表单，用于询问阅读你主页的人的姓名和邮箱，并添加一个提交按钮

最后，你的页面应该类似于下图 \[6-10]。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig10_HTML.jpg](img/465171_1_En_6_Fig10_HTML.jpg)

图 6-10 创建标记以产生相似的渲染结果

你可以在 `exercise.html` 文件中找到此页面的代码。

既然你现在是创建网页 HTML 结构的专家了，让我们开始为它们美化样式吧！

## 样式

当然，如果我们的网页只是简单的黑色文字，即使它被巧妙地组织成段落、分区、锚点和其他优秀组件，我们也无法享受其中。我们需要调整颜色、字体、大小、对齐方式、定位、背景以及许多其他东西，来让页面赏心悦目，并能在任意设备的任何浏览器中正常运行。这时 CSS 就派上用场了，本节我们将讨论 CSS，以及不同类型的布局和现成的设计系统。

CSS 是一种用于描述 HTML 标记样式规则的语言。*层叠*（*cascading*）这个术语简单定义了一种优先级方案，用于当多条样式规则匹配到同一个元素时的情况。

样式规则以一种简单的格式编写——规则名称后跟冒号和其值。例如，红色文本颜色的规则如下所示：

```
color: red;
```

当然，规则必须应用于某些对象；它们不能凭空存在。规则可以应用于某个特定元素，也可以应用于一组元素。这取决于你决定指定这些规则的方式。指定 CSS 规则主要有三种方式：

- 内联样式：CSS 规则通过标签中的 `style` 属性附加到特定元素上：`<p style="color: red;">你好！这是红色段落</p>`

- 内部样式表：CSS 规则写在 HTML 文件 `<head>` 元素内的 `<style>` 标签中。规则必须写在由选择器定义的块内。例如，要将 `color: red` 规则应用于所有段落，你可以这样写：

```
p {
    color: red;
}
```

- 外部样式表：CSS 规则的写法与写在 `<style>` 标签内时相同，只是它们位于一个扩展名为 `.css` 的外部文件中，并通过包含 CSS 文件路径的特殊标签 `<link>`（在 `href` 属性中）导入到 HTML 文件：`<link rel="stylesheet" href="style.css">`

每种方式各有什么优势？如果你只需要微调某一个特定元素，可以使用内联样式。如果你需要为不同的元素组指定相似的样式，但样式数量不多，可以在同一个文件的 `<style>` 标签内创建内部样式。但如果你有一个描述不同样式或不同元素组动画的大型复杂样式表，则应该选择外部样式表。请查看 `inline-style.html`、`internal-style.html` 和 `external-style.html` 文件，它们分别展示了这三种样式表的使用方式。

你可能已经注意到，当我们在 `<style>` 标签内或外部文件中指定样式规则时，我们会将规则包裹在对应要应用样式的元素块中：

```
p {
    color: red;
    font-size: larger;
}
```

这是否意味着我们只能为标签指定样式？如果我们不希望所有段落看起来都一样呢？实际上，我们可以为其指定样式规则的块可以相当复杂。这个块被称为选择器，这是 Web 开发中最重要的概念之一。

选择器定义了我们要应用某种特定样式的元素组。它可以通过标签、类、ID 或它们的组合来描述。

原来 HTML 元素可以拥有 ID 和类，这些也可以用作 CSS 选择器。让我们来讨论它们。

- 元素的 ID 是一个属性（`id`），其值必须唯一地标识该元素。例如，`<p id="first">这是我的第一个段落</p>`

- 元素的类是一个属性，它可以标识多个元素，通常用于需要以相同方式样式化或选择多个元素时。例如，`<p class="important">此段落包含一些重要信息</p>`

我们为类和 ID 编写选择器的方式与为标签编写选择器的方式不同。所以：

### CSS 选择器与基础样式

#### 选择器

- 标签选择器即使用标签名称：

  - `p` — 选择段落标签

  - `img` — 选择图片标签

  - `div img` — 选择 `div` 块内的 `img` 标签

- ID 选择器：在元素 `id` 值前加 `#`：

  - `#first` — 选择 `id` 为 "first" 的元素

- 类选择器：在类名前加 `.`：

  - `.important` — 选择所有具有 "important" 类的元素

  - `p.important` — 选择所有具有 "important" 类的段落元素

  - `div img.important` — 选择所有位于 `div` 内且具有 "important" 类的图片元素

  - `#first .important` — 选择位于 `id` 为 "first" 的元素内且具有 "important" 类的所有元素

有关选择器的更多信息，请查看 w3c 页面：[`https://www.w3schools.com/cssref/css_selectors.asp`](https://www.w3schools.com/cssref/css_selectors.asp)。同时请参考文件 `selectors.html` 中的代码。

现在你已经知道如何选择元素以及编写包含 CSS 规则的块，接下来我们讨论规则本身。我们可以应用哪些规则？CSS 能做什么？在当今时代，我想你只能问：“CSS 有什么不能做的？”因为 CSS 如今非常强大！如果你用谷歌搜索“仅用 CSS 构建的项目”，你会感到非常惊讶。当然，本书不会用 CSS 绘制蒙娜丽莎肖像。我们只讨论通用规则，剩下的由你来完成，好吗？

#### 颜色

让我们从基础开始：颜色。要改变文本颜色，你可以应用 `color` 规则并设置任何你需要的值。颜色值可以用不同格式指定：

- 颜色名称本身（如 `black`、`red`、`yellow` 等）

- 十六进制颜色代码（如 `#000000`、`#ff0000` 等）

- RGB 规范（如 `rgb(0, 0, 0)`、`rgb(255, 0, 0)`）

同样，你可以更改背景颜色。你可以使用 `background-color` CSS 规则或 `background` 规则。两者的区别在于：`background-color` 规则用于明确指定背景颜色，而 `background` 规则可以包含更多属性，例如背景图片。`background` 规则中可指定的每个部分，也可以在单独属性中指定，如 `background-image`、`background-position` 等。在 w3schools 页面查看更多关于 `background` CSS 规则的信息：[`https://www.w3schools.com/cssref/css3_pr_background.asp`](https://www.w3schools.com/cssref/css3_pr_background.asp)。

你还可以为背景指定渐变效果。例如：

```css
#gradient {
  background: linear-gradient(blue, yellow);
}
```

### 尺寸

我们来谈谈尺寸。你可以使用 CSS 及其 `width` 和 `height` 属性为元素指定尺寸。这些属性的值可以是绝对值或相对值。例如：

```css
div {
  height: 200px;
  width: 20%;
}
```

### 字体

字体是 Web 开发中的一个特殊部分，可以花很多时间讨论，因为排版实际上与整个设计甚至建筑概念密切相关。不同类型的排版用于传递不同类型的信息，并且有些特定的字体与特定的事物相关联。例如，你不会用同一种字体来制作朋克海报和撰写科学论文。段落和字母之间的不同间距传递着不同的信息。不同的行宽用于不同的需求——例如，报纸上的重要文章会使用与在线简历文档不同的行宽。CSS 提供了大量属性来操作字体、字体类型及其特性。与字体相关的属性如下：

- `font-family`：指定字体系列，提供多个字体作为回退。例如：

```css
p {
  font-family: "Times New Roman", Times, serif;
}
```

- `font-size`：指定字体大小。同样，你可以用绝对单位（例如像素）或相对单位（例如 `em`）指定字体大小。`1em` 相当于当前字体大小，通常为 16px。

```css
p {
  font-size: 1.5em;
}
```

- `font-style`：可以是 `italic`、`oblique` 或 `normal`：

```css
p {
  font-style: italic;
}
```

- `font-weight`：指定字体的粗细：

```css
p {
  font-weight: bold;
}
```

除了字体格式之外，CSS 还允许对文本本身应用无数规则。诸如 `letter-spacing`、`vertical-align`、`direction`、`line-height`、`text-indent` 和 `text-transform` 等属性只是可以应用于文本的一部分属性。在 w3schools 页面上查看更详细的信息：[`https://www.w3schools.com/css/css_text.asp`](https://www.w3schools.com/css/css_text.asp)。

### CSS 盒模型

关于 CSS 另一个需要解释的重要概念是它的盒模型，如图 6-11 所示。每个元素就像一个盒子，其大小由内容大小、外边距、内边距和边框共同组成。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig11_HTML.jpg](img/465171_1_En_6_Fig11_HTML.jpg)

**图 6-11** CSS 盒模型

因此，如果你将 `div` 的宽度定义为 200px，并添加了 `margin`、`padding` 或 `border` 属性，则需要将它们相加才能得到元素的最终宽度。我们来讨论这三个属性：

- **外边距**：定义元素外部的空间。此属性由顶部、右侧、底部和左侧的外边距值组成：

`margin: 20px 10px 10px 20px;`

如果只指定一个值，则元素四个方向的外边距相同：

`margin: 10px;`

你也可以分别指定每个边，使用 `margin-top`、`margin-right`、`margin-bottom` 和 `margin-left` 属性。

- **边框**：定义元素周围的边框。可以是点状、虚线、实线、圆角。边框线可以有不同的粗细。你也可以为元素的不同边指定不同的边框，当然还可以定义边框的颜色。

`border: dashed gray 2px;`

- **内边距**：定义元素边框与其内容之间的内部空间。定义内边距的方式与外边距非常相似：

`padding: 20px 10px 10px 20px;`

或者：

`padding: 10px;`

请查看文件 `box-model.html` 以练习内边距、外边距和边框。

### 布局与总结

在本节中，我们涵盖了 CSS 的基础知识，如盒模型以及文本和颜色的样式。CSS 还能做更多事情——例如动画。是的，你可以仅使用 CSS 规则做出非常酷的效果。我们将其留给你单独学习；你会发现互联网上关于 CSS 动画的资源非常多。接下来我们谈谈实现用户界面时一个非常重要的主题：**布局**。

## 布局

CSS 最重要的挑战之一，就是为开发者和设计师提供一种简便的方式，使其能够美观地将内容分布在页面上，并且在不同屏幕尺寸下不会出现问题。显而易见，你肯定不希望内容从上到下顺序排列。你希望拥有一些网格、一些盒子，以及一些有趣的结构。

在当今优秀且时髦的 CSS 出现之前，人们会使用表格来构建内容结构（那是程序员的噩梦！）。之后，人们开始创建绝对定位布局以及基于 CSS 的 `float` 属性的布局；`float: left` 会告诉元素贴紧父元素的左侧，而 `float: right` 则会告诉元素贴紧右侧。结合相对宽度，这就能构建出或多或少具有灵活性的布局。

既然我们谈到了灵活的布局，那就该聊聊 flexbox 了——这是一个流行的 CSS 工具，它允许使用易于理解的属性来组合出灵活的自适应布局。

### Flexbox

Flexbox（弹性盒子）是一种在容器内以行或列的形式，按特定顺序并以合适的方式定位元素的方法。Flexbox 保证了即使元素的大小是动态的，布局在任何设备上都能保持灵活性。要使用 flexbox，只需为容器应用 `display: flexbox` 属性：`.container {display: flex;}`

在 flexbox 容器内部，元素可以按列或按行显示。你可以通过应用 `flex-direction` 属性并设置值为 `column` 或 `row` 来指定。你可以用任何你喜欢的方式对齐项目（使用 `align-items` 属性），并且可以告诉元素在需要时进行换行；这对于自适应布局非常有用。关于 flexbox 还有更多内容，你可以通过这份指南来尝试一下：[`css-tricks.com/snippets/css/a-guide-to-flexbox/`](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)。

不久前，`display` 属性的另一个值——grid——来帮助 flexbox 了。

### Grid

Grid 布局是一个强大的工具，用于在二维空间内布置网页内容。你可以为布局的列和行指定规则。要告诉容器它将成为一个网格，使用与 flexbox 相同的方法，只需将 `display` 属性的 `flex` 值替换为 `grid`：`.container {display: grid;}`

请注意，我们说 `grid` 是来帮助 `flexbox` 的，而不是取代它。这两个工具可以相互补充，以实现强大、灵活的自适应布局。它们的主要区别在于，grid 在二维空间内操作，而 flexbox 则非常适合一维空间，即我们需要列或行表现出所需行为的情况。Grid 更多是在布局层面上操作，而 flexbox 则更多是在内容层面上操作。Flexbox 会倾听内容并随之调整，而 grid 则基本上决定了结构。因此，grid 应该用于定义宏观布局，而 flexbox 则可以在更微观的层面上用于灵活的元素。可以都尝试一下。Grid 的指南可以在这里找到：[`css-tricks.com/snippets/css/complete-guide-grid/`](https://css-tricks.com/snippets/css/complete-guide-grid/)。

现在你已经对使用 CSS 有了很多了解，不仅限于定义颜色、大小和字体，还包括在页面上定位元素。我想是时候巩固你的知识，并通过这个简单的练习来检验自己了。

### 关于 CSS 的练习

你还记得我们学习平台的模型图吗？还记得登录和注册页面吗？运用我们刚刚学到的知识，将 `exercise2.html` 中的 HTML 转换为图 6-12 中所示的样子。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig12_HTML.jpg](img/465171_1_En_6_Fig12_HTML.jpg)

**图 6-12** 应用了样式的登录界面

*   运用你对 `flexbox` 和 `grid` 系统的知识，为主要内容构建两列布局，并按照模型图中的方式显示标签和输入元素。

*   运用你对外边距、内边距和边框的知识，使登录容器、输入元素和按钮看起来与模型图中的一致。

*   运用你关于样式颜色和背景的知识，为所有文本和背景上色，使其与模型图中的完全一致。

你可以在 `exercise2-solution.html` 文件中检验自己的成果。

我希望你喜欢作为一名 UI 工程师，并根据我们的设计师构建的模型图来创建用户界面。现在，让我们看看当前的技术如何帮助我们在这些任务中表现更出色。

### 设计系统

简而言之，设计系统是一组预定义的 HTML 组件，这些组件已经应用了定义所有设计的 CSS 规则，从产品的配色方案开始，到为内容布局定义类。有了定义好的设计系统，你就可以享受组合软件的过程，而无需担心定义样式、定位元素、编写复杂的 CSS 规则以及为过渡效果创建动画。如果你想为自己的产品构建自己的设计系统，向你致敬并祝你好运。如果你像我们一样，没有足够的资源和耐心来做这件事，那么你可以使用现有的设计系统之一。

我来举几个例子。

Bootstrap 是一个很棒的框架，它包含了构建界面所需的一切。请访问 [`getbootstrap.com/`](https://getbootstrap.com/) 查看。它是开源的，并且完全免费。看看 `bootstrsap.html` 文件，我们展示了如何使用 Bootstrap 的网格系统和类来实现我们的登录表单并对组件进行样式化。

另一个流行的框架是 Foundation ([`foundation.zurb.com/`](https://foundation.zurb.com/))。还有一个由 Google 的团队开发的框架叫做 Material Design，可以在 [`material.io/design/`](https://material.io/design/) 找到。

所有这些系统背后的理念非常简单：开发者应该专注于开发产品，而这些工具应该帮助他们以快速且友好的方式实现所需的视觉效果。然而，如果你发现自己与某个工具搏斗了很长时间，却仍然无法让它按照你想要的方式工作，而且你知道自己可以通过编写几行 CSS 代码就能实现这个效果，那么就直接放弃这个工具，编写你自己的 CSS 代码。记住：工具的存在是为了减少你的开发时间，而不是增加它！

### 预处理器和模板引擎

正如你所看到的，编写 HTML 乃至 CSS 代码并非什么高深莫测的技术。不过，它确实需要一些纪律性，因为你很容易搞出一个庞大且难以维护的代码库，但这本身并不困难。然而，开发者是世界上最懒惰的人，所以他们会批判性地评估每一个不得不写的符号，并且很可能会说：“这也太啰嗦了！”或者“这里有大量重复的代码，我们得想点办法！”例如，在编写 HTML 代码时，他们认定开闭标签的符号（`<` 和 `>`）对整体目标没有贡献，于是他们发明了新语言，把这些符号去掉了。或者，举个例子，为什么我们要在网站的每个页面上重复页脚这样的代码？开发者非常喜欢 DRY 和 KISS 原则——这就是为什么他们会不断发明新语言来让自己的生活更轻松。

DRY 原则意味着“不要重复自己”（Don't Repeat Yourself），而 KISS 则意味着“保持简单，傻瓜”（Keep It Simple Stupid!）。

这些语言被称为 HTML 的预处理器或模板引擎，本质上是编程语言，通过提供代码复用机制并减少代码量来缩短开发时间。使用这些语言编写后，你需要应用名为转译器的特殊工具，将代码重新转换为 HTML 和 CSS，以便浏览器能够处理它们。此类工具种类繁多。例如，针对 HTML 就有以下这些：

*   HAML：HTML 抽象标记语言

*   Jade：模板引擎

*   Mustache

*   HandlebarsJS

我们以 HTML 和 Jade 编写的代码为例进行对比。考虑下面这段 HTML 代码：

```html
<div class="container">
  <div id="main" class="row">
    <h2>登录</h2>
    <form>
      <div class="form-group">
        <label for="email">电子邮箱</label>
        <input id="email" class="form-control" type="email" placeholder="youremail@example.com"/>
      </div>
    </form>
  </div>
</div>
```

在 Jade 中，你会这样写：

```jade
.container
#main.row
h2 登录
form
.form-group
label(for='email') 电子邮箱
input#email.form-control(type='email', placeholder='youremail@example.com')
```

在 HAML 中写法非常相似：

```haml
.container
#main.row
%h2 登录
%form
.form-group
%label{:for => "email"} 电子邮箱
%input#email.form-control{:placeholder => "youremail@example.com", :type => "email"}/
```

如你所见，HTML 模板引擎去除了不必要的代码，甚至提供了在模板内部复用模板的方法；例如，你可以创建一个页脚模板，然后在其他模板中直接引用它，这样就无需重复编写代码了。这非常有用。CSS 也有类似的工具。CSS 最流行的两个工具是 Sass ( [`https://sass-lang.com/`](https://sass-lang.com/) ) 和 LESS ( [`http://lesscss.org/`](http://lesscss.org/) )。Sass 是 CSS 的扩展语言，意为“语法上很棒的样式表”（Syntactically Awesome Style Sheets）。Less 是另一个 CSS 预处理器，它受 Sass 启发，用 JavaScript 编写，其标语是：“它就是 CSS，只不过多一点特性。”

Sass 和 Less 都提供的一个非常有用的功能是变量。假设你在页面不同元素中反复使用某个特定颜色。比方说，粉色 `#f28fe9`。你需要在所有想使用这个颜色的地方重复输入这个颜色代码。想象一下，如果出于某种原因，你必须把这个颜色改成稍微浅一点的粉色 `#ffb6c1`。当然，有一个不错的功能叫查找替换，但这仍然很繁琐。在 Sass 或 Less 中，你只需声明一个名为 `pink` 的变量，然后在代码中反复使用它即可：

```scss
// 变量
@pink:        #f28fe9;
@light-pink:  lighten(@pink, 10%);
// 使用
a,
.link {
color: @pink;
}
a:hover {
color: @light-pink;
}
```

现在，如果你需要将粉色改成更深或更浅的颜色，你只需在一个地方修改！这有多棒？除了提供语言支持让你的代码可复用且友好之外，Sass 和 Less 还提供了一些现成的组件库，支持网格系统、不同主题等。如果你对使用 CSS 美化网页这个话题感兴趣，我们强烈建议你去看看并尝试所有这些工具。

### 动态内容

现在我们已经知道如何使用 HTML 和 CSS 实现用户界面，是时候让它们“活”起来了！正如你可能已经猜到的，本节我们将讨论 JavaScript！JavaScript 是一种高级解释型编程语言。“高级编程语言”意味着代码更接近人类而非机器语言，因此易于人类阅读。“解释型”意味着它不需要在执行前被编译（例如，与 Java 不同）。它由浏览器在运行时解释。作为一种解释型而非编译型语言，一方面减少了开发时间，因为你不需要每次修改代码后都进行编译；另一方面，它也更容易出错，因为你可能只在运行时才发现错误。

请注意，尽管 JavaScript 名字中有一半是“Java”，但它与 Java 编程语言没有任何关系！有些人甚至说，“JavaScript 之于 Java，就像汽车之于地毯。”由于 JavaScript 运行在客户端，它可以访问客户端浏览器的属性；再次提醒，请谨慎访问和使用你获取的信息——数据保护法可时刻在“监视”着呢！

#### 开发者工具控制台

尝试使用 JavaScript 最简单的方法是利用开发者工具控制台。大多数浏览器都提供该功能。这里我们将展示 Chrome 开发者工具。图 6-13 展示了如何打开它。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig13_HTML.jpg](img/465171_1_En_6_Fig13_HTML.jpg)

**图 6-13** 在 Chrome 中打开开发者工具控制台

在某些系统中，你可以直接按 `F12`。在 macOS 中，你需要按 `command-option-I`（它总得与众不同，对吧？）。打开开发者工具后，点击 *Console*（控制台）选项卡。现在你可以输入一些 JavaScript 代码，它会立即执行。例如，输入 `2 + 2` 然后按回车。你会看到类似图 6-14 所示的结果。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig14_HTML.jpg](img/465171_1_En_6_Fig14_HTML.jpg)

**图 6-14** 在 Chrome 开发者工具控制台中执行的 JavaScript

现在输入 `new Date()` 并点击回车。`Date()` 是一个内置的 JavaScript 函数，用于处理日期和时间。输入 `alert(new Date())`，你会看到一个显示新日期对象的弹出窗口。`Alert` 是另一个内置的 JavaScript 函数，用来显示这类丑陋的弹窗。请尽量不要使用它。

##### 变量

JavaScript 也有变量。要在 JavaScript 中声明一个变量，使用关键字 `var` 后跟变量名。例如，输入 `var myVar = 10;` 按回车，然后输入 `myVar`。数字 10 会被显示出来。输入 `var a = 10; var b = 20;`。然后输入 `a + b`。在控制台里用变量做些练习吧。

##### 引入 JavaScript

当然，在浏览器的控制台中编写 JavaScript 是一个有趣的过程，但你可能已经在想，“好吧，那我怎么在应用程序中使用它呢？我可不能跑到用户的浏览器控制台里去输入东西。”当然不能！你可以像引入 CSS 一样，在你的页面中引入 JavaScript 代码。例如，你可以使用 `<script>` 标签并在其中编写一些 JavaScript 代码，使其对每个 HTML 文件成为内部脚本：

```
<html>
  <head>
    <title>JavaScript 弹窗</title>
  </head>
  <body>
    <script>
      alert(new Date())
    </script>
  </body>
</html>
```

如果你在浏览器中打开这个页面（`alert.html`），就会弹出一个显示当前日期的窗口。

它也可以作为外部脚本，通过使用带有 `src` 属性的空 `<script>` 标签导入到你的 HTML 页面中：

```
<script src="script.js"></script>
```

让我们看看如何用 JavaScript 在网页上显示日期。JavaScript 允许替换 HTML 元素的内容。你可以使用 `document.getElementById` 函数之一来获取对元素的引用。

例如：

```
document.getElementById('container')
```

现在你可以访问这个元素的不同属性，包括 `innerHTML`，它定义了元素内部的内容。如果你修改这个值，页面上的内容会自动更新。例如，如果我们创建一个 `div`，其 `id` 为 `date`，获取它的引用，然后将 `new Date()` 的值赋给它的 `innerHTML`，最终日期就会显示在该 `div` 中：

*文件 `date.html`*

```
document.getElementById('date').innerHTML = new Date()
```

不过这样看起来有点丑，不是吗？如果我们想要显示像“今天是 5 月 28 日”这样的日期，该怎么做呢？通过 `new Date()` 函数创建的日期对象有很多方法，我们可以用它们来访问不同的日期属性。例如，`getMonth()` 返回当前月份，`getDate()` 返回当前日期，等等。如果你想使用月份的名称，可以使用国际化 API：`new Date().toLocaleString('en-us', {month: 'long'})`。

#### 关于日期对象的练习

运用 `Date()` 函数的知识，在浏览器中显示“Today is May 28”格式的日期。以 `exercise3.html` 文件为基础。

*   运用你关于变量的知识。

*   使用 `getElementById()` 函数及其 `innerHTML` 属性。

*   运用你关于访问 `Date` 对象不同属性的知识。

在 `exercise3-solution.html` 中检查你的答案。

如果我们想显示当前时间而不是当前日期呢？我们可以这样做：

*文件 `time.html`*

```
var date = new Date()
document.getElementById('time').innerHTML = `Now it is ${date.getHours()}:${date.getMinutes()}`
```

注意，与之前练习中使用加号连接字符串不同，我使用了 JavaScript 模板字面量。JavaScript 中的模板字面量使用反引号（`` ` ``）包裹，而不是双引号或单引号。这些字面量可以包含由美元符号和花括号 `${expression}` 标识的 JavaScript 表达式。

如果你在浏览器中打开这个文件，你会看到当前时间。如果你希望在每次点击某个按钮时更新时间，该怎么做呢？JavaScript 的 DOM 对象（通过 `document.getElementById()`...等函数获取的）有一些与事件相关的属性，例如 `onclick`、`onblur`、`onchange`、`ondblclick` 等。然后你可以在这个事件上调用任何操作。例如：

```
button.onclick = function () {
alert('Button clicked!')
}
```

现在让我们为更新时间实现这个功能。我们需要在页面上创建一个按钮元素，获取它的引用，然后告诉它在点击时用新时间填充 `time` 这个 `div` 的 `innerHTML`：

*文件 `time-with-button.html`*

```
Update time!

var button = document.getElementById('update')
button.onclick = function () {
var date = new Date()
document.getElementById('time').innerHTML = `Now it is ${date.getHours()}:${date.getMinutes()}:${date.getSeconds()}`
}
```

在浏览器中打开这个文件，然后点击按钮。

#### 函数

你还记得开发者追求代码复用吗？这就是 JavaScript 拥有函数的原因。我们可以将一些 JavaScript 语句封装到函数中，而不是每次都输入那些语句。

要在 JavaScript 中声明一个函数，使用 `function` 关键字，后跟函数名、圆括号以及函数体的花括号：

```
function myFunction () {
// JavaScript statements
}
myFunction()
```

例如，我们可以将创建时间字符串并将其写入 `time` 这个 `div` 的代码放入一个函数中，然后在 `onclick` 回调中调用该函数：

```
function updateTime () {
var date = new Date()
document.getElementById('time').innerHTML = `Now it is ${date.getHours()}:${date.getMinutes()}:${date.getSeconds()}`
}
var button = document.getElementById('update')
button.onclick = updateTime
```

每次想看到更新时间都要点一下按钮，是不是有点麻烦？如果它能自动定期更新，岂不是很好？实际上，JavaScript 提供了一个名为 `setInterval` 的函数。这个函数接收两个参数：一个回调函数（会被定期调用）和一个时间间隔（指定回调函数的调用频率）。例如，如果我们想每隔一秒向某个 `div` 追加“hello”，可以这样做：

```
setInterval(() => {
textDiv.innerHTML += 'hello'
}, 1000)
```

注意，时间间隔的单位是毫秒——因此 1000 等于 1 秒。我们也可以在 `setInterval` 函数内打印一个计数器并更新它：

*文件 `set-interval.html`*

```
var counter = 1
var textDiv = document.getElementById('text')
setInterval(() => {
textDiv.innerHTML = `Hello for already ${counter} times!`
counter++
}, 1000)
```

符号`counter++`表示将计数器的值增加 1。这是语句`counter = counter + 1`的简写。JavaScript 的可能性是无限的，我们甚至可以再花`${counter}`页的篇幅来讨论它。如果你对这个话题充满热情，可以参加一些在线课程、去编程训练营、参加技术交流会，并开始动手构建东西。没有什么比亲身实践更高效的学习方式了。

#### setInterval 练习

同时使用我们之前实现的`setInterval`函数和`updateTime`函数，让页面上的时间自动更新。在`exercise4-solution.html`中检查你的答案。

你可能已经意识到了，开发者是一群懒惰又富有创造力的人，他们从不满足于事物的现状。他们总是试图改进，以便少写代码，从而更高效、生产力更高。这就是为什么他们会提出数百种不同的框架来让生活更轻松、工作更少。让我们来谈谈框架。

#### 框架

当然，你可以只用纯 JavaScript 编写整个软件，但这些年来开发者们并没有闲着，他们开发了一大堆框架来帮助你构建、创建和维护各种规模的 JavaScript 应用程序——从小型到大型，从著名的 jQuery、Backbone、Ampersand、React、Angular、Meteor、Ember、Vuejs 等等。这个列表是无穷无尽的。有些框架带有预构建的主题、Sass 和 Less 支持、可复用组件、工具函数、插件、附加组件等。

如何选择使用哪个？我的建议是：不要为了使用框架而使用框架。如果你有一个可以用纯 HTML+CSS+JS 栈自己创建和维护的简单网页，那就去做吧！毕竟，所有用框架构建的代码最终都会被转译成这三者。当然，如果你有一个大规模架构、需要处理大量数据、不同的转换、条件和巨大的复杂性，那么完全可以考虑使用框架。请记住，框架需要一定的学习曲线。查看对比表格，决定你需要什么以及如何使用。

有时，当你在一个团队中工作并开始一个新项目时，可能会有关于使用什么框架的讨论。奥莉加（Olga）通常在这些情况下会做的是，在团队成员中分配不同的框架，设定一个截止日期（比如周末），并安排每人做一个 20 分钟的演示。每个人必须使用选定的框架准备一个概念验证（POC），并向团队展示。然后团队决定哪个框架最符合项目的需求。

奥莉加个人喜欢 Vue.js，因为它可以用于非常基本的需求，无需安装大量工具，同时也可以扩展到具有复杂架构的大型项目。如果你有兴趣在学习 Vue.js 的同时用它构建有趣的项目，可以看看奥莉加写的这些书：

### 学习资源

- *Learning Vue.js 2* [`https://www.packtpub.com/web-development/learning-vuejs-2`](https://www.packtpub.com/web-development/learning-vuejs-2)

- *Vue.js and Bootstrap 4 Web Development* [`https://www.packtpub.com/web-development/vuejs-2-and-bootstrap-4-web-development`](https://www.packtpub.com/web-development/vuejs-2-and-bootstrap-4-web-development)

### jQuery 介绍

不久之前，许多 Web 开发者使用 jQuery（[`https://jquery.com/`](https://jquery.com/)）来修改 DOM 结构与服务器通信（以及该框架提供的成千上万的其他功能）。实际上，jQuery 易于理解和使用。它的魅力在于它如何优雅地简化所有与 DOM 相关的操作。例如，以下代码：

```javascript
document.getElementById('container').innerHTML = 'hello'
```

如果你使用 jQuery，可以简单地替换为：

```javascript
$('#container').html('hello')
```

jQuery 提供了大量方便的函数来处理你的 Web 元素。`.hide()`、`.show()`、`.toggle()`、`.fadeOut()`、`.animate()`——这些只是你可以使用 jQuery 对元素执行的操作中的一小部分。

jQuery 还提供了与服务器通信的简便方法。你还记得上一章我们讨论过的 REST 方法（GET、POST、PUT、DELETE、PATCH）吗？这些方法用于操作和从服务器获取数据。jQuery 提供了一种简单的方式来在给定端点上调用这些方法，并获取数据或将数据传递给服务器。jQuery 的方法称为`ajax()`，它接收一个 URL 作为参数，并在需要时接收要传递给服务器的数据。

Ajax 代表异步 JavaScript 和 XML。这实际上是 Web 开发中最具误导性的缩写之一。首先，使用 Ajax，你可以运行同步和异步调用。其次，现在没有人再使用 XML 在网络中传输数据了。要使用`ajax()`方法，你只需调用`$.ajax(URL, [data])`。查看官方 jQuery 页面上的完整文档：[`http://api.jquery.com/jquery.ajax/`](http://api.jquery.com/jquery.ajax/)。

除了 Ajax 方法，jQuery 还提供了诸如`.get()`和`.post()`之类的快捷方式。这样你就不需要传递配置对象作为参数来指定在特定情况下要使用的 HTTP 方法。

#### 使用 jQuery 登录应用

让我们使用 jQuery 在我们的应用程序上登录。我们知道登录的端点是`oauth/token`，我们必须使用 POST 方法，并且必须向其传递用户名和密码。

首先，让我们运行服务器应用程序。进入`server-integration`文件夹，确保已安装 Java 8，然后运行：

```bash
mvn clean install -DskipTests
cd liquibase
mvn liquibase:update
cd ..
mvn tomcat7:run
```

现在，如果你在`http://localhost:8080/oauth/token`上打开页面，它会抛出一个错误。当然，这应该作为 POST 方法调用，并将用户名和密码传递给服务器。你还记得你必须美化的登录页面吗？在此示例中，我们将其放在`rest-api/src/main/webapp`文件夹中，以便它在我们的服务器上运行。要检查它是否实际运行，请打开`localhost:8080/login.html`。

如果你在表单中填写一些数据并点击登录按钮，什么也不会发生。我们希望发生的是，通过点击按钮，jQuery 的`post`方法在`oauth/token`端点上被调用，并传递用户名和密码。我们还必须向其传递`grant_type`属性以指示它是`password`。因此，我们的调用将如下所示：

```javascript
$.post('http://localhost:8080/oauth/token', {
grant_type: 'password',
username: ,
password: 
})
```

我们如何获取电子邮件和密码的值？你还记得使用 jQuery 操作 DOM 并从中检索内容是多么容易吗？为了从某个输入中检索值，你可以使用`.val()`方法。例如，要从电子邮件输入中检索值，你应该调用`$('#email').val()`。

关于 jQuery 的 Ajax 方法，另一个需要理解的重要点是它们是 promises。Promises 是 JavaScript 中非常特殊的异步函数，它们会在将来返回值。我们不会等待它们完成执行；相反，我们在它们身上调用`.then()`方法，并提供回调，一旦 promise 方法完成执行，或者用科学术语来说，一旦它`resolve`，这个回调就会被执行。当然，promises 也可能失败，失败的回调会在 promise 的`.catch()`方法中执行。

因此，我们的 post 应该附加`.then`和`.catch`方法，以便我们可以在登录成功或失败时执行一些代码。如下所示：

```javascript
$.post('http://localhost:8080/oauth/token', {

})
.then(result => {
// 执行某些操作
})
.catch( error => {
// 执行某些操作
})
```

如果登录成功，我们应该做什么？我们可以将用户重定向到课程页面。你可以简单地通过将`window.location`属性分配给你需要的值来实现：

```javascript
window.location = 'http://localhost:8080/courses.html'
```

### 集成登录页面与后端

以`server-integration`文件夹中的代码为基础。按照`README.md`文件中的描述运行服务器。使用`createuser.sh`脚本创建一个新用户。在此练习中，你必须能够使用`test@example.com/w1secret$`凭据登录。

你只需要修改`rest-api/src/main/webapp`文件夹中的内容。在那里你可以看到三个 HTML 文件，以及`css`和`js`文件夹。我们将所需的 CSS 提取到了`css`文件夹中的`style.css`文件中，并将 jQuery 代码添加到`js`文件夹中，然后将其导入到`login.html`文件中。

- 在登录函数中使用`$.post`方法，URL 为`'oauth/token'`。

- 如果登录成功，将用户重定向到`courses.html`页面。

你需要修改`login.html`文件中`<script>`标签内的代码，以完成登录功能的实现。在`server-integration-solution`文件夹中检查你的结果。

在这个例子中，不知何故我们知道了登录的端点是“`oauth/token`”（哈！“不知何故”意味着我读了前一章，Rui 在那里实现了这些端点）。另一方面，前端和后端人员一起写书的情况并不常见，因此无法提前知道每个人下一步要做什么。所以，前端人员需要了解如何使用后端提供的 API。为此，我们应该谈谈约定。是的，当我们（开发者）一起工作时，有时我们必须签署某种协议，以使我们的工作顺利开展。

### 前后端间的契约

我们之前已经提到，JavaScript 负责从后端获取数据并在前端展示；它也负责在客户端收集数据并传递给后端。当然，所有这些数据都应遵循某种格式；我们不能随意将任何内容传递给后端，因为后端不知道如何解析。同样，在不了解数据格式的情况下，我们也无法从后端获取数据并展示在前端。这就是为什么开发者之间需要进行大量沟通来建立某种契约。你永远不会发现前后端部门完全独立工作。在流程的每个阶段，不同角色的成员之间都有大量的沟通：产品负责人与业务人员频繁交流，然后与开发者和设计师沟通；设计师持续参与和开发者的头脑风暴；后端开发者应尽早参与讨论，以了解数据的内容、存储、检索和展示的时机与方式。前端开发者与设计师沟通数据展示方式，并与后端开发者确认提供的数据及其格式。

建立这种协议有多种方式。我们通常的做法是设计一个包含 API 描述的 `JSON` 文件——这样前端无需等待后端实现完成，我们可以模拟一些服务器响应，使用假数据工作，直到服务端准备就绪。这种情况非常常见。

因此，由于我们（Rui 和 Olga）正在开发在线课程平台的后端和前端，我们必须建立一种契约。Rui 为 Olga 创建了一个描述 API 的 `JSON` 文件。请注意，这仍然是一个非常基础的 API —— 尽管不完整，但它很好地展示了我们所说的契约概念。

`JSON`（JavaScript 对象表示法）是 Web 开发中常用的格式。这种格式易于人类阅读，便于浏览器解析，可被 JavaScript 轻松遍历，并且任何后端语言都能轻松生成。

因此，这个 `JSON` 中与课程列表相关的部分如下所示（我们需要路径本身的信息以及课程对象的定义）：

```
"paths" : {
"/api/v1/public/courses" : {
"get" : {
"summary" : "列出可用课程。",
"operationId" : "list",
"responses" : {
"200" : {
"description" : "分页的可用课程列表。",
"schema" : {
"$ref" : "#/definitions/PageCourseV1Dto"
}
}
}
}
}
},
"definitions" : {
"CourseV1Dto" : {
"type" : "object",
"properties" : {
"id" : {
"type" : "integer",
"format" : "int64"
},
"name" : {
"type" : "string"
},
"description" : {
"type" : "string"
},
"durationHours" : {
"type" : "integer",
"format" : "int32"
},
"active" : {
"type" : "boolean"
}
}
}
}
```

这只是 `JSON` 对象可能呈现的一个小示例。当然，它远未达到完整，但关键在于文件的存在性和及时更新，这样每个人都能对 API 的形态达成共识。

在某些时候，这份“契约”会变得非常庞大，难以人工跟踪。市面上有许多工具不仅能让你的 API 文件具备良好的可视化效果，甚至能进行测试。其中一个工具叫做 Swagger（ [`https://swagger.io/`](https://swagger.io/) ）。它有一个在线编辑器，你可以在其中粘贴 `JSON` 或 `YAML`（yaml 是另一种广泛使用的格式——尤其用于描述 API），从而获得 API 的良好可视化效果。只需打开 Swagger 编辑器（ [`https://editor.swagger.io/`](https://editor.swagger.io/) ），并粘贴位于 `rest-api/target` 目录下的 `swagger.json` 文件。你将看到如图 6-15 所示的内容。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig15_HTML.jpg](img/465171_1_En_6_Fig15_HTML.jpg)

**图 6-15** Swagger 对 API 的可视化展示

如果你点击这些方法，你将看到底层对象的描述以及错误和成功代码的描述（图 6-16）。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig16_HTML.jpg](img/465171_1_En_6_Fig16_HTML.jpg)

**图 6-16** 底层用户对象的详细描述

现在你了解了前端如何与后端通信、API 如何工作、如何实现设计以及如何使其运作，你已经准备好选择自己喜爱的框架，并开始为我们的应用实现前端。

### 为我们的平台创建前端应用

我们已经为平台的登录页面实现了 HTML 页面，并使用 CSS 进行了样式设计。我们甚至还使用 `jQuery` 建立了与服务器的通信。现在让我们体验一下使用框架进行开发的感觉，并使用 `Vue.js` 和 Material 设计系统来开发我们的前端。

首先，确保你的系统上安装了 `npm`（ [`https://docs.npmjs.com/cli/install`](https://docs.npmjs.com/cli/install) ）。为了版本兼容性，我使用的是 8.11.1 版本。个人建议安装 `nvm`（node 版本管理器），它允许你安装不同版本并根据需要切换。现在让我们安装 Vue 命令行界面：

```
npm install vue-cli -g a
```

现在我们要创建一个 Vue 项目。有多种方法可以做到这一点；我们想使用包含 material design 的模板。它叫做 `vuetifyjs`（ [`https://vuetifyjs.com/`](https://vuetifyjs.com/) ），要使用此模板引导一个新项目，请使用 `vuetifyjs/nuxt` 模板。正如我们之前指出的，Vuetify 是一个 material design 框架，而 `nuxt`（ [`https://nuxtjs.org/`](https://nuxtjs.org/) ）是一个专为 Vue 设计的工具，它让本就易用的 Vue 框架变得更加简单。它基本上抽象了所有的客户端-服务器通信和路由，让我们可以专注于 UI 部分。

那么，让我们创建一个项目并将其命名为 `frontend`：

```
vue init vuetifyjs/nuxt frontend
```

现在切换到 `frontend` 文件夹内，运行 `yarn install` 和 `yarn run dev`：

```
yarn install
yarn run dev
```

如果你没有安装 `yarn`，请全局安装它：`npm install yarn -g`。如果你在浏览器中打开 `localhost:3000`，你将看到默认的 vuetify 首页。底层 `nuxt.js` 的优美之处在于它为你提供了开箱即用的路由和页面间过渡实现。`pages` 文件夹内的所有内容都会成为一个路由。继续在 `pages` 文件夹内创建页面 `login.vue`、`register.vue`、`dashboard.vue` 和 `courses.vue`。我们将使用单文件组件。Vue 中的单文件组件是指将模板、样式和脚本都放在同一个文件中的组件。理想情况下，这些是可复用的小组件。

在每个创建的页面中创建 `template` 部分，并直接写下章节名称。例如，

```
// pages/login.vue

登录

// pages/register.vue

注册

```

更改默认的 `layout`，使其导航栏包含指向这些页面的链接：

```vue
// layouts/default.vue

登录

注册

课程

```

点击这些按钮，看看页面间的过渡是多么优雅（图 6-17）。

![../images/465171_1_En_6_Chapter/465171_1_En_6_Fig17_HTML.jpg](img/465171_1_En_6_Fig17_HTML.jpg)

**图 6-17** 页面间的过渡效果

注意，我们并没有为此做任何额外操作！我们已经实现了登录和注册页面。还有一个课程的页面基础代码。请查看 `frontend` 文件夹中的代码。你需要运行 `yarn install` 和 `yarn run dev` 来以开发者模式运行前端代码。请注意，你必须启动服务器才能使其正常工作。

一些说明：

- 我们使用了 `@nuxtjs/proxy` 插件将请求重定向到位于 `localhost:8080` 的服务器。你可以在 `nuxt.config.js` 文件中找到它。

- 我们使用 `vue-resource` 插件与服务器通信。你可以在 `api/index.js` 文件中找到相应的代码。

- 我们使用 Vuex 进行集中式状态管理。你可以在 `store` 文件夹中找到对应的状态、动作、变更和获取器。

- 请注意，我们使用课程端点获取课程列表并将其显示在课程页面上。然而，显示本身并未完全实现——我们仅打印出课程名称。请运用你目前所学知识，将它们渲染得更好！

随意摆弄这段代码，修改它，添加组件，使用它们，复用它们，滥用它们。这是一个有趣且疯狂的过程！

### IDE

当然，你可以使用简单的记事本甚至 `vim` 编辑器来编写代码，但你肯定已经问过自己，什么是 Web 开发最合适的编码环境。再次强调，可供选择的方案很多。Olga 使用的是 `Webstorm`——这是 IntelliJ 家族的 IDE，与 Rui 用于后端开发的 IDE 相同。但还有很多其他选择：`Sublime`、`Atom`、`Vim`（是的，`Vim`）、`Brackets`……由微软开发的 `Visual Studio Code` IDE 最近获得了大量人气。是的，那些人终于开始为开源社区做点事了，并且取得了不错的成果。我建议你在选出最喜欢的编辑器之前，先尝试其中几款。

## 总结

在本章中，我们戴上了前端开发者的帽子，实现了之前设计的界面，并将其连接到上一章实现的后端。我们实际上已经完成了对 MVP 实现的初步了解。是时候进行测试了！让我们进入下一章，在那里我们将戴上质量保证工程师的帽子，实施一些测试，这些测试不仅会评估系统的某些功能，还会确保其端到端的质量。如果说，在此之前我们享受的是构建软件的过程，那么在下一章中，我们将要做一些完全相反的事情——享受破坏它的过程。当你测试软件时，你必须忘记构建它有多困难。现在你自己破坏某些东西并修复它，总好过你的用户发现错误并感到失望。

现在，让我们进入下一章，去破坏东西吧！