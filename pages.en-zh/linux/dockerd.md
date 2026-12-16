# dockerd

## English introduction

> A persistent process to start and manage docker containers.
> More information: <https://docs.docker.com/engine/reference/commandline/dockerd/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run docker daemon:

`dockerd`

- EN (no matching Chinese example): Run docker daemon and config it to listen to specific sockets (UNIX and TCP):

`dockerd --host unix://{{path/to/tmp.sock}} --host tcp://{{ip}}`

- EN (no matching Chinese example): Run with specific daemon PID file:

`dockerd --pidfile {{path/to/pid_file}}`

- EN (no matching Chinese example): Run in debug mode:

`dockerd --debug`

- EN (no matching Chinese example): Run and set a specific log level:

`dockerd --log-level={{debug|info|warn|error|fatal}}`
