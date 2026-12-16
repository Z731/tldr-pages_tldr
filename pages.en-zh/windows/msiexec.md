# msiexec

## English introduction

> Install, update, repair, or uninstall Windows programs using MSI and MSP package files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/msiexec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install a program from its MSI package:

`msiexec /package {{path/to/file.msi}}`

- EN (no matching Chinese example): Install a MSI package from a website:

`msiexec /package {{https://example.com/installer.msi}}`

- EN (no matching Chinese example): Install a MSP patch file:

`msiexec /update {{path/to/file.msp}}`

- EN (no matching Chinese example): Uninstall a program or patch using their respective MSI or MSP file:

`msiexec /uninstall {{path/to/file}}`
