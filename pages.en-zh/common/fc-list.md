# fc-list

## English introduction

> List available fonts installed on the system.
> More information: <https://manned.org/fc-list>.

## 中文介绍

> 列出系统上安装的可用字体。
> 更多信息：<https://manned.org/fc-list>.

## Command examples

- EN: Return a list of installed fonts in your system:

`fc-list`

- 中文：返回系统中已安装字体的列表：

`fc-list`

- EN: Return a list of installed fonts with given name:

`fc-list | grep '{{DejaVu Serif}}'`

- 中文：返回具有给定名称的已安装字体的列表：

`fc-list | grep '{{DejaVu Serif}}'`

- EN: Return the number of installed fonts in your system:

`fc-list | wc -l`

- 中文：返回系统中已安装字体的数量：

`fc-list | wc -l`
