# usermod

## English introduction

> Modifies a user account.
> See also: `users`, `useradd`, `userdel`.
> More information: <https://manned.org/usermod>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Change a username:

`sudo usermod --login {{new_username}} {{username}}`

- EN (no matching Chinese example): Change a user id:

`sudo usermod --uid {{id}} {{username}}`

- EN (no matching Chinese example): Change a user shell:

`sudo usermod --shell {{path/to/shell}} {{username}}`

- EN (no matching Chinese example): Add a user to supplementary groups (mind the lack of whitespace):

`sudo usermod --append --groups {{group1,group2,...}} {{username}}`

- EN (no matching Chinese example): Change a user home directory:

`sudo usermod --move-home --home {{path/to/new_home}} {{username}}`
