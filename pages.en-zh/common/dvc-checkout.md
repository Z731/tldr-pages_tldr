# dvc checkout

## English introduction

> Checkout data files and directories from cache.
> More information: <https://dvc.org/doc/command-reference/checkout>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Checkout the latest version of all target files and directories:

`dvc checkout`

- EN (no matching Chinese example): Checkout the latest version of a specified target:

`dvc checkout {{target}}`

- EN (no matching Chinese example): Checkout a specific version of a target from a different Git commit/tag/branch:

`git checkout {{commit_hash|tag|branch}} {{target}} && dvc checkout {{target}}`
