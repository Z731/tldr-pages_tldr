# fuser

## English introduction

> Display process IDs currently using files or sockets.
> More information: <https://manned.org/fuser>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find which processes are accessing a file or directory:

`fuser {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Show more fields (`USER`, `PID`, `ACCESS` and `COMMAND`):

`fuser --verbose {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Identify processes using a TCP socket:

`fuser --namespace tcp {{port}}`

- EN (no matching Chinese example): Kill all processes accessing a file or directory (sends the `SIGKILL` signal):

`fuser --kill {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Find which processes are accessing the filesystem containing a specific file or directory:

`fuser --mount {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Kill all processes with a TCP connection on a specific port:

`fuser --kill {{port}}/tcp`
