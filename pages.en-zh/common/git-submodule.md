# git submodule

## English introduction

> Inspects, updates and manages submodules.
> More information: <https://git-scm.com/docs/git-submodule>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install a repository's specified submodules:

`git submodule update --init --recursive`

- EN (no matching Chinese example): Add a Git repository as a submodule:

`git submodule add {{repository_url}}`

- EN (no matching Chinese example): Add a Git repository as a submodule at the specified directory:

`git submodule add {{repository_url}} {{path/to/directory}}`

- EN (no matching Chinese example): Update every submodule to its latest commit:

`git submodule foreach git pull`
