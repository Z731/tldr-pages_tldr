# stat

## English introduction

> Display file and filesystem information.
> More information: <https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display properties about a specific file such as size, permissions, creation and access dates among others:

`stat {{path/to/file}}`

- EN (no matching Chinese example): Display properties about a specific file such as size, permissions, creation and access dates among others without labels:

`stat --terse {{path/to/file}}`

- EN (no matching Chinese example): Display information about the filesystem where a specific file is located:

`stat --file-system {{path/to/file}}`

- EN (no matching Chinese example): Show only octal file permissions:

`stat --format="%a %n" {{path/to/file}}`

- EN (no matching Chinese example): Show the owner and group of a specific file:

`stat --format="%U %G" {{path/to/file}}`

- EN (no matching Chinese example): Show the size of a specific file in bytes:

`stat --format="%s %n" {{path/to/file}}`
