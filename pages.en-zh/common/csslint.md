# csslint

## English introduction

> A linter for CSS code.
> More information: <https://github.com/CSSLint/csslint/wiki/Command-line-interface>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Lint a single CSS file:

`csslint {{file.css}}`

- EN (no matching Chinese example): Lint multiple CSS files:

`csslint {{file1.css}} {{file2.css}} {{file3.css}}`

- EN (no matching Chinese example): List all possible style rules:

`csslint --list-rules`

- EN (no matching Chinese example): Specify certain rules as errors (which result in a non-zero exit code):

`csslint --errors={{errors,universal-selector,imports}} {{file.css}}`

- EN (no matching Chinese example): Specify certain rules as warnings:

`csslint --warnings={{box-sizing,selector-max,floats}} {{file.css}}`

- EN (no matching Chinese example): Specify certain rules to ignore:

`csslint --ignore={{ids,rules-count,shorthand}} {{file.css}}`
