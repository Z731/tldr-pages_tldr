# schroot

## English introduction

> Run command or start an interactive shell with a different root directory. More customizable than `chroot`.
> More information: <https://wiki.debian.org/Schroot>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command in a specific chroot:

`schroot --chroot {{chroot}} {{command}}`

- EN (no matching Chinese example): Run a command with options in a specific chroot:

`schroot --chroot {{chroot}} {{command}} -- {{command_options}}`

- EN (no matching Chinese example): Run a command in all available chroots:

`schroot --all {{command}}`

- EN (no matching Chinese example): Start an interactive shell within a specific chroot as a specific user:

`schroot --chroot {{chroot}} --user {{user}}`

- EN (no matching Chinese example): List available chroots:

`schroot --list`
