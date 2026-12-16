# glab issue

## English introduction

> Manage GitLab issues from the command-line.
> More information: <https://glab.readthedocs.io/en/latest/issue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a specific issue:

`glab issue view {{issue_number}}`

- EN (no matching Chinese example): Display a specific issue in the default web browser:

`glab issue view {{issue_number}} --web`

- EN (no matching Chinese example): Create a new issue in the default web browser:

`glab issue create --web`

- EN (no matching Chinese example): List the last 10 issues with the `bug` label:

`glab issue list --per-page {{10}} --label "{{bug}}"`

- EN (no matching Chinese example): List closed issues made by a specific user:

`glab issue list --closed --author {{username}}`

- EN (no matching Chinese example): Reopen a specific issue:

`glab issue reopen {{issue_number}}`
