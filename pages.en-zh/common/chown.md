# chown

## English introduction

> Change user and group ownership of files and directories.
> More information: <https://www.gnu.org/software/coreutils/chown>.

## 中文介绍

> 修改用户和用户组对文件或目录的所有权。
> 更多信息：<https://www.gnu.org/software/coreutils/chown>.

## Command examples

- EN: Change the owner user of a file/directory:

`chown {{user}} {{path/to/file_or_directory}}`

- 中文：修改文件或目录的所有者：

`chown {{用户}}} {{路径/到/文件或目录}}`

- EN: Change the owner user and group of a file/directory:

`chown {{user}}:{{group}} {{path/to/file_or_directory}}`

- 中文：修改文件或目录的所有者及所属组：

`chown {{用户}}:{{用户组}} {{路径/到/文件或目录}}`

- EN: Recursively change the owner of a directory and its contents:

`chown -R {{user}} {{path/to/directory}}`

- 中文：递归修改目录及其子目录和文件的所有者：

`chown -R {{用户}} {{路径/到/目录}}`

- EN: Change the owner of a symbolic link:

`chown -h {{user}} {{path/to/symlink}}`

- 中文：修改符号链接的所有者：

`chown -h {{用户}} {{路径/到/符号链接}}`

- EN: Change the owner of a file/directory to match a reference file:

`chown --reference={{path/to/reference_file}} {{path/to/file_or_directory}}`

- 中文：修改文件或目录的所有者与参考文件相同：

`chown --reference={{路径/到/参考文件}} {{路径/到/文件或目录}}`
