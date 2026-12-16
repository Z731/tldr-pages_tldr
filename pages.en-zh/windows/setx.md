# setx

## English introduction

> Sets persistent environment variables.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/setx>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set an environment variable for the current user:

`setx {{variable}} {{value}}`

- EN (no matching Chinese example): Set an environment variable for the current machine:

`setx {{variable}} {{value}} /M`

- EN (no matching Chinese example): Set an environment variable for a user on a remote machine:

`setx /s {{hostname}} /u {{username}} /p {{password}} {{variable}} {{value}}`

- EN (no matching Chinese example): Set an environment variable from a registry key value:

`setx {{variable}} /k {{registry\key\path}}`
