# apk

## English introduction

> Alpine Linux package management tool.
> More information: <https://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management>.

## 中文介绍

> Alpine Linux 的包管理工具。
> 更多信息：<https://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management>.

## Command examples

- EN: Update repository indexes from all remote repositories:

`apk update`

- 中文：从所有的远程仓库中更新仓库索引：

`apk update`

- EN: Install a new package:

`apk add {{package}}`

- 中文：安装一个新软件包：

`apk add {{软件包}}`

- EN: Remove a package:

`apk del {{package}}`

- 中文：移除一个软件包：

`apk del {{软件包}}`

- EN: Repair a package or upgrade it without modifying main dependencies:

`apk fix {{package}}`

- 中文：修复或更新软件包而不修改主依赖项：

`apk fix {{软件包}}`

- EN: Search for a package via keywords:

`apk search {{keywords}}`

- 中文：通过关键字查找软件包：

`apk search {{关键字}}`

- EN: Display information about a specific package:

`apk info {{package}}`

- 中文：获取指定软件包的相关信息：

`apk info {{软件包}}`
