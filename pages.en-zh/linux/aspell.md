# aspell

## English introduction

> Interactive spell checker.
> More information: <https://aspell.net/>.

## 中文介绍

> 交互式拼写检查工具。
> 更多信息：<https://aspell.net/>.

## Command examples

- EN: Spell check a single file:

`aspell check {{path/to/file}}`

- 中文：为一个文件做拼写检查：

`aspell check {{文件路径}}`

- EN: List misspelled words from standard input:

`cat {{path/to/file}} | aspell list`

- 中文：列出来自标准输入的拼写错误单词：

`cat {{文件}} | aspell list`

- EN: Show available dictionary languages:

`aspell dicts`

- 中文：列出可用的字典语言：

`aspell dicts`

- EN: Run `aspell` with a different language (takes two-letter ISO 639 language code):

`aspell --lang={{cs}}`

- 中文：指定不同的语言（取 ISO 639 语言代码的 2 个字母）来运行 `aspell`：

`aspell --lang={{cs}}`

- EN: List misspelled words from standard input and ignore words from personal word list:

`cat {{path/to/file}} | aspell --personal={{personal-word-list.pws}} list`

- 中文：列出来自标准输入的拼写错误单词，并且忽略个人单词列表中的单词：

`cat {{文件}} | aspell --personal={{个人单词列表.pws}} list`
