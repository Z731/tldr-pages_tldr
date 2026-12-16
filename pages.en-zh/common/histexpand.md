# history expansion

## English introduction

> Reuse and expand the shell history in `sh`, `bash`, `zsh`, `rbash` and `ksh`.
> More information: <https://www.gnu.org/software/bash/manual/html_node/History-Interaction>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run the previous command as root (`!!` is replaced by the previous command):

`sudo !!`

- EN (no matching Chinese example): Run a command with the last argument of the previous command:

`{{command}} !$`

- EN (no matching Chinese example): Run a command with the first argument of the previous command:

`{{command}} !^`

- EN (no matching Chinese example): Run the Nth command of the history:

`!{{n}}`

- EN (no matching Chinese example): Run the command `n` lines back in the history:

`!-{{n}}`

- EN (no matching Chinese example): Run the most recent command containing `string`:

`!?{{string}}?`

- EN (no matching Chinese example): Run the previous command, replacing `string1` with `string2`:

`^{{string1}}^{{string2}}^`

- EN (no matching Chinese example): Perform a history expansion, but print the command that would be run instead of actually running it:

`{{!-n}}:p`
