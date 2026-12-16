# git commit-tree

## English introduction

> Low level utility to create commit objects.
> See also: `git commit`.
> More information: <https://git-scm.com/docs/git-commit-tree>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a commit object with the specified message:

`git commit-tree {{tree}} -m "{{message}}"`

- EN (no matching Chinese example): Create a commit object reading the message from a file (use `-` for `stdin`):

`git commit-tree {{tree}} -F {{path/to/file}}`

- EN (no matching Chinese example): Create a GPG-signed commit object:

`git commit-tree {{tree}} -m "{{message}}" --gpg-sign`

- EN (no matching Chinese example): Create a commit object with the specified parent commit object:

`git commit-tree {{tree}} -m "{{message}}" -p {{parent_commit_sha}}`
