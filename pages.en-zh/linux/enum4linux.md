# enum4linux

## English introduction

> Tool for enumerating Windows and Samba information from remote systems.
> More information: <https://labs.portcullis.co.uk/tools/enum4linux/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Try to enumerate using all methods:

`enum4linux -a {{remote_host}}`

- EN (no matching Chinese example): Enumerate using given login credentials:

`enum4linux -u {{user_name}} -p {{password}} {{remote_host}}`

- EN (no matching Chinese example): List usernames from a given host:

`enum4linux -U {{remote_host}}`

- EN (no matching Chinese example): List shares:

`enum4linux -S {{remote_host}}`

- EN (no matching Chinese example): Get OS information:

`enum4linux -o {{remote_host}}`
