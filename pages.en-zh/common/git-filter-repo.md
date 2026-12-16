# git filter-repo

## English introduction

> A versatile tool for rewriting Git history.
> See also: `bfg`.
> More information: <https://github.com/newren/git-filter-repo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Replace a sensitive string in all files:

`git filter-repo --replace-text <(echo '{{find}}==>{{replacement}}')`

- EN (no matching Chinese example): Extract a single folder, keeping history:

`git-filter-repo --path {{path/to/folder}}`

- EN (no matching Chinese example): Remove a single folder, keeping history:

`git-filter-repo --path {{path/to/folder}} --invert-paths`

- EN (no matching Chinese example): Move everything from sub-folder one level up:

`git-filter-repo --path-rename {{path/to/folder/:}}`
