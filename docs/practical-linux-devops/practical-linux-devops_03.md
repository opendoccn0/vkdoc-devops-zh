# SCP

有时你需要将文件从一台 Linux 机器移动到另一台。你可以通过电子邮件发送给自己，但我发现 `SCP` 工具是移动文件的最佳方式。它使用 `SSH` 将文件或文件夹从一台系统复制到另一台系统，无需使用 `FTP` 或其他方式：

```
$ scp /path/to/local_file username@remote_host:/path/to/remote_file
```

你可以通过添加 `-r`（递归）标志，使用 `SCP` 复制整个目录：

```
$ scp -r /path/to/local_folder username@remote_host:/path/to/remote_folder
```

