# 八、额外的 Git 特性

在这一章中，我有一个 Git 特性的可爱组合给你——这些特性我找不到任何地方可以放。它们最终出现在这里的原因可能是，在它们原本适合的地方，我们没有建立正确的心智模型，或者它们与本书的其余内容略有关联。这些功能可能对你的工作有所帮助，但不应该在日常生活中使用。意识到他们的存在可能会让你陷入可怕的境地，而他们正是你需要的。我们将介绍如何使用 Git 二等分来找出具体的提交引入了差异。我们使用 Git 子模块来管理存储库之间的依赖关系。我们将使用 Git 大文件存储或简称 Git LFS。如果你能走到这一步，恭喜你。您已经完成了实用 Git 课程并掌握了基础知识。剩下的就是锦上添花了。

## 吉毕斯

在一个完美的世界中，我们可以在每次提交时运行快速测试，让我们知道我们是否引入了错误，破坏了现有的功能。不幸的是，这似乎是一个乌托邦式的愿景。事实上，我们很少有完美的测试，即使我们有广泛的测试覆盖面，也不能保证没有错误从我们的网络中溜走。它也可以是一个非破坏性的变化，比如一个元素改变了颜色，这很难用有意义的方式进行测试。在这些情况下，我们可以手动恢复更改，以补救不需要的更改。但是这既繁琐又容易出错。此外，这种变化可能有一个有效的理由。因此，能够找到引入变更的提交是很有价值的。

最直接的策略是从处于健康状态的最近提交开始，一次检查一个提交。对于每一次提交，仔细检查并确定是否是提交引入了测试。在某个时刻，我们找出了引入重大变更的提交，并且我们可以恢复该提交。如果幸运的话，我们可以在每次提交中运行测试来验证给定提交的质量。最坏的情况是，我们需要检查好的和坏的提交之间的所有提交，这是一项令人厌倦和艰巨的任务。这种线性策略如图 8-1 所示。可以有一些小的改进，比如从最新的提交开始，如果你认为这是你正在寻找的最近的改变，但是，这可能需要很长时间。

![img/495602_1_En_8_Fig1_HTML.jpg](img/495602_1_En_8_Fig1_HTML.jpg)

图 8-1

以线性方式搜索历史

幸运的是，Git 为我们提供了一种更好的方法来找到罪魁祸首。你可能听说过二分搜索法。二进制是在排序列表中查找元素的一种更好的方法。当我们在时间中搜索时，我们可以将提交历史视为一个排序列表。二分搜索法递归地查看中间的元素，以确定想要的元素是在列表的左半部分还是右半部分。当我们坚持这样做时，它会很快产生想要的元素。对于历史悠久的人来说，这种表演特别有吸引力。线性地遍历 1000 个元素需要很长时间，并且最坏的情况是遍历所有的元素。使用二分搜索法，我们可以保证在最多 11 次迭代后找到该元素。这是一个巨大的差异！图 8-2 显示了在历史中跳跃寻找突破性的变化。

![img/495602_1_En_8_Fig2_HTML.jpg](img/495602_1_En_8_Fig2_HTML.jpg)

图 8-2

像二分搜索法一样穿越历史

跟踪我们在哪里以及承诺调查什么是乏味的。Git 用命令二等分对此进行检测。

Git 二等分的工作原理是将一个提交标记为坏的，一个标记为好的。然后，平分将反复检查我们可以标记为好或坏的提交，平分将继续，直到明确哪个提交是第一个坏提交。

GIT BISECT EXERCISE

在这个练习中，我们将练习二分法。它可以在二分文件夹的 katas 存储库中找到。在本练习中，我们剩下 50 个文件中的 100 个提交和更改。想弄清楚这是什么时候坏的可不是件容易的事！幸运的是，我们有一个脚本可以验证提交是否被破坏，所以我们将使用二等分来浏览历史。

```
$ . setup.sh
<Truncated>

$ git bisect start

```

开始对分之后，我们需要将一个提交标记为好的，一个标记为坏的。这为我们的搜索设置了端点。我们找到我们想要标记为好的标签，而将 HEAD 标记为坏的。

