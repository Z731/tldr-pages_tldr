# apt-file

## English introduction

> Search for files in apt packages, including ones not yet installed.
> More information: <https://manpages.debian.org/latest/apt-file/apt-file.1.html>.

## 中文介绍

> 在 apt 软件包中查找文件，其中也包括未安装的软件。
> 更多信息：<https://manpages.debian.org/latest/apt-file/apt-file.1.html>.

## Command examples

- EN: Update the metadata database:

`sudo apt update`

- 中文：更新元数据的数据库：

`sudo apt update`

- EN: Search for packages that contain the specified file or path:

`apt-file {{search|find}} {{partial_path/to/file}}`

- 中文：查找包含指定文件或路径的软件包：

`apt-file {{search|find}} {{文件路径}}`

- EN: List the contents of a specific package:

`apt-file {{show|list}} {{package_name}}`

- 中文：列出指定包的内容：

`apt-file {{show|list}} {{软件包名}}`

- EN: Search for packages that match the `regular_expression`:

`apt-file {{search|find}} --regexp {{regular_expression}}`

- 中文：查找符合给定 `pattern` 中正则表达式的软件包：

`apt-file {{search|find}} --regexp {{正则表达式}}`
