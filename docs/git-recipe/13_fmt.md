# 十三、更多秘籍

在这最后一章，我将讨论一些尚未涉及的细节，这些细节迟早会成为你不可或缺的。您将了解到:

*   如何使用命令`$ git diff`比较不同版本的文件？
*   如何克服关于行尾的问题？
*   配置忽略文件的三种不同方法
*   使用标签
*   命令`$ git archive`生成包含项目的压缩包

## 13-1. 使用`$ git diff`命令

### 问题

您想学习如何使用`$ git diff`命令来分析同一文件的两个版本之间的差异。

### 解决办法

创建新的存储库:

```
$ cd git-recipes
$ mkdir 13-01
$ cd 13-01
$ git init
```

然后创建名为`numbers.txt`的文件，其内容如清单 13-1 所示。

***清单 13-1。*** 第一版文件编号. txt

```
one
two
three
four
five
six
seven
eight
nine
ten
```

使用以下命令提交文件:

```
$ git add -A
$ git commit -m "Numbers: en"
```

现在，存储库是干净的，三个快照——第一个存储在`HEAD`中，第二个存储在暂存区中，第三个存储在工作目录中——都包含相同版本的`numbers.txt`文件。

接下来，更改文件的内容。将四个单词`four`、`five`、`six`和`seven`替换为包含单词`foo`和`bar`的两行。您应该获得的文件如清单 13-2 中的所示。

***清单 13-2。*** 第二版文件编号. txt

```
one
two
three
foo
bar
eight
nine
ten
```

命令`$ git status -sb`现在将文件打印为:

```
_M numbers.txt
```

文件已修改，但尚未暂存。

命令`$ git diff`现在将产生如清单 13-3 所示的输出。当不带任何参数执行时，命令`$ git diff`比较工作目录和暂存区。

***清单 13-3。***`$ git diff`命令的输出

```
index f5ef170..a769e64 100644
--- a/numbers.txt
+++ b/numbers.txt
@@ -1,10 +1,8 @@
 one
 two
 three
-four
-five
-six
-seven
+foo
+bar
 eight
 nine
 ten
```

将文件`numbers.txt`暂存为:

```
$ git add -A
```

该命令之后，文件处于`M_`状态。命令`$ git status -sb`将会显示:

```
M_ number.txt
```

现在，命令`$ git diff`打印空的结果。这意味着临时区域中的文件与工作目录中的文件相同。如果您想比较暂存区中的文件和存储在`HEAD`中的文件，您可以使用附加参数`--staged`:

```
$ git diff --staged
```

上述命令比较存储在`HEAD`中的文件和暂存区中的文件。结果将与清单 13-3 中的完全相同。

![image](img/sq.jpg) **提示**命令`$ git diff`将工作目录与暂存区进行比较。命令`$ git diff --staged`将暂存区与 HEAD 指向的版本中存储的版本进行比较。

现在，使用以下命令提交阶段性更改:

```
$ git commit -m "Numbers: foo bar"
```

命令`$ git status -sb`证明您的存储库是干净的。所有三个快照，HEAD、staging area 和工作目录，包含完全相同版本的文件`numbers.txt`。因此，这两个命令:

```
$ git diff
$ git diff --staged
```

打印空结果。

使用以下命令，通过比较下一个到最后一个版本`HEAD∼`和最后一个版本`HEAD`来完成配方:

```
$ git diff --unified=1 HEAD∼ HEAD
```

上述命令的输出如清单 13-4 所示。

***清单 13-4。***`$ git diff --unified=1 HEAD∼ HEAD`命令的输出

```
diff --git a/numbers.txt b/numbers.txt
index f5ef170..a769e64 100644
--- a/numbers.txt
+++ b/numbers.txt
@@ -3,6 +3,4 @@ two
 three
-four
-five
-six
-seven
+foo
+bar
 Eight
```

附加参数`--unified=1`更改了更改内容前后的行数。

### 它是如何工作的

命令`$ git diff`使用 GNU diffutils 工具定义的格式，可从以下网址获得:

```
http://www.gnu.org/software/diffutils/
```

`$ git diff`命令产生符合以下格式的输出:

```
--- a/some-file-name
+++ b/some-file-name
@@ -a,b +c,d @@
xxx
+yyy
-zzz
qqq
```

上面的描述明确地定义了文件的两个版本:应用更改之前的版本和应用更改之后的版本。使用上面的输出，我们可以构建两种状态的文件:更改前和更改后。

前两行告诉您输出描述了名为`some-file-name`的文件的变化。通过删除以+开头的行并写入以-开头的行(不带前导破折号),可以检索到更改前的版本。上面的输出描述了包含更改之前的文件:

```
xxx
zzz
qqq
```

更改后的版本可以通过删除以破折号开头的行并写入以+开头且不带前导加号的行来检索。更改后的文件如下所示:

```
xxx
yyy
qqq
```

专线:

```
@@ -a,b +c,d @@
```

定义了两个线条范围:`a,b`和`c,d`。第一个范围`a,b`描述了文件的第一个版本。第二个范围，`c,d`描述了文件的第二个版本。

范围`a,b`表示该版本在更改前:

```
xxx
zzz
qqq
```

从第`a`行开始，包含第`b`行。

第二个范围`c,d`表示修改后的这个版本:

```
xxx
yyy
qqq
```

从第`c`行开始，延续到第`d`行。

`$ git diff`命令允许您更改输出中使用的行数。命令:

```
$ git diff --unified=4
```

以这样一种方式改变`$ git diff`的行为，即每一个改变都被四条未修改的线包围，如:

