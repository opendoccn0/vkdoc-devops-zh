# 创建一个简单的容器框架

在前面的章节中，你学习了容器框架的重要构建模块：命名空间、cgroups 和分层文件系统。在本章中，你将通过构建自己的简单容器框架，了解这些构建模块如何组成容器框架。

既然我们已经涵盖了构成容器的基本知识，是时候看看如何编写你自己的简单容器了。在本章结束时，你将使用命名空间隔离创建出你自己的简单容器。

让我们开始吧。

我已经在本章中出现的命令上进行了测试，测试环境为运行 Linux Kernel 5.0.0-13 的 Ubuntu 19.04。

## UTS 命名空间

我们探索的第一个命令叫做 `unshare`。这个命令允许你从宿主机中解除一组命名空间的共享。我们将进入一个新的 `uts` 命名空间，并更改该命名空间内的主机名：

```
root@osboxes:~# unshare -u /bin/bash
root@osboxes:~# hostname test
root@osboxes:~# hostname
test
root@osboxes:~# exit
exit
root@osboxes:~# hostname
osboxes
```

进入 UTS 命名空间后，我们将主机名改为 `test`，这正是在该命名空间内反映出来的结果。当我们退出并重新进入 `host` 命名空间时，就会恢复为宿主机的主机名。

命令 `unshare -u /bin/bash` 创建了 `uts` 命名空间，并在该命名空间内执行我们的进程（`/bin/bash`）。请注意，如果在进入命名空间后不更改主机名，我们得到的仍然是宿主机的主机名。这并不理想，因为我们需要一种方法，在命名空间内执行程序之前就设置好主机名。

这正是我们接下来要探索的地方：使用 Go（也称作 Golang）编写一个容器，并在容器内启动进程之前设置好命名空间。Golang 是目前最常用的系统编程语言之一。它被用于创建像 Docker 这样的容器运行时，以及像 Swarm 和 Kubernetes 这样的容器编排引擎。除此之外，它还被用于各种其他系统编程场景。在深入阅读本章的代码之前，最好对 Golang 有相当程度的了解。

