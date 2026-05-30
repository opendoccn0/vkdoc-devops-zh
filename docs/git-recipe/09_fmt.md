# 九、解决冲突

到目前为止，我们主要关注修订图的结构。我们通常使用别名`$ git simple-commit`提交；因此，我们生成的文件非常简单。事实上，到目前为止我们创建的几乎每个文件都只包含一个单词。一旦创建，这些文件很少被修改。此外，秘籍是以这样一种方式编写的，我们通常在不同的分支中使用不同的文件名。这种简化的提交过程是学习修订图上各种操作的非常有效的方式，例如合并和重新建立基础。然而，它们并没有为您在团队中工作做好充分的准备，在团队中，您的同事正在对同一个文件进行更改。在这一章中，我们将填补这个空白。您将学习如何控制文件的内容，直到解决问题。

在实际项目中工作，你迟早会遇到**冲突**。当您合并包含**对文件**的完全相同行的不同修改的分支时，就会发生这种情况。如果在某个文件中，例如`readme.txt`，一个开发人员键入第一行如下:

```
Lorem ipsum
```

和其他开发人员类型:

```
Dolor sit amet
```

git 将不能自动合并两个版本。您必须在`Lorem ipsum`和`Dolor sit amet`之间手动选择。因为冲突通常会引起很多关注和恐慌——它们被认为是令人害怕的事情——四个秘籍将准确地解释如何在文本和二进制文件的合并和重定基础期间处理冲突。一旦你熟悉了冲突，好好看看冲突是如何解决的。**在 git 中，当你暂存一个文件**时，冲突就解决了。这意味着在所有四个关于冲突的方案中，最重要的工作是由一个著名的`$ git add`指挥完成的。

## 9-1.在文本文件 中创建冲突的更改

### 问题

您想要创建一个包含两个分支的存储库，这两个分支在合并或改变基础时会在文本文件中产生冲突。您想要创建的存储库如图 9-1 所示。

![9781430261032_Fig09-01.jpg](img/9781430261032_Fig09-01.jpg)

图 9-1 。带有分支 en 和 fr 的存储库将在文本文件中产生冲突

### 解决办法

创建新的存储库:

```
$ cd git-recipes
$ git init 09-01
$ cd 09-01
```

然后按照以下步骤操作:

1.  创建文件`numbers.txt`，内容如清单 9-1 所示。

    ***清单 9-1。*** 在主控分支中创建 numbers.txt 文件

    ```
    1
    ```

    ```
    2
    ```

    ```
    3
    ```

2.  用`$ git snapshot Numbers: 1, 2, 3`提交`numbers.txt`文件。

3.  用`$ git branch en`创建名为`en`的分支。

4.  用`$ git branch fr`创建名为`fr`的分支。

5.  在`en`分支中创建新的提交。

    *   a. 用`$ git checkout en`切换到`en`分支。

    *   b. 更改`numbers.txt`的内容。如清单 9-2 所示，将`2`替换为`two`。

        ***清单 9-2。*** 恩分公司提交的 numbers.txt 文件

        ```
        1
        ```

        ```
        two
        ```

        ```
        3
        ```

    *   c. 用`$ git snapshot Numbers: two`提交更改。

6.  在`fr`分支中创建新的提交。

    *   a. 用`$ git checkout fr`切换到`fr`分支。

    *   b. 更改`numbers.txt`的内容。如清单 9-3 所示，将`2`替换为`deux`。

        ***清单 9-3。***fr 分公司提交的 numbers.txt 文件

        ```
        1
        ```

        ```
        deux
        ```

        ```
        3
        ```

    *   c. 用`$ git snapshot Numbers: deux`提交更改。

用`$ git checkout en`完成秘籍。

### 它是如何工作的

要创建一个冲突的变更，你必须在两个不同的分支中修改一个文件的完全相同的行。在这个配方中，我们修改了包含数字`2`的一行。在名为`en`的第一个分支中，我们用`two`替换`2`，在名为`fr`的第二个分支中，我们用`deux`替换`2`。

