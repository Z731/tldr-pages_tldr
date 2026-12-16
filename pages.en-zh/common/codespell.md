# codespell

## English introduction

> Spellchecker for source code.
> More information: <https://github.com/codespell-project/codespell>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check for typos in all text files in the current directory, recursively:

`codespell`

- EN (no matching Chinese example): Correct all typos found in-place:

`codespell --write-changes`

- EN (no matching Chinese example): Skip files with names that match the specified pattern (accepts a comma-separated list of patterns using wildcards):

`codespell --skip "{{pattern}}"`

- EN (no matching Chinese example): Use a custom dictionary file when checking (`--dictionary` can be used multiple times):

`codespell --dictionary {{path/to/file.txt}}`

- EN (no matching Chinese example): Do not check words that are listed in the specified file:

`codespell --ignore-words {{path/to/file.txt}}`

- EN (no matching Chinese example): Do not check the specified words:

`codespell --ignore-words-list {{words,to,ignore}}`

- EN (no matching Chinese example): Print 3 lines of context around, before or after each match:

`codespell --{{context|before-context|after-context}} {{3}}`

- EN (no matching Chinese example): Check file names for typos, in addition to file contents:

`codespell --check-filenames`
