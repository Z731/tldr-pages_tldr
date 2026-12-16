# git blame

## English introduction

> Show commit hash and last author on each line of a file.
> More information: <https://git-scm.com/docs/git-blame>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print file with author name and commit hash on each line:

`git blame {{path/to/file}}`

- EN (no matching Chinese example): Print file with author email and commit hash on each line:

`git blame -e {{path/to/file}}`

- EN (no matching Chinese example): Print file with author name and commit hash on each line at a specific commit:

`git blame {{commit}} {{path/to/file}}`

- EN (no matching Chinese example): Print file with author name and commit hash on each line before a specific commit:

`git blame {{commit}}~ {{path/to/file}}`
