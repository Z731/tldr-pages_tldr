# grep

## English introduction

> Find patterns in files using regular expressions.
> More information: <https://www.gnu.org/software/grep/manual/grep.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for a pattern within a file:

`grep "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for an exact string (disables regular expressions):

`grep --fixed-strings "{{exact_string}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for a pattern in all files recursively in a directory, showing line numbers of matches, ignoring binary files:

`grep --recursive --line-number --binary-files={{without-match}} "{{search_pattern}}" {{path/to/directory}}`

- EN (no matching Chinese example): Use extended regular expressions (supports `?`, `+`, `{}`, `()` and `|`), in case-insensitive mode:

`grep --extended-regexp --ignore-case "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Print 3 lines of context around, before, or after each match:

`grep --{{context|before-context|after-context}}={{3}} "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Print file name and line number for each match with color output:

`grep --with-filename --line-number --color=always "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search for lines matching a pattern, printing only the matched text:

`grep --only-matching "{{search_pattern}}" {{path/to/file}}`

- EN (no matching Chinese example): Search `stdin` for lines that do not match a pattern:

`cat {{path/to/file}} | grep --invert-match "{{search_pattern}}"`
