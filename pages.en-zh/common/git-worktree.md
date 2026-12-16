# git worktree

## English introduction

> Manage multiple working trees attached to the same repository.
> More information: <https://git-scm.com/docs/git-worktree>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new directory with the specified branch checked out into it:

`git worktree add {{path/to/directory}} {{branch}}`

- EN (no matching Chinese example): Create a new directory with a new branch checked out into it:

`git worktree add {{path/to/directory}} -b {{new_branch}}`

- EN (no matching Chinese example): List all the working directories attached to this repository:

`git worktree list`

- EN (no matching Chinese example): Remove a worktree (after deleting worktree directory):

`git worktree prune`
