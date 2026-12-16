# 7za

## English

> File archiver with a high compression ratio.
> Similar to `7z` except that it supports fewer file types but is cross-platform.
> More information: <https://www.7-zip.org>.

- [a]rchive a file or directory:

`7za a {{path/to/archive.7z}} {{path/to/file_or_directory}}`

- Encrypt an existing archive (including file names):

`7za a {{path/to/encrypted.7z}} -p{{password}} -mhe={{on}} {{path/to/archive.7z}}`

- E[x]tract an archive preserving the original directory structure:

`7za x {{path/to/archive.7z}}`

- E[x]tract an archive to a specific directory:

`7za x {{path/to/archive.7z}} -o{{path/to/output}}`

- E[x]tract an archive to `stdout`:

`7za x {{path/to/archive.7z}} -so`

- [a]rchive using a specific archive type:

`7za a -t{{7z|bzip2|gzip|lzip|tar|...}} {{path/to/archive.7z}} {{path/to/file_or_directory}}`

- [l]ist the contents of an archive:

`7za l {{path/to/archive.7z}}`

- List available archive types:

`7za i`

## 中文

> 一个高压缩率的文件归档器。
> 类似于 `7z`，支持的文档类型更少但跨平台。
> 更多信息：<https://www.7-zip.org>.

- 归档一个文件或目录：

`7za a {{归档文件.7z}} {{文件或目录}}`

- 加密一个已存在的归档文件（包括文件名）：

`7za a {{加密文件.7z}} -p{{密码}} -mhe=on {{归档文件.7z}}`

- 提取一个已存在的 7z 文件，并保持原来的目录结构：

`7za x {{归档文件.7z}}`

- 提取一个归档文件到指定目录：

`7za x {{归档文件.7z}} -o{{输出目录}}`

- 提取一个归档文件到标准输出：

`7za x {{归档文件.7z}} -so`

- 使用指定的类型来归档文件：

`7za a -t{{7z|bzip2|gzip|lzip|tar|zip}} {{归档文件.7z}} {{文件或目录}}`

- 列出一个归档文件的内容：

`7za l {{归档文件.7z}}`

- 列出可用的归档文件类型：

`7za i`
