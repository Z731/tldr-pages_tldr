# dpkg-query

## English introduction

> A tool that shows information about installed packages.
> More information: <https://manpages.debian.org/latest/dpkg/dpkg-query.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all installed packages:

`dpkg-query --list`

- EN (no matching Chinese example): List installed packages matching a pattern:

`dpkg-query --list '{{libc6*}}'`

- EN (no matching Chinese example): List all files installed by a package:

`dpkg-query --listfiles {{libc6}}`

- EN (no matching Chinese example): Show information about a package:

`dpkg-query --status {{libc6}}`

- EN (no matching Chinese example): Search for packages that own files matching a pattern:

`dpkg-query --search {{/etc/ld.so.conf.d}}`
