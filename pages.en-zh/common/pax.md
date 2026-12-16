# pax

## English introduction

> Archiving and copying utility.
> More information: <https://manned.org/pax.1p>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the contents of an archive:

`pax -f {{archive.tar}}`

- EN (no matching Chinese example): List the contents of a gzipped archive:

`pax -zf {{archive.tar.gz}}`

- EN (no matching Chinese example): Create an archive from files:

`pax -wf {{target.tar}} {{path/to/file1}} {{path/to/file2}} {{path/to/file3}}`

- EN (no matching Chinese example): Create an archive from files, using output redirection:

`pax -w {{path/to/file1}} {{path/to/file2}} {{path/to/file3}} > {{target.tar}}`

- EN (no matching Chinese example): Extract an archive into the current directory:

`pax -rf {{source.tar}}`

- EN (no matching Chinese example): Copy to a directory, while keeping the original metadata; `target/` must exist:

`pax -rw {{path/to/file1}} {{path/to/directory1}} {{path/to/directory2}} {{target/}}`
