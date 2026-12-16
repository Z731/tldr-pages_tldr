# etckeeper

## English introduction

> Track system configuration files in Git.
> More information: <https://etckeeper.branchable.com/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set up a Git repo and perform various setup tasks (run from `/etc`):

`sudo etckeeper init`

- EN (no matching Chinese example): Commit all changes in `/etc`:

`sudo etckeeper commit {{message}}`

- EN (no matching Chinese example): Run arbitrary Git commands:

`sudo etckeeper vcs {{status}}`

- EN (no matching Chinese example): Check if there are uncommitted changes (only returns an exit code):

`sudo etckeeper unclean`

- EN (no matching Chinese example): Destroy existing repo and stop tracking changes:

`sudo etckeeper uninit`
