# Invoke-Item

## English introduction

> Open files in their respective default programs.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/invoke-item>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a file in its default program:

`Invoke-Item -Path {{path/to/file}}`

- EN (no matching Chinese example): Open all files inside a directory:

`Invoke-Item -Path {{path/to/directory/*}}`

- EN (no matching Chinese example): Open all PNGs inside a directory:

`Invoke-Item -Path {{path/to/directory/*.png}}`

- EN (no matching Chinese example): Open all files inside a directory containing a specific keyword:

`Invoke-Item -Path {{path/to/directory/*}} -Include {{*keyword*}}`

- EN (no matching Chinese example): Open all files inside a directory except those containing a specific keyword:

`Invoke-Item -Path {{path/to/directory/*}} -Exclude {{*keyword*}}`

- EN (no matching Chinese example): Perform a dry run to determine which files will be opened inside a directory through `Invoke-Item`:

`Invoke-Item -Path {{path/to/directory/*}} -WhatIf`
