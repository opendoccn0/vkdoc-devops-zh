# 8. Rust 中的容器

在第 7 章中，我们研究了基本的 Rust 编程结构，并明确了是什么让 Rust 成为一门安全的语言。我们还详细审视了可用于实现安全编程的各种 Rust 结构。在本章中，我们将探索如何使用 Rust 来创建 Linux 容器和沙箱。我们将主要关注 Rust 下的命名空间概念，以及如何将它们用于进程隔离。

## 重温 Linux 命名空间

Linux 命名空间就像是 Linux 内核的一项超能力。它们赋予进程自己的秘密基地，在那里它们可以自由活动而不受其他进程的窥探。这就像是在庞大的 Linux 宇宙中拥有各自独立的小世界。这些世界拥有自己的私人物品（资源），如网络接口、ID，甚至是文件系统，因此不会互相干扰。这就像是同时举办多场派对，却不会产生任何混乱或争执。Linux 工作者喜欢使用命名空间，因为它们大大简化了生活。这是一种巧妙的方式，可以让 Linux 进程中的资源更有条理，防止混乱局面失控。

以下是对我们将在本章中用于在 Rust 中创建 Linux 容器的部分命名空间的简要回顾：

- **PID**：隔离进程 ID 编号空间。
- **网络**：为每个命名空间提供独立的网络栈。
- **挂载**：允许每个命名空间拥有自己的一组文件系统挂载。

在 Rust 中，`Nix` 库（`https://crates.io/crates/nix`）提供了创建和管理 Linux 命名空间的方法。

1. 在 Linux 虚拟机中安装 Rust：`https://www.rust-lang.org/tools/install`。我使用 Ubuntu 作为操作系统，因此本章中给出的所有示例在 Ubuntu 上均可运行。
2. 安装依赖项以开始使用：

```
sudo apt-get install build-essential
```

### 创建 PID 命名空间

本节介绍如何使用 Rust 创建 PID 命名空间。

首先使用以下命令创建一个新项目：

```
cargo new >
```

然后使用 `cd <<项目名称>>` 切换到项目根目录。目录结构如下所示：

```
my_project_name/
├── src/
│     └── main.rs
└── Cargo.toml
```

由于该项目使用了 `Nix` 库，请在根目录下创建一个包含以下内容的 `Cargo.toml` 文件：

```
[dependencies]
nix = "0.22.1"
```

现在编辑 `main.rs` 并添加以下代码：

```
use nix::sched::{clone, CloneFlags};
use nix::sys::signal::{self, Signal};
use nix::unistd::{execvp, ForkResult};
use std::ffi::CString;
use std::slice;
// 子进程中执行的函数
fn child_function() -> isize {
// 检查我们是否处于新的 PID 命名空间中
if nix::unistd::getpid() == nix::unistd::Pid::from_raw(1) {
println!("我们处于新的 PID 命名空间中！");
} else {
println!("我们仍处于旧的 PID 命名空间中。");
}
// 返回一个表示子进程退出状态的值
// 您可以根据需要更改此值

}
fn main() {
// 为子进程定义栈大小
let stack_size = 1024 * 1024; // 子进程的 1MB 栈大小
// 为子进程栈分配内存
let mut child_stack = vec![0; stack_size];
// 定义克隆系统调用的标志
let flags = CloneFlags::CLONE_NEWPID;
// 执行克隆系统调用来创建新进程
match unsafe {
// 获取子进程栈的可变指针
let child_stack_ptr = child_stack.as_mut_ptr();
// 从子进程栈指针和栈大小创建一个切片
let child_stack_slice = slice::from_raw_parts_mut(child_stack_ptr, stack_size);
// 使用子函数、子进程栈、标志位以及闭包参数 None 调用克隆系统调用
clone(
Box::new(child_function),
child_stack_slice,
flags,
None,
)
} {
Ok(child_pid) => {
// 检查我们是在父进程还是子进程中
if child_pid == nix::unistd::Pid::from_raw(0) {
// 父进程
// 等待子进程终止
match nix::sys::wait::waitpid(child_pid, None) {
Ok(_) => println!("子进程已终止"),
Err(err) => eprintln!("等待子进程失败: {:?}", err),
}
} else {
// 子进程
// 设置 SIGCHLD 信号的处理
unsafe {
signal::signal(Signal::SIGCHLD, signal::SigHandler::SigIgn)
.expect("设置 SIGCHLD 处理器失败");
}
// 在新的 PID 命名空间中执行一个新程序
let program = CString::new("/bin/sh").unwrap();
let args = [
CString::new("/bin/sh").unwrap(),
CString::new("-c").unwrap(),
CString::new("echo Hello from the new PID namespace").unwrap(),
];
// 使用给定的参数执行指定的程序
execvp(&program, &args).expect("执行程序失败");
}
}
Err(err) => eprintln!("创建新进程失败: {:?}", err),
}
}
```

