# pacdiff

## English introduction

> Maintenance utility for `.pacorig`, `.pacnew` and `.pacsave` files created by `pacman`.
> More information: <https://man.archlinux.org/man/pacdiff>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Review files that need maintenance in interactive mode:

`pacdiff`

- EN (no matching Chinese example): Use sudo and sudoedit to remove and merge files:

`pacdiff --sudo`

- EN (no matching Chinese example): Review files needing maintenance, creating `.bak`ups of the original if you `(O)verwrite`:

`pacdiff --sudo --backup`

- EN (no matching Chinese example): Use a specific editor to view and merge configuration files (default is `vim -d`):

`DIFFPROG={{editor}} pacdiff`

- EN (no matching Chinese example): Scan for configuration files with `locate` instead of using pacman database:

`pacdiff --locate`

- EN (no matching Chinese example): Display help:

`pacdiff --help`
