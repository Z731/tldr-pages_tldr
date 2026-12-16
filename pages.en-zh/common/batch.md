# batch

## English introduction

> Execute commands at a later time when the system load levels permit.
> Service atd (or atrun) should be running for the actual executions.
> More information: <https://manned.org/batch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute commands from standard input (press `Ctrl + D` when done):

`batch`

- EN (no matching Chinese example): Execute a command from standard input:

`echo "{{./make_db_backup.sh}}" | batch`

- EN (no matching Chinese example): Execute commands from a given file:

`batch -f {{path/to/file}}`
