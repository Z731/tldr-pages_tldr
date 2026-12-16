# git check-ref-format

## English introduction

> Checks if a given refname is acceptable, and exits with a non-zero status if it is not.
> More information: <https://git-scm.com/docs/git-check-ref-format>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the format of the specified refname:

`git check-ref-format {{refs/head/refname}}`

- EN (no matching Chinese example): Print the name of the last branch checked out:

`git check-ref-format --branch @{-1}`

- EN (no matching Chinese example): Normalize a refname:

`git check-ref-format --normalize {{refs/head/refname}}`
