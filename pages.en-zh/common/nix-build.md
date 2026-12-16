# nix-build

## English introduction

> Build a Nix expression.
> More information: <https://nixos.org/releases/nix/latest/manual#sec-nix-build>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build a Nix expression:

`nix-build '<nixpkgs>' --attr {{firefox}}`

- EN (no matching Chinese example): Build a sandboxed Nix expression (on non-NixOS):

`nix-build '<nixpkgs>' --attr {{firefox}} --option sandbox true`
