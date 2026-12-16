# 7zr

## English introduction

> File archiver with a high compression ratio.
> Similar to `7z` except that it only supports `.7z` files.
> More information: <https://www.7-zip.org>.

## 中文介绍

> 一个高压缩率的文件归档器。
> 类似于 `7z`，只支持 `.7z` 文件。
> 更多信息：<https://www.7-zip.org>.

## Command examples

- EN: [a]rchive a file or directory:

`7zr a {{path/to/archive.7z}} {{path/to/file_or_directory}}`

- 中文：归档一个文件或目录：

`7zr a {{归档文件.7z}} {{文件或目录}}`

- EN: Encrypt an existing archive (including file names):

`7zr a {{path/to/encrypted.7z}} -p{{password}} -mhe=on {{path/to/archive.7z}}`

- 中文：加密一个已存在的归档文件（包括文件名）：

`7zr a {{加密文件.7z}} -p{{密码}} -mhe=on {{归档文件.7z}}`

- EN: E[x]tract an archive preserving the original directory structure:

`7zr x {{path/to/archive.7z}}`

- 中文：提取一个已存在的 7z 文件，并保持原来的目录结构：

`7zr x {{归档文件.7z}}`

- EN: E[x]tract an archive to a specific directory:

`7zr x {{path/to/archive.7z}} -o{{path/to/output}}`

- 中文：提取一个归档文件到指定的输出目录：

`7zr x {{归档文件.7z}} -o{{输出目录}}`

- EN: E[x]tract an archive to `stdout`:

`7zr x {{path/to/archive.7z}} -so`

- 中文：提取一个归档文件到标准输出：

`7zr x {{归档文件.7z}} -so`

- EN: [l]ist the contents of an archive:

`7zr l {{path/to/archive.7z}}`

- 中文：列出一个归档文件的内容：

`7zr l {{归档文件.7z}}`

- EN: List available archive types:

`7zr i`

- 中文：列出可用的归档文件类型：

`7zr i`