```
$ git tag
initial-commit

$ git bisect good initial-commit

$ git bisect bad
Bisecting: 49 revisions left to test after this (roughly 6 steps)
[9d7c0188ea01453068cab551cd07bc2f52cb4a44] 50

```

现在我们已经标记了搜索的端点，Git 检查出我们需要验证的第一个提交。我们使用练习文件夹中的脚本`test.sh`来验证提交。根据测试结果，我们将提交标记为好或坏，并继续验证 Git 提供给我们的提交。

```
$ ./test.sh
test failed

$ git bisect bad
Bisecting: 24 revisions left to test after this (roughly 5 steps)
[7ff73ce2a82182eaa46e7239e093b976b851c2fc] 25

$ ./test.sh
test failed

$ git bisect bad
Bisecting: 12 revisions left to test after this (roughly 4 steps)
[1bb261b8f8d9549430af7c93e27c54a25abee63d] 12

$ ./test.sh
test passed

$ git bisect good
Bisecting: 6 revisions left to test after this (roughly 3 steps)
[c3b042dd17d10492c94d2544ec36982637efef36] 18

$ ./test.sh
test passed

$ git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[a604e7c7d423c6271925d1f7431cdbaa0c069a5a] 21

$ ./test.sh
test passed

$ git bisect good
Bisecting: 1 revision left to test after this (roughly 1 step)
[878630d3e906eb6e262f58d16b5611c79313ba91] 23

$ ./test.sh
test failed

$ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[819fa50314086a1e031427704e7bbc9419375cfd] 22

$ ./test.sh
test failed

$ git bisect bad
819fa50314086a1e031427704e7bbc9419375cfd is the first bad commit
commit 819fa50314086a1e031427704e7bbc9419375cfd
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Sun Aug 2 21:15:32 2020 +0200

    22

 22.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 22.txt

```

虽然这很乏味，但我们毫不含糊地找到了错误的提交，并且很好地保证了我们需要测试的最大提交量。

幸运的是，因为我们提供了一个测试，所以我们可以使用 git 二分运行更有效地完成这项工作。

```
$ git bisect reset
Previous HEAD position was 819fa50 22
Switched to branch 'master'

$ git bisect start

$ git bisect good initial-commit

$ git bisect bad
Bisecting: 49 revisions left to test after this (roughly 6 steps)
[9d7c0188ea01453068cab551cd07bc2f52cb4a44] 50

```

在 Git 为我们提供初始提交来验证之后，我们将测试脚本传递给二分法，而不是手动完成。

```
$ git bisect run './test.sh'
running ./test.sh
test failed
Bisecting: 24 revisions left to test after this (roughly 5 steps)
[7ff73ce2a82182eaa46e7239e093b976b851c2fc] 25
running ./test.sh
test failed
Bisecting: 12 revisions left to test after this (roughly 4 steps)
[1bb261b8f8d9549430af7c93e27c54a25abee63d] 12
running ./test.sh
test passed
Bisecting: 6 revisions left to test after this (roughly 3 steps)
[c3b042dd17d10492c94d2544ec36982637efef36] 18
running ./test.sh
test passed
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[a604e7c7d423c6271925d1f7431cdbaa0c069a5a] 21
running ./test.sh
test passed
Bisecting: 1 revision left to test after this (roughly 1 step)
[878630d3e906eb6e262f58d16b5611c79313ba91] 23
running ./test.sh
test failed
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[819fa50314086a1e031427704e7bbc9419375cfd] 22
running ./test.sh
test failed
819fa50314086a1e031427704e7bbc9419375cfd is the first bad commit
commit 819fa50314086a1e031427704e7bbc9419375cfd
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Sun Aug 2 21:15:32 2020 +0200

    22

 22.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 22.txt
bisect run success
```

使用 `run`，我们很容易找到违规的提交。在许多情况下，拥有。这个练习展示了我们如何顺利地找出引入给定变更或 bug 的特定提交。

Git 二等分是一个优秀的特性，但是它要求您关心您创建的历史。如果您在一次提交中捆绑了太多更改，那么仍然很难找出是哪个提交的特定部分引入了坏的更改。理想情况下，您将能够恢复错误的提交，因为更改是原子性的。当您没有很多合并和分支级别时，Git 二等分也更容易使用。因此，如果使用 `rebase` 而不是 merges，使用等分会更容易。

