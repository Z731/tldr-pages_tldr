# getopt

## English introduction

> Parse command line arguments.
> More information: <https://www.gnu.org/software/libc/manual/html_node/Getopt.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Parse optional `verbose`/`version` flags with shorthands:

`getopt --options vV --longoptions verbose,version -- --version --verbose`

- EN (no matching Chinese example): Add a `--file` option with a required argument with shorthand `-f`:

`getopt --options f: --longoptions file: -- --file=somefile`

- EN (no matching Chinese example): Add a `--verbose` option with an optional argument with shorthand `-v`, and pass a non-option parameter `arg`:

`getopt --options v:: --longoptions verbose:: -- --verbose arg`

- EN (no matching Chinese example): Accept a `-r` and `--verbose` flag, a `--accept` option with an optional argument and add a `--target` with a required argument option with shorthands:

`getopt --options rv::s::t: --longoptions verbose,source::,target: -- -v --target target`
