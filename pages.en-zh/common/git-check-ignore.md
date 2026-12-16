# git check-ignore

## English introduction

> Analyze and debug Git ignore / exclude (".gitignore") files.
> More information: <https://git-scm.com/docs/git-check-ignore>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check whether a file or directory is ignored:

`git check-ignore {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Check whether multiple files or directories are ignored:

`git check-ignore {{path/to/file}} {{path/to/directory}}`

- EN (no matching Chinese example): Use pathnames, one per line, from `stdin`:

`git check-ignore --stdin < {{path/to/file_list}}`

- EN (no matching Chinese example): Do not check the index (used to debug why paths were tracked and not ignored):

`git check-ignore --no-index {{path/to/files_or_directories}}`

- EN (no matching Chinese example): Include details about the matching pattern for each path:

`git check-ignore --verbose {{path/to/files_or_directories}}`
