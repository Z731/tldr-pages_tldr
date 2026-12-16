# du

## English introduction

> Disk usage: estimate and summarize file and directory space usage.
> More information: <https://ss64.com/osx/du.html>.

## 中文介绍

> 磁盘使用率：估计和汇总文件和目录空间使用率。
> 更多信息：<https://ss64.com/osx/du.html>.

## Command examples

- EN: List the sizes of a directory and any subdirectories, in the given unit (KiB/MiB/GiB):

`du -{{k|m|g}} {{path/to/directory}}`

- 中文：以给定单位（KiB/MiB/GiB）列出目录和所有子目录的大小：

`du -{{k|m|g}} {{目标文件夹}}`

- EN: List the sizes of a directory and any subdirectories, in human-readable form (i.e. auto-selecting the appropriate unit for each size):

`du -h {{path/to/directory}}`

- 中文：以可读形式列出目录和任何子目录的大小（即自动为转换为选择的适当单位 kb|mb|gb）：

`du -h {{目标文件夹}}`

- EN: Show the size of a single directory, in human-readable units:

`du -sh {{path/to/directory}}`

- 中文：以可读单位显示目录大小：

`du -sh {{目标文件夹}}`

- EN: List the human-readable sizes of a directory and of all the files and directories within it:

`du -ah {{path/to/directory}}`

- 中文：列出目录以及其中所有文件和目录的可读大小：

`du -ah {{目标文件夹}}`

- EN: List the human-readable sizes of a directory and any subdirectories, up to N levels deep:

`du -h -d {{N}} {{path/to/directory}}`

- 中文：列出一个目录和任何子目录的可读大小，最深可达 n 级：

`du -h -d {{N}} {{目标文件夹}}`

- EN: List the human-readable size of all `.jpg` files in subdirectories of the current directory, and show a cumulative total at the end:

`du -ch {{*/*.jpg}}`

- 中文：列出当前目录子目录中所有.jpg 文件的可读大小，并在末尾显示累计总数：

`du -ch */*.jpg`