```
--- a/some-file-name
+++ b/some-file-name
@@ -a,b +c,d @@
xxx
xxx
xxx
xxx
+yyy
-zzz
qqq
qqq
qqq
qqq
```

清单 13-4 中的显示的输出是用`--unified=1`生成的，因此描述被单线包围(它们包含单词`three`和`eight`):

```
@@ -3,6 +3,4 @@ two
 three        <- the first surrounding line
-four
-five
-six
-seven
+foo
+bar
 eight        <- the last surrounding line
```

感谢`3,6`，我们知道文件的第一个版本从第`3`行开始，由`6`行组成:

```
three
four
five
six
seven
eight
```

`3,4`告诉我们文件的第二个版本从第`3`行开始，由`4`行组成:

```
three
foo
bar
eight
```

为了产生如清单 13-4 所示的输出，我们传递了两个标识符`HEAD∼`和`HEAD`来比较不同的修订。同样，您可以比较不同的分支:

```
$ git diff master dev
```

以及存储在不同分支中的文件:

```
$ git diff master dev -- some-file
```

默认情况下，`$ git diff`比较行。您还可以更改其行为来搜索已更改的单词。这可以通过以下方式实现:

```
$ git diff --word-diff
```

如果你想找到给定文件`some-file`被修改的版本，你可以使用两个:

```
$ git diff --name-only master dev -- some-file
```

和

```
$ git log --name-only master dev -- some-file
```

![image](img/sq.jpg) **提示**命令`$ git diff`有一个非常有用的参数`--check`，可以用来验证提交没有引入只影响白色字符的更改。命令`$ git diff --check` 报告处理白色字符的问题。

## 13-2. 提交文件而不进行行尾转换

### 问题

您想要启动一个新的存储库，其中包含具有不同行尾类型的文本文件。有些使用类似 Linux 的由单个`LF`字符组成的行尾，有些使用类似 Windows 的由两个字符`CRLF`组成的行尾。您的存储库甚至包含使用两种类型的文件:混合在一个文件中的`LF`和`CRLF`。您希望提交所有文件，而不对行尾字符进行任何转换。

![image](img/sq.jpg) **提示**首先，您可能会认为同时使用了`LF`和`CRLF`的文件已损坏。但无论如何你都可能需要它们。当我在一个库上工作来处理由外部工具产生的文本文件时，我发现它们作为测试的静态附件非常有用。原来，我使用的应用生成了损坏的文件，不仅包含`LF`和`CRLF`，还包含`CR`作为行尾。三个都混在一个文件里！

## 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ mkdir 13-02
$ cd 13-02
$ git init
```

创建存储在不同目录中的三个文件:

```
$ mkdir linux
$ mkdir mixed
$ mkdir windows

