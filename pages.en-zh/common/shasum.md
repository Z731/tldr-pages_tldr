# shasum

## English introduction

> Calculate or check cryptographic SHA checksums.
> More information: <https://manned.org/shasum>.

## 中文介绍

> 计算或检查加密 SHA 校验值。
> 更多信息：<https://manned.org/shasum>.

## Command examples

- EN: Calculate the SHA1 checksum for a file:

`shasum {{path/to/file}}`

- 中文：计算文件的 SHA1 校验值：

`shasum {{文件名}}`

- EN: Calculate the SHA256 checksum for a file:

`shasum --algorithm 256 {{path/to/file}}`

- 中文：计算文件的 SHA256 校验值：

`shasum --algorithm 256 {{文件名}}`

- EN: Calculate the SHA512 checksum for multiple files:

`shasum --algorithm 512 {{path/to/file1}} {{path/to/file2}}`

- 中文：计算多个文件的 SHA512 校验值：

`shasum --algorithm 512 {{文件名 1}} {{文件名 2}}`

- EN (no matching Chinese example): Calculate and save the list of SHA256 checksums to a file:

`shasum --algorithm 256 {{path/to/file1}} {{path/to/file2}} > {{path/to/file.sha256}}`

- EN: Check a file with a list of sums against the directory's files:

`shasum --check {{path/to/file}}`

- 中文：计算一个文件内列出的所有的目录文件的相对应的总数：

`shasum --check {{列表文件}}`

- EN (no matching Chinese example): Check a list of sums and only show a message for files for which verification fails:

`shasum --check --quiet {{path/to/file}}`

- EN: Calculate the SHA1 checksum from `stdin`:

`{{some_command}} | shasum`

- 中文：从标准输入中获取并计算 SHA1 校验值：

`{{其他命令}} | shasum`
