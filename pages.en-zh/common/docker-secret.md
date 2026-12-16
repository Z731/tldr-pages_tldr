# docker secret

## English introduction

> Manage Docker swarm secrets.
> More information: <https://docs.docker.com/engine/reference/commandline/secret/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new secret from `stdin`:

`{{command}} | docker secret create {{secret_name}} -`

- EN (no matching Chinese example): Create a new secret from a file:

`docker secret create {{secret_name}} {{path/to/file}}`

- EN (no matching Chinese example): List all secrets:

`docker secret ls`

- EN (no matching Chinese example): Display detailed information on one or multiple secrets in a human friendly format:

`docker secret inspect --pretty {{secret_name1 secret_name2 ...}}`

- EN (no matching Chinese example): Remove one or more secrets:

`docker secret rm {{secret_name1 secret_name2 ...}}`
