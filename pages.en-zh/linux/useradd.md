# useradd

## English introduction

> Create a new user.
> See also: `users`, `userdel`, `usermod`.
> More information: <https://manned.org/useradd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new user:

`sudo useradd {{username}}`

- EN (no matching Chinese example): Create a new user with the specified user id:

`sudo useradd --uid {{id}} {{username}}`

- EN (no matching Chinese example): Create a new user with the specified shell:

`sudo useradd --shell {{path/to/shell}} {{username}}`

- EN (no matching Chinese example): Create a new user belonging to additional groups (mind the lack of whitespace):

`sudo useradd --groups {{group1,group2,...}} {{username}}`

- EN (no matching Chinese example): Create a new user with the default home directory:

`sudo useradd --create-home {{username}}`

- EN (no matching Chinese example): Create a new user with the home directory filled by template directory files:

`sudo useradd --skel {{path/to/template_directory}} --create-home {{username}}`

- EN (no matching Chinese example): Create a new system user without the home directory:

`sudo useradd --system {{username}}`
