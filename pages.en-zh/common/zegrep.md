# zegrep

## English introduction

> Find extended regular expression patterns in compressed files using `egrep`.
> More information: <https://www.unix.com/man-page/freebsd/1/zegrep/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for extended regular expressions (supporting `?`, `+`, `{}`, `()` and `|`) in a compressed file (case-sensitive):

`zegrep "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for extended regular expressions (supporting `?`, `+`, `{}`, `()` and `|`) in a compressed file (case-insensitive):

`zegrep --ignore-case "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for lines that do not match a pattern:

`zegrep --invert-match "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Print file name and line number for each match:

`zegrep --with-filename --line-number "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for lines matching a pattern, printing only the matched text:

`zegrep --only-matching "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Recursively search files in a compressed file for a pattern:

`zegrep --recursive "{{search_pattern}}" {{path/to/file}}`
