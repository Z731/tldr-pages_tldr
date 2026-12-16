# unexpand

## English introduction

> Convert spaces to tabs.
> More information: <https://www.gnu.org/software/coreutils/unexpand>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert blanks in each file to tabs, writing to standard output:

`unexpand {{path/to/file}}`

- EN (no matching Chinese example): Convert blanks to tabs, reading from standard output:

`unexpand`

- EN (no matching Chinese example): Convert all blanks, instead of just initial blanks:

`unexpand -a {{path/to/file}}`

- EN (no matching Chinese example): Convert only leading sequences of blanks (overrides -a):

`unexpand --first-only {{path/to/file}}`

- EN (no matching Chinese example): Have tabs a certain number of characters apart, not 8 (enables -a):

`unexpand -t {{number}} {{path/to/file}}`
