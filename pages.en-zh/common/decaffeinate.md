# decaffeinate

## English introduction

> Move your CoffeeScript source to modern JavaScript.
> More information: <https://decaffeinate-project.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert a CoffeeScript file to JavaScript:

`decaffeinate {{path/to/file.coffee}}`

- EN (no matching Chinese example): Convert a CoffeeScript v2 file to JavaScript:

`decaffeinate --use-cs2 {{path/to/file.coffee}}`

- EN (no matching Chinese example): Convert require and `module.exports` to import and export:

`decaffeinate --use-js-modules {{path/to/file.coffee}}`

- EN (no matching Chinese example): Convert a CoffeeScript, allowing named exports:

`decaffeinate --loose-js-modules {{path/to/file.coffee}}`
