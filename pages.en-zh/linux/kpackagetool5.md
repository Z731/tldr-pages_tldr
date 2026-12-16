# kpackagetool5

## English introduction

> KPackage Manager: Install, list, remove Plasma packages.
> More information: <https://techbase.kde.org/Development/Tutorials/Plasma5/QML2/GettingStarted#Kpackagetool5>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all known package types that can be installed:

`kpackagetool5 --list-types`

- EN (no matching Chinese example): Install the package from a directory:

`kpackagetool5 --type {{package_type}} --install {{path/to/directory}}`

- EN (no matching Chinese example): Update installed package from a directory:

`kpackagetool5 --type {{package_type}} --upgrade {{path/to/directory}}`

- EN (no matching Chinese example): List installed plasmoids (--global for all users):

`kpackagetool5 --type Plasma/Applet --list --global`

- EN (no matching Chinese example): Remove a plasmoid by name:

`kpackagetool5 --type Plasma/Applet --remove "{{name}}"`
