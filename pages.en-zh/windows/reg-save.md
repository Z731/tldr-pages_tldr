# reg save

## English introduction

> Save a registry key, its sub keys and values to a file.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-save>.

## 中文介绍

> 将注册表键、子键的所有值保存到一个文件中。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-save>.

## Command examples

- EN: Save a registry key, its sub keys and values to a specific file:

`reg save {{key_name}} {{path/to/file}}`

- 中文：将注册表键、子键的所有值保存到一个文件中：

`reg save {{键名}} {{文件的路径}}`

- EN: Forcefully overwrite an existing file without a prompt:

`reg save {{key_name}} {{path/to/file}} /y`

- 中文：在没有提示的情况下强制覆盖现有文件：

`reg save {{键名}} {{文件的路径}} /y`
