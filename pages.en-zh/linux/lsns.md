# lsns

## English introduction

> List information about all namespaces or about the specified namespace.
> More information: <https://man7.org/linux/man-pages/man8/lsns.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all namespaces:

`lsns`

- EN (no matching Chinese example): List namespaces in JSON format:

`lsns --json`

- EN (no matching Chinese example): List namespaces associated with {{pid}}:

`lsns --task {{pid}}`

- EN (no matching Chinese example): List the specified type of namespaces only:

`lsns --type <mnt|net|ipc|user|pid|uts|cgroup|time>`

- EN (no matching Chinese example): List namespaces, only showing the namespace ID, type, PID, and command:

`lsns --output NS,TYPE,PID,COMMAND`
