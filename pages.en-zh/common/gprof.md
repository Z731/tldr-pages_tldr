# gprof

## English introduction

> Performance analysis tool for many programming languages.
> It profiles the function executions of a program.
> More information: <https://ftp.gnu.org/old-gnu/Manuals/gprof-2.9.1/html_mono/gprof.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile binary with gprof information and run it to get `gmon.out`:

`gcc -pg {{program.c}} && {{./a.out}}`

- EN (no matching Chinese example): Run gprof to obtain profile output:

`gprof`

- EN (no matching Chinese example): Suppress profile field's description:

`gprof -b`

- EN (no matching Chinese example): Display routines that have zero usage:

`gprof -bz`