上述代码利用 `Nix` 库完成了两项任务：创建一个新的 PID 命名空间，并在该命名空间中执行一个程序。

`child_function()` 是一个专门在子进程中执行的函数。其目的是判断进程处于新的还是旧的 PID 命名空间中，并相应地打印一条信息。

在 `main` 函数中，我们首先定义将为子进程分配的栈大小。接下来，我们创建一个缓冲区来保存子进程的栈，然后设置用于创建新 PID 命名空间的标志位。

接着，我们调用 `clone()` 函数来创建一个新进程。该函数接受以下参数：要在子进程中执行的 `child_function`、代表子进程栈的缓冲区、创建新 PID 命名空间的标志位，以及额外的选项（本例中为 `None`）。

如果 `clone` 函数调用成功，返回值包含子进程的进程 ID。我们利用此信息来判断当前代码运行在父进程还是子进程中。

如果我们在父进程中，我们使用 `Nix` 库的 `waitpid` 函数等待子进程终止，并相应地打印一条消息。如果我们在子进程中，我们设置对 `SIGCHLD` 信号的处理为忽略。这通过 `Nix` 库中的 `signal` 函数来实现。

最后，我们使用 `Nix` 库中的 `execvp` 函数在新 PID 命名空间中执行一个新程序。我们指定要执行的程序（`"/bin/sh"`）以及作为数组的命令行参数。在本例中，我们执行一个 shell 命令来打印 `Hello from the new PID namespace`。

该代码结合了多种 `Nix` 库函数和 Rust 语言特性，以实现创建新 PID 命名空间并在其中执行程序的目标，展示了命名空间隔离的功能和能力。

使用以下命令构建并执行该程序：

```
cargo build
cargo run
```

### 创建网络命名空间

本节演示如何在 Rust 中创建新的网络命名空间。以下代码展示了如何创建新的网络命名空间，并通过 `ip a` 命令检查网络配置来验证其隔离性。

```
use nix::sched::{clone, CloneFlags};
use nix::sys::wait::{waitpid, WaitPidFlag};
use nix::unistd::{execvp, ForkResult};
use std::ffi::CString;
use std::process::Command;

// 子进程中执行的函数
fn child_function() -> isize {
    // 验证新网络命名空间内的网络配置
    let output = Command::new("ip")
        .arg("a")
        .output()
        .expect("Failed to execute command");

    // 打印新网络命名空间内的网络配置
    println!("Network configuration within the new network namespace:\n{}", String::from_utf8_lossy(&output.stdout));
}

fn main() {
    // 为子进程定义栈大小
    let stack_size = 1024 * 1024; // 子进程栈大小为 1MB

    // 为子进程栈分配内存
    let mut child_stack = vec![0; stack_size];

    // 定义 clone 系统调用的标志
    let flags = CloneFlags::CLONE_NEWNET;

    // 执行 clone 系统调用以创建一个新进程
    match unsafe {
        // 获取子进程栈的可变指针
        let child_stack_ptr = child_stack.as_mut_ptr();
        // 从子进程栈指针和栈大小创建切片
        let child_stack_slice = std::slice::from_raw_parts_mut(child_stack_ptr, stack_size);
        // 调用 clone 系统调用，传入子函数、子进程栈、标志，闭包参数传 None
        clone(
            Box::new(child_function),
            child_stack_slice,
            flags,
            None,
        )
    } {
        Ok(child_pid) => {
            // 判断当前是父进程还是子进程
            if child_pid == nix::unistd::Pid::from_raw(0) {
                // 父进程
                // 等待子进程结束
                waitpid(child_pid, Some(WaitPidFlag::empty())).expect("Failed to wait for child process");
                println!("Child process terminated");
            } else {
                // 子进程
                // 指定要在新网络命名空间中执行的程序和参数
                let program = CString::new("/bin/sh").unwrap();
                let args = [
                    CString::new("/bin/sh").unwrap(),
                    CString::new("-c").unwrap(),
                    CString::new("echo Hello from the new network namespace").unwrap(),
                ];
                // 使用给定参数执行指定程序
                execvp(&program, &args).expect("Failed to execute program");
            }
        }
        Err(err) => eprintln!("Failed to create new process: {:?}", err),
    }
}
```

