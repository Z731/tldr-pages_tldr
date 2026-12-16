# bat

## English

> Print and concatenate files.
> A `cat` clone with syntax highlighting and Git integration.
> More information: <https://github.com/sharkdp/bat>.

- Print the contents of a file to the standard output:

`bat {{path/to/file}}`

- Concatenate several files into the target file:

`bat {{file1}} {{file2}} > {{target_file}}`

- Append several files into the target file:

`bat {{file1}} {{file2}} >> {{target_file}}`

- Number all output lines:

`bat --number {{path/to/file}}`

- Syntax highlight a JSON file:

`bat --language json {{file.json}}`

- Display all supported languages:

`bat --list-languages`

## 中文

> 可以打印并且合并文件的命令。
> `cat` 的复制品，外加语法高亮和 Git 集成。
> 更多信息：<https://github.com/sharkdp/bat>.

- 文件内容打印：

`bat {{文件}}`

- 多文件合并到目标文件：

`bat {{文件1}} {{文件2}} > {{目标文件}}`

- 在指定文件后追加多个文件合并的内容：

`bat {{文件1}} {{文件2}} >> {{目标文件}}`

- 打印时，显示行号：

`bat -n {{文件}}`

- 高亮一个 `json` 文件：

`bat --language json {{文件.json}}`

- 受支持的语言清单：

`bat --list-languages`
