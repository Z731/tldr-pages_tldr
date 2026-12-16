# gunzip

## English introduction

> Extract file(s) from a gzip (.gz) archive.
> More information: <https://manned.org/gunzip>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Extract a file from an archive, replacing the original file if it exists:

`gunzip {{archive.tar.gz}}`

- EN (no matching Chinese example): Extract a file to a target destination:

`gunzip --stdout {{archive.tar.gz}} > {{archive.tar}}`

- EN (no matching Chinese example): Extract a file and keep the archive file:

`gunzip --keep {{archive.tar.gz}}`

- EN (no matching Chinese example): List the contents of a compressed file:

`gunzip --list {{file.txt.gz}}`

- EN (no matching Chinese example): Decompress an archive from `stdin`:

`cat {{path/to/archive.gz}} | gunzip`
