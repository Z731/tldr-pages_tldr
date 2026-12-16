# bc

## English introduction

> An arbitrary precision calculator language.
> See also: `dc`.
> More information: <https://manned.org/man/freebsd-13.0/bc.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive session:

`bc`

- EN (no matching Chinese example): Start an interactive session with the standard math library enabled:

`bc --mathlib`

- EN (no matching Chinese example): Calculate an expression:

`bc --expression='{{5 / 3}}'`

- EN (no matching Chinese example): Execute a script:

`bc {{path/to/script.bc}}`

- EN (no matching Chinese example): Calculate an expression with the specified scale:

`bc --expression='scale = {{10}}; {{5 / 3}}'`

- EN (no matching Chinese example): Calculate a sine/cosine/arctangent/natural logarithm/exponential function using `mathlib`:

`bc --mathlib --expression='{{s|c|a|l|e}}({{1}})'`
