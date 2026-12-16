# docker ps

## English introduction

> List Docker containers.
> More information: <https://docs.docker.com/engine/reference/commandline/ps/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List currently running docker containers:

`docker ps`

- EN (no matching Chinese example): List all docker containers (running and stopped):

`docker ps --all`

- EN (no matching Chinese example): Show the latest created container (includes all states):

`docker ps --latest`

- EN (no matching Chinese example): Filter containers that contain a substring in their name:

`docker ps --filter="name={{name}}"`

- EN (no matching Chinese example): Filter containers that share a given image as an ancestor:

`docker ps --filter "ancestor={{image}}:{{tag}}"`

- EN (no matching Chinese example): Filter containers by exit status code:

`docker ps --all --filter="exited={{code}}"`

- EN (no matching Chinese example): Filter containers by status (created, running, removing, paused, exited and dead):

`docker ps --filter="status={{status}}"`

- EN (no matching Chinese example): Filter containers that mount a specific volume or have a volume mounted in a specific path:

`docker ps --filter="volume={{path/to/directory}}" --format "table {{.ID}}\t{{.Image}}\t{{.Names}}\t{{.Mounts}}"`
