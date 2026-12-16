# git feature

## English introduction

> Create or merge feature branches.
> Feature branches obey the format feature/<name>.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-feature>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create and switch to a new feature branch:

`git feature {{feature_branch}}`

- EN (no matching Chinese example): Merge a feature branch into the current branch creating a merge commit:

`git feature finish {{feature_branch}}`

- EN (no matching Chinese example): Merge a feature branch into the current branch squashing the changes into one commit:

`git feature finish --squash {{feature_branch}}`

- EN (no matching Chinese example): Send changes from a specific feature branch to its remote counterpart:

`git feature {{feature_branch}} --remote {{remote_name}}`
