# cs install

## English introduction

> Install an application in the installation directory onfigured when installing `cs`  (to enable the binary to be loaded add to your `.bash_profile` the `$ eval "$(cs install --env)"` command).
> More information: <https://get-coursier.io/docs/cli-install>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install a specific application:

`cs install {{application_name}}`

- EN (no matching Chinese example): Install a specific version of an application:

`cs install {{application_name}}:{{application_version}}`

- EN (no matching Chinese example): Search an application by a specific name:

`cs search {{application_partial_name}}`

- EN (no matching Chinese example): Update a specific application if available:

`cs update {{application_name}}`

- EN (no matching Chinese example): Update all the installed applications:

`cs update`

- EN (no matching Chinese example): Uninstall a specific application:

`cs uninstall {{application_name}}`

- EN (no matching Chinese example): List all installed applications:

`cs list`

- EN (no matching Chinese example): Pass specific java options to an installed application:

`{{application_name}} {{-Jjava_option_name1=value1 -Jjava_option_name2=value2 ...}}`
