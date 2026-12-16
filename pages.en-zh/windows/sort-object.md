# Sort-Object

## English introduction

> Sorts objects by property values.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/sort-object>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Sort the current directory by name:

`Get-ChildItem | Sort-Object`

- EN (no matching Chinese example): Sort the current directory by name descending:

`Get-ChildItem | Sort-Object -Descending`

- EN (no matching Chinese example): Sort items removing duplicates:

`"a", "b", "a" | Sort-Object -Unique`

- EN (no matching Chinese example): Sort the current directory by file length:

`Get-ChildItem | Sort-Object -Property Length`

- EN (no matching Chinese example): Sort processes with the highest memory usage based on their working set (WS) size:

`Get-Process | Sort-Object -Property WS`
