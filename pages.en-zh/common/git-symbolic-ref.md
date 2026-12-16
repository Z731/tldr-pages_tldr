# git symbolic-ref

## English introduction

> Read, change, or delete files that store references.
> More information: <https://git-scm.com/docs/git-symbolic-ref>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Store a reference by a name:

`git symbolic-ref refs/{{name}} {{ref}}`

- EN (no matching Chinese example): Store a reference by name, including a message with a reason for the update:

`git symbolic-ref -m "{{message}}" refs/{{name}} refs/heads/{{branch_name}}`

- EN (no matching Chinese example): Read a reference by name:

`git symbolic-ref refs/{{name}}`

- EN (no matching Chinese example): Delete a reference by name:

`git symbolic-ref --delete refs/{{name}}`

- EN (no matching Chinese example): For scripting, hide errors with `--quiet` and use `--short` to simplify ("refs/heads/X" prints as "X"):

`git symbolic-ref --quiet --short refs/{{name}}`
