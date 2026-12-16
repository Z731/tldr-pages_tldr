# Get-Acl

## English introduction

> Gets the security descriptor for a resource, such as a file or registry key.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.security/get-acl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the ACL for a specific directory:

`Get-Acl {{path/to/directory}}`

- EN (no matching Chinese example): Get an ACL for a registry key:

`Get-Acl -Path {{HKLM:\System\CurrentControlSet\Control}} | Format-List`
