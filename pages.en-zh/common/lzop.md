# lzop

## English introduction

> Compress or decompress files with LZO compression.
> More information: <https://www.lzop.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file into a new file with the `.lzo` suffix:

`lzop {{path/to/file}}`

- EN (no matching Chinese example): Decompress a file:

`lzop -d {{path/to/file}}.lzo`

- EN (no matching Chinese example): Compress a file, while specifying the compression level. 0 = Worst, 9 = Best (Default level is 3):

`lzop -{{level}} {{path/to/file}}`
