# xattr

## English introduction

> Utility to work with extended filesystem attributes.
> More information: <https://ss64.com/osx/xattr.html>.

## 中文介绍

> 用于扩展文件系统属性的实用程序。
> 更多信息：<https://ss64.com/osx/xattr.html>.

## Command examples

- EN: List key:value extended attributes for a given file:

`xattr -l {{file}}`

- 中文：列出 键：值 列表，显示指定文件的值扩展属性：

`xattr -l {{文件名}}`

- EN: Write an attribute for a given file:

`xattr -w {{attribute_key}} {{attribute_value}} {{file}}`

- 中文：为给定文件写入属性：

`xattr -w {{属性键名}} {{属性值}} {{文件名}}`

- EN: Delete an attribute from a given file:

`xattr -d {{com.apple.quarantine}} {{file}}`

- 中文：从给定文件中删除属性：

`xattr -d {{com.apple.quarantine}} {{文件名}}`

- EN: Delete all extended attributes from a given file:

`xattr -c {{file}}`

- 中文：从给定文件中删除所有扩展属性：

`xattr -c {{文件名}}`

- EN: Recursively delete an attribute in a given directory:

`xattr -rd {{attribute_key}} {{directory}}`

- 中文：递归删除给定目录中文件的属性：

`xattr -rd {{属性键名}} {{目录}}`
