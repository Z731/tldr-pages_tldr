# unshare

## English introduction

> Execute a command in new user-defined namespaces.
> More information: <https://www.kernel.org/doc/html/latest/userspace-api/unshare.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a command without sharing access to connected networks:

`unshare --net {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Execute a command as a child process without sharing mounts, processes, or networks:

`unshare --mount --pid --net --fork {{command}} {{command_arguments}}`
