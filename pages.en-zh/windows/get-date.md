# Get-Date

## English introduction

> Gets the current date and time.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-date>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the current date and time:

`Get-Date`

- EN (no matching Chinese example): Display the current date and time with a .NET format specifier:

`Get-Date -Format "{{yyyy-MM-dd HH:mm:ss}}"`

- EN (no matching Chinese example): Display the current date and time in UTC and ISO 8601 format:

`(Get-Date).ToUniversalTime()`

- EN (no matching Chinese example): Convert a Unix timestamp:

`Get-Date -UnixTimeSeconds {{1577836800}}`
