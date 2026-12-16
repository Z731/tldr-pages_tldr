# subst

## English introduction

> Associates a path with a virtual drive letter.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/subst>.

## 中文介绍

> 将路径与虚拟驱动器号关联。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/subst>.

## Command examples

- EN: List active associations:

`subst`

- 中文：列出已激活的关联：

`subst`

- EN: Add an association:

`subst {{Z:}} {{C:\Python2.7}}`

- 中文：添加一个关联：

`subst {{Z:}} {{C:\Python2.7}}`

- EN: Remove an association:

`subst {{Z:}} /d`

- 中文：删除一个关联：

`subst {{Z:}} /d`
