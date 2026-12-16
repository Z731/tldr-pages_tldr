# git secret

## English introduction

> Bash tool which stores private data inside a Git repository.
> More information: <https://github.com/sobolevn/git-secret>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize `git-secret` in a local repository:

`git secret init`

- EN (no matching Chinese example): Grant access to the current Git user's email:

`git secret tell -m`

- EN (no matching Chinese example): Grant access by email:

`git secret tell {{email}}`

- EN (no matching Chinese example): Revoke access by email:

`git secret killperson {{email}}`

- EN (no matching Chinese example): List emails with access to secrets:

`git secret whoknows`

- EN (no matching Chinese example): Register a secret file:

`git secret add {{path/to/file}}`

- EN (no matching Chinese example): Encrypt secrets:

`git secret hide`

- EN (no matching Chinese example): Decrypt secret files:

`git secret reveal`
