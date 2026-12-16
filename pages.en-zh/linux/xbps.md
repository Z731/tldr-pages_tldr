# xbps

## English introduction

> The X Binary Package System (or xbps) is the binary package system used by Void Linux.
> More information: <https://github.com/void-linux/xbps>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install packages and synchronize them with the remote repository:

`xbps-install --sync {{package_name1}} {{package_name2}}`

- EN (no matching Chinese example): Search for a package in the remote repository:

`xbps-query --repository -s {{package_name}}`

- EN (no matching Chinese example): Remove a package, leaving all of its dependencies installed:

`xbps-remove {{package_name}}`

- EN (no matching Chinese example): Remove a package and all of its dependencies recursively that are not required by other packages:

`xbps-remove --recursive {{package_name}}`

- EN (no matching Chinese example): Synchronize your repository databases and update your system and dependencies:

`xbps-install --sync --update`

- EN (no matching Chinese example): Remove packages that were installed as dependencies and aren't currently needed:

`xbps-remove --remove-orphans`

- EN (no matching Chinese example): Remove obsolete packages from the cache:

`xbps-remove --clean-cache`
