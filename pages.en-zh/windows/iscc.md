# iscc

## English introduction

> Compiler for Inno Setup installers.
> It compiles an Inno Setup scripts into an Windows installer executable.
> More information: <https://jrsoftware.org/isinfo.php>.

## 中文介绍

> Inno Setup 安装程序的编译器。
> 它将 Inno Setup 脚本编译为 Windows 安装程序可执行文件。
> 更多信息：<https://jrsoftware.org/isinfo.php>.

## Command examples

- EN: Compile an Inno Setup script:

`iscc {{path/to/file.iss}}`

- 中文：编译一个 Inno Setup 脚本：

`iscc {{脚本路径.iss}}`

- EN: Quietly compile an Inno Setup installer:

`iscc /Q {{path/to/file.iss}}`

- 中文：静默编译一个 Inno Setup 安装程序：

`iscc /Q {{脚本路径.iss}}`

- EN: Compile a signed Inno Setup installer:

`iscc /S={{name}}={{command}} {{path/to/file.iss}}`

- 中文：编译已签名的 Inno Setup 安装程序：

`iscc /S={{名称}}={{命令}} {{脚本路径.iss}}`