在这种情况下，git 不能自动地合并或者重置分支。正如您将看到的，合并和重置基础将被暂停，您将不得不手动解决冲突。

## 9-2.合并后解决文本冲突

### 问题

你和你的同事正在处理同一个项目。你们都很欣赏 git 分支模型提供的独立性。因此你们每个人都创造了一个分支。不幸的是，在不同的分支工作时，你们都编辑了同一个文件，插入了重叠的更改。现在，您想将自己的工作与同事的工作合并。在这次行动中，你将面临冲突。您希望以这样一种方式解决冲突，即您和您的同事在文件中键入的所有内容都得到保留。

这个真实的场景简化为合并我们在方法 9-1 中创建的存储库中的分支`en`和`fr`。您希望使用在配方 9-1 中创建的存储库作为起点。你想要达到的结果如图 9-2 所示。`numbers.txt`文件的第二行应该包含清单 9-4 中显示的内容。你想保留两个互相冲突的单词`two`和`deux`。

![9781430261032_Fig09-02.jpg](img/9781430261032_Fig09-02.jpg)

图 9-2 。来自配方 9-1 的储存库，具有合并的分支 en 和 fr

***清单 9-4。*** 合并 en 和 fr 分支后的 numbers.txt 文件

```
1
two - deux
3
```

### 解决办法

从配方 9-1 克隆存储库:

```
$ cd git-recipes
$ git clone-with-branches 09-01 09-02
$ cd 09-02
$ git checkout en
```

你现在的部门是`en`。用`$ git merge fr`将`fr`分支合并成`en`。这一次，自动合并失败，并显示以下消息:

```
Auto-merging numbers.txt
CONFLICT (content): Merge conflict in numbers.txt
Automatic merge failed; fix conflicts and then commit the result.
```

如您所见，合并被暂停。您必须**解决冲突，然后提交结果。**`$ git status -s`的输出是:

```
UU numbers.txt
```

冲突文件标有`UU`，根据`$ git status --help`表示*已更新但未合并*。`$ git merge fr`之后的`numbers.txt`的内容如清单 9-5 所示。

***清单 9-5。***numbers . txt 文件的内容紧跟在$ git merge fr 命令之后

```
1
<<<<<<< HEAD
two
=======
deux
>>>>>>> fr
3
```

现在，您必须编辑文件并准备您认为是冲突的适当解决方案的内容。你可以使用任何你喜欢的编辑器，你可以插入任何你喜欢的内容。打开文件`numbers.txt`，根据清单 9-6 进行更改。

***清单 9-6。***numbers . txt 文件的内容带有手动编辑的内容

```
1
two - deux
3
```

文件保存后，您可以验证其状态没有改变。命令`$ git status -s`返回与之前相同的输出:`UU numbers.txt`。

一旦您手动解决了冲突，您可以将文件的状态从`UU`更改为`M_`。这是通过`$ git add numbers.txt`命令完成的。用`$ git commit --no-edit`命令提交更改，你将完成配方。

### 它是如何工作的

当`$ git merge`命令产生冲突时，合并暂停。留给您的是一个存储库，其中的一些文件被标记为`UU`。这些文件包含必须手动解决的冲突。

每个冲突都用特殊的标记表示:

```
<<<<<<<
=======
>>>>>>>
```

冲突的第一部分来自你当前的分支，存储在 HEAD 中。Git 通知您，您当前的分支(在我们的菜谱中是`en`)包含单词`two`:

```
<<<<<<< HEAD
two
=======
```

冲突的第二部分来自于`fr`分支。冲突的词是`deux`。该信息显示为:

```
=======
deux
>>>>>>> fr
```

如何解决 git 中的冲突？这是通过一个命令`$ git add`完成的。从现在起，你需要记住一个简单的规则：**暂存文件解决冲突**。就状态而言，我们可以说暂存文件会将其状态从`UU`更改为`M_`。起初，文件的内容并不重要，这可能令人惊讶。如果您愿意，您可以保留清单 9-5 中所示的文件，并使用`<<<<<<<, =======, >>>>>>>`标记提交它。当您编辑文件并删除这些标记时，并不意味着您已经解决了冲突。只有当你暂存一个文件时才这样做（例如，用`$ git add`命令）。

