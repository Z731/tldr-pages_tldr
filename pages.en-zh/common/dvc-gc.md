# dvc gc

## English introduction

> Remove unused files and directories from the cache or remote storage.
> More information: <https://dvc.org/doc/command-reference/gc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Garbage collect from the cache, keeping only versions referenced by the current workspace:

`dvc gc --workspace`

- EN (no matching Chinese example): Garbage collect from the cache, keeping only versions referenced by branch, tags, and commits:

`dvc gc --all-branches --all-tags --all-commits`

- EN (no matching Chinese example): Garbage collect from the cache, including the default cloud remote storage (if set):

`dvc gc --all-commits --cloud`

- EN (no matching Chinese example): Garbage collect from the cache, including a specific cloud remote storage:

`dvc gc --all-commits --cloud --remote {{remote_name}}`
