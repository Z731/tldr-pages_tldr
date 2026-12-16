# vim

## English introduction

> Vim (Vi IMproved), a command-line text editor, provides several modes for different kinds of text manipulation.
> Pressing `i` in normal mode enters insert mode. Pressing `<Esc>` goes back to normal mode, which enables the use of Vim commands.
> See also `vimdiff`, `vimtutor`, `nvim`.
> More information: <https://www.vim.org>.

## 中文介绍

> Vi IMproved，一个程序员的文本编辑器，提供为不同类型的文档修改设计的多种模式。
> 按 `i` 进入插入模式。`<Esc>` 返回正常模式，正常模式允许使用 Vim 命令。
> 更多信息：<https://www.vim.org>.

## Command examples

- EN: Open a file:

`vim {{path/to/file}}`

- 中文：打开文档：

`vim {{文件}}`

- EN: Open a file at a specified line number:

`vim +{{line_number}} {{path/to/file}}`

- 中文：打开文件的指定行数：

`vim +{{行数}} {{文件}}`

- EN: View Vim's help manual:

`:help<Enter>`

- 中文：查看 Vim 的使用说明：

`:help<Enter>`

- EN: Save and quit the current buffer:

`:wq<Enter>`

- 中文：保存并退出：

`:wq<Enter>`

- EN (no matching Chinese example): Enter normal mode and undo the last operation:

`<ESC>u`

- 中文（无匹配英文示例）：撤销上一个操作：

`u`

- EN: Search for a pattern in the file (press `n`/`N` to go to next/previous match):

`/{{search_pattern}}<Enter>`

- 中文：用特征（pattern）在文件中搜寻，按下 `n`/`N` 切换至上 / 下一个结果：

`/{{特征}}<Enter>`

- EN: Perform a regular expression substitution in the whole file:

`:%s/{{regular_expression}}/{{replacement}}/g<Enter>`

- 中文：对整个文件使用正则表达式进行替换：

`:%s/{{正则表达式}}/{{替换字}}/g<Enter>`

- EN: Display the line numbers:

`:set nu<Enter>`

- 中文：显示行号：

`:set nu<Enter>`
