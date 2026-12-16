# reg add

## English introduction

> Add new keys and their values to the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-add>.

## 中文介绍

> 将新的键值添加到注册表中。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-add>.

## Command examples

- EN: Add a new registry key:

`reg add {{key_name}}`

- 中文：添加一个新的注册表键：

`reg add {{键名}}`

- EN: Add a new value under a specific key:

`reg add {{key_name}} /v {{value}}`

- 中文：在指定的键下添加新值：

`reg add {{键名}} /v {{值}}`

- EN: Add a new value with specific data:

`reg add {{key_name}} /d {{data}}`

- 中文：Add a new value with specific data：

`reg add {{键名}} /d {{数据}}`

- EN: Add a new value to a key with a specific data type:

`reg add {{key_name}} /t {{type}}`

- 中文：向具有特定数据类型的键添加新值：

`reg add {{键名}} /t {{类型}}`

- EN: Forcefully overwrite the existing registry value without a prompt:

`reg add {{key_name}} /f`

- 中文：在没有提示的情况下强制覆盖现有的注册表值：

`reg add {{键名}} /f`
