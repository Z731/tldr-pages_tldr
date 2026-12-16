# Stop-Service

## English introduction

> Stops one or more running services.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/stop-service>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Stop a service on the local computer:

`Stop-Service -Name {{service_name}}`

- EN (no matching Chinese example): Stop a service by using the display name:

`Stop-Service -DisplayName "{{name}}"`

- EN (no matching Chinese example): Stop a service that has dependent services:

`Stop-Service -Name {{service_name}} -Force -Confirm`
