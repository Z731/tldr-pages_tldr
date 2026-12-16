# git for-each-repo

## English introduction

> Run a Git command on a list of repositories.
> Note: this command is experimental and may change.
> More information: <https://git-scm.com/docs/git-for-each-repo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run maintenance on each of a list of repositories stored in the `maintenance.repo` user configuration variable:

`git for-each-repo --config={{maintenance.repo}} {{maintenance run}}`

- EN (no matching Chinese example): Run `git pull` on each repository listed in a global configuration variable:

`git for-each-repo --config={{global_configuration_variable}} {{pull}}`
