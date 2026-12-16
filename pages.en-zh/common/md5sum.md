# md5sum

## English introduction

> Calculate MD5 cryptographic checksums.
> More information: <https://www.gnu.org/software/coreutils/md5sum>.

## 中文介绍

> 计算 MD5 加密校验和。
> 更多信息：<https://www.gnu.org/software/coreutils/md5sum>.

## Command examples

- EN: Calculate the MD5 checksum for a file:

`md5sum {{path/to/file}}`

- 中文：计算文件的 MD5 校验和：

`md5sum {{path/to/file}}`

- EN: Calculate MD5 checksums for multiple files:

`md5sum {{path/to/file1}} {{path/to/filen2}}`

- 中文：计算多个文件的 MD5 校验和：

`md5sum {{path/to/file1}} {{path/to/file2}}`

- EN (no matching Chinese example): Calculate a MD5 checksum from the standard input:

`echo "{{text}}" | md5sum`

- EN: Read a file of MD5SUMs and verify all files have matching checksums:

`md5sum --check {{path/to/file.md5}}`

- 中文：读取 MD5SUM 的文件并验证所有文件是否具有匹配的校验和：

`md5sum -c {{path/to/file.md5}}`

- EN (no matching Chinese example): Only show a message for missing files or when verification fails:

`md5sum --check --quiet {{path/to/file.md5}}`

- EN (no matching Chinese example): Only show a message for files for which verification fails, ignoring missing files:

`md5sum --ignore-missing --check --quiet {{path/to/file.md5}}`