有时，您需要通过使用一个分支中引入的内容并忽略另一个分支中的更改来解决冲突。这对二进制文件尤其重要。您可以使用两个命令来实现这一点：

```
$ git checkout --ours [filename]
$ git checkout --theirs [filename]
```

`--ours`标志表示当前分支。这就是菜谱里的`en`。`--theirs`标志表示传递给`$ git merge`命令的分支。在这个秘籍中，它是`fr`分支。换句话说，命令`$ git checkout --ours numbers.txt`将在工作目录中产生如列表 9-2 所示的文件，而命令`$ git checkout --theirs numbers.txt`—如列表 9-3 所示的文件。请注意，这些命令不能解决冲突。它们只恢复文件的内容，而不改变其状态。恢复的文件保持在`UU`状态。

如果你想生成清单 9-5 中所示的文件，你可以使用：

```
$ git checkout --merge [filename]
```

使用上面的命令，您将得到一个文件，其中的冲突用`<<<<<<< ours`和`>>>>>>> theirs`标签表示，如：

```
1
<<<<<<< ours
two
=======
deux
>>>>>>> theirs
3
```

上面的输出不包含分支`en`和`fr`分叉之前的原始行。如果这对您很重要，请使用以下命令：

```
$ git checkout --conflict=diff3 numbers.txt
```

它将创建如清单 9-7 所示内容的文件。这一次，该文件包含另一个标记为`base`的部分。`base`部分显示存储在合并库中的版本——由`$ git merge-base en fr`命令返回的提交。

***清单 9-7。*** 冲突以 diff3 格式呈现

```
<<<<<<< ours
two
||||||| base
2
=======
deux
>>>>>>> theirs
3
```

![image](img/sq.jpg) **提示**在配方 5-12 中，我们讨论了从任意版本恢复任意文件的命令：`$ git checkout [REVISION] [filename]`。它可以代替使用`--ours`或`--theirs`参数。在该配方中，命令`$ git checkout en numbers.txt`相当于`$ git checkout --ours numbers.txt`，`$ git checkout fr numbers.txt`相当于`$ git checkout --theirs numbers.txt`。

解决所有冲突后，您可以使用`$ git commit --no-edit`命令恢复暂停的合并。选项`--no-edit`不是强制性的，您可以跳过它。但是它减轻了您输入或检查提交消息的负担。

如有疑问，您可以随时使用`$ git merge --abort`中止正在进行的合并。撤销合并的方法在第六章中讨论。

![image](img/sq.jpg) **提示**解决合并冲突包括三个步骤：1)编辑文件；2)用`$ git add`命令暂存文件；3)用`$ git commit --no-edit`命令完成合并。

## 9-3. 重置基础后解决文本冲突

### 问题

对于在配方 9-1 中创建的存储库，您想要将分支`en`重置到`fr`上。你的目标是产生如图 9-3 所示的库。`numbers.txt`文件的冲突行应该包含清单 9-8 中显示的内容。

![9781430261032_Fig09-03.jpg](img/9781430261032_Fig09-03.jpg)

图 9-3 。配方 9-1 中的存储库，其中分支基于 fr

这个方法是一个简化的场景，其中两个开发人员在不同的分支工作，并在其中一个文件中产生重叠的变更。该秘籍提供了一种方法，将你的工作重新建立在你同事的工作基础上。

***清单 9-8。*** 将 en 分支重置到 fr 后要保留的 numbers.txt 文件

```
1
deux - two
3
```

### 解决办法

从配方 9-1 克隆存储库：

```
$ cd git-recipes
$ git clone-with-branches 09-01 09-03
$ cd 09-03
```

用`$ git rebase fr en`命令将`en`分支复位到`fr`分支上。重置基础将失败，并显示以下消息：

