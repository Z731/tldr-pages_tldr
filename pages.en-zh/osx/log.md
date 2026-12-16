# log

## English introduction

> View, export, and configure logging systems.
> More information: <https://www.dssw.co.uk/reference/log.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Stream live system logs:

`log stream`

- EN (no matching Chinese example): Stream logs sent to `syslog` from the process with a specific PID:

`log stream --process {{process_id}}`

- EN (no matching Chinese example): Show logs sent to syslog from a process with a specific name:

`log show --predicate "process == '{{process_name}}'"`

- EN (no matching Chinese example): Export all logs to disk for the past hour:

`sudo log collect --last {{1h}} --output {{path/to/file.logarchive}}`
