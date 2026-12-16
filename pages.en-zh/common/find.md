# find

## English introduction

> Find files or directories under the given directory tree, recursively.
> More information: <https://manned.org/find>.

## 中文介绍

> 在指定目录树下递归查找文件或目录。
> 更多信息：<https://manned.org/find>.

## Command examples

- EN: Find files by extension:

`find {{root_path}} -name '{{*.ext}}'`

- 中文：通过扩展名查找文件：

`find {{指定目录}} -name '{{*.ext}}'`

- EN: Find files matching multiple path/name patterns:

`find {{root_path}} -path '{{**/path/**/*.ext}}' -or -name '{{*pattern*}}'`

- 中文：查找匹配多个路径或名称模式的文件：

`find {{指定目录}} -path '{{**/path/**/*.ext}}' -or -name '{{*pattern*}}'`

- EN: Find directories matching a given name, in case-insensitive mode:

`find {{root_path}} -type d -iname '{{*lib*}}'`

- 中文：查找匹配指定名称的目录，不区分大小写：

`find {{指定目录}} -type d -iname '{{*lib*}}'`

- EN: Find files matching a given pattern, excluding specific paths:

`find {{root_path}} -name '{{*.py}}' -not -path '{{*/site-packages/*}}'`

- 中文：查找匹配指定模式的文件，排除特定路径：

`find {{指定目录}} -name '{{*.py}}' -not -path '{{*/site-packages/*}}'`

- EN: Find files matching a given size range, limiting the recursive depth to "1"::

`find {{root_path}} -maxdepth 1 -size {{+500k}} -size {{-10M}}`

- 中文：查找符合指定大小范围的文件：

`find {{指定目录}} -size {{+500k}} -size {{-10M}}`

- EN: Run a command for each file (use `{}` within the command to access the filename):

`find {{root_path}} -name '{{*.ext}}' -exec {{wc -l {} }}\;`

- 中文：对每个文件运行命令（在命令中使用 `{}` 代表当前文件）：

`find {{指定目录}} -name '{{*.ext}}' -exec {{wc -l {} }}\;`

- EN: Find files modified in the last 7 days:

`find {{root_path}} -daystart -mtime -{{7}}`

- 中文：查找最近 7 天修改的文件并删除：

`find {{指定目录}} -daystart -mtime -{{7}} -delete`

- EN: Find empty (0 byte) files and delete them:

`find {{root_path}} -type {{f}} -empty -delete`

- 中文：查找空（0 字节）的文件并删除：

`find {{指定目录}} -type {{f}} -empty -delete`
