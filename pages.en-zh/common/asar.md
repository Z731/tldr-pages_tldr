# asar

## English introduction

> A file archiver for the Electron platform.
> More information: <https://github.com/electron/asar>.

## 中文介绍

> Electron 平台的文件打包工具。
> 更多信息：<https://github.com/electron/asar>.

## Command examples

- EN: Archive a file or directory:

`asar pack {{path/to/file_or_directory}} {{archived.asar}}`

- 中文：打包一个文件或目录：

`asar pack {{文件或目录路径}} {{输出的 asar 文件}}`

- EN: Extract an archive:

`asar extract {{archived.asar}}`

- 中文：解压一个 asar 文件：

`asar extract {{asar 文件}}`

- EN: Extract a specific file from an archive:

`asar extract-file {{archived.asar}} {{file}}`

- 中文：从 asar 文件中解压指定的文件：

`asar extract-file {{asar 文件}} {{文件}}`

- EN: List the contents of an archive file:

`asar list {{archived.asar}}`

- 中文：列出一个 asar 文件中的内容：

`asar list {{asar 文件}}`
