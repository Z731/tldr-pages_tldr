# vcsh

## English introduction

> Version Control System for the home directory using Git repositories.
> More information: <https://github.com/RichiH/vcsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize an (empty) repository:

`vcsh init {{repository_name}}`

- EN (no matching Chinese example): Clone a repository into a custom directory name:

`vcsh clone {{git_url}} {{repository_name}}`

- EN (no matching Chinese example): List all managed repositories:

`vcsh list`

- EN (no matching Chinese example): Execute a Git command on a managed repository:

`vcsh {{repository_name}} {{git_command}}`

- EN (no matching Chinese example): Push/pull all managed repositories to/from remotes:

`vcsh {{push|pull}}`

- EN (no matching Chinese example): Write a custom `.gitignore` file for a managed repository:

`vcsh write-gitignore {{repository_name}}`
