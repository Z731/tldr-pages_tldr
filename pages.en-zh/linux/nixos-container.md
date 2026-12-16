# nixos-container

## English introduction

> Starts NixOS containers using Linux containers.
> More information: <https://nixos.org/manual/nixos/stable/#ch-containers>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List running containers:

`sudo nixos-container list`

- EN (no matching Chinese example): Create a NixOS container with a specific configuration file:

`sudo nixos-container create {{container_name}} --config-file {{nix_config_file_path}}`

- EN (no matching Chinese example): Start, stop, terminate, or destroy a specific container:

`sudo nixos-container {{start|stop|terminate|destroy|status}} {{container_name}}`

- EN (no matching Chinese example): Run a command in a running container:

`sudo nixos-container run {{container_name}} -- {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Update a container configuration:

`sudo $EDITOR /var/lib/container/{{container_name}}/etc/nixos/configuration.nix && sudo nixos-container update {{container_name}}`

- EN (no matching Chinese example): Enter an interactive shell session on an already-running container:

`sudo nixos-container root-login {{container_name}}`
