# conda

## English introduction

> Package, dependency and environment management for any programming language.
> Some subcommands such as `conda create` have their own usage documentation.
> More information: <https://github.com/conda/conda>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new environment, installing named packages into it:

`conda create --name {{environment_name}} {{python=3.9 matplotlib}}`

- EN (no matching Chinese example): List all environments:

`conda info --envs`

- EN (no matching Chinese example): Load an environment:

`conda activate {{environment_name}}`

- EN (no matching Chinese example): Unload an environment:

`conda deactivate`

- EN (no matching Chinese example): Delete an environment (remove all packages):

`conda remove --name {{environment_name}} --all`

- EN (no matching Chinese example): Install packages into the current environment:

`conda install {{python=3.4 numpy}}`

- EN (no matching Chinese example): List currently installed packages in current environment:

`conda list`

- EN (no matching Chinese example): Delete unused packages and caches:

`conda clean --all`
