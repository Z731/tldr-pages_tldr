# ptargrep

## English introduction

> Find regular expression patterns in one or more tar archive files.
> More information: <https://manned.org/ptargrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for a pattern within a tar file:

`ptargrep "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for a pattern within multiple files:

`ptargrep "{{search_pattern}}" {{path/to/file1}} {{path/to/file2}} {{path/to/file3}}`

- EN (no matching Chinese example): Extract to the current directory using the basename of the file from the archive:

`ptargrep --basename "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for a case-insensitive pattern matching within a tar file:

`ptargrep --ignore-case "{{search_pattern}}" {{path/to/file}}`
