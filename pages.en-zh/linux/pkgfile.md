# pkgfile

## English introduction

> Tool for searching files from packages in the official repositories on arch-based systems.
> See also `pacman files`, describing the usage of `pacman --files`.
> More information: <https://man.archlinux.org/man/extra/pkgfile/pkgfile.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Synchronize the pkgfile database:

`sudo pkgfile --update`

- EN (no matching Chinese example): Search for a package that owns a specific file:

`pkgfile {{filename}}`

- EN (no matching Chinese example): List all files provided by a package:

`pkgfile --list {{package_name}}`

- EN (no matching Chinese example): List only files provided by a package located within the `bin` or `sbin` directory:

`pkgfile --list --binaries {{package_name}}`

- EN (no matching Chinese example): Search for a package that owns a specific file using case-insensitive matching:

`pkgfile --ignorecase {{filename}}`

- EN (no matching Chinese example): Search for a package that owns a specific file in the `bin` or `sbin` directory:

`pkgfile --binaries {{filename}}`

- EN (no matching Chinese example): Search for a package that owns a specific file, displaying the package version:

`pkgfile --verbose {{filename}}`

- EN (no matching Chinese example): Search for a package that owns a specific file in a specific repository:

`pkgfile --repo {{repository_name}} {{filename}}`
