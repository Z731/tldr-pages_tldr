# docker service

## English introduction

> Manage the services on a docker daemon.
> More information: <https://docs.docker.com/engine/reference/commandline/service/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the services on a docker daemon:

`docker service ls`

- EN (no matching Chinese example): Create a new service:

`docker service create --name {{service_name}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Display detailed information of a space-separated list of services:

`docker service inspect {{service_name|ID}}`

- EN (no matching Chinese example): List the tasks of a space-separated list of services:

`docker service ps {{service_name|ID}}`

- EN (no matching Chinese example): Scale to a specific number of replicas for a space-separated list of services:

`docker service scale {{service_name}}={{count_of_replicas}}`

- EN (no matching Chinese example): Remove a space-separated list of services:

`docker service rm {{service_name|ID}}`