当然，用 Go 编写容器首先需要在你的虚拟机或工作机器上安装 Golang，具体步骤如下所述。（关于 Golang 下载和安装的完整说明，请访问 [`https://go.dev/doc/install`](https://go.dev/doc/install)。）

### 安装 Golang

以下是快速安装 Golang 的命令：

```
root@osboxes:~# wget https://go.dev/dl/go1.20.6.linux-amd64.tar.gz
root@osboxes:~# tar -C /usr/local -xzf go1.20.6.linux-amd64.tar.gz
```

你可以将以下行添加到 `/root/.profile` 文件中，以便将 Golang 二进制文件添加到系统的 `PATH` 变量中：

```
root@osboxes:~# export PATH=$PATH:/usr/local/go/bin
```

然后在终端中运行这个命令：

```
root@osboxes:~# source ~/.profile
```

要检查 Go（Golang）是否安装成功，可以运行以下命令：

```
root@osboxes:~# go version
```

如果安装成功，你应该会看到类似下面的输出：

![](img/500466_2_En_6_Figa_HTML.jpg)

包含两行的输出：root at instance-1 colon forward slash home forward slash jain underscore s m hash go version 以及 go version gol.20.6 linux forward slash a m d 64。

现在，我们将构建一个仅包含命名空间的容器，然后逐步修改程序，添加更多功能，比如 shell 支持、`rootfs`、网络和 cgroups。

### 构建一个包含命名空间的容器

在构建容器之前，我们先简要回顾一下 Linux 命名空间。命名空间位于 Linux 内核中，类似于沙盒，用于隔离内核资源，例如文件系统、进程树、消息队列和信号量，以及网络组件（如设备、套接字和路由规则）。

命名空间将进程隔离在自己的执行沙盒中，使它们与不同命名空间中的其他进程完全隔离运行。

这里介绍六种命名空间，分别是 PID、Mount、UTS、Network、IPC 和 User 命名空间：

- **PID**：PID 命名空间内的进程拥有不同的进程树。它们有一个 PID 为 1 的 `init` 进程。

- **Mount**：此命名空间控制进程能够看到的挂载点。如果进程位于某个命名空间内，它只能看到该命名空间内的挂载点。

- **UTS**：这允许进程看到与实际的全局命名空间不同的命名空间。

- **Network**：此命名空间在命名空间内提供不同的网络视图。诸如端口、iptables 等网络结构的作用域仅限于该命名空间内。

- **IPC**：此命名空间将进程间通信结构（如管道）限制在特定的命名空间内。

- **User**：此命名空间允许在命名空间内拥有独立的用户和组视图。

我们这里不讨论 cgroup 命名空间，它（如第 3 章所述）也允许将 cgroups 限定在它们自己的命名空间内。

现在，让我们亲自动手，创建一个名为 `myuts.go` 的 Go 类。复制以下代码片段，并使用 `go build myuts.go` 来获取 `myuts` 二进制文件。同时以 root 用户身份执行 `myuts` 二进制文件。

```go
package main
import (
"fmt"
"os"
"os/exec"
"syscall"
)
func main() {
cmd := exec.Command("/bin/bash")
// 下面的语句涉及所创建进程 (cmd) 的输入、输出和错误流
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
// 设置一个环境变量
cmd.Env = []string{"name=shashank"}
// 下面的命令为进程创建一个 UTS 命名空间
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWUTS,
}
if err := cmd.Run(); err != nil {
fmt.Printf("运行 /bin/bash 命令时出错 - %s\n", err)
os.Exit(1)
}
}
```

这是一个简单的 Go 程序，它执行一个 shell，为进程设置 I/O 流，然后设置一个 `env` 变量。接着，它使用以下命令来创建 UTS 命名空间：

```go
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWUTS,
}
```

然后传递 `CLONE` 标志（在此例中，我们只传递 UTS 作为 Clone 标志）。这些 clone 标志控制为进程创建哪些命名空间。

之后，我们构建并运行这个 Golang 进程。我们可以通过使用 `proc` 文件系统并检查 `proc/<<pid>>/ns` 来查看新的命名空间是否已创建：

```
root@osboxes:~/book_prep# ls -li /proc/self/ns/uts
15738 lrwxrwxrwx 1 root root 0 Jul 13 15:53 /proc/self/ns/uts -> 'uts:[4026531838]'
root@osboxes:~/book_prep# ./myuts
root@osboxes:/root/book_prep# ls -li /proc/self/ns/uts
17043 lrwxrwxrwx 1 root root 0 Jul 13 16:06 /proc/self/ns/uts -> 'uts:[4026532325]'
root@osboxes:/root/book_prep#exit
```

首先，我们打印宿主机的命名空间，然后打印我们当前所在容器的命名空间。

可以看到，`uts` 命名空间是不同的。

## 添加更多命名空间

现在你已经知道如何创建 UTS 命名空间，本节将演示如何添加更多命名空间。

首先，我们添加更多克隆标志，以便为我们正在创建的容器创建更多命名空间：

```
package main
import (
"fmt"
"os"
"os/exec"
"syscall"
)
func main() {
cmd := exec.Command("/bin/bash")
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
cmd.Env = []string{"name=shashank"}
//下面的命令创建了 UTS、PID、IPC、NETWORK 和 USER 命名空间
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWNS |
syscall.CLONE_NEWUTS |
syscall.CLONE_NEWIPC |
syscall.CLONE_NEWPID |
syscall.CLONE_NEWNET |
syscall.CLONE_NEWUSER,
}
if err := cmd.Run(); err != nil {
fmt.Printf("Error running the /bin/bash command - %s\n", err)
os.Exit(1)
}
}
```

在上面的代码中，我们通过克隆标志添加了更多的命名空间。我们按如下方式构建并运行程序：

```
root@osboxes:~/book_prep# ./myuts
nobody@osboxes:/root/book_prep$ ls -li /proc/self/ns/ total 0
17488 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 cgroup -> 'cgroup:[4026531835]'
17483 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 ipc -> 'ipc:[4026532335]'
17487 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 mnt -> 'mnt:[4026532333]'
17481 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 net -> 'net:[4026532338]'
17484 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 pid -> 'pid:[4026532336]'
17485 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 pid_for_children -> 'pid:[4026532336]'
17489 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 time -> 'time:[4026531834]'
17490 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 time_for_children -> 'time:[4026531834]'
17486 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 user -> 'user:[4026532325]'
17482 lrwxrwxrwx 1 nobody nogroup 0 Jul 14 16:10 uts -> 'uts:[4026532334]'
```

我们看到了这个容器所属的命名空间。现在可以看到所有权属于 `nobody`。这是因为我们同时也将用户命名空间作为一个克隆标志使用了。容器现在位于一个新的用户命名空间内。用户命名空间要求我们将命名空间内的用户映射到宿主机。由于我们尚未进行任何操作，所以仍然看到用户是 `nobody`。

现在我们向代码中添加用户映射：

```
package main
import (
"fmt"
"os"
"os/exec"
"syscall"
)
func main() {
cmd := exec.Command("/bin/bash")
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
cmd.Env = []string{"name=shashank"}
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWNS |
syscall.CLONE_NEWUTS |
syscall.CLONE_NEWIPC |
syscall.CLONE_NEWPID |
syscall.CLONE_NEWNET |
syscall.CLONE_NEWUSER,
UidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID:      os.Getuid(),
Size:        1,
},
},
GidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID:      os.Getgid(),
Size:        1,
},
},
}
if err := cmd.Run(); err != nil {
fmt.Printf("Error running the /bin/bash command - %s\n", err)
os.Exit(1)
}
}
```

可以看到我们添加了 `UidMappings` 和 `GidMappings`。我们有一个名为 `ContainerID` 的字段，并将其设置为 `0`。这意味着我们将容器内的 `uid` 和 `gid 0` 映射为启动该进程的用户所对应的 `uid` 和 `gid`。

关于用户命名空间，有一个有趣的方面我想提一下：你不需要成为宿主机上的 root 用户就能创建用户命名空间。这提供了一种无需成为机器 root 用户即可创建命名空间乃至容器的方法，这在安全性上是一大优势，因为向进程授予 root 访问权限可能存在风险。如果程序以 root 身份启动，这些程序一旦被攻破，攻击者就能获得 root 权限，从而导致整台机器沦陷。

从技术上讲，你可以以非 root 用户在宿主机上创建一个用户命名空间，然后在该用户命名空间内创建其他命名空间。请注意，如果没有用户命名空间，启动所有其他命名空间都需要 root 访问权限。

如果我们来看前面的例子，当我们同时传递所有标志时，系统首先创建一个用户命名空间，然后将所有其他命名空间放置在该用户命名空间内。

我无法在此完整地讲解用户命名空间这个主题，但对于好奇的读者来说，这是一个值得探索的有趣领域。我可以立即提及的一个方面是 Docker 构建，在此过程中我们需要 root 权限才能在容器内构建镜像。这是必要的，原因有很多，例如我们需要在容器内挂载某些分层文件系统，而创建新的挂载点需要 root 权限。

同样的情况也适用于设置虚拟网络设备，例如用于将容器连接到宿主机的虚拟以太网（`veth`）对。话虽如此，在*无根*（rootless）容器领域已经取得了一些进展，这些容器允许开发者在不使用 root 权限的情况下运行容器。如果你想更详细地了解这个主题，请查看以下资料：[`https://rootlesscontaine.rs/`](https://rootlesscontaine.rs/) 和 [`https://github.com/rootless-containers`](https://github.com/rootless-containers)。

到目前为止，我们已经实现的是能够在一组命名空间内启动一个进程。但我们肯定还需要更多，包括在启动容器之前初始化这些命名空间的方法。

回到我们创建的程序。让我们构建并运行它：

```
root@osboxes:~/book_prep# ./myuts
root@osboxes:/root/book_prep# whoami
root
root@osboxes:/root/book_prep# id
uid=0(root) gid=0(root) groups=0(root)
```

现在我们看到容器内的用户是 root 用户。

程序会检查第一个参数。如果第一个命令是 `run`，那么程序会执行 `/proc/self/exe`，这实际上就是“执行自身”（`/proc/self/exe` 是调用者自身二进制镜像的一个副本）。

你可能会想，为什么我们需要执行 `/proc/self/exe`。当我们执行这个命令时，它会使用一些参数启动相同的二进制文件（在我们的例子中，我们将 `fork` 作为参数传递给它）。一旦我们进入不同的命名空间，在容器内启动进程之前，我们需要对这些命名空间进行一些设置，例如设置主机名。

执行 `/proc/self/exe` 让我们有机会像这样设置命名空间：

1. 设置主机名。

2. 在挂载命名空间内，我们执行 `pivot root` 操作，这允许我们切换根文件系统。它通过将旧的根目录复制到其他目录，并将新路径设置为新的根目录来实现这一点。这个 `pivot root` 操作必须在挂载命名空间内部完成，因为我们不希望将 `rootfs` 移出宿主机。同时我们还要挂载 `proc` 文件系统。这样做是因为挂载命名空间会继承宿主机的 `proc`，而我们需要在挂载命名空间内挂载一个新的 `proc`。

3. 一旦命名空间初始化并设置完毕，我们调用容器进程（在本例中是 shell）。

运行此程序会将 shell 启动到一个沙箱中，该沙箱受到 `proc` 挂载和 `uts` 命名空间的约束。

现在我们的工作是在容器内启动进程之前初始化命名空间。在接下来的示例中，我们将在 `uts` 命名空间中设置一个不同的主机名。在下面的代码中，我们进行必要的修改。

我们有一个名为 `parent` 的函数，它执行以下操作：

1. 克隆命名空间。

2. 通过 `/proc/self/exe` 再次启动同一个进程，并将 `child` 作为参数传递。

现在进程被再次调用。`main` 函数中的检查会触发 `child` 函数的调用。现在你可以看到我们克隆了命名空间。我们现在要做的就是在 `uts` 命名空间内将主机名更改为 `myhost`。完成后，我们调用作为命令行参数传递的二进制文件（在本例中是 `/bin/bash`）。

## 在容器内启动 Shell 程序

前面几节介绍了如何创建不同的 Linux 命名空间。本节将说明如何进入这些命名空间。通过在这些命名空间内启动一个程序/进程，即可进入命名空间的限制环境。以下程序将在这些命名空间内启动一个 shell 程序。

```go
package main
import (
"fmt"
"os"
"os/exec"
"syscall"
)
func main() {
switch os.Args[1] {
case "parent":
parent()
case "child":
child()
default:
panic("help")
}
}
// 主程序中调用的父函数，用于设置所需的命名空间
func parent() {
cmd := exec.Command("/proc/self/exe",
append([]string{"child"}, os.Args[2:]...)...)
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
cmd.Env = []string{"name=shashank"}
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWNS |
syscall.CLONE_NEWUTS |
syscall.CLONE_NEWIPC |
syscall.CLONE_NEWPID |
syscall.CLONE_NEWNET |
syscall.CLONE_NEWUSER,
UidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID: os.Getuid(),
Size: 1,
},
},
GidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID: os.Getgid(),
Size: 1,
},
},
}
must(cmd.Run())
}
// 这是子进程，它是父程序自身的一个副本
func child () {
cmd := exec.Command(os.Args[2], os.Args[3:]...)
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
// 下面的命令将主机名设置为 myhost。此处旨在演示 UTS 命名空间的使用
must(syscall.Sethostname([]byte("myhost")))
// 该命令执行作为程序参数传入的 shell
must(cmd.Run())
}
func must(err error) {
if err != nil {
fmt.Printf("Error - %s\n", err)
}
}
```

执行该程序后，我们可以在新的命名空间中启动二进制文件（注意主机名已设置为 `myhost`）：

```bash
root@osboxes:~/book_prep# ./myuts parent /bin/bash
root@myhost:/root/book_prep# hostname
myhost
root@myhost:/root/book_prep#
```

在介绍完 `uts` 命名空间之后，是时候进行更深入的探索了。我们现在着手初始化挂载命名空间。

这里需要理解的一点是，挂载命名空间会继承宿主机上的所有挂载点。因此，我们需要一种机制来清除这些挂载点，并且只让属于该挂载命名空间的挂载点在该命名空间内可见。

在进一步讨论之前，我们需要从概念上理解 `pivot_root` 系统调用。这个系统调用允许我们改变进程的根文件系统。它会将旧的根目录挂载到其他目录下（在以下示例中，作者使用了 `pivot_root` 目录来挂载旧的根目录），并将新目录挂载到 `/` 上。这使我们能够清除命名空间内所有来自宿主机的挂载点。

同样，我们需要在调用 `pivot_root` 之前，先进入挂载命名空间。由于我们已经通过 `/proc/self/exe` 技术建立了一个命名空间初始化的钩子，因此需要引入一个 `pivot root` 机制。

### 提供根文件系统

我们将使用来自 busybox（`rootfs` tar 文件）的 `rootfs`，你可以从以下地址下载：

[`https://github.com/ericchiang/containers-from-scratch/releases/download/v0.1.0/rootfs.tar.gz`](https://github.com/ericchiang/containers-from-scratch/releases/download/v0.1.0/rootfs.tar.gz)

下载 `rootfs.tar.gz` 后，将其解压到系统中的 `/root/book_prep/rootfs` 目录下。在本文代码中，该位置即为 `rootfs` 的位置。如图 6-1 所示，在你的系统中，`/root/book_prep/rootfs` 的内容应该看起来相同。

![](img/500466_2_En_6_Fig1_HTML.jpg)

屏幕截图显示了 / 根目录斜线 book 下划线 prep 斜线 root fs 路径的内容，其中包括 root at o s boxes 冒号近似斜线 book 下划线 prep 斜线 root fs 井号 l s- l，总计 48，d r w x r-x r-x 2 root root 12288 2016-06-23 bin，以及 d r w x r-x r-x 2 sys sys 4096 2016-06-23 dev。

**图 6-1** `/root/book_prep/rootfs` 路径的内容

解压 `rootfs` 后，我们可以看到 `rootfs` 目录下的目录结构：

![](img/500466_2_En_6_Figb_HTML.jpg)

root fs 目录下的目录结构包括 root at o s boxes 冒号近似斜线 book 下划线 prep 斜线 root fs 井号 l s， bin dev e t c home lib lib 64 root t m p u s r var，以及 root at o s boxes 冒号近似斜线 book 下划线 prep 斜线 root fs 井号 c d。

以下程序在挂载命名空间内执行 `pivot root` 操作，切换到 `rootfs`。

挂载命名空间变得至关重要，因为它允许我们沙箱化文件系统的挂载点。这是一种获取文件系统层次结构隔离视图的方法，通过它可以看到宿主机上或运行在同一宿主机上的不同沙箱中存在什么。

举个例子，假设宿主机上运行着两个沙箱——`sandboxA` 和 `sandboxB`。当 `sandboxA` 获得自己的挂载点时，其文件系统看到的挂载点与 `sandboxB` 看到的是不同且隔离的，并且两者都无法看到宿主机的挂载点。这在文件系统层面提供了安全性，因为各个沙箱无法访问来自其他沙箱或宿主机的文件。

```go
package main

import (
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"syscall"
)

func pivotRoot(newroot string) error {
	putold := filepath.Join(newroot, "/.pivot_root")
	//if err != nil {
	//return err
	//    }
	// Ensure putold is removed after the function returns
	// Bind mount newroot to putold to make putold a valid mount point
	if err := syscall.Mount(newroot, newroot, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
		return err
	}
	// create putold directory
	if err := os.MkdirAll(putold, 0700); err != nil {
		return err
	}
	// Call pivot_root
	if err := syscall.PivotRoot(newroot, putold); err != nil {
		return err
	}
	// Change the current working directory to the new root
	if err := os.Chdir("/"); err != nil {
		return err
	}
	// Unmount putold, which now lives at /.pivot_root
	if err := syscall.Unmount("/.pivot_root", syscall.MNT_DETACH); err != nil {
		return err
	}
	return nil
}

func parent() {
	cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr
	cmd.Env = []string{"name=shashank"}
	cmd.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWNS |
			syscall.CLONE_NEWUTS |
			syscall.CLONE_NEWIPC |
			syscall.CLONE_NEWPID |
			syscall.CLONE_NEWNET |
			syscall.CLONE_NEWUSER,
		UidMappings: []syscall.SysProcIDMap{
			{
				ContainerID: 0,
				HostID:      os.Getuid(),
				Size:        1,
			},
		},
		GidMappings: []syscall.SysProcIDMap{
			{
				ContainerID: 0,
				HostID:      os.Getgid(),
				Size:        1,
			},
		},
	}
	must(cmd.Run())
}

func child() {
	// Set the hostname for the child process
	must(syscall.Sethostname([]byte("myhost")))
	// Now execute the command specified in the command-line arguments
	cmd := exec.Command(os.Args[2], os.Args[3:]...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr
	must(mountProc("/root/book_prep/rootfs"))
	must(syscall.Sethostname([]byte("myhost")))
	if err := pivotRoot("/root/book_prep/rootfs"); err != nil {
		fmt.Printf("Error running pivot_root - %s\n", err)
		os.Exit(1)
	}
	must(cmd.Run())
}

func must(err error) {
	if err != nil {
		fmt.Printf("Error - %s\n", err)
	}
}

func main() {
	switch os.Args[1] {
	case "parent":
		parent()
	case "child":
		child()
	default:
		panic("help")
	}
}

// this function mounts the proc filesystem within the
// new mount namespace
func mountProc(newroot string) error {
	source := "proc"
	target := filepath.Join(newroot, "/proc")
	fstype := "proc"
	flags := 0
	data := ""
	//make a Mount system call to mount the proc filesystem within the mount namespace
	os.MkdirAll(target, 0755)
	if err := syscall.Mount(
		source,
		target,
		fstype,
		uintptr(flags),
		data,
	); err != nil {
		return err
	}
	return nil
}
```

执行以下程序后，我们可以看到 `rootfs` 目录下的子目录，发现主机名已更改，并且 `uid` 为 `0`（容器内的 root）：

![](img/500466_2_En_6_Figc_HTML.jpg)

一个由 8 行代码组成的程序包含 `root at o s boxes colon approximation slash book underscore prep hash dot slash myuts parent slash bin slash s h, slash hash l s, bin dev e t c home lib lib 64 root t m p u s r var, slash hash hostname, myhost, and slash hash i d.`

我们仍然面临一个问题。默认情况下，`proc` 挂载点并不存在。我们需要挂载 `proc` 文件系统来提供命名空间内不同进程的信息，并作为其他工具与内核交互的接口，这在第 5 章的伪文件系统中已经解释过。我们需要在挂载命名空间内挂载 `proc` 文件系统。

### 挂载 Proc 文件系统

接下来，我们向程序中添加新的 `mountProc` 函数：

```go
func mountProc(newroot string) error {
	source := "proc"
	target := filepath.Join(newroot, "/proc")
	fstype := "proc"
	flags := 0
	data := ""
	//make a Mount system call to mount the proc filesystem within the mount namespace
	os.MkdirAll(target, 0755)
	if err := syscall.Mount(
		source,
		target,
		fstype,
		uintptr(flags),
		data,
	); err != nil {
		return err
	}
	return nil
}
```

现在，当我们在容器内运行 `ps` 来列出沙箱中运行的进程时，会得到如下所示的输出。其原因在于 `ps` 使用的是 `/proc` 文件系统。

![](img/500466_2_En_6_Figd_HTML.jpg)

一个由 7 行代码组成的输出包含 `root at o s boxes colon approximation slash book underscore prep hash dot slash myuts parent slash bin slash s h, slash hash p s, P I D, user, time, and command.`

我们可以使用 `nsenter` 命令进入所创建的容器命名空间。为尝试此操作，请让所创建的容器保持运行状态，并打开另一个 Linux 终端。然后运行以下命令：

```bash
ps -ef | grep /bin/sh
```

你应该会看到类似如下的输出。在我的例子中，容器的 PID 是 `5387`。用户应使用自己机器上的 PID。

![](img/500466_2_En_6_Fige_HTML.jpg)

一个由 9 行代码组成的代码块包含 `root at o s boxes colon approximation hash n senter negative a negative t 5397 slash bin slash bash, n senter colon failed to execute slash bin slash bash colon No such file or directory, and root at o s boxes colon approximation hash n senter negative a negative t 5397 slash bin slash s h.`

执行 `nsenter -a -t 5387 /bin/sh` 可以在 PID 为 `5387` 的进程所属的命名空间中创建该 shell，如图所示。

总体而言，该代码执行了以下操作：

- 程序接受一个命令行参数，以决定其作为父进程还是子进程。

- 如果是“父”进程，它会使用特定配置创建一个子进程。

- 子进程在创建时会隔离挂载、UTS（主机名和域名）、IPC（进程间通信）、PID（进程 ID）、网络和用户命名空间。

- `pivotRoot()` 函数用于更改根文件系统。它会设置一个临时目录并执行根文件系统的更改操作。

- “父”进程会启动子进程并等待其执行完毕。

- 如果是“子”进程，它会基于提供的参数执行一个命令。

- `mountProc()` 函数用于在新的命名空间中挂载 `/proc` 文件系统。

- 主机名被设置为特定值。

- 调用 `pivotRoot()` 函数将根文件系统更改到另一个目录。

- 指定的命令会在新环境中执行。

- 还有一个名为 `must()` 的实用函数，用于处理错误检查和打印错误信息。

### 为容器启用网络

在之前的章节中，我们创建了一个包含 `uts`、PID 和挂载命名空间的容器。我们没有添加网络命名空间。在本节中，我们将讨论如何为容器设置网络命名空间。

在深入探讨网络主题之前，我将简要介绍 Linux 中的虚拟设备，这对于理解基于容器的网络（或任何虚拟网络）至关重要。

#### 虚拟网络：简要入门

在虚拟化世界中，需要将数据包通过虚拟机发送到实际的物理设备、在虚拟机之间传输，或在不同容器之间传递。我们需要一种机制来以这种方式使用虚拟化设备。Linux 提供了一种创建虚拟网络设备的机制，称为 `tun` 和 `tap`。`tun` 设备在网络堆栈的第三层工作，这意味着它接收 IP 数据包。`tap` 设备在第二层工作，接收原始以太网数据包。

现在可能会有人问，这些设备用来做什么？考虑一个场景：`containerA` 需要将数据包发送到另一个容器。来自一个数据包的数据包会被传输到宿主机，宿主机巧妙地使用 `tap` 设备将数据包传递给软件网桥。然后该网桥可以连接到另一个容器。

让我们通过一个简单的示例来看这些 `tap` 设备是如何工作的。下面创建了两个名为 `mytap1` 和 `mytap2` 的 `tap` 设备：

![](img/500466_2_En_6_Figf_HTML.jpg)

```
$ sudo su
root@instance-1:/home/jain_sm# ip tuntap add name mytap1 mode tap
root@instance-1:/home/jain_sm# ip tuntap add name mytap2 mode tap
```

列出 `tap` 设备，我们可以看到两个网络接口：

![](img/500466_2_En_6_Figg_HTML.jpg)

```
1: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
   valid_lft forever preferred_lft forever
```

我们为这些设备分配 IP 地址：

![](img/500466_2_En_6_Figh_HTML.jpg)

```
root@instance-1:/home/jain_sm# ip addr add 10.0.0.10 dev mytap1
root@instance-1:/home/jain_sm# ip addr add 10.0.0.11 dev mytap2
```

从一个设备向另一个设备运行简单的 `ping` 命令，结果如下：

![](img/500466_2_En_6_Figi_HTML.jpg)

```
root@instance-1:/home/jain_sm# ping -I 10.0.0.10 -c 1 10.0.0.11
54 bytes from 10.0.0.11: icmp_seq=1 ttl=64 time=0.054 ms
4 packets transmitted, 1 received, 0% packet loss, time 0 ms
```

在这些示例中，我们显式创建了两个 `tap` 设备，并尝试在两者之间进行 `ping` 操作。

我们还可以使用 `veth` 对，可以将其视为连接虚拟设备的虚拟电缆。它们被用于 `openstack` 中来连接软件网桥。

首先，我们按如下方式创建一个 `veth` 对：

![](img/500466_2_En_6_Figj_HTML.jpg)

```
root@instance-1:/home/jain_sm# ip link add firsttap type veth peer name secondtap
```

这会创建两个名为 `firsttap` 和 `secondtap` 的 `tap` 接口。

现在，我们为这些 `tap` 设备添加 IP 地址并运行 `ping` 命令：

![](img/500466_2_En_6_Figk_HTML.jpg)

```
root@instance-1:/home/jain_sm# ip addr add 10.0.0.12 dev firsttap
root@instance-1:/home/jain_sm# ip addr add 10.0.0.13 dev secondtap
64 bytes from 10.0.0.13: icmp_seq=1 ttl=64 time=0.32 ms
```

在对 `tun` 和 `tap` 设备有了基本了解后，接下来我们看看为容器创建的网络命名空间与宿主机的命名空间之间应如何配置网络。为此，我们遵循以下步骤：

1. 在宿主机上创建一个 Linux 网桥。

2. 创建一对 `veth`。

3. 将 `veth` 对的一端连接到网桥。

4. 将 `veth` 对的另一端连接到容器命名空间中的网络接口。

这些步骤如图 6-2 所示。

![](img/500466_2_En_6_Fig2_HTML.jpg)

**图 6-2.** 容器命名空间与宿主机命名空间之间的网络连接

现在，我们修改代码以启用网络命名空间。

```
package main
import (
"fmt"
"os"
"os/exec"
"time"
"path/filepath"
"syscall"
"net"
)
func pivotRoot(newroot string) error {
putold := filepath.Join(newroot, "/.pivot_root")
//if err != nil {
//return err
//    }
// 确保 putold 在函数返回后被移除
// 将 newroot 绑定挂载到 putold，使其成为一个有效的挂载点
if err := syscall.Mount(newroot, newroot, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
return err
}
// 创建 putold 目录
if err := os.MkdirAll(putold, 0700); err != nil{
return err
}
// 调用 pivot_root
if err := syscall.PivotRoot(newroot, putold); err != nil {
return err
}
// 将当前工作目录切换到新的根目录
if err := os.Chdir("/"); err != nil {
return err
}
// 卸载 putold，它现在位于 /.pivot_root
if err := syscall.Unmount("/.pivot_root", syscall.MNT_DETACH); err != nil {
return err
}
return nil
}
func parent() {
cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
cmd.Env = []string{"name=shashank"}
cmd.SysProcAttr = &syscall.SysProcAttr{
Cloneflags: syscall.CLONE_NEWNS |
syscall.CLONE_NEWUTS |
syscall.CLONE_NEWIPC |
syscall.CLONE_NEWPID |
syscall.CLONE_NEWNET |
syscall.CLONE_NEWUSER,
UidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID:      os.Getuid(),
Size:        1,
},
},
GidMappings: []syscall.SysProcIDMap{
{
ContainerID: 0,
HostID:      os.Getgid(),
Size:        1,
},
},
}
must(cmd.Start())
pid := fmt.Sprintf("%d", cmd.Process.Pid)
fmt.Printf("obtaibed pid %s",pid)
// 以下代码执行以下操作：
// 在主机上创建网桥
// 创建 veth 对
// 将 veth 的一端连接到网桥
// 将另一端连接到网络命名空间。这很有意思，
// 因为在我们阻塞之前，可以同时访问主机端和网络端。
netsetgoCmd := exec.Command("/usr/local/bin/netsetgo", "-pid", pid)
if err := netsetgoCmd.Run(); err != nil {
fmt.Printf("Error running netsetgo - %s\n", err)
os.Exit(1)
}
if err := cmd.Wait(); err != nil {
fmt.Printf("Error waiting for reexec.Command - %s\n", err)
os.Exit(1)
}
}
func child() {
// 为子进程设置主机名
must(syscall.Sethostname([]byte("myhost")))
// 现在执行命令行参数中指定的命令
cmd := exec.Command(os.Args[2], os.Args[3:]...)
cmd.Stdin = os.Stdin
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
must(mountProc("/root/book_prep/rootfs"))
must(syscall.Sethostname([]byte("myhost")))
if err := pivotRoot("/root/book_prep/rootfs"); err != nil{
fmt.Printf("Error running pivot_root - %s\n",err)
os.Exit(1)
}
if err := waitForNetwork(); err != nil {
fmt.Printf("Error waiting for network - %s\n", err)
os.Exit(1)
}
must(cmd.Run())
}
func must(err error) {
if err != nil {
fmt.Printf("Error - %s\n", err)
}
}
func main() {
switch os.Args[1] {
case "parent":
parent()
case "child":
child()
default:
panic("help")
}
}
func waitForNetwork() error {
maxWait := time.Second * 3
checkInterval := time.Second
timeStarted := time.Now()
for {
interfaces, err := net.Interfaces()
if err != nil {
return err
}
// 非常基础的检查...
// > 1 因为 lo 设备已经存在
if len(interfaces) > 1 {
return nil
}
if time.Since(timeStarted) > maxWait {
return fmt.Errorf("Timeout after %s waiting for network", maxWait)
}
time.Sleep(checkInterval)
}
}
// 此函数在新的挂载命名空间中挂载 proc 文件系统
func mountProc(newroot string) error {
source := "proc"
target := filepath.Join(newroot, "/proc")
fstype := "proc"
flags := 0
data := ""
// 进行 Mount 系统调用，在挂载命名空间中挂载 proc 文件系统
os.MkdirAll(target, 0755)
if err := syscall.Mount(
source,
target,
fstype,
uintptr(flags),
data,
); err != nil {
return err
}
return nil
}
```

这里有几个值得考虑的方面。在之前的代码示例中，我们在 `child` 方法中初始化了命名空间（例如更改主机名和 `pivotRoot`）。然后我们在命名空间内启动了 shell（`/bin/sh`）。这种机制之所以有效，是因为我们只需要初始化命名空间，而且这些操作是在命名空间内部完成的。对于网络命名空间，我们需要执行以下操作：

*   在主机上创建一个网桥。

*   创建 `veth` 对，并使其一端连接到主机上的网桥，另一端连接到网络命名空间内。

当前方式的问题是，当我们启动 shell 后，会一直停留在命名空间中，直到我们特意退出。因此，我们需要一种在 API 中立即返回代码的方法，以便在主机上执行网络设置并连接 `veth` 对。

幸运的是，`cmd.Run` 命令可以分解为两个部分：

*   `cmd.Start()` 会立即返回。

*   `cmd.Wait()` 会阻塞，直到 shell 退出。

我们在 `parent()` 函数方法中利用了这一优势。我们执行了 `cmd.Start()` 函数，它会立即返回。

在 `start` 方法之后，我们使用了一个名为 `netsetgo` 的库（由 Pivotal 公司的 Ed King 创建）。它会执行以下操作：

1. 在主机上创建网桥。

2. 创建 `veth` 对。

3. 将 `veth` 对的一端连接到网桥。

4. 将另一端连接到网络命名空间。这很有意思，因为在我们阻塞之前，可以同时访问主机端和网络端。

按照以下说明下载并安装 `netsetgo`：

```
wget "https://github.com/teddyking/netsetgo/releases/download/0.0.1/netsetgo"
sudo mv netsetgo /usr/local/bin/
sudo chown root:root /usr/local/bin/netsetgo
sudo chmod 4755 /usr/local/bin/netsetgo
```

事实上，这些解释很多都改编自 Ed King 的示例。

相关的代码片段如下所示：

```
must(cmd.Start())
pid := fmt.Sprintf("%d", cmd.Process.Pid)
netsetgoCmd := exec.Command("/usr/local/bin/netsetgo", "-pid", pid)
if err := netsetgoCmd.Run(); err != nil {
fmt.Printf("Error running netsetgo - %s\n", err)
os.Exit(1)
}
if err := cmd.Wait(); err != nil {
fmt.Printf("Error waiting for reexec.Command - %s\n", err)
os.Exit(1)
}
```

完成后，我们使用 `cmd.Wait()`，它会重新启动程序（`/proc/self/exe`）。然后我们执行子进程，并继续进行所有其他初始化。初始化完成后，我们可以在命名空间内启动 shell。

接下来，我们应该验证从主机到容器以及从容器到主机的网络通信。首先运行这个程序：

```
/myuts parent /bin/sh
```

在容器 shell 中，运行 `ip a` 命令。你应该会看到容器的 IP 地址，如下所示：

```
#### ip a
1: lo:  mtu 65536 qdisc noop state DOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
5: veth1@if6:  mtu 1500 qdisc noqueue state UP group default qlen 1000
link/ether e2:8c:f0:b8:35:45 brd ff:ff:ff:ff:ff:ff
inet 10.10.10.2/24 scope global veth1
valid_lft forever preferred_lft forever
inet6 fe80::e08c:f0ff:feb8:3545/64 scope link
valid_lft forever preferred_lft forever
```

保持容器运行，在主机上打开另一个终端（bash shell）。运行以下命令，该命令会 ping 容器的 IP：

```
ping 10.10.10.2
```

![](img/500466_2_En_6_Figl_HTML.jpg)

截图显示了一个包含代码的屏幕。代码包括 os boxes at o s boxes colon approximation $ ping 10.10.10.2, 64 bytes from 10.10.10.2 colon i c m p underscore seq = 1 t t l = 64 time = 0.098 m s, 以及 2 packets transmitted, 2 received, 0% packet loss, time 24 m s。

注意，我们能够从主机 ping 通容器的 IP 地址。

现在尝试从容器 ping 主机的 IP 地址。首先，通过运行 `ifconfig` 命令获取主机的 IP 地址。如下所示，我的主机 IP 地址是 `10.0.2.15`：

![](img/500466_2_En_6_Figm_HTML.jpg)

一张截图显示了包含代码的屏幕。代码包括 `R X packets 45 bytes 2864 (2.8 K B)`、`R X errors 0 dropped 0 overruns 0 frame 0`、`T X packets 369 bytes 20423 (20.4 K B)`、`T X packets 398 bytes 44160 (44.1 K B)` 以及 `T X errors 0 dropped 0 overruns 0 carrier 0 collisions 0`。

现在从容器中 ping 这个主机的 IP 地址：

![](img/500466_2_En_6_Fign_HTML.jpg)

一段包含 11 行代码的内容，包括 `PING 10.0.2.15 (10.0.2.15) 56 data bytes`、`64 bytes from 10.0.2.15: seq=0 ttl=64 time=0.050 ms`、`64 bytes from 10.0.2.15: seq=1 ttl=64 time=0.061 ms` 以及 `4 packets transmitted, 4 packets received, 0% packet loss`。

如你所见，我们可以从容器 ping 通主机，也可以从主机 ping 通容器，因此网络通信是双向的。

总的来说，代码完成了以下工作：

-   程序接受一个命令行参数来决定它将作为“父”进程还是“子”进程执行。

-   如果是“父”进程，则执行 `parent()` 函数。如果是“子”进程，则执行 `child()` 函数。如果既不是 "parent" 也不是 "child" 作为参数提供，程序会引发一个 panic，并附带消息 help。

-   定义 `waitForNetwork()` 函数来检查网络可用性。它会反复检查网络接口，直到找到除回环接口之外的网络接口，或者达到 3 秒的超时时间。

-   定义 `mountProc()` 函数，用于在指定的根目录内挂载 `/proc` 文件系统。如果目标目录不存在，则创建它，并将 `/proc` 文件系统挂载到该目录上。

-   定义 `pivotRoot()` 函数，用于切换根文件系统。它会设置一个临时目录 (`putold`)，以满足 `pivot_root` 的要求，即新根目录和 `putold` 目录必须位于不同的文件系统上。它将新根目录挂载到自身，创建 `putold` 目录，执行 pivot 操作来更改根文件系统，将当前工作目录设置为新根目录，卸载 `putold` 并将其删除。

-   定义 `parent()` 函数，用于创建一个具有隔离命名空间的子进程。它使用 `exec.Command` 函数在子进程内执行命令。该命令是当前程序本身，并带有额外参数来指示其应充当“子”进程。它为子进程设置标准输入、输出和错误流，设置环境变量，并配置各种命名空间（`CLONE_NEWNS`、`CLONE_NEWUTS`、`CLONE_NEWIPC`、`CLONE_NEWPID`、`CLONE_NEWNET` 和 `CLONE_NEWUSER`）。它还将用户和组 ID 从主机映射到容器命名空间。启动子进程并获取其 PID。

-   执行 `netsetgoCmd` 命令来为子进程设置网络相关的配置。它创建一个网桥、一个虚拟以太网对，并将虚拟以太网的一端连接到网桥，另一端连接到子进程的网络命名空间。

-   定义 `child()` 函数，用于在子进程内执行命令。它使用 `exec.Command` 执行程序命令行参数中指定的命令。它为子进程设置标准输入、输出和错误流。它调用 `mountProc()` 来挂载 `/proc` 文件系统，设置主机名，调用 `pivotRoot()` 来更改根文件系统，使用 `waitForNetwork()` 等待网络可用，然后开始执行命令。

-   `must()` 函数是一个用于处理错误的工具函数。如果向它传递了一个错误，它会打印一条错误消息。

让我们回顾一下到目前为止我们所取得的成果：

-   我们使用 `unshare` 创建了一个容器，并演示了在 `uts` 命名空间中更改主机名的能力。

-   我们使用 Golang 创建了一个包含 UTS 和 user 等命名空间的容器。

-   我们添加了挂载命名空间，并演示了如何在命名空间内挂载独立的 `proc` 文件系统。

-   我们为命名空间添加了网络功能，这使得我们能够在容器命名空间和主机命名空间之间进行通信。

### 为容器启用 Cgroups

之前我们在 `/root/mygrp` 上挂载了一个 cgroup。我们在其中创建了一个名为 child 的目录。现在我们将把进程放入这个 cgroup 中，并限制其最大内存使用量。

以下是示例代码片段：

```go
func enableCgroup() {
	cgroups := "/root/mygrp"
	pids := filepath.Join(cgroups, "child")
	must(ioutil.WriteFile(filepath.Join(pids, "memory.max"), []byte("2M"), 0700))
	must(ioutil.WriteFile(filepath.Join(pids, "cgroup.procs"),
		[]byte(strconv.Itoa(os.Getpid())), 0700))
}
```

在这个代码片段中，我们将容器内创建的进程 (`/bin/sh`) 的 PID 添加到 `cgroup.procs` 文件中，并将该进程的最大内存限制为 2MB。

在执行此代码之前，你需要对操作系统进行一次配置更改。使用 Nano 或你喜欢的编辑器打开 `/etc/default/grub` 文件：

```bash
nano /etc/default/grub
```

在该文件中，你需要修改 `GRUB_CMDLINE_LINUX_DEFAULT` 键，添加 `systemd.unified_cgroup_hierarchy=1`。请参考下图。

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash systemd.unified_cgroup_hierarchy=1"
```

![](img/500466_2_En_6_Figo_HTML.jpg)

一张截图显示了包含代码的屏幕。代码包括：如果你更改了这个文件，之后运行 `update-grub` 来更新，`/boot/grub/grub.cfg`，info-f grub-n simple configuration，`GRUB_DEFAULT=0` 以及 `GRUB_TIMEOUT=0`。

更新完成后，运行命令并重启系统：

```bash
sudo update-grub
```

系统重启后，运行以下命令：

```bash
cat /proc/cmdline
```

![](img/500466_2_En_6_Figp_HTML.jpg)

一个包含 4 行代码的内容，包括 `root@osboxes:~/src# cat /proc/cmdline`、`f1dro quiet splash systemd.unified_cgroup_hierarchy=1` 以及 `root@osboxes:~/src#`。

你应该会在 `/proc/cmdline` 中看到 `systemd.unified_cgroup_hierarchy=1` 作为 `BOOT_IMAGE` 键的值。

要在终端中创建 cgroup，请运行以下命令。使用与程序中相同的文件夹。

```bash
mkdir -p /root/mygrp
mount -t cgroup2 none /root/mygrp
mkdir -p /root/mygrp/child
```

现在你可以运行这个程序：

```go
package main

import (
    "fmt"
    "os"
    "os/exec"
    "time"
    "path/filepath"
    "syscall"
    "io/ioutil"
    "strconv"
    "net"
)

func enableCgroup() {
    cgroups := "/root/mygrp"
    pids := filepath.Join(cgroups, "child")
    //os.Mkdir(filepath.Join(pids, "smj"), 0755)
    must(ioutil.WriteFile(filepath.Join(pids, "memory.max"), []byte("2M"), 0700))
    // 容器退出后，在原地移除新的 cgroup
    //must(ioutil.WriteFile(filepath.Join(pids, "notify_on_release"), []byte("1"), 0700))
    must(ioutil.WriteFile(filepath.Join(pids, "cgroup.procs"), []byte(strconv.Itoa(os.Getpid())), 0700))
}

func pivotRoot(newroot string) error {
    putold := filepath.Join(newroot, "/.pivot_root")
    //if err != nil {
    //return err
    //    }
    // 确保函数返回后删除 putold
    // 将 newroot 绑定挂载到 putold，使 putold 成为有效挂载点
    if err := syscall.Mount(newroot, newroot, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
        return err
    }
    // 创建 putold 目录
    if err := os.MkdirAll(putold, 0700); err != nil {
        return err
    }
    // 调用 pivot_root
    if err := syscall.PivotRoot(newroot, putold); err != nil {
        return err
    }
    // 将当前工作目录切换到新根目录
    if err := os.Chdir("/"); err != nil {
        return err
    }
    // 卸载 putold，它现在位于 /.pivot_root
    if err := syscall.Unmount("/.pivot_root", syscall.MNT_DETACH); err != nil {
        return err
    }
    return nil
}

func parent() {
    cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr
    cmd.Env = []string{"name=shashank"}
    cmd.SysProcAttr = &syscall.SysProcAttr{
        Cloneflags: syscall.CLONE_NEWNS |
            syscall.CLONE_NEWUTS |
            syscall.CLONE_NEWIPC |
            syscall.CLONE_NEWPID |
            syscall.CLONE_NEWNET |
            syscall.CLONE_NEWUSER,
        UidMappings: []syscall.SysProcIDMap{
            {
                ContainerID: 0,
                HostID:      os.Getuid(),
                Size:        1,
            },
        },
        GidMappings: []syscall.SysProcIDMap{
            {
                ContainerID: 0,
                HostID:      os.Getgid(),
                Size:        1,
            },
        },
    }
    must(cmd.Start())
    pid := fmt.Sprintf("%d", cmd.Process.Pid)
    fmt.Printf("获取到进程 ID %s", pid)
    // 以下代码执行以下操作
    // 在宿主机上创建网桥
    // 创建 veth 对
    // 将 veth 的一端连接到网桥
    // 将另一端连接到网络命名空间。这很有趣
    // 因为我们同时访问了宿主机端和网络端，直到 // 我们阻塞
    netsetgoCmd := exec.Command("/usr/local/bin/netsetgo", "-pid", pid)
    if err := netsetgoCmd.Run(); err != nil {
        fmt.Printf("运行 netsetgo 出错 - %s\n", err)
        os.Exit(1)
    }
    if err := cmd.Wait(); err != nil {
        fmt.Printf("等待 reexec.Command 时出错 - %s\n", err)
        os.Exit(1)
    }
}

func child() {
    // 为子进程设置主机名
    enableCgroup()
    must(syscall.Sethostname([]byte("myhost")))
    // 现在执行命令行参数中指定的命令
    cmd := exec.Command(os.Args[2], os.Args[3:]...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr
    must(mountProc("/root/book_prep/rootfs"))
    must(syscall.Sethostname([]byte("myhost")))
    if err := pivotRoot("/root/book_prep/rootfs"); err != nil {
        fmt.Printf("运行 pivot_root 出错 - %s\n", err)
        os.Exit(1)
    }
    if err := waitForNetwork(); err != nil {
        fmt.Printf("等待网络时出错 - %s\n", err)
        os.Exit(1)
    }
    must(cmd.Run())
}

func must(err error) {
    if err != nil {
        fmt.Printf("错误 - %s\n", err)
    }
}

func main() {
    switch os.Args[1] {
    case "parent":
        parent()
    case "child":
        child()
    default:
        panic("帮助")
    }
}

func waitForNetwork() error {
    maxWait := time.Second * 3
    checkInterval := time.Second
    timeStarted := time.Now()
    for {
        interfaces, err := net.Interfaces()
        if err != nil {
            return err
        }
        // 非常基础的检查...
        // > 1 是因为已经存在 lo 设备
        if len(interfaces) > 1 {
            return nil
        }
        if time.Since(timeStarted) > maxWait {
            return fmt.Errorf("等待网络超时，已等待 %s", maxWait)
        }
        time.Sleep(checkInterval)
    }
}

// 此函数在新挂载命名空间中挂载 proc 文件系统
func mountProc(newroot string) error {
    source := "proc"
    target := filepath.Join(newroot, "/proc")
    fstype := "proc"
    flags := 0
    data := ""
    // 执行挂载系统调用，在挂载命名空间中挂载 proc 文件系统
    os.MkdirAll(target, 0755)
    if err := syscall.Mount(
        source,
        target,
        fstype,
        uintptr(flags),
        data,
    ); err != nil {
        return err
    }
    return nil
}
```

以下内容展示了添加到 cgroup 的进程 PID 以及存储在 `memory.max` 文件中的值，这些值是我们之前在程序中定义的。

```
root@instance-1:~/mygrp# ls
cgroup.controllers      cgroup.subtree_control  cpuset.cpus.effective  io.cost.model     memory.pressure                sys-kernel-debug.mount
cgroup.max.depth        cgroup.threads          cpuset.mems.effective  io.cost.qos       memory.stat                    sys-kernel-tracing.mount
cgroup.max.descendants  child                   dev-hugepages.mount    io.pressure       proc-sys-fs-binfmt_misc.mount  system.slice
cgroup.procs            cpu.pressure            dev-mqueue.mount       io.stat           sys-fs-fuse-connections.mount  user.slice
cgroup.stat             cpu.stat                init.scope             memory.numa_stat               sys-kernel-config.mount
```

以下内容展示了添加到 cgroup 的进程 PID 以及存储在 `memory.max` 文件中的值。

```
root@instance-1:~/mygrp# cd child
root@instance-1:~/mygrp/child# cat cgroup.procs

root@instance-1:~/mygrp/child# cat memory.max

```

## 总结

本章介绍了如何使用 Golang 创建 Linux 容器的基础知识。

本章涵盖了 Linux 容器（命名空间、cgroups 和联合文件系统）的细节，以及如何在 Linux 内核中实现容器。我们编写了一个 Linux 容器，并看到了如何通过一些简单的编程，创建一个像 Docker 那样的简单容器运行时。

建议你逐一完成每个练习，并尝试代码的不同组合。例如，你可以执行以下操作：

1.  尝试一个新的 `rootfs`，而不是 busybox。

2.  尝试容器到容器的网络连接。

3.  尝试更多资源控制。

4.  在一个容器内运行 HTTP 服务器，在另一个容器内运行 HTTP 客户端，并通过 HTTP 建立通信。

你现在应该对容器内部的工作原理有了较好的了解。因此，当你使用不同的容器编排工具（如 Kubernetes 或 Swarm）时，你将更容易理解实际发生的事情。