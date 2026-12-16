# git describe

## English introduction

> Give an object a human-readable name based on an available ref.
> More information: <https://git-scm.com/docs/git-describe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a unique name for the current commit (the name contains the most recent annotated tag, the number of additional commits, and the abbreviated commit hash):

`git describe`

- EN (no matching Chinese example): Create a name with 4 digits for the abbreviated commit hash:

`git describe --abbrev={{4}}`

- EN (no matching Chinese example): Generate a name with the tag reference path:

`git describe --all`

- EN (no matching Chinese example): Describe a Git tag:

`git describe {{v1.0.0}}`

- EN (no matching Chinese example): Create a name for the last commit of a given branch:

`git describe {{branch_name}}`
