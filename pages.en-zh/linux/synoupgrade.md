# synoupgrade

## English introduction

> Upgrade a Synology DiskStation Manager (DSM) from the command-line.
> More information: <https://www.synology.com/dsm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check if upgrades are available:

`sudo synoupgrade --check`

- EN (no matching Chinese example): Check for patches without upgrading the DSM version:

`sudo synoupgrade --check-smallupdate`

- EN (no matching Chinese example): Download the latest upgrade available (use `--download-smallupdate` for patches):

`sudo synoupgrade --download`

- EN (no matching Chinese example): Start the upgrade process:

`sudo synoupgrade --start`

- EN (no matching Chinese example): Upgrade to the latest version automatically:

`sudo synoupgrade --auto`

- EN (no matching Chinese example): Apply patches without upgrading the DSM version automatically:

`sudo synoupgrade --auto-smallupdate`

- EN (no matching Chinese example): Upgrade the DSM using a patch file (should be an absolute path):

`sudo synoupgrade --patch {{/path/to/file.pat}}`

- EN (no matching Chinese example): Display help:

`synoupgrade`
