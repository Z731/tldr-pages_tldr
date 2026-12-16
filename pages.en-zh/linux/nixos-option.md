# nixos-option

## English introduction

> Inspect a NixOS configuration.
> More information: <https://nixos.org/manual/nixos/stable/index.html#sec-modularity>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all subkeys of a given option key:

`nixos-option {{option_key}}`

- EN (no matching Chinese example): List current boot kernel modules:

`nixos-option boot.kernelModules`

- EN (no matching Chinese example): List authorized keys for a specific user:

`nixos-option users.users.{{username}}.openssh.authorizedKeys.{{keyFiles|keys}}`

- EN (no matching Chinese example): List all remote builders:

`nixos-option nix.buildMachines`

- EN (no matching Chinese example): List all subkeys of a given key on another NixOS configuration:

`NIXOS_CONFIG={{path_to_configuration.nix}} nixos-option {{option_key}}`

- EN (no matching Chinese example): Show recursively all values of a user:

`nixos-option -r users.users.{{user}}`
