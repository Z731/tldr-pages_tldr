# atool

## English introduction

> Manage archives of various formats.
> More information: <https://www.nongnu.org/atool/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List files in a zip archive:

`atool --list {{path/to/archive.zip}}`

- EN (no matching Chinese example): Unpack a tar.gz archive into a new subdirectory (or current directory if it contains only one file):

`atool --extract {{path/to/archive.tar.gz}}`

- EN (no matching Chinese example): Create a new 7zip archive with two files:

`atool --add {{path/to/archive.7z}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Extract all zip and rar archives in the current directory:

`atool --each --extract {{*.zip *.rar}}`
