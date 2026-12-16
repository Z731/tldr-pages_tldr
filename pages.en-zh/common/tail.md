# tail

## English introduction

> Display the last part of a file.
> See also: `head`.
> More information: <https://www.gnu.org/software/coreutils/tail>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show last 'count' lines in file:

`tail --lines {{count}} {{path/to/file}}`

- EN (no matching Chinese example): Print a file from a specific line number:

`tail --lines +{{count}} {{path/to/file}}`

- EN (no matching Chinese example): Print a specific count of bytes from the end of a given file:

`tail --bytes {{count}} {{path/to/file}}`

- EN (no matching Chinese example): Print the last lines of a given file and keep reading file until `Ctrl + C`:

`tail --follow {{path/to/file}}`

- EN (no matching Chinese example): Keep reading file until `Ctrl + C`, even if the file is inaccessible:

`tail --retry --follow {{path/to/file}}`

- EN (no matching Chinese example): Show last 'num' lines in 'file' and refresh every 'n' seconds:

`tail --lines {{count}} --sleep-interval {{seconds}} --follow {{path/to/file}}`
