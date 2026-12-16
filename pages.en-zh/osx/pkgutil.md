# pkgutil

## English introduction

> Query and manipulate Mac OS X Installer packages and receipts.
> More information: <https://ss64.com/osx/pkgutil.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List package IDs for all installed packages:

`pkgutil --pkgs`

- EN (no matching Chinese example): Verify cryptographic signatures of a package file:

`pkgutil --check-signature {{path/to/filename.pkg}}`

- EN (no matching Chinese example): List all the files for an installed package given its ID:

`pkgutil --files {{com.microsoft.Word}}`

- EN (no matching Chinese example): Extract the contents of a package file into a directory:

`pkgutil --expand-full {{path/to/filename.pkg}} {{path/to/directory}}`
