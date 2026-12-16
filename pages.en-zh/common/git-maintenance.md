# git-maintenance

## English introduction

> Run tasks to optimize Git repository data.
> More information: <https://git-scm.com/docs/git-maintenance>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Register the current repository in the user's list of repositories to daily have maintenance run:

`git maintenance register`

- EN (no matching Chinese example): Start running maintenance on the current repository:

`git maintenance start`

- EN (no matching Chinese example): Halt the background maintenance schedule for the current repository:

`git maintenance stop`

- EN (no matching Chinese example): Remove the current repository from the user's maintenance repository list:

`git maintenance unregister`

- EN (no matching Chinese example): Run a specific maintenance task on the current repository:

`git maintenance run --task={{commit-graph|gc|incremental-repack|loose-objects|pack-refs|prefetch}}`