## 子模块 Git

开发软件的一个普遍问题是处理依赖性和使用他人的代码。无论这些代码是开源的、公开的还是私有的，如何以可追踪的方式将这些代码放入您的工作空间都是一个挑战。根据您选择的编程语言的生态系统，有一些首选的解决方案。Python 有 `pip` 包，JavaScript `npm`，还有。NET `NuGet` 包，很多语言都有自己的。原生包管理应该是跨代码库共享代码的首选解决方案。在某些情况下，这样的解决方案可能不会出现。例如，C 和 C++没有自带的依赖管理解决方案。在这些场景中，我们可以转向 Git 子模块来跨代码库共享代码。由于 Git 是语言无关的，所以它应该是我们的后备解决方案，而不是默认方案。默认使用 Git 子模块进行依赖管理会导致您错过集成生态系统的好处。

使用 Git 子模块，我们可以添加其内容应该来自不同存储库的文件夹。Git 子模块使用一个名为`.gitmodules` 跟踪子模块的路径。这允许 Git 将该文件夹的内容恢复到我们远程添加的内容。例如，如果我们想将 Git katas 存储库作为依赖项添加到我们的存储库中，我们可以运行命令 `git submodule add git@github.com:eficode-academy/git-katas katas`。运行该命令后，文件夹 `katas` 包含 kata repositorycc 上主分支的内容。如果我们看看`.gitmodules`，看起来如下。

```
$ cat .gitmodules
[submodule "katas"]
        path = katas
        url = git@github.com:eficode-academy/git-katas

Listing 8-1Content of .gitmodules after adding submodule
```

请注意，这与手动将 `katas` 存储库放入另一个 Git repo 中非常不同，这是我们永远不应该做的事情。`.gitmodules`文件允许我们在遥控器的其他克隆中重新建立这种依赖关系。Git 子模块配置存在于`.git/config` 中，但是由于它不能跨远程共享，我们需要初始化子模块，以便在新的克隆上从`.gitmodules`重新创建配置。该初始化或者由`git submodule init`接着由`git submodule update`完成，或者由`git submodule update --init`完成。除非您需要定制子模块位置，否则最好选择后者。`init` 将配置恢复到`.git/config`，而 `update` 将内容检出到该路径。

> **Note**
> 使用子模块的挑战之一是跟踪您当前试图在哪个项目中做出改变。这是外部项目还是内部项目的变更？除了深思熟虑什么样的改变属于哪里，并在交付时集中精力之外，没有其他方法可以帮助我们。

## SUBMODULE EXERCISE

在这个练习中，我们将练习 Git 子模块形。我们展示了如何添加子模块以及向外部和内部存储库交付变更的工作流。子模块卡塔在文件夹`submodules/`的卡塔中。

首先，我们设置练习。

```
cd submodules/
$ ls
README.md  setup.ps1  setup.sh
$ . setup.sh
<Truncated>
$ ls
component  product  remote
```

我们注意到三个文件夹，每个都是一个 Git 存储库。我们有我们正在制造的产品。文件夹 `remote` 表示组件在像 GitHub 这样的存储库管理器中的存在。`component` 文件夹代表子模块开发人员的本地工作文件夹。

我们做的第一件事是将组件添加到我们的产品中。

```
$ cd product/

/product$ ls
product.h

/product$ git submodule add ../remote include
Cloning into '/home/randomsort/repos/git-katas/submodules/exercise/product/include'...
done.
/product$ ls
include  product.h
/product$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   .gitmodules
        new file:   include
```

我们观察到两个路径发生了变化:跟踪子模块的`.gitmodules`文件和添加子模块的路径。

在 `include` 中，模块的内容是存在的。

```
/product$ ls include
component.h
/product$ cd include
/product/include$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

子模块的状态是干净的，即使我们的根存储库是脏的。这是子模块的棘手之处之一。

```
/product/include$ cd ..
/product$ git diff --cached
diff --git a/.gitmodules b/.gitmodules
new file mode 100644
index 0000000..79d5c92
--- /dev/null
+++ b/.gitmodules
@@ -0,0 +1,3 @@
+[submodule "include"]
+       path = include
+       url = ../remote
diff --git a/include b/include
new file mode 160000
index 0000000..3aecaf4
--- /dev/null
+++ b/include
@@ -0,0 +1 @@
+Subproject commit 3aecaf441cca7d98cbec906bf7bf61902fcd41ee
```

除了`+Subproject commit <hash>`行之外，产品存储库中的差异与我们基于上一步的预期相匹配。

```
/product$ cat .gitmodules
[submodule "include"]
        path = include
        url = ../remote
