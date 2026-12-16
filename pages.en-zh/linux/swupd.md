# swupd

## English introduction

> Package management utility for Clear Linux.
> More information: <https://docs.01.org/clearlinux/latest/guides/clear/swupd.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update to the latest version:

`sudo swupd update`

- EN (no matching Chinese example): Show current version, and check whether a newer one exists:

`swupd check-update`

- EN (no matching Chinese example): List installed bundles:

`swupd bundle-list`

- EN (no matching Chinese example): Locate the bundle where a wanted package exists:

`swupd search -b {{package}}`

- EN (no matching Chinese example): Install a new bundle:

`sudo swupd bundle-add {{bundle}}`

- EN (no matching Chinese example): Remove a bundle:

`sudo swupd bundle-remove {{bundle}}`

- EN (no matching Chinese example): Correct broken or missing files:

`sudo swupd verify`
