# realpath

## English introduction

> Display the resolved absolute path for a file or directory.
> More information: <https://www.gnu.org/software/coreutils/realpath>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the absolute path for a file or directory:

`realpath {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Require all path components to exist:

`realpath --canonicalize-existing {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Resolve ".." components before symlinks:

`realpath --logical {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Disable symlink expansion:

`realpath --no-symlinks {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Suppress error messages:

`realpath --quiet {{path/to/file_or_directory}}`