```
First, rewinding head to replay your work on top of it...
Applying: Numbers: two
Using index info to reconstruct a base tree...
M       numbers.txt
Falling back to patching base and 3-way merge...
Auto-merging numbers.txt
CONFLICT (content): Merge conflict in numbers.txt
Failed to merge in the changes.
Patch failed at 0001 Numbers: two
The copy of the patch that failed is found in:
   /git-recipes/09-03/.git/rebase-apply/patch

When you have resolved this problem, run "git rebase --continue".
If you prefer to skip this patch, run "git rebase --skip" instead.
To check out the original branch and stop rebasing, run "git rebase --abort".
```

重设基础以与配方 8-7 相同的方式暂停。你必须解决冲突，然后你可以继续重新基础。

`$ git status -s`的输出是：

```
UU numbers.txt
```

冲突文件的标记方式与使用`UU`合并时完全相同。然而，当您打开`numbers.txt`文件时，您会看到文件的内容发生了变化。`$ git rebase fr en`之后的`numbers.txt`文件如清单 9-9 所示。

***清单 9-9。*** numbers.txt 文件的内容紧跟在`$ git rebase fr en`命令之后

```
1
<<<<<<< HEAD
deux
=======
two
>>>>>>> Numbers: two
3
```

重置基础从检验`fr`分支的 tip 提交开始。因此，HEAD 部分中呈现的内容来自于`fr`分支：

```
<<<<<<< HEAD
deux
=======
```

在 rebase 期间应用的第一个补丁来自标记为`Numbers: two`的提交。因此，冲突的第二部分被格式化为：

```
=======
two
>>>>>>> Numbers: two
```

现在，您必须编辑文件并输入清单 9-8 中的内容。

最后，用`$ git add numbers.txt`命令暂存文件。该命令会将文件的状态从`UU`更改为`M_`。用暂停的复位：`$ git rebase --continue`完成配方继续。

### 它是如何工作的

如果在重设基准期间有冲突，操作暂停。您必须手动解决冲突。该过程与合并冲突的情况完全相同：编辑文件，然后登台它。同样的规则也适用于此：**暂存文件解决冲突**。

清单 9-2、9-3、9-7 和 9-9 中所示的`numbers.txt`文件的四种状态可以用以下命令检索：

```
$ git checkout --ours numbers.txt
$ git checkout --theirs numbers.txt
$ git checkout --merge numbers.txt
$ git checkout --conflict=diff3 numbers.txt
```

但是要小心：这次`--ours`和`--theirs`的意思颠倒了：`--ours`是指`fr`分支，`--theirs`是指`en`分支。这是因为在`fr`分支中，重定基础是从最近一次提交的检验开始的。

当所有冲突都解决后，您可以使用`$ git rebase --continue`继续重置基准，或者使用`$ git rebase --abort`中止操作。这个操作的撤销在第七章中讨论过。

![image](img/sq.jpg) **提示**解决 rebase 冲突包括三个步骤:1)编辑文件；2)用`$ git add`命令暂存文件；3)用`$ git rebase --continue`命令完成复位。

## 9-4 在二进制文件中创建冲突的更改

### 问题

您想要创建一个包含两个分支的存储库，这两个分支在合并或重置时会在二进制文件中产生冲突。您想要创建的存储库如图 9-4 所示。

![9781430261032_Fig09-04.jpg](img/9781430261032_Fig09-04.jpg)

图 9-4 。带有分支 a 和 b 的存储库将产生二元冲突

### 解决办法

创建新的存储库:

```
$ cd git-recipes
$ git init 09-04
$ cd 09-04
```

然后按照以下步骤操作:

1.  用`$ git commit --allow-empty --allow-empty-message -m " "`命令创建第一个版本。这就是你如何产生一个带有空注释的空提交。

2.  用`$ git branch a`创建名为`a`的分支

3.  用`$ git branch b`创建名为`b`的分支

4.  在`a`分支中创建新的提交

    *   a.用`$ git checkout a`切换到`a`分支

    *   b.创建显示一只猫的图像，并将其保存在名为`picture.jpg`的文件中

    *   c.用`$ git snapshot Cat`提交更改

5.  在`b`分支中创建新的提交

    *   a.用`$ git checkout b`切换到`b`分支

    *   b.创建显示一只狗的图像，并将其保存在名为`picture.jpg`的文件中

    *   c.用`$ git snapshot Dog`提交更改

