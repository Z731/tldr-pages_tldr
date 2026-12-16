# ebuild

## English introduction

> A low level interface to the Gentoo Portage system.
> More information: <https://wiki.gentoo.org/wiki/Ebuild>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create or update the package manifest:

`ebuild {{path/to/file.ebuild}} manifest`

- EN (no matching Chinese example): Clean the temporary build directories for the build file:

`ebuild {{path/to/file.ebuild}} clean`

- EN (no matching Chinese example): Fetch sources if they do not exist:

`ebuild {{path/to/file.ebuild}} fetch`

- EN (no matching Chinese example): Extract the sources to a temporary build directory:

`ebuild {{path/to/file.ebuild}} unpack`

- EN (no matching Chinese example): Compile the extracted sources:

`ebuild {{path/to/file.ebuild}} compile`

- EN (no matching Chinese example): Install the package to a temporary install directory:

`ebuild {{path/to/file.ebuild}} install`

- EN (no matching Chinese example): Install the temporary files to the live filesystem:

`ebuild {{path/to/file.ebuild}} qmerge`

- EN (no matching Chinese example): Fetch, unpack, compile, install and qmerge the specified ebuild file:

`ebuild {{path/to/file.ebuild}} merge`
