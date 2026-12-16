# pacman-mirrors

## English introduction

> Generate a pacman mirrorlist for Manjaro Linux.
> Every run of pacman-mirrors requires you to synchronize your database and update your system using `sudo pacman -Syyu`.
> More information: <https://wiki.manjaro.org/index.php?title=Pacman-mirrors>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a mirrorlist using the default settings:

`sudo pacman-mirrors --fasttrack`

- EN (no matching Chinese example): Get the status of the current mirrors:

`pacman-mirrors --status`

- EN (no matching Chinese example): Display the current branch:

`pacman-mirrors --get-branch`

- EN (no matching Chinese example): Switch to a different branch:

`sudo pacman-mirrors --api --set-branch {{stable|unstable|testing}}`

- EN (no matching Chinese example): Generate a mirrorlist, only using mirrors in your country:

`sudo pacman-mirrors --geoip`
