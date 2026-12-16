# Start-Service

## English introduction

> Starts one or more stopped services.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/start-service>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a service by using its name:

`Start-Service -Name {{service_name}}`

- EN (no matching Chinese example): Display information without starting a service:

`Start-Service -DisplayName *{{name}}* -WhatIf`

- EN (no matching Chinese example): Start a disabled service:

`Set-Service {{service_name}} -StartupType {{manual}}; Start-Service {{service_name}}`
