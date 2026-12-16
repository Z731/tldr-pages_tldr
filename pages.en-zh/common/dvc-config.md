# dvc config

## English introduction

> Low level command to manage custom configuration options for dvc repositories.
> These configurations can be on project, local, global, or system level.
> More information: <https://dvc.org/doc/command-reference/config>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get the name of the default remote:

`dvc config core.remote`

- EN (no matching Chinese example): Set the project's default remote:

`dvc config core.remote {{remote_name}}`

- EN (no matching Chinese example): Unset the project's default remote:

`dvc config --unset core.remote`

- EN (no matching Chinese example): Get the config value for a specified key for the current project:

`dvc config {{key}}`

- EN (no matching Chinese example): Set the config value for a key on a project level:

`dvc config {{key}} {{value}}`

- EN (no matching Chinese example): Unset a project level config value for a given key:

`dvc config --unset {{key}}`

- EN (no matching Chinese example): Set a local, global, or system level config value:

`dvc config --local/global/system {{key}} {{value}}`
