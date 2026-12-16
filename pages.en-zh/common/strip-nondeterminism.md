# strip-nondeterminism

## English introduction

> A tool to remove non-deterministic information (e.g. timestamps) from files.
> More information: <https://salsa.debian.org/reproducible-builds/strip-nondeterminism>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Strip nondeterministic information from a file:

`strip-nondeterminism {{path/to/file}}`

- EN (no matching Chinese example): Strip nondeterministic information from a file manually specifying the filetype:

`strip-nondeterminism --type {{filetype}} {{path/to/file}}`

- EN (no matching Chinese example): Strip nondeterministic information from a file; instead of removing timestamps set them to the specified UNIX timestamp:

`strip-nondeterminism --timestamp {{unix_timestamp}} {{path/to/file}}`
