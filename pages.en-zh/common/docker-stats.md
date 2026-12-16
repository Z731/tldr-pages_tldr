# docker stats

## English introduction

> Display a live stream of resource usage statistics for containers.
> More information: <https://docs.docker.com/engine/reference/commandline/stats/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a live stream for the statistics of all running containers:

`docker stats`

- EN (no matching Chinese example): Display a live stream of statistics for a space-separated list of containers:

`docker stats {{container_name}}`

- EN (no matching Chinese example): Change the columns format to display container's CPU usage percentage:

`docker stats --format "{{.Name}}:\t{{.CPUPerc}}"`

- EN (no matching Chinese example): Display statistics for all containers (both running and stopped):

`docker stats --all`

- EN (no matching Chinese example): Disable streaming stats and only pull the current stats:

`docker stats --no-stream`
