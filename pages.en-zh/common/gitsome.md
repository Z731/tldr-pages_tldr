# gitsome

## English introduction

> A terminal-based interface for GitHub, accessed via the `gh` command.
> It also provides menu-style autocomplete suggestions for `git` commands.
> More information: <https://github.com/donnemartin/gitsome>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Enter the gitsome shell (optional), to enable autocompletion and interactive help for Git (and gh) commands:

`gitsome`

- EN (no matching Chinese example): Setup GitHub integration with the current account:

`gh configure`

- EN (no matching Chinese example): List notifications for the current account (as would be seen in https://github.com/notifications):

`gh notifications`

- EN (no matching Chinese example): List the current account's starred repos, filtered by a given search string:

`gh starred "{{python 3}}"`

- EN (no matching Chinese example): View the recent activity feed of a given GitHub repository:

`gh feed {{tldr-pages/tldr}}`

- EN (no matching Chinese example): View the recent activity feed for a given GitHub user, using the default pager (e.g. `less`):

`gh feed {{torvalds}} -p`
