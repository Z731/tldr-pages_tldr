# Measure-Command

## English introduction

> Measures the time it takes to run script blocks and cmdlets.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/measure-command>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Measure the time it takes to run a command:

`Measure-Command { {{command}} }`

- EN (no matching Chinese example): Pipe input to Measure-Command (objects that are piped to `Measure-Command` are available to the script block that is passed to the Expression parameter):

`10, 20, 50 | Measure-Command -Expression { for ($i=0; $i -lt $_; $i++) {$i} }`
