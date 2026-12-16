# gh config

## English introduction

> Change configuration for GitHub cli.
> More information: <https://cli.github.com/manual/gh_config>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display what Git protocol is being used:

`gh config get git_protocol`

- EN (no matching Chinese example): Set protocol to SSH:

`gh config set git_protocol {{ssh}}`

- EN (no matching Chinese example): Use `delta` in side-by-side mode as the default pager for all `gh` commands:

`gh config set pager '{{delta --side-by-side}}'`

- EN (no matching Chinese example): Set text editor to Vim:

`gh config set editor {{vim}}`

- EN (no matching Chinese example): Reset to default text editor:

`gh config set editor {{""}}`

- EN (no matching Chinese example): Disable interactive prompts:

`gh config set prompt {{disabled}}`

- EN (no matching Chinese example): Set a specific configuration value:

`gh config set {{key}} {{value}}`
