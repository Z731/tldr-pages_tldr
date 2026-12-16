# git log

## English introduction

> Show a history of commits.
> More information: <https://git-scm.com/docs/git-log>.

## 中文介绍

> 查看提交历史。
> 更多信息：<https://git-scm.com/docs/git-log>.

## Command examples

- EN: Show the sequence of commits starting from the current one, in reverse chronological order of the Git repository in the current working directory:

`git log`

- 中文：按时间先后顺序列出当前仓库所有的提交，最近的更新排在最上面：

`git log`

- EN: Show the history of a particular file or directory, including differences:

`git log -p {{path/to/file_or_directory}}`

- 中文：查看指定文件或指定目录的历史，包括每次提交所引入的差异：

`git log -p {{路径/到/文件或目录}}`

- EN: Show an overview of which file(s) changed in each commit:

`git log --stat`

- 中文：显示每次提交的文件修改统计信息：

`git log --stat`

- EN: Show a graph of commits in the current branch using only the first line of each commit message:

`git log --oneline --graph`

- 中文：在日志旁以 ASCII 图形显示当前分支提交历史，并只展示提交消息的第一行：

`git log --oneline --graph`

- EN: Show a graph of all commits, tags and branches in the entire repo:

`git log --oneline --decorate --all --graph`

- 中文：在日志旁以 ASCII 图形显示整个仓库的所有提交、标签、分支：

`git log --oneline --decorate --all --graph`

- EN: Show only commits whose messages include a given string (case-insensitively):

`git log -i --grep {{search_string}}`

- 中文：查看提交消息中包含特定字符串（大小写敏感）的提交：

`git log -i --grep {{字符串}}`

- EN: Show the last N commits from a certain author:

`git log -n {{number}} --author={{author}}`

- 中文：查看特定作者的最近 N 条提交：

`git log -n {{数字}} --author={{作者}}`

- EN: Show commits between two dates (yyyy-mm-dd):

`git log --before="{{2017-01-29}}" --after="{{2017-01-17}}"`

- 中文：查看两个日期之间的提交（yyyy-mm-dd）：

`git log --before="{{2017-01-29}}" --after="{{2017-01-17}}"`
