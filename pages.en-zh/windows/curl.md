# curl

## English introduction

> In PowerShell, this command may be an alias of `Invoke-WebRequest` when the original `curl` program (<https://curl.se>) is not properly installed.

## 中文介绍

> 这是 `curl -p common` 命令的一个别名。
> 更多信息：<https://curl.se>.

## Command examples

- EN (no matching Chinese example): Check whether `curl` is properly installed by printing its version number. If this command evaluates into an error, PowerShell may have substituted this command with `Invoke-WebRequest`:

`curl --version`

- EN: View documentation for the original `curl` command:

`tldr curl -p common`

- 中文：原命令的文档在：

`tldr curl -p common`

- EN (no matching Chinese example): View documentation for the original `curl` command in older versions of `tldr` command-line client:

`tldr curl -o common`

- EN (no matching Chinese example): View documentation for PowerShell's `Invoke-WebRequest` command:

`tldr invoke-webrequest`
