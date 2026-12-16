# git effort

## English introduction

> Display how much activity a file has had, showing commits per file and "active days" i.e. total number of days that contributed to the file.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-effort>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display each file in the repository, showing commits and active days:

`git effort`

- EN (no matching Chinese example): Display files modified by a specific number of commits or more, showing commits and active days:

`git effort --above {{5}}`

- EN (no matching Chinese example): Display files modified by a specific author, showing commits and active days:

`git effort -- --author="{{username}}"`

- EN (no matching Chinese example): Display files modified since a specific time/date, showing commits and active days:

`git effort -- --since="{{last month}}"`

- EN (no matching Chinese example): Display only the specified files or directories, showing commits and active days:

`git effort {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- EN (no matching Chinese example): Display all files in a specific directory, showing commits and active days:

`git effort {{path/to/directory/*}}`
