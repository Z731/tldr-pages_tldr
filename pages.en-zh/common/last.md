# last

## English introduction

> View the last logged in users.
> More information: <https://manned.org/last>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): View last logins, their duration and other information as read from `/var/log/wtmp`:

`last`

- EN (no matching Chinese example): Specify how many of the last logins to show:

`last -n {{login_count}}`

- EN (no matching Chinese example): Print the full date and time for entries and then display the hostname column last to prevent truncation:

`last -F -a`

- EN (no matching Chinese example): View all logins by a specific user and show the IP address instead of the hostname:

`last {{username}} -i`

- EN (no matching Chinese example): View all recorded reboots (i.e., the last logins of the pseudo user "reboot"):

`last reboot`

- EN (no matching Chinese example): View all recorded shutdowns (i.e., the last logins of the pseudo user "shutdown"):

`last shutdown`
