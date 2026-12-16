# assoc

## English

> Display or change associations between file extensions and file types.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/assoc>.

- List all associations between file extensions and file types:

`assoc`

- Display the associated file type for a specific extension:

`assoc {{.txt}}`

- Set the associated file type for a specific extension:

`assoc .{{txt}}={{txtfile}}`

- View the output of `assoc` one screen at a time:

`assoc | {{more}}`

## 中文

> 显示或修改文件扩展名关联。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/assoc>.

- 显示所有当前文件扩展名关联的列表：

`assoc`

- 显示指定扩展名的关联文件类型：

`assoc {{.txt}}`

- 将文件扩展名与特定的文件类型关联：

`assoc {{.txt}}={{txtfile}}`
