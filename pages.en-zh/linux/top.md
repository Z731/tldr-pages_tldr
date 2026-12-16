# top

## English introduction

> Display dynamic real-time information about running processes.
> More information: <https://manned.org/top>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start top:

`top`

- EN (no matching Chinese example): Do not show any idle or zombie processes:

`top -i`

- EN (no matching Chinese example): Show only processes owned by given user:

`top -u {{username}}`

- EN (no matching Chinese example): Sort processes by a field:

`top -o {{field_name}}`

- EN (no matching Chinese example): Show the individual threads of a given process:

`top -Hp {{process_id}}`

- EN (no matching Chinese example): Show only the processes with the given PID(s), passed as a comma-separated list. (Normally you wouldn't know PIDs off hand. This example picks the PIDs from the process name):

`top -p $(pgrep -d ',' {{process_name}})`

- EN (no matching Chinese example): Get help about interactive commands:

`?`
