# rg

## English introduction

> Ripgrep is a recursive line-oriented CLI search tool.
> Aims to be a faster alternative to `grep`.
> More information: <https://github.com/BurntSushi/ripgrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Recursively search the current directory for a regular expression:

`rg {{regular_expression}}`

- EN (no matching Chinese example): Search for regular expressions recursively in the current directory, including hidden files and files listed in `.gitignore`:

`rg --no-ignore --hidden {{regular_expression}}`

- EN (no matching Chinese example): Search for a regular expression only in a certain filetype (e.g. HTML, CSS, etc.):

`rg --type {{filetype}} {{regular_expression}}`

- EN (no matching Chinese example): Search for a regular expression only in a subset of directories:

`rg {{regular_expression}} {{set_of_subdirs}}`

- EN (no matching Chinese example): Search for a regular expression in files matching a glob (e.g. `README.*`):

`rg {{regular_expression}} --glob {{glob}}`

- EN (no matching Chinese example): Only list matched files (useful when piping to other commands):

`rg --files-with-matches {{regular_expression}}`

- EN (no matching Chinese example): Show lines that do not match the given regular expression:

`rg --invert-match {{regular_expression}}`

- EN (no matching Chinese example): Search a literal string pattern:

`rg --fixed-strings -- {{string}}`
