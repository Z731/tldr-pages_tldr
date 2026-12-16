# slackcat

## English introduction

> Utility for passing files and command output to Slack.
> More information: <https://github.com/bcicen/slackcat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Post a file to Slack:

`slackcat --channel {{channel_name}} {{path/to/file}}`

- EN (no matching Chinese example): Post a file to Slack with a custom filename:

`slackcat --channel {{channel_name}} --filename={{filename}} {{path/to/file}}`

- EN (no matching Chinese example): Pipe command output to Slack as a text snippet:

`{{command}} | slackcat --channel {{channel_name}} --filename={{snippet_name}}`

- EN (no matching Chinese example): Stream command output to Slack continuously:

`{{command}} | slackcat --channel {{channel_name}} --stream`