```

然而，当我们查看`.gitmodules`文件时，没有任何信息让我们知道我们将哪个提交添加到了我们的产品存储库中。这是因为 Git 将对象引用直接存储在内部数据库中，作为树对象中的提交列表。我们将在下一章介绍提交是如何构造的以及树是什么样子的。

现在，我们将我们的变更提交给产品存储库，也就是说，添加子模块。

```
/product$ git commit -m "Add component"
[master f7a101d] Add component
 2 files changed, 4 insertions(+)
 create mode 100644 .gitmodules
 create mode 160000 include
/product$ cd ..
```

让我们继续，在远程子模块内部创建一个更改。由于子模块本身是一个完全普通的 Git 存储库，这里没有什么新的东西。

```
$ cd component
/component$ ls
component.h
/component$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
/component$ echo "important change" > file
/component$ git add file
/component$ git commit -m "important change"
[master 19451c0] important change
 1 file changed, 1 insertion(+)
 create mode 100644 file
/component$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
/component$ git push
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 298 bytes | 149.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To /home/randomsort/repos/git-katas/submodules/exercise/remote
   3aecaf4..19451c0  master -> master
/component$ cd ..
```

我们发布了对遥控器的更改。让我们从产品的角度来看看它是怎样的。

```
$ cd product
/product$ git status
On branch master
nothing to commit, working tree clean
```

我们的主分支是干净的，所以我们没有检测到子模块的变化。

```
/product$ git submodule foreach 'git status'
Entering 'include'
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

即使在那里浏览子模块和运行状态对我们也没有帮助。我们需要进入子模块。

```
/product$ cd include
/product/include$ git pull
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (3/3), done.
From /home/randomsort/repos/git-katas/submodules/exercise/remote
   3aecaf4..19451c0  master     -> origin/master
Updating 3aecaf4..19451c0
Fast-forward
 file | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 file
/product/include$ ls
component.h  file
```

虽然这是可行的，并且我们可以使用`git submodule foreach`来迭代我们的每一个库，但是我们在产品中引入什么样的变化变得不那么透明了。

```
/product/include$ cd ..
/product$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   include (new commits)

no changes added to commit (use "git add" and/or "git commit -a")
```

更新子模块后，我们可以看到，从产品的有利位置来看，有一个变化。使用`git diff`，我们可以看到从跟踪一个提交到另一个提交的变化。我们将这一变化应用到我们产品中。

```
/product$ git diff
diff --git a/include b/include
index 3aecaf4..19451c0 160000
--- a/include
+++ b/include
@@ -1 +1 @@
-Subproject commit 3aecaf441cca7d98cbec906bf7bf61902fcd41ee
+Subproject commit 19451c07652a282a71eeb7d953d9d807c66284a8

/product$ git add .
/product$ git commit -m "Update include"
[master ebb028e] Update include
 1 file changed, 1 insertion(+), 1 deletion(-)
```

有了这样更新的产品，我们可以利用将子模块作为适当的 Git 存储库嵌入到产品中的优势。这是一个强大的特性，因为我们可以在使用它的产品环境中开发我们的子模块。它的缺点是，当您在哪个存储库中工作时变得更加难以辨别，并且如果一个子模块在多个产品中使用，那么在单个特定产品的上下文中进行开发可能不是一个好主意。

我们已经从嵌入在我们产品中的 Git 存储库中交付了一个子模块的变更。接下来，我们从 `product` 文件夹中克隆第二个产品，以显示如果您不添加子模块，而是克隆一个已经使用子模块的存储库时的外观。

```
/product/include$ cd ..
/product$ cd ..
$ git clone product product_alpha
Cloning into 'product_alpha'...
done.

$ cd product_alpha/
/product_alpha$ ls
include  product.h
/product_alpha$ ls include/
```

