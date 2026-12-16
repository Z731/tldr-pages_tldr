# lpass

## English introduction

> Command-line interface for the LastPass password manager.
> More information: <https://github.com/lastpass/lastpass-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in to your LastPass account, by entering your master password when prompted:

`lpass login {{username}}`

- EN (no matching Chinese example): Show login status:

`lpass status`

- EN (no matching Chinese example): List all sites grouped by category:

`lpass ls`

- EN (no matching Chinese example): Generate a new password for gmail.com with the identifier `myinbox` and add to LastPass:

`lpass generate --username {{username}} --url {{gmail.com}} {{myinbox}} {{password_length}}`

- EN (no matching Chinese example): Show password for a specified entry:

`lpass show {{myinbox}} --password`
