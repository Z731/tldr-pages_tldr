# pigz

## English introduction

> Multithreaded zlib compression utility.
> More information: <https://github.com/madler/pigz>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file with default options:

`pigz {{path/to/file}}`

- EN (no matching Chinese example): Compress a file using the best compression method:

`pigz -9 {{path/to/file}}`

- EN (no matching Chinese example): Compress a file using no compression and 4 processors:

`pigz -0 -p{{4}} {{path/to/file}}`

- EN (no matching Chinese example): Compress a directory using tar:

`tar cf - {{path/to/directory}} | pigz > {{path/to/file}}.tar.gz`

- EN (no matching Chinese example): Decompress a file:

`pigz -d {{archive.gz}}`

- EN (no matching Chinese example): List the contents of an archive:

`pigz -l {{archive.tar.gz}}`
