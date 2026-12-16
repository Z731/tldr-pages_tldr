# fakedata

## English introduction

> Generate fake data using a large variety of generators.
> More information: <https://github.com/lucapette/fakedata>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all valid generators:

`fakedata --generators`

- EN (no matching Chinese example): Generate data using one or more generators:

`fakedata {{generator1}} {{generator2}}`

- EN (no matching Chinese example): Generate data with a specific output format:

`fakedata --format {{csv|tab|sql}} {{generator}}`

- EN (no matching Chinese example): Generate a given number of data items (defaults to 10):

`fakedata --limit {{n}} {{generator}}`

- EN (no matching Chinese example): Generate data using a custom output template (the first letter of generator names must be capitalized):

`echo "{{\{\{Generator\}\}}}" | fakedata`