用`$ git checkout a`命令完成配方。

### 它是如何工作的

这一次，存储库包含以相同名称保存在文件中的两个不同的图像。存储在名为`a`的分支中的文件显示一只猫，存储在`b`分支中的文件显示一只狗。

注意，命令`$ git commit --allow-empty --allow-empty-message -m " "`产生了带有空消息的空提交。

## 9-5.合并期间解决二元冲突

### 问题

你想用`$ git merge`命令合并配方 9-4 中创建的分支`a`和`b`。您想要获得图 9-5 中所示的库。合并后的存储库应该包含来自`b`分支的`picture.jpg`文件。

![9781430261032_Fig09-05.jpg](img/9781430261032_Fig09-05.jpg)

图 9-5 。来自配方 9-4 的储存库，具有合并的分支 a 和 b

### 解决办法

从配方 9-4 克隆存储库:

```
$ cd git-recipes
$ git clone-with-branches 09-04 09-05
$ cd 09-05
$ git checkout a
```

你现在的部门是`a`。用`$ git merge b`命令将`b`分支合并成`a`。正如你所猜测的，合并失败了。该消息通知您在`picture.jpg`文件中有二进制冲突:

```
warning: Cannot merge binary files: picture.jpg (HEAD vs. b)
Auto-merging picture.jpg
CONFLICT (add/add): Merge conflict in picture.jpg
Automatic merge failed; fix conflicts and then commit the result.
```

合并暂停，冲突的二进制文件用以下符号表示:

```
AA picture.jpg
```

通过`$ git status -s`命令。您必须选择文件的一个版本。使用`$ git checkout --theirs picture.jpg`命令选择显示狗的图像。

一旦您签出了文件的适当版本，您可以将文件的状态从`AA`更改为`M_`。这是通过`$ git add picture.jpg`命令完成的。用`$ git commit --no-edit`提交更改，您将完成合并。当合并完成后，打开你最喜欢的图像编辑器，确认`picture.jpg`显示一只狗。

### 它是如何工作的

二进制文件比文本文件引起更多的无故障冲突。这是因为 git 不能将两个不同的二进制文件合并成一个文件。没有方法产生图 9-6 中所示的合并文件。你只能使用图像编辑器，比如 Gimp，git 不能帮助你。对于二进制文件，您只能请求文件的第一个或第二个版本。这是通过两个命令完成的:

```
$ git checkout --ours [filename]
$ git checkout --theirs [filename]
```

![9781430261032_Fig09-06.jpg](img/9781430261032_Fig09-06.jpg)

图 9-6 。Git 不能将两个独立的二进制文件合并成一个文件

或者用:

```
$ git checkout a [filename]
$ git checkout b [filename]
```

冲突的二进制文件用`AA`表示。这是另一个区别，因为文本冲突用`UU`表示。

其余的，即解决冲突和完成合并，如前面使用`$ git add`和`$ git commit --no-edit`命令所做的那样执行。

## 9-6.在重置基期间解决二进制冲突

### 问题

当在配方 9-4 中创建的存储库中工作时，您可能希望将分支`a`重置到`b`上。您想要获得图 9-7 中所示的存储库。当你完成重置基础时，分支`a`应该包含一张显示一只猫的图片。

![9781430261032_Fig09-07.jpg](img/9781430261032_Fig09-07.jpg)

图 9-7 。您希望在配方 9-6 中生成的存储库

### 解决办法

从配方 9-4 克隆存储库:

```
$ cd git-recipes
$ git clone-with-branches 09-04 09-06
$ cd 09-06
```

用`$ git rebase b a`命令将分支`a`复位到`b`上。重置基础将失败，并显示以下消息:

```
First, rewinding head to replay your work on top of it...
Applying: Cat
Using index info to reconstruct a base tree...
Falling back to patching base and 3-way merge...
warning: Cannot merge binary files: picture.jpg (HEAD vs. Cat)
Auto-merging picture.jpg
CONFLICT (add/add): Merge conflict in picture.jpg
Failed to merge in the changes.
Patch failed at 0001 Cat
The copy of the patch that failed is found in:
   c:/git-recipes/09-06/.git/rebase-apply/patch

When you have resolved this problem, run "git rebase --continue".
If you prefer to skip this patch, run "git rebase --skip" instead.
To check out the original branch and stop rebasing, run "git rebase --abort".
```

