# dolt merge

## English introduction

> Join two or more development histories together.
> More information: <https://github.com/dolthub/dolt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Incorporate changes from the named commits into the current branch:

`dolt merge {{branch_name}}`

- EN (no matching Chinese example): Incorporate changes from the named commits into the current branch without updating the commit history:

`dolt merge --squash {{branch_name}}`

- EN (no matching Chinese example): Merge a branch and create a merge commit even when the merge resolves as a fast-forward:

`dolt merge --no-ff {{branch_name}}`

- EN (no matching Chinese example): Merge a branch and create a merge commit with a specific commit message:

`dolt merge --no-ff -m "{{message}}" {{branch_name}}`

- EN (no matching Chinese example): Abort the current conflict resolution process:

`dolt merge --abort`
