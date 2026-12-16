# dvc fetch

## English introduction

> Download DVC tracked files and directories from a remote repository.
> More information: <https://dvc.org/doc/command-reference/fetch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Fetch the latest changes from the default remote upstream repository (if set):

`dvc fetch`

- EN (no matching Chinese example): Fetch changes from a specific remote upstream repository:

`dvc fetch --remote {{remote_name}}`

- EN (no matching Chinese example): Fetch the latest changes for a specific target/s:

`dvc fetch {{target/s}}`

- EN (no matching Chinese example): Fetch changes for all branch and tags:

`dvc fetch --all-branches --all-tags`

- EN (no matching Chinese example): Fetch changes for all commits:

`dvc fetch --all-commits`
