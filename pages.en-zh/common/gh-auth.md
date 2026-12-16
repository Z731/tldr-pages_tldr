# gh auth

## English introduction

> Authenticate with a GitHub host from the command-line.
> More information: <https://cli.github.com/manual/gh_auth>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in with interactive prompt:

`gh auth login`

- EN (no matching Chinese example): Log in with a token from standard input (created in https://github.com/settings/tokens):

`echo {{your_token}} | gh auth login --with-token`

- EN (no matching Chinese example): Check if you are logged in:

`gh auth status`

- EN (no matching Chinese example): Log out:

`gh auth logout`

- EN (no matching Chinese example): Log in with a specific GitHub Enterprise Server:

`gh auth login --hostname {{github.example.com}}`

- EN (no matching Chinese example): Refresh the session to ensure authentication credentials have the correct minimum scopes (removes additional scopes requested previously):

`gh auth refresh`

- EN (no matching Chinese example): Expand the permission scopes:

`gh auth refresh --scopes {{repo,admin:repo_hook,admin:org,admin:public_key,admin:org_hook,...}}`
