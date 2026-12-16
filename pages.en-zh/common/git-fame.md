# git fame

## English introduction

> Pretty-print Git repository contributions.
> More information: <https://github.com/casperdcl/git-fame>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Calculate contributions for the current Git repository:

`git fame`

- EN (no matching Chinese example): Exclude files/directories that match the specified regular expression:

`git fame --excl "{{regular_expression}}"`

- EN (no matching Chinese example): Calculate contributions made after the specified date:

`git fame --since "{{3 weeks ago|2021-05-13}}"`

- EN (no matching Chinese example): Display contributions in the specified format:

`git fame --format {{pipe|yaml|json|csv|tsv}}`

- EN (no matching Chinese example): Display contributions per file extension:

`git fame --bytype`

- EN (no matching Chinese example): Ignore whitespace changes:

`git fame --ignore-whitespace`

- EN (no matching Chinese example): Detect inter-file line moves and copies:

`git fame -C`

- EN (no matching Chinese example): Detect intra-file line moves and copies:

`git fame -M`
