# lsof

## English introduction

> Lists open files and the corresponding processes.
> Note: Root privileges (or sudo) is required to list files opened by others.
> More information: <https://manned.org/lsof>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find the processes that have a given file open:

`lsof {{path/to/file}}`

- EN (no matching Chinese example): Find the process that opened a local internet port:

`lsof -i :{{port}}`

- EN (no matching Chinese example): Only output the process ID (PID):

`lsof -t {{path/to/file}}`

- EN (no matching Chinese example): List files opened by the given user:

`lsof -u {{username}}`

- EN (no matching Chinese example): List files opened by the given command or process:

`lsof -c {{process_or_command_name}}`

- EN (no matching Chinese example): List files opened by a specific process, given its PID:

`lsof -p {{PID}}`

- EN (no matching Chinese example): List open files in a directory:

`lsof +D {{path/to/directory}}`

- EN (no matching Chinese example): Find the process that is listening on a local IPv6 TCP port and don't convert network or port numbers:

`lsof -i6TCP:{{port}} -sTCP:LISTEN -n -P`
