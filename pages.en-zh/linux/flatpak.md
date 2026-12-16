# flatpak

## English introduction

> Build, install and run flatpak applications and runtimes.
> More information: <https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak>.

## 中文介绍

> 构建、安装和运行 Flatpak 应用和运行时。
> 更多信息：<https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak>.

## Command examples

- EN: Run an installed application:

`flatpak run {{name}}`

- 中文：运行已安装应用：

`flatpak run {{应用名}}`

- EN: Install an application from a remote source:

`flatpak install {{remote}} {{name}}`

- 中文：从远程源安装应用：

`flatpak install {{远程源名}} {{应用名}}`

- EN: List all installed applications and runtimes:

`flatpak list`

- 中文：列出所有应用和运行时：

`flatpak list`

- EN: Update all installed applications and runtimes:

`flatpak update`

- 中文：更新所有已安装的应用和运行时：

`flatpak update`

- EN: Add a remote source:

`flatpak remote-add --if-not-exists {{remote_name}} {{remote_url}}`

- 中文：添加远程源：

`flatpak remote-add --if-not-exists {{远程源名}} {{远程源网址}}`

- 中文（无匹配英文示例）：列出所有已配置的远程源：

`flatpak remote-list`

- EN: Remove an installed application:

`flatpak remove {{name}}`

- 中文：移除一个已安装的应用程序：

`flatpak remove {{应用名}}`

- EN (no matching Chinese example): Remove all unused applications:

`flatpak remove --unused`

- EN: Show information about an installed application:

`flatpak info {{name}}`

- 中文：显示一个已安装的应用程序的信息：

`flatpak info {{应用名}}`
