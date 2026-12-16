# homectl

## English introduction

> Create, remove, change or inspect home directories using the systemd-homed service.
> More information: <https://manned.org/homectl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List user accounts and their associated home directories:

`homectl list`

- EN (no matching Chinese example): Create a user account and their associated home directory:

`sudo homectl create {{username}}`

- EN (no matching Chinese example): Remove a specific user and the associated home directory:

`sudo homectl remove {{username}}`

- EN (no matching Chinese example): Change the password for a specific user:

`sudo homectl passwd {{username}}`

- EN (no matching Chinese example): Run a shell or a command with access to a specific home directory:

`sudo homectl with {{username}} -- {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Lock or unlock a specific home directory:

`sudo homectl {{lock|unlock}} {{username}}`

- EN (no matching Chinese example): Change the disk space assigned to a specific home directory to 100 GiB:

`sudo homectl resize {{username}} {{100G}}`

- EN (no matching Chinese example): Display help:

`homectl --help`
