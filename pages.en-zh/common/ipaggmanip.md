# ipaggmanip

## English introduction

> Manipulate aggregate statistics produced by `ipaggcreate`.
> More information: <https://manned.org/ipaggmanip>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Combine labels equal in their high-order bits:

`ipaggmanip --prefix {{16}} {{path/to/file}}`

- EN (no matching Chinese example): Remove labels with a count smaller than a given number of bytes and output a random sample of such labels:

`ipaggmanip --cut-smaller {{100}} --cull-labels {{5}} {{path/to/file}}`

- EN (no matching Chinese example): Replace each label's count with 1 if it is non-zero:

`ipaggmanip --posterize {{path/to/file}}`
