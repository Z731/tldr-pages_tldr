# synopkg

## English introduction

> Package management utility for Synology DiskStation Manager.
> More information: <https://www.synology.com/dsm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the names of installed packages:

`synopkg list --name`

- EN (no matching Chinese example): List packages which depend on a specific package:

`synopkg list --depend-on {{package}}`

- EN (no matching Chinese example): Start/Stop a package:

`sudo synopkg {{start|stop}} {{package}}`

- EN (no matching Chinese example): Print the status of a package:

`synopkg status {{package}}`

- EN (no matching Chinese example): Uninstall a package:

`sudo synopkg uninstall {{package}}`

- EN (no matching Chinese example): Check if updates are available for a package:

`synopkg checkupdate {{package}}`

- EN (no matching Chinese example): Upgrade all packages to the latest version:

`sudo synopkg upgradeall`

- EN (no matching Chinese example): Install a package from a synopkg file:

`sudo synopkg install {{path/to/package.spk}}`
