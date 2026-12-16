# Resolve-Path

## English introduction

> Resolves the wildcard characters in a path, and displays the path contents.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/resolve-path>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Resolve the home folder path:

`Resolve-Path {{~}}`

- EN (no matching Chinese example): Resolve a UNC path:

`Resolve-Path -Path "\\{{hostname}}\{{path/to/file}}"`

- EN (no matching Chinese example): Get relative paths:

`Resolve-Path -Path {{path/to/file_or_directory}} -Relative`
