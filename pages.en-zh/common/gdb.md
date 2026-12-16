# gdb

## English introduction

> The GNU Debugger.
> More information: <https://www.gnu.org/software/gdb>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Debug an executable:

`gdb {{executable}}`

- EN (no matching Chinese example): Attach a process to gdb:

`gdb -p {{procID}}`

- EN (no matching Chinese example): Debug with a core file:

`gdb -c {{core}} {{executable}}`

- EN (no matching Chinese example): Execute given GDB commands upon start:

`gdb -ex "{{commands}}" {{executable}}`

- EN (no matching Chinese example): Start gdb and pass arguments to the executable:

`gdb --args {{executable}} {{argument1}} {{argument2}}`