$ printf "linux \n a \n b \n c \n d" > linux/abcd.txt
$ printf "mixed \n a \r\n b \n c \r\n d" > mixed/abcd.txt
$ printf "windows \r\n a \r\n b \r\n c \r\n d" > windows/abcd.txt
```

第一个名为`linux/abcd.txt`的使用了`LF`行尾(它们通常在字符串中被编码为`\n`)。名为`mixed/abcd.txt`的第二个文件包含了`LF`和`CRLF`行尾。最后一个名为`windows/abcd.txt`的文件使用了`CRLF`行尾。这些在嵌入字符串时，写成`\r\n`。您可以使用以下命令验证行尾:

```
$ hexdump -c linux/abcd.txt
$ hexdump -c mixed/abcd.txt
$ hexdump -c windows/abcd.txt
```

要提交文件而不转换新行，请关闭`core.autocrlf`设置:

```
$ git config --local core.autocrlf false
```

提交文件:

```
$ git add -A
$ git commit -m "Three files: linux, windows and mixed line endings"
```

现在，存储在数据库`.git/objects`中的最近提交包含以下行尾:

*   `linux/abcd.txt`用途`LF`

*   `mixed/abcd.txt`同时使用`LF`和`CRLF`

*   `windows/abcd.txt`用途`CRLF`

工作目录和临时区域中的文件完全相同。

## 它是如何工作的

Git 配置包含一个选项`core.autocrlf`。该选项控制 git 处理行尾转换的方式。它可以取三个不同的值:`true`、`input`和`false`。因为行尾的转换可以在签出或提交文件时执行，所以我们必须分析这两种情况下每个值的含义。

第一个值`true`，影响签出和签入。在结帐过程中，git 将`LF`字符转换成`CRLF`。提交时，执行反向转换:`CRLF`行尾转换为`LF`。

第二个值`input`，在检入操作期间开启从`CRLF`到`LF`的转换。使用此设置执行签出时，没有转换。

最后一个值`false`，关闭所有转换。存储在对象数据库中的文件与工作目录中的文件具有相同的行尾。

`core.autocrlf`的三个值的含义在表 13-1 中进行了总结。

表 13-1 。`core.autocrlf`选项的所有值及其对签出和提交的影响

| 价值 | 检验 | 犯罪 |
| --- | --- | --- |
| `true` | `LF => CRLF` | `CRLF => LF` |
| `input` | 没有人 | `CRLF => LF` |
| `false` | 没有人 | 没有人 |

正如你在配方 8-4 和表 8-1 中所记得的，你的存储库由三个快照组成。我们可以将它们表示为`HEAD`、暂存区和工作目录。在资源库 13-02 中，这三个区域包含表 13-2 中显示的行尾。

表 13-2 。存储库 13-02 中三个快照的行尾

![image](img/Table13-2.jpg)

所有三个快照都使用完全相同的行尾。

## 13-3.在不进行行尾转换的情况下签出文件

### 问题

您的 git 配置包含设置为`true`的`core.autocrlf`选项。因此，当您克隆一个存储库时，工作目录中的行尾会被转换成`CRLF`。

您刚刚克隆了存储库，并将`core.autocrlf`设置为`true`。您的意图是使工作目录中的文件与数据库中的文件完全相同。因为`core.autocrlf`被设置为`true`，你已经创建了一个你认为损坏的克隆体。你想改正你的错误。

你的任务是再次签出所有文件。这一次你要避免任何行尾的转换。您希望工作目录中的行尾与数据库中 HEAD revision 中存储的行尾相匹配。

### 解决办法

为了理解解决方案，您首先需要创建一个包含损坏文件的存储库。

通过以下方式将`core.autocrlf`设置为`true`:

```
$ git config --global core.autocrlf true
```

然后从以前的配方中克隆存储库:

```
$ cd git-recipes
$ git clone 13-02 13-03
```

将`core.autocrlf`设置为`true`导致了`linux/abcd.txt`文件的转换。它现在包含了`CRLF`行尾。带有混合行尾的文件，即`mixed/abcd.txt`，未被转换。在`core.autocrlf`设置为`true`的克隆后，您得到的行尾在表 13-3 中总结。

表 13-3 。`core.autocrlf`设置为 true 的`$ git clone`命令之后，存储库 13-03 中三个快照的行尾

![image](img/Table13-3.jpg)

现在，工作目录包含存储在 HEAD revision 中的不同行尾。因此，您可能认为您的存储库很脏；然而，事实并非如此。如果您使用`$ git status`命令，您将看到存储库是干净的。这是因为 git 会为您处理行尾的转换。这可能导致另一个问题:如何提交带有`CRLF`行尾的文件？我们将在秘籍 13-4 中讨论这个问题。

现在，您认为您的工作目录已经损坏。您的意图是让工作目录中的文件具有与 HEAD 中相同的行尾。要再次执行签出操作，这次不对行尾进行任何转换，请按照以下步骤操作:

1.  删除所有被跟踪的文件:`$ git ls-files | xargs rm`

2.  移除暂存区:`$ rm .git/index`

3.  关闭新行转换:`$ git config --local core.autocrlf false`

4.  重新创建工作目录和暂存区:`$ git reset --hard`

现在暂存区和工作目录包含的文件与它们在`HEAD`版本中存储的完全一样。存储库中使用的行尾与表 13-2 中的相同。

### 它是如何工作的

如果您将选项`core.autocrlf`设置为`true`，然后克隆存储库，使用`LF`行尾的文件将被转换为使用`CRLF`行尾。因此，紧接着:

```
$ git clone 13-02 13-03
```

文件`linux/abcd.txt`现在包含了`CRLF`行尾。包含`LF`和`CRLF`的文件，如`mixed/abcd.txt`，不会被转换。

要执行在工作目录和临时区域中重新创建所有文件的签出，您必须:

*   删除所有跟踪的文件

*   移除临时区域

*   使用带有`--hard`选项的`$ git reset`命令

所有被跟踪文件的列表由`$ git ls-files`命令返回。如果用`xargs`将结果列表传递给`$ rm`命令:

```
$ git ls-files | xargs rm
```

所有被跟踪的文件都将从您的工作目录中删除。

暂存区存储在`.git/index`文件中。您可以用`$ rm .git/index`命令删除这个文件。

执行上述命令后，暂存区和工作目录不再包含存储在`HEAD`中的文件。正如您已经知道的，您可以用`$ git reset --hard`命令重新创建工作目录和暂存区。该命令使用存储在`HEAD`中的快照重新创建工作目录和暂存区。如果在`core.autocrlf`设置为`false`的情况下执行操作，暂存区和工作目录将使用原始行尾(存储在`HEAD`快照中的行尾)填充文件。

当你完成配方 13-3 时，储存库将包含表 13-2 中显示的行尾。

## 13-4.在签出和提交更改期间，将行尾转换为工作目录中的 CRLF

### 问题

您在包含使用不同行尾的文本文件的存储库中工作。你想:

*   将工作目录中的所有文件转换为使用`CRLF`行尾

*   将带有`CRLF`行尾的文件提交到存储库中

这个版本应该在内部（即在 git 数据库中）使用`CRLF`编码。如果有人在没有任何新行转换的情况下克隆了这个存储库（例如，将`autocrlf`设置为`false`），他们应该使用`CRLF`获得包含所有文本文件的工作目录。

## 解决办法

从配方 13-1 克隆存储库：

```
$ cd git-recipes
$ git clone 13-02 13-04
$ cd 13-04
```

现在将工作目录中的行尾转换为`CRLF`：

1.  用`$ git config --local core.autocrlf true`将`core.autocrlf`选项设置为`true`。
2.  用`$ git ls-files | xargs rm`删除所有被跟踪的文件。
3.  用`$ git reset --hard`恢复所有被跟踪的文件。

存储在工作目录中的文件`linux/abcd.txt`现在使用`CRLF`行尾。您希望将该文件提交到存储库中，以使存储在数据库中的对象使用`CRLF`行尾。但是命令`$ git status -sb`打印出工作目录干净的信息。因此你不能用简单的`$ git add`和`$ git commit`命令提交这个文件。

要提交以`CRLF`行结尾的`linux/abcd.txt`文件，您必须更新暂存区。遵循以下程序：

4.  用`$ git config --local core.autocrlf false`将`core.autocrlf`选项设置为`false`。
5.  用`$ rm .git/index`移除暂存区。
6.  用`$ git reset`重新创建`.git/index`文件。

用`$ git status -sb`检查所有文件的状态。如您所见，文件`linux/abcd.txt`被列为已修改。命令：

```
$ git diff
```

产出：

```
-linux
- a
- b
- c
+linux ^M
+ a ^M
+ b ^M
+ c ^M
```

在上面的输出中，字符`^M`代表`CR`。我们可以说文件`linux/abcd.txt`被改变了，每一行都包含了一个新的`CR`字符。

因为`$ git status -sb`打印了存储库是脏的信息，所以您可以创建一个新的提交。使用以下命令提交所有已更改的文件，完成配方：

```
$ git add -A
$ git commit -m " Standardization: committing line endings changed to CRLF"
```

现在，储存在 13-04 储存库数据库中的最新版本包含了表 13-4 中的行尾。

表 13-4。存储库 13-04 的最终状态中的三个快照中的行结束

![image](img/Table13-4.jpg)

### 它是如何工作的

如果您：

*   用`$ git config --local core.autocrlf true`打开行尾转换。
*   移除跟踪的文件。
*   签出跟踪的文件。

以前使用`LF`的文件，如`linux/abcd.txt`，将使用`CRLF`。文件的内容改变了——原来是`LF`，现在是`CRLF`，但是`$ git status`报告工作目录是干净的。这就导致了以下问题：如何提交行尾改变的文件？

为此，您必须使用工作目录中使用的行尾重新创建临时区域：

*   关闭行尾转换`$ git config --local core.autocrlf false`。
*   用`$ rm .git/index`移除暂存区。
*   用`$ git reset`重新创建`.git/index`文件。

现在`$ git status`打印工作目录脏的信息。您可以将带有`CRLF`行尾的`linux/abcd.txt`文件提交到数据库中。

## 13-5. 将行尾转换为 LF 并提交更改

### 问题

您在一个包含不同新行编码的存储库中工作。你想：

*   以使用`LF`行尾的方式转换工作目录中的文件。
*   将行尾转换为`LF`的文件作为新版本提交。

存储在 git 数据库中的对象应该包含`LF`行尾。

### 解决办法

从配方 13-1 克隆存储库：

```
$ cd git-recipes
$ git clone 13-02 13-05
$ cd 13-05
```

并遵循以下程序：

1.  用一个规则`* text=auto`创建文件`.gitattributes`文件。你可以用`$ echo "* text=auto" >>.gitattributes`来做。
2.  用`$ rm .git/index`移除暂存区。
3.  用`$ git reset`重新创建`.git/index`文件。

用`$ git status -sb`检查所有文件的状态。如你所见，这次`mixed/abcd.txt`和`windows/abcd.txt`都被列为修改过的。使用以下命令完成提交所有已更改文件的配方：

```
$ git snapshot Standardization: line endings changed to LF.
```

所有三个快照`HEAD`、工作目录和暂存区现在都包含了`LF`行尾。配方 13-5 的结果总结在表 13-5 中。

表 13-5。存储库 13-05 的最终状态中的三个快照中的行结束

![image](img/Table13-5.jpg)

注意，这个配方转换了文件`mixed/abcd.txt`。

### 它是如何工作的

本配方中描述的程序使用以下`.gitattributes`条目：

```
* text=auto
```

由于上面的规则，当签入时，所有的文本文件都将被转换为使用`LF`。

如果您用两个命令`$ rm .git/index`和`$ git reset`重新创建暂存区，那么`$ git status`会通知您文件已经更改。下一次提交操作将在数据库中保存以`LF`行结尾的文件。

## 13-6. 所有行尾的意外转换

### 问题

您希望了解如何避免在开源项目中无意转换所有行尾。为了更深入地了解这个问题，您希望重现这个失败。您的任务是在`https://github.com/hakimel/reveal.js`克隆一个托管在 github 上的`reveal.js`项目，然后以这样一种方式更改存储库配置，git 将认为所有文件都已更改。

