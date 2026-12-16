# df

## English introduction

> Gives an overview of the filesystem disk space usage.
> More information: <https://www.gnu.org/software/coreutils/df>.

## 中文介绍

> 提供文件系统磁盘空间使用情况的概览。
> 更多信息：<https://www.gnu.org/software/coreutils/df>.

## Command examples

- EN: Display all filesystems and their disk usage:

`df`

- 中文：显示所有文件系统和它们的磁盘使用情况：

`df`

- EN: Display all filesystems and their disk usage in human-readable form:

`df -h`

- 中文：以人类可读的形式显示所有文件系统和它们的磁盘使用情况：

`df -h`

- EN: Display the filesystem and its disk usage containing the given file or directory:

`df {{path/to/file_or_directory}}`

- 中文：显示包含给定文件或目录的文件系统及其磁盘使用情况：

`df {{路径/到/文件或目录}}`

- EN: Display statistics on the number of free inodes:

`df -i`

- 中文：显示索引节点数量的统计数据：

`df -i`

- EN: Display filesystems but exclude the specified types:

`df -x {{squashfs}} -x {{tmpfs}}`

- 中文：显示不包括指定类型的文件系统及其磁盘使用情况：

`df -x {{squashfs}} -x {{tmpfs}}`