在代码中，我们定义了子进程的栈大小，并为其创建了一个缓冲区。

设置 `CloneFlags::CLONE_NEWNET` 标志，表示我们要创建一个新的网络命名空间。

我们使用 `clone` 函数来克隆当前进程，并指定子函数、栈、标志和选项。这会在一个新的网络命名空间中创建一个子进程。

如果当前是父进程，我们会等待子进程终止，并打印一条表示终止的消息。

如果当前是子进程，我们会使用 `execvp` 函数将当前进程替换为新程序的执行。在本例中，我们执行 shell 命令 `echo "Hello from the new network namespace"`。

在子进程内部，我们使用 `std::process` 模块中的 `Command` 结构体执行 `ip a` 命令。该命令会获取新网络命名空间内的网络配置。

`ip a` 命令的输出被捕获并打印出来，显示了新网络命名空间内的网络配置。

运行上述代码会产生以下网络配置输出，这确认了代码成功创建了一个新的网络命名空间。它显示了回环接口 (`lo`) 存在于命名空间中，但目前处于非活动状态（状态 `DOWN`）。这是符合预期的，因为回环接口通常由操作系统或网络配置工具启动。

通过检查网络配置输出，我们可以验证新网络命名空间与主机网络命名空间是隔离的。

```
root@instance-1:/home/jain_sm/pid-namespace-test# Network configuration within the new network namespace:
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

在提供的网络配置输出中，我们可以看到命名空间中存在一个回环接口 (`lo`)。状态 `DOWN` 表示回环接口当前处于非活动状态。这是符合预期的，因为该接口通常由操作系统或网络配置工具启动。

### 创建挂载命名空间

在 Unix 和 Linux 操作系统中，与 Windows 相比，处理文件系统的方式有其独特性。Unix 和 Linux 没有像 `C:` 和 `D:` 这样独立的驱动器，而是采用从根目录 (`/`) 开始的单一目录层次结构。为了让文件系统可访问，需要将其“挂载”到该层次结构中的特定目录。例如，当您将 USB 驱动器连接到计算机时，系统可能会自动将 USB 驱动器上的文件系统挂载到 `/media/usb` 这样的目录。因此，USB 驱动器上的所有文件都变得可以在该目录下访问。

另一方面，挂载命名空间是 Linux 内核提供的一项功能，它允许各个进程拥有自己独特的系统挂载点视角。这种隔离能力使得不同的进程能够在文件系统中的同一路径下观察到不同的文件集。挂载命名空间在容器的运行中扮演着至关重要的角色。当进程在容器内运行时，它会获得专属的挂载命名空间，确保其与系统其余部分的文件保持隔离。

以下是在 Rust 中创建新挂载命名空间的示例：

```
extern crate nix;
extern crate libc;

use nix::mount::{mount, umount2, MsFlags, MntFlags};
use nix::sched::{unshare, CloneFlags};
use nix::sys::stat::Mode;
use nix::unistd::{execvp,chdir,ForkResult, chroot};
use nix::NixPath;
use std::ffi::CString;
use std::os::unix::prelude::AsRawFd;
use std::os::unix::io::FromRawFd;
use std::fs;
use std::os::unix::fs::symlink;

