# docker run

## English introduction

> Run a command in a new Docker container.
> More information: <https://docs.docker.com/engine/reference/commandline/run/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run command in a new container from a tagged image:

`docker run {{image:tag}} {{command}}`

- EN (no matching Chinese example): Run command in a new container in background and display its ID:

`docker run --detach {{image}} {{command}}`

- EN (no matching Chinese example): Run command in a one-off container in interactive mode and pseudo-TTY:

`docker run --rm --interactive --tty {{image}} {{command}}`

- EN (no matching Chinese example): Run command in a new container with passed environment variables:

`docker run --env '{{variable}}={{value}}' --env {{variable}} {{image}} {{command}}`

- EN (no matching Chinese example): Run command in a new container with bind mounted volumes:

`docker run --volume {{/path/to/host_path}}:{{/path/to/container_path}} {{image}} {{command}}`

- EN (no matching Chinese example): Run command in a new container with published ports:

`docker run --publish {{host_port}}:{{container_port}} {{image}} {{command}}`

- EN (no matching Chinese example): Run command in a new container overwriting the entrypoint of the image:

`docker run --entrypoint {{command}} {{image}}`

- EN (no matching Chinese example): Run command in a new container connecting it to a network:

`docker run --network {{network}} {{image}}`
