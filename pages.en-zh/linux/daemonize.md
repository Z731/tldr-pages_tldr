# daemonize

## English introduction

> Run a command (that does not daemonize itself) as a Unix daemon.
> More information: <https://software.clapper.org/daemonize/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command as a daemon:

`daemonize {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Write the PID to the specified file:

`daemonize -p {{path/to/pidfile}} {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Use a lock file to ensure that only one instance runs at a time:

`daemonize -l {{path/to/lockfile}} {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Use the specified user account:

`sudo daemonize -u {{user}} {{command}} {{command_arguments}}`