### 解决办法

设置全局 git 配置，以便在签出时执行`LF=>CRLF`转换，在签入时执行`CRLF=>LF`转换：

```
$ git config --global core.autocrlf true
```

然后克隆`reveal.js`存储库：

```
$ cd git-recipes
$ git clone https://github.com/hakimel/reveal.js.git 13-06
$ cd 13-06
```

紧随克隆命令之后，`13-06`目录中的所有文本文件将使用`CRLF`行尾。无论您的操作系统是什么，都将使用这种编码。`CRLF`将用于 Windows、Linux 和 MacOS。存储库处于干净状态——您可以用`$ git status -sb`来验证它。

现在，使用以下命令关闭所有行尾转换：

```
$ git config --global core.autocrlf false
```

并使用以下内容重新创建临时区域：

```
$ rm .git/index
$ git reset
```

即使您的工作目录中的文件没有被改动，上面的更改也会让 git 感到困惑。命令`$ git status -sb`会通知你 git 认为所有的文本文件都被修改了。

您可以使用以下命令验证工作目录中的更改：

```
$ git diff --check
```

它将打印关于行尾变化的警告。

![image](img/sq.jpg)

**提示**：如果你用的是 Linux，可以跳过这两个命令：`$ rm .git/index`和`$ git reset`在这个菜谱里；你会得到同样的结果。

### 它是如何工作的

项目`reveal.js`使用`LF`行尾。存储在对象数据库中的所有文本文件都使用行尾`LF`。当您在`autocrlf`设置为`true`的情况下执行克隆时，git 将会——在签出期间——执行`LF=>CRLF`转换；您的工作目录将包含带有`CRLF`的文件。但是，临时区域将使用原来的行尾，即`LF`。

只要您打开了`autocrlf`，git 将在比较工作目录和临时区域时使用`CRLF=>LF`转换。因此，存储库保持干净。

