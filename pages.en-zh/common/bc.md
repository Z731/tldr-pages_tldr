# bc

## English introduction

> An arbitrary precision calculator language.
> See also: `dc`.
> More information: <https://manned.org/man/bc.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive session:

`bc`

- EN (no matching Chinese example): Start an interactive session with the standard math library enabled:

`bc --mathlib`

- EN (no matching Chinese example): Calculate an expression:

`echo '{{5 / 3}}' | bc`

- EN (no matching Chinese example): Execute a script:

`bc {{path/to/script.bc}}`

- EN (no matching Chinese example): Calculate an expression with the specified scale:

`echo 'scale = {{10}}; {{5 / 3}}' | bc`

- EN (no matching Chinese example): Calculate a sine/cosine/arctangent/natural logarithm/exponential function using `mathlib`:

`echo '{{s|c|a|l|e}}({{1}})' | bc --mathlib`
