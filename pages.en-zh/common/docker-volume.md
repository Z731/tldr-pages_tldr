# docker volume

## English introduction

> Manage Docker volumes.
> More information: <https://docs.docker.com/engine/reference/commandline/volume/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a volume:

`docker volume create {{volume_name}}`

- EN (no matching Chinese example): Create a volume with a specific label:

`docker volume create --label {{label}} {{volume_name}}`

- EN (no matching Chinese example): Create a `tmpfs` volume a size of 100 MiB and an uid of 1000:

`docker volume create --opt {{type}}={{tmpfs}} --opt {{device}}={{tmpfs}} --opt {{o}}={{size=100m,uid=1000}} {{volume_name}}`

- EN (no matching Chinese example): List all volumes:

`docker volume ls`

- EN (no matching Chinese example): Remove a volume:

`docker volume rm {{volume_name}}`

- EN (no matching Chinese example): Display information about a volume:

`docker volume inspect {{volume_name}}`

- EN (no matching Chinese example): Remove all unused local volumes:

`docker volume prune`

- EN (no matching Chinese example): Display help for a subcommand:

`docker volume {{subcommand}} --help`
