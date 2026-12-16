# history

## English introduction

> Command-line history.
> More information: <https://www.gnu.org/software/bash/manual/html_node/Bash-History-Builtins.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the commands history list with line numbers:

`history`

- EN (no matching Chinese example): Display the last 20 commands (in `zsh` it displays all commands starting from the 20th):

`history {{20}}`

- EN (no matching Chinese example): Clear the commands history list (only for current `bash` shell):

`history -c`

- EN (no matching Chinese example): Overwrite history file with history of current `bash` shell (often combined with `history -c` to purge history):

`history -w`

- EN (no matching Chinese example): Delete the history entry at the specified offset:

`history -d {{offset}}`
