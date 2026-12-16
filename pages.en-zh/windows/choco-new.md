# choco new

## English introduction

> Generate new package specification files with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-new>.

## 中文介绍

> 使用 Chocolatey 生成新的包规范文件。
> 更多信息：<https://chocolatey.org/docs/commands-new>.

## Command examples

- EN: Create a new package skeleton:

`choco new {{package_name}}`

- 中文：创建一个新的包框架：

`choco new {{包名}}`

- EN: Create a new package with a specific version:

`choco new {{package_name}} --version {{version}}`

- 中文：创建一个新的指定版本的包：

`choco new {{包名}} --version {{版本号}}`

- EN: Create a new package with a specific maintainer name:

`choco new {{package_name}} --maintainer {{maintainer_name}}`

- 中文：创建一个新的包并指定维护者的名字：

`choco new {{包名}} --maintainer {{维护者名字}}`

- EN: Create a new package in a custom output directory:

`choco new {{package_name}} --output-directory {{path/to/directory}}`

- 中文：在指定目录下创建新的包：

`choco new {{包名}} --output-directory {{指定的目录路径}}`

- EN: Create a new package with specific 32-bit and 64-bit installer URLs:

`choco new {{package_name}} url="{{url}}" url64="{{url}}"`

- 中文：创建一个新的包并指定其 32 位版和 64 位版的安装 URL：

`choco new {{package_name}} url="{{url}}" url64="{{url}}"`
