# dnf

## English introduction

> Package management utility for RHEL, Fedora, and CentOS (replaces yum).
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://dnf.readthedocs.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Upgrade installed packages to the newest available versions:

`sudo dnf upgrade`

- EN (no matching Chinese example): Search packages via keywords:

`dnf search {{keywords}}`

- EN (no matching Chinese example): Display details about a package:

`dnf info {{package}}`

- EN (no matching Chinese example): Install a new package (use `-y` to confirm all prompts automatically):

`sudo dnf install {{package}}`

- EN (no matching Chinese example): Remove a package:

`sudo dnf remove {{package}}`

- EN (no matching Chinese example): List installed packages:

`dnf list --installed`

- EN (no matching Chinese example): Find which packages provide a given file:

`dnf provides {{file}}`

- EN (no matching Chinese example): View all past operations:

`dnf history`
