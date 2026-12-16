# doas

## English introduction

> Executes a command as another user.
> More information: <https://man.openbsd.org/doas>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command as root:

`doas {{command}}`

- EN (no matching Chinese example): Run a command as another user:

`doas -u {{user}} {{command}}`

- EN (no matching Chinese example): Launch the default shell as root:

`doas -s`

- EN (no matching Chinese example): Parse a config file and check if the execution of a command as another user is allowed:

`doas -C {{config_file}} {{command}}`

- EN (no matching Chinese example): Make `doas` request a password even after it was supplied earlier:

`doas -L`
