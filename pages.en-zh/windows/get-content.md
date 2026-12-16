# Get-Content

## English introduction

> Get the content of the item at the specified location.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-content>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the content of a file:

`Get-Content -Path {{path/to/file}}`

- EN (no matching Chinese example): Display the first few lines of a file:

`Get-Content -Path {{path/to/file}} -TotalCount {{count}}`

- EN (no matching Chinese example): Display the content of the file and keep reading from it until `Ctrl + C` is pressed:

`Get-Content -Path {{path/to/file}} -Wait`
