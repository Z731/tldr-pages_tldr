# powershell

## English introduction

> Command-line shell and scripting language designed especially for system administration.
> See also: `pwsh`.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/powershell>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive shell session:

`powershell`

- EN (no matching Chinese example): Start an interactive shell session without loading startup configs:

`powershell -NoProfile`

- EN (no matching Chinese example): Execute specific commands:

`powershell -Command "{{echo 'powershell is executed'}}"`

- EN (no matching Chinese example): Execute a specific script:

`powershell -File {{path/to/script.ps1}}`

- EN (no matching Chinese example): Start a session with a specific version of PowerShell:

`powershell -Version {{version}}`

- EN (no matching Chinese example): Prevent a shell from exit after running startup commands:

`powershell -NoExit`

- EN (no matching Chinese example): Describe the format of data sent to PowerShell:

`powershell -InputFormat {{Text|XML}}`

- EN (no matching Chinese example): Determine how an output from PowerShell is formatted:

`powershell -OutputFormat {{Text|XML}}`
