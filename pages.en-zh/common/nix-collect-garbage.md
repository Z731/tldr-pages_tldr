# nix-collect-garbage

## English introduction

> Delete unused and unreachable nix store paths.
> Generations can be listed using `nix-env --list-generations`.
> More information: <https://nixos.org/releases/nix/latest/manual/#sec-nix-collect-garbage>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Delete all store paths unused by current generations of each profile:

`sudo nix-collect-garbage --delete-old`

- EN (no matching Chinese example): Simulate the deletion of old store paths:

`sudo nix-collect-garbage --delete-old --dry-run`

- EN (no matching Chinese example): Delete all store paths older than 30 days:

`sudo nix-collect-garbage --delete-older-than 30d`
