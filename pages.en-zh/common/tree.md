# tree

## English introduction

> Show the contents of the current directory as a tree.
> More information: <https://mama.indstate.edu/users/ice/tree/>.

## 中文介绍

> 以树的形式显示当前目录的内容。
> 更多信息：<https://mama.indstate.edu/users/ice/tree/>.

## Command examples

- EN: Print files and directories up to 'num' levels of depth (where 1 means the current directory):

`tree -L {{num}}`

- 中文：显示深度达到 “级数” 级的文件和目录（其中 1 表示当前目录）：

`tree -L {{级数}}`

- EN: Print directories only:

`tree -d`

- 中文：只显示目录：

`tree -d`

- EN: Print hidden files too with colorization on:

`tree -a -C`

- 中文：同时显示隐藏文件：

`tree -a`

- EN: Print the tree without indentation lines, showing the full path instead (use `-N` to not escape non-printable characters):

`tree -i -f`

- 中文：打印没有缩进行的树，显示完整路径（使用`-N`不转义空格和特殊字符）：

`tree -i -f`

- EN: Print the size of each file and the cumulative size of each directory, in human-readable format:

`tree -s -h --du`

- 中文：以可读格式打印每个文件节点的大小，目录显示其累积大小（类似在`du`命令中所示）：

`tree -s -h --du`

- EN: Print files within the tree hierarchy, using a wildcard (glob) pattern, and pruning out directories that don't contain matching files:

`tree -P '{{*.txt}}' --prune`

- 中文：使用通配符（glob）模式在树层次结构中查找文件，并删除不包含匹配文件的目录：

`tree -P '{{*.txt}}' --prune`

- EN: Print directories within the tree hierarchy, using the wildcard (glob) pattern, and pruning out directories that aren't ancestors of the wanted one:

`tree -P {{directory_name}} --matchdirs --prune`

- 中文：在树层次结构中查找目录，删除不属于所需目录的目录：

`tree -P {{文件夹名}} --matchdirs --prune`

- EN (no matching Chinese example): Print the tree ignoring the given directories:

`tree -I '{{directory_name1|directory_name2}}'`
