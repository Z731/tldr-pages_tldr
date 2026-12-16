# assoc

## English introduction

> Display or change associations between file extensions and file types.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/assoc>.

## 中文介绍

> 显示或修改文件扩展名关联。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/assoc>.

## Command examples

- EN: List all associations between file extensions and file types:

`assoc`

- 中文：显示所有当前文件扩展名关联的列表：

`assoc`

- EN: Display the associated file type for a specific extension:

`assoc {{.txt}}`

- 中文：显示指定扩展名的关联文件类型：

`assoc {{.txt}}`

- EN (no matching Chinese example): Set the associated file type for a specific extension:

`assoc .{{txt}}={{txtfile}}`

- EN (no matching Chinese example): View the output of `assoc` one screen at a time:

`assoc | {{more}}`

- 中文（无匹配英文示例）：将文件扩展名与特定的文件类型关联：

`assoc {{.txt}}={{txtfile}}`
