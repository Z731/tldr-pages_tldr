# radare2

## English introduction

> A set of reverse engineering tools.
> More information: <https://radare.gitbooks.io/radare2book/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a file in write mode without parsing the file format headers:

`radare2 -nw {{path/to/binary}}`

- EN (no matching Chinese example): Debug a program:

`radare2 -d {{path/to/binary}}`

- EN (no matching Chinese example): Run a script before entering the interactive CLI:

`radare2 -i {{path/to/script.r2}} {{path/to/binary}}`

- EN (no matching Chinese example): Show help text for any command in the interactive CLI:

`> {{radare2_command}}?`

- EN (no matching Chinese example): Run a shell command from the interactive CLI:

`> !{{shell_command}}`

- EN (no matching Chinese example): Dump raw bytes of current block to a file:

`> pr > {{path/to/file.bin}}`
