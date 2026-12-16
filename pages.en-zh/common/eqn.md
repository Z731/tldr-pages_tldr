# eqn

## English introduction

> Equation preprocessor for the groff (GNU Troff) document formatting system.
> See also `troff` and `groff`.
> More information: <https://manned.org/eqn>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Process input with equations, saving the output for future typesetting with groff to PostScript:

`eqn {{path/to/input.eqn}} > {{path/to/output.roff}}`

- EN (no matching Chinese example): Typeset an input file with equations to PDF using the [me] macro package:

`eqn -T {{pdf}} {{path/to/input.eqn}} | groff -{{me}} -T {{pdf}} > {{path/to/output.pdf}}`
