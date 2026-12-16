# reg copy

## English

> Copy keys and their values in the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-copy>.

- Copy a registry key to a new registry location:

`reg copy {{old_key_name}} {{new_key_name}}`

- Copy a registry key recursively to a new registry location:

`reg copy {{old_key_name}} {{new_key_name}} /s`

- Forcefully copy a registry key without a prompt:

`reg copy {{old_key_name}} {{new_key_name}} /f`

## 中文

> 复制注册表中的键和值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-copy>.

- 将注册表键复制到新的注册表位置：

`reg copy {{旧键名}} {{新键名}}`

- 递归将注册表键复制到新的注册表位置：

`reg copy {{旧键名}} {{新键名}} /s`

- 在没有提示的情况下强制复制注册表键：

`reg copy {{旧键名}} {{新键名}} /f`
