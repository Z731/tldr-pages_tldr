# ps

## English introduction

> Information about running processes.
> More information: <https://manned.org/ps>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all running processes:

`ps aux`

- EN (no matching Chinese example): List all running processes including the full command string:

`ps auxww`

- EN (no matching Chinese example): Search for a process that matches a string:

`ps aux | grep {{string}}`

- EN (no matching Chinese example): List all processes of the current user in extra full format:

`ps --user $(id -u) -F`

- EN (no matching Chinese example): List all processes of the current user as a tree:

`ps --user $(id -u) f`

- EN (no matching Chinese example): Get the parent PID of a process:

`ps -o ppid= -p {{pid}}`

- EN (no matching Chinese example): Sort processes by memory consumption:

`ps --sort size`
