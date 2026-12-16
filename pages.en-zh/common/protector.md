# protector

## English introduction

> Protect or unprotect branches on GitHub repositories.
> More information: <https://github.com/jcgay/protector>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Protect branches of a GitHub repository (create branch protection rules):

`protector {{branches_regex}} -repos {{organization/repository}}`

- EN (no matching Chinese example): Use the dry run to see what would be protected (can also be used for freeing):

`protector -dry-run {{branches_regex}} -repos {{organization/repository}}`

- EN (no matching Chinese example): Free branches of a GitHub repository (delete branch protection rules):

`protector -free {{branches_regex}} -repos {{organization/repository}}`
