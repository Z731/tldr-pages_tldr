# dpkg-deb

## English introduction

> Pack, unpack and provide information about Debian archives.
> More information: <https://manpages.debian.org/latest/dpkg/dpkg-deb.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information about a package:

`dpkg-deb --info {{path/to/file.deb}}`

- EN (no matching Chinese example): Display the package's name and version on one line:

`dpkg-deb --show {{path/to/file.deb}}`

- EN (no matching Chinese example): List the package's contents:

`dpkg-deb --contents {{path/to/file.deb}}`

- EN (no matching Chinese example): Extract package's contents into a directory:

`dpkg-deb --extract {{path/to/file.deb}} {{path/to/directory}}`

- EN (no matching Chinese example): Create a package from a specified directory:

`dpkg-deb --build {{path/to/directory}}`
