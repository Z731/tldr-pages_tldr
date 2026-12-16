# gh issue

## English introduction

> Manage GitHub issues from the command-line.
> More information: <https://cli.github.com/manual/gh_issue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a specific issue:

`gh issue view {{issue_number}}`

- EN (no matching Chinese example): Display a specific issue in the default web browser:

`gh issue view {{issue_number}} --web`

- EN (no matching Chinese example): Create a new issue in the default web browser:

`gh issue create --web`

- EN (no matching Chinese example): List the last 10 issues with the `bug` label:

`gh issue list --limit {{10}} --label "{{bug}}"`

- EN (no matching Chinese example): List closed issues made by a specific user:

`gh issue list --state closed --author {{username}}`

- EN (no matching Chinese example): Display the status of issues relevant to the user, in a specific repository:

`gh issue status --repo {{owner}}/{{repository}}`

- EN (no matching Chinese example): Reopen a specific issue:

`gh issue reopen {{issue_number}}`
