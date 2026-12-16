# reg query

## English introduction

> Display the values of keys and sub keys in the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-query>.

## 中文介绍

> 显示注册表中键和子键的值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-query>.

## Command examples

- EN: Display all values of a key:

`reg query {{key_name}}`

- 中文：显示一个键中的所有值：

`reg query {{键名}}`

- EN: Display a specific value of a key:

`reg query {{key_name}} /v {{value}}`

- 中文：显示键中指定的值：

`reg query {{键名}} /v {{值}}`

- EN: Display all values of a key and its sub keys:

`reg query {{key_name}} /s`

- 中文：显示指定键和其子键中的所有的值：

`reg query {{键名}} /s`

- EN: Search for keys and values matching a specific pattern:

`reg query {{key_name}} /f "{{query_pattern}}"`

- 中文：搜索与特定模式匹配的键和值：

`reg query {{键名}} /f "{{查询语句}}"`

- EN: Display a value of a key matching a specified data type:

`reg query {{key_name}} /t {{type}}`

- 中文：显示与指定数据类型匹配的键的值：

`reg query {{键名}} /t {{类型}}`