重置基础已暂停，您必须解决冲突。`$ git status -s`的输出是:

```
AA picture.jpg
```

要从分支`a`恢复显示猫的图像，使用`$ git checkout --theirs picture.jpg`命令。这次`--ours`是分支`b`，`--theirs`是分支`a`。

用`$ git add picture.jpg`和`$ git rebase --continue`命令完成配方。最后打开你最喜欢的图片编辑器，确认`picture.jpg`显示的是一只猫。

### 它是如何工作的

重定基过程中的二进制冲突的处理几乎与配方 9-5 相同。合并和重定基础的唯一区别是`--ours`和`--theirs`的角色颠倒了。这在表 9-1 中进行了总结。

表 9-1 。在合并和重组过程中我们和他们的角色

<colgroup><col width="20%"> <col width="15%"> <col width="30%"></colgroup>

|

命令

| 我们的 | 他们的 |
| --- | --- |
| `$ git checkout a` | `a` | `b` |
| `$ git checkout a` | `b` | `a` |

## 9-7. 合并期间强制二进制模式

### 问题

该配方的起点是在配方 9-1 中创建的存储库。你想要合并两个分支`en`和`fr`，以二进制模式合并`numbers.txt`文件的两个版本。

### 解决办法

从配方 9-1 克隆存储库:

```
$ cd git-recipes
$ git clone-with-branches 09-01 09-07
$ cd 09-07
$ git checkout en
```

现在创建一个名为`.gitattributes`的文件，包含单行`numbers.txt binary`。您可以使用一个命令来完成:

```
$ echo "numbers.txt binary" > .gitattributes
```

提交这个新文件

```
$ git snapshot .gitattributes rule to force binary type of numbers.txt
```

最后，用`$ git merge fr`命令将`fr`分支合并成`en`。这一次你会得到这样的信息:

```
warning: Cannot merge binary files: numbers.txt (HEAD vs. fr)
Auto-merging numbers.txt
CONFLICT (content): Merge conflict in numbers.txt
Automatic merge failed; fix conflicts and then commit the result.
```

如您所见，`numbers.txt`文件被视为二进制文件。命令`$ cat numbers.txt`打印:

```
1
two
3
```

因此，文件的两个版本没有合并。工作目录包含来自`en`分支的版本(目前是`--ours`)。

### 它是如何工作的

git 如何知道哪些文件是二进制的，哪些文件有文本内容？它检查文件的前 8，000 个字节是否出现空字节。如果文件包含代码为 0 的字节，则认为它是二进制文件。否则，它将被视为文本文件。

要强制将文件视为二进制文件，可以使用:

```
filename binary
```

`.gitattributes`文件中的规则。同样，您也可以使用以下规则强制将二进制文件视为文本文件:

```
filename text
```

在这两种情况下，`filename`都可以用一个模式代替。这里有两个例子:第一个强制将所有在`bindir/`下的文件视为二进制文件，另一个强制将所有文件名以`.xyz`结尾的文件视为文本文件:

```
bindir/ binary
*.xyz text
```

一般来说，`.gitattributes`文件的语法允许您为每个模式定义一个属性列表:

```
pattern attribute-1 attribute-2 attribute-3 ...
```

模式定义了规则应该影响哪些文件。以下是四个模式示例:

```
*             # all files
*.txt         # all files ending with .txt
somedir/      # all files under somedir/ directory
readme.txt    # one file readme.txt
```

对于每个模式，您可以应用任意数量的属性，如下所示:

```
*.txt         text -merge eol=crlf
```

这一行定义了一个规则，将用于所有匹配`*.txt`模式的文件。该规则由三个条目组成:

```
text
-merge
eol=crlf
```

