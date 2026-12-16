# ack

## English

> A search tool like grep, optimized for developers.
> See also: `rg`, which is much faster.
> More information: <https://beyondgrep.com/documentation>.

- Search for files containing a string or regular expression in the current directory recursively:

`ack "{{search_pattern}}"`

- Search for a case-insensitive pattern:

`ack --ignore-case "{{search_pattern}}"`

- Search for lines matching a pattern, printing [o]nly the matched text and not the rest of the line:

`ack -o "{{search_pattern}}"`

- Limit search to files of a specific type:

`ack --type={{ruby}} "{{search_pattern}}"`

- Do not search in files of a specific type:

`ack --type=no{{ruby}} "{{search_pattern}}"`

- Count the total number of matches found:

`ack --count --no-filename "{{search_pattern}}"`

- Print the file names and the number of matches for each file only:

`ack --count --files-with-matches "{{search_pattern}}"`

- List all the values that can be used with `--type`:

`ack --help-types`

## 中文

> 一个类似 grep 的搜索工具，为程序员优化。
> 另见 `rg`，它要快得多。
> 更多信息：<https://beyondgrep.com/documentation>.

- 在当前目录下递归地搜索包含一个字符串或正则表达式的文件：

`ack "{{search_pattern}}"`

- 不区分大小写搜索：

`ack --ignore-case "{{search_pattern}}"`

- 搜索匹配模式的行，只打印匹配的文本，而不打印行的其他部分：

`ack -o "{{search_pattern}}"`

- 限制搜索特定类型的文件：

`ack --type={{ruby}} "{{search_pattern}}"`

- 不在特定类型的文件中搜索：

`ack --type=no{{ruby}} "{{search_pattern}}"`

- 计算找到的匹配文件的总数：

`ack --count --no-filename "{{search_pattern}}"`

- 只打印文件名和每个文件的匹配数：

`ack --count --files-with-matches "{{search_pattern}}"`

- 列出所有可与 `--type` 一起使用的值：

`ack --help-types`