在我们新克隆的存储库中，存在 `include` 文件夹，但是它是空的。下面的日志语句显示了我们确实在项目存储库上有最新的提交。所以问题一定出在子模块本身。

```
/product_alpha$ git log
commit ebb028e42833ba80df82f1694257e646d26436d1 (HEAD -> master, origin/master, origin/HEAD)
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Tue Aug 4 20:57:06 2020 +0200

    Update include

commit f7a101df8286b36cd2abee11cd878306c5b89a7b
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Tue Aug 4 20:50:24 2020 +0200

    Add component

commit 53e5bf7ed2455e9aa578ff1f9a7bdd7a09eb4c21
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Tue Aug 4 20:47:44 2020 +0200

    Touch product header
```

在使用子模块克隆存储库之后，我们首先需要初始化子模块。需要初始化才能正确填充本地存储库配置。

```
/product_alpha$ git submodule init
Submodule 'include' (/home/randomsort/repos/git-katas/submodules/exercise/remote) registered for path 'include'
/product_alpha$ ls include
```

仍然令人沮丧的空 `include` 目录告诉我们，仅仅初始化子模块是不够的。我们使用 `update` 来检查相关路径的子模块。

```
/product_alpha$ git submodule update
Cloning into '/home/randomsort/repos/git-katas/submodules/exercise/product_alpha/include'...
done.
Submodule path 'include': checked out '19451c07652a282a71eeb7d953d9d807c66284a8'
/product_alpha$ ls include
component.h  file
```

所以我们没有得到子模块的最新变化，因为我们有 `file` 而不是 `file.txt`。

```
/product_alpha$ cd ..
$ cd product
/product$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   include (new commits)

no changes added to commit (use "git add" and/or "git commit -a")
```

正如我们所看到的，仅仅因为我们在产品的上下文中对子模块进行了更改，并不能保证产品反映了这种更改。这个陷阱是使用子模块的另一个警告。拥有其他版本控制系统(比如 ClearCase)经验的人可能会有一种直觉，我们可以跨多个存储库原子地交付单个变更，但是这在 Git 中是不可能的。虽然可能感觉不像，但是子模块和使用子模块的产品中的变化是完全独立的，不能作为一个事务来完成。

因此，让我们将变更提交给产品存储库中的子模块版本。

```
/product$ git add .
/product$ git commit -m "update submodule"
[master 6102bac] update submodule
 1 file changed, 1 insertion(+), 1 deletion(-)
/product$ cd ..
$ cd product_alpha/
/product_alpha$ git submodule update
/product_alpha$ git pull
remote: Counting objects: 2, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 2 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (2/2), done.
From /home/randomsort/repos/git-katas/submodules/exercise/product
   ebb028e..6102bac  master     -> origin/master
Updating ebb028e..6102bac
Fast-forward
 include | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
/product_alpha$ ls include
component.h  file
/product_alpha$ git submodule update
Submodule path 'include': checked out 'd9ba3247bb58bfc4f36ed3d6fa60781b0b32a5e1'
/product_alpha$ ls include/
component.h  file.txt
```

这里，我们再次注意到从子模块获得变更的两步方法。首先，我们更新对子模块的引用，然后我们让本地路径反映子模块在该引用处的内容。

本练习指导您使用子模块。正如您所看到的，这个工具非常容易使用。子模块的困难来自非平凡的使用，在这种情况下很难跟踪正在发生的事情。

这一节已经介绍了 Git 子模块，所以您现在应该对它们的工作方式以及可以用它们做什么有所了解。如果您正在使用的框架有可用的工具，我仍然推荐使用原生依赖管理工具。

## Git 大文件存储

Git 擅长管理文本文件，这是 Git 不太适合存储二进制文件的礼貌说法。特别是大型二进制资产，要缴纳 Git 税。这是由 Git 的离线功能造成的，Git 的分布式特性将所有版本放在我们的每个克隆中。这会导致大量的带宽和存储使用，这可能会使 Git 运行缓慢。

当人们想在 Git 中存储二进制资产时，我的第一反应是告诉他们不要这样做。在一般情况下，在 Git 中存储二进制资产是一种变通方法，而不是真正的解决方案。适当的工件管理策略和二进制存储库管理器，比如 JFrog Artifactory 或 Sonatype Nexus，通常是最好的解决方案。在某些情况下，将二进制资产保存在 Git 中是有用的，如果有必要，在我看来，唯一正确的方法是使用 Git LFS。使用 Git LFS 的工作流程的主要成本是你不再能真正离线工作。根据连接性和二进制资产的大小，这是一个比五年或十年前更小的问题。

