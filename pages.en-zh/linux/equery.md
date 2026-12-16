# equery

## English introduction

> View information about Portage packages.
> More information: <https://wiki.gentoo.org/wiki/Equery>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all installed packages:

`equery list '*'`

- EN (no matching Chinese example): Search for installed packages in the Portage tree and in overlays:

`equery list -po {{package_name}}`

- EN (no matching Chinese example): List all packages that depend on a given package:

`equery depends {{package_name}}`

- EN (no matching Chinese example): List all packages that a given package depends on:

`equery depgraph {{package_name}}`

- EN (no matching Chinese example): List all files installed by a package:

`equery files --tree {{package_name}}`
