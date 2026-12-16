# uniq

## English introduction

> Output the unique lines from the given input or file.
> Since it does not detect repeated lines unless they are adjacent, we need to sort them first.
> More information: <https://www.gnu.org/software/coreutils/uniq>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display each line once:

`sort {{path/to/file}} | uniq`

- EN (no matching Chinese example): Display only unique lines:

`sort {{path/to/file}} | uniq -u`

- EN (no matching Chinese example): Display only duplicate lines:

`sort {{path/to/file}} | uniq -d`

- EN (no matching Chinese example): Display number of occurrences of each line along with that line:

`sort {{path/to/file}} | uniq -c`

- EN (no matching Chinese example): Display number of occurrences of each line, sorted by the most frequent:

`sort {{path/to/file}} | uniq -c | sort -nr`
