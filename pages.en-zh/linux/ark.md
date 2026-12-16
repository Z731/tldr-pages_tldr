# ark

## English introduction

> KDE's archiving tool.
> More information: <https://docs.kde.org/stable5/en/ark/ark/>.

## 中文介绍

> KDE 归档工具。
> 更多信息：<https://docs.kde.org/stable5/en/ark/ark/>.

## Command examples

- EN: Extract a specific archive into the current directory:

`ark --batch {{path/to/archive}}`

- 中文：将存档解压缩到当前目录：

`ark --batch {{存档名}}`

- EN: Extract an archive into a specific directory:

`ark --batch --destination {{path/to/directory}} {{path/to/archive}}`

- 中文：改变解压缩目录：

`ark --batch --destination {{解压缩目录路径}} {{存档名}}`

- EN: Create an archive if it does not exist and add specific files to it:

`ark --add-to {{path/to/archive}} {{path/to/file1 path/to/file2 ...}}`

- 中文：创建一个原本不存在的存档并向它添加文件：

`ark --add-to {{存档名}} {{文件1}} {{文件2}}`
