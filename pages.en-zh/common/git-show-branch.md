# git show-branch

## English introduction

> Show branches and their commits.
> More information: <https://git-scm.com/docs/git-show-branch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show a summary of the latest commit on a branch:

`git show-branch {{branch_name|ref|commit}}`

- EN (no matching Chinese example): Compare commits in the history of multiple commits or branches:

`git show-branch {{branch_name|ref|commit}}`

- EN (no matching Chinese example): Compare all remote tracking branches:

`git show-branch --remotes`

- EN (no matching Chinese example): Compare both local and remote tracking branches:

`git show-branch --all`

- EN (no matching Chinese example): List the latest commits in all branches:

`git show-branch --all --list`

- EN (no matching Chinese example): Compare a given branch with the current branch:

`git show-branch --current {{commit|branch_name|ref}}`

- EN (no matching Chinese example): Display the commit name instead of the relative name:

`git show-branch --sha1-name --current {{current|branch_name|ref}}`

- EN (no matching Chinese example): Keep going a given number of commits past the common ancestor:

`git show-branch --more {{5}} {{commit|branch_name|ref}} {{commit|branch_name|ref}} {{...}}`
