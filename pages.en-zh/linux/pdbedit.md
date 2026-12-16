# pdbedit

## English introduction

> Edit the Samba user database.
> For simple user add/remove/password, you can also use `smbpasswd`.
> More information: <https://manned.org/pdbedit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all Samba users (use verbose flag to show their settings):

`sudo pdbedit --list --verbose`

- EN (no matching Chinese example): Add an existing Unix user to Samba (will prompt for password):

`sudo pdbedit --user {{username}} --create`

- EN (no matching Chinese example): Remove a Samba user:

`sudo pdbedit --user {{username}} --delete`

- EN (no matching Chinese example): Reset a Samba user's failed password counter:

`sudo pdbedit --user {{username}} --bad-password-count-reset`
