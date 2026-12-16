# cppclean

## English introduction

> Find unused code in C++ projects.
> More information: <https://github.com/myint/cppclean>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run in a project's directory:

`cppclean {{path/to/project}}`

- EN (no matching Chinese example): Run on a project where the headers are in the `inc1/` and `inc2/` directories:

`cppclean {{path/to/project}} --include-path={{inc1}} --include-path={{inc2}}`

- EN (no matching Chinese example): Run on a specific file `main.cpp`:

`cppclean {{main.cpp}}`

- EN (no matching Chinese example): Run on the current directory, excluding the "build" directory:

`cppclean {{.}} --exclude={{build}}`
