# nmcli general

## English introduction

> Manage general settings of NetworkManager.
> This subcommand can also be called with `nmcli g`.
> More information: <https://networkmanager.dev/docs/api/latest/nmcli.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the general status of NetworkManager:

`nmcli general`

- EN (no matching Chinese example): Show the hostname of the current device:

`nmcli general hostname`

- EN (no matching Chinese example): Change the hostname of the current device:

`sudo nmcli general hostname {{new_hostname}}`

- EN (no matching Chinese example): Show the permissions of NetworkManager:

`nmcli general permissions`

- EN (no matching Chinese example): Show the current logging level and domains:

`nmcli general logging`

- EN (no matching Chinese example): Set the logging level and/or domains (see `man NetworkManager.conf` for all available domains):

`nmcli general logging level {{INFO|OFF|ERR|WARN|DEBUG|TRACE}} domain {{domain_1,domain_2,...}}`
