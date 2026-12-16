# lrunzip

## English introduction

> A large file decompression program.
> See also `lrzip`, `lrztar`, `lrzuntar`.
> More information: <https://manned.org/lrunzip>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Decompress a file:

`lrunzip {{filename.lrz}}`

- EN (no matching Chinese example): Decompress a file using a specific number of processor threads:

`lrunzip -p {{8}} {{filename.lrz}}`

- EN (no matching Chinese example): Decompress a file and silently overwrite files if they exist:

`lrunzip -f {{filename.lrz}}`

- EN (no matching Chinese example): Keep broken or damaged files instead of deleting them when decompressing:

`lrunzip -K {{filename.lrz}}`

- EN (no matching Chinese example): Specify output file name and/or path:

`lrunzip -o {{outfilename}} {{filename.lrz}}`
