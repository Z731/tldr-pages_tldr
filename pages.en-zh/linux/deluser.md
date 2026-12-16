# deluser

## English introduction

> Delete a user from the system.
> More information: <https://manpages.debian.org/latest/adduser/deluser.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Remove a user:

`sudo deluser {{username}}`

- EN (no matching Chinese example): Remove a user and their home directory:

`sudo deluser --remove-home {{username}}`

- EN (no matching Chinese example): Remove a user and their home, but backup their files into a `.tar.gz` file in the specified directory:

`sudo deluser --backup-to {{path/to/backup_directory}} --remove-home {{username}}`

- EN (no matching Chinese example): Remove a user, and all files owned by them:

`sudo deluser --remove-all-files {{username}}`
