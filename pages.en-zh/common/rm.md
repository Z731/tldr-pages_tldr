# rm

## English introduction

> Remove files or directories.
> See also: `rmdir`.
> More information: <https://www.gnu.org/software/coreutils/rm>.

## 中文介绍

> 删除文件或目录。
> 更多信息：<https://www.gnu.org/software/coreutils/rm>.

## Command examples

- EN: Remove specific files:

`rm {{path/to/file1 path/to/file2 ...}}`

- 中文：从任意位置删除文件：

`rm {{路径/到/文件}} {{路径/到/另一个/文件}}`

- EN: Remove specific files ignoring nonexistent ones:

`rm -f {{path/to/file1 path/to/file2 ...}}`

- 中文：递归删除一个目录及其所有子目录：

`rm -r {{路径/到/目录}}`

- 中文（无匹配英文示例）：强行删除一个目录，不提示确认或显示错误信息：

`rm -rf {{路径/到/目录}}`

- EN: Remove specific files [i]nteractively prompting before each removal:

`rm -i {{path/to/file1 path/to/file2 ...}}`

- 中文：交互式地删除多个文件，每次删除前都会有提示：

`rm -i {{文件（们）}}`

- EN: Remove specific files printing info about each removal:

`rm -v {{path/to/file1 path/to/file2 ...}}`

- 中文：以粗略模式删除文件，为每个被删除的文件打印一条信息：

`rm -v {{路径/到/目录/*}}`

- EN (no matching Chinese example): Remove specific files and directories [r]ecursively:

`rm -r {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`
