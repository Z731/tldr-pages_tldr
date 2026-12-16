# debuild

## English introduction

> Tool to build a Debian package from source.
> More information: <https://manpages.debian.org/debuild>.

## 中文介绍

> 从源代码构建 `Debian` 软件包的工具。
> 更多信息：<https://manpages.debian.org/debuild>.

## Command examples

- EN: Build the package in the current directory:

`debuild`

- 中文：在当前目录中生成软件包：

`debuild`

- EN: Build a binary package only:

`debuild -b`

- 中文：仅构建二进制包：

`debuild -b`

- EN: Do not run lintian after building the package:

`debuild --no-lintian`

- 中文：生成软件包后，不运行 `lintian`（检查常见打包错误）：

`debuild --no-lintian`
