# daemon

## English introduction

> Run processes into daemons.
> More information: <https://manned.org/man/daemon.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command as a daemon:

`daemon --name="{{name}}" {{command}}`

- EN (no matching Chinese example): Run a command as a daemon which will restart if the command crashes:

`daemon --name="{{name}}" --respawn {{command}}`

- EN (no matching Chinese example): Run a command as a daemon which will restart if it crashes, with two attempts every 10 seconds:

`daemon --name="{{name}}" --respawn --attempts=2 --delay=10 {{command}}`

- EN (no matching Chinese example): Run a command as a daemon, writing logs to a specific file:

`daemon --name="{{name}}" --errlog={{path/to/file.log}} {{command}}`

- EN (no matching Chinese example): Kill a daemon (SIGTERM):

`daemon --name="{{name}}" --stop`

- EN (no matching Chinese example): List daemons:

`daemon --list`
