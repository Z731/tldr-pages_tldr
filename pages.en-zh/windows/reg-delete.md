# reg delete

## English

> Delete keys or their values from the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-delete>.

- Delete a specific registry key:

`reg delete {{key_name}}`

- Delete a value under a specific key:

`reg delete {{key_name}} /v {{value}}`

- Delete all values recursively under the specified key:

`reg delete {{key_name}} /va`

- Forcefully delete all values recursively under a key without a prompt:

`reg delete {{key_name}} /f /va`

## 中文

> 从注册表中删除键和值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-delete>.

- 删除一个指定的键：

`reg delete {{键名}}`

- 删除键中指定的值：

`reg delete {{键名}} /v {{值}}`

- 递归删除指定键下所有的值：

`reg delete {{键名}} /va`

- 在没有提示的情况下递归删除键中所有的值：

`reg delete {{键名}} /f /va`