如今，大多数安装程序都捆绑了 Git LFS。你可以用命令`git lfs`测试你是否安装了它。如果它不出错，你的电脑上就有了 Git LFS。如果缺少 Git LFS，可以从 [`https://git-lfs.github.com/`](https://git-lfs.github.com/) 下载安装。

### 履行

虽然对日常用户来说是不可见的，但我相信理解 Git LFS 实现的形状有助于直觉地判断你的工作流的哪些部分将从非 Git LFS 工作流中发生根本的变化。Git LFS 使用了我们之前讨论过的一些特性，即过滤器和 Git 属性。

Git LFS 使用 Git 属性来跟踪哪些路径应该通过 LFS 来处理，而不是 Git 的普通持久性模型。过滤器用于用来自 Git LFS 的读写操作替代普通 Git 的读写操作。

为了能够使用 Git LFS，您正在使用的存储库管理器需要支持它。大型 Git 存储库管理器支持开箱即用的 Git LFS。有些人需要二级存储来存放大文件，而有些人能够独立维护这些文件。请查阅特定存储库管理器的文档。

当您使用 Git LFS 跟踪路径时，会发生的情况是，它不会将完整的二进制对象写入存储库，而是写入一个空的虚拟文件。当提交被推送时，它不是直接被推送到存储库，而是被卸载到由中央主机上的存储库配置所定义的辅助存储。当您签出一个被跟踪的路径时，Git LFS 会在必要时从二级存储中下载该文件，然后将该文件签出到给定的路径。除了在切换到以前未签出的版本时无法在脱机模式下工作之外，这将完全透明地运行。图 8-3 显示了该工作流程。

![img/495602_1_En_8_Fig3_HTML.jpg](img/495602_1_En_8_Fig3_HTML.jpg)

图 8-3

Git LFS 流显示在推送期间上传到二级存储，在结帐期间下载

因此，Git 不会在获取时检索所有对象的所有提交，而是在给定的签出需要之前不获取某些对象。

### 用 Git LFS 跟踪文件

在这一节中，我们将介绍如何使用添加到 Git LFS 中的新文件。稍后，我们将介绍如何从您的存储库中移除大型资产，并将它们转移到 Git LFS。最初，我们需要运行命令`git lfs install`来初始化`git lfs`。每个本地存储库只应执行一次。完成这些之后，我们可以使用`git lfs track path`向 track 添加路径。这将在`.gitattributes`文件，带有相关属性。通常，我们想要跟踪路径的模式，而不是具体的路径。这消除了我们显式添加我们想要单独跟踪 LFS 的所有二进制资产的需要。所以我们宁愿用`git lfs track *.iso` than `git lfs track image.iso`

运行`git lfs track *.iso`命令后。`.gitattributes`文件应该包含以下内容:

```
*.iso filter=lfs diff=lfs merge=lfs -text
```

这意味着无论何时有人向我们的库添加 ISO，它都会被 Git LFS 处理。假设您的遥控器支持 Git LFS，这就是您需要做的全部工作。

正如我们前面所提到的，提交是不可变的，所以这并没有清除之前添加到存储库中的二进制资产。我们将在下一节中介绍如何找到它们并清理它们。

### 你去吧

感觉使用您的一个存储库很笨拙是很常见的。通常，我们甚至知道是什么让存储库工作起来很麻烦。但是，如果我们要做一项巨大的事业，比如清理我们的仓库，我们不应该凭直觉去做，我们应该基于数据库去做。幸运的是，有免费的工具可以帮助我们调查我们的存储库。一个这样的工具是`git-sizer` [`https://github.com/github/git-sizer`](https://github.com/github/git-sizer) 。`git-sizer`允许我们分析存储库并报告大 git 存储库的常见问题。清单 8-2 显示了分析 DevOpsDays 资产存储库的快照。尽管它主要包含二进制资产，这是存储库太大的一个常见原因，Git sizer 只报告了一个有问题的资产。这表明，如果操作得当，Git 可以明智地用于资产。DevOpsDays web 团队还将二进制资产从代码库中分离出来，以便于使用。

```
/pg-lfs$ ~/git-sizer

Processing blobs: 5
Processing trees: 4
Processing commits: 4
Matching commits to trees: 4
Processing annotated tags: 0
Processing references: 3
| Name                         | Value     | Level of concern               |
| ---------------------------- | --------- | ------------------------------ |
| Biggest objects              |           |                                |
| * Blobs                      |           |                                |
|   * Maximum size         [1] |  81.6 MiB | ********                       |

[1]  6660801deb787c5d0fa941801c73dd573381c4c6 (refs/heads/master:alpine-rpi-3.12.0-armv7.tar.gz)

Listing 8-2Report from Git sizer
```

这个报告对于确定我们是否可以处理存储库的特定方面是很有用的。`git-sizer`存储库的 README 包含一些针对不同 git 存储库大小问题的补救措施。在我们的例子中，我们正在寻找有问题的二进制资产，现在我们知道如何使用`git-sizer`来定位它们，我们继续使用 BFG 回购清理器将这些文件移动到 Git LFS。

### 将存储库转换为 Git LFS

现在，我们可以检测到已经存在于我们的存储库中的有问题的文件，我们准备清理存储库，并使它在我们的工作流中更加有效。

我们可以使用 BFG 回购清除不需要的文件从我们的历史。这些不需要的数据可能是我们不希望在历史中出现的敏感信息，或者是我们不应该添加的更常见的二进制资产，或者是随着时间的推移变得有问题的二进制资产。

Caution

我们现在正进入潜在的危险地带。只要我们小心，这些操作应该是安全的，但是可能会发生潜在的破坏性的、不可恢复的情况。然而，如果我们深思熟虑，谨慎行事，我们可以避免任何意外事件。

我们可以使用 Git LFS 重写我们的历史，并添加有问题的路径到 Git LFS。

CONVERT TO LFS

这个练习包括从 GitHub 派生一个存储库并在其中工作，所以在您的终端上完成它，无论您将存储库放在哪里。首先转到 [`https://github.com/randomsort/practical-git-lfs`](https://github.com/randomsort/practical-git-lfs) 并为您的帐户创建一个该存储库的分支。在本练习中，我从分叉`pg-lfs`开始工作。注意，这个练习需要一个支持 Git LFS 的遥控器。GitHub 可以做到这一点，但是你可能需要在你的设置页面上启用它。

首先，在本练习中，我克隆了我工作的存储库。将 URL 替换为您的个人分叉。

# Git LFS 迁移实践

从打印的终端输出来看，这并不明显，但是这花费了很长很长的时间，我们知道这会扼杀开发人员的生产力和积极性。所以我们看看能不能找到问题。

```
$ git clone git@github.com:randomsort/pg-lfs
Cloning into 'pg-lfs'...
remote: Enumerating objects: 13, done.
remote: Total 13 (delta 0), reused 0 (delta 0), pack-reused 13
Receiving objects: 100% (13/13), 81.64 MiB | 11.28 MiB/s, done.
Resolving deltas: 100% (2/2), done.
```

我们注意到有一个 large 文件，而且 Git 文件夹与这么小的存储库相比是很大的。我们运行`git-sizer`来找出是否有任何问题。

```
$ cd pg-lfs
/pg-lfs$ ls
LICENSE  README.md  alpine-rpi-3.12.0-armv7.tar.gz
```

```
/pg-lfs$ du -s -h .git
82M     .git
/pg-lfs$ ~/git-sizer

Processing blobs: 5
Processing trees: 4
Processing commits: 4
Matching commits to trees: 4
Processing annotated tags: 0
Processing references: 3
| Name                         | Value     | Level of concern               |
| ---------------------------- | --------- | ------------------------------ |
| Biggest objects              |           |                                |
| * Blobs                      |           |                                |
|   * Maximum size         [1] |  81.6 MiB | ********                       |

[1]  6660801deb787c5d0fa941801c73dd573381c4c6 (refs/heads/master:alpine-rpi-3.12.0-armv7.tar.gz)
```

从`git-sizer`的输出中，我们看到至少有一个`tar.gz`文件有问题。我们决定将`tar.gz`文件存储在 Git LFS 中，而不是直接存储在 Git 仓库中。为此，我们可以使用`git lfs migrate`工具。我们传递希望 Git LFS 处理的模式和引用。

```
/pg-lfs$ git lfs migrate import --include="*.tar.gz" --include-ref=master
migrate: Sorting commits: ..., done
migrate: Rewriting commits: 100% (4/4), done
  master        9a3d24f44a28e5f514633b834afbe6022062febe -> 873439a4869e29b388027465e2a488d68c977df2
migrate: Updating refs: ..., done
migrate: checkout: ..., done
/pg-lfs$ git status
On branch master
Your branch and 'origin/master' have diverged,
and have 4 and 4 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)

nothing to commit, working tree clean
```

Git 状态告诉我们，我们有所有不同的提交，我们的工作目录是干净的。在这个场景中，这表明我们与我们的远程没有共同的提交。

```
/pg-lfs$ ls -al
total 4
drwxrwxrwx 1 randomsort randomsort  512 Aug  4 22:06 .
drwxrwxrwx 1 randomsort randomsort  512 Aug  4 22:03 ..
drwxrwxrwx 1 randomsort randomsort  512 Aug  4 22:06 .git
-rw-rw-rw- 1 randomsort randomsort   45 Aug  4 22:06 .gitattributes
-rw-rw-rw- 1 randomsort randomsort 1080 Aug  4 22:03 LICENSE
-rw-rw-rw- 1 randomsort randomsort  287 Aug  4 22:03 README.md
-rw-rw-rw- 1 randomsort randomsort  133 Aug  4 22:06 alpine-rpi-3.12.0-armv7.tar.gz
randomsort@DESKTOP-3196DO6:~/repos/lfs2$ cat .gitattributes
*.tar.gz filter=lfs diff=lfs merge=lfs -text
```

Git LFS 迁移为`.gitattributes`添加了正确的条目，具有追溯性。我们对存储库的状态感到满意，并将其推送到远程。

```
/pg-lfs$ git push --force
Counting objects: 14, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (14/14), 2.34 KiB | 2.34 MiB/s, done.
Total 14 (delta 3), reused 14 (delta 3)
remote: Resolving deltas: 100% (3/3), done.
remote: This repository moved. Please use the new location:
remote:   git@github.com:RandomSort/pg-lfs.git
To github.com:randomsort/pg-lfs
 + 9a3d24f...873439a master -> master (forced update)
```

强制推进不应该从容不迫地进行，如前所述，我们应该使用`--force-with-lease`，但这在这种情况下不起作用，因为我们没有共同的历史。在推送到遥控器后，我们克隆到一个单独的位置，看看是否节省了空间。

```
/pg-lfs$ cd ..
$ git clone git@github.com:randomsort/pg-lfs lfs2
Cloning into 'lfs2'...
remote: Enumerating objects: 10, done.
remote: Counting objects: 100% (10/10), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 14 (delta 3), reused 10 (delta 3), pack-reused 4
Receiving objects: 100% (14/14), done.
Resolving deltas: 100% (3/3), done.
$ cd lfs2
/lfs2$ du -s -h .git
48K     .git
/lfs2$ ls
LICENSE  README.md  alpine-rpi-3.12.0-armv7.tar.gz
```

尽管我们的工作空间看起来是一样的，但是我们的 Git 存储库只是它的一小部分。48K 与 82M 相比，这是一个我们不经历就无法理解的差异。这将对开发人员的生活质量产生影响，并对自动化产生影响。

记得删除你的 fork，这样就不会占用 GitHub 不必要的资源:)。

这个练习展示了，如果在大小方面对您不利，那么将存储库的一部分切掉是多么容易。

## 去吧卡塔

为了支持本章的学习目标，请完成以下表格:

*   把…分为两个部分

*   子模块

## 摘要

在这一章中，我们学习了如何使用子模块管理依赖关系，如何使用 Git 二等分有效地发现错误的变更集，以及如何使用 Git LFS 从我们的存储库中删除有问题的资产。

我真诚地希望这些都不会对你的日常工作有所帮助，因为它们只是一些小例子。但是现在您意识到了是否需要这些专门的 Git 特性。