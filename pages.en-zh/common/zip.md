# zip

## English introduction

> Package and compress (archive) files into zip file.
> See also: `unzip`.
> More information: <https://manned.org/zip>.

## 中文介绍

> 将文件打包并压缩（存档）为 zip 文件。
> 更多信息：<https://manned.org/zip>.

## Command examples

- EN: Add files/directories to a specific archive ([r]ecursively):

`zip -r {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：递归地打包和压缩文件和目录：

`zip -r {{压缩文件.zip}} {{路径/到/文件}} {{路径/到/目录1}} {{路径/到/目录2}}`

- EN: Remove files/directories from a specific archive ([d]elete):

`zip -d {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：添加到压缩档案中并排除不需要的文件：

`zip -r {{压缩文件.zip}} {{路径/到/目录}} -x {{路径/到/不需要的文件}}`

- EN: Archive files/directories e[x]cluding specified ones:

`zip -r {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}} -x {{path/to/excluded_files_or_directories}}`

- 中文：使用最高压缩级别 9 压缩目录和内容：

`zip -r -{{9}} {{压缩文件.zip}} {{路径/到/目录}}`

- EN: Archive files/directories with a specific compression level (`0` - the lowest, `9` - the highest):

`zip -r -{{0-9}} {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：创建一个加密压缩档案（将会提示输入密码）：

`zip -e -r {{压缩文件.zip}} {{路径/到/目录}}`

- EN: Create an [e]ncrypted archive with a specific password:

`zip -r -e {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：将文件添加到现有的 zip 文件：

`zip {{压缩文件.zip}} {{路径/到/文件}}`

- 中文（无匹配英文示例）：从现有 zip 文件中删除文件：

`zip -d {{压缩文件.zip}} "{{foo/*.tmp}}"`

- EN: Archive files/directories to a multi-part [s]plit zip file (e.g. 3 GB parts):

`zip -r -s {{3g}} {{path/to/compressed.zip}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：将指定目录及其内容打包并拆分为多个 zip 文件（例如：若干个 3 GB 的 zip 包）：

`zip -r -s {{3g}} {{压缩文件.zip}} {{路径/到/目录}}`

- EN: Print a specific archive contents:

`zip -sf {{path/to/compressed.zip}}`

- 中文：列出指定压缩档案中的文件（不提取文件）：

`zip -sf {{压缩文件.zip}}`
