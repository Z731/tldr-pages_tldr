# reg compare

## English introduction

> Compare keys and their values in the registry.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/reg-compare>.

## 中文介绍

> 比较注册表中的键和值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/reg-compare>.

## Command examples

- EN: Compare all values under a specific key with a second key:

`reg compare {{first_key_name}} {{second_key_name}}`

- 中文：比较两个键中的所有值：

`reg compare {{第一个键名}} {{第二个键名}}`

- EN: Compare a specific value under two keys:

`reg compare {{first_key_name}} {{second_key_name}} /v {{value}}`

- 中文：比较两个键中指定的值：

`reg compare {{第一个键名}} {{第二个键名}} /v {{值}}`

- EN: Compare all sub keys and values for two keys:

`reg compare {{first_key_name}} {{second_key_name}} /s`

- 中文：比较两个键中的所有子键和值：

`reg compare {{第一个键名}} {{第二个键名}} /s`

- EN: Only output the matches between the specified keys:

`reg compare {{first_key_name}} {{second_key_name}} /os`

- 中文：仅输出指定键之间匹配的结果：

`reg compare {{第一个键名}} {{第二个键名}} /os`

- EN: Output the differences and matches between the specified keys:

`reg compare {{first_key_name}} {{second_key_name}} /oa`

- 中文：输出两个键之间的匹配和差异：

`reg compare {{第一个键名}} {{第二个键名}} /oa`
