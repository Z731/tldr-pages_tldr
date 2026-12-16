# Set-Date

## English introduction

> Changes the system time on the computer to a time that you specify.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/set-date>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add three days to the system date:

`Set-Date -Date (Get-Date).AddDays({{3}})`

- EN (no matching Chinese example): Set the system clock back 10 minutes:

`Set-Date -Adjust -0:10:0 -DisplayHint Time`

- EN (no matching Chinese example): Add 90 minutes to the system clock:

`$90mins = New-TimeSpan -Minutes {{90}}; Set-Date -Adjust $90mins`
