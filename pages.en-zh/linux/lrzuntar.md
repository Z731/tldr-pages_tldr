# lrzuntar

## English introduction

> A wrapper for `lrunzip` to simplify decompression of directories.
> See also: `lrztar`, `lrzip`.
> More information: <https://manned.org/lrzuntar>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Decompress from a file to the current directory:

`lrzuntar {{path/to/archive.tar.lrz}}`

- EN (no matching Chinese example): Decompress from a file to the current directory using a specific number of processor threads:

`lrzuntar -p {{8}} {{path/to/archive.tar.lrz}}`

- EN (no matching Chinese example): Decompress from a file to the current directory and silently overwrite items that already exist:

`lrzuntar -f {{archive.tar.lrz}}`

- EN (no matching Chinese example): Specify the output path:

`lrzuntar -O {{path/to/directory}} {{archive.tar.lrz}}`

- EN (no matching Chinese example): Delete the compressed file after decompression:

`lrzuntar -D {{path/to/archive.tar.lrz}}`
