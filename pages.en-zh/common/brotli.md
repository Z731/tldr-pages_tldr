# brotli

## English introduction

> Compress/uncompress files with Brotli compression.
> More information: <https://github.com/google/brotli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file, creating a compressed version next to the file:

`brotli {{file.ext}}`

- EN (no matching Chinese example): Decompress a file, creating an uncompressed version next to the file:

`brotli -d {{file.ext}}.br`

- EN (no matching Chinese example): Compress a file specifying the output filename:

`brotli {{file.ext}} -o {{compressed_file.ext.br}}`

- EN (no matching Chinese example): Decompress a Brotli file specifying the output filename:

`brotli -d {{compressed_file.ext.br}} -o {{file.ext}}`

- EN (no matching Chinese example): Specify the compression level. 1=Fastest (Worst), 11=Slowest (Best):

`brotli -q {{11}} {{file.ext}} -o {{compressed_file.ext.br}}`
