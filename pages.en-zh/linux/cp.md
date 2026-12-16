# cp

## English introduction

> Copy files and directories.
> More information: <https://www.gnu.org/software/coreutils/cp>.

## 中文介绍

> 复制文件和目录。
> 更多信息：<https://www.gnu.org/software/coreutils/cp>.

## Command examples

- EN: Copy a file to another location:

`cp {{path/to/source_file.ext}} {{path/to/target_file.ext}}`

- 中文：复制一个文件到另外一个地方：

`cp {{文件的原始路径}} {{文件的目标路径}}`

- EN: Copy a file into another directory, keeping the filename:

`cp {{path/to/source_file.ext}} {{path/to/target_parent_directory}}`

- 中文：复制一个文件到另外一个目录, 保持文件名不变：

`cp {{文件的原始路径}} {{目标目录路径}}`

- EN: Recursively copy a directory's contents to another location (if the destination exists, the directory is copied inside it):

`cp -r {{path/to/source_directory}} {{path/to/target_directory}}`

- 中文：递归的复制一个目录内的内容到另外一个地方（如果目标目录存在，目录被复制到目标目标内部）：

`cp -r {{目录的原始路径}} {{目标目录路径}}`

- EN: Copy a directory recursively, in verbose mode (shows files as they are copied):

`cp -vr {{path/to/source_directory}} {{path/to/target_directory}}`

- 中文：以详细模式递归的复制一个目录 (当文件被复制的时候显示)：

`cp -vr {{文件的原始路径}} {{目标目录路径}}`

- EN: Copy text files to another location, in interactive mode (prompts user before overwriting):

`cp -i {{*.txt}} {{path/to/target_directory}}`

- 中文：以交互模式复制文本文件到另外一个地方（在覆盖之前提示用户）：

`cp -i {{*.txt}} {{目标目录路径}}`

- EN: Follow symbolic links before copying:

`cp -L {{link}} {{path/to/target_directory}}`

- 中文：跟踪软连接复制：

`cp -L {{链接}} {{目标目录路径}}`

- EN: Use the full path of source files, creating any missing intermediate directories when copying:

`cp --parents {{source/path/to/file}} {{path/to/target_file}}`

- 中文：使用原始文件的全路径，在复制的时候目录不存在则离开创建：

`cp --parents {{文件的原始路径}} {{文件的目标路径}}`