如果使用`$ git config --global core.autocrlf false`关闭签入期间执行的转换，git 会将工作目录与临时区域进行比较，而不进行任何转换。因为存储在这两个位置的文件使用不同的行尾，所以`$ git status`命令报告在您的工作目录中有未暂存的更改。

这是你应该避免的情况。

想象现在在这种状态下你想为`reveal.js`做贡献。您更改了其中一个文件中的一行，然后用`$ git add -A`和`$ git commit`命令提交更改。这个修订一旦被接受，将会引起项目领导和其他开发人员的头痛，因为它引入了数百个变更。除了一个以外，所有的都是不必要的，而且可能会被下一个使用不同行尾的投稿人恢复。

这个秘籍提供了一个你应该避免的模式。

## 13-7. 为单个文件和目录定义行尾

### 问题

你开始一个新项目。您希望以这样的方式配置它:

*   存储在`linux/`目录下的文本文件总是使用`LF`行尾。

*   存储在`windows/`目录下的文本文件总是使用`CRLF`行尾。

*   存储在`mixed/`目录下的文本文件永远不会被转换——它们总是保留原来的行尾。

### 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ git init 13-07
$ cd 13-07
```

创建目录和文件:

```
$ mkdir linux
$ mkdir mixed
$ mkdir windows

