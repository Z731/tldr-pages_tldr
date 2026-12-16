# docker system

## English introduction

> Manage Docker data and display system-wide information.
> More information: <https://docs.docker.com/engine/reference/commandline/system/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show help:

`docker system`

- EN (no matching Chinese example): Show docker disk usage:

`docker system df`

- EN (no matching Chinese example): Show detailed information on disk usage:

`docker system df --verbose`

- EN (no matching Chinese example): Remove unused data:

`docker system prune`

- EN (no matching Chinese example): Remove unused data created more than a specified amount of time in the past:

`docker system prune --filter="until={{hours}}h{{minutes}}m"`

- EN (no matching Chinese example): Display real-time events from the Docker daemon:

`docker system events`

- EN (no matching Chinese example): Display real-time events from containers streamed as valid JSON Lines:

`docker system events --filter 'type=container' --format '{{json .}}'`

- EN (no matching Chinese example): Display system-wide information:

`docker system info`
