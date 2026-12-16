# podman machine

## English introduction

> Create and manage virtual machines running Podman.
> Included with Podman version 4 or greater.
> More information: <https://docs.podman.io/en/latest/markdown/podman-machine.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List existing machines:

`podman machine ls`

- EN (no matching Chinese example): Create a new default machine:

`podman machine init`

- EN (no matching Chinese example): Create a new machine with a specific name:

`podman machine init {{name}}`

- EN (no matching Chinese example): Create a new machine with different resources:

`podman machine init --cpus={{4}} --memory={{4096}} --disk-size={{50}}`

- EN (no matching Chinese example): Start or stop a machine:

`podman machine {{start|stop}} {{name}}`

- EN (no matching Chinese example): Connect to a running machine via SSH:

`podman machine ssh {{name}}`

- EN (no matching Chinese example): Inspect information about a machine:

`podman machine inspect {{name}}`
