# wsl

## English introduction

> Manage the Windows Subsystem for Linux from the command-line.
> More information: <https://learn.microsoft.com/windows/wsl/reference>.

## 中文介绍

> 从命令行管理适用于 Linux 的 Windows 子系统。
> 更多信息：<https://learn.microsoft.com/windows/wsl/reference>.

## Command examples

- EN: Start a Linux shell (in the default distribution):

`wsl {{shell_command}}`

- 中文：启动 Linux Shell（在默认发行版中）：

`wsl {{shell_命令}}`

- EN: Run a Linux command without using a shell:

`wsl --exec {{command}} {{command_arguments}}`

- 中文：在不使用 Shell 的情况下运行 Linux 命令：

`wsl --exec {{命令}} {{命令参数}}`

- EN: Specify a particular distribution:

`wsl --distribution {{distribution}} {{shell_command}}`

- 中文：指定特定的发行版：

`wsl --distribution {{发行版}} {{shell_命令}}`

- EN: List available distributions:

`wsl --list`

- 中文：列出所有可用发行版：

`wsl --list`

- EN: Export a distribution to a `.tar` file:

`wsl --export {{distribution}} {{path/to/distro_fs.tar}}`

- 中文：将发行版导出到 .tar 文件：

`wsl --export {{发行版}} {{路径/distro_fs.tar}}`

- EN: Import a distribution from a `.tar` file:

`wsl --import {{distribution}} {{path/to/install_location}} {{path/to/distro_fs.tar}}`

- 中文：从 .tar 文件导入发行版：

`wsl --import {{发行版}} {{路径/安装位置}} {{路径/distro_fs.tar}}`

- EN: Change the version of wsl used for the specified distribution:

`wsl --set-version {{distribution}} {{version}}`

- 中文：更改指定发行版的版本：

`wsl --set-version {{发行版}} {{版本}}`

- EN: Shut down Windows Subsystem for Linux:

`wsl --shutdown`

- 中文：关闭适用于 Linux 的 Windows 子系统：

`wsl --shutdown`
