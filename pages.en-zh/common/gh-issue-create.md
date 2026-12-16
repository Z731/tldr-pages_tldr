# gh issue create

## English introduction

> Create GitHub issues on a repository from the command-line.
> More information: <https://cli.github.com/manual/gh_issue_create>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new issue against the current repository interactively:

`gh issue create`

- EN (no matching Chinese example): Create a new issue with the `bug` label interactively:

`gh issue create --label "{{bug}}"`

- EN (no matching Chinese example): Create a new issue interactively and assign it to the specified users:

`gh issue create --assignee {{user1,user2,...}}`

- EN (no matching Chinese example): Create a new issue with a title, body and assign it to the current user:

`gh issue create --title "{{title}}" --body "{{body}}" --assignee "{{@me}}"`

- EN (no matching Chinese example): Create a new issue interactively, reading the body text from a file:

`gh issue create --body-file {{path/to/file}}`

- EN (no matching Chinese example): Create a new issue in the default web browser:

`gh issue create --web`

- EN (no matching Chinese example): Display the help:

`gh issue create --help`
