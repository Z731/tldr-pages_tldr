# autoflake

## English introduction

> A tool to remove unused imports and variables from Python code.
> More information: <https://github.com/myint/autoflake>.

## 中文介绍

> 一个工具，用于检查 Python 代码中未被使用的引入和变量。
> 更多信息：<https://github.com/myint/autoflake>.

## Command examples

- EN: Remove unused variables from a single file and display the diff:

`autoflake --remove-unused-variables {{file.py}}`

- 中文：移除指定文件中未使用的变量，并展示 diff：

`autoflake --remove-unused-variables {{文件.py}}`

- EN: Remove unused imports from multiple files and display the diffs:

`autoflake --remove-all-unused-imports {{file1.py}} {{file2.py}} {{file3.py}}`

- 中文：移除多个文件中未使用的引入，并展示 diffs：

`autoflake --remove-all-unused-imports {{文件1.py}} {{文件2.py}} {{文件3.py}}`

- EN: Remove unused variables from a file, overwriting the file:

`autoflake --remove-unused-variables --in-place {{file.py}}`

- 中文：移除未被使用的变量，并覆盖更新：

`autoflake --remove-unused-variables --in-place {{文件.py}}`

- EN: Remove unused variables recursively from all files in a directory, overwriting each file:

`autoflake --remove-unused-variables --in-place --recursive {{path/to/directory}}`

- 中文：递归地移除指定文件夹下层所有文件中未使用的变量，并覆盖更新：

`autoflake --remove-unused-variables --in-place --recursive {{路径/到/目录}}`
