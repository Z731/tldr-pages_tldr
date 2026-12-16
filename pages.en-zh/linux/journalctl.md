# journalctl

## English introduction

> Query the systemd journal.
> More information: <https://manned.org/journalctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all messages with priority level 3 (errors) from this [b]oot:

`journalctl -b --priority={{3}}`

- EN (no matching Chinese example): Show all messages from last [b]oot:

`journalctl -b -1`

- EN (no matching Chinese example): Delete journal logs which are older than 2 days:

`journalctl --vacuum-time={{2d}}`

- EN (no matching Chinese example): [f]ollow new messages (like `tail -f` for traditional syslog):

`journalctl -f`

- EN (no matching Chinese example): Show all messages by a specific [u]nit:

`journalctl -u {{unit}}`

- EN (no matching Chinese example): Filter messages within a time range (either timestamp or placeholders like "yesterday"):

`journalctl --since {{now|today|yesterday|tomorrow}} --until {{YYYY-MM-DD HH:MM:SS}}`

- EN (no matching Chinese example): Show all messages by a specific process:

`journalctl _PID={{pid}}`

- EN (no matching Chinese example): Show all messages by a specific executable:

`journalctl {{path/to/executable}}`
