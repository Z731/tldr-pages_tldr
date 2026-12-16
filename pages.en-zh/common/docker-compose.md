# docker compose

## English introduction

> Run and manage multi container docker applications.
> More information: <https://docs.docker.com/compose/reference/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all running containers:

`docker compose ps`

- EN (no matching Chinese example): Create and start all containers in the background using a `docker-compose.yml` file from the current directory:

`docker compose up -d`

- EN (no matching Chinese example): Start all containers, rebuild if necessary:

`docker compose up --build`

- EN (no matching Chinese example): Start all containers using an alternate compose file:

`docker compose --file {{path/to/file}} up`

- EN (no matching Chinese example): Stop all running containers:

`docker compose stop`

- EN (no matching Chinese example): Stop and remove all containers, networks, images, and volumes:

`docker compose down --rmi all --volumes`

- EN (no matching Chinese example): Follow logs for all containers:

`docker compose logs --follow`

- EN (no matching Chinese example): Follow logs for a specific container:

`docker compose logs --follow {{container_name}}`
