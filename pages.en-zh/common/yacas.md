# yacas

## English introduction

> Yet Another Computer Algebra System.
> More information: <https://www.yacas.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive `yacas` session:

`yacas`

- EN (no matching Chinese example): While in a `yacas` session, execute a statement:

`{{Integrate(x)Cos(x)}};`

- EN (no matching Chinese example): While in a `yacas` session, display an example:

`{{Example()}};`

- EN (no matching Chinese example): Quit from a `yacas` session:

`{{quit}}`

- EN (no matching Chinese example): Execute one or more `yacas` scripts (without terminal or prompts), then exit:

`yacas -p -c {{path/to/script1}} {{path/to/script2}}`

- EN (no matching Chinese example): Execute and print the result of one statement, then exit:

`echo "{{Echo( Deriv(x)Cos(1/x) );}}" | yacas -p -c /dev/stdin`
