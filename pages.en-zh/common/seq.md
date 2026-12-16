# seq

## English introduction

> Output a sequence of numbers to `stdout`.
> More information: <https://www.gnu.org/software/coreutils/seq>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Sequence from 1 to 10:

`seq 10`

- EN (no matching Chinese example): Every 3rd number from 5 to 20:

`seq 5 3 20`

- EN (no matching Chinese example): Separate the output with a space instead of a newline:

`seq -s " " 5 3 20`

- EN (no matching Chinese example): Format output width to a minimum of 4 digits padding with zeros as necessary:

`seq -f "%04g" 5 3 20`
