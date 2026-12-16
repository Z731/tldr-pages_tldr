# tac

## English introduction

> Display and concatenate files with lines in reversed order.
> See also: `cat`.
> More information: <https://www.gnu.org/software/coreutils/tac>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Concatenate specific files in reversed order:

`tac {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Display `stdin` in reversed order:

`{{cat path/to/file}} | tac`

- EN (no matching Chinese example): Use a specific [s]eparator:

`tac -s {{separator}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Use a specific [r]egex as a [s]eparator:

`tac -r -s {{separator}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Use a separator [b]efore each file:

`tac -b {{path/to/file1 path/to/file2 ...}}`
