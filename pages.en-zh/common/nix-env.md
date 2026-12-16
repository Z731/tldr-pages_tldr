# nix-env

## English introduction

> Manipulate or query Nix user environments.
> More information: <https://nixos.org/manual/nix/stable/#sec-nix-env>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all installed packages:

`nix-env -q`

- EN (no matching Chinese example): Query installed packages:

`nix-env -q {{search_term}}`

- EN (no matching Chinese example): Query available packages:

`nix-env -qa {{search_term}}`

- EN (no matching Chinese example): Install package:

`nix-env -iA nixpkgs.{{pkg_name}}`

- EN (no matching Chinese example): Install a package from a URL:

`nix-env -i {{pkg_name}} --file {{example.com}}`

- EN (no matching Chinese example): Uninstall package:

`nix-env -e {{pkg_name}}`

- EN (no matching Chinese example): Upgrade one package:

`nix-env -u {{pkg_name}}`

- EN (no matching Chinese example): Upgrade all packages:

`nix-env -u`
