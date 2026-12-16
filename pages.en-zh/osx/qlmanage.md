# qlmanage

## English introduction

> QuickLook server tool.
> More information: <https://ss64.com/osx/qlmanage.html>.

## 中文介绍

> QuickLook 服务器工具。
> 更多信息：<https://ss64.com/osx/qlmanage.html>.

## Command examples

- EN: Display QuickLook for one or multiple files:

`qlmanage -p {{filename}} {{filename2}}`

- 中文：快速显示一个或多个文件：

`qlmanage -p {{文件名}} {{文件名 2}}`

- EN: Compute 300px wide PNG thumbnails of all JPEGs in the current directory and put them in a directory:

`qlmanage {{*.jpg}} -t -s {{300}} {{path/to/directory}}`

- 中文：计算生成当前目录中所有 jpeg 文件的缩略图，300px 宽 png 格式，并将它们放在一个指定目录中：

`qlmanage {{*.jpg}} -t -s {{300}} {{指定目录}}`

- EN: Reset QuickLook:

`qlmanage -r`

- 中文：重置快速查看：

`qlmanage -r`
