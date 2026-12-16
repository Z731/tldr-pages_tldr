# hexyl

## English introduction

> A simple hex viewer for the terminal. Uses colored output to distinguish different categories of bytes.
> More information: <https://github.com/sharkdp/hexyl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the hexadecimal representation of a file:

`hexyl {{path/to/file}}`

- EN (no matching Chinese example): Print the hexadecimal representation of the first n bytes of a file:

`hexyl -n {{n}} {{path/to/file}}`

- EN (no matching Chinese example): Print bytes 512 through 1024 of a file:

`hexyl -r {{512}}:{{1024}} {{path/to/file}}`

- EN (no matching Chinese example): Print 512 bytes starting at the 1024th byte:

`hexyl -r {{1024}}:+{{512}} {{path/to/file}}`
