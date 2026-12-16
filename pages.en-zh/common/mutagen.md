# mutagen

## English introduction

> Real-time file synchronization and network forwarding tool.
> More information: <https://mutagen.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a synchronization session between a local directory and a remote host:

`mutagen sync create --name={{session_name}} {{/path/to/local/directory/}} {{user}}@{{host}}:{{/path/to/remote/directory/}}`

- EN (no matching Chinese example): Start a synchronization session between a local directory and a Docker container:

`mutagen sync create --name={{session_name}} {{/path/to/local/directory/}} docker://{{user}}@{{container_name}}{{/path/to/remote/directory/}}`

- EN (no matching Chinese example): Stop a running session:

`mutagen sync terminate {{session_name}}`

- EN (no matching Chinese example): Start a project:

`mutagen project start`

- EN (no matching Chinese example): Stop a project:

`mutagen project terminate`

- EN (no matching Chinese example): List running sessions for the current project:

`mutagen project list`
