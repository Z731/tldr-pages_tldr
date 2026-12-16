# lxc network

## English introduction

> Manage networks for LXD containers.
> More information: <https://linuxcontainers.org/lxd/docs/master/networks>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available networks:

`lxc network list`

- EN (no matching Chinese example): Show the configuration of a specific network:

`lxc network show {{network_name}}`

- EN (no matching Chinese example): Add a running instance to a specific network:

`lxc network attach {{network_name}} {{container_name}}`

- EN (no matching Chinese example): Create a new managed network:

`lxc network create {{network_name}}`

- EN (no matching Chinese example): Set a bridge interface of a specific network:

`lxc network set {{network_name}} bridge.external_interfaces {{eth0}}`

- EN (no matching Chinese example): Disable NAT for a specific network:

`lxc network set {{network_name}} ipv{{4}}.nat false`
