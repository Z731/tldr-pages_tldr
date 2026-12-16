# expand

## English introduction

> Uncompress one or more Windows Cabinet files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/expand>.

## 中文介绍

> 解压一个或多个 cab 文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/expand>.

## Command examples

- EN: Uncompress a single-file Cabinet file to the specified directory:

`expand {{path/to/file.cab}} {{path/to/directory}}`

- 中文：将单文件 cab 文件解压到指定目录：

`expand {{cab 文件路径}} {{指定的目录}}`

- EN: Display the list of files in a source Cabinet file:

`expand {{path/to/file.cab}} {{path/to/directory}} -d`

- 中文：列出 cab 文件中的所有文件：

`expand {{cab 文件路径}} {{指定的目录}} -d`

- EN: Uncompress all files from the Cabinet file:

`expand {{path/to/file.cab}} {{path/to/directory}} -f:*`

- 中文：从 cab 文件中解压所有的文件：

`expand {{cab 文件路径}} {{指定的目录}} -f:*`

- EN: Uncompress a specific file from a Cabinet file:

`expand {{path/to/file.cab}} {{path/to/directory}} -f:{{file}}`

- 中文：从 cab 文件中解压一个特定的文件：

`expand {{cab 文件路径}} {{指定的目录}} -f:{{文件名}}`

- EN: Ignore the directory structure when uncompressing, and add them to a single directory:

`expand {{path/to/file.cab}} {{path/to/directory}} -i`

- 中文：解压缩时忽略目录结构，并将它们添加到单个目录中：

`expand {{cab 文件路径}} {{指定的目录}} -i`
