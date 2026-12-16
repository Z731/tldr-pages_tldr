# lrzip

## English introduction

> A large file compression program.
> See also `lrunzip`, `lrztar`, `lrzuntar`.
> More information: <https://manned.org/lrzip>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compress a file with LZMA - slow compression, fast decompression:

`lrzip {{filename}}`

- EN (no matching Chinese example): Compress a file with BZIP2 - good middle ground for compression/speed:

`lrzip -b {{filename}}`

- EN (no matching Chinese example): Compress with ZPAQ - extreme compression, but very slow:

`lrzip -z {{filename}}`

- EN (no matching Chinese example): Compress with LZO - light compression, extremely fast decompression:

`lrzip -l {{filename}}`

- EN (no matching Chinese example): Compress a file and password protect/encrypt it:

`lrzip -e {{filename}}`

- EN (no matching Chinese example): Override the number of processor threads to use:

`lrzip -p {{8}} {{filename}}`
