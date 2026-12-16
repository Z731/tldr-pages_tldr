# query

## English introduction

> Displays information about user sessions and process.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/query>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display all user sessions:

`query session`

- EN (no matching Chinese example): Display the current user sessions on a remote computer:

`query session /server:{{hostname}}`

- EN (no matching Chinese example): Display logged in users:

`query user`

- EN (no matching Chinese example): Display all user sessions on a remote computer:

`query session /server:{{hostname}}`

- EN (no matching Chinese example): Display all running processes:

`query process`

- EN (no matching Chinese example): Display running processes by session or user name:

`query process {{session_name|user_name}}`
