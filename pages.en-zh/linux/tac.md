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

- EN (no matching Chinese example): Use a specific separator:

`tac --separator {{,}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Use a specific regex as a separator:

`tac --regex --separator {{[,;]}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Use a separator before each file:

`tac --before {{path/to/file1 path/to/file2 ...}}`
