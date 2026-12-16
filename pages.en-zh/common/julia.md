# julia

## English introduction

> A high-level, high-performance dynamic programming language for technical computing.
> More information: <https://docs.julialang.org/en/v1/manual/getting-started/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a REPL (interactive shell):

`julia`

- EN (no matching Chinese example): Execute a Julia program and exit:

`julia {{program.jl}}`

- EN (no matching Chinese example): Execute a Julia program that takes arguments:

`julia {{program.jl}} {{arguments}}`

- EN (no matching Chinese example): Evaluate a string containing Julia code:

`julia -e '{{julia_code}}'`

- EN (no matching Chinese example): Evaluate a string of Julia code, passing arguments to it:

`julia -e '{{for x in ARGS; println(x); end}}' {{arguments}}`

- EN (no matching Chinese example): Evaluate an expression and print the result:

`julia -E '{{(1 - cos(pi/4))/2}}'`

- EN (no matching Chinese example): Start Julia in parallel mode, using N worker processes:

`julia -p {{N}}`
