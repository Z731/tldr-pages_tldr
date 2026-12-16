# git cherry-pick

## English introduction

> Apply the changes introduced by existing commits to the current branch.
> To apply changes to another branch, first use `git checkout` to switch to the desired branch.
> More information: <https://git-scm.com/docs/git-cherry-pick>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Apply a commit to the current branch:

`git cherry-pick {{commit}}`

- EN (no matching Chinese example): Apply a range of commits to the current branch (see also `git rebase --onto`):

`git cherry-pick {{start_commit}}~..{{end_commit}}`

- EN (no matching Chinese example): Apply multiple (non-sequential) commits to the current branch:

`git cherry-pick {{commit_1}} {{commit_2}}`

- EN (no matching Chinese example): Add the changes of a commit to the working directory, without creating a commit:

`git cherry-pick -n {{commit}}`
