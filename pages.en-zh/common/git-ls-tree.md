# git ls-tree

## English introduction

> List the contents of a tree object.
> More information: <https://git-scm.com/docs/git-ls-tree>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the contents of the tree on a branch:

`git ls-tree {{branch_name}}`

- EN (no matching Chinese example): List the contents of the tree on a commit, recursing into subtrees:

`git ls-tree -r {{commit_hash}}`

- EN (no matching Chinese example): List only the filenames of the tree on a commit:

`git ls-tree --name-only {{commit_hash}}`
