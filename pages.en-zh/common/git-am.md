# git am

## English introduction

> Apply patch files. Useful when receiving commits via email.
> See also `git format-patch`, which can generate patch files.
> More information: <https://git-scm.com/docs/git-am>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Apply a patch file:

`git am {{path/to/file.patch}}`

- EN (no matching Chinese example): Abort the process of applying a patch file:

`git am --abort`

- EN (no matching Chinese example): Apply as much of a patch file as possible, saving failed hunks to reject files:

`git am --reject {{path/to/file.patch}}`
