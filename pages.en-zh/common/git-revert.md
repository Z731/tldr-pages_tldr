# git revert

## English introduction

> Create new commits which reverse the effect of earlier ones.
> More information: <https://git-scm.com/docs/git-revert>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Revert the most recent commit:

`git revert {{HEAD}}`

- EN (no matching Chinese example): Revert the 5th last commit:

`git revert HEAD~{{4}}`

- EN (no matching Chinese example): Revert multiple commits:

`git revert {{branch_name~5..branch_name~2}}`

- EN (no matching Chinese example): Don't create new commits, just change the working tree:

`git revert -n {{0c01a9..9a1743}}`