第一个条目由一个单词`text`组成，为所有匹配的文件设置`text`属性。因此，所有的`*.txt`文件都将被视为文本文件，因此 git 将对它们执行行尾规范化。

第二个条目由一个单词`merge`组成，前面有一个破折号，它取消了`merge`属性。这意味着所有的`*.txt`文件将被合并为二进制文件。

最后一个规则设置了在结帐过程中应该使用的行尾字符。

所有可用属性的列表汇总在表 9-2 中。

### 表 9-2 。可用属性的列表

| 属性 | 描述 |
| --- | --- |
| `binary` | 关闭三个属性:`diff, merge, text` |
| `conflict-marker-size` | 定义冲突标记的长度。 |
| `delta` | 对于由属性增量设置为`false`的路径生成的 blobs，不会尝试增量压缩。 |
| `diff` | 该属性影响 git 对给定文件执行`$ git diff`操作的方式。 |
| `encoding` | 该属性的值指定 GUI 工具(例如 gitk 和 git-gui)应该使用的字符编码，以显示相关文件的内容。 |
| `eol` | 该属性定义了在签出过程中使用的行尾。 |
| `export-ignore` | 从使用`$ git archive`命令生成的档案中排除文件。 |
| `export-subst` | 在执行`$ git archive`命令时，用其他文件替换文件。 |
| `filter` | 此属性可用于在签出和签入期间执行附加处理。 |
| `ident` | 该属性允许在文件中嵌入`$Id$`变量。这些变量在签入和签出期间进行处理。 |
| `merge` | 定义文件是否可以合并为带有标记`<<<<<<<, =======, >>>>>>>`的文本文件，或者是否应该被视为二进制文件。 |
| `text` | 该属性控制行尾规范化。 |
| `white-space` | 此属性允许您定制空白错误的控制。 |

所有属性的完整描述可以通过`$ git attributes --help`命令获得。

### 摘要

这一章是与其他开发者合作之前的最后一步，也是必要的一步。它为您提供以下问题的准确答案:

*   两个人修改一个文本文件的完全相同的一行会发生什么？

*   当两个开发人员更改存储不同内容的同一个二进制文件时会发生什么？

*   git 如何决定哪些文件是二进制的，哪些不是？

第一个问题是文本文件中的重叠更改，这将导致合并或重设基础操作期间的文本冲突。在这两种情况下，操作都会暂停，您必须解决所有冲突。冲突解决后，您可以使用`$ git commit`命令完成合并。使用`$ git rebase --continue`命令恢复暂停的重置基础。

冲突的文本文件由`$ git status –s`命令表示为`UU`。重叠部分标有`<<<<<<<, =======, >>>>>>>`。这些标记的长度可以通过表 9-2 中的`conflict-marker-size`属性进行调整。您必须手动编辑文件，并为每个冲突决定您认为合适的内容。请记住，移除标记`<<<<<<<`、`=======`、`>>>>>>>`并不能解决冲突。即使您删除所有标记并保存文件，它仍然处于`UU`状态。要将文件的状态从`UU`更改为`M_`，您必须暂存文件。这可以通过`$ git add [filename]`命令来完成。

二进制文件也会导致冲突，但是在这种情况下，git 不能将两个不同的二进制文件合并成一个文件。你将会看到一个文件的第一个或第二个版本，这取决于你是否使用了合并或重建基础。冲突的二进制文件表示为`AA`。通过使用`$ git add [filename]`命令暂存文件，可以完全像在文本情况下一样解决冲突。

在文本冲突的情况下，以下四个命令可用于生成四个版本的冲突文件:

```
$ git checkout --ours [filename]
$ git checkout --theirs [filename]
$ git checkout --merge [filename]
$ git checkout --conflict=diff3 [filename]
```

对于二元冲突，只能使用前两个命令。

git 如何决定哪些文件是二进制，哪些是文本？它浏览每个文件的前 8，000 个字节。如果它发现一个空字节，文件被认为是二进制的。否则，该文件被视为文本文件。您也可以使用一个`.gitattributes`文件来详细指定每个路径的类型。您可以将该文件视为在每个模式级别上指定各种文件属性的一种方式。