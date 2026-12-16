# git restore

## English introduction

> Restore working tree files. Requires Git version 2.23+.
> See also `git checkout` and `git reset`.
> More information: <https://git-scm.com/docs/git-restore>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Restore an unstaged file to the version of the current commit (HEAD):

`git restore {{path/to/file}}`

- EN (no matching Chinese example): Restore an unstaged file to the version of a specific commit:

`git restore --source {{commit}} {{path/to/file}}`

- EN (no matching Chinese example): Discard all unstaged changes to tracked files:

`git restore :/`

- EN (no matching Chinese example): Unstage a file:

`git restore --staged {{path/to/file}}`

- EN (no matching Chinese example): Unstage all files:

`git restore --staged :/`

- EN (no matching Chinese example): Discard all changes to files, both staged and unstaged:

`git restore --worktree --staged :/`

- EN (no matching Chinese example): Interactively select sections of files to restore:

`git restore --patch`
