# reg restore

## English introduction

> Restore a key and its values from a backup file.
> See `reg-save` for more information.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-restore>.

## 中文介绍

> 从备份文件中恢复键和值。
> 参见 `reg-save` 来获取更多的信息。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-restore>.

## Command examples

- EN: Overwrite a specified key with data from a backup file:

`reg restore {{key_name}} {{path/to/file}}`

- 中文：使用备份文件中的数据覆盖指定的键：

`reg restore {{键名}} {{文件路径}}`
