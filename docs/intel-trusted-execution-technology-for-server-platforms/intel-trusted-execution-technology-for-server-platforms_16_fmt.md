# 受信任的平台模块（TPM）与度量启动

每次 VMware ESXi 服务器启动时，都会检查 TPM 是否已启用但未被拥有。如果是，它将执行获取所有权操作，以确立自身为 TPM 所有者。之后，它会检查英特尔 TXT 是否已启用，如果已启用，VMM 会执行度量启动并进入安全模式。请注意，这意味着你可以在启用 TPM 和/或启用英特尔 TXT 之前安装 ESXi——但我仍然建议你按照预定顺序操作。

因此，在完成 BIOS 设置步骤（参见本章开头的“BIOS 设置”）后，新服务器即可准备加载 ESXi。如果你正在重新配置服务器（即，在安装了不同的操作系统/VMM 后安装 ESXi），则需要在安装 ESXi 之前，在 BIOS 菜单中执行 `Clear TPM Ownership`（清除 TPM 所有权）操作，并重新启用 TPM。

## Linux 示例（Ubuntu）

安装操作系统后，请按照以下步骤启用英特尔 TXT 度量启动。如前所述，根据操作系统版本的不同，这些步骤可能不再需要。

1.  安装 TBOOT。

    a.  安装模块。

        ```
        $ apt-get install tboot
        ```

    b.  切换到 `/boot` 目录。

    c.  确认 `tboot.gz` 文件存在。

2.  将 SINIT ACM 复制到 `/boot` 目录。

    -   对于 5600 系列平台，你需要从 `http://software.intel.com/en-us/articles/intel-trusted-execution-technology/` 下载 SINIT ACM（`X5600_SINIT_16.BIN`）（向下滚动到“服务器平台”）。

    -   对于较新的平台，BIOS 映像中包含 SINIT ACM；不过，你也可以从同一个网站下载最新的 SINIT ACM，操作系统将使用最新版本。

3.  安装并验证 TCG 软件栈。

    a.  安装。

        ```
        $ apt-get install trousers
        $ apt-get install trousers-dbg
        $ apt-get update
        ```

    b.  通过运行 `TCSD` 守护进程来验证它们。

        ```
        $ tcsd
        ```

4.  编辑 GRUB 菜单。最好复制一个菜单项，然后进行修改。要修改以下 grub 菜单项：

    ```
    title    Ubuntu 11.10, kernel 3.0.0-12-server
    kernel   /boot/vmlinuz-3.0.0-12-server root=/dev/sda1 ro quiet splash
    initrd   /boot/initrd.img-3.0.0-server
    quiet
    ```

    a.  修改 `title` 以指明受信任启动。

    b.  将 `kernel` 和 `initrd` 行更改为模块。

    c.  在这些模块定义之前添加 `kernel   /boot/tboot.gz logging=memory`。

    d.  在这些模块定义之后，为平台添加 SINIT 模块；例如：

        ```
        Module   /boot/X5600_SINIT_16.BIN
        ```

    e.  修改后的 grub 菜单项应如下所示：

        ```
        title    Trusted Boot - Ubuntu 11.10, kernel 3.0.0-12-server
        kernel   /boot/tboot.gz logging=memory
        module   /boot/vmlinuz-3.0.0-12-server root=/dev/sda1 ro quiet splash
        module   /boot/initrd.img-3.0.0-server
        module   /boot/X5600_SINIT_16.BIN
        ```

5.  验证平台是否执行了度量启动。

    a.  重新启动服务器。

        ```
        $ reboot
        ```

    b.  从 grub 菜单中选择新的菜单项。

    c.  运行 `TXT-stat`；它应显示 `TXT Measured Launch = TRUE`。

        ```
        $ tcsd
        $ txt-stat
        ```

    d.  查询设备文件以读取 PCR（PCR 17、18 和 19 将被填充。如果没有，这些 PCR 的值将包含默认值 `FF FF FF . . . FF`）。

        ```
        $ cat /sys/class/misc/tpm0/device/pcrs
        ```

如果这些步骤成功，平台执行了度量启动，且 PCR 17-19 包含了 SINIT 和操作系统的度量值。