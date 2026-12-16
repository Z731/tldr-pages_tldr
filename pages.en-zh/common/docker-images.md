# docker images

## English introduction

> Manage Docker images.
> More information: <https://docs.docker.com/engine/reference/commandline/images/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all Docker images:

`docker images`

- EN (no matching Chinese example): List all Docker images including intermediates:

`docker images --all`

- EN (no matching Chinese example): List the output in quiet mode (only numeric IDs):

`docker images --quiet`

- EN (no matching Chinese example): List all Docker images not used by any container:

`docker images --filter dangling=true`

- EN (no matching Chinese example): List images that contain a substring in their name:

`docker images "{{*name*}}"`
