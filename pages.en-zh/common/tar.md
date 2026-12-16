# tar

## English introduction

> Archiving utility.
> Often combined with a compression method, such as gzip or bzip2.
> More information: <https://www.gnu.org/software/tar>.

## 中文介绍

> 归档实用程序。
> 通常与压缩方法结合使用，例如 gzip 或 bzip2.
> 更多信息：<https://www.gnu.org/software/tar>.

## Command examples

- EN: [c]reate an archive and write it to a [f]ile:

`tar cf {{target.tar}} {{file1}} {{file2}} {{file3}}`

- 中文：创建存档并将其写入文件：

`tar cf {{target.tar}} {{file1}} {{file2}} {{file3}}`

- EN: [c]reate a g[z]ipped archive and write it to a [f]ile:

`tar czf {{target.tar.gz}} {{file1}} {{file2}} {{file3}}`

- 中文：创建一个 gzip 压缩文件并将其写入文件：

`tar czf {{target.tar.gz}} {{file1}} {{file2}} {{file3}}`

- EN: [c]reate a g[z]ipped archive from a directory using relative paths:

`tar czf {{target.tar.gz}} --directory={{path/to/directory}} .`

- 中文：使用相对路径从目录创建一个 gzip 压缩文件：

`tar czf {{target.tar.gz}} --directory={{path/to/directory}} .`

- EN: E[x]tract a (compressed) archive [f]ile into the current directory [v]erbosely:

`tar xvf {{source.tar[.gz|.bz2|.xz]}}`

- 中文：详细地将（压缩的）存档文件提取到当前目录中：

`tar xvf {{source.tar[.gz|.bz2|.xz]}}`

- EN: E[x]tract a (compressed) archive [f]ile into the target directory:

`tar xf {{source.tar[.gz|.bz2|.xz]}} --directory={{path/to/directory}}`

- 中文：将（压缩的）存档文件解压缩到目标目录中：

`tar xf {{source.tar[.gz|.bz2|.xz]}} --directory={{directory}}`

- EN: [c]reate a compressed archive and write it to a [f]ile, using [a]rchive suffix to determine the compression program:

`tar caf {{target.tar.xz}} {{file1}} {{file2}} {{file3}}`

- 中文：创建压缩存档并将其写入文件，使用存档后缀确定压缩程序：

`tar caf {{target.tar.xz}} {{file1}} {{file2}} {{file3}}`

- EN: Lis[t] the contents of a tar [f]ile [v]erbosely:

`tar tvf {{source.tar}}`

- 中文：详细列出 tar 文件的内容：

`tar tvf {{source.tar}}`

- EN: E[x]tract files matching a pattern from an archive [f]ile:

`tar xf {{source.tar}} --wildcards "{{*.html}}"`

- 中文：从存档文件中提取与模式匹配的文件：

`tar xf {{source.tar}} --wildcards "{{*.html}}"`
