# dget

## English introduction

> Download Debian packages.
> More information: <https://manpages.debian.org/dget>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a binary package:

`dget {{package_name}}`

- EN (no matching Chinese example): Download and extract a package source from its `.dsc` file:

`dget {{https://deb.debian.org/debian/pool/main/h/haskell-tldr/haskell-tldr_0.4.0-2.dsc}}`

- EN (no matching Chinese example): Download a package source tarball from its `.dsc` file but don't extract it:

`dget -d {{https://deb.debian.org/debian/pool/main/h/haskell-tldr/haskell-tldr_0.4.0-2.dsc}}`
