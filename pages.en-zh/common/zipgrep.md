# zipgrep

## English introduction

> Find patterns in files in a ZIP archive using extended regular expression (supports `?`, `+`, `{}`, `()` and `|`).
> More information: <https://manned.org/zipgrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for a pattern within a ZIP archive:

`zipgrep "{{search_pattern}}" {{path/to/file.zip}}`

- EN (no matching Chinese example): Print file name and line number for each match:

`zipgrep -H -n "{{search_pattern}}" {{path/to/file.zip}}`

- EN (no matching Chinese example): Search for lines that do not match a pattern:

`zipgrep -v "{{search_pattern}}" {{path/to/file.zip}}`

- EN (no matching Chinese example): Specify files inside a ZIP archive from search:

`zipgrep "{{search_pattern}}" {{path/to/file.zip}} {{file/to/search1}} {{file/to/search2}}`

- EN (no matching Chinese example): Exclude files inside a ZIP archive from search:

`zipgrep "{{search_pattern}}" {{path/to/file.zip}} -x {{file/to/exclude1}} {{file/to/exclude2}}`
