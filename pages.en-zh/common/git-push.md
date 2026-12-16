# git push

## English introduction

> Push commits to a remote repository.
> More information: <https://git-scm.com/docs/git-push>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send local changes in the current branch to its default remote counterpart:

`git push`

- EN (no matching Chinese example): Send changes from a specific local branch to its remote counterpart:

`git push {{remote_name}} {{local_branch}}`

- EN (no matching Chinese example): Send changes from a specific local branch to its remote counterpart, and set the remote one as the default push/pull target of the local one:

`git push -u {{remote_name}} {{local_branch}}`

- EN (no matching Chinese example): Send changes from a specific local branch to a specific remote branch:

`git push {{remote_name}} {{local_branch}}:{{remote_branch}}`

- EN (no matching Chinese example): Send changes on all local branches to their counterparts in a given remote repository:

`git push --all {{remote_name}}`

- EN (no matching Chinese example): Delete a branch in a remote repository:

`git push {{remote_name}} --delete {{remote_branch}}`

- EN (no matching Chinese example): Remove remote branches that don't have a local counterpart:

`git push --prune {{remote_name}}`

- EN (no matching Chinese example): Publish tags that aren't yet in the remote repository:

`git push --tags`