$ printf "linux \n a \n b \n c \n d" > linux/abcd.txt
$ printf "mixed \n a \r\n b \n c \r\n d" > mixed/abcd.txt
$ printf "windows \r\n a \r\n b \r\n c \r\n d" > windows/abcd.txt
```

接下来创建包含以下内容的`.gitattributes`文件:

```
*           eol=lf
windows/*   eol=crlf
mixed/*     -text
```

最后，使用`$ git snapshot Initial commit`命令提交所有文件。

存储库现在包含了定义行尾转换的非常精确的规则。现在，如果有人克隆了这个库，那么不管他或她的设置是什么，克隆的库将包含我们在`$ print`命令中使用的完全相同的行尾。要验证这一点，用以下方法将`core.autocrlf`设置为`true`:

```
$ git config --global core.autocrlf true
```

然后克隆存储库:

```
$ cd ..
$ git clone 13-07 13-07-verification
$ cd 13-07-verification
```

命令:

```
$ hexdump -c linux/abcd.txt
```

打印带有`LF`行尾的文件内容。这证明即使`core.autocrlf`被设置为`true`，也没有执行转换。

### 它是如何工作的

规则`* eol=lf`强制 git 总是使用`LF`行尾签出所有文件。因此，默认情况下，所有文件都将使用`LF`编码。特别是存储在`linux/`目录下的文件。第二条规则是`windows/* eol=crlf`，定义了第一条规则的例外。当检出存储在`windows/`目录下的文件时，将使用`CRLF`。最后一个规则`mixed/* -text`，关闭所有保存在`mixed/`目录下的文件的行尾转换。

写在`.gitattributes`文件中的配置覆盖用`$ git config`命令定义的设置。因此，无论您的设置是什么，项目的工作目录将始终遵循预定义的假设:

*   存储在`windows/`下的所有文本文件都将使用`CRLF`

*   存储在`mixed/`下的所有文本文件将始终保留原始行尾

*   所有其他文本文件将使用`LF`

![image](img/sq.jpg) **提示** 这个解决方案用在一个 jQuery 项目中。由于存储在`.gitattributes`文件中的`* eol=lf`规则，所有文本文件总是使用`LF`作为行尾字符进行编码；无论您的平台和配置如何。

## 13-8. 忽略自动生成的文件

### 问题

您开始了一个新项目，其中一些工具会生成临时文件。您不希望将它们提交到存储库中。项目中的临时文件符合以下规则:

*   它们存储在`/tmp/`目录中。

*   它们的名称以扩展名`.abc`结尾。

因此，您希望忽略与以下两种模式匹配的文件:

```
/tmp/
*.abc
```

您希望与参与此项目的所有开发人员共享忽略文件的规则。

### 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ mkdir 13-08
$ cd 13-08
$ git init
```

使用以下内容创建一个空的初始版本:

```
$ git commit --allow-empty -m "Initial commit"
```

用以下内容创建名为`.gitignore`的文件:

```
/tmp/
*.abc
```

您可以使用以下两个命令来完成此操作:

```
echo /tmp/ > .gitignore
echo "*.abc" >> .gitignore
```

使用以下命令将文件`.gitignore`提交到存储库中:

```
$ git add -A
$ git commit -m "Gitignore: new rules to ignore files"
```

存储库已准备就绪；可以分享给其他开发者。

要测试存储在`/tmp/`目录中的文件和扩展名为`.abc`的文件是否真的被忽略，请创建两个文件:

```
$ echo abc > some-file.abc
$ mkdir tmp
$ echo def > tmp/some-file.txt
```

并使用`$ git status`命令检查存储库的状态。`$ git status`不会报告与`.gitignore`文件中定义的模式匹配的文件。

### 它是如何工作的

如果您的项目包含一些自动生成的文件，您可能应该忽略它们。最好的方法是创建一个名为`.gitignore`的特殊文件。该文件应该包含 git 将忽略的模式。因此，如果您将文件提交到您的存储库中，您在同一个项目中工作的所有同事将共享这些规则。

存储在`.gitignore`中的规则如下。

*   如果规则以斜杠`/`开始，它将只匹配存储在项目根目录中的条目。规则`/foo`只会匹配文件`/foo`，而不会匹配文件`some/dir/foo`。

*   如果规则以斜杠`/`结束，它将只匹配目录。因此，规则`bar/`将匹配目录`bar/`和`some/other/dir/bar/`，但不匹配文件`some/special/bar`。

您可以基于每个目录使用`.gitignore`文件。目录中存储的`.gitignore`文件会影响该目录及其子目录。

### 三种类型的设置

应该忽略的文件模式可以在三个不同的级别上定义:

*   `.gitignore`—该文件被提交到目录中；它只影响提交它的存储库。

*   全局`.gitignore`—该文件驻留在您的主目录中。它会影响您所有的存储库。这是您的私有文件:您不需要将该文件提交到存储库中。

*   `.git/info/exclude`—该文件存储在`.git`目录；这是你的私人文件，你不能与他人分享。`exclude`文件只影响一个存储库:包含该文件的存储库。

### 如何清理包含被忽略文件的项目？

如果存储库包含被忽略的文件，您可以使用以下命令删除所有被跟踪的文件:

```
$ git ls-files | xargs rm
```

如果您想删除所有未被跟踪的文件，请使用:

```
$ git clean -f
```

## 13-9. 使用自定义项目分发文件

### 问题

您想要启动一个新的互联网应用来发布博客。您计划将应用作为开放源代码发布。博客条目将存储在数据库中，访问数据库服务器的凭证将存储在一个文件中。

为了让计划使用您的应用的人的生活更轻松，您需要:

*   定义忽略配置文件的规则

*   创建配置文件的一般结构

`.gitignore`文件和通用配置文件都应该与应用的代码一起提交。

### 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ mkdir 13-09
$ cd 13-09
$ git init
```

使用以下内容创建一个空的初始版本:

```
$ git commit --allow-empty -m "Initial commit"
```

创建名为`database.ini-dist`的配置文件。文件的内容显示在清单 13-5 中。

***清单 13-5。*** 配置文件 `database.ini-dist`

```
[parameters]
    database_host     = your.host.example.net
    database_name     = dbname
    database_user     = admin
    database_password = sEcrEtPaSSword
```

创建包含单个规则的`.gitignore`文件:

```
/database.ini
```

您可以使用以下命令生成该文件:

```
$ echo /database.ini > .gitignore
```

提交两个文件:

```
$ git add -A
$ git commit -m "Generic database configuration"
```

## 它是如何工作的

如果有人想使用你的应用，他必须克隆它并定制配置。用户必须将文件`database.ini-dist`重命名为`database.ini`，并根据自己的设置更改其内容。多亏了`.gitignore`文件，他的个人设置永远不会被提交到存储库中。

## 13-10. 使用`.git/info/exclude`文件

### 问题

您希望使用 NetBeans IDE 为开源项目`http://github.com/symfony/symfony.git`做出贡献。

### 解决办法

克隆您要参与的存储库:

```
$ cd git-recipes
$ mkdir 13-10
$ cd 13-10
$ git clone http://github.com/symfony/symfony.git .
```

当您使用 NetBeans 打开一个新项目时，IDE 会在项目的根目录下创建`nbproject/`目录。为了避免提交目录`nbproject/`，在`.git/info/exclude`文件中创建以下条目:

```
/nbproject/
```

您可以使用以下命令来完成此操作:

```
$ echo /nbproject/ > .git/info/exclude
```

现在启动 NetBeans 并打开您刚刚克隆的项目。IDE 将创建它的`/nbproject/`目录，但是由于模式`/nbproject/`存储在`.git/info/exclude`文件中，这个库保持干净。命令:

```
$ git status -sb
```

不报告`/nbproject/`目录内的更改。

### 它是如何工作的

许多现代的 IDE 使用特殊的目录来存储每个项目的配置。NetBeans 将其配置存储在`/nbproject/`目录中，JetBrains 生产的 PhpStorm 和其他工具将配置存储在`/.idea/`目录中。因为每个开发人员可以使用不同的工具和编辑器，所以这些文件和目录通常不会在项目中提交。

因为默认情况下配置存储在存储库的工作目录中，git 将用`$ git status`命令报告这些文件。为了避免这种情况，您可以使用`.git/info/exclude`或您的个人`.gitignore`文件忽略配置文件。

如果您选择忽略带有`.git/info/exclude`文件的配置，您将不得不在每个新项目中定义模式`/nbproject/`。

如果您选择使用您的个人`.gitignore`文件，您可以定义将在您的所有项目中使用的模式。

## 13-11. 使用标签

### 问题

您希望使用标签来标记项目的发布。

### 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ mkdir 13-11
$ cd 13-11
$ git init
```

使用以下内容创建项目历史:

```
$ git simple-commit a b c d
```

现在您想用`v1.2.3`标记项目的当前状态。您可以使用以下命令来完成此操作:

```
$ git tag -a v1.2.3 -m "Release 1.2.3"
```

使用以下内容创建更多提交:

```
$ git simple-commit e f g
```

该州尚未准备好下一个版本。然而，出于某种原因，您希望使用轻量级标签来保留对最近提交的引用。为此，执行以下命令:

```
$ git tag temp-version
```

您的存储库现在包含七个提交`a`、`b`、`c`、`d`、`f`、`g`和两个标记`v1.2.3`和`temp-version`。

### 它是如何工作的

Git 允许您用标签标记任意的修订。有两种类型的标签:

*   带注释的

*   轻量级选手

带注释的标签作为对象存储在您的存储库中。它们包含以下信息:

*   作者

*   标签的创建日期

*   评论

*   被标记的修订的 SHA-1

轻量级标签只包含它们所指向的版本的 SHA-1。

您可以使用以下命令列出所有标记，包括带注释的和轻量级的:

```
$ git tag
```

这两种类型的标签都存储在`.git/refs/tags`目录中。您的`.git/refs/tags`存储库现在包含两个文件。您可以通过以下方式进行检查:

```
$ ls .git/refs/tags
```

存储在`.git/refs/tags`中的文件包含 SHA-1 散列。在轻量级标签的情况下，这个散列指向修订。对于带注释的标签，散列指向存储在数据库中的标签对象。

命令:

```
$ git show -s tagname
```

打印标签的详细信息。对带注释的标签执行时:

```
$ git show -s v1.2.3
```

打印关于标签对象的详细信息:

*   标记名(标记的 SHA-1 散列)

*   标记者(创建标记的人)

*   日期

*   评论

*   修订本

下面是示例输出:

```
tag v1.2.3
Tagger: Włodzimierz Gajda <gajdaw@gajdaw.pl>
Date:   Sun Nov 3 10:32:10 2013 +0100

Release 1.2.3

commit b2e1f624d8c7ce5e6a0917ed55d3bfc69bbefd9e
```

当用于轻量级标签时，该命令仅产生提交的数据:

```
commit e2833c1517a3873661a35f808349b473f56aff7c
Author: Włodzimierz Gajda <gajdaw@gajdaw.pl>
Date:   Sun Nov 3 10:33:32 2013 +0100
```

### 创建、删除和列出标签

要创建带注释的标签，请使用:

```
$ git tag -a tag-name -m "tag comment" [REVISION]
```

轻量级标签由以下各项创建:

```
$ git tag tag-name [REVISION]
```

要删除带注释的标签和轻量级标签，请使用:

```
$ git tag -d tag-name
```

您可以使用以下选项列出标签:

```
$ git tag
```

如果您想列出所有按日期排序的标签，请使用以下命令:

```
$ git log --tags --simplify-by-decoration --pretty="%ai %d"
```

下面是检查最新注释标签的命令:

```
$ git describe
```

### 发布标签

您可以通过以下方式发布您的标签:

```
$ git push --tags
```

每当执行该命令时:

```
$ git fetch
```

它将从服务器获取所有的标签。

如果出于任何原因您想要删除远程标签，您应该使用:

```
$ git push origin :refs/tags/tag-name
```

与分支类似，当远程存储库中的标签被删除时，您的本地存储库不会受到影响。命令`$ git fetch`将获取任何新的标记，但不会删除远程存储库中已删除的任何标记。要将您的标签与远程标签同步，请使用:

```
$ git fetch --tags
```

### 使用标签

标签可以像任何其他版本的标识符一样使用。您可以将它们传递给`$ git branch`、`$ git checkout`、和`$ git reset`命令，例如:

```
$ git reset --hard v1.2.3
$ git checkout -b my-new-branch v1.2.3
```

![image](img/sq.jpg) **提示**你可以把标签当成不能动的树枝。

## 13-12. 将存储库导出到压缩档案

### 问题

您从事的项目刚刚发布了一个稳定的版本。您希望生成一个压缩的归档文件，其中包含对希望使用您的项目的任何人都很重要的所有文件。您不希望在压缩的档案中包含仅对参与该项目的开发人员重要的文件。

### 解决办法

初始化新的存储库:

```
$ cd git-recipes
$ mkdir 13-12
$ cd 13-12
$ git init
```

使用以下内容创建一个空的初始版本:

```
$ git commit --allow-empty -m "Initial commit"
```

现在创建目录`src/`和`doc/`，并在其中提交一些文件:

```
$ mkdir src
$ echo "/* code */" > src/main.c
$ mkdir doc
$ echo "<DOCTYPE html>" > doc/index.html
$ git add -A
$ git commit -m "Source code and documentation"
```

最后，在`Test/`目录中创建一些测试:

```
$ mkdir Tests
$ echo "/* tests */" > Tests/TestMain.c
$ git add -A
$ git commit -m "Tests"
```

现在您的项目包含三个目录:`src/`、`doc/`和`Tests/`。存储在`src/`和`doc/`中的文件对您项目的用户来说很重要。存储在`Tests/`目录中的文件只对参与您的项目的开发人员重要。对于任何想使用你的项目的人来说，它们并不重要。

用以下内容创建名为`.gitattributes`的文件:

```
/Tests/ export-ignore
/.gitattributes export-ignore
```

您可以使用以下命令来完成此操作:

```
$ echo "/Tests/ export-ignore" > .gitattributes
$ echo "/.gitattributes export-ignore" >> .gitattributes
```

提交此文件:

```
$ git add .gitattributes
$ git commit -m "Gitattributes to exclude /Tests/ and /.gitattributes from ZIP"
```

该项目已经达到了历史上的一个稳定点。使用以下命令将其标记为`v2.3.4`:

```
$ git tag -a v2.3.4 -m "Release 2.3.4"
```

最后，生成包含项目版本`2.3.4`的压缩归档文件:

```
$ git archive --format=zip --output=../project-v2.3.4.zip v2.3.4
```

该命令将创建文件`git-recipes/project-v2.3.4.zip`。该文件将包含您的项目，但没有`Tests/`目录和`.gitattributes`文件。要列出压缩文件的内容，可以使用以下命令:

```
$ unzip -l ../project-v2.3.4.zip
```

## 它是如何工作的

命令:

```
$ git archive --format=zip --output=filename.zip [REVISION]
```

将保存在`[REVISION]`中的版本的项目导出到名为`filename.zip`的文件中。该文件以 ZIP 格式存储。由于有了这个命令，您不必创建项目的压缩版本，例如:

```
project-v0.1.2.zip
project-v2.8.4.zip
project-v5.15.89.zip
```

将项目保留在特定版本中。您所要做的就是创建标签，例如:

```
$ git tag -a v0.1.2 -m "Release 0.1.2"
$ git tag -a v2.8.4 -m "Release 2.8.4"
$ git tag -a v5.15.89 -m "Release 5.15.89"
```

如果您想获得特定版本的压缩文件，您只需执行一个命令，例如:

```
$ git archive --format=zip --output=project-v0.1.2.zip v0.1.2
$ git archive --format=zip --output=project-v2.8.4.zip v2.8.4
$ git archive --format=zip --output=project-v5.15.89.zip v5.15.89
```

所有版本都存储在同一个存储库中，可以使用`$ git archive`命令按需生成。不需要备份`project-v2.8.4.zip`等文件。如果您备份了您的存储库，您将始终能够生成所有被标记的特定版本。

## Gitattribute file

允许您从自动生成的归档文件中排除一些文件。当`.gitattributes`文件包含以下规则时:

```
/Tests/ export-ignore
```

那么生成的档案将包含除了存储在`/Tests/`目录中的文件之外的所有文件。

## 摘要

本章介绍的第一个命令`$ git diff`，将帮助您检查项目的状态。它使用 GNU diffutils 工具定义的格式报告变化。默认情况下，在没有参数的情况下调用时:

```
$ git diff
```

将工作目录与临时区域进行比较。使用`--staged`参数，您可以将暂存区与`HEAD`进行比较:

```
$ git diff --staged
```

使用两个修订版调用`git diff`，比较这些修订版中的文件:

```
$ git diff master beta
```

附加参数`--unified`可用于指定将要打印的未更改行数。

配方 13-2 至 13-7 提出了各种有关行尾的问题。因为 git 是一个同步一组开发人员工作的工具，并且因为每个开发人员可以使用不同的平台，所以您必须意识到可能会使团队工作复杂化的问题。

讨论的第一个项目是如何提交以及如何在 git 不执行任何转换的情况下，完全按照文件的原样签出文件。这些在秘籍 13-2 和 13-3 中提到的事情，在你对你的行尾有问题并想摆脱它们的时候是必不可少的。请记住，要获得干净的签出，您可以删除跟踪的文件:

```
$ git ls-files | xargs rm
```

和集结地:

```
$ rm .git/index
```

命令`$ git reset --hard`使用存储在`HEAD`中的快照重新创建工作目录和暂存区。

秘籍 13-4 和 13-5 更详细地解释了如果你想提交行尾分别转换成 CRLF 和 LF 的文件，你应该遵循的步骤。

秘籍 13-6 提出了一个反模式，应该让你相信行尾是多么重要。当遵循时，它将产生以下错误:即使没有文件被编辑，git 也将它们报告为全部被更改。如果任何一个开发人员提交这种类型的变更，将会使其他开发人员感到困惑。顺便说一下，`$ git diff`命令在处理关于白色字符，尤其是行尾的问题时也很有用。用`--check`参数调用时:

```
$ git diff --check
```

输出可被视为白色字符问题的更改。记住，防止所有行尾问题的最好和最简单的解决方案之一是使用`.gitattributes`文件——在每个模式的基础上定义行尾。使用简单的规则`* eol=lf`，你可以避免所有关于行尾的问题。该解决方案在配方 13-7 中给出。

配方 13-8、13-9 和 13-10 给出了三个最典型的问题，通过定义适当的规则来忽略文件，可以解决这些问题。第一个问题涉及由各种工具自动生成的二进制文件。以下是一些例子:

*   编译时生成的文件:`*.o`、`a.out`、`*.exe`、`*.lib`

*   执行应用时生成的缓存配置；它可以存储在一些特殊的目录中，比如`cache/`

*   依赖项—嵌入到项目中的外部库；它们可以存储在一些特定的目录中，比如`vendor/`

因为所有开发人员都会不时地生成上述所有文件，所以对于这些文件，最好的解决方案是使用项目提交的`.gitignore`文件来忽略它们。

第二种情况与包含一些私人信息的文件有关。它可以是具有访问外部资源(如数据库)的凭证的配置。在这里，所有的开发者和用户都将面临同样的问题:如何避免无意中发布这些敏感数据。因此，排除这些类型文件的规则也应该存储在提交到存储库中的`.gitignore`文件中。

第三种情况涉及到每个开发者的私有设置。我使用特定的工具在项目中创建特定的文件。在这种情况下，将规则提交到存储库中是没有意义的。因此，要忽略由我使用的工具生成的文件和目录，我可以使用存储在特定存储库中的`.git/info/exclude`文件，也可以使用存储在用户主目录中的全局`.gitignore`文件。

两个最终配方展示了如何使用标签和`$ git archive`命令。记住 git 提供了两种不同类型的标签:带注释的标签和轻量级标签。带注释的标签存储在`.git/objects`数据库中。它们包含关于谁、何时以及为什么创建标签的详细信息。轻量级标签只是引用提交的别名。与分支的情况一样:没有关于谁、何时或为什么创建了轻量级标签或分支的信息。有些项目，比如 jQuery，使用轻量级标签。其他的，比如 Symfony，使用带注释的标签。选择由您决定，尽管因为带注释的标签包含作者、日期和评论，它们通常被认为是更好的选择。这两种类型的标签都是通过以下方式发布的:

```
$ git push --tags
```

要将您的标签与远程存储库同步，请使用:

```
$ git fetch --tags
```

要删除远程标记，您应该使用与删除远程分支相同的命令:

```
$ git push origin :remote-branch-to-delete
$ git push origin :refs/tags/remote-tag-to-delete
```