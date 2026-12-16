# xz

## English introduction

> Compress or decompress .xz and .lzma files.
> More information: <https://tukaani.org/xz/format.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file to the xz file format:

`xz {{path/to/file}}`

- EN (no matching Chinese example): Decompress a xz file:

`xz -d {{file.xz}}`

- EN (no matching Chinese example): Compress a file to the LZMA file format:

`xz --format={{lzma}} {{path/to/file}}`

- EN (no matching Chinese example): Decompress an LZMA file:

`xz -d --format={{lzma}} {{file.lzma}}`

- EN (no matching Chinese example): Decompress a file and write to `stdout`:

`xz -dc {{file.xz}}`

- EN (no matching Chinese example): Compress a file, but don't delete the original:

`xz -k {{path/to/file}}`

- EN (no matching Chinese example): Compress a file using the fastest compression:

`xz -0 {{path/to/file}}`

- EN (no matching Chinese example): Compress a file using the best compression:

`xz -9 {{path/to/file}}`
