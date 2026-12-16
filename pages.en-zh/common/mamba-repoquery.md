# mamba repoquery

## English introduction

> Efficiently query conda and mamba package repositories and package dependencies.
> More information: <https://mamba.readthedocs.io/en/latest/user_guide/mamba.html#repoquery>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for all available versions of a particular package:

`mamba repoquery search {{package_name}}`

- EN (no matching Chinese example): Search for all packages satisfying specific constraints:

`mamba repoquery search {{sphinx<5}}`

- EN (no matching Chinese example): List the dependencies of a package installed in the currently activated environment, in a tree format:

`mamba repoquery depends --tree {{scipy}}`

- EN (no matching Chinese example): Print packages in the current environment that require a particular package to be installed (i.e. inverse of `depends`):

`mamba repoquery whoneeds {{ipython}}`
