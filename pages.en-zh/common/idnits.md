# idnits

## English introduction

> Check internet-drafts for submission nits.
> Looks for violations of Section 2.1 and 2.2 of the requirements listed on <https://www.ietf.org/id-info/checklist>.
> More information: <https://tools.ietf.org/tools/idnits/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check a file for nits:

`idnits {{path/to/file.txt}}`

- EN (no matching Chinese example): Count nits without displaying them:

`idnits --nitcount {{path/to/file.txt}}`

- EN (no matching Chinese example): Show extra information about offending lines:

`idnits --verbose {{path/to/file.txt}}`

- EN (no matching Chinese example): Expect the specified year in the boilerplate instead of the current year:

`idnits --year {{2021}} {{path/to/file.txt}}`

- EN (no matching Chinese example): Assume the document is of the specified status:

`idnits --doctype {{standard|informational|experimental|bcp|ps|ds}} {{path/to/file.txt}}`
