# podman

## English introduction

> Simple management tool for pods, containers and images.
> Podman provides a Docker-CLI comparable command-line. Simply put: `alias docker=podman`.
> More information: <https://github.com/containers/podman/blob/main/commands-demo.md>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all containers (both running and stopped):

`podman ps --all`

- EN (no matching Chinese example): Create a container from an image, with a custom name:

`podman run --name {{container_name}} {{image}}`

- EN (no matching Chinese example): Start or stop an existing container:

`podman {{start|stop}} {{container_name}}`

- EN (no matching Chinese example): Pull an image from a registry (defaults to Docker Hub):

`podman pull {{image}}`

- EN (no matching Chinese example): Display the list of already downloaded images:

`podman images`

- EN (no matching Chinese example): Open a shell inside an already running container:

`podman exec --interactive --tty {{container_name}} {{sh}}`

- EN (no matching Chinese example): Remove a stopped container:

`podman rm {{container_name}}`

- EN (no matching Chinese example): Display the logs of one or more containers and follow log output:

`podman logs --follow {{container_name}} {{container_id}}`
