# git checkout

## English introduction

> Checkout a branch or paths to the working tree.
> More information: <https://git-scm.com/docs/git-checkout>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create and switch to a new branch:

`git checkout -b {{branch_name}}`

- EN (no matching Chinese example): Create and switch to a new branch based on a specific reference (branch, remote/branch, tag are examples of valid references):

`git checkout -b {{branch_name}} {{reference}}`

- EN (no matching Chinese example): Switch to an existing local branch:

`git checkout {{branch_name}}`

- EN (no matching Chinese example): Switch to the previously checked out branch:

`git checkout -`

- EN (no matching Chinese example): Switch to an existing remote branch:

`git checkout --track {{remote_name}}/{{branch_name}}`

- EN (no matching Chinese example): Discard all unstaged changes in the current directory (see `git reset` for more undo-like commands):

`git checkout .`

- EN (no matching Chinese example): Discard unstaged changes to a given file:

`git checkout {{path/to/file}}`

- EN (no matching Chinese example): Replace a file in the current directory with the version of it committed in a given branch:

`git checkout {{branch_name}} -- {{path/to/file}}`
