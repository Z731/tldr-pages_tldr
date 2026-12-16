# lvs

## English introduction

> Display information about logical volumes.
> See also: `lvm`.
> More information: <https://man7.org/linux/man-pages/man8/lvs.8.html>.

## 中文介绍

> 显示逻辑卷信息。
> 另见：`lvm`.
> 更多信息：<https://man7.org/linux/man-pages/man8/lvs.8.html>.

## Command examples

- EN: Display information about logical volumes:

`lvs`

- 中文：显示逻辑卷信息：

`lvs`

- EN: Display all logical volumes:

`lvs -a`

- 中文：显示所有逻辑卷：

`lvs -a`

- EN: Change default display to show more details:

`lvs -v`

- 中文：改变默认显示以显示更多细节：

`lvs -v`

- EN: Display only specific fields:

`lvs -o {{field_name_1}},{{field_name_2}}`

- 中文：只显示特定字段：

`lvs -o {{域名 1}},{{域名 2}}`

- EN: Append field to default display:

`lvs -o +{{field_name}}`

- 中文：将字段附加到显示：

`lvs -o +{{域名}}`

- EN: Suppress heading line:

`lvs --noheadings`

- 中文：抑制标题行：

`lvs --noheadings`

- EN: Use a separator to separate fields:

`lvs --separator {{=}}`

- 中文：使用特殊分隔符分隔特定字段：

`lvs --separator {{=}}`
