# deb-get

## English introduction

> `apt-get` functionality for `.deb` packages published in third party repositories or via direct download.
> Works with Linux distributions which use `apt-get`.
> More information: <https://github.com/wimpysworld/deb-get>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the list of available packages and versions:

`sudo deb-get update`

- EN (no matching Chinese example): Search for a given package:

`sudo deb-get search {{package}}`

- EN (no matching Chinese example): Show information about a package:

`sudo deb-get show {{package}}`

- EN (no matching Chinese example): Install a package, or update it to the latest available version:

`sudo deb-get install {{package}}`

- EN (no matching Chinese example): Remove a package (using `purge` instead also removes its configuration files):

`sudo deb-get remove {{package}}`

- EN (no matching Chinese example): Upgrade all installed packages to their newest available versions:

`sudo deb-get upgrade`

- EN (no matching Chinese example): List all available packages:

`deb-get list`
