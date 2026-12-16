# docker network

## English introduction

> Create and manage docker networks.
> More information: <https://docs.docker.com/engine/reference/commandline/network/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available and configured networks on docker daemon:

`docker network ls`

- EN (no matching Chinese example): Create a user-defined network:

`docker network create --driver {{driver_name}} {{network_name}}`

- EN (no matching Chinese example): Display detailed information of a space-separated list of networks:

`docker network inspect {{network_name}}`

- EN (no matching Chinese example): Connect a container to a network using a name or ID:

`docker network connect {{network_name}} {{container_name|ID}}`

- EN (no matching Chinese example): Disconnect a container from a network:

`docker network disconnect {{network_name}} {{container_name|ID}}`

- EN (no matching Chinese example): Remove all unused (not referenced by any container) networks:

`docker network prune`

- EN (no matching Chinese example): Remove a space-separated list of unused networks:

`docker network rm {{network_name}}`
