# docker login

## English introduction

> Log into a docker registry.
> More information: <https://docs.docker.com/engine/reference/commandline/login/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively log into a registry:

`docker login`

- EN (no matching Chinese example): Log into a registry with a specific username (user will be prompted for a password):

`docker login --username {{username}}`

- EN (no matching Chinese example): Log into a registry with username and password:

`docker login --username {{username}} --password {{password}} {{server}}`

- EN (no matching Chinese example): Log into a registry with password from `stdin`:

`echo "{{password}}" | docker login --username {{username}} --password-stdin`
