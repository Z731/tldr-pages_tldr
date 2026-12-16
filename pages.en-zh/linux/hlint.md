# hlint

## English introduction

> Tool for suggesting improvements to Haskell code.
> More information: <https://hackage.haskell.org/package/hlint>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display suggestions for a given file:

`hlint {{path/to/file}} options`

- EN (no matching Chinese example): Check all Haskell files and generate a report:

`hlint {{path/to/directory}} --report`

- EN (no matching Chinese example): Automatically apply most suggestions:

`hlint {{path/to/file}} --refactor`

- EN (no matching Chinese example): Display additional options:

`hlint {{path/to/file}} --refactor-options`

- EN (no matching Chinese example): Generate a settings file ignoring all outstanding hints:

`hlint {{path/to/file}} --default > {{.hlint.yaml}}`
