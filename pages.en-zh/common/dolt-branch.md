# dolt branch

## English introduction

> Manage Dolt branches.
> More information: <https://github.com/dolthub/dolt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List local branches (current branch is highlighted by `*`):

`dolt branch`

- EN (no matching Chinese example): List all local and remote branches:

`dolt branch --all`

- EN (no matching Chinese example): Create a new branch based on the current branch:

`dolt branch {{branch_name}}`

- EN (no matching Chinese example): Create a new branch with the specified commit as the latest:

`dolt branch {{branch_name}} {{commit}}`

- EN (no matching Chinese example): Rename a branch:

`dolt branch --move {{branch_name1}} {{branch_name2}}`

- EN (no matching Chinese example): Duplicate a branch:

`dolt branch --copy {{branch_name1}} {{branch_name2}}`

- EN (no matching Chinese example): Delete a branch:

`dolt branch --delete {{branch_name}}`

- EN (no matching Chinese example): Display the name of the current branch:

`dolt branch --show-current`
