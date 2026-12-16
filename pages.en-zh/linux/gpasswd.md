# gpasswd

## English introduction

> Administer `/etc/group` and `/etc/gshadow`.
> More information: <https://manned.org/gpasswd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Define group administrators:

`sudo gpasswd -A {{user1,user2}} {{group}}`

- EN (no matching Chinese example): Set the list of group members:

`sudo gpasswd -M {{user1,user2}} {{group}}`

- EN (no matching Chinese example): Create a password for the named group:

`gpasswd {{group}}`

- EN (no matching Chinese example): Add a user to the named group:

`gpasswd -a {{user}} {{group}}`

- EN (no matching Chinese example): Remove a user from the named group:

`gpasswd -d {{user}} {{group}}`
