# zstd

## English introduction

> Compress or decompress files with Zstandard compression.
> More information: <https://github.com/facebook/zstd>.

## 中文介绍

> 使用 Zstandard 压缩来压缩 / 解压文件。
> 更多信息：<https://github.com/facebook/zstd>.

## Command examples

- EN: Compress a file into a new file with the `.zst` suffix:

`zstd {{path/to/file}}`

- 中文：将一个文件压缩到一个 `.zst` 后缀的压缩文件中：

`zstd {{file}}`

- EN: Decompress a file:

`zstd -d {{path/to/file}}.zst`

- 中文：解压缩一个文件：

`zstd -d {{file}}.zst`

- EN: Decompress to `stdout`:

`zstd -dc {{path/to/file}}.zst`

- 中文：将文件解压缩到标准输出（stdout）：

`zstd -dc {{file}}.zst`

- EN: Compress a file specifying the compression level, where 1=fastest, 19=slowest and 3=default:

`zstd -{{level}} {{path/to/file}}`

- 中文：使用指定的压缩等级来压缩一个文件.0 = 最差，19 = 最好（默认等级是 3）：

`zstd -{{level}} {{file}}`

- EN: Unlock higher compression levels (up to 22) using more memory (both for compression and decompression):

`zstd --ultra -{{level}} {{path/to/file}}`

- 中文：使用更多内存（解压或压缩时）来得到更高的压缩比：

`zstd --ultra -{{level}} {{file}}`
