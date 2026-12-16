# reg copy

## English introduction

> Copy keys and their values in the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-copy>.

## 中文介绍

> 复制注册表中的键和值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-copy>.

## Command examples

- EN: Copy a registry key to a new registry location:

`reg copy {{old_key_name}} {{new_key_name}}`

- 中文：将注册表键复制到新的注册表位置：

`reg copy {{旧键名}} {{新键名}}`

- EN: Copy a registry key recursively to a new registry location:

`reg copy {{old_key_name}} {{new_key_name}} /s`

- 中文：递归将注册表键复制到新的注册表位置：

`reg copy {{旧键名}} {{新键名}} /s`

- EN: Forcefully copy a registry key without a prompt:

`reg copy {{old_key_name}} {{new_key_name}} /f`

- 中文：在没有提示的情况下强制复制注册表键：

`reg copy {{旧键名}} {{新键名}} /f`
