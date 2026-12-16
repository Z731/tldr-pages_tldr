# podman-compose

## English introduction

> Run and manage Compose Specification container definition.
> More information: <https://github.com/containers/podman-compose>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all running containers:

`podman-compose ps`

- EN (no matching Chinese example): Create and start all containers in the background using a local `docker-compose.yml`:

`podman-compose up -d`

- EN (no matching Chinese example): Start all containers, building if needed:

`podman-compose up --build`

- EN (no matching Chinese example): Start all containers using an alternate compose file:

`podman-compose {{path/to/file}} up`

- EN (no matching Chinese example): Stop all running containers:

`podman-compose stop`

- EN (no matching Chinese example): Remove all containers, networks, and volumes:

`podman-compose down --volumes`

- EN (no matching Chinese example): Follow logs for a container (omit all container names):

`podman-compose logs --follow {{container_name}}`

- EN (no matching Chinese example): Run a one-time command in a service with no ports mapped:

`podman-compose run {{service_name}} {{command}}`
