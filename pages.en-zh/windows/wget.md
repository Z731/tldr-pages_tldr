# wget

## English introduction

> In PowerShell, this command may be an alias of `Invoke-WebRequest` when the original `wget` program (<https://www.gnu.org/software/wget>) is not properly installed.

## 中文介绍

> 这是 `wget -p common` 命令的一个别名。
> 更多信息：<https://www.gnu.org/software/wget>.

## Command examples

- EN (no matching Chinese example): Check whether `wget` is properly installed by printing its version number. If this command evaluates into an error, PowerShell may have substituted this command with `Invoke-WebRequest`:

`curl --version`

- EN: View documentation for the original `wget` command:

`tldr wget -p common`

- 中文：原命令的文档在：

`tldr wget -p common`

- EN (no matching Chinese example): View documentation for the original `wget` command in older versions of `tldr` command-line client:

`tldr wget -o common`

- EN (no matching Chinese example): View documentation for PowerShell's `Invoke-WebRequest` command:

`tldr invoke-webrequest`
