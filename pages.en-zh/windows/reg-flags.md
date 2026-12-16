# reg flags

## English introduction

> Display or set flags on registry keys.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-flags>.

## 中文介绍

> 显示或设置注册表键的标志。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-flags>.

## Command examples

- EN: Display current flags for a specific key:

`reg flags {{key_name}} query`

- 中文：显示当前指定键的标志：

`reg flags {{键名}} query`

- EN: Display help and available flag types:

`reg flags /?`

- 中文：显示帮助和可用的标志类型：

`reg flags /?`

- EN: Set specified space-separated flags, and unset unmentioned flags, for a specific key:

`reg flags {{key_name}} set {{flag_names}}`

- 中文：为特定键设置指定以空格分隔的标志，并取消设置未提及的标志：

`reg flags {{键名}} set {{标志 1 标志 2 ..}}`

- EN: Set specified flags for a specific key and its sub keys:

`reg flags {{key_name}} set {{flag_names}} /s`

- 中文：为指定的键和其子键设置标志：

`reg flags {{键名}} set {{标志}} /s`
