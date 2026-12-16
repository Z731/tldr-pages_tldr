# shuf

## English introduction

> Generate random permutations.
> More information: <https://www.gnu.org/software/coreutils/shuf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Randomize the order of lines in a file and output the result:

`shuf {{path/to/file}}`

- EN (no matching Chinese example): Only output the first 5 entries of the result:

`shuf --head-count={{5}} {{path/to/file}}`

- EN (no matching Chinese example): Write the output to another file:

`shuf {{path/to/input}} --output={{path/to/output}}`

- EN (no matching Chinese example): Generate 3 random numbers in the range 1-10 (inclusive):

`shuf --head-count={{3}} --input-range={{1-10}} --repeat`
