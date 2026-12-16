# arch-chroot

## English introduction

> Enhanced `chroot` command to help in the Arch Linux installation process.
> More information: <https://man.archlinux.org/man/arch-chroot.8>.

## 中文介绍

> 辅助 Arch Linux 安装流程的更强 `chroot` 命令。
> 更多信息：<https://man.archlinux.org/man/arch-chroot.8>.

## Command examples

- EN: Start an interactive shell (`bash`, by default) in a new root directory:

`arch-chroot {{path/to/new/root}}`

- 中文：在新的根目录下开启一个交互外壳程序（默认是 `bash`）：

`arch-chroot {{新根目录}}`

- EN: Specify the user (other than the current user) to run the shell as:

`arch-chroot -u {{user}} {{path/to/new/root}}`

- 中文：指定除当前用户外的其他用户来运行外壳程序：

`arch-chroot -u {{用户名}} {{新根目录}}`

- EN: Run a custom command (instead of the default `bash`) in the new root directory:

`arch-chroot {{path/to/new/root}} {{command}} {{command_arguments}}`

- 中文：在新的根目录下运行一个自定义命令（取代默认的 `bash`）：

`arch-chroot {{新根目录}} {{命令}} {{命令参数}}`

- EN: Specify the shell, other than the default `bash` (in this case, the `zsh` package should have been installed in the target system):

`arch-chroot {{path/to/new/root}} {{zsh}}`

- 中文：指定除默认的 `bash` 以外的外壳程序（以下例子需要现在目标系统中先安装 `zsh`）：

`arch-chroot {{新根目录}} {{zsh}}`
