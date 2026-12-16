# git prune

## English introduction

> Git command for pruning all unreachable objects from the object database.
> This command is often not used directly but as an internal command that is used by Git gc.
> More information: <https://git-scm.com/docs/git-prune>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Report what would be removed by Git prune without removing it:

`git prune --dry-run`

- EN (no matching Chinese example): Prune unreachable objects and display what has been pruned to `stdout`:

`git prune --verbose`

- EN (no matching Chinese example): Prune unreachable objects while showing progress:

`git prune --progress`