fn main() {
    match unsafe { unshare(CloneFlags::CLONE_NEWNS | CloneFlags::CLONE_NEWPID) } {
        Ok(_) => {
            // 创建一个新目录作为新的根目录
            fs::create_dir_all("/tmp/newroot").expect("Failed to create /tmp/newroot directory");

            // 将新挂载命名空间中的挂载点设为私有
            mount(
                None::<&str>,
                "/",
                None::<&str>,
                MsFlags::MS_PRIVATE | MsFlags::MS_REC,
                None::<&str>,
            )
            .expect("Failed to make mounts private");

            // 在新挂载命名空间中将 /proc 文件系统挂载为私有
            mount::<&str, &str, &str, &str>(
                Some("proc"),
                "/proc",
                Some("proc"),
                MsFlags::MS_PRIVATE,
                None::<&str>,
            )
            .expect("Failed to mount /proc");

            // 将新的根目录设置为当前根目录
            chroot("/").expect("Failed to change root");

            // 验证新挂载命名空间内挂载的文件系统
            let program = CString::new("/bin/sh").unwrap();
            let args = [
                CString::new("/bin/sh").unwrap(),
                CString::new("-c").unwrap(),
                CString::new("mount -l").unwrap(),
            ];

            // 使用给定参数执行指定程序
            execvp(&program, &args).expect("Failed to execute program");
        }
        Err(err) => eprintln!("Failed to create new process: {:?}", err),
    }
}
```

在上述代码中，我们做了几件事。

我们使用 `unshare`，它创建一个新的挂载命名空间。接着，我们使用 bind 挂载将主机的根目录挂载到根目录下的某个路径。

这会将所有 `rootfs` 的挂载点复制到此位置。对于此代码，我没有这样做，而是直接使用了主机根目录本身。

然后，将 `/proc` 挂载到 `/proc`。

之后，您可以 `chroot` 到该目录。

从那里，您可以将程序/shell 启动到该命名空间中。

## 编写完整的容器代码

以下是完整的容器代码，它创建了全部三个命名空间，并为我们提供了一个在隔离环境中的 Shell：

```rust
extern crate nix;
extern crate libc;
use nix::mount::{mount, MsFlags};
use nix::sched::{clone, unshare, CloneFlags};
use nix::sys::wait::{waitpid, WaitPidFlag};
use nix::unistd::{execvp, chroot};
use nix::sys::signal::{self, Signal};
use std::ffi::CString;
use std::os::unix::prelude::AsRawFd;
//use std::os::unix::io::FromRawFd;
use std::fs;
//use std::os::unix::fs::symlink;
use std::process;

fn network_namespace() {
    // 创建一个新的网络命名空间
    match unsafe { unshare(CloneFlags::CLONE_NEWNET) } {
        Ok(_) => {
            // 在新的网络命名空间内执行网络相关的配置
            println!("我们现在位于新的网络命名空间中！");
        }
        Err(err) => eprintln!("创建新的网络命名空间失败：{:?}", err),
    }
}

fn pid_namespace() {
    // 创建一个新的 PID 命名空间
    match unsafe { unshare(CloneFlags::CLONE_NEWPID) } {
        Ok(_) => {
            // 在新的 PID 命名空间内执行 PID 相关的配置
            println!("我们现在位于新的 PID 命名空间中！");
        }
        Err(err) => eprintln!("创建新的 PID 命名空间失败：{:?}", err),
    }
}

fn mount_namespace() {
    // 创建一个新的挂载命名空间
    match unsafe { unshare(CloneFlags::CLONE_NEWNS) } {
        Ok(_) => {
            // 创建一个新目录用作新的根目录
            fs::create_dir_all("/tmp/newroot").expect("无法创建 /tmp/newroot 目录");
            // 使新挂载命名空间中的挂载点成为私有
            mount(
                None,
                "/",
                None,
                MsFlags::MS_PRIVATE | MsFlags::MS_REC,
                None,
            )
            .expect("无法将挂载点设为私有");
            // 在新的挂载命名空间内将 /proc 文件系统挂载为私有
            mount(
                Some("proc"),
                "/proc",
                Some("proc"),
                MsFlags::MS_PRIVATE,
                None,
            )
            .expect("无法挂载 /proc");
            // 将新根目录设置为当前根目录
            chroot("/").expect("无法更改根目录");
            println!("我们现在位于新的挂载命名空间中！");
        }
        Err(err) => eprintln!("创建新的挂载命名空间失败：{:?}", err),
    }
}

