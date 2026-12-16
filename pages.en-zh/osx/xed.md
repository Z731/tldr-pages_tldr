# xed

## English introduction

> Opens files for editing in Xcode.
> More information: <https://www.manpagez.com/man/1/xed/>.

## 中文介绍

> 用 Xcode 打开要编辑的文件。
> 更多信息：<https://www.manpagez.com/man/1/xed/>.

## Command examples

- EN: Open file in Xcode:

`xed {{file1}}`

- 中文：用 Xcode 打开文件：

`xed {{文件名}}`

- EN: Open file(s) in Xcode, create if it doesn't exist:

`xed --create {{filename1}}`

- 中文：在 Xcode 中打开文件，如果不存在则创建：

`xed -c {{文件名}}`

- EN: Open a file in Xcode and jump to line number 75:

`xed --line 75 {{filename}}`

- 中文：在 Xcode 中打开一个文件并跳转到第 75 行：

`xed -l 75 {{文件名}}`
