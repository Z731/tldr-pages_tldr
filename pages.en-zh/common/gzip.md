# gzip

## English introduction

> Compress/uncompress files with gzip compression (LZ77).
> More information: <https://www.gnu.org/software/gzip/manual/gzip.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file, replacing it with a gzipped compressed version:

`gzip {{file.ext}}`

- EN (no matching Chinese example): Decompress a file, replacing it with the original uncompressed version:

`gzip -d {{file.ext}}.gz`

- EN (no matching Chinese example): Compress a file, keeping the original file:

`gzip --keep {{file.ext}}`

- EN (no matching Chinese example): Compress a file specifying the output filename:

`gzip -c {{file.ext}} > {{compressed_file.ext.gz}}`

- EN (no matching Chinese example): Decompress a gzipped file specifying the output filename:

`gzip -c -d {{file.ext}}.gz > {{uncompressed_file.ext}}`

- EN (no matching Chinese example): Specify the compression level. 1=Fastest (Worst), 9=Slowest (Best), Default level is 6:

`gzip -9 -c {{file.ext}} > {{compressed_file.ext.gz}}`
