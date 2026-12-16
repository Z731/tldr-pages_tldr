# stdbuf

## English introduction

> Run a command with modified buffering operations for its standard streams.
> More information: <https://www.gnu.org/software/coreutils/stdbuf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Change the standard input buffer size to 512 KiB:

`stdbuf --input={{512K}} {{command}}`

- EN (no matching Chinese example): Change the standard output buffer to line-buffered:

`stdbuf --output={{L}} {{command}}`

- EN (no matching Chinese example): Change the standard error buffer to unbuffered:

`stdbuf --error={{0}} {{command}}`
