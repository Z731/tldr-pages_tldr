# cp

## English introduction

> Copy files and directories.
> More information: <https://www.gnu.org/software/coreutils/cp>.

## 中文介绍

> 复制文件和文件夹。
> 更多信息：<https://www.gnu.org/software/coreutils/cp>.

## Command examples

- EN: Copy a file to another location:

`cp {{path/to/source_file.ext}} {{path/to/target_file.ext}}`

- 中文：将文件复制到另一个位置：

`cp {{某路径/源文件.ext}} {{某路径/目标文件.ext}}`

- EN: Copy a file into another directory, keeping the filename:

`cp {{path/to/source_file.ext}} {{path/to/target_parent_directory}}`

- 中文：将文件复制到另一个文件夹，并保留原来的文件名：

`cp {{某路径/源文件.ext}} {{某路径/目标文件夹}}`

- EN: Recursively copy a directory's contents to another location (if the destination exists, the directory is copied inside it):

`cp -R {{path/to/source_directory}} {{path/to/target_directory}}`

- 中文：以递归方式将文件夹内的内容复制到另一个位置（如果目标文件夹存在，则将此文件夹复制到目标文件夹中）：

`cp -R {{某路径/源文件夹}} {{某路径/目标文件夹}}`

- EN: Copy a directory recursively, in verbose mode (shows files as they are copied):

`cp -vR {{path/to/source_directory}} {{path/to/target_directory}}`

- 中文：以详细模式递归复制目录（在复制文件时显示文件信息）：

`cp -vR {{某路径/源文件夹}} {{某路径/目标文件夹}}`

- EN: Copy text files to another location, in interactive mode (prompts user before overwriting):

`cp -i {{*.txt}} {{path/to/target_directory}}`

- 中文：以交互方式将文本文件复制到另一个位置（覆盖之前会提示用户）：

`cp -i {{*.txt}} {{某路径/目标文件夹}}`

- EN: Follow symbolic links before copying:

`cp -L {{link}} {{path/to/target_directory}}`

- 中文：复制之前，请遵循符号链接：

`cp -L {{符号文件}} {{某路径/目标文件夹}}`

- EN (no matching Chinese example): Use the first argument as the destination directory (useful for `xargs ... | cp -t <DEST_DIR>`):

`cp -t {{path/to/target_directory}} {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`
