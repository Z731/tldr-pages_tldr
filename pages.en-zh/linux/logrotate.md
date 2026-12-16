# logrotate

## English introduction

> Rotates, compresses, and mails system logs.
> More information: <https://manned.org/logrotate>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trigger a run manually:

`logrotate {{path/to/logrotate.conf}} --force`

- EN (no matching Chinese example): Run using a specific command to mail reports:

`logrotate {{path/to/logrotate.conf}} --mail {{/usr/bin/mail_command}}`

- EN (no matching Chinese example): Run without using a state (lock) file:

`logrotate {{path/to/logrotate.conf}} --state /dev/null`

- EN (no matching Chinese example): Run and skip the state (lock) file check:

`logrotate {{path/to/logrotate.conf}} --skip-state-lock`

- EN (no matching Chinese example): Tell `logrotate` to log verbose output into the log file:

`logrotate {{path/to/logrotate.conf}} --log {{path/to/log_file}}`
