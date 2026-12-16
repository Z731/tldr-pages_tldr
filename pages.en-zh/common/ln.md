# ln

## English introduction

> Creates links to files and directories.
> More information: <https://www.gnu.org/software/coreutils/ln>.

## 中文介绍

> 创建指向文件和目录的链接。
> 更多信息：<https://www.gnu.org/software/coreutils/ln>.

## Command examples

- EN: Create a symbolic link to a file or directory:

`ln -s {{/path/to/file_or_directory}} {{path/to/symlink}}`

- 中文：创建指向文件或目录的符号链接：

`ln -s {{/路径/到/文件或目录}} {{路径/到/符号链接}}`

- EN: Overwrite an existing symbolic link to point to a different file:

`ln -sf {{/path/to/new_file}} {{path/to/symlink}}`

- 中文：覆盖现有的符号链接以指向其他文件：

`ln -sf {{/路径/到/新文件}} {{路径/到/符号链接}}`

- EN: Create a hard link to a file:

`ln {{/path/to/file}} {{path/to/hardlink}}`

- 中文：创建文件的硬链接：

`ln {{/路径/到/文件}} {{路径/到/硬链接}}`
