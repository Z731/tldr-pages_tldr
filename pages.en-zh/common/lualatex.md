# lualatex

## English introduction

> An extended version of TeX using Lua to compile.
> More information: <https://manned.org/lualatex.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start `texlua` to act as a Lua interpreter:

`lualatex`

- EN (no matching Chinese example): Compile a Tex file to PDF:

`lualatex {{path/to/file.tex}}`

- EN (no matching Chinese example): Compile a Tex file without error interruption:

`lualatex -interaction nonstopmode {{path/to/file.tex}}`

- EN (no matching Chinese example): Compile a Tex file with a specific output file name:

`lualatex -jobname={{filename}} {{path/to/file.tex}}`
