# Show-Markdown

## English introduction

> Shows a Markdown file or string in the console in a friendly way using VT100 escape sequences or in a browser using HTML.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/show-markdown>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Render markdown to console from a file:

`Show-Markdown -Path {{path/to/file}}`

- EN (no matching Chinese example): Render markdown to console from string:

`{{"# Markdown content"}} | Show-Markdown`

- EN (no matching Chinese example): Open Markdown file in a browser:

`Show-Markdown -Path {{path/to/file}} -UseBrowser`
