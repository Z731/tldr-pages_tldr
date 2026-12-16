# rich

## English introduction

> Rich CLI is a toolbox for fancy output in the terminal.
> More information: <https://github.com/Textualize/rich-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a file with syntax highlighting:

`rich {{path/to/file.py}}`

- EN (no matching Chinese example): Add line numbers, and indentation guides:

`rich {{path/to/file.py}} --line-number --guides`

- EN (no matching Chinese example): Apply a theme:

`rich {{path/to/file.py}} --theme {{monokai}}`

- EN (no matching Chinese example): Display a file in an interactive pager:

`rich {{path/to/file.py}} --pager`

- EN (no matching Chinese example): Display contents from a URL:

`rich {{https://raw.githubusercontent.com/Textualize/rich-cli/main/README.md}} --markdown --pager`

- EN (no matching Chinese example): Export a file as HTML:

`rich {{path/to/file.md}} --export-html {{path/to/file.html}}`

- EN (no matching Chinese example): Display text with formatting tags, custom alignment, and line width:

`rich --print {{"Hello [green on black]Stylized[/green on black] [bold]World[/bold]"}} --{{left|center|right}} --width {{10}}`
