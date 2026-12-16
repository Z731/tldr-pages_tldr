# exrex

## English introduction

> Generate all/random matching strings for a regular expression.
> It can also simplify regular expressions.
> More information: <https://github.com/asciimoo/exrex>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate all possible strings that match a regular expression:

`exrex '{{regular_expression}}'`

- EN (no matching Chinese example): Generate a random string that matches a regular expression:

`exrex --random '{{regular_expression}}'`

- EN (no matching Chinese example): Generate at most 100 strings that match a regular expression:

`exrex --max-number {{100}} '{{regular_expression}}'`

- EN (no matching Chinese example): Generate all possible strings that match a regular expression, joined by a custom delimiter string:

`exrex --delimiter "{{, }}" '{{regular_expression}}'`

- EN (no matching Chinese example): Print count of all possible strings that match a regular expression:

`exrex --count '{{regular_expression}}'`

- EN (no matching Chinese example): Simplify a regular expression:

`exrex --simplify '{{ab|ac}}'`

- EN (no matching Chinese example): Print eyes:

`exrex '{{[oO0](_)[oO0]}}'`

- EN (no matching Chinese example): Print a boat:

`exrex '{{( {20}(\| *\\|-{22}|\|)|\.={50}| ( ){0,5}\\\.| {12}~{39})}}'`
