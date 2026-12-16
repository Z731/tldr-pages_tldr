# mamba

## English introduction

> Fast, cross-platform package manager, intended as a drop-in replacement for conda.
> Some subcommands such as `mamba repoquery` have their own usage documentation.
> More information: <https://mamba.readthedocs.io/en/latest/user_guide/mamba.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new environment, installing the specified packages into it:

`mamba create --name {{environment_name}} {{python=3.10 matplotlib}}`

- EN (no matching Chinese example): Install packages into the current environment, specifying the package [c]hannel:

`mamba install -c {{conda-forge}} {{python=3.6 numpy}}`

- EN (no matching Chinese example): Update all packages in the current environment:

`mamba update --all`

- EN (no matching Chinese example): Search for a specific package across repositories:

`mamba repoquery search {{numpy}}`

- EN (no matching Chinese example): List all environments:

`mamba info --envs`

- EN (no matching Chinese example): Remove unused [p]ackages and [t]arballs from the cache:

`mamba clean -pt`

- EN (no matching Chinese example): Activate an environment:

`mamba activate {{environment_name}}`

- EN (no matching Chinese example): List all installed packages in the currently activated environment:

`mamba list`
