# conda create

## English introduction

> Create new conda environments.
> More information: <https://docs.conda.io/projects/conda/en/latest/commands/create.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new environment named `py39`, and install Python 3.9 and NumPy v1.11 or above in it:

`conda create --yes --name {{py39}} python={{3.9}} "{{numpy>=1.11}}"`

- EN (no matching Chinese example): Make exact copy of an environment:

`conda create --clone {{py39}} --name {{py39-copy}}`

- EN (no matching Chinese example): Create a new environment with a specified name and install a given package:

`conda create --name {{env_name}} {{package_name}}`
