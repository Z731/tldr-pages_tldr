# git branch

## English introduction

> Main Git command for working with branches.
> More information: <https://git-scm.com/docs/git-branch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all branches (local and remote; the current branch is highlighted by `*`):

`git branch --all`

- EN (no matching Chinese example): List which branches include a specific Git commit in their history:

`git branch --all --contains {{commit_hash}}`

- EN (no matching Chinese example): Show the name of the current branch:

`git branch --show-current`

- EN (no matching Chinese example): Create new branch based on the current commit:

`git branch {{branch_name}}`

- EN (no matching Chinese example): Create new branch based on a specific commit:

`git branch {{branch_name}} {{commit_hash}}`

- EN (no matching Chinese example): Rename a branch (must not have it checked out to do this):

`git branch -m {{old_branch_name}} {{new_branch_name}}`

- EN (no matching Chinese example): Delete a local branch (must not have it checked out to do this):

`git branch -d {{branch_name}}`

- EN (no matching Chinese example): Delete a remote branch:

`git push {{remote_name}} --delete {{remote_branch_name}}`
