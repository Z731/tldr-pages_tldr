# xsel

## English introduction

> X11 selection and clipboard manipulation tool.
> More information: <https://manned.org/xsel>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Use a command's output as input of the clip[b]oard (equivalent to `Ctrl + C`):

`echo 123 | xsel -ib`

- EN (no matching Chinese example): Use the contents of a file as input of the clipboard:

`cat {{path/to/file}} | xsel -ib`

- EN (no matching Chinese example): Output the clipboard's contents into the terminal (equivalent to `Ctrl + V`):

`xsel -ob`

- EN (no matching Chinese example): Output the clipboard's contents into a file:

`xsel -ob > {{path/to/file}}`

- EN (no matching Chinese example): Clear the clipboard:

`xsel -cb`

- EN (no matching Chinese example): Output the X11 primary selection's contents into the terminal (equivalent to a mouse middle-click):

`xsel -op`