fn child_function() -> isize {
    network_namespace();
    pid_namespace();
    mount_namespace();
    // 在命名空间内执行一个交互式 shell
    let program = CString::new("/bin/sh").unwrap();
    let args = [CString::new("/bin/sh").unwrap()];
    execvp(&program, &args).expect("执行程序失败");
    // execvp 调用会替换当前进程，因此不应执行到此行
    println!("Execvp 执行失败！");
    // 退出子进程
    process::exit(1);
}

fn main() {
    let stack_size = 1024 * 1024; // 子进程的 1MB 栈大小
    let mut child_stack = vec![0; stack_size];
    let flags = CloneFlags::CLONE_NEWNET | CloneFlags::CLONE_NEWPID | CloneFlags::CLONE_NEWNS;
    match unsafe {
        let child_stack_ptr = child_stack.as_mut_ptr();
        let child_stack_slice = std::slice::from_raw_parts_mut(child_stack_ptr, stack_size);
        clone(
            Box::new(child_function),
            child_stack_slice,
            flags,
            None,
        )
    } {
        Ok(child_pid) => {
            if child_pid == nix::unistd::Pid::from_raw(0) {
                // 父进程
                waitpid(child_pid, Some(WaitPidFlag::empty())).expect("等待子进程失败");
                println!("子进程已终止");
            } else {
                // 子进程
                // 为 SIGCHLD 设置信号处理
                unsafe {
                    signal::signal(Signal::SIGCHLD, signal::SigHandler::SigIgn)
                        .expect("设置 SIGCHLD 处理程序失败");
                }
            }
        }
        Err(err) => eprintln!("创建新进程失败：{:?}", err),
    }
}
```

你将看到如下输出：

```
root@instance-1:/home/jain_sm/pid-namespace-test# We are in the new network namespace!
We are in the new PID namespace!
We are in the new mount namespace!
```

以下列表总结了上述代码中每个函数的作用：

-   `network_namespace()`: 此函数仅为网络资源创建一个全新的环境。在这个特殊的空间中，网络接口、IP 地址和路由表与系统的其余部分保持隔离。这就像一个秘密的网络俱乐部，只有特定的进程可以参与其中。为了实现这一点，该函数使用了带有特殊标志 `CloneFlags::CLONE_NEWNET` 的 `unshare()` 函数。

-   `pid_namespace()`: 此函数创建 PID 命名空间，这是一个为进程准备的独特游乐场。在这个空间内，每个进程都获得其自己的一套 PID。这就像给每个进程一个仅在该命名空间内有效的特殊 ID 卡。为了实现这种魔力，该函数同样使用了 `unshare()` 函数，但这次使用的是 `CloneFlags::CLONE_NEWPID` 标志。

-   `mount_namespace()`: 此函数为文件系统创建一个全新的世界。这就像拥有一个独立的宇宙，你可以在其中挂载和卸载文件系统，而不会影响系统的其余部分。为了实现这一点，该函数再次使用 `unshare()` 函数，但这次使用的是 `CloneFlags::CLONE_NEWNS` 标志。它还执行了一些额外的技巧，例如创建一个新的根目录并将挂载点与系统其余部分隔离。它甚至专门为进程相关信息挂载了 `/proc` 文件系统。

-   `child_function()`: 此函数是真正开始行动的地方。它就像是进入命名空间聚会的 VIP 入口。它调用 `network_namespace()`、`pid_namespace()` 和 `mount_namespace()` 函数来设置所需的命名空间。然后，它使用 `execvp()` 函数启动一个交互式 shell。这实际上将子进程替换成了一个漂亮的 shell 进程，这样你就可以在创建好的命名空间内与之对话。是不是很酷？

-   `main()`: 作为程序的大老板，此函数为子进程准备好舞台，并设置所需命名空间的标志。它使用 `clone()` 函数创建一个新的子进程。如果当前运行的是父进程，那么它会耐心等待子进程完成其工作。一旦子进程完成，它会打印一条消息表明这一点。另一方面，如果是子进程，它的任务是为父进程设置一些特殊的信号处理，然后直接进入 `child_function()`。

## 总结

在本章中，我们通过 PID 命名空间、网络命名空间和挂载命名空间的示例，了解了如何在 Rust 中创建隔离的沙箱。基于对这些命名空间的理解，我们探讨了如何在 Rust 中创建这些命名空间，以及如何使用它们创建一个小型容器。