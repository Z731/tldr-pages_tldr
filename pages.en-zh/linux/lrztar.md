# lrztar

## English introduction

> A wrapper for `lrzip` to simplify compression of directories.
> See also: `tar`, `lrzuntar`, `lrunzip`.
> More information: <https://manned.org/lrztar>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Archive a directory with `tar`, then compress:

`lrztar {{path/to/directory}}`

- EN (no matching Chinese example): Same as above, with ZPAQ - extreme compression, but very slow:

`lrztar -z {{path/to/directory}}`

- EN (no matching Chinese example): Specify the output file:

`lrztar -o {{path/to/file}} {{path/to/directory}}`

- EN (no matching Chinese example): Override the number of processor threads to use:

`lrztar -p {{8}} {{path/to/directory}}`

- EN (no matching Chinese example): Force overwriting of existing files:

`lrztar -f {{path/to/directory}}`
