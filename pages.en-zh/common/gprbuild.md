# gprbuild

## English introduction

> A high-level build tool for projects written in Ada and other languages (C/C++/Fortran).
> More information: <https://docs.adacore.com/gprbuild-docs/html/gprbuild_ug.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build a project (assuming only one `*.gpr` file exists in the current directory):

`gprbuild`

- EN (no matching Chinese example): Build a specific [P]roject file:

`gprbuild -P{{project_name}}`

- EN (no matching Chinese example): Clean up the build workspace:

`gprclean`

- EN (no matching Chinese example): Install compiled binaries:

`gprinstall --prefix {{path/to/installation/dir}}`
